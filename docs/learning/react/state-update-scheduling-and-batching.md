# React state 更新、调度与 batching

## 1. 这篇文档解决什么问题

这篇文档从 `hook-chain-and-use-api.md` 中拆出，专门整理 React state 更新和调度相关的问题：

- `setState` 是不是马上计算新 state？
- `setState` 是不是只是把组件推进任务队列？
- 同值更新会不会重新渲染？
- 同值跳过发生在调度前，还是调度后？
- React 18 batching 是怎么做到的？
- React 18 以前有没有 batching？
- React Compiler 和调度、batching 是不是同一层优化？

参考来源：

- React State as a Snapshot：https://react.dev/learn/state-as-a-snapshot
- React Queueing a Series of State Updates：https://react.dev/learn/queueing-a-series-of-state-updates
- React `useState` 文档：https://react.dev/reference/react/useState
- React 18 automatic batching：https://react.dev/blog/2022/03/08/react-18-upgrade-guide#automatic-batching

## 2. 核心心智模型

先给总模型：

```txt
当前 render:
  state 是快照。
  setState 提交更新请求。
  当前函数里的 state 变量不会原地变化。

更新处理:
  React 把更新记录到对应 fiber/hook 的更新队列。
  React 根据优先级和 batching 边界安排渲染工作。

下一次 render:
  React 按 Hook slot 找到对应 state。
  React 处理这个 state 的更新队列。
  useState 返回处理后的新 state。
```

所以：

```txt
setState 不是“马上改掉当前变量”。
setState 是“提交一次状态更新请求”。
```

## 3. setState 是马上计算新值，还是推进更新队列

这要分两种写法。

### 3.1 传普通值

```tsx
function Counter() {
  const [count, setCount] = useState(0)

  function handleClick() {
    setCount(count + 1)
    console.log(count)
  }
}
```

这里的 `count + 1` 是普通 JavaScript 表达式。调用 `setCount(count + 1)` 之前，JavaScript 会先在当前 render 的快照里计算出这个值。

如果当前 render 的 `count` 是 `0`，那么这行代码等价于：

```tsx
setCount(1)
```

React 接收到的不是“以后帮我算 `count + 1`”，而是“把这个 state 替换成 `1`”这条更新。

流程是：

```txt
setCount(count + 1)
  -> count + 1 在当前事件处理函数里先算出结果
  -> React 把“替换成这个结果”的更新放进队列
  -> 当前 render 里的 count 仍然不变
  -> 事件处理函数结束后，React 处理队列并触发下一次 render
  -> 下一次 render 的 useState 返回处理后的新 count
```

### 3.2 传 updater function

```tsx
function Counter() {
  const [count, setCount] = useState(0)

  function handleClick() {
    setCount((current) => current + 1)
    setCount((current) => current + 1)
  }
}
```

这里传进去的是函数。React 会把这个函数放进更新队列，在处理队列时依次调用。

如果上一次 state 是 `0`：

```txt
第 1 个 updater: current = 0 -> 返回 1
第 2 个 updater: current = 1 -> 返回 2
最终 state = 2
```

所以：

```txt
setCount(nextValue)
  -> nextValue 通常已经在当前 render/事件里算好了
  -> React 队列里记录“替换成 nextValue”

setCount(current => next)
  -> updater 函数本身进入队列
  -> React 在处理更新队列时，用前一个 state 依次调用 updater
```

这就是为什么：

```tsx
setCount(count + 1)
setCount(count + 1)
```

通常只会基于同一个旧快照得到同一个结果；而：

```tsx
setCount((current) => current + 1)
setCount((current) => current + 1)
```

可以连续累加。

## 4. 只要调用 setState，就一定重新渲染吗

不一定。

对函数组件的 `useState` / `useReducer` 来说：

```txt
如果最终计算出的新 state 和当前 state 用 Object.is 比较相同，
React 会跳过重新渲染该组件和它的子组件。
```

但有一个细节：

```txt
React 在某些情况下可能仍然调用你的组件函数来确认可以跳过。
这不应该影响你的代码，因为 render 必须是纯的。
```

官方 `useState` 文档里的规则是：如果你提供的新值和当前 state 用 `Object.is` 比较相同，React 会跳过重新渲染组件及其子组件。

## 5. 函数组件：同值更新通常会被跳过

```tsx
function Counter() {
  const [count, setCount] = useState(0)

  function handleClick() {
    setCount(0)
  }

  return <button onClick={handleClick}>{count}</button>
}
```

如果当前 `count` 已经是 `0`，再调用：

```tsx
setCount(0)
```

React 会发现：

```txt
Object.is(0, 0) -> true
```

于是这次更新没有实际 state 变化，React 可以跳过重新渲染该组件和子组件。

函数式更新也一样：

```tsx
setCount((current) => current)
```

如果 updater 返回的结果和当前 state 相同，也可以被跳过。

## 6. 同值跳过是在加入调度队列前，还是调度后

这个问题要分“公开心智模型”和“内部优化”。

公开心智模型可以这样记：

```txt
调用 setState
  -> 提交一次更新请求
  -> React 最终会计算 next state
  -> 如果 next state 和 current state 用 Object.is 比较相同
  -> React 可以跳过重新渲染组件和子组件
```

但实现上，React 不一定非要等到一次完整 render 才知道结果。

在一些简单情况里，React 可以做 eager bailout：

```txt
当前没有复杂的待处理更新
React 能立刻根据当前 state 和这次 action 算出 eager state
Object.is(eagerState, currentState) 为 true
  -> React 可以不调度一次新的 render
```

例如当前 `count` 已经是 `0`：

```tsx
setCount(0)
```

React 很容易知道这次更新不会改变 state，因此可能在 dispatch 阶段就提前跳过。

但如果情况更复杂，例如已经有 pending updates、不同优先级更新、批处理中的多次更新，React 可能需要先把更新放进队列，等处理队列时再算最终 state。

例如：

```tsx
setCount((current) => current + 1)
setCount((current) => current - 1)
```

单看每个 updater 都会变化，但最终结果可能回到原值。React 需要按顺序处理更新队列，才能知道最后 state 是否和之前相同。

所以更准确的说法是：

```txt
有时：
  React 在 dispatch setState 时就能提前算出 same value，
  因而不调度新的 render。

有时：
  更新已经进入队列并参与调度，
  React 在处理更新队列后发现最终 state 没变，
  再跳过提交子树更新或后续工作。
```

稳定语义是：

```txt
你可以依赖：
  同值 state 更新不会产生真实 UI 变化。
  render 必须保持纯净，因为 React 可能调用、丢弃、跳过或复用结果。

不要依赖：
  某次同值 setState 一定没有入队。
  某次同值 setState 一定不会调用组件函数。
```

## 7. 对象和数组看引用，不看内容

React 用 `Object.is` 判断 state 是否相同，不做深比较。

```tsx
const [user, setUser] = useState({ name: "Pupu" })

setUser({ name: "Pupu" })
```

虽然内容看起来一样，但这是一个新对象：

```txt
Object.is({ name: "Pupu" }, { name: "Pupu" }) -> false
```

所以 React 会认为 state 变了。

如果你这样写：

```tsx
setUser(user)
```

传入的是同一个对象引用：

```txt
Object.is(user, user) -> true
```

React 可以跳过。

但是不要为了跳过更新去 mutation 原对象：

```tsx
user.name = "New Name"
setUser(user)
```

这会让 React 看到“引用没变”，从而可能不更新 UI。正确做法是把 state 当作只读值，变化时创建新对象：

```tsx
setUser({
  ...user,
  name: "New Name",
})
```

## 8. class component 的情况不同

传统 class component 的行为和函数组件不同。

```tsx
class Counter extends Component {
  state = { count: 0 }

  handleClick = () => {
    this.setState({ count: 0 })
  }

  render() {
    return <button onClick={this.handleClick}>{this.state.count}</button>
  }
}
```

普通 `Component` 默认不会像 `useState` 那样用 `Object.is` 自动跳过同值 state 更新。默认行为更接近：

```txt
收到新的 props 或 state 更新
-> shouldComponentUpdate 默认返回 true
-> render
```

class component 如果想跳过无意义 render，通常依赖：

```txt
shouldComponentUpdate
PureComponent
React.memo 对函数组件的类似能力
```

`PureComponent` 会对 props 和 state 做浅比较，来跳过相同输入下的 re-render。

## 9. React 18 batching 是什么

batching 批的是“多次 state 更新导致的渲染工作”，不是把多个 state 变量合成一个 state。

例如：

```tsx
function handleClick() {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
}
```

如果没有 batching，可能是：

```txt
setCount
  -> render 一次

setFlag
  -> 再 render 一次
```

有 batching 后，React 可以先收集这些更新：

```txt
setCount
  -> 记录 count 的更新

setFlag
  -> 记录 flag 的更新

事件处理函数结束
  -> React 统一处理这些更新
  -> render 一次
```

所以 batching 的效果是：

```txt
多次更新
  -> 少量 render
  -> 通常一次提交 DOM/native 更新
```

## 10. React 18 以前有没有 batching

有。

React 17 及更早版本里，React 会在自己管理的事件处理函数中 batching：

```tsx
function handleClick() {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
}
```

这个 `handleClick` 如果是 React 的 `onClick`，通常会被批处理成一次 render。

但 React 18 以前，下面这些场景默认不会全部自动 batching：

```tsx
setTimeout(() => {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
}, 1000)
```

```tsx
fetchSomething().then(() => {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
})
```

```tsx
element.addEventListener("click", () => {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
})
```

这些更新发生在 React 原本的事件边界之外。React 17 及更早版本默认可能会渲染两次。

## 11. React 18 改了什么

React 18 使用 `createRoot` 后，automatic batching 覆盖更广：

```tsx
setTimeout(() => {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
}, 1000)
```

```tsx
fetchSomething().then(() => {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
})
```

```tsx
element.addEventListener("click", () => {
  setCount((count) => count + 1)
  setFlag((flag) => !flag)
})
```

这些也会像 React event 一样被批处理，通常只触发一次 render。

官方 React 18 upgrade guide 的表述是：React 18 使用 `createRoot` 后，所有更新都会自动 batching，不管它们来自哪里；timeouts、promises、native event handlers 或其他事件里的更新，会像 React events 里的更新一样被 batching。

## 12. 是不是 React 18 才创建了调度队列

不是。

React 在更早版本里就有更新队列、Fiber、调度和 batching。React 18 的关键不是“第一次有队列”，而是：

```txt
React 18 的 concurrent root / createRoot 让 React 可以用统一的方式管理更多来源的更新。
自动 batching 的边界从 React 管理的事件处理函数扩展到更多异步和原生事件来源。
```

所以，不要理解成：

```txt
React 17:
  没有更新队列

React 18:
  新增更新队列
```

更准确是：

```txt
React 17:
  有更新队列，也有 batching。
  但默认 batching 主要发生在 React event handler 内。

React 18:
  仍然有更新队列和调度。
  使用 createRoot 后，自动 batching 覆盖 React event、Promise、timeout、native event 等更多来源。
```

## 13. 一次同步产生的任务都会放到队列中吗

可以这样粗略理解，但要稍微精确一点：

```txt
每次 setState 都会创建一次更新。
这个更新会进入对应 fiber/hook 的更新队列。
React 给更新分配优先级，并安排根节点上的渲染工作。
batching 让同一批边界内的多个更新先累积起来，再统一 render。
```

但“同一批边界”不等于所有时间上相近的代码都永远合并。React 还会考虑：

- 更新优先级，例如用户输入通常比低优先级 transition 更急。
- 是否跨越了必须立即更新 DOM 的边界。
- 是否显式使用了 `flushSync`。
- 不同 root 之间的更新边界。

比如：

```tsx
import { flushSync } from "react-dom"

flushSync(() => {
  setCount((count) => count + 1)
})

// 这里 DOM 已经被强制更新
```

`flushSync` 会强制 React 更早刷新，打破默认 batching。

## 14. batching 和 state 快照的关系

batching 不会让当前 render 里的 state 变量立刻变化。

```tsx
function handleClick() {
  setCount(count + 1)
  setCount(count + 1)
}
```

如果当前 render 的 `count` 是 `0`，这两句都等价于：

```tsx
setCount(1)
setCount(1)
```

batching 只是让 React 把它们放在同一批里处理；它不会把第二句里的 `count` 变成 `1`。

如果要连续基于前一个结果更新，仍然要用 updater function：

```tsx
function handleClick() {
  setCount((count) => count + 1)
  setCount((count) => count + 1)
}
```

这里 batching 会把两个 updater 放进同一批更新中，然后 React 在下一次 render 处理队列：

```txt
0 -> 1 -> 2
```

## 15. React Compiler 和调度、batching 的关系

这几个优化容易混在一起：

```txt
useState 同值跳过：
  关注“这次 state 结果是否真的变了”。

React 18 automatic batching：
  关注“多个 setState 是否可以合并到一次 render 里处理”。

React 19 Compiler：
  关注“父组件更新后，哪些子组件、JSX、中间值或计算结果可以复用”。
```

所以：

```txt
setState 同值跳过不是 React Compiler 的主要工作。
batching 也不是 React Compiler 的主要工作。
React Compiler 主要优化的是重复计算和级联 re-render。
```

例子：

```tsx
function Parent() {
  const [count, setCount] = useState(0)

  return (
    <>
      <button onClick={() => setCount(count + 1)}>Add</button>
      <ExpensiveChild label="static" />
    </>
  )
}
```

如果 `count` 真的变了，`Parent` 需要重新 render。  
但 `ExpensiveChild` 的输入没有变：

```txt
没有 memo / Compiler：
  普通子组件通常会跟着父组件 render。

React.memo：
  如果 props 浅比较没变，可以跳过 ExpensiveChild。

React Compiler：
  如果能证明 ExpensiveChild 的输入没变，可以自动复用相关 JSX 或结果。
```

## 16. 最终记忆句

```txt
setState:
  提交更新请求，不是立刻改当前 render 的变量。

setState(nextValue):
  nextValue 通常在当前事件里已经算好。

setState(current => next):
  updater 函数进入队列，在处理队列时按顺序计算。

同值更新:
  函数组件 useState/useReducer 会用 Object.is 判断最终 state。
  没变则可以跳过组件和子组件 re-render。

对象/数组:
  看引用，不看深层内容。

class Component:
  默认不靠同值 Object.is 自动跳过，通常需要 shouldComponentUpdate 或 PureComponent。

batching:
  把同一批里的多个更新请求合并处理，减少 render 次数。

React 18 + createRoot:
  automatic batching 扩展到 timeout、Promise、native event handler 等更多来源。

React Compiler:
  优化重复计算和级联 re-render，不是 setState 调度队列本身。
```
