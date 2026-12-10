---
name: ac-body
description: |
  汽车领域「车身系统」技能包，来源 automotive-claude-code-agents。覆盖 120 份参考文件（body-control-module / central-locking / door-systems / keyless-entry / lighting-control / mirror-control）。触发场景：车身系统相关的架构设计、需求合规、诊断分析、标准查询、代码审查与测试验证任务。
description_en: |
  Automotive Vehicle body systems skill pack from automotive-claude-code-agents. 120 reference files covering body. Use for automotive engineering tasks in this domain.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: skills/body
  domain-zh: 车身系统
  file-count: 120
  pack-type: skill
---

# 汽车领域技能包：车身系统

- 原始目录：`skills/body`
- 文件总数：**120**（YAML 120 / Markdown 0 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

任务涉及 **车身系统** 时使用。典型场景：方案设计、标准条款查询、配置要点、代码审查、测试与评审。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/body-control-module-001.yaml` — body-control-module
- `content/body-control-module-002.yaml` — body-control-module
- `content/body-control-module-003.yaml` — body-control-module
- `content/body-control-module-004.yaml` — body-control-module
- `content/body-control-module-005.yaml` — body-control-module
- `content/body-control-module-006.yaml` — body-control-module
- `content/body-control-module-007.yaml` — body-control-module
- `content/body-control-module-008.yaml` — body-control-module
- `content/body-control-module-009.yaml` — body-control-module
- `content/body-control-module-010.yaml` — body-control-module
- `content/body-control-module-011.yaml` — body-control-module
- `content/body-control-module-012.yaml` — body-control-module
- `content/central-locking-001.yaml` — central-locking
- `content/central-locking-002.yaml` — central-locking
- `content/central-locking-003.yaml` — central-locking
- `content/central-locking-004.yaml` — central-locking
- `content/central-locking-005.yaml` — central-locking
- `content/central-locking-006.yaml` — central-locking
- `content/central-locking-007.yaml` — central-locking
- `content/central-locking-008.yaml` — central-locking
- `content/central-locking-009.yaml` — central-locking
- `content/central-locking-010.yaml` — central-locking
- `content/central-locking-011.yaml` — central-locking
- `content/central-locking-012.yaml` — central-locking
- `content/door-systems-001.yaml` — door-systems
- `content/door-systems-002.yaml` — door-systems
- `content/door-systems-003.yaml` — door-systems
- `content/door-systems-004.yaml` — door-systems
- `content/door-systems-005.yaml` — door-systems
- `content/door-systems-006.yaml` — door-systems
- `content/door-systems-007.yaml` — door-systems
- `content/door-systems-008.yaml` — door-systems
- `content/door-systems-009.yaml` — door-systems
- `content/door-systems-010.yaml` — door-systems
- `content/door-systems-011.yaml` — door-systems
- `content/door-systems-012.yaml` — door-systems
- `content/keyless-entry-001.yaml` — keyless-entry
- `content/keyless-entry-002.yaml` — keyless-entry
- `content/keyless-entry-003.yaml` — keyless-entry
- `content/keyless-entry-004.yaml` — keyless-entry
- `content/keyless-entry-005.yaml` — keyless-entry
- `content/keyless-entry-006.yaml` — keyless-entry
- `content/keyless-entry-007.yaml` — keyless-entry
- `content/keyless-entry-008.yaml` — keyless-entry
- `content/keyless-entry-009.yaml` — keyless-entry
- `content/keyless-entry-010.yaml` — keyless-entry
- `content/keyless-entry-011.yaml` — keyless-entry
- `content/keyless-entry-012.yaml` — keyless-entry
- `content/lighting-control-001.yaml` — lighting-control
- `content/lighting-control-002.yaml` — lighting-control
- `content/lighting-control-003.yaml` — lighting-control
- `content/lighting-control-004.yaml` — lighting-control
- `content/lighting-control-005.yaml` — lighting-control
- `content/lighting-control-006.yaml` — lighting-control
- `content/lighting-control-007.yaml` — lighting-control
- `content/lighting-control-008.yaml` — lighting-control
- `content/lighting-control-009.yaml` — lighting-control
- `content/lighting-control-010.yaml` — lighting-control
- `content/lighting-control-011.yaml` — lighting-control
- `content/lighting-control-012.yaml` — lighting-control
- `content/mirror-control-001.yaml` — mirror-control
- `content/mirror-control-002.yaml` — mirror-control
- `content/mirror-control-003.yaml` — mirror-control
- `content/mirror-control-004.yaml` — mirror-control
- `content/mirror-control-005.yaml` — mirror-control
- `content/mirror-control-006.yaml` — mirror-control
- `content/mirror-control-007.yaml` — mirror-control
- `content/mirror-control-008.yaml` — mirror-control
- `content/mirror-control-009.yaml` — mirror-control
- `content/mirror-control-010.yaml` — mirror-control
- `content/mirror-control-011.yaml` — mirror-control
- `content/mirror-control-012.yaml` — mirror-control
- `content/seat-control-001.yaml` — seat-control
- `content/seat-control-002.yaml` — seat-control
- `content/seat-control-003.yaml` — seat-control
- `content/seat-control-004.yaml` — seat-control
- `content/seat-control-005.yaml` — seat-control
- `content/seat-control-006.yaml` — seat-control
- `content/seat-control-007.yaml` — seat-control
- `content/seat-control-008.yaml` — seat-control
- `content/seat-control-009.yaml` — seat-control
- `content/seat-control-010.yaml` — seat-control
- `content/seat-control-011.yaml` — seat-control
- `content/seat-control-012.yaml` — seat-control
- `content/trunk-automation-001.yaml` — trunk-automation
- `content/trunk-automation-002.yaml` — trunk-automation
- `content/trunk-automation-003.yaml` — trunk-automation
- `content/trunk-automation-004.yaml` — trunk-automation
- `content/trunk-automation-005.yaml` — trunk-automation
- `content/trunk-automation-006.yaml` — trunk-automation
- `content/trunk-automation-007.yaml` — trunk-automation
- `content/trunk-automation-008.yaml` — trunk-automation
- `content/trunk-automation-009.yaml` — trunk-automation
- `content/trunk-automation-010.yaml` — trunk-automation
- `content/trunk-automation-011.yaml` — trunk-automation
- `content/trunk-automation-012.yaml` — trunk-automation
- `content/window-control-001.yaml` — window-control
- `content/window-control-002.yaml` — window-control
- `content/window-control-003.yaml` — window-control
- `content/window-control-004.yaml` — window-control
- `content/window-control-005.yaml` — window-control
- `content/window-control-006.yaml` — window-control
- `content/window-control-007.yaml` — window-control
- `content/window-control-008.yaml` — window-control
- `content/window-control-009.yaml` — window-control
- `content/window-control-010.yaml` — window-control
- `content/window-control-011.yaml` — window-control
- `content/window-control-012.yaml` — window-control
- `content/wiper-systems-001.yaml` — wiper-systems
- `content/wiper-systems-002.yaml` — wiper-systems
- `content/wiper-systems-003.yaml` — wiper-systems
- `content/wiper-systems-004.yaml` — wiper-systems
- `content/wiper-systems-005.yaml` — wiper-systems
- `content/wiper-systems-006.yaml` — wiper-systems
- `content/wiper-systems-007.yaml` — wiper-systems
- `content/wiper-systems-008.yaml` — wiper-systems
- `content/wiper-systems-009.yaml` — wiper-systems
- `content/wiper-systems-010.yaml` — wiper-systems
- `content/wiper-systems-011.yaml` — wiper-systems
- `content/wiper-systems-012.yaml` — wiper-systems

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
