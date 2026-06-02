# HTML / CSS 知识体系

## 一、HTML 核心

### 1.1 语义化标签
- `<header>` `<nav>` `<main>` `<aside>` `<footer>` `<article>` `<section>`
- `<figure>` + `<figcaption>`、`<details>` + `<summary>`
- 语义化意义：SEO、无障碍（screen reader）、代码可读性

### 1.2 HTML5 新增 API
- **Canvas**：2D 绘图 API
- **Web Storage**：`localStorage` / `sessionStorage`
- **IndexedDB**：客户端结构化存储
- **Web Workers**：独立线程，不阻塞主线程
- **Service Worker**：离线缓存、拦截请求，PWA 核心
- **WebSocket**：全双工通信
- **Geolocation / DeviceMotion**
- **File API / Drag & Drop**

### 1.3 meta 标签
```html
<!-- 视口控制（移动端必备） -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<!-- SEO -->
<meta name="description" content="页面描述">
<!-- 字符集 -->
<meta charset="UTF-8">
<!-- HTTP 等价 -->
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<!-- CSP -->
<meta http-equiv="Content-Security-Policy" content="default-src 'self'">
```

### 1.4 `defer` vs `async`
| 属性 | 下载 | 执行时机 | 顺序 |
|------|------|----------|------|
| 无 | 阻塞解析 | 立即执行 | 有序 |
| `async` | 并行下载 | 下载完立即执行 | 无序 |
| `defer` | 并行下载 | DOMContentLoaded 前 | 有序 |

---

## 二、CSS 核心

### 2.1 盒模型
```css
/* W3C 标准盒模型：width = content */
box-sizing: content-box;

/* IE 怪异盒模型：width = content + padding + border */
box-sizing: border-box; /* 推荐，直觉更友好 */
```

### 2.2 BFC（块级格式化上下文）
**触发条件**：
- `float` 不为 `none`
- `overflow` 不为 `visible`（`hidden`/`auto`/`scroll`）
- `display: inline-block / table-cell / flex / grid`
- `position: absolute / fixed`

**作用**：
1. 清除浮动（父元素高度塌陷）
2. 阻止外边距折叠（margin collapse）
3. 阻止元素被浮动覆盖

```css
/* 清除浮动最优解 */
.clearfix::after {
  content: '';
  display: block;
  clear: both;
}
```

### 2.3 Flex 布局
```css
.container {
  display: flex;
  flex-direction: row | column;
  flex-wrap: nowrap | wrap;
  justify-content: flex-start | center | space-between | space-around | space-evenly;
  align-items: stretch | center | flex-start | flex-end | baseline;
  align-content: flex-start | center | space-between; /* 多行 */
  gap: 16px;
}

.item {
  flex: 1;          /* flex-grow: 1; flex-shrink: 1; flex-basis: 0% */
  flex: 0 0 200px;  /* 固定宽度，不伸缩 */
  align-self: center; /* 单独对齐 */
  order: 1;
}
```

### 2.4 Grid 布局
```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: 100px auto;
  gap: 16px;
  grid-template-areas:
    "header header header"
    "sidebar main main"
    "footer footer footer";
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
```

### 2.5 定位 position
| 值 | 参照 | 脱离文档流 |
|----|------|-----------|
| `static` | 正常流 | 否 |
| `relative` | 自身原位置 | 否 |
| `absolute` | 最近非 static 祖先 | 是 |
| `fixed` | 视口 | 是 |
| `sticky` | 滚动容器 | 否（但超出阈值后固定） |

### 2.6 层叠上下文（Stacking Context）
**触发条件**（常考）：
- `position` 非 `static` + `z-index` 非 `auto`
- `opacity < 1`
- `transform` / `filter` / `will-change`
- `isolation: isolate`

**层叠顺序**（从低到高）：
背景/边框 → 负 z-index → 块级元素 → 浮动 → 行内元素 → z-index: 0 → 正 z-index

### 2.7 选择器优先级
$$\text{specificity} = (inline, ID, class/attr/pseudo-class, element)$$

| 选择器 | 权重 |
|--------|------|
| `!important` | 最高 |
| 行内样式 | 1000 |
| `#id` | 0100 |
| `.class` / `[attr]` / `:hover` | 0010 |
| `div` / `::before` | 0001 |
| `*` / 继承 | 0000 |

### 2.8 CSS 变量（Custom Properties）
```css
:root {
  --primary-color: #3498db;
  --font-size-base: 16px;
}

.button {
  color: var(--primary-color);
  font-size: var(--font-size-base, 14px); /* 第二参数为默认值 */
}

/* JS 操作 */
/* document.documentElement.style.setProperty('--primary-color', '#e74c3c') */
```

### 2.9 CSS 动画
```css
/* transition：状态过渡 */
.box {
  transition: all 0.3s ease-in-out;
  /* transition: property duration timing-function delay */
}

/* animation：关键帧动画 */
@keyframes slideIn {
  from { transform: translateX(-100%); opacity: 0; }
  to   { transform: translateX(0);     opacity: 1; }
}

.slide {
  animation: slideIn 0.5s ease forwards;
  /* animation: name duration timing-function delay iteration-count direction fill-mode */
}

/* 性能优化：使用 transform/opacity，触发 GPU 合成 */
/* 避免触发重排的属性：width, height, top, left, margin */
```

### 2.10 响应式设计
```css
/* 媒体查询 */
@media (max-width: 768px) {
  .container { flex-direction: column; }
}

/* rem 方案 */
html { font-size: 62.5%; } /* 1rem = 10px */

/* vw/vh 方案 */
.hero { height: 100vh; width: 100vw; }

/* clamp() 流体排版 */
h1 { font-size: clamp(1.5rem, 4vw, 3rem); }

/* 容器查询（新特性） */
@container (min-width: 600px) {
  .card { display: flex; }
}
```

### 2.11 CSS 预处理器（Sass/Less）
```scss
// Sass 核心特性
$primary: #3498db;

@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

.button {
  @include flex-center;
  color: $primary;
  
  &:hover { color: darken($primary, 10%); }
  
  &--large { font-size: 1.2em; }
}

// %placeholder 占位符（不生成实体CSS）
%visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
}
```

### 2.12 CSS Modules / CSS-in-JS
```js
// CSS Modules
import styles from './Button.module.css';
<button className={styles.primary}>Click</button>

// styled-components
import styled from 'styled-components';
const Button = styled.button`
  background: ${props => props.primary ? '#3498db' : 'white'};
  color: ${props => props.primary ? 'white' : '#333'};
`;
```

---

## 三、布局经典问题

### 3.1 水平垂直居中（6种方案）
```css
/* 1. Flex */
.parent { display: flex; justify-content: center; align-items: center; }

/* 2. Grid */
.parent { display: grid; place-items: center; }

/* 3. absolute + transform */
.child { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); }

/* 4. absolute + 负 margin（已知宽高） */
.child { position: absolute; top: 50%; left: 50%; width: 100px; height: 100px; margin: -50px 0 0 -50px; }

/* 5. absolute + margin:auto */
.child { position: absolute; top: 0; right: 0; bottom: 0; left: 0; margin: auto; }

/* 6. table-cell */
.parent { display: table-cell; text-align: center; vertical-align: middle; }
```

### 3.2 三栏布局（两侧固定，中间自适应）
```html
<!-- 方案1: Flex -->
<div style="display:flex; gap:16px">
  <aside style="width:200px;flex-shrink:0">Left</aside>
  <main style="flex:1">Center</main>
  <aside style="width:200px;flex-shrink:0">Right</aside>
</div>

<!-- 方案2: Grid -->
<div style="display:grid; grid-template-columns:200px 1fr 200px; gap:16px">
  <aside>Left</aside>
  <main>Center</main>
  <aside>Right</aside>
</div>
```

### 3.3 1px 边框问题（移动端）
```css
/* 方案：transform: scaleY(0.5) */
.border-bottom::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 1px;
  background: #ccc;
  transform: scaleY(0.5);
  transform-origin: 0 bottom;
}

/* 方案：viewport meta */
/* <meta name="viewport" content="width=device-width,initial-scale=0.5"> */
/* 缺点：影响全局 */
```
