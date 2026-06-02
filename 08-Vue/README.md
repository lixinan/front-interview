# Vue 知识体系与面试题

## 一、Vue3 响应式原理

### Proxy vs Object.defineProperty
```javascript
// Vue2：Object.defineProperty 的局限性
// 1. 无法检测属性添加/删除
// 2. 无法检测数组索引直接赋值
// 3. 需要递归遍历所有属性（初始化慢）

// Vue3：Proxy 解决了上述问题
function reactive(target) {
  return new Proxy(target, {
    get(target, key, receiver) {
      // 依赖收集
      track(target, key);
      const res = Reflect.get(target, key, receiver);
      // 懒递归：访问时才转为响应式（比 Vue2 快）
      if (typeof res === 'object' && res !== null) {
        return reactive(res);
      }
      return res;
    },
    set(target, key, value, receiver) {
      const oldValue = target[key];
      const result = Reflect.set(target, key, value, receiver);
      if (oldValue !== value) {
        // 触发更新
        trigger(target, key);
      }
      return result;
    },
    deleteProperty(target, key) {
      const result = Reflect.deleteProperty(target, key);
      trigger(target, key); // 删除也触发更新
      return result;
    }
  });
}
```

### 依赖收集（track / trigger）
```javascript
// 核心数据结构：WeakMap<target, Map<key, Set<effect>>>
const targetMap = new WeakMap();

let activeEffect = null;

function track(target, key) {
  if (!activeEffect) return;
  let depsMap = targetMap.get(target);
  if (!depsMap) targetMap.set(target, (depsMap = new Map()));
  let dep = depsMap.get(key);
  if (!dep) depsMap.set(key, (dep = new Set()));
  dep.add(activeEffect);
}

function trigger(target, key) {
  const depsMap = targetMap.get(target);
  if (!depsMap) return;
  const dep = depsMap.get(key);
  if (dep) dep.forEach(effect => effect());
}

// effect 函数（相当于 watchEffect）
function effect(fn) {
  const effectFn = () => {
    activeEffect = effectFn;
    fn(); // 执行时触发 get，完成依赖收集
    activeEffect = null;
  };
  effectFn();
  return effectFn;
}
```

### ref vs reactive
```javascript
// ref：用于基本类型，通过 .value 访问
const count = ref(0);
count.value++; // 手动访问 .value

// reactive：用于对象，直接访问属性
const state = reactive({ count: 0, name: 'Alice' });
state.count++;

// 注意：reactive 对象解构会丢失响应性
const { count } = reactive({ count: 0 }); // ❌ count 不再响应
const { count } = toRefs(reactive({ count: 0 })); // ✅ toRefs 保持响应性
count.value; // 需要 .value

// shallowRef / shallowReactive：浅层响应式（性能优化）
const shallowState = shallowReactive({ nested: { deep: 'value' } });
// shallowState.nested = newObj; ✅ 触发更新
// shallowState.nested.deep = 'new'; ❌ 不触发更新
```

---

## 二、组合式 API（Composition API）

```vue
<script setup>
import { ref, reactive, computed, watch, watchEffect, onMounted, onUnmounted, provide, inject } from 'vue';

// 基本响应式
const count = ref(0);
const user = reactive({ name: 'Alice', age: 30 });

// 计算属性
const doubleCount = computed(() => count.value * 2);

// 可写计算属性
const fullName = computed({
  get: () => `${user.firstName} ${user.lastName}`,
  set: (val) => {
    const [first, last] = val.split(' ');
    user.firstName = first;
    user.lastName = last;
  }
});

// watch：精确监听
watch(count, (newVal, oldVal) => {
  console.log(`count: ${oldVal} → ${newVal}`);
}, { immediate: true, deep: true });

// 监听多个来源
watch([count, () => user.name], ([newCount, newName], [oldCount, oldName]) => {
  console.log(newCount, newName);
});

// watchEffect：自动追踪依赖
const stop = watchEffect(() => {
  console.log(count.value); // 自动追踪 count
});
stop(); // 停止监听

// 生命周期
onMounted(() => { /* DOM 已挂载 */ });
onUnmounted(() => { /* 清理副作用 */ });

// provide / inject
provide('theme', ref('dark'));

// 组合式函数（自定义 Hook）
function useCounter(initialValue = 0) {
  const count = ref(initialValue);
  const increment = () => count.value++;
  const reset = () => { count.value = initialValue; };
  return { count, increment, reset };
}
const { count: myCount, increment } = useCounter(10);
</script>
```

---

## 三、虚拟 DOM 与 Diff

```javascript
// Vue3 编译时优化（相比 Vue2 的全量 Diff）

// 1. 静态提升（Static Hoisting）
// 静态节点只创建一次，跨渲染复用
const _hoisted_1 = createVNode('div', { class: 'static' }, 'Static Content');

// 2. 补丁标志（Patch Flags）
// 编译时标记动态内容，运行时只 Diff 标记的部分
createVNode('div', null, text, 1 /* PatchFlags.TEXT */);
// 1: 动态文本；2: 动态 class；4: 动态 style；8: 动态 Props...

// 3. 块级树（Block Tree）
// 只跟踪动态子节点，静态节点跳过比较

// 4. 缓存事件处理器
// @click 事件在多次渲染时使用相同的函数引用

// Vue3 Diff 核心（快速路径）：
// 1. 从头比较（相同类型 key 匹配）
// 2. 从尾比较
// 3. 新增节点
// 4. 删除节点
// 5. 最长递增子序列（LIS）优化移动操作
```

---

## 四、组件通信

```vue
<!-- 父 → 子：props -->
<!-- Parent.vue -->
<Child :title="title" :items="items" @update="handleUpdate" />

<!-- Child.vue -->
<script setup>
const props = defineProps({
  title: { type: String, required: true },
  items: { type: Array, default: () => [] }
});
// Vue3.3+ 简写
// const { title } = defineProps<{ title: string; items?: string[] }>();

const emit = defineEmits(['update', 'delete']);
emit('update', newValue);
</script>

<!-- 子 → 父：emit -->
<!-- 双向绑定：v-model -->
<!-- Parent: <Child v-model:title="title" /> -->
<!-- Child: defineProps(['title']); emit('update:title', newVal) -->

<!-- 跨层：provide / inject -->
<!-- 祖先 -->
<script setup>
provide('key', reactive({ count: 0 }));
</script>
<!-- 后代 -->
<script setup>
const data = inject('key', defaultValue);
</script>

<!-- 全局状态：Pinia -->
```

---

## 五、Pinia

```javascript
// stores/counter.js
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

// 选项式 Store
export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0, name: 'Eduardo' }),
  getters: {
    doubleCount: (state) => state.count * 2,
    doubleCountPlusOne() { return this.doubleCount + 1; }
  },
  actions: {
    increment() { this.count++; },
    async fetchUser(id) {
      const user = await fetchUserAPI(id);
      this.name = user.name;
    }
  }
});

// 组合式 Store（推荐，更灵活）
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0);
  const double = computed(() => count.value * 2);
  function increment() { count.value++; }
  return { count, double, increment };
});

// 使用
<script setup>
import { useCounterStore } from '@/stores/counter';
import { storeToRefs } from 'pinia';

const store = useCounterStore();
// storeToRefs 保持响应性（直接解构 action 即可，state 和 getter 要用 storeToRefs）
const { count, double } = storeToRefs(store);
const { increment } = store;
</script>
```

---

## 六、Vue Router

```javascript
// router/index.js
import { createRouter, createWebHistory } from 'vue-router';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      component: () => import('@/views/Home.vue'), // 路由懒加载
    },
    {
      path: '/user/:id',
      component: () => import('@/views/User.vue'),
      // 路由守卫
      beforeEnter: (to, from) => {
        if (!isAuthenticated()) return { name: 'Login' };
      },
      // Props 传递
      props: true,
    },
    {
      path: '/admin',
      component: () => import('@/views/Admin.vue'),
      meta: { requiresAuth: true, role: 'admin' },
      children: [
        { path: 'users', component: () => import('@/views/admin/Users.vue') }
      ]
    }
  ]
});

// 全局守卫
router.beforeEach((to, from) => {
  if (to.meta.requiresAuth && !isAuthenticated()) {
    return { name: 'Login', query: { redirect: to.fullPath } };
  }
});

// 组合式 API
<script setup>
import { useRouter, useRoute } from 'vue-router';
const router = useRouter();
const route = useRoute();

// 编程式导航
router.push('/user/1');
router.push({ name: 'User', params: { id: 1 }, query: { tab: 'info' } });
router.replace({ path: '/home' });
router.go(-1);

// 参数
console.log(route.params.id, route.query.tab);
</script>
```

---

## 七、面试题

### Q1：Vue2 和 Vue3 的核心差异？

**答：**

> Vue3 是对 Vue2 的全面升级，核心变化有以下几点：

1. **响应式系统**：Vue2 用 `Object.defineProperty`，无法检测属性增删、数组索引修改；Vue3 用 `Proxy`，解决这些问题，且初始化时懒递归，性能更好
2. **组合式 API**：Vue3 新增 `<script setup>` 和 Composition API，逻辑按关注点组织（而非生命周期钩子），可复用性大幅提升；Vue2 是 Options API（data/methods/computed/watch 分离）
3. **性能**：编译时优化（静态提升、补丁标志、块级树），运行时 Diff 只处理动态节点，比 Vue2 快 1.3-2x
4. **TypeScript 支持**：Vue3 用 TS 重写，类型推导大幅改善
5. **新特性**：Teleport（传送门）、Suspense、Fragments（多根节点）、`<script setup>`
6. **包大小**：Tree-Shaking 友好，按需引入，比 Vue2 小约 40%

---

### Q2：computed 和 watch 的区别，什么时候用哪个？

**答：**

> `computed` 是声明式的派生值，`watch` 是命令式的副作用响应。

| | computed | watch |
|--|--|--|
| 返回值 | 必须有 | 不需要 |
| 缓存 | ✅（依赖不变不重计算）| ❌ |
| 异步 | ❌（不应有副作用）| ✅（适合异步操作）|
| 用途 | 从已有状态派生新数据 | 数据变化时执行副作用 |

**选择原则**：
- **有返回值，基于其他状态派生** → `computed`
- **需要异步操作（API 调用）、执行 DOM 操作、数据变化时执行任何副作用** → `watch`

```javascript
// computed 示例：过滤列表
const filteredList = computed(() => list.value.filter(item => item.active));

// watch 示例：搜索词变化时发请求
watch(searchQuery, async (query) => {
  results.value = await searchAPI(query);
}, { debounce: 300 }); // 配合 watchDebounced（VueUse）
```

---

### Q3：v-if 和 v-show 的区别？

**答：**

- `v-if`：条件渲染，`false` 时**不创建** DOM 节点，切换时有销毁/创建开销
- `v-show`：始终渲染，`false` 时设置 `display: none`，切换开销小

**选择原则**：
- 初始渲染条件为 false，且很少切换 → `v-if`（节省初始渲染开销）
- 频繁切换 → `v-show`（避免重复创建/销毁）
- `v-if` 有更高优先级，可以配合 `v-else-if` / `v-else`

---

### Q4：key 的作用是什么？为什么不建议用 index 作为 key？

**答：**

> `key` 是 Vue Diff 算法的优化标识。相同 key 的节点会被复用（更新属性），不同 key 则销毁重建。

**index 作为 key 的问题**：

```vue
<!-- 列表：[A, B, C]，删除 B 后变为 [A, C] -->
<!-- index 作为 key：B 的 key=1，C 的 key=2 -->
<!-- 删除后：A key=0（复用），C key=1（复用 B 的位置更新），key=2 节点删除 -->
<!-- 结果：Vue 认为 B 变成了 C，C 被删除，执行了多余的 patch 操作 -->

<!-- 正确做法：用唯一且稳定的 id -->
<li v-for="item in list" :key="item.id">{{ item.name }}</li>
```

> **特别注意**：如果列表项有 `<input>` 等有状态的组件，用 index 还会导致状态错位（输入框内容对应到了错误的节点）。

---

### Q5：Vue3 的 `<script setup>` 有哪些好处？

**答：**

> `<script setup>` 是 Vue3 组合式 API 的语法糖，编译时转换为 `setup()` 函数。

**好处**：
1. **更简洁**：无需 `return` 暴露，顶层声明自动暴露给模板
2. **更好的类型推导**：TypeScript 支持更完整
3. **更好的性能**：编译时可以优化，减少运行时开销
4. **更好的 IDE 支持**：Volar 提供精确类型检查

```vue
<!-- Vue2 Options API -->
<script>
export default {
  data() { return { count: 0 } },
  methods: { increment() { this.count++ } }
}
</script>

<!-- Vue3 <script setup> -->
<script setup>
import { ref } from 'vue';
const count = ref(0);
const increment = () => count.value++;
// count 和 increment 自动在模板中可用
</script>
```
