# 2026-11-23｜POC 证据目录

## 当日最终结果

- Mashup 从[最小范围检查](MASHUP_MINIMAL_PRECHECK_REVIEW.md)、[旧版兼容性](MASHUP_LEGACY_CANDIDATE_COMPATIBILITY_PASS.md)到[手工部署](MASHUP_MANUAL_DEPLOYMENT_20261123.md)。[首次无数据](MASHUP_POSTCHECK_1045_REVIEW.md)后，[新记录 4/4 通过](MASHUP_POSTCHECK_PASS_1105_REVIEW.md)。旧版全量候选仍禁用。
- 采集验证包括[源码](UPLOADER_SOURCE_RELIABILITY_REVIEW.md)、[VM 快照](GW002_VM_READONLY_SNAPSHOT_20261123.md)、[递归检查](GW002_VM_RECURSIVE_FOLLOWUP_20261123.md)、[重试配置](GW002_HTTP_RETRY_CONFIG_REVIEW_20261123.md)、[同路径 Move](GW002_T1_SAME_PATH_MOVE_RESULT.md)与[模拟部分失败](GW002_T2_OFFLINE_PARTIAL_BATCH_FAILURE_PASS.md)。未证明文件级完整性。

## 早间 Shape Follow-up（部署前记录）

- [用户本地 MCP 原始脱敏报告](gateway-mashup-shape-followup-20261123-0949-SGT.sanitized.md)：Raw 36 行；44/44 + 35/35 元素 long 可转，数组同时存在 6/6 等长，MaxIO 12/14 有小数。查询 4、6 经本地修正运行成功。
- [独立技术评审](MASHUP_SHAPE_FOLLOWUP_REVIEW.md)：更正 GitHub KQL 单参数 floor 错误；对照可读 Semantic Model/Report/Dashboard，未观察到四个 Mashup 字段直接引用（不代表没有间接消费）；说明未决的数组业务语义与 Schema 方案。

**早间判定（见顶部当日最终结果）：Ready for candidate redesign discussion；实际 Mashup Parser 仍为旧版、Candidate Blocked，未批准部署或变更 PROD。**
