---
name: ac-adas
description: |
  汽车领域「ADAS 工程」技能包，来源 automotive-claude-code-agents。覆盖 10 份参考文件（mpc / controller、pid / controller、摄像头感知 / object / detection、lane / detection、激光雷达 / point / 云平台 / processing、毫米波雷达 / signal / processing）。触发场景：ADAS 工程相关的架构设计、需求合规、诊断分析、标准查询、代码审查与测试验证任务。
description_en: |
  Automotive adas skill pack from automotive-claude-code-agents. 10 reference files covering adas. Use for automotive engineering tasks in this domain.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: skills/adas
  domain-zh: ADAS 工程
  file-count: 10
  pack-type: skill
---

# 汽车领域技能包：ADAS 工程

- 原始目录：`skills/adas`
- 文件总数：**10**（YAML 10 / Markdown 0 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

任务涉及 **ADAS 工程** 时使用。典型场景：方案设计、标准条款查询、配置要点、代码审查、测试与评审。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/control/mpc-controller.yaml` — mpc / controller
- `content/control/pid-controller.yaml` — pid / controller
- `content/perception/camera-object-detection.yaml` — 摄像头感知 / object / detection
- `content/perception/lane-detection.yaml` — lane / detection
- `content/perception/lidar-point-cloud-processing.yaml` — 激光雷达 / point / 云平台 / processing
- `content/perception/radar-signal-processing.yaml` — 毫米波雷达 / signal / processing
- `content/perception/sensor-fusion-kalman.yaml` — sensor / fusion / kalman
- `content/planning/path-planning-astar.yaml` — path / 路径规划 / astar
- `content/prediction/trajectory-prediction.yaml` — trajectory / prediction
- `content/sensor-fusion-advanced.yaml` — sensor / fusion / advanced

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
