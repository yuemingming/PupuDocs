# React 中的 state 快照、闭包和旧值问题

## 1. 核心结论

React 函数组件里的 state 不是一个会在当前函数里原地变化的变量，而是某一次 render 的快照。

闭包捕获的也是某一次 render 里的变量。每次 state 更新后，组件会重新 render，函数体会重新执行，于是会产生新的变量、新的事件处理函数和新的闭包。

所以关键判断不是“这个函数是不是闭包”，而是：

```txt
你调用的是哪一次 render 创建出来的函数？
```

如果调用的是最新 render 创建出来的函数，它读到的就是最新 state。  
如果调用的是旧 render 留下来的函数，它读到的就是旧 state。

## 2. 每次 render 都是一套新的快照

看这个组件：

```tsx
function ComposerRoot() {
  const [text, setText] = useState("")

  const submit = () => {
    console.log(text)
  }

  return <button onClick={submit}>Send</button>
}
```

可以把它想成不同 render 版本：

```tsx
// render 1
const text = ""
const submit = () => {
  console.log(text) // ""
}
```

用户输入后触发 `setText("hello")`，React 重新执行组件：

```tsx
// render 2
const text = "hello"
const submit = () => {
  console.log(text) // "hello"
}
```

再输入一次：

```tsx
// render 3
const text = "hello world"
const submit = () => {
  console.log(text) // "hello world"
}
```

所以，“`text` 改变后会产生新的闭包，新闭包能拿到新的值”这个理解是对的。更完整的说法是：

```txt
每次 render 都会创建新的闭包；只要最终调用的是最新 render 产生的闭包，就能读到最新 state。
```

## 3. 为什么普通点击事件通常能拿到最新值

在常见写法里：

```tsx
function ComposerRoot() {
  const [text, setText] = useState("")

  const submit = () => {
    console.log(text)
  }

  return (
    <>
      <input
        value={text}
        onChange={(event) => setText(event.currentTarget.value)}
      />
      <button onClick={submit}>Send</button>
    </>
  )
}
```

流程是：

```txt
用户输入
-> onChange 调用 setText
-> React 重新 render ComposerRoot
-> 新 render 里创建新的 submit
-> 新的 submit 绑定到当前按钮上
-> 用户点击按钮
-> 调用当前按钮上的 submit
-> 读到最新 text
```

因此，在“输入后再点击提交按钮”的普通交互里，`submit` 能拿到最新 `text`。

这不是因为闭包会自动变新，而是因为 React 把新闭包绑定到了最新 UI 上。

## 4. 旧值问题的本质

旧值问题通常来自这几类情况：

- 在同一次同步流程里，`setState` 后立刻读 state。
- 把函数交给了 `setTimeout`、`setInterval`、DOM 事件、WebSocket、第三方库等 React 外部系统。
- `useEffect` 依赖写少了，导致 effect 内部保存了旧闭包。
- `useCallback` 或 `useMemo` 依赖写少了，导致函数或计算结果被固定在旧 render。
- 多次 state 更新都基于当前 render 的同一个旧快照。

它们共同的问题都是：调用的不是最新 render 里的那份逻辑。

## 5. 情况一：setState 后立刻读取

错误直觉：

```tsx
function handleClick() {
  setText("hello")
  submit()
}
```

这里的 `submit()` 仍然是当前 render 里的旧函数。`setText("hello")` 不会立刻修改当前 render 里的 `text` 变量，它只是安排 React 进行下一次 render。

更直观地说：

```tsx
// 当前 render
const text = ""

function handleClick() {
  setText("hello")
  console.log(text) // 仍然是 ""
}
```

如果下一步逻辑必须使用新值，可以直接使用你手里的 next value：

```tsx
function handleClick() {
  const nextText = "hello"
  setText(nextText)
  console.log(nextText)
}
```

如果下一步逻辑应该等 UI 更新后再发生，可以放进依赖正确的 effect：

```tsx
useEffect(() => {
  if (!text) {
    return
  }

  console.log("text changed:", text)
}, [text])
```

## 6. 情况二：连续更新基于同一个旧快照

常见例子：

```tsx
function Counter() {
  const [count, setCount] = useState(0)

  function addTwo() {
    setCount(count + 1)
    setCount(count + 1)
  }
}
```

如果当前 render 里的 `count` 是 `0`，那么两次更新计算出来都是：

```tsx
setCount(0 + 1)
setCount(0 + 1)
```

结果通常只会变成 `1`，而不是 `2`。

当新 state 依赖旧 state 时，优先使用函数式更新：

```tsx
function addTwo() {
  setCount((current) => current + 1)
  setCount((current) => current + 1)
}
```

函数式更新拿到的是 React 更新队列里的当前值，而不是当前 render 的 `count` 快照。

判断标准：

```txt
下一次 state = 某个明确的新值       -> setState(nextValue)
下一次 state = 基于上一次 state 计算 -> setState(prev => next)
```

## 7. 情况三：异步回调捕获旧值

```tsx
function SearchBox() {
  const [query, setQuery] = useState("")

  function handleClick() {
    setTimeout(() => {
      console.log(query)
    }, 1000)
  }
}
```

`setTimeout` 里的函数捕获的是点击那一次 render 里的 `query`。如果 1 秒内用户继续输入，定时器里打印的仍然是点击时的旧值。

这不是 React 的 bug，而是 JavaScript 闭包的正常行为。

如果你的语义就是“打印点击那一刻的值”，这段代码是正确的。  
如果你的语义是“1 秒后打印当时最新的值”，就需要别的写法。

可以用 ref 保存最新值：

```tsx
function SearchBox() {
  const [query, setQuery] = useState("")
  const queryRef = useRef(query)

  useEffect(() => {
    queryRef.current = query
  }, [query])

  function handleClick() {
    setTimeout(() => {
      console.log(queryRef.current)
    }, 1000)
  }
}
```

`state` 是快照，`ref.current` 是跨 render 保持的可变盒子。旧闭包读到的是同一个盒子，所以可以拿到盒子里的最新内容。

## 8. 情况四：setInterval 里的旧 state

典型错误：

```tsx
function Counter() {
  const [count, setCount] = useState(0)

  useEffect(() => {
    const id = window.setInterval(() => {
      setCount(count + 1)
    }, 1000)

    return () => window.clearInterval(id)
  }, [])
}
```

因为依赖数组是 `[]`，这个 effect 只运行第一次。第一次 render 里的 `count` 是 `0`，所以 interval 里一直在做：

```tsx
setCount(0 + 1)
```

结果会卡在 `1` 附近。

更好的写法是函数式更新：

```tsx
useEffect(() => {
  const id = window.setInterval(() => {
    setCount((current) => current + 1)
  }, 1000)

  return () => window.clearInterval(id)
}, [])
```

这里 interval 不需要捕获 `count`，它只告诉 React：“基于当前队列里的值加一。”

如果 interval 的逻辑确实依赖某个会变化的外部值，可以把那个值写进依赖数组，让 effect 重新订阅：

```tsx
useEffect(() => {
  const id = window.setInterval(() => {
    console.log(query)
  }, 1000)

  return () => window.clearInterval(id)
}, [query])
```

## 9. 情况五：useEffect 依赖写少

问题写法：

```tsx
useEffect(() => {
  function handleKeydown(event: KeyboardEvent) {
    if (event.key === "Enter") {
      console.log(text)
    }
  }

  window.addEventListener("keydown", handleKeydown)

  return () => {
    window.removeEventListener("keydown", handleKeydown)
  }
}, [])
```

这个 effect 只在第一次 render 执行，所以 `handleKeydown` 永远捕获第一次的 `text`。

如果希望按下 Enter 时读取最新 `text`，可以让 effect 跟着 `text` 更新：

```tsx
useEffect(() => {
  function handleKeydown(event: KeyboardEvent) {
    if (event.key === "Enter") {
      console.log(text)
    }
  }

  window.addEventListener("keydown", handleKeydown)

  return () => {
    window.removeEventListener("keydown", handleKeydown)
  }
}, [text])
```

这表示：

```txt
text 变化
-> 清理旧监听器
-> 注册新监听器
-> 新监听器捕获新 text
```

如果不希望每次 `text` 变化都重新注册监听器，可以使用 ref：

```tsx
const textRef = useRef(text)

useEffect(() => {
  textRef.current = text
}, [text])

useEffect(() => {
  function handleKeydown(event: KeyboardEvent) {
    if (event.key === "Enter") {
      console.log(textRef.current)
    }
  }

  window.addEventListener("keydown", handleKeydown)

  return () => {
    window.removeEventListener("keydown", handleKeydown)
  }
}, [])
```

这时事件监听器本身是稳定的，但它读取的是 ref 里的最新值。

## 10. 情况六：useCallback 依赖写少

```tsx
const submit = useCallback(() => {
  console.log(text)
}, [])
```

这里 `submit` 被固定成第一次 render 的函数，所以它永远读第一次的 `text`。

如果 `submit` 需要读取 `text`，依赖里应该包含 `text`：

```tsx
const submit = useCallback(() => {
  console.log(text)
}, [text])
```

但很多时候一开始不需要 `useCallback`：

```tsx
const submit = () => {
  console.log(text)
}
```

只有当你确实遇到引用稳定性需求时，再引入 `useCallback`。例如：

- 把函数传给经过 `React.memo` 优化的子组件。
- 函数是另一个 hook 的依赖。
- 第三方库要求 callback 引用稳定。

`useCallback` 不是让函数“自动拿到最新值”的工具。它的本质是缓存函数引用；依赖写错时，反而更容易制造旧闭包。

## 11. Context 里的 submit 为什么也能更新

在复合组件里常见写法：

```tsx
type ComposerContextValue = {
  text: string
  setText: (text: string) => void
  submit: () => void
}

const ComposerContext = createContext<ComposerContextValue | null>(null)

function ComposerRoot({ children }: { children: React.ReactNode }) {
  const [text, setText] = useState("")

  const submit = () => {
    console.log(text)
  }

  return (
    <ComposerContext.Provider value={{ text, setText, submit }}>
      {children}
    </ComposerContext.Provider>
  )
}
```

当 `text` 改变：

```txt
setText
-> ComposerRoot 重新 render
-> 创建新的 submit
-> 创建新的 Provider value
-> 消费 ComposerContext 的组件重新读到新 value
-> ComposerSubmit 拿到新的 submit
```

所以：

```tsx
function ComposerSubmit({ children }: { children: React.ReactNode }) {
  const { submit } = useComposerContext()

  return (
    <button type="button" onClick={submit}>
      {children}
    </button>
  )
}
```

正常点击时会调用当前 context 里的 `submit`，也就是最新 render 提供的 `submit`。

需要注意的是，如果你把 context 里的 `submit` 额外保存到 React 外部系统里，它仍然可能变成旧闭包。

## 12. state、closure、ref 的区别

可以用这张表记：

| 概念 | 心智模型 | 是否触发渲染 | 典型用途 |
| --- | --- | --- | --- |
| state | 某次 render 的快照 | 更新会触发 render | 驱动 UI 显示 |
| closure | 捕获某次 render 的变量 | 自身不触发 render | 事件处理、异步逻辑 |
| ref | 跨 render 保持的可变盒子 | 修改 `.current` 不触发 render | 保存 DOM、实例、最新值 |

更短的记法：

```txt
state: 用来渲染 UI 的快照
closure: 捕获某次快照的函数
ref: 不驱动 UI、但能跨 render 保存的盒子
```

## 13. 什么时候用 ref 读最新值

适合用 ref：

- 事件监听器只想注册一次，但回调里要读最新 state。
- 定时器、WebSocket、第三方库 callback 需要稳定引用，又要读最新值。
- 保存 DOM 节点、实例对象、上一次值、请求 id 等不直接驱动 UI 的内容。

不适合用 ref：

- 值变化后 UI 应该重新渲染。
- 你只是想绕开依赖数组。
- 你想把业务状态藏起来，避免 React 更新。

如果一个值会影响页面显示，优先用 state。  
如果一个值只是给异步回调或外部系统读取，而且不需要驱动 UI，可以考虑 ref。

## 14. 正确处理旧值问题的几种策略

### 策略一：直接使用 next value

当你已经知道新值，并且要马上使用它：

```tsx
function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
  const nextText = event.currentTarget.value

  setText(nextText)
  validate(nextText)
}
```

不要写成：

```tsx
function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
  setText(event.currentTarget.value)
  validate(text)
}
```

因为这里的 `text` 还是当前 render 的旧快照。

### 策略二：用函数式更新

当新值依赖旧值：

```tsx
setCount((current) => current + 1)
```

尤其适合：

- 连续多次更新。
- 定时器里更新。
- 异步回调里更新。
- 不想把某个 state 写进 effect 依赖，只是为了基于旧值更新。

### 策略三：写对依赖数组

如果 effect 或 callback 使用了某个 render 内的值，通常就应该把它放进依赖：

```tsx
useEffect(() => {
  syncToServer(text)
}, [text])
```

依赖数组不是“我希望什么时候执行”的主观开关，而是“这段逻辑读取了哪些响应式值”的声明。

### 策略四：用 ref 保存最新值

当你需要稳定回调，但又要读最新值：

```tsx
const latestText = useRef(text)

useEffect(() => {
  latestText.current = text
}, [text])
```

然后在外部 callback 里读：

```tsx
console.log(latestText.current)
```

### 策略五：拆分逻辑

如果一个 effect 里混了太多职责，很容易依赖混乱。

可以把它拆开：

```tsx
useEffect(() => {
  subscribe()
  return unsubscribe
}, [])

useEffect(() => {
  syncText(text)
}, [text])
```

一个 effect 负责订阅生命周期，另一个 effect 负责响应数据变化。

## 15. 判断清单

遇到“为什么不是最新值”时，可以按这个顺序问：

1. 这个函数是哪一次 render 创建的？
2. 它是在 React 当前 UI 上自然触发，还是被保存到了 React 外部？
3. `setState` 后是不是在同一次同步流程里立刻读取了旧 state？
4. 新 state 是否依赖旧 state？如果是，是否应该用函数式更新？
5. `useEffect`、`useCallback`、`useMemo` 的依赖是否完整？
6. 这个值是否应该驱动 UI？如果应该，用 state；如果只是给外部回调读，考虑 ref。
7. ref 是在解决真实的稳定回调问题，还是只是在逃避依赖？

## 16. 和 Composer 例子的对应关系

原始问题：

```tsx
const submit = () => {
  console.log(text)
}
```

判断：

```txt
这是闭包。
它捕获某一次 render 里的 text。
text 改变后，ComposerRoot 会重新 render。
重新 render 会创建新的 submit。
新的 Provider value 会把新的 submit 传给子组件。
用户点击当前按钮时，通常调用的是最新 submit。
所以正常交互里它能拿到最新 text。
```

但这些写法会读旧值：

```tsx
setText("hello")
submit()
```

```tsx
useEffect(() => {
  window.addEventListener("keydown", submit)
}, [])
```

```tsx
const submit = useCallback(() => {
  console.log(text)
}, [])
```

## 17. 一句话总结

React 里的 state 是快照，闭包捕获快照，重新 render 会产生新闭包；普通 UI 事件通常调用新闭包，所以能读到最新 state，而异步回调、外部订阅、错误依赖和同步读取常常会调用旧闭包，所以会读到旧值。
