<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows 停止更新工具 (Win Stop Update)" width="300" />
</a>

<h1>Windows 停止更新工具 (Win Stop Update)</h1>

<p>停止、锁定或还原 Windows Update：单文件免安装，随时可 100% 还原。</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/stop-windows-update-tool/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/stop-windows-update-tool?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。
> 开发中：功能与兼容性仅列出已实际测试的项目。

<p align="center"><img src="../../images/應用程式執行畫面.png" alt="Windows 停止更新工具主界面" width="640" /></p>

## 主要功能

- **三种更新模式，一键切换**：完全停止更新（停用服务与计划任务并防止系统自愈重启）、仅锁定当前大版本（照常接收每月安全补丁，只阻止跨大版本升级，Win10 ESU 推荐）、恢复正常更新。
- **100% 对称还原**：首次修改前自动备份原始更新设置，之后切换模式不会覆盖备份；恢复正常更新时按备份逐项还原。
- **安全保护机制**：清理待安装缓存时只清除 `SoftwareDistribution\Download`，保留 `DataStore` 更新记录；不修改 `hosts` 文件。
- **维护与诊断**：实时显示更新服务与备份状态，检测旧版残留或设置异常；可一键复制诊断报告（已遮蔽个人路径），方便反馈问题。
- **单文件免安装**：单个 32 位可执行文件，支持繁體中文、简体中文与 English，浅色／深色模式。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/stop-windows-update-tool/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| [`StopWindowsUpdate-v1.0.1.exe`](https://github.com/robert820/stop-windows-update-tool/releases/download/v1.0.1/StopWindowsUpdate-v1.0.1.exe) | `6.87 MB` | [VirusTotal](https://www.virustotal.com/gui/file/67ffd55110487693ccf157724318bcc007cbb5e87846f58317ad098c1d06b046) |

<details><summary><strong>SHA-256 哈希值与验证命令</strong></summary>

`67ffd55110487693ccf157724318bcc007cbb5e87846f58317ad098c1d06b046`

```powershell
certutil -hashfile StopWindowsUpdate-v1.0.1.exe SHA256
```

</details>

> 本可执行文件未购买商业 EV 代码签名，部分杀毒软件可能出现启发式误报，建议下载后比对上方 SHA-256 哈希值。

## 快速上手

1. 以**管理员身份**运行 `StopWindowsUpdate-v1.0.1.exe`（单文件免安装）。
2. 在主页选择更新模式并点击“应用”，状态栏会显示当前结果。
3. 需要时随时切回“恢复正常更新”，即可按备份还原原始设置。

## 系统要求

| 操作系统 | 支持状态 | 说明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | 完整支持 | 三种模式均可使用；需管理员权限；v1.0.1 已于 Win10 64/32 位通过启动与关闭验证（退出码 0） |
| Windows 8.1 / 8、Windows 7 SP1 (64-bit / 32-bit) | 支持停止、还原与诊断 | 不提供“仅锁定当前大版本”；没有 `UsoSvc`、`WaaSMedicSvc`；v1.0.1 已于 64/32 位全机队通过启动与关闭验证（退出码 0） |

## 常见问题

<details>
<summary>Windows SmartScreen 显示“已保护你的电脑”怎么办？</summary>

因独立开发者工具未购买商业 EV 代码签名，首次运行可能触发 SmartScreen 警告。请点击“**更多信息**”→“**仍要运行**”，并确认文件 SHA-256 与上方验证表一致。

</details>

<details>
<summary>为什么 Windows 7／8 看不到“仅锁定当前大版本”？</summary>

此模式依赖 Windows 10 / 11 的更新策略，旧系统不支持，卡片会停用并提示“仅适用 Windows 10 / 11”。

</details>

## 支持与官方专页

- 图文介绍：[Windows 停止更新工具图文介绍（得翼科技 DEI 3C）](https://blog.dei3c.com/2026/08/windows-stop-update-tool.html)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/stop-windows-update-tool/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
