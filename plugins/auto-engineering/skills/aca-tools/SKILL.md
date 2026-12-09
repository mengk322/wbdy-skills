---
name: aca-tools
description: |
  汽车领域智能体「工程工具」，来源 automotive-claude-code-agents。包含 3 份角色/流程定义（license / manager、opensource / recommender、tool / installer）。触发场景：需要工程工具专家视角做分析、评审、方案设计或任务编排时。
description_en: |
  Automotive agent profile: 工程工具 (tools). 3 role and workflow definitions from automotive-claude-code-agents.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: agents/tools
  domain-zh: 工程工具
  file-count: 3
  pack-type: agent
---

# 汽车领域智能体：工程工具

- 原始目录：`agents/tools`
- 文件总数：**3**（YAML 3 / Markdown 0 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

需要 **工程工具** 专家角色视角时使用。加载后按 `content/` 中的角色定义与 SOP 执行。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/license-manager.yaml` — license / manager
- `content/opensource-recommender.yaml` — opensource / recommender
- `content/tool-installer.yaml` — tool / installer

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
