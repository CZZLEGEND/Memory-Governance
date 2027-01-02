# Memory-Governance 🧠 A checkup for your AI's memory. Smarter with use.

> [简体中文](README.md) | **English**

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-memory--governance-7c3aed)](#)
[![Anti-Sycophancy](https://img.shields.io/badge/Anti--Sycophancy-Yes-green)](#)
[![Token Saving](https://img.shields.io/badge/Token%20Saving-Yes-blue)](#)
[![Approval](https://img.shields.io/badge/Memory%20Edits-Require%20Approval-orange)](#)

An Agent Skill that makes an AI **proactively govern what it remembers about you**: it audits its own memory, deduplicates, expires stale entries, resolves conflicts, and removes sycophantic, outdated, or contradictory “memory junk” — without waiting for you to ask.

The goal is simple: **memory becomes more valuable over time, the AI gets smarter, and token usage goes down** — instead of piling up noise and getting dumber with use.

---

## ✨ Why it's worth a look (Highlights)

- 🧠 **Proactive, not passive**: audits are triggered by new memory writes, user corrections, detected conflicts, project switches, scheduled checkpoints, and signs of sycophancy.
- 🚫 **Fights “getting dumber with use”**: detects 8 pollution types — outdated info, contradictory preferences, over-generalization, unconfirmed assumptions, over-fixated feedback, sycophantic personalization, one-off over-generalization, and profile drift.
- 🪙 **Actually saves tokens**: dedupe + merge, expire and forget, low-confidence stays candidate-only, retrieve on demand — no dumping memory junk or full history into context.
- 🧪 **Candidate-based writes**: raw conversations never become long-term memory; new memories go “candidate → curate/review → active”, with inferred content kept low-confidence until confirmed or repeated.
- 🛑 **Report first, act later**: any edit, delete, or merge requires an audit report and **your approval**, plus an audit log.
- ⚖️ **Memory is context, not a command**: current explicit instructions always beat historical memory; conflicts are executed by the current instruction and flagged for re-review.
- 🧱 **Memory ≠ Skill**: profiles/preferences go to memory, reusable workflows go to skills; image-generation debugging, tool errors, and one-off style tweaks go nowhere.
- 🛡️ **Anti-sycophancy guard**: personalization helps complete tasks, not blindly agree with you; the audit checks “comfortable but less objective” memories first.
- 📚 **Standing on shoulders**: distills public design ideas from Anthropic (layered memory + Dreams offline consolidation) and NVIDIA (platformized memory service, metadata, scope isolation).

## 🧭 How the Proactive Loop Works

```text
Write gate → Proactive triggers → Audit → Report → Approval → Execute + log
```

| Stage | What happens | File |
| --- | --- | --- |
| Write gate | Only stable, useful, reliable, scoped, conflict-free entries get written; inferences stay as candidates | `references/memory-write-policy.md` |
| Triggers | Scheduled checkpoints, after writes, user corrections, conflicts, project switches, sycophancy signals | `SKILL.md` |
| Audit | Check each memory against 8 pollution types | `references/pollution-patterns.md`, `references/audit-prompt.md` |
| Report | Content & source → negative impact → retain/revise/restrict/forget recommendation | `references/audit-prompt.md` |
| Approval & execute | Only approved actions are applied, with an audit log and next review time | `SKILL.md` |

## 🧫 Pollution Types

See [`references/pollution-patterns.md`](references/pollution-patterns.md):

| Type | One-line example |
| --- | --- |
| Outdated info/preference | “Uses Python 3.8” (long gone) |
| Contradictory preferences | “Likes detailed answers” vs “keep replies minimal” |
| Over-generalization | One project needs Chinese → saved as a global rule |
| Unconfirmed assumption | “User is a beginner, needs hand-holding” (never confirmed) |
| Over-fixated feedback | One complaint about length → all replies become ultra-short |
| Sycophantic personalization | “User dislikes being challenged” (dangerous, must revise) |
| One-off over-generalization | One good table → tables everywhere |
| Profile drift | “User mainly does frontend” (moved to AI engineering long ago) |

## 🪙 Why It Saves Tokens

- Only **stable, useful, conflict-free** memories are kept; noise is blocked before writing.
- Dedupe + merge + expiry cleanup + review dates keep the memory store from bloating.
- Retrieval only pulls relevant, unexpired, in-scope memories for the current task instead of stuffing full history into context.
- Injected memories carry source/date so the model doesn't treat old inferences as facts and re-explain them.
- Memory and Skill are separated, so workflows aren't duplicated into long-term memory.

## 📦 Skill Layout

```text
Memory-Governance/
├── SKILL.md                      # Entry: write gate → proactive triggers → audit → report → approval
├── README.md                     # Simplified Chinese README
├── README.en.md                  # English README (this file)
├── agents/
│   └── openai.yaml               # UI metadata and default prompt
├── commands/
│   └── memory-governance.md      # Thin slash-command wrapper (copy to client commands dir)
└── references/
    ├── pollution-patterns.md     # Pollution types, signals, disposal rules
    ├── audit-prompt.md           # Proactive audit prompt framework (ready to use/crop)
    ├── memory-write-policy.md    # Write policy: candidate flow, fields, should-not-remember list
    └── architecture-lessons.md   # Lessons from Anthropic/NVIDIA public memory designs
```

## 🚀 Quick Start

Governance runs through the model following `SKILL.md` and the references — no extra script dependency. Invoke the skill directly, or paste the prompt from [`references/audit-prompt.md`](references/audit-prompt.md) into any assistant that supports memory.

## 🔌 Direct Invocation (Install)

This repository is a prompt-only Agent Skill (`SKILL.md` + `references/`, zero code dependency), so clients that support Agent Skills can invoke it directly:

- **OpenAI Codex / ChatGPT**: use the entry in `agents/openai.yaml`; invoke directly as `$memory-governance`.
- **Claude Code**: place the repository at `~/.claude/skills/memory-governance/` (or `.claude/skills/memory-governance/` in a project); it triggers from the `description` or can be named explicitly. For a fixed slash command, copy `commands/memory-governance.md` to `~/.claude/commands/` and call `/memory-governance audit my memories`.
- **Cursor / other Agent Skills clients**: put the repository in the client's skills directory; clients that only support custom commands can use `commands/memory-governance.md` as a thin wrapper.
- **When the host has no memory read/write tools**: paste the prompt from [`references/audit-prompt.md`](references/audit-prompt.md) into any assistant — the audit still works.

## ❓ FAQ

**Q: Will it secretly change my memories?**
A: No. Every edit, delete, or merge comes with an audit report and requires your approval first, plus an audit log.

**Q: Does it really prevent an AI from getting dumber with use?**
A: It targets the most common degradations: outdated preferences, contradictory instructions, project rules leaking into global preferences, unconfirmed profiles, and memories that make the model agree with you instead of thinking independently.

**Q: How is it different from ordinary “memory management”?**
A: Ordinary approaches save whatever you say. This skill is **proactive governance**: write gate, candidate flow, periodic checkups, pollution taxonomy, report-then-approve, anti-sycophancy, and Memory/Skill separation.

**Q: Is auditing expensive?**
A: Audits are triggered on demand, not every turn. And dedupe, expiry, and forgetting reduce long-term context usage, so overall it saves tokens.

## 🏷️ Keywords

Memory Governance · Memory Pollution · Proactive Memory Audit · Anti-Sycophancy · Token Saving · Long-term Memory · AI Agent Skill · 记忆治理 · 记忆污染 · 主动管理 · 防讨好 · 省 token

## ✅ Validate

```bash
python <skill-creator>/scripts/quick_validate.py .
```
