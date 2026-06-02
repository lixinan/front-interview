# JavaScript 核心知识体系

## 一、数据类型

### 1.1 基本类型 vs 引用类型
**基本类型（8种）**：`undefined`、`null`、`boolean`、`number`、`string`、`symbol`、`bigint`、`object`（object 是引用类型，但 typeof 返回 "object"）

```javascript
// 存储位置
// 基本类型：值存储在栈内存
// 引用类型：引用（指针）在栈，实际数据在堆内存

let a = { x: 1 };
let b = a;       // b 和 a 指向同一个堆地址
b.x = 2;
console.log(a.x); // 2，引用类型赋值是传地址

let c = 'hello';
let d = c;       // d 是 c 的拷贝
d = 'world';
console.log(c);  // 'hello'，基本类型赋值是传值
```

### 1.2 类型判断
```javascript
// typeof：适合基本类型，但 null 和 object 都返回 "object"
typeof 'str'         // 'string'
typeof 42            // 'number'
typeof true          // 'boolean'
typeof undefined     // 'undefined'
typeof Symbol()      // 'symbol'
typeof 42n           // 'bigint'
typeof function(){}  // 'function'
typeof {}            // 'object'
typeof null          // 'object'（历史遗留 bug）
typeof []            // 'object'

// instanceof：基于原型链，只适合引用类型
[] instanceof Array  // true
[] instanceof Object // true

// Object.prototype.toString（最准确）
Object.prototype.toString.call([])        // '[object Array]'
Object.prototype.toString.call(null)      // '[object Null]'
Object.prototype.toString.call(undefined) // '[object Undefined]'
Object.prototype.toString.call(/reg/)     // '[object RegExp]'

// Array.isArray（专用于数组）
Array.isArray([]) // true
```

### 1.3 类型转换
```javascript
// 显式转换
Number('123')   // 123
Number('')      // 0
Number(null)    // 0
Number(undefined) // NaN
Number(true)    // 1
Number(false)   // 0
Number('abc')   // NaN

// 隐式转换（面试热点）
1 + '2'         // '12'（+有字符串时转字符串）
1 - '2'         // -1（- 转数字）
true + 1        // 2
false + 1       // 1
null + 1        // 1
undefined + 1   // NaN
[] + []         // ''
[] + {}         // '[object Object]'
{} + []         // 0（{}被解析为代码块，+[]为0）

// == 宽松相等转换规则（建议用 ===）
null == undefined   // true
null == false       // false
NaN == NaN          // false（NaN不等于自身）
0 == ''             // true
0 == false          // true
'' == false         // true
```

---

## 二、原型与原型链

### 2.1 原型链
```javascript
function Person(name) {
  this.name = name;
}
Person.prototype.greet = function() {
  return `Hi, I'm ${this.name}`;
};

const p = new Person('Alice');

// 原型链：p → Person.prototype → Object.prototype → null
p.__proto__ === Person.prototype           // true
Person.prototype.__proto__ === Object.prototype // true
Object.prototype.__proto__ === null        // true

// 原型链属性查找：先找自身 → 再找 __proto__ → ... → null
p.greet()   // 在 Person.prototype 找到
p.toString() // 在 Object.prototype 找到
```

### 2.2 继承实现
```javascript
// 方案1：ES5 寄生组合继承（最优）
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function() { return `${this.name} speaks`; };

function Dog(name, breed) {
  Animal.call(this, name);  // 继承实例属性
  this.breed = breed;
}
// 继承原型方法，不调用 Animal 构造函数
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() { return `${this.name} barks`; };

// 方案2：ES6 class（语法糖，本质相同）
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} speaks`; }
}
class Dog extends Animal {
  constructor(name, breed) {
    super(name); // 必须在使用 this 前调用
    this.breed = breed;
  }
  bark() { return `${this.name} barks`; }
}
```

### 2.3 `new` 操作符的执行过程
```javascript
function myNew(Constructor, ...args) {
  // 1. 创建空对象，原型指向构造函数 prototype
  const obj = Object.create(Constructor.prototype);
  // 2. 执行构造函数，绑定 this
  const result = Constructor.apply(obj, args);
  // 3. 如果构造函数返回对象则使用它，否则返回 obj
  return result instanceof Object ? result : obj;
}

const p = myNew(Person, 'Alice');
```

---

## 三、作用域与闭包

### 3.1 作用域链
```javascript
// 词法作用域（静态作用域）：作用域在书写时确定，而非运行时
let x = 'global';

function outer() {
  let x = 'outer';
  function inner() {
    console.log(x); // 'outer'，找到最近的 x
  }
  inner();
}
outer();
```

### 3.2 变量提升 vs 暂时性死区
```javascript
// var 提升（声明提升，不含赋值）
console.log(a); // undefined（不报错）
var a = 1;

// let/const 有暂时性死区（TDZ）
console.log(b); // ReferenceError
let b = 2;

// 函数声明完整提升
foo(); // 正常执行
function foo() { console.log('foo'); }

// 函数表达式只提升 var 声明
bar(); // TypeError: bar is not a function
var bar = function() {};
```

### 3.3 闭包
```javascript
// 定义：函数能访问其词法作用域中的变量，即使该函数在作用域外执行
function makeCounter() {
  let count = 0;
  return {
    increment() { count++; },
    decrement() { count--; },
    getCount() { return count; }
  };
}
const counter = makeCounter();
counter.increment();
counter.increment();
counter.getCount(); // 2

// 经典面试题：for 循环 + setTimeout
// 问题版本
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // 输出 3 3 3
}

// 解决方案1：let（块级作用域）
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // 输出 0 1 2
}

// 解决方案2：IIFE 创建闭包
for (var i = 0; i < 3; i++) {
  ((j) => setTimeout(() => console.log(j), 0))(i); // 0 1 2
}

// 解决方案3：bind
for (var i = 0; i < 3; i++) {
  setTimeout(console.log.bind(null, i), 0); // 0 1 2
}

// 闭包应用：函数柯里化
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function(...args2) {
      return curried.apply(this, args.concat(args2));
    };
  };
}
const add = curry((a, b, c) => a + b + c);
add(1)(2)(3); // 6
add(1, 2)(3); // 6
```

---

## 四、this 绑定

```javascript
// 4 种绑定规则（优先级从高到低）

// 1. new 绑定：this = 新创建的对象
function Foo() { this.x = 1; }
const obj = new Foo(); // this → obj

// 2. 显式绑定：call / apply / bind
function greet() { return `Hi, ${this.name}`; }
greet.call({ name: 'Alice' }); // 'Hi, Alice'
greet.apply({ name: 'Bob' }, []); // 'Hi, Bob'
const boundGreet = greet.bind({ name: 'Charlie' });
boundGreet(); // 'Hi, Charlie'

// 3. 隐式绑定：调用时的对象
const obj2 = { name: 'Dave', greet() { return `Hi, ${this.name}`; } };
obj2.greet(); // 'Hi, Dave'
const fn = obj2.greet;
fn(); // 'Hi, undefined'（隐式丢失）

// 4. 默认绑定：this = undefined（严格模式）/ globalThis（非严格）
function test() { console.log(this); }
test(); // window（浏览器非严格模式）

// 箭头函数：没有自己的 this，捕获外层 this（词法 this）
const obj3 = {
  name: 'Eve',
  greet: () => `Hi, ${this.name}`, // this = 外层（window/undefined）
  greetCorrect() {
    const inner = () => `Hi, ${this.name}`; // this = obj3
    return inner();
  }
};
```

### 4.1 手写 call / apply / bind
```javascript
// 手写 call
Function.prototype.myCall = function(context, ...args) {
  context = context ?? globalThis;
  const sym = Symbol('fn');
  context[sym] = this;
  const result = context[sym](...args);
  delete context[sym];
  return result;
};

// 手写 bind
Function.prototype.myBind = function(context, ...args) {
  const fn = this;
  return function(...innerArgs) {
    // 处理 new 调用情况
    if (this instanceof bound) {
      return new fn(...args, ...innerArgs);
    }
    return fn.apply(context, [...args, ...innerArgs]);
  };
  // 维护原型链
  const bound = function(...innerArgs) {
    return fn.apply(
      this instanceof bound ? this : context,
      [...args, ...innerArgs]
    );
  };
  bound.prototype = Object.create(fn.prototype);
  return bound;
};
```

---

## 五、异步编程

### 5.1 事件循环（Event Loop）
```
Call Stack（调用栈）
    ↓ 执行同步代码
Microtask Queue（微任务队列）
    Promise.then / catch / finally
    queueMicrotask
    MutationObserver
    ↓ 调用栈清空后，清空所有微任务
Macrotask Queue（宏任务队列）
    setTimeout / setInterval
    setImmediate（Node.js）
    requestAnimationFrame（浏览器）
    I/O 回调
    ↓ 取一个宏任务，执行，再清空微任务
```

```javascript
console.log('1');                     // 同步

setTimeout(() => console.log('2'), 0); // 宏任务

Promise.resolve()
  .then(() => console.log('3'))        // 微任务
  .then(() => console.log('4'));       // 微任务

console.log('5');                     // 同步

// 输出顺序：1 5 3 4 2
```

### 5.2 Promise
```javascript
// Promise 三种状态：pending → fulfilled / rejected（不可逆）

// 手写 Promise（核心逻辑）
class MyPromise {
  static PENDING = 'pending';
  static FULFILLED = 'fulfilled';
  static REJECTED = 'rejected';

  constructor(executor) {
    this.status = MyPromise.PENDING;
    this.value = undefined;
    this.callbacks = [];

    const resolve = (value) => {
      if (this.status !== MyPromise.PENDING) return;
      this.status = MyPromise.FULFILLED;
      this.value = value;
      this.callbacks.forEach(cb => cb.onFulfilled(value));
    };

    const reject = (reason) => {
      if (this.status !== MyPromise.PENDING) return;
      this.status = MyPromise.REJECTED;
      this.value = reason;
      this.callbacks.forEach(cb => cb.onRejected(reason));
    };

    try {
      executor(resolve, reject);
    } catch (e) {
      reject(e);
    }
  }

  then(onFulfilled, onRejected) {
    onFulfilled = typeof onFulfilled === 'function' ? onFulfilled : v => v;
    onRejected = typeof onRejected === 'function' ? onRejected : r => { throw r; };

    return new MyPromise((resolve, reject) => {
      const handle = (fn, value) => {
        queueMicrotask(() => {
          try {
            const result = fn(value);
            result instanceof MyPromise ? result.then(resolve, reject) : resolve(result);
          } catch (e) {
            reject(e);
          }
        });
      };

      if (this.status === MyPromise.FULFILLED) handle(onFulfilled, this.value);
      else if (this.status === MyPromise.REJECTED) handle(onRejected, this.value);
      else this.callbacks.push({
        onFulfilled: v => handle(onFulfilled, v),
        onRejected: r => handle(onRejected, r)
      });
    });
  }
}

// Promise 常用静态方法
Promise.all([p1, p2, p3])    // 全部 fulfilled 才 resolve，一个 rejected 就 reject
Promise.allSettled([p1, p2]) // 全部结束（不管结果），返回每个的状态
Promise.race([p1, p2])       // 第一个结束的决定结果
Promise.any([p1, p2])        // 第一个 fulfilled，全部 rejected 才 reject
Promise.resolve(value)
Promise.reject(reason)
```

### 5.3 async / await
```javascript
// async 函数总是返回 Promise
// await 暂停执行，等待 Promise resolve

async function fetchUser(id) {
  try {
    const response = await fetch(`/api/user/${id}`);
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Fetch failed:', error);
    throw error;
  }
}

// 并发执行（不要串行 await）
// 不推荐（串行，慢）
const a = await fetchUser(1);
const b = await fetchUser(2);

// 推荐（并发，快）
const [a, b] = await Promise.all([fetchUser(1), fetchUser(2)]);

// for await...of（异步迭代）
async function processStream(stream) {
  for await (const chunk of stream) {
    console.log(chunk);
  }
}
```

---

## 六、深拷贝与浅拷贝

```javascript
// 浅拷贝方案
const shallow1 = Object.assign({}, obj);
const shallow2 = { ...obj };
const shallow3 = arr.slice();
const shallow4 = [...arr];

// 深拷贝方案

// 1. JSON.parse(JSON.stringify())
// 缺点：不支持 undefined、function、Symbol、RegExp、Date、循环引用
const deep1 = JSON.parse(JSON.stringify(obj));

// 2. structuredClone（原生，推荐）
// 支持 Date、RegExp、Map、Set、ArrayBuffer，但不支持 function
const deep2 = structuredClone(obj);

// 3. 手写深拷贝（支持循环引用）
function deepClone(obj, map = new WeakMap()) {
  if (obj === null || typeof obj !== 'object') return obj;
  if (obj instanceof Date) return new Date(obj);
  if (obj instanceof RegExp) return new RegExp(obj);
  if (map.has(obj)) return map.get(obj); // 处理循环引用
  
  const clone = Array.isArray(obj) ? [] : {};
  map.set(obj, clone);
  
  for (const key of Reflect.ownKeys(obj)) {
    clone[key] = deepClone(obj[key], map);
  }
  return clone;
}
```

---

## 七、常用手写函数

### 7.1 防抖（debounce）
```javascript
// 触发后等待 delay ms，如果期间再次触发则重新计时
function debounce(fn, delay, immediate = false) {
  let timer = null;
  return function(...args) {
    if (timer) clearTimeout(timer);
    if (immediate && !timer) {
      fn.apply(this, args); // 立即执行
    }
    timer = setTimeout(() => {
      if (!immediate) fn.apply(this, args);
      timer = null;
    }, delay);
  };
}

// 使用场景：搜索框输入、window resize、表单验证
const handleSearch = debounce(search, 300);
```

### 7.2 节流（throttle）
```javascript
// 单位时间内只执行一次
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

// 使用场景：scroll、mousemove、拖拽、游戏帧更新
window.addEventListener('scroll', throttle(onScroll, 200));
```

### 7.3 函数组合（compose/pipe）
```javascript
// compose：从右到左执行
const compose = (...fns) => x => fns.reduceRight((v, f) => f(v), x);

// pipe：从左到右执行
const pipe = (...fns) => x => fns.reduce((v, f) => f(v), x);

const double = x => x * 2;
const addOne = x => x + 1;
const square = x => x * x;

compose(square, addOne, double)(3); // square(addOne(double(3))) = square(addOne(6)) = square(7) = 49
pipe(double, addOne, square)(3);    // square(addOne(double(3))) = 49（同上，顺序相反）
```

### 7.4 数组扁平化
```javascript
// 原生
[1, [2, [3, [4]]]].flat(Infinity);

// 手写递归
function flatten(arr) {
  return arr.reduce((acc, val) => 
    Array.isArray(val) ? acc.concat(flatten(val)) : acc.concat(val), 
  []);
}

// 迭代版
function flattenIterative(arr) {
  const stack = [...arr];
  const result = [];
  while (stack.length) {
    const item = stack.shift();
    if (Array.isArray(item)) stack.unshift(...item);
    else result.push(item);
  }
  return result;
}
```

### 7.5 数组去重
```javascript
// Set（最简洁）
const unique = arr => [...new Set(arr)];

// Map（可处理 NaN、-0 等特殊值）
function uniqueWithMap(arr) {
  const map = new Map();
  return arr.filter(item => {
    if (map.has(item)) return false;
    map.set(item, true);
    return true;
  });
}

// 自定义比较（对象去重）
function uniqueByKey(arr, key) {
  const seen = new Set();
  return arr.filter(item => {
    const val = item[key];
    if (seen.has(val)) return false;
    seen.add(val);
    return true;
  });
}
```

---

## 八、内存管理与垃圾回收

```javascript
// 标记清除（现代引擎主要算法）
// 从根（global/window）出发，标记所有可达对象，未被标记的清除

// 常见内存泄漏场景
// 1. 全局变量
function leak() { leakedVar = 'oops'; } // 没有 var/let/const，挂在 window 上

// 2. 定时器未清除
const timer = setInterval(() => { /* 引用了外部对象 */ }, 1000);
// 需要：clearInterval(timer)

// 3. 事件监听未移除
element.addEventListener('click', handler);
// 需要：element.removeEventListener('click', handler)

// 4. 闭包引用大对象
function outer() {
  const bigData = new Array(1000000).fill('x');
  return function inner() {
    // 如果 inner 长期存活，bigData 无法被回收
    console.log(bigData.length);
  };
}

// WeakMap / WeakSet：弱引用，不阻止 GC
const cache = new WeakMap(); // key 被 GC 后，对应 entry 自动删除
```
