# 22 - Web 前沿技术

> WebAssembly、Web Components、PWA 核心知识点与实战。

---

## 一、WebAssembly（Wasm）

### 是什么

WebAssembly 是一种低级的类汇编语言，运行在浏览器沙箱中，可以达到接近原生的执行速度。它不是 JavaScript 的替代品，而是**性能补充**。

```
使用场景
├─ 图像/视频处理（ffmpeg.wasm）
├─ 音频处理（Web Audio + DSP）
├─ 游戏引擎（Unity、Unreal 导出 Wasm）
├─ 密码学（非对称加密、哈希）
├─ 大数据计算（科学计算、ML 推理）
└─ 移植现有 C/C++/Rust 库到 Web
```

### Rust → WebAssembly（wasm-pack）

```rust
// src/lib.rs（Rust 代码）
use wasm_bindgen::prelude::*;

// 暴露给 JS 的函数
#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u64 {
    if n <= 1 { return n as u64; }
    let mut a = 0u64;
    let mut b = 1u64;
    for _ in 2..=n {
        let c = a + b;
        a = b;
        b = c;
    }
    b
}

// 处理图像（灰度化）
#[wasm_bindgen]
pub fn grayscale(data: &mut [u8]) {
    for chunk in data.chunks_mut(4) {
        let gray = (chunk[0] as u32 * 299 + chunk[1] as u32 * 587 + chunk[2] as u32 * 114) / 1000;
        chunk[0] = gray as u8;
        chunk[1] = gray as u8;
        chunk[2] = gray as u8;
        // chunk[3] 是 alpha，保持不变
    }
}
```

```bash
# 编译为 Wasm
wasm-pack build --target web
```

```typescript
// 在 JavaScript 中使用
import init, { fibonacci, grayscale } from './pkg/my_wasm.js';

async function main() {
  await init(); // 初始化 Wasm 模块
  
  // 1. 纯计算：比 JS 快很多（斐波那契大数）
  console.log(fibonacci(40)); // 比 JS 快 10x+
  
  // 2. 图像处理（零拷贝操作 ImageData）
  const canvas = document.querySelector('canvas')!;
  const ctx = canvas.getContext('2d')!;
  const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
  
  // 将 ImageData 的 Uint8ClampedArray 传给 Wasm（共享内存）
  grayscale(imageData.data);
  ctx.putImageData(imageData, 0, 0);
}
```

### 与 JS 的性能对比

```typescript
// 性能测试：大数 Fibonacci
function fibJS(n: number): number {
  if (n <= 1) return n;
  let a = 0, b = 1;
  for (let i = 2; i <= n; i++) { [a, b] = [b, a + b]; }
  return b;
}

// 测试
const N = 1_000_000;
console.time('JS');
for (let i = 0; i < N; i++) fibJS(40);
console.timeEnd('JS'); // 约 1200ms

console.time('Wasm');
for (let i = 0; i < N; i++) fibonacci(40); // Wasm 函数
console.timeEnd('Wasm'); // 约 80ms（快约 15x）
```

### ffmpeg.wasm 实战（视频处理）

```typescript
import { FFmpeg } from '@ffmpeg/ffmpeg';
import { fetchFile, toBlobURL } from '@ffmpeg/util';

const ffmpeg = new FFmpeg();

async function convertToMp4(file: File): Promise<Blob> {
  // 加载 Wasm（Multi-thread 版本需要 SharedArrayBuffer，需要设置 COOP/COEP 头）
  await ffmpeg.load({
    coreURL: await toBlobURL('/ffmpeg-core.js', 'text/javascript'),
    wasmURL: await toBlobURL('/ffmpeg-core.wasm', 'application/wasm'),
  });
  
  ffmpeg.on('progress', ({ progress }) => {
    console.log(`转码进度: ${(progress * 100).toFixed(0)}%`);
  });
  
  await ffmpeg.writeFile('input.avi', await fetchFile(file));
  await ffmpeg.exec(['-i', 'input.avi', '-c:v', 'libx264', '-preset', 'fast', 'output.mp4']);
  
  const data = await ffmpeg.readFile('output.mp4');
  return new Blob([data], { type: 'video/mp4' });
}
```

---

## 二、Web Components

### 三项核心技术

```
Web Components
├─ Custom Elements：自定义 HTML 标签（<my-button>）
├─ Shadow DOM：样式和 DOM 隔离
└─ HTML Templates：可复用的 HTML 片段（<template>）
```

### 完整实现示例

```typescript
// 自定义 Alert 组件（不依赖任何框架）
class MyAlert extends HTMLElement {
  private shadow: ShadowRoot;
  
  // 声明需要监听的属性（类似 React props）
  static get observedAttributes() {
    return ['type', 'message', 'closable'];
  }
  
  constructor() {
    super();
    // 创建 Shadow DOM（closed: JS 无法从外部访问 shadowRoot）
    this.shadow = this.attachShadow({ mode: 'open' });
  }
  
  // 类似 componentDidMount
  connectedCallback() {
    this.render();
    this.shadow.querySelector('.close-btn')?.addEventListener('click', () => {
      this.dispatchEvent(new CustomEvent('close', { bubbles: true, composed: true }));
      this.remove();
    });
  }
  
  // 属性变化时重新渲染
  attributeChangedCallback() {
    if (this.isConnected) this.render();
  }
  
  private render() {
    const type = this.getAttribute('type') ?? 'info';
    const message = this.getAttribute('message') ?? '';
    const closable = this.hasAttribute('closable');
    
    const colorMap: Record<string, string> = {
      info: '#1890ff', success: '#52c41a', warning: '#faad14', error: '#ff4d4f',
    };
    
    // Shadow DOM 内的样式完全隔离（不会污染全局，也不受全局污染）
    this.shadow.innerHTML = `
      <style>
        :host {                          /* :host 指向组件本身 */
          display: flex;
          align-items: center;
          padding: 12px 16px;
          border-radius: 6px;
          border: 1px solid ${colorMap[type]}33;
          background: ${colorMap[type]}11;
          font-family: system-ui, sans-serif;
        }
        .message { flex: 1; color: #333; font-size: 14px; }
        .close-btn { cursor: pointer; color: #999; margin-left: 8px; }
        .close-btn:hover { color: #333; }
        /* CSS 自定义属性可以穿透 Shadow DOM */
        :host { --alert-radius: var(--global-radius, 6px); }
      </style>
      <span class="message">${message}</span>
      ${closable ? '<span class="close-btn">✕</span>' : ''}
    `;
  }
}

// 注册自定义元素（必须包含连字符）
customElements.define('my-alert', MyAlert);
```

```html
<!-- 使用（任何框架或纯 HTML 均可）-->
<my-alert type="success" message="操作成功！" closable></my-alert>

<script>
  document.querySelector('my-alert').addEventListener('close', () => {
    console.log('Alert closed');
  });
</script>
```

### 在 React 中使用 Web Components

```typescript
// React 19 之前，需要处理属性/事件兼容性
function AlertWrapper({ type, message, onClose }) {
  const ref = useRef<HTMLElement>(null);
  
  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    
    const handler = () => onClose?.();
    el.addEventListener('close', handler);
    return () => el.removeEventListener('close', handler);
  }, [onClose]);
  
  return <my-alert ref={ref} type={type} message={message} closable />;
}

// TypeScript 声明（避免 "Property does not exist on JSX" 错误）
declare global {
  namespace JSX {
    interface IntrinsicElements {
      'my-alert': React.DetailedHTMLProps<React.HTMLAttributes<HTMLElement>, HTMLElement> & {
        type?: 'info' | 'success' | 'warning' | 'error';
        message?: string;
        closable?: boolean;
      };
    }
  }
}
```

### Lit 框架（Web Components 开发框架）

```typescript
import { LitElement, html, css } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';

@customElement('lit-counter')
class LitCounter extends LitElement {
  // 样式（自动应用到 Shadow DOM）
  static styles = css`
    :host { display: inline-flex; align-items: center; gap: 8px; }
    button { padding: 4px 12px; cursor: pointer; }
    span { min-width: 24px; text-align: center; }
  `;
  
  @property({ type: Number }) initial = 0; // 外部属性
  @state() private count = 0;              // 内部状态
  
  connectedCallback() {
    super.connectedCallback();
    this.count = this.initial;
  }
  
  render() {
    return html`
      <button @click=${() => this.count--}>-</button>
      <span>${this.count}</span>
      <button @click=${() => this.count++}>+</button>
    `;
  }
}
```

---

## 三、PWA（Progressive Web App）

### 核心特性

```
PWA = Web 技术实现"类 App"体验
├─ 可安装（Add to Home Screen）
├─ 离线可用（Service Worker 缓存）
├─ 推送通知（Web Push API）
├─ 背景同步（Background Sync）
└─ 快速加载（缓存策略）
```

### Service Worker 完整实现

```typescript
// sw.ts（Service Worker 文件）
const CACHE_VERSION = 'v2';
const STATIC_CACHE = `static-${CACHE_VERSION}`;
const DYNAMIC_CACHE = `dynamic-${CACHE_VERSION}`;

// 需要预缓存的静态资源
const PRECACHE_URLS = [
  '/',
  '/index.html',
  '/app.js',
  '/app.css',
  '/offline.html', // 离线降级页面
];

// 安装阶段：预缓存关键资源
self.addEventListener('install', (event: ExtendableEvent) => {
  event.waitUntil(
    caches.open(STATIC_CACHE)
      .then(cache => cache.addAll(PRECACHE_URLS))
      .then(() => (self as ServiceWorkerGlobalScope).skipWaiting()) // 立即激活
  );
});

// 激活阶段：清理旧版本缓存
self.addEventListener('activate', (event: ExtendableEvent) => {
  event.waitUntil(
    caches.keys().then(keys =>
      Promise.all(
        keys
          .filter(key => key !== STATIC_CACHE && key !== DYNAMIC_CACHE)
          .map(key => caches.delete(key))
      )
    ).then(() => (self as ServiceWorkerGlobalScope).clients.claim())
  );
});

// 拦截请求：缓存策略
self.addEventListener('fetch', (event: FetchEvent) => {
  const url = new URL(event.request.url);
  
  // 策略1：Cache First（静态资源）
  if (url.pathname.match(/\.(js|css|png|webp|woff2)$/)) {
    event.respondWith(cacheFirst(event.request));
    return;
  }
  
  // 策略2：Network First（API 请求）
  if (url.pathname.startsWith('/api/')) {
    event.respondWith(networkFirst(event.request));
    return;
  }
  
  // 策略3：Stale While Revalidate（页面）
  event.respondWith(staleWhileRevalidate(event.request));
});

async function cacheFirst(request: Request): Promise<Response> {
  const cached = await caches.match(request);
  if (cached) return cached;
  const response = await fetch(request);
  const cache = await caches.open(STATIC_CACHE);
  cache.put(request, response.clone());
  return response;
}

async function networkFirst(request: Request): Promise<Response> {
  try {
    const response = await fetch(request);
    const cache = await caches.open(DYNAMIC_CACHE);
    cache.put(request, response.clone());
    return response;
  } catch {
    const cached = await caches.match(request);
    return cached ?? caches.match('/offline.html') as Promise<Response>;
  }
}

async function staleWhileRevalidate(request: Request): Promise<Response> {
  const cached = await caches.match(request);
  const fetchPromise = fetch(request).then(response => {
    caches.open(DYNAMIC_CACHE).then(cache => cache.put(request, response.clone()));
    return response;
  });
  return cached ?? fetchPromise; // 有缓存立即返回，同时后台更新
}
```

### 注册 Service Worker

```typescript
// main.tsx（应用入口）
async function registerServiceWorker() {
  if (!('serviceWorker' in navigator)) return;
  
  try {
    const registration = await navigator.serviceWorker.register('/sw.js', {
      scope: '/',
    });
    
    console.log('SW registered:', registration.scope);
    
    // 检测到新版本
    registration.addEventListener('updatefound', () => {
      const newSW = registration.installing;
      newSW?.addEventListener('statechange', () => {
        if (newSW.state === 'installed' && navigator.serviceWorker.controller) {
          // 有新版本可用，提示用户刷新
          showUpdatePrompt(() => {
            newSW.postMessage({ type: 'SKIP_WAITING' });
            window.location.reload();
          });
        }
      });
    });
  } catch (error) {
    console.error('SW registration failed:', error);
  }
}

registerServiceWorker();
```

### Web App Manifest

```json
// public/manifest.json
{
  "name": "My App",
  "short_name": "MyApp",
  "description": "一个 PWA 示例",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait",
  "theme_color": "#1890ff",
  "background_color": "#ffffff",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ],
  "screenshots": [
    { "src": "/screenshots/home.png", "sizes": "1280x720", "type": "image/png", "form_factor": "wide" }
  ],
  "shortcuts": [
    { "name": "新建", "url": "/new", "icons": [{ "src": "/icons/new.png", "sizes": "96x96" }] }
  ]
}
```

```html
<!-- index.html -->
<link rel="manifest" href="/manifest.json">
<meta name="theme-color" content="#1890ff">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<link rel="apple-touch-icon" href="/icons/icon-192.png">
```

### 使用 Vite PWA 插件（推荐）

```typescript
// vite.config.ts
import { VitePWA } from 'vite-plugin-pwa';

export default defineConfig({
  plugins: [
    VitePWA({
      registerType: 'prompt', // 'autoUpdate' | 'prompt'
      strategies: 'generateSW', // 自动生成 SW（复杂场景用 injectManifest）
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg,webp,woff2}'],
        runtimeCaching: [
          {
            urlPattern: /^https:\/\/api\.example\.com\//,
            handler: 'NetworkFirst',
            options: { cacheName: 'api-cache', expiration: { maxAgeSeconds: 300 } },
          },
        ],
      },
      manifest: {
        name: 'My App',
        short_name: 'MyApp',
        theme_color: '#1890ff',
        icons: [
          { src: '/icon-192.png', sizes: '192x192', type: 'image/png' },
          { src: '/icon-512.png', sizes: '512x512', type: 'image/png' },
        ],
      },
    }),
  ],
});
```

---

## 四、面试高频题

**Q：WebAssembly 能完全替代 JavaScript 吗？**
> 不能，也不是设计目标。Wasm 没有 GC（正在开发中）、无法直接操作 DOM（需通过 JS 桥接）、调试困难、编译成本高。实际是互补关系：Wasm 做计算密集的部分，JS 做 DOM 操作和业务逻辑。

**Q：Web Components 和 React/Vue 组件的区别？**
> Web Components 是**浏览器原生标准**，框架无关，一次写到处用，Shadow DOM 提供真正的 CSS 隔离。但写法繁琐、缺少响应式系统（需要手动管理）、与 React 事件系统集成需要额外处理。React/Vue 组件有完整的响应式、丰富生态、更好的开发体验，但不能跨框架复用。适合用 Web Components 的场景：设计系统的底层组件、需要在多个技术栈中使用的 UI 库。

**Q：PWA 的 Service Worker 更新机制是怎样的？**
> 浏览器每次导航都会检查 SW 文件是否更新（字节比对）。若有更新，新 SW 进入 `installing` → `waiting` 状态，等待旧 SW 控制的所有 Tab 关闭后才激活。想立即激活有两种方式：1) 在 `install` 事件中调用 `skipWaiting()`；2) 提示用户刷新（更安全，避免新老资源不一致）。

**Q：Cache First、Network First、Stale While Revalidate 各适合什么场景？**
> - **Cache First**：不变的静态资源（带 hash 的 JS/CSS）、字体、图标
> - **Network First**：API 数据（需要实时性）、频繁更新的内容
> - **Stale While Revalidate**：HTML 页面（快速显示旧内容，同时后台更新）、用户头像
> - **Cache Only**：完全离线使用的资源
> - **Network Only**：登录、支付等不能用缓存的操作
