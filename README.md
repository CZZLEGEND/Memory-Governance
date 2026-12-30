# Memory-Governance

一个“记忆主动治理”的 Agent Skill：主动审计与治理关于用户的长期记忆，防止过期、矛盾、过度泛化、讨好型记忆造成污染，导致“越用越傻”。

## Skill 结构

```text
Memory-Governance/
├── SKILL.md                      # Skill 入口：写入把关 → 主动触发 → 审计 → 报告 → 批准执行
├── agents/
│   └── openai.yaml               # UI 元数据与默认提示词
└── references/
    ├── pollution-patterns.md     # 污染类型、识别信号与处置定义
    ├── audit-prompt.md           # 主动审计提示词框架（可直接使用/裁剪）
    ├── memory-write-policy.md    # 记忆写入策略：候选制、字段、“不该记”回归清单
    └── architecture-lessons.md   # Anthropic/NVIDIA 公开记忆设计借鉴与落地建议
```

## 核心思路

- **分层存储，候选制写入**：原始对话不进长期记忆；写入走“候选 → 整理/审核 → 生效”流水线，模型推断默认低置信，需确认或重复出现才升级。
- **主动而非被动**：写入新记忆、用户纠正、发现矛盾、项目切换、定期节点、Memory/Skill 混用都会触发审计，不等用户要求。
- **先报告后动作**：任何修改、删除、合并记忆先出报告，用户批准后执行，并记录审计日志。
- **记忆是上下文不是指令**：当前明确指令优先；冲突时按当前指令执行并标记记忆待复查。
- **Memory 与 Skill 分离**：画像/偏好进 memory，可复用工作流进 skill；生图调试、工具失败、一次性样式调整两边都不进。
- **防讨好**：个性化用于更好地完成任务，不用于迎合；审计优先检查“让用户舒服但降低客观性”的记忆。

## 污染类型

见 `references/pollution-patterns.md`：过期信息、矛盾偏好、过度泛化、未确认假设、反馈误固化、讨好型个性化、单次事件泛化、画像漂移。

## 使用

审计与治理主要靠模型按 `SKILL.md` 与参考文件执行，无额外脚本依赖。直接让 Agent 使用本 skill，或把 `references/audit-prompt.md` 中的提示词粘贴给任意支持记忆的助手。

## 校验

```bash
python <skill-creator>/scripts/quick_validate.py .
```
