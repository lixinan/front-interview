# 20 - 前端架构与设计模式实战

> 状态管理架构选型、微前端决策、前端常用设计模式落地。

---

## 一、状态管理架构

### 状态分类（先分类，再选工具）

```
状态类型
├─ 服务端状态（Server State）
│   ├─ 来自接口，有缓存/过期/同步问题
│   └─ 工具：React Query / SWR / Apollo
│
├─ 全局客户端状态（Global Client State）
│   ├─ 登录信息、主题、权限 → 变化频率低，范围广
│   └─ 工具：Zustand / Jotai / Redux Toolkit
│
├─ 组件间共享状态（Shared UI State）
│   ├─ 弹窗开关、Tab 切换 → 在几个组件间流转
│   └─ 工具：Context + useReducer / Zustand（小 store）
│
└─ 本地组件状态（Local UI State）
    ├─ 输入框值、hover 状态 → 只在当前组件使用
    └─ 工具：useState / useReducer
```

### 服务端状态（React Query）

```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

// 定义查询 key（建议用工厂函数，便于精确失效）
const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), filters] as const,
  detail: (id: number) => [...userKeys.all, 'detail', id] as const,
};

// 查询（自动缓存、后台刷新、失败重试）
function useUser(id: number) {
  return useQuery({
    queryKey: userKeys.detail(id),
    queryFn: () => fetchUser(id),
    staleTime: 5 * 60 * 1000,  // 5 分钟内不重新请求
    gcTime: 10 * 60 * 1000,    // 10 分钟后从缓存移除
    retry: 2,
    select: (data) => data.user, // 转换/筛选返回数据
  });
}

// 变更（含乐观更新）
function useUpdateUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (user: UpdateUserInput) => updateUser(user),
    // 乐观更新：先更新 UI，失败后回滚
    onMutate: async (newUser) => {
      await queryClient.cancelQueries({ queryKey: userKeys.detail(newUser.id) });
      const previous = queryClient.getQueryData(userKeys.detail(newUser.id));
      queryClient.setQueryData(userKeys.detail(newUser.id), old => ({ ...old, ...newUser }));
      return { previous }; // context 传给 onError
    },
    onError: (_, newUser, context) => {
      queryClient.setQueryData(userKeys.detail(newUser.id), context?.previous); // 回滚
    },
    onSettled: (_, __, variables) => {
      queryClient.invalidateQueries({ queryKey: userKeys.detail(variables.id) }); // 重新获取
    },
  });
}
```

### 全局状态（Zustand）

```typescript
import { create } from 'zustand';
import { devtools, persist, subscribeWithSelector } from 'zustand/middleware';
import { immer } from 'zustand/middleware/immer';

interface AppState {
  user: User | null;
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  setUser: (user: User | null) => void;
  toggleTheme: () => void;
  toggleSidebar: () => void;
}

export const useAppStore = create<AppState>()(
  devtools(
    persist(
      immer((set) => ({
        user: null,
        theme: 'light',
        sidebarOpen: true,
        setUser: (user) => set((state) => { state.user = user; }),
        toggleTheme: () => set((state) => { state.theme = state.theme === 'light' ? 'dark' : 'light'; }),
        toggleSidebar: () => set((state) => { state.sidebarOpen = !state.sidebarOpen; }),
      })),
      {
        name: 'app-storage',
        partialize: (state) => ({ theme: state.theme }), // 只持久化 theme
      }
    ),
    { name: 'AppStore' }
  )
);

// 按需订阅（防止不必要渲染）
const theme = useAppStore((s) => s.theme);         // 只订阅 theme
const sidebarOpen = useAppStore((s) => s.sidebarOpen); // 只订阅 sidebar
```

### 何时选什么

| 场景 | 推荐方案 |
|------|---------|
| CRUD 接口数据 | React Query / SWR |
| 登录态、权限、主题 | Zustand（持久化）|
| 复杂表单多步骤 | React Hook Form + 局部状态 |
| 复杂同步业务逻辑 | Redux Toolkit（有 reducer/middleware 生态）|
| 原子化细粒度状态 | Jotai / Recoil |
| 轻量组件通信 | Context + useReducer |

---

## 二、微前端架构决策

### 决策树

```
需要微前端吗？
│
├─ 团队 < 3 人，项目规模小 → 不需要，用 Monorepo 即可
│
├─ 多个独立团队，各自发布 → 需要微前端
│   ├─ 主应用已有，技术栈老旧 → qiankun（渐进式迁移）
│   ├─ 全新项目，主应用用 Webpack 5 → Module Federation
│   └─ 极简场景（路由级拆分）→ single-spa
│
└─ 需要跨页面复用 UI 组件，不需要独立发布 → 用私有 npm 组件库
```

### qiankun vs Module Federation 对比

| 维度 | qiankun | Module Federation |
|------|---------|-------------------|
| 隔离方式 | JS 沙箱 + CSS scope | 各自 bundle，共享运行时 |
| 主应用侵入 | 低（几行 JS）| 需 webpack 5 配置 |
| 适合场景 | 遗留系统迁移 | 新项目，组件级共享 |
| CSS 隔离 | experimentalStyleIsolation | 需自行处理 |
| 通信 | globalState / props | 导出函数/状态 |
| 独立部署 | ✅ | ✅ |

---

## 三、前端设计模式实战

### 1. 发布订阅（EventBus）

```typescript
// 类型安全的 EventEmitter
type EventMap = {
  'user:login': { userId: string; name: string };
  'user:logout': void;
  'cart:update': { count: number };
};

class TypedEventEmitter<Events extends Record<string, any>> {
  private listeners = new Map<keyof Events, Set<Function>>();
  
  on<K extends keyof Events>(event: K, listener: (data: Events[K]) => void): () => void {
    if (!this.listeners.has(event)) this.listeners.set(event, new Set());
    this.listeners.get(event)!.add(listener);
    return () => this.off(event, listener); // 返回取消订阅函数
  }
  
  once<K extends keyof Events>(event: K, listener: (data: Events[K]) => void): void {
    const wrapper = (data: Events[K]) => { listener(data); this.off(event, wrapper); };
    this.on(event, wrapper);
  }
  
  emit<K extends keyof Events>(event: K, data: Events[K]): void {
    this.listeners.get(event)?.forEach(fn => fn(data));
  }
  
  off<K extends keyof Events>(event: K, listener: Function): void {
    this.listeners.get(event)?.delete(listener);
  }
}

export const eventBus = new TypedEventEmitter<EventMap>();

// 使用（类型安全）
const unsubscribe = eventBus.on('user:login', ({ userId, name }) => {
  console.log(`${name} logged in`);
});
// 组件卸载时取消订阅
useEffect(() => unsubscribe, []);
```

### 2. 策略模式（表单校验）

```typescript
// 将变化的"校验规则"和不变的"执行逻辑"分离
type Validator = (value: string) => string | null; // null 表示通过

const validators: Record<string, Validator> = {
  required: (v) => v.trim() ? null : '此字段必填',
  email: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) ? null : '邮箱格式不正确',
  phone: (v) => /^1[3-9]\d{9}$/.test(v) ? null : '手机号格式不正确',
  minLength: (min: number) => (v: string) =>
    v.length >= min ? null : `至少 ${min} 个字符`,
  maxLength: (max: number) => (v: string) =>
    v.length <= max ? null : `不超过 ${max} 个字符`,
};

// 使用：声明式配置，无 if/else
const userFormRules = {
  email: [validators.required, validators.email],
  phone: [validators.required, validators.phone],
  bio: [validators.maxLength(200)],
};

function validate(value: string, rules: Validator[]): string[] {
  return rules.map(rule => rule(value)).filter(Boolean) as string[];
}
```

### 3. 职责链模式（中间件/请求拦截器）

```typescript
type Handler<T> = (ctx: T, next: () => Promise<void>) => Promise<void>;

// 像 Koa 一样的中间件系统
class Pipeline<T> {
  private handlers: Handler<T>[] = [];
  
  use(handler: Handler<T>): this {
    this.handlers.push(handler);
    return this;
  }
  
  async execute(ctx: T): Promise<void> {
    let index = -1;
    const dispatch = async (i: number): Promise<void> => {
      if (i <= index) throw new Error('next() called multiple times');
      index = i;
      const fn = this.handlers[i];
      if (!fn) return;
      await fn(ctx, () => dispatch(i + 1));
    };
    return dispatch(0);
  }
}

// 实战：请求处理管道
interface RequestCtx {
  url: string;
  headers: Record<string, string>;
  response?: any;
  startTime?: number;
}

const pipeline = new Pipeline<RequestCtx>()
  .use(async (ctx, next) => {
    ctx.startTime = Date.now();
    await next();
    console.log(`${ctx.url} took ${Date.now() - ctx.startTime!}ms`);
  })
  .use(async (ctx, next) => {
    ctx.headers['Authorization'] = `Bearer ${getToken()}`;
    await next();
  })
  .use(async (ctx, next) => {
    const res = await fetch(ctx.url, { headers: ctx.headers });
    ctx.response = await res.json();
  });

await pipeline.execute({ url: '/api/users', headers: {} });
```

### 4. 代理模式（缓存代理 + 权限代理）

```typescript
// 缓存代理：对昂贵计算结果做透明缓存
function createCachedProxy<T extends object>(target: T, ttl = 5000): T {
  const cache = new Map<string, { value: any; expireAt: number }>();
  
  return new Proxy(target, {
    get(obj, prop) {
      const value = Reflect.get(obj, prop);
      if (typeof value !== 'function') return value;
      
      return function (...args: any[]) {
        const key = `${String(prop)}:${JSON.stringify(args)}`;
        const cached = cache.get(key);
        if (cached && Date.now() < cached.expireAt) return cached.value;
        
        const result = value.apply(obj, args);
        cache.set(key, { value: result, expireAt: Date.now() + ttl });
        return result;
      };
    },
  });
}

// 权限代理
function withPermission<T extends object>(target: T, hasPermission: (action: string) => boolean): T {
  return new Proxy(target, {
    get(obj, prop) {
      const value = Reflect.get(obj, prop);
      if (typeof value === 'function') {
        return function (...args: any[]) {
          if (!hasPermission(String(prop))) throw new Error(`无权限执行: ${String(prop)}`);
          return value.apply(obj, args);
        };
      }
      return value;
    },
  });
}
```

### 5. 观察者模式（响应式数据）

```typescript
// 简版 Vue 3 响应式（Proxy + 依赖追踪）
let activeEffect: (() => void) | null = null;
const depsMap = new WeakMap<object, Map<string | symbol, Set<() => void>>>();

function track(target: object, key: string | symbol) {
  if (!activeEffect) return;
  if (!depsMap.has(target)) depsMap.set(target, new Map());
  const deps = depsMap.get(target)!;
  if (!deps.has(key)) deps.set(key, new Set());
  deps.get(key)!.add(activeEffect);
}

function trigger(target: object, key: string | symbol) {
  depsMap.get(target)?.get(key)?.forEach(effect => effect());
}

function reactive<T extends object>(obj: T): T {
  return new Proxy(obj, {
    get(target, key) { track(target, key); return Reflect.get(target, key); },
    set(target, key, value) {
      Reflect.set(target, key, value);
      trigger(target, key);
      return true;
    },
  });
}

function watchEffect(fn: () => void) {
  activeEffect = fn;
  fn(); // 首次执行，触发 get，收集依赖
  activeEffect = null;
}

// 使用
const state = reactive({ count: 0, name: 'Alice' });
watchEffect(() => console.log(`count is ${state.count}`)); // 首次输出
state.count++; // 自动触发，再次输出
```

---

## 四、面试高频题

**Q：Redux 和 Zustand 如何选择？**
> 小中型项目用 Zustand：API 简洁，无样板代码，支持 devtools，足够用。大型项目或需要复杂中间件（redux-saga / thunk）、强规范、严格单向数据流的场景选 Redux Toolkit。原则：从简单工具开始，当它不够用时再升级，而不是一开始就用最重的工具。

**Q：Context 性能问题怎么解决？**
> Context value 变化会让所有消费者重渲染（即使消费者只用了其中一个字段）。解决：1) 按功能拆分 Context（auth/theme 各一个）；2) 将 value 用 useMemo 稳定引用；3) 消费者用 memo 包裹；4) 或直接换 Zustand（自带细粒度订阅）。

**Q：设计一个前端插件系统？**
> 核心要素：1) 注册机制（`pluginManager.register(plugin)`）；2) 生命周期钩子（install/uninstall）；3) 扩展点（hook 点，插件可以注入逻辑）；4) 沙箱隔离（插件不能随意修改全局状态）。参考：webpack tapable，vite plugin 系统。
