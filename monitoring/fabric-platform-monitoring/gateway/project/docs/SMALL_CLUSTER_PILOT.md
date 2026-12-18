# 小型生产 Gateway Cluster 试点操作指南

**2026-12-18 · 供受控测试使用，尚未在目标集群执行。** 目的：用更有代表性的业务量验证监控效果和资源开销。先选一个有稳定业务的 Node。**第 1 步仅检查本机，第 2–6 步涉及配置或发送数据，第 7 步才允许考虑移动活动文件。** 各步按目标环境已有授权执行。未允许发送生产数据时，停在本机清点。

[当前状态](../STATUS.md) · [原单节点 POC 详细步骤](DEPLOYMENT_RUNBOOK.md) · [字段清单](FIELD_COVERAGE.md) · [只读核验和验收表](PILOT_CHECKS.md) · [故障处理](TROUBLESHOOTING.md)

| 想验证什么 | 做到哪一步 | 能得出的结论 |
| --- | --- | --- |
| 大一点的数据量在现有 Report 上有没有价值 | 1–6，在独立目标上上传有界副本 | 能看页面、检验字段与批量处理。不能证明连续采集稳定 |
| 采集对生产 Gateway 的影响 | 另行确认文件移动范围，做 7–8 | 只覆盖已测 Node、业务时段和负载 |
| 整个 Cluster 的可见性 | 每次增加一个 Node，重复验收 | 与预期成员清单逐一核对后才能判断覆盖 |

## 1 · 先清点 Node 和历史量，不运行 Uploader

在内部记录表填写目标 Cluster、各 Member ID、机器、试点时间、数据去向、允许的日志类型、保留期和停止阈值。确认没有另一个 Collector 在处理同一目录。建议先覆盖一个已知 Refresh 高峰和一个低峰，保留同类业务的刷新耗时、失败率、CPU、内存、磁盘空间、Fabric 用量基线。若有其他 Node，可作为对照。核实该节点确实承接业务。

在该 VM 使用 PowerShell 7。先执行第一段，检查服务身份、安装路径和模块。只在受控终端查看环境信息。

```powershell
$ErrorActionPreference = 'Stop'
$PSVersionTable.PSVersion
Get-CimInstance Win32_Service -Filter "Name='PBIEgwService'" |
    Select-Object Name, State, StartName, PathName
Get-Module -ListAvailable Az.Accounts,Az.Storage,DataGateway,MicrosoftPowerBIMgmt |
    Select-Object Name, Version
Get-ScheduledTask | Where-Object TaskName -like '*Gateway*' |
    Select-Object TaskPath, TaskName, State
```

在服务安装目录检查 `Microsoft.PowerBI.DataMovement.Pipeline.GatewayCore.dll.config` 的 `ReportFilePath`。按 **Gateway 服务账号**解析环境变量，确认目录中已有 CSV 格式的 `*Report_*.log`。无需为此打开 Additional logging。下段仅读文件元数据，按 Uploader 的匹配方式统计，另查残留 Temp。保留此 PowerShell 会话。

```powershell
$src = (Resolve-Path -LiteralPath (Read-Host '输入本节点真实 Report 目录绝对路径')).Path
$files = @(Get-ChildItem -File -Path "$src\*Report_*.log" -Exclude '*_f.log' -Recurse -ErrorAction Stop)
$files | Group-Object { ($_.Name -split '_')[0] } | ForEach-Object {
    [pscustomobject]@{ Type=$_.Name; Files=$_.Count
        MiB=[math]::Round(($_.Group | Measure-Object Length -Sum).Sum / 1MB,2)
        Nested=@($_.Group | Where-Object DirectoryName -ne $src).Count }
}
Get-PSDrive -PSProvider FileSystem | Select-Object Name, Free
```

**通过条件**：目录、成员身份、预计文件量和可用空间明确。空目录先核对路径和业务活动。无权访问、意外子目录、Temp 残留或历史量超预算时不要启用活动采集。`LastRun` 不筛选 Performance Report。`*_f.log` 以外的匹配文件，包括子目录里的旧副本和 Temp，都可能被处理。不要在扫描树下建备份目录。

## 2 · 确认 Fabric 目标，只做一次

**优先使用获准接收这批数据的隔离 Workspace。** 生产副本仍含敏感数据。先确认 QueryText、DataSource、ErrorMessage、标识符的访问、保留和清理策略。不要将生产数据直接送进个人 POC。副本与后续 Live 如有重叠，使用不同的隔离目标，或只使用已确认不重叠的输入。单靠日期筛选无法去重。

- **已有目标**：确认 Workspace、KQL Database、Eventstream、Report 和访问边界，跳过安装。对共享目标不要覆盖安装或直接执行整份 Schema。
- **全新目标**：在有可用 Fabric Capacity 且具备创建权限的目标 Workspace，按 [Installer Notebook](../notebooks/Jumpstart%20Installer%20-%20Gateway%20Monitoring.ipynb) 依次运行 `%pip install -q fabric-jumpstart`、`import fabric_jumpstart as jumpstart`、`jumpstart.install("fpm-gateway-monitoring")`。记录实际 package 版本、工作区和安装结果。失败或部分创建时先清点已有项，不直接重跑覆盖。**Jumpstart 不保证包含 fork 的三处 Parser 修复。**

| 应有对象 | 在哪里核对 |
| --- | --- |
| Fabric Platform Monitoring / Gateway Monitoring | Eventhouse 内的 KQL Database，检查表、Functions、Update Policies 和保留策略 |
| GatewayMonitoringReports | CustomEndpoint → `GatewayReports-Raw`，映射 `GatewayReports-Raw_mapping` |
| GatewayMonitoringHeartbeat | CustomEndpoint → `GatewaysHeartbeat`，映射 `GatewaysHeartbeat_mapping` |
| Gateway Monitoring Semantic Model / Report | 核对绑定关系，连接步骤见第 6 步 |

按[检查 A](PILOT_CHECKS.md#check-a)比对目标与 [fork Schema](../../../src/Gateway/Gateway%20Monitoring.KQLDatabase/DatabaseSchema.kql)。发现差异先记录。若需达到与 POC 同样的 13 项修复，先备份**目标当前** Function 定义和 Policy，走独立变更流程，逐个核对输出列名、顺序、类型，按新样本复测。不要把历史 `candidates/3-…`、POC 时间戳或旧 Rollback 用在新环境。未完成比对时不得把新装环境记为 P1 已通过。

## 3 · 每台 VM 准备一套独立运行目录

1. 以本次核对的 [代码快照](https://github.com/ZeonZheng/fabric-toolbox/tree/cf4029e4e72c2414909e0f2b9c8cae6c1a773c24/monitoring/fabric-platform-monitoring/gateway/PowerShellScript) 为参照。复制整个 `PowerShellScript` 的**内容**到本机专用空目录，保留 `modules`。运行目录、Staging、备份都在真实 Report 树外，彼此隔离。不要复制别的机器的 configs、state 或 Secret。
2. 执行账号需要读取脚本、模块、私有配置和写入本机 logs、configs、Staging 的权限。副本阶段只需要读取真实日志。核实该账号经代理可访问登录服务、Fabric REST 和两个 Eventstream 的 HTTPS 地址。检查脚本来源和模块，脚本会装载目录中的所有 `*.psm1`。NodeInfo 实际调用 `Az.Accounts`，即使关闭 Lakehouse 也要检查 `Connect-AzAccount`、`Set-AzContext` 和支持 `-AsSecureString` 的 `Get-AzAccessToken`。不要照 Setup 的模块提示盲装。
3. 验证监控 SPN 的租户设置和目标 Gateway Cluster Admin 范围。POC 使用该角色来读取成员信息，不能用 Workspace 权限替代。确认授权范围后，在目标 Workspace 导入并运行 [Setup Notebook](../notebooks/Gateway%20Monitoring%20Setup.ipynb)，填入变量 `TenatId` 和 `AppId`。每条 Eventstream 应找到唯一 CustomEndpoint。最终提交版仍需现场复测。
4. 将生成的 `builtin/config.json` 安全下载至运行目录 `configs\Config.json`。文件含 Eventstream 密钥，限制 ACL，处理 Notebook 和下载目录副本。确认 JSON 同时有 `ServicePrincipal.TenantId` 和兼容键 `TennatId`。检查 `HeartbeatInterval=30`、`ReportSendInterval=60`（秒，POC 起点），`EventHubs.UploadReports=true`，`Lakehouse.UploadReports=false`、`Lakehouse.UploadLogs=false`。分别检查 `Heartbeat` 和 `Reports` 两个连接的目标。`ReportRetention` 是本地 History 清理天数，Notebook 默认 10，POC 曾用 3650，必须按磁盘和保留要求另定。不要照搬。

## 4 · 只选已核准的稳定文件，显式指定 Staging

在独立、空的 Staging 目录中只放该节点的副本。优先选同一业务窗口的 QueryStartReport、QueryExecutionReport、SystemCounterAggregationReport，随后再补其他类型。**不要按文件名日期或只取最新文件来决定范围**。按 CSV 内实际 UTC 事件时间检查。若文件跨越获准窗口，先在受控位置用懂 CSV 引号和多行记录的工具生成有界副本，保留表头和类型前缀。没有合格的副本就暂停。避免直接复制仍在写入的文件。

| 日志类型 | 筛选副本使用的 CSV 事件时间（UTC） |
| --- | --- |
| QueryStartReport / QueryExecutionReport | QueryExecutionStartTimeUTC / QueryExecutionEndTimeUTC |
| SystemCounterAggregationReport、QueryExecutionAggregationReport、ConcurrentOperationAggregationReport | AggregationStartTimeUTC、AggregationEndTimeUTC，约定按结束时间落窗并保留起止 |
| QueryStreamingReport / OpenConnectionReport / MashupEvaluationReport | StreamingStartTimeUTC / OpenConnectionStartTimeUTC / EndTimeUTC |

记录窗口用 `[开始, 结束)`，相邻批次复用同一边界。跨窗的 QueryStart 与 Execution 先标记为待配对，不直接判断丢失。先检查实际 CSV 表头，时间列缺失或解析不明确时不发送。

下例只复制一个已核准的完整文件。若使用独立预处理的有界副本，将下方文件来源检查中的 `$src` 改为核准的预处理输出目录，始终保持它与 Staging 隔离。可对其他文件重复第二段。提前创建本机私有运行目录、`configs`、`logs` 和空 Staging。脚本示例须在本地核实路径，不包含实际目标地址。

```powershell
$root = (Resolve-Path -LiteralPath (Read-Host '运行目录')).Path
$stage = (Resolve-Path -LiteralPath (Read-Host '独立空 Staging 目录')).Path
foreach ($p in @($src,$stage,$root)) {
    $item = Get-Item -LiteralPath $p
    if (!$item.PSIsContainer -or !$item.Parent -or $item.LinkType) { throw '检查目录和链接' }
}
foreach ($a in @($src,$stage,$root)) {
    foreach ($b in @($src,$stage,$root)) {
        if ($a -ne $b -and $a.StartsWith(($b.TrimEnd('\')+'\'),[StringComparison]::OrdinalIgnoreCase)) { throw '目录嵌套' }
    }
}
if (($src -eq $stage) -or ($stage -eq $root) -or ($src -eq $root)) { throw '目录重复' }
if (Get-ChildItem -LiteralPath $stage -Force) { throw '需要空 Staging' }
Set-Location -LiteralPath $root
Get-Command Connect-AzAccount,Set-AzContext,Get-AzAccessToken
$approvedFiles = @{}
```

```powershell
$f = Get-Item -LiteralPath (Read-Host '已核准的稳定文件完整路径')
if ($f.DirectoryName -ne $src -or $f.Name -notlike '*Report_*.log' -or
    $f.Name -like '*_f.log' -or $f.LinkType -or $f.PSIsContainer) { throw '文件不在选择范围' }
$dest = Join-Path $stage $f.Name
[IO.File]::Copy($f.FullName,$dest,$false)
if ((Get-FileHash -LiteralPath $dest).Hash -ne (Get-FileHash -LiteralPath $f.FullName).Hash) {
    throw '副本有变化，隔离本批并重新选样'
}
$approvedFiles[$f.Name] = (Get-FileHash -LiteralPath $dest).Hash
Import-Csv -LiteralPath $dest | Group-Object GatewayObjectId | Select-Object Name,Count
```

在私有清单中按文件登记 hash、类型、CSV 行数、事件时间范围，核对所有 `GatewayObjectId` 均为预期 **Member ID**。大文件控制读盘开销。确认没有 Junction、其他账号写入或额外文件。执行初始化：

```powershell
.\Setup-UpdateConfiguration.ps1 -configFilePath .\configs\Config.json
```

已安装模块选 N。更改路径选 Y，**填入上述 Staging 的绝对路径**。Setup 会递归取最小文件推断 ID，空文件、错节点都会干扰判断。输入 Client Secret **Value**，在本机生成 DPAPI 密文。使用同一会话做发送前检查：

```powershell
$c = Get-Content -LiteralPath .\configs\Config.json -Raw | ConvertFrom-Json
$expected = Read-Host '预期 Gateway Member ID'
$expected = [guid]$expected
if ($expected -eq [guid]::Empty -or [guid]$c.GatewayId -ne $expected) { throw '节点 ID 不符' }
if (@($c.GatewayLogsPath).Count -ne 1 -or $c.GatewayLogsPath[0] -ne $stage) { throw '路径不是独立 Staging' }
$batch = @(Get-ChildItem -LiteralPath $stage -Force)
if (!$approvedFiles.Count -or $batch.Count -ne $approvedFiles.Count) { throw '副本清单异常' }
foreach ($file in $batch) {
    if ($file.PSIsContainer -or $file.LinkType -or !$approvedFiles.ContainsKey($file.Name)) { throw '额外目录或文件' }
    if ((Get-FileHash -LiteralPath $file.FullName).Hash -ne $approvedFiles[$file.Name]) { throw '文件已变化' }
    $ids = @(Import-Csv -LiteralPath $file.FullName | Select-Object -ExpandProperty GatewayObjectId -Unique)
    if ($ids.Count -ne 1 -or [guid]$ids[0] -ne $expected) { throw '文件节点不符或无记录' }
}
if ($c.ReportRetention -le 0 -or $c.ReportSendInterval -le 0 -or $c.HeartbeatInterval -le 0) { throw '保留期或间隔不符' }
if ($c.Lakehouse.UploadReports -isnot [bool] -or $c.Lakehouse.UploadLogs -isnot [bool]) { throw '开关类型异常' }
if ($c.EventHubs.UploadReports -isnot [bool] -or !$c.EventHubs.UploadReports -or
    $c.Lakehouse.UploadReports -ne $false -or $c.Lakehouse.UploadLogs -ne $false) { throw '上传开关不符' }
if (!$c.ServicePrincipal.TenantId -or !$c.ServicePrincipal.AppId -or !$c.ServicePrincipal.SecretText) { throw 'SPN 配置不全' }
foreach ($name in 'Heartbeat','Reports') {
    $match = @($c.EventHubs.ConnectionStrings | Where-Object Report -eq $name)
    if ($match.Count -ne 1 -or !$match[0].EventHubConnectionString) { throw '检查连接' }
}
'结构检查通过。仍需在私有环境核对目标和凭据。'
```

## 5 · 分三次验证，暂不启用 Scheduled Task

逐条执行，每条都先通过[对应的 KQL 检查](PILOT_CHECKS.md)再继续。记下开始和结束 UTC。更换会话后须从留存的私有清单恢复路径、文件名和 hash，再复核配置，不要重复复制。

| 顺序 | 在运行目录执行 | 通过条件 |
| --- | --- | --- |
| 1 | `.\Get-DataGatewayInfo.ps1 -configFilePath .\configs\Config.json` | 检查 B。nodeId、Cluster、machine、version 与预期一致。脚本即使没匹配到成员也可能发送消息 |
| 2 | `.\Run-GatewayHeartbeat.ps1 -configFilePath .\configs\Config.json` | 检查 B。多次看到本节点新事件，核实 Gateway 进程与原始 Responding。检查后 Ctrl+C 停止手工进程 |
| 3 | `.\Run-UploadGatewayLogs.ps1 -configFilePath .\configs\Config.json` | 再确认路径是独立副本。等本批处理结束、Temp 无待处理文件、进入等待后 Ctrl+C。立即做 C–E |

**上传会移动并归档 Staging 文件。** 保存清单，必要时另留受控原始副本。既不要重复补拷，也不要仅凭 HTTP 201 或 History 判成功。若数据不足，增加另一个不重叠的、获准的业务窗口。

## 6 · 验证 Report 后先做一次决定

Semantic Model → Settings → Parameters，设 `KustoURL` 为目标 **Query URI**，`KustoDB` 为实际数据库名，更新 Data source credentials 或 Cloud Connection。确认 Report 绑定此 Model。日期按日志事件时间选，检查 Gateways、System Counters、Jobs、Queries、Job Details 和 Running Jobs。用一条已知 Refresh 对照节点、时间、状态和耗时。空闲时 Running Jobs 可为空。原版两个带 Avg./ms 标签的 Query 度量实际为 P90 秒，`# Nodes` 只统计有查询的节点。[字段消费说明](FIELD_COVERAGE.md)

**若仅需评估原版 Report 的价值，到这里即可结束。** 如果源端有记录而页面为空，先看检查 C–E，再查连接凭据、日期、Cluster/Node 筛选和 QueryStart/Execution 联接。不要因空图反复上传。

## 7 · 可选，确认活动文件移动范围后切换单节点

- 先关闭手工实例，备份已有 Task XML、配置及受影响日志到扫描树外，记录原状态、恢复方法和剩余空间。确认运行账号对活动目录具有经批准的 Move、写入、归档和清理权限。**若不允许移动活动文件，保持副本模式。**
- 切换前重新做第 1 步。全部匹配文件必须允许上传，排除已测试副本重复和未授权历史。原脚本没有日期 cutoff、Dry-run 或可靠的逐批断点。若不能保证范围，不切换。不要通过改 `state.json`、把旧文件藏到子目录或删除源文件来绕过。
- 若与副本使用不同目标，重复第 2–5 步的连接、身份和心跳核对，在独立运行目录生成配置。不要复用指向副本目标的连接。保留私有副本配置，另存 `configs\Config.live.json`，设唯一 `GatewayLogsPath` 为本节点真实 Report 目录。复核 Node ID、两条连接、开关和本地保留期。运行目录内共享 `configs\state.json`，不要并行启动多个实例。
- Task Scheduler 新建专用文件夹。三个 Task 先禁用自动触发，按下表逐个手动测试，再启用启动触发。Program 选择 PowerShell 7 的 `pwsh.exe` 完整路径，Start in 填运行目录。Arguments 使用 `-NoLogo -NoProfile -NonInteractive -File "<运行目录>\<脚本名>" -configFilePath "<运行目录>\configs\Config.live.json"`。替换所有占位符。按执行账号实际登录方式测试后台权限。

| Task | 脚本 | Trigger 与结果 |
| --- | --- | --- |
| Gateway-NodeInfo | `Get-DataGatewayInfo.ps1` | 启动时及每周，短任务完成后 Ready，核对本次新元数据 |
| Gateway-Heartbeat | `Run-GatewayHeartbeat.ps1` | 启动时，持续 Running |
| Gateway-UploadLogs | `Run-UploadGatewayLogs.ps1` | 最后启用，启动时，持续 Running |

三个 [XML 模板](../../TaskSchedulers/) 使用示例路径、默认配置和 `PT72H`。长任务取消 72 小时时限，选 Do not start a new instance，按本地规范设置失败通知和恢复。不要每分钟重复启动。记录任务 History，监看 `logs\GatewayMonitoring.log`、`logs\Heartbeat.log` 和实际 KQL 新鲜度。首次受控操作观察 Gateway 是否重建并继续写入、刷新是否正常、Temp 是否排空。

## 8 · 观察、扩展或退出

先看首批和下一次业务刷新，再覆盖典型高峰及低峰。建议单节点观察 24–48 小时，稳定后逐个加 Node，再观察 3–7 天，覆盖 72 小时边界。这些是建议窗口，非已有证据。逐台重做 1、3–7，共用已核准的 Live 目标，每台独立 ID、DPAPI、配置和本地目录。每次增加后检查所有已接入节点和业务基线。

**停止条件**：发现发错目标或节点、Gateway 刷新异常或日志不再重建、持续 Temp 积压、磁盘或资源越界、可复现的遗漏、摄入失败或新鲜度持续超出预设阈值。先停止扩展，再执行以下步骤。

1. 在 Task Scheduler 禁用本次新增任务的后续触发，先处理 Uploader。正常退出尽量等当前批结束，若业务受影响或发错目标立即停止。禁用触发后，另行确认运行实例、手工进程已结束。**不停止 PBIEgwService**。
2. 保存 Temp、History、state、任务记录和时间窗口到受控位置。不要清空 Temp、把归档覆盖回已重建的源文件或直接重跑。按文件和业务键对账，记录可能已接收的部分 Batch。
3. 恢复原有任务和配置，不恢复未知或不安全的动作。验证服务、日志增长、业务刷新、磁盘和目标端流量恢复预期。排查权限和数据暴露，按内部流程撤销试点专用访问和清理数据，避免影响共享 SPN 或连接。停止采集不会撤销已摄入数据。
4. 将结论填写到[内部验收表](PILOT_CHECKS.md#result)，记录通过范围、待查差异和下一步。公开仓库只记录脱敏结论。
