# Agent Skills 组合模式观察

## 2026-05-14

用户阅读 Vercel Labs `agent-skills` 仓库中的 `skills/composition-patterns` 页面，并把其中关于组件 API 设计的内容作为后续学习入口。

当前可复用的观察：

- `composition patterns` 不只适用于 React UI，也可以迁移到 Codex skill 或 agent workflow 的设计中。
- 当一个 skill 或组件开始依赖多个 boolean 开关来表达模式时，通常说明边界和组合方式需要重新设计。
- 后续如果要演化 `pupu-daily-notes`，应关注 skill 的组合方式、职责边界和可复用输入输出，而不是继续堆叠临时开关。

待确认：

- 是否要系统阅读并整理 `agent-skills` 仓库中其他模式文档。
- 是否要将这些模式迁移为 PupuDocs 或 Codex skill 的设计规则。
