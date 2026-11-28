<p align="center">
  <img src="https://raw.githubusercontent.com/fardinbarashi/psGuiAndScriptRolf/refs/heads/main/githubRepoContentDeleteIfYouWant/img/logo.png" alt="Rolf" width="360">
</p>

<h3 align="center">Find and remove inactive local Windows user profiles</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%20%7C%207%2B-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1 | 7+">
  <img src="https://img.shields.io/badge/platform-Windows%2011-0078D4?logo=windows&logoColor=white" alt="Windows 11">
  <img src="https://img.shields.io/badge/GUI%20%2B%20CLI-XAML-0078D4" alt="GUI and CLI">
  <img src="https://img.shields.io/badge/version-1.2-2EA44F" alt="Version 1.2">
</p>

Rolf is a set of PowerShell tools for IT administrators who manage shared workstations, lab machines, terminal servers or enterprise devices where inactive profiles use disk space. Use the GUI for interactive cleanup on local and remote computers, or the CLI for scheduled runs.

> ⚠️ Deleting a profile permanently removes the user's files, AppData, Desktop, Documents and registry profile entries.

![PsGuiRolf](https://raw.githubusercontent.com/fardinbarashi/psGuiAndScriptRolf/refs/heads/main/githubRepoContentDeleteIfYouWant/img/7.jpg)

---

## Tools

| Tool | Script | Use for |
|---|---|---|
| **PsGuiRolf** | `PsGuiRolf - Win11 - Remove-InactiveLocalUserProfiles.ps1` | Interactive cleanup on local and remote computers |
| **PsRolfCli** | `PsRolfCli - Win11 - Remove-InactiveLocalUserProfiles.ps1` | Automated or scheduled cleanup |

---

## Features

| Feature | What you get |
|---|---|
| **XAML interface** | Local and remote profile cleanup from one window |
| **CIM operations** | Profiles handled through CIM, with WSMan to DCOM fallback |
| **Registry cleanup** | Removes entries under `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList` |
| **Safety controls** | Default exclusions and a configurable inactivity limit |
| **Logging and export** | Log of every run and exportable results |

---

## Requirements

| Component | Requirement |
|---|---|
| **PsGuiRolf** | Windows PowerShell 5.1 or PowerShell 7+ |
| **PsRolfCli** | PowerShell 7.0 or later |
| **Permissions** | Administrator |
| **Remote use** | WinRM (WSMan) or DCOM/WMI access and rights |

---

## Quick start

**1. Download** the repository and run PowerShell as administrator.

**2. Start the GUI**

```powershell
& '.\PsGuiRolf - Win11 - Remove-InactiveLocalUserProfiles.ps1'
```

**3. Or run the CLI**

```powershell
& '.\PsRolfCli - Win11 - Remove-InactiveLocalUserProfiles.ps1'
```

---

## Configuration

| Setting | Default | Description |
|---|---|---|
| `$DaysFilterAccounts` | `(Get-Date).AddDays(-180)` | Profiles not used since this date are treated as inactive |

The CLI always excludes `Administrator`, `Default`, `Default User`, `Public` and `WDAGUtilityAccount`.

---

## Changelog

**1.2**
- Improved main script

---

<p align="center">
  Made by <a href="https://www.linkedin.com/in/fardin-barashi-a56310a2/">Fardin Barashi</a> · <a href="LICENSE">License</a>
</p>
