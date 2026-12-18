# Gateway Monitoring｜当前状态

**2026-12-18 · P2 / P3 并行准备小型生产集群试点。** 最近一次归档的现场验证为 2026-11-23 单节点 POC。本次为仓库复核及文档更新，未连接目标 VM、Fabric 或 Eventhouse，未启动 P4。

## 当前唯一下一步

按[小型集群试点指南第 1 步](docs/SMALL_CLUSTER_PILOT.md)选出一个有代表性的 Node，**先只读清点**业务量、活动 Report、历史文件、Temp、资源与已有任务，确认目标和可发送范围。先从隔离副本检验原版 Report，再决定是否在一个节点启用移动活动日志的采集。V2 另见 GW-011，不是本轮前置条件。

| 阶段 | 结论与证据 | 仍缺什么 |
| --- | --- | --- |
| P0 功能链路 | [单节点 POC](docs/POC_STATUS.md) 跑通 NodeInfo、Heartbeat、8 类 Performance Report 和原版报表 | CopyExecutionReport 无样本，Basic Logs 仅有[方案研究](docs/BASIC_LOGS_COMPARISON.md) |
| P1 指定解析项 | [Streaming](evidence/2026-11-20/STREAMING_FOLLOWUP_REVIEW.md) 32/32，[Aggregation](evidence/2026-11-20/AGGREGATION_FOLLOWUP_REVIEW.md) 两边各 7 行、2 组键，[Mashup](evidence/2026-11-23/MASHUP_POSTCHECK_PASS_1105_REVIEW.md) 4/4。13 项新数据通过，已同步 fork | [字段清单](docs/FIELD_COVERAGE.md)列出 7 个 Raw 独有、3 个转换异常和 4 个样本全空字段。未回填历史，未验证新目标 |
| P2 采集可靠性 | [VM 快照](evidence/2026-11-23/GW002_VM_RECURSIVE_FOLLOWUP_20261123.md)、[同路径 Move 测试](evidence/2026-11-23/GW002_T1_SAME_PATH_MOVE_RESULT.md)、[Mock 重发](evidence/2026-11-23/GW002_T2_OFFLINE_PARTIAL_BATCH_FAILURE_PASS.md) 已记录 | 核对源和 Raw、时延、业务影响、积压与异常。Mock 重发不证明真实重复，完整 Manifest 和批次幂等延期 |
| P3 试点准备 | [部署指南](docs/SMALL_CLUSTER_PILOT.md)、[只读 KQL 和验收表](docs/PILOT_CHECKS.md) 已编写 | 新 Workspace 实际版本、Notebook、保留和权限、历史边界、容量与回退均须现场核实 |
| P4 有限生产试点 | 尚未执行，仓库无已批准上线记录 | 分别记录副本、单节点 Live、多节点验证结论，不能用前一步代替后一步 |

[问题台账](tracking/ISSUES.md) · [路线图](tracking/ROADMAP.md) · [进展时间线](tracking/CHANGELOG.md) · [技术索引](docs/INDEX.md) · [证据](evidence/README.md)

<details>
<summary>2026-11-23 单节点 POC 历史详情（按当时记录保留，文中下一步已被上文替代）</summary>

| 工作项 | 当前结论 | 关键证据 / 限制 |
| --- | --- | --- |
| Gateway → Fabric → Report | **功能 POC 通过** | 曾观察到八类 Report Raw 连续出现，但未验证文件级不丢失、不重复 |
| QueryStreamingReport | **已部署，POC 功能 Passed** | 32/32 新 Parsed 两个 Duration 非空且与 Raw 数值一致，0 mismatch |
| QueryExecutionAggregationReport | **已部署，POC 功能 Passed** | Raw/Parsed 新样本各 7 行，组合 Key 2/2 对照、六项有值指标 0 mismatch；非 7/7 逐行对账 |
| **MashupEvaluationReport** | **POC 功能 Passed（2026-11-23 11:06–11:08 SGT）** | 新 Raw 2 Envelope / 4 行、Parsed 4 行，五项 Memory/Time 都是 4/4 非空，KeyCheck 4/4、0 签名差异、0 unmatched；Policy failures 0 observed。样本小，非文件级无丢失保证 |
| Mashup 数组形状/类型 | **2026-11-23 只读诊断完成** | 新 Raw 36 行；TotalBytes 44/44、TotalRows 35/35 个数组元素均可转 long；两数组共同存在 6/6 行长度相等；MaxIO 12/14 有小数 |
| Mashup 三个非必需字段 | **范围已决定：Deferred（GW-009）** | 元素语义/聚合规则未验证、MaxIO 的 long 与小数冲突；未来有实际需求时才重新评估，不影响其余必需字段验收 |
| **当前版本化 Report / Semantic Model 消费** | **未见对三个问题字段的直接引用** | 检查 GitHub Fabric Report JSON、可读 Semantic Model TMDL、KQL Dashboard JSON；**不证明已部署资产/二进制 PBIT/其他下游完全无依赖** |
| GitHub 正式 KQL Schema | **Streaming + Aggregation + Mashup 三个修复均已同步** | 仅已验证的三段 Parser Function 同步至 fork 正式 DatabaseSchema.kql；Mashup 对应 commit f4304485。Parsed Schema、Policy、Uploader、PROD 无本次变更 |
| 历史回填与 PROD 可靠性 | **未验收** | 历史 null、Uploader Manifest、重试幂等、Retention、Multi-Node、长期稳定性仍开放 |

## 2026-11-23 最新证据

- [Mashup 本地 MCP Shape Follow-up 原始脱敏报告](evidence/2026-11-23/gateway-mashup-shape-followup-20261123-0949-SGT.sanitized.md) · [独立技术评审](evidence/2026-11-23/MASHUP_SHAPE_FOLLOWUP_REVIEW.md)。3 份统计查询成功（查询 4/6 经 `floor(x,1.0)` 最小修正）；当前 GitHub 只读脚本已同步修正。
- 36 行中 TotalBytes 23 行（17 单、6 多）、TotalRows 12 行（4 单、8 多）；同现 6 行 6/6 等长。**结构不等于业务定义**；元素整数转换成功仅说明拆分在技术上可行。
- MaxIO 14 个值中 12 个包含小数；Kusto `real` 可承载浮点数，但**不是保证任意十进制值精确无损**。
- 本地 AI 的 Github Code Search 返回零不能证明无相关项目源码；检查仓库下的 Fabric Report/SM/Dashboard 可读文件未发现问题字段的**直接**消费。

## 2026-11-23 Mashup 最小 Precheck 新证据

- 用户提交本地 MCP 只读报告：五个目标 Memory/Time 指标（4 × 33/33、1 × 36/36）ConversionLoss 0、ChangedByCast 0，目标 Schema 17/17；当前 Live Function 仍旧版，Update Policy 仍 Transactional。参见 [独立评审](evidence/2026-11-23/MASHUP_MINIMAL_PRECHECK_REVIEW.md)。
- v2 Candidate 的函数体**与旧 Blocked Candidate 完全相同**，区别在三个非必需指标明确延期（GW-009）；该 Precheck 阶段尚未验证另外 12 列兼容性，已在下述单独 Gate 中补足。

## 2026-11-23 Mashup 12 列兼容性 Gate 结果

- 用户报告在 POC 原样只读执行 [compatibility.kql](kql/poc-parser-fix-20261117/value-checks/7-mashup-legacy-candidate-compatibility.kql)：**Legacy 36 / Candidate 36、DifferingSignatureGroups 0、UnmatchedRows 0、PASS**；五项目标字段的独立 Dry-run 也已通过。见 [验收证据](evidence/2026-11-23/MASHUP_LEGACY_CANDIDATE_COMPATIBILITY_PASS.md)。
- 经过独立评审，当前 POC **部署前功能 Gate 已通过**，已准备专门的 [P1 POC Candidate](kql/poc-parser-fix-20261117/candidates/4-parse_MashupEvaluationReport_P1_minimal_POC.kql) 与 [受控部署/回归 Runbook](kql/poc-parser-fix-20261117/controlled-rollout/MASHUP_RUNBOOK.md)；现有现场旧版 Rollback 文件已确认存在。
- **注意：这不是已部署，也不是 Mashup Postcheck Passed。** 事务性 Update Policy 风险、历史 Parsed null、GW-009 延期及 PROD 可靠性风险仍存在。

## 2026-11-23 Mashup POC 手工部署确认

- 用户报告已经在 Gateway Monitoring POC 手工执行 Candidate，提供实际 **RecordedAfterPatchUTC = `2026-11-23T02:39:15.4152749Z`**，附件 Function 导出显示 `parse_MashupEvaluationReport` 已使用 `mv-expand record = log` 及五项 Memory/Time 显式映射。见 [部署摘要证据](evidence/2026-11-23/MASHUP_MANUAL_DEPLOYMENT_20261123.md)。
- **只证明用户报告的 POC Function 已更新，Postcheck 尚未完成**；未独立验证部署后 Policy 状态、ingestion failures 与新 Raw / Parsed 值匹配。三项 GW-009 Deferred 不变。

## 2026-11-23 10:47–10:50 SGT Mashup 首轮 Postcheck 结论

- 用户提供本地 MCP 报告：Live Function 与 P1 Candidate 逐字节/规范化 SHA256 一致，Update Policy 仍 Enabled、Transactional、Source Raw、Query `parse_MashupEvaluationReport()`。
- PatchUTC `2026-11-23T02:39:15.4152749Z` 之后 **Raw 0 / Parsed 0，Keycheck `INCONCLUSIVE_NO_NEW_RAW`**；观察到相关 Policy Failure 0，但这不是成功摄入/无上传故障的证明。最新 Mashup Raw Envelope 发生在部署前约 13.2h。见 [独立评审](evidence/2026-11-23/MASHUP_POSTCHECK_1045_REVIEW.md)。
- 本轮仅本地 AI **只读查询**；不回滚、不再次运行 Candidate、不将 Mashup 标记 POC Passed、不更新正式 `DatabaseSchema.kql`。

## 2026-11-23 11:06–11:08 SGT Mashup Postcheck 功能验收 PASS

- 用户本地 Eventhouse MCP 只读报告：13 Gate `READY_FOR_POSTCHECK`、Mashup 新 Raw **2 Envelope / 4 Records**、其他 Report 18 Envelope；10 Summary Raw/Parsed 各 **4 行**，五项必需 Memory/Time 指标两层均 **4/4 非空**；11 KeyCheck **RawRows=4、ParsedRows=4、DifferingGroups=0、UnmatchedRows=0、PASS**；12 Policy failures **0 observed**。
- 前一轮现场 Function Body 与 Candidate 严格匹配、Policy Enabled/Transactional。**当前样本的 Mashup POC 功能通过**；和早先 Streaming、Aggregation 的功能 PASS 合计，P1 已定义三项 Parser 验收范围完成。见 [独立评审](evidence/2026-11-23/MASHUP_POSTCHECK_PASS_1105_REVIEW.md)。
- 已将 Mashup 已验证 Function 同步 fork 正式 `src/Gateway/Gateway Monitoring.KQLDatabase/DatabaseSchema.kql`（commit `f4304485`）；没有对现场 Eventhouse 再执行任何 DDL。历史 Parsed null 不回填，GW-009 三个指标仍 Deferred。
- **注意：** 4 条 Mashup 样本不能证明长期采集、源 CSV 至 Raw 的无遗漏或 Exactly-once；GW-002、GW-003、GW-004 等依然开放。

## 2026-11-23 P2 Uploader 可靠性源码审计

- 已由 ChatGPT **直接读取并分析 GitHub 源码**（不是交给本地 AI 判定）：`UploadGatewayLogs.psm1`、`Utils.psm1`、`Run-UploadGatewayLogs.ps1`。
- **原始静态风险分析（已由后续 P2-T1 修正）：** Report 扫描包括 Temp、已在 Temp 的文件对自身 `Move-Item`；但 2026-11-23 P2-T1 实测同路径 Move **成功**，故“同路径必失败”假设已排除。其它真正 Move 失败时 `fileReady=false` 仍无法阻止后续 Merge；Batch 无持久化 Checkpoint、HTTP 重试重复与归档确认是当前更重要的可靠性风险。
- 完整 [源码独立评审](evidence/2026-11-23/UPLOADER_SOURCE_RELIABILITY_REVIEW.md)，这是 **代码路径分析，不是已观察的故障**。

## 2026-11-23 POC Gateway VM 快照（用户只读执行）

- VM `RNGVMC0046` / PowerShell 7.6.10；Task `Gateway-UploadLogs` Running，LastTaskResult `267009`（0x41301，表示任务运行）。
- `Report\History` 顶层 88 文件 / 24.69 MB，8 种 Report 各 11；`Report` 顶层与 `Report\Temp` 顶层各 0；指定 `GatewayMonitoring.log` 路径未找到。**这些检查没有递归，也未核对当前 Task Action，不能直接得出 Temp 清空、无错误或上传无丢失结论**。见 [只读快照记录](evidence/2026-11-23/GW002_VM_READONLY_SNAPSHOT_20261123.md)。

## 2026-11-23 VM 递归补充检查已完成

- `Report` 全树递归枚举 `*Report_*.log`，只发现 **History 88 份**（8 类各 11），**没有匹配的 Source/Temp 文件**；这一点修正先前“顶层零条、子目录未知”的局限。按类型分类见 [递归快照证据](evidence/2026-11-23/GW002_VM_RECURSIVE_FOLLOWUP_20261123.md)。
- Task Action 通过脱敏条件检查：`Run-UploadGatewayLogs.ps1` / `Config.live-poc.json` 均匹配，Working Directory 已配置。当前无可观察的 Temp 故障案例；**不意味着风险已解除**。
- 不再重复无新信息的目录状态检查；下一步仅在隔离临时文件夹复现同路径 Move 的 PowerShell 行为。

## 2026-11-23 P2-T1 单项行为实测通过（修正源码风险判断）

- 用户在 POC VM PowerShell **7.6.10** 的独立 `$env:TEMP` 测试文件上，将 `Move-Item` 的 Source/Destination 均指定为同一完整路径；**Attempts=1，FileReady=True，FileStillExists=True，Error 为空**。
- 说明**同路径 Move 本身在当前环境不会触发失败**，我此前将其列为最优先可触发故障的假设不成立，应下调该具体风险优先级。源码中 Move 因其他原因失败后 `fileReady=false` 仍无法阻止 Merge 的分支仍存在，但不能凭本次结果证明有数据丢失。见 [P2-T1 实测](evidence/2026-11-23/GW002_T1_SAME_PATH_MOVE_RESULT.md)。
- **Collector Reliability 未验收**；下一步聚焦 HTTP Batch 失败后无持久化进度/幂等机制的风险，先核对 POC 实际 Retry 配置，不反复做同路径 Move 测试。

## 2026-11-23 POC Retry 配置已核实

- 用户在 VM 上只读确认 `Config.live-poc.json`：`ConfigFound=True`、`RetryConfigExists=True`、`MaximumRetryCount=3`、`RetryIntervalSec=1`；对应 `Utils.psm1:362–369` 的 HTTP 请求参数。原先怀疑配置缺失的风险**在本 POC 已排除**。见 [Retry 配置评审](evidence/2026-11-23/GW002_HTTP_RETRY_CONFIG_REVIEW_20261123.md)。
- PowerShell 自动重试是 HTTP 400–599/304 响应级重试（429 的 Retry-After 可能覆盖配置），**不是 Batch 进度 checkpoint 或端到端幂等机制**。核心未验证风险是已成功 Batch 在后续失败后整文件重传导致重复；不需再检查或调整 3/1 配置。

## 2026-11-23 P2-T2 部分 Batch 失败：重复发送已在 Mock 中复现

- 用户在 POC VM 通过**本地 `Utils.psm1` 的实际 `Add-LogToEventHub` 分批函数 + 内存 Mock `Add-MsgEventHub`** 完全离线测试：合成 CSV 2,001 行，首次 Run 成功“接受”第一批 2,000 行、第二批模拟失败；下一次运行从头重发；Mock 接受 Run1 2,000、Run2 2,000 + 1 行，`DuplicateBatchObserved=True`，第一批重复接受两次。见 [独立验收](evidence/2026-11-23/GW002_T2_OFFLINE_PARTIAL_BATCH_FAILURE_PASS.md)。
- **技术结论：应用层重复发送风险已获受控复现；未实测 Eventstream/Eventhouse 的真实重复摄入，更不能称端到端可靠性通过。** 原始函数没有持久化 Batch Checkpoint 或稳定去重 ID；HTTP Retry=3/1 无法填补这一缺口。未触碰实际网关日志、Task、配置、Eventhouse 或 PROD。
- T1 同路径 Move 成功、T2 部分失败重复发送已足够证明当前优先级，停止反复运行相同模拟；下一步重点转向最小幂等/对账设计与后续可验证门槛。

## 2026-11-23 GW-011：转换为单份 Spec 驱动的本地实施

- 用户已有本地 Power BI / MCP / Skills 开发环境，希望仅收到报告实现 `spec.md`，避免重复下载生成器和执行独立脚手架准备任务。
- 已基于原版 Report JSON、Semantic Model TMDL / DAX 和动态 M 参数，生成**一份独立英文实现规范 `Gateway_Monitoring_V2_SPEC.md`**，在当前 ChatGPT 对话提供下载；它包含五页蓝图、真实字段/Measures、主题与布局、筛选参数、错标指标修正、安全边界和明确的 Desktop/Live 验收要求。**该附件尚未提交 GitHub 源码树。**
- 后续工作模式：本地 AI **根据 Spec 实际构建独立 V2 PBIP 并返回文件/validation.md/截图**；ChatGPT 继续负责技术分析和最终验收，不再让用户单独操作之前的候选工程生成器。完成状态仍为**Spec 已交付，真实 PBIR/Live QA 待验证**，没有 PROD 或原版 Report 改动。

## 2026-11-23 Gateway Monitoring V2 Enhanced PBIR 工程内容候选

- 完成 Python Build 工具及 5 页 **158 个 Enhanced PBIR Visual JSON** 的内容包（本对话已提供可下载 ZIP，尚未提交 GitHub 源码）；利用现有 Semantic Model TMDL 的原字段进行绑定，Card/Slicer/Line/Table/Shape/TextBox 类型已经输出。
- 静态验证：Python 编译、5 页/158 Visual、JSON 解析、唯一 ID、可见区域、字段白名单、ZIP 完整性 **PASS**。修正 `# Nodes` 并非 Heartbeat 在线节点数，V2 UI 标为 **Nodes with queries**；P90 统一显示秒；没有把 QueryText 绑定到 Visual。
- **重要边界：** 这仍是带生成器的 PBIR **内容候选**。当前容器 npm Registry DNS 不通，未运行 `powerbi-report-author scaffold/validate`，也未在 Desktop 打开或连接真实 Semantic Model；不表示已有可发布 PBIP。见 [工程交付记录](docs/GATEWAY_REPORT_V2_ENGINEERING_HANDOFF_20261123.md)。
- **GW-011 下一步**：在授权工作站用微软官方 CLI scaffold + validate，取得结构校验结果，之后在 Desktop 实测 Overview + Dynamic M 参数；无须更改 Gateway Uploader、Eventhouse 或 PROD。

## 2026-11-23 Gateway Monitoring V2 设计反馈与下一工程关口

- 用户已查看五页交互原型并反馈**“看起来不错”**；据此暂定五页视觉与信息架构为 **V2 初版设计基线**，无需回到重新讨论整体风格。此反馈**不是**对可发布 Power BI Report 的技术验收。
- 下一工程任务仍为 **GW-011：建立独立 Enhanced PBIR/PBIP 并接入现有 Semantic Model；优先实现 Overview、验证 KPI 与 DirectQuery 动态 M 参数**。本助手当前运行环境的 npm Registry 网络/DNS 不通，未能安装官方 `@microsoft/powerbi-report-authoring-cli` 创建有效工程，因此**不声称 PBIR 已生成、验证或发布**。
- 不改原版 Report、Model、Eventhouse、Uploader 或 PROD；需要本地 Power BI Desktop/CLI 环境时仅将明确脚手架/文件操作交给本地工具执行，本助手负责架构、字段、DAX 与验收判断。

## 2026-11-23 Gateway Monitoring V2 五页 UI 原型已完成

- 已生成（本对话可下载）：**交互式 HTML Prototype**、**5 页可编辑 Draw.io 线框图**、Overview 截图、字段/实现说明与 ZIP 打包。通过本地无网络浏览器测试：5 页可切换，模拟 Period/Cluster/Node 筛选、主要趋势及表格正常渲染。**全部数字、Node 和 Error 为 synthetic demo data**，没有连接 Fabric 或访问用户实际模型。
- 五页：**Overview / Gateway Health / Query Performance / Failures & Diagnostics / Job Detail**。字段合同以当前 GitHub Semantic Model TMDL / KQL 定义为准，见 [V2 Field Contract](docs/GATEWAY_REPORT_V2_FIELD_CONTRACT.md)。
- **边界与下一项交付：** 这是经浏览器验证的 UI **设计原型**，**不是已验证 PBIP/PBIR**。现有上游报表是 PBIR-Legacy；需基于 Desktop/官方 CLI 的合法 Enhanced PBIR scaffold 再绑定 Live Model、完成真实视觉与数值验收。没有改动已部署 Report、Semantic Model、Eventhouse、Gateway Uploader 或 PROD。

## 2026-11-23 Report 消费审计与 V2 改版启动

- 直接读取 GitHub `src/Gateway/Gateway Monitoring.Report/report.json` 和对应 Semantic Model TMDL：**6 页、58 Visual**；原版模型四个 KQL 功能来源为 `GatewayNodeStatusWithInfo`、`SystemCounters`、`QueryExecutionUnified`、`QueryConnections`。
- **重要依赖关系：** 当前版本化模型**不直接引用** P1 新修复的 Streaming / QueryExecutionAggregation / Mashup 三表；这三项修复不会自动在原版报表新增指标。模型中的 `Query Avg. Execution ... (ms)` DAX 实际计算 P90 秒，有标签/单位不一致，需要 V2 修正。**尚未核实实际部署模型/报表与 GitHub 完全一致**；PBIT 是另一个二进制资产。
- 用户希望重新设计一版清晰易用的 Gateway Monitoring Report；新建 [V2 字段消费/页面蓝图](docs/GATEWAY_REPORT_V2_BLUEPRINT_20261123.md)，以 5 页独立报告为候选，不覆盖现有 POC Report，模型先复用、后按必要性扩展。新增 GW-011 独立跟踪。
- **本轮仅 GitHub 源码分析与蓝图，无 Live Semantic Model 连接、PBIP 文件生成、部署或 PROD 修改。**

## 2026-11-23 用户确认生产化优先级调整

- **P1 必需 Parser 修复已验收，不等于所有字段修复**：8 类 Gateway Performance Report 已在 `GatewayReports-Raw` 观察到；标准 Parsed 未保留全部 Raw-only 字段，GW-005 / GW-009 继续跟踪；`CopyExecutionReport` 缺少实际源样本，不能宣称已通过。Gateway Basic/Verbose/Additional Logs 不包含在当前 Performance Report Eventstream 上传范围，POC Lakehouse UploadLogs=false。
- **GW-010 单独 Deferred：** P2-T2 离线 Mock 复现部分 Batch 成功后再处理重复发送，但用户明确此类少见异常不是有限监控 Pilot 的最高优先级；保留风险证据，不需立即做 Batch Checkpoint/完全幂等改造。完整 Manifest GW-004 留长期增强，不再作为有限监控 Pilot 的默认硬前提。
- **更实际的 Pilot 前剩余工作**：确认实际报表必需字段及页面、代表性连续窗口数据新鲜度和无不可解释静默遗漏、Gateway 资源/业务影响、PROD 多节点与初次 Backfill 范围、QueryText 安全/RBAC、Raw 保留与回放、告警/回滚。见 [Readiness Gap](docs/PROD_READINESS_GAP_20261123.md) 和 [ADR-010](tracking/DECISIONS.md)。
- **边界：** 这是一项优先级和验收范围调整，并没有批准/开始 PROD Pilot，也没有修改 POC/PROD Uploader。

</details>
