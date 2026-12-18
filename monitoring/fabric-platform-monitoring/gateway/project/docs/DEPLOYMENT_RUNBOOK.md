# Gateway Monitoring 部署指南

**目标：** 将 Windows On-premises Data Gateway 的每个节点接入既有或新建的 Fabric 监控环境，持续采集节点信息、心跳和 Performance Reports，并在 Power BI 中验证。

**适用范围：** 单节点 POC、小型集群试点，以及后续经批准的正式部署。默认使用真实 Report 目录，不要求人为复制样本日志。当前采集器会移动原始 Performance Report 文件，尚非经过全面生产验收的只读 Collector；正式启用须满足第 6 步的条件。Basic/Verbose Logs 不在本指南默认采集范围内。

| 场景 | 如何执行 |
| --- | --- |
| 首次创建监控环境 | 检查前置条件，从[第 1 步](#step1)开始 |
| 已有监控环境，接入新 Cluster / Node | 跳过 Fabric 安装，从[第 2 步](#step2)开始；已有共享报表不必重新绑定 |
| 已完成本节点配置或静态测试，需要启用 Live | 核对真实路径及本机配置（第 3–4 步），再从[第 6 步](#step6)开始 |
| 仅验证样本、Parser 或隔离摄入链路 | [可选附录 A](#sample-validation)，不属于正常接入流程 |

每个 Fabric 环境只部署一次云端资产；每台 Gateway VM 独立执行本机配置及三个 Scheduled Tasks。以下命令标记为 **只读检查**、**安装/本机变更** 或 **上传/采集变更**。示例路径按现场实际值替换。密钥、连接串、日志内容、内部主机名及 ID 不得提交 GitHub。

## 0. 前置条件与依赖

### 0.1 部署前清单

| 项目 | 要求 / 用途 |
| --- | --- |
| Fabric Workspace | 可用 Fabric Capacity；部署者有创建 Item、运行 Notebook 及读取 Eventstream CustomEndpoint 连接信息的权限 |
| Entra App / SPN | Tenant ID、Application (Client) ID、有效 Client Secret **Value**；允许调用所需 Fabric API，能读取目标 Gateway Cluster 及 Member 信息；按当前 POC 验证方式加入目标 Cluster 的 Admin |
| Gateway VM | 已安装注册并正常运行 Gateway；实际服务账号和 Performance Report 目录可确认 |
| Windows 执行账号 | 独立确认 Scheduled Task 的运行身份；可读取脚本和配置、写入工作目录、读取及移动指定 Report 文件、创建 Temp/History、按保留期删除 History；具备后台登录权限，按最小权限授权 |
| PowerShell | **PowerShell 7（pwsh.exe）必须安装**，脚本声明最低 7.0；实际采用 Windows Server 和所选 Az 版本共同支持的企业批准版本。POC 记录为 7.6.10，不要求每台都安装这一精确版本 |
| PowerShell 模块 | **Az.Accounts 和 Az.Storage**；详见 0.3。项目自身两个 .psm1 随脚本复制，不从 Gallery 安装 |
| 网络 | 在实际 Task 账号下，允许经获准代理/防火墙访问 Entra 登录端点、Azure 登录/上下文所需端点、api.fabric.microsoft.com 和配置中的 Eventstream HTTPS 主机（443）。安装阶段另需软件源访问，或使用批准的离线包 |
| 存储与安全 | 确认初始历史文件范围、磁盘空间、History 保留天数、云端保留/容量，以及 QueryText、DataSource 等敏感内容的上传及访问许可 |

三个身份不要混淆：Gateway Windows Service Account 决定原始日志位置；Scheduled Task Account 决定脚本访问权限、网络代理和模块可见性；Entra SPN 用于云端 API 身份认证。三者不要求是同一账号。当前 Notebook 的连接串方式使用 SAS 发送 Eventstream 消息；SPN 仍用于 NodeInfo。Workspace Member 不替代 Gateway Cluster Admin。Notebook 原说明还列出 Workspace Member / Fabric Admin API access；按组织授权流程检查实际调用，不应仅因这段描述就授予 SPN 全局 Fabric 管理员角色。

### 0.2 安装并检查 PowerShell 7（每台 VM）

当前四个入口脚本都声明 `#requires -Version 7`。已与 [Microsoft 上游 PowerShellScript](https://github.com/microsoft/fabric-toolbox/tree/main/monitoring/fabric-platform-monitoring/gateway/PowerShellScript) 对照，四份现行入口脚本的 Git blob SHA 与本分支一致（2026-12-18 核对），因此要求并非本次文档整理新增。Windows PowerShell 5.1（powershell.exe）会在进入脚本主体前报 `ScriptRequiresUnmatchedPSVersion`，并非 Gateway 服务故障。Setup 另使用 `Read-Host -MaskInput`，NodeInfo 使用 `ConvertFrom-SecureString -AsPlainText`，发送函数使用 Web cmdlet 的重试参数；不能只删版本声明就认为 5.1 兼容。

**只读检查——** 在现有 PowerShell 窗口确认是否已经安装 7：

```powershell
$PSVersionTable.PSVersion
Get-Command pwsh.exe -ErrorAction SilentlyContinue
Test-Path 'C:\Program Files\PowerShell\7\pwsh.exe'
```

第一行显示当前运行版本；后两行检查 PATH 和默认 MSI 安装路径。若 PATH 未更新但文件存在，从开始菜单启动 PowerShell 7 或使用实际 exe 路径，不必重复安装。

**安装（仅缺少时）——** 按 [Microsoft PowerShell Windows 安装说明](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows) 获取受支持、企业批准的稳定版 MSI（通常 x64），通过批准的软件分发方式传至 Gateway VM；以有软件安装权限的账号执行 MSI，保留默认安装路径，可选择加入 PATH。PowerShell 7 与 5.1 并存，不需卸载 5.1，也不需要为了安装主动停止 Gateway 服务。网络受限时从允许联网的工作站获取包并验证发布者，再通过内部渠道传输。

**只读检查——** 打开新的 PowerShell 7 窗口：

```powershell
$PSVersionTable.PSVersion
$PSVersionTable.PSEdition
(Get-Process -Id $PID).Path
```

预期版本为 7.x、Edition 为 Core、exe 为 pwsh.exe；若仍是 5.1 不要继续。记录实际 exe 路径，后续 Task Scheduler 使用同一路径。

### 0.3 安装并检查模块（每台 VM，实际执行身份可见）

| 入口脚本 / 项目模块 | 声明或实际用途 |
| --- | --- |
| [Setup-UpdateConfiguration.ps1](../../PowerShellScript/Setup-UpdateConfiguration.ps1) | PowerShell 7；交互初始化、导入本地 .psm1 |
| [Get-DataGatewayInfo.ps1](../../PowerShellScript/Get-DataGatewayInfo.ps1) | PowerShell 7 + Az.Accounts；SPN 登录、获取 Fabric API Token |
| [Run-GatewayHeartbeat.ps1](../../PowerShellScript/Run-GatewayHeartbeat.ps1) | PowerShell 7 + Az.Accounts、Az.Storage（强制声明）；读取 Gateway 进程并发送心跳 |
| [Run-UploadGatewayLogs.ps1](../../PowerShellScript/Run-UploadGatewayLogs.ps1) | PowerShell 7 + Az.Accounts、Az.Storage（强制声明）；轮询、移动、上传、归档报告 |
| [Utils.psm1](../../PowerShellScript/modules/Utils.psm1)、[UploadGatewayLogs.psm1](../../PowerShellScript/modules/UploadGatewayLogs.psm1) | 仓库自带模块；HTTP 发送、机器级加密、CSV 批处理、文件移动、History 管理及可选 Lakehouse 操作 |

Setup 中还提示安装 DataGateway 和 MicrosoftPowerBIMgmt，但当前四个脚本及两个模块未使用其 cmdlet 完成默认 Eventstream + NodeInfo 流程，**不要求安装**。原提示把 Az.Accounts/Az.Storage 写为 Lakehouse 专用，实际即使关闭 Lakehouse，Heartbeat/Uploader 的 `#requires` 仍会拒绝缺少这两个模块的运行环境。

**只读检查——** 在 PowerShell 7 中运行：

```powershell
Get-Module -ListAvailable -Name Az.Accounts,Az.Storage |
    Select-Object Name,Version,Path
```

需要看到两个模块及对应版本、安装位置。若缺少或版本不兼容，再执行安装。不要在生产 VM 盲目更新已安装模块；先验证选定版本及其依赖、记录版本。

**安装（有缺项时）——** 以下以管理员 PowerShell 7、企业允许 PSGallery 且 Task 使用不同账户为例，只安装缺少的项：

```powershell
Install-Module -Name Az.Accounts -Repository PSGallery -Scope AllUsers
Install-Module -Name Az.Storage -Repository PSGallery -Scope AllUsers
```

AllUsers 将模块安装到共享 PowerShell 模块位置，需要管理员权限；若获准以实际 Task 账号安装，可改用 CurrentUser（其他账号不可见）。如企业要求固定版本，按已经批准且互相兼容的版本为每条命令加 -RequiredVersion。若无法访问 PSGallery，使用内部 PowerShell 仓库或批准的离线模块包（含依赖），不要禁用 TLS、代理安全检查或全局执行策略。参考 [Install-Module](https://learn.microsoft.com/en-us/powershell/module/powershellget/install-module) 和 [Azure PowerShell 安装说明](https://learn.microsoft.com/en-us/powershell/azure/install-az-ps)。

**加载检查（不登录 Azure、不上传数据）——** 在新 pwsh 窗口、实际执行身份下运行：

```powershell
Import-Module Az.Accounts -ErrorAction Stop
Import-Module Az.Storage -ErrorAction Stop
Get-Command Connect-AzAccount,Set-AzContext,Get-AzAccessToken,New-AzStorageContext
(Get-Command Get-AzAccessToken).Parameters.ContainsKey('AsSecureString')
Get-Module Az.Accounts,Az.Storage | Select-Object Name,Version,Path
```

预期四个命令均可解析、布尔值 True，模块正确加载。加载失败时检查 PowerShell 版本、PSModulePath、依赖版本和执行账号。仅在部署管理员账号看到模块，不代表 Scheduled Task 能加载；最终要验证后台任务。

<a id="step1"></a>

## 第 1 步 · 在 Fabric 安装监控组件（每个环境一次）

**位置：** Fabric → 目标 Workspace。已有正常工作的监控环境跳到第 2 步，禁止重复覆盖安装。

1. 下载 [Jumpstart Installer Notebook](../notebooks/Jumpstart%20Installer%20-%20Gateway%20Monitoring.ipynb)：打开 GitHub 文件页面，下载原始文件；在 Workspace 导入并打开 Notebook。
2. 按顺序运行安装单元格。以下给出对应命令，Notebook 已执行不必再执行一次。

**安装变更——** 安装 Notebook 所用 Python 包（需要 Notebook 运行时及包源访问）：

```python
%pip install -q fabric-jumpstart
```

**Fabric 变更——** 在当前 Workspace 创建监控组件：

```python
import fabric_jumpstart as jumpstart
jumpstart.install("fpm-gateway-monitoring")
```

预期 Notebook 输出成功，Workspace 出现两个 Eventstream、Fabric Platform Monitoring Eventhouse、Gateway Monitoring KQL Database、Semantic Model 和 Report；打开两条 Eventstream 核对：

| Eventstream | KQL Database 目标表 |
| --- | --- |
| GatewayMonitoringHeartbeat | GatewaysHeartbeat |
| GatewayMonitoringReports | GatewayReports-Raw |

失败时查 Notebook 安装输出、权限与 Capacity；不要直接启用 update_existing=True，可能覆盖已调整资产。Jumpstart 安装版本不一定包含本 fork 的三项 Parser 修复。按[只读检查 A](../reference/VALIDATION.md#check-a)比对目标 Function、Update Policy、Mapping、保留期，不自动运行旧 DDL；部署差异需要单独评审。

<a id="step2"></a>

## 第 2 步 · 准备 SPN 和生成基础 Config.json

**位置：** Entra / Fabric / Manage connections and gateways。每个监控目标使用受控的基础配置；同一目标可复用未初始化模板，并在各 VM 独立初始化。已有环境不要重新安装组件。

1. 确认获准 SPN、Tenant ID、App ID、Secret Value、租户 API 设置；在目标 Gateway Cluster 配置已验证的 Admin 权限。通过 Fabric API/管理清单确认目标 Node 的 **Member ID**，不是 Cluster ID。NodeInfo 实际调用 GET /v1/gateways/ 和 GET /v1/gateways/{gatewayId}/members；仅有 Workspace 权限可能出现 HTTP 201 但 NodeInfo 字段为空。
2. 下载并导入 [Gateway Monitoring Setup.ipynb](../notebooks/Gateway%20Monitoring%20Setup.ipynb) 到目标 Workspace，在参数单元格填写 TenatId（原变量拼写）、AppId。Notebook 使用当前运行身份访问 Fabric REST API，不使用该 SPN Secret 登录，无需安装 Fabric CLI，也不要填写 Client Secret。
3. **生成配置（变更 Notebook 资源文件）**：按顺序 Run all，成功后在资源目录 builtin/config.json 下载原文件到受控位置。Notebook 读取两个 Eventstream 的 CustomEndpoint 访问密钥，写 JSON；没有修改 Gateway VM。若 403，检查运行身份、Eventstream 资源权限与连接 API scope；若源不存在或重名，核对目标 Workspace、名称和 CustomEndpoint。最终提交版 Notebook 尚未在现场重跑，不能默认成功。
4. 本地用编辑器确认以下配置（保留完整 Notebook 生成结构，不要根据表格重建 JSON）。JSON 布尔值不加引号；Windows 路径在 JSON 文本中反斜杠要转义，Setup 交互输入时不需要。

| 字段 | 默认 / 本次检查 |
| --- | --- |
| ServicePrincipal.TenantId / TennatId / AppId | 真实目标值，兼容旧拼写并保留正确 TenantId；旧模板若只有 TennatId，补齐 TenantId 后再执行 |
| ServicePrincipal.SecretText / GatewayId | 模板为空；第 4 步填充，不能使用别台机器的密文或 Member ID |
| GatewayLogsPath | 默认是服务账号的日志父目录；第 4 步改为实际 Report 绝对路径 |
| HeartbeatInterval / ReportSendInterval | 30 / 60 秒；正数，脚本自身循环 |
| HeartbeatEnable | Notebook 字段为 true；当前 Heartbeat 脚本并未读取此开关，停止应通过退出进程/禁用任务 |
| EventHubs.UploadReports | true |
| EventHubs.ConnectionStrings | Report=Heartbeat 和 Report=Reports 各一条，各自 EventHubConnectionString 核对目标；本指南使用 SAS 连接串路径，UseSPN 未设或 false |
| Lakehouse.UploadReports / Lakehouse.UploadLogs | 均为 false；默认不上传 Basic/Verbose Logs 到 Lakehouse |
| ReportRetention | 默认 10 天；控制本机 History 删除，不是 Eventhouse retention。按批准策略和磁盘设置 |
| ConnectionProperties.MaximumRetryCount / RetryIntervalSec | Notebook 默认 3 / 1；HTTP 重试不保证无重复 |

配置含可用连接密钥，应用文件 ACL 限制为批准部署及 Task 身份；不得邮件公开、提交 Git 或输出完整配置。每台 VM 保留独立 Config.json；共享基础模板必须未初始化。

<a id="step3"></a>

## 第 3 步 · 在目标 Gateway VM 准备运行文件与真实日志路径

### 3.1 下载、复制脚本与配置（每台 VM）

**文件变更——** 在允许访问 GitHub 的工作站打开 [指定分支的 PowerShellScript 目录](../../PowerShellScript/)。回到仓库根目录，确认分支为 docs/gateway-monitoring-poc-20261112，点击 Code → Download ZIP，解压；若已有本地 Git checkout，则确认分支和版本后直接使用该目录。记录下载的 commit SHA；不要从 main 或其他版本混合复制。

在 Gateway VM 上创建独立工作目录，例如 D:\Ang\FabricGatewayMonitoring（必须先确认不存在同名正在运行的部署；若已有，先备份并走维护变更，不覆盖）。用批准的内部文件传输方式将整个 PowerShellScript **目录内的文件和 modules 子目录**复制到该目录，而不是只复制单个 ps1，也不要多套一层 PowerShellScript。随后创建 configs、logs 子目录，由 VM 管理员确认 configs 仅批准的账号具有读写权限后，将第 2 步的 config.json 复制为 configs\Config.json。无需将整个 GitHub 仓库、Notebook、Fabric assets 或日志样本复制到 VM。有权限的账号在 Explorer 创建目录与复制即可。

```text
D:\Ang\FabricGatewayMonitoring\
├── Setup-UpdateConfiguration.ps1
├── Get-DataGatewayInfo.ps1
├── Run-GatewayHeartbeat.ps1
├── Run-UploadGatewayLogs.ps1
├── *.cmd                       # 随仓库提供的启动器，可保留；本文不用
├── modules\
│   ├── Utils.psm1
│   └── UploadGatewayLogs.psm1
├── configs\
│   └── Config.json              # 私有、本节点配置
└── logs\                       # 脚本自身运行/错误日志，非 Gateway 输入
```

**本机目录变更（如尚未创建 configs、logs）及只读核查——** 在目标 VM 的 pwsh 中执行，后续命令以这个工作目录为准：

```powershell
$root = 'D:\Ang\FabricGatewayMonitoring'
Set-Location -LiteralPath $root -ErrorAction Stop
New-Item -ItemType Directory -Path '.\configs','.\logs' -Force | Out-Null
Get-ChildItem -File *.ps1 | Select-Object Name
Get-ChildItem -File .\modules\*.psm1 | Select-Object Name
Test-Path -LiteralPath '.\configs\Config.json' -PathType Leaf
```

Set-Location 仅切换当前工作目录，New-Item 只创建目录（不复制脚本或配置）；预期四个入口 ps1、两个模块、True。路径不存在先完成上述复制。若来源文件受 Windows 下载阻止，先核实版本及来源，依组织策略仅对审核过的文件解除阻止；不要设置全局 Bypass。Setup 本身会对加载的模块执行 Unblock-File。

### 3.2 识别实际运行的 Gateway 服务与日志位置（只读）

Gateway Service Name 和 Log On As 不是同一个概念。默认服务名通常 PBIEgwService；实际服务账号可能为 NT SERVICE\PBIEgwService、Domain User、自定义本地账号或其他服务身份。不要假设安装在 C:，更不要用当前管理员的 LOCALAPPDATA。

**只读检查——** 在 VM 查服务名、状态、执行账号和可执行文件路径：

```powershell
Get-CimInstance Win32_Service |
    Where-Object {
        $_.Name -eq 'PBIEgwService' -or
        $_.DisplayName -like '*On-premises data gateway*' -or
        $_.PathName -like '*Microsoft.PowerBI.EnterpriseGateway*'
    } |
    Select-Object Name,DisplayName,State,StartName,PathName
```

预期找到目标 Gateway 服务，State 为 Running；若零条或多条，在 services.msc 核对实际 Gateway 服务的 Properties → General / Log On，必要时人工选择，不自动取第一条。PathName 可能带引号或启动参数，取实际 exe 的所在目录。

**只读检查——** 在该安装目录确认 ReportFilePath。以下交互要求输入实际安装目录（例如 D:\On-premises data gateway），而不是 exe 路径：

```powershell
$installDir = Read-Host 'Gateway installation folder'
$gatewayConfig = Join-Path $installDir 'Microsoft.PowerBI.DataMovement.Pipeline.GatewayCore.dll.config'
Select-String -LiteralPath $gatewayConfig -Pattern 'ReportFilePath'
```

预期找到 ReportFilePath 设置（可能是绝对路径，也可能含 %LOCALAPPDATA%）。若文件找不到，确认安装位置及版本，不要创建或修改 Gateway 配置。参考 [Microsoft Gateway Performance Logging](https://learn.microsoft.com/data-integration/gateway/service-gateway-performance) 及 [Gateway Service Account](https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-service-account)。

按实际值定位：

- 绝对路径：使用配置指向的目录，核对是否包含实时 Report 文件。
- 默认虚拟服务账号：常见为 C:\Windows\ServiceProfiles\PBIEgwService\AppData\Local\Microsoft\On-premises data gateway\Report；某些系统是 C:\Users\PBIEgwService\AppData\Local\Microsoft\On-premises data gateway\Report，以实际配置为准。
- Domain/local user：先用 StartName 找该账号的实际 SID/Profile，不能仅拼 C:\Users\用户名；可能有域后缀、自定义 Profile 或重定向。

如需辅助定位 Domain/local account，以下 **只读** 命令根据真实账号查询 Profile，不修改账户或注册表：

```powershell
$account = Read-Host 'Gateway service account (DOMAIN\user or COMPUTER\user)'
$sid = ([System.Security.Principal.NTAccount]::new($account)).Translate(
    [System.Security.Principal.SecurityIdentifier]).Value
Get-CimInstance Win32_UserProfile -Filter "SID='$sid'" |
    Select-Object SID,LocalPath,Loaded
```

LocalPath 是实际 Profile 根目录；普通布局下将配置里的 %LOCALAPPDATA% 替换为该路径下的 AppData\Local，再按 ReportFilePath 拼接。若 SID 无法解析、Profile 不存在、目录重定向或者服务身份特殊，检查 Gateway 服务实际配置与管理员提供的有效路径；不要自动创建猜测出来的目录。必要时由 VM 管理员确认服务账号的实际环境。

**只读检查——** 输入确认过的完整 Report 目录，检查文件和更新时间：

```powershell
$report = (Resolve-Path -LiteralPath (Read-Host 'Actual Gateway Report folder') -ErrorAction Stop).Path
Get-ChildItem -LiteralPath $report -File -Filter '*Report_*.log' -ErrorAction Stop |
    Select-Object Name,Length,LastWriteTime
```

应看到如 QueryStartReport、QueryExecutionReport、SystemCounterAggregationReport 等文件。观察一段时间或一次已知业务刷新后确认写入。新节点没有文件可先核对性能日志配置、正常运行并等待；无需仅为 Performance Reports 打开 Additional logging。Microsoft 文档说明性能日志默认启用，首次文件可能需等待约 10 分钟加上配置的查询聚合周期；本步骤不修改 Gateway 配置。旧 POC 已成功直接指向 Report 而非其父目录；本指南默认收窄到 Report 以避免扫描其他文件。这里没有复制、移动、上传或删除日志。

### 3.3 选择输入目录

正常 POC Live、新 Node 和正式部署：使用第 3.2 步确认的**真实 Report 目录**，不创建 sample、不要求静态日志上传。只做隔离验证才使用[附录 A](#sample-validation)。

<a id="step4"></a>

## 第 4 步 · 初始化本节点 Config.json

**本机变更——** 在第 3 步工作目录中的 PowerShell 7 执行：

```powershell
.\Setup-UpdateConfiguration.ps1 -configFilePath .\configs\Config.json
```

脚本交互设置路径、从 CSV 推断 GatewayId、用机器级 DPAPI 加密 Secret 并覆盖本机 Config.json，不启动 Heartbeat/Uploader，也不上传日志。若为重新配置，先停止本机相关任务并备份配置到受控目录。不要在其他节点使用已经初始化的配置。

| 提示 | 输入 / 原因 |
| --- | --- |
| Install PowerShell Module Az.Accounts? | N（已按 0.3 验证；缺少先完成安装） |
| Install PowerShell Module Az.Storage? | N（同上） |
| Install PowerShell Module DataGateway? | N（默认流程不需要） |
| Install PowerShell Module MicrosoftPowerBIMgmt? | N（默认流程不需要） |
| Change the default Gateway Log Path? | Y |
| Set a valid Gateway Log folder | 第 3.2 步实际 Report 完整路径，不加 JSON 转义，不填项目的 logs 目录 |
| Gateway Id | 脚本递归选择最小匹配文件的首条 CSV 数据推断；无匹配文件时提示手工输入。核对第 2 步真实 **Member ID** |
| Set the Service Principal Secret Text | 输入 Client Secret Value，不是 Secret ID |

若自动识别空值或不同 ID，先停止后续部署，核对真实目录与 CSV 来源（最小文件可能仅含 Header、归档或异常数据）；按确认的 Member ID 在本机 JSON 编辑 GatewayId，或重新初始化。先备份，不修改原始 CSV。旧 POC 中 Read-Host -MaskInput 使用 Ctrl+V 曾只收到一个字符；可使用 Console 标题栏右键 → Edit → Paste（适用有该菜单的终端），再进行非明文验证。

**只读配置检查（不打印密钥，仅加载模块、在内存短暂解密确认）——** 输入实际路径和 Member ID：

```powershell
$c = Get-Content -LiteralPath '.\configs\Config.json' -Raw | ConvertFrom-Json
$expectedMember = [guid](Read-Host 'Expected Gateway Member ID')
$expectedPath = (Resolve-Path -LiteralPath (Read-Host 'Expected Report folder') -ErrorAction Stop).Path
Import-Module .\modules\Utils.psm1 -Force
$secret = $null
try {
    $secret = ConvertFrom-SecureWithMachineKey $c.ServicePrincipal.SecretText
    [pscustomobject]@{
        MemberMatches = ($expectedMember -ne [guid]::Empty -and [string]$c.GatewayId -eq $expectedMember.ToString())
        PathMatches = (@($c.GatewayLogsPath).Count -eq 1 -and $c.GatewayLogsPath[0] -eq $expectedPath)
        TenantAndAppPresent = ([bool]$c.ServicePrincipal.TenantId -and [bool]$c.ServicePrincipal.AppId)
        EventstreamOnly = ($c.EventHubs.UploadReports -is [bool] -and $c.EventHubs.UploadReports -and
            $c.Lakehouse.UploadReports -is [bool] -and !$c.Lakehouse.UploadReports -and
            $c.Lakehouse.UploadLogs -is [bool] -and !$c.Lakehouse.UploadLogs)
        SecretNotObviouslyTruncated = ($secret.Length -gt 10)
    }
} finally {
    Remove-Variable secret -ErrorAction SilentlyContinue
}
```

预期检查均为 True；否则停止，检查配置或重新 Setup。路径若存在尾部反斜杠/格式差异，核对实际路径一致并规范化 Config。长度检查不是实际身份认证。DPAPI LocalMachine 密文只在本机可解密，不等同于只允许特定用户解密，必须限制 Config 文件 ACL；每个 Node 单独加密。连接串仍是敏感凭据。验证真实权限靠下一步 API。

<a id="step5"></a>

## 第 5 步 · 验证 NodeInfo 和 Heartbeat（不移动性能日志）

在目标 VM 的 pwsh 手工执行，在目标 Fabric KQL Database Queryset 执行 KQL；将示例全零 GUID 替换为本节点实际 Member ID。复用既有环境时，仍需每台核实。

### 5.1 NodeInfo（一次性上传）

**上传——** 使用 SPN 取得 Fabric API Token、读取 Gateway Cluster/Member 信息及本机 OS、CPU、内存，向 Reports Eventstream 发送 NodeInfo。不移动 Performance Reports。

```powershell
.\Get-DataGatewayInfo.ps1 -configFilePath .\configs\Config.json
```

预期请求成功，脚本结束。HTTP 201 不等于元数据正确；如果 Secret、Az 模块、代理或权限异常，查看本机 logs\GatewayMonitoring.log。

**只读 KQL——** 检查实际节点和最新一条记录：

```kusto
GatewayNodeInfoRaw
| where nodeId == guid(00000000-0000-0000-0000-000000000000)
| top 1 by logDate desc
| project logDate, clusterId, clusterName, machine, nodeId, version
```

预期时间为本次执行时间，Cluster、机器、版本均匹配且非空。若无节点记录，查本次是否摄入空 nodeId，核对 GatewayId、TenantId、SPN Cluster Admin、API 可访问性及目标 Eventstream。

### 5.2 Heartbeat（持续上传，先手工验证）

**上传——** 读取 Microsoft.PowerBI.EnterpriseGateway 进程状态，按 HeartbeatInterval 发送消息；进程不存在时也会发送 Responding=false。不会移动性能日志。

```powershell
.\Run-GatewayHeartbeat.ps1 -configFilePath .\configs\Config.json
```

预期每约 30 秒发送一次（受实际执行时长影响）。**只读 KQL** 查看新鲜度：

```kusto
GatewaysHeartbeat
| where GatewayId == guid(00000000-0000-0000-0000-000000000000)
| top 5 by ServerTimestampUTC desc
| project ServerTimestampUTC, Responding, ProcessName
```

隔一个以上配置间隔重查，时间应递增且进程状态符合现场；有心跳不代表业务刷新成功。若无数据，查 logs\Heartbeat.log、网络及正确的 Heartbeat 连接，确认 fork 已修复的 $msg 参数被使用。手动验证后在该窗口 Ctrl+C 停止循环，避免与后台任务并行。

<a id="step6"></a>

## 第 6 步 · 真实 Performance Reports 首次采集与 KQL 验证

### 6.1 首次启用前检查（必须，非复制样本）

**行为与风险：** 当前 [Uploader](../../PowerShellScript/modules/UploadGatewayLogs.psm1) 递归匹配 *Report_*.log，仅排除 *_f.log，包括 Temp 中符合条件的残留；不会按 LastRun 或事件时间限制 Performance Reports。这不是只读 Tail，也不是只上传最新文件。每份文件依次 Move → Temp → CSV 分批 HTTP 发送 → 合并至 History → 删除 Temp；History 按报告类型/当天创建且小于 100 MiB 的文件选择追加，并按 ReportRetention 删除过期本地归档。Gateway 自身的日志轮转与此独立。锁定文件会尝试移动并可能跳过；部分批次成功后失败可能重发。详见[架构与运维](../reference/ARCHITECTURE_OPERATIONS.md)。

**只读清点——** 从本机配置读取目标路径，并按实际匹配规则列出文件及总大小；不打印连接串，不读取 CSV 明文：

```powershell
$c = Get-Content -LiteralPath '.\configs\Config.json' -Raw | ConvertFrom-Json
$report = (Resolve-Path -LiteralPath $c.GatewayLogsPath[0] -ErrorAction Stop).Path
$files = @(Get-ChildItem -File -Path "$report\*Report_*.log" -Recurse -Exclude '*_f.log' -ErrorAction Stop)
$files | Select-Object DirectoryName,Name,Length,LastWriteTime
$files | Measure-Object -Property Length -Sum
```

输出为可能处理的文件、字节数与修改时间；空目录不代表失败，先等业务产生数据。文件名或 LastWriteTime 不是 CSV 事件时间 cutoff。另检查源盘剩余空间、现有 Temp/History、已有手工进程及 Task Scheduler，确认没有另一个 Uploader 扫描同一目录。可使用资源管理器检查目录和磁盘，Task Scheduler 检查任务及 Actions。

**启用条件（全部满足才继续）：**

- 真实路径、节点、目标连接、Task 身份文件权限及网络已核对。
- 批次涉及历史日志及敏感内容均获批准，目标接受整份文件；确认首次摄入量及容量影响。
- 有现有归档/备份或其他经批准恢复方式；如风险评估要求首次采集前备份，备份到扫描目录之外的受控路径。它是恢复措施，不是样本验证，也不会要求再上传一遍。
- 按实际业务需求确定可接受的 CPU、内存、磁盘、刷新耗时、积压、延迟及停止条件，安排受控时段。
- 如有历史副本已上传同一目标、未知 Temp、超出历史范围、无法解释的重复或其他采集器，先停下评审，不盲目重跑。不要把旧日志移到 Report\Archive 来排除，递归扫描仍会命中。
- 如果 PROD 只允许某个业务日期之后的数据，而源文件包含更早事件，当前脚本**不支持按 CSV 事件时间截断**，不可仅修改 state.json 或按文件名过滤来解决。需批准独立 Staging/预处理与 Live 交接方案后再启用真实路径；不能以本 Runbook 假设已经实现。

### 6.2 首轮手工运行

**上传及文件变更——** 仅在 6.1 成立后运行，记录开始 UTC 时间。此命令会移动、上传、归档、按保留策略删除文件；会生成/更新 configs\state.json，缺少 VerboseLogSendInterval 时还会更新配置文件。确认当前 Config.json 指向真实目录，而非之前的 sample。

```powershell
.\Run-UploadGatewayLogs.ps1 -configFilePath .\configs\Config.json
```

预期看到 Gateway Report log count、Processing file、Copy/Moving file、Sending to EventHub 及发送结果；完成一轮进入 Waiting 时可 Ctrl+C 停止手工循环。检查真实目录中的 Gateway 新写入文件/时间、Temp 是否有未处理残留，History 是否产生 *_f.log，业务刷新仍能正常完成。锁定文件可能稍后处理；不能用 HTTP 201 或 count=0 单独认定完整。若发现异常，按[停止和恢复](#recovery)处理，不清空 Temp。

### 6.3 验证 Eventhouse Raw 与 Parsed

**只读 KQL——** 在目标数据库执行，替换 GUID，按首次发送开始与摄入稳定时间调整时间窗；以下示例最近 30 分钟。先确认 ingestion_time() 可用，Raw 通常保留期短，应及时核对。

```kusto
['GatewayReports-Raw']
| extend Arrived=ingestion_time()
| where Arrived > ago(30m) and logType != "GatewayNodeInfo"
| mv-expand r=log
| where toguid(tostring(r.GatewayObjectId)) == guid(00000000-0000-0000-0000-000000000000)
| summarize RawRows=count(), LastArrival=max(Arrived) by logType
```

RawRows 是展开后的 CSV 数据行数而非消息数。预期出现实际发送的报告类型、新摄入时间；同时用[逐节点及类型核验 C](../reference/VALIDATION.md)检查意外/空 ID。下列 Parsed 查询验证核心表：

```kusto
union withsource=SourceTable QueryStartReport, QueryExecutionReport, SystemCounterAggregationReport
| where ingestion_time() > ago(30m)
| where GatewayObjectId == guid(00000000-0000-0000-0000-000000000000)
| summarize ParsedRows=count() by SourceTable
```

有源数据的对应表应有新记录；无业务产生的类型标记无样本，不当作 Pass。QueryStart 会展开上下文，行数可能改变。Live 写入不断变化，不使用不稳定的前后文件数宣称精确对账；仅冻结的同一批次可按行核对。若 Raw 有而 Parsed 无，检查实际 Update Policy、Function、目标表及摄入失败，参考 [Eventhouse 核验 C–E](../reference/VALIDATION.md)。不要执行历史修复 DDL。

<a id="step7"></a>

## 第 7 步 · 验证 Power BI Report

首次部署需要绑定实际数据库。已有共享报表可跳过 1–3，仅执行第 4 项。

1. KQL Database → Details 复制 Query URI（不是 Ingestion URI）。
2. Semantic Model → Settings → Parameters，将 KustoURL 改为 Query URI，KustoDB 改为实际数据库名（通常 Gateway Monitoring）。
3. Data source credentials → Edit credentials（或 Cloud Connection），使用获准的组织身份连接。仅改 Parameters 不够。上述两项会修改模型连接设置，不要在已有正确模型上重复。
4. 打开 Report → Gateways，找到目标 Node，核对 System Counters；在 Jobs → Job Details / Queries 查一次已知 Refresh/DirectQuery，时间筛选按 CSV 业务事件日期，而非上传日期或文件名日期。

预期节点、心跳、资源计数器和已产生的业务记录可见。若数据有时延先核对 KQL 查询及 Report 筛选；没有数据不要盲目重配其他正常节点的模型。

<a id="step8"></a>

## 第 8 步 · 持续采集前确认

正常接入必须完成第 9 步（仅手工测试不会在重启后自动运行）。如果本节点过去只做了副本验证，在第 4 步重新核对 Live Config，执行第 6 步首次真实采集，然后再继续；避免副本与 Live 上传同一数据。

单节点首轮观察合格后，保留当前 Config.json 指向真实 Report，或现有已验证的 Config.live-poc.json / Config.live.json（后续三个 Task 使用同一个获准的本机配置，按实际名称替换）。确认手工循环已停止，既有任务不存在冲突。已有运行任务先导出 XML、备份私有配置，不再重复创建同名任务；旧 POC 的配置文件名并非新节点硬性要求。

<a id="step9"></a>

## 第 9 步 · 设置 Windows Task Scheduler 并验收后台运行

**本机变更 / 持续上传——** 在每台 Gateway VM 上打开 Task Scheduler → Task Scheduler Library → New Folder，命名 FabricGatewayMonitoring。选择 Create Task（不是 Create Basic Task），分别创建三个任务。

### 9.1 General / Actions / Triggers / Settings

- General：填任务名，选获准的 Task Account，Run whether user is logged on or not；按内部政策提供凭据及 Log on as a batch job 权限。仅在权限评估确有需要时勾选 Run with highest privileges。使用必须有相应文件 ACL、模块及网络的身份，而不是默认管理员/当前登录账户。
- Actions → New → Start a program：三个字段分开填写，路径以第 0、3 步为准；以下为 D:\Ang\FabricGatewayMonitoring 示例。
- Triggers → New：At startup；NodeInfo 增加每周一次，按业务需求设定。
- Settings：If the task is already running → Do not start a new instance；Heartbeat 和 UploadLogs 不设默认 72 小时停止限制；按批准策略设置失败重试、开启 History。两个持续任务内部有轮询，**不要设置每分钟再启动一次**。注意脚本部分异常可能捕获后退出而非返回失败退出码，因此还需监控数据新鲜度。

| Action 公共字段 | 填写值 |
| --- | --- |
| Program/script | "C:\Program Files\PowerShell\7\pwsh.exe"（按实际 exe 路径） |
| Start in | D:\Ang\FabricGatewayMonitoring（不加引号） |

| Task Name | Add arguments（仅参数） | Trigger / 预期状态 |
| --- | --- | --- |
| Gateway-NodeInfo | -NoLogo -NoProfile -NonInteractive -File "D:\Ang\FabricGatewayMonitoring\Get-DataGatewayInfo.ps1" -configFilePath ".\configs\Config.json" | At startup + weekly；执行完 Ready |
| Gateway-Heartbeat | -NoLogo -NoProfile -NonInteractive -File "D:\Ang\FabricGatewayMonitoring\Run-GatewayHeartbeat.ps1" -configFilePath ".\configs\Config.json" | At startup；Running |
| Gateway-UploadLogs | -NoLogo -NoProfile -NonInteractive -File "D:\Ang\FabricGatewayMonitoring\Run-UploadGatewayLogs.ps1" -configFilePath ".\configs\Config.json" | At startup；Running |

注意 Program/script 只放 exe，参数放 Add arguments。旧 POC 曾误把两者放一起，被 GUI 拆成 C:\Program，启动失败。若弹窗询问自动拆分，选择 No 并手动更正。仓库附带 XML 为上游样例，不能照搬示例路径和时限。已有任务可在 Properties → Actions → Edit 修改获准参数，保留原 Principal/Triggers；旧 POC 通过 GUI 操作避免了 Set-ScheduledTask 的用户名/密码错误。

### 9.2 手动启动后台任务及只读检查

在 GUI 依次右键 Run（NodeInfo、Heartbeat、UploadLogs），这是启动真实采集，会产生云端记录和文件变化。确认没有正在运行的手工脚本。

```powershell
$taskPath = '\FabricGatewayMonitoring\'
Get-ScheduledTask -TaskPath $taskPath |
    Select-Object TaskName,State
Get-ScheduledTask -TaskPath $taskPath | Get-ScheduledTaskInfo |
    Select-Object TaskName,LastRunTime,LastTaskResult
```

仅查询任务状态及末次结果；如没有任务，核对 TaskPath/名称。NodeInfo 正常短任务完成为 Ready；Heartbeat/Uploader 正常持续 Running（267009/0x41301 表示仍在运行，不等于健康）。如立即退出，检查 Task History、Action、执行身份下的模块、ACL、代理和 logs。

重新执行第 5、6 步的**只读 KQL**（不是再次启动脚本）和第 7 步报表检查，确认后台账号真的在发送新数据。观察实际业务窗口的 Gateway 刷新、CPU/内存/磁盘、Temp 最老年龄、History、摄入延迟与异常；建议先观察 24–48 小时，再按试点要求持续观察 3–7 天，非固定验收 SLA。填写[每节点验收表](../reference/VALIDATION.md#result)，记录实际范围及缺样，不把单节点通过当作整个集群验收。

接入下一节点：复用 Fabric 目标，从第 2 步核对新的 Member ID；重复 VM 依赖、复制、各自初始化、首轮启用及后台验收。不得共用另一台 VM 的密文配置或状态。

<a id="recovery"></a>

## 停止、恢复及排障

1. 在 Task Scheduler 禁用本次新增任务的 Triggers 并停止正在运行的实例（先停止 UploadLogs），手工运行则在当前批完成后的等待阶段 Ctrl+C；若业务或错误目标等异常须立即停采。不要停止 Gateway 服务。
2. 保留 Temp、History、configs\state.json、配置与运行记录，核对哪些批次可能已经发送成功。不要清空 Temp、覆盖 Gateway 新建源日志、直接重放相同文件或删除 state 期望过滤历史。
3. 如需恢复已有任务/配置，使用此前导出的 XML、备份文件，按批准流程恢复原设置；受影响数据的回退与 Eventhouse 清理需单独评估，停采不撤销摄入。
4. 核对 Gateway 持续写日志、业务刷新、磁盘和业务指标恢复。重复/遗漏仍须分析；不能承诺 Exactly-once。参见[排障手册](TROUBLESHOOTING.md)。

<a id="sample-validation"></a>

## 附录 A（可选）· 隔离日志副本验证

**正常 Live 接入请跳过整节。** 仅适用于需要在隔离环境验证 Parser、数据路径，或暂时不允许移动真实报告的情形。与恢复用备份不同，这些副本是会被 Uploader 消耗、上传的测试输入。

1. 先在受控位置创建一个全新独立测试工作目录（包含同版本四个 ps1、modules、configs、logs），另建空 sample 子目录。必须位于真实 Report 目录之外；用独立工作目录避免 configs\state.json 共用。使用独立目标或不重叠的获准数据，切忌将已上传样本再次送入同一个 Live 目标。
2. 打开真实 Report 目录，选取已停止写入且允许整份上传的文件，保留原始文件名，使用 Explorer Ctrl+C → 粘贴至 sample（不是剪切）。建议 QueryStartReport、QueryExecutionReport、QueryExecutionAggregationReport、SystemCounterAggregationReport 各一份；根据实际事件日期选样。
3. **只读检查**：在测试工作目录确认文件类型及节点，以下读取 CSV 仅输出文件名、Member ID 和行数：

```powershell
Get-ChildItem -LiteralPath '.\sample' -File -Filter '*Report_*.log' |
    Where-Object Name -NotLike '*_f.log' |
    ForEach-Object {
        $_.Name
        Import-Csv -LiteralPath $_.FullName |
            Group-Object GatewayObjectId | Select-Object Name,Count
    }
```

预期每份文件有行数且仅有本节点 ID。确认 sample 非空，且没有其他目录、链接、History/Temp 或额外日志；如果发现不匹配先停止，不修改原始文件。记录冻结批次的文件清单与行数。
4. 用第 2 步相应目标生成的基础配置放到测试工作目录 configs\Config.json；在该目录按第 4 步执行 Setup，路径填 sample 绝对路径（第 4 步检查的期望路径也填 sample）。
5. 仅手工运行第 6.2 步 Uploader（确认当前目录和配置都指向 sample，真实 Report 不在其扫描范围）。Uploader 会移动、归档这些副本并上传。首轮结束后停止，用第 6.3 步 KQL 对照冻结批次各类 Raw 行数并确认 Parsed，记录业务日期及窗口。不要给 sample 设置持续任务。
6. 若后续 Live 接入，返回主流程第 3–4、6 步，在原目标核对去重/范围，使用独立 Live 工作目录及真实路径，不能直接把样本测试成功当成生产批准。

## 历史证据与参考

- [2026-11-17 原版 Runbook（固定 Git 版本）](https://github.com/ZeonZheng/fabric-toolbox/blob/56f9846289814ca5b2a9f8900a91137855862705/monitoring/fabric-platform-monitoring/gateway/project/docs/DEPLOYMENT_RUNBOOK.md) 保留历史施工步骤、Secret 粘贴及任务路径排障。
- [单节点 POC 实测记录](../archive/poc/POC_STATUS.md)：2026-11-13 首轮真实采集已观察到八类 Performance Reports、History 及 Gateway 同名文件重新生成；不能证明长期可靠性或 PROD 安全。
- [与上游实现的差异](../reference/UPSTREAM_CHANGES.md)：Setup/Uploader 源文件未改动，Heartbeat 修复及 Parser 变更可追溯。当前版本要求来自实际源码；未把未来 Tail Collector 或 Manifest 设计写成已实现功能。
- [当前进度](../tracking/STATUS.md) · [问题台账](../tracking/ISSUES.md) · [字段覆盖](../reference/FIELD_COVERAGE.md) · [返回项目首页](../README.md)。

本次文档修订依据 Git 源码及历史单节点记录，未在新 VM、Fabric Workspace 或正式环境执行上述命令。正式验收以现场结果为准。
