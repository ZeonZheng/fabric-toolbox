# Eventhouse 只读核验和验收表

[回到部署步骤](../docs/DEPLOYMENT_RUNBOOK.md) · [字段清单](FIELD_COVERAGE.md) · [风险台账](../tracking/ISSUES.md)

以下 KQL 分段运行于**目标** KQL Database。仅做静态核对，尚未在目标试跑。将所有示例 GUID 替换为本次 Gateway **Member ID**，`2099` 的示例时间替换为本次**发送前至摄入稳定后**的 UTC 窗口，采用左闭右开。保留私有结果。先确认 `ingestion_time()` 对相关表有值，若为空，先核对 IngestionTime Policy 和可用观测方式，不能判为零摄入。到达时间为近似值，不等于业务事件时间。Raw 在 fork 定义中只留 1 天，应在本批完成后立即核对。

<a id="check-a"></a>

## A · 核实目标版本

1. 在 Fabric UI 核对两条 Eventstream 的源、运行状态、目标表和 Mapping，确认目标对应当前数据库。查看两条流的输入、输出和错误指标。
2. 分别执行 [Function 定义](../archive/kql/poc-parser-fix-20261117/mcp-handoff/01-live-parser-definitions.kql) 和 [三项 Policy](../archive/kql/poc-parser-fix-20261117/mcp-handoff/02-update-policies.kql)。对照 [DatabaseSchema.kql](../../../src/Gateway/Gateway%20Monitoring.KQLDatabase/DatabaseSchema.kql) 的三段函数，确认实际读取带 `(ms)` 和 `(byte)` 的 Raw Key，输出与目标 Schema 对齐。检查三条 Policy 来源为 `GatewayReports-Raw`，Enabled 和 Transactional 为 true。另用下列查询清点所有相关路由。fork 预期 10 条，额外路由须注明来源。
3. 查看库中 Raw、Heartbeat、Parsed 的实际 retention 和可恢复性。fork 的 1、7、3650 天仅供比对。确认访问范围、预算和本次保留期适合再上传。

```kusto
.show table * policy update
| where isnotempty(Policy)
| mv-expand p = parse_json(Policy)
| where tostring(p.Source) == "GatewayReports-Raw"
| project Route=tostring(p.Query), Enabled=tobool(p.IsEnabled),
          Transactional=tobool(p.IsTransactional)
| order by Route asc
```

## B · 对照 NodeInfo 与 Heartbeat

```kusto
let member = guid(00000000-0000-0000-0000-000000000000);
GatewayNodeInfoRaw
| where nodeId == member
| top 1 by logDate desc
| project nodeId, clusterId, clusterName, machine, version, logDate, Arrived=ingestion_time()
```

确认 `logDate` 为本次执行时间，值与内部清单一致。如结果为空，检查目标下 `GatewayNodeInfoRaw` 本次是否出现空 nodeId、SPN 能否列出目标 Cluster 的成员，以及初始化选择的文件。仅凭 Cluster 名称无法确认 Node 匹配。

```kusto
let member = guid(00000000-0000-0000-0000-000000000000);
GatewaysHeartbeat
| where GatewayId == member and ServerTimestampUTC > ago(10m)
| summarize Events=count(), FalseSignals=countif(Responding == false),
            LastSent=max(ServerTimestampUTC), LastArrived=max(ingestion_time()) by GatewayId
| extend AgeSeconds=datetime_diff('second',now(),LastSent)
```

连续刷新两次，确认时间递增。用配置间隔、实际延迟和时钟偏差判断。`GatewayNodeStatusWithInfo()` 依据心跳时间重新计算 Responding。即使 Gateway 进程不存在，Heartbeat 脚本仍可以发送 `Responding=false` 的消息。**有心跳不能代替业务刷新或进程健康检查。**

## C · Raw 逐节点与类型对账

```kusto
let t0 = datetime(2099-01-01T00:00:00Z);
let t1 = datetime(2099-01-01T01:00:00Z);
['GatewayReports-Raw']
| extend arrived=ingestion_time()
| where arrived >= t0 and arrived < t1
| where logType != "GatewayNodeInfo"
| mv-expand r=log
| extend member=toguid(tostring(r.GatewayObjectId))
| summarize RawRows=count(), FirstSent=min(logDate), LastArrival=max(arrived)
    by member, logType
| order by member asc, logType asc
```

先检查是否多出意外节点或空 ID，再取目标成员和源清单逐项对照。共享目标要排除其他发送者。`mv-expand` 后是展开行数，`count()` 直接用于 Raw 表会数到消息。另查空数组与缺失值：

```kusto
['GatewayReports-Raw']
| where ingestion_time() >= datetime(2099-01-01T00:00:00Z)
  and ingestion_time() < datetime(2099-01-01T01:00:00Z)
| summarize Messages=count(), EmptyOrMalformed=countif(coalesce(array_length(log),0)==0)
    by logType
```

## D · Parsed 覆盖及核心记录逐键核对

```kusto
let member = guid(00000000-0000-0000-0000-000000000000);
let t0 = datetime(2099-01-01T00:00:00Z);
let t1 = datetime(2099-01-01T01:00:00Z);
union withsource=SourceTable QueryStartReport, QueryExecutionReport,
    SystemCounterAggregationReport, QueryStreamingReport,
    QueryExecutionAggregationReport, MashupEvaluationReport,
    OpenConnectionReport, ConcurrentOperationAggregationReport, CopyExecutionReport
| where GatewayObjectId == member
| where ingestion_time() >= t0 and ingestion_time() < t1
| summarize ParsedRows=count() by SourceTable
| order by SourceTable asc
```

缺表时先查部署差异。无结果的类型与源清单交叉检查。`QueryStartReport` 会展开上下文，不要求 Raw 和 Parsed 行数相同。下面按单节点 QueryExecution 的业务键、结束时间、耗时和状态比较两边各组出现次数，保留重复次数。结果只有汇总。差异先排查窗口边界，再检查具体键。相同记录在两层同时重复，仍需源端清单发现。

```kusto
let member = guid(00000000-0000-0000-0000-000000000000);
let t0 = datetime(2099-01-01T00:00:00Z);
let t1 = datetime(2099-01-01T01:00:00Z);
let rawRows = ['GatewayReports-Raw']
| where logType == "QueryExecutionReport" and ingestion_time() >= t0 and ingestion_time() < t1
| mv-expand r=log
| where toguid(tostring(r.GatewayObjectId)) == member
| project req=toguid(tostring(r.RequestId)), qid=toguid(tostring(r.QueryTrackingId)),
          ended=todatetime(r.QueryExecutionEndTimeUTC), ms=tolong(r["QueryExecutionDuration(ms)"]),
          ok=tostring(r.Success), side="raw";
let parsedRows = QueryExecutionReport
| where GatewayObjectId == member and ingestion_time() >= t0 and ingestion_time() < t1
| project req=RequestId, qid=QueryTrackingId, ended=QueryExecutionEndTimeUTC,
          ms=QueryExecutionDuration_ms_, ok=Success, side="parsed";
union rawRows, parsedRows
| summarize nr=countif(side=="raw"), np=countif(side=="parsed") by req, qid, ended, ms, ok
| summarize RawRows=sum(nr), ParsedRows=sum(np), MismatchGroups=countif(nr!=np),
            MissingKeyGroups=countif(isnull(req) or isnull(qid) or isnull(ended)),
            RepeatedGroups=countif(nr>1 or np>1)
```

两边都有样本、无缺键且差异为零才可记录这组字段匹配。重复组需要解释。检查其他三项修复时参考 [Streaming](../archive/kql/poc-parser-fix-20261117/controlled-rollout/02-streaming-postdeploy-keycheck.kql)、[Aggregation](../archive/kql/poc-parser-fix-20261117/controlled-rollout/07-aggregation-postdeploy-keycheck.kql)、[Mashup](../archive/kql/poc-parser-fix-20261117/controlled-rollout/11-mashup-postdeploy-keycheck.kql) 的只读逻辑。先将历史时间换成本次窗口，在 Raw 展开与 Parsed 两侧都限制目标 Member ID。只比较 Raw 有值且业务含义明确的指标，记录分母。不要执行历史 DDL。

## E · 检查失败和页面

```kusto
.show ingestion failures
| where FailedOn >= datetime(2099-01-01T00:00:00Z) and FailedOn < datetime(2099-01-01T01:00:00Z)
| summarize Failures=count(), LastFailure=max(FailedOn)
    by Table, FailureKind, OriginatesFromUpdatePolicy
```

该结果是数据库相关失败线索，不能单独归因到本节点。权限不足、无可用记录与明确查到 0 条分别记录。对照 Eventstream、VM 任务及错误日志。核对原版页面时按**业务日期**，选一个已知查询检查 Jobs → Job Details 和 Queries。System Counters 用实际 AggregationEndTimeUTC。节点为空时先回查 B。

<a id="result"></a>

## 内部验收表 · 每个 Node 和窗口各填一份

| 项目 | 现场填入 | 判断办法 |
| --- | --- | --- |
| 目标及范围 | 日期、UTC 窗口、节点代号、Staging / Live、代码与实际版本、任务账号权限已核对 | 仅覆盖批准范围，确认未混入其他节点或旧批 |
| 基线与阈值 | 刷新成功率和耗时、CPU、内存、磁盘余量、Fabric 用量、允许延迟和积压时长 | 测试前记录基线及可接受偏差，再填实测峰值 |
| 输入与 Raw | 每类文件数、MiB、CSV 行数、事件时间、Raw 消息和展开行、空数组 | 只对可冻结的同一批次做精确数量对账，Live 用受控样本与趋势 |
| Parsed 与 Report | 类型、关键字段非空分母、差异、可复核业务事件、页面结果 | 没有无法解释的缺口，未触发类型标记无样本 |
| 运行和退出 | 心跳延迟、Temp 最老年龄、任务异常、Gateway 重建、摄入失败、是否回退、权限与数据清理 | 条件越界，按[停止和恢复](../docs/DEPLOYMENT_RUNBOOK.md)停止扩展并记录恢复证据 |
| 结论 | 通过 / 待补样 / 失败 / 未检查，限制和后续动作 | 副本通过不自动进入 Live，单节点结果不代表整个 Cluster |

现场表格、ID、主机名、日志、凭据、截图及原始查询结果只存内部。GitHub 仅归档脱敏后的范围、日期、指标和结论。
