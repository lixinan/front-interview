# 设计模式（前端应用）

## 一、创建型模式

### 单例模式（Singleton）
```javascript
// 场景：全局状态管理、日志器、数据库连接池

class EventBus {
  static instance = null;
  
  static getInstance() {
    if (!EventBus.instance) {
      EventBus.instance = new EventBus();
    }
    return EventBus.instance;
  }
  
  constructor() {
    this.events = new Map();
  }
  
  on(event, listener) {
    if (!this.events.has(event)) this.events.set(event, new Set());
    this.events.get(event).add(listener);
    return () => this.off(event, listener); // 返回取消订阅函数
  }
  
  off(event, listener) {
    this.events.get(event)?.delete(listener);
  }
  
  emit(event, ...args) {
    this.events.get(event)?.forEach(listener => listener(...args));
  }
}

// 模块级别单例（ES Module 天然单例）
let instance = null;
export function getStore() {
  if (!instance) instance = createStore();
  return instance;
}
```

### 工厂模式（Factory）
```javascript
// 场景：根据条件创建不同类型的对象

// 简单工厂
class ButtonFactory {
  static create(type, props) {
    switch (type) {
      case 'primary': return new PrimaryButton(props);
      case 'danger': return new DangerButton(props);
      case 'ghost': return new GhostButton(props);
      default: throw new Error(`Unknown button type: ${type}`);
    }
  }
}

// 抽象工厂（跨平台 UI）
class UIFactory {
  createButton() { throw new Error('Abstract'); }
  createInput() { throw new Error('Abstract'); }
}

class WebUIFactory extends UIFactory {
  createButton() { return new WebButton(); }
  createInput() { return new WebInput(); }
}

class MobileUIFactory extends UIFactory {
  createButton() { return new MobileButton(); }
  createInput() { return new MobileInput(); }
}
```

### 建造者模式（Builder）
```javascript
// 场景：复杂对象的分步构建（请求配置、查询构建器等）

class RequestBuilder {
  constructor() {
    this.config = { headers: {}, params: {} };
  }
  
  url(url) { this.config.url = url; return this; }
  method(method) { this.config.method = method; return this; }
  header(key, value) { this.config.headers[key] = value; return this; }
  param(key, value) { this.config.params[key] = value; return this; }
  body(data) { this.config.data = data; return this; }
  timeout(ms) { this.config.timeout = ms; return this; }
  
  build() { return { ...this.config }; }
}

const request = new RequestBuilder()
  .url('/api/users')
  .method('POST')
  .header('Authorization', `Bearer ${token}`)
  .header('Content-Type', 'application/json')
  .body({ name: 'Alice' })
  .timeout(5000)
  .build();
```

---

## 二、结构型模式

### 代理模式（Proxy）
```javascript
// 场景：缓存、权限控制、懒加载、Vue3 响应式

// 缓存代理
function createCachedAPI(apiFunction) {
  const cache = new Map();
  return new Proxy(apiFunction, {
    apply(target, thisArg, [id]) {
      if (cache.has(id)) {
        console.log('从缓存读取');
        return Promise.resolve(cache.get(id));
      }
      return target.call(thisArg, id).then(result => {
        cache.set(id, result);
        return result;
      });
    }
  });
}

const cachedFetchUser = createCachedAPI(fetchUser);

// 访问控制代理
function createSecureObject(obj, allowedProps) {
  return new Proxy(obj, {
    get(target, key) {
      if (!allowedProps.includes(key)) throw new Error(`Access denied: ${key}`);
      return Reflect.get(target, key);
    }
  });
}
```

### 装饰器模式（Decorator）
```javascript
// 场景：不修改原始函数，动态添加功能

// 高阶函数实现
function withLogging(fn) {
  return function(...args) {
    console.log(`调用 ${fn.name}，参数:`, args);
    const result = fn.apply(this, args);
    console.log(`返回:`, result);
    return result;
  };
}

function withRetry(fn, retries = 3) {
  return async function(...args) {
    for (let i = 0; i < retries; i++) {
      try {
        return await fn.apply(this, args);
      } catch (error) {
        if (i === retries - 1) throw error;
        console.log(`重试第 ${i + 1} 次...`);
        await new Promise(r => setTimeout(r, 1000 * (i + 1))); // 指数退避
      }
    }
  };
}

const robustFetch = withRetry(withLogging(fetchData));

// React HOC（高阶组件）本质是装饰器模式
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const { isAuthenticated } = useAuth();
    if (!isAuthenticated) return <Navigate to="/login" />;
    return <WrappedComponent {...props} />;
  };
}
```

### 适配器模式（Adapter）
```javascript
// 场景：兼容不同接口（SDK 版本升级、格式转换）

// 新版 API 适配旧版调用
class OldSDK {
  getData(callback) { /* 回调风格 */ }
}

class SDKAdapter {
  constructor(oldSDK) { this.sdk = oldSDK; }
  getData() {
    return new Promise((resolve, reject) => {
      this.sdk.getData((err, data) => {
        if (err) reject(err);
        else resolve(data);
      });
    });
  }
}

// 统一不同数据源格式
function normalizeUserData(source) {
  if (source.type === 'wechat') {
    return { id: source.openid, name: source.nickname, avatar: source.headimgurl };
  }
  if (source.type === 'github') {
    return { id: source.id, name: source.login, avatar: source.avatar_url };
  }
  return source;
}
```

---

## 三、行为型模式

### 观察者模式（Observer）/ 发布订阅（PubSub）
```javascript
// 观察者：Subject 直接通知 Observer（耦合）
// 发布订阅：通过事件中心解耦（Vue EventBus, Redux）

// 完整发布订阅实现
class EventEmitter {
  constructor() { this.events = {}; }
  
  on(event, listener) {
    (this.events[event] ??= []).push(listener);
    return this; // 链式调用
  }
  
  once(event, listener) {
    const wrapper = (...args) => {
      listener(...args);
      this.off(event, wrapper);
    };
    wrapper.originalListener = listener;
    return this.on(event, wrapper);
  }
  
  off(event, listener) {
    this.events[event] = this.events[event]?.filter(
      l => l !== listener && l.originalListener !== listener
    ) ?? [];
    return this;
  }
  
  emit(event, ...args) {
    this.events[event]?.forEach(listener => listener(...args));
    return this;
  }
}
```

### 策略模式（Strategy）
```javascript
// 场景：多种算法可互换（表单验证、支付方式、排序策略）

// 表单验证策略
const validators = {
  required: (value) => value !== '' && value !== null && value !== undefined,
  minLength: (min) => (value) => value.length >= min,
  maxLength: (max) => (value) => value.length <= max,
  email: (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value),
  phone: (value) => /^1[3-9]\d{9}$/.test(value),
  pattern: (regex) => (value) => regex.test(value),
};

function validate(value, rules) {
  for (const [rule, ...params] of rules) {
    const validator = typeof validators[rule] === 'function'
      ? validators[rule](...params)
      : validators[rule];
    if (!validator(value)) return false;
  }
  return true;
}

// 使用
validate('alice@example.com', [['required'], ['email']]); // true
validate('', [['required']]); // false
```

### 命令模式（Command）
```javascript
// 场景：撤销/重做、操作队列、宏命令

class TextEditor {
  constructor() { this.content = ''; this.history = []; this.future = []; }
  
  execute(command) {
    command.execute(this);
    this.history.push(command);
    this.future = []; // 执行新命令后清空重做栈
  }
  
  undo() {
    const command = this.history.pop();
    if (command) { command.undo(this); this.future.push(command); }
  }
  
  redo() {
    const command = this.future.pop();
    if (command) { command.execute(this); this.history.push(command); }
  }
}

class InsertCommand {
  constructor(text, position) { this.text = text; this.position = position; }
  execute(editor) {
    editor.content = editor.content.slice(0, this.position) + this.text + editor.content.slice(this.position);
  }
  undo(editor) {
    editor.content = editor.content.slice(0, this.position) + editor.content.slice(this.position + this.text.length);
  }
}
```

### 模板方法模式（Template Method）
```javascript
// 场景：算法骨架固定，具体步骤可变

class DataExporter {
  // 模板方法（定义算法骨架）
  async export(data) {
    const validated = await this.validate(data);
    const transformed = await this.transform(validated);
    const formatted = await this.format(transformed);
    await this.save(formatted);
    this.notify();
  }
  
  async validate(data) { return data; } // 默认实现
  async transform(data) { return data; }
  async format(data) { throw new Error('format() must be implemented'); } // 抽象方法
  async save(data) { throw new Error('save() must be implemented'); }
  notify() { console.log('Export completed'); }
}

class CSVExporter extends DataExporter {
  async format(data) { return data.map(row => row.join(',')).join('\n'); }
  async save(content) { await fs.writeFile('output.csv', content); }
}
```

---

## 面试题

### Q1：说说你在项目中用过哪些设计模式？

**答（参考话术）**：

> 我在日常开发中用得比较多的有几种：

1. **发布订阅（EventEmitter）**：组件间通信，特别是跨层级的事件通知。比如用户登录后通知多个模块刷新数据
2. **代理模式**：接口请求的统一拦截（权限验证、错误处理、loading 控制），实际上 axios 的拦截器就是这个思路
3. **策略模式**：表单验证规则的配置化，不同渠道的支付逻辑
4. **装饰器（HOC/自定义 Hook）**：React 中的权限控制（withAuth），埋点（withTrack），数据加载（withLoading）
5. **工厂模式**：根据不同的业务配置动态渲染组件（比如低代码平台的组件渲染器）
6. **命令模式**：富文本编辑器的撤销/重做功能

> 设计模式不是目的，是解决特定问题的手段。用之前先想清楚问题是什么。
