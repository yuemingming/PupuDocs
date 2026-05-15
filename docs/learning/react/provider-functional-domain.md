# React Provider 的功能域边界

## 1. 问题背景

在学习复合组件、Context 和 Provider 时，一个关键问题是：

> Provider 到底应该抽象到什么程度？

Vercel Labs `agent-skills` 中的 `state-lift-state.md` 提供了一个有用例子：当 `ForwardMessageComposer` 内部的状态同时被 `MessagePreview` 和 `ForwardButton` 需要时，如果状态只困在 composer 内部，就会出现 awkward 的传递方式，例如用 `useEffect` 往上同步状态，或者用 ref 在提交时偷读状态。

更自然的方式是把状态提升到一个局部 Provider 中：

```tsx
<ForwardMessageProvider>
  <Dialog>
    <ForwardMessageComposer />
    <MessagePreview />
    <DialogActions>
      <CancelButton />
      <ForwardButton />
    </DialogActions>
  </Dialog>
</ForwardMessageProvider>
```

这个例子的重点不是“遇到共享状态就用 Provider”，而是：

> 组件不一定要视觉上嵌套在一起，才属于同一个状态边界。只要它们共同参与同一个行为域，就可以被同一个 Provider 包住。

参考来源：

- https://github.com/vercel-labs/agent-skills/blob/main/skills/composition-patterns/rules/state-lift-state.md

## 2. Provider 可以按功能模块提供吗

可以，但要把“功能模块”理解成“行为域”或“功能实例”，而不是简单的文件夹模块。

Provider 合理的边界通常是：

- 一组组件共同参与同一件事。
- 这些组件需要共享同一份状态、动作、引用或提交逻辑。
- 这些组件可能在 JSX 结构上分散，但语义上属于同一个交互流程。
- 这个 Provider 的生命周期正好等于一个功能实例。

例如：

```tsx
<FormProvider>
  <FormFields />
  <ValidationSummary />
  <SubmitButton />
</FormProvider>
```

这里 Provider 表达的是“这一份表单实例”的状态边界。

```tsx
<DataTableProvider>
  <Toolbar />
  <ColumnSettings />
  <TableBody />
  <Pagination />
</DataTableProvider>
```

这里 Provider 表达的是“这一张表格实例”的状态边界。

```tsx
<ComposerProvider>
  <ComposerInput />
  <AttachmentPanel />
  <MessagePreview />
  <SendButton />
</ComposerProvider>
```

这里 Provider 表达的是“这一份 composer 实例”的状态边界。

## 3. Provider 的度在哪里

判断 Provider 是否合适，可以问一句：

> 它是在表达一个清晰的功能域，还是只是为了少传 props？

合理的 Provider 通常满足这些条件：

- 名字能说明它代表的功能域，例如 `ComposerProvider`、`FormProvider`、`DataTableProvider`。
- 里面的数据是强相关的，例如 `text`、`setText`、`submit` 都属于 composer。
- 作用域放在最近的共同祖先，不随便放到 app root。
- 使用它的组件确实分布在不同位置，普通 props 会产生明显 prop drilling。
- 共享的不只是一个临时值，而是一组协作状态和动作。

可疑的 Provider 通常有这些信号：

- 只是父子组件之间传一两个值。
- 命名很泛，例如 `AppStateProvider`、`GlobalProvider`、`CommonProvider`。
- Context 中混入很多不相关状态。
- 放得太高，只有很小一块功能真正需要它。
- 高频变化的值被塞进大 Context，导致很多消费者一起更新。
- 说不清它代表的业务或交互边界，只能说“这样拿状态方便”。

一句话判断：

> 如果这些组件是“视觉上分散，但行为上属于同一个控制器”，Provider 合理。  
> 如果只是“不想传 props”，Provider 可疑。

## 4. Provider 和复合组件的关系

复合组件本质上也是在表达一个功能域。

例如：

```tsx
<Select>
  <Select.Trigger />
  <Select.Content>
    <Select.Item value="a">A</Select.Item>
    <Select.Item value="b">B</Select.Item>
  </Select.Content>
</Select>
```

这些子组件不是随便组合的。它们共同属于 `Select` 这个交互域：

- `Trigger` 需要知道是否打开。
- `Content` 需要知道是否显示。
- `Item` 需要知道当前选中值，也需要能修改选中值。

很多复合组件内部其实就是局部 Provider：

```tsx
type SelectContextValue = {
  value: string | null
  setValue: (value: string) => void
  open: boolean
  setOpen: (open: boolean) => void
}

const SelectContext = createContext<SelectContextValue | null>(null)

function SelectRoot({ children }: { children: React.ReactNode }) {
  const [value, setValue] = useState<string | null>(null)
  const [open, setOpen] = useState(false)

  return (
    <SelectContext.Provider value={{ value, setValue, open, setOpen }}>
      {children}
    </SelectContext.Provider>
  )
}
```

所以可以这样理解：

- 复合组件是功能域的组件 API。
- Provider 是功能域的状态和行为边界。

复合组件告诉调用方：“这个功能由哪些语义零件组成。”

Provider 告诉 React：“这些语义零件共享哪一份上下文。”

## 5. 复合组件更强调结构和语义

复合组件通常不只是为了共享状态。它更重要的价值是把复杂组件的结构暴露给调用方。

对比这两种写法：

```tsx
<Composer
  showHeader
  showFormatting
  showAttachments
  submitText="发送"
/>
```

这种写法把结构决策藏在 `Composer` 内部。

复合组件写法更清楚：

```tsx
<Composer>
  <Composer.Header>回复消息</Composer.Header>
  <Composer.Input />
  <Composer.Footer>
    <Composer.Formatting />
    <Composer.Attachments />
    <Composer.Submit>发送</Composer.Submit>
  </Composer.Footer>
</Composer>
```

这里调用方直接通过 JSX 表达结构。Provider 只是帮助这些子组件共享局部状态，不是复合组件的全部目的。

## 6. Provider 和状态提升的区别

普通状态提升是把 state 提到最近共同父组件：

```tsx
function Dialog() {
  const [text, setText] = useState("")

  return (
    <>
      <ComposerInput value={text} onChange={setText} />
      <Preview text={text} />
      <SubmitButton text={text} />
    </>
  )
}
```

这种方式在组件不多、层级不深时很清楚。

Provider 版本则是把“状态提升”和“上下文传递”结合起来：

```tsx
function ComposerProvider({ children }: { children: React.ReactNode }) {
  const [text, setText] = useState("")

  function submit() {
    if (!text.trim()) return
    console.log(text)
    setText("")
  }

  return (
    <ComposerContext.Provider value={{ text, setText, submit }}>
      {children}
    </ComposerContext.Provider>
  )
}
```

它适合在这些情况出现时使用：

- 消费状态的组件分散在多个分支。
- props 需要穿过很多中间组件。
- 状态和动作是一组协作逻辑，而不是单个值。
- 调用方需要灵活组合子组件。

## 7. 不要把 Provider 误用成全局仓库

局部 Provider 和全局状态管理不是一回事。

局部 Provider：

- 服务于一个明确功能实例。
- 生命周期短，通常跟某个页面区域、dialog、form、table、composer 对齐。
- 数据强相关。
- 消费者数量有限。

全局状态：

- 跨页面或跨业务流程共享。
- 生命周期长。
- 可能需要持久化、缓存、异步同步或外部订阅。
- 通常更适合专门的状态库、数据请求库或应用级 store。

不要因为 Provider 能跨层传值，就把它当成所有状态的容器。

## 8. 判断清单

准备创建 Provider 前，可以逐项检查：

- 这个 Provider 的名字能否说出一个明确功能域？
- 它包住的是不是一个功能实例，而不是整棵应用？
- Context 里的字段是否强相关？
- 如果不用 Provider，是否真的会出现 prop drilling、ref 偷读或 effect 同步？
- 是否可以用普通 props 更清楚地解决？
- 是否可以把 Provider 放得更低？
- 是否存在高频变化值，需要拆分 Context？
- 调用方是否能通过 JSX 结构理解这个功能？

## 9. 一句话总结

Provider 可以按功能模块提供，但更准确地说，它应该按“功能实例的行为域”提供。

复合组件通常就是这个思想在组件 API 层面的表现：

- 用 JSX 子组件表达结构和语义。
- 用局部 Provider 连接同一功能域里的状态和动作。

Provider 的边界不该由“方便拿状态”决定，而应该由“这些组件是否共同参与同一个行为控制器”决定。
