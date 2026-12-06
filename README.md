<div align="center">

# WinManager

**All-in-One Native Windows 10/11 Optimization, Cleaner, Driver Manager, Firewall & Auto-Repair Suite**

**English** · [Tiếng Việt](README.vi.md)

[![Latest Release](https://img.shields.io/badge/Version-v6.0.0-0D9488?style=for-the-badge)](https://github.com/SMVie/WinManager/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1E293B?style=for-the-badge)](#download--installation)
[![Portable](https://img.shields.io/badge/Portable-~7.1%20MB%20Single%20File-059669?style=for-the-badge)](#download--installation)
[![Publisher](https://img.shields.io/badge/Published%20by-SMVie-334155?style=for-the-badge)](https://github.com/SMVie/WinManager)

[Download Setup Wizard](https://github.com/SMVie/WinManager/releases/latest) · [Download Portable](https://github.com/SMVie/WinManager/releases/latest) · [Key Features](#key-features) · [Security & Integrity](#security--safety-guarantees)

</div>

---

## Why Choose WinManager?

Most commercial Windows optimization suites weigh **300–500 MB**, run heavy background services that drain RAM/CPU, push intrusive upsell ads, or install unverified third-party drivers that risk BSODs.

**WinManager** by **SMVie** is engineered for **Speed, Transparency, and Zero-Risk Safety**:

| Aspect | Traditional PC Optimizers | **WinManager (SMVie)** |
| :--- | :--- | :--- |
| **Footprint** | 200 – 500 MB + multiple background services | **~7.1 MB** native single binary, instant startup |
| **Idle Overhead** | 150–400 MB RAM + continuous background CPU | **0% idle background CPU**, zero ads, zero telemetry |
| **Scan Transparency** | Inflated fake issue counts | **100% real OS metrics**, **Dry-Run Preview** before deleting |
| **Safety & Reversibility** | Hard deletes & risky registry hacks | **Recycle Bin**, **Symlink Guard**, **1-Click Rollback**, **Restore Point** |
| **Updates & Integrity** | Manual or bundled adware updaters | **GitHub Releases Auto-Update** with **SHA-256 verification** |

---

## Download & Installation

### Option 1: Windows Setup Wizard *(Recommended)*
1. Download **[WinManager-Setup-v6.0.0.exe](releases/WinManager-Setup-v6.0.0.exe)** (or from [GitHub Releases](https://github.com/SMVie/WinManager/releases/latest)).
2. Double-click to launch the **Dark-Mode GUI Setup Wizard**:
   - Choose install folder (default `%LOCALAPPDATA%\Programs\WinManager`).
   - Verifies **SHA-256 cryptographic integrity** after extraction.
   - Creates **Desktop** & **Start Menu** shortcuts (with native WinManager icon) and registers clean **Windows Uninstall** support.

### Option 2: Portable Binary *(No Install Required)*
1. Download **[winmanager.exe](releases/winmanager.exe)** and run directly from any folder or USB drive.
2. Click **Run as Admin (UAC)** in the bottom-left sidebar to unlock system tweaks, firewall blocking, driver management, and deep repairs.

---

## Key Features

### 1. Overview — Real-Time Bento Telemetry Dashboard
- **Unified System Health Ring** scoring 4 core pillars (**Performance, Security, Stability, Cleanliness**) with prioritized **P0 / P1 / P2 Action Plans**.
- **Live 60-Second Sparklines** for **CPU**, **Memory & Swap**, and **Network I/O** (`↓ Download / ↑ Upload` throughput).
- **Eco Idle On-Demand Hardware Sensors**: Zero background polling overhead — click **Refresh Sensors** anytime to read real **CPU / GPU / NVMe SSD temperatures**, **GPU Load & VRAM**, **SSD Wear %**, and **Laptop Battery status**.
- **Storage Volumes, S.M.A.R.T. Disk Health & Top Resource Processes** (CPU %, RAM MB, Disk Read/Write).

### 2. Smart Cleaner & Space Radar
- **Progressive 2-Phase Junk & Cache Cleaner**:
  - 24-hour age-aware Windows & User Temp cleanup (never interrupts active apps).
  - Browser caches *(Chrome, Edge, Firefox, Brave — 100% preserves passwords & cookies)*, Chat/Electron apps, GPU Shader caches, Explorer Thumbnails, Windows Update & Delivery Optimization caches, WinSxS DISM Component Store, and stale developer caches (`node_modules`, Rust `target/`, Cargo/pip/npm).
  - Auto-sorts largest junk first, **Hide Empty (0 B)** toggle, **Dry-Run Preview**, running-app conflict detection, **Symlink/Junction Guard**, and custom **Exclusion Whitelist**.
- **Space Radar & Duplicate File Finder (SHA-256)**: Quickly surfaces heavy folders, large old files, and exact 3-stage SHA-256 duplicate copies (with native Win32 **File Locksmith** `Locks?` inspection) — 100% recoverable via **Windows Recycle Bin**.

### 3. System Optimizer, Driver Manager & App Suite
- **15 Hardware-Adaptive System Tweaks** *(auto-detects Laptop/Desktop, SSD/HDD, RAM tier)*:
  - NTFS tuning, SSD TRIM enforcement, HDD AC spin-down prevention, Windows Defender dev exclusions, Security-Only Windows Update policy, Windows 11 Copilot/Recall Group Policy, UI snappiness, and Foreground-Safe RAM Working-Set Trim.
  - Every tweak saves a **1-Click Rollback Snapshot** + optional **Windows System Restore Point**.
- **Full Driver Manager**:
  - **WHQL Driver Updates**: Queries Microsoft's official Windows Update Agent (including hidden *Optional Driver Updates*) with multi-select install + automatic pre-update Driver Backup & Restore Point.
  - **Installed Drivers & Health**: Detects Device Manager errors (`ProblemCode != 0`) and outdated drivers (`> 2 years`) with **1-Click Backup & Restore** (`pnputil`).
  - **Old Driver Store Cleanup**: Prunes unused old OEM driver packages while hard-locking active `IN USE` drivers.
- **Multi-Select App Updater (Microsoft WinGet)**: Search, multi-select, and silently batch-update installed apps.
- **Multi-Select Usage-Aware App Uninstaller & Deep Leftover Cleaner**:
  - Tracks real **Usage Frequency** (*Frequent / Occasional / Rarely Used*) and **Disk Size** with 1-click sort & filter chips.
  - Waits for native uninstallers **and detached child processes** (`_iu*.tmp`, `Au_.exe`, `unins*`) to fully exit and verifies Registry removal before deep-scanning 6 leftover locations (`Install Folder`, `AppData Roaming/Local`, `ProgramData`, `Program Files`, `Start Menu`) safely into the **Recycle Bin**.
- **Automatic Browser Optimizer (7 Browsers)**: Auto-tunes **Chrome, Edge, Brave, CocCoc, Firefox, Opera/GX & Vivaldi** via native Win32 HKCU policies (No Background Mode, Memory Saver / Sleeping Tabs, Disk Cache Cap, Low Telemetry — 1-click Rollback), foreground-safe live **Browser RAM Relief**, and **Auto Browser Guard**.
- **Gaming & Focus Mode Booster & Autoruns-Lite**: Session-scoped High Performance + Windows **EcoQoS** Efficiency Mode booster (1-click Restore), plus 3rd-party Services, Scheduled Tasks & Windows 11 Classic Context Menu manager.
- **Smart Disk Defrag & TRIM Analyzer**, **Interactive Startup Manager**, **Parallel DNS Benchmark**, **Safe Windows Debloater**, and **`Ctrl+K` Global Command Palette**.

### 4. Security Audit & Live Network Firewall Control
- **Windows Security Audit & 1-Click Hardening**: Audits Defender, Firewall, UAC, SMBv1, RDP/NLA, BitLocker, Privacy, and suspicious startup persistence.
- **Hosts Ad, Tracker & Malware Shield**: Zero-CPU system-wide blocking using verified open-source HTTPS blocklists (HaGeZi Light / StevenBlack Unified) with automatic `hosts.winmanager.bak`, custom Allowlist, and 1-click Restore.
- **Native Live Network Monitor & Firewall Control**:
  - Uses native Win32 **`GetExtendedTcpTable`** + cached Authenticode signatures (`Signed` vs `UNSIGNED`) and classifies outbound TCP risk (**HIGH RISK / MEDIUM / SAFE**) 5x–10x faster.
  - Active controls behind confirmation modals: **Reveal in Explorer**, **Block IP**, **Block App** (Windows Defender Firewall), **Kill Process**, and **Active Firewall Blocklist (1-Click Unblock)** with core Windows OS processes hard-protected.

### 5. Diagnostics & Deep Auto-Repair
- **11 Deep Auto-Repair Tools**: SFC, DISM RestoreHealth, Deep Windows Update Reset, Store & WinGet Repair, Network/Winsock/DNS Reset, Audio & Print Spooler Repair, Explorer & Icon Cache Rebuild, WMI & Time Sync Repair, and Disk Checks.
- **Battery, NVMe S.M.A.R.T. Health Lab & BSOD Minidump Analyzer**: On-demand laptop battery wear & cycle count, NVMe reliability counters, and `C:\Windows\Minidump\*.dmp` culprit driver detection.
- **Evidence-Based Hardware Audit**: Audits Display refresh rate (Hz), RAM channel configuration, HAGS, Game Mode, and Pagefile.

### 6. Auto-Update & Settings
- **GitHub Releases Auto-Update**: Silently checks once on startup (0% idle CPU) with **1-Click Self-Update** (HTTPS domain allowlist, **SHA-256 verification**, `.bak` backup, automatic relaunch).
- Built-in **Desktop Shortcut**, **Start Menu Shortcut**, **Run at Windows Sign-In**, and **Weekly Task Scheduler** controls.

---

## Security & Safety Guarantees

- **Explicit Confirmation Modals**: Every cleanup, firewall block, uninstall, or system modification requires user confirmation.
- **Cryptographic Integrity (`SHA256SUMS.txt`)**: Every official release publishes SHA-256 hashes verified automatically by both the Setup Wizard and the Auto-Updater.
- **Reversible by Design**: Space Radar & Uninstaller leftovers move to the **Recycle Bin**; Tweaks support **1-Click Rollback**; Firewall rules support **1-Click Unblock**; Driver updates create **Driver Backups + Restore Points**.

---

<div align="center">

Developed & Published by **SMVie**  
[https://github.com/SMVie/WinManager](https://github.com/SMVie/WinManager)

</div>
