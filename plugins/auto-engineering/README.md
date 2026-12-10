# 汽车工程专家团（auto-engineering）

由 127 个汽车领域技能组装的 Team 型专家团，来源：https://gitee.com/standard-engineering/automotive-claude-code-agents

## 类型
Team 型（多角色协作团队），行业分类 02-Engineering（主要输出工程架构与技术方案，服务对象为工程团队）。

## 团队构成
- 主理人：齐驾驰（整车总师）
- 成员：高见远（架构平台）、严守安（安全合规）、毕验明（测试诊断）、陆行健（整车能量）、沈知驾（智能驾驶）、顾全典（知识工程）

## 技能
`skills/` 下挂载全部 127 个原技能包（86 个 `ac-*` 知识包 + 41 个 `aca-*` 角色代理），每个成员预加载与其领域最相关的 5 个。2026-12-10 补齐了仓库中此前遗漏的 22 个主题（含 ac-steering / ac-chassis / ac-braking / ac-suspension / ac-powertrain 等整车子系统）。

## 使用示例
- 我要分析一个汽车电子系统，请帮我组建团队并给出分析路径。
- 把这份客户规范整理成 ASPICE 需求并做双向追溯。
- 按 AUTOSAR 视角分析这个控制流和信号流，指出风险。

## 头像
头像位于 `avatars/`。如需替换：PNG/JPG，512×512，≤500KB。
