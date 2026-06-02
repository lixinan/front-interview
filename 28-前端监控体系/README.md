# 28 - 前端监控体系

> 错误监控、性能采集、用户行为埋点、SDK 设计与上报、Sentry 接入。

---

## 一、错误监控

### 全类型错误捕获

```typescript
// monitor/error.ts

export class ErrorMonitor {
  private queue: ErrorRecord[] = [];

  init() {
    // 1. JS 运行时错误
    window.onerror = (message, source, lineno, colno, error) => {
      this.capture({
        type: 'js',
        message: String(message),
        stack: error?.stack ?? '',
        source: source ?? '',
        position: `${lineno}:${colno}`,
      });
      return false; // 不阻止默认行为（控制台仍显示）
    };

    // 2. Promise 未捕获错误
    window.addEventListener('unhandledrejection', (e) => {
      this.capture({
        type: 'promise',
        message: e.reason?.message ?? String(e.reason),
        stack: e.reason?.stack ?? '',
      });
    });

    // 3. 资源加载错误（img/script/link 等）
    window.addEventListener('error', (e) => {
      const target = e.target as HTMLElement;
      if (target && target !== window as any) {
        this.capture({
          type: 'resource',
          message: `资源加载失败: ${(target as HTMLScriptElement).src || (target as HTMLLinkElement).href}`,
          tagName: target.tagName,
        });
      }
    }, true /* 捕获阶段，才能拦截到资源错误 */);

    // 4. React 错误边界内手动上报
    // ErrorBoundary.componentDidCatch → ErrorMonitor.capture()

    // 5. 跨域脚本错误（需服务器返回 crossorigin 头）
    // script 标签加 crossorigin="anonymous"，CDN 响应加 Access-Control-Allow-Origin: *
  }

  capture(record: Partial<ErrorRecord>) {
    const full: ErrorRecord = {
      type: 'js',
      message: '',
      stack: '',
      url: location.href,
      timestamp: Date.now(),
      userAgent: navigator.userAgent,
      userId: getUser()?.id ?? 'anonymous',
      sessionId: getSessionId(),
      ...record,
    };
    this.queue.push(full);
    
    // 严重错误立即上报
    if (record.type !== 'resource') this.flush();
  }

  flush() {
    if (!this.queue.length) return;
    const payload = [...this.queue];
    this.queue = [];
    
    // 使用 Beacon API（页面关闭时也能上报）
    navigator.sendBeacon('/api/monitor/errors', JSON.stringify(payload));
  }
}

interface ErrorRecord {
  type: 'js' | 'promise' | 'resource' | 'react';
  message: string;
  stack: string;
  url?: string;
  source?: string;
  position?: string;
  tagName?: string;
  timestamp?: number;
  userAgent?: string;
  userId?: string;
  sessionId?: string;
}
```

### React 错误边界

```tsx
// components/ErrorBoundary.tsx
import React from 'react';

interface State { hasError: boolean; error?: Error }

export class ErrorBoundary extends React.Component<React.PropsWithChildren, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // 上报到监控系统
    window.__monitor__?.captureError({
      type: 'react',
      message: error.message,
      stack: error.stack ?? '',
      componentStack: info.componentStack,
    });
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-fallback">
          <h2>页面出错了</h2>
          <button onClick={() => this.setState({ hasError: false })}>重试</button>
        </div>
      );
    }
    return this.props.children;
  }
}

// 函数组件版（需 React 19 或 react-error-boundary 库）
import { ErrorBoundary as ReactErrorBoundary } from 'react-error-boundary';

function App() {
  return (
    <ReactErrorBoundary
      FallbackComponent={({ error, resetErrorBoundary }) => (
        <div>
          <p>出错了: {error.message}</p>
          <button onClick={resetErrorBoundary}>重试</button>
        </div>
      )}
      onError={(error, info) => monitorSDK.capture(error, info)}
    >
      <Router />
    </ReactErrorBoundary>
  );
}
```

---

## 二、白屏检测

```typescript
// monitor/white-screen.ts

export class WhiteScreenDetector {
  private checkCount = 0;
  private maxChecks = 5;
  private interval = 1000; // ms

  // 方案1：采样检测（检查关键坐标是否有内容节点）
  checkByPoints() {
    const points = [
      [window.innerWidth / 2, window.innerHeight / 2],    // 中心
      [window.innerWidth / 4, window.innerHeight / 4],    // 左上
      [window.innerWidth * 3/4, window.innerHeight / 4],  // 右上
      [window.innerWidth / 4, window.innerHeight * 3/4],  // 左下
      [window.innerWidth * 3/4, window.innerHeight * 3/4],// 右下
    ];

    const emptyPoints = points.filter(([x, y]) => {
      const el = document.elementFromPoint(x, y);
      // 认为是空白：body/html/wrapper/骨架屏占位
      return !el || ['HTML', 'BODY'].includes(el.tagName) || el.id === 'root';
    });

    // 超过 3 个点为空 → 白屏
    if (emptyPoints.length >= 3) {
      this.reportWhiteScreen('point-sampling');
    }
  }

  // 方案2：MutationObserver 超时未渲染
  checkByTimeout(timeout = 5000) {
    const start = Date.now();
    let resolved = false;

    const observer = new MutationObserver(() => {
      const rootEl = document.getElementById('root') ?? document.getElementById('app');
      if (rootEl && rootEl.children.length > 0) {
        resolved = true;
        observer.disconnect();
      }
    });

    observer.observe(document.body, { childList: true, subtree: true });

    setTimeout(() => {
      observer.disconnect();
      if (!resolved) {
        this.reportWhiteScreen('timeout', Date.now() - start);
      }
    }, timeout);
  }

  private reportWhiteScreen(reason: string, duration?: number) {
    navigator.sendBeacon('/api/monitor/white-screen', JSON.stringify({
      reason,
      duration,
      url: location.href,
      timestamp: Date.now(),
      // 截图（需要 html2canvas，可选）
    }));
  }
}
```

---

## 三、性能监控

```typescript
// monitor/performance.ts
import { onCLS, onFID, onFCP, onLCP, onTTFB, type Metric } from 'web-vitals';

export class PerformanceMonitor {
  init() {
    // Web Vitals
    const report = (metric: Metric) => {
      this.send({ type: 'web-vital', name: metric.name, value: metric.value, rating: metric.rating });
    };
    onCLS(report);
    onFID(report);  // 已被 INP 取代，但仍收集
    onFCP(report);
    onLCP(report);
    onTTFB(report);

    // 长任务（卡顿）
    const longTaskObserver = new PerformanceObserver((list) => {
      list.getEntries().forEach((entry) => {
        if (entry.duration > 50) {  // 超过 50ms 算长任务
          this.send({ type: 'long-task', duration: entry.duration, startTime: entry.startTime });
        }
      });
    });
    longTaskObserver.observe({ type: 'longtask', buffered: true });

    // 资源加载耗时
    const resourceObserver = new PerformanceObserver((list) => {
      list.getEntries().forEach((entry) => {
        const resource = entry as PerformanceResourceTiming;
        if (resource.duration > 1000) {  // 超过 1s 上报
          this.send({
            type: 'slow-resource',
            name: resource.name,
            duration: resource.duration,
            size: resource.transferSize,
            initiatorType: resource.initiatorType,
          });
        }
      });
    });
    resourceObserver.observe({ type: 'resource', buffered: true });

    // 页面路由切换耗时（SPA）
    this.trackRouteChange();
  }

  private trackRouteChange() {
    let routeStart = Date.now();
    const originalPush = history.pushState.bind(history);
    
    history.pushState = (...args) => {
      originalPush(...args);
      routeStart = Date.now();
    };

    window.addEventListener('popstate', () => { routeStart = Date.now(); });

    // 当渲染完成时（可以用 requestIdleCallback 或 LCP 结束时）
    requestIdleCallback(() => {
      this.send({ type: 'route-change', duration: Date.now() - routeStart, url: location.href });
    });
  }

  private send(data: object) {
    navigator.sendBeacon('/api/monitor/performance', JSON.stringify(data));
  }
}
```

---

## 四、用户行为埋点

```typescript
// monitor/behavior.ts

export class BehaviorTracker {
  private actions: BehaviorRecord[] = [];

  init() {
    // 1. 自动点击埋点
    document.addEventListener('click', (e) => {
      const target = e.target as HTMLElement;
      const trackEl = target.closest('[data-track]') as HTMLElement | null;
      if (!trackEl) return;
      
      this.record({
        type: 'click',
        event: trackEl.dataset.track!,
        extra: trackEl.dataset.trackExtra ? JSON.parse(trackEl.dataset.trackExtra) : {},
        x: e.clientX,
        y: e.clientY,
        path: getElementPath(target),
      });
    });

    // 2. 路由（PV）埋点
    const pv = () => this.record({ type: 'pageview', url: location.href, title: document.title });
    pv(); // 首次进入
    window.addEventListener('popstate', pv);

    // 3. 停留时长
    let enterTime = Date.now();
    const flushStay = () => {
      this.record({ type: 'pagestay', duration: Date.now() - enterTime, url: location.href });
    };
    document.addEventListener('visibilitychange', () => {
      if (document.hidden) {
        flushStay();
        this.flush();
      } else {
        enterTime = Date.now();
      }
    });
    window.addEventListener('beforeunload', flushStay);

    // 4. 元素曝光（适合广告/商品列表）
    this.trackExposure();
  }

  trackExposure() {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          const el = entry.target as HTMLElement;
          this.record({ type: 'exposure', event: el.dataset.exposure!, id: el.dataset.id });
          observer.unobserve(el); // 只记录一次
        }
      });
    }, { threshold: 0.5 }); // 50% 可见才算曝光

    document.querySelectorAll('[data-exposure]').forEach(el => observer.observe(el));
  }

  record(data: Partial<BehaviorRecord>) {
    this.actions.push({
      timestamp: Date.now(),
      userId: getUser()?.id ?? 'anonymous',
      sessionId: getSessionId(),
      url: location.href,
      ...data,
    } as BehaviorRecord);

    // 满 20 条批量上报
    if (this.actions.length >= 20) this.flush();
  }

  flush() {
    if (!this.actions.length) return;
    const payload = [...this.actions];
    this.actions = [];
    navigator.sendBeacon('/api/monitor/behavior', JSON.stringify(payload));
  }
}

// HTML 中使用声明式埋点
// <button data-track="buy_click" data-track-extra='{"productId":"123"}'>立即购买</button>
// <div data-exposure="product_show" data-id="123">商品卡片</div>

function getElementPath(el: HTMLElement): string {
  const path: string[] = [];
  let current: HTMLElement | null = el;
  while (current && current !== document.body) {
    let selector = current.tagName.toLowerCase();
    if (current.id) selector += `#${current.id}`;
    else if (current.className) selector += `.${current.className.split(' ')[0]}`;
    path.unshift(selector);
    current = current.parentElement;
  }
  return path.join(' > ');
}

interface BehaviorRecord {
  type: 'click' | 'pageview' | 'pagestay' | 'exposure' | 'custom';
  event?: string;
  url: string;
  title?: string;
  duration?: number;
  extra?: Record<string, unknown>;
  path?: string;
  x?: number;
  y?: number;
  id?: string;
  timestamp: number;
  userId: string;
  sessionId: string;
}
```

---

## 五、SDK 设计（上报策略）

```typescript
// monitor/sdk.ts

class MonitorSDK {
  private config: SDKConfig;
  private errorMonitor: ErrorMonitor;
  private perfMonitor: PerformanceMonitor;
  private behaviorTracker: BehaviorTracker;
  private whiteScreen: WhiteScreenDetector;

  constructor(config: SDKConfig) {
    this.config = { sampleRate: 1, maxQueueSize: 50, ...config };
  }

  init() {
    // 采样控制（高流量场景只上报部分用户）
    if (Math.random() > this.config.sampleRate) return;

    this.errorMonitor = new ErrorMonitor();
    this.perfMonitor = new PerformanceMonitor();
    this.behaviorTracker = new BehaviorTracker();
    this.whiteScreen = new WhiteScreenDetector();

    this.errorMonitor.init();
    this.perfMonitor.init();
    this.behaviorTracker.init();
    this.whiteScreen.checkByTimeout(5000);

    // 页面关闭前清空队列
    window.addEventListener('pagehide', () => {
      this.behaviorTracker.flush();
    });
  }

  // 手动埋点 API
  track(event: string, data?: object) {
    this.behaviorTracker.record({ type: 'custom', event, extra: data });
  }

  captureError(error: Error | string, extra?: object) {
    this.errorMonitor.capture({
      type: 'js',
      message: typeof error === 'string' ? error : error.message,
      stack: typeof error === 'string' ? '' : (error.stack ?? ''),
      ...extra,
    });
  }
}

// 初始化
const monitor = new MonitorSDK({
  appId: 'my-app',
  env: process.env.NODE_ENV,
  version: process.env.BUILD_VERSION,
  sampleRate: 0.1, // 只采样 10% 用户
  endpoint: 'https://monitor.example.com',
});
monitor.init();

// 暴露到全局（供错误边界调用）
window.__monitor__ = monitor;
```

### Beacon API vs XHR vs fetch

```typescript
// 上报方式对比
// 1. navigator.sendBeacon（推荐）
// - 异步非阻塞，页面关闭时仍能发出
// - 不支持自定义 Header
// - 大小限制约 64KB
navigator.sendBeacon('/api/monitor', JSON.stringify(data));

// 2. fetch keepalive（需要自定义 Header 时用）
fetch('/api/monitor', {
  method: 'POST',
  body: JSON.stringify(data),
  headers: { 'Content-Type': 'application/json' },
  keepalive: true,  // 页面关闭时仍完成请求
});

// 3. 1x1 像素 img（最古老，兼容性最好，GET only）
new Image().src = `/track?data=${encodeURIComponent(JSON.stringify(data))}`;
```

---

## 六、Sentry 接入

```typescript
// sentry.ts
import * as Sentry from '@sentry/react';
import { browserTracingIntegration, replayIntegration } from '@sentry/browser';

Sentry.init({
  dsn: 'https://xxx@oXXXX.ingest.sentry.io/XXXXX',
  environment: import.meta.env.MODE,
  release: `my-app@${import.meta.env.VITE_APP_VERSION}`,
  
  integrations: [
    browserTracingIntegration(),     // 性能追踪（自动检测 XHR/fetch/路由）
    replayIntegration({              // 会话录制（错误时自动截取前 30s）
      maskAllText: true,             // 脱敏
      blockAllMedia: true,
    }),
  ],
  
  // 采样率
  tracesSampleRate: 0.1,           // 10% 性能追踪
  replaysOnErrorSampleRate: 1.0,   // 100% 错误录制
  
  // 过滤无意义错误
  beforeSend(event, hint) {
    const error = hint?.originalException;
    if (error instanceof Error && error.message.includes('ResizeObserver loop')) {
      return null; // 丢弃
    }
    return event;
  },
});

// 上传 Source Map（CI 中执行）
// npx @sentry/cli releases files my-app@1.0.0 upload-sourcemaps ./dist

// Vite 插件自动上传
// vite.config.ts
import { sentryVitePlugin } from '@sentry/vite-plugin';
export default defineConfig({
  plugins: [
    sentryVitePlugin({
      org: 'my-org',
      project: 'my-project',
      authToken: process.env.SENTRY_AUTH_TOKEN,
    }),
  ],
  build: { sourcemap: true },
});
```

---

## 七、面试高频题

**Q：前端如何监控白屏？**
> 两种方案：① 采样检测——页面加载后 N 秒，用 `elementFromPoint()` 检测页面关键坐标是否有有效元素（排除 body/html）；② 超时检测——用 MutationObserver 监听 `#root` 子节点变化，超过阈值时间仍为空则上报。生产中通常配合首屏骨架屏做二次校验（骨架屏消失时才算加载完成）。

**Q：Beacon API 和 fetch 上报有什么区别？**
> `sendBeacon` 设计用于页面卸载时可靠上报，异步非阻塞，不会因页面关闭丢数据，但不支持自定义 Header、大小限制约 64KB。`fetch keepalive: true` 支持自定义 Header，限制约 64KB，也支持页面关闭后完成。一般错误/行为埋点用 Beacon，需要鉴权 Header 的用 fetch keepalive。

**Q：前端埋点的设计思路？**
> 分三层：① 自动埋点（SDK 自动收集点击/PV/报错，零代码成本但数据粗）；② 声明式埋点（`data-track` 属性标记元素，业务代码无侵入）；③ 手动埋点（`monitor.track()` 精确控制，适合关键业务漏斗）。SDK 内部用事件队列 + 批量上报，配合采样率控制数据量。
