---
name: ac-kubernetes
description: |
  汽车领域「K8s 平台」技能包，来源 automotive-claude-code-agents。覆盖 10 份参考文件（k8s / autoscaling、k8s / cluster / setup、edge / fleet / management、k3s / edge / deployment、vehicle / to / 云平台 / sync、helm / charts / creation）。触发场景：K8s 平台相关的架构设计、需求合规、诊断分析、标准查询、代码审查与测试验证任务。
description_en: |
  Automotive kubernetes skill pack from automotive-claude-code-agents. 10 reference files covering kubernetes. Use for automotive engineering tasks in this domain.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: skills/kubernetes
  domain-zh: K8s 平台
  file-count: 10
  pack-type: skill
---

# 汽车领域技能包：K8s 平台

- 原始目录：`skills/kubernetes`
- 文件总数：**10**（YAML 9 / Markdown 1 / 其他 0）
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

任务涉及 **K8s 平台** 时使用。典型场景：方案设计、标准条款查询、配置要点、代码审查、测试与评审。

## 内容获取

加载本技能后，用 Read 工具读取 `content/` 下的文件获取完整内容。文件较多时按文件名定位，不必全部读入。

### YAML 定义

- `content/cluster/k8s-autoscaling.yaml` — k8s / autoscaling
- `content/cluster/k8s-cluster-setup.yaml` — k8s / cluster / setup
- `content/edge/edge-fleet-management.yaml` — edge / fleet / management
- `content/edge/k3s-edge-deployment.yaml` — k3s / edge / deployment
- `content/edge/vehicle-to-cloud-sync.yaml` — vehicle / to / 云平台 / sync
- `content/helm/helm-charts-creation.yaml` — helm / charts / creation
- `content/monitoring/prometheus-setup.yaml` — prometheus / setup
- `content/security/pod-security-policies.yaml` — pod / 网络安全 / policies
- `content/service-mesh/istio-setup.yaml` — istio / setup

### Markdown 文档

- `content/README.md` — README

## 说明

本技能由开源仓库自动转化，仅作知识参考。标准条款、安全等级与合规结论请以正式发布文本为准。
