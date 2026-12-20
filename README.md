# AlloyPilot · Windows x64 组内下载

[下载 v1.1 完整启动包](https://github.com/ruanjl22/AlloyPilot-Windows/releases/download/v1.1/AlloyPilot-Windows-x64-v1.1.zip) · [历史版本](https://github.com/ruanjl22/AlloyPilot-Windows/releases) · [工作台源码](https://github.com/CannotFigureOut/alloy-agent)

## 选版本

| 版本 | 功能 | 下载与校验 |
| --- | --- | --- |
| v1.1 | 设计方案卡、成分与工艺对比、性能目标差距、单独导出方案和运行报告 | [发布页](https://github.com/ruanjl22/AlloyPilot-Windows/releases/tag/v1.1) |
| v1.0 | 本地图谱证据、文献检索和性能预测，保留上一版会话界面 | [发布页](https://github.com/ruanjl22/AlloyPilot-Windows/releases/tag/v1.0) |

## 启动

1. 在发布页的 Assets 中下载名称以 `AlloyPilot-Windows-x64-` 开头的完整 ZIP。页面底部的 Source code 只含此仓库的说明。
2. 右键选择“全部解压”，打开 AlloyPilot 文件夹，双击 `一键启动.cmd`。请保留命令窗口。首次启动会准备运行环境并导入本地图谱。
3. 使用浏览器自动打开的本机页面。需要外部模型时，在“模型设置”中填写自己的密钥。操作前请确认材料和检索证据适合发送到该服务。
4. 退出时在命令窗口按 Ctrl+C。检测环境前请先停止当前工作台，然后双击 `检测本机环境.cmd`。

适用于 Windows 10 / 11 x64，建议系统盘预留 6 GB 以上空间。安装包未做商业代码签名。可用 PowerShell 的 `Get-FileHash .\AlloyPilot-Windows-x64-v1.1.zip -Algorithm SHA256` 核对同版本的 .sha256 文件。

## 升级与回退

请保留旧目录，先关闭工作台，备份 `%LOCALAPPDATA%\AlloyPilot\group-1`，再将目标版本解压到单独的目录并启动。同一 Windows 账户的版本共用数据，切换程序版本不会回滚个人数据。

本仓库仅用于组内分发，需登录并获得读取权限。勿公开转发启动包或上传本地数据、密钥和日志。
