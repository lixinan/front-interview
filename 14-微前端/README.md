# 微前端知识体系与面试题

## 一、微前端概念

```
微前端：将前端应用拆分为独立的、可独立开发/测试/部署的子应用，
        通过主应用（基座）统一管理和集成。

解决的问题：
  - 巨石应用难以维护（代码量大、依赖混乱）
  - 多团队协作（技术栈不统一）
  - 独立部署（某功能上线不影响整体）

核心挑战：
  1. 应用隔离（JS 沙箱、CSS 隔离）
  2. 应用通信
  3. 路由管理
  4. 性能（重复加载公共依赖）
  5. 全局状态共享
```

---

## 二、qiankun

```javascript
// 主应用（基座）
import { registerMicroApps, start } from 'qiankun';

registerMicroApps([
  {
    name: 'react-app',
    entry: '//localhost:3001',    // 子应用入口
    container: '#container',      // 渲染容器
    activeRule: '/react',         // 激活路径
    props: { globalState, dispatch } // 传递给子应用的数据
  },
  {
    name: 'vue-app',
    entry: '//localhost:3002',
    container: '#container',
    activeRule: '/vue',
  }
]);

// 生命周期钩子
registerMicroApps([...], {
  beforeLoad: app => console.log('before load', app.name),
  beforeMount: app => console.log('before mount', app.name),
  afterMount: app => console.log('after mount', app.name),
  afterUnmount: app => console.log('after unmount', app.name),
});

start({
  prefetch: true,       // 预加载子应用
  sandbox: {
    strictStyleIsolation: true, // Shadow DOM 样式隔离
    // 或
    experimentalStyleIsolation: true, // 选择器添加 [data-qiankun="xxx"] 前缀
  }
});

// 全局状态管理
import { initGlobalState } from 'qiankun';
const actions = initGlobalState({ user: null, theme: 'light' });

actions.onGlobalStateChange((state, prev) => {
  console.log('state changed:', state, prev);
}, true); // true = 立即执行一次

actions.setGlobalState({ user: { id: 1, name: 'Alice' } });
```

```javascript
// 子应用（React）
// 1. 导出生命周期函数
export async function bootstrap() {
  console.log('react-app bootstrapped');
}

export async function mount(props) {
  const { container, globalState } = props;
  // 子应用内部可以监听主应用状态
  globalState?.onGlobalStateChange((state) => {
    store.dispatch(updateUser(state.user));
  });
  
  ReactDOM.render(
    <App />,
    container ? container.querySelector('#root') : document.querySelector('#root')
  );
}

export async function unmount(props) {
  const { container } = props;
  ReactDOM.unmountComponentAtNode(
    container ? container.querySelector('#root') : document.querySelector('#root')
  );
}

// 2. 配置 webpack（允许跨域、UMD 格式）
// webpack.config.js
module.exports = {
  output: {
    library: 'react-app',
    libraryTarget: 'umd',
    jsonpFunction: `webpackJsonp_react-app`,
    publicPath: 'http://localhost:3001/', // 子应用资源的绝对路径
  },
  devServer: {
    headers: { 'Access-Control-Allow-Origin': '*' }, // 允许主应用跨域加载
  }
};
```

---

## 三、Module Federation（Webpack 5）

```javascript
// 与 qiankun 的根本区别：
// qiankun：运行时加载完整子应用（HTML entry）
// Module Federation：构建时/运行时共享模块（更细粒度）

// 远程应用（Remote）webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'remoteApp',
      filename: 'remoteEntry.js', // 对外暴露的入口文件
      exposes: {
        './Button': './src/components/Button',
        './utils': './src/utils/index',
      },
      shared: {
        react: { singleton: true, requiredVersion: '^18.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^18.0.0' },
      }
    })
  ]
};

// 主应用（Host）webpack.config.js
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'hostApp',
      remotes: {
        remoteApp: 'remoteApp@http://localhost:3001/remoteEntry.js'
      },
      shared: {
        react: { singleton: true },
        'react-dom': { singleton: true },
      }
    })
  ]
};

// 主应用中使用远程组件
const RemoteButton = React.lazy(() => import('remoteApp/Button'));

function App() {
  return (
    <Suspense fallback="Loading...">
      <RemoteButton>Click me</RemoteButton>
    </Suspense>
  );
}
```

---

## 四、JS 沙箱原理

```javascript
// qiankun 中的 JS 沙箱实现思路

// 1. 快照沙箱（SnapshotSandbox）：适用于不支持 Proxy 的环境
class SnapshotSandbox {
  constructor(name) {
    this.name = name;
    this.proxy = window; // 直接操作 window（不够安全）
    this.windowSnapshot = {};
    this.modifyPropsMap = {};
  }
  
  active() {
    // 保存当前 window 状态快照
    this.windowSnapshot = {};
    for (const prop in window) {
      this.windowSnapshot[prop] = window[prop];
    }
    // 恢复上次子应用修改的属性
    Object.keys(this.modifyPropsMap).forEach(prop => {
      window[prop] = this.modifyPropsMap[prop];
    });
  }
  
  inactive() {
    this.modifyPropsMap = {};
    // 记录子应用修改的属性，恢复原始值
    for (const prop in window) {
      if (window[prop] !== this.windowSnapshot[prop]) {
        this.modifyPropsMap[prop] = window[prop];
        window[prop] = this.windowSnapshot[prop];
      }
    }
  }
}

// 2. Proxy 沙箱（ProxySandbox）：更安全，多个子应用同时运行
class ProxySandbox {
  constructor(name) {
    this.name = name;
    this.running = false;
    const fakeWindow = {};
    
    this.proxy = new Proxy(fakeWindow, {
      get(target, prop) {
        // 从 fakeWindow 查找，找不到从真实 window 查找
        return prop in target ? target[prop] : window[prop];
      },
      set(target, prop, value) {
        if (!this.running) return true;
        target[prop] = value; // 修改 fakeWindow，不污染全局 window
        return true;
      }
    });
  }
  
  active() { this.running = true; }
  inactive() { this.running = false; }
}
```

---

## 五、CSS 隔离方案

```javascript
// 方案1：Shadow DOM（严格隔离）
// qiankun strictStyleIsolation: true
// 原理：将子应用渲染在 Shadow DOM 中，样式完全隔离
// 缺点：弹窗/modal 等挂载到 body 的组件样式失效

// 方案2：动态添加作用域前缀（Scoped CSS）
// qiankun experimentalStyleIsolation: true
// 原理：给子应用的 CSS 选择器添加 [data-qiankun="react-app"] 前缀
// .button → [data-qiankun="react-app"] .button
// 缺点：不完全隔离，性能影响

// 方案3：CSS Modules（构建时）
// 每个模块的类名添加唯一哈希
// .button → .button_abc123

// 方案4：BEM 命名约定 + 子应用前缀
// .react-app-header { ... }
// .vue-app-button { ... }

// 方案5：CSS-in-JS（样式与组件绑定）
```

---

## 六、子应用通信方案

```javascript
// 方案1：props（父传子，qiankun 内置）
registerMicroApps([{
  name: 'sub-app',
  props: { userInfo, onNavigate }
}]);

// 方案2：CustomEvent（浏览器原生）
// 主应用发布
window.dispatchEvent(new CustomEvent('user:login', { 
  detail: { user: { id: 1, name: 'Alice' } } 
}));
// 子应用订阅
window.addEventListener('user:login', (e) => {
  console.log(e.detail.user);
});

// 方案3：qiankun initGlobalState（见上面代码）

// 方案4：共享存储（localStorage/sessionStorage）
// 简单但有安全风险

// 方案5：URL 参数（跨应用路由传参）

// 方案6：独立的状态管理服务
// 主应用暴露共享 store，子应用通过 props 接入
```

---

## 面试题

### Q1：微前端解决什么问题，有什么缺点？

**答：**

> **解决的问题**：
> 1. 巨石应用的维护成本高（技术债积累、发布耦合）
> 2. 多团队协作时技术栈统一的强制约束
> 3. 不同业务模块需要独立部署和版本管理
> 4. 历史遗留系统的渐进式迁移（旧系统嵌入新系统，逐步替换）

> **缺点**：
> 1. **性能开销**：多个框架实例同时运行（如同时有 React 和 Vue），内存占用增加
> 2. **复杂度增加**：沙箱机制、CSS 隔离、路由协调，调试困难
> 3. **公共依赖重复加载**：每个子应用都打包了 React（需要通过 shared 配置优化）
> 4. **跨应用通信复杂**：状态同步、事件总线管理成本高
> 5. **SEO 不友好**：子应用动态加载，爬虫难以抓取

> **我的建议**：微前端不是银弹，只有当应用规模足够大、团队足够多时才值得引入。中小团队用好 Monorepo 同样能解决代码复用问题。

---

### Q2：qiankun 的 JS 沙箱是如何实现的？

**答：**

> qiankun 有两种沙箱实现：

> **快照沙箱**：在子应用激活时保存当前 window 所有属性的快照，卸载时将 window 恢复到快照状态，并记录差异。缺点是需要遍历整个 window，性能差，且多个子应用同时运行时会冲突（它们共享同一个 window）。

> **Proxy 沙箱（推荐）**：用 Proxy 创建一个 fakeWindow，子应用所有对 window 的读写都通过这个代理，写操作只修改 fakeWindow 而不影响真实 window。读操作先查 fakeWindow，找不到再查真实 window。多个子应用有各自独立的 fakeWindow，互不影响。

---

### Q3：微前端与 Module Federation 的区别？

**答：**

> 两者解决的问题不同：

> **微前端（qiankun 等）**：应用粒度的隔离和组合，关注点是**应用间的独立性**（独立开发、独立部署、独立技术栈）。子应用是完整的应用，有自己的路由、状态管理。

> **Module Federation（Webpack 5）**：模块粒度的共享，关注点是**跨应用的代码复用**。可以把一个应用的某个组件/工具函数暴露给其他应用直接使用，共享依赖（如两个应用共享同一份 React 实例），减少重复打包。

> **结合使用**：可以用 qiankun 做应用级别的集成（路由、生命周期管理），用 Module Federation 做细粒度的模块共享（UI 组件库、工具函数）。
