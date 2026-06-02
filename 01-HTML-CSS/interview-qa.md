# HTML / CSS 面试题与答案话术

## Q1：说说 BFC 是什么，有哪些触发方式，能解决什么问题？

**答：**

> BFC，块级格式化上下文，是 CSS 渲染中的一个独立渲染区域，内部元素的布局不影响外部，外部也不影响内部。

**触发方式**（答出 3-4 个即可）：
- `overflow: hidden / auto / scroll`
- `display: inline-block / flex / grid / table-cell`
- `position: absolute / fixed`
- `float` 不为 none

**能解决的问题**：
1. **清除浮动**：父元素设置 `overflow: hidden` 即可包裹浮动子元素
2. **防止外边距塌陷**：两个 BFC 之间的 margin 不会重叠
3. **避免被浮动元素覆盖**：非浮动 BFC 元素会绕开浮动元素

```css
/* 示例：父元素高度塌陷 */
.parent {
  overflow: hidden; /* 触发 BFC，高度包裹浮动子元素 */
}
.child {
  float: left;
  width: 100px;
  height: 100px;
}
```

---

## Q2：`position: sticky` 的工作原理，有哪些注意事项？

**答：**

> sticky 是相对定位和固定定位的混合体。元素在滚动容器中正常流动，当滚动到指定阈值（如 `top: 0`）时，切换为类似 `fixed` 的表现，但仍受父容器边界约束，父容器滚出视口后随之消失。

**常见坑**：
1. 父容器高度必须大于 sticky 元素高度
2. 父容器不能设置 `overflow: hidden/auto`，否则 sticky 失效
3. 必须指定 `top / bottom / left / right` 之一才生效

```css
.nav {
  position: sticky;
  top: 0; /* 滚动到距顶部 0px 时固定 */
  z-index: 100;
  background: #fff;
}
```

---

## Q3：`flex: 1` 代表什么？`flex: 0 0 auto` 又是什么意思？

**答：**

`flex` 是 `flex-grow`、`flex-shrink`、`flex-basis` 的简写：

```css
flex: 1;         /* flex-grow: 1; flex-shrink: 1; flex-basis: 0% */
flex: auto;      /* flex-grow: 1; flex-shrink: 1; flex-basis: auto */
flex: none;      /* flex-grow: 0; flex-shrink: 0; flex-basis: auto */
flex: 0 0 200px; /* 固定宽度 200px，不伸缩 */
```

- `flex-grow`：剩余空间的分配比例
- `flex-shrink`：空间不足时的收缩比例
- `flex-basis`：初始主轴尺寸，`0%` 与 `auto` 的区别在于是否考虑内容大小

---

## Q4：CSS 动画性能优化，为什么推荐用 `transform` 而不是 `top/left`？

**答：**

> 浏览器渲染流水线：Style → Layout（重排）→ Paint（重绘）→ Composite（合成）

- 修改 `top/left/width/height` 会触发**重排（Reflow）**，代价最高，影响整个文档流
- 修改 `background/color` 会触发**重绘（Repaint）**，代价次之
- 修改 `transform/opacity` 只触发**合成（Composite）**，由 GPU 单独处理，不影响主线程

**最佳实践**：
```css
/* 推荐：GPU 合成层，不触发重排重绘 */
.box { transform: translateX(100px); }

/* 不推荐：触发重排 */
.box { left: 100px; }

/* 提升合成层（慎用，消耗内存） */
.box { will-change: transform; }
```

---

## Q5：如何实现一个三角形？

**答：**

```css
/* 方案1：border 技巧 */
.triangle {
  width: 0;
  height: 0;
  border-left: 50px solid transparent;
  border-right: 50px solid transparent;
  border-bottom: 100px solid red; /* 朝上的三角形 */
}

/* 方案2：clip-path（更灵活） */
.triangle {
  width: 100px;
  height: 100px;
  background: red;
  clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
}

/* 方案3：transform: rotate（等腰直角三角形） */
```

---

## Q6：重排（Reflow）和重绘（Repaint）的区别，如何减少？

**答：**

> 重排：元素几何属性变化，需要重新计算布局，代价最高  
> 重绘：视觉效果变化（颜色、背景），无需重新计算布局，代价较低  
> 触发合成：只有 transform/opacity 改变，代价最低

**减少重排的手段**：

```javascript
// 1. 批量操作 DOM，避免频繁读写
// 不推荐（每次写都触发重排）
el.style.left = '10px';
el.style.top = '20px';

// 推荐（一次触发）
el.style.cssText = 'left: 10px; top: 20px;';
// 或者
el.classList.add('moved');

// 2. 使用 DocumentFragment 批量插入
const frag = document.createDocumentFragment();
for (let i = 0; i < 100; i++) {
  const li = document.createElement('li');
  frag.appendChild(li);
}
ul.appendChild(frag); // 只触发一次重排

// 3. 对频繁操作的元素，先脱离文档流
el.style.display = 'none'; // 触发重排但后续操作不触发
// ...大量操作...
el.style.display = 'block'; // 触发一次重排

// 4. 避免强制同步布局（读后写模式）
// 不推荐
const h = el.offsetHeight; // 读：强制刷新队列
el.style.height = h + 10 + 'px'; // 写

// 推荐：集中读，集中写
```

---

## Q7：`line-height` 设置为数字、百分比、em 有什么区别？

**答：**

```css
.parent { font-size: 20px; }

/* 数字（推荐）：子元素继承的是比例 1.5，基于自身 font-size 计算 */
.parent { line-height: 1.5; }
/* 子元素 font-size: 16px → line-height: 24px */

/* 百分比：父元素计算后的值（20px * 150% = 30px）被子元素继承 */
.parent { line-height: 150%; }
/* 子元素继承 30px，不管自身 font-size 是多少 */

/* em：同百分比，计算后的值被继承 */
.parent { line-height: 1.5em; }
/* 父元素 line-height = 30px，子元素继承 30px */
```

> 结论：**推荐使用纯数字**，避免子元素继承固定值导致文字重叠。

---

## Q8：`display: none`、`visibility: hidden`、`opacity: 0` 的区别？

**答：**

| | display: none | visibility: hidden | opacity: 0 |
|--|--|--|--|
| 占位 | 不占位 | 占位 | 占位 |
| 事件响应 | 不响应 | 不响应 | **响应** |
| 子元素 | 隐藏 | 可单独设 visible 显示 | 同步隐藏 |
| 触发重排 | 是 | 否（仅重绘） | 否（仅合成） |
| 过渡动画 | 不支持 | 支持 | 支持 |

---

## Q9：什么是 CSS 层叠上下文，`z-index` 什么情况下不生效？

**答：**

> 层叠上下文是元素在 Z 轴上的独立渲染区域，内部元素的 z-index 只在该上下文内比较。

**z-index 不生效的常见原因**：
1. 元素 `position` 为 `static`（默认值）
2. 父元素创建了新的层叠上下文，子元素的 z-index 超不出父元素范围
3. `transform` 等属性创建新上下文，导致 z-index 比较范围变化

```css
/* 经典坑：父元素有 transform，子元素 z-index 无法超出 */
.parent {
  transform: translateZ(0); /* 创建新层叠上下文 */
  z-index: 1;
}
.child {
  z-index: 9999; /* 只在 .parent 内比较，仍然低于外部 z-index: 2 的元素 */
}
```

---

## Q10：如何理解 CSS 中的 `contain` 属性？

**答：**

> `contain` 用于限制元素的影响范围，告诉浏览器该元素的内部变化不影响外部，从而优化渲染性能。

```css
/* layout: 内部布局变化不触发外部重排 */
/* paint: 内部绘制变化不影响外部 */
/* style: 内部 counter/quotes 不影响外部 */
/* size: 元素尺寸不依赖子元素（子元素高度不撑开父元素） */
/* content: layout + paint + style 的组合 */
/* strict: 最严格，layout + paint + style + size */

.card-list .card {
  contain: content; /* 滚动列表优化：每个卡片独立渲染 */
}
```

---

## Q11：实现一个 0.5px 的线（移动端 1px 问题）

**答：**

> 移动端 Retina 屏 DPR = 2，CSS 1px = 2 物理像素，视觉上偏粗。

```css
/* 方案1：transform scaleY（推荐） */
.hairline {
  position: relative;
}
.hairline::after {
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

/* 方案2：通过 JS 检测 DPR 动态设置 */
```
```javascript
const dpr = window.devicePixelRatio;
const meta = document.querySelector('meta[name=viewport]');
meta.setAttribute('content', 
  `width=device-width,initial-scale=${1/dpr},maximum-scale=${1/dpr}`
);
```

---

## Q12：`::before` 和 `:before` 的区别？

**答：**

> 功能上完全相同，`::before`（双冒号）是 CSS3 的伪元素语法，`:before`（单冒号）是 CSS2 的写法。CSS3 规范要求用双冒号区分伪元素和伪类，但浏览器两种写法都支持（除 IE8 只支持单冒号）。

**项目中统一用双冒号**，更规范。

---

## Q13：Flex 布局中，`align-items` 和 `align-content` 的区别？

**答：**

- `align-items`：控制**单行**内交叉轴的对齐方式（对每一行内的元素生效）
- `align-content`：控制**多行**时行与行之间的对齐方式（只在 `flex-wrap: wrap` 且有多行时生效）

```css
.container {
  display: flex;
  flex-wrap: wrap;
  align-items: center;    /* 每行内居中 */
  align-content: center;  /* 所有行整体居中 */
}
```

---

## Q14：如何实现 CSS 的主题切换（暗黑模式）？

**答：**

```css
/* 方案1：CSS 变量 + data-theme 属性 */
:root {
  --bg: #ffffff;
  --text: #333333;
}
[data-theme="dark"] {
  --bg: #1a1a1a;
  --text: #f0f0f0;
}

body {
  background: var(--bg);
  color: var(--text);
}
```
```javascript
// 切换主题
document.documentElement.setAttribute('data-theme', 'dark');

// 方案2：prefers-color-scheme（跟随系统）
```
```css
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1a1a1a;
    --text: #f0f0f0;
  }
}
```
