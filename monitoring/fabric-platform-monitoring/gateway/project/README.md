# Gateway Monitoring｜项目入口

> **范围：** Microsoft Fabric Platform Monitoring / Gateway Monitoring；单节点 POC → 生产可行性验证。  
> **当前阶段：** P2 / P3 小型生产集群试点准备。未开始 P4。  
> **最后更新：** 2026-12-18（UTC+8，文档复核）  
> **工作分支：** `docs/gateway-monitoring-poc-20261112`（`main` 不修改）

## 第一次复现从这里开始

1. [小型集群部署指南](docs/SMALL_CLUSTER_PILOT.md) · 清点 → 副本 → 验证 → 可选单节点 Live → 扩展或回退。
2. [KQL 和验收表](docs/PILOT_CHECKS.md) · 每台 VM 单独记录。只做价值评估时可停在副本阶段。
3. [106 组字段去向](docs/FIELD_COVERAGE.md) · 区分 Raw、Parsed、原版 Report 和已知缺口。
4. [单节点 POC Runbook](docs/DEPLOYMENT_RUNBOOK.md) · 查历史截图对应的设置和实际故障，生产试点以第 1 项为准。

## 30 秒了解项目

- **P0 Functional POC 已完成：** Gateway VM → PowerShell Uploader → Eventstream → Eventhouse Raw / Parsed → Semantic Model → Power BI Report 的单节点功能链路已跑通；已观察到 8 类 Report、Heartbeat、NodeInfo。
- **P1 Data Correctness（本轮必需 Parser 范围）功能性 POC 已通过：** Streaming（新记录 32/32）、Aggregation（Raw/Parsed 各 7 行，复合 Key 2/2）、Mashup（2026-11-23 新 Raw/Parsed 各 4 行，五项目标 Memory/Time 指标 4/4，签名零差异）；三项修复均已在 POC 部署，**已验证逻辑同步 fork 正式 `DatabaseSchema.kql`**。见 [Mashup PASS](evidence/2026-11-23/MASHUP_POSTCHECK_PASS_1105_REVIEW.md) 和 [当前 STATUS](STATUS.md)。
- **范围保留：** Mashup `TotalBytes`、`TotalRows`、`MaxIODataBytesPerSecond` 已在 [ADR-009](tracking/DECISIONS.md) 确认非必需，转为 [GW-009 Deferred](tracking/ISSUES.md)，**不是已修复**；其余 Schema 覆盖缺口追踪 GW-005。
- **P2 Collector Reliability 是当前主阶段：** 现有 Uploader 使用文件 `Move → Temp → HTTP Batch → History`；上传 HTTP 201 与 Raw/Parsed 的功能性匹配都不能证明源文件无遗漏、不重复、故障可恢复。已做代码审查、VM 快照和隔离测试，仍需代表性窗口对账与资源观察。
- **P3 PROD Architecture / P4 Limited PROD Pilot 尚未完成或批准**；核对 Retention、Replay、多节点、安全与稳定性。完整 Manifest 与批次幂等按 ADR-010 延期。

## 快速导航（以此处为准）

| 问题 | 唯一权威入口 |
| --- | --- |
| **现在做到哪一步？我要做什么？** | [STATUS.md](STATUS.md) |
| 问题、风险与状态 | [tracking/ISSUES.md](tracking/ISSUES.md) |
| Phase 与进入 PROD 的验收条件 | [tracking/ROADMAP.md](tracking/ROADMAP.md) |
| 已决定事项与设计取舍 | [tracking/DECISIONS.md](tracking/DECISIONS.md) |
| 按日期追踪本次及历史进展 | [tracking/CHANGELOG.md](tracking/CHANGELOG.md) |
| 人员 / AI 接手需要的固定背景 | [AI_CONTEXT.md](AI_CONTEXT.md) |
| 架构、部署、排障等技术文档 | [docs/INDEX.md](docs/INDEX.md) |
| 实测证据、Eventhouse Overview、Schema 备份 | [evidence/README.md](evidence/README.md) |
| KQL Dry-run / Schema Check / Candidate / Rollback | [kql/poc-parser-fix-20261117/README.md](kql/poc-parser-fix-20261117/README.md) |
| 我们适配的 Notebook | [notebooks/](notebooks/) |

## 目录边界：我们的工作 vs 上游源码

- **我们的项目资产仅放在此 `project/` 下**：状态、问题、架构记录、验收、KQL 候选、证据、适配 Notebook。
- **上游项目保留原路径**：[`PowerShellScript/`](../PowerShellScript/)、[`TaskSchedulers/`](../TaskSchedulers/)、[`PBI Report/`](../PBI%20Report/)、[`src/Gateway/`](../../src/Gateway/)。
- fork 已修复 Heartbeat `$body → $msg`，另同步三处 KQL Parser；见 [差异清单](docs/UPSTREAM_CHANGES.md)。
- **GitHub 是工程资产与决策的 Source of Truth**；实际 Eventhouse 变更必须同步回 Git。Raw 样本、QueryText、Credentials、SAS Keys 和环境专属敏感数据不进入仓库。
- 此项目只需维护我们两人协作的记录；**不设置 Owner / Assignee、RACI、无意义的审批角色字段**。如未来加入多人再按需引入。

**阅读原则：** `STATUS` 只写现状和唯一下一步；`tracking` 写状态/决策/历史；`docs` 记录技术过程；`evidence` 只放有时间和来源的证据。避免一段信息在多个文件反复维护。

[返回 Gateway 目录](../README.md)
