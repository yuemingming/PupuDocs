# AGENTS.md

## Project Purpose

这是用户的个人探索项目。目标是把用户和 Codex 讨论出的原则、偏好、方法、判断标准和重要决策，沉淀成可长期复用的规则库。

本仓库中的内容应服务于未来对话：让 Codex 能更稳定地理解用户的思考方式、协作偏好和长期目标。

## Working Rules

- 在本仓库中工作时，优先读取本文件以及 `notes/rules.md`、`notes/decisions.md`、`notes/conversation-log.md`。
- 用户和 Codex 的讨论默认可以被整理记录，但只把有长期价值的信息沉淀为规则。
- 探索性讨论的随记内容先追加到当天的 `docs/temp/YYYY-M-D.md`，例如 `docs/temp/2026-5-13.md`。
- 同一天在不同时间发生的多次讨论，都追加到同一个日期文件中。
- 如果本地 Codex skill `pupu-daily-notes` 可用，涉及随记、记录、沉淀、保存规则或决策时优先使用该 skill 的工作流。
- 仓库内的 `.codex/skills/pupu-daily-notes/` 是该 skill 的可版本管理副本；本地 `C:\Users\Administrator\.codex\skills\pupu-daily-notes\` 是 Codex 自动发现和执行用的副本。
- 修改 `pupu-daily-notes` skill 时，应同步更新本地副本和仓库副本，避免两处规则漂移。
- 可长期复用的偏好、原则、判断方式、协作方式，记录到 `notes/rules.md`。
- 具体选择、方向变化、重要结论，记录到 `notes/decisions.md`。
- 普通过程、上下文、未定想法，记录到 `notes/conversation-log.md`。
- 不记录一次性闲聊、临时情绪、无后续价值的细节。
- 新规则要具体、可执行，避免空泛总结。
- 如果新讨论和旧规则冲突，先提醒用户确认，再更新。
- 记录规则时尽量包含：触发场景、规则内容、原因。
- 除非用户明确要求，否则不要把探索项目内容同步到其他仓库。

## Conversation Memory Process

每次探索讨论结束或阶段性收束时，检查是否产生了以下内容：

- 新的长期偏好
- 新的判断标准
- 新的协作规则
- 已确认的个人原则
- 对未来项目有影响的决策
- 对旧规则的修正或废弃

如果有，按下列方式记录：

- 随记：先追加到当天的 `docs/temp/YYYY-M-D.md`
- 规则：写入 `notes/rules.md`
- 决策：写入 `notes/decisions.md`
- 过程和上下文：写入 `notes/conversation-log.md`

随记可以保留更多上下文；规则和决策应简洁、明确、便于未来 Codex 快速读取。

## Update Style

- 使用中文记录，除非用户明确要求使用其他语言。
- 每条记录带日期，日期格式为 `YYYY-MM-DD`。
- `docs/temp/` 下的每日文件名使用 `YYYY-M-D.md`，不强制补零。
- 保持条目短小，但不要丢失判断所需的上下文。
- 对不确定内容使用“待确认”，不要伪装成已确认规则。

## Initial Memory Notes

- 2026-05-13：用户希望创建一个自己的探索项目，把与 Codex 讨论中形成的内容记录下来，并逐渐变成固定规则。
- 2026-05-13：用户选择使用 GitHub 仓库 `PupuDocs` 作为这个探索项目的载体。
- 2026-05-13：用户确认新增 `docs/temp/` 作为随记讨论区，同一天的多次讨论统一追加到当天日期文件。
- 2026-05-13：用户确认创建本地 Codex skill `pupu-daily-notes`，用于更稳定地执行 PupuDocs 随记流程。
- 2026-05-13：用户要求将 `pupu-daily-notes` skill 同步到 PupuDocs 仓库中，作为可版本管理副本。
