# 浏览器原理与性能优化

## 一、浏览器渲染流程

```
输入 URL → DNS 解析 → TCP 连接 → 发送 HTTP 请求 → 服务器响应
    ↓
HTML 解析 → DOM 树
CSS 解析  → CSSOM 树
    ↓
DOM + CSSOM → Render Tree（不含 display:none 节点）
    ↓
Layout（重排）：计算每个节点的几何信息（位置、尺寸）
    ↓
Paint（重绘）：将每个节点绘制到图层（Layer）
    ↓
Composite（合成）：将各图层合并输出到屏幕
```

### 1.1 HTML 解析详情
```
HTML Parser → DOM Tree
    - 遇到 <script>（无 async/defer）：暂停解析，执行脚本
    - 遇到 <link css>：不暂停 HTML 解析，但阻塞 Render Tree 构建
    - DOMContentLoaded：DOM 构建完成（不含图片等外部资源）
    - load：所有资源加载完成
```

### 1.2 JavaScript 执行阻塞
```html
<!-- 阻塞解析（放 body 末尾可以减少影响） -->
<script src="app.js"></script>

<!-- 并行下载，DOM 解析完后按顺序执行 -->
<script defer src="app.js"></script>

<!-- 并行下载，下载完立即执行（不保证顺序） -->
<script async src="analytics.js"></script>

<!-- 动态插入（本质是 async） -->
const script = document.createElement('script');
script.src = 'app.js';
document.head.appendChild(script);
```

---

## 二、关键性能指标（Web Vitals）

| 指标 | 全称 | 好 | 需改进 | 差 | 含义 |
|------|------|-----|--------|-----|------|
| **LCP** | Largest Contentful Paint | ≤2.5s | 2.5-4s | >4s | 最大内容渲染时间 |
| **FID** | First Input Delay | ≤100ms | 100-300ms | >300ms | 首次输入延迟（交互性）|
| **CLS** | Cumulative Layout Shift | ≤0.1 | 0.1-0.25 | >0.25 | 累积布局偏移（视觉稳定性）|
| **INP** | Interaction to Next Paint | ≤200ms | 200-500ms | >500ms | 交互到下一帧绘制（FID替代）|
| **FCP** | First Contentful Paint | ≤1.8s | 1.8-3s | >3s | 首次内容绘制 |
| **TTFB** | Time to First Byte | ≤800ms | 800-1800ms | >1800ms | 首字节时间 |

```javascript
// 使用 Performance API 采集指标
// 方案1：PerformanceObserver
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.entryType === 'largest-contentful-paint') {
      console.log('LCP:', entry.startTime);
    }
  }
});
observer.observe({ entryTypes: ['largest-contentful-paint'] });

// 方案2：web-vitals 库（推荐）
import { onLCP, onFID, onCLS, onINP, onFCP, onTTFB } from 'web-vitals';

function sendToAnalytics(metric) {
  const body = JSON.stringify(metric);
  navigator.sendBeacon('/analytics', body);
}

onLCP(sendToAnalytics);
onFID(sendToAnalytics);
onCLS(sendToAnalytics);
```

---

## 三、缓存策略

### 3.1 HTTP 缓存
```
强缓存（不发请求）
├── Cache-Control: max-age=31536000 (s-maxage 用于 CDN)
└── Expires: Wed, 21 Oct 2025 07:28:00 GMT（HTTP/1.0，优先级低）

协商缓存（发请求，服务端决定是否使用缓存）
├── Last-Modified / If-Modified-Since（秒级精度）
└── ETag / If-None-Match（内容哈希，更精确，优先级高）
    ↓ 命中 → 304 Not Modified（响应无 body）
    ↓ 未命中 → 200 返回新内容
```

```javascript
// 推荐的缓存策略
// HTML：不缓存或短缓存（内容经常变）
// Cache-Control: no-cache（每次验证）或 max-age=0

// JS/CSS/图片（带 hash 指纹）：长缓存
// Cache-Control: max-age=31536000, immutable

// API：不缓存
// Cache-Control: no-store
```

### 3.2 Service Worker 缓存
```javascript
// 安装阶段：缓存关键资源
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('v1').then(cache => 
      cache.addAll(['/index.html', '/app.js', '/app.css'])
    )
  );
});

// 请求拦截：缓存优先策略（Cache First）
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then(cached => {
      if (cached) return cached;
      return fetch(event.request).then(response => {
        const cloned = response.clone();
        caches.open('v1').then(cache => cache.put(event.request, cloned));
        return response;
      });
    })
  );
});

// 网络优先策略（Network First）：适合 API
event.respondWith(
  fetch(event.request)
    .then(response => {
      const cloned = response.clone();
      caches.open('api-cache').then(cache => cache.put(event.request, cloned));
      return response;
    })
    .catch(() => caches.match(event.request))
);
```

---

## 四、重排（Reflow）与重绘（Repaint）

### 4.1 触发重排的属性
```
几何属性变化 → 重排（最贵）：
  width, height, padding, margin, border
  top, left, right, bottom
  font-size, line-height
  display: none（添加/移除）
  offsetWidth, offsetHeight, clientHeight 等（读取强制同步布局）
```

### 4.2 优化手段
```javascript
// 1. 批量读写（避免强制同步布局）
// 不好的写法：交替读写，每次写后读都强制重排
function bad() {
  boxes.forEach(box => {
    const width = box.offsetWidth;  // 读（强制重排）
    box.style.width = width + 10 + 'px'; // 写
  });
}

// 好的写法：先批量读，再批量写
function good() {
  const widths = boxes.map(box => box.offsetWidth); // 批量读
  boxes.forEach((box, i) => {
    box.style.width = widths[i] + 10 + 'px'; // 批量写
  });
}

// 或使用 FastDOM 库
fastdom.measure(() => {
  const h = element.offsetHeight;
  fastdom.mutate(() => {
    element.style.height = h + 10 + 'px';
  });
});

// 2. 使用 requestAnimationFrame 批量 DOM 操作
function updateDOM() {
  requestAnimationFrame(() => {
    // 所有 DOM 操作在下一帧执行
    element.style.transform = `translateX(${x}px)`;
  });
}

// 3. 使用 CSS contain 限制影响范围
.list-item { contain: layout; }

// 4. 虚拟列表（大数据量渲染）
// 只渲染可见区域的 DOM 节点
```

---

## 五、资源加载优化

```html
<!-- DNS 预解析 -->
<link rel="dns-prefetch" href="//api.example.com">

<!-- 预连接（TCP + TLS）-->
<link rel="preconnect" href="https://fonts.googleapis.com">

<!-- 预加载关键资源（高优先级，当前页必用）-->
<link rel="preload" href="/font.woff2" as="font" crossorigin>
<link rel="preload" href="/critical.js" as="script">

<!-- 预取（低优先级，下一页可能用到）-->
<link rel="prefetch" href="/next-page.js">

<!-- 预渲染（下一页整个预渲染，慎用）-->
<link rel="prerender" href="/next-page.html">
```

```javascript
// 图片懒加载
// 方案1：Intersection Observer（推荐）
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const img = entry.target;
      img.src = img.dataset.src;
      observer.unobserve(img);
    }
  });
}, { rootMargin: '200px' }); // 提前 200px 开始加载

document.querySelectorAll('img[data-src]').forEach(img => observer.observe(img));

// 方案2：原生 loading 属性
<img src="image.jpg" loading="lazy" alt="...">

// 响应式图片
<img srcset="img-320.jpg 320w, img-640.jpg 640w, img-1280.jpg 1280w"
     sizes="(max-width: 320px) 320px, (max-width: 640px) 640px, 1280px"
     src="img-640.jpg" alt="...">
```

---

## 六、代码层面优化

```javascript
// 1. 虚拟化长列表（react-virtual / @tanstack/virtual）
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ items }) {
  const parentRef = React.useRef(null);
  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
  });
  
  return (
    <div ref={parentRef} style={{ height: '400px', overflow: 'auto' }}>
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map(item => (
          <div key={item.key} style={{ position: 'absolute', top: item.start }}>
            {items[item.index]}
          </div>
        ))}
      </div>
    </div>
  );
}

// 2. Web Worker：CPU 密集型任务移出主线程
// worker.js
self.onmessage = function(e) {
  const result = heavyComputation(e.data);
  self.postMessage(result);
};

// main.js
const worker = new Worker('/worker.js');
worker.postMessage(data);
worker.onmessage = (e) => console.log(e.data);

// 3. requestIdleCallback：空闲时执行非关键任务
requestIdleCallback((deadline) => {
  while (deadline.timeRemaining() > 0 && tasks.length > 0) {
    performTask(tasks.shift());
  }
  if (tasks.length > 0) {
    requestIdleCallback(processTasks);
  }
});
```

---

## 七、Bundle 优化（代码分割）

```javascript
// 1. 路由级代码分割（React）
const Home = React.lazy(() => import('./pages/Home'));
const About = React.lazy(() => import('./pages/About'));

// 2. 动态 import（组件级分割）
const handleClick = async () => {
  const { HeavyComponent } = await import('./HeavyComponent');
  // 使用组件
};

// 3. Tree Shaking 要点
// - 使用 ES Module（import/export），不用 CommonJS
// - 避免有副作用的导入
// - 在 package.json 中设置 "sideEffects": false
// - 或列出有副作用的文件：["*.css", "./src/polyfills.js"]
```

---

## 八、面试题

### Q1：从输入 URL 到页面显示，中间发生了什么？（高频）

**答（完整话术）**：

> 这是一个端到端的问题，我按阶段来梳理：

**1. 网络阶段**：
- 浏览器检查缓存（内存缓存 → 磁盘缓存 → Service Worker 缓存）
- DNS 解析（本地缓存 → 操作系统缓存 → 递归查询 DNS 服务器）
- TCP 三次握手建立连接（HTTPS 还需要 TLS 握手）
- 发送 HTTP 请求，服务器返回 HTML

**2. 解析渲染阶段**：
- 解析 HTML 构建 DOM 树，遇到 CSS 同时解析 CSSOM
- 遇到非 async/defer 的 script 暂停解析，下载并执行
- DOM + CSSOM 合并为 Render Tree（过滤 `display:none`）
- Layout（重排）计算每个节点的几何信息
- Paint（重绘）生成绘制指令
- Composite（合成）将图层合并输出到屏幕

**3. 性能关键点**：
- 减少关键渲染路径上的资源数量和大小
- CSS 放头部（避免 FOUC），JS 放尾部或用 defer
- 使用 HTTP/2 多路复用减少连接开销
- 合理利用缓存策略

---

### Q2：什么是关键渲染路径（CRP），如何优化？

**答：**

> 关键渲染路径是浏览器从接收 HTML 到屏幕首次显示内容的一系列步骤：HTML解析 → CSS解析 → Render Tree → Layout → Paint

**优化手段**：
1. **减少关键资源数量**：内联关键 CSS，延迟加载非关键 JS
2. **减少关键资源大小**：压缩、Gzip、Tree Shaking
3. **减少 CRP 长度**：预加载关键资源（`<link rel="preload">`）
4. **CSS 放 `<head>`**，`<script>` 使用 `defer/async` 或放 `</body>` 前

---

### Q3：说说浏览器的多进程架构？

**答：**

> 现代 Chrome 采用多进程架构，主要进程有：

- **Browser Process（浏览器进程）**：主进程，管理 UI、网络、文件访问
- **Renderer Process（渲染进程）**：每个 Tab 独立进程，运行 HTML/CSS/JS，包含主线程、合成线程、光栅化线程
- **GPU Process**：处理 GPU 任务、图层合成
- **Plugin Process**：运行 Flash 等插件（已废弃）
- **Network Process**：独立的网络请求进程

> 多进程的好处：单个 Tab 崩溃不影响其他 Tab；进程间通过 IPC 通信；提升安全性（沙箱隔离）。

**渲染进程内的线程**：
- **主线程**：HTML 解析、JS 执行、样式计算、布局
- **合成线程**：接收图层信息，协调光栅化和 GPU 合成
- **光栅化线程池**：将绘制指令转为位图

---

### Q4：如何减少白屏时间（First Paint）？

**答（结合项目实践）**：

> 我在项目中主要从以下几个维度优化：

**资源加载**：
- 服务端开启 Gzip/Brotli 压缩，减少传输体积
- 合理分包，提取 vendor chunk（长期不变的第三方库单独缓存）
- 关键 CSS 内联，非关键 CSS 异步加载
- 图片使用 WebP/AVIF 格式，懒加载屏外图片

**代码执行**：
- 路由懒加载（动态 import），减少首屏 JS 体积
- 第三方库按需引入（lodash-es/antd 等）

**渲染策略**：
- SSR 或 SSG（Next.js）直出 HTML，避免客户端渲染白屏
- 骨架屏（Skeleton Screen）提升感知性能

**网络**：
- CDN 分发静态资源
- HTTP/2 Server Push 主动推送关键资源
- 预连接（preconnect）减少 DNS+TCP 时间
