# Node.js 知识体系与面试题

## 一、Node.js 事件循环（与浏览器的区别）

```
Node.js 事件循环阶段（libuv）：
┌─────────────────────────────┐
│         timers              │ → setTimeout / setInterval 回调
├─────────────────────────────┤
│     pending callbacks       │ → I/O 错误回调
├─────────────────────────────┤
│       idle, prepare         │ → 内部使用
├─────────────────────────────┤
│           poll              │ → I/O 回调（fs.read, net...）
├─────────────────────────────┤
│           check             │ → setImmediate 回调
├─────────────────────────────┤
│      close callbacks        │ → socket.on('close')
└─────────────────────────────┘

微任务（在每个阶段之间执行）：
  - process.nextTick（优先级最高！高于 Promise.then）
  - Promise.then / queueMicrotask
```

```javascript
// Node.js 执行顺序示例
setImmediate(() => console.log('setImmediate'));  // check 阶段
setTimeout(() => console.log('setTimeout'), 0);  // timers 阶段
Promise.resolve().then(() => console.log('Promise')); // 微任务
process.nextTick(() => console.log('nextTick'));  // 微任务（最高优先级）

// 输出：nextTick → Promise → setTimeout/setImmediate（顺序不确定）
// 在 I/O 回调中：nextTick → Promise → setImmediate → setTimeout

// setTimeout vs setImmediate
// 在主模块中：顺序不确定（取决于系统时间）
// 在 I/O 回调中：setImmediate 先于 setTimeout
fs.readFile('./file', () => {
  setTimeout(() => console.log('setTimeout'), 0);
  setImmediate(() => console.log('setImmediate')); // 总是先于 setTimeout
});
```

---

## 二、Stream（流）

```javascript
const fs = require('fs');
const zlib = require('zlib');
const { pipeline, Transform } = require('stream');

// 四种流类型
// Readable：可读流（fs.createReadStream, http.IncomingMessage）
// Writable：可写流（fs.createWriteStream, http.ServerResponse）
// Duplex：双工流（net.Socket）
// Transform：转换流（zlib.createGzip, crypto.createCipher）

// 管道（推荐 pipeline 而非 pipe，有错误处理）
pipeline(
  fs.createReadStream('./input.txt'),
  zlib.createGzip(),
  fs.createWriteStream('./output.gz'),
  (err) => {
    if (err) console.error('Pipeline failed:', err);
    else console.log('Pipeline succeeded');
  }
);

// 自定义 Transform 流
class UpperCaseTransform extends Transform {
  _transform(chunk, encoding, callback) {
    this.push(chunk.toString().toUpperCase());
    callback();
  }
}

// 流的优势：处理大文件时内存占用低
// 不用流：将整个文件读入内存再处理（内存溢出风险）
// 用流：分块处理，内存始终只有一小块数据

// 背压（Backpressure）处理
const readable = fs.createReadStream('./large-file.txt');
const writable = fs.createWriteStream('./output.txt');

readable.on('data', (chunk) => {
  const ok = writable.write(chunk);
  if (!ok) {
    readable.pause(); // 停止读取，等写完
    writable.once('drain', () => readable.resume());
  }
});
```

---

## 三、Buffer

```javascript
// Buffer：处理二进制数据（TCP 流、文件操作、图片处理等）
const buf1 = Buffer.alloc(10);           // 创建 10 字节，填充 0
const buf2 = Buffer.from('hello', 'utf8'); // 从字符串创建
const buf3 = Buffer.from([0x48, 0x65, 0x6c, 0x6c, 0x6f]);

// 常用操作
buf2.toString('utf8');    // 'hello'
buf2.toString('base64');  // 'aGVsbG8='
buf2.length;              // 5

// 拼接 Buffer（注意：不要用 + 拼接，会出现乱码）
const chunks = [];
readable.on('data', chunk => chunks.push(chunk));
readable.on('end', () => {
  const result = Buffer.concat(chunks);
  console.log(result.toString());
});
```

---

## 四、模块系统（CommonJS vs ESM）

```javascript
// CommonJS（Node.js 默认，.js 或 .cjs）
const path = require('path');
const { readFile } = require('fs/promises');
module.exports = { foo, bar };
exports.foo = function() {};

// CommonJS 的特点：
// 1. 同步加载（适合服务端，文件在本地）
// 2. 运行时执行（动态 require）
// 3. 值的拷贝（导出时复制值，修改不影响导入方）

// ES Module（Node.js 12+，.mjs 或 package.json "type":"module"）
import { readFile } from 'fs/promises';
import path from 'path';
export const foo = () => {};
export default class App {}

// ES Module 特点：
// 1. 静态分析（编译时确定依赖关系）
// 2. 实时绑定（导出值变化，导入方也变化）
// 3. 支持 Tree Shaking

// __dirname / __filename 在 ESM 中不可用
import { fileURLToPath } from 'url';
import { dirname } from 'path';
const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

---

## 五、HTTP 服务

```javascript
// 原生 http 模块
const http = require('http');

const server = http.createServer((req, res) => {
  const { method, url } = req;
  
  if (method === 'GET' && url === '/api/users') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ users: [] }));
  } else {
    res.writeHead(404);
    res.end('Not Found');
  }
});

server.listen(3000, () => console.log('Server running on port 3000'));

// Express
const express = require('express');
const app = express();

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// 中间件（洋葱模型）
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});

app.get('/api/users/:id', async (req, res, next) => {
  try {
    const user = await getUserById(req.params.id);
    if (!user) return res.status(404).json({ error: 'User not found' });
    res.json(user);
  } catch (error) {
    next(error); // 传给错误中间件
  }
});

// 错误处理中间件（4个参数）
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(err.status || 500).json({ error: err.message });
});

// Koa（更现代，async/await 原生支持，洋葱模型更纯粹）
const Koa = require('koa');
const Router = require('@koa/router');

const app = new Koa();
const router = new Router();

// Koa 中间件：async 函数
app.use(async (ctx, next) => {
  const start = Date.now();
  await next(); // 洋葱：向内执行
  const ms = Date.now() - start;
  ctx.set('X-Response-Time', `${ms}ms`);
});

router.get('/api/users/:id', async (ctx) => {
  const user = await getUserById(ctx.params.id);
  ctx.body = user; // 自动序列化 JSON
});

app.use(router.routes());
app.listen(3000);
```

---

## 六、进程管理

```javascript
// cluster 模块：多进程充分利用多核 CPU
const cluster = require('cluster');
const os = require('os');
const http = require('http');

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  console.log(`Primary ${process.pid} is running`);
  
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
  
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died. Restarting...`);
    cluster.fork(); // 自动重启
  });
} else {
  http.createServer((req, res) => {
    res.writeHead(200);
    res.end(`Worker ${process.pid}`);
  }).listen(3000);
  
  console.log(`Worker ${process.pid} started`);
}

// child_process：执行子进程
const { spawn, exec, execFile, fork } = require('child_process');

// exec：执行 shell 命令（有 shell 注入风险，避免拼接用户输入）
exec('ls -la', (error, stdout, stderr) => {
  if (error) { console.error(error); return; }
  console.log(stdout);
});

// spawn：流式输出，适合长时间运行的命令
const child = spawn('node', ['worker.js']);
child.stdout.on('data', data => console.log(data.toString()));

// fork：专门用于 Node.js 子进程，自带 IPC 通道
const worker = fork('./worker.js');
worker.send({ task: 'process', data: largeArray });
worker.on('message', result => console.log(result));
```

---

## 七、面试题

### Q1：Node.js 的事件循环和浏览器有什么不同？

**答：**

> 两者都基于事件循环，但实现不同：

**浏览器**：简单的宏任务/微任务模型。调用栈清空 → 清空微任务（Promise.then/MutationObserver）→ 取一个宏任务（setTimeout/requestAnimationFrame）→ 循环。

**Node.js**：基于 libuv 实现，有 6 个阶段（timers → pending callbacks → idle/prepare → poll → check → close callbacks），每个阶段之间清空微任务。

**主要区别**：
1. Node.js 有 `process.nextTick`（优先级高于 Promise.then，在当前阶段结束后立即执行）
2. Node.js 有 `setImmediate`（在 check 阶段执行，在 poll 阶段的 I/O 回调中比 setTimeout 更早）
3. Node.js 没有 `requestAnimationFrame`

---

### Q2：如何在 Node.js 中处理大文件？

**答：**

> 核心是使用**流（Stream）**，避免将整个文件读入内存。

```javascript
// 错误做法：OOM 风险
const content = fs.readFileSync('./2GB-file.csv'); // 内存溢出！

// 正确做法：流式处理
const readline = require('readline');
const { pipeline } = require('stream/promises');

const rl = readline.createInterface({
  input: fs.createReadStream('./large-file.csv'),
  crlfDelay: Infinity
});

rl.on('line', (line) => {
  processLine(line); // 逐行处理
});

// 或使用 pipeline
await pipeline(
  fs.createReadStream('./input.csv'),
  new CSVTransformStream(),
  fs.createWriteStream('./output.json')
);
```

> 在实际项目中，我遇到过处理 Excel 导出的场景，使用流式 XLSX 写入（`exceljs` 的 streaming API），避免了几十万行数据时的内存问题。

---

### Q3：Express 和 Koa 的区别？

**答：**

> 两者都是 Node.js Web 框架，核心区别在于中间件机制和异步处理：

1. **异步处理**：Express 基于回调（老式），Koa 基于 async/await，异步代码更优雅，错误处理更简单
2. **中间件**：两者都是洋葱模型，但 Express 是线性的（next() 之后不会回来），Koa 是真正的洋葱（await next() 之后会执行后续代码）
3. **内置功能**：Express 内置 Router、静态文件服务等；Koa 极简，只提供核心功能，其余靠中间件
4. **错误处理**：Koa 通过 try/catch 捕获，Express 需要 4 参数中间件

```javascript
// Koa 洋葱模型
app.use(async (ctx, next) => {
  console.log('1 进');
  await next();        // 执行内层中间件
  console.log('1 出'); // 内层执行完后回来
});
app.use(async (ctx, next) => {
  console.log('2 进');
  await next();
  console.log('2 出');
});
// 输出：1进 → 2进 → 2出 → 1出
```
