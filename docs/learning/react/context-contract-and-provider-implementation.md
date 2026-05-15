# React Context 契约与 Provider 实现隔离

## 1. 来源与问题

本文总结 Vercel Labs `agent-skills` 里的两条规则：

- `state-context-interface.md`：Define Generic Context Interfaces for Dependency Injection
- `state-decouple-implementation.md`：Decouple State Management from UI

参考链接：

- https://github.com/vercel-labs/agent-skills/blob/main/skills/composition-patterns/rules/state-context-interface.md
- https://github.com/vercel-labs/agent-skills/blob/main/skills/composition-patterns/rules/state-decouple-implementation.md

这两条规则看起来很像，因为它们讲的是同一个架构方向：

> UI 不直接依赖具体状态实现，而是依赖一套稳定的 Context 契约；具体状态来源和业务动作由 Provider 注入。

但它们的侧重点不同：

- `state-context-interface` 关注“契约应该怎么设计”。
- `state-decouple-implementation` 关注“具体状态管理实现应该放在哪里”。

可以把它们合成一句话：

> 为组件体系设计一套稳定契约；UI 只消费这套契约；不同 Provider 可以实现这套契约；在某个具体使用场景里，Provider 是状态来源、动作逻辑和副作用的实现边界。

## 2. 两条规则分别解决什么问题

### 2.1 `state-context-interface`：定义 UI 依赖的契约

这条规则解决的是：

> UI 应该依赖什么？

答案是：UI 应该依赖通用的 Context 接口，而不是依赖某个具体 hook、store 或业务模块。

例如，一个 composer 可以定义这样的契约：

```tsx
type ComposerState = {
  input: string
  attachments: Attachment[]
  isSubmitting: boolean
}

type ComposerActions = {
  update: (updater: (state: ComposerState) => ComposerState) => void
  submit: () => void
}

type ComposerMeta = {
  inputRef: React.RefObject<HTMLTextAreaElement>
}

type ComposerContextValue = {
  state: ComposerState
  actions: ComposerActions
  meta: ComposerMeta
}
```

这套接口的重点不是“代码形式漂亮”，而是把 UI 需要知道的东西固定下来：

- `state`：当前数据是什么。
- `actions`：UI 可以触发什么行为。
- `meta`：共享的辅助对象，例如 ref、焦点控制、测量信息。

这样 UI 组件只需要知道：

```tsx
function ComposerInput() {
  const { state, actions, meta } = useComposerContext()

  return (
    <textarea
      ref={meta.inputRef}
      value={state.input}
      onChange={(event) =>
        actions.update((current) => ({
          ...current,
          input: event.target.value,
        }))
      }
    />
  )
}
```

`ComposerInput` 不知道自己是在评论、私信、转发、频道聊天，还是 AI prompt 输入框里。它只知道自己依赖 `ComposerContextValue`。

所以这条规则的核心是：

> 先把 UI 依赖的东西抽象成一份稳定契约。

### 2.2 `state-decouple-implementation`：把具体实现隔离到 Provider

这条规则解决的是：

> useState、Zustand、server sync、global store、业务 API 调用这些具体实现应该放在哪里？

答案是：放在 Provider 里。

反例是让 UI 组件直接知道状态实现：

```tsx
function ChannelComposer({ channelId }: { channelId: string }) {
  const state = useGlobalChannelState(channelId)
  const { updateInput, submit } = useChannelSync(channelId)

  return (
    <ComposerFrame>
      <ComposerInput
        value={state.input}
        onChange={(text) => updateInput(text)}
      />
      <ComposerSubmit onClick={submit} />
    </ComposerFrame>
  )
}
```

这个组件的问题是：它看起来像 UI，但里面已经绑定了 `channelId`、global channel state、channel sync 等具体业务实现。

更好的方式是让 Provider 知道这些实现细节：

```tsx
function ChannelComposerProvider({
  channelId,
  children,
}: {
  channelId: string
  children: React.ReactNode
}) {
  const { state, update, submit } = useGlobalChannel(channelId)
  const inputRef = useRef<HTMLTextAreaElement>(null)

  return (
    <ComposerContext.Provider
      value={{
        state,
        actions: { update, submit },
        meta: { inputRef },
      }}
    >
      {children}
    </ComposerContext.Provider>
  )
}
```

UI 组件只负责组合：

```tsx
function ChannelComposer() {
  return (
    <ComposerFrame>
      <ComposerInput />
      <ComposerSubmit />
    </ComposerFrame>
  )
}
```

所以这条规则的核心是：

> Provider 是唯一知道具体状态来源和业务动作实现的地方；UI 不知道状态来自 `useState`、Zustand、服务器同步，还是别的实现。

## 3. 两者的区别

这两条规则不是互相独立的两套思想，而是同一个模式的两个层面。

| 规则 | 关注点 | 问的问题 | 产物 |
| --- | --- | --- | --- |
| `state-context-interface` | 契约设计 | UI 应该依赖什么？ | `state/actions/meta` 这套 Context 接口 |
| `state-decouple-implementation` | 实现隔离 | 具体状态管理逻辑应该放在哪里？ | 各种实现同一契约的 Provider |

可以用这个类比记：

```txt
state-context-interface：
定义插座形状。
UI 只认这个插座。

state-decouple-implementation：
把发电机藏到 Provider 里。
UI 不关心电来自 useState、Zustand、server sync 还是 global store。
```

更工程化一点：

```txt
Context 契约：
规定 UI 可以读取哪些 state、调用哪些 actions、使用哪些 meta。

Provider 实现：
决定这些 state/actions/meta 具体从哪里来、怎么更新、提交时做什么副作用。
```

## 4. 合起来的完整心智模型

完整结构是：

```txt
业务状态实现
useState / useReducer / Zustand / server sync / global store
        ↓
Provider
把具体实现转换成统一的 ComposerContextValue
        ↓
Context 契约
state + actions + meta
        ↓
UI 组件
Composer.Input / Composer.Submit / Composer.Footer / MessagePreview
```

也可以这样理解：

```txt
一套契约
  ↓
一套 UI
  ↓
多个 Provider 实现
  ↓
多个业务场景
```

例如：

```tsx
<ForwardMessageProvider>
  <ComposerFrame>
    <ComposerInput />
    <ComposerSubmit />
  </ComposerFrame>
</ForwardMessageProvider>
```

这里 `submit` 可能是转发消息。

```tsx
<ChannelComposerProvider channelId="abc">
  <ComposerFrame>
    <ComposerInput />
    <ComposerSubmit />
  </ComposerFrame>
</ChannelComposerProvider>
```

这里 `submit` 可能是发送频道消息。

同一套 UI 可以工作，是因为它们都满足同一个 `ComposerContextValue`。

## 5. “实现来源唯一”应该怎么理解

可以说“实现来源唯一”，但要分清两个层面。

对 UI 来说，依赖入口唯一：

```tsx
const { state, actions, meta } = useComposerContext()
```

UI 不应该同时去读：

```tsx
useGlobalChannelState()
useForwardMessageState()
useDraftStore()
useServerComposer()
```

否则 UI 又重新和具体实现耦合了。

对业务来说，实现可以有多个：

```tsx
<ForwardMessageProvider />
<ChannelComposerProvider />
<CommentComposerProvider />
<DraftComposerProvider />
```

它们都可以实现同一套契约。

所以更准确的说法是：

> UI 的依赖入口唯一；Provider 的具体实现可以多种。  
> 在某个具体 Provider 子树里，当前这份 state/actions/meta 的来源由这个 Provider 统一决定。

## 6. 为什么要这样设计

这种设计带来几个直接好处。

第一，UI 更可复用。

`ComposerInput`、`ComposerSubmit` 不再绑定频道聊天，可以被评论、转发、草稿、私信等场景复用。

第二，业务实现更可替换。

今天用本地 `useState`，明天换成 Zustand 或服务器同步，只要 Provider 继续提供同一份 `ComposerContextValue`，UI 不需要改。

第三，组件职责更清楚。

UI 组件负责呈现和触发动作：

```txt
显示 state.input
输入时调用 actions.update
点击时调用 actions.submit
```

Provider 负责业务和状态实现：

```txt
state 从哪里来
update 怎么改
submit 做什么副作用
提交后是否清空
是否同步到服务器
```

第四，视觉嵌套和状态边界可以分开。

组件不一定要在 `ComposerFrame` 里面，才能共享 composer 状态。只要它在同一个 Provider 下面，就可以消费同一份上下文。

例如：

```tsx
function ForwardMessageDialog() {
  return (
    <ForwardMessageProvider>
      <Dialog>
        <ComposerFrame>
          <ComposerInput />
        </ComposerFrame>

        <MessagePreview />

        <DialogActions>
          <ForwardButton />
        </DialogActions>
      </Dialog>
    </ForwardMessageProvider>
  )
}
```

`MessagePreview` 和 `ForwardButton` 不在 composer 的视觉框里，但它们在同一个 Provider 里，因此可以读取 `state` 或调用 `actions.submit`。

## 7. 一个完整小例子

先定义契约：

```tsx
type ComposerState = {
  input: string
  isSubmitting: boolean
}

type ComposerActions = {
  updateInput: (input: string) => void
  submit: () => void
}

type ComposerMeta = {
  inputRef: React.RefObject<HTMLTextAreaElement>
}

type ComposerContextValue = {
  state: ComposerState
  actions: ComposerActions
  meta: ComposerMeta
}

const ComposerContext = createContext<ComposerContextValue | null>(null)

function useComposerContext() {
  const context = useContext(ComposerContext)

  if (!context) {
    throw new Error("Composer components must be used inside a Composer provider")
  }

  return context
}
```

UI 组件只消费契约：

```tsx
function ComposerInput() {
  const { state, actions, meta } = useComposerContext()

  return (
    <textarea
      ref={meta.inputRef}
      value={state.input}
      onChange={(event) => actions.updateInput(event.target.value)}
    />
  )
}

function ComposerSubmit() {
  const { state, actions } = useComposerContext()

  return (
    <button
      type="button"
      disabled={state.isSubmitting}
      onClick={actions.submit}
    >
      发送
    </button>
  )
}
```

评论 Provider：

```tsx
function CommentComposerProvider({
  postId,
  children,
}: {
  postId: string
  children: React.ReactNode
}) {
  const [input, setInput] = useState("")
  const [isSubmitting, setIsSubmitting] = useState(false)
  const inputRef = useRef<HTMLTextAreaElement>(null)

  async function submit() {
    if (!input.trim()) return

    setIsSubmitting(true)
    try {
      await createComment({ postId, content: input })
      setInput("")
    } finally {
      setIsSubmitting(false)
    }
  }

  return (
    <ComposerContext.Provider
      value={{
        state: { input, isSubmitting },
        actions: { updateInput: setInput, submit },
        meta: { inputRef },
      }}
    >
      {children}
    </ComposerContext.Provider>
  )
}
```

私信 Provider：

```tsx
function DirectMessageComposerProvider({
  userId,
  children,
}: {
  userId: string
  children: React.ReactNode
}) {
  const draft = useDirectMessageDraft(userId)
  const inputRef = useRef<HTMLTextAreaElement>(null)

  return (
    <ComposerContext.Provider
      value={{
        state: {
          input: draft.text,
          isSubmitting: draft.isSending,
        },
        actions: {
          updateInput: draft.updateText,
          submit: draft.send,
        },
        meta: { inputRef },
      }}
    >
      {children}
    </ComposerContext.Provider>
  )
}
```

同一套 UI：

```tsx
function ComposerUI() {
  return (
    <div>
      <ComposerInput />
      <ComposerSubmit />
    </div>
  )
}
```

用于评论：

```tsx
<CommentComposerProvider postId="post-1">
  <ComposerUI />
</CommentComposerProvider>
```

用于私信：

```tsx
<DirectMessageComposerProvider userId="user-1">
  <ComposerUI />
</DirectMessageComposerProvider>
```

这就是“换 Provider，不换 UI”。

## 8. 判断一个组件有没有做到解耦

可以检查这些问题：

- UI 组件里是否直接调用了具体业务 hook，例如 `useChannelComposerState()`？
- UI 组件是否知道 `channelId`、`postId`、`userId` 这类业务身份？
- UI 组件是否直接知道 Zustand、server sync、global store 等状态来源？
- UI 组件是否只是读取 `state`、调用 `actions`、使用 `meta`？
- Provider 是否是唯一组装具体状态来源、动作和副作用的地方？
- 换一个 Provider 时，UI 是否可以不改？
- 新增一个业务场景时，是新增 Provider，还是要去改 UI 组件内部？

如果答案是“新增场景只需要新增 Provider”，通常说明这个方向是对的。

## 9. 什么时候不需要这样做

这个模式适合有复用价值、状态和动作成组出现、业务实现可能变化的组件体系。

不需要强行使用的情况：

- 只是父子组件之间传一两个简单 props。
- 这个 UI 只会服务一个非常具体的业务场景。
- 抽象契约比原问题更复杂。
- 状态没有跨多个子组件共享。
- Provider 只是为了“少传 props”，但说不清具体行为域。

不要为了模式而模式。判断标准是：

> 抽象之后，UI 是否更稳定？业务实现是否更容易替换？组件边界是否更清楚？

如果答案是否定的，就先用普通 props。

## 10. 一句话总结

这两条规则可以合并成一个组件设计原则：

> 先为组件体系设计一套稳定的 Context 契约，再让 UI 只消费这套契约；具体状态来源、提交逻辑和副作用都收进 Provider。这样同一套 UI 可以适配多种业务实现，而 UI 本身不需要知道实现来自哪里。

更短的记忆句：

> UI 消费契约，Provider 实现契约。  
> UI 的依赖入口唯一，Provider 的实现可以多种。  
> 换 Provider，不换 UI。
