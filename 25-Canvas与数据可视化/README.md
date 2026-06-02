# 25 - Canvas / WebGL / 数据可视化

> Canvas 2D 渲染原理、动画调度、WebGL 基础、ECharts 深度使用与自定义扩展。

---

## 一、Canvas 2D 核心

### 基础 API 与坐标系

```typescript
const canvas = document.getElementById('canvas') as HTMLCanvasElement;
const ctx = canvas.getContext('2d')!;

// 高 DPI 屏幕适配（防止模糊）
function setupHiDPI(canvas: HTMLCanvasElement, width: number, height: number) {
  const dpr = window.devicePixelRatio || 1;
  canvas.width = width * dpr;
  canvas.height = height * dpr;
  canvas.style.width = `${width}px`;
  canvas.style.height = `${height}px`;
  ctx.scale(dpr, dpr); // 所有绘制按 CSS 尺寸来，内部自动放大
}

// 状态管理：save/restore（类似图层）
ctx.save();
ctx.fillStyle = 'red';
ctx.translate(100, 100);
ctx.rotate(Math.PI / 4);
ctx.fillRect(-25, -25, 50, 50);
ctx.restore(); // 恢复到 save 之前的状态
```

### 常用图形绘制

```typescript
// 路径绘制
ctx.beginPath();
ctx.moveTo(50, 50);
ctx.lineTo(200, 50);
ctx.lineTo(200, 200);
ctx.closePath();
ctx.strokeStyle = '#333';
ctx.lineWidth = 2;
ctx.stroke();

// 圆弧
ctx.beginPath();
ctx.arc(100, 100, 50, 0, Math.PI * 2); // 圆心(x,y), 半径, 起始角, 结束角
ctx.fillStyle = '#1890ff';
ctx.fill();

// 圆角矩形（Canvas 2D 原生支持）
ctx.beginPath();
ctx.roundRect(50, 50, 200, 100, 12); // x, y, w, h, radius
ctx.fill();

// 渐变
const gradient = ctx.createLinearGradient(0, 0, 200, 0); // x0,y0 → x1,y1
gradient.addColorStop(0, '#1890ff');
gradient.addColorStop(1, '#52c41a');
ctx.fillStyle = gradient;
ctx.fillRect(0, 0, 200, 50);

// 文字
ctx.font = 'bold 16px system-ui';
ctx.textBaseline = 'middle';
ctx.textAlign = 'center';
ctx.fillStyle = '#333';
ctx.fillText('Hello Canvas', 100, 100);

// 图片绘制
const img = new Image();
img.onload = () => {
  ctx.drawImage(img, 0, 0, 200, 150); // 基础
  // ctx.drawImage(img, sx, sy, sw, sh, dx, dy, dw, dh); // 裁剪+缩放
};
img.src = '/photo.jpg';
```

### 离屏 Canvas（性能优化）

```typescript
// 将复杂静态内容绘制到离屏 Canvas，每帧只需 drawImage 复制
// 避免每帧重复执行复杂计算

const offscreen = document.createElement('canvas');
offscreen.width = 800;
offscreen.height = 600;
const offCtx = offscreen.getContext('2d')!;

// 只绘制一次的静态内容（背景网格等）
function drawStaticContent() {
  offCtx.strokeStyle = '#e8e8e8';
  for (let x = 0; x <= 800; x += 20) {
    offCtx.beginPath();
    offCtx.moveTo(x, 0);
    offCtx.lineTo(x, 600);
    offCtx.stroke();
  }
}
drawStaticContent();

// 每帧动画循环
function render() {
  ctx.clearRect(0, 0, 800, 600);
  ctx.drawImage(offscreen, 0, 0); // 直接复制静态层（GPU 加速）
  // 再绘制动态内容...
  requestAnimationFrame(render);
}

// 或用 OffscreenCanvas（Web Worker 中绘制，完全不占主线程）
const workerCanvas = canvas.transferControlToOffscreen();
const worker = new Worker('./canvas.worker.js');
worker.postMessage({ canvas: workerCanvas }, [workerCanvas]);
```

### rAF 动画调度

```typescript
class Animator {
  private rafId: number | null = null;
  private lastTime = 0;
  
  // delta: 上一帧到当前帧的时间差（ms）
  // 基于时间而非帧数，保证不同帧率下速度一致
  start(renderFn: (delta: number, elapsed: number) => void) {
    const startTime = performance.now();
    
    const loop = (currentTime: number) => {
      const delta = currentTime - this.lastTime;
      const elapsed = currentTime - startTime;
      this.lastTime = currentTime;
      
      renderFn(delta, elapsed);
      this.rafId = requestAnimationFrame(loop);
    };
    
    this.lastTime = performance.now();
    this.rafId = requestAnimationFrame(loop);
  }
  
  stop() {
    if (this.rafId !== null) cancelAnimationFrame(this.rafId);
  }
}

// 使用：匀速移动小球（基于时间，帧率无关）
const ball = { x: 0, y: 300, speed: 200 }; // speed: px/s

animator.start((delta) => {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ball.x += ball.speed * (delta / 1000); // delta ms → s
  if (ball.x > canvas.width) ball.x = 0;
  
  ctx.beginPath();
  ctx.arc(ball.x, ball.y, 20, 0, Math.PI * 2);
  ctx.fill();
});
```

### 点击检测（isPointInPath）

```typescript
// 判断鼠标点击是否在某个图形内
canvas.addEventListener('click', (e) => {
  const rect = canvas.getBoundingClientRect();
  const x = (e.clientX - rect.left) * (canvas.width / rect.width);
  const y = (e.clientY - rect.top) * (canvas.height / rect.height);
  
  // 重新描边路径（不绘制），只用于检测
  ctx.beginPath();
  ctx.arc(100, 100, 50, 0, Math.PI * 2);
  
  if (ctx.isPointInPath(x, y)) {
    console.log('点击了圆形');
  }
});
```

---

## 二、WebGL 基础

### 渲染管线（简化）

```
CPU（JS）→ 顶点数据（VBO）→ 顶点着色器（Vertex Shader，定位置）
→ 光栅化（Rasterization，三角形转像素）
→ 片元着色器（Fragment Shader，定颜色）
→ 帧缓冲（Frame Buffer）→ 屏幕
```

### 用 WebGL 画一个三角形

```typescript
const canvas = document.querySelector('canvas')!;
const gl = canvas.getContext('webgl2')!;

// 1. 着色器程序（GLSL）
const vertexShaderSrc = `#version 300 es
  in vec2 a_position;   // 输入：顶点位置
  void main() {
    gl_Position = vec4(a_position, 0.0, 1.0); // 输出到裁剪空间（-1 到 1）
  }
`;

const fragmentShaderSrc = `#version 300 es
  precision mediump float;
  out vec4 fragColor;
  void main() {
    fragColor = vec4(0.102, 0.565, 1.0, 1.0); // RGBA（蓝色）
  }
`;

// 2. 编译着色器
function createShader(gl: WebGL2RenderingContext, type: number, source: string) {
  const shader = gl.createShader(type)!;
  gl.shaderSource(shader, source);
  gl.compileShader(shader);
  if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
    throw new Error(gl.getShaderInfoLog(shader) ?? 'Shader compile error');
  }
  return shader;
}

const vs = createShader(gl, gl.VERTEX_SHADER, vertexShaderSrc);
const fs = createShader(gl, gl.FRAGMENT_SHADER, fragmentShaderSrc);

const program = gl.createProgram()!;
gl.attachShader(program, vs);
gl.attachShader(program, fs);
gl.linkProgram(program);
gl.useProgram(program);

// 3. 传入顶点数据
const vertices = new Float32Array([
   0.0,  0.5,  // 顶部
  -0.5, -0.5,  // 左下
   0.5, -0.5,  // 右下
]);

const vbo = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, vbo);
gl.bufferData(gl.ARRAY_BUFFER, vertices, gl.STATIC_DRAW);

const positionLoc = gl.getAttribLocation(program, 'a_position');
gl.enableVertexAttribArray(positionLoc);
gl.vertexAttribPointer(positionLoc, 2, gl.FLOAT, false, 0, 0);

// 4. 绘制
gl.clearColor(0.15, 0.15, 0.15, 1.0);
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

### Three.js（WebGL 封装库）

```typescript
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

// 场景三要素：场景 + 相机 + 渲染器
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
camera.position.z = 5;

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(window.devicePixelRatio);
document.body.appendChild(renderer.domElement);

// 几何体 + 材质 + 网格（Mesh）
const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0x1890ff });
const cube = new THREE.Mesh(geometry, material);
scene.add(cube);

// 光照
const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
const dirLight = new THREE.DirectionalLight(0xffffff, 1);
dirLight.position.set(5, 5, 5);
scene.add(ambientLight, dirLight);

// 鼠标控制
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;

// 动画循环
function animate() {
  requestAnimationFrame(animate);
  cube.rotation.x += 0.01;
  cube.rotation.y += 0.01;
  controls.update();
  renderer.render(scene, camera);
}
animate();

// 响应式
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

---

## 三、ECharts 深度使用

### 性能优化

```typescript
import * as echarts from 'echarts/core';
import { LineChart } from 'echarts/charts';
import { GridComponent, TooltipComponent, DataZoomComponent } from 'echarts/components';
import { CanvasRenderer } from 'echarts/renderers'; // 大数据用 Canvas（不用 SVG）
echarts.use([LineChart, GridComponent, TooltipComponent, DataZoomComponent, CanvasRenderer]);

const chart = echarts.init(container, null, {
  renderer: 'canvas', // 10万+数据点用 canvas
  useDirtyRect: true, // 只重绘变化区域（性能优化）
});

// 大数据量：sampling + 降采样
chart.setOption({
  series: [{
    type: 'line',
    data: largeData, // 10万条
    sampling: 'lttb',    // Largest Triangle Three Buckets 降采样算法
    large: true,         // 开启大数据优化（WebGL 渲染）
    largeThreshold: 2000,
    progressive: 400,    // 分批渲染（每批 400 个）
    progressiveThreshold: 3000,
  }],
});

// 动态追加数据（不重新 setOption，用 appendData）
chart.appendData({ seriesIndex: 0, data: newPoints });
```

### 自定义渲染器（自定义图表类型）

```typescript
// 注册自定义 series（例：绘制带文字标注的散点图）
echarts.registerSeriesModel({
  type: 'series.annotatedScatter',
  // ...
});

// 更实用：自定义 tooltip formatter
chart.setOption({
  tooltip: {
    trigger: 'axis',
    formatter: (params: any[]) => {
      const date = params[0].axisValue;
      const lines = params.map(p => `
        <span style="display:inline-block;width:8px;height:8px;border-radius:50%;
          background:${p.color};margin-right:6px"></span>
        ${p.seriesName}: <b>${p.value.toLocaleString()}</b>
      `);
      return `<div style="font-size:12px">
        <div style="color:#999;margin-bottom:4px">${date}</div>
        ${lines.join('<br/>')}
      </div>`;
    },
  },
});
```

### ECharts React 集成（useECharts Hook）

```typescript
function useECharts(options: echarts.EChartsOption, deps: any[] = []) {
  const containerRef = useRef<HTMLDivElement>(null);
  const chartRef = useRef<echarts.ECharts | null>(null);
  
  useEffect(() => {
    if (!containerRef.current) return;
    chartRef.current = echarts.init(containerRef.current, null, { renderer: 'canvas' });
    
    const handleResize = () => chartRef.current?.resize();
    const resizeObserver = new ResizeObserver(handleResize);
    resizeObserver.observe(containerRef.current);
    
    return () => {
      resizeObserver.disconnect();
      chartRef.current?.dispose();
    };
  }, []);
  
  // options 变化时更新图表
  useEffect(() => {
    chartRef.current?.setOption(options, { notMerge: false, lazyUpdate: true });
  }, [options, ...deps]);
  
  return containerRef;
}

// 使用
function SalesChart({ data }) {
  const option = useMemo(() => ({
    xAxis: { type: 'category', data: data.dates },
    yAxis: { type: 'value' },
    series: [{ type: 'line', data: data.values, smooth: true }],
  }), [data]);
  
  const containerRef = useECharts(option);
  
  return <div ref={containerRef} style={{ width: '100%', height: 300 }} />;
}
```

---

## 四、面试高频题

**Q：Canvas 和 SVG 如何选型？**
> Canvas 是像素级绘制，适合：大量图形元素（1000+）、实时动画、图像处理、游戏、数据密集型图表（ECharts 大数据量默认用 Canvas）。SVG 是矢量图（XML），适合：交互丰富（原生 DOM 事件）、需要无限缩放、元素数量少、需要 CSS 动画、需要无障碍访问。

**Q：WebGL 和 Canvas 2D 的区别？**
> Canvas 2D 由浏览器封装，API 简单，CPU 绘制，适合普通图表和简单动画。WebGL 直接操作 GPU，需要写 GLSL 着色器，学习曲线陡，但可以做 3D 渲染、粒子系统、实时特效，性能高出几个数量级。实际使用中用 Three.js / Babylon.js 封装。

**Q：10万条数据折线图如何优化？**
> 1. 降采样：用 LTTB 算法，把 10 万点缩减到 2000 点展示，视觉上保留形状特征
> 2. 分批渐进渲染（progressive）：分批绘制，不阻塞主线程
> 3. WebGL 渲染（ECharts `large: true`）：超大数据用 WebGL Renderer
> 4. DataZoom 缩放后只渲染当前视窗范围内的数据点

**Q：如何实现一个可拖拽的流程图编辑器？**
> 数据层：节点（id, position, type, data）+ 边（source, target）的 JSON 数据结构。渲染层：Canvas 绘制节点和边（比 DOM 性能好），或用 React Flow 库（SVG + DOM 混合）。交互：mousedown 记录拖拽起点，mousemove 更新节点位置，mouseup 结束。连线：贝塞尔曲线，计算锚点坐标。推荐直接用 React Flow / X6，自研成本高。
