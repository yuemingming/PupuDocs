# PupuDocs 知识图谱

这里记录 PupuDocs 中长期知识的主题、文件和关系。图谱用于帮助未来对话快速判断：某个问题属于哪个领域、应读取哪些文件、是否已经形成规则或决策。

## 核心节点

- PupuDocs：用户的个人探索项目，用于沉淀长期规则、偏好、判断标准和重要决策。
- 每日随记：`docs/temp/YYYY-M-D.md`，承接当天探索讨论和临时上下文。
- 长期规则：`notes/rules.md`，保存可复用、可执行的协作和判断规则。
- 重要决策：`notes/decisions.md`，保存已经确认的方向选择。
- 过程记录：`notes/conversation-log.md`，保存尚未沉淀成规则的上下文。
- 技术学习材料：`docs/learning/<topic>/`，保存按主题整理的学习内容。
- AI / Codex：`docs/AI/Codex/`，保存 Codex 协作、agent skill、个人知识管理工作流相关内容。

## 主题关系

```mermaid
graph LR
  PupuDocs["PupuDocs 个人探索项目"]
  Memory["长期记忆与规则库"]
  Temp["每日随记 docs/temp/"]
  Rules["稳定规则 notes/rules.md"]
  Decisions["重要决策 notes/decisions.md"]
  Log["过程上下文 notes/conversation-log.md"]
  Skill["pupu-daily-notes skill"]
  AITheme["AI / Codex / 个人知识管理"]
  React["React"]
  Compound["复合组件"]
  BooleanProps["boolean props"]
  LocalContext["局部 Context"]
  ProviderDomain["Provider 功能域边界"]
  ContextContract["Context 契约"]
  State["useState"]
  StateSnapshot["state 快照"]
  Closure["闭包"]
  StaleClosure["旧闭包 / 旧值问题"]
  Ref["useRef"]
  HookChain["Hook 链"]
  UseAPI["React 19 use()"]
  Scheduling["state 更新调度"]
  Batching["automatic batching"]
  RenderChain["组件更新链路"]
  Memo["React.memo"]
  Compiler["React Compiler"]
  AgentSkills["agent-skills"]
  Composition["composition patterns"]

  PupuDocs --> Memory
  Memory --> Temp
  Memory --> Rules
  Memory --> Decisions
  Memory --> Log
  PupuDocs --> Skill
  Skill --> Temp
  Skill --> Rules
  Skill --> Decisions
  Temp --> Rules
  Temp --> Decisions
  Temp --> React
  Temp --> AITheme
  AITheme --> PupuDocs
  AITheme --> Skill
  AITheme --> AgentSkills
  AgentSkills --> Composition
  React --> Compound
  Compound --> BooleanProps
  Compound --> LocalContext
  Compound --> ProviderDomain
  ProviderDomain --> LocalContext
  ProviderDomain --> ContextContract
  ContextContract --> LocalContext
  LocalContext --> State
  HookChain --> State
  HookChain --> UseAPI
  State --> Scheduling
  Scheduling --> Batching
  State --> StateSnapshot
  StateSnapshot --> Closure
  Closure --> StaleClosure
  StaleClosure --> Ref
  State --> RenderChain
  RenderChain --> Memo
  RenderChain --> Compiler
```

## 主题索引

### AI / Codex / 个人知识管理

- `docs/AI/Codex/pupudocs-memory-workflow.md`
  - 来源：`docs/temp/2026-5-13.md`
  - 主题：PupuDocs 如何作为用户和 Codex 的长期记忆规则库。
- `docs/AI/Codex/agent-skills-composition-patterns.md`
  - 来源：`docs/temp/2026-5-14.md`
  - 主题：Vercel Labs `agent-skills` 的 composition patterns 对 skill 和组件设计的启发。

### React / 复合组件

- `docs/learning/react/compound-components.md`
  - 来源：`docs/temp/2026-5-14.md`
  - 主题：boolean props、枚举、复合组件、局部 Context、`useState`、组件更新链路、`React.memo` 和 React Compiler。

### React / Provider 功能域边界

- `docs/learning/react/provider-functional-domain.md`
  - 来源：`docs/temp/2026-5-15.md`
  - 主题：Provider 的抽象边界、功能实例、行为域、状态提升、局部 Context 和复合组件之间的关系。

### React / state 快照与闭包

- `docs/learning/react/state-snapshot-closures.md`
  - 来源：`docs/temp/2026-5-15.md`
  - 主题：React 函数组件中的 state 快照、闭包、旧值问题、effect 依赖、函数式更新和 `useRef` 读取最新值。

### React / Context 契约与 Provider 实现

- `docs/learning/react/context-contract-and-provider-implementation.md`
  - 来源：`docs/temp/2026-5-15.md`
  - 主题：Context 契约、`state/actions/meta`、Provider 实现隔离、同一套 UI 适配多种业务实现。

### React / Hook 链与 use API

- `docs/learning/react/hook-chain-and-use-api.md`
  - 来源：`docs/temp/2026-5-15.md`
  - 主题：普通 Hook 链、条件调用错位、React 19 `use(Context)` / `use(Promise)`、React Compiler 与 memo 关系。

### React / state 更新调度与 batching

- `docs/learning/react/state-update-scheduling-and-batching.md`
  - 来源：`docs/temp/2026-5-15.md`
  - 主题：`setState` 更新队列、同值跳过、eager bailout、React 18 automatic batching、调度与 Compiler 的边界。

## 更新记录

### 2026-05-13

- `docs/temp/2026-5-13.md` -> `docs/AI/Codex/pupudocs-memory-workflow.md`
  - 关系：当天关于建立 PupuDocs 个人探索记忆工作流的讨论已归档为 AI / Codex / 个人知识管理主题文档。
- `docs/temp/2026-5-13.md` -> `notes/rules.md`
  - 关系：当天提炼出探索项目记录、每日随记、PupuDocs skill 使用和同步等规则。
- `docs/temp/2026-5-13.md` -> `notes/decisions.md`
  - 关系：当天确认 PupuDocs 仓库、`AGENTS.md`、`notes/` 拆分、`docs/temp/` 和 skill 副本等方向选择。

### 2026-05-14

- `docs/temp/2026-5-14.md` -> `docs/learning/react/compound-components.md`
  - 关系：当天多个问题已归档为 React 复合组件学习材料。
- `docs/temp/2026-5-14.md` -> `docs/AI/Codex/agent-skills-composition-patterns.md`
  - 关系：当天阅读的 agent-skills composition patterns 作为 AI / Codex 主题线索保存。
- `docs/learning/react/compound-components.md` -> boolean props
  - 关系：说明 boolean 泛滥、枚举 props 和复合组件之间的选择。
- `docs/learning/react/compound-components.md` -> Context / useState
  - 关系：说明 Context 是局部传递通道，`useState` 是状态来源。
- `docs/learning/react/compound-components.md` -> React.memo / React Compiler
  - 关系：说明普通子组件、memo 优化和 Compiler 自动优化的边界。

### 2026-05-15

- `docs/temp/2026-5-15.md` -> `docs/learning/react/state-snapshot-closures.md`
  - 关系：当天关于 Composer `submit` 闭包是否能拿到最新 `text` 的讨论已归档为 React state 快照与闭包专题文档。
- `docs/temp/2026-5-15.md` -> `docs/learning/react/provider-functional-domain.md`
  - 关系：当天关于 Provider 抽象的“度”、功能域边界和复合组件关系的讨论已归档为 React Provider 功能域边界专题文档。
- `docs/learning/react/state-snapshot-closures.md` -> state 快照 / 闭包 / 旧值问题
  - 关系：说明每次 render 产生新的 state 快照和闭包，以及调用旧闭包时读到旧值的原因。
- `docs/learning/react/state-snapshot-closures.md` -> useEffect 依赖 / 函数式更新 / useRef
  - 关系：整理解决旧值问题的主要策略和判断清单。
- `docs/learning/react/provider-functional-domain.md` -> 复合组件 / 局部 Context
  - 关系：说明复合组件是功能域的组件 API，Provider 是功能域的状态和行为边界。
- `docs/temp/2026-5-15.md` -> `docs/learning/react/context-contract-and-provider-implementation.md`
  - 关系：当天关于 `state-context-interface` 与 `state-decouple-implementation` 的讨论已归档为 Context 契约与 Provider 实现隔离专题文档。
- `docs/temp/2026-5-15.md` -> `docs/learning/react/hook-chain-and-use-api.md`
  - 关系：当天关于 React 19 `use()`、Hook 链和 React Compiler 的追问已归档为 Hook 链与 use API 专题文档。
- `docs/temp/2026-5-15.md` -> `docs/learning/react/state-update-scheduling-and-batching.md`
  - 关系：当天关于 `setState` 调度、同值更新跳过和 React 18 batching 的讨论已拆分为更新调度专题文档。
- `docs/learning/react/context-contract-and-provider-implementation.md` -> Context 契约 / Provider 功能域边界
  - 关系：说明 UI 消费稳定契约，Provider 提供具体状态来源、动作逻辑和副作用实现。
- `docs/learning/react/hook-chain-and-use-api.md` -> Hook 链 / React 19 use()
  - 关系：说明普通 Hook 依赖调用顺序，而 `use(Context)` / `use(Promise)` 读取资源对象，不依赖 Hook slot 顺序。
- `docs/learning/react/state-update-scheduling-and-batching.md` -> state 更新调度 / automatic batching
  - 关系：说明 `setState` 提交更新请求、React 处理更新队列、同值更新跳过以及 React 18 automatic batching 的范围变化。
