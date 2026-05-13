---
name: pupu-daily-notes
description: Use when the user asks to record, append, save, summarize, or solidify exploration discussions, personal rules, preferences, decisions, or daily scratch notes in the PupuDocs repository, including Chinese note-taking requests such as suiji or chendian.
---

# Pupu Daily Notes

## Overview

Use this skill to maintain the user's personal exploration memory in the local `PupuDocs` repository.

The default repository path is `C:\Users\Administrator\Desktop\PupuDocs`. If that path does not exist, ask the user for the correct local path before recording.

## Trigger Cues

Use this skill when the user asks to:

- Record something for later
- Add a daily scratch note
- Save a discussion into PupuDocs
- Continue today's notes
- Solidify a discussion into a rule
- Remember a personal preference
- Capture an important decision
- Update exploration project memory

Also use it when discussion produces a stable personal preference, collaboration rule, judgment standard, or important decision that should persist beyond the current chat.

## File Map

- Daily scratch notes: `docs/temp/YYYY-M-D.md`
- Stable rules: `notes/rules.md`
- Confirmed decisions: `notes/decisions.md`
- Stage summaries: `notes/conversation-log.md`
- Repository behavior rules: `AGENTS.md`

Daily filenames intentionally do not require zero padding. Example: `2026-5-13.md`.

## Workflow

1. Locate `PupuDocs`.
   - Prefer the current workspace if it is already `PupuDocs`.
   - Otherwise use `C:\Users\Administrator\Desktop\PupuDocs`.
   - If neither works, ask for the local path.

2. Read current context before writing.
   - Read `AGENTS.md`.
   - Read the target daily note if it exists.
   - When extracting stable memory, also read `notes/rules.md` or `notes/decisions.md`.

3. Append to the daily note first.
   - Create `docs/temp/` if missing.
   - Use the current local date as `YYYY-M-D.md`.
   - Append a short section with the discussion time or a concise title.
   - Summarize useful content. Do not transcribe the whole conversation unless the user asks.

4. Promote only stable content.
   - If the discussion creates a long-term rule, add or update `notes/rules.md`.
   - If it confirms an important choice, add or update `notes/decisions.md`.
   - If it is only context or still uncertain, leave it in the daily note.

5. Handle conflicts explicitly.
   - If a new rule conflicts with an existing rule, explain the conflict and ask the user before changing the stable rule.
   - The daily note can still record the unresolved tension as "pending confirmation".

6. Keep records concise.
   - Write user-facing records in Chinese by default.
   - Include dates.
   - Prefer concrete trigger, rule, and reason for stable rules.
   - Avoid promoting one-off chat, temporary emotion, or low-value detail into stable rules.

## Daily Note Shape

Append sections like this, translated into Chinese in the actual note:

```md
## HH:mm - Short title

Discussion points:

- ...

Possible extraction:

- Rule: ...
- Decision: ...
- Pending: ...
```

If exact time is not needed or not available, use a descriptive heading.

## Stable Rule Shape

Use this shape in `notes/rules.md`, written in Chinese:

```md
### Rule title

- Trigger: ...
- Rule: ...
- Reason: ...
```

## Confirmed Decision Shape

Use this shape in `notes/decisions.md`, written in Chinese:

```md
### Decision title

- Decision: ...
- Reason: ...
```

## Final Response

After writing, briefly tell the user:

- Which file was updated.
- Whether anything was promoted to rules or decisions.
- Any unresolved conflict or follow-up needed.
