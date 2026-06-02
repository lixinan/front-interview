# 网络协议与HTTP知识体系与面试题

## 一、HTTP 协议演进

### HTTP/1.1
- 持久连接（Connection: keep-alive，默认）
- 管道化（Pipelining，但有队头阻塞问题）
- 缓存控制（Cache-Control、ETag）
- 断点续传（Range 请求）

### HTTP/2
- **多路复用**：一个 TCP 连接上并发多个请求/响应（解决队头阻塞）
- **二进制分帧**：Header + Data 拆成帧（Frame），更高效
- **头部压缩（HPACK）**：静态表 + 动态表 + Huffman 编码
- **服务器推送（Server Push）**：服务器主动推送关联资源
- **请求优先级**

### HTTP/3（基于 QUIC/UDP）
- 解决 TCP 层面的队头阻塞
- 连接迁移（网络切换不断连）
- 0-RTT / 1-RTT 握手（更快建立连接）

```
HTTP/1.1 队头阻塞：一个请求阻塞，后续请求等待
HTTP/2 解决了：应用层多路复用，但底层 TCP 仍有队头阻塞（丢包重传）
HTTP/3 解决了：使用 QUIC（基于 UDP），流独立，不互相阻塞
```

---

## 二、HTTPS 工作原理

```
TLS 1.3 握手过程（1-RTT）：
Client → Server: ClientHello（支持的加密套件、随机数、公钥参数）
Server → Client: ServerHello + 证书 + 加密参数
Client → Server: 验证证书 + 发送加密数据（握手完成）

密钥协商：ECDHE（椭圆曲线 Diffie-Hellman）
  - 双方各自生成公私钥对
  - 交换公钥
  - 用对方公钥 + 自己私钥计算出相同的共享密钥（前向保密）

对称加密（会话密钥）：AES-GCM 加密实际数据（性能好）
非对称加密：用于密钥协商（RSA/ECDHE）
哈希算法：SHA-256 验证完整性
```

---

## 三、TCP 三次握手与四次挥手

```
三次握手（建立连接）：
Client → Server: SYN（seq=x）           // 请求连接
Server → Client: SYN+ACK（seq=y,ack=x+1）// 确认+反向请求
Client → Server: ACK（ack=y+1）          // 确认

四次挥手（关闭连接）：
Client → Server: FIN                    // 我不发了（但还能收）
Server → Client: ACK                    // 收到
Server → Client: FIN                    // 我也不发了
Client → Server: ACK                    // 收到
// Client 等 2MSL（Maximum Segment Lifetime）确保最后 ACK 到达
```

**为什么握手是三次？**
- 确保双方的收发能力都正常
- 两次握手无法确认客户端的接收能力

**为什么挥手是四次？**
- FIN 只关闭单向通道，双向各需一个 FIN+ACK

---

## 四、HTTP 缓存详解

```
浏览器发起请求
    ↓
检查强缓存（不发请求）
    Cache-Control: max-age=N
    Expires: 时间点
    ↓ 命中 → 直接使用（200 from cache）
    ↓ 未命中
检查协商缓存（发请求，服务端判断）
    Last-Modified → If-Modified-Since
    ETag → If-None-Match（优先级高）
    ↓ 命中 → 304 Not Modified
    ↓ 未命中 → 200 返回新资源
```

```
Cache-Control 常用值：
  no-cache：每次请求必须验证（可使用缓存，但要先问服务器）
  no-store：不缓存任何内容
  max-age=N：缓存 N 秒
  s-maxage=N：CDN/代理缓存 N 秒
  must-revalidate：过期后必须验证（不能用陈旧缓存）
  immutable：内容不会改变，浏览器不需要验证
  public：可被代理/CDN 缓存
  private：只有浏览器缓存，不能被代理缓存
```

**最佳实践**：
```
HTML 文件：Cache-Control: no-cache（每次验证，保证获取最新版本）
JS/CSS/图片（带 hash）：Cache-Control: max-age=31536000, immutable
API 接口：Cache-Control: no-store 或短时间 max-age
```

---

## 五、跨域（CORS）

```javascript
// 简单请求（不触发预检）：
// - 方法：GET / POST / HEAD
// - 头部：Content-Type 仅限 text/plain, application/x-www-form-urlencoded, multipart/form-data

// 复杂请求：发送 OPTIONS 预检请求
// - 其他方法（PUT/DELETE/PATCH）
// - 自定义头部（Authorization 等）
// - Content-Type: application/json

// 服务端响应头（Node.js/Express 示例）
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', 'https://example.com'); // 或 '*'
  res.header('Access-Control-Allow-Methods', 'GET,POST,PUT,DELETE,OPTIONS');
  res.header('Access-Control-Allow-Headers', 'Content-Type,Authorization');
  res.header('Access-Control-Allow-Credentials', 'true'); // 允许携带 Cookie
  res.header('Access-Control-Max-Age', '86400'); // 预检缓存 1 天
  
  if (req.method === 'OPTIONS') {
    return res.sendStatus(200);
  }
  next();
});

// 前端携带 Cookie
fetch(url, {
  credentials: 'include', // 携带 Cookie（注意：Origin 不能为 *）
});
```

### 其他跨域方案
```javascript
// 1. JSONP（只支持 GET，已过时）
function jsonp(url, callback) {
  const cbName = `cb_${Date.now()}`;
  window[cbName] = function(data) {
    callback(data);
    delete window[cbName];
    document.body.removeChild(script);
  };
  const script = document.createElement('script');
  script.src = `${url}?callback=${cbName}`;
  document.body.appendChild(script);
}

// 2. Nginx 反向代理（生产环境常用）
// location /api/ {
//   proxy_pass http://api.example.com/;
// }

// 3. Vite/Webpack devServer proxy（开发环境）
// vite.config.js
export default {
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true,
        rewrite: path => path.replace(/^\/api/, '')
      }
    }
  }
};

// 4. postMessage（跨窗口/iframe 通信）
// 发送
otherWindow.postMessage({ type: 'data', payload: {} }, 'https://trusted.com');
// 接收
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://trusted.com') return; // 安全校验！
  console.log(event.data);
});
```

---

## 六、HTTP 请求方法与状态码

### 请求方法语义
| 方法 | 幂等 | 安全 | 用途 |
|------|------|------|------|
| GET | ✅ | ✅ | 读取资源 |
| HEAD | ✅ | ✅ | 只返回头部 |
| POST | ❌ | ❌ | 创建资源 |
| PUT | ✅ | ❌ | 全量更新/替换 |
| PATCH | ❌ | ❌ | 部分更新 |
| DELETE | ✅ | ❌ | 删除资源 |
| OPTIONS | ✅ | ✅ | 获取支持的方法（CORS预检）|

### 常见状态码
```
1xx 信息：
  100 Continue：继续发送请求体

2xx 成功：
  200 OK
  201 Created：POST 创建成功
  204 No Content：成功但无响应体（DELETE 常用）
  206 Partial Content：断点续传

3xx 重定向：
  301 Moved Permanently：永久重定向（缓存）
  302 Found：临时重定向（不缓存）
  304 Not Modified：协商缓存命中
  307 Temporary Redirect：临时重定向（保持方法）
  308 Permanent Redirect：永久重定向（保持方法）

4xx 客户端错误：
  400 Bad Request：请求格式错误
  401 Unauthorized：未认证（需要登录）
  403 Forbidden：已认证但无权限
  404 Not Found
  405 Method Not Allowed
  409 Conflict：资源冲突（如用户名已存在）
  429 Too Many Requests：限流

5xx 服务端错误：
  500 Internal Server Error
  502 Bad Gateway：上游服务不可用
  503 Service Unavailable：服务暂时不可用
  504 Gateway Timeout：上游超时
```

---

## 七、WebSocket

```javascript
// WebSocket：全双工、持久连接
const ws = new WebSocket('wss://example.com/ws');

ws.onopen = () => {
  ws.send(JSON.stringify({ type: 'hello', data: 'world' }));
};

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  console.log(msg);
};

ws.onerror = (error) => console.error(error);
ws.onclose = (event) => {
  console.log('Closed:', event.code, event.reason);
  // 心跳重连
  setTimeout(() => reconnect(), 3000);
};

// 心跳机制（保活）
let heartbeatTimer;
function startHeartbeat() {
  heartbeatTimer = setInterval(() => {
    if (ws.readyState === WebSocket.OPEN) {
      ws.send(JSON.stringify({ type: 'ping' }));
    }
  }, 30000);
}

// vs SSE（Server-Sent Events）：服务端单向推送，适合通知/日志流
const sse = new EventSource('/events');
sse.onmessage = (e) => console.log(e.data);
sse.addEventListener('update', (e) => handleUpdate(JSON.parse(e.data)));
```

---

## 面试题

### Q1：HTTP/2 相比 HTTP/1.1 有哪些改进？

**答：**

> HTTP/2 主要解决了 HTTP/1.1 的性能瓶颈，核心改进有四点：

1. **多路复用**：HTTP/1.1 每个请求需要独立连接（或 keep-alive 但有队头阻塞），HTTP/2 在同一个 TCP 连接上并发处理多个请求，彻底解决了应用层的队头阻塞
2. **头部压缩（HPACK）**：HTTP/1.1 每次请求都携带大量重复 Header，HPACK 用静态表+动态表压缩，节省带宽
3. **二进制分帧**：文本协议改为二进制，解析更高效
4. **服务器推送**：服务端可以主动推送关联资源（如推送 CSS/JS），减少往返时间

> 但 HTTP/2 仍有 TCP 层的队头阻塞，HTTP/3 用 QUIC（UDP）彻底解决了这个问题。

---

### Q2：详细说说 HTTPS 的握手过程？

**答（TLS 1.3 版本）**：

> TLS 1.3 简化了握手，只需 1-RTT（1 次往返）：

1. **ClientHello**：客户端发送支持的 TLS 版本、加密套件、随机数（Client Random）、密钥协商参数
2. **ServerHello + Certificate + Finished**：服务端选择加密套件，发送证书（含公钥），发送自己的密钥协商参数，并用私钥签名
3. **客户端验证证书**：检查证书链到 CA 根证书，验证签名有效性、有效期、域名匹配
4. **密钥派生**：双方用 ECDHE 各自计算出相同的会话密钥
5. **Finished**：客户端发送 Finished，后续数据用对称密钥（AES-GCM）加密

> **前向保密**（Perfect Forward Secrecy）：每次会话生成临时密钥，即使私钥泄露，历史通信也无法解密。

---

### Q3：GET 和 POST 的区别？

**答（避免简单回答"GET 传 URL，POST 传 body"）**：

> 本质上是 HTTP 规范定义的**语义**不同：

1. **语义**：GET 是获取资源（安全、幂等），POST 是提交数据（不安全、不幂等）
2. **幂等性**：GET 多次执行结果相同，POST 可能产生副作用（如重复下单）
3. **缓存**：GET 可以被缓存（浏览器/CDN），POST 默认不缓存
4. **数据位置**：GET 参数在 URL 查询字符串，POST 在请求体（但 GET 也可以有 body，POST 也可以有查询参数）
5. **大小限制**：URL 长度受浏览器/服务端限制（约 2-8KB），POST body 无限制（但服务端可配置）
6. **安全性**：URL 会被记录在日志/历史/Referer 中，POST body 相对更私密（但 HTTPS 下两者同等安全）

---

### Q4：cookie、sessionStorage、localStorage 的区别？

**答：**

| | cookie | localStorage | sessionStorage |
|--|--|--|--|
| 生命周期 | 可设置过期时间 | 永久（手动删除）| 标签页关闭清除 |
| 存储大小 | ~4KB | ~5-10MB | ~5MB |
| 随请求发送 | ✅（自动携带）| ❌ | ❌ |
| 跨标签页 | ✅ | ✅ | ❌（当前标签页）|
| 跨域 | 同域（可设 domain）| ❌ | ❌ |
| 安全属性 | HttpOnly, Secure, SameSite | - | - |

```javascript
// Cookie 安全属性
document.cookie = `token=xxx; HttpOnly; Secure; SameSite=Strict; Max-Age=3600`;
// HttpOnly：JS 无法读取（防 XSS 盗 Cookie）
// Secure：只通过 HTTPS 传输
// SameSite=Strict：不跨站发送（防 CSRF）
// SameSite=Lax：导航性跨站 GET 可发送（默认值）
// SameSite=None + Secure：允许跨站（需要 HTTPS）
```
