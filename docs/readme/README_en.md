<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | Stop Windows Update Tool (Win Stop Update)" width="300" />
</a>

<h1>Stop Windows Update Tool (Win Stop Update)</h1>

<p>Stop, lock or restore Windows Update: single portable file, 100% restorable at any time.</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/stop-windows-update-tool/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/stop-windows-update-tool?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> This software is proprietary freeware. See [LICENSE](../../LICENSE) for terms.
> Under development: only features and platforms that were actually tested are listed.

<p align="center"><img src="../../images/應用程式執行畫面.png" alt="Stop Windows Update Tool main window" width="640" /></p>

## Key Features

- **Three update modes, one click each**: Full Stop (disables update services and tasks and blocks self-healing restarts), Lock Current Version (keeps monthly security patches, blocks only major-version upgrades; recommended for Win10 ESU), and Restore Normal Updates.
- **100% symmetric restore**: the original update settings are backed up before the first change and never overwritten by later mode switches; restoring reverts every item from that backup.
- **Built-in safeguards**: clearing the pending-install cache only removes `SoftwareDistribution\Download` and keeps the `DataStore` update history; the `hosts` file is never modified.
- **Maintenance & diagnostics**: live view of update-service and backup status, detection of legacy residue or configuration problems, and one-click copy of a diagnostic report (personal paths masked).
- **Single portable file**: one 32-bit executable with Traditional Chinese, Simplified Chinese and English UI, light and dark themes.

## Download & Verification

Visit [GitHub Releases](https://github.com/robert820/stop-windows-update-tool/releases/latest) to download the latest version and view release notes.

| File | Size | VirusTotal |
| --- | --- | --- |
| [`StopWindowsUpdate-v1.0.1.exe`](https://github.com/robert820/stop-windows-update-tool/releases/download/v1.0.1/StopWindowsUpdate-v1.0.1.exe) | `6.87 MB` | [VirusTotal](https://www.virustotal.com/gui/file/67ffd55110487693ccf157724318bcc007cbb5e87846f58317ad098c1d06b046) |

<details><summary><strong>SHA-256 hash and verification command</strong></summary>

`67ffd55110487693ccf157724318bcc007cbb5e87846f58317ad098c1d06b046`

```powershell
certutil -hashfile StopWindowsUpdate-v1.0.1.exe SHA256
```

</details>

> This executable is not signed with a commercial EV code-signing certificate, so some antivirus products may raise heuristic false positives. Please compare the SHA-256 hash above after downloading.

## Quick Start

1. Run `StopWindowsUpdate-v1.0.1.exe` **as administrator** (single portable file, no installation).
2. Pick an update mode on the Home page and click Apply; the status banner shows the result.
3. Switch back to Restore Normal Updates at any time to restore the original settings from the backup.

## System Requirements

| OS | Support | Notes |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | Full support | All three modes; administrator privileges required; v1.0.1 launch and clean close (exit code 0) verified on Win10 64/32-bit |
| Windows 8.1 / 8, Windows 7 SP1 (64-bit / 32-bit) | Stop, restore and diagnostics | No Lock Current Version mode; no `UsoSvc` / `WaaSMedicSvc`; v1.0.1 launch and clean close (exit code 0) verified across all 64/32-bit VMs |

## FAQ

<details>
<summary>Windows SmartScreen says "Windows protected your PC". What should I do?</summary>

Because this independent tool is not signed with a commercial EV certificate, SmartScreen may warn on first run. Click **More info** → **Run anyway**, and make sure the file's SHA-256 matches the table above.

</details>

<details>
<summary>Why is Lock Current Version unavailable on Windows 7 / 8?</summary>

That mode relies on Windows 10 / 11 update policies. On older systems the card is disabled and labelled "Windows 10 / 11 only".

</details>

## Support & Official Page

- Illustrated guide: [Stop Windows Update Tool guide (DEI 3C)](https://blog.dei3c.com/2026/08/windows-stop-update-tool.html)
- Issues and feedback: [GitHub Issues](https://github.com/robert820/stop-windows-update-tool/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-party notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
