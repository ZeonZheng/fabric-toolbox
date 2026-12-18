# Gateway Monitoring｜当前状态

**2026-12-18 · P2 / P3 并行准备小型生产集群试点。** 最近一次归档的现场验证为 2026-11-23 单节点 POC。本次为仓库复核及文档更新，未连接目标 VM、Fabric 或 Eventhouse，未启动 P4。

## 下一步

选出一个有代表性的 Node，**先只读清点**业务量、活动 Report、历史文件、Temp、资源与已有任务，确认目标和可发送范围。先从隔离副本检验原版 Report（[部署手册第 1–7 步](../docs/DEPLOYMENT_RUNBOOK.md)），再决定是否在一个节点启用移动活动日志的采集。V2 另见 GW-011，不是本轮前置条件。

| 阶段 | 结论与证据 | 仍缺什么 |
| --- | --- | --- |
| P0 功能链路 | [单节点 POC](../archive/poc/POC_STATUS.md) 跑通 NodeInfo、Heartbeat、8 类 Performance Report 和原版报表 | CopyExecutionReport 无样本，Basic Logs 仅有[方案研究](../reference/BASIC_LOGS_COMPARISON.md) |
| P1 指定解析项 | [Streaming](../archive/evidence/2026-11-20/STREAMING_FOLLOWUP_REVIEW.md) 32/32，[Aggregation](../archive/evidence/2026-11-20/AGGREGATION_FOLLOWUP_REVIEW.md) 两边各 7 行、2 组键，[Mashup](../archive/evidence/2026-11-23/MASHUP_POSTCHECK_PASS_1105_REVIEW.md) 4/4。13 项新数据通过，已同步 fork | [字段清单](../reference/FIELD_COVERAGE.md)列出 7 个 Raw 独有、3 个转换异常和 4 个样本全空字段。未回填历史，未验证新目标 |
| P2 采集可靠性 | [VM 快照](../archive/evidence/2026-11-23/GW002_VM_RECURSIVE_FOLLOWUP_20261123.md)、[同路径 Move 测试](../archive/evidence/2026-11-23/GW002_T1_SAME_PATH_MOVE_RESULT.md)、[Mock 重发](../archive/evidence/2026-11-23/GW002_T2_OFFLINE_PARTIAL_BATCH_FAILURE_PASS.md) 已记录 | 核对源和 Raw、时延、业务影响、积压与异常。Mock 重发不证明真实重复，完整 Manifest 和批次幂等延期 |
| P3 试点准备 | [部署指南](../docs/DEPLOYMENT_RUNBOOK.md)、[只读 KQL 和验收表](../reference/VALIDATION.md) 已编写 | 新 Workspace 实际版本、Notebook、保留和权限、历史边界、容量与回退均须现场核实 |
| P4 有限生产试点 | 尚未执行，仓库无已批准上线记录 | 分别记录副本、单节点 Live、多节点验证结论，不能用前一步代替后一步 |

[问题台账](ISSUES.md) · [路线图](ROADMAP.md) · [进展时间线](CHANGELOG.md) · [技术索引](../reference/README.md) · [证据](../archive/evidence/README.md)


[查看 11 月 23 日详细过程](../archive/poc/2026-11-23.md)
