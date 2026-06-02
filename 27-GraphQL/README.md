# 27 - GraphQL

> GraphQL 核心概念、Schema 设计、Apollo Client 实战、与 REST 对比、BFF 架构。

---

## 一、核心概念

### GraphQL vs REST

| 维度 | REST | GraphQL |
|------|------|---------|
| 数据获取 | 多个端点，可能过度/不足获取 | 单端点，精确获取所需字段 |
| 版本管理 | `/v1/`, `/v2/` 多版本并存 | 通过字段废弃（deprecate）演进 |
| 类型系统 | 无强制规范 | 强类型 Schema（SDL）|
| 文档 | 手写（Swagger）| Schema 即文档（自动生成）|
| 适合场景 | 简单 CRUD、公开 API | 复杂嵌套数据、多端（App/Web/小程序）|
| N+1 问题 | 不存在（单接口）| 需要 DataLoader 解决 |

### SDL（Schema Definition Language）

```graphql
# 类型定义
type User {
  id: ID!            # ! 表示非空
  name: String!
  email: String!
  age: Int
  posts: [Post!]!    # 非空数组，元素也非空
  role: Role!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  tags: [String!]!
  createdAt: String!
}

enum Role {
  ADMIN
  EDITOR
  VIEWER
}

# 查询（读）
type Query {
  user(id: ID!): User
  users(limit: Int = 10, offset: Int = 0): [User!]!
  post(id: ID!): Post
  searchPosts(query: String!, limit: Int): [Post!]!
}

# 变更（写）
type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
  createPost(input: CreatePostInput!): Post!
}

# 订阅（实时）
type Subscription {
  postCreated: Post!
  userStatusChanged(userId: ID!): User!
}

# 输入类型（Mutation 的参数）
input CreateUserInput {
  name: String!
  email: String!
  role: Role = VIEWER
}

input UpdateUserInput {
  name: String
  email: String
}
```

---

## 二、查询操作

```graphql
# 基本查询（精确指定字段）
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
    email
    posts {        # 嵌套关联数据（1 次请求，代替 REST 的多次请求）
      id
      title
      createdAt
    }
  }
}

# Fragment（复用字段集合）
fragment UserFields on User {
  id
  name
  email
  role
}

query GetUsers {
  users {
    ...UserFields    # 展开 fragment
    posts { id title }
  }
}

# Mutation
mutation CreateUser($input: CreateUserInput!) {
  createUser(input: $input) {
    ...UserFields
  }
}

# 内联片段（处理 Union 类型）
query SearchContent($query: String!) {
  search(query: $query) {
    ... on User { name email }
    ... on Post { title content }
  }
}

# Directive（条件字段）
query GetUserConditional($id: ID!, $withPosts: Boolean!) {
  user(id: $id) {
    name
    posts @include(if: $withPosts) {  # 根据变量决定是否查询
      title
    }
  }
}
```

---

## 三、Apollo Client（React）

### 基础配置

```typescript
// apollo-client.ts
import { ApolloClient, InMemoryCache, createHttpLink, from } from '@apollo/client';
import { setContext } from '@apollo/client/link/context';
import { onError } from '@apollo/client/link/error';

// HTTP 链接
const httpLink = createHttpLink({ uri: '/graphql' });

// 认证中间件（注入 Token）
const authLink = setContext((_, { headers }) => ({
  headers: {
    ...headers,
    authorization: localStorage.getItem('token') ?? '',
  },
}));

// 错误处理中间件
const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors) {
    graphQLErrors.forEach(({ message, locations, path }) => {
      console.error(`[GraphQL error]: ${message} | Path: ${path}`);
      if (message === 'UNAUTHENTICATED') router.push('/login');
    });
  }
  if (networkError) console.error(`[Network error]: ${networkError}`);
});

export const apolloClient = new ApolloClient({
  link: from([errorLink, authLink, httpLink]), // 链式执行（从左到右）
  cache: new InMemoryCache({
    typePolicies: {
      Query: {
        fields: {
          // 分页列表合并策略（无限滚动）
          users: {
            keyArgs: false, // 不按参数区分缓存 key
            merge(existing = [], incoming) {
              return [...existing, ...incoming];
            },
          },
        },
      },
    },
  }),
  defaultOptions: {
    watchQuery: { fetchPolicy: 'cache-and-network' },
  },
});
```

### useQuery / useMutation

```typescript
import { gql, useQuery, useMutation, useLazyQuery } from '@apollo/client';

const GET_USER = gql`
  query GetUser($id: ID!) {
    user(id: $id) {
      id
      name
      email
      posts { id title }
    }
  }
`;

const CREATE_POST = gql`
  mutation CreatePost($input: CreatePostInput!) {
    createPost(input: $input) {
      id
      title
      createdAt
    }
  }
`;

// useQuery（自动执行）
function UserProfile({ userId }: { userId: string }) {
  const { data, loading, error, refetch } = useQuery(GET_USER, {
    variables: { id: userId },
    skip: !userId,           // 条件跳过
    pollInterval: 30_000,    // 轮询（实时数据）
    fetchPolicy: 'cache-first', // 缓存策略
  });
  
  if (loading) return <Skeleton />;
  if (error) return <ErrorMessage error={error} />;
  
  return <UserCard user={data!.user} />;
}

// useMutation（手动触发）
function CreatePostForm() {
  const [createPost, { loading, error }] = useMutation(CREATE_POST, {
    // 变更后更新缓存（不重新请求）
    update(cache, { data: { createPost: newPost } }) {
      cache.modify({
        fields: {
          posts(existingPosts = []) {
            const newRef = cache.writeFragment({
              data: newPost,
              fragment: gql`fragment NewPost on Post { id title createdAt }`,
            });
            return [newRef, ...existingPosts];
          },
        },
      });
    },
    // 乐观更新
    optimisticResponse: (variables) => ({
      createPost: {
        __typename: 'Post',
        id: `temp-${Date.now()}`,
        ...variables.input,
        createdAt: new Date().toISOString(),
      },
    }),
  });
  
  const handleSubmit = async (data: CreatePostInput) => {
    try {
      await createPost({ variables: { input: data } });
    } catch (e) {
      // useMutation 的 error 状态会自动更新
    }
  };
  
  return <Form onSubmit={handleSubmit} loading={loading} error={error} />;
}

// useLazyQuery（手动触发，如搜索）
function SearchBar() {
  const [search, { data, loading }] = useLazyQuery(SEARCH_QUERY);
  
  const handleChange = useDebounce((value: string) => {
    if (value.trim()) search({ variables: { query: value } });
  }, 300);
  
  return (
    <>
      <input onChange={(e) => handleChange(e.target.value)} />
      {data?.search.map(item => <SearchResult key={item.id} item={item} />)}
    </>
  );
}
```

### Subscription（实时数据）

```typescript
import { useSubscription, gql } from '@apollo/client';

const POST_CREATED = gql`
  subscription OnPostCreated {
    postCreated { id title author { name } createdAt }
  }
`;

function LiveFeed() {
  const { data, loading } = useSubscription(POST_CREATED, {
    onData: ({ client, data }) => {
      // 新消息到来时更新 Apollo 缓存
      client.cache.modify({
        fields: {
          posts: (existing) => [data.data.postCreated, ...existing],
        },
      });
    },
  });
  
  return <div>Live updates active</div>;
}

// apollo-client.ts 需要配置 WebSocket link
import { GraphQLWsLink } from '@apollo/client/link/subscriptions';
import { createClient } from 'graphql-ws';
import { split, getMainDefinition } from '@apollo/client';

const wsLink = new GraphQLWsLink(createClient({
  url: 'wss://example.com/graphql',
  connectionParams: () => ({ token: getToken() }),
}));

// 按操作类型分流：subscription 走 WebSocket，其余走 HTTP
const splitLink = split(
  ({ query }) => {
    const definition = getMainDefinition(query);
    return definition.kind === 'OperationDefinition' && definition.operation === 'subscription';
  },
  wsLink,
  httpLink,
);
```

---

## 四、服务端（Node.js + Apollo Server）

```typescript
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';

const typeDefs = `#graphql
  type Query { users: [User!]! }
  type User { id: ID! name: String! }
`;

const resolvers = {
  Query: {
    users: async (_, __, context) => {
      if (!context.user) throw new GraphQLError('UNAUTHENTICATED', {
        extensions: { code: 'UNAUTHENTICATED' },
      });
      return context.dataSources.userAPI.getAll();
    },
  },
  User: {
    // 字段级 resolver（只在需要时执行）
    posts: (user, _, { dataSources }) => dataSources.postAPI.getByUserId(user.id),
  },
};

const server = new ApolloServer({ typeDefs, resolvers });

await startStandaloneServer(server, {
  context: async ({ req }) => {
    const token = req.headers.authorization;
    const user = token ? verifyToken(token) : null;
    return {
      user,
      dataSources: {
        userAPI: new UserAPI(),
        postAPI: new PostAPI(),
      },
    };
  },
});
```

### DataLoader（解决 N+1 问题）

```typescript
import DataLoader from 'dataloader';

// N+1 问题：查询 100 个 User，每个 User 各自查 posts → 101 次 DB 查询
// DataLoader：将 100 个查询批量合并为 1 次 → `SELECT * WHERE userId IN (...)`

const postsByUserLoader = new DataLoader(async (userIds: readonly string[]) => {
  // 批量查询（一次 DB 查询）
  const posts = await db.post.findMany({ where: { authorId: { in: userIds } } });
  
  // 必须按 userIds 的顺序返回结果（DataLoader 要求）
  const postsByUser = new Map<string, Post[]>();
  userIds.forEach(id => postsByUser.set(id, []));
  posts.forEach(post => postsByUser.get(post.authorId)?.push(post));
  
  return userIds.map(id => postsByUser.get(id) ?? []);
});

// 在 resolver 中使用
const resolvers = {
  User: {
    posts: (user, _, { loaders }) => loaders.postsByUser.load(user.id),
  },
};

// 每个请求创建新的 loader 实例（防止跨请求缓存）
context: async () => ({
  loaders: {
    postsByUser: new DataLoader(/* ... */),
  },
}),
```

---

## 五、BFF 架构（Backend for Frontend）

```
                  ┌─── Web App ────────────────────────────┐
                  │            ↕ GraphQL                    │
Mobile App ──────→│    BFF（Node.js + Apollo Server）       │──→ User Service (REST)
                  │    • 聚合多个微服务                      │──→ Order Service (gRPC)
Miniprogram ─────→│    • 字段裁剪（按端需要）                │──→ Product Service (REST)
                  │    • 认证/鉴权统一处理                   │──→ Search Service (REST)
                  └─────────────────────────────────────────┘

BFF 优势：
1. 不同端（Web/App/小程序）需要不同字段组合，BFF 按需聚合
2. 后端微服务改动不影响前端（BFF 做适配层）
3. 减少前端请求数（BFF 内部并发调用多个服务）
4. 敏感字段在 BFF 过滤，不暴露给前端
```

---

## 六、面试高频题

**Q：GraphQL 的优缺点？什么场景用？**
> 优点：精确查询、类型安全、自文档化、前端驱动 API 演进、多端统一入口。
> 缺点：学习成本高（SDL/resolver/缓存策略），文件上传需要额外处理（multipart），N+1 问题需要 DataLoader，缓存复杂（REST 可以直接 CDN 缓存，GraphQL POST 请求不行），调试复杂度高。
> 适合：数据关系复杂的应用、多端需要不同字段的应用、BFF 层。不适合：简单 CRUD、公开 API（REST 更成熟）。

**Q：Apollo Client 的缓存是怎么工作的？**
> InMemoryCache 使用规范化缓存：每个对象按 `__typename + id` 作为缓存 key（如 `User:123`），存放在扁平的 Map 中。相同 id 的对象全局共享，任何地方更新都会自动反映到所有使用该数据的查询。读取时自动根据 query 的字段树从扁平 Map 重组数据。

**Q：如何处理 GraphQL 的错误？**
> GraphQL 返回 200 但 body 里有 `errors` 数组（即使部分失败也返回 200）。策略：1) Apollo 的 `errorLink` 全局处理错误；2) 区分 GraphQL 错误（业务错误，在 `errors` 中）和网络错误（`networkError`）；3) 使用自定义错误扩展（`extensions.code`）区分错误类型（UNAUTHENTICATED/NOT_FOUND/VALIDATION_ERROR）。
