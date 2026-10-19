<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows 停止更新工具" height="70" />
</a>

<br /><br />

[繁體中文](../../README.md) · **简体中文** · [English](README_en.md)

# Windows 停止更新工具 (Stop Windows Update Tool)

### 三种更新管理模式 · 100% 快照还原 · 随时回到系统默认
免费、免安装的 Windows 更新管理工具（开发中）

[![Version](https://img.shields.io/badge/Version-v1.0.0-blue?style=flat-square)](https://github.com/robert820/stop-windows-update-tool/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue?style=flat-square&logo=windows)](https://github.com/robert820/stop-windows-update-tool)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](../../LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-blue?style=flat-square&logo=github)](https://github.com/robert820/stop-windows-update-tool/releases)

> 🚧 **开发中**：v1.0.0 已发布，功能持续调整；未实机验证的项目一律标示“未验证”。

</div>

---

## 📖 软件简介

Windows 的自动更新可能在不合适的时机重启、占用带宽，或让驱动与外设出问题。“Windows 停止更新工具” v1.0.0 提供**三种可随时切换的更新管理模式**，并在第一次修改前先建立系统快照，之后任何模式都能按快照精准还原，不会抹除您原有的设置与组策略。

本工具为**闭源免费软件**，单一免安装可执行文件，需管理员权限。

---

## ✨ 功能介绍

### 1. 三种更新管理模式
- **正常更新（恢复系统默认）**：按快照还原注册表策略、服务与计划任务，恢复官方更新通道。
- **仅锁定当前大版本（Win10 ESU 推荐）**：通过 `TargetReleaseVersion` 锁定当前功能版本，仍可接收每月安全补丁，阻断跨大版本升级。
- **完全停止更新**：停用更新相关服务与计划任务，并写入禁止自动更新策略；随时可一键无损还原。

### 2. 100% 快照还原
首次修改前先保存注册表值（区分“不存在”与“原值”）、服务启动设置与计划任务状态，模式切换不会覆盖原始快照，还原时逐项恢复原状。

### 3. 防自愈机制
依次处理 `WaaSMedicSvc`、`UsoSvc`、`dosvc`、`bits`、`wuauserv`，并进行二次漂移复查；受保护的计划任务以系统权限辅助处理，避免 Windows 自动修复把设置改回去。

### 4. 五态诊断面板
以“记录”与“实际生效”双重验证呈现当前状态，不留死路，并可展开查看服务与计划任务明细。

### 5. 其他
- 待安装更新缓存清理：仅清空 `SoftwareDistribution\Download`，完整保留更新历史记录。
- 深色／浅色主题、繁体中文／English 界面即时切换。
- 内置自动更新检查。
- 单一可执行文件 6.74 MB，不写入 hosts、不调用外部工具、零遥测。

---

## 📸 软件操作画面

<div align="center">
  <img src="../../images/應用程式執行畫面.png" alt="Windows 停止更新工具 v1.0.0 主界面：三种更新管理模式与缓存维护" width="720" />
</div>

---

## 📦 下载与使用说明

### 📥 下载方式
前往 [Releases 页面](https://github.com/robert820/stop-windows-update-tool/releases) 下载 `stop_windows_update.exe`（v1.0.0）。

| 项目 | 内容 |
| --- | --- |
| 版本／日期 | v1.0.0（2026-12-10） |
| 大小 | 6.74 MB（7,072,256 字节） |
| SHA-256 | `c55ca3ad8de1325e5b6d5cd8acd1ae12880bb56d90df070c7d308f7d54241d79` |
| VirusTotal | [67/69 通过](https://www.virustotal.com/gui/file/c55ca3ad8de1325e5b6d5cd8acd1ae12880bb56d90df070c7d308f7d54241d79) |

VirusTotal 说明：69 家引擎中 2 家（Gridinsoft、Tamiza，冷门启发式引擎）有标记，主流杀毒引擎均通过；属低误报噪声，请以报告为准。

### 🚀 使用指南
1. 以**管理员身份**运行。
2. 在“总览与模式切换”选择模式，等待完成。
3. 按提示重启电脑后生效；想恢复时切回“正常更新”即可。

---

## 🖥️ 系统兼容性与需求

- **已实测**：Windows 10 21H2（zh-TW）与 Windows 11 虚拟机。
- **支持范围**：Windows 7 SP1 – Windows 11。Windows 7 已针对字体、版本检测与服务差异做兼容处理（Win7 没有 UsoSvc／WaaSMedicSvc，也不提供“仅锁定当前大版本”，仅 Win10／11 可用）。
- **Windows 8 / 8.1 / WinPE**：设计上兼容，**未验证**。
- **架构**：单一 32 位可执行文件，32／64 位 Windows 通用。
- **权限**：需要管理员权限；无需安装 .NET 或 VC++ 运行库。

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>Q1: 完全免费吗？维修同行可以使用吗？</b></summary>
A: 免费提供个人、企业与维修工作室使用，详见 <a href="../../LICENSE">LICENSE</a>；禁止单独销售或收费捆绑。
</details>

<details>
<summary><b>Q2: 杀毒软件会误报吗？</b></summary>
A: 本工具需修改服务与注册表设置，个别启发式引擎可能标记。v1.0.0 在 VirusTotal 为 67/69 通过，仅 1 家冷门引擎标记，您可自行查看报告。
</details>

<details>
<summary><b>Q3: 如何回到原来的状态？</b></summary>
A: 切换到“正常更新”，工具会按首次建立的快照逐项还原，之后重启即可。
</details>

<details>
<summary><b>Q4: 需要常驻后台吗？</b></summary>
A: 不需要，应用完成后即可关闭。
</details>

---

## 💬 问题反馈与支持

- 🐛 [Issues 页面](https://github.com/robert820/stop-windows-update-tool/issues)
- 🌐 得翼科技官方网站：[https://blog.dei3c.com](https://blog.dei3c.com)

---

## 📄 授权条款 (License)

专有免费软件授权（Proprietary Freeware），详见 [LICENSE](../../LICENSE)。第三方组件声明见 [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)。
