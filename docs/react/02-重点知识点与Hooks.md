# React 学习 · 02 重点知识点与 Hooks

> 拆分自 [React基础语法与面试重点总结.md](../React基础语法与面试重点总结.md)（对应源文档「二、重点知识点」中 2.1~2.7、2.11~2.15），建议配合 [学习计划.md](./学习计划.md) 使用。

## 一、Hooks 详解

### 1. 常用 Hooks 一览

| Hook | 用途 |
|------|------|
| `useState` | 声明状态 |
| `useEffect` | 处理副作用（数据请求、订阅、定时器） |
| `useLayoutEffect` | DOM 更新后、浏览器绘制前同步执行（测量 DOM 防闪烁） |
| `useContext` | 消费 Context |
| `useReducer` | 复杂状态逻辑（action 驱动，类似 Redux） |
| `useRef` | 持久化引用 / 获取 DOM |
| `useMemo` | 缓存计算结果 |
| `useCallback` | 缓存函数引用 |
| `useImperativeHandle` | 自定义暴露给父组件的 ref 实例 |
| `useTransition` | 标记低优先级更新（React 18） |
| `useDeferredValue` | 延迟更新值（React 18） |
| `useId` | 生成 SSR 安全的唯一 id |
| `useSyncExternalStore` | 订阅外部 store（React 18） |

### 2. useEffect 深入（面试最高频）

```jsx
// 挂载 + 卸载
useEffect(() => {
  const timer = setInterval(tick, 1000);
  return () => clearInterval(timer);  // 清理函数
}, []);

// 依赖变化时执行
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);

// 每次渲染后都执行（慎用）
useEffect(() => {});
```

**关键理解：**
1. **执行时机**：`useEffect` 在 commit + 浏览器绘制之后异步执行；`useLayoutEffect` 在绘制前同步执行，会阻塞渲染。
2. **清理函数**：用于清除订阅、定时器、取消请求；下一次 effect 执行前和组件卸载时都会调用。
3. **依赖数组**：
   - 不传 → 每次渲染后执行
   - `[]` → 仅挂载后执行一次
   - `[a, b]` → a 或 b 变化时执行（浅比较，引用类型每次变化都触发）
4. **引用类型依赖陷阱**：对象/数组/函数每次渲染都是新引用，需配合 `useMemo` / `useCallback`。
5. **闭包陷阱**：effect 捕获的是当次渲染的 state；想要最新值可用 ref。
6. **严格模式**：开发环境下 React 18 StrictMode 会挂载→卸载→再挂载，effect 会执行两次（用于暴露副作用问题）。

### 3. useMemo vs useCallback（必考）

```jsx
const memoValue = useMemo(() => expensiveCalc(a, b), [a, b]);   // 缓存"值"
const memoFn = useCallback(() => handleClick(id), [id]);        // 缓存"函数"
// useCallback(fn, deps) 等价于 useMemo(() => fn, deps)
```

**使用场景：**
- `useMemo`：昂贵计算；缓存引用类型，避免子组件无意义重渲染。
- `useCallback`：把回调传给被 `memo` 包裹的子组件时。
- **不要滥用**：缓存本身有开销，简单计算/普通传参不需要。

### 4. useRef 的两个用途

```jsx
// 1. 获取 DOM 元素
const inputRef = useRef(null);
<input ref={inputRef} />

// 2. 存储不需要触发渲染的可变值（类似类组件的实例属性）
const timerRef = useRef(null);
timerRef.current = setInterval(...);
```

**要点：** `ref.current` 变化**不会**触发重渲染；渲染期间不要读写 ref。

### 5. useReducer

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    default: return state;
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
<button onClick={() => dispatch({ type: 'increment' })}>{state.count}</button>
```

**适用场景：** 多个状态关联、状态更新逻辑复杂、需要传递 dispatch 给深层组件（配合 Context 可实现迷你 Redux）。

### 6. 自定义 Hook

- 命名必须 `use` 开头（Lint 依赖此约定检查规则）。
- 本质是复用**状态逻辑**（不是复用 state 本身），每个调用处拥有独立的状态副本。
- 是替代 HOC（高阶组件）和 render props 的方案。

```jsx
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

// 使用
const keyword = useDebounce(inputValue, 500);
```

### 7. Hooks 使用规则（必须遵守）

1. **只在函数组件顶层调用**，不能在循环、条件、嵌套函数中调用。
2. **只在 React 函数组件或自定义 Hook 中调用**。

**为什么？（面试必背）** React 依靠**调用顺序**将 Hook 与 state 关联（内部用链表按顺序存储）。如果顺序变化，Hook 与状态的对应关系就会错乱。

---

## 二、Context

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext('light');

function App() {
  const [theme, setTheme] = useState('light');
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const { theme, setTheme } = useContext(ThemeContext);
  return <button onClick={() => setTheme('dark')}>当前主题：{theme}</button>;
}
```

**注意点：**
- Provider 的 `value` 变化会导致**所有消费该 Context 的组件重渲染**（即使被 `React.memo` 包裹），注意拆分 Context 或用 `memo` 包裹 children。
- 适合低频更新的全局数据，高频数据慎用。

---

## 三、路由（React Router v6+）

### 1. 基本用法

```jsx
import { createBrowserRouter, RouterProvider, Outlet, NavLink } from 'react-router-dom';

const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,                                  // 布局组件，内部用 <Outlet /> 渲染子路由
    children: [
      { index: true, element: <Home /> },                 // 默认子路由
      { path: 'user/:id', element: <User /> },            // 动态路由
      { path: 'about', lazy: () => import('./About') },   // 路由级代码分割
      { path: '*', element: <NotFound /> },               // 404 兜底
    ],
  },
]);

function Layout() {
  return (
    <>
      <nav>
        {/* NavLink 匹配当前路径时自动加 active 类名 */}
        <NavLink to="/">首页</NavLink>
        <NavLink to="/about">关于</NavLink>
      </nav>
      <Outlet />   {/* 子路由出口 */}
    </>
  );
}

<RouterProvider router={router} />
```

### 2. 常用 Hooks

| Hook | 用途 |
|------|------|
| `useParams` | 读取动态路由参数 `/user/:id` |
| `useNavigate` | 编程式跳转 `navigate('/login')`、`navigate(-1)` 后退 |
| `useSearchParams` | 读取/设置 query 参数（URLSearchParams） |
| `useLocation` | 当前 location 对象（pathname、search、state） |
| `useLoaderData` | 读取路由 `loader` 预取的数据 |
| `<Outlet />` | 嵌套路由的子路由渲染出口 |

### 3. 路由守卫（登录鉴权）

```jsx
function RequireAuth({ children }) {
  const token = useAuthStore(s => s.token);
  const location = useLocation();
  if (!token) return <Navigate to="/login" state={{ from: location }} replace />;
  return children;
}

// 使用：<Route path="/admin" element={<RequireAuth><Admin /></RequireAuth>} />
```

**面试点：** v5 → v6 的变化
- `Switch` → `Routes`；`component`/`render` 统一为 `element`（直接传 JSX）。
- `useHistory` → `useNavigate`。
- 嵌套路由 + `<Outlet />` 替代手写 `children` 与全路径拼接，支持相对路径。
- 匹配算法按"评分"选最优路由，不再按定义顺序；新增 `loader/action` 路由级数据预取与变更。

---

## 四、状态管理（Redux / Zustand）

### 1. 什么时候需要状态管理库？

- 跨组件树、频繁共享的全局状态（用户信息、购物车、权限）。
- Context 只适合**低频更新**的全局数据，高频更新会导致所有消费者重渲染。
- 需要中间件生态（日志、持久化、异步流）、DevTools 时间旅行时。

### 2. Redux 核心与单向数据流（必背）

```
View ──dispatch(action)──► Store ──(旧state + action)──► Reducer（纯函数，返回新 state）
  ▲                                                           │
  └────────────── useSelector 订阅更新 ◄───────────────────────┘
```

- **action**：描述"发生了什么"的对象 `{ type, payload }`。
- **reducer**：`(state, action) => newState` 的**纯函数**——不能改原 state、不能有副作用。
- **store**：唯一数据源，提供 `getState / dispatch / subscribe`。
- **中间件**：拦截 dispatch，处理异步与日志副作用（thunk 让 action 可以是函数；saga 用 generator 组织复杂异步）。

现代项目直接用 **Redux Toolkit（RTK）**：

```jsx
import { configureStore, createSlice } from '@reduxjs/toolkit';
import { Provider, useSelector, useDispatch } from 'react-redux';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1 },   // 看似直接改，RTK 内置 Immer 生成不可变更新
  },
});

const store = configureStore({ reducer: { counter: counterSlice.reducer } });

function Counter() {
  const value = useSelector(s => s.counter.value);   // 精确订阅，只重渲染用到的组件
  const dispatch = useDispatch();
  return <button onClick={() => dispatch(counterSlice.actions.increment())}>{value}</button>;
}
```

**面试点：**
- 为什么 reducer 必须是纯函数？——不可变更新支撑 DevTools 时间旅行、SSR 重放，且引用替换才能被检测到变化。
- 中间件原理：`dispatch` 被层层函数包装（`compose`），在到达 reducer 前拦截处理副作用。
- `useSelector` 默认浅比较，返回新对象需配合 `createSelector`（记忆化 selector）。
- RTK 的价值：内置 Immer 与 Thunk、slice 化组织代码，样板代码比原生 Redux 少很多。

### 3. Zustand（轻量首选）

```jsx
import { create } from 'zustand';

const useStore = create((set, get) => ({
  count: 0,
  inc: () => set(s => ({ count: s.count + 1 })),
  reset: () => set({ count: 0 }),
}));

function Counter() {
  const count = useStore(s => s.count);              // selector 订阅，精确更新
  return <button onClick={useStore.getState().inc}>{count}</button>;
}
```

**特点：** 无需 Provider 包裹、内部基于 `useSyncExternalStore`、体积小于 1KB、异步逻辑直接写在 action 里。

### 4. 选型速答

| 方案 | 适用场景 |
|------|----------|
| Context | 低频全局数据：主题、登录态、语言 |
| Zustand / Jotai | 中小型应用主状态，轻量、API 简单 |
| Redux Toolkit | 大型应用：复杂交互流、需要中间件生态与 DevTools |
| React Query / SWR | 服务端状态（请求缓存、重试、失效）——与客户端状态分离管理 |

---

## 五、组件设计模式与高阶用法

### 1. HOC（高阶组件）

接收组件、返回**新组件**的函数，用于横切逻辑复用（权限、埋点、loading）。

```jsx
function withLoading(WrappedComponent) {
  return function WithLoading({ isLoading, ...props }) {
    if (isLoading) return <Loading />;
    return <WrappedComponent {...props} />;
  };
}

const UserListWithLoading = withLoading(UserList);
```

**缺点（面试点）：**
- props 不透明（透传覆盖风险）、组件树嵌套地狱、ref 需要 forwardRef、HOC 之间易命名冲突。
- 现代方案：**优先自定义 Hook** 复用状态逻辑，HOC 只用于需要渲染劫持的场景。

### 2. Render Props

把"渲染什么"作为 prop 传入，复用行为逻辑。

```jsx
function MouseTracker({ render }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const move = e => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', move);
    return () => window.removeEventListener('mousemove', move);
  }, []);
  return render(pos);
}

<MouseTracker render={({ x, y }) => <Cat x={x} y={y} />} />
```

### 3. 三种复用方式对比（必考）

| 维度 | HOC | Render Props | 自定义 Hook |
|------|-----|--------------|-------------|
| 复用内容 | 逻辑 + 渲染劫持 | 逻辑 + 渲染控制 | **状态逻辑** |
| 层级 | 产生包装嵌套 | 产生回调嵌套 | **无嵌套，扁平** |
| 状态隔离 | 各实例独立 | 各实例独立 | 各调用处独立副本 |
| 推荐度 | 特殊场景 | 少用 | **首选** |

### 4. 组合（Composition）—— React 官方推荐

把组件作为 children/props 传入，避免 prop drilling：

```jsx
function Layout({ header, sidebar, children }) {
  return (
    <>
      {header}
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </>
  );
}

<Layout header={<TopBar />} sidebar={<SideNav />}>
  <Main />
</Layout>
```

### 5. Portal（传送门）

把子节点渲染到父组件 DOM 层级之外的指定节点（Modal、Tooltip、下拉菜单）。

```jsx
import { createPortal } from 'react-dom';

function Modal({ children }) {
  return createPortal(children, document.body);
}
```

**要点：** DOM 位置变了，但**事件冒泡仍沿 React 组件树**传播（不是真实 DOM 树），Context 也能正常穿透。典型场景：父容器有 `overflow: hidden` 或 `transform` 会裁剪/影响 fixed 定位的弹层。

### 6. useImperativeHandle：控制暴露给父组件的实例

```jsx
function FancyInput({ ref }) {          // React 19 起 ref 直接作为 prop
  const inputRef = useRef(null);
  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => (inputRef.current.value = ''),
  }), []);
  return <input ref={inputRef} />;
}

// 父组件：<FancyInput ref={ref} />，可调用 ref.current.focus()
```

好处：不把整个 DOM 暴露给父组件，接口可控、内部实现可自由重构。

### 7. Suspense 与错误边界组合（标准骨架）

```jsx
<ErrorBoundary fallback={<ErrorPage />}>
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</ErrorBoundary>
```

---

## 六、SSR、Next.js 与渲染模式

### 1. 四种渲染模式对比

| 模式 | HTML 生成时机 | 首屏 | SEO | 适用 |
|------|--------------|------|-----|------|
| CSR（客户端渲染） | 浏览器执行 JS 后 | 慢（白屏） | 差 | 后台管理系统 |
| SSR（服务端渲染） | 每次请求时服务端生成 | 快 | 好 | 内容动态页 |
| SSG（静态生成） | 构建时生成 | 最快 | 好 | 博客、文档 |
| ISR（增量静态再生） | 构建时 + 后台按间隔再生成 | 快 | 好 | 电商列表等"准静态"页 |

### 2. Hydration（水合）是什么？（必考）

- SSR 输出的是**静态 HTML**，用户能立刻看到内容，但没有任何交互能力。
- 浏览器加载 JS bundle 后，React 对现有 HTML 做"水合"：**重建组件树、绑定事件、恢复状态**，页面变为可交互。
- 水合失败的常见原因：服务端与客户端渲染结果不一致（时间、随机数、`typeof window` 分支）。
- React 18 起支持**选择性水合**：优先水合用户正在交互的部分，配合流式 SSR（`renderToPipeableStream`）。

### 3. RSC（Server Components）与 SSR 的区别（高频）

| 维度 | SSR | RSC |
|------|-----|-----|
| 解决什么 | 首屏速度、SEO | **减少客户端 JS bundle**、直接访问后端资源 |
| JS 传输 | 全部组件 JS 仍要下发并水合 | Server Component **不进客户端 bundle** |
| 能力限制 | 与 CSR 相同（完整交互） | 不能用 state/事件/浏览器 API；交互部分标 `'use client'` |
| 执行方式 | 每次请求渲染成 HTML 字符串 | 服务端运行组件，输出序列化的 UI 结构 |

一句话：**SSR 是"渲染 HTML 的技术"，RSC 是"组件在服务端运行的架构"**，两者可以叠加（Next.js App Router 中同时存在）。

### 4. Next.js App Router 速览

```jsx
// app/page.js —— 默认是 Server Component
async function Page() {
  const data = await db.getPosts();        // 直接访问后端，无需 API 层
  return <PostList posts={data} />;
}

// app/like-button.js —— 需要交互，声明为客户端组件
'use client';
import { useState } from 'react';
export default function LikeButton() {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>👍</button>;
}
```

**面试点：** `'use client'` 不是"这个文件只在客户端运行"，而是"从这里开始进入客户端边界"——其引入的子组件默认都是客户端组件。

### 5. useSyncExternalStore（对接外部 store 的官方方案）

```jsx
const snapshot = useSyncExternalStore(
  subscribe,                 // 订阅函数，返回取消订阅
  () => store.getState(),    // 客户端快照
  () => serverState          // 服务端快照（SSR 用）
);
```

- Zustand 等库内部就是用它实现的。
- 存在意义：保证**并发渲染**下外部 store 的读取是一致的快照，避免撕裂（tearing：同一帧内不同组件读到不同状态）。
- 注意：`getSnapshot` 必须返回缓存值（引用稳定），否则会无限重渲染。

---

## 延伸阅读

- 性能优化、React 18/19 新特性与实现原理见 [03-性能优化与新特性.md](./03-性能优化与新特性.md)。
- 对应面试问答：Q23（Router v6）、Q24/Q25（Redux）、Q26（复用方式）、Q27（Portal）、Q28（CSR/SSR/SSG）、Q29（RSC vs SSR）、Q31（useSyncExternalStore）、Q34（状态管理选型）见 [04-面试重点问答.md](./04-面试重点问答.md)。
