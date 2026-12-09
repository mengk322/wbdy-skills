# 汽车领域技能包（automotive-claude-code-agents）

来源：https://gitee.com/standard-engineering/automotive-claude-code-agents

本次转化：技能包 64 个，智能体 41 个。（已执行瘦身：删除模板空壳文件，保留全部实质内容）

命名规则：`ac-<技能目录名>` 为技能包，`aca-<分类名>` 为智能体角色定义。
补充：`ac-knowledge-base` 来自源仓库 `knowledge-base/`，非 `skills/` 目录。

## 技能包

| 技能名 | 领域 | 文件数 |
|---|---|---:|
| `ac-adas` | ADAS 工程 | 10 |
| `ac-advanced-materials` | 车用先进材料 | 25 |
| `ac-automotive-adas` | ADAS 感知与规控 | 7 |
| `ac-automotive-ai-ecu` | AI ECU 与边缘推理 | 5 |
| `ac-automotive-china-l2-adas-compliance` | 中国 L2 组合驾驶辅助合规 | 1 |
| `ac-automotive-china-l3-ads-compliance` | 中国 L3 自动驾驶合规 | 1 |
| `ac-automotive-china-parking-compliance` | 中国泊车系统合规 | 1 |
| `ac-automotive-china-standards-overview` | 中国汽车标准体系总览 | 1 |
| `ac-automotive-cybersecurity` | 汽车网络安全 ISO/SAE 21434 | 6 |
| `ac-automotive-dfm-benchmarking` | 驾驶员基础模型 DFM 基准评测 | 1 |
| `ac-automotive-diagnostics` | 汽车诊断 UDS/DoIP | 8 |
| `ac-automotive-e2e-safety-analysis` | 端到端自动驾驶安全分析 | 1 |
| `ac-automotive-ecu-systems` | ECU 系统与底层软件 | 9 |
| `ac-automotive-hpc` | 高性能计算 HPC 平台 | 5 |
| `ac-automotive-ml` | 汽车机器学习 | 7 |
| `ac-automotive-powertrain-chassis` | 动力总成与底盘控制 | 7 |
| `ac-automotive-protocols` | 车载通信协议 | 9 |
| `ac-automotive-safety` | 功能安全 ISO 26262 | 7 |
| `ac-automotive-scenario-driven-testing` | 场景驱动测试评价 | 1 |
| `ac-automotive-sdv` | 软件定义汽车 SDV | 6 |
| `ac-automotive-sotif-audit` | SOTIF 审核评估 | 1 |
| `ac-automotive-sotif-hazard-scenario` | SOTIF 危险场景构建 | 1 |
| `ac-automotive-sotif-highway-testing` | 高速公路 SOTIF 测试 | 1 |
| `ac-automotive-v2x` | 车联网 V2X | 6 |
| `ac-automotive-workflow` | 汽车开发工作流 | 3 |
| `ac-automotive-zonal` | 区域控制器与中央计算架构 | 11 |
| `ac-autosar` | AUTOSAR 架构 | 2 |
| `ac-battery` | 电池系统 | 7 |
| `ac-battery-lifecycle` | 电池全生命周期管理 | 21 |
| `ac-calibration` | 标定工程 | 57 |
| `ac-charging-infrastructure` | 充电基础设施 | 20 |
| `ac-china-standards` | 中国汽车强制性国家标准 | 10 |
| `ac-cloud-native` | 云原生与微服务 | 7 |
| `ac-cockpit-interior` | 智能座舱与内饰 | 25 |
| `ac-crash-avoidance` | 碰撞避免与 AEB | 10 |
| `ac-diagnostics` | 诊断工程 | 21 |
| `ac-driver-monitoring` | 驾驶员监控 DMS | 20 |
| `ac-dynamics` | 车辆动力学 | 1 |
| `ac-embedded` | 嵌入式实时系统 | 1 |
| `ac-ev-tools` | 电动车工具链 | 5 |
| `ac-hardware-safety` | 硬件安全 | 4 |
| `ac-hil-sil` | HIL/SIL 测试 | 10 |
| `ac-hydrogen-fuelcell` | 氢燃料电池 | 15 |
| `ac-infotainment` | 信息娱乐系统 | 18 |
| `ac-knowledge-base` | 汽车工程知识库 | 117 |
| `ac-kubernetes` | K8s 平台 | 10 |
| `ac-logging` | 日志系统 | 1 |
| `ac-manufacturing` | 制造与产线 | 40 |
| `ac-mbd` | 模型驱动开发 | 6 |
| `ac-middleware` | 中间件与通信中间件 | 7 |
| `ac-network` | 车载网络 | 2 |
| `ac-occupant-safety` | 乘员保护 | 10 |
| `ac-oem-decision-making` | OEM 决策与产品规划 | 20 |
| `ac-project-management` | 项目管理与 ASPICE | 2 |
| `ac-qnx` | QNX 平台 | 2 |
| `ac-quantum-computing` | 量子计算在汽车的应用 | 8 |
| `ac-regulatory-compliance` | 法规与准入合规 | 20 |
| `ac-retail-aftermarket` | 售后与零售 | 25 |
| `ac-safety-analysis` | 安全分析方法 FMEA/FTA | 4 |
| `ac-satellite-connectivity` | 卫星通信 | 8 |
| `ac-security` | 安全工程 | 18 |
| `ac-sotif` | SOTIF 工程 | 15 |
| `ac-testing` | 测试工程 | 8 |
| `ac-uam-evtol` | 飞行汽车 eVTOL | 10 |

## 智能体

| 技能名 | 领域 | 文件数 |
|---|---|---:|
| `aca-adas` | ADAS 工程 | 5 |
| `aca-ai-ecu` | AI ECU 与边缘 AI | 8 |
| `aca-automotive-workflow` | 汽车开发工作流 | 4 |
| `aca-autosar` | AUTOSAR 架构 | 1 |
| `aca-battery` | 电池系统 | 3 |
| `aca-calibration` | 标定工程 | 1 |
| `aca-china-compliance` | 中国合规 | 1 |
| `aca-cloud` | 云端架构 | 6 |
| `aca-cockpit` | 智能座舱 | 6 |
| `aca-core` | 核心工程代理 | 3 |
| `aca-cybersecurity` | 网络安全 | 8 |
| `aca-diagnostics` | 诊断工程 | 3 |
| `aca-ev-systems` | 电动化系统 | 6 |
| `aca-functional-safety` | 功能安全工程 | 10 |
| `aca-hardware-safety` | 硬件安全 | 1 |
| `aca-hpc-platform` | HPC 平台 | 4 |
| `aca-kubernetes` | K8s 平台 | 1 |
| `aca-logging` | 日志系统 | 1 |
| `aca-mbd` | 模型驱动开发 | 3 |
| `aca-ml-analytics` | 机器学习与分析 | 8 |
| `aca-oem` | OEM 主机厂 | 8 |
| `aca-orchestration` | 多智能体编排 | 41 |
| `aca-powertrain-chassis` | 动力与底盘 | 2 |
| `aca-product-owner` | 产品负责人 | 2 |
| `aca-project-management` | 项目管理与 ASPICE | 7 |
| `aca-qnx` | QNX 平台 | 1 |
| `aca-safety` | 安全工程 | 3 |
| `aca-sdv-platform` | 软件定义汽车平台 | 8 |
| `aca-security` | 安全工程 | 10 |
| `aca-services` | 服务架构 SOA | 2 |
| `aca-sotif` | SOTIF 工程 | 2 |
| `aca-specialists` | 专项技术专家 | 5 |
| `aca-testing` | 测试工程 | 13 |
| `aca-tier1` | Tier1 供应商 | 5 |
| `aca-tier2` | Tier2 供应商 | 2 |
| `aca-tier3` | Tier3 供应商 | 1 |
| `aca-toolchain` | 工具链 | 2 |
| `aca-tools` | 工程工具 | 3 |
| `aca-v2x` | V2X 工程 | 3 |
| `aca-vehicle-systems` | 整车系统 | 10 |
| `aca-zonal-architecture` | 区域架构 | 8 |

## 卸载

删除 `~/.workbuddy/skills/` 下所有 `ac-` 与 `aca-` 前缀目录，以及本索引文件即可。
