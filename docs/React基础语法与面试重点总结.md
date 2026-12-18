# React 基础语法、重点知识点与面试重点总结

> 适用对象：React 初学者 / 求职面试准备
> 基于版本：React 18 / 19（含并发特性与 React 19 新内容）

---

## 目录

1. [一、基础语法](#一基础语法)
2. [二、重点知识点](#二重点知识点)
3. [三、实现原理或解析](#三实现原理或解析)
4. [四、面试重点](#四面试重点)
5. [五、附](#五附)：面试高频题速记清单、学习路线建议

---

## 一、基础语法

### 1.1 JSX 语法

JSX 是 JavaScript 的语法扩展，本质是 `React.createElement(component, props, ...children)` 的语法糖。

```jsx
const element = <h1 className="title">Hello, React!</h1>;
// 等价于
const element = React.createElement('h1', { className: 'title' }, 'Hello, React!');
```

**核心规则：**

| 规则 | 说明 |
|------|------|
| 顶层只能有一个根元素 | 通常用 `<>...</>`（Fragment 简写）包裹 |
| 使用 `className` / `htmlFor` | 替代 HTML 的 `class` / `for`（避免与 JS 关键字冲突） |
| 花括号 `{}` 内嵌表达式 | 可放变量、函数调用、三元表达式，**不能放 if/for 语句** |
| 注释写法 | `{/* 这是 JSX 注释 */}` |
| JSX 可防止 XSS 注入 | 所有内容渲染前默认会被转义 |
| 标签必须闭合 | `<img />`、`<br />` 单标签也要自闭合 |
| 小写标签视为 HTML 原生元素，大写开头视为组件 | `<div>` 是 DOM，`<MyComp />` 是组件 |

**面试点：** JSX 不是必须的，React 的本质是 `createElement` + `render`；JSX 编译由 Babel（`@babel/preset-react`）完成。

---

### 1.2 组件

#### 函数组件（推荐）

```jsx
function Welcome({ name, age = 18 }) {
  return <h1>Hello, {name}，{age}岁</h1>;
}

// 箭头函数写法
const Welcome = ({ name }) => <h1>Hello, {name}</h1>;
```

#### 类组件（需了解，面试常考生命周期）

```jsx
import React, { Component } from 'react';

class Welcome extends Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  handleClick = () => {
    // setState 是异步批处理更新
    this.setState({ count: this.state.count + 1 });
  };

  render() {
    return (
      <div>
        <p>{this.state.count}</p>
        <button onClick={this.handleClick}>+1</button>
      </div>
    );
  }
}
```

**面试点：** 函数组件与类组件的区别
- 函数组件是纯函数，没有 `this`、没有生命周期、没有状态（Hooks 出现前）；类组件继承 `React.Component`，有实例和生命周期。
- React 团队明确表示：函数组件 + Hooks 是未来方向。
- 本质区别（深层）：**函数组件捕获的是渲染时的 props/state（闭包快照），类组件的 `this.props` 始终指向最新值**。

---

### 1.3 Props（属性）

- 只读，**单向数据流**：父 → 子。
- 不能在子组件中直接修改 props。
- 常用操作：默认值、children、透传（`...rest`）。

```jsx
function Card({ title, children, ...rest }) {
  return (
    <div className="card" {...rest}>
      <h2>{title}</h2>
      {children}
    </div>
  );
}

<Card title="标题" data-id="1">内容</Card>
```

**跨层级传递数据的方式：**
1. props 层层传递（prop drilling）
2. Context（`createContext` + `useContext`）
3. 状态管理库（Redux / Zustand / Recoil）

---

### 1.4 State 与事件处理

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    // ❌ 直接修改不会触发更新：count++ 
    // ✅ 传入新值
    setCount(count + 1);
    // ✅ 基于上一次状态更新（连续多次调用时必须用函数式写法）
    setCount(c => c + 1);
  };

  return <button onClick={handleClick}>{count}</button>;
}
```

**setState 关键知识点（高频面试）：**
1. **异步批处理**：React 18 中所有场景（包括 setTimeout、原生事件）都自动批处理（`automatic batching`）。
2. **基于上次状态更新用函数式写法** `setCount(c => c + 1)`。
3. **state 更新是不可变的**：数组用 `[...arr, item]` / `arr.filter(...)`，对象用 `{...obj, key: val}`。
4. `setState` 后立即读取 state 仍是旧值（闭包问题）。
5. 需要在更新后拿到最新 DOM / 执行逻辑 → 用 `useEffect` 或 `flushSync`。

**事件处理要点：**
- React 事件是**合成事件**（SyntheticEvent），绑定在根容器上（事件委托）。
- 命名采用驼峰：`onClick`、`onChange`。
- 传参：`onClick={() => handleClick(id)}`。
- React 17+ 事件委托改绑到 root 容器（不再是 document），`e.stopPropagation` 更符合预期。

---

### 1.5 条件渲染与列表渲染

```jsx
// 条件渲染：三元 / && / 提前 return
{isLoggedIn ? <UserPanel /> : <GuestPanel />}
{hasError && <ErrorMsg />}          // 注意：0 和 '' 会被渲染，需要用 !!hasError
{count > 0 && <Badge count={count} />}

// 列表渲染：必须有稳定的 key
{users.map(user => (
  <li key={user.id}>{user.name}</li>
))}
```

**key 面试重点：**
- key 是给 React Diff 算法用的唯一标识，帮助识别哪些元素变化/移动/删除。
- **不要用数组下标 index 作为 key**（列表有插入/删除/排序时会导致状态错乱和性能问题）。
- key 只需在**兄弟元素之间**唯一，不必全局唯一。

---

### 1.6 受控组件与非受控组件

```jsx
// 受控组件：表单值由 React state 驱动（推荐）
function Form() {
  const [name, setName] = useState('');
  return <input value={name} onChange={e => setName(e.target.value)} />;
}

// 非受控组件：用 ref 直接操作 DOM
import { useRef } from 'react';
function Form() {
  const inputRef = useRef(null);
  const submit = () => console.log(inputRef.current.value);
  return <><input ref={inputRef} /><button onClick={submit}>提交</button></>;
}
```

| | 受控组件 | 非受控组件 |
|---|---|---|
| 数据来源 | state | DOM 本身 |
| 即时校验/格式化 | ✅ 方便 | ❌ 困难 |
| 文件上传 `<input type="file">` | ❌ | ✅ 只能非受控 |
| 性能 | 每次输入触发重渲染 | 更好 |

---

### 1.7 组件通信方式汇总

| 方式 | 场景 |
|------|------|
| props | 父 → 子 |
| 回调函数 | 子 → 父（父传函数，子调用） |
| 状态提升 | 兄弟组件共享状态，放到共同父组件 |
| Context | 跨层级、全局数据（主题、用户信息、语言） |
| ref + useImperativeHandle | 父直接调用子组件方法 |
| 状态管理库 | Redux / Zustand / Jotai / Recoil |
| 事件总线 / 发布订阅 | 不推荐在 React 中滥用 |

**子 → 父典型写法：**

```jsx
function Parent() {
  const [msg, setMsg] = useState('');
  return <Child onSend={setMsg} />;
}

function Child({ onSend }) {
  return <button onClick={() => onSend('hello')}>发送</button>;
}
```

---

## 二、重点知识点

### 2.1 常用 Hooks 一览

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

### 2.2 useEffect 深入（面试最高频）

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

### 2.3 useMemo vs useCallback（必考）

```jsx
const memoValue = useMemo(() => expensiveCalc(a, b), [a, b]);   // 缓存"值"
const memoFn = useCallback(() => handleClick(id), [id]);        // 缓存"函数"
// useCallback(fn, deps) 等价于 useMemo(() => fn, deps)
```

**使用场景：**
- `useMemo`：昂贵计算；缓存引用类型，避免子组件无意义重渲染。
- `useCallback`：把回调传给被 `memo` 包裹的子组件时。
- **不要滥用**：缓存本身有开销，简单计算/普通传参不需要。

### 2.4 useRef 的两个用途

```jsx
// 1. 获取 DOM 元素
const inputRef = useRef(null);
<input ref={inputRef} />

// 2. 存储不需要触发渲染的可变值（类似类组件的实例属性）
const timerRef = useRef(null);
timerRef.current = setInterval(...);
```

**要点：** `ref.current` 变化**不会**触发重渲染；渲染期间不要读写 ref。

### 2.5 useReducer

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

### 2.6 自定义 Hook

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

### 2.7 Hooks 使用规则（必须遵守）

1. **只在函数组件顶层调用**，不能在循环、条件、嵌套函数中调用。
2. **只在 React 函数组件或自定义 Hook 中调用**。

**为什么？（面试必背）** React 依靠**调用顺序**将 Hook 与 state 关联（内部用链表按顺序存储）。如果顺序变化，Hook 与状态的对应关系就会错乱。

---

### 2.8 性能优化

#### 2.8.1 减少重渲染

```jsx
// React.memo：props 浅比较相同则跳过重渲染
const MemoChild = React.memo(Child);

// memo 第二个参数可自定义比较函数
const MemoChild = React.memo(Child, (prev, next) => prev.id === next.id);
```

配合 `useCallback`（稳定函数引用）和 `useMemo`（稳定对象/数组引用）使用。

#### 2.8.2 其他优化手段

| 手段 | 说明 |
|------|------|
| 列表 key 正确设置 | 避免不必要的重建 |
| 状态下放 / 状态提升 | 缩小状态影响范围 |
| 拆分 Context | 避免 value 变化导致大面积消费组件重渲染 |
| 组件懒加载 | `React.lazy` + `Suspense` 代码分割 |
| 虚拟列表 | 长列表只渲染可视区（react-window / react-virtualized） |
| 防抖节流 | 搜索输入、resize、scroll |
| 生产环境构建 | 去掉开发警告、tree-shaking |
| React DevTools Profiler | 定位渲染瓶颈 |

#### 2.8.3 懒加载示例

```jsx
import { lazy, Suspense } from 'react';
const HeavyChart = lazy(() => import('./HeavyChart'));

<Suspense fallback={<Loading />}>
  <HeavyChart />
</Suspense>
```

### 2.9 React 18 新特性

| 特性 | 说明 |
|------|------|
| **并发渲染（Concurrent Rendering）** | 渲染可中断、可恢复，优先级调度 |
| **Automatic Batching** | 所有更新自动批处理（含 promise、setTimeout、原生事件） |
| **Transitions** | `useTransition` / `startTransition`，把更新标记为"可中断的低优先级" |
| **Suspense 增强** | 服务端流式渲染（SSR Streaming）+ 选择性注水 |
| **新 Hooks** | `useId`、`useTransition`、`useDeferredValue`、`useSyncExternalStore` |
| **新 API** | `createRoot`（替代 `ReactDOM.render`）、`hydrateRoot` |

```jsx
// 入口写法（React 18）
import { createRoot } from 'react-dom/client';
const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

```jsx
// useTransition：输入框即时响应 + 列表延迟渲染
const [isPending, startTransition] = useTransition();

onChange={(e) => {
  setInputValue(e.target.value);          // 高优先级：立即更新输入框
  startTransition(() => {
    setSearchQuery(e.target.value);       // 低优先级：可中断
  });
}}
```

---

### 2.10 React 19 新特性

> React 19 于 2024 年 12 月正式发布，核心关键词：**Actions（表单异步操作）、Server Components、ref 简化、文档元数据**。

#### 2.10.1 特性总览

| 特性 | 说明 |
|------|------|
| **Actions（表单异步操作）** | 支持 `<form action={fn}>` 直接传异步函数，自动处理 pending、错误、乐观更新 |
| **`useActionState`** | 管理表单 Action 的状态（返回值 + pending 标记），替代 React 18 的 `useFormState` |
| **`useFormStatus`** | 从 `react-dom` 导入，子组件读取父级 `<form>` 的提交状态（pending / data） |
| **`useOptimistic`** | 乐观更新：请求完成前先展示预期结果，失败自动回滚 |
| **`use()`** | 新 Hook，可在渲染中读取 Promise 或 Context，**允许在条件语句/循环中调用** |
| **ref 作为普通 prop** | 函数组件可直接接收 `ref`，**不再需要 `forwardRef`** |
| **ref 清理函数** | ref 回调可返回清理函数（卸载/变更时自动调用） |
| **`<Context>` 简写** | `<ThemeContext value={...}>` 替代 `<ThemeContext.Provider value={...}>` |
| **文档元数据** | 组件中直接写 `<title>`、`<meta>`、`<link>`，自动提升到 `<head>` |
| **资源加载 API** | `preload`、`preinit`、`preconnect`、`prefetchDNS` 优化资源加载 |
| **Server Components / Actions** | RSC 与 Server Actions（`'use server'`）正式支持，逻辑可在服务端执行 |
| **useDeferredValue 增强** | 支持 `initialValue` 参数，首次渲染可指定初始值 |

#### 2.10.2 Actions 与表单处理（最核心）

React 19 把"提交表单 → pending 状态 → 成功/失败 → 乐观更新"抽象为 **Actions**：

```jsx
import { useActionState } from 'react';

function SignupForm() {
  const [error, submitAction, isPending] = useActionState(
    async (prevState, formData) => {
      const result = await signup(formData);          // 服务端/异步请求
      return result.error ?? null;                    // 返回值成为新 state
    },
    null                                              // 初始 state
  );

  return (
    <form action={submitAction}>
      <input name="email" type="email" required />
      <button disabled={isPending}>
        {isPending ? '提交中...' : '注册'}
      </button>
      {error && <p style={{ color: 'red' }}>{error}</p>}
    </form>
  );
}
```

**`useFormStatus`**（子组件读取父表单状态，避免层层传 props）：

```jsx
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus();   // 必须放在 <form> 内部
  return <button disabled={pending}>{pending ? '提交中...' : '提交'}</button>;
}
```

**`useOptimistic`（乐观更新）**：

```jsx
function LikeButton({ likes, onLike }) {
  const [optimisticLikes, addOptimistic] = useOptimistic(
    likes,
    (current, delta) => current + delta
  );

  return (
    <button onClick={() => {
      addOptimistic(1);                 // 立即 +1（乐观展示）
      onLike();                         // 真实请求，失败自动回滚为 likes
    }}>
      👍 {optimisticLikes}
    </button>
  );
}
```

#### 2.10.3 `use()` —— 全新的资源读取 Hook

```jsx
import { use, Suspense } from 'react';

function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);   // 读取 Promise，挂起时由 Suspense 处理
  return comments.map(c => <p key={c.id}>{c.text}</p>);
}

function App() {
  const commentsPromise = fetchComments(); // 在组件外创建也可
  return (
    <Suspense fallback={<Loading />}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}
```

**关键区别（面试点）：**
- `use()` 可以读取 Promise（配合 Suspense）或 Context。
- **可以放在条件语句和循环中**——打破了其他 Hooks 不能条件调用的规则（因为它不是按顺序注册状态）。
- `use(Context)` 可以替代 `useContext`。

#### 2.10.4 ref 简化与清理函数

```jsx
// React 18：必须用 forwardRef 包一层
const Input = forwardRef((props, ref) => <input ref={ref} {...props} />);

// React 19：ref 就是普通 prop，直接传
function Input({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}
```

```jsx
// ref 回调支持清理函数
<input
  ref={(node) => {
    // 挂载/变更时执行
    node.focus();
    return () => { /* 清理逻辑，卸载/变更时执行 */ };
  }}
/>
```

**注意：** 类组件仍需 `forwardRef` 场景的替代——类组件不受此特性影响，ref 直传只对函数组件生效。

#### 2.10.5 Context 简写与文档元数据

```jsx
// React 19：<Context> 直接当 Provider 用
<ThemeContext value="dark">
  <Page />
</ThemeContext>

// 文档元数据：直接在组件里写，React 自动提升到 <head>
function Page() {
  return (
    <article>
      <title>React 19 新特性</title>
      <meta name="description" content="React 19 总结" />
      <link rel="canonical" href="https://example.com/react-19" />
      <p>正文内容...</p>
    </article>
  );
}
```

这对 SEO 和多页应用非常友好，不再需要 react-helmet 之类的库。

#### 2.10.6 破坏性变更与升级指南

**（1）移除的 API（必须迁移）**

**① 入口 API：`ReactDOM.render` / `ReactDOM.hydrate` / `unmountComponentAtNode` 被移除**

```jsx
// ❌ React 17 写法（React 19 中已彻底移除，直接报错）
import ReactDOM from 'react-dom';
ReactDOM.render(<App />, document.getElementById('root'));
ReactDOM.hydrate(<App />, container);
ReactDOM.unmountComponentAtNode(container);

// ✅ React 19 写法
import { createRoot, hydrateRoot } from 'react-dom/client';
const root = createRoot(document.getElementById('root'));
root.render(<App />);
root.unmount();                        // 替代 unmountComponentAtNode
hydrateRoot(container, <App />);       // SSR 水合
```

**② `ReactDOM.findDOMNode` 被移除**

老代码用它获取类组件对应的 DOM 节点，改用 `ref` 直传（React 19 中 ref 已是普通 prop）。

**③ string refs（字符串 ref）被移除**

```jsx
// ❌ 字符串 ref
<input ref="myInput" />
this.refs.myInput.focus();

// ✅ 改用 useRef / createRef
const inputRef = useRef(null);
<input ref={inputRef} />
```

**④ Legacy Context（`contextTypes` / `getChildContext`）被移除**

旧版 Context API 只存在于老的类组件代码中，必须迁移到现代 `createContext` + `useContext`。

**⑤ 函数组件的 `defaultProps` 被移除**

```jsx
// ❌ 函数组件 defaultProps（React 19 移除）
function Btn({ label }) { return <button>{label}</button>; }
Btn.defaultProps = { label: '确认' };

// ✅ 改用 ES6 默认参数（类组件的 defaultProps 仍然可用）
function Btn({ label = '确认' }) { return <button>{label}</button>; }
```

**⑥ `propTypes` 与 `React.PropTypes` 被移除**

运行时类型检查整体移除，改用 TypeScript（或开发期引入 prop-types 包，但已与 React 解耦）。

**（2）API 更名与弃用**

| 变更 | 迁移方式 |
|------|----------|
| `useFormState` → **`useActionState`** | 更名（React 18 Canary 时期 API），导入自 `react` |
| `react-test-renderer` 弃用 | 改用 `@testing-library/react`（RTL）+ `vitest` / `jest` |
| `act` 从 `react-dom/test-utils` 移除 | 改从 `react` 导入：`import { act } from 'react'` |
| `ReactDOMTestUtils.Simulate` 弃用 | 改用 RTL 的 `fireEvent` / `userEvent` |
| `element.ref` 直接访问弃用 | 改从 `element.props.ref` 读取 |
| `react-dom/server` 的老渲染 API | `renderToPipeableStream`（Node）/ `renderToReadableStream`（Web Streams），`renderToString` 保留但流式方案优先 |

**（3）行为变更（不改代码，但需知晓）**

| 变更 | 影响 |
|------|------|
| **ref 清理函数** | ref 回调若返回了函数，React 会将其作为清理逻辑；以前"返回值被忽略"的回调写法（意外返回了函数）会产生行为差异 |
| **水合错误提示优化** | 一次输出完整 diff（预期 vs 实际），不再逐个警告；报错位置更精准 |
| **自定义元素（Web Components）** | 完整支持：属性设置规则、事件监听、自定义元素生命周期内 React 值传递更符合预期 |
| **错误处理变化** | `onRecoverableError` 可自定义可恢复错误（如水合失败重试）的上报；`useDeferredValue` 支持 `initialValue` |
| **文档元数据提升** | `<title>`/`<meta>`/`<link>` 自动移入 `<head>`，与 react-helmet 等库共存时注意重复 |
| **StrictMode 更严格** | 开发环境仍 double-invoke，配合 RSC 检查更严格 |

**（4）TypeScript 类型变更（升级时最常见的编译报错）**

```ts
// ❌ React 18 中 useRef 不传参数也能编译
const timer = useRef<number>();

// ✅ React 19 类型定义要求必须传入初始值
const timer = useRef<number>(undefined);

// use() 读取 Promise/Context；forwardRef 类型迁移
// React 19 中函数组件 ref 直接作为 prop，类型写法：
type Props = { ref?: React.Ref<HTMLInputElement> };
function Input({ ref, ...props }: Props) { return <input ref={ref} {...props} />; }
```

**（5）升级步骤清单**

1. **依赖前置**：先升到 React 18.3（提供弃用警告），解决所有 warning 再升 19。
2. **运行 codemod 自动迁移**：

```bash
npx codemod@latest react/19/replace-use-form-state   # useFormState → useActionState
npx codemod@latest react/19/convert-props-to-props   # element.ref → element.props.ref
```

3. **TypeScript 项目**：升级 `@types/react` / `@types/react-dom`，修复 useRef 必传参数等类型报错。
4. **排查第三方库**：依赖 `forwardRef` 的库仍可工作，但注意与"ref 直传"并存；确认表单库（如 react-hook-form）、UI 库、react-helmet 类库的 19 兼容版本。
5. **测试调整**：`react-test-renderer` 迁移到 RTL；`act` 导入源改为 `react`。
6. **全量回归**：重点验证 SSR 水合、表单提交、ref/DOM 操作、错误边界。
7. **按需采用新特性**：createRoot 迁移完成后，可渐进采用 Actions、`use()`、文档元数据等，无需一次性重写。

> 面试加分点：能说出"先升 18.3 清理弃用警告 → codemod → 修 TS 类型 → 回归 SSR/表单"这套完整升级路径，比只背"移除了 ReactDOM.render"更能体现工程经验。

#### 2.10.7 React 18 vs 19 速览对比

| 维度 | React 18 | React 19 |
|------|----------|----------|
| 表单异步提交 | 手动管理 loading/error state | Actions + useActionState 原生支持 |
| ref 传递 | forwardRef 包裹 | 直接作为 prop |
| Provider 写法 | `<Ctx.Provider value>` | `<Ctx value>` |
| head 元数据 | 依赖第三方库（react-helmet） | 原生 `<title>`/`<meta>` 提升 |
| 条件调用 Hook | 不允许 | `use()` 例外，允许 |
| 服务端组件 | 实验性 | 正式支持 RSC + Server Actions |

---

### 2.11 路由（React Router v6+）

#### 2.11.1 基本用法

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

#### 2.11.2 常用 Hooks

| Hook | 用途 |
|------|------|
| `useParams` | 读取动态路由参数 `/user/:id` |
| `useNavigate` | 编程式跳转 `navigate('/login')`、`navigate(-1)` 后退 |
| `useSearchParams` | 读取/设置 query 参数（URLSearchParams） |
| `useLocation` | 当前 location 对象（pathname、search、state） |
| `useLoaderData` | 读取路由 `loader` 预取的数据 |
| `<Outlet />` | 嵌套路由的子路由渲染出口 |

#### 2.11.3 路由守卫（登录鉴权）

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

### 2.12 状态管理（Redux / Zustand）

#### 2.12.1 什么时候需要状态管理库？

- 跨组件树、频繁共享的全局状态（用户信息、购物车、权限）。
- Context 只适合**低频更新**的全局数据，高频更新会导致所有消费者重渲染。
- 需要中间件生态（日志、持久化、异步流）、DevTools 时间旅行时。

#### 2.12.2 Redux 核心与单向数据流（必背）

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

#### 2.12.3 Zustand（轻量首选）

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

#### 2.12.4 选型速答

| 方案 | 适用场景 |
|------|----------|
| Context | 低频全局数据：主题、登录态、语言 |
| Zustand / Jotai | 中小型应用主状态，轻量、API 简单 |
| Redux Toolkit | 大型应用：复杂交互流、需要中间件生态与 DevTools |
| React Query / SWR | 服务端状态（请求缓存、重试、失效）——与客户端状态分离管理 |

---

### 2.13 组件设计模式与高阶用法

#### 2.13.1 HOC（高阶组件）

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

#### 2.13.2 Render Props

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

#### 2.13.3 三种复用方式对比（必考）

| 维度 | HOC | Render Props | 自定义 Hook |
|------|-----|--------------|-------------|
| 复用内容 | 逻辑 + 渲染劫持 | 逻辑 + 渲染控制 | **状态逻辑** |
| 层级 | 产生包装嵌套 | 产生回调嵌套 | **无嵌套，扁平** |
| 状态隔离 | 各实例独立 | 各实例独立 | 各调用处独立副本 |
| 推荐度 | 特殊场景 | 少用 | **首选** |

#### 2.13.4 组合（Composition）—— React 官方推荐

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

#### 2.13.5 Portal（传送门）

把子节点渲染到父组件 DOM 层级之外的指定节点（Modal、Tooltip、下拉菜单）。

```jsx
import { createPortal } from 'react-dom';

function Modal({ children }) {
  return createPortal(children, document.body);
}
```

**要点：** DOM 位置变了，但**事件冒泡仍沿 React 组件树**传播（不是真实 DOM 树），Context 也能正常穿透。典型场景：父容器有 `overflow: hidden` 或 `transform` 会裁剪/影响 fixed 定位的弹层。

#### 2.13.6 useImperativeHandle：控制暴露给父组件的实例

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

#### 2.13.7 Suspense 与错误边界组合（标准骨架）

```jsx
<ErrorBoundary fallback={<ErrorPage />}>
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</ErrorBoundary>
```

---

### 2.14 SSR、Next.js 与渲染模式

#### 2.14.1 四种渲染模式对比

| 模式 | HTML 生成时机 | 首屏 | SEO | 适用 |
|------|--------------|------|-----|------|
| CSR（客户端渲染） | 浏览器执行 JS 后 | 慢（白屏） | 差 | 后台管理系统 |
| SSR（服务端渲染） | 每次请求时服务端生成 | 快 | 好 | 内容动态页 |
| SSG（静态生成） | 构建时生成 | 最快 | 好 | 博客、文档 |
| ISR（增量静态再生） | 构建时 + 后台按间隔再生成 | 快 | 好 | 电商列表等"准静态"页 |

#### 2.14.2 Hydration（水合）是什么？（必考）

- SSR 输出的是**静态 HTML**，用户能立刻看到内容，但没有任何交互能力。
- 浏览器加载 JS bundle 后，React 对现有 HTML 做"水合"：**重建组件树、绑定事件、恢复状态**，页面变为可交互。
- 水合失败的常见原因：服务端与客户端渲染结果不一致（时间、随机数、`typeof window` 分支）。
- React 18 起支持**选择性水合**：优先水合用户正在交互的部分，配合流式 SSR（`renderToPipeableStream`）。

#### 2.14.3 RSC（Server Components）与 SSR 的区别（高频）

| 维度 | SSR | RSC |
|------|-----|-----|
| 解决什么 | 首屏速度、SEO | **减少客户端 JS bundle**、直接访问后端资源 |
| JS 传输 | 全部组件 JS 仍要下发并水合 | Server Component **不进客户端 bundle** |
| 能力限制 | 与 CSR 相同（完整交互） | 不能用 state/事件/浏览器 API；交互部分标 `'use client'` |
| 执行方式 | 每次请求渲染成 HTML 字符串 | 服务端运行组件，输出序列化的 UI 结构 |

一句话：**SSR 是"渲染 HTML 的技术"，RSC 是"组件在服务端运行的架构"**，两者可以叠加（Next.js App Router 中同时存在）。

#### 2.14.4 Next.js App Router 速览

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

#### 2.14.5 useSyncExternalStore（对接外部 store 的官方方案）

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

### 2.15 Context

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

## 三、实现原理或解析

### 3.1 虚拟 DOM 与 Diff 算法

**虚拟 DOM**：用 JS 对象描述真实 DOM 树的轻量副本。

```js
// <div className="box">hello</div> 对应的 vdom 大致为：
{
  type: 'div',
  props: { className: 'box' },
  children: ['hello']
}
```

**Diff 策略（三大假设，O(n) 复杂度）：**
1. **同层比较**：只比较同一层级的节点，不跨层比较（跨层移动会整棵重建）。
2. **type 不同直接重建**：元素类型不同，销毁子树重建（如 `<div>` 换成 `<span>`）。
3. **key 标识列表项**：同层级同类型的多个子元素通过 key 判断是否复用。

**虚拟 DOM 的价值：**
- ✅ 减少直接操作 DOM 的次数，批量、精准更新（性能优化）
- ✅ 跨平台能力（React Native 通过 vdom 渲染到原生组件）
- ✅ 声明式编程模型的基础
- ❌ 并非所有场景都比直接操作 DOM 快（极端高频更新手写 DOM 可能更快）

### 3.2 Fiber 架构（React 16+）

**背景：** 旧架构递归更新不可中断，大组件树更新会阻塞主线程导致掉帧。

**核心思想：** 把渲染工作拆成一个个小单元（Fiber 节点），可以**暂停、中断、恢复**，调度优先级更高的任务（如用户输入）。

**Fiber 工作流程（两阶段）：**

| 阶段 | 名称 | 特点 |
|------|------|------|
| 第一阶段 | Render / Reconciliation（协调） | 构建工作单元、Diff 计算，**可中断** |
| 第二阶段 | Commit（提交） | 同步执行，操作真实 DOM，**不可中断** |

- Fiber 节点是链表结构：`child`、`sibling`、`return` 三个指针实现深度优先遍历与中断恢复。
- 双缓冲（double buffering）：`current` 树（当前显示）与 `workInProgress` 树（正在构建），完成后交换。
- `requestIdleCallback` 思想 + 自研调度器（`scheduler` 包）实现时间切片（Time Slicing）。

### 3.3 渲染流程总结（面试必背）

```
setState / useState 触发
   ↓
调度（Scheduler，按优先级入队）
   ↓
Render 阶段：从 root 开始遍历 Fiber 树，执行函数组件/类组件得到新的 vdom，Diff 生成 effectList（可中断）
   ↓
Commit 阶段：同步执行 effectList
   ├─ beforeMutation（DOM 操作前）
   ├─ mutation（操作真实 DOM）
   └─ layout（触发 useLayoutEffect / componentDidMount 等）
   ↓
浏览器渲染（layout/paint）
   ↓
异步执行 useEffect / componentDidUpdate 后续
```

---

### 3.4 手写核心实现（高频现场题）

> 目标不是复刻源码，而是能现场写出**最小可用模型**并讲清原理。

#### 3.4.1 手写简化版 useState（闭包 + 批处理调度）

```jsx
let state;                    // 真实 React 用链表按调用顺序存储每个 Hook
let isScheduled = false;

function useState(initialValue) {
  state = state === undefined ? initialValue : state;

  function setState(newValue) {
    state = typeof newValue === 'function' ? newValue(state) : newValue;  // 函数式更新
    if (!isScheduled) {       // 模拟批处理：同一轮多次 setState 只触发一次渲染
      isScheduled = true;
      queueMicrotask(() => { isScheduled = false; render(); });
    }
  }
  return [state, setState];
}
```

**讲解要点：** 真实实现按**调用顺序**把 Hook 存进链表，顺序错乱会取错 state——这就是 Hooks 不能放在条件语句里的原因。

#### 3.4.2 手写简化版 useEffect（依赖比较 + 清理）

```jsx
let cleanupFn;
let lastDeps;

function useEffect(callback, deps) {
  const currentDeps = deps;    // undefined 表示每次渲染后都执行
  const hasChanged = !lastDeps || !currentDeps ||
    currentDeps.some((d, i) => !Object.is(d, lastDeps[i]));
  if (hasChanged) {
    cleanupFn?.();                       // 下一次执行前先清理上一次的副作用
    lastDeps = currentDeps;
    setTimeout(() => { cleanupFn = callback() || null; }, 0);  // 模拟"绘制后异步执行"
  }
}
```

**讲解要点：** 依赖浅比较用 `Object.is`；不传 deps 时每次都执行；清理函数在下一次 effect 前与组件卸载时调用。

#### 3.4.3 usePrevious（经典面试题）

```jsx
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => { ref.current = value; }, [value]);
  return ref.current;   // 返回上一次渲染的值
}
```

#### 3.4.4 useForceUpdate

```jsx
function useForceUpdate() {
  const [, setTick] = useState(0);
  return useCallback(() => setTick(t => t + 1), []);
}
```

#### 3.4.5 深比较（自定义 memo 比较函数）

```jsx
function deepEqual(a, b) {
  if (a === b) return true;
  if (typeof a !== 'object' || typeof b !== 'object' || !a || !b) return false;
  const keys = Object.keys(a);
  if (keys.length !== Object.keys(b).length) return false;
  return keys.every(k => deepEqual(a[k], b[k]));
}

const MemoChild = React.memo(Child, (prev, next) => deepEqual(prev, next));
```

#### 3.4.6 防抖与节流（通用前端手写题）

```jsx
function debounce(fn, delay = 300) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);   // 停止触发后 delay 才执行
  };
}

function throttle(fn, interval = 300) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= interval) { last = now; fn.apply(this, args); }  // 固定频率执行
  };
}
```

**区别一句话：** 防抖是"等你停下来再执行"（搜索输入），节流是"按固定频率执行"（scroll/resize 监听）。

---

## 四、面试重点

### Q1：函数组件和类组件的区别？

**答：** 表面上是写法差异，本质区别在于心智模型：
- 类组件通过 `this` 持有可变状态，`this.props` 永远指向最新 props。
- 函数组件每次渲染都是一次快照，props/state 在那次渲染中被闭包捕获。同一个函数组件的不同渲染之间是完全隔离的。
- React 团队推荐函数组件 + Hooks，逻辑复用更简洁（自定义 Hook vs HOC），且为并发渲染设计。

### Q2：setState 是同步还是异步？

**答：** 结论要精确：
- 从**执行机制**看：`setState` 本身只是发起一次更新调度，React 对多次 setState 做批处理合并，这是"看起来异步"的原因。
- React 17 中：React 事件处理函数内为批处理（异步表现）；setTimeout / 原生事件内为同步。
- React 18 引入 automatic batching：**所有场景都批处理**（包括 promise、setTimeout、原生事件）。
- 需要更新后立即拿到结果：函数式 setState、`flushSync`（强制同步刷新）、`useEffect`。

### Q3：为什么不能直接修改 state？为什么 Hooks 不能放在条件语句中？

**答：**
- 直接修改：React 通过引用比较（浅比较）判断是否变化，直接修改原对象引用不变，React 认为没有更新。
- 条件语句调用 Hook：React 内部按**调用顺序**（链表）记录每个 Hook 对应的状态，条件调用会打乱顺序导致状态错位。

### Q4：useEffect 和 useLayoutEffect 的区别？

**答：**
- `useEffect`：commit 完成后**异步**执行，不阻塞浏览器绘制，绝大多数副作用用这个。
- `useLayoutEffect`：DOM 更新后、浏览器**绘制前同步**执行，会阻塞绘制。用于需要在绘制前测量/修改 DOM（如获取元素尺寸防闪烁、tooltip 定位）。

### Q5：React.memo、useMemo、useCallback 分别是什么？

**答：**
- `React.memo`：高阶组件，对组件 props 做浅比较，相同则跳过重渲染。
- `useMemo`：缓存**计算结果**（值），依赖不变就不重新计算。
- `useCallback`：缓存**函数引用**，等价于 `useMemo(() => fn, deps)`。
- 三者常组合使用：memo 子组件 + useCallback 稳定回调 + useMemo 稳定数据。

### Q6：key 的作用是什么？为什么不用 index？

**答：**
- key 是 Diff 算法判断节点复用的依据；key 相同且 type 相同则复用节点并更新内容。
- 用 index 作 key 时，插入/删除/排序会让 index 与元素的对应关系改变，React 会错误复用节点，导致内部 state（如输入框内容）串位，且浪费更新。
- 正确做法：使用数据的稳定唯一标识（如 `id`）。

### Q7：虚拟 DOM 的原理和优缺点？

**答：**
- 原理：JSX → `createElement` → JS 对象描述的 vdom → Diff 新旧 vdom → 计算最小变更 → 批量更新真实 DOM。
- 优点：减少 DOM 操作、跨平台、声明式开发体验。
- 缺点：有额外内存和 Diff 开销；性能极端场景不一定优于手动优化 DOM。

### Q8：什么是 Fiber？解决什么问题？

**答：**
- Fiber 是 React 16 的新架构：把组件树组织成链表结构的 Fiber 节点，把一次渲染拆成多个可中断的小任务，配合调度器做优先级调度。
- 解决问题：旧的递归渲染不可中断，大更新会长时间占用主线程导致输入卡顿掉帧；Fiber 实现时间切片，让渲染可暂停（Render 阶段可中断，Commit 阶段同步不可中断）。
- 是 React 18 并发特性（transition、Suspense）的基础。

### Q9：React 组件通信有哪些方式？

**答：** props（父→子）、回调函数（子→父）、状态提升（兄弟）、Context（跨层级）、ref + useImperativeHandle（父调子方法）、状态管理库（Redux/Zustand）。见上文表格。

### Q10：React 事件机制（合成事件）？

**答：**
- React 用合成事件（SyntheticEvent）统一封装原生事件，抹平浏览器差异。
- 实现方式：事件委托——React 17 起所有事件绑定到 root 容器（此前是 document），点击事件等冒泡到根再分发。
- 优点：减少监听器数量、统一 API、实现事件池（17 后已移除事件池）与批量更新。

### Q11：useEffect 中如何请求数据？竞态怎么处理？

**答：**

```jsx
useEffect(() => {
  let ignore = false;           // 竞态标记
  setLoading(true);
  fetch(`/api/user/${id}`)
    .then(res => res.json())
    .then(data => {
      if (!ignore) setUser(data);
    });
  return () => { ignore = true };  // 清理时标记忽略
}, [id]);
```

- 清理函数置 `ignore = true`：id 快速变化时，只有最后一次请求的结果生效。
- 更完善的方案：AbortController 取消请求，或使用 React Query / SWR。

### Q12：useState 的函数式更新有什么用？

**答：** `setCount(c => c + 1)` 基于最新的 state 计算，解决闭包导致的旧值问题。同一渲染周期内连续多次 `setCount(count + 1)` 只会 +1（批处理基于同一份旧值），函数式写法会正确累加。

### Q13：useRef 和 useState 的区别？

**答：**
- `useState`：值变化触发重渲染，适合 UI 数据。
- `useRef`：值变化**不触发**重渲染，适合存定时器 id、上一次的值、DOM 引用等非 UI 数据。

### Q14：React.lazy 和 Suspense 是怎么配合的？

**答：** `React.lazy(() => import('./X'))` 返回可动态加载的组件；渲染时若模块未就绪，Suspense 捕获加载 promise，展示 fallback，加载完成后渲染子组件。常用于路由级代码分割。

### Q15：受控组件和非受控组件的选择？

**答：** 常规表单用受控（即时校验、联动）；大表单追求性能或文件上传用非受控（unform / ref）。`<input type="file">` 只能非受控。

### Q16：useEffect 的依赖数组里放了对象导致每次都执行，怎么办？

**答：** 对象每次渲染都是新引用（浅比较不相等）。方案：
1. 只依赖原始值字段 `useEffect(fn, [obj.id])`
2. 用 `useMemo` 稳定对象引用
3. 用 `JSON.stringify` 比较（不优雅，慎用）

### Q17：什么是状态提升？什么是 prop drilling？如何解决？

**答：**
- 状态提升：把多个组件共享的状态移到最近共同父组件，通过 props 下发。
- prop drilling：状态需穿透多层不相关组件传递，冗余且难维护。
- 解决：Context、组件组合（把 children 作为 props 传入，跳过中间层）、状态管理库。

### Q18：React 中如何做错误处理？

**答：** 错误边界（Error Boundary）——类组件实现 `static getDerivedStateFromError` / `componentDidCatch`：

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(error, info) { console.error(error, info); }
  render() { return this.state.hasError ? this.props.fallback : this.props.children; }
}
```

- 只捕获子组件渲染/生命周期错误，不捕获事件回调、异步代码、SSR 错误。
- 函数组件目前无法成为错误边界，可配合 react-error-boundary 库使用。

### Q19：React 19 有哪些新特性？

**答：** 按"四个关键词"组织回答：
1. **Actions 表单异步操作**：`<form action={fn}>` 直接传异步函数，配合 `useActionState`（管理 state + pending）、`useFormStatus`（子组件读父表单状态）、`useOptimistic`（乐观更新，失败回滚）。
2. **`use()` Hook**：可在渲染中读取 Promise（配合 Suspense）或 Context，**允许在条件语句中调用**，打破其他 Hooks 不能条件调用的规则。
3. **ref 简化**：函数组件的 ref 成为普通 prop，不再需要 `forwardRef`；ref 回调支持返回清理函数。
4. **其他**：`<Context value>` 替代 `<Context.Provider>`；组件中直接写 `<title>`/`<meta>`/`<link>` 自动提升到 `<head>`（SEO 友好）；正式支持 Server Components 和 Server Actions（`'use server'`）。
5. **升级注意**：`ReactDOM.render` 被移除，必须用 `createRoot`；`useFormState` 更名为 `useActionState`。

### Q20：useActionState 和 useOptimistic 分别怎么用？和手动管理 state 有什么区别？

**答：**
- `useActionState(action, initialState)`：返回 `[state, actionFn, isPending]`。action 签名是 `(prevState, formData) => newState`，React 自动处理提交期间的 pending 状态，返回值自动更新 state。替代了手动写 `isSubmitting` + try/catch 的样板代码。
- `useOptimistic(state, reducer)`：在发起异步请求前先渲染"预期结果"，请求结束后自动回滚为真实 state。适合点赞、评论这类高频交互。
- 区别于手动管理：React 内部把 Action 绑定到 transition（可中断），pending 期间 UI 保持响应，且错误/重置逻辑由框架统一处理，代码量大幅减少。

### Q21：为什么 `use()` 可以在条件语句中调用，其他 Hooks 不行？

**答：** 常规 Hooks（useState/useEffect 等）依赖**调用顺序**与内部链表节点一一对应，条件调用会打乱对应关系。而 `use()` 是"读取外部资源"的 API——读 Promise 或 Context 不需要 React 在两次渲染之间按顺序存储本地状态，资源由调用方（promise 对象 / Context）持有，所以可以在条件、循环中安全调用。

### Q22：升级 React 19 有哪些破坏性变更？升级要注意什么？

**答：** 分三类说：

**移除的 API：**
- `ReactDOM.render` / `hydrate` / `unmountComponentAtNode` → 必须改用 `createRoot` / `hydrateRoot` / `root.unmount()`
- `findDOMNode` → 改用 ref
- string refs、Legacy Context → 改用 useRef 和现代 Context API
- 函数组件的 `defaultProps` → 改用 ES6 默认参数；`propTypes` 整体移除 → 用 TypeScript

**更名与弃用：**
- `useFormState` → `useActionState`；`react-test-renderer` 弃用 → React Testing Library；`act` 改从 `react` 导入

**升级要点（工程化回答）：**
1. 先升到 React 18.3 清理所有弃用警告
2. 官方 codemod 自动迁移（`npx codemod@latest react/19/...`）
3. TS 项目注意：`useRef` 必须传初始值等类型变更
4. 检查第三方库兼容性（forwardRef 库仍可用、UI 库/表单库需升级）
5. 重点回归 SSR 水合、表单提交、ref 操作

### Q23：React Router v6 相比 v5 有哪些变化？

**答：**
- `Switch` → `Routes`；`component`/`render` 统一为 `element`（直接传 JSX）。
- `useHistory` → `useNavigate`（`navigate('/x')` 跳转、`navigate(-1)` 后退）。
- 嵌套路由用 `<Outlet />` 出口渲染，支持相对路径，不再手写 children 与全路径拼接。
- 路由匹配按"评分"选最优而非定义顺序；新增 `loader/action` 路由级数据预取与变更；路由级懒加载可直接写 `lazy` 字段。

### Q24：Redux 的核心概念与单向数据流？

**答：** 四要素 + 一条数据流：
- **store**（唯一数据源）、**action**（`{ type, payload }` 描述变化）、**reducer**（纯函数 `(state, action) => newState`）、**dispatch**（触发）。
- 数据流：View → dispatch(action) → 中间件 → reducer 计算新 state → store 更新 → `useSelector` 订阅的组件更新。
- reducer 必须是纯函数：不可变更新支撑 DevTools 时间旅行、SSR 重放，且引用替换才能被检测到变化。
- 现代项目用 RTK：内置 Immer（"看似直接改"实则不可变）与 Thunk，slice 化组织代码。

### Q25：Redux 中间件的原理？thunk 和 saga 的区别？

**答：**
- 中间件拦截 `dispatch`：`store.dispatch` 被多层函数包装（compose 组合），在到达 reducer 前处理日志、异步等副作用。
- **redux-thunk**：action creator 可返回函数，拿到 `dispatch/getState` 做异步——简单够用，适合大多数场景。
- **redux-saga**：用 generator 把异步流程声明成独立的 saga，易测试、支持 `takeLatest/cancel` 等复杂流程控制，但学习成本高。

### Q26：HOC、Render Props、自定义 Hook 三种复用方式怎么选？

**答：**
- **HOC**：组件进组件出，可做渲染劫持（权限、埋点）；缺点是嵌套地狱、props 不透明、易命名冲突。
- **Render Props**：把渲染逻辑作为 prop 传入，灵活但产生回调嵌套。
- **自定义 Hook**：只复用状态逻辑，无嵌套、无命名冲突，**现代首选**；需要劫持渲染时才用 HOC。
- 三者都实现状态隔离：每个调用处/实例拥有独立的 state 副本。

### Q27：Portal 是什么？为什么 Modal 要用它？

**答：**
- `createPortal(children, domNode)` 把子节点渲染到父层级之外的 DOM 节点（通常是 body）。
- 场景：Modal、Tooltip、下拉菜单——避免父容器的 `overflow: hidden` 裁剪、`z-index` 层级和 `transform` 对 fixed 定位的影响。
- 关键理解：DOM 位置变了，但**事件冒泡仍沿 React 组件树**传播，Context 也能正常穿透。

### Q28：CSR / SSR / SSG 的区别？什么是水合（hydration）？

**答：**
- CSR：浏览器拉 JS 后渲染，首屏慢、SEO 差；SSR：服务端每次请求生成 HTML，首屏快、SEO 好；SSG：构建时生成静态 HTML，最快；ISR：静态 + 定时再生成。
- 水合：SSR 的 HTML 只是静态内容，JS 加载后 React 重建组件树、绑定事件、恢复状态，页面变为可交互。
- 水合报错常见原因：服务端/客户端渲染结果不一致（时间、随机值、`typeof window` 分支）。
- React 18 支持**选择性水合** + 流式 SSR：优先水合用户正在交互的部分。

### Q29：RSC（Server Components）和 SSR 有什么区别？

**答：**
- SSR 解决首屏与 SEO，但**全量组件 JS 仍需下发并在客户端水合**。
- RSC 的组件在服务端运行且**不进客户端 bundle**，可直接访问数据库/文件系统；输出的是序列化的 UI 结构而非 HTML 字符串。
- RSC 不能使用 state/事件/浏览器 API；交互部分用 `'use client'` 声明客户端组件。
- 一句话总结：**SSR 是"渲染 HTML 的技术"，RSC 是"组件运行在服务端的架构"**，二者可叠加（Next.js App Router）。

### Q30：useTransition 的原理是什么？为什么输入不卡？

**答：**
- 它把内部更新包装为**低优先级 transition 更新**：输入框 state 立即更新（高优先级），列表渲染的更新可中断、可让位。
- 底层依赖 Fiber 的优先级调度（lane）与时间切片：高优先级任务插队执行，transition 更新被中断后重试。
- `isPending` 用于展示过渡态。同族 API：`useDeferredValue`（延迟值版本，用法更简单）。

### Q31：useSyncExternalStore 是干什么的？

**答：** 官方提供的"订阅外部 store"方案：`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)`。用于把 Zustand/Redux 等外部状态源接入 React，保证**并发渲染**下读到一致的快照，避免 tearing（同一帧内不同组件读到不同状态）。注意 `getSnapshot` 必须返回引用稳定的缓存值，否则会无限重渲染。

### Q32：什么是并发渲染？和 Fiber 什么关系？

**答：**
- 并发渲染 = 渲染过程可**中断、恢复、放弃**，按优先级调度，让高优更新（输入）不被大渲染阻塞。
- Fiber 是实现基础：链表结构支持暂停恢复，Scheduler 按 lane 优先级 + 时间切片调度。
- 上层特性：useTransition、useDeferredValue、Suspense、流式 SSR 都构建在并发渲染之上。
- 注意：并发是**能力**而非开关，必须通过这些特性来使用。

### Q33：useImperativeHandle 的作用？

**答：** 自定义暴露给父组件的 ref 内容（而不是整个 DOM）：`useImperativeHandle(ref, () => ({ focus() {}, clear() {} }), deps)`。封装内部实现，只暴露可控 API，内部结构可自由重构；deps 控制重建时机。React 19 起 ref 直接作为 prop，配合使用更简洁。

### Q34：状态管理选型怎么回答？

**答：** 分层作答：
1. **本地状态**：useState / useReducer。
2. **跨层级低频全局**：Context（主题、登录态）。
3. **客户端全局状态**：中型应用 Zustand（无 Provider、轻量、selector 精确订阅）；大型复杂应用 Redux Toolkit（中间件、DevTools、团队规范）。
4. **服务端状态独立讨论**：React Query / SWR 管理请求缓存、重试、失效，不要塞进 Redux。
- 加分：先反问"应用规模与团队习惯"，再按"本地/全局/服务端"三类分别给方案。

---

## 五、附

### 5.1 面试高频题速记清单

| # | 问题 | 一句话答案 |
|---|------|-----------|
| 1 | JSX 本质 | `React.createElement` 的语法糖 |
| 2 | 函数组件 vs 类组件本质 | 快照闭包 vs this 可变引用 |
| 3 | setState 同步/异步 | 只是批处理调度；React 18 全场景批处理 |
| 4 | 函数式 setState | 基于最新 state，解决闭包旧值 |
| 5 | state 不可变性 | 引用比较判断更新，必须创建新对象/数组 |
| 6 | key 作用 | Diff 复用节点的标识，勿用 index |
| 7 | 虚拟 DOM | JS 对象描述 UI + Diff 最小更新 + 跨平台 |
| 8 | Diff 三策略 | 同层比较、type 不同重建、key 标识 |
| 9 | Fiber | 可中断渲染的链表架构，两阶段（可中断 Render / 不可中断 Commit） |
| 10 | 合成事件 | 事件委托到 root，抹平差异 |
| 11 | useEffect 时机 | 绘制后异步；useLayoutEffect 绘制前同步 |
| 12 | 清理函数 | 下次 effect 前和卸载时执行，处理竞态/订阅 |
| 13 | Hooks 规则原因 | 按调用顺序存 state，顺序不能乱 |
| 14 | useMemo/useCallback | 缓存值 / 缓存函数引用 |
| 15 | React.memo | props 浅比较跳过渲染 |
| 16 | useRef | 不触发渲染的可变引用 / DOM 引用 |
| 17 | 受控 vs 非受控 | state 驱动 vs DOM/ref 驱动 |
| 18 | 组件通信 | props / 回调 / 状态提升 / Context / ref / 状态库 |
| 19 | Context 性能注意 | value 变化会重渲染所有消费者 |
| 20 | 错误边界 | 类组件 getDerivedStateFromError，只捕获渲染错误 |
| 21 | React.lazy + Suspense | 动态导入 + 加载占位 |
| 22 | React 18 核心 | 并发渲染、自动批处理、transitions、新 hooks |
| 23 | createRoot | React 18 新入口 API |
| 24 | 状态管理选型 | Redux（复杂大型）/ Zustand（轻量）/ Context（低频全局） |
| 25 | StrictMode 双执行 | 开发环境故意 double-invoke，暴露副作用问题 |
| 26 | React 19 核心关键词 | Actions 表单异步、Server Components、ref 直传、head 元数据 |
| 27 | useActionState | `[state, actionFn, isPending]`，action 签名 `(prevState, formData) => newState` |
| 28 | useOptimistic | 乐观更新：先展示预期结果，请求完成自动回滚 |
| 29 | use() | 渲染中读 Promise/Context，唯一允许条件调用的 Hook |
| 30 | React 19 ref | 函数组件 ref 直接作 prop，不再需要 forwardRef |
| 31 | React 19 Provider | `<Ctx value>` 替代 `<Ctx.Provider value>` |
| 32 | React 19 移除的 API | ReactDOM.render/hydrate/findDOMNode/string refs/函数组件 defaultProps/propTypes |
| 33 | React 19 入口迁移 | createRoot / hydrateRoot / root.unmount() |
| 34 | React 19 升级路径 | 先升 18.3 清警告 → codemod → 修 TS 类型 → 查库兼容 → 回归 SSR/表单 |
| 35 | Router v6 变化 | Routes/element/useNavigate/Outlet，匹配按评分不按顺序 |
| 36 | Redux 数据流 | dispatch → 中间件 → reducer 纯函数 → store → useSelector 订阅 |
| 37 | reducer 为何纯函数 | 不可变更新，支撑时间旅行与引用比较检测 |
| 38 | RTK 价值 | 内置 Immer/Thunk，slice 化减少样板代码 |
| 39 | 中间件原理 | 包装 dispatch，到达 reducer 前处理副作用 |
| 40 | Zustand | 无 Provider、基于 useSyncExternalStore、selector 精确订阅 |
| 41 | 复用方式首选 | 自定义 Hook > Render Props > HOC |
| 42 | Portal | 渲染到外部 DOM，事件仍沿 React 树冒泡 |
| 43 | Hydration | 静态 HTML + React 接管：建树、绑事件、恢复状态 |
| 44 | RSC vs SSR | SSR 全量下发 JS 水合；RSC 组件不进客户端 bundle |
| 45 | useTransition | 更新标记为低优先级可中断，输入不被大渲染阻塞 |
| 46 | useSyncExternalStore | 外部 store 快照订阅，防并发渲染 tearing |
| 47 | 防抖 vs 节流 | 停止触发后执行 vs 固定频率执行 |

### 5.2 学习路线建议

1. **第一周**：JSX、组件、props/state、事件、条件与列表渲染 —— 能写出 TodoList
2. **第二周**：全部 Hooks + 表单受控组件 + 组件通信 —— 能写出带筛选的表单页
3. **第三周**：虚拟 DOM / Diff / Fiber 原理 + 性能优化 —— 能讲清"为什么"
4. **第四周**：React 18 特性 + 路由（React Router）+ 状态管理（Zustand）+ 一个完整小项目

> 面试核心心法：**背下"是什么"，讲清"为什么"，说出"怎么用"**。上面每个问答都按这三层准备即可。













