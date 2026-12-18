# Vue 3 基础语法、重点知识点与面试重点

> 适用版本：Vue 3.x（Composition API 为主）
> 更新日期：2026-12-10

---

## 目录

1. [基础语法](#一基础语法)
2. [重点知识点](#二重点知识点)
3. [实现原理或解析](#三实现原理或解析)
4. [面试重点](#四面试重点)
5. [附：高频考点速记清单](#附高频考点速记清单)

---

## 一、基础语法

### 1.1 应用创建

```js
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)
app.mount('#app')
```

- Vue 2 使用 `new Vue()`，Vue 3 改用 `createApp()`，每个应用实例独立、互不污染。

### 1.2 单文件组件（SFC）

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <button @click="count++">点击了 {{ count }} 次</button>
</template>

<style scoped>
button { color: #42b883; }
</style>
```

- `<script setup>` 是 Composition API 的语法糖，顶层绑定自动暴露给模板。
- `scoped` 样式只作用于当前组件。

### 1.3 响应式核心 API

```js
import { ref, reactive, shallowRef, readonly } from 'vue'

// ref：基本类型 + 引用类型都用，JS 中访问需要 .value
const count = ref(0)
count.value++

// reactive：只用于对象类型，直接访问属性
const state = reactive({ name: 'Vue', list: [1, 2, 3] })
state.name = 'Vue3'

// shallowRef：只追踪 .value 本身的替换，不做深层响应
const big = shallowRef({ data: {} })

// readonly：只读代理
const ro = readonly(state)
```

### 1.4 计算属性与侦听器

```js
import { ref, computed, watch, watchEffect } from 'vue'

const firstName = ref('张')
const lastName = ref('三')

// computed：缓存，依赖不变不重复计算
const fullName = computed(() => `${firstName.value}${lastName.value}`)

// watch：显式指定来源，惰性执行，可拿旧值
watch(firstName, (newVal, oldVal) => {
  console.log(newVal, oldVal)
})

// 监听 reactive 对象的属性需用 getter 函数
watch(() => state.name, (val) => console.log(val))
// 深层监听整个 reactive 对象：watch(state, cb, { deep: true })

// watchEffect：立即执行一次，自动收集依赖
watchEffect(() => {
  console.log(`fullName 变了: ${fullName.value}`)
})
```

### 1.5 模板语法与指令

```vue
<template>
  <!-- 文本插值 -->
  <span>{{ message }}</span>

  <!-- 属性绑定 -->
  <img :src="imgUrl" :class="{ active: isActive }" :style="styleObj" />

  <!-- 事件绑定 -->
  <button @click="onClick">按钮</button>
  <form @submit.prevent="onSubmit">阻止默认行为</form>

  <!-- 条件渲染 -->
  <p v-if="ok">A</p>
  <p v-else-if="maybe">B</p>
  <p v-else>C</p>

  <!-- 列表渲染：key 必须唯一 -->
  <li v-for="(item, index) in list" :key="item.id">{{ item.name }}</li>
  <!-- 遍历对象 -->
  <li v-for="(value, key) in obj" :key="key">{{ value }}</li>

  <!-- 双向绑定 -->
  <input v-model="text" />
  <input type="checkbox" v-model="checked" />
  <select v-model="selected">...</select>

  <!-- 其他常用 -->
  <div v-show="visible">display 切换</div>
  <div v-html="rawHtml"></div>
  <div v-once>只渲染一次</div>
  <div v-memo="[item.id]">依赖不变则跳过更新</div>
</template>
```

**v-model 的实现原理（组件上）：**

```vue
<!-- 等价写法 -->
<MyInput :modelValue="text" @update:modelValue="text = $event" />
```

```js
// 子组件内
const model = defineModel()   // Vue 3.4+ 语法糖
// 等价于：props: ['modelValue'] + emit('update:modelValue')
```

### 1.6 组件通信

```vue
<!-- 父组件 -->
<template>
  <Child :title="title" @change="onChange">
    <template #footer>插槽内容</template>
  </Child>
</template>
```

```js
// 子组件
const props = defineProps({ title: { type: String, default: '' } })
const emit = defineEmits(['change'])
emit('change', '新值')
```

常见通信方式一览：

| 方式 | 方向 | 场景 |
|---|---|---|
| props / emits | 父 → 子 / 子 → 父 | 常规父子通信 |
| defineModel | 双向 | 表单类组件 |
| v-model 双向 | 父 ↔ 子 | 表单类组件 |
| ref + defineExpose | 父 → 子 | 直接访问子组件实例/方法 |
| provide / inject | 跨层级 | 主题、全局配置 |
| 全局状态（Pinia） | 任意 | 复杂共享状态 |
| 事件总线（mitt） | 任意 | 轻量非父子通信（不推荐滥用） |
| $attrs | 父 → 孙 | 透传属性 |

#### 1.6.1 props：单向数据流

```js
// 子组件 —— 类型 + 校验
const props = defineProps({
  title: { type: String, required: true },
  list: { type: Array, default: () => [] },        // 引用类型默认值必须用工厂函数
  count: { type: Number, validator: v => v >= 0 }  // 自定义校验
})

// Vue 3.5+ 响应式 props 解构（仍保持响应式，不再需要 toRefs）
const { title = '默认标题' } = defineProps({ title: String })
```

**单向数据流（面试高频）：**

- 父 → 子数据流向下，子 → 父事件向上，子组件**不能直接修改 props**（开发环境警告）。
- 原因：如果子组件可以随意改 props，数据流向会变得难以追踪，父组件重新渲染时子组件的修改会被覆盖。
- 正确做法：
  1. 子组件内部想改 → `defineProps` + `defineEmits`，让父组件改；
  2. 仅在子组件内使用 → `const local = ref(props.xxx)` 拷贝一份；
  3. 需要双向 → `defineModel` / `v-model`。

```js
// 对象类型 props 报警坑：props.obj.name = 1 不会报错（改的是内部属性，不违反"改引用"）
// 但 Vue 不推荐，会破坏数据流；应 emit 事件让父组件改
```

#### 1.6.2 emits：事件声明与校验

```js
const emit = defineEmits({
  change: (payload) => payload !== null,   // 返回 false 则校验失败（控制台警告）
  submit: null                             // 未声明校验
})
emit('change', { id: 1 })

// 事件名注意：模板中推荐 kebab-case（my-event），JS/TS 中用 camelCase（myEvent）
```

#### 1.6.3 ref + defineExpose：父组件直接访问子组件

```vue
<!-- 子组件 -->
<script setup>
const open = () => console.log('open')
defineExpose({ open })          // <script setup> 组件默认"封闭"，必须显式暴露
</script>
```

```vue
<!-- 父组件 -->
<script setup>
import { ref, onMounted } from 'vue'
const child = ref(null)
onMounted(() => child.value.open())   // onMounted 之后才能拿到实例
</script>
<template><Child ref="child" /></template>
```

注意：`<script setup>` 的组件默认对父组件封闭，`$refs` 只能拿到暴露的内容（这是有意设计，避免紧耦合）；`ref` 要在 `onMounted` 后才有值。

#### 1.6.4 provide / inject：跨层级通信

```js
// 祖先组件
import { provide, ref, readonly } from 'vue'
const theme = ref('dark')
provide('theme', readonly(theme))            // 传响应式值 + readonly 防止子级乱改
provide('updateTheme', (v) => theme.value = v) // 提供修改函数，数据流仍可控

// 后代组件（任意深度）
import { inject } from 'vue'
const theme = inject('theme', 'light')       // 第二参数是默认值
const updateTheme = inject('updateTheme')
```

**坑点（面试高频）：**

1. provide 传**非响应式值**，子组件不会随变化更新 → 必须传 ref/reactive 或 getter 函数；
2. 应用级 provide：`app.provide('theme', 'dark')`，全局注入；
3. Symbol 作 key 避免命名冲突：`const themeKey = Symbol()`；
4. 在 setup（同步）中调用；inject 只能在组件 setup 中用，不能在组合式函数被异步调用后使用。

#### 1.6.5 $attrs 与透传

```vue
<!-- 孙组件通过 v-bind="$attrs" 接收祖辈属性 -->
<template><GrandChild v-bind="$attrs" /></template>
<script setup>
defineOptions({ inheritAttrs: false })   // 关闭根元素自动继承
</script>
```

- `$attrs` 包含所有**未被声明为 props/emits** 的属性和事件（Vue 3 中事件也在 $attrs 里，Vue 2 分开的 `$listeners` 已移除）。
- 典型场景：二次封装组件库（如包装 el-input 透传所有原生属性）。

#### 1.6.6 Pinia 全局状态

```js
// 定义 store
import { defineStore } from 'pinia'
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)                        // state
  const double = computed(() => count.value * 2)  // getter
  const increment = () => count.value++       // action（支持异步）
  return { count, double, increment }
})

// 使用（setup 中调用；注意解构要用 storeToRefs 保持响应式）
const store = useCounterStore()
const { count, double } = storeToRefs(store)  // state/getter → storeToRefs
const { increment } = store                    // action 直接解构
```

- 为什么解构 state 要 `storeToRefs`？直接解构会像 reactive 一样丢失响应式。
- Pinia 是 Vue 3 官方推荐，替代 Vuex（无 mutation、天然 TS 支持、模块化扁平化）。

#### 1.6.7 事件总线（mitt）与选择建议

```js
// bus.js
import mitt from 'mitt'
export const bus = mitt()

// A 组件
bus.on('notify', handler)
// B 组件
bus.emit('notify', data)
// 组件卸载时必须 off(handler)，否则内存泄漏 + 重复触发
```

**通信方式选型原则：**

| 关系 | 推荐 |
|---|---|
| 父子简单数据 | props / emits |
| 父子表单双向 | v-model / defineModel |
| 需要调用子组件方法 | ref + defineExpose |
| 深层/多级传递静态配置 | provide / inject |
| 跨页面共享业务状态 | Pinia |
| 属性透传封装组件 | $attrs |
| 事件总线 | 仅遗留代码兼容，新项目不推荐（难追踪、易泄漏） |

### 1.7 插槽

```vue
<!-- 子组件 -->
<template>
  <slot>默认内容</slot>
  <slot name="footer">默认footer</slot>
  <slot :item="item" v-bind="otherData">作用域插槽</slot>
</template>
```

```vue
<!-- 父组件 -->
<Child>
  内容
  <template #footer>自定义footer</template>
  <template #default="{ item }">{{ item.name }}</template>
</Child>
```

### 1.8 生命周期

#### 1.8.1 完整钩子一览

```js
import {
  onBeforeMount, onMounted,
  onBeforeUpdate, onUpdated,
  onBeforeUnmount, onUnmounted,
  onErrorCaptured, onActivated, onDeactivated,
  onRenderTracked, onRenderTriggered,
  onServerPrefetch
} from 'vue'

// —— 挂载阶段 ——
onBeforeMount(() => {})   // 挂载前：虚拟 DOM 已创建，真实 DOM 未生成；几乎不用
onMounted(() => {})       // 挂载完成：可访问 this.$el / DOM / ref；发请求最常用时机

// —— 更新阶段 ——
onBeforeUpdate(() => {})  // 数据已变，DOM 未更新：可拿到更新前的 DOM
onUpdated(() => {})       // DOM 更新完成：不要在里面改数据（会死循环）

// —— 卸载阶段 ——
onBeforeUnmount(() => {}) // 卸载前：实例还完全可用，清理定时器/事件监听/取消订阅
onUnmounted(() => {})     // 卸载完成：所有子组件也已卸载

// —— 错误处理 ——
onErrorCaptured((err, instance, info) => {
  // 捕获后代组件的错误，返回 false 可阻止继续向上传播
  // 适合做统一错误上报 + 降级 UI
  return false
})

// —— keep-alive 专属 ——
onActivated(() => {})     // 被 keep-alive 缓存的组件"激活"时（重新进入视口）
onDeactivated(() => {})   // 被缓存组件"失活"时（离开视口，不是卸载！）

// —— 调试钩子（开发环境）——
onRenderTracked(({ key, target, type }) => {})   // 渲染时每个被追踪的依赖
onRenderTriggered(({ key, target, type }) => {}) // 哪个依赖触发了重渲染（排错利器）

// —— SSR 专属 ——
onServerPrefetch(async () => {})  // 服务端渲染前异步拉取数据
```

#### 1.8.2 Vue 2 → Vue 3 对照表

| Vue 2 (Options) | Vue 3 (Composition) | 说明 |
|---|---|---|
| beforeCreate | `setup()` 本身 | setup 在 beforeCreate 之前执行 |
| created | `setup()` 本身 | 同上 |
| beforeMount | onBeforeMount | |
| mounted | onMounted | |
| beforeUpdate | onBeforeUpdate | |
| updated | onUpdated | |
| beforeDestroy | **onBeforeUnmount** | 更名 |
| destroyed | **onUnmounted** | 更名 |
| activated / deactivated | onActivated / onDeactivated | |
| errorCaptured | onErrorCaptured | |

#### 1.8.3 父子组件生命周期执行顺序（高频面试题）

**挂载阶段（父先创建，子先完成）：**

```
父 beforeMount → 子 beforeMount → 子 mounted → 父 mounted
```

**更新阶段（谁的数据变就更新谁）：**

```
父 beforeUpdate → 子 beforeUpdate → 子 updated → 父 updated
（仅父数据变化时：只走父的 beforeUpdate/updated）
（仅子数据变化时：只走子的 beforeUpdate/updated）
```

**卸载阶段（子先销毁，父后销毁）：**

```
父 beforeUnmount → 子 beforeUnmount → 子 unmounted → 父 unmounted
```

**记忆口诀：挂载时"父准备、子完成、父收尾"；销毁时"从里到外"。**（本质是递归：父的 mounted 要等所有子组件挂载完成后才触发）

#### 1.8.4 setup 与各钩子的时序细节

```
setup() 执行
  ↓ （props 已解析，data/methods 尚未初始化 —— 所以 setup 中拿不到 this）
beforeCreate
  ↓ （data/computed/methods 初始化完成）
created
  ↓ （模板编译 → render 函数）
beforeMount
  ↓ （生成真实 DOM → 挂载 → 递归挂载子组件）
mounted
```

- setup 中**没有 this**（undefined），且不能访问 `data/methods/computed`；
- setup 是同步调用；如果在 setup 或生命周期钩子中调用 `setInterval`、`addEventListener`，必须在 `onBeforeUnmount/onUnmounted` 清理；
- 组合式函数中的生命周期钩子注册在其被调用的组件上，钩子必须在 setup **同步**调用（不能放进 async 回调/Promise.then 里，否则丢失绑定）。

#### 1.8.5 生命周期常见使用场景

| 钩子 | 典型用途 |
|---|---|
| setup / created | 初始化非 DOM 依赖的数据；**如果请求不依赖 DOM，也可以在这里发** |
| onMounted | 操作 DOM、初始化第三方库（ECharts、编辑器）、发请求（最常用）、获取 ref |
| onBeforeUpdate | 获取更新前的 DOM 状态 |
| onUpdated | 依赖 DOM 更新后的操作（极少用，慎改数据） |
| onBeforeUnmount | 清理：定时器、事件监听、WebSocket、取消请求（AbortController） |
| onActivated / onDeactivated | keep-alive 页面恢复数据刷新、埋点上报 |
| onErrorCaptured | 全局/局部错误监控上报 |

```js
// 经典清理模式
let timer = null
onMounted(() => { timer = setInterval(fetchData, 5000) })
onBeforeUnmount(() => clearInterval(timer))   // 不清理会导致内存泄漏和重复请求
```

#### 1.8.6 发请求应该放在哪个钩子？（面试追问）

- **不依赖 DOM 的请求**：setup / created 即可，越早发起越早拿到数据；
- **依赖 DOM 的请求**（如请求后渲染图表、计算元素尺寸）：必须 onMounted；
- 请求本身**不依赖 created vs mounted** 的区别（它们是同步连续执行的），真正的区别是"是否依赖 DOM 就绪"；
- 实践上 `<script setup>` 顶层代码 = created 时机，直接 `const { data } = await useFetch()` 也行（注意 async setup 需要 `<Suspense>` 包裹）。

---

## 二、重点知识点

### 2.1 ref vs reactive（高频）

| 对比项 | ref | reactive |
|---|---|---|
| 支持类型 | 任意类型 | 仅对象类型 |
| JS 访问 | 需要 `.value` | 直接访问 |
| 解构/展开 | 不丢响应（配 toRefs） | 丢失响应 |
| 重新赋值 | `ref.value = 新对象` 可整体替换 | 直接替换引用会断开响应 |
| 底层 | RefImpl + get/set 拦截 | Proxy |

实践建议：**默认用 ref，逻辑复杂、属性多且不需要整体替换的对象用 reactive**。

### 2.2 为什么要用 toRefs / toRef

```js
const state = reactive({ x: 1, y: 2 })
// 错误：解构后失去响应
const { x, y } = state
// 正确：
const { x, y } = toRefs(state)
```

### 2.3 computed 与 watch 的选择

- **computed**：由已有数据派生新数据，有缓存，必须同步返回值。
- **watch**：执行异步操作或开销较大的副作用（如接口请求）。
- **watchEffect**：多个依赖自动收集，立即执行；拿不到旧值。

### 2.4 组合式函数（Composables）

```js
// useMouse.js —— 逻辑复用
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)
  const update = (e) => { x.value = e.pageX; y.value = e.pageY }
  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))
  return { x, y }
}
```

- 对比 Vue 2 的 mixin：来源清晰、无命名冲突、类型推断好。

### 2.5 性能优化

```js
// 1. v-show vs v-if
//    频繁切换用 v-show（display 控制）；不常变用 v-if（真实销毁/创建）

// 2. v-for 配合唯一 key；避免 v-for 和 v-if 同时作用于同一元素（先 computed 过滤）

// 3. computed 缓存替代重复的模板方法调用

// 4. v-memo / v-once 减少不必要的重新渲染

// 5. 组件懒加载 + 异步组件
const AsyncComp = defineAsyncComponent(() => import('./Heavy.vue'))

// 6. keep-alive 缓存组件状态
<keep-alive include="List">
  <component :is="current" />
</keep-alive>

// 7. 大数据列表：shallowRef / 虚拟滚动
```

### 2.6 Fragment、Teleport、Suspense（三大新特性）

```vue
<!-- Fragment：根节点可以有多个 -->
<template><header /><main /><footer /></template>

<!-- Teleport：渲染到指定 DOM 节点（弹窗场景） -->
<Teleport to="body">
  <div class="modal">弹窗</div>
</Teleport>

<!-- Suspense：处理异步组件加载 -->
<Suspense>
  <template #default><AsyncComp /></template>
  <template #fallback>加载中...</template>
</Suspense>
```

### 2.7 Transition 过渡动画

```vue
<Transition name="fade">
  <p v-if="show">hello</p>
</Transition>

<style>
.fade-enter-active, .fade-leave-active { transition: opacity .3s }
.fade-enter-from, .fade-leave-to { opacity: 0 }
</style>
```

### 2.8 自定义指令

```js
const vFocus = {
  mounted(el, binding) {
    el.focus()
    if (binding.value) console.log(binding.value)
  }
}
// 模板中直接使用 <input v-focus />
```

### 2.9 其他高频 API

```js
import {
  nextTick,           // DOM 更新是异步批量的，修改数据后操作 DOM 需等待
  toRaw,              // 获取 proxy 原始对象
  unref,              // 等价于 isRef(x) ? x.value : x
  isRef, isReactive,  // 类型判断
  markRaw,            // 标记对象永不转为响应式（如第三方实例）
  getCurrentInstance  // 获取当前实例（少用）
} from 'vue'

await nextTick()  // Vue 3 中 nextTick 返回 Promise
```

### 2.10 Pinia 状态管理详解

#### 2.10.1 defineStore 两种风格

```js
// 风格一：Options 风格（类 Vuex，结构清晰，支持 $reset）
export const useUserStore = defineStore('user', {
  state: () => ({ name: '张三', token: '', users: [] }),
  getters: {
    welcome: (state) => `欢迎，${state.name}`,            // 直接用 state（有缓存）
    getUserById: (state) => (id) => state.users.find(u => u.id === id), // getter 传参：返回函数（不缓存）
    info() { return `${this.welcome}，已登录：${!!this.token}` } // this 访问其他 getter
  },
  actions: {
    async login(payload) {                        // action 内 this 就是 store，支持异步
      this.token = (await api.login(payload)).token   // 直接改 state，无需 mutation
    },
    reset() { this.$reset() }           // 恢复为初始值（Options 风格独有）
  }
})

// 风格二：Setup 风格（类组合式函数，TS 推导最好）
export const useCartStore = defineStore('cart', () => {
  const items = ref([])                                   // state → ref
  const totalCount = computed(() => items.value.length)   // getter → computed
  async function addItem(item) { items.value.push(item) } // action → 普通函数
  function reset() { items.value = [] }                   // $reset 需自己封装
  return { items, totalCount, addItem, reset }            // 必须返回全部状态
})
```

| | Options 风格 | Setup 风格 |
|---|---|---|
| state / getter / action | `state()` / `getters` / `actions` | `ref` / `computed` / 函数 |
| `$reset` | 内置支持 | 不支持，需自己写 |
| TS 推导 | getters 用 this 需手动标注 | 完整推导 |

#### 2.10.2 修改 state 的方式与 $patch

```js
const store = useUserStore()

store.name = '李四'                          // 1. 直接改
store.$patch({ name: '李四', token: 'x' })   // 2. 对象式批量修改
store.$patch((state) => {                    // 3. 函数式：多项修改只触发一轮更新
  state.users.push(u1); state.users.splice(0, 1)
})
store.$reset()                               // 4. 重置为初始值（仅 Options 风格）

store.$subscribe((mutation, state) => {      // 订阅变化（持久化插件的底层原理）
  localStorage.setItem('user', JSON.stringify(state))
})   // 返回取消订阅函数；组件中调用默认随组件卸载自动停止
```

面试点：`$patch` 的价值是**合并多次修改为一次触发**；数组多处增删要用函数式（对象式会按 key 覆盖而不是追加）。

#### 2.10.3 storeToRefs：解构不丢响应

```js
const { items, totalCount } = store              // ❌ 直接解构 → 丢失响应式
const { items, totalCount } = storeToRefs(store) // ✅ state/getter 转成 ref 再解构
const { addItem } = store                        // ✅ action 是函数，直接解构
```

#### 2.10.4 持久化插件

安装 `pinia-plugin-persistedstate` 后在 main.js 注册：

```js
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'
const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)   // 注册插件

// store 中开启（Options / Setup 风格都支持）
export const useUserStore = defineStore('user', {
  state: () => ({ token: '', theme: 'dark' }),
  persist: { key: 'user-store', storage: localStorage, pick: ['token'] }
  // pick 只持久化部分字段（旧版本叫 paths）；storage 默认 localStorage
})
```

#### 2.10.5 跨 store 调用

```js
export const useShopStore = defineStore('shop', () => {
  const userStore = useUserStore()   // store 内直接调用另一个 store（惰性实例化）
  const canBuy = computed(() => userStore.token !== '')
  function checkout() {
    if (!userStore.token) return userStore.login()   // 复用其他 store 的 action
  }
  return { canBuy, checkout }
})
```

**本章面试点小结：**

- Pinia 无 mutation：action 直接改 state，Devtools 靠 `$patch` + action 记录实现时间旅行（见 Q24）；
- store **惰性创建**：调用 `useXxxStore()` 时才实例化，可在 router 守卫、任意模块中使用；组件外（pinia 未安装的上下文）需传实例 `useUserStore(pinia)`；
- 重置数据：Options 风格用 `$reset`，Setup 风格要自己封装 reset 函数。

### 2.11 Vue Router 4 路由

#### 2.11.1 创建路由与两种模式

```js
const router = createRouter({
  history: createWebHistory(),        // history 模式；hash 模式用 createWebHashHistory()
  routes
})
app.use(router)
```

history 与 hash 模式区别（高频）：

| | history 模式 | hash 模式 |
|---|---|---|
| URL 形式 | `/user/1` | `/#/user/1` |
| 原理 | `pushState/replaceState` + `popstate` 事件 | 修改 `#` 后的值 + `hashchange` 事件 |
| 服务端配置 | **必须配置回退**：所有路径都返回 index.html，否则刷新/直链 404 | 无需配置 |
| SEO | 友好 | 较差 |

#### 2.11.2 动态路由、嵌套路由、命名视图

```js
const routes = [
  { path: '/user/:id', name: 'user', component: User, props: true }, // 动态路由：params + props 解耦

  // 嵌套路由：子路由渲染在父组件的 <router-view /> 中
  {
    path: '/layout', component: Layout,
    children: [
      { path: 'home', component: Home },           // /layout/home
      { path: '', redirect: '/layout/home' }       // 默认重定向
    ]
  },

  // 命名视图：同一路由渲染多个出口，模板中用 <router-view name="sidebar" /> 指定对应出口
  { path: '/dashboard', components: { default: Main, sidebar: Sidebar, header: DashHeader } }
]
```

- 取参：`const route = useRoute(); route.params.id`；编程式导航：`const router = useRouter(); router.push({ name: 'user', params: { id: 2 } })`；
- `props: true` 把 params 映射为组件 props，组件不再耦合 `$route`，更好复用与测试。

#### 2.11.3 导航守卫完整分类

```js
// ① 全局守卫
router.beforeEach(async (to, from) => {   // 返回 false 取消导航；返回路由地址 = 重定向；不返回 = 放行
  if (to.meta.requiresAuth && !useUserStore().token) return '/login'
})
router.beforeResolve((to, from) => {})        // 导航确认前的最后一道全局关卡
router.afterEach((to, from, failure) => {})   // 无 next、不能改变导航，适合埋点/改标题

// ② 路由独享守卫：只对该路由生效
{ path: '/admin', component: Admin, beforeEnter: (to, from) => { /* ... */ } }

// ③ 组件内守卫（Composition API）
import { onBeforeRouteUpdate, onBeforeRouteLeave } from 'vue-router'
onBeforeRouteUpdate((to, from) => {   // 同组件复用、仅参数变化时触发（/user/1 → /user/2）
  if (to.params.id !== from.params.id) fetchData(to.params.id)
})
onBeforeRouteLeave((to, from) => {    // 离开组件前：常用于未保存提醒
  if (!saved) return window.confirm('内容未保存，确定离开？')
})
```

**完整执行顺序（必背，完整版见 Q25）：**

```
① 导航触发 → ② beforeRouteLeave（旧组件）→ ③ 全局 beforeEach → ④ beforeRouteUpdate（复用组件）
→ ⑤ beforeEnter（独享）→ ⑥ 解析异步路由组件 → ⑦ beforeRouteEnter（新组件，无 this）
→ ⑧ 全局 beforeResolve → ⑨ 导航确认 + afterEach → ⑩ DOM 更新 → next(vm => ...) 回调
```

记忆口诀：**离开旧 → 全局拦 → 更新 → 独享 → 解析新 → 进入新 → resolve → 确认 → afterEach → DOM → next 回调**。

#### 2.11.4 路由元信息 meta 与权限控制

```js
const routes = [
  { path: '/login', component: Login },
  { path: '/admin', component: Admin, meta: { requiresAuth: true, roles: ['admin'], title: '后台' } }
]

router.beforeEach(async (to) => {
  document.title = to.meta.title ?? '默认标题'     // meta 可携带任意自定义字段
  if (to.meta.requiresAuth) {
    const user = useUserStore()
    if (!user.token) return { path: '/login', query: { redirect: to.fullPath } }
    if (to.meta.roles && !to.meta.roles.includes(user.role)) return '/403'
  }
})
```

#### 2.11.5 路由懒加载

```js
{ path: '/about', component: () => import('./views/About.vue') }
```

- **首次导航到该路由时**才执行 `import()` 下载组件 chunk（原理见 Q26）；首页等高频页面直接引入，其余页面一律懒加载。

### 2.12 TypeScript 集成

#### 2.12.1 defineProps 泛型写法与 withDefaults

```ts
// 纯类型声明：编译器自动生成等价的运行时 props 声明与校验
interface Props {
  title: string
  list?: number[]
  status?: 'draft' | 'published'
}
// Vue 3.4 及以前：默认值用 withDefaults
const props = withDefaults(defineProps<Props>(), {
  title: '默认标题',
  list: () => [],            // 引用类型默认值依然要工厂函数
})
// Vue 3.5+：响应式 props 解构，默认值直接写在解构里（保持响应式）
const { title = '默认标题', list = [] } = defineProps<Props>()
```

#### 2.12.2 defineEmits 类型化

```ts
const emit = defineEmits<{
  change: [id: number]                          // 元组语法（3.3+）
  update: []                                    // 无参数事件
}>()
emit('change', 1)        // emit 调用处有完整类型检查与提示
```

#### 2.12.3 PropType：运行时写法中标注复杂类型

```ts
import type { PropType } from 'vue'
defineProps({
  user: { type: Object as PropType<UserInfo>, required: true },
  callback: { type: Function as PropType<(id: number) => void>, default: () => {} }
})
```

#### 2.12.4 ref 的类型推断与标注

```ts
const count = ref(0)                        // 自动推断 Ref<number>
const user = ref<User | null>(null)         // 初值为 null / 联合类型时必须显式泛型
const el = ref<HTMLElement | null>(null)    // 模板 / DOM ref
```

#### 2.12.5 模板中的类型收窄

```vue
<template>
  <!-- v-if 收窄：分支内 maybe 被收窄为 string，可安全调用方法 -->
  <p v-if="maybe">{{ maybe.toUpperCase() }}</p>
</template>
```

要点：泛型 `defineProps` 在编译期**生成运行时声明**（接口等运行时无法表达的复杂类型会跳过校验）；`<script setup lang="ts">` 是 TS 项目标准写法；props 收窄同理（`v-if="props.user"` 后可安全访问 `.name`）。

### 2.13 SSR 与 Nuxt 基础

#### 2.13.1 SSR 原理与 hydration

```
① 请求 → Node 执行组件代码，渲染为 HTML 字符串返回（首屏快、SEO 好，爬虫可抓完整内容）
② 下发 JS bundle，执行 hydration（水合）：在已有 HTML 上"激活"——
   重建组件实例与响应式、绑定事件监听，之后交互体验与 SPA 一致
```

#### 2.13.2 SSR 与 SPA 对比

| | SPA（客户端渲染） | SSR（服务端渲染） |
|---|---|---|
| 首屏 | 等待 JS 下载执行，白屏时间长 | HTML 直出，首屏快 |
| SEO | 差（爬虫拿到空壳） | 好 |
| 服务器压力 | 低（静态资源托管） | 高（每次请求实时渲染） |
| 开发成本 | 低 | 高（双端思维、约束多） |
| 适用 | 后台管理系统、登录后的应用 | 官网、内容站、C 端营销页 |

#### 2.13.3 SSR 注意点（面试常问）

1. **生命周期差异**：服务端只执行 `setup`（等价于 beforeCreate/created）；`onMounted` 及之后的钩子只在浏览器执行 → 服务端严禁操作 DOM；
2. **window / document 不存在**：在服务端访问浏览器 API 直接报错；要放进 `onMounted`，或用 `import.meta.client`（Nuxt 提供）判断只在客户端执行；
3. **数据预取**：`onServerPrefetch(async () => {...})` 在服务端渲染前拉数据，再通过状态序列化传给客户端，保证双端一致；
4. **状态污染 / 内存泄漏**：服务端是常驻进程，全局单例状态会跨请求共享 → 每个请求必须创建全新的 app 实例；
5. **hydration 不匹配**：依赖 `Date.now()`、`Math.random()`、localStorage 的渲染会导致两端输出不一致而告警。

#### 2.13.4 Nuxt 3 一句话

约定式目录：`pages/` 文件自动生成路由，`components/`、`composables/` 自动导入，`server/api/` 写服务端接口；数据获取用 `useAsyncData / useFetch`（双端执行、自动传输状态）。

### 2.14 Vue 测试

#### 2.14.1 环境与基本用法（Vitest + Vue Test Utils）

```bash
npm i -D vitest @vue/test-utils jsdom
```

```js
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import Counter from './Counter.vue'

describe('Counter.vue', () => {
  it('点击按钮后 count 自增', async () => {
    const wrapper = mount(Counter, { props: { initial: 0 } })
    await wrapper.find('button').trigger('click')   // trigger 必须 await，等待 DOM 更新
    expect(wrapper.text()).toContain('1')
  })
  it('点击后向父组件 emit change', async () => {
    const wrapper = mount(Counter)
    await wrapper.find('button').trigger('click')
    expect(wrapper.emitted('change')[0]).toEqual([1])   // emitted 断言事件及参数
  })
})
```

#### 2.14.2 mount vs shallowMount

| | mount | shallowMount |
|---|---|---|
| 子组件 | 真实渲染全部子组件 | 子组件 stub 打桩，不渲染内部 |
| 特点 | 接近集成测试，慢 | 隔离当前组件，快、断言聚焦 |
| 场景 | 关键交互流程 | 只验证当前组件的逻辑/输出 |

#### 2.14.3 测试原则

1. **测行为而非实现**：断言用户可见的输出（文本、事件、DOM），不测组件私有变量；
2. **选择器用 data-test**：不依赖易变的 class / DOM 结构；
3. **异步必须 await**：`trigger()`、`setProps()` 返回 Promise，不 await 断言会跑在更新之前；
4. **合理粒度**：工具函数 / 组合式函数做纯单元测试，组件只测关键交互，不为覆盖率堆砌断言。

---

## 三、实现原理或解析

### 3.1 响应式原理（Proxy）

Vue 3 使用 ES6 `Proxy` 重写响应式，替代 Vue 2 的 `Object.defineProperty`：

```js
// 简化示意
const proxy = new Proxy(target, {
  get(target, key, receiver) {
    track(target, key)            // 依赖收集
    return Reflect.get(target, key, receiver)
  },
  set(target, key, value, receiver) {
    const old = target[key]
    const result = Reflect.set(target, key, value, receiver)
    if (old !== value) trigger(target, key) // 触发更新
    return result
  }
})
```

核心三件套：`reactive`（Proxy 代理）+ `effect`（副作用函数）+ `track/trigger`（依赖收集与触发），配合 `WeakMap` 存储依赖图。

#### 3.1.1 整体架构与依赖存储结构

Vue 3 响应式源码位于 `@vue/reactivity` 包，核心结构如下：

```
effect（副作用） ←→ targetMap（依赖图）
```

**targetMap 的三层嵌套结构**（源码 `targetMap: WeakMap<any, Map<string, Set<ReactiveEffect>>>`）：

```
targetMap (WeakMap)
 └── target（原始对象 → 因为是 WeakMap，对象销毁时依赖自动 GC）
      └── depsMap (Map)
           └── key（属性名）
                └── dep (Set<ReactiveEffect>)  ← 收集所有依赖该属性的副作用
```

```js
// 简化版存储结构
const targetMap = new WeakMap()

function getDep(target, key) {
  let depsMap = targetMap.get(target)
  if (!depsMap) targetMap.set(target, (depsMap = new Map()))
  let dep = depsMap.get(key)
  if (!dep) depsMap.set(key, (dep = new Set())) // Vue 3.4+ dep 是一个 class，内部含 Set
  return dep
}
```

> 为什么用 WeakMap？以**原始对象**为 key，当组件销毁、对象不再被引用时，对应的依赖关系会被垃圾回收器自动回收，避免内存泄漏（Vue 2 需要手动清理 Dep）。
> 为什么 dep 用 Set？同一属性可能被同一个 effect 多次读取，Set 自动去重；删除依赖时 O(1)。

#### 3.1.2 副作用 effect 与 activeEffect 机制

**响应式更新链条**：组件的渲染函数本质上就是一个 effect（`render effect`）。

```js
// 极简版 effect 实现
let activeEffect = null        // 当前正在执行的副作用（全局单例栈）
const effectStack = []         // effect 栈：处理嵌套 effect

function effect(fn) {
  const effectFn = () => {
    cleanup(effectFn)          // 1. 先清除旧依赖（解决分支切换导致的残留依赖）
    activeEffect = effectFn
    effectStack.push(effectFn)
    fn()                       // 2. 执行时读取响应式数据 → 触发 get 拦截 → track
    effectStack.pop()
    activeEffect = effectStack[effectStack.length - 1] // 3. 还原外层 effect
  }
  effectFn.deps = []           // 记录该 effect 被收集进哪些 dep，便于 cleanup
  effectFn()
  return effectFn
}

function cleanup(effectFn) {
  // 双向清理：从所有收集过自己的 dep 中删除自己
  effectFn.deps.forEach(dep => dep.delete(effectFn))
  effectFn.deps.length = 0
}
```

**为什么需要 effectStack？** 处理嵌套 effect，保证 `activeEffect` 始终指向内层正在执行的 effect，避免依赖收集错误。

**为什么每次执行前要 cleanup？** 解决条件分支切换的脏依赖：

```js
const data = reactive({ ok: true, text: 'hello' })
effect(() => {
  // ok 为 true 时，text 被收集为依赖；一旦 ok 变为 false，
  // text 就不再被读取，但如果不清理，text 变化仍会触发重渲染
  document.body.innerText = data.ok ? data.text : 'not'
})
```

#### 3.1.3 track（依赖收集）与 trigger（触发更新）

```js
function track(target, key) {
  if (!activeEffect) return            // 没有正在执行的 effect，无需收集
  const dep = getDep(target, key)
  dep.add(activeEffect)                // dep → effect
  activeEffect.deps.push(dep)          // effect → dep（双向记录，供 cleanup 使用）
}

function trigger(target, key) {
  const depsMap = targetMap.get(target)
  if (!depsMap) return
  const dep = depsMap.get(key)
  if (!dep) return

  // 关键细节：拷贝一份再遍历，避免遍历时 effect 重新收集导致死循环
  const effectsToRun = new Set(dep)
  effectsToRun.forEach(effectFn => {
    // 避免无限递归：effect 内部同时读+写同一属性时跳过自身
    if (effectFn !== activeEffect) effectFn()
  })
}
```

**trigger 的特殊处理（源码细节，面试加分点）：**

1. **遍历前拷贝**：`new Set(dep)`，因为 effect 执行时会重新 track，修改正在遍历的 Set 会抛错或死循环。
2. **跳过 activeEffect 自身**：`count++` 在同一个 effect 里读+写，避免自己触发自己。
3. **区分 `ADD` / `DELETE` / `SET`**：
   - 新增属性、删除属性时，要触发与该属性**相关联的 `ITERATE_KEY` 依赖**（`v-for`、`Object.keys` 等遍历操作读取了 `ownKeys`，收集在 ITERATE_KEY 上）；
   - 数组 length 变化时要触发所有**索引大于新 length 的元素**的依赖；
   - `SET` 值没变时不触发（`NaN !== NaN` 例外）。

#### 3.1.4 Proxy 拦截器完整实现（reactive 核心handlers）

```js
const baseHandlers = {
  get(target, key, receiver) {
    // 特殊标志：__v_isReactive 用于 isReactive() 判断
    if (key === ReactiveFlags.IS_REACTIVE) return true
    if (key === ReactiveFlags.RAW) return target   // toRaw 用

    track(target, key)                   // 依赖收集

    const res = Reflect.get(target, key, receiver)
    if (isObject(res)) {
      // 惰性深代理：访问到内层对象时才递归转为 reactive（性能关键！）
      // Vue 2 是初始化时递归遍历所有层级，Vue 3 是用到哪层代理哪层
      return reactive(res)
    }
    return res
  },

  set(target, key, value, receiver) {
    const oldValue = target[key]
    const hadKey = Object.prototype.hasOwnProperty.call(target, key)

    const result = Reflect.set(target, key, value, receiver)

    // 只有值真正变化（或新增/删除属性）才触发
    if (!hadKey) {
      trigger(target, 'add', key)        // 新增 → 触发 ITERATE_KEY
    } else if (oldValue !== value) {
      trigger(target, 'set', key)        // 修改
    }
    return result
  },

  deleteProperty(target, key) {
    const hadKey = Object.prototype.hasOwnProperty.call(target, key)
    const result = Reflect.deleteProperty(target, key)
    if (hadKey) trigger(target, 'delete', key)
    return result
  },

  has(target, key) {       // 拦截 'key' in obj
    track(target, key)
    return Reflect.has(target, key)
  },

  ownKeys(target) {        // 拦截 Object.keys / for...in
    // 遍历操作收集到特殊的 ITERATE_KEY 上
    track(target, Symbol('iterate'))
    return Reflect.ownKeys(target)
  }
}
```

**为什么 Proxy 必须配合 Reflect？**

1. **正确处理 getter 中的 this**：`Reflect.get(target, key, receiver)` 把 `receiver`（代理对象）传给原对象的 getter，保证 getter 内部的 `this` 指向代理，深层属性的读取也能走代理拦截（否则嵌套对象的响应式会断）。
2. **保证返回值正确**：Proxy 拦截方法返回值语义与原对象一致（如 `Reflect.set` 返回布尔值）。
3. **与继承相关**：receiver 参数解决了从原型链上继承代理对象时的依赖收集错乱问题。

#### 3.1.5 数组与集合类型的处理

- **数组**：Vue 3 对数组方法的处理通过 `instrumentations` 重写（如 `push/pop/shift` 等），避免这些方法内部读取 `length` 和索引导致依赖爆炸；监听 `length` 变化触发索引依赖。
- **Map/Set**：Proxy 可以直接代理集合类型（`defineProperty` 根本无法监听 Map/Set），Vue 3 重写了 `get/set/has/delete/forEach/size` 等方法。
- **迭代器**：`Symbol.iterator`、`values`、`entries` 都做了拦截，支持 `for...of` 遍历响应式集合。

```js
// Map/Set 方法重写示意
function instrumentationsGet(target, key) {
  target = toRaw(target)                 // 先拿原始对象
  const res = target.get(key)
  track(target, key)                     // 手动收集依赖
  return isObject(res) ? reactive(res) : res
}
```

#### 3.1.6 ref 的实现原理

ref 是一个 class（`RefImpl`），通过**访问器属性（getter/setter）**拦截 `.value`：

```js
class RefImpl {
  private _value          // 保存"响应式化"后的值
  private _rawValue       // 保存原始值（避免深比较时误判）
  public dep = new Set()  // ref 的依赖集合（不走 targetMap）

  constructor(value, isShallow = false) {
    this._rawValue = value
    // 对象类型的 ref：内部自动用 reactive 包装（深层响应）
    this._value = isShallow || !isObject(value) ? value : reactive(value)
  }

  get value() {
    trackRefValue(this)          // 等价于 track，收集到自己的 dep
    return this._value
  }

  set value(newVal) {
    if (hasChanged(newVal, this._rawValue)) {   // Object.is 比较
      this._rawValue = newVal
      this._value = isObject(newVal) ? reactive(newVal) : newVal
      triggerRefValue(this)      // 等价于 trigger
    }
  }
}
```

要点：**ref = 拦截 `.value` 读写的响应式包装**；对象类型的 ref 内部复用了 reactive，所以 `ref({a:1}).value.a` 的修改也是响应式的。

#### 3.1.7 computed 的实现（懒计算 + 脏检查）

```js
class ComputedRefImpl {
  private _value
  private dirty = true          // 脏值标记：依赖变化后重新计算

  constructor(getter) {
    // computed 本质是一个特殊的 effect：
    // scheduler 调度器不立即执行 getter，只把 dirty 标记为 true
    this.effect = new ReactiveEffect(getter, () => {
      if (!this.dirty) {
        this.dirty = true
        // 关键：computed 作为依赖被上层 effect 收集，
        // 脏值变化后要手动触发上层 effect
        triggerRefValue(this)
      }
    })
  }

  get value() {
    if (this.dirty) {            // 只有脏了才真正执行 getter
      this._value = this.effect.run()
      this.dirty = false
      trackRefValue(this)        // 收集依赖 computed 的 effect
    }
    return this._value
  }
}
```

这就是 computed **有缓存**的原理：依赖不变（dirty 为 false）时读 `.value` 不重新执行 getter；这也是"computed 内不写异步"的原因——同步脏检查模型无法感知异步变化。

#### 3.1.8 完整工作流程串讲（面试标准答案）

```
① 组件初始化：编译模板 → 生成 render 函数 → 包装为 render effect（响应式副作用）
② effect 执行：读取模板中的响应式数据
     ↓ 触发 Proxy 的 get 拦截
③ track：把 render effect 收集到 targetMap 对应属性的 dep 中
④ 用户修改数据：proxy.set 拦截 → 值变化
⑤ trigger：从 dep 中取出所有 effect
⑥ 调度器（scheduler）：默认 nextTick 批量、异步执行（去重 + 按组件 id 排序，保证父先子后）
⑦ 重新执行 render effect → diff → 更新 DOM
```

关键记忆点：

| 机制 | 实现 | 目的 |
|---|---|---|
| 依赖收集 | Proxy get + track → WeakMap 嵌套 Map/Set | 谁用了数据 |
| 触发更新 | Proxy set/delete + trigger → 遍历 dep | 通知谁 |
| 去重批量 | 调度器 + 微任务队列（nextTick） | 一次修改只更新一次 |
| 惰性深代理 | get 内层返回 `reactive(res)` | 初始化性能 |
| cleanup | effect 双向记录 deps | 解决分支切换脏依赖 |
| computed 缓存 | dirty 标记 + scheduler | 依赖不变不重算 |

### 3.2 编译优化与运行时深入

#### 3.2.1 模板编译流程

```
template → parse（解析：生成 AST）→ transform（转换：标记静态、打 PatchFlag、生成 codegenNode）
→ generate（生成：产出 render 函数代码字符串）
```

- SFC 在**构建期**由 `@vitejs/plugin-vue` 等插件预编译，运行时只执行 render 函数（runtime-only），体积更小；只有在浏览器内直接写 template 字符串时，才需要带编译器的完整版 Vue（template-explorer.vuejs.org 可在线查看编译产物）。

#### 3.2.2 编译前后对比（三大优化看产物）

模板：

```vue
<div>
  <h1>静态标题</h1>
  <span :class="cls">{{ msg }}</span>
  <button @click="onClick">按钮</button>
</div>
```

编译产物（简化）：

```js
// ① 静态提升 hoistStatic：静态节点提到 render 外，只创建一次，重渲染直接复用
const _hoisted_1 = /*#__PURE__*/ _createElementVNode("h1", null, "静态标题")

export function render(_ctx, _cache, $props) {
  return (_openBlock(), _createElementBlock("div", null, [
    _hoisted_1,                                   // 静态节点直接引用
    _createElementVNode("span", { class: _ctx.cls },
      _toDisplayString(_ctx.msg), 2 /* CLASS | TEXT */),  // ② PatchFlag：只标记动态部分
    _createElementVNode("button", {
      // ③ cacheHandlers：事件缓存进 _cache，函数引用稳定，避免子组件无谓更新
      onClick: _cache[0] || (_cache[0] = (...args) => _ctx.onClick(...args))
    }, "按钮")
  ]))
}
```

| 优化 | 做法 | 收益 |
|---|---|---|
| 静态提升 | 静态 VNode 提到 render 函数外只创建一次 | 重渲染复用引用，免重复创建 |
| PatchFlags | 动态节点打数字标记（TEXT=1、CLASS=2、PROPS=8…） | diff 只比对被标记的属性 |
| cacheHandlers | 内联事件函数缓存进 `_cache` | 函数引用稳定，减少子组件更新 |

#### 3.2.3 PatchFlags 与 Block Tree

- **PatchFlag**：编译期给每个动态节点标注"哪些部分是动态的"（文本 / class / style / props / STABLE_FRAGMENT 等），运行时按标记做**靶向更新**；
- **Block Tree**：`openBlock()` 创建 Block 节点时，把后代中**所有动态节点**收集进扁平的 `dynamicChildren` 数组，diff 直接遍历该平面数组精确更新，**不再递归比对整棵树**；v-if / v-for 等结构性指令会创建新 Block，保证层级变化时收集依然正确。

#### 3.2.4 运行时 vs 编译时

| | runtime-only | runtime + compiler |
|---|---|---|
| 输入 | render 函数（预编译产物） | template 字符串 |
| 体积 | 更小（不含编译器） | 更大 |
| 场景 | SFC + 构建工具（主流） | 浏览器内联 template |

#### 3.2.5 自定义渲染器 createRenderer

```js
const { createApp } = createRenderer({
  createElement(tag) { /* 按平台创建节点：Canvas / 终端 / 小程序 */ },
  insert(child, parent, anchor) { /* 插入节点 */ },
  remove(el) { /* 删除节点 */ },
  patchProp(el, key, prevValue, nextValue) { /* 更新属性 */ },
  createText, setText, parentNode, nextSibling   // 共 20+ 个平台操作 API
})
createApp(App).mount(canvasRoot)   // 同一套组件/响应式模型，渲染到非 DOM 宿主
```

- Vue 把**核心运行时**（响应式 + 组件调度 + diff）与**平台 DOM 操作**解耦；`vue` 包只是内置了 DOM 渲染器；
- 应用场景：Canvas/WebGL UI、小程序适配层（uni-app / Taro）、终端 UI 等（详见 Q29）。

---

## 四、面试重点

### Q1：Vue 3 相比 Vue 2 有哪些重要变化？

1. **响应式**：`Object.defineProperty` → `Proxy`（可监听新增/删除属性、数组索引、length）。
2. **API 风格**：Options API → Composition API，逻辑按功能聚合、更好的复用与 TS 支持。
3. **性能**：编译时优化——静态提升（hoistStatic）、Patch Flag、事件缓存（cacheHandler）、Tree-shaking，包体积更小、运行更快。
4. **新特性**：Fragment、Teleport、Suspense、`<script setup>`、`defineModel`。
5. **生命周期**：`beforeDestroy/destroyed` 更名为 `beforeUnmount/unmounted`。

### Q2：为什么 Vue 3 的响应式要用 Proxy？defineProperty 有什么缺点？

`defineProperty` 缺点：

- 无法监听**对象属性的新增/删除**（需要 `$set/$delete`）；
- 无法原生监听**数组下标和 length 变化**（Vue 2 是重写数组方法 hack）；
- 需要递归遍历初始化整个对象，深层对象开销大。

`Proxy` 优势：拦截整个对象的所有操作（get/set/has/deleteProperty 等），新增删除属性、数组变化都能监听，且惰性代理（访问时才递归），性能更好。**局限：不兼容 IE11。**

### Q3：ref 和 reactive 的区别？为什么 ref 需要 .value？

- `ref` 可以包装任意类型；底层是一个携带 `get/set` 拦截的 `RefImpl` 对象，`.value` 是为了通过 getter/setter 拦截实现依赖收集和触发更新（基本类型无法用 Proxy 代理）。
- `reactive` 基于 Proxy，只能代理对象类型；解构或展开会失去响应性。
- 模板中 ref 自动解包（脱 ref），不需要 `.value`。

### Q4：computed 和 watch 的区别？

- **computed**：计算属性，有缓存（依赖不变不会重新计算），必须返回值，不能执行异步。
- **watch**：没有缓存，数据变化就执行回调，适合异步或开销大的操作，能拿到新旧值，可配置 `immediate`、`deep`、`flush`。
- **watchEffect**：立即执行一次并自动追踪依赖，适合"依赖很多、只关心执行"的场景。

### Q5：v-if 和 v-show 的区别？

| | v-if | v-show |
|---|---|---|
| 原理 | 真实的创建/销毁元素 | `display: none` 切换 |
| 开销 | 切换开销大 | 初始渲染开销大 |
| 场景 | 条件很少变化 | 频繁切换 |
| 支持模板 | 可用于 `<template>` | 不能用于 template |

**v-if 和 v-for 优先级**：Vue 3 中 v-if 优先级更高（可访问 v-for 的变量但不推荐），同一个元素同时使用会导致语法歧义，Vue 3 官方不推荐，应先在 computed 中过滤。

### Q6：v-model 的原理？组件上如何使用？

- 表单元素上：`v-model` 是 `:value` + `@input` 的语法糖。
- 组件上：`v-model="x"` 等价于 `:modelValue="x"` + `@update:modelValue="x = $event"`；子组件通过 `defineModel()`（3.4+）或 `props + emit` 实现。
- 可用 `v-model:title` 绑定多个具名 model。

### Q7：nextTick 的原理和作用？

Vue 的 DOM 更新是**异步批量**的：数据变化后不会立即更新 DOM，而是把更新任务放进微任务队列（Promise.then / MutationObserver），同一轮循环内的多次数据修改只触发一次更新。

`nextTick(cb)` 把回调加到队列末尾，保证在 DOM 更新完成后执行。典型场景：修改数据后立刻读取 DOM / 滚动 / 获取元素尺寸。Vue 3 中 `nextTick` 返回 Promise，可 `await nextTick()`。

### Q8：Vue 组件间通信方式有哪些？

1. **props / emits** —— 父子最常用。
2. **v-model / defineModel** —— 双向绑定。
3. **ref + defineExpose** —— 父组件直接调用子组件方法。
4. **provide / inject** —— 跨层级注入（祖先 → 后代）。
5. **Pinia / 全局状态** —— 跨组件、跨页面共享。
6. **$attrs** —— 属性透传给深层组件。
7. **事件总线（mitt）** —— 少量非父子场景，避免滥用。

### Q9：Vue 3 组件的通信中 provide/inject 怎么用？有什么坑？

```js
// 祖先
provide('theme', readonly(theme)) // 建议传 readonly，防止子级随意修改
// 后代
const theme = inject('theme', 'light') // 第二参数为默认值
```

坑点：provide 的值如果不是响应式对象，子组件拿到后不更新；传函数（如 `provide('count', () => count.value)`）或直接传 ref/reactive 可保持响应。

### Q10：为什么 v-for 要加 key？用 index 有什么问题？

key 是虚拟 DOM diff 时判断"是否是同一节点"的依据：

- **无 key / 用 index**：diff 策略退化为就地复用，列表顺序变化时可能出现状态错乱（如输入框内容串位）、多余的更新。
- **唯一 id 作为 key**：可以正确移动节点、最大化复用。

**注意：key 不要用随机数或 Math.random()，否则每次都重建节点。**

### Q11：说说 Vue 3 的 diff 算法优化（Patch Flags）

编译阶段给动态节点打上 **PatchFlag** 标记（如 TEXT、CLASS、PROPS、STABLE_FRAGMENT），运行时 diff 只对比带标记的动态部分，跳过静态内容；配合**静态提升**（静态节点只创建一次）、**Block Tree**（动态节点平面收集），大幅减少 diff 范围。

### Q12：Composition API 相比 Options API 的优势？

1. 逻辑按**功能组织**而非选项类型，大组件可读性更好；
2. 通过**组合式函数**实现无副作用、来源清晰的逻辑复用（替代 mixin）；
3. **TypeScript 类型推导**更友好；
4. 更好的 Tree-shaking。

Options API 依然完全支持，简单小组件使用 Options API 也很清晰；两者可共存。

### Q13：watch 监听 reactive 对象要注意什么？

```js
const state = reactive({ a: { b: 1 } })

// 错误：直接监听 reactive 的属性（解构丢响应）
watch(state.a, cb)          // 不推荐
watch(() => state.a.b, cb)  // 正确：用 getter
watch(state, cb, { deep: true }) // 正确：深度监听整个对象
```

监听 `reactive` 整个对象时隐式开启 deep；监听 getter 返回的对象需要显式 `deep: true`。

### Q14：什么是组合式函数（Composable）？写一个约定规范。

- 命名以 `use` 开头：`useMouse`、`useFetch`。
- 内部可以使用所有 Composition API（ref、watch、生命周期等）。
- 在 `setup` / `<script setup>` 中同步调用；返回 ref 而非 reactive（便于解构保持响应）。
- 副作用要在 `onUnmounted` 清理，避免内存泄漏。

### Q15：keep-alive 的原理和参数？

`<keep-alive>` 缓存组件实例的 VNode 和组件实例，切换时命中缓存则不重新创建，触发 `activated/deactivated` 而非重新走 mounted。

- `include / exclude`：按组件名匹配。
- `max`：LRU 淘汰策略限制缓存数量。

```vue
<keep-alive :include="['List']" :max="10">
  <component :is="view" />
</keep-alive>
```

### Q16：Vue 3 中如何实现懒加载 / 异步组件？

```js
// 路由懒加载
const routes = [{ path: '/about', component: () => import('./About.vue') }]

// 异步组件 + 加载态
import { defineAsyncComponent } from 'vue'
const AsyncComp = defineAsyncComponent({
  loader: () => import('./Heavy.vue'),
  loadingComponent: Loading,
  delay: 200,
  timeout: 3000
})
```

### Q17：说说 Pinia 和 Vuex 的区别？

| | Pinia（Vue 3 官方推荐） | Vuex 4 |
|---|---|---|
| 架构 | 无 mutation，action 可直接改 state，天然支持异步 | mutation 同步修改，action 提交 mutation |
| 模块 | 平铺式多个 store，天然模块化 | modules 嵌套，命名空间繁琐 |
| TS 支持 | 极佳 | 一般 |
| 体积 | ~1KB，无冗余 API | 更大 |
| devtools | 支持 | 支持 |

### Q18：Vue 3 性能提升的具体手段？（面试综合题）

**编译时**：静态提升、PatchFlag、事件处理缓存、Block Tree、Tree-shaking（未使用的 API 不打包）。

**运行时**：Proxy 惰性响应式（初始化更快）、diff 算法只 diff 动态部分。

**开发实践**：v-show/v-if 合理选择、key 唯一、computed 缓存、v-memo、keep-alive、懒加载、shallowRef/markRaw 处理大列表和第三方对象、组件拆分。

### Q19：Vue 组件什么时候会重新渲染？

- 组件内的响应式数据变化且**该数据在渲染函数中被读取过**（依赖收集）；
- props 变化、slot 内容变化、父组件重渲染导致子组件更新（无 props 变化时子组件默认跳过实际 DOM 更新，但仍执行 diff）。
- Vue 是**组件级**的更新：一个数据变化只触发使用了该数据的组件更新。

### Q20：setup 语法糖中 defineProps / defineEmits / defineExpose 分别是什么？

```js
const props = defineProps({
  title: String,
  list: { type: Array, required: true, default: () => [] }
})
const emit = defineEmits(['change', 'update'])
defineExpose({ open, close }) // 暴露给父组件 ref 访问
```

这三个是**编译器宏**，不需要 import，仅在 `<script setup>` 中可用，编译后消失。

### Q21：defineModel 是什么？解决了什么问题？

`defineModel()` 是 Vue 3.4 新增的编译器宏，子组件内直接声明双向绑定：

```vue
<script setup>
const model = defineModel()            // 等价于 props.modelValue + emit('update:modelValue')
const title = defineModel('title')     // 具名 v-model:title
</script>
<template><input v-model="model" /></template>   <!-- 返回 ref，可直接当值用 -->
```

- 解决的问题：以前要写 `defineProps` + `defineEmits(['update:modelValue'])` + 手动 emit 三段样板代码；现在返回一个 ref，读取取 prop 值、赋值自动 emit，还能直接 watch；
- 本质仍是**单向数据流**：子组件 emit，父组件决定是否更新，没有破坏数据流向。

### Q22：v-memo 的作用与使用条件？

`v-memo="[]"`：依赖数组不变时，**跳过该元素及整个子树的 VNode 创建与 diff**，直接复用缓存。

```vue
<li v-for="item in list" :key="item.id" v-memo="[item.id === selected]">{{ item.name }}</li>
```

使用条件：① 必须传依赖数组，任一值变化才重新渲染；② 与 `v-for` 配合收益最大（大量不变项整体跳过）；③ v-for 中依赖要含 item 关键字段，否则渲染过期内容；④ 自带比对开销，**只在确有瓶颈的大列表上用**，普通场景是负优化。

### Q23：Vue 3 的 diff 与 Vue 2 的 diff 有什么区别？

相同点：都是同层比较，都先做头头、尾尾、头尾、尾头四种快速比对，命中直接复用。

| | Vue 2（双端 diff） | Vue 3（快速 diff） |
|---|---|---|
| 乱序部分处理 | 循环遍历旧节点 O(n²) 寻找可复用项 | 预处理头尾相同部分后，中间乱序部分用**最长递增子序列（LIS）**确定不用移动的节点 |
| 移动策略 | 找到就移动，移动次数多 | LIS 命中的节点**保持不动**，只移动其余节点，移动次数最少 |
| diff 范围 | 全量递归 | Block Tree + PatchFlag，只处理动态节点 |

### Q24：Pinia 为什么取消了 mutation？

1. Vuex 的"mutation 同步、action 提交 mutation"是历史包袱，实际开发常直接跳过 mutation，属于纯样板代码；
2. Devtools 时间旅行不再依赖 mutation 记录（靠 `$patch` + action 即可还原）；
3. 少一层映射、TS 推导链路更短；心智模型统一：store 里改 ref 与组件里改 ref 一致。需要约束时可用 `readonly()` 包装或代码规范。

### Q25：Vue Router 导航守卫的完整执行顺序？

```
beforeRouteLeave（旧组件）→ 全局 beforeEach → beforeRouteUpdate（复用组件）
→ 路由独享 beforeEnter → 解析异步路由组件 → beforeRouteEnter（新组件，无 this）
→ 全局 beforeResolve → 导航确认 → 全局 afterEach → DOM 更新 → next(vm => ...) 回调
```

两个易错点：`beforeRouteEnter` 是唯一访问不到 `this` 的组件内守卫（实例尚未创建），要拿实例只能通过 `next(vm => ...)`；`afterEach` 没有 `next`，不能改变导航，适合埋点、改标题。

### Q26：路由懒加载的原理？

```js
{ path: '/about', component: () => import('./views/About.vue') }
```

- `import()` 是动态导入，返回 Promise；构建工具解析到它会把目标模块**拆成独立 chunk**（代码分割）；
- routes 里存的只是**返回 Promise 的函数**，首次导航命中该路由时才执行 `import()` 下载 chunk；收益是首屏体积小、按需加载，可配合 `prefetch / preload` 优化后续导航。

### Q27：keep-alive 如何与路由结合？

```vue
<router-view v-slot="{ Component }">
  <keep-alive :include="cachedViews"><component :is="Component" /></keep-alive>
</router-view>
```

- Vue 3 必须用 `v-slot="{ Component }"` 拿到组件 VNode 再包 keep-alive（不能像 Vue 2 直接嵌套 `<router-view>`）；
- `include / exclude` 按**组件 name** 匹配（`defineOptions({ name: 'List' })` 声明），常配合路由 `meta.keepAlive` 动态维护缓存名单；
- 被缓存页面切换走 `onActivated / onDeactivated`，首次进入仍执行 onMounted；`max` 限制缓存数量（LRU 淘汰）。

### Q28：Suspense 的使用与限制？

```vue
<Suspense>
  <template #default><AsyncComp /></template>
  <template #fallback>加载中…</template>
</Suspense>
```

- 适用对象：**顶层 await 的异步 setup 组件**或 defineAsyncComponent 创建的异步组件；等待期间渲染 fallback，完成后切换 default；
- 限制：至今仍是**实验性 API**（语义可能变化）；多个异步子组件会一起等待；加载错误要配合 `onErrorCaptured` 捕获；SSR 下 fallback 无法正常序列化（输出会等全部完成）；嵌套 Suspense 边界行为复杂，生产环境需谨慎评估。

### Q29：自定义渲染器的应用场景？

`createRenderer()` 让开发者提供一套节点操作实现（createElement/insert/remove/patchProp…），复用 Vue 的响应式、组件调度与 diff：

1. **Canvas / WebGL** 渲染整套 UI（游戏界面、可视化大屏）；
2. **小程序适配**：uni-app、Taro 把 VNode 操作映射为小程序的 setData；
3. **终端 UI**：在命令行里用 Vue 组件写界面（类似 React 生态的 ink）；
4. **非 DOM 宿主**：Web Components、原生 App 桥接等自定义环境。

### Q30：组合式函数与 mixin 的对比？

| | mixin | 组合式函数（Composable） |
|---|---|---|
| 来源追溯 | 属性注入 this，来源不明确 | 显式 import，来源一目了然 |
| 命名冲突 | 属性/方法易冲突，覆盖规则隐晦 | 作用域天然隔离，可显式重命名 |
| TS 支持 | 差 | 完整类型推导 |
| 灵活性 | 无法传参、返回值不透明 | 函数调用：可传参、可返回 ref |

### Q31：v-html 有什么 XSS 风险？如何防护？

- `v-html` 把字符串按**原始 HTML** 插入；内容若来自用户输入，攻击者可注入 `<script>`、`<img onerror=...>`、`javascript:` 链接等，盗取 cookie、伪造请求；
- 防护：
  1. 用户输入一律用 `{{ }}` 插值（自动 HTML 转义），不用 v-html；
  2. 必须渲染富文本时，先用 **DOMPurify** 等库白名单过滤，编辑器限制可写标签与事件属性；
  3. 服务端入库前过滤 + 设置 CSP 响应头兜底。

### Q32：Vue 3 为什么不需要 Vue.set？数组索引赋值为什么也是响应的？

- Vue 2 的 `Object.defineProperty` 只能劫持**初始化时已存在的属性**，无法感知"新增属性"和数组索引/length 变化，只能用 `Vue.set/$set` + 重写数组方法来 hack；
- Vue 3 的 `Proxy` 代理整个对象：`set` 拦截器天然能捕获新增/删除属性（配合 `ownKeys` 触发 ITERATE_KEY，让 v-for 更新）、`arr[i] = x`、`arr.length = 0` 都会触发；
- 因此 `Vue.set` 已移除，直接赋值即可；唯一仍要注意的是 **reactive 对象整体替换引用**会断开响应（用 ref 或逐字段修改）。

---

## 附：高频考点速记清单

- `createApp` / `setup` / `<script setup>` 语法糖
- `ref` vs `reactive` vs `shallowRef` vs `toRefs` vs `readonly`
- `computed` vs `watch` vs `watchEffect`
- Proxy 响应式原理 + track/trigger + nextTick 批量更新
- 生命周期顺序及父子组件执行顺序（**父 beforeMount → 子 mounted → 父 mounted**）
- v-if/v-show、v-for + key、v-model 原理
- provide/inject、defineProps/defineEmits/defineExpose/defineModel
- Fragment / Teleport / Suspense / keep-alive / Transition
- 组合式函数（useXxx）与逻辑复用
- Pinia 状态管理
- 编译优化：静态提升、PatchFlag、缓存事件
- 组件级更新 + v-memo / markRaw 等性能手段
- Pinia：defineStore 两种风格、storeToRefs 解构、$patch 批量更新、$reset、persist 持久化
- Router：createRouter + createWebHistory/hash、守卫执行顺序（leave → beforeEach → update → beforeEnter → beforeRouteEnter → resolve → afterEach）
- 路由懒加载 = `() => import()` 动态导入 + 构建期代码分割；history 模式需服务端回退配置，hash 模式不用
- 编译流程 parse → transform → generate；三大优化：静态提升、PatchFlags + Block Tree、cacheHandlers
- createRenderer 自定义渲染器：核心运行时与平台 DOM 解耦（Canvas / 小程序 / 终端）
- TS：defineProps 泛型 + withDefaults、defineEmits 元组类型、PropType、ref 显式泛型
- SSR：hydration 水合、服务端只跑 setup、onServerPrefetch、window/document 仅客户端、每请求新实例
- 测试：Vitest + @vue/test-utils、mount vs shallowMount、trigger 后 await、emitted 断言事件
