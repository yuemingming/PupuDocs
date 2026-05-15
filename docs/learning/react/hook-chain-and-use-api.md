# React Hook 链与 use API

## 1. 核心问题

这个问题的入口是：

> 为什么 `useState`、`useEffect`、`useMemo`、`useRef` 不能写在条件语句里，但 React 19 的 `use()` 可以？

核心答案：

```txt
普通 Hook 依赖调用顺序，对应 React 内部的 hook 链或 hook slot。
use() 读取的是资源对象，例如 Context 或 Promise，不依赖“第几个 Hook”的位置。
```

所以：

```tsx
if (enabled) {
  const [name, setName] = useState("")
}
```

不可以。

但 React 19 中：

```tsx
if (showTheme) {
  const theme = use(ThemeContext)
}
```

可以。

这不是因为 React 放松了所有 Hook 规则，而是因为 `use()` 的工作方式和普通 Hook 不一样。

参考来源：

- React `use` 官方文档：https://react.dev/reference/react/use
- React Rules of Hooks 官方文档：https://react.dev/reference/rules/rules-of-hooks
- React State as a Snapshot：https://react.dev/learn/state-as-a-snapshot
- React Queueing a Series of State Updates：https://react.dev/learn/queueing-a-series-of-state-updates
- React 19 `ref as prop` 与相关 API 变化：https://react.dev/blog/2024/12/05/react-19

## 2. 普通 Hook 链的心智模型

React 函数组件每次 render 时都会重新执行函数体：

```tsx
function Counter() {
  const [count, setCount] = useState(0)
  const [name, setName] = useState("")
  const inputRef = useRef<HTMLInputElement>(null)

  return null
}
```

React 需要把这一次 render 中的 `useState`、`useRef` 调用，对应回组件之前保存的内部状态。

可以粗略想象成：

```txt
Counter fiber
  hook slot 1 -> count state
  hook slot 2 -> name state
  hook slot 3 -> inputRef object
```

第一次 render：

```txt
第 1 个 Hook 调用 useState(0)  -> 创建 count
第 2 个 Hook 调用 useState("") -> 创建 name
第 3 个 Hook 调用 useRef(null) -> 创建 inputRef
```

第二次 render：

```txt
第 1 个 Hook 调用 useState(0)  -> 取回 count
第 2 个 Hook 调用 useState("") -> 取回 name
第 3 个 Hook 调用 useRef(null) -> 取回 inputRef
```

更准确地说，第二次 render 里的 `useState(0)` 不是重新用 `0` 创建一个新 state。`0` 这个初始值只在第一次挂载时生效。后续 render 中，React 通过“第 1 个 Hook slot”找到 `count` 对应的内部状态和更新队列，然后返回这次 render 应该看到的 `count`。

这里的重点是：

> 普通 Hook 的身份不是变量名，而是调用顺序。

React 不会因为你写了 `const [count] = useState()` 就用变量名 `count` 找状态。变量名只存在于 JavaScript 代码层面；React 内部需要依赖稳定的 Hook 调用顺序。

## 2.1 setState 更新、调度与 batching（摘要）

`useState` 在后续 render 中不是重新使用初始值创建 state，而是按 Hook slot 找回对应 state，并处理这个 state 的更新队列。

更完整的 setState 调度、同值跳过、eager bailout、React 18 automatic batching 等内容，已迁移到专题文档：

- [React state 更新、调度与 batching](./state-update-scheduling-and-batching.md)

这里保留最小心智模型：

```txt
当前 render:
  state 是快照。
  setState 提交更新请求。
  当前函数里的 state 变量不会原地变化。

下一次 render:
  React 按 Hook slot 找到对应 state。
  React 处理这个 state 的更新队列。
  useState 返回处理后的新 state。
```

几个关键结论：

- `setState(nextValue)` 中的 `nextValue` 通常已经在当前 render 或事件处理函数里算好。
- `setState(current => next)` 会把 updater 函数放进更新队列，React 处理队列时再按顺序计算。
- 函数组件的 `useState` / `useReducer` 会用 `Object.is` 判断最终 state 是否变化；同值更新可以跳过组件和子组件的 re-render。
- 对象和数组比较的是引用，不是深层内容。
- React 18 不是第一次有 batching；React 18 + `createRoot` 的变化是 automatic batching 覆盖更多来源，例如 Promise、timeout、native event handler。
- React Compiler 关注的是重复计算和级联 re-render 的自动缓存，不是 setState 更新队列本身。

## 3. 条件调用为什么会让 Hook 错位

看这个反例：

```tsx
function Profile({ enabled }: { enabled: boolean }) {
  if (enabled) {
    const [name, setName] = useState("")
  }

  const [count, setCount] = useState(0)

  return null
}
```

当 `enabled = true`：

```txt
第 1 个 Hook -> name state
第 2 个 Hook -> count state
```

当 `enabled = false`：

```txt
第 1 个 Hook -> count state
```

问题出现了：第二次 render 中，`count` 变成了第 1 个 Hook。但在上一次 render 里，第 1 个 Hook 存的是 `name`。

这就是错位。

更直观一点：

```txt
render 1:
slot 1 = name
slot 2 = count

render 2:
slot 1 = count
```

React 没法稳定判断这些状态应该怎么对应。

所以普通 Hook 必须遵守规则：

```txt
不要在条件语句里调用。
不要在循环里调用。
不要在普通嵌套函数里调用。
不要在 early return 之后才调用某些 Hook。
```

正确写法是把 Hook 放在顶层，然后在 Hook 调用之后做条件逻辑：

```tsx
function Profile({ enabled }: { enabled: boolean }) {
  const [name, setName] = useState("")
  const [count, setCount] = useState(0)

  if (!enabled) {
    return null
  }

  return null
}
```

## 4. 哪些 API 属于普通 Hook

这些都属于普通 Hook，需要遵守调用顺序：

```tsx
useState()
useReducer()
useEffect()
useLayoutEffect()
useMemo()
useCallback()
useRef()
useContext()
useTransition()
useDeferredValue()
useSyncExternalStore()
```

自定义 Hook 也一样：

```tsx
function useComposerState() {
  const [text, setText] = useState("")
  const inputRef = useRef<HTMLTextAreaElement>(null)

  return { text, setText, inputRef }
}
```

如果自定义 Hook 内部调用了普通 Hook，那么它本身也必须按普通 Hook 规则使用：

```tsx
// 不好
if (enabled) {
  const composer = useComposerState()
}
```

因为这等价于条件调用了里面的 `useState` 和 `useRef`。

可以这样记：

> 只要一个函数会间接创建或读取 Hook slot，就必须遵守稳定调用顺序。

## 5. `use()` 为什么是例外

React 19 的 `use(resource)` 读取的是资源对象。

目前稳定文档里，`resource` 主要是：

```txt
Context
Promise
```

示例：

```tsx
const theme = use(ThemeContext)
const message = use(messagePromise)
```

它和普通 Hook 的差异在于：

```txt
useState():
React 问：这是当前组件第几个 Hook？我要取哪个状态槽？

use(Context):
React 问：你要读哪个 Context？我向上找最近的 Provider。

use(Promise):
React 问：你要读哪个 Promise？完成就返回值，未完成就 suspend，失败就抛错。
```

所以 `use()` 的身份来自传入的资源对象，而不是“第几个 Hook 调用”。

这就是为什么它可以写在条件里：

```tsx
function ThemeLine({ show }: { show: boolean }) {
  if (show) {
    const theme = use(ThemeContext)
    return <hr className={theme} />
  }

  return null
}
```

当 `show = false` 时，这次 render 没有读取 `ThemeContext`。  
当 `show = true` 时，这次 render 读取 `ThemeContext`。

它不会让 `useState` 那种 hook slot 错位，因为这里没有创建一个“第 N 个 state slot”。

## 6. `use(Context)` 和 `useContext(Context)`

`useContext` 是传统 Hook：

```tsx
const theme = useContext(ThemeContext)
```

它必须放在组件或自定义 Hook 顶层。

`use(Context)` 是 React 19 的新读法：

```tsx
const theme = use(ThemeContext)
```

它可以放在条件语句或循环里：

```tsx
function Button({ show }: { show: boolean }) {
  if (!show) {
    return null
  }

  const theme = use(ThemeContext)
  return <button className={theme}>Submit</button>
}
```

两者读 Context 的结果类似：

```txt
从当前组件所在位置向上找最近的 Provider。
如果找不到，就使用 createContext(defaultValue) 的默认值。
```

但调用规则不同：

| API | 能否条件调用 | 典型用途 |
| --- | --- | --- |
| `useContext(Context)` | 不能 | React 18 及传统 Context 读取 |
| `use(Context)` | 可以 | React 19 中更灵活地读取 Context |

注意：

```txt
useContext 不是立刻不能用了。
React 19 仍然支持 useContext。
只是 use(Context) 在条件读取 Context 时更灵活。
```

## 7. `use(Promise)` 的行为

`use(promise)` 用来读取 Promise 的结果。

它不是 `await`，也不是普通异步函数调用，而是和 Suspense / Error Boundary 协作。

可以用这个模型理解：

```txt
Promise pending
  -> 当前组件 suspend
  -> 最近的 Suspense 显示 fallback

Promise fulfilled
  -> use(promise) 返回 resolved value

Promise rejected
  -> use(promise) 抛出 error
  -> 最近的 Error Boundary 处理
```

示例：

```tsx
function Message({ messagePromise }: { messagePromise: Promise<string> }) {
  const message = use(messagePromise)

  return <p>{message}</p>
}
```

通常外层需要有 Suspense：

```tsx
<Suspense fallback={<p>Loading...</p>}>
  <Message messagePromise={messagePromise} />
</Suspense>
```

如果 Promise 还没完成，`Message` 不会继续渲染完成，而是 suspend。等 Promise resolved 后，React 再继续渲染并拿到结果。

## 8. `use(Promise)` 和 `await` 的区别

在 Server Component 里，很多时候优先使用 `async` / `await`：

```tsx
async function Page() {
  const message = await getMessage()

  return <Message text={message} />
}
```

`await` 会从等待的位置继续执行。

`use(promise)` 则是 React 渲染过程中的资源读取：

```tsx
function Message({ messagePromise }: { messagePromise: Promise<string> }) {
  const message = use(messagePromise)

  return <p>{message}</p>
}
```

React 官方文档也提醒：在 Server Component 获取数据时，通常优先用 `async` / `await`；如果要把 Promise 从 Server Component 传给 Client Component，再由 Client Component 读取，可以使用 `use(promise)`。

可以这样记：

```txt
await:
JavaScript 异步控制流。

use(Promise):
React 渲染期间读取资源，和 Suspense / Error Boundary 集成。
```

## 9. `use()` 的边界

`use()` 可以条件调用，但不是“什么都能 use”。

可以：

```tsx
const theme = use(ThemeContext)
const message = use(messagePromise)
```

不可以把它当作普通值读取器：

```tsx
use(123)
use({ name: "Pupu" })
use(() => "hello")
```

它也不能替代普通 Hook：

```tsx
useState()
useEffect()
useMemo()
useRef()
useCallback()
```

仍然需要注意这些限制：

- `use()` 必须在 React 组件或自定义 Hook 的执行过程中调用。
- `use()` 可以在条件语句和循环里调用。
- `use()` 不能在普通事件处理函数里当作异步读取器使用。
- `use(Promise)` 不应该放在 `try/catch` 里捕获；错误应交给 Error Boundary，或在传入前用 Promise 的 `.catch()` 转成 fallback value。
- 在 Client Component 中不要每次 render 都临时创建新 Promise 再 `use()`，否则 Promise 不稳定，容易反复 suspend。更常见的做法是从 Server Component 创建 Promise 后传进来。

示例，不好：

```tsx
function Message() {
  const message = use(fetch("/api/message").then((res) => res.text()))

  return <p>{message}</p>
}
```

这里每次 render 都创建新的 Promise。

更合理的方向：

```tsx
function Message({ messagePromise }: { messagePromise: Promise<string> }) {
  const message = use(messagePromise)

  return <p>{message}</p>
}
```

## 10. `use()` 和 Hook 链的关系

可以用这张表建立边界：

| 类型 | 例子 | 是否依赖 Hook 顺序 | 能否条件调用 | 心智模型 |
| --- | --- | --- | --- | --- |
| 普通 Hook | `useState`、`useEffect`、`useRef` | 是 | 否 | 第 N 个 Hook 对应第 N 个内部状态槽 |
| 自定义 Hook | `useComposerState` | 通常是 | 否 | 内部可能调用普通 Hook |
| `use(Context)` | `use(ThemeContext)` | 否 | 是 | 按 Context 对象读取最近 Provider |
| `use(Promise)` | `use(messagePromise)` | 否 | 是 | 按 Promise 对象读取异步结果 |

核心区别：

```txt
普通 Hook:
我需要稳定的调用位置。

use():
我需要明确的资源对象。
```

## 11. 和 state 快照、闭包问题的关系

Hook 链解决的是：

```txt
React 怎么把组件内部的 state、effect、ref 对应到每次 render？
```

state 快照和闭包解决的是：

```txt
某一次 render 里的 state 值，为什么会被函数捕获？
为什么旧回调可能读到旧值？
```

它们是两个不同层面，但会连在一起：

```tsx
function Counter() {
  const [count, setCount] = useState(0)

  function handleClick() {
    console.log(count)
  }

  return <button onClick={handleClick}>Click</button>
}
```

这里：

```txt
useState 的位置稳定
  -> React 能在 hook 链里找到 count 对应的状态。

每次 render 都创建新的 handleClick
  -> handleClick 捕获这一次 render 的 count 快照。
```

所以可以这样分开记：

```txt
Hook 链：
解释 state 存在哪里、怎么按顺序找回来。

state 快照和闭包：
解释某次 render 的值为什么会被函数记住。
```

## 12. 和 Context 契约文档的关系

之前的 Context 契约模式里，UI 通常这样读上下文：

```tsx
function ComposerInput() {
  const { state, actions, meta } = useComposerContext()

  return null
}
```

React 18 或传统写法里，自定义 hook 内部通常是：

```tsx
function useComposerContext() {
  const context = useContext(ComposerContext)

  if (!context) {
    throw new Error("Composer components must be used inside ComposerProvider")
  }

  return context
}
```

React 19 可以改成：

```tsx
function useComposerContext() {
  const context = use(ComposerContext)

  if (!context) {
    throw new Error("Composer components must be used inside ComposerProvider")
  }

  return context
}
```

但架构思想不变：

```txt
UI 仍然消费 Context 契约。
Provider 仍然实现 state/actions/meta。
use(Context) 只是读取 Context 的新方式。
```

需要注意：如果 `useComposerContext()` 是自定义 Hook，调用它本身仍然要小心。

虽然里面的 `use(ComposerContext)` 可以条件调用，但这个自定义 Hook 如果未来加入了 `useState`、`useMemo`、`useDebugValue` 等普通 Hook，它就又必须遵守普通 Hook 规则。

所以在实际代码里，仍然建议把自定义 Hook 放在组件顶层调用，除非你非常明确它只封装 `use(Context)` 这类可条件读取资源的逻辑。

## 13. 常见误区

### 误区一：React 19 以后 Hook 都可以条件调用

不对。

可以条件调用的是 `use(resource)` 这个 API。普通 Hook 仍然不能条件调用。

```tsx
// 可以
if (show) {
  const theme = use(ThemeContext)
}

// 不可以
if (show) {
  const [value, setValue] = useState("")
}
```

### 误区二：`use()` 是所有 Hook 的统一替代品

不对。

`use()` 是读取资源的 API，目前主要读取 Context 和 Promise。它不能替代状态、effect、memo、ref。

```tsx
// 不存在这种替代关系
const state = use(useState(...))
```

### 误区三：`use(Promise)` 就是 `await`

不对。

`await` 是 JavaScript 异步控制流。  
`use(Promise)` 是 React 渲染期间读取资源，并通过 Suspense / Error Boundary 表达等待和错误。

### 误区四：`use(Context)` 会向下找 Provider

不对。

和 `useContext` 一样，`use(Context)` 只会从当前组件位置向上找最近的 Provider。它不会读取同一个组件返回 JSX 里面新创建的 Provider。

错误直觉：

```tsx
function App() {
  const value = use(MyContext)

  return (
    <MyContext value="hello">
      <Child />
    </MyContext>
  )
}
```

这里 `App` 里的 `use(MyContext)` 不会读到自己 return 里面的 Provider。Provider 必须在调用 `use(Context)` 的组件上方。

## 14. 判断清单

遇到一个以 `use` 开头的调用时，可以这样判断：

1. 它是不是 React 19 的 `use(resource)`？
2. 传进去的是不是 Context 或 Promise？
3. 如果不是，而是 `useState`、`useEffect`、`useMemo`、`useRef` 或自定义 Hook，就按普通 Hook 规则处理。
4. 这个调用会不会创建或读取组件内部 hook slot？如果会，就不能条件调用。
5. 如果是 `use(Context)`，它读取的 Provider 是否在当前组件上方？
6. 如果是 `use(Promise)`，外层是否有合适的 Suspense 和 Error Boundary？
7. 这个 Promise 是否稳定，还是每次 render 都新建？
8. 如果你想用它替代 `await`、事件里的异步逻辑或状态管理，大概率方向错了。

## 15. 一句话总结

普通 Hook 依赖稳定调用顺序，React 用“第几个 Hook”对应组件内部保存的状态、effect 和 ref；因此普通 Hook 不能条件调用。React 19 的 `use()` 读取的是资源对象，目前主要是 Context 和 Promise，它不依赖 Hook slot 顺序，所以可以在条件和循环里调用，但仍然必须在组件或自定义 Hook 执行过程中使用，并且不能替代普通 Hook。

## 16. 追问：React Compiler 下 props 引用变了，子组件还会不会更新

用户追问：

> React 19 里开启 React Compiler 后，如果父组件更新了，但传给子组件的 prop 内容没有变，只是引用地址变了，子组件是继续更新还是不更新？

这里要分清 `React.memo` 的规则和 React Compiler 的能力。

先给结论：

```txt
React.memo 和 React Compiler 的目标有重叠：
  都想减少“输入没变但组件重复 render”的浪费。

但它们不是同一个东西：
  React.memo 是运行时组件边界优化。
  React Compiler 是编译期自动优化，可以覆盖组件、JSX、对象、函数和计算结果。
```

所以可以说：

> React Compiler 在很多场景下能达到“以前需要手写 `React.memo` 才能达到”的跳过重渲染效果。

但不应该说：

> React Compiler 就等于自动给所有组件套 `React.memo`。

这个说法太窄，也容易误导。

更准确的表达是：

> React Compiler 会自动应用类似 memoization 的优化，让组件在 props、state、context 等输入没有语义变化时避免不必要的重复计算；它的优化范围通常比单独的 `React.memo` 更广。

### 16.0 React.memo 和 React Compiler 的关系

可以用这张表区分：

| 对比点 | `React.memo` | React Compiler |
| --- | --- | --- |
| 工作时机 | 运行时 | 编译期为主 |
| 使用方式 | 手动包组件 | 配置后自动分析可优化代码 |
| 主要边界 | 组件 props | 组件、JSX、对象、函数、计算结果等 |
| 默认比较 | 每个 prop 用 `Object.is` 浅比较 | 通过编译期依赖分析决定哪些值可缓存或复用 |
| 引用变了怎么办 | 引用变了通常就认为 prop 变了 | 如果 Compiler 能证明依赖没变，可能避免制造新引用或复用结果 |
| 是否等价 | 是相似目标 | 不是同一机制，也不是简单替代语义 |

所以：

```txt
从用户可观察结果看：
  两者都可能让子组件在输入没变时跳过 render。

从机制看：
  React.memo 靠运行时 prop 比较。
  React Compiler 靠编译期分析和自动缓存。
```

用户可以这样近似理解：

```txt
React Compiler 可能达到类似这些手写优化的效果：
  React.memo
  useMemo
  useCallback
```

但这只是类比，不是说 Compiler 会在源码里机械插入：

```tsx
memo(...)
useMemo(...)
useCallback(...)
```

更准确地说：

```txt
React Compiler 会分析组件和 Hook 的纯渲染逻辑。
当它能证明某个值、函数、JSX 或组件输出只依赖某些输入时，
它可以生成缓存和复用逻辑。
```

所以：

```txt
类似 React.memo：
  输入没变时，跳过子组件或 JSX 的重复计算。

类似 useMemo：
  依赖没变时，复用对象、数组、JSX 或昂贵计算结果。

类似 useCallback：
  依赖没变时，复用函数引用。
```

但 Compiler 的边界是“它能安全证明的纯逻辑”。如果代码有 mutation、依赖不清楚、副作用混在 render 里，或者违反 React 规则，它就不能可靠优化。

### 16.1 `React.memo` 看的是浅比较和引用相等

如果是手写 `React.memo`：

```tsx
const Profile = memo(function Profile({ person }: { person: Person }) {
  return <div>{person.name}</div>
})
```

父组件这样写：

```tsx
function Page({ name, age }: { name: string; age: number }) {
  const person = { name, age }

  return <Profile person={person} />
}
```

即使 `name` 和 `age` 的内容没有变，只要 `Page` 重新 render，`person` 都会是一个新的对象引用。

`React.memo` 默认用 `Object.is` 比较每个 prop：

```txt
Object.is(3, 3)       -> true
Object.is({}, {})     -> false
Object.is([], [])     -> false
Object.is(fn1, fn2)   -> 通常是 false，除非是同一个函数引用
```

所以在 `React.memo` 的语义里：

```txt
引用地址变了 = prop 变了 = 子组件通常会重新 render
```

要避免这种情况，传统做法是稳定引用：

```tsx
function Page({ name, age }: { name: string; age: number }) {
  const person = useMemo(() => ({ name, age }), [name, age])

  return <Profile person={person} />
}
```

或者更简单：不要把整个对象传下去，只传子组件真正需要的最小数据：

```tsx
function Page({ name, age }: { name: string; age: number }) {
  return <Profile name={name} age={age} />
}
```

### 16.2 React Compiler 不只是给组件套一层 memo

React 官方文档说，开启 React Compiler 后，通常不需要手写 `React.memo`，因为 Compiler 会自动做类似 `memo` 的组件重渲染优化。

更重要的是，Compiler 的优化比普通 `React.memo` 更广：它还可以缓存中间值、函数、JSX 节点和昂贵计算。

比如：

```tsx
function Parent({ name, age }: { name: string; age: number }) {
  const person = { name, age }

  return <Profile person={person} />
}
```

如果 Compiler 能证明 `person` 只依赖 `name` 和 `age`，而 `name`、`age` 都没有变，它可能把这个对象或对应 JSX 缓存起来，避免每次父组件 render 都制造一个“语义上相同但引用不同”的新输入。

这时结果可能是：

```txt
源码里看起来每次都写了 { name, age }
但编译后可能复用上一次的对象或 JSX
子组件因此可以跳过不必要 render
```

所以，在 React Compiler 下，“源码层面写了对象字面量”不一定等于“运行时一定产生会打破 memo 的新引用”。Compiler 可能替你做了以前要用 `useMemo` / `useCallback` 手写的缓存。

### 16.3 但不要把它理解成深比较

React Compiler 不是在每次 render 时帮你对对象做深比较：

```txt
不是：
  新对象来了
  深度比较内容一样
  所以跳过更新

更像：
  编译期分析这个值依赖哪些输入
  如果依赖没变，就复用之前缓存的值或 JSX
```

所以它不是“内容一样就一定不更新”的魔法。

如果一个对象来自外部、被原地 mutation、或者 Compiler 无法证明它的依赖关系和纯度，它就不能安全地替你跳过。

例如：

```tsx
function Parent({ data }: { data: User }) {
  data.name = normalize(data.name)

  return <Profile person={data} />
}
```

这种 mutation 会破坏 React 的纯渲染假设，也会让 Compiler 很难安全优化。

### 16.3.1 追问：Compiler 做到什么程度，是编译时分析吗

是的，React Compiler 的核心工作发生在构建/编译阶段。官方把它称为 build-time tool：它读取你的组件和 Hook 代码，理解 React 规则，然后决定哪些地方可以安全地自动 memoize。

可以把过程粗略理解成：

```txt
开发者写普通 React 代码
        ↓
构建阶段运行 React Compiler
        ↓
Compiler 静态分析组件和 Hook
        ↓
找出哪些值、函数、JSX、计算结果或组件输出只依赖哪些输入
        ↓
生成带缓存/复用逻辑的代码
        ↓
运行时根据这些缓存逻辑决定复用还是重新计算
```

所以它不是“运行时看到两个对象内容一样，然后深比较后跳过”。

更准确地说：

```txt
编译时：
  分析依赖关系、纯度、React 规则是否满足。
  决定哪些表达式、函数、JSX 或组件结果可以缓存。

运行时：
  执行编译后生成的缓存逻辑。
  如果相关输入没变，就复用旧结果。
  如果相关输入变了，就重新计算。
```

举例：

```tsx
function Profile({ name, age }: { name: string; age: number }) {
  const person = { name, age }

  return <Card person={person} />
}
```

如果 Compiler 能证明：

```txt
person 只依赖 name 和 age
Card 的这段 JSX 也只依赖 person
render 过程中没有 mutation 或副作用
```

那么当 `name` 和 `age` 没变时，它可以生成复用逻辑，避免每次都创建新对象、新 JSX，或者避免让下游组件因为“引用看起来变了”而重复工作。

但它做到的程度有边界：

- 主要优化 React 组件和 Hook，不是 memoize 项目里的每一个普通函数。
- 主要改善 update performance，也就是已有组件更新时的重复 render 和重复计算。
- 可以缓存组件输出、JSX、中间值、函数和渲染期间的昂贵计算。
- memoization 不会自动跨多个组件或多个 Hook 共享。
- 如果代码违反 React 的纯渲染规则，例如 render 中 mutation、读写 ref、依赖外部可变状态，Compiler 可能跳过、报 lint，或无法做出你期待的优化。
- 手写 `useMemo` / `useCallback` 仍然可以作为 escape hatch，尤其是你需要精确控制某个值的引用稳定性，例如它被用作 effect 依赖。

所以它不是“全知全能地记住所有东西”，而是：

> 在编译时尽量证明哪些 React 组件和 Hook 内部的计算可以安全缓存，再生成运行时复用这些结果的代码。

### 16.3.2 追问：React 始终是纯渲染，只是有机制跳过渲染吗

可以这样理解，而且这是很重要的心智模型。

React 的基本语义仍然是：

```txt
UI = f(props, state, context)
```

也就是说，组件应该像纯函数一样，根据当前的 props、state、context 计算出 UI。

当这些输入变了，React 可以重新执行组件函数，得到新的 UI 描述，再提交必要的 DOM/native 更新。

memo、`useMemo`、`useCallback`、React Compiler 这些优化，并没有改变 React 的语义。它们只是利用“纯渲染”这个前提做性能优化：

```txt
如果输入没变，
并且 React 能确信重新计算会得到同样结果，
那就可以复用上一次的结果，
跳过某些重复 render、重复 JSX 创建或重复计算。
```

所以更准确地说：

```txt
React 的语义模型：
  始终假设组件 render 是纯计算。

React 的优化机制：
  在安全的时候跳过重复计算。
```

这也解释了为什么 mutation、副作用、读写外部可变值会破坏优化：

```tsx
function Profile({ user }: { user: User }) {
  user.name = user.name.trim()

  return <div>{user.name}</div>
}
```

这个组件不是纯渲染，因为 render 过程中修改了传入对象。React 和 Compiler 就很难安全地判断“输入没变时结果一定没变”。

正确方向是：

```tsx
function Profile({ user }: { user: User }) {
  const name = user.name.trim()

  return <div>{name}</div>
}
```

或者在数据进入组件前就整理好。

最终记忆句：

> React 的核心仍然是纯渲染；memo 和 Compiler 不是改变渲染语义，而是在纯渲染成立时跳过没有必要的重复计算。

### 16.4 回答这个问题

问题：

```txt
prop 的引用地址变了，但内容没有变，子组件会不会更新？
```

分情况：

```txt
普通 React，未 memo：
  父组件 render，普通子组件默认也会 render。

React.memo：
  默认浅比较。
  引用地址变了，就认为 prop 变了，子组件通常会 render。

React Compiler：
  如果 Compiler 能证明输入没变，可能复用对象、函数、JSX 或子组件结果，从而跳过。
  但它不是运行时深比较；不能保证所有“内容相同但引用不同”的对象都跳过。
```

最稳的写法仍然是：

```txt
优先传最小必要 props。
保持 render 纯净，不要 mutation。
不要为了优化过早手写 useMemo/useCallback。
如果某个引用稳定性确实影响性能，再结合 React DevTools / Compiler 结果判断是否需要手动处理。
```

### 16.5 和 Hook 链知识点的关系

这个问题和 Hook 链不是同一层。

Hook 链回答：

```txt
组件内部的 state、effect、ref 怎么按调用顺序对应？
```

React Compiler / memo 回答：

```txt
父组件 render 后，某个子组件或 JSX 是否可以跳过重复计算？
```

一个是状态存取机制，一个是渲染性能优化机制。

不要把二者混在一起：

```txt
Hook 链要求普通 Hook 调用顺序稳定。
Compiler 优化要求组件 render 保持纯净，输入依赖可分析。
```
