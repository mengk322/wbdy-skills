---
name: ac-knowledge-base
description: |
  汽车工程知识库，来源 automotive-claude-code-agents。覆盖 26 个主题、114 篇文档（工程流程3个、标准法规10个、技术专题11个、工具链2个），其中 22 个主题为「概览→概念→细节→参考→进阶」五层完整结构，4 个主题仅单篇。触发场景：ISO 26262 / ASPICE / SOTIF / ISO 21434 / UN R155 / 中国国标等标准条款查询，AUTOSAR Classic/Adaptive、BMS、传感器融合、HIL/SIL、OTA、CANoe 等技术专题学习，以及 CI/CD、代码评审、FMEA 流程落地。
description_en: |
  Automotive engineering knowledge base from automotive-claude-code-agents. 26 topics, 114 documents covering processes, standards, technologies and tools; 22 topics have full five-layer coverage. Use for standard clause lookup and technical topic study in automotive E/E engineering.
license: MIT
metadata:
  source: https://gitee.com/standard-engineering/automotive-claude-code-agents
  source-path: knowledge-base
  domain-zh: 汽车工程知识库
  file-count: 117
  pack-type: skill
---

# 汽车工程知识库

- 原始目录：`knowledge-base`
- 文件总数：**117**（114 篇 Markdown + 3 个辅助文件）
- 主题数：**26**
- 来源仓库：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 何时使用

需要查汽车电子/软件工程的标准条款、技术原理或工程流程时使用。比 `ac-*` 领域技能包更系统：
每个主题都是完整的五层结构，适合按需深挖，而不是零散先验。

典型问题：ASIL 分解怎么做、SOTIF 触发条件怎么定义、SecOC 报文如何配置、BMS SOC 估算有哪些方法、HIL 台架怎么搭、UN R155 对 OTA 有什么要求。

## 文档组织：五层递进

每个主题目录下固定 5 篇，按需取用，不必全读。完整主题为 5 篇，标「仅单篇」的主题源仓库未补齐：

| 文件 | 层次 | 内容 |
|---|---|---|
| `1-overview.md` | 概览 | 是什么、解决什么问题、关键结论 |
| `2-conceptual.md` | 概念 | 术语、原理、模型之间的关系 |
| `3-detailed.md` | 细节 | 条款、参数、实现要点 |
| `4-reference.md` | 参考 | 速查表、接口、配置项 |
| `5-advanced.md` | 进阶 | 边界条件、常见坑、工程权衡 |

**推荐读法**：先 `1-overview.md` 判断是否对题 → 对上了读 `3-detailed.md` 拿具体条款/参数 → 需要速查看 `4-reference.md` → 踩坑或做方案权衡再翻 `5-advanced.md`。

## 主题清单

### 工程流程（`content/processes/`，3 个主题）

| 主题 | 目录 | 篇数 | 完整度 |
|---|---|---:|---|
| CI/CD for Automotive Software | `content/processes/ci-cd/` | 5 | 五层完整 |
| Code Review for Automotive Software | `content/processes/code-review/` | 5 | 五层完整 |
| FMEA - Failure Mode and Effects Analysis | `content/processes/fmea/` | 5 | 五层完整 |

### 标准法规（`content/standards/`，10 个主题）

| 主题 | 目录 | 篇数 | 完整度 |
|---|---|---:|---|
| Automotive SPICE | `content/standards/aspice/` | 5 | 五层完整 |
| AUTOSAR Adaptive Platform | `content/standards/autosar-adaptive/` | 5 | 五层完整 |
| AUTOSAR Classic Platform | `content/standards/autosar-classic/` | 5 | 五层完整 |
| China Regulatory | `content/standards/china-regulatory/` | 1 | 仅单篇 |
| China Standards | `content/standards/china-standards/` | 1 | 仅单篇 |
| ISO/SAE 21434 | `content/standards/iso21434/` | 5 | 五层完整 |
| ISO 26262 - Functional Safety for Road Vehicles | `content/standards/iso26262/` | 5 | 五层完整 |
| MISRA C/C++ - Coding Standards for Safety-Critical Software | `content/standards/misra/` | 5 | 五层完整 |
| ISO 21448 (SOTIF) | `content/standards/sotif/` | 5 | 五层完整 |
| UN R155 | `content/standards/unr155/` | 5 | 五层完整 |

### 技术专题（`content/technologies/`，11 个主题）

| 主题 | 目录 | 篇数 | 完整度 |
|---|---|---:|---|
| Autonomous Driving | `content/technologies/autonomous-driving/` | 5 | 五层完整 |
| Battery Management System (BMS) | `content/technologies/bms/` | 5 | 五层完整 |
| Digital Twin | `content/technologies/digital-twin/` | 5 | 五层完整 |
| EV Charging | `content/technologies/ev-charging/` | 5 | 五层完整 |
| Hardware-in-the-Loop (HIL) Testing | `content/technologies/hil-testing/` | 5 | 五层完整 |
| Kubernetes for Automotive | `content/technologies/kubernetes/` | 1 | 仅单篇 |
| OTA Updates | `content/technologies/ota-updates/` | 5 | 五层完整 |
| Sensor Fusion | `content/technologies/sensor-fusion/` | 5 | 五层完整 |
| Software-in-the-Loop (SIL) Testing | `content/technologies/sil-testing/` | 5 | 五层完整 |
| V2X Communication | `content/technologies/v2x/` | 5 | 五层完整 |
| Yocto Project | `content/technologies/yocto/` | 5 | 五层完整 |

### 工具链（`content/tools/`，2 个主题）

| 主题 | 目录 | 篇数 | 完整度 |
|---|---|---:|---|
| Vector CANoe | `content/tools/canoe/` | 5 | 五层完整 |
| SocketCAN - Linux CAN Networking Stack | `content/tools/socketcan/` | 1 | 仅单篇 |

### 索引与说明

- `content/INDEX.md` — 全库总索引，含主题导航
- `content/README.md` — 知识库说明与使用约定
- `content/create_remaining_kb.sh` — 原始仓库辅助脚本（未在本技能中使用）

## 说明

- 原文为英文技术文档，术语按 AUTOSAR / ISO 原文保留，不翻译专有名词。
- 22 个主题为五层完整文档；4 个主题源仓库仅有单篇（`china-regulatory` 1.3KB、`china-standards` 3.6KB、`kubernetes` 与 `socketcan` 各 1 篇概览），不要指望它们覆盖完整。
- 内容由开源仓库提供，仅作学习与工程参考。标准条款号、ASIL 判定、法规结论请以正式发布文本为准。
- 与本包并存的 `ac-*` 领域技能包是「按领域切片」，本包是「按主题分层」，两者互补。
