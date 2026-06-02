# ES6+ 新特性知识体系与面试题

## 一、let / const / var 对比

```javascript
// var：函数作用域、变量提升、可重复声明、全局挂载到 window
var x = 1;
window.x === 1; // true

// let：块级作用域、TDZ（暂时性死区）、不可重复声明
// const：块级作用域、声明时必须赋值、引用不可变（对象内部可变）

// 块级作用域示例
{
  let a = 1;
  const b = 2;
  var c = 3;
}
// a, b 不可访问；c 可以访问

// TDZ（暂时性死区）
console.log(a); // ReferenceError
let a = 1;
```

---

## 二、解构赋值

```javascript
// 数组解构
const [a, b, ...rest] = [1, 2, 3, 4, 5];
// a=1, b=2, rest=[3,4,5]

// 跳过元素
const [, second, , fourth] = [1, 2, 3, 4];

// 默认值
const [x = 10, y = 20] = [5];
// x=5, y=20

// 对象解构
const { name, age, address: { city } } = user;

// 重命名
const { name: userName, age: userAge = 18 } = user;

// 函数参数解构
function render({ title = 'Default', content, footer = '' } = {}) {
  return `${title}: ${content} ${footer}`;
}

// 交换变量
let m = 1, n = 2;
[m, n] = [n, m];
```

---

## 三、模板字符串

```javascript
// 基本用法
const greeting = `Hello, ${name}!`;

// 多行
const html = `
  <div>
    <p>${content}</p>
  </div>
`;

// 标签模板（高级用法）
function highlight(strings, ...values) {
  return strings.reduce((result, str, i) => {
    const value = values[i - 1];
    return result + (value ? `<mark>${value}</mark>` : '') + str;
  });
}
const name = 'Alice';
highlight`Hello ${name}, welcome!`;
// 'Hello <mark>Alice</mark>, welcome!'

// 实际应用：SQL 注入防御
function sql(strings, ...values) {
  return strings.reduce((query, str, i) => {
    const value = values[i - 1];
    return query + (value !== undefined ? db.escape(value) : '') + str;
  });
}
```

---

## 四、函数新特性

```javascript
// 默认参数
function createUser(name, role = 'user', active = true) {}

// 剩余参数（rest）
function sum(...nums) {
  return nums.reduce((a, b) => a + b, 0);
}

// 展开运算符（spread）
const arr = [1, 2, 3];
Math.max(...arr); // 3

// 对象展开（ES2018）
const defaults = { color: 'red', size: 'M' };
const options = { ...defaults, color: 'blue' }; // { color: 'blue', size: 'M' }

// 箭头函数
// 1. 没有自己的 this、arguments、new.target
// 2. 不能作为构造函数（不能 new）
// 3. 没有 prototype 属性
const add = (a, b) => a + b;
const getObj = () => ({ key: 'value' }); // 返回对象需用括号包裹
```

---

## 五、Symbol

```javascript
// 每个 Symbol 都是唯一的
const sym1 = Symbol('description');
const sym2 = Symbol('description');
sym1 === sym2; // false

// 用途1：对象唯一属性键（避免属性名冲突）
const ID = Symbol('id');
const user = { [ID]: 123, name: 'Alice' };
user[ID]; // 123

// 用途2：常量枚举
const Status = {
  PENDING: Symbol('pending'),
  SUCCESS: Symbol('success'),
  FAIL: Symbol('fail')
};

// 用途3：内置 Well-known Symbols
class MyArray {
  [Symbol.iterator]() {
    // 自定义迭代器
  }
  
  static [Symbol.hasInstance](instance) {
    return Array.isArray(instance);
  }
}

// Symbol 不会被普通枚举
const obj = { [Symbol('key')]: 1, name: 2 };
Object.keys(obj);             // ['name']
Object.getOwnPropertyNames(obj); // ['name']
Object.getOwnPropertySymbols(obj); // [Symbol(key)]
Reflect.ownKeys(obj);          // ['name', Symbol(key)]

// 全局共享 Symbol
const shared = Symbol.for('app.id');
Symbol.for('app.id') === shared; // true
Symbol.keyFor(shared); // 'app.id'
```

---

## 六、迭代器与生成器

```javascript
// 迭代器协议
const range = {
  from: 1,
  to: 5,
  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;
    return {
      next() {
        if (current <= last) {
          return { value: current++, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
};
[...range]; // [1, 2, 3, 4, 5]
for (const n of range) console.log(n);

// 生成器函数（Generator）
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}
const fib = fibonacci();
fib.next(); // { value: 0, done: false }
fib.next(); // { value: 1, done: false }

// 生成器用于异步控制流（async/await 的前身）
function* asyncFlow() {
  const data = yield fetch('/api/user');
  const detail = yield fetch(`/api/detail/${data.id}`);
  return detail;
}
```

---

## 七、Proxy 与 Reflect

```javascript
// Proxy：拦截对象操作（Vue3 响应式的基础）
const handler = {
  get(target, key, receiver) {
    console.log(`读取 ${key}`);
    return Reflect.get(target, key, receiver);
  },
  set(target, key, value, receiver) {
    console.log(`设置 ${key} = ${value}`);
    // 数据验证
    if (key === 'age' && typeof value !== 'number') {
      throw new TypeError('age must be a number');
    }
    return Reflect.set(target, key, value, receiver);
  },
  deleteProperty(target, key) {
    console.log(`删除 ${key}`);
    return Reflect.deleteProperty(target, key);
  },
  has(target, key) {
    return key in target;
  }
};

const user = new Proxy({}, handler);
user.name = 'Alice'; // 设置 name = Alice
user.name;           // 读取 name

// 实际应用：响应式数据
function reactive(data) {
  return new Proxy(data, {
    set(target, key, value) {
      const result = Reflect.set(target, key, value);
      // 触发更新
      trigger(target, key);
      return result;
    },
    get(target, key) {
      // 依赖收集
      track(target, key);
      return Reflect.get(target, key);
    }
  });
}

// Reflect：与 Proxy handler 同名方法，语义更清晰
Reflect.ownKeys(obj);    // 等价 Object.getOwnPropertyNames + Symbols
Reflect.has(obj, 'key'); // 等价 'key' in obj
Reflect.deleteProperty(obj, 'key'); // 等价 delete obj.key
```

---

## 八、模块化（ES Modules）

```javascript
// 具名导出
export const PI = 3.14159;
export function add(a, b) { return a + b; }
export class EventEmitter { /* ... */ }

// 默认导出（一个模块只有一个）
export default class App {}

// 导入
import App from './app.js';
import { add, PI } from './math.js';
import { add as mathAdd } from './math.js'; // 重命名
import * as math from './math.js';          // 命名空间

// 动态导入（代码分割的基础）
const module = await import('./heavy-module.js');
// 或
import('./heavy-module.js').then(m => m.default);

// Re-export（桶导出，常用于 index.js 聚合）
export { add, PI } from './math.js';
export { default as App } from './app.js';
export * from './utils.js';
```

**ES Module vs CommonJS**：

| | ESM | CJS |
|--|--|--|
| 加载时机 | 编译时静态分析 | 运行时动态加载 |
| 导出 | 实时绑定（引用） | 值的拷贝 |
| 顶层 await | 支持 | 不支持 |
| Tree Shaking | 支持 | 不支持 |
| 异步加载 | 支持 | 不支持 |

---

## 九、可选链与空值合并

```javascript
// 可选链 ?.
const city = user?.address?.city;           // 不报错，返回 undefined
const first = arr?.[0];                     // 数组
const result = obj?.method?.();             // 方法调用

// 空值合并 ?? （只有 null 和 undefined 才走右边）
const name = user.name ?? 'Anonymous';
// 注意区别于 ||（0、false、'' 也会走右边）
const count = data.count ?? 0;  // data.count = 0 时返回 0
const count2 = data.count || 0; // data.count = 0 时返回 0（错误！）

// 可选链 + 空值合并
const value = obj?.deeply?.nested?.value ?? 'default';

// 赋值运算符
user.name ??= 'default'; // 仅 null/undefined 时赋值
count ||= 1;              // falsy 时赋值
flag &&= transform(flag); // truthy 时赋值
```

---

## 十、ES2022+ 新特性

```javascript
// 1. Array.at()
[1, 2, 3].at(-1); // 3（最后一个元素）

// 2. Object.hasOwn()（替代 hasOwnProperty）
Object.hasOwn(obj, 'key');

// 3. 类字段（Class Fields）
class Counter {
  #count = 0;          // 私有字段
  static #instances = 0; // 静态私有字段
  
  increment() { this.#count++; }
  get value() { return this.#count; }
  
  static create() {
    Counter.#instances++;
    return new Counter();
  }
}

// 4. 顶层 await（在模块顶层使用 await）
const data = await fetch('/api').then(r => r.json());

// 5. Error.cause
throw new Error('操作失败', { cause: originalError });

// 6. Array.from 的 flat/flatMap
[1, [2, 3], [4, [5]]].flat(2); // [1, 2, 3, 4, 5]
[1, 2, 3].flatMap(x => [x, x * 2]); // [1, 2, 2, 4, 3, 6]

// 7. Promise.any（ES2021）
const first = await Promise.any([slowFetch, fastFetch]); // 第一个成功的
```

---

## 面试题：说说你知道的 ES6+ 新特性？（话术参考）

**答：**

> ES6 是 JavaScript 发展的重大里程碑，我在日常开发中用得比较多的有这几类：

**语法层面**：
- `let/const` 块级作用域解决了 `var` 变量提升的坑
- 箭头函数简化了 this 绑定，解决了回调函数 this 丢失的问题
- 解构赋值大幅简化了对象和数组的取值操作
- 模板字符串告别了字符串拼接

**异步编程**：
- `Promise` 解决了回调地狱
- `async/await` 让异步代码看起来和同步一样清晰

**模块化**：
- ES Module 的静态分析特性支持 Tree Shaking，是现代打包工具的基础

**数据结构**：
- `Map/Set` 提供了更完善的集合操作
- `WeakMap/WeakRef` 支持弱引用，解决内存泄漏问题

**元编程**：
- `Proxy/Reflect` 是 Vue3 响应式系统的核心
- `Symbol` 解决了属性名冲突问题

**比较喜欢的新特性**：可选链 `?.` 和空值合并 `??` 极大减少了防御性代码的书写量；`structuredClone` 原生深拷贝；类私有字段 `#` 真正实现了封装。
