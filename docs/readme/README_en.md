<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI Tech | Stop Windows Update Tool" height="70" />
</a>

<br /><br />

[繁體中文](../../README.md) · [简体中文](README_zh-CN.md) · **English**

# Stop Windows Update Tool (Windows 停止更新工具)

### Three Update Modes · 100% Snapshot Restore · Back to System Defaults Anytime
A free, portable Windows Update management tool (in development)

[![Version](https://img.shields.io/badge/Version-v1.0.0-blue?style=flat-square)](https://github.com/robert820/stop-windows-update-tool/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue?style=flat-square&logo=windows)](https://github.com/robert820/stop-windows-update-tool)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](../../LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-blue?style=flat-square&logo=github)](https://github.com/robert820/stop-windows-update-tool/releases)

> 🚧 **In development**: v1.0.0 is released and still evolving; anything not verified on a real system is marked "unverified".

</div>

---

## 📖 Overview

Windows automatic updates can restart at bad moments, consume bandwidth, or upset drivers and peripherals. Stop Windows Update Tool v1.0.0 offers **three update modes you can switch between at any time**. It takes a system snapshot before the first change, so every mode can be restored precisely without erasing your existing settings or Group Policy.

This is **closed-source freeware**: a single portable executable that requires administrator rights.

---

## ✨ Key Features

### 1. Three update modes
- **Normal (restore system defaults)**: restores registry policies, services and scheduled tasks from the snapshot and re-opens the official update channel.
- **Lock current feature version (recommended for Win10 ESU)**: pins the current feature version through `TargetReleaseVersion`; monthly security updates keep arriving while cross-version upgrades are blocked.
- **Full stop**: disables update-related services and scheduled tasks and writes a no-auto-update policy; restorable with one click.

### 2. 100% snapshot restore
Before the first change it saves registry values (distinguishing "absent" from "present"), service start settings and scheduled-task states. Switching modes never overwrites the original snapshot, and restore returns every item to its original state.

### 3. Anti-self-heal
Handles `WaaSMedicSvc`, `UsoSvc`, `dosvc`, `bits` and `wuauserv` in order, followed by a second drift re-check. Protected scheduled tasks are handled through a SYSTEM-level helper so Windows self-repair cannot flip them back.

### 4. Five-state diagnostics
Shows the current state with double verification ("recorded" and "actually effective"), with no dead ends, and expandable service and task details.

### 5. More
- Pending-update cache cleanup: clears only `SoftwareDistribution\Download` and keeps update history intact.
- Dark/light theme and instant Traditional Chinese / English switching.
- Built-in update check.
- 6.74 MB single executable; no hosts-file edits, no external tools, zero telemetry.

---

## 📸 Screenshots

<div align="center">
  <img src="../../images/應用程式執行畫面.png" alt="Stop Windows Update Tool v1.0.0 main page: three update modes and cache maintenance" width="720" />
</div>

---

## 📦 Download & Usage

### 📥 Download
Get `stop_windows_update.exe` (v1.0.0) from the [Releases page](https://github.com/robert820/stop-windows-update-tool/releases).

| Item | Value |
| --- | --- |
| Version / date | v1.0.0 (2026-12-10) |
| Size | 6.74 MB (7,072,256 bytes) |
| SHA-256 | `c55ca3ad8de1325e5b6d5cd8acd1ae12880bb56d90df070c7d308f7d54241d79` |
| VirusTotal | [67/69 passed](https://www.virustotal.com/gui/file/c55ca3ad8de1325e5b6d5cd8acd1ae12880bb56d90df070c7d308f7d54241d79) |

VirusTotal note: 2 of 69 engines (Gridinsoft and Tamiza, little-known heuristic engines) flag it while all mainstream antivirus engines pass. This is low false-positive noise; please read the report.

### 🚀 Usage
1. Run as **Administrator**.
2. Pick a mode on the overview page and wait for it to finish.
3. Restart when prompted; to go back, switch to "Normal".

---

## 🖥️ System Compatibility & Requirements

- **Tested**: Windows 10 21H2 (zh-TW) and Windows 11 virtual machines.
- **Supported range**: Windows 7 SP1 – Windows 11. Windows 7 is handled for fonts, version detection and service differences (it has no UsoSvc/WaaSMedicSvc and does not offer "Lock current feature version", which is Win10/11 only).
- **Windows 8 / 8.1 / WinPE**: designed to be compatible, **unverified**.
- **Architecture**: one 32-bit executable that runs on both 32-bit and 64-bit Windows.
- **Permissions**: administrator rights required; no .NET or VC++ redistributable needed.

---

## ❓ Frequently Asked Questions (FAQ)

<details>
<summary><b>Q1: Is it really free? Can repair shops use it?</b></summary>
A: Free for personal, business and repair-shop use; see <a href="../../LICENSE">LICENSE</a>. Selling it or bundling it for a fee is prohibited.
</details>

<details>
<summary><b>Q2: Will antivirus flag it?</b></summary>
A: The tool changes services and registry settings, so a few heuristic engines may flag it. v1.0.0 scores 67/69 on VirusTotal, flagged only by 2 little-known engines; the report is public.
</details>

<details>
<summary><b>Q3: How do I return to the original state?</b></summary>
A: Switch to "Normal". The tool restores every item from the snapshot taken on first use; restart afterwards.
</details>

<details>
<summary><b>Q4: Does it need to stay running?</b></summary>
A: No. Close it once the change is applied.
</details>

---

## 💬 Support & Feedback

- 🐛 [Issues page](https://github.com/robert820/stop-windows-update-tool/issues)
- 🌐 DEI Tech website: [https://blog.dei3c.com](https://blog.dei3c.com)

---

## 📄 License

Proprietary Freeware; see [LICENSE](../../LICENSE). Third-party notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md).
