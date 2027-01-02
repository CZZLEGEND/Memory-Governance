# Memory-Governance 🧠 给 AI 的记忆做体检，越用越聪明

> **简体中文** | [English](README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-memory--governance-7c3aed)](#)
[![Anti-Sycophancy](https://img.shields.io/badge/Anti--Sycophancy-Yes-green)](#)
[![Token Saving](https://img.shields.io/badge/Token%20Saving-Yes-blue)](#)
[![Approval](https://img.shields.io/badge/Memory%20Edits-Require%20Approval-orange)](#)

一个让 AI Agent **主动管理关于你的记忆**的技能：不等你喊“清理一下记忆”，它自己就会给记忆做体检、去重、过期清理、冲突处理，把讨好型、过时、自相矛盾的“记忆垃圾”清出去。

目标很简单：**记忆越用越值钱，AI 越用越聪明，token 越用越省**——而不是记了一堆废话，越用越傻。

---

## ✨ 为什么值得看（Highlights）

- 🧠 **主动管理，不用你催**：写入新记忆、你纠正它、发现矛盾、项目切换、定期节点、检测到讨好倾向，都会主动触发审计。
- 🚫 **专治“越用越傻”**：识别 8 类记忆污染——过期信息、矛盾偏好、过度泛化、未确认假设、反馈误固化、讨好型个性化、单次事件泛化、画像漂移。
- 🪙 **真的省 token**：去重合并、过期遗忘、低置信不升级、按需检索，不把一堆垃圾记忆和全部历史塞进上下文。
- 🧪 **候选制写入**：原始对话不进长期记忆；新记忆走“候选 → 整理/审核 → 生效”，模型推断默认低置信，确认或重复出现才升级。
- 🛑 **先报告，后动作**：改记忆、删记忆、合并记忆之前先出审计报告，**你批准了才动手**，并记录审计日志。
- ⚖️ **记忆是上下文，不是圣旨**：当前明确指令永远优先于历史记忆；冲突时按当前指令执行并标记待复查。
- 🧱 **Memory 与 Skill 分离**：画像/偏好进 memory，可复用工作流进 skill；生图调试、工具报错、一次性样式调整两边都不进。
- 🛡️ **防讨好防线**：个性化用来更好地完成任务，不是用来无脑同意你；审计优先查“让你舒服但降低客观性”的记忆。
- 📚 **站在巨人肩膀上**：吸收 Anthropic（分层记忆 + Dreams 离线整理）与 NVIDIA（平台化治理、元数据、作用域隔离）的公开设计。

## 🧭 主动治理怎么跑（Proactive Loop）

```text
写入把关 → 主动触发 → 审计 → 报告 → 等批准 → 执行并记日志
```

| 阶段 | 做什么 | 对应文件 |
| --- | --- | --- |
| 写入把关 | 稳定/有用/来源可靠/范围明确/不冲突才写入；推断只进候选区 | `references/memory-write-policy.md` |
| 主动触发 | 定期节点、写入后、用户纠正、发现矛盾、项目切换、讨好倾向 | `SKILL.md` |
| 审计 | 按 8 类污染类型逐条体检 | `references/pollution-patterns.md`、`references/audit-prompt.md` |
| 报告 | 内容与来源 → 负面影响 → 保留/修订/限定/遗忘建议 | `references/audit-prompt.md` |
| 批准执行 | 只执行用户批准的处置，记录日志与复查时间 | `SKILL.md` |

## 🧫 记忆污染类型

见 [`references/pollution-patterns.md`](references/pollution-patterns.md)：

| 类型 | 一句话例子 |
| --- | --- |
| 过期信息/偏好 | “用 Python 3.8”（早就不用了） |
| 矛盾偏好 | 一边记“喜欢详细”，一边记“回复要极简” |
| 过度泛化 | 某个项目要中文 → 被记成所有回复都中文 |
| 未确认假设 | “用户是新手，需要手把手”（从没确认过） |
| 反馈误固化 | 某次嫌长 → 以后所有回答都极短 |
| 讨好型个性化 | “用户不喜欢被反驳”（危险，必须修订） |
| 单次事件泛化 | 一次用表格效果好 → 所有回答都上表格 |
| 画像漂移 | “用户主要做前端”（早转 AI 工程了） |

## 🪙 为什么能省 token

- 只保留**稳定、有用、不冲突**的记忆，噪音在写入前就被拦下。
- 去重合并 + 过期清理 + 过期/复查时间，记忆库不膨胀。
- 只按当前任务检索相关、未过期、当前作用域内的记忆，不把全部历史塞进上下文。
- 注入时带来源/时间，避免模型把旧推断当事实反复展开解释。
- Memory 与 Skill 分离，工作流不重复塞进长期记忆。

## 📦 Skill 结构

```text
Memory-Governance/
├── SKILL.md                      # Skill 入口：写入把关 → 主动触发 → 审计 → 报告 → 批准执行
├── README.md                     # 简体中文说明（本文件）
├── README.en.md                  # English README
├── agents/
│   └── openai.yaml               # UI 元数据与默认提示词
├── commands/
│   └── memory-governance.md      # 斜杠命令薄包装（复制到客户端 commands 目录）
└── references/
    ├── pollution-patterns.md     # 污染类型、识别信号与处置定义
    ├── audit-prompt.md           # 主动审计提示词框架（可直接使用/裁剪）
    ├── memory-write-policy.md    # 写入策略：候选制、字段、“不该记”回归清单
    └── architecture-lessons.md   # Anthropic/NVIDIA 公开记忆设计借鉴与落地建议
```

## 🚀 使用（Quick Start）

审计与治理主要靠模型按 `SKILL.md` 与参考文件执行，无额外脚本依赖。直接让 Agent 使用本 skill，或把 [`references/audit-prompt.md`](references/audit-prompt.md) 中的提示词粘贴给任意支持记忆的助手。

## 🔌 直接调用（接入 Agent）

本仓库是纯提示词型 Agent Skill（`SKILL.md` + `references/`，零代码依赖），支持 Agent Skills 的客户端可直接调用：

- **OpenAI Codex / ChatGPT**：使用 `agents/openai.yaml` 的默认入口，直接 `$memory-governance` 调用。
- **Claude Code**：将整个仓库放到 `~/.claude/skills/memory-governance/`（或项目内 `.claude/skills/memory-governance/`），按 `description` 自动触发或明确点名；想要固定斜杠命令，把 `commands/memory-governance.md` 复制到 `~/.claude/commands/`，之后用 `/memory-governance 审计我的记忆` 直接调用。
- **Cursor / 其他支持 Agent Skills 的客户端**：将仓库放进对应的 skills 目录即可；只支持自定义命令的客户端可用 `commands/memory-governance.md` 做薄包装。
- **宿主没有记忆读写能力时**：直接把 [`references/audit-prompt.md`](references/audit-prompt.md) 的提示词粘贴给任意助手，同样可以执行审计。

## ❓ FAQ

**Q：它会偷偷改我的记忆吗？**
A：不会。任何修改、删除、合并都先出审计报告，必须等你批准才执行，并记录审计日志。

**Q：真的能防止 AI 越用越傻吗？**
A：它至少解决最常见的几类退化：过期偏好、矛盾指令、项目规则被泛化、未经确认的画像、以及为了讨好你而放弃独立判断的记忆。

**Q：和普通“记忆管理”有什么区别？**
A：普通方案是“你说什么我记什么”；本技能是**主动治理**——写入前把关、候选制、定期体检、污染分类、先报告后执行，还专门防讨好、防 Memory/Skill 混用。

**Q：审计会不会很贵？**
A：审计按需触发，不要求每轮都做；而且清理、去重、过期遗忘本身就在减少长期上下文占用，整体是省 token 的。

## 🏷️ 关键词

记忆治理 · 主动管理 · 记忆污染 · 防变傻 · 省 token · 长期记忆 · 偏好管理 · 防讨好 · AI Agent Skill · Memory Governance · Memory Pollution · Proactive Memory Audit · Anti-Sycophancy · Token Saving

## ✅ 校验

```bash
python <skill-creator>/scripts/quick_validate.py .
```
