# 18 - TypeScript 高级类型与工程化实践

> 泛型约束、条件类型、infer、类型体操、工程配置全覆盖。

---

## 一、泛型进阶

### 泛型约束与默认值

```typescript
// 约束：T 必须有 id 字段
function findById<T extends { id: string | number }>(list: T[], id: T['id']): T | undefined {
  return list.find(item => item.id === id);
}

// 多重约束
function merge<T extends object, U extends object>(target: T, source: U): T & U {
  return { ...target, ...source };
}

// 泛型默认值（类似函数参数默认值）
interface ApiResponse<T = unknown> {
  data: T;
  code: number;
  message: string;
}

// 泛型工厂模式
function createStore<S extends object>(initialState: S) {
  let state = { ...initialState };
  return {
    get: <K extends keyof S>(key: K): S[K] => state[key],
    set: <K extends keyof S>(key: K, value: S[K]) => { state[key] = value; },
    getState: () => ({ ...state }),
  };
}

const store = createStore({ count: 0, name: 'Alice' });
store.set('count', 1);          // ✅ OK
store.set('count', 'wrong');    // ❌ 类型错误
```

### 泛型条件类型

```typescript
// 基本条件类型
type IsString<T> = T extends string ? true : false;
type A = IsString<string>; // true
type B = IsString<number>; // false

// 分布式条件类型（联合类型会分发）
type ToArray<T> = T extends any ? T[] : never;
type C = ToArray<string | number>; // string[] | number[]

// 禁用分发（用 [] 包裹）
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;
type D = ToArrayNonDist<string | number>; // (string | number)[]

// 过滤联合类型
type NonNullable<T> = T extends null | undefined ? never : T;
type E = NonNullable<string | null | undefined>; // string

// 提取函数返回值类型
type MyReturnType<T extends (...args: any) => any> =
  T extends (...args: any) => infer R ? R : never;

type F = MyReturnType<() => Promise<string>>; // Promise<string>
```

---

## 二、infer 关键字

```typescript
// infer：在条件类型中"捕获"类型变量

// 提取 Promise 泛型参数
type Awaited<T> = T extends Promise<infer U> ? Awaited<U> : T;
type G = Awaited<Promise<Promise<string>>>; // string

// 提取函数参数类型
type MyParameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never;
type Params = MyParameters<(a: string, b: number) => void>; // [string, number]

// 提取构造函数参数
type ConstructorParams<T extends new (...args: any) => any> =
  T extends new (...args: infer P) => any ? P : never;

// 提取数组元素类型
type ElementType<T extends any[]> = T extends (infer E)[] ? E : never;
type Elem = ElementType<string[]>; // string

// 实战：提取 axios 响应类型
type ExtractData<T> = T extends Promise<{ data: infer D }> ? D : never;
declare function get<T>(url: string): Promise<{ data: T; code: number }>;
type UserData = ExtractData<ReturnType<typeof get<{ name: string }>>>;
// { name: string }
```

---

## 三、工具类型手写实现

```typescript
// ===== 基础工具类型 =====

type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type MyRecord<K extends keyof any, V> = { [P in K]: V };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyOmit<T, K extends keyof T> = Pick<T, Exclude<keyof T, K>>;
type MyExclude<T, U> = T extends U ? never : T;
type MyExtract<T, U> = T extends U ? T : never;
type MyNonNullable<T> = T extends null | undefined ? never : T;
type MyReturnType<T extends (...a: any) => any> = T extends (...a: any) => infer R ? R : never;
type MyInstanceType<T extends new (...a: any) => any> = T extends new (...a: any) => infer R ? R : never;

// ===== 进阶工具类型 =====

// DeepPartial：递归深度 Partial
type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

// DeepReadonly：递归只读
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};

// Mutable：去掉 readonly
type Mutable<T> = { -readonly [K in keyof T]: T[K] };

// PickByValue：按值类型筛选 key
type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K]
};
interface User { id: number; name: string; active: boolean; }
type StringFields = PickByValue<User, string>; // { name: string }

// KeysOfType：提取特定类型的 key
type KeysOfType<T, V> = { [K in keyof T]: T[K] extends V ? K : never }[keyof T];
type StringKeys = KeysOfType<User, string>; // "name"

// FlattenObject：一层展平（路径类型）
type FlattenObject<T, Prefix extends string = ''> = {
  [K in keyof T as T[K] extends object
    ? never
    : Prefix extends '' ? `${string & K}` : `${Prefix}.${string & K}`
  ]: T[K];
} & (T extends object
  ? { [K in keyof T as T[K] extends object
        ? Prefix extends '' ? `${string & K}` : `${Prefix}.${string & K}`
        : never
      ]: FlattenObject<T[K]> }
  : {});
```

---

## 四、类型体操实战

```typescript
// 1. 字符串模板类型操作
type EventName = `on${Capitalize<string>}`;
type PropEventName<T extends string> = `on${Capitalize<T>}`;

// 2. 路径类型（对象深度路径）
type Paths<T, K extends keyof T = keyof T> = K extends string
  ? T[K] extends Record<string, any>
    ? K | `${K}.${Paths<T[K]>}`
    : K
  : never;

interface Config {
  server: { host: string; port: number };
  db: { url: string; name: string };
}
type ConfigPaths = Paths<Config>; // "server" | "db" | "server.host" | "server.port" | "db.url" | "db.name"

// 3. 实现 Get<T, Path>：根据路径取值
type Get<T, P extends string> =
  P extends `${infer K}.${infer Rest}`
    ? K extends keyof T
      ? Get<T[K], Rest>
      : never
    : P extends keyof T
      ? T[P]
      : never;

type HostType = Get<Config, 'server.host'>; // string

// 4. 字符串转联合类型
type Split<S extends string, D extends string> =
  S extends `${infer H}${D}${infer T}` ? H | Split<T, D> : S;

type Words = Split<'a,b,c,d', ','>; // "a" | "b" | "c" | "d"

// 5. 元组转联合
type TupleToUnion<T extends any[]> = T[number];
type Union = TupleToUnion<[string, number, boolean]>; // string | number | boolean

// 6. 联合转交叉（利用逆变）
type UnionToIntersection<U> =
  (U extends any ? (x: U) => void : never) extends (x: infer I) => void ? I : never;
type Intersection = UnionToIntersection<{ a: 1 } | { b: 2 }>; // { a: 1 } & { b: 2 }

// 7. 实现 Zip（两个元组配对）
type Zip<T extends any[], U extends any[]> = {
  [K in keyof T]: K extends keyof U ? [T[K], U[K]] : never;
};
type Zipped = Zip<[1, 2, 3], ['a', 'b', 'c']>; // [[1,'a'], [2,'b'], [3,'c']]
```

---

## 五、装饰器（Decorator）

```typescript
// tsconfig: "experimentalDecorators": true, "emitDecoratorMetadata": true

// 1. 方法装饰器：日志 + 计时
function log(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = async function (...args: any[]) {
    console.time(key);
    try {
      const result = await original.apply(this, args);
      console.timeEnd(key);
      return result;
    } catch (err) {
      console.timeEnd(key);
      throw err;
    }
  };
  return descriptor;
}

// 2. 方法装饰器：防抖
function debounce(wait: number) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    const original = descriptor.value;
    let timer: ReturnType<typeof setTimeout>;
    descriptor.value = function (...args: any[]) {
      clearTimeout(timer);
      timer = setTimeout(() => original.apply(this, args), wait);
    };
    return descriptor;
  };
}

// 3. 属性装饰器：运行时类型校验
function validate(type: string) {
  return function (target: any, key: string) {
    let value: any;
    Object.defineProperty(target, key, {
      get: () => value,
      set: (v) => {
        if (typeof v !== type) throw new TypeError(`${key} must be ${type}`);
        value = v;
      },
    });
  };
}

class UserService {
  @validate('string')
  name!: string;

  @log
  async fetchUser(id: number) {
    return fetch(`/api/user/${id}`).then(r => r.json());
  }

  @debounce(300)
  onSearch(query: string) {
    this.fetchUser(Number(query));
  }
}
```

---

## 六、tsconfig.json 关键配置

```jsonc
{
  "compilerOptions": {
    // === 严格模式（推荐全开）===
    "strict": true,               // 启用所有严格检查（等于下面5项）
    "strictNullChecks": true,     // null/undefined 不能赋给其他类型
    "noImplicitAny": true,        // 禁止隐式 any
    "strictFunctionTypes": true,  // 函数参数逆变检查
    "strictPropertyInitialization": true, // 类属性必须初始化

    // === 模块 ===
    "module": "ESNext",           // 输出 ES 模块
    "moduleResolution": "bundler",// 现代打包工具用（Vite/webpack 5+）
    "esModuleInterop": true,      // 允许 import fs from 'fs'（CJS 默认导出）
    "allowSyntheticDefaultImports": true,

    // === 路径 ===
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]            // 配合 vite resolve.alias 使用
    },

    // === 输出 ===
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,          // 生成 .d.ts（发 npm 包时开启）
    "sourceMap": true,

    // === 实验性 ===
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,

    // === 额外检查 ===
    "noUnusedLocals": true,       // 未使用的局部变量报错
    "noUnusedParameters": true,   // 未使用的函数参数报错
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,

    // === JSX ===
    "jsx": "react-jsx"            // React 17+（不需要 import React）
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

### 多环境 tsconfig 继承

```jsonc
// tsconfig.base.json（公共配置）
{
  "compilerOptions": { "strict": true, "target": "ES2020" }
}

// tsconfig.json（开发，包含测试文件）
{
  "extends": "./tsconfig.base.json",
  "include": ["src", "tests"]
}

// tsconfig.build.json（构建，排除测试文件）
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": { "declaration": true },
  "include": ["src"],
  "exclude": ["**/*.test.ts", "**/*.spec.ts"]
}
```

---

## 七、面试高频题

**Q：`type` 和 `interface` 的区别，何时选哪个？**
> - interface 可以 `extends` 多个、可以被 `implements`、同名可以合并声明（Declaration Merging）
> - type 可以表示联合类型、交叉类型、元组、条件类型等 interface 无法表示的结构
> - 优先用 interface 定义对象形状（性能更好，错误提示更友好）；需要联合/条件/工具类型时用 type

**Q：`any`、`unknown`、`never` 三者区别？**
> - `any`：完全关闭类型检查，危险，尽量不用
> - `unknown`：类型安全的 any，使用前必须做类型检查/断言（收窄）
> - `never`：不可能存在的类型（空联合类型、throw 函数返回值、穷举 switch 剩余分支）

**Q：如何手写 `Awaited<T>`？**
```typescript
type Awaited<T> = T extends null | undefined
  ? T
  : T extends object & { then(fn: infer F, ...args: any): any }
    ? F extends (value: infer V, ...args: any) => any
      ? Awaited<V>
      : never
    : T;
```

**Q：逆变和协变是什么？**
> 协变（Covariant）：子类型可以赋给父类型，函数返回值位置是协变的。  
> 逆变（Contravariant）：父类型可以赋给子类型，函数参数位置是逆变的。  
> TypeScript 默认函数参数是双变的（允许协变和逆变），`strictFunctionTypes: true` 后函数参数是逆变的。

**Q：`as const` 的作用？**
```typescript
const config = { host: 'localhost', port: 3000 } as const;
// 类型：{ readonly host: "localhost"; readonly port: 3000 }（字面量类型，而不是 string/number）

const COLORS = ['red', 'green', 'blue'] as const;
type Color = typeof COLORS[number]; // "red" | "green" | "blue"
```
