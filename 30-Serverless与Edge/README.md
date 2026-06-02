# 30 - Serverless 与 Edge 计算

> Next.js API Routes、Edge Runtime、Cloudflare Workers、冷启动优化、适用场景分析。

---

## 一、核心概念对比

```
传统服务器                Serverless              Edge Computing
─────────────           ─────────────           ─────────────
长期运行                  按需启动                  分布式节点（CDN 边缘）
手动扩容                  自动扩缩容                就近执行（<50ms 延迟）
资源浪费（低峰期）           按调用计费                  运行时受限（无 Node.js API）
运维成本高                  无运维                    全球分发
```

---

## 二、Next.js API Routes（Serverless Functions）

```typescript
// app/api/users/[id]/route.ts（App Router）
import { NextRequest, NextResponse } from 'next/server';

// GET /api/users/123
export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const { id } = params;
  
  // 读取数据库（每次请求独立执行，无共享状态）
  const user = await db.user.findUnique({ where: { id } });
  if (!user) {
    return NextResponse.json({ error: 'User not found' }, { status: 404 });
  }
  
  return NextResponse.json(user, {
    headers: {
      'Cache-Control': 'public, s-maxage=60, stale-while-revalidate=300',
    },
  });
}

// POST /api/users
export async function POST(request: NextRequest) {
  const body = await request.json();
  
  // 输入验证
  const result = createUserSchema.safeParse(body);
  if (!result.success) {
    return NextResponse.json({ errors: result.error.flatten() }, { status: 400 });
  }
  
  const user = await db.user.create({ data: result.data });
  return NextResponse.json(user, { status: 201 });
}

// 中间件 + 认证
export async function middleware(request: NextRequest) {
  const token = request.headers.get('authorization')?.split(' ')[1];
  if (!token) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  // ...verify token
}
```

### 连接池问题（Serverless 必须处理）

```typescript
// lib/db.ts
// 问题：Serverless 每次冷启动都创建新连接，数据库连接数爆炸
// 解决方案1：Prisma + @prisma/adapter-pg + pg connection pooling
// 解决方案2：使用 PgBouncer / Supabase Pooler
// 解决方案3：Neon / PlanetScale 等 Serverless 数据库

import { PrismaClient } from '@prisma/client';

// 全局单例（利用 Node.js 模块缓存在同一个函数实例内复用）
const globalForPrisma = globalThis as unknown as { prisma: PrismaClient | undefined };

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error'] : ['error'],
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = db;
```

---

## 三、Edge Runtime（比 Serverless 更快）

```typescript
// 在 Next.js 中声明 Edge Runtime
export const runtime = 'edge'; // 在文件顶部声明

// middleware.ts（全局中间件，默认在 Edge 执行）
import { NextResponse, type NextRequest } from 'next/server';
import { jwtVerify } from 'jose'; // Edge 兼容的 JWT 库（不能用 jsonwebtoken）

export async function middleware(request: NextRequest) {
  const token = request.cookies.get('session')?.value;
  
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  
  try {
    const { payload } = await jwtVerify(
      token,
      new TextEncoder().encode(process.env.JWT_SECRET)
    );
    
    // 将用户信息注入 Header，传给后续 RSC
    const response = NextResponse.next();
    response.headers.set('x-user-id', payload.sub as string);
    response.headers.set('x-user-role', payload.role as string);
    return response;
  } catch {
    return NextResponse.redirect(new URL('/login', request.url));
  }
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/:path*'],
};

// Edge Runtime 限制：
// ✅ Web API（fetch, URL, Headers, Request, Response）
// ✅ TextEncoder/TextDecoder, crypto, atob/btoa
// ✅ WebAssembly（体积限制 1MB）
// ❌ fs、path、Buffer（Node.js API）
// ❌ npm 包中使用了 Node.js built-in 的无法用
```

---

## 四、Cloudflare Workers

```typescript
// worker.ts（Cloudflare Workers 入口）
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const url = new URL(request.url);
    
    // 路由
    if (url.pathname.startsWith('/api/')) {
      return handleAPI(request, env);
    }
    
    // 静态资源（从 R2 或 KV 读取）
    return handleStatic(request, env);
  },
  
  // Cron Trigger（定时任务）
  async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext) {
    ctx.waitUntil(cleanExpiredCache(env));
  },
};

// KV 存储（边缘缓存）
async function handleAPI(request: Request, env: Env): Promise<Response> {
  const cacheKey = new URL(request.url).pathname;
  
  // 先读 KV 缓存
  const cached = await env.KV.get(cacheKey, 'json');
  if (cached) {
    return Response.json(cached, {
      headers: { 'X-Cache': 'HIT', 'Cache-Control': 'public, max-age=60' },
    });
  }
  
  // 回源
  const data = await fetch('https://origin.example.com' + request.url).then(r => r.json());
  
  // 写入 KV（TTL 60秒）
  await env.KV.put(cacheKey, JSON.stringify(data), { expirationTtl: 60 });
  
  return Response.json(data, { headers: { 'X-Cache': 'MISS' } });
}

// Durable Objects（有状态的 Edge，适合实时协作）
export class RoomDurableObject implements DurableObject {
  private connections = new Set<WebSocket>();
  
  async fetch(request: Request): Promise<Response> {
    const upgradeHeader = request.headers.get('Upgrade');
    if (upgradeHeader !== 'websocket') {
      return new Response('Expected WebSocket', { status: 426 });
    }
    
    const [client, server] = Object.values(new WebSocketPair());
    server.accept();
    this.connections.add(server);
    
    server.addEventListener('message', (event) => {
      // 广播给所有连接（边缘节点上，零延迟协作）
      this.connections.forEach(ws => {
        if (ws !== server && ws.readyState === WebSocket.OPEN) {
          ws.send(event.data);
        }
      });
    });
    
    server.addEventListener('close', () => this.connections.delete(server));
    
    return new Response(null, { status: 101, webSocket: client });
  }
}

// wrangler.toml
// name = "my-worker"
// main = "src/worker.ts"
// compatibility_date = "2024-01-01"
// [[kv_namespaces]]
// binding = "KV"
// id = "xxx"
```

---

## 五、冷启动优化

```
冷启动链路：
触发请求 → 分配容器 → 初始化运行时 → 加载代码 → 执行 Handler
         ←────────── 冷启动时间 ───────────→

优化策略：
1. 减小 Bundle 体积（Tree-shaking、避免大依赖）
2. 懒加载非首次必要的初始化（DB 连接在首次请求时建立）
3. 使用 Edge Runtime（V8 Isolate 启动比 Node.js 快 100x）
4. Provisioned Concurrency（AWS Lambda 预热，按月计费）
5. Keep-warm（定时 Ping，权宜之计）

Node.js Lambda 冷启动: ~500ms - 2000ms
Edge Runtime 冷启动: ~5ms - 50ms（V8 Isolate，共享进程）
```

---

## 六、场景选型指南

```
场景                          推荐方案
──────────────────────────────────────────────────
JWT 验证 / 灰度路由            Edge Middleware（最快）
复杂业务 API / DB 访问         Serverless Function（Node.js）
全球低延迟 API                 Cloudflare Workers
实时协作（多用户）              Durable Objects / WebSocket
定时任务                       Cloudflare Cron / Vercel Cron
大文件处理                     不适合，改用队列 + 传统服务器
需要 Node.js 原生 API          Serverless（非 Edge）
```

---

## 七、面试高频题

**Q：Serverless 和传统服务器的区别？冷启动怎么解决？**
> Serverless 无需管理服务器，按调用次数计费，自动扩缩容。缺点是冷启动延迟（首次请求需要启动容器）。解决方案：使用 Edge Runtime（V8 Isolate 比 Node.js 快 10-100 倍）；或配置 Provisioned Concurrency 预留实例；或定时 Keep-warm ping。

**Q：Edge Runtime 有什么限制？**
> 不能使用 Node.js 内置模块（fs/path/Buffer），不能使用依赖 Node.js API 的 npm 包（如 jsonwebtoken）。只能使用 Web Standard API（fetch, Crypto, URL）和兼容 Edge 的库（如 jose 替代 jsonwebtoken）。运行时受 1MB 体积限制（Cloudflare Workers），适合轻量路由和认证逻辑。
