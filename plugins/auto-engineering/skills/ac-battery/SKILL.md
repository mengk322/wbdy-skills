---
name: ac-battery
description: |
  汽车领域「电池系统」技能包，来源 automotive-claude-code-agents。覆盖 7 份参考文件（cell / balancing、soc / estimation、soh / prediction、ccs / protocol、foc / 控制算法、regenerative / 制动控制）。触发场景：电池系统相关的架构设计、需求合规、诊断分析、标准查询、代码审查与测试验证任务。
description_en: |
  Automotive battery skill pack from automotive-claude-code-agents. 7 reference files covering battery. Use for automotive engineering tasks in this domain.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: skills/battery
  domain-zh: 电池系统
  file-count: 7
  pack-type: skill
---

# 汽车领域技能包：电池系统

- 原始目录：`skills/battery`
- 文件总数：**7**（YAML 7 / Markdown 0 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

任务涉及 **电池系统** 时使用。典型场景：方案设计、标准条款查询、配置要点、代码审查、测试与评审。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/bms/cell-balancing.yaml` — cell / balancing
- `content/bms/soc-estimation.yaml` — soc / estimation
- `content/bms/soh-prediction.yaml` — soh / prediction
- `content/charging/ccs-protocol.yaml` — ccs / protocol
- `content/motor/foc-control.yaml` — foc / 控制算法
- `content/motor/regenerative-braking.yaml` — regenerative / 制动控制
- `content/thermal/thermal-management.yaml` — 热管理 / management

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
