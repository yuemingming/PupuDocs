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
