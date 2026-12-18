# Fabric Notebook

按[部署手册](../docs/DEPLOYMENT_RUNBOOK.md)执行。两个文件用途不同。

1. **[Jumpstart Installer](Jumpstart%20Installer%20-%20Gateway%20Monitoring.ipynb)** 在新 Workspace 安装监控组件。已有目标组件时跳过，不要覆盖安装。
2. **[Gateway Monitoring Setup](Gateway%20Monitoring%20Setup.ipynb)** 从目标 Workspace 生成配置。下载的 `builtin/config.json` 含密钥，仅存放在受控位置，不提交 Git。

提交版仍需在目标环境验证。不要将旧机器的配置和本机加密密文直接复制到另一节点。
