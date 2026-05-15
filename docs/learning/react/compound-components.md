# React 复合组件练习：Compound Components

## 1. 先建立心智模型

复合组件不是“一个组件有很多 props”，而是“一组组件共同表达一个整体”。

普通写法常常像这样：

```tsx
<Composer
  showHeader
  showFooter
  showFormatting
  showAttachments
  isEditing
  isThread
/>
```

这会让 `Composer` 变成一个很大的组件。它内部要判断很多开关，调用方也要猜哪些组合是合法的。

复合组件写法更像这样：

```tsx
<Composer>
  <Composer.Header />
  <Composer.Input />
  <Composer.Footer>
    <Composer.Formatting />
    <Composer.Submit />
  </Composer.Footer>
</Composer>
```

这里的差别是：调用方直接组合需要的结构，组件内部不需要靠大量 boolean 决定“要不要渲染某块”。

## 2. 什么时候需要 Context

复合组件里的子组件经常需要共享同一份状态。例如：

- `Tabs.List` 需要知道当前选中的 tab。
- `Tabs.Trigger` 点击时要切换 active tab。
- `Tabs.Panel` 需要知道自己是否显示。

如果不用 Context，就要一层层传 props：

```tsx
<Tabs activeValue={activeValue} onChange={setActiveValue}>
  <TabsList activeValue={activeValue} onChange={setActiveValue}>
    <TabsTrigger activeValue={activeValue} onChange={setActiveValue} value="preview" />
  </TabsList>
</Tabs>
```

这就是 prop drilling。

复合组件里使用 Context 的重点是：Context 只在这组组件内部使用，不是拿来做全局状态。

## 3. 判断边界

适合用普通 props：

- 状态简单。
- 组件没有很多可插拔区域。
- 调用方式一眼能看懂。

适合用枚举 props：

```tsx
<Button variant="primary" size="sm" />
```

- 多个状态互斥。
- 你希望显式列出合法类型。

适合用复合组件：

- 组件由多个区域组成。
- 调用方需要自由选择子区域。
- 使用 boolean 或 render props 后组件开始变胖。
- 子组件之间需要共享同一份局部状态。

## 4. 反例：布尔属性堆出来的组件

```tsx
type ComposerProps = {
  showHeader?: boolean
  showFooter?: boolean
  showFormatting?: boolean
  showAttachments?: boolean
  isEditing?: boolean
  isThread?: boolean
}

function Composer(props: ComposerProps) {
  return (
    <form>
      {props.showHeader && <Header />}
      <Input />
      {props.showAttachments && <Attachments />}
      {props.showFooter && (
        <Footer>
          {props.showFormatting && <Formatting />}
          {props.isEditing ? <SaveButton /> : <SendButton />}
        </Footer>
      )}
    </form>
  )
}
```

这里的问题：

- `Composer` 内部藏了很多结构决策。
- 调用方看 props，不容易知道最终结构。
- boolean 越多，组合越多。
- `isEditing`、`isThread` 这类属性开始像是在定义组件类型。

## 5. 练习一：Tabs

目标 API：

```tsx
<Tabs defaultValue="preview">
  <Tabs.List>
    <Tabs.Trigger value="preview">Preview</Tabs.Trigger>
    <Tabs.Trigger value="code">Code</Tabs.Trigger>
  </Tabs.List>

  <Tabs.Panel value="preview">这里显示预览内容</Tabs.Panel>
  <Tabs.Panel value="code">这里显示代码内容</Tabs.Panel>
</Tabs>
```

你要实现的能力：

- `Tabs` 保存当前 active value。
- `Tabs.Trigger` 点击后切换 active value。
- `Tabs.Panel` 只显示和 active value 匹配的内容。
- `Tabs.List` 只是结构容器，不需要知道状态。

先自己补这个版本：

```tsx
import React, { createContext, useContext, useState } from "react"

type TabsContextValue = {
  value: string
  setValue: (value: string) => void
}

const TabsContext = createContext<TabsContextValue | null>(null)

function useTabsContext() {
  const context = useContext(TabsContext)
  if (!context) {
    throw new Error("Tabs components must be used inside <Tabs>")
  }
  return context
}

function TabsRoot({
  defaultValue,
  children,
}: {
  defaultValue: string
  children: React.ReactNode
}) {
  // TODO: 用 useState 保存当前 value
  const [value, setValue] = useState(defaultValue)
  // TODO: 用 TabsContext.Provider 包住 children
  return (<TabsContext.Provider value={{value,setValue}}>
    {children}
  </TabsContext.Provider>)
}

function TabsList({ children }: { children: React.ReactNode }) {
  return <div role="tablist">{children}</div>
}

function TabsTrigger({
  value,
  children,
}: {
  value: string
  children: React.ReactNode
}) {
  // TODO: 从 context 拿到当前 value 和 setValue
  const [nowVal,setNowVal] = useTabsContext()
   // TODO: 判断自己是否 active
   const active = nowVal == value
  // TODO: 点击时 setValue(value)
  return <div onClick={()=>setNowVal(value)}></div>
}

function TabsPanel({
  value,
  children,
}: {
  value: string
  children: React.ReactNode
}) {
  // TODO: 从 context 拿到当前 value
  const [nowVal,setNowVal] = useTabsContext()
  // TODO: 如果不匹配，返回 null
  return nowVal == value && (
    <div>{children}</div>
  )
}

export const Tabs = Object.assign(TabsRoot, {
  List: TabsList,
  Trigger: TabsTrigger,
  Panel: TabsPanel,
})
```

对照版本：

```tsx
function TabsRoot({
  defaultValue,
  children,
}: {
  defaultValue: string
  children: React.ReactNode
}) {
  const [value, setValue] = useState(defaultValue)

  return (
    <TabsContext.Provider value={{ value, setValue }}>
      {children}
    </TabsContext.Provider>
  )
}

function TabsTrigger({
  value,
  children,
}: {
  value: string
  children: React.ReactNode
}) {
  const tabs = useTabsContext()
  const isActive = tabs.value === value

  return (
    <button
      type="button"
      role="tab"
      aria-selected={isActive}
      onClick={() => tabs.setValue(value)}
    >
      {children}
    </button>
  )
}

function TabsPanel({
  value,
  children,
}: {
  value: string
  children: React.ReactNode
}) {
  const tabs = useTabsContext()

  if (tabs.value !== value) {
    return null
  }

  return <div role="tabpanel">{children}</div>
}
```

理解点：

- `Tabs.Trigger` 和 `Tabs.Panel` 没有从外面接收 `activeValue`。
- 它们通过 `TabsContext` 共享 `TabsRoot` 的局部状态。
- 调用方通过结构表达要几个 tab，而不是传 `showCodeTab`、`showPreviewTab`。

## 6. 练习二：Accordion

目标 API：

```tsx
<Accordion defaultValue="intro">
  <Accordion.Item value="intro">
    <Accordion.Header>介绍</Accordion.Header>
    <Accordion.Content>这里是介绍内容</Accordion.Content>
  </Accordion.Item>

  <Accordion.Item value="details">
    <Accordion.Header>细节</Accordion.Header>
    <Accordion.Content>这里是细节内容</Accordion.Content>
  </Accordion.Item>
</Accordion>
```

这里比 Tabs 多一个点：`Header` 和 `Content` 都需要知道自己属于哪个 `Item`。

可以用两个 Context：

- `AccordionContext`：保存当前打开的是哪个 item。
- `AccordionItemContext`：保存当前 item 的 value。

练习模板：

```tsx
type AccordionContextValue = {
  openValue: string | null
  setOpenValue: (value: string | null) => void
}

type AccordionItemContextValue = {
  value: string
}

const AccordionContext = createContext<AccordionContextValue | null>(null)
const AccordionItemContext = createContext<AccordionItemContextValue | null>(null)

function AccordionRoot({
  defaultValue,
  children,
}: {
  defaultValue?: string
  children: React.ReactNode
}) {
  // TODO
  return null
}

function AccordionItem({
  value,
  children,
}: {
  value: string
  children: React.ReactNode
}) {
  // TODO: 用 AccordionItemContext.Provider 提供 value
  return null
}

function AccordionHeader({ children }: { children: React.ReactNode }) {
  // TODO: 读取两个 context
  // TODO: 点击时打开或关闭当前 item
  return null
}

function AccordionContent({ children }: { children: React.ReactNode }) {
  // TODO: 如果当前 item 没打开，返回 null
  return null
}
```

理解点：

- `Accordion.Header` 不需要 `value` prop，因为它能从 `Accordion.Item` 的局部 Context 得到。
- 这种结构让调用方写出来的 JSX 很接近 UI 结构。
- Provider 是局部的：`AccordionItemContext` 只服务于一个 item 内部。

## 7. 练习三：Composer

目标 API：

```tsx
<Composer initialText="">
  <Composer.Frame>
    <Composer.Header>回复这条消息</Composer.Header>
    <Composer.Input />
    <Composer.Footer>
      <Composer.Formatting />
      <Composer.Submit>发送</Composer.Submit>
    </Composer.Footer>
  </Composer.Frame>
</Composer>
```

你要避免的写法：

```tsx
<Composer
  showHeader
  showFooter
  showFormatting
  submitText="发送"
  headerText="回复这条消息"
/>
```

复合组件版本里：

- `Composer` 管理输入框状态。
- `Composer.Input` 读取 text 并更新 text。
- `Composer.Submit` 读取 text 并提交。
- `Composer.Header`、`Composer.Footer`、`Composer.Formatting` 只是结构组件。

练习模板：

```tsx
type ComposerContextValue = {
  text: string
  setText: (text: string) => void
  submit: () => void
}

const ComposerContext = createContext<ComposerContextValue | null>(null)

function useComposerContext() {
  const context = useContext(ComposerContext)
  if (!context) {
    throw new Error("Composer components must be used inside <Composer>")
  }
  return context
}

function ComposerRoot({
  initialText,
  children,
}: {
  initialText?: string
  children: React.ReactNode
}) {
  // TODO: 管理 text
  // TODO: 实现 submit
  // TODO: 提供 context
  return null
}

function ComposerFrame({ children }: { children: React.ReactNode }) {
  return <form>{children}</form>
}

function ComposerHeader({ children }: { children: React.ReactNode }) {
  return <div>{children}</div>
}

function ComposerInput() {
  // TODO: 从 context 读取 text 和 setText
  return null
}

function ComposerFooter({ children }: { children: React.ReactNode }) {
  return <div>{children}</div>
}

function ComposerFormatting() {
  return (
    <div>
      <button type="button">Bold</button>
      <button type="button">Italic</button>
    </div>
  )
}

function ComposerSubmit({ children }: { children: React.ReactNode }) {
  // TODO: 从 context 读取 submit
  return null
}

export const Composer = Object.assign(ComposerRoot, {
  Frame: ComposerFrame,
  Header: ComposerHeader,
  Input: ComposerInput,
  Footer: ComposerFooter,
  Formatting: ComposerFormatting,
  Submit: ComposerSubmit,
})
```

对照思路：

```tsx
function ComposerRoot({
  initialText = "",
  children,
}: {
  initialText?: string
  children: React.ReactNode
}) {
  const [text, setText] = useState(initialText)

  function submit() {
    if (!text.trim()) {
      return
    }

    console.log("submit:", text)
    setText("")
  }

  return (
    <ComposerContext.Provider value={{ text, setText, submit }}>
      {children}
    </ComposerContext.Provider>
  )
}

function ComposerInput() {
  const { text, setText } = useComposerContext()

  return (
    <textarea
      value={text}
      onChange={(event) => setText(event.target.value)}
    />
  )
}

function ComposerSubmit({ children }: { children: React.ReactNode }) {
  const { submit } = useComposerContext()

  return (
    <button type="button" onClick={submit}>
      {children}
    </button>
  )
}
```

理解点：

- `Composer` 不再需要 `showFormatting`，因为调用方想要就写 `<Composer.Formatting />`。
- `Composer` 不再需要 `renderFooter`，因为调用方可以直接组合 `<Composer.Footer>` 的 children。
- `Composer.Input` 和 `Composer.Submit` 共享同一份 text 状态，所以适合用局部 Context。

## 8. 自检问题

实现完每个练习后，问自己这些问题：

- 调用方能不能只看 JSX 就知道 UI 结构？
- 子组件是不是只依赖所属父组件的局部 Context？
- 有没有把全局业务状态塞进这个 Context？
- 有没有用多个 boolean 暗示互斥类型？
- 如果增加一个区域，是不是可以新增子组件，而不是新增 `showXxx`？

## 9. 一句话总结

复合组件的目标不是“多用 Context”，而是让复杂组件从“内部隐藏分支”变成“外部显式组合”。

## 10. boolean、枚举和组件类型

boolean prop 本身不是问题，问题是用多个 boolean 隐式表达互斥类型或复杂模式。

通常可以接受的 boolean：

- `disabled`
- `checked`
- `open`
- `required`

这些状态比较独立，语义也清楚。

需要警惕的 boolean：

- `isThread`
- `isDMThread`
- `isEditing`
- `showFormatting`
- `showAttachments`

这些字段往往不只是“开或关”，而是在决定组件是哪一种模式、渲染哪套结构、走哪条行为路径。多个 boolean 放在一起时，组件会出现组合爆炸。例如 3 个 boolean 有 8 种组合，5 个 boolean 有 32 种组合，其中很多组合可能无效、互斥或根本没有被设计过。

更好的做法通常是：

```tsx
<Composer mode="editing" />
```

或者直接拆成更明确的结构：

```tsx
<Composer>
  <Composer.Input />
  <Composer.Footer>
    <Composer.Formatting />
    <Composer.Submit />
  </Composer.Footer>
</Composer>
```

判断标准：

- 如果状态互斥，优先考虑枚举。
- 如果结构可组合，优先考虑复合组件。
- 如果不同模式共享很少，优先拆分组件。
- 如果一个 `mode` 开始承载太多不相关含义，也应该继续拆分。

## 11. Context 和 useState 的职责

`useState` 负责创建和更新状态，Context 负责把状态传给下面的组件。两者经常一起出现，但职责不同。

在 Accordion 里：

- `AccordionRoot` 用 `useState` 保存当前打开的 item。
- `AccordionContext.Provider` 把 `openValue` 和 `setOpenValue` 传给子组件。
- `AccordionItemContext.Provider` 告诉 `Header` 和 `Content` 当前 item 的 `value`。

心智模型：

- `AccordionRoot` 管“当前打开谁”。
- `AccordionItem` 管“我是谁”。
- `AccordionHeader` 管“点击后切换谁”。
- `AccordionContent` 管“我是否应该显示”。

示例：

```tsx
function AccordionRoot({
  defaultValue,
  children,
}: {
  defaultValue?: string
  children: React.ReactNode
}) {
  const [openValue, setOpenValue] = useState(defaultValue ?? null)

  return (
    <AccordionContext.Provider value={{ openValue, setOpenValue }}>
      {children}
    </AccordionContext.Provider>
  )
}
```

Context 的合理边界：

- 它是局部的。
- 它只服务于一组强相关的复合组件。
- 它减少了 prop drilling。
- 它没有变成跨应用的隐式全局依赖。

## 12. 解构方式取决于返回值形状

数组解构用于数组或元组：

```tsx
const [value, setValue] = useState(defaultValue)
```

对象解构用于对象：

```tsx
const { value, setValue } = useTabsContext()
```

Context value 通常更适合对象，因为它表达的是一组有名字的共享数据，字段顺序不重要，也方便以后增加字段。

如果 `useTabsContext()` 返回：

```tsx
{
  value,
  setValue,
}
```

就应该写：

```tsx
const { value, setValue } = useTabsContext()
```

而不是：

```tsx
const [value, setValue] = useTabsContext()
```

## 13. React 组件更新来源

常见会触发组件更新的来源：

- 调用 `useState` 返回的 set 函数。
- 调用 `useReducer` 返回的 `dispatch`。
- 父组件重新渲染。
- 组件消费的 Context value 变化。
- 外部 store 或订阅数据变化。

更准确地说，props 变化通常不是独立源头，而是父组件重新渲染后传给子组件的新输入。普通子组件默认会随父组件重新渲染；`React.memo` 这类优化才会比较 props 来决定是否跳过。

在 Accordion 练习里，核心链路是：

```txt
setOpenValue(...)
-> AccordionRoot 重新渲染
-> AccordionContext.Provider value 更新
-> Header 和 Content 通过 useContext 读到新值
-> 对应子组件重新渲染
```

Context 更像传递通道。它能让消费组件感知 Provider 的新 value，但通常不是状态变化的源头。

## 14. React.memo 和 React Compiler

默认情况下，父组件重新渲染时，普通子组件也会重新渲染，即使传给子组件的 props 值没有改变。

`React.memo` 的作用是在父组件重渲染时比较子组件的新旧 props；如果 props 没变，通常可以跳过子组件重新渲染。它是性能优化，不是语义保证。

关于 React 19 需要区分：

- 不能说“React 19 默认所有组件都是 memo”。
- React 19 runtime 中，普通组件仍然默认随父组件重新渲染。
- 如果项目启用了 React Compiler，Compiler 会自动应用类似 `React.memo` 的优化，减少手写 `memo`、`useMemo`、`useCallback` 的需要。
