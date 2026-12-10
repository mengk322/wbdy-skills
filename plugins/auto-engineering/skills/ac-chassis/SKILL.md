---
name: ac-chassis
description: |
  汽车领域「底盘系统」技能包，来源 automotive-claude-code-agents。覆盖 135 份参考文件（abs-control / auto-hold / brake-by-wire / brake-distribution / brake-systems / hill-hold）。触发场景：底盘系统相关的架构设计、需求合规、诊断分析、标准查询、代码审查与测试验证任务。
description_en: |
  Automotive Chassis systems skill pack from automotive-claude-code-agents. 135 reference files covering chassis. Use for automotive engineering tasks in this domain.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: skills/chassis
  domain-zh: 底盘系统
  file-count: 135
  pack-type: skill
---

# 汽车领域技能包：底盘系统

- 原始目录：`skills/chassis`
- 文件总数：**135**（YAML 135 / Markdown 0 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

任务涉及 **底盘系统** 时使用。典型场景：方案设计、标准条款查询、配置要点、代码审查、测试与评审。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/abs-control-001.yaml` — abs-control
- `content/abs-control-002.yaml` — abs-control
- `content/abs-control-003.yaml` — abs-control
- `content/abs-control-004.yaml` — abs-control
- `content/abs-control-005.yaml` — abs-control
- `content/abs-control-006.yaml` — abs-control
- `content/abs-control-007.yaml` — abs-control
- `content/abs-control-008.yaml` — abs-control
- `content/abs-control-009.yaml` — abs-control
- `content/abs-control-010.yaml` — abs-control
- `content/abs-control-011.yaml` — abs-control
- `content/abs-control-012.yaml` — abs-control
- `content/abs-control-013.yaml` — abs-control
- `content/abs-control-014.yaml` — abs-control
- `content/abs-control-015.yaml` — abs-control
- `content/auto-hold-001.yaml` — auto-hold
- `content/auto-hold-002.yaml` — auto-hold
- `content/auto-hold-003.yaml` — auto-hold
- `content/auto-hold-004.yaml` — auto-hold
- `content/auto-hold-005.yaml` — auto-hold
- `content/auto-hold-006.yaml` — auto-hold
- `content/auto-hold-007.yaml` — auto-hold
- `content/auto-hold-008.yaml` — auto-hold
- `content/auto-hold-009.yaml` — auto-hold
- `content/auto-hold-010.yaml` — auto-hold
- `content/auto-hold-011.yaml` — auto-hold
- `content/auto-hold-012.yaml` — auto-hold
- `content/auto-hold-013.yaml` — auto-hold
- `content/auto-hold-014.yaml` — auto-hold
- `content/auto-hold-015.yaml` — auto-hold
- `content/brake-by-wire-001.yaml` — brake-by-wire
- `content/brake-by-wire-002.yaml` — brake-by-wire
- `content/brake-by-wire-003.yaml` — brake-by-wire
- `content/brake-by-wire-004.yaml` — brake-by-wire
- `content/brake-by-wire-005.yaml` — brake-by-wire
- `content/brake-by-wire-006.yaml` — brake-by-wire
- `content/brake-by-wire-007.yaml` — brake-by-wire
- `content/brake-by-wire-008.yaml` — brake-by-wire
- `content/brake-by-wire-009.yaml` — brake-by-wire
- `content/brake-by-wire-010.yaml` — brake-by-wire
- `content/brake-by-wire-011.yaml` — brake-by-wire
- `content/brake-by-wire-012.yaml` — brake-by-wire
- `content/brake-by-wire-013.yaml` — brake-by-wire
- `content/brake-by-wire-014.yaml` — brake-by-wire
- `content/brake-by-wire-015.yaml` — brake-by-wire
- `content/brake-distribution-001.yaml` — brake-distribution
- `content/brake-distribution-002.yaml` — brake-distribution
- `content/brake-distribution-003.yaml` — brake-distribution
- `content/brake-distribution-004.yaml` — brake-distribution
- `content/brake-distribution-005.yaml` — brake-distribution
- `content/brake-distribution-006.yaml` — brake-distribution
- `content/brake-distribution-007.yaml` — brake-distribution
- `content/brake-distribution-008.yaml` — brake-distribution
- `content/brake-distribution-009.yaml` — brake-distribution
- `content/brake-distribution-010.yaml` — brake-distribution
- `content/brake-distribution-011.yaml` — brake-distribution
- `content/brake-distribution-012.yaml` — brake-distribution
- `content/brake-distribution-013.yaml` — brake-distribution
- `content/brake-distribution-014.yaml` — brake-distribution
- `content/brake-distribution-015.yaml` — brake-distribution
- `content/brake-systems-001.yaml` — brake-systems
- `content/brake-systems-002.yaml` — brake-systems
- `content/brake-systems-003.yaml` — brake-systems
- `content/brake-systems-004.yaml` — brake-systems
- `content/brake-systems-005.yaml` — brake-systems
- `content/brake-systems-006.yaml` — brake-systems
- `content/brake-systems-007.yaml` — brake-systems
- `content/brake-systems-008.yaml` — brake-systems
- `content/brake-systems-009.yaml` — brake-systems
- `content/brake-systems-010.yaml` — brake-systems
- `content/brake-systems-011.yaml` — brake-systems
- `content/brake-systems-012.yaml` — brake-systems
- `content/brake-systems-013.yaml` — brake-systems
- `content/brake-systems-014.yaml` — brake-systems
- `content/brake-systems-015.yaml` — brake-systems
- `content/hill-hold-001.yaml` — hill-hold
- `content/hill-hold-002.yaml` — hill-hold
- `content/hill-hold-003.yaml` — hill-hold
- `content/hill-hold-004.yaml` — hill-hold
- `content/hill-hold-005.yaml` — hill-hold
- `content/hill-hold-006.yaml` — hill-hold
- `content/hill-hold-007.yaml` — hill-hold
- `content/hill-hold-008.yaml` — hill-hold
- `content/hill-hold-009.yaml` — hill-hold
- `content/hill-hold-010.yaml` — hill-hold
- `content/hill-hold-011.yaml` — hill-hold
- `content/hill-hold-012.yaml` — hill-hold
- `content/hill-hold-013.yaml` — hill-hold
- `content/hill-hold-014.yaml` — hill-hold
- `content/hill-hold-015.yaml` — hill-hold
- `content/regenerative-braking-001.yaml` — regenerative-braking
- `content/regenerative-braking-002.yaml` — regenerative-braking
- `content/regenerative-braking-003.yaml` — regenerative-braking
- `content/regenerative-braking-004.yaml` — regenerative-braking
- `content/regenerative-braking-005.yaml` — regenerative-braking
- `content/regenerative-braking-006.yaml` — regenerative-braking
- `content/regenerative-braking-007.yaml` — regenerative-braking
- `content/regenerative-braking-008.yaml` — regenerative-braking
- `content/regenerative-braking-009.yaml` — regenerative-braking
- `content/regenerative-braking-010.yaml` — regenerative-braking
- `content/regenerative-braking-011.yaml` — regenerative-braking
- `content/regenerative-braking-012.yaml` — regenerative-braking
- `content/regenerative-braking-013.yaml` — regenerative-braking
- `content/regenerative-braking-014.yaml` — regenerative-braking
- `content/regenerative-braking-015.yaml` — regenerative-braking
- `content/stability-control-001.yaml` — stability-control
- `content/stability-control-002.yaml` — stability-control
- `content/stability-control-003.yaml` — stability-control
- `content/stability-control-004.yaml` — stability-control
- `content/stability-control-005.yaml` — stability-control
- `content/stability-control-006.yaml` — stability-control
- `content/stability-control-007.yaml` — stability-control
- `content/stability-control-008.yaml` — stability-control
- `content/stability-control-009.yaml` — stability-control
- `content/stability-control-010.yaml` — stability-control
- `content/stability-control-011.yaml` — stability-control
- `content/stability-control-012.yaml` — stability-control
- `content/stability-control-013.yaml` — stability-control
- `content/stability-control-014.yaml` — stability-control
- `content/stability-control-015.yaml` — stability-control
- `content/traction-control-001.yaml` — traction-control
- `content/traction-control-002.yaml` — traction-control
- `content/traction-control-003.yaml` — traction-control
- `content/traction-control-004.yaml` — traction-control
- `content/traction-control-005.yaml` — traction-control
- `content/traction-control-006.yaml` — traction-control
- `content/traction-control-007.yaml` — traction-control
- `content/traction-control-008.yaml` — traction-control
- `content/traction-control-009.yaml` — traction-control
- `content/traction-control-010.yaml` — traction-control
- `content/traction-control-011.yaml` — traction-control
- `content/traction-control-012.yaml` — traction-control
- `content/traction-control-013.yaml` — traction-control
- `content/traction-control-014.yaml` — traction-control
- `content/traction-control-015.yaml` — traction-control

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
