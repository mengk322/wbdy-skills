---
name: aca-core
description: |
  汽车领域智能体「核心工程代理」，来源 automotive-claude-code-agents。包含 3 份角色/流程定义（llm / council、skill / router、tool / adapter）。触发场景：需要核心工程代理专家视角做分析、评审、方案设计或任务编排时。
description_en: |
  Automotive agent profile: 核心工程代理 (core). 3 role and workflow definitions from automotive-claude-code-agents.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: agents/core
  domain-zh: 核心工程代理
  file-count: 3
  pack-type: agent
---

# 汽车领域智能体：核心工程代理

- 原始目录：`agents/core`
- 文件总数：**3**（YAML 3 / Markdown 0 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

需要 **核心工程代理** 专家角色视角时使用。加载后按 `content/` 中的角色定义与 SOP 执行。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/llm-council.yaml` — llm / council
- `content/skill-router.yaml` — skill / router
- `content/tool-adapter.yaml` — tool / adapter

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
