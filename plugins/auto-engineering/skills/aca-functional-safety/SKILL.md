---
name: aca-functional-safety
description: |
  汽车领域智能体「功能安全工程」，来源 automotive-claude-code-agents。包含 10 份角色/流程定义（ASIL 分解 / decomposition / engineer、dependent / failure / analyst、失效模式分析 / analyst、故障树 / analyst、functional / 功能安全 / auditor、hara / specialist）。触发场景：需要功能安全工程专家视角做分析、评审、方案设计或任务编排时。
description_en: |
  Automotive agent profile: 功能安全工程 (functional-safety). 10 role and workflow definitions from automotive-claude-code-agents.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: agents/functional-safety
  domain-zh: 功能安全工程
  file-count: 10
  pack-type: agent
---

# 汽车领域智能体：功能安全工程

- 原始目录：`agents/functional-safety`
- 文件总数：**10**（YAML 8 / Markdown 2 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

需要 **功能安全工程** 专家角色视角时使用。加载后按 `content/` 中的角色定义与 SOP 执行。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/asil-decomposition-engineer.yaml` — ASIL 分解 / decomposition / engineer
- `content/dependent-failure-analyst.yaml` — dependent / failure / analyst
- `content/fmea-analyst.yaml` — 失效模式分析 / analyst
- `content/fta-analyst.yaml` — 故障树 / analyst
- `content/functional-safety-auditor.yaml` — functional / 功能安全 / auditor
- `content/hara-specialist.yaml` — hara / specialist
- `content/safety-case-writer.yaml` — 功能安全 / case / writer
- `content/safety-validation-engineer.yaml` — 功能安全 / validation / engineer

### Markdown 文档

- `content/safety-assessor.md` — 功能安全 / assessor
- `content/safety-engineer.md` — 功能安全 / engineer

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
