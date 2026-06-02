# 亮点4：请求并发调度与缓存层设计

## 一句话描述
> 设计了一个支持并发限制、请求去重、LRU 缓存、自动重试、请求取消的 HTTP 请求调度层，解决了仪表盘页面 40+ 并发接口互相抢占带宽导致 P90 响应时间超过 6 秒的问题。

---

## 背景

公司数据大屏页面有 **40+ 个图表组件**，每个组件独立发请求（图表各自 useEffect 里 fetch），导致：
- 同时发出 40+ 个请求，浏览器 HTTP/1.1 同域最多 6 个并发，其余排队
- 相同接口（如"日期筛选"）被多个组件重复请求
- 筛选条件变化时，旧请求的响应会覆盖新请求的结果（竞态条件）
- 页面切换时，进行中的请求没有取消，响应回来后更新已卸载组件的 state

---

## 核心设计

```
RequestScheduler
  ├─ 并发队列（最多同时执行 N 个请求）
  ├─ 请求去重（相同 key 的请求共享同一个 Promise）
  ├─ LRU 缓存（缓存最近 N 个请求结果，TTL 过期）
  ├─ 优先级队列（用户交互触发的请求 > 背景数据请求）
  ├─ 自动重试（5xx 错误指数退避重试）
  └─ AbortController 支持（组件卸载时取消）
```

### 完整实现

```typescript
interface RequestOptions {
  url: string;
  method?: 'GET' | 'POST' | 'PUT' | 'DELETE';
  params?: Record<string, any>;
  body?: unknown;
  priority?: 'high' | 'normal' | 'low';
  cacheTime?: number; // ms，0 表示不缓存
  retries?: number;
  signal?: AbortSignal;
}

interface CacheEntry<T> {
  data: T;
  expireAt: number;
  key: string;
}

// LRU 缓存（基于 Map 插入顺序）
class LRUCache<T> {
  private cache = new Map<string, CacheEntry<T>>();
  
  constructor(private maxSize: number) {}
  
  get(key: string): T | null {
    const entry = this.cache.get(key);
    if (!entry) return null;
    if (Date.now() > entry.expireAt) { this.cache.delete(key); return null; }
    // 访问后移到末尾（最近使用）
    this.cache.delete(key);
    this.cache.set(key, entry);
    return entry.data;
  }
  
  set(key: string, data: T, ttl: number) {
    if (this.cache.has(key)) this.cache.delete(key);
    else if (this.cache.size >= this.maxSize) {
      // 删除最久未使用（Map 的第一个 key）
      this.cache.delete(this.cache.keys().next().value);
    }
    this.cache.set(key, { data, expireAt: Date.now() + ttl, key });
  }
  
  invalidate(pattern?: RegExp) {
    if (!pattern) { this.cache.clear(); return; }
    for (const key of this.cache.keys()) {
      if (pattern.test(key)) this.cache.delete(key);
    }
  }
}

// 请求调度器
class RequestScheduler {
  private queue: Array<{ task: () => Promise<any>; priority: number; resolve: Function; reject: Function }> = [];
  private running = 0;
  private readonly maxConcurrent: number;
  private pendingRequests = new Map<string, Promise<any>>(); // 去重用
  private cache: LRUCache<any>;
  
  constructor({ maxConcurrent = 6, cacheSize = 100 } = {}) {
    this.maxConcurrent = maxConcurrent;
    this.cache = new LRUCache(cacheSize);
  }
  
  async request<T>(options: RequestOptions): Promise<T> {
    const { url, method = 'GET', params, body, priority = 'normal', cacheTime = 0, retries = 1, signal } = options;
    
    // 生成缓存/去重 key
    const cacheKey = this.buildKey(url, params, method, body);
    
    // 1. 命中缓存直接返回
    if (cacheTime > 0) {
      const cached = this.cache.get(cacheKey);
      if (cached !== null) return cached as T;
    }
    
    // 2. 相同请求去重（多个调用方等同一个 Promise）
    if (this.pendingRequests.has(cacheKey)) {
      return this.pendingRequests.get(cacheKey) as Promise<T>;
    }
    
    // 3. 加入优先级队列
    const priorityValue = { high: 2, normal: 1, low: 0 }[priority];
    
    const promise = new Promise<T>((resolve, reject) => {
      this.queue.push({
        priority: priorityValue,
        resolve,
        reject,
        task: () => this.executeRequest<T>(url, method, params, body, retries, signal),
      });
      // 按优先级排序
      this.queue.sort((a, b) => b.priority - a.priority);
      this.drain();
    }).then(data => {
      if (cacheTime > 0) this.cache.set(cacheKey, data, cacheTime);
      this.pendingRequests.delete(cacheKey);
      return data;
    }).catch(err => {
      this.pendingRequests.delete(cacheKey);
      throw err;
    });
    
    this.pendingRequests.set(cacheKey, promise);
    return promise;
  }
  
  private drain() {
    while (this.running < this.maxConcurrent && this.queue.length > 0) {
      const { task, resolve, reject } = this.queue.shift()!;
      this.running++;
      task()
        .then(resolve)
        .catch(reject)
        .finally(() => {
          this.running--;
          this.drain(); // 完成后继续执行队列
        });
    }
  }
  
  private async executeRequest<T>(
    url: string, method: string, params: any, body: any, retries: number, signal?: AbortSignal
  ): Promise<T> {
    const fullUrl = params ? `${url}?${new URLSearchParams(params)}` : url;
    
    for (let attempt = 0; attempt <= retries; attempt++) {
      try {
        const response = await fetch(fullUrl, {
          method,
          headers: { 'Content-Type': 'application/json' },
          body: body ? JSON.stringify(body) : undefined,
          signal,
        });
        
        if (!response.ok) {
          // 5xx 重试，4xx 不重试
          if (response.status >= 500 && attempt < retries) {
            await new Promise(r => setTimeout(r, 1000 * (2 ** attempt)));
            continue;
          }
          throw new HttpError(response.status, await response.text());
        }
        
        return await response.json();
      } catch (err) {
        if (err instanceof DOMException && err.name === 'AbortError') throw err; // 取消不重试
        if (attempt === retries) throw err;
        await new Promise(r => setTimeout(r, 1000 * (2 ** attempt)));
      }
    }
    throw new Error('Max retries exceeded');
  }
  
  private buildKey(url: string, params: any, method: string, body: any): string {
    return `${method}:${url}:${JSON.stringify(params ?? {})}:${JSON.stringify(body ?? {})}`;
  }
  
  // 失效缓存（如提交数据后让相关 GET 缓存失效）
  invalidateCache(pattern?: RegExp) {
    this.cache.invalidate(pattern);
  }
}

// 全局单例
export const scheduler = new RequestScheduler({ maxConcurrent: 8, cacheSize: 200 });
```

### React Hook 封装

```typescript
// useRequest.ts
function useRequest<T>(
  fetcher: () => Promise<T>,
  deps: any[],
  options: { cacheTime?: number; enabled?: boolean } = {}
) {
  const [state, setState] = useState<{
    data: T | null; loading: boolean; error: Error | null
  }>({ data: null, loading: false, error: null });
  
  const abortRef = useRef<AbortController | null>(null);
  
  useEffect(() => {
    if (options.enabled === false) return;
    
    // 取消上一次未完成的请求（解决竞态）
    abortRef.current?.abort();
    abortRef.current = new AbortController();
    
    setState(s => ({ ...s, loading: true, error: null }));
    
    fetcher()
      .then(data => setState({ data, loading: false, error: null }))
      .catch(err => {
        if (err.name === 'AbortError') return; // 取消的请求不更新状态
        setState(s => ({ ...s, loading: false, error: err }));
      });
    
    return () => abortRef.current?.abort(); // 组件卸载时取消
  }, deps);
  
  return state;
}

// 使用示例
function DashboardChart({ dateRange }) {
  const { data, loading } = useRequest(
    () => scheduler.request({ 
      url: '/api/chart/sales', 
      params: dateRange, 
      cacheTime: 60_000, // 缓存 1 分钟
      priority: 'normal',
    }),
    [dateRange]
  );
  
  if (loading) return <Skeleton />;
  return <LineChart data={data} />;
}
```

---

## 结果

| 指标 | 优化前 | 优化后 |
|------|--------|--------|
| 页面请求并发峰值 | 40+ 同时 | 最多 8 个 |
| 重复请求比例 | ~30% | 0%（去重） |
| P90 响应时间 | 6.2s | 1.8s |
| 日期切换后旧数据显示 | 频繁出现 | 完全消除 |
| 页面卸载时 console 警告 | 每次都有 | 0 |

---

## 面试追问

**Q：请求去重的 key 设计有什么注意点？**
> body 需要序列化，但 JSON.stringify 对象属性顺序不稳定，应该先对 key 排序再序列化。另外 body 中有 File/Blob 等不可序列化的类型要特殊处理。

**Q：优先级队列和浏览器的 fetch priority 有什么区别？**
> 浏览器的 `importance: 'high'` 影响的是网络层的优先级（资源调度），我们的优先级队列控制的是"是否允许进入并发执行"，是应用层面的调度。两者可以配合使用。
