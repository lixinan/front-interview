# JavaScript 核心面试题

## Q1：解释原型链，`__proto__` 和 `prototype` 的区别？

**答：**

> 每个对象都有一个内部属性 `[[Prototype]]`（通过 `__proto__` 访问），指向它的原型对象。属性查找时会沿着这条链向上找，直到 `Object.prototype.__proto__ === null`，这就是原型链。

- `prototype`：**函数特有**的属性，是实例的原型模板
- `__proto__`：**对象特有**的属性，指向创建它的构造函数的 `prototype`

```javascript
function Dog(name) { this.name = name; }
const d = new Dog('Rex');

d.__proto__ === Dog.prototype           // true
Dog.prototype.__proto__ === Object.prototype // true
d.__proto__.__proto__ === Object.prototype   // true

// 推荐用 Object.getPrototypeOf 替代 __proto__
Object.getPrototypeOf(d) === Dog.prototype // true
```

---

## Q2：说说 `this` 的绑定规则？

**答：**

> `this` 是运行时绑定的，取决于函数的调用方式，优先级：`new` > `call/apply/bind` > 对象方法调用 > 默认绑定

1. **new 绑定**：`this` 指向新创建的实例对象
2. **显式绑定**：`call/apply/bind` 指定 `this`
3. **隐式绑定**：`obj.fn()` 中 `this` 指向 `obj`
4. **默认绑定**：独立调用，严格模式为 `undefined`，非严格为 `globalThis`
5. **箭头函数**：没有自己的 `this`，继承外层词法 `this`，且无法被 `call/bind` 改变

```javascript
// 隐式绑定丢失（常见坑）
const obj = { name: 'test', fn() { console.log(this.name); } };
const fn = obj.fn;
fn(); // undefined，this 丢失

// 解决：bind 固定 this
const fn2 = obj.fn.bind(obj);
fn2(); // 'test'
```

---

## Q3：什么是闭包，有什么用，有什么问题？

**答：**

> 闭包是函数和其词法环境的结合。当内部函数引用了外部函数的变量，即使外部函数已经返回，这些变量也不会被回收，这就是闭包。

**用途**：
- 数据私有化（模块模式）
- 函数工厂、柯里化
- 记忆化（memoize）
- 防抖/节流实现

**问题**：
- 内存泄漏：闭包持有外部变量引用，阻止 GC
- 变量共享导致意外行为（for 循环 var 经典问题）

```javascript
// 数据私有化
function createStore(initialState) {
  let state = initialState;
  return {
    getState: () => state,
    setState: (newState) => { state = { ...state, ...newState }; }
  };
}
```

---

## Q4：说说事件循环（Event Loop），微任务和宏任务的区别？

**答：**

> JavaScript 是单线程的，通过事件循环处理异步操作。调用栈清空后，先清空所有微任务，再取一个宏任务执行，如此循环。

- **微任务**（高优先级）：`Promise.then`、`queueMicrotask`、`MutationObserver`、`async/await` 的后续
- **宏任务**（低优先级）：`setTimeout`、`setInterval`、`requestAnimationFrame`、I/O 回调

```javascript
// 经典考题
async function async1() {
  console.log('A1 start');          // 2
  await async2();
  console.log('A1 end');            // 6（微任务）
}
async function async2() {
  console.log('A2');                // 3
}
console.log('start');               // 1
setTimeout(() => console.log('timeout'), 0); // 8（宏任务）
async1();
new Promise(resolve => {
  console.log('Promise');           // 4
  resolve();
}).then(() => console.log('then')); // 7（微任务）
console.log('end');                 // 5

// 输出：start → A1 start → A2 → Promise → end → A1 end → then → timeout
```

---

## Q5：`Promise.all` vs `Promise.allSettled` vs `Promise.race` vs `Promise.any`？

**答：**

| 方法 | 成功条件 | 失败条件 | 返回值 |
|------|----------|----------|--------|
| `all` | 全部 fulfilled | 任一 rejected | fulfilled 数组 / rejected reason |
| `allSettled` | 全部结束 | 不会 reject | `{status, value/reason}` 数组 |
| `race` | 最快的那个 | 最快的 rejected | 最快的结果 |
| `any` | 任一 fulfilled | 全部 rejected | 第一个 fulfilled / AggregateError |

```javascript
// 实际应用：接口超时控制
const timeout = (ms) => new Promise((_, reject) => 
  setTimeout(() => reject(new Error('Timeout')), ms)
);

Promise.race([fetch('/api/data'), timeout(5000)])
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

---

## Q6：手写防抖和节流，说说使用场景？

**答：**

```javascript
// 防抖：触发后等 delay ms，期间重新触发则重置计时器
// 场景：搜索框联想、表单实时验证、窗口 resize 后执行
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// 节流：单位时间内最多执行一次
// 场景：scroll 事件、mousemove、射击游戏按钮、API 频率限制
function throttle(fn, interval) {
  let lastTime = 0;
  return function(...args) {
    const now = Date.now();
    if (now - lastTime >= interval) {
      lastTime = now;
      fn.apply(this, args);
    }
  };
}
```

> 区别：防抖是"最后一次"，节流是"固定频率"。比如搜索框用防抖（等用户停止输入），滚动加载用节流（固定频率检查位置）。

---

## Q7：深拷贝和浅拷贝的区别？如何实现深拷贝？

**答：**

> 浅拷贝只复制对象的第一层属性，嵌套对象仍共享引用；深拷贝递归复制所有层级，两个对象完全独立。

```javascript
// 现代首选：structuredClone（原生支持，覆盖大多数场景）
const deep = structuredClone(obj);
// 不支持：function、Symbol、DOM 节点、class 实例方法

// 手写支持循环引用
function deepClone(obj, map = new WeakMap()) {
  if (obj === null || typeof obj !== 'object') return obj;
  if (obj instanceof Date) return new Date(obj);
  if (obj instanceof RegExp) return new RegExp(obj);
  if (map.has(obj)) return map.get(obj); // 循环引用处理
  
  const clone = Array.isArray(obj) ? [] : {};
  map.set(obj, clone);
  
  for (const key of Reflect.ownKeys(obj)) {
    clone[key] = deepClone(obj[key], map);
  }
  return clone;
}
```

---

## Q8：`==` 和 `===` 的区别？什么情况下用 `==`？

**答：**

- `===`（严格相等）：类型和值都相同
- `==`（宽松相等）：类型不同时会做隐式转换

> 原则上**始终用 `===`**，只有一个例外：`null == undefined` 可以用 `==` 同时判断两者。

```javascript
// 唯一推荐使用 == 的场景
if (value == null) { // 等价于 value === null || value === undefined
  // 处理空值
}
```

---

## Q9：说说垃圾回收机制，什么场景会造成内存泄漏？

**答：**

> 现代 JS 引擎主要使用**标记清除**：从根（globalThis）出发，标记所有可达对象，未标记的在下次 GC 时清除。

**常见内存泄漏场景**：

```javascript
// 1. 意外全局变量
function fn() { leak = 'oops'; } // 没有声明关键字

// 2. 定时器未清除
const timer = setInterval(fn, 1000);
// 忘记 clearInterval(timer)

// 3. 事件监听未移除
el.addEventListener('click', bigHandler);
// 忘记 removeEventListener

// 4. 闭包持有大对象
function createLeak() {
  const bigArr = new Array(10000).fill('data');
  return () => bigArr.length; // 闭包阻止 GC
}

// 5. DOM 引用未清除
let detachedNode;
function cacheNode() {
  detachedNode = document.querySelector('.node'); // 节点从 DOM 移除后，引用仍在
}
```

---

## Q10：`Object.freeze()` 和 `const` 的区别？

**答：**

- `const`：限制**变量绑定**不可重新赋值，但对象内部属性可修改
- `Object.freeze()`：**浅冻结**对象，属性不可新增、删除、修改

```javascript
const obj = { a: 1, b: { c: 2 } };
obj.a = 10;    // 修改成功（const 只防重新赋值）
obj = {};      // TypeError

Object.freeze(obj);
obj.a = 100;   // 静默失败（严格模式报错）
obj.b.c = 100; // 成功！freeze 是浅冻结

// 深冻结
function deepFreeze(obj) {
  Object.getOwnPropertyNames(obj).forEach(name => {
    if (typeof obj[name] === 'object' && obj[name] !== null) {
      deepFreeze(obj[name]);
    }
  });
  return Object.freeze(obj);
}
```

---

## Q11：说说 `Map` vs `Object`，`Set` vs `Array` 的区别及使用场景？

**答：**

**Map vs Object**：

| | Map | Object |
|--|--|--|
| key 类型 | 任意类型 | string/Symbol |
| 有序迭代 | 插入顺序 | 不保证（整数 key 除外）|
| 大小获取 | `.size` | `Object.keys().length` |
| 原型污染 | 无 | 有（原型链上有方法） |
| 序列化 | 不支持 JSON | 原生支持 |

```javascript
// Map 适用场景：频繁增删、非字符串key、需要保证顺序
const map = new Map();
map.set(objKey, 'value'); // 对象作为 key

// WeakMap：key 为对象，弱引用，不阻止 GC，适合做缓存/元数据
const cache = new WeakMap();
cache.set(domElement, { data: 'extra info' });
```

**Set vs Array**：

```javascript
// Set 适合去重、集合运算
const set = new Set([1, 2, 2, 3]); // {1, 2, 3}

// 交集
const intersection = new Set([...a].filter(x => b.has(x)));
// 并集
const union = new Set([...a, ...b]);
// 差集
const difference = new Set([...a].filter(x => !b.has(x)));
```

---

## Q12：手写 `Promise.all`？

**答：**

```javascript
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    if (!Array.isArray(promises)) {
      return reject(new TypeError('promises must be an array'));
    }
    if (promises.length === 0) return resolve([]);
    
    const results = new Array(promises.length);
    let resolvedCount = 0;
    
    promises.forEach((promise, index) => {
      Promise.resolve(promise).then(value => {
        results[index] = value;
        resolvedCount++;
        if (resolvedCount === promises.length) {
          resolve(results);
        }
      }).catch(reject);
    });
  });
}
```
