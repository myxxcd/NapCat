# NapCat 社区适配包

![Windows x64](https://img.shields.io/badge/Windows-x64-0078D4) ![QQ 9.9.38（55539）](https://img.shields.io/badge/QQ-9.9.38%20%2855539%29-0E9F8A) [![累计下载量](https://img.shields.io/github/downloads/myxxcd/NapCat/total?label=Downloads&color=8250DF)](https://github.com/myxxcd/NapCat/releases)

为使用 **AstriaX** 的 Windows 用户整理的 NapCat 运行包，适配 **QQ 9.9.38（55539）**。下载 ZIP 后直接导入管理器，无需解压。

[![下载 v4.18.43 ZIP](https://img.shields.io/badge/Download-v4.18.43%20ZIP-238636?style=for-the-badge)](https://github.com/myxxcd/NapCat/releases/download/NapCat/NapCatV4.18.43.QQ55539.zip)

**[直接下载（约 145 MiB）](https://github.com/myxxcd/NapCat/releases/download/NapCat/NapCatV4.18.43.QQ55539.zip)** · [所有版本](https://github.com/myxxcd/NapCat/releases) · [反馈问题](https://github.com/myxxcd/NapCat/issues)

> **版本说明**：v4.18.43 是社区适配包的发行号，内含 NapCat 核心 **4.18.42**。本仓库仅分发适配包和使用说明，官方源码见 [NapNeko/NapCatQQ](https://github.com/NapNeko/NapCatQQ)。

## 下载前确认

| 项目 | 本版要求或限制 |
| --- | --- |
| 系统 | Windows x64 |
| 管理器 | 支持 Node 运行时的 AstriaX |
| 安装方式 | 导入 ZIP，不是独立安装程序 |
| 实例 | 同一版本只绑定一个实例 |
| 功能限制 | `packetBackend` 已关闭，依赖该后端的功能不可用 |

## 首次安装

1. 点击上方下载链接，保存 `NapCatV4.18.43.QQ55539.zip`。如果从 Releases 页面下载，请在 **Assets** 中选择这个文件，不要选 **Source code** 或首页的 **Code → Download ZIP**。
2. 在 AstriaX 中打开 **下载 → 导入压缩包**，选择刚下载的 ZIP。
3. 确认识别结果是 **NapCat 4.18.43**，点击 **确认导入**。
4. 新建 NapCat 实例，选择 `v4.18.43`，启动后打开管理器显示的本机 WebUI 地址，扫码登录。

首次启动会生成 WebUI 令牌，默认仅监听本机。包内未预置账号、会话或 OneBot 连接。接入机器人框架时，请按自己的服务端配置填写地址和鉴权信息。

## 升级与回退

保留旧版本和旧实例，用新实例试运行。使用同一账号登录前，先停止旧实例。需要回退时，先停止新实例，再启动旧实例。

## 校验下载

在 ZIP 所在文件夹打开 PowerShell，运行：

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\NapCatV4.18.43.QQ55539.zip').Hash
```

v4.18.43 的 SHA-256 应与下列值一致（忽略大小写）。如果不同，请先重新下载再导入。

```text
e8aadc9017cf02743ca80e8a705e2b5f3b88bd69d10ee9b971fd220001538d2f
```

## 遇到问题？

请在 [Issues](https://github.com/myxxcd/NapCat/issues) 中写明 Windows 版本、AstriaX 版本、适配包版本、出错步骤和报错原文。贴日志或截图前，请遮盖 QQ 号、二维码、令牌和本机用户目录。

## 第三方组件

本包包含 NapCat、Node.js、QQ 运行组件及第三方依赖，各组件归其权利人所有，适用各自的许可与使用条款。原有依赖许可文件随包保留。
