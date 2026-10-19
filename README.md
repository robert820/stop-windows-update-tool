<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows 停止更新工具" height="70" />
</a>

<br /><br />

**繁體中文** · [简体中文](docs/readme/README_zh-CN.md) · [English](docs/readme/README_en.md)

# Windows 停止更新工具

### 三種更新管理模式 · 100% 快照還原 · 隨時回到系統預設
免費、免安裝的 Windows 更新管理工具（開發中）

[![Version](https://img.shields.io/badge/Version-v1.0.0-blue?style=flat-square)](https://github.com/robert820/stop-windows-update-tool/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue?style=flat-square&logo=windows)](https://github.com/robert820/stop-windows-update-tool)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-blue?style=flat-square&logo=github)](https://github.com/robert820/stop-windows-update-tool/releases)

> 🚧 **開發中**：v1.0.0 已發布，功能持續調整；未實機驗證的項目一律標示「未驗證」。

[軟體簡介](#-軟體簡介) · [功能介紹](#-功能介紹) · [軟體操作畫面](#-軟體操作畫面) · [下載與使用說明](#-下載與使用說明) · [系統需求](#-系統相容性與需求) · [常見問題](#-常見問題-faq) · [問題反饋](#-問題反饋與支援)

</div>

---

## 📖 軟體簡介

Windows 的自動更新可能在不適當的時機重新啟動、占用頻寬，或讓驅動與周邊出狀況。「Windows 停止更新工具」v1.0.0 提供**三種可隨時切換的更新管理模式**，並在第一次修改前先建立系統快照，之後任何模式都能依快照精準還原，不抹除您原有的設定與群組原則。

本工具為**閉源免費軟體**，單一免安裝執行檔，需系統管理員權限。

---

## ✨ 功能介紹

### 1. 三種更新管理模式
- **正常更新（恢復系統預設）**：依快照還原登錄原則、服務與排程任務，恢復官方更新管道。
- **僅鎖定目前大版本（Win10 ESU 推薦）**：透過 `TargetReleaseVersion` 鎖定目前功能版本，仍可接收每月安全修補程式，阻斷跨大版本升級。
- **完全停止更新**：停用更新相關服務與排程任務，並寫入禁止自動更新原則；隨時可一鍵無損還原。

### 2. 100% 快照還原
首次修改前先保存登錄值（區分「不存在」與「原值」）、服務啟動設定與排程任務狀態，模式切換不會覆蓋原始快照，還原時逐項回到原狀。

### 3. 防自癒機制
依序處理 `WaaSMedicSvc`、`UsoSvc`、`dosvc`、`bits`、`wuauserv`，並進行二次漂移複查；受保護的排程任務以系統權限輔助處理，避免 Windows 自動修復把設定改回去。

### 4. 五態診斷面板
以「紀錄」與「實際生效」雙重驗證呈現目前狀態，不留死路，並可展開查看服務與排程任務細項。

### 5. 其他
- 待安裝更新快取清除：僅清空 `SoftwareDistribution\Download`，完整保留更新歷史紀錄。
- 深色／淺色主題、繁體中文／English 介面即時切換。
- 內建自動更新檢查。
- 單一執行檔 6.74 MB，不寫入 hosts、不呼叫外部工具、零遙測。

---

## 📸 軟體操作畫面

<div align="center">
  <img src="images/應用程式執行畫面.png" alt="Windows 停止更新工具 v1.0.0 主畫面：三種更新管理模式與快取維護" width="720" />
</div>

---

## 📦 下載與使用說明

### 📥 下載方式
前往 [Releases 頁面](https://github.com/robert820/stop-windows-update-tool/releases) 下載 `stop_windows_update.exe`（v1.0.0）。

| 項目 | 內容 |
| --- | --- |
| 版本／日期 | v1.0.0（2026-12-10） |
| 大小 | 6.74 MB（7,072,256 位元組） |
| SHA-256 | `c55ca3ad8de1325e5b6d5cd8acd1ae12880bb56d90df070c7d308f7d54241d79` |
| VirusTotal | [67/69 通過](https://www.virustotal.com/gui/file/c55ca3ad8de1325e5b6d5cd8acd1ae12880bb56d90df070c7d308f7d54241d79) |

VirusTotal 說明：69 家引擎中 2 家（Gridinsoft、Tamiza，冷門啟發式引擎）有標記，主流防毒引擎皆通過；這屬低誤報雜訊，請以報告為準。

### 🚀 使用指南
1. 以**系統管理員身分**執行。
2. 在「總覽與模式切換」選擇模式，等待完成。
3. 依提示重新啟動電腦後生效；想恢復時切回「正常更新」即可。

---

## 🖥️ 系統相容性與需求

- **已實測**：Windows 10 21H2（zh-TW）與 Windows 11 虛擬機。
- **支援範圍**：Windows 7 SP1 – Windows 11。Windows 7 已針對字型、版本偵測與服務差異做相容處理（Win7 沒有 UsoSvc／WaaSMedicSvc，也不提供「僅鎖定目前大版本」，僅 Win10／11 可用）。
- **Windows 8 / 8.1 / WinPE**：設計上相容，**未驗證**。
- **架構**：單一 32 位元執行檔，32／64 位元 Windows 通用。
- **權限**：需要系統管理員權限；無需安裝 .NET 或 VC++ 可轉發套件。

---

## ❓ 常見問題 (FAQ)

<details>
<summary><b>Q1: 完全免費嗎？維修同業可以使用嗎？</b></summary>
A: 免費提供個人、企業與維修工作室使用，細節見 <a href="LICENSE">LICENSE</a>；禁止單獨販售或收費捆綁。
</details>

<details>
<summary><b>Q2: 防毒軟體會誤報嗎？</b></summary>
A: 本工具需修改服務與登錄設定，個別啟發式引擎可能標記。v1.0.0 在 VirusTotal 為 67/69 通過，僅 2 家冷門引擎標記，您可自行查看報告。
</details>

<details>
<summary><b>Q3: 如何回到原本狀態？</b></summary>
A: 切換到「正常更新」，工具會依首次建立的快照逐項還原，之後重新啟動即可。
</details>

<details>
<summary><b>Q4: 需要常駐背景嗎？</b></summary>
A: 不需要，套用完成後即可關閉。
</details>

---

## 💬 問題反饋與支援

- 🐛 [Issues 頁面](https://github.com/robert820/stop-windows-update-tool/issues)
- 🌐 得翼科技官方網站：[https://blog.dei3c.com](https://blog.dei3c.com)

---

## 📄 授權條款 (License)

專有免費軟體授權（Proprietary Freeware），詳見 [LICENSE](LICENSE)。第三方元件聲明見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
