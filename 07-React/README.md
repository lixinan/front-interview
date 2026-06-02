# React 知识体系与面试题

## 一、Hooks 全面梳理

### useState
```jsx
const [count, setCount] = useState(0);
const [state, setState] = useState(() => expensiveCompute()); // 惰性初始化

// 函数式更新（依赖上一个状态时使用）
setCount(prev => prev + 1);

// 对象 state 需要手动合并
setState(prev => ({ ...prev, name: 'Alice' }));
```

### useEffect
```jsx
// 副作用：数据获取、订阅、手动 DOM 操作

// 1. 每次渲染后执行
useEffect(() => { document.title = `Count: ${count}`; });

// 2. 仅 mount 时执行（空依赖数组）
useEffect(() => {
  const subscription = subscribe();
  return () => subscription.unsubscribe(); // cleanup
}, []);

// 3. 依赖变化时执行
useEffect(() => {
  fetchUser(userId).then(setUser);
}, [userId]);

// 注意：不要在 useEffect 依赖数组中撒谎！
// 正确处理 async（不能直接 async 函数）
useEffect(() => {
  let cancelled = false;
  async function fetchData() {
    const data = await fetchUser(userId);
    if (!cancelled) setUser(data);
  }
  fetchData();
  return () => { cancelled = true; }; // 防止竞态条件
}, [userId]);
```

### useCallback / useMemo
```jsx
// useMemo：缓存计算结果，避免重复计算
const sortedList = useMemo(
  () => [...list].sort((a, b) => a.name.localeCompare(b.name)),
  [list]
);

// useCallback：缓存函数引用，避免子组件不必要渲染
const handleClick = useCallback(
  (id) => { dispatch(deleteItem(id)); },
  [dispatch]
);

// 什么时候用？
// - useMemo：计算成本高（大数组排序/过滤、复杂对象构造）
// - useCallback：传给 memo 子组件的回调，或 useEffect 依赖的函数
// 不要过度使用！简单计算反而增加 overhead
```

### useRef
```jsx
// 用途1：访问 DOM 元素
const inputRef = useRef(null);
useEffect(() => { inputRef.current.focus(); }, []);
<input ref={inputRef} />

// 用途2：存储不触发重渲染的可变值
const timerRef = useRef(null);
const prevValueRef = useRef(value); // 保存上一次的值

// 用途3：解决闭包陷阱（保存最新值的引用）
const callbackRef = useRef(callback);
useEffect(() => { callbackRef.current = callback; });
const stableCallback = useCallback((...args) => callbackRef.current(...args), []);
```

### useContext
```jsx
const ThemeContext = createContext({ theme: 'light', toggle: () => {} });

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const toggle = useCallback(() => {
    setTheme(t => t === 'light' ? 'dark' : 'light');
  }, []);
  
  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
}
```

### useReducer
```jsx
const initialState = { count: 0, error: null, loading: false };

function reducer(state, action) {
  switch (action.type) {
    case 'INCREMENT': return { ...state, count: state.count + action.payload };
    case 'RESET': return initialState;
    default: throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <button onClick={() => dispatch({ type: 'INCREMENT', payload: 1 })}>
      {state.count}
    </button>
  );
}
```

### useImperativeHandle
```jsx
// 暴露组件内部方法给父组件
const Input = forwardRef((props, ref) => {
  const inputRef = useRef(null);
  
  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    getValue: () => inputRef.current.value,
    clear: () => { inputRef.current.value = ''; }
  }));
  
  return <input ref={inputRef} {...props} />;
});

// 父组件
const inputRef = useRef(null);
inputRef.current.focus(); // 只暴露了 focus/getValue/clear
```

### 自定义 Hook
```jsx
// 抽取可复用逻辑
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    
    fetch(url)
      .then(r => r.json())
      .then(data => { if (!cancelled) { setData(data); setLoading(false); } })
      .catch(err => { if (!cancelled) { setError(err); setLoading(false); } });
    
    return () => { cancelled = true; };
  }, [url]);
  
  return { data, loading, error };
}

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch { return initialValue; }
  });
  
  const setStoredValue = useCallback((newValue) => {
    const valueToStore = newValue instanceof Function ? newValue(value) : newValue;
    setValue(valueToStore);
    localStorage.setItem(key, JSON.stringify(valueToStore));
  }, [key, value]);
  
  return [value, setStoredValue];
}
```

---

## 二、React Fiber 架构

```
Fiber 架构（React 16+）解决的问题：
  旧版（Stack Reconciler）：同步递归 diff，无法中断，长任务阻塞主线程
  Fiber：可中断、可恢复、可优先级调度的异步渲染

Fiber 节点结构：
  {
    type,          // 组件类型（函数/类/div...）
    key,
    stateNode,     // 对应的 DOM 节点或类实例
    return,        // 父节点
    child,         // 第一个子节点
    sibling,       // 下一个兄弟节点
    pendingProps,  // 新 props
    memoizedProps, // 已渲染的 props
    memoizedState, // hooks 链表（useState/useEffect...）
    effectTag,     // 副作用标记（Placement/Update/Deletion）
    lanes,         // 优先级
    alternate,     // current <-> workInProgress 双缓冲
  }

两个阶段：
  Render Phase（可中断）：构建 workInProgress Fiber 树，收集副作用
  Commit Phase（同步不可中断）：
    BeforeMutation：调用 getSnapshotBeforeUpdate
    Mutation：操作真实 DOM（插入/更新/删除）
    Layout：调用 componentDidMount/useLayoutEffect

Scheduler 优先级：
  ImmediatePriority   → 用户输入
  UserBlockingPriority → 用户交互（click/input）
  NormalPriority      → 普通异步
  LowPriority         → 数据获取
  IdlePriority        → 空闲时
```

---

## 三、Diff 算法

```
React Diff 的三个假设（启发式）：
1. 不同类型的元素产生不同的树（直接替换）
2. 相同位置的不同类型组件产生不同树
3. 开发者用 key 标识跨位置的相同元素

Diff 策略：
1. 树层面：只比较同层，不跨层比较（O(n)）
2. 组件层面：类型相同则复用，不同则销毁重建
3. 元素层面：key 相同复用，不同销毁重建

列表 Diff（三步法）：
  1. 从头比较，遇到不同停止
  2. 从尾比较，遇到不同停止
  3. 中间部分：旧节点建 Map（key→oldFiber），遍历新节点查 Map
     - 找到 → 复用（可能需要移动）
     - 找不到 → 新建
     - 剩余旧节点 → 删除
  
  移动判断：记录最大复用节点的旧索引 lastPlacedIndex，
            若新节点的旧索引 < lastPlacedIndex，则需要移动
```

---

## 四、状态管理

### Redux
```javascript
// 核心概念：Store → Dispatch(Action) → Reducer → 新 State → 更新 View

// Action
const increment = (amount) => ({ type: 'counter/increment', payload: amount });

// Reducer（纯函数）
function counterReducer(state = { value: 0 }, action) {
  switch (action.type) {
    case 'counter/increment': return { value: state.value + action.payload };
    default: return state;
  }
}

// Redux Toolkit（推荐写法）
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

const fetchUser = createAsyncThunk('user/fetch', async (id) => {
  const response = await fetch(`/api/user/${id}`);
  return response.json();
});

const userSlice = createSlice({
  name: 'user',
  initialState: { data: null, loading: false, error: null },
  reducers: {
    setUser(state, action) { state.data = action.payload; }, // Immer 支持直接修改
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUser.pending, (state) => { state.loading = true; })
      .addCase(fetchUser.fulfilled, (state, action) => {
        state.loading = false;
        state.data = action.payload;
      })
      .addCase(fetchUser.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});
```

### Zustand（轻量替代）
```javascript
import { create } from 'zustand';

const useStore = create((set, get) => ({
  count: 0,
  user: null,
  increment: () => set(state => ({ count: state.count + 1 })),
  fetchUser: async (id) => {
    const user = await fetchUserAPI(id);
    set({ user });
  }
}));

// 使用
function Counter() {
  const { count, increment } = useStore();
  return <button onClick={increment}>{count}</button>;
}

// 选择器（避免不必要的重渲染）
const count = useStore(state => state.count);
```

---

## 五、性能优化

```jsx
// 1. React.memo 防止不必要的子组件重渲染
const ExpensiveChild = React.memo(({ data, onClick }) => {
  return <div>{/* 复杂渲染 */}</div>;
}, (prevProps, nextProps) => {
  // 自定义比较函数（返回 true 表示相同，不重渲染）
  return prevProps.data.id === nextProps.data.id;
});

// 2. useMemo + useCallback 保持引用稳定
const Parent = () => {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  // name 变化不会导致 data 重新构造
  const data = useMemo(() => ({ id: 1, count }), [count]);
  
  // name 变化不会导致 handleClick 重新创建
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []);
  
  return <ExpensiveChild data={data} onClick={handleClick} />;
};

// 3. 懒加载组件
const HeavyChart = React.lazy(() => import('./HeavyChart'));
<Suspense fallback={<Spinner />}>
  <HeavyChart />
</Suspense>

// 4. startTransition（React 18）：低优先级更新不阻塞高优先级
import { startTransition, useTransition } from 'react';

const [isPending, startTransition] = useTransition();

function handleSearch(e) {
  const value = e.target.value;
  // 立即更新输入框（高优先级）
  setInputValue(value);
  // 搜索结果更新是低优先级
  startTransition(() => {
    setSearchResults(filterResults(value));
  });
}

// 5. useDeferredValue（延迟非紧急更新）
const deferredQuery = useDeferredValue(query);
const results = useMemo(() => filterResults(deferredQuery), [deferredQuery]);
```

---

## 六、面试题

### Q1：函数组件和类组件的区别？

**答：**

> 核心区别是**心智模型**：类组件是面向对象（生命周期方法），函数组件是函数式（每次渲染都是纯函数调用）。

1. **闭包陷阱**：函数组件中每次渲染都是独立的闭包，捕获当时的 state/props；类组件通过 `this` 访问，始终是最新值
2. **逻辑复用**：类组件用 HOC/render props（嵌套地狱），函数组件用自定义 Hook（扁平组合）
3. **this 问题**：类组件有 this 绑定问题，函数组件没有
4. **性能**：函数组件略轻（无实例），但差异不大

```jsx
// 闭包陷阱示例
function Counter() {
  const [count, setCount] = useState(0);
  function handleAlertClick() {
    setTimeout(() => {
      // 捕获了点击时的 count 值（闭包）
      alert('You clicked on: ' + count);
    }, 3000);
  }
  // 类组件中 this.state.count 始终是最新值
}
```

---

### Q2：说说 React Hooks 的规则及原因？

**答：**

> Hooks 有两条规则：只在顶层调用，只在 React 函数中调用。

**原因**：Hooks 的状态存储在 Fiber 节点上一个**有序链表**中，React 通过调用顺序来识别每个 Hook 对应哪个状态。如果在条件/循环中调用 Hook，调用顺序会变化，导致状态错乱。

```javascript
// 错误：在条件中调用（可能导致链表顺序乱）
function BadComponent({ show }) {
  if (show) {
    const [value, setValue] = useState(''); // 违规！
  }
}

// 正确：条件写在 Hook 内部
function GoodComponent({ show }) {
  const [value, setValue] = useState('');
  if (!show) return null; // 在 Hook 之后做条件判断
}
```

---

### Q3：useEffect 和 useLayoutEffect 的区别？

**答：**

> 两者的执行时机不同：

- `useEffect`：浏览器**绘制完成后**异步执行（不阻塞渲染），适合大部分副作用
- `useLayoutEffect`：浏览器**绘制前**同步执行（阻塞渲染），适合需要读取/修改 DOM 布局的操作

```jsx
// useLayoutEffect 适用场景：避免闪烁
function Tooltip({ children, text }) {
  const tooltipRef = useRef(null);
  const [tooltipLeft, setTooltipLeft] = useState(0);
  
  // useEffect 会先渲染默认位置（闪烁），再修正
  // useLayoutEffect 在浏览器绘制前同步修正，无闪烁
  useLayoutEffect(() => {
    const rect = tooltipRef.current.getBoundingClientRect();
    setTooltipLeft(rect.x - rect.width / 2);
  });
  
  return <div ref={tooltipRef} style={{ left: tooltipLeft }}>{text}</div>;
}
```

---

### Q4：React 18 有哪些新特性？

**答：**

> React 18 的核心是**并发模式（Concurrent Mode）**，正式稳定上线。

1. **自动批量更新（Automatic Batching）**：React 17 只在事件处理函数中批量更新，React 18 在 Promise/setTimeout 中也自动批量
2. **startTransition**：标记非紧急更新，不阻塞用户交互
3. **useDeferredValue**：延迟非紧急值的更新
4. **useId**：服务端渲染 SSR 时生成稳定的唯一 ID
5. **Suspense 改进**：支持服务端流式渲染（Streaming SSR）
6. **新的 Root API**：`createRoot` 替换 `ReactDOM.render`

```jsx
// React 18 自动批量更新
function handleClick() {
  setCount(c => c + 1);
  setFlag(f => !f);
  // React 18：两次 setState 合并为一次渲染
  // React 17：在 setTimeout/Promise 中各触发一次渲染
}

// flushSync 强制立即渲染（不批量）
import { flushSync } from 'react-dom';
flushSync(() => setCount(c => c + 1));
// 此时 DOM 已更新
flushSync(() => setFlag(f => !f));
```

---

### Q5：如何避免 React 的过度渲染？

**答（结合实际）**：

> 优化前要先确认是否有性能问题，过早优化是万恶之源。用 React DevTools Profiler 定位热点。

**具体手段**：

1. **组件拆分**：将频繁变化的 state 下移到更小的组件，不污染父组件
2. **React.memo**：缓存组件，props 未变化时跳过渲染
3. **useCallback/useMemo**：稳定传给 memo 子组件的引用
4. **Context 拆分**：一个 Context 变化会导致所有消费者重渲染，按关注点分离 Context
5. **状态管理库选择**：Zustand 支持选择器，只订阅需要的状态
6. **虚拟列表**：大量列表用 @tanstack/virtual

```jsx
// Context 拆分示例
// 不好：一个 Context 放所有状态
const AppContext = createContext({ user, theme, settings });

// 好：按关注点分离
const UserContext = createContext(null);
const ThemeContext = createContext(null);
// 修改 theme 不会导致消费 UserContext 的组件重渲染
```
