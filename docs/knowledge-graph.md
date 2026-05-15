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
  State["useState"]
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
  LocalContext --> State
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
