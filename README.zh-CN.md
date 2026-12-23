# som-tools

[English](README.md) | 简体中文

本仓库用于维护 InHand 核心板（SoM）的开发主机配置脚本、工具链配置和板卡诊断工具。

## 状态

本仓库暂未提供工具或安装包。Core62L 的 SDK 和板卡检查指南见下表。

## 相关仓库

| 任务 | 资料 |
| --- | --- |
| 获取板级支持包（BSP）和镜像构建脚本 | [Core62L](https://github.com/inhandnet/Core62L) |
| 在 Ubuntu 24.04 上配置 SDK 和工具链 | [som-docs · 获取 SDK](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/low-level-development/get-the-sdk.mdx) |
| 检查 Core62L-EVM 的固件版本、存储和网络 | [som-docs · 板卡检查](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/low-level-development/board-checks.mdx) |

## 参与贡献

请向 `master` 提交拉取请求（PR）。新增工具时，请注明适用的核心板型号、开发主机操作系统和依赖项，给出可复现的命令、预期输出和实际测试范围。如果工具会更改板卡状态，请在命令前说明影响和恢复方法。

## 安全

请隐去日志和截图中的凭据与内部网络信息。发现安全漏洞时，请私下联系维护者。

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)。第三方软件保留各自的许可证。
