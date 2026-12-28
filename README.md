<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows 停止更新工具 (Win Stop Update)" width="300" />
</a>

<h1>Windows 停止更新工具 (Win Stop Update)</h1>

<p>停止、鎖定或還原 Windows Update：單檔免安裝，隨時可 100% 還原。</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/stop-windows-update-tool/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/stop-windows-update-tool?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。
> 開發中：功能與相容性僅列出已實際測試的項目。

<p align="center"><img src="images/應用程式執行畫面.png" alt="Windows 停止更新工具主畫面" width="640" /></p>

## 主要功能

- **三種更新模式，一鍵切換**：完全停止更新（停用服務與排程任務並防止系統自癒重啟）、僅鎖定目前大版本（照常接收每月安全修補，只阻擋跨大版本升級，Win10 ESU 推薦）、恢復正常更新。
- **100% 對稱還原**：首次修改前自動備份原始更新設定，之後切換模式不會覆蓋備份；恢復正常更新時依備份逐項還原。
- **安全保護機制**：清理待安裝快取時只清除 `SoftwareDistribution\Download`，保留 `DataStore` 更新紀錄；不修改 `hosts` 檔。
- **維護與診斷**：即時顯示更新服務與備份狀態，偵測舊版殘留或設定異常；可一鍵複製診斷報告（已遮蔽個人路徑），方便回報問題。
- **單檔免安裝**：單一 32 位元執行檔，支援繁體中文、简体中文與 English，淺色／深色模式。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/stop-windows-update-tool/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| [`StopWindowsUpdate-v1.0.1.exe`](https://github.com/robert820/stop-windows-update-tool/releases/download/v1.0.1/StopWindowsUpdate-v1.0.1.exe) | `6.87 MB` | [VirusTotal](https://www.virustotal.com/gui/file/67ffd55110487693ccf157724318bcc007cbb5e87846f58317ad098c1d06b046) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`67ffd55110487693ccf157724318bcc007cbb5e87846f58317ad098c1d06b046`

```powershell
certutil -hashfile StopWindowsUpdate-v1.0.1.exe SHA256
```

</details>

> 本執行檔未購買商業 EV 程式碼簽章，部分防毒軟體可能出現啟發式誤報，建議下載後比對上方 SHA-256 雜湊值。

## 快速上手

1. 以**系統管理員身分**執行 `StopWindowsUpdate-v1.0.1.exe`（單檔免安裝）。
2. 在主頁選擇更新模式並點選「套用」，狀態列會顯示目前結果。
3. 需要時隨時切回「恢復正常更新」，即可依備份還原原始設定。

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | 完整支援 | 三種模式皆可使用；需系統管理員權限；v1.0.1 已於 Win10 64/32 位元通過啟動與關閉驗證（結束碼 0） |
| Windows 8.1 / 8、Windows 7 SP1 (64-bit / 32-bit) | 支援停止、還原與診斷 | 不提供「僅鎖定目前大版本」；沒有 `UsoSvc`、`WaaSMedicSvc`；v1.0.1 已於 64/32 位元全機隊通過啟動與關閉驗證（結束碼 0） |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立開發者工具未購買商業 EV 程式碼簽章，首次執行可能觸發 SmartScreen 警告。請點擊「**其他資訊**」→「**仍要執行**」，並確認檔案 SHA-256 與上方驗證表一致。

</details>

<details>
<summary>為什麼 Windows 7／8 看不到「僅鎖定目前大版本」？</summary>

此模式依賴 Windows 10 / 11 的更新原則，舊系統不支援，卡片會停用並提示「僅適用 Windows 10 / 11」。

</details>

## 支援與官方專頁

- 圖文介紹：[Windows 停止更新工具圖文介紹（得翼科技 DEI 3C）](https://blog.dei3c.com/2026/08/windows-stop-update-tool.html)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/stop-windows-update-tool/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
