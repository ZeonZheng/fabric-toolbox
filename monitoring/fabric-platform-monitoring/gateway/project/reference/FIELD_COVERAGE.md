# Eventhouse 字段覆盖与原版 Report 使用清单

[项目现状](../tracking/STATUS.md) · [试点核验](VALIDATION.md) · [原始字段统计](../archive/evidence/2026-11-17/RawFieldInventory.export.csv) · [修复前审计](../archive/poc/SCHEMA_FIELD_MAPPING_AUDIT.md)

**2026-12-18 复核。** 用 11 月 POC 的 106 组 `logType × 字段` 对照 [fork Schema](../../../src/Gateway/Gateway%20Monitoring.KQLDatabase/DatabaseSchema.kql)、[原版 Report](../../../src/Gateway/Gateway%20Monitoring.Report/report.json) 和 [Semantic Model](../../../src/Gateway/Gateway%20Monitoring.SemanticModel/definition/tables)。Raw 数量来自 11 月 17 日归档，修复验证取自 11 月 20–23 日的其他窗口。无本日在线查询。该清单不代表已部署版本、PBIT、KQL Dashboard 或 V2 的全部消费情况。

| 层次 | 覆盖与限制 |
| --- | --- |
| Raw | 8 类 Performance Report 共 90 组，GatewayNodeInfo 16 组。102 组有非空值，4 组全空。Envelope 的 logType、logDate、log 和独立 Heartbeat 不计入 106 |
| 未进 Parsed | 7 组有值但没有目标列。QueryExecution 的分项读取、序列化耗时与已保留的合计耗时不同 |
| 转换异常 | Mashup 的 TotalBytes、TotalRows 是数组文本，MaxIODataBytesPerSecond 有小数而目标是 long。GW-009 延期，不按零处理。DataSourceKinds 和 DataSourcePaths 在目标表存在，Raw 未观察到同名键 |
| 已修复 | [Streaming 两项](../archive/evidence/2026-11-20/STREAMING_FOLLOWUP_REVIEW.md)、[Aggregation 六项](../archive/evidence/2026-11-20/AGGREGATION_FOLLOWUP_REVIEW.md)、[Mashup 五项](../archive/evidence/2026-11-23/MASHUP_POSTCHECK_PASS_1105_REVIEW.md) 通过新数据抽验。历史空值未自动回填 |
| 原版 Report | 6 页、58 个 Visual Container。8 类中应用 QueryStart、QueryExecution、SystemCounterAggregation。其余 5 类合计 58 组 Raw 字段、55 个 Parsed 列，均不在原版查询路径中，含 13 项已修复指标 |
| 其他路径 | CopyExecutionReport 有表和 Policy，未见实际样本。Basic、Verbose、Additional Logs 不能从上述链路推断已收集，见[服务日志对比](BASIC_LOGS_COMPARISON.md) |

## 如何判定“用到”

- 核对 Report 的查询、筛选、字段参数，以及模型的 DAX、M、关系与下游 KQL。页面列举引用示例，可能是筛选或条件格式。没有对应 TMDL 表的旧 `Queries`、`Logs` 引用不作为有效绑定。间接包括参数、联接、过滤或计算。仅 Model 表示模型有列，但未定位到有效页面消费。未接入表示在该 Raw 来源到目标页之间断开。**同名不代表同一来源。**
- `QueryExecutionUnified` 以 QueryStart 为左表，用 GatewayObjectId、RequestId、QueryTrackingId 联接。QueryStart.QueryType 映射为 OperationType。EvaluationContext 派生 ServiceName、CurrentActivityId、ItemId、QueryType、RootActivityId、SKU、WorkspaceId、HostContextType、ConnectionIds，其中 SKU、HostContextType 和派生 QueryType 未见明确有效页面绑定。QueryText 还会派生 Table，超大内容可能在上传时被替换。
- `QueryConnections` 从 QueryStart.DataSource 展开 kind/path。它没有读取 OpenConnectionReport 的结果。`SystemCounters` 通过字段参数选择 Min、Max 或 Average，对应度量还会读取 Logical Cores。
- `GatewayNodeInfoRaw` 另含 Envelope.logDate，作为最新元数据选择依据。`GatewaysHeartbeat` 的 7 列独立于下表。GatewayId、ServerTimestampUTC 用于节点关联及 Last Status Date。`GatewayNodeStatusWithInfo` 按时间重新计算 Responding，未沿用原始 Responding。ProcessName、StartTime、ProductVersion、FileVersion 未由该函数输出。

## 逐项清单

“有映射”仅表明 fork 有转换路径，未逐值验收。分数为当时 Raw 非空行数 / 出现行数，不能作为修复后的成功率。建议试点按节点和窗口重新抽样。

### QueryStartReport（8）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `DataSource` | 85/85 | 有映射 | `DataSource` | 页面 | Job Details 及 Query Connections |
| `EvaluationContext` | 85/85 | 有映射 | `EvaluationContext` | 派生 | ServiceName、RootActivityId、ItemId 等 |
| `GatewayObjectId` | 85/85 | 有映射 | `GatewayObjectId` | 间接 | 联接、筛选及 # Nodes |
| `QueryExecutionStartTimeUTC` | 85/85 | 有映射 | `QueryExecutionStartTimeUTC` | 页面 | Jobs、Job Details、Queries、Running Jobs |
| `QueryText` | 85/85 | 有映射 | `QueryText` | 仅 Model | 另派生 Table，未见有效页面引用 |
| `QueryTrackingId` | 85/85 | 有映射 | `QueryTrackingId` | 页面 | Job Details、Queries |
| `QueryType` | 85/85 | 有映射 | `OperationType` | 页面 | Job Details、Queries |
| `RequestId` | 85/85 | 有映射 | `RequestId` | 页面 | Job Details |

### QueryExecutionReport（17）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `DataProcessingDuration(ms)` | 73/85 | 有映射 | `DataProcessingDuration_ms_` | 页面 | Job Details |
| `DataProcessingEndTimeUTC` | 73/85 | 有映射 | `DataProcessingEndTimeUTC` | 仅 Model | 未见有效页面引用 |
| `DataReadingAndSerializationDuration(ms)` | 73/85 | 有映射 | `DataReadingAndSerializationDuration_ms_` | 页面 | Job Details |
| `DataReadingDuration(ms)` | 73/85 | Raw 独有 | `—` | 未接入 | 没有对应 Parsed 列 |
| `DataSerializationDuration(ms)` | 73/85 | Raw 独有 | `—` | 未接入 | 没有对应 Parsed 列 |
| `DataSource` | 85/85 | 有映射 | `DataSource` | 未接入 | 同名列取自 QueryStart 侧 |
| `ErrorMessage` | 12/85 | 有映射 | `ErrorMessage` | 页面 | Jobs、Job Details |
| `GatewayObjectId` | 85/85 | 有映射 | `GatewayObjectId` | 间接 | QueryExecutionUnified 联接键 |
| `QueryExecutionDuration(ms)` | 85/85 | 有映射 | `QueryExecutionDuration_ms_` | 页面 | Job Details |
| `QueryExecutionEndTimeUTC` | 85/85 | 有映射 | `QueryExecutionEndTimeUTC` | 页面 | Jobs、Job Details、Queries |
| `QueryTrackingId` | 85/85 | 有映射 | `QueryTrackingId` | 间接 | QueryExecutionUnified 联接键 |
| `QueryType` | 85/85 | 有映射 | `QueryType` | 未接入 | 同名列取自 QueryStart 侧 |
| `RequestId` | 85/85 | 有映射 | `RequestId` | 间接 | QueryExecutionUnified 联接键 |
| `SpoolingDiskReadingDuration(ms)` | 42/85 | 有映射 | `SpoolingDiskReadingDuration_ms_` | 页面 | Job Details |
| `SpoolingDiskWritingDuration(ms)` | 73/85 | 有映射 | `SpoolingDiskWritingDuration_ms_` | 页面 | Job Details |
| `SpoolingTotalDataSize(byte)` | 73/85 | 有映射 | `SpoolingTotalDataSize_byte_` | 页面 | Job Details |
| `Success` | 85/85 | 有映射 | `Success` | 页面 | Job Details、Queries、Running Jobs |

### SystemCounterAggregationReport（7）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `AggregationEndTimeUTC` | 3148/3148 | 有映射 | `AggregationEndTimeUTC` | 页面 | System Counters |
| `AggregationStartTimeUTC` | 3148/3148 | 有映射 | `AggregationStartTimeUTC` | 未接入 | SystemCounters 未输出 |
| `Average` | 3148/3148 | 有映射 | `Average` | 间接 | System Counters 度量和字段参数 |
| `CounterName` | 3148/3148 | 有映射 | `CounterName` | 页面 | System Counters |
| `GatewayObjectId` | 3148/3148 | 有映射 | `GatewayObjectId` | 间接 | 节点过滤与 lookup |
| `Max` | 3148/3148 | 有映射 | `Max` | 间接 | System Counters 度量和字段参数 |
| `Min` | 3148/3148 | 有映射 | `Min` | 间接 | System Counters 度量和字段参数 |

### GatewayNodeInfo（16）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `cloudDatasourceRefresh` | 1/1 | 有映射 | `cloudDatasourceRefresh` | 仅 Model | 未见有效页面引用 |
| `clusterId` | 1/1 | 有映射 | `clusterId` | 仅 Model | 未见有效页面引用 |
| `clusterName` | 1/1 | 有映射 | `clusterName` | 页面 | Cluster Name · Gateways |
| `contactInformation` | 0/1 | 源样本全空 | `contactInformation` | 仅 Model | 未见有效页面引用 |
| `cores` | 1/1 | 有映射 | `cores` | 仅 Model | 未见有效页面引用 |
| `customConnectors` | 1/1 | 有映射 | `customConnectors` | 仅 Model | 未见有效页面引用 |
| `logicalCores` | 1/1 | 有映射 | `logicalCores` | 页面 | Logical Cores · Gateways |
| `machine` | 1/1 | 有映射 | `machine` | 页面 | Node Name · Gateways |
| `memoryGb` | 1/1 | 有映射 | `memoryGb` | 页面 | Memory Gb · Gateways |
| `nodeId` | 1/1 | 有映射 | `nodeId` | 页面 | Gateway ID · Gateways |
| `osName` | 1/1 | 有映射 | `osName` | 页面 | OS Name · Gateways |
| `osVersion` | 1/1 | 有映射 | `osVersion` | 页面 | OS Version · Gateways |
| `status` | 1/1 | 有映射 | `status` | 仅 Model | 未见有效页面引用 |
| `type` | 1/1 | 有映射 | `type` | 仅 Model | 未见有效页面引用 |
| `version` | 1/1 | 有映射 | `version` | 页面 | Version · Gateways |
| `versionStatus` | 0/1 | 源样本全空 | `versionStatus` | 仅 Model | 未见有效页面引用 |

### QueryStreamingReport（12）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `DataSource` | 79/79 | 有映射 | `DataSource` | 未接入 | 原版 Model 未取此表 |
| `ErrorMessage` | 0/79 | 源样本全空 | `ErrorMessage` | 未接入 | 原版 Model 未取此表 |
| `GatewayObjectId` | 79/79 | 有映射 | `GatewayObjectId` | 未接入 | 原版 Model 未取此表 |
| `QueryTrackingId` | 79/79 | 有映射 | `QueryTrackingId` | 未接入 | 原版 Model 未取此表 |
| `RequestId` | 79/79 | 有映射 | `RequestId` | 未接入 | 原版 Model 未取此表 |
| `SpoolingDiskReadingDuration(ms)` | 73/79 | 修复后抽验 | `SpoolingDiskReadingDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `StreamingDelayDuration(ms)` | 73/79 | Raw 独有 | `—` | 未接入 | 没有对应 Parsed 列 |
| `StreamingDuration(ms)` | 73/79 | 修复后抽验 | `StreamingDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `StreamingPacketsDuration(ms)` | 73/79 | Raw 独有 | `—` | 未接入 | 没有对应 Parsed 列 |
| `StreamingStartTimeUTC` | 73/79 | 有映射 | `StreamingStartTimeUTC` | 未接入 | 原版 Model 未取此表 |
| `StreamingTrackingId` | 79/79 | Raw 独有 | `—` | 未接入 | 没有对应 Parsed 列 |
| `Success` | 73/79 | 有映射 | `Success` | 未接入 | 原版 Model 未取此表 |

### QueryExecutionAggregationReport（13）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `AggregationEndTimeUTC` | 55/55 | 有映射 | `AggregationEndTimeUTC` | 未接入 | 原版 Model 未取此表 |
| `AggregationStartTimeUTC` | 55/55 | 有映射 | `AggregationStartTimeUTC` | 未接入 | 原版 Model 未取此表 |
| `AverageDataProcessingDuration(ms)` | 47/55 | 修复后抽验 | `AverageDataProcessingDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `AverageQueryExecutionDuration(ms)` | 55/55 | 修复后抽验 | `AverageQueryExecutionDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `Count` | 55/55 | 有映射 | `Count` | 未接入 | 原版 Model 未取此表 |
| `DataSource` | 55/55 | 有映射 | `DataSource` | 未接入 | 原版 Model 未取此表 |
| `GatewayObjectId` | 55/55 | 有映射 | `GatewayObjectId` | 未接入 | 原版 Model 未取此表 |
| `MaxDataProcessingDuration(ms)` | 47/55 | 修复后抽验 | `MaxDataProcessingDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `MaxQueryExecutionDuration(ms)` | 55/55 | 修复后抽验 | `MaxQueryExecutionDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `MinDataProcessingDuration(ms)` | 47/55 | 修复后抽验 | `MinDataProcessingDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `MinQueryExecutionDuration(ms)` | 55/55 | 修复后抽验 | `MinQueryExecutionDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `QueryType` | 55/55 | 有映射 | `QueryType` | 未接入 | 原版 Model 未取此表 |
| `Success` | 55/55 | 有映射 | `Success` | 未接入 | 原版 Model 未取此表 |

### MashupEvaluationReport（17）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `AverageCommit(byte)` | 63/63 | 修复后抽验 | `AverageCommit byte` | 未接入 | 原版 Model 未取此表 |
| `AverageIODataBytesPerSecond` | 35/63 | 有映射 | `AverageIODataBytesPerSecond` | 未接入 | 原版 Model 未取此表 |
| `AveragePercentProcessorTime` | 42/63 | 有映射 | `AveragePercentProcessorTime` | 未接入 | 原版 Model 未取此表 |
| `AverageWorkingSet(byte)` | 63/63 | 修复后抽验 | `AverageWorkingSet byte` | 未接入 | 原版 Model 未取此表 |
| `ConnectionId` | 63/63 | 有映射 | `ConnectionId` | 未接入 | 原版 Model 未取此表 |
| `DataSource` | 63/63 | Raw 独有 | `—` | 未接入 | 没有对应 Parsed 列 |
| `EndTimeUTC` | 63/63 | 有映射 | `EndTimeUTC` | 未接入 | 原版 Model 未取此表 |
| `GatewayObjectId` | 63/63 | 有映射 | `GatewayObjectId` | 未接入 | 原版 Model 未取此表 |
| `MaxCommit(byte)` | 63/63 | 修复后抽验 | `MaxCommit byte` | 未接入 | 原版 Model 未取此表 |
| `MaxIODataBytesPerSecond` | 35/63 | 转换异常 | `MaxIODataBytesPerSecond` | 未接入 | GW-009 延期 |
| `MaxPercentProcessorTime` | 42/63 | 有映射 | `MaxPercentProcessorTime` | 未接入 | 原版 Model 未取此表 |
| `MaxWorkingSet(byte)` | 63/63 | 修复后抽验 | `MaxWorkingSet byte` | 未接入 | 原版 Model 未取此表 |
| `QueryTrackingId` | 63/63 | 有映射 | `QueryTrackingId` | 未接入 | 原版 Model 未取此表 |
| `RequestId` | 63/63 | Raw 独有 | `—` | 未接入 | 没有对应 Parsed 列 |
| `TotalBytes` | 48/63 | 转换异常 | `TotalBytes` | 未接入 | GW-009 延期 |
| `TotalProcessorTime(ms)` | 63/63 | 修复后抽验 | `TotalProcessorTime` | 未接入 | 原版 Model 未取此表 |
| `TotalRows` | 12/63 | 转换异常 | `TotalRows` | 未接入 | GW-009 延期 |

### OpenConnectionReport（9）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `DataSource` | 63/63 | 有映射 | `DataSource` | 未接入 | 原版 Model 未取此表 |
| `ErrorMessage` | 0/63 | 源样本全空 | `ErrorMessage` | 未接入 | 原版 Model 未取此表 |
| `GatewayObjectId` | 63/63 | 有映射 | `GatewayObjectId` | 未接入 | 原版 Model 未取此表 |
| `OpenConnectionDuration(ms)` | 63/63 | 有映射 | `OpenConnectionDuration_ms_` | 未接入 | 原版 Model 未取此表 |
| `OpenConnectionStartTimeUTC` | 63/63 | 有映射 | `OpenConnectionStartTimeUTC` | 未接入 | 原版 Model 未取此表 |
| `OpenConnectionTrackingId` | 63/63 | 有映射 | `OpenConnectionTrackingId` | 未接入 | 原版 Model 未取此表 |
| `ProviderName` | 63/63 | 有映射 | `ProviderName` | 未接入 | 原版 Model 未取此表 |
| `RequestId` | 63/63 | 有映射 | `RequestId` | 未接入 | 原版 Model 未取此表 |
| `Success` | 63/63 | 有映射 | `Success` | 未接入 | 原版 Model 未取此表 |

### ConcurrentOperationAggregationReport（7）

| Raw 字段 | 非空 / 出现 | 解析状态 | Parsed 主列 | 原版消费 | 依据或页面 |
| --- | ---: | --- | --- | --- | --- |
| `AggregationEndTimeUTC` | 139/139 | 有映射 | `AggregationEndTimeUTC` | 未接入 | 原版 Model 未取此表 |
| `AggregationStartTimeUTC` | 139/139 | 有映射 | `AggregationStartTimeUTC` | 未接入 | 原版 Model 未取此表 |
| `Average` | 139/139 | 有映射 | `Average` | 未接入 | 原版 Model 未取此表 |
| `CounterName` | 139/139 | 有映射 | `CounterName` | 未接入 | 原版 Model 未取此表 |
| `GatewayObjectId` | 139/139 | 有映射 | `GatewayObjectId` | 未接入 | 原版 Model 未取此表 |
| `Max` | 139/139 | 有映射 | `Max` | 未接入 | 原版 Model 未取此表 |
| `Min` | 139/139 | 有映射 | `Min` | 未接入 | 原版 Model 未取此表 |
