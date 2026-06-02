# 17 - 性能优化专项

> 覆盖渲染性能、加载性能、运行时性能、内存泄漏排查、性能监控五大维度。

---

## 一、渲染性能

### 关键渲染路径（CRP）

```
HTML → DOM
CSS  → CSSOM       合并 → Render Tree → Layout → Paint → Composite
JS（阻塞两者）
```

**优化手段**：
- 避免 **强制同步布局**（先写后读触发回流）
- CSS 选择器从右向左匹配，减少选择器复杂度
- 利用 CSS `will-change: transform` 提升到合成层（谨慎，内存代价）
- 使用 `transform/opacity` 做动画（只触发 Composite，不触发 Layout/Paint）

```javascript
// ❌ 强制同步布局：读写交替触发多次回流
for (const el of elements) {
  el.style.width = el.offsetWidth + 10 + 'px'; // 读 offsetWidth 触发回流
}

// ✅ 批量读完再写
const widths = elements.map(el => el.offsetWidth);
elements.forEach((el, i) => { el.style.width = widths[i] + 10 + 'px'; });

// ✅ 或用 requestAnimationFrame 批处理
requestAnimationFrame(() => {
  const widths = elements.map(el => el.offsetWidth);
  elements.forEach((el, i) => { el.style.width = widths[i] + 10 + 'px'; });
});
```

### 合成层优化

```css
/* 触发合成层的属性 */
.gpu-composited {
  will-change: transform;   /* 提示浏览器提前创建合成层 */
  transform: translateZ(0); /* 老式写法，效果相同 */
}

/* 动画只用 transform + opacity，不用 top/left/width */
.animate {
  transition: transform 0.3s ease; /* ✅ 只 Composite */
  /* transition: left 0.3s ease;  ❌ 触发 Layout */
}
```

### 长任务拆分（避免 > 50ms 的 JS 执行）

```javascript
// ❌ 同步处理 10 万条数据，阻塞主线程
function processAll(data) {
  return data.map(item => heavyCompute(item));
}

// ✅ 方案1：时间切片（每帧只处理一部分）
async function processInChunks(data, chunkSize = 500) {
  const result = [];
  for (let i = 0; i < data.length; i += chunkSize) {
    const chunk = data.slice(i, i + chunkSize);
    result.push(...chunk.map(heavyCompute));
    // 让出主线程（下一帧继续）
    await new Promise(r => setTimeout(r, 0));
  }
  return result;
}

// ✅ 方案2：requestIdleCallback（浏览器空闲时执行）
function processIdle(data, onComplete) {
  let i = 0;
  function work(deadline) {
    while (i < data.length && deadline.timeRemaining() > 5) {
      heavyCompute(data[i++]);
    }
    if (i < data.length) requestIdleCallback(work);
    else onComplete();
  }
  requestIdleCallback(work);
}

// ✅ 方案3：Web Worker（完全不占主线程）
const worker = new Worker(new URL('./compute.worker.js', import.meta.url));
worker.postMessage(data);
worker.onmessage = ({ data: result }) => setResult(result);
```

---

## 二、加载性能

### 资源优先级控制

```html
<!-- 预连接（减少 DNS+TCP+TLS 时间）-->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="dns-prefetch" href="//cdn.example.com">

<!-- 预加载（本页面关键资源，高优先级）-->
<link rel="preload" href="/critical.js" as="script">
<link rel="preload" href="/hero.webp" as="image">
<link rel="preload" href="/font.woff2" as="font" type="font/woff2" crossorigin>

<!-- 预取（下一页面资源，低优先级，空闲时）-->
<link rel="prefetch" href="/next-page.js">

<!-- 重要图片：提高 fetch priority -->
<img src="/hero.webp" fetchpriority="high" />
<!-- 非首屏图片：原生懒加载 -->
<img src="/below-fold.webp" loading="lazy" width="800" height="600" />
```

### 代码分割策略

```javascript
// webpack splitChunks 精细化配置
optimization: {
  splitChunks: {
    chunks: 'all',
    cacheGroups: {
      react: {
        test: /[\\/]node_modules[\\/](react|react-dom|scheduler)[\\/]/,
        name: 'react-vendor',
        priority: 50,
        reuseExistingChunk: true,
      },
      antd: {
        test: /[\\/]node_modules[\\/](antd|@ant-design|rc-)[\\/]/,
        name: 'antd-vendor',
        priority: 40,
      },
      // 避免过多小 chunk（合并 < 20KB 的包）
      commons: {
        name: 'commons',
        minChunks: 2,    // 被至少 2 个 chunk 引用
        minSize: 20_000, // 至少 20KB 才单独抽取
        priority: 10,
      },
    },
  },
  runtimeChunk: 'single', // 抽离 webpack runtime（防 contenthash 联动变化）
}

// 路由级懒加载 + 魔法注释
const routes = [
  {
    path: '/reports',
    component: React.lazy(() => import(
      /* webpackChunkName: "reports" */
      /* webpackPrefetch: true */      // 空闲预取
      './pages/Reports'
    )),
  },
];
```

### 关键 CSS 内联 + 非关键 CSS 异步

```html
<!-- 关键 CSS 内联（≤ 14KB，避免渲染阻塞）-->
<style>
  /* 仅首屏可见区域的样式 */
  body { margin: 0; font-family: system-ui; }
  .header { height: 60px; background: #fff; }
</style>

<!-- 非关键 CSS 异步加载 -->
<link rel="preload" href="/antd.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="/antd.css"></noscript>
```

### 图片优化

```typescript
// 1. WebP + AVIF（自动降级）
function Picture({ src, alt, width, height }: ImageProps) {
  const baseName = src.replace(/\.[^.]+$/, '');
  return (
    <picture>
      <source srcSet={`${baseName}.avif`} type="image/avif" />
      <source srcSet={`${baseName}.webp`} type="image/webp" />
      <img
        src={src}
        alt={alt}
        width={width}
        height={height}
        loading="lazy"
        decoding="async"
      />
    </picture>
  );
}

// 2. 响应式图片（避免加载超大图）
<img
  srcSet="image-320w.webp 320w, image-640w.webp 640w, image-1280w.webp 1280w"
  sizes="(max-width: 600px) 320px, (max-width: 1200px) 640px, 1280px"
  src="image-640w.webp"
  alt="..."
/>

// 3. 骨架屏 + 渐入（感知性能优化）
function LazyImage({ src, alt }) {
  const [loaded, setLoaded] = useState(false);
  return (
    <div className="img-wrapper">
      {!loaded && <div className="skeleton" />}
      <img
        src={src}
        alt={alt}
        onLoad={() => setLoaded(true)}
        style={{ opacity: loaded ? 1 : 0, transition: 'opacity 0.3s' }}
      />
    </div>
  );
}
```

---

## 三、运行时性能

### React 渲染优化

```typescript
// 1. memo + 精确依赖
const ExpensiveChild = React.memo(({ data, onAction }) => {
  return <HeavyList data={data} onAction={onAction} />;
}, (prev, next) => {
  // 自定义比较：只有 data.id 变化才重渲
  return prev.data.id === next.data.id;
});

// 2. useMemo 缓存计算结果
function DataGrid({ rows, filters }) {
  // ❌ 每次渲染都重新过滤
  // const filtered = rows.filter(applyFilters(filters));
  
  // ✅ 只有 rows 或 filters 变化时才重计算
  const filtered = useMemo(
    () => rows.filter(applyFilters(filters)),
    [rows, filters]
  );
  return <Table data={filtered} />;
}

// 3. useCallback 稳定事件处理函数引用
function Parent({ itemId }) {
  const handleClick = useCallback((e) => {
    // 引用稳定，Child 不会因 Parent 渲染而重渲
    doSomething(itemId, e);
  }, [itemId]);
  
  return <MemoizedChild onClick={handleClick} />;
}

// 4. React 18 并发特性
function SearchList({ data }) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState(data);
  
  function handleChange(e) {
    setQuery(e.target.value);         // 高优先级（立即响应输入）
    startTransition(() => {           // 低优先级（可被新输入打断）
      setResults(data.filter(item => item.name.includes(e.target.value)));
    });
  }
  
  return (
    <>
      <input value={query} onChange={handleChange} />
      <Suspense fallback={<Spinner />}>
        <List items={results} />
      </Suspense>
    </>
  );
}
```

### 列表性能（虚拟滚动）

```typescript
// 使用 @tanstack/virtual（生产推荐）
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ items }) {
  const parentRef = useRef<HTMLDivElement>(null);
  
  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,  // 每行估算高度
    overscan: 5,             // 上下各多渲染 5 行（防白屏）
  });
  
  return (
    <div ref={parentRef} style={{ height: '600px', overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map(vItem => (
          <div
            key={vItem.key}
            data-index={vItem.index}
            ref={virtualizer.measureElement}  // 动态高度测量
            style={{ transform: `translateY(${vItem.start}px)`, position: 'absolute', width: '100%' }}
          >
            <ListItem item={items[vItem.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## 四、内存泄漏排查

### 常见泄漏场景

```javascript
// ❌ 1. 未清理的事件监听
useEffect(() => {
  window.addEventListener('resize', handler);
  // return () => window.removeEventListener('resize', handler); // 忘记了！
}, []);

// ❌ 2. 闭包引用大对象，导致 GC 无法回收
function createHandler() {
  const largeData = new Array(100000).fill(0); // 10 万个元素
  return function handler() {
    // 只用到 largeData.length，但整个数组被闭包引用
    return largeData.length;
  };
}

// ✅ 修复：只引用需要的值
function createHandlerFixed() {
  const len = new Array(100000).fill(0).length;
  return function handler() { return len; };
}

// ❌ 3. 定时器未清理
useEffect(() => {
  const id = setInterval(() => { fetchData(); }, 1000);
  // return () => clearInterval(id); // 忘记了！
}, []);

// ❌ 4. 已卸载组件的 setState
useEffect(() => {
  let mounted = true;
  fetch('/api/data').then(r => r.json()).then(data => {
    if (mounted) setData(data); // ✅ 检查是否还挂载
  });
  return () => { mounted = false; };
}, []);

// ❌ 5. WeakMap 以外的大对象缓存无限增长
const cache = new Map(); // 永远不清理 → 泄漏
// ✅ 用 WeakMap（key 是对象，GC 后自动清理）
const cache = new WeakMap();
```

### DevTools 排查流程

```
1. Chrome DevTools → Memory 面板
2. 点击「Take heap snapshot」（初始快照 S1）
3. 执行怀疑泄漏的操作（如打开/关闭弹窗 5 次）
4. 点击「Take heap snapshot」（操作后快照 S2）
5. 在 S2 中选「Comparison」视图，对比 S1
6. 按「#Delta」降序排列，找增长最多的对象类型
7. 点击对象 → 查看「Retainers」链（谁持有这个对象）
8. 找到最终的根引用（window、全局变量、闭包）→ 修复
```

```javascript
// Performance Monitor 实时监控内存
// DevTools → Performance Monitor → 勾选 JS heap size

// 代码层面监控（Node.js）
setInterval(() => {
  const { heapUsed, heapTotal } = process.memoryUsage();
  if (heapUsed / heapTotal > 0.9) {
    console.warn('内存使用率 > 90%，可能存在泄漏');
  }
}, 5000);
```

---

## 五、性能监控

### Web Vitals 采集

```typescript
import { onCLS, onFCP, onFID, onINP, onLCP, onTTFB } from 'web-vitals';

const vitalsThresholds = {
  LCP:  { good: 2500,  poor: 4000  },
  FID:  { good: 100,   poor: 300   },
  CLS:  { good: 0.1,   poor: 0.25  },
  FCP:  { good: 1800,  poor: 3000  },
  TTFB: { good: 800,   poor: 1800  },
  INP:  { good: 200,   poor: 500   },
};

function reportVital({ name, value, rating }) {
  // rating: 'good' | 'needs-improvement' | 'poor'
  sendBeacon('/api/vitals', {
    metric: name,
    value: Math.round(name === 'CLS' ? value * 1000 : value),
    rating,
    url: location.href,
    navigationType: performance.getEntriesByType('navigation')[0]?.type,
  });
}

onLCP(reportVital);
onFID(reportVital);
onCLS(reportVital);
onFCP(reportVital);
onTTFB(reportVital);
onINP(reportVital);
```

### 自定义性能标记

```typescript
// Performance API 精确测量
function measureAsync<T>(name: string, fn: () => Promise<T>): Promise<T> {
  performance.mark(`${name}-start`);
  return fn().finally(() => {
    performance.mark(`${name}-end`);
    performance.measure(name, `${name}-start`, `${name}-end`);
    const entry = performance.getEntriesByName(name)[0];
    console.log(`[Perf] ${name}: ${entry.duration.toFixed(2)}ms`);
    // 上报
    if (entry.duration > 1000) reportSlowOperation(name, entry.duration);
  });
}

// 使用
const data = await measureAsync('fetchUserData', () => fetchUser(id));
```

### PerformanceObserver 监控长任务

```typescript
// 监控长任务（> 50ms 阻塞主线程）
const observer = new PerformanceObserver((list) => {
  list.getEntries().forEach((entry) => {
    console.warn(`Long Task: ${entry.duration.toFixed(0)}ms`, {
      startTime: entry.startTime,
      attribution: (entry as any).attribution,
    });
    // 上报到监控系统
    reportMetric('long_task', { duration: entry.duration });
  });
});
observer.observe({ entryTypes: ['longtask'] });

// 监控资源加载（检测慢接口/大资源）
const resourceObserver = new PerformanceObserver((list) => {
  list.getEntries().forEach((entry: PerformanceResourceTiming) => {
    if (entry.duration > 3000) {
      console.warn(`Slow Resource: ${entry.name} (${entry.duration.toFixed(0)}ms)`);
    }
  });
});
resourceObserver.observe({ entryTypes: ['resource'] });
```

---

## 六、面试高频题

**Q：repaint 和 reflow 的区别，如何避免？**
> reflow（回流）：元素的尺寸、位置或布局发生变化，浏览器需要重新计算几何属性，代价极高。repaint（重绘）：元素外观变化（颜色等）但不影响布局，只需重新绘制，代价较低。Composite（合成）：只影响合成层，代价最低。
> 避免：批量 DOM 操作、用 transform 代替位置属性、避免在循环中读写几何属性交替。

**Q：如何定位页面卡顿（FPS 低）？**
> 1. DevTools Performance 面板录制 → 查看 Frames 栏，找帧率骤降点  
> 2. 查看 Main 线程的红色长任务（> 50ms）  
> 3. 展开长任务 → 找最耗时的函数  
> 4. 常见原因：复杂计算在主线程、大量 DOM 操作、频繁触发 reflow

**Q：首屏优化有哪些维度？**
> 网络层：Gzip/Brotli、HTTP/2、CDN、缓存策略  
> 资源层：代码分割、Tree Shaking、图片压缩 WebP  
> 加载策略：preload 关键资源、懒加载非关键资源、骨架屏  
> 渲染层：SSR/SSG（Next.js）、关键 CSS 内联

**Q：什么情况下不该用 useMemo/useCallback？**
> 简单计算（比缓存开销本身更快）、渲染不频繁的组件、依赖项几乎每次都变（缓存失效率 100%）。过度使用反而增加内存占用和对比开销。黄金法则：先感知到性能问题，再用 Profiler 定位，最后加优化。

**Q：内存泄漏最常见的几种场景？**
> 1. 组件卸载后未清理的事件监听/定时器  
> 2. 闭包持有大对象的引用  
> 3. 全局变量/单例中无限增长的缓存 Map  
> 4. 组件卸载后仍执行异步操作的 setState  
> 5. WeakRef 没有用，导致 DOM 元素被 JS 持有无法 GC
