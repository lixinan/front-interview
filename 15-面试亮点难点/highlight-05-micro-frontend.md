# 亮点5：微前端架构落地与遗留系统迁移

## 一句话描述
> 主导将一个 500+ 页面的 jQuery 遗留系统通过 qiankun 微前端架构以"渐进式迁移"方式现代化，在不影响业务的前提下，历时 6 个月将核心模块全部迁移到 React，同时攻克了 CSS 污染、JS 沙箱逃逸、多实例冲突等关键技术难题。

---

## 背景

公司有一个运行了 7 年的 jQuery + JSP 管理后台，约 500+ 页面，面临的问题：
1. 所有代码在一个 Git 仓库，任何改动都要全量发布，风险极高
2. jQuery 已找不到愿意做的工程师，招聘困难
3. 有新功能需求，新员工不愿意在老系统上写代码
4. 推翻重写风险太大（业务不能停、历史数据太多、时间不够）

决策：用微前端渐进式替换，新功能用 React 写，逐步替换老页面，两套系统用户感知不到切换。

---

## 技术方案设计

### 架构选型

```
主应用（Shell）：老 jQuery 系统，负责路由分发和菜单
  │
  ├─ 老页面：/legacy/* → jQuery 原生渲染
  └─ 新微应用：/app/* → qiankun 加载 React 子应用
              ├─ app-user：用户管理模块（React 18）
              ├─ app-order：订单管理模块（React 18）
              └─ app-report：报表中心（React 18 + ECharts）
```

选 qiankun 而不选 Module Federation 的原因：
- 老主应用没有 webpack 5，无法用 MF
- qiankun 对主应用侵入性小（只需在老系统加几行 JS）
- qiankun 的 JS 沙箱和 CSS 隔离是现成的

### 主应用接入（老 jQuery 代码，改动最小化）

```javascript
// 在 jQuery 主应用中新增，其余代码不动
import { registerMicroApps, start } from 'qiankun';

registerMicroApps([
  {
    name: 'app-user',
    entry: process.env.NODE_ENV === 'production'
      ? 'https://cdn.company.com/app-user/'  // 生产：CDN
      : '//localhost:3001',                   // 开发：本地
    container: '#micro-app-container',
    activeRule: '/app/user',
    props: {
      // 将老系统的登录态传给子应用
      getToken: () => window.__LEGACY_TOKEN__,
      // 共享枚举/权限数据（避免重复请求）
      globalData: window.__GLOBAL_CONFIG__,
    },
  },
  {
    name: 'app-order',
    entry: '//localhost:3002',
    container: '#micro-app-container',
    activeRule: '/app/order',
    props: { getToken: () => window.__LEGACY_TOKEN__ },
  },
]);

// 全局钩子：子应用加载前后的 loading 控制
addGlobalUncaughtErrorHandler(event => {
  console.error('子应用错误:', event);
  showErrorPage('子应用加载失败，请刷新重试');
});

start({
  sandbox: { strictStyleIsolation: false, experimentalStyleIsolation: true },
  prefetch: 'all', // 空闲时预加载所有子应用
});
```

### 子应用配置（React + Webpack）

```javascript
// app-user/src/index.tsx
import ReactDOM from 'react-dom/client';
import App from './App';

let root: ReactDOM.Root | null = null;

// 独立运行时（npm run dev 直接看效果）
if (!window.__POWERED_BY_QIANKUN__) {
  root = ReactDOM.createRoot(document.getElementById('root')!);
  root.render(<App token={null} />);
}

// qiankun 生命周期
export async function bootstrap() {
  console.log('[app-user] bootstrap');
}

export async function mount(props: any) {
  const { container, getToken } = props;
  const dom = container.querySelector('#app-user-root') || document.getElementById('root');
  root = ReactDOM.createRoot(dom!);
  root.render(<App token={getToken()} />);
}

export async function unmount() {
  root?.unmount();
  root = null;
}

// webpack.config.js 关键配置
module.exports = {
  output: {
    library: 'app-user',
    libraryTarget: 'umd',               // qiankun 要求
    jsonpFunction: 'webpackJsonpAppUser', // webpack 4 避免多实例冲突
    publicPath: process.env.NODE_ENV === 'production'
      ? 'https://cdn.company.com/app-user/'
      : '//localhost:3001/',
  },
  devServer: {
    port: 3001,
    headers: { 'Access-Control-Allow-Origin': '*' }, // 允许主应用跨域加载
  },
};
```

---

## 核心难点

### 难点1：CSS 污染（子应用样式泄漏到全局）

**问题**：子应用 React 组件的 CSS 会影响老 jQuery 页面的样式（全局 `.ant-modal` 等）

**解法**：qiankun experimentalStyleIsolation 给所有 CSS 选择器加前缀，配合子应用根节点命名：
```css
/* qiankun 自动转换为 */
div[data-qiankun="app-user"] .ant-btn { ... }
```
对于不能自动处理的情况（动态插入的 DOM，如 Modal portal），手动指定 getPopupContainer：
```tsx
// antd 组件全局配置：弹窗挂载到子应用容器内（而不是 body）
<ConfigProvider getPopupContainer={() => document.getElementById('app-user-root') ?? document.body}>
  <App />
</ConfigProvider>
```

### 难点2：JS 沙箱逃逸（某些第三方库污染全局）

**问题**：子应用中的 ECharts resize 监听器在 unmount 后没有清除，导致内存泄漏和报错

**核心原因**：qiankun 的 ProxySandbox 能拦截 `window.xxx = yyy`，但对 `addEventListener` 添加的事件监听无能为力

```javascript
// 解法：在 unmount 中统一清理
const cleanups: (() => void)[] = [];

export async function mount(props) {
  // 每次添加全局监听时，同时记录清理函数
  const handler = () => resizeChart();
  window.addEventListener('resize', handler);
  cleanups.push(() => window.removeEventListener('resize', handler));
  
  // ...
}

export async function unmount() {
  cleanups.forEach(fn => fn()); // 统一清理
  cleanups.length = 0;
  root?.unmount();
}
```

### 难点3：多实例冲突（主子应用都用 antd，版本不同）

**问题**：主应用用 antd v4，子应用用 antd v5，两套 CSS 变量冲突

**解法**：antd v5 的 CSS-in-JS 通过 `StyleProvider` 指定挂载位置，配合 hash 前缀隔离：
```tsx
import { StyleProvider } from '@ant-design/cssinjs';

root.render(
  <StyleProvider
    container={document.getElementById('app-user-root')!}
    hashPriority="high"  // 提高特异性，避免被 v4 样式覆盖
  >
    <App />
  </StyleProvider>
);
```

### 难点4：登录态共享（老系统 Cookie，新系统 Token）

```typescript
// 统一认证适配层
// 子应用通过 props.getToken() 获取 token，不关心来源
// 主应用里 getToken 的实现可以是读 Cookie / localStorage / 发请求换新 token

// 主应用
props: {
  getToken: () => {
    // 老系统是 Cookie HttpOnly，无法直接读
    // 方案：老系统后端提供一个 /api/token 接口，子应用首次挂载时换取 JWT
    return sessionStorage.getItem('micro_app_token');
  },
  refreshToken: async () => {
    const res = await fetch('/api/token/refresh');
    const { token } = await res.json();
    sessionStorage.setItem('micro_app_token', token);
    return token;
  },
}
```

---

## 迁移策略（渐进式，不停服）

```
Phase 1（1个月）：搭架子
  - 主应用接入 qiankun，先不迁移任何页面
  - 验证 CSS 隔离、JS 沙箱、登录态共享
  - 灰度 10% 用户验证稳定性

Phase 2（3个月）：迁移高频页面
  - 按访问量排序，优先迁移 Top 20 页面到新子应用
  - 每个模块独立团队负责，并行开发
  - 老页面保留作为降级（新功能出问题可以临时切回）

Phase 3（2个月）：收尾
  - 剩余低频页面迁移
  - 逐步下线老 jQuery 代码
  - 完善监控（子应用错误上报独立标记）
```

---

## 结果

| 指标 | 迁移前 | 迁移后 |
|------|--------|--------|
| 发布风险 | 全量发布，回滚一次宕机 20 分钟 | 模块独立发布，互不影响 |
| 新功能开发效率 | 招不到人 / 不愿做 | React 正常招聘，效率提升 3x |
| 核心模块构建时间 | 全量 12 分钟 | 单模块 45 秒 |
| 用户无感切换 | — | ✅ 0 投诉，用户感知不到迁移 |
| 遗留代码占比 | 100% | 6 个月后降至 20% |

---

## 面试追问

**Q：为什么不直接重写？**
> 系统上有大量历史积累的业务逻辑和配置数据，完全重写需要 1-2 年，这期间业务需求不等人。微前端方案让新老并行，边迁移边交付新需求，风险可控。

**Q：qiankun 的 CSS 隔离有什么缺点？**
> `experimentalStyleIsolation` 通过属性选择器提高特异性，但不是真正的隔离。对于动态插入到 body 的弹窗（Modal/Tooltip portal）不生效，必须手动 `getPopupContainer`。真正的隔离要用 Shadow DOM，但 Shadow DOM 与 antd 的部分功能不兼容。

**Q：多个子应用之间怎么通信？**
> 尽量避免跨子应用通信（这本身是架构问题）。必要时用 qiankun 的 `initGlobalState`，或者通过 URL query params，或者主应用作为中间人转发（pub/sub 模式）。
