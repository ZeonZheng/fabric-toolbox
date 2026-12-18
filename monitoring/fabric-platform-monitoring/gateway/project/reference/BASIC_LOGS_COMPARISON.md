# Gateway Basic Logs • pbigtwmonitor vs Fabric Platform Monitoring

**2026-12-18 · Source review only** · [Project status](../tracking/STATUS.md)

**For incident diagnosis, pbigtwmonitor offers more out of the box.** Its Power Query model turns gateway service traces into searchable events. **For continuous monitoring, keep Fabric Platform Monitoring (FPM).** It already covers job execution, node health and counters. Its optional Lakehouse archive provides a starting point for service-log analysis.

## Architecture

```mermaid
flowchart TD
    A["Gateway service logs"] --> B["Legacy file copy to ADLS Gen2"]
    A --> C["FPM Lakehouse.UploadLogs"]
    B --> D["Power Query parser"]
    E["Local export via FromDisk"] --> D
    D --> F["Logs and artifact traces"]
    C --> G["Lakehouse raw files"]
    G -. proposed .-> H["Service log parser and KQL view"]
    I["Performance reports"] --> J["FPM Eventstream"]
    J --> K["Eventhouse and Power BI Jobs"]
```

The dashed path is a proposal. Heartbeat and node information have their own collection paths. Performance reports can also be archived through Lakehouse.UploadReports.

## What each solution covers

| Question | [pbigtwmonitor](https://github.com/RuiRomano/pbigtwmonitor/blob/cbc884a9539a9b8533ceb55da9ed3891d9df0e52/README.md) | [Microsoft FPM](https://github.com/microsoft/fabric-toolbox/blob/8a96c3119fdcb8b2becba7ea486153e09d9c4b23/monitoring/fabric-platform-monitoring/README.md) |
| --- | --- | --- |
| Which files? | [Uploader](https://github.com/RuiRomano/pbigtwmonitor/blob/cbc884a9539a9b8533ceb55da9ed3891d9df0e52/UploadGatewayLogs.ps1) copies changed root-level *.log files to ADLS Gen2. The disk template also reads local exports. | [Uploader](https://github.com/microsoft/fabric-toolbox/blob/8a96c3119fdcb8b2becba7ea486153e09d9c4b23/monitoring/fabric-platform-monitoring/gateway/PowerShellScript/modules/UploadGatewayLogs.psm1) selects changed root-level *.log files when Lakehouse.UploadLogs is enabled and VerboseLogSendInterval has elapsed. The interval name does not restrict severity. |
| What reaches the report? | [Model](https://github.com/RuiRomano/pbigtwmonitor/blob/cbc884a9539a9b8533ceb55da9ed3891d9df0e52/PBIP/Gateway%20Monitor.Dataset/model.bim) groups multiline DM. records and extracts time, severity, activity IDs and message for the [Logs page](https://github.com/RuiRomano/pbigtwmonitor/blob/cbc884a9539a9b8533ceb55da9ed3891d9df0e52/Images/PBI_LogPage.png). | Basic Logs land as files by gateway, type and date. EventHubs.UploadReports handles reports only. The [KQL schema](https://github.com/microsoft/fabric-toolbox/blob/8a96c3119fdcb8b2becba7ea486153e09d9c4b23/monitoring/fabric-platform-monitoring/src/Gateway/Gateway%20Monitoring.KQLDatabase/DatabaseSchema.kql) and [report](https://github.com/microsoft/fabric-toolbox/blob/8a96c3119fdcb8b2becba7ea486153e09d9c4b23/monitoring/fabric-platform-monitoring/src/Gateway/Gateway%20Monitoring.Report/report.json) show no equivalent service-log parser or Logs page. |
| Can errors be linked to a model? | LogsArtifactTrace extracts WorkspaceId and DatasetId when GatewayInfo contains the expected EvaluationTraceContext payload. | Job Details exposes query errors and available item context. A network or service failure may have no matching query. |
| How reliable is capture? | LastWriteTimeUtc and LastRun select whole files. | LastWriteTime and VerboseLastRun select whole files. Move, Temp and Merge apply to performance reports. Neither service-log path guarantees record-level delivery. |

**Configuration check.** A working Jobs page with Lakehouse.UploadLogs disabled can leave no Basic Logs archive. When enabled, check the gateway service-log root and Lakehouse files separately. The fork [uploader at review time](https://github.com/ZeonZheng/fabric-toolbox/blob/8da08fc63573cfcb0a136df294dbace2eac80342/monitoring/fabric-platform-monitoring/gateway/PowerShellScript/modules/UploadGatewayLogs.psm1) uses the same routing gates.

## Three checks before reuse

1. **GatewayInfo and GatewayErrors.** Both are in the documented default filter. Test multiline exceptions and non-ASCII text. The PBIP parser assumes Windows-1252 and the Logs table limits EventText to 1,000 characters by default.
2. **GatewayNetwork.** The checked-in PBIP value includes this prefix, while the documented default omits it. Set LogFilters to `gatewayerrors,gatewayinfo,gatewaynetwork` explicitly. Check parsed counts against source events for each family.
3. **Traceability.** Use the [FromDisk template](https://github.com/RuiRomano/pbigtwmonitor/blob/cbc884a9539a9b8533ceb55da9ed3891d9df0e52/Gateway%20Monitor%20-%20FromDisk.pbit) on a sanitized export. Compare a known failed refresh and a network failure. Measure unmatched events and duplicates after rotation or retry before extending FPM. Preserve the current performance pipeline.

[Microsoft gateway log categories](https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-log-files) · [Archived repository](https://github.com/RuiRomano/pbigtwmonitor) · [Deprecation notice commit](https://github.com/RuiRomano/pbigtwmonitor/commit/cbc884a9539a9b8533ceb55da9ed3891d9df0e52) · [FPM revision](https://github.com/microsoft/fabric-toolbox/commit/8a96c3119fdcb8b2becba7ea486153e09d9c4b23)

Rui Romano archived the repository on 2025-12-10 and recommends FPM. Microsoft describes FPM as a solution accelerator without official product support. Links point to upstream files. No third-party files are stored here. Current gateway compatibility and live tenant configuration remain unverified.
