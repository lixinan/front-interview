# TypeScript 知识体系与面试题

## 一、类型系统基础

```typescript
// 基本类型
const str: string = 'hello';
const num: number = 42;
const bool: boolean = true;
const big: bigint = 100n;
const sym: symbol = Symbol('id');
const nothing: null = null;
const notDefined: undefined = undefined;

// 特殊类型
let anything: any;        // 关闭类型检查，慎用
let unknown: unknown;     // 类型安全的 any，使用前需类型收窄
let noReturn: never;      // 永不返回（抛异常/死循环函数的返回类型）
let obj: object;          // 非原始类型
const emptyTuple: [] = [];

// 字面量类型
type Direction = 'up' | 'down' | 'left' | 'right';
type DiceValue = 1 | 2 | 3 | 4 | 5 | 6;

// 数组
const nums: number[] = [1, 2, 3];
const strs: Array<string> = ['a', 'b'];

// 元组（Tuple）
const point: [number, number] = [10, 20];
const entry: [string, number, boolean?] = ['key', 1]; // 可选元素
```

---

## 二、接口 vs 类型别名

```typescript
// interface：可合并声明、更适合描述对象形状
interface User {
  id: number;
  name: string;
  email?: string;      // 可选属性
  readonly token: string; // 只读
}

// 接口继承
interface Admin extends User {
  permissions: string[];
}

// 接口合并（声明合并）
interface Window {
  myCustomProp: string;
}

// type alias：可以是任何类型，包括基本类型、联合、交叉
type ID = string | number;
type Point = { x: number; y: number };
type Callback<T> = (value: T) => void;

// 交叉类型（&）
type AdminUser = User & { permissions: string[] };

// 区别：interface 用于对象结构描述，type 用于复杂类型组合
// 优先使用 interface，需要联合/交叉类型时用 type
```

---

## 三、泛型

```typescript
// 基础泛型
function identity<T>(arg: T): T {
  return arg;
}
identity<string>('hello'); // 显式
identity(42);              // 推断

// 泛型接口
interface Repository<T> {
  findById(id: number): Promise<T>;
  findAll(): Promise<T[]>;
  create(data: Omit<T, 'id'>): Promise<T>;
  update(id: number, data: Partial<T>): Promise<T>;
  delete(id: number): Promise<void>;
}

// 泛型约束
interface Identifiable { id: number; }

function getById<T extends Identifiable>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}

// 多个类型参数
function merge<T extends object, U extends object>(obj1: T, obj2: U): T & U {
  return { ...obj1, ...obj2 };
}

// 泛型默认值
interface Container<T = string> {
  value: T;
}

// keyof 约束
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
getProperty({ name: 'Alice', age: 30 }, 'name'); // string

// 条件类型与 infer
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type Parameters<T> = T extends (...args: infer P) => any ? P : never;

// 实际示例
type UnpackPromise<T> = T extends Promise<infer U> ? U : T;
type Awaited<T> = T extends Promise<infer U> ? Awaited<U> : T; // 递归
```

---

## 四、工具类型（Utility Types）

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'user';
  createdAt: Date;
}

// Partial<T>：所有属性变为可选
type UpdateUser = Partial<User>;

// Required<T>：所有属性变为必填
type RequiredUser = Required<Partial<User>>;

// Readonly<T>：所有属性变为只读
type ReadonlyUser = Readonly<User>;

// Pick<T, K>：选取部分属性
type UserPreview = Pick<User, 'id' | 'name'>;

// Omit<T, K>：排除部分属性
type CreateUserDto = Omit<User, 'id' | 'createdAt'>;

// Record<K, V>：构建键值对类型
type RolePermissions = Record<User['role'], string[]>;

// Exclude<T, U>：从联合类型中排除
type NonAdmin = Exclude<User['role'], 'admin'>; // 'user'

// Extract<T, U>：从联合类型中提取
type AdminRole = Extract<User['role'], 'admin'>; // 'admin'

// NonNullable<T>：排除 null 和 undefined
type SafeString = NonNullable<string | null | undefined>; // string

// ReturnType<T>：获取函数返回类型
function createUser() { return { id: 1, name: 'Alice' }; }
type CreatedUser = ReturnType<typeof createUser>;

// Parameters<T>：获取函数参数类型元组
type CreateUserParams = Parameters<typeof createUser>;

// InstanceType<T>：获取类实例类型
class MyService { doSomething() {} }
type MyServiceInstance = InstanceType<typeof MyService>;

// 手写工具类型
type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyRecord<K extends keyof any, V> = { [P in K]: V };
type MyOmit<T, K extends keyof T> = MyPick<T, Exclude<keyof T, K>>;
```

---

## 五、类型收窄（Type Narrowing）

```typescript
// 1. typeof 收窄
function process(value: string | number) {
  if (typeof value === 'string') {
    return value.toUpperCase(); // 这里是 string
  }
  return value.toFixed(2); // 这里是 number
}

// 2. instanceof 收窄
function handleError(error: unknown) {
  if (error instanceof Error) {
    console.error(error.message);
  } else {
    console.error(String(error));
  }
}

// 3. in 收窄
interface Cat { meow(): void; }
interface Dog { bark(): void; }
function makeSound(animal: Cat | Dog) {
  if ('meow' in animal) {
    animal.meow();
  } else {
    animal.bark();
  }
}

// 4. 可辨识联合（Discriminated Union）
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; side: number }
  | { kind: 'rectangle'; width: number; height: number };

function getArea(shape: Shape): number {
  switch (shape.kind) {
    case 'circle': return Math.PI * shape.radius ** 2;
    case 'square': return shape.side ** 2;
    case 'rectangle': return shape.width * shape.height;
    default:
      const _exhaustive: never = shape; // 穷举检查
      throw new Error(`Unhandled shape: ${_exhaustive}`);
  }
}

// 5. 自定义类型守卫（Type Guard）
function isUser(value: unknown): value is User {
  return typeof value === 'object' && value !== null && 'id' in value && 'name' in value;
}

// 6. asserts 断言函数
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== 'string') {
    throw new Error('Not a string');
  }
}
```

---

## 六、装饰器（Decorators）

```typescript
// 类装饰器
function sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

// 带参数的装饰器工厂
function Component(options: { selector: string; template: string }) {
  return function(constructor: Function) {
    constructor.prototype.__component = options;
  };
}

// 方法装饰器
function log(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const originalMethod = descriptor.value;
  descriptor.value = function(...args: any[]) {
    console.log(`调用 ${propertyKey}，参数:`, args);
    const result = originalMethod.apply(this, args);
    console.log(`返回:`, result);
    return result;
  };
  return descriptor;
}

// 属性装饰器
function required(target: any, propertyKey: string) {
  let value: any;
  Object.defineProperty(target, propertyKey, {
    get: () => value,
    set: (newValue) => {
      if (newValue === null || newValue === undefined) {
        throw new Error(`${propertyKey} is required`);
      }
      value = newValue;
    }
  });
}

@sealed
@Component({ selector: 'app-user', template: '<div>User</div>' })
class UserComponent {
  @required
  name: string;

  @log
  greet(message: string) {
    return `Hello, ${this.name}: ${message}`;
  }
}
```

---

## 七、高级类型技巧

```typescript
// 模板字面量类型（Template Literal Types）
type EventName = 'click' | 'focus' | 'blur';
type EventHandler = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur'

type CSSProperty = 'margin' | 'padding' | 'border';
type Direction2 = 'Top' | 'Right' | 'Bottom' | 'Left';
type CSSWithDirection = `${CSSProperty}${Direction2}`;
// 'marginTop' | 'marginRight' | ... | 'borderLeft'

// 递归类型
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

type DeepReadonly<T> = T extends object
  ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;

// 路径类型（实际框架中常见）
type Path<T, K extends keyof T = keyof T> = K extends string
  ? T[K] extends Record<string, any>
    ? `${K}` | `${K}.${Path<T[K]>}`
    : `${K}`
  : never;

type UserPath = Path<User>; // 'id' | 'name' | 'email' | 'role' | 'createdAt'
```

---

## 面试题

### Q1：`any` vs `unknown` vs `never` 的区别？

**答：**

> - `any`：关闭类型检查，可以赋值给任何类型，也可以接受任何类型赋值。是逃生出口，尽量避免
> - `unknown`：类型安全的 `any`。可以接受任何类型赋值，但使用前必须通过类型收窄（typeof/instanceof/类型断言）
> - `never`：不可能的类型。用于永不返回的函数（抛异常、死循环）和穷举检查

```typescript
function coerce(value: any) {
  value.anything(); // any 不报错，但运行时可能崩溃
}

function safe(value: unknown) {
  // value.anything(); // 错误！必须先收窄
  if (typeof value === 'string') {
    value.toUpperCase(); // 正确
  }
}

function exhaustive(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}
```

---

### Q2：`interface` 和 `type` 的区别，什么时候用哪个？

**答：**

> 两者功能有很大重叠，核心区别：

| | interface | type |
|--|--|--|
| 声明合并 | ✅ 支持 | ❌ 不支持（会报错）|
| 描述对象 | ✅ 主要用途 | ✅ 支持 |
| 联合/交叉类型 | ❌ | ✅ |
| 元组、基本类型别名 | ❌ | ✅ |
| 扩展方式 | `extends` | `&` 交叉类型 |
| 报错信息可读性 | 较好 | 可能很复杂 |

**选择原则**：
- 描述**对象形状/类**用 `interface`（扩展性更好）
- 需要**联合类型、元组、基本类型别名**用 `type`
- 库的公共 API 用 `interface`（允许用户扩展）

---

### Q3：如何手写 `Partial`、`Pick`、`Omit`？

**答：**

```typescript
// Partial
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

// Required（去掉可选修饰符）
type MyRequired<T> = {
  [K in keyof T]-?: T[K];
};

// Pick
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};

// Omit（用 Exclude 从 keyof 中排除）
type MyOmit<T, K extends keyof T> = {
  [P in Exclude<keyof T, K>]: T[P];
};
// 更简洁
type MyOmit2<T, K extends keyof T> = MyPick<T, Exclude<keyof T, K>>;
```

---

### Q4：泛型约束 `extends` 和继承 `extends` 的区别？

**答：**

```typescript
// 继承 extends：B 继承 A 的所有属性方法
class B extends A {}

// 泛型约束 extends：T 必须满足（兼容）某种形状，限制泛型的范围
function getLength<T extends { length: number }>(arg: T): number {
  return arg.length;
}
getLength([1, 2, 3]);  // OK
getLength('hello');    // OK
getLength(42);         // Error，number 没有 length

// 条件类型中的 extends：检查类型是否可赋值给
type IsString<T> = T extends string ? true : false;
type A = IsString<string>; // true
type B = IsString<number>; // false
```

---

### Q5：`tsconfig.json` 常用配置解释？

**答：**

```json
{
  "compilerOptions": {
    "target": "ES2020",        // 编译输出的 JS 版本
    "module": "ESNext",        // 模块系统
    "lib": ["ES2020", "DOM"],  // 包含的类型定义库
    "strict": true,            // 开启所有严格检查（推荐）
    "strictNullChecks": true,  // null/undefined 不能赋值给其他类型
    "noImplicitAny": true,     // 禁止隐式 any
    "esModuleInterop": true,   // 允许 import React from 'react'
    "paths": {                 // 路径别名
      "@/*": ["src/*"]
    },
    "baseUrl": ".",
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,       // 生成 .d.ts 文件
    "sourceMap": true,         // 生成 sourcemap
    "experimentalDecorators": true, // 开启装饰器
    "skipLibCheck": true       // 跳过 .d.ts 文件检查（提升编译速度）
  }
}
```
