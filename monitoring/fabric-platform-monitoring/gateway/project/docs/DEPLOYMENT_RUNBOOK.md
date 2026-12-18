# Gateway Monitoring 部署指南

**目标**：在 Power BI 看到一台 Gateway 的节点信息、心跳、性能计数器和查询记录。第 1–7 步用日志副本验证，完成后即可看报表。第 8–9 步用于持续采集。

| 当前情况 | 从哪里开始 |
| --- | --- |
| 首次搭建 Fabric 监控环境 | [第 1 步](#step1) |
| 已有监控环境，接入另一个 Cluster 或 Node | 确认目标允许接收这批数据，从[第 2 步](#step2)开始 |
| 已在这台机器上用副本看到了报表 | [第 8 步](#step8) |

准备好目标 Fabric Workspace、监控用的 Entra App（SPN）、Gateway VM 和 PowerShell 7。确认上传范围与访问权限，日志可能含 QueryText、DataSource 和错误信息。操作时不要把配置、密钥或日志粘贴到 GitHub。

<a id="step1"></a>

## 第 1 步 · 在 Fabric 安装监控组件

**位置：Fabric → 目标 Workspace。每个监控环境只安装一次。**

1. 确认 Workspace 有可用 Capacity，当前账号有创建相关 Fabric Item 的权限。
2. 下载 [Jumpstart Installer Notebook](../notebooks/Jumpstart%20Installer%20-%20Gateway%20Monitoring.ipynb)，在 Workspace 中导入并打开。
3. 按顺序运行安装单元格。下方是对应命令，已运行 Notebook 就不用再执行一遍。

```python
%pip install -q fabric-jumpstart
```

```python
import fabric_jumpstart as jumpstart
jumpstart.install("fpm-gateway-monitoring")
```

**检查结果**：返回 Workspace，打开两个 Eventstream，确认数据目标如下。

| Eventstream | 目标 KQL Database 表 |
| --- | --- |
| GatewayMonitoringHeartbeat | GatewaysHeartbeat |
| GatewayMonitoringReports | GatewayReports-Raw |

还应看到 Fabric Platform Monitoring Eventhouse、Gateway Monitoring KQL Database、Semantic Model 和 Report。缺少组件时先查安装输出，不要直接启用 `update_existing=True`。Jumpstart 版本可能与 fork 的 Parser 不同，详细比对见[只读检查 A](../reference/VALIDATION.md#check-a)。

<a id="step2"></a>

## 第 2 步 · 在 Fabric 生成 Config.json

**位置：目标 Gateway Cluster 和目标 Workspace。**

1. 在 Manage connections and gateways 中检查目标 Cluster。POC 使用具有该 Cluster Admin 权限的 SPN 读取成员信息。确认目标授权和租户设置允许该 SPN 调用 Fabric API，记录要接入的 **Member ID**。它与 Cluster ID 用途不同。
2. 在目标 Workspace 导入仓库的 [Gateway Monitoring Setup.ipynb](../notebooks/Gateway%20Monitoring%20Setup.ipynb)。打开参数单元格，填写 `TenatId`（Notebook 中的原拼写）和 `AppId`。这里不用填 Client Secret。
3. 依次运行所有单元格。成功后在 Notebook 资源中找到 `builtin/config.json`，下载到受控位置。若提示找不到 CustomEndpoint，检查当前 Workspace、两个 Eventstream 名称及各自的 CustomEndpoint。
4. 检查下载的 JSON，先按下表设置。

| 字段 | 本次设置 |
| --- | --- |
| `ServicePrincipal.TenantId` / `AppId` | 本次 Tenant ID 和 App ID。保留兼容字段 `TennatId` |
| `HeartbeatInterval` / `ReportSendInterval` | 30 / 60 秒 |
| `EventHubs.UploadReports` | `true` |
| `EventHubs.ConnectionStrings` | 各有一条 Heartbeat 和 Reports 连接，核对其目标 |
| `Lakehouse.UploadReports` / `Lakehouse.UploadLogs` | 均为 `false`，本次只走 Eventstream |
| `ReportRetention` | 本地 History 保留天数，提交版默认 10。按磁盘空间和保留要求设置 |

**检查结果**：文件包含两条连接和正确的 TenantId。文件内有连接密钥，限制读取权限。仓库适配版 Notebook 仍需在本次 Workspace 实际验证。

## 第 3 步 · 在 Gateway VM 准备脚本和日志副本

**位置：目标 Node 的 PowerShell 7。以下命令在同一窗口依次执行。**

### 3.1 放好文件

将 [PowerShellScript](../../PowerShellScript/) 里的内容复制到这台机器的独立目录。下面以 `D:\GatewayMonitoring` 为例。路径不同只需先修改 `$root`，第 8 步的任务路径也要对应修改。

```powershell
$ErrorActionPreference = 'Stop'
$root = 'D:\GatewayMonitoring'
Set-Location -LiteralPath $root
$stage = Join-Path $root 'sample'
New-Item -ItemType Directory -Path '.\configs','.\logs',$stage -Force | Out-Null
Get-ChildItem -File *.ps1
Get-ChildItem -File .\modules\*.psm1
Get-Command Connect-AzAccount,Set-AzContext,Get-AzAccessToken
```

应看到 4 个 ps1 脚本，以及 `Utils.psm1`、`UploadGatewayLogs.psm1`。若找不到 Az 命令，先为实际执行账号准备 `Az.Accounts`，确认 `Get-AzAccessToken` 支持 `-AsSecureString`。把第 2 步的文件放到 `D:\GatewayMonitoring\configs\Config.json`。使用全新运行目录，不要覆盖正在运行的配置。

### 3.2 找到 Gateway 真正写日志的位置

```powershell
Get-CimInstance Win32_Service -Filter "Name='PBIEgwService'" |
    Select-Object State,StartName,PathName
```

按 PathName 找到安装目录，查看 `Microsoft.PowerBI.DataMovement.Pipeline.GatewayCore.dll.config` 的 `ReportFilePath`。其中 `%LOCALAPPDATA%` 属于 StartName 对应的服务账号。打开该账号的 Report 目录，应看到 `*Report_*.log`。不需要打开 Additional logging。

### 3.3 复制一个业务时段的日志

用资源管理器将同一节点、同一时段的以下文件**复制**到空的 `D:\GatewayMonitoring\sample`。只选已停止写入、允许整份上传的文件。保留原文件名。sample 必须与真实 Report 目录分开，不能是它的子目录或快捷链接。

| 选哪些文件 | 用来验证 |
| --- | --- |
| `QueryStartReport_*.log` 和 `QueryExecutionReport_*.log` | 一次已知的 Refresh 或 DirectQuery |
| `SystemCounterAggregationReport_*.log` | CPU、内存等计数器 |

按 CSV 内的事件时间选取并记下日期，文件名里的日期可能很旧。如果没有可用的稳定文件，先准备受控快照。不要把 Uploader 指向真实目录来代替这一步。

```powershell
$batch = @(Get-ChildItem -LiteralPath $stage -Force)
if (!$batch.Count) { throw 'sample 为空' }
foreach ($f in $batch) {
    if ($f.PSIsContainer -or $f.LinkType -or $f.Name -notlike '*Report_*.log' -or $f.Name -like '*_f.log') {
        throw 'sample 中有额外文件或子目录'
    }
    $f.Name
    Import-Csv -LiteralPath $f.FullName | Group-Object GatewayObjectId | Select-Object Name,Count
}
```

**检查结果**：每份文件都有数据行，只有一个 GatewayObjectId，且均与第 2 步的 Member ID 一致。记下每类行数。出现空值或不同 ID 时先换样本。首次上传前记录文件名、大小和修改时间，之后不要往 sample 再放文件。

## 第 4 步 · 初始化本机配置

在运行目录执行：

```powershell
.\Setup-UpdateConfiguration.ps1 -configFilePath .\configs\Config.json
```

按提示填写。

| 提示 | 怎么填 |
| --- | --- |
| Install PowerShell Module | 已安装或本次无需使用的模块选 N。NodeInfo 使用 Az.Accounts |
| Change the default Gateway Log Path | 选 Y |
| Set a valid Gateway Log folder | 输入 **sample 的完整路径**，例如 `D:\GatewayMonitoring\sample` |
| Gateway Id | 核对脚本从 CSV 识别的 ID 是否为本节点 Member ID |
| Set the Service Principal Secret Text | 输入 Client Secret **Value**，不要填 Secret ID |

检查配置，不打印密钥：

```powershell
$c = Get-Content .\configs\Config.json -Raw | ConvertFrom-Json
$member = Read-Host '输入第 2 步记录的 Member ID'
if (!$member -or [guid]$member -eq [guid]::Empty -or [guid]$c.GatewayId -ne [guid]$member) { throw '节点不匹配' }
if (@($c.GatewayLogsPath).Count -ne 1 -or $c.GatewayLogsPath[0] -ne $stage) { throw '输入路径必须是 sample' }
if ($c.EventHubs.UploadReports -isnot [bool] -or !$c.EventHubs.UploadReports -or
    $c.Lakehouse.UploadReports -isnot [bool] -or $c.Lakehouse.UploadReports -or
    $c.Lakehouse.UploadLogs -isnot [bool] -or $c.Lakehouse.UploadLogs) { throw '核对上传开关' }
Import-Module .\modules\Utils.psm1 -Force
$secret = ConvertFrom-SecureWithMachineKey $c.ServicePrincipal.SecretText
try {
    if (!$secret -or $secret.Length -le 10) { throw '检查 Secret 是否被截断' }
    '本机配置检查通过'
} finally { Remove-Variable secret }
```

Secret 使用本机 DPAPI 加密。其他 Node 要各自初始化。长度检查只能发现明显截断，下一步验证真实权限。

## 第 5 步 · 验证节点信息和心跳

**PowerShell 在 VM 执行，KQL 在目标 KQL Database 的 Queryset 执行。** 两段 KQL 中的全零 GUID 都要换成本节点 Member ID。

### 5.1 上传节点信息

```powershell
.\Get-DataGatewayInfo.ps1 -configFilePath .\configs\Config.json
```

```kusto
GatewayNodeInfoRaw
| where nodeId == guid(00000000-0000-0000-0000-000000000000)
| top 1 by logDate desc
| project logDate, clusterName, machine, nodeId, version
```

**检查结果**：本次时间、Cluster、机器和版本正确。收到 HTTP 201 但查不到本节点时，检查 Member ID 和 SPN 对目标 Cluster 的权限。

### 5.2 上传心跳

```powershell
.\Run-GatewayHeartbeat.ps1 -configFilePath .\configs\Config.json
```

```kusto
GatewaysHeartbeat
| where GatewayId == guid(00000000-0000-0000-0000-000000000000)
| top 5 by ServerTimestampUTC desc
| project ServerTimestampUTC, Responding, ProcessName
```

**检查结果**：隔约一分钟重查，看到新时间，核实 Responding 和 Gateway 进程。回到 PowerShell 按 Ctrl+C 停止手工心跳，再做下一步。

## 第 6 步 · 上传副本并检查 Eventhouse

确认第 4 步通过且配置仍指向 sample。Uploader 会把输入文件移动到 Temp，发送后合并到 History。**不要让它处理唯一一份原始日志。**

```powershell
.\Run-UploadGatewayLogs.ps1 -configFilePath .\configs\Config.json
```

看到上传完成、Temp 已排空并开始等待下一轮后，按 Ctrl+C。若一直报错，先查看 `logs\GatewayMonitoring.log`，不要重复拷贝同一批数据。

在 KQL Queryset 执行下面两段。替换 Member ID，按本次上传时间调整 `ago(30m)`。如果同一节点当时还有其他上传，缩小到本批的独立窗口再比较。

```kusto
['GatewayReports-Raw']
| where ingestion_time() > ago(30m) and logType != "GatewayNodeInfo"
| mv-expand r=log
| where toguid(tostring(r.GatewayObjectId)) == guid(00000000-0000-0000-0000-000000000000)
| summarize RawRows=count() by logType
```

```kusto
union withsource=SourceTable QueryStartReport, QueryExecutionReport, SystemCounterAggregationReport
| where ingestion_time() > ago(30m)
| where GatewayObjectId == guid(00000000-0000-0000-0000-000000000000)
| summarize ParsedRows=count() by SourceTable
```

**检查结果**：Raw 展开行数与第 3 步记录的各类 CSV 行数一致，对应 Parsed 表有新数据。QueryStart 会展开上下文，行数可能变化。若没有结果，先检查摄入时间是否可用，再看 Eventstream 目标和 Update Policy。需要逐键对账时使用[只读核验](../reference/VALIDATION.md)。

<a id="step7"></a>

## 第 7 步 · 打开 Power BI Report

若已有正常工作的共享报表，直接跳到本节第 4 项。以下连接设置仅供新部署使用。

1. 在 KQL Database 的 Details 复制 **Query URI**，不要复制 Ingestion URI。
2. 打开 Semantic Model → Settings → Parameters，设置 `KustoURL` 为 Query URI，`KustoDB` 为数据库名（通常为 `Gateway Monitoring`）。
3. 在 Data source credentials → Edit credentials 或 Cloud Connection 配置有权限的组织账号。
4. 打开 Report，在 Gateways 找到本节点。按第 3 步的**业务日期**筛选，检查 System Counters，再从 Jobs 进入 Job Details，核对一次已知的查询。

**能找到目标节点、计数器和查询，就完成了本次副本验证。只想看数据效果，到这里可以结束。** 若报表为空，先查[排障手册](TROUBLESHOOTING.md)。

<a id="step8"></a>

## 第 8 步 · 可选，切换到持续采集

**先确认允许移动活动日志。** 原脚本递归处理 `*Report_*.log`，仅按文件名排除 `*_f.log`，不会按 LastRun 或事件日期限制首次上传。先清点它会处理的文件。

```powershell
$live = (Resolve-Path -LiteralPath (Read-Host '输入真实 Report 绝对路径')).Path
Get-ChildItem -File -Path "$live\*Report_*.log" -Recurse -Exclude '*_f.log' -ErrorAction Stop |
    Select-Object DirectoryName,Name,Length,LastWriteTime
```

1. 确认没有其他 Uploader 处理此目录，历史量、磁盘、业务影响和目标都允许。若有旧批次、Temp 残留、超范围数据，或第 6 步上传的副本会在同一目标重复计入，**先停在这里**。使用隔离的目标或确认输入不重叠。改用新目标时重新生成对应连接。
2. 将原有任务 XML、配置和日志备份到扫描目录之外。保留 `Config.json` 指向 sample，另存为 `configs\Config.live.json`，只在新文件中把 `GatewayLogsPath` 设为实际 Report 目录。再次核对 Member ID、两个连接和本地保留期。
3. 在受控时段手工运行一轮，观察首批结束后按 Ctrl+C。

```powershell
.\Run-UploadGatewayLogs.ps1 -configFilePath .\configs\Config.live.json
```

**检查结果**：确认 Gateway 能重新创建并继续写日志，业务刷新成功，Temp 没有持续积压，第 6 步可见新数据。任一异常先停止采集，按下方恢复步骤处理。

## 第 9 步 · 设置 Windows Task Scheduler

停止手工进程。打开 Task Scheduler → Task Scheduler Library，创建 `FabricGatewayMonitoring` 文件夹，选择 Create Task。每个任务使用获准的执行账号，选择 Run whether user is logged on or not。

**三个任务共用的 Action 设置**

- Program/script：`C:\Program Files\PowerShell\7\pwsh.exe`
- Start in：`D:\GatewayMonitoring`
- Add arguments：按下表逐个填写。若第 3 步修改过目录，替换下表中的路径。

| Task Name | Add arguments | Trigger |
| --- | --- | --- |
| Gateway-NodeInfo | `-NoProfile -NonInteractive -File "D:\GatewayMonitoring\Get-DataGatewayInfo.ps1" -configFilePath ".\configs\Config.live.json"` | At startup，另加每周一次 |
| Gateway-Heartbeat | `-NoProfile -NonInteractive -File "D:\GatewayMonitoring\Run-GatewayHeartbeat.ps1" -configFilePath ".\configs\Config.live.json"` | At startup |
| Gateway-UploadLogs | `-NoProfile -NonInteractive -File "D:\GatewayMonitoring\Run-UploadGatewayLogs.ps1" -configFilePath ".\configs\Config.live.json"` | At startup |

在 Settings 选择 Do not start a new instance。Heartbeat 和 UploadLogs 取消 72 小时停止限制。仓库 XML 仍带示例路径和时限，不能原样导入。依次手动 Run 三个任务，再执行：

```powershell
Get-ScheduledTask -TaskPath '\FabricGatewayMonitoring\' | Select-Object TaskName,State
```

**检查结果**：NodeInfo 完成后为 Ready，Heartbeat 和 UploadLogs 持续 Running。再做第 5、6 步的 KQL 查询，确认后台账号确实发出了新数据。不要同时启动手工脚本。观察业务高峰、刷新耗时、CPU、内存、磁盘、Temp 和摄入延迟。

**接入下一台 Node**：复用已确认的 Fabric 目标，从第 2 步核实新 Member ID。每台 VM 独立配置、加密、运行任务和归档。逐个加入并核对 Cluster 下的节点清单。

## 如何停止和恢复

1. 在 Task Scheduler 禁用本次新增任务的触发，再结束正在运行的实例，先处理 UploadLogs。正常退出尽量等当前批结束。业务异常或目标错误时立即停采。不要停止 PBIEgwService。
2. 保留 Temp、History、state 和任务记录，核对部分批次是否已送达。不要清空 Temp、覆盖新建日志或盲目重跑。
3. 恢复原有配置和任务，检查 Gateway 日志增长、业务刷新和磁盘空间。停止任务不会撤销已送达的数据，按内部要求处理试点访问和数据保留。

[返回项目首页](../README.md) · [按症状排障](TROUBLESHOOTING.md)
