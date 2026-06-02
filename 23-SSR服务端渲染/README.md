# 23 - SSR / Next.js / Nuxt 服务端渲染

> 覆盖 CSR / SSR / SSG / ISR 渲染模式、hydration 原理、Next.js App Router 核心 API、Nuxt 3 基础、SEO 与性能对比。

---

## 一、渲染模式对比

| 模式 | 全称 | 何时生成 HTML | 适合场景 |
|------|------|-------------|---------|
| CSR | Client-Side Rendering | 浏览器端 JS 生成 | 后台管理、登录后页面 |
| SSR | Server-Side Rendering | 每次请求时服务端生成 | 个性化首页、实时数据 |
| SSG | Static Site Generation | 构建时生成 | 博客、文档、营销页 |
| ISR | Incremental Static Regeneration | 构建时 + 后台增量重建 | 电商商品页（万级数量）|
| PPR | Partial Prerendering（Next.js 14+）| 静态壳 + 动态流式填充 | 大多数场景的最佳平衡 |

```
CSR：                    SSR：
浏览器请求 → 空 HTML      浏览器请求 → 服务端数据获取 → 完整 HTML
→ 下载 JS → 执行 → 渲染  → 返回完整 HTML → 浏览器直接显示
                          → 下载 JS → hydration（接管事件）
```

---

## 二、Hydration 原理

```
SSR Hydration 过程：
1. 服务端渲染完整 HTML（含数据，用户立即看到内容）
2. 浏览器显示 HTML（但按钮不可点击）
3. React/Vue JS bundle 下载完成
4. React 对比 server HTML 与 virtual DOM（reconciliation）
5. 绑定事件监听器（组件变成可交互）

问题：Hydration Mismatch
服务端渲染的 HTML 与客户端期望的 vDOM 不一致 → 重新渲染（白屏闪烁）

常见原因：
- 使用了 window/document（服务端无法访问）
- Math.random() / Date.now() 服务端和客户端值不同
- 用户数据只在客户端有（token、localStorage）
```

```typescript
// 避免 Hydration Mismatch
// ❌ 在渲染中直接使用 window
function BadComponent() {
  return <div>{window.innerWidth}px</div>; // 服务端 window is not defined
}

// ✅ 方案1：useEffect（仅客户端执行）
function GoodComponent() {
  const [width, setWidth] = useState<number | null>(null);
  useEffect(() => { setWidth(window.innerWidth); }, []);
  return <div>{width ? `${width}px` : '加载中...'}</div>;
}

// ✅ 方案2：Next.js dynamic + ssr: false
const ClientOnlyMap = dynamic(() => import('./Map'), { ssr: false });

// ✅ 方案3：suppressHydrationWarning（已知且可接受的不一致）
<time suppressHydrationWarning>{new Date().toLocaleString()}</time>
```

---

## 三、Next.js App Router（v13+）

### 目录结构

```
app/
├─ layout.tsx          # 根布局（全局 HTML 结构、字体、Provider）
├─ page.tsx            # 首页（/）
├─ loading.tsx         # 路由级 loading 骨架屏（Suspense 边界）
├─ error.tsx           # 路由级错误边界（'use client'）
├─ not-found.tsx       # 404 页面
├─ globals.css
│
├─ (marketing)/        # 路由组（不影响 URL）
│   ├─ layout.tsx      # 营销页共用布局
│   ├─ about/page.tsx  # /about
│   └─ blog/
│       ├─ page.tsx        # /blog
│       └─ [slug]/page.tsx # /blog/xxx（动态路由）
│
├─ dashboard/          # /dashboard（需要认证）
│   ├─ layout.tsx
│   └─ page.tsx
│
└─ api/                # Route Handlers（替代 pages/api）
    └─ users/route.ts
```

### Server Component vs Client Component

```typescript
// ===== Server Component（默认）=====
// 运行在服务端，可以直接访问数据库/文件系统
// 无法使用 useState/useEffect/浏览器 API/事件监听

// app/users/page.tsx
async function UsersPage() {
  // 直接在服务端 fetch（无需 useEffect，无网络瀑布）
  const users = await fetch('https://api.example.com/users', {
    // Next.js 扩展的 fetch：内置缓存控制
    next: {
      revalidate: 60,  // 60s 后重新验证（ISR 风格）
      tags: ['users'], // 用于 revalidateTag 精确失效
    },
  }).then(r => r.json());
  
  return (
    <ul>
      {users.map(u => <li key={u.id}>{u.name}</li>)}
      {/* 交互部分用 Client Component */}
      <CreateUserButton />
    </ul>
  );
}

// ===== Client Component =====
// 'use client' 指令标记（该文件及其导入的所有模块都变成 client）
'use client';

import { useState } from 'react';

function CreateUserButton() {
  const [loading, setLoading] = useState(false);
  
  const handleClick = async () => {
    setLoading(true);
    await fetch('/api/users', { method: 'POST', body: JSON.stringify({ name: 'New User' }) });
    setLoading(false);
  };
  
  return <button onClick={handleClick} disabled={loading}>创建用户</button>;
}
```

### 数据获取模式

```typescript
// ===== SSG（构建时生成）=====
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  // 告诉 Next.js 需要预渲染哪些路径
  const posts = await fetchAllPosts();
  return posts.map(p => ({ slug: p.slug }));
}

async function BlogPost({ params }: { params: { slug: string } }) {
  const post = await fetchPost(params.slug);
  if (!post) notFound(); // 触发 not-found.tsx
  return <article>{post.content}</article>;
}

// ===== ISR（增量静态再生成）=====
export const revalidate = 3600; // 页面级别：每小时重建
// 或在 fetch 中精细控制：
const data = await fetch(url, { next: { revalidate: 3600 } });

// ===== 按需重建（On-Demand ISR）=====
// app/api/revalidate/route.ts
import { revalidateTag, revalidatePath } from 'next/cache';
export async function POST(req: Request) {
  const { secret, tag } = await req.json();
  if (secret !== process.env.REVALIDATE_SECRET) {
    return Response.json({ error: 'Invalid secret' }, { status: 401 });
  }
  revalidateTag(tag);       // 精确失效带有该 tag 的所有 fetch 缓存
  // revalidatePath('/blog'); // 或失效某个路径
  return Response.json({ revalidated: true });
}

// ===== SSR（每次请求重新获取）=====
// 在 fetch 中设置不缓存
const data = await fetch(url, { cache: 'no-store' });
// 或：export const dynamic = 'force-dynamic';
```

### Route Handler（API 路由）

```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(req: NextRequest) {
  const searchParams = req.nextUrl.searchParams;
  const page = Number(searchParams.get('page') ?? 1);
  
  const users = await db.user.findMany({ skip: (page - 1) * 10, take: 10 });
  return NextResponse.json({ users, page });
}

export async function POST(req: NextRequest) {
  const body = await req.json();
  const user = await db.user.create({ data: body });
  return NextResponse.json(user, { status: 201 });
}

// app/api/users/[id]/route.ts（动态路由）
export async function GET(_req: NextRequest, { params }: { params: { id: string } }) {
  const user = await db.user.findUnique({ where: { id: params.id } });
  if (!user) return NextResponse.json({ error: 'Not found' }, { status: 404 });
  return NextResponse.json(user);
}
```

### Middleware（鉴权、重定向）

```typescript
// middleware.ts（项目根目录）
import { NextRequest, NextResponse } from 'next/server';

export function middleware(req: NextRequest) {
  const token = req.cookies.get('token')?.value;
  const { pathname } = req.nextUrl;
  
  // 保护 /dashboard/** 路由
  if (pathname.startsWith('/dashboard') && !token) {
    const loginUrl = new URL('/login', req.url);
    loginUrl.searchParams.set('redirect', pathname);
    return NextResponse.redirect(loginUrl);
  }
  
  // 在请求头中注入用户信息（Server Component 可读取）
  const response = NextResponse.next();
  if (token) response.headers.set('x-user-id', parseToken(token).userId);
  return response;
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/:path*'],
};
```

### Server Actions（表单提交无需手写 API）

```typescript
// app/actions/user.ts
'use server';

import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { z } from 'zod';

const CreateUserSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

export async function createUser(formData: FormData) {
  const parsed = CreateUserSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
  });
  
  if (!parsed.success) {
    return { error: parsed.error.flatten() };
  }
  
  await db.user.create({ data: parsed.data });
  revalidatePath('/users');    // 重新验证页面缓存
  redirect('/users');          // 跳转
}

// app/users/create/page.tsx（使用 Server Action，无需 JS 即可提交）
import { createUser } from '../actions/user';

export default function CreateUserPage() {
  return (
    <form action={createUser}>
      <input name="name" placeholder="姓名" required />
      <input name="email" type="email" placeholder="邮箱" required />
      <button type="submit">创建</button>
    </form>
  );
}
```

---

## 四、Nuxt 3（Vue SSR）

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  ssr: true,                    // 默认 SSR
  routeRules: {
    '/':         { prerender: true },          // SSG
    '/blog/**':  { isr: 3600 },                // ISR（每小时重建）
    '/dashboard/**': { ssr: false },           // CSR（无需服务端渲染）
    '/api/**':   { cors: true, cache: false }, // API 路由不缓存
  },
});
```

```vue
<!-- pages/users/index.vue -->
<script setup lang="ts">
// useFetch：自动处理 SSR 数据同步（服务端 fetch，结果序列化传给客户端，不重复请求）
const { data: users, pending, error, refresh } = await useFetch('/api/users', {
  key: 'users-list',
  transform: (data) => data.users,
});

// useAsyncData：同 useFetch，但可以用任意异步函数
const { data: config } = await useAsyncData('app-config', () => $fetch('/api/config'));

// useLazyFetch：不阻塞页面渲染（客户端加载）
const { data: ads } = useLazyFetch('/api/ads');
</script>

<template>
  <div>
    <div v-if="pending">加载中...</div>
    <ul v-else>
      <li v-for="user in users" :key="user.id">{{ user.name }}</li>
    </ul>
  </div>
</template>
```

---

## 五、SEO 优化

```typescript
// Next.js 元数据 API（App Router）
// app/blog/[slug]/page.tsx
import type { Metadata } from 'next';

// 动态生成元数据
export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await fetchPost(params.slug);
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [{ url: post.coverImage, width: 1200, height: 630 }],
      type: 'article',
    },
    alternates: {
      canonical: `https://example.com/blog/${params.slug}`,
    },
  };
}

// 生成 sitemap.xml
// app/sitemap.ts
export default async function sitemap() {
  const posts = await fetchAllPosts();
  return [
    { url: 'https://example.com', lastModified: new Date() },
    ...posts.map(p => ({
      url: `https://example.com/blog/${p.slug}`,
      lastModified: p.updatedAt,
      priority: 0.8,
    })),
  ];
}
```

---

## 六、面试高频题

**Q：SSR 和 CSR 的 SEO 区别？**
> CSR 返回空 HTML，内容由 JS 动态生成。虽然 Googlebot 能执行 JS，但爬取延迟高、爬取预算有限，对 Bing/百度等爬虫更不友好。SSR 直接返回完整 HTML，爬虫立即可以读取内容，SEO 友好。另外 SSR 的 FCP/LCP 更好，也间接利好 SEO。

**Q：Next.js 的 fetch 缓存和浏览器 fetch 有什么不同？**
> Next.js 在服务端扩展了原生 fetch，添加了持久化缓存层（存在文件系统）。默认 `cache: 'force-cache'`（类似 SSG）；设 `cache: 'no-store'` 等于 SSR；设 `next.revalidate: N` 等于 ISR。浏览器原生 fetch 没有这层缓存。

**Q：Server Component 和 Client Component 如何配合？**
> 组件树从外到内：尽可能使用 Server Component（减少 JS bundle）。只在需要交互（事件监听）或浏览器 API 的叶节点使用 Client Component。Server Component 可以向 Client Component 传 props，但 props 必须可序列化（不能传函数）。避免把 Server Component import 进 Client Component（会自动降级为 Client）。

**Q：ISR 和 SSG 的区别，什么场景用 ISR？**
> SSG 只在构建时生成，部署后内容永远不变（除非重新部署）。ISR 允许页面在后台按时间间隔重新生成，用户请求时如果缓存过期则触发重建，下次请求就能看到新内容。适合：商品详情（价格会变）、新闻资讯（内容较新但不实时）、博客（有评论/点赞数）。
