---
description: 主动审计并治理长期记忆，识别过期、矛盾、过度泛化、讨好型记忆，给出保留/修订/限定/遗忘建议（用户批准后才修改）
argument-hint: 可选：要重点审计的范围或问题
---

Use the `memory-governance` Agent Skill. Read its `SKILL.md` (in the installed skill directory, or at the repository root next to this `commands/` folder) and follow its workflow:

1. Run the proactive memory audit using `references/pollution-patterns.md` and `references/audit-prompt.md`.
2. Report findings for each item: what the memory says and where it came from, how it could negatively influence responses, and whether to retain / revise / restrict / forget.
3. Do not modify or delete any memory until the user approves; then log what changed and when to re-check.

User request:

$ARGUMENTS
