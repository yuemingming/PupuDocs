# Decisions

这里记录已经确认的重要决策和方向变化。

## 2026-05-13

### 使用独立仓库作为探索项目

- 决策：使用 GitHub 仓库 `PupuDocs` 作为用户的个人探索项目。
- 原因：独立仓库便于长期保存、版本管理、跨会话读取，并避免和其他代码项目混在一起。

### 使用 `AGENTS.md` 作为固定规则入口

- 决策：在仓库根目录创建 `AGENTS.md`，作为 Codex 在本探索项目中的行为规则入口。
- 原因：Codex 会优先读取项目规则文件，适合存放稳定协作规则。

### 使用 `notes/` 拆分不同类型记忆

- 决策：创建 `notes/rules.md`、`notes/decisions.md`、`notes/conversation-log.md`。
- 原因：规则、决策和过程上下文具有不同用途，拆分后更容易维护和读取。

### 使用 `docs/temp/` 作为每日随记区

- 决策：创建 `docs/temp/`，并按日期维护每日随记文件，例如 `docs/temp/2026-5-13.md`。
- 原因：用户希望同一天不同时间讨论的零散内容都放在同一个日期文件中，之后再从中提炼规则和决策。

### 创建 PupuDocs 随记技能

- 决策：创建本地 Codex skill `pupu-daily-notes`，用于维护 PupuDocs 的每日随记、规则和决策记录流程。
- 原因：相比通用插件，专属 skill 更贴合用户的 Git 仓库式随记方式，也能在未来对话中更稳定地触发这套流程。

### 同步随记技能到仓库

- 决策：在 `PupuDocs/.codex/skills/pupu-daily-notes/` 保存 `pupu-daily-notes` skill 的仓库副本。
- 原因：本地 `.codex/skills` 中的 skill 方便 Codex 自动发现，但不随仓库版本管理；仓库副本便于迁移、审阅和同步。

## 2026-05-14

### 技术学习材料目录结构

- 决策：未来技术学习材料按 `docs/learning/<topic>/` 分类保存，例如 React 学习材料放在 `docs/learning/react/`。
- 原因：按主题拆分能让学习材料和每日随记分开，便于长期查找、扩展和复用。
