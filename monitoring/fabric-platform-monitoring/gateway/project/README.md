# Gateway Monitoring

从每台 Gateway 服务器采集心跳、节点信息和性能日志，经 Fabric Eventstream 写入 Eventhouse，在 Power BI 中查看节点状态、资源利用率和查询耗时。

## [开始部署 → DEPLOYMENT_RUNBOOK.md](docs/DEPLOYMENT_RUNBOOK.md)

第一次部署只读这份指南。从第 1 步开始，已有监控环境则从第 2 步开始。做到第 7 步就能看报表。需要持续采集时再做第 8、9 步。

| 其他需要 | 直接打开 |
| --- | --- |
| 某一步报错或报表为空 | [按症状排查](docs/TROUBLESHOOTING.md) |
| 想知道已经验证了什么 | [当前进度](tracking/STATUS.md) |
| 想知道哪些日志和字段进了报表 | [字段清单](reference/FIELD_COVERAGE.md) |

## 文件放在哪里

- **[docs](docs/)** 只有部署和排障两份操作手册。
- **[notebooks](notebooks/)** 是指南用到的两个 Fabric Notebook。VM 上的 [PowerShell 脚本](../PowerShellScript/)在项目目录外。
- **[reference](reference/README.md)** 解释数据怎么流转、字段怎么使用，以及怎么深入核对数据。
- **[tracking](tracking/STATUS.md)** 记录进度、问题、决定和变更。
- **[archive](archive/README.md)** 保存历次实验、原始证据和未上线设计。部署时无需打开。
