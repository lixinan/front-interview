# 亮点2：首屏性能从 8s 优化到 1.2s

## 一句话描述
> 主导对一个 React SPA 后台系统的全链路性能优化，LCP 从 8.2s 降低到 1.2s，FCP 从 5.1s 降低到 0.9s，Lighthouse 得分从 23 提升到 91。

---

## 背景

接手一个 3 年历史的 React + Webpack 管理后台，随着业务增长：
- 主 bundle 达到 **4.8MB（Gzip 前）**，Gzip 后仍有 1.4MB
- 所有路由全部打包进一个 chunk，首屏只用到 5% 的代码
- 没有任何缓存策略，每次部署后用户要重新下载所有文件
- 大量第三方依赖版本老旧，bundle 体积惊人

用户反馈「打开后台要等很久」，领导要求优化。

---

## 分析过程（工具链）

```bash
# 1. 用 webpack-bundle-analyzer 分析包体积
npx webpack-bundle-analyzer stats.json

# 发现：
# - moment.js 占 231KB（只用了格式化功能）
# - echarts 完整包 800KB（只用了折线图）
# - antd 完整包（应该按需引入）
# - lodash 完整包（应该用 lodash-es）

# 2. Chrome DevTools Performance 面板
# - 主线程 JS 执行时间 4.2s（Long Tasks 多）
# - 网络瀑布图：JS 文件串行加载

# 3. Lighthouse 报告
# - LCP: 8.2s（图片未优化、关键资源阻塞）
# - TBT: 3800ms（主线程长任务）
# - CLS: 0.35（布局不稳定，图片无尺寸）
```

---

## 优化方案（分层次）

### 第一层：资源体积优化

```javascript
// 1. 替换 moment.js → dayjs（同 API，体积 1/10）
// Before: 231KB  After: 7KB
import dayjs from 'dayjs';
// webpack 同时配置 IgnorePlugin 禁止打包所有语言包
new webpack.IgnorePlugin({ resourceRegExp: /^\.\/locale$/, contextRegExp: /moment$/ })

// 2. echarts 按需引入
// Before: 800KB  After: 150KB（只引入用到的图表）
import * as echarts from 'echarts/core';
import { LineChart, BarChart } from 'echarts/charts';
import { GridComponent, TooltipComponent, LegendComponent } from 'echarts/components';
import { CanvasRenderer } from 'echarts/renderers';
echarts.use([LineChart, BarChart, GridComponent, TooltipComponent, LegendComponent, CanvasRenderer]);

// 3. lodash → lodash-es + babel-plugin-lodash
// Before: import _ from 'lodash' → 540KB
// After: import { debounce } from 'lodash-es' → Tree Shaking → 仅 2KB

// 4. antd 按需引入（antd v5 默认支持 Tree Shaking，v4 需要 babel-plugin-import）
```

### 第二层：代码分割

```javascript
// webpack.config.js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        // 框架级：react + react-dom（不常变，长期缓存）
        framework: {
          test: /[\\/]node_modules[\\/](react|react-dom)[\\/]/,
          name: 'framework',
          priority: 40,
        },
        // UI 库：antd（偶尔升级）
        antd: {
          test: /[\\/]node_modules[\\/]antd[\\/]/,
          name: 'antd',
          priority: 30,
        },
        // 图表库（体积大，独立 chunk）
        charts: {
          test: /[\\/]node_modules[\\/]echarts[\\/]/,
          name: 'charts',
          priority: 20,
        },
        // 其余 node_modules
        vendors: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          priority: 10,
        }
      }
    },
    runtimeChunk: 'single', // 提取 webpack 运行时代码，防止 contenthash 变化
  }
};

// 路由级懒加载（删掉所有 import at top，改为动态 import）
const routes = [
  {
    path: '/dashboard',
    component: React.lazy(() => import(
      /* webpackChunkName: "dashboard" */
      /* webpackPrefetch: true */ // 空闲时预取
      './pages/Dashboard'
    )),
  },
  {
    path: '/users',
    component: React.lazy(() => import(
      /* webpackChunkName: "users" */
      './pages/Users'
    )),
  },
];

// 组件级懒加载（大组件、弹窗等）
const HeavyModal = React.lazy(() => import('./components/HeavyModal'));
```

### 第三层：缓存策略

```nginx
# nginx.conf
# HTML：不缓存（保证获取最新版本）
location ~* \.html$ {
    add_header Cache-Control "no-cache, no-store, must-revalidate";
}

# JS/CSS（带 contenthash）：强缓存一年
location ~* \.(js|css)$ {
    add_header Cache-Control "public, max-age=31536000, immutable";
}

# 图片：缓存 30 天
location ~* \.(png|jpg|jpeg|webp|svg|ico)$ {
    add_header Cache-Control "public, max-age=2592000";
}

# 开启 Gzip / Brotli
gzip on;
gzip_types text/plain text/css application/javascript application/json;
gzip_min_length 1024;
gzip_comp_level 6;

brotli on;
brotli_types text/html text/css application/javascript;
```

### 第四层：加载策略优化

```html
<!-- index.html -->
<!-- 1. 预连接（减少 DNS + TCP 时间）-->
<link rel="preconnect" href="https://api.company.com">
<link rel="dns-prefetch" href="//cdn.company.com">

<!-- 2. 预加载关键资源（字体、首屏图片）-->
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/framework.abc123.js" as="script">

<!-- 3. 关键 CSS 内联（避免渲染阻塞）-->
<style>/* 首屏必要的骨架样式，约 2KB */</style>

<!-- 4. 非关键 CSS 异步加载 -->
<link rel="preload" href="/antd.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
```

```javascript
// 5. 图片优化：WebP + 响应式 + 懒加载
function OptimizedImage({ src, alt, width, height }) {
  return (
    <picture>
      <source srcSet={`${src}.webp`} type="image/webp" />
      <img
        src={src}
        alt={alt}
        width={width}  // 防止 CLS
        height={height}
        loading="lazy"
        decoding="async"
      />
    </picture>
  );
}
```

### 第五层：运行时优化（解决 Long Tasks）

```javascript
// 问题：表格数据处理逻辑在主线程执行，阻塞渲染
// 解决：移到 Web Worker

// dataWorker.js
self.onmessage = function({ data: { type, payload } }) {
  switch (type) {
    case 'PROCESS_TABLE_DATA':
      const result = processLargeDataSet(payload); // 复杂计算
      self.postMessage({ type: 'RESULT', payload: result });
      break;
  }
};

// 使用
const worker = new Worker(new URL('./dataWorker.js', import.meta.url));
worker.postMessage({ type: 'PROCESS_TABLE_DATA', payload: rawData });
worker.onmessage = ({ data }) => setTableData(data.payload);

// React 18 并发特性：低优先级更新不阻塞输入
import { startTransition } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  
  function handleSearch(e) {
    setQuery(e.target.value); // 高优先级：立即更新输入框
    startTransition(() => {
      setResults(filterData(data, e.target.value)); // 低优先级：可被打断
    });
  }
}
```

---

## 优化结果

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| Bundle 大小（Gzip）| 1,400KB | 210KB | **85%↓** |
| FCP | 5.1s | 0.9s | **82%↓** |
| LCP | 8.2s | 1.2s | **85%↓** |
| TBT | 3,800ms | 180ms | **95%↓** |
| CLS | 0.35 | 0.02 | **94%↓** |
| Lighthouse | 23 | 91 | **+68分** |
| 首屏 JS 下载量 | 1,400KB | 180KB | **87%↓** |
| 二次访问（有缓存）| 8.2s | **0.3s** | **96%↓** |

---

## 面试追问准备

**Q：bundle 分析后发现问题，但改动量很大，怎么控制风险？**
> 分批推进，每次改动一个维度后单独测量效果。先做无风险的（替换 moment→dayjs、开启 Gzip），再做有风险的（代码分割、懒加载），每步都有 Lighthouse 数据对比。

**Q：路由懒加载会不会影响用户体验（加载空白）？**
> 配合 Suspense 骨架屏解决视觉空白。对频繁跳转的页面加 `webpackPrefetch: true`，在空闲时预取，基本感知不到加载延迟。

**Q：二次访问 0.3s 是怎么做到的？**
> contenthash 保证文件名不变时浏览器直接用本地缓存（不发请求）。配合 HTTP 的 `Cache-Control: immutable` 指令，连验证请求都省了。
