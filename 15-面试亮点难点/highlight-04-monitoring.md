# 亮点3：前端监控 SDK 从零设计

## 一句话描述
> 从零设计并实现了一套前端监控 SDK，支持 JS 错误、Promise 异常、接口异常、性能指标（Web Vitals）采集，日均上报量 2000 万条，接入业务方 15+，帮助发现了多个生产事故。

---

## 背景

公司没有统一的前端监控，问题暴露路径是：
1. 用户反馈 → 产品转给开发 → 开发复现不了 → 反复沟通 → 几天后才修复
2. 接口突然超时 → 所有人不知情 → 大量用户流失后才发现

领导决定自研一套监控 SDK（而非接入 Sentry 的原因：数据合规要求不能上传到境外服务器）。

---

## SDK 设计

### 整体架构
```
采集层（Collector）
  ├─ JS 错误捕获（window.onerror + unhandledrejection）
  ├─ 请求监控（XMLHttpRequest/Fetch 劫持）
  ├─ 性能指标（PerformanceObserver + Web Vitals）
  ├─ 用户行为（click/input 等事件录制）
  └─ 自定义打点（手动上报）
        ↓
处理层（Processor）
  ├─ 数据格式标准化
  ├─ 去重（相同错误 30s 内只上报一次）
  ├─ 采样（高频事件按比例上报）
  └─ 数据聚合
        ↓
上报层（Reporter）
  ├─ 批量上报（累积 20 条或 5s 到达就上报）
  ├─ navigator.sendBeacon（页面卸载时保证上报）
  ├─ 离线缓存（无网络时存 IndexedDB，恢复后补发）
  └─ 失败重试（指数退避）
```

### 核心实现

**1. 错误采集**
```javascript
class ErrorCollector {
  init() {
    // JS 运行时错误
    window.addEventListener('error', (event) => {
      // 过滤资源加载错误（img/script/link）
      if (event.target && event.target !== window) {
        this.report({
          type: 'resource_error',
          url: event.target.src || event.target.href,
          tagName: event.target.tagName,
        });
        return;
      }
      this.report({
        type: 'js_error',
        message: event.message,
        filename: event.filename,
        lineno: event.lineno,
        colno: event.colno,
        stack: event.error?.stack,
      });
    }, true); // capture 阶段捕获资源错误
    
    // Promise 未捕获异常
    window.addEventListener('unhandledrejection', (event) => {
      this.report({
        type: 'promise_error',
        message: String(event.reason),
        stack: event.reason?.stack,
      });
    });
    
    // React Error Boundary 兜底
    // Vue errorHandler / React componentDidCatch 需要业务方接入
  }
  
  // 错误去重（相同错误签名 30s 内只上报一次）
  dedup(error) {
    const key = `${error.filename}:${error.lineno}:${error.message}`;
    const now = Date.now();
    if (this.errorCache.has(key) && now - this.errorCache.get(key) < 30_000) {
      return false; // 重复，不上报
    }
    this.errorCache.set(key, now);
    return true;
  }
}
```

**2. 请求监控（XHR + Fetch 劫持）**
```javascript
class RequestCollector {
  proxyXHR() {
    const originalXHR = window.XMLHttpRequest;
    const self = this;
    
    window.XMLHttpRequest = function() {
      const xhr = new originalXHR();
      const startTime = Date.now();
      let requestData = {};
      
      const originalOpen = xhr.open;
      xhr.open = function(method, url, ...args) {
        requestData = { method, url: String(url) };
        return originalOpen.call(this, method, url, ...args);
      };
      
      const originalSend = xhr.send;
      xhr.send = function(body) {
        this.addEventListener('loadend', () => {
          // 过滤监控自身的上报请求，避免死循环
          if (requestData.url.includes('/monitor/report')) return;
          
          self.report({
            type: 'xhr',
            method: requestData.method,
            url: requestData.url,
            status: this.status,
            duration: Date.now() - startTime,
            success: this.status >= 200 && this.status < 300,
            // 注意：不采集请求/响应体（可能含敏感数据）
          });
        });
        return originalSend.call(this, body);
      };
      
      return xhr;
    };
  }
  
  proxyFetch() {
    const originalFetch = window.fetch;
    window.fetch = function(input, init) {
      const startTime = Date.now();
      const url = typeof input === 'string' ? input : input.url;
      const method = init?.method ?? 'GET';
      
      return originalFetch.call(this, input, init)
        .then(response => {
          RequestCollector.instance.report({
            type: 'fetch',
            url,
            method,
            status: response.status,
            duration: Date.now() - startTime,
            success: response.ok,
          });
          return response; // 不改变返回值
        })
        .catch(error => {
          RequestCollector.instance.report({
            type: 'fetch',
            url,
            method,
            status: 0,
            duration: Date.now() - startTime,
            success: false,
            errorMessage: error.message,
          });
          throw error; // 重新抛出，不影响业务
        });
    };
  }
}
```

**3. 性能采集（Web Vitals）**
```javascript
class PerformanceCollector {
  collectWebVitals() {
    // LCP：最大内容渲染
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      const lastEntry = entries[entries.length - 1];
      this.report({ type: 'lcp', value: lastEntry.startTime });
    }).observe({ type: 'largest-contentful-paint', buffered: true });
    
    // FID：首次输入延迟
    new PerformanceObserver((list) => {
      list.getEntries().forEach(entry => {
        this.report({
          type: 'fid',
          value: entry.processingStart - entry.startTime,
        });
      });
    }).observe({ type: 'first-input', buffered: true });
    
    // CLS：累积布局偏移
    let clsValue = 0;
    let clsEntries = [];
    let sessionValue = 0;
    let sessionEntries = [];
    
    new PerformanceObserver((list) => {
      list.getEntries().forEach(entry => {
        if (!entry.hadRecentInput) {
          const firstEntry = sessionEntries[0];
          const lastEntry = sessionEntries[sessionEntries.length - 1];
          
          if (sessionValue &&
              entry.startTime - lastEntry.startTime < 1000 &&
              entry.startTime - firstEntry.startTime < 5000) {
            sessionValue += entry.value;
            sessionEntries.push(entry);
          } else {
            sessionValue = entry.value;
            sessionEntries = [entry];
          }
          
          if (sessionValue > clsValue) {
            clsValue = sessionValue;
            clsEntries = sessionEntries;
          }
        }
      });
      this.report({ type: 'cls', value: clsValue });
    }).observe({ type: 'layout-shift', buffered: true });
  }
}
```

**4. 批量上报（可靠性保证）**
```javascript
class Reporter {
  constructor({ url, maxBatchSize = 20, flushInterval = 5000 }) {
    this.url = url;
    this.queue = [];
    this.maxBatchSize = maxBatchSize;
    
    // 定时上报
    this.timer = setInterval(() => this.flush(), flushInterval);
    
    // 页面卸载时强制上报
    window.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'hidden') this.flush(true);
    });
    window.addEventListener('pagehide', () => this.flush(true));
  }
  
  add(data) {
    this.queue.push({
      ...data,
      timestamp: Date.now(),
      url: location.href,
      userAgent: navigator.userAgent,
      sessionId: this.sessionId,
    });
    
    if (this.queue.length >= this.maxBatchSize) {
      this.flush();
    }
  }
  
  flush(useBeacon = false) {
    if (!this.queue.length) return;
    const batch = this.queue.splice(0); // 取出所有，清空队列
    const payload = JSON.stringify({ events: batch });
    
    // 页面卸载时用 sendBeacon（不阻塞关闭）
    if (useBeacon && navigator.sendBeacon) {
      navigator.sendBeacon(this.url, new Blob([payload], { type: 'application/json' }));
      return;
    }
    
    // 普通上报用 fetch + 失败重试
    this.sendWithRetry(payload, batch);
  }
  
  async sendWithRetry(payload, batch, retries = 3) {
    for (let i = 0; i < retries; i++) {
      try {
        await fetch(this.url, {
          method: 'POST',
          body: payload,
          headers: { 'Content-Type': 'application/json' },
          keepalive: true, // 页面卸载后请求仍能完成
        });
        return; // 成功
      } catch {
        if (i === retries - 1) {
          // 最后一次失败，存入 IndexedDB，下次打开页面补发
          await this.saveToIndexedDB(batch);
        }
        await new Promise(r => setTimeout(r, 1000 * (2 ** i))); // 指数退避
      }
    }
  }
}
```

**5. SDK 接入方式**
```javascript
// 业务方接入（3行代码）
import Monitor from '@company/monitor-sdk';

Monitor.init({
  appId: 'my-app',
  reportUrl: 'https://monitor.company.com/report',
  sampleRate: 0.1, // 性能数据 10% 采样（控制量）
  errorSampleRate: 1.0, // 错误 100% 上报
  ignoreUrls: [/\/health/, /localhost/],
});

// 自定义打点
Monitor.report('button_click', { buttonId: 'submit', page: '/checkout' });

// 手动上报错误
try {
  riskyOperation();
} catch (err) {
  Monitor.captureException(err, { extra: { userId: 123 } });
  throw err;
}
```

---

## 难点与解决方案

| 难点 | 方案 |
|------|------|
| Fetch 劫持不影响业务逻辑 | 确保 .then() 链中原样返回 response，.catch() 重新 throw |
| 页面卸载时上报丢失 | sendBeacon + keepalive fetch + IndexedDB 兜底 |
| 监控请求自身被监控（死循环）| url 黑名单过滤 |
| 高流量下服务端压力 | 前端采样（sampleRate）+ 批量上报 + 服务端 Kafka 削峰 |
| 错误数据量爆炸（循环错误）| 相同错误 30s 内去重 + 单用户上限 100 条/分钟 |
| 跨域脚本错误信息模糊（"Script error."）| script crossorigin="anonymous" + 服务端 CORS |

---

## 结果

- SDK 体积：**Gzip 后 6KB**（使用 rollup + terser 构建，按需加载各 collector）
- 接入 15 个业务线，日均上报 **2000 万条** 数据
- 帮助提前发现 3 次生产事故（接口大面积 5xx、CDN 资源 404、Promise 异常导致功能不可用）
- 平均事故发现时间从「用户投诉后 2 小时」缩短到「上线后 5 分钟告警」
