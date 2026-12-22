<div align="center">

# ⚡ GameOptimizerPro

**Windows & gaming optimizer in a single PowerShell script.**<br>
103 tweaks — every setting can be undone, and you can see which ones are active.

[![Release](https://img.shields.io/github/v/release/FloDePin/GameOptimizerPro?style=flat-square&color=e53935&label=release)](https://github.com/FloDePin/GameOptimizerPro/releases/latest)
[![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows)](#-requirements)
[![PowerShell 5.1](https://img.shields.io/badge/PowerShell-5.1-5391FE?style=flat-square&logo=powershell&logoColor=white)](#-requirements)
[![License: MIT](https://img.shields.io/badge/license-MIT-2ea043?style=flat-square)](LICENSE)

**English** · [Deutsch](README.de.md)

<img src="docs/screenshots/dashboard.png" alt="GameOptimizerPro dashboard: hardware, optimization score, live monitor" width="900">

</div>

## 🚀 Quick start

Open **PowerShell** and paste:

```powershell
irm https://raw.githubusercontent.com/FloDePin/GameOptimizerPro/main/install.ps1 | iex
```

The installer downloads the script, checks its SHA256 against [CHECKSUMS.txt](CHECKSUMS.txt) and starts it with administrator rights (Windows asks once). **Nothing changes until you click _Apply selected_** — and before that, a registry backup is saved (plus a restore point whenever apps are removed — if System Protection is off, you are asked first).

<details>
<summary><b>Rather read the script before running it?</b></summary>

```powershell
irm https://raw.githubusercontent.com/FloDePin/GameOptimizerPro/main/GameOptimizerPro.ps1 -OutFile GameOptimizerPro.ps1
Get-FileHash .\GameOptimizerPro.ps1 -Algorithm SHA256    # must match CHECKSUMS.txt
# then, in a PowerShell opened as administrator:
powershell -ExecutionPolicy Bypass -File .\GameOptimizerPro.ps1
```

</details>

## ✨ Why GameOptimizerPro

- ↩️ **Every setting can be undone** — each tweak that changes a setting has its own revert back to the Windows default, or to your own earlier value where you had set one (page file size, power plan and its times, DNS servers, network adapters, services, telemetry tasks, location, boot timer, folder views, sound scheme, visual effects) — everything the app applied at once (*Revert all*; settings you made yourself stay) or just the ones you tick (*Revert selected*). Only two kinds are one-way: the 5 app removals (they come back through the Microsoft Store or System Restore, OneDrive through its installer, Recall through the Windows Features) and the 10 cleanups (deleted files stay deleted — the question before *Apply* names each one that deletes files).
- 🟢 **You see what is active** — 93 tweaks have a live status check read straight from Windows (registry, services, power plan), not from a list of what you once clicked. The other 10 are the one-time cleanups, where nothing is left to check.
- 🔄 **Notices when Windows resets your tweaks** — updates like to switch things back. At start the app compares with your last Apply and offers to re-apply what was reverted.
- 🛟 **Safety net before every change** — a `.reg` backup of every affected key before every Apply and Revert, plus a System Restore point whenever apps are removed.
- 🧾 **Honest descriptions** — every tweak says what it does, what it costs and where Windows ignores it (e.g. policies that only work on Enterprise / Education).
- 🌍 **English & German** — all tweak descriptions, the whole BIOS Guide and the explanations on every page (dashboard, presets, backups, services, startup manager), switchable live. Names and buttons stay English.

## 📸 Screenshots

<table>
<tr>
<td width="50%"><img src="docs/screenshots/tweaks.png" alt="Tweak list"><br><sub><b>Tweaks</b> — status dot, badges and a description for every tweak; search across all categories</sub></td>
<td width="50%"><img src="docs/screenshots/presets.png" alt="Presets"><br><sub><b>Presets</b> — Minimal, Balanced, Aggressive with a preview of what is already active</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/bios.png" alt="BIOS Guide"><br><sub><b>BIOS Guide</b> — your platform pre-selected, menu path for your board maker, live check of EXPO/XMP, ReBAR, CSM, Secure Boot</sub></td>
<td width="50%"><img src="docs/screenshots/backups.png" alt="Backups and log"><br><sub><b>Backups & Log</b> — registry backups, System Restore, Revert all and the log in one place</sub></td>
</tr>
</table>

## 🧰 What's inside

| Category | Tweaks | Examples |
|---|:---:|---|
| 🪟 Windows | 51 | Debloat (Copilot, Recall, OneDrive, suggested apps, tips & ads), telemetry & privacy, the Windows AI switches, Windows Update control, background apps, Ultimate Performance, timer (dynamic tick), quality of life |
| 🎮 Gaming | 7 | Game Mode, MMCSS, CPU priority, fullscreen optimizations, the Windows switch for GPU scheduling (HAGS), shader cache |
| 🌐 Network | 11 | Nagle, LSO, network throttling, DNS (Cloudflare / Google, IPv4 + IPv6), TCP auto-tuning, Energy-Efficient Ethernet, interrupt moderation, adapter power saving |
| 💾 RAM & Storage | 14 | Page file, memory compression, TRIM, write cache, hibernation + **Deep Clean** (6 cleanups) |
| 🪟 Windows 11 | 7 | Classic right-click menu, left taskbar, widgets, Start recommendations, End Task, Dynamic Lighting |
| 🔊 Audio | 4 | Audio enhancements, MMCSS audio, audio service priority, sound scheme |
| ⚡ Power | 9 | USB / USB 3 / PCIe power saving, disk and system sleep, wake timers, display timeout, CPU min / max state |

<details>
<summary><b>Show all 103 tweaks</b></summary>

**🪟 Windows (51)**

- *Bloatware:* Remove Xbox Apps · Remove Copilot · Remove OneDrive · Remove Windows Recall · Remove Other Bloatware · Stop Auto-Installed Suggested Apps · Disable Tips, Ads & Suggestions · Stop OneDrive Folder Backup · Disable Get Started & Copilot Sign-in Screens
- *Privacy:* Disable Telemetry & Data Collection · Disable Activity History · Disable Advertising ID · Disable Text & Image Generation (AI) · Disable Click to Do & Settings Agent (AI) · Disable AI in Paint & Notepad · Disable Location Tracking · Block Telemetry Hosts (hosts file) · Disable Scheduled Telemetry Tasks · Disable Input & Speech Data Collection · Disable Remote Assistance
- *Performance:* Ultimate Performance Plan · Disable Dynamic Tick (bcdedit) · Allow Global Timer Resolution (Windows 11) · Disable Prefetch & Superfetch · Optimize Visual Effects (Performance Mode) · Disable Startup App Delay · Disable Windows Search Indexing · Disable Power Throttling · Disable Bing in Windows Search · Process Count Reduction (Svchost) · Block Background Apps (Policy) · Stop Background Apps (All Editions)
- *Windows Update:* Exclude Drivers from Windows Update · Hold Feature Updates (Stay on Current Version) · Disable Automatic Windows Updates
- *CTT Essentials:* Disable Consumer Features · Disable Windows Platform Binary Table (WPBT) · Disable File Explorer Automatic Folder Discovery · Run Disk Cleanup
- *Quality of Life:* Show File Extensions · Show Hidden Files · Disable Reserved Storage · Disable Storage Sense · Num Lock on Startup · Disable Lock Screen · Enable Long Paths
- *Mouse & UI:* Disable Mouse Acceleration · Disable Sticky Keys · Enable Dark Mode · Disable Transparency Effects · Alt+Tab Without Browser Tabs

**🎮 Gaming (7)**

- *In-Game Boosts:* Enable Game Mode · Disable Xbox Game Bar · CPU Priority for Games (Win32Priority) · MMCSS Gaming Profile (High Priority) · Disable Fullscreen Optimizations
- *Graphics:* Enable Hardware-Accelerated GPU Scheduling (HAGS) · Clear Shader Cache

**🌐 Network (11)**

- *Latency:* Disable Nagle's Algorithm (TCPNoDelay) · Disable Large Send Offload (LSO) · Disable Network Throttling Index
- *DNS:* Set DNS to Cloudflare (1.1.1.1) · Set DNS to Google (8.8.8.8) · Flush DNS Cache
- *TCP:* Disable TCP Auto-Tuning
- *Adapter:* Disable Network Adapter Power Saving · Disable Delivery Optimization (P2P Windows Update) · Disable Energy-Efficient Ethernet · Disable Interrupt Moderation

**💾 RAM & Storage (14)**

- *Page File:* Optimize PageFile (System Managed) · Clear PageFile on Shutdown
- *Memory:* Disable Memory Compression
- *SSD & NVMe:* Enable SSD TRIM · Disable Scheduled Defragmentation · Disable Write-Cache Buffer Flushing
- *Maintenance:* Disable Hibernation · Clean Temp Files
- *Deep Clean:* Clean Browser Caches · Clean Windows Update Cache · Clean Thumbnail Cache · Empty Recycle Bin · Clean Prefetch Data · Clean System Logs & Crash Dumps

**🪟 Windows 11 (7)**

- *Taskbar & Shell:* Restore Classic Right-Click Menu · Left-Align Taskbar · Disable Widgets · Enable End Task in Taskbar
- *Start Menu:* Disable Recommended in Start Menu
- *Window Management:* Disable Snap Layout Hover Menu
- *Devices:* Disable Dynamic Lighting

**🔊 Audio (4)**

- *Latency & Quality:* Disable Audio Enhancements · Optimize MMCSS Audio Profile · Set Audio Service High Priority
- *System Sounds:* Disable Windows Sound Scheme

**⚡ Power (9)**

- *USB & PCI:* Disable USB Selective Suspend · Disable USB 3 Link Power Management · Disable PCI-E Link State Power Management
- *Storage:* Disable Hard Disk Sleep
- *Display:* Set Display Sleep = 15 Minutes
- *Sleep:* Disable Sleep (System) · Disable Wake Timers
- *CPU:* CPU Minimum Processor State = 100% · CPU Maximum Processor State = 100%

</details>

### 🎚️ Presets

| Preset | Tweaks | For whom |
|---|:---:|---|
| 🟢 **Minimal** | 16 | Safe basics: privacy, gaming priority, network latency. No app removal — the ideal first run. |
| 🟠 **Balanced** | 64 | Minimal + Ultimate Performance, timer and audio tweaks, GPU scheduling (HAGS), light debloat (Copilot, Recall, tips & ads) and the Windows AI and privacy switches. The recommended all-round setup. |
| 🔴 **Aggressive** | 80 | Balanced plus Xbox and OneDrive removal, no background Store apps, no drivers from Windows Update, no sleep or hibernation, no Windows Search index, no lock screen, no memory compression, the telemetry block in the hosts file and a few smaller ones. For experienced users. A tweak Microsoft documents as a debugging setting (dynamic tick), *Disable Write-Cache Buffer Flushing* (risk of data loss) and two that Microsoft measured as making things slower or no faster (Prefetch / SysMain off, fullscreen optimizations off) are in no preset. |

A preset only ticks the boxes — you review the list and click **Apply selected** yourself. Tweaks that are already active are left as they are. On purpose in no preset: the 10 one-time cleanups, turning off automatic Windows updates or TCP auto-tuning, the scheduled drive optimization, holding feature updates, the DNS providers and a few matters of taste.

### 🛠️ Tools

- 📊 **Dashboard** — hardware overview, optimization score (against the recommended Balanced preset), notice when a newer release is out, monitor refresh-rate check, with an NVIDIA graphics card a check whether G-Sync, V-Sync and the frame rate limit in the driver fit the main monitor (shown only, the driver is never changed), live CPU / RAM / disk / network monitor, ping test (latency, packet loss, jitter), snapshot & compare (kept after a restart, e.g. across a Windows update)
- 🔧 **BIOS Guide** — 15 platforms (AM5, AM4, Intel LGA1851 / 1700 / 1200 / 1151) and a general list for all others, menu paths for ASUS, MSI, Gigabyte and ASRock, live check of EXPO/XMP, Resizable BAR, CSM and Secure Boot. Read-only: you change the BIOS yourself
- 🚀 **Startup Manager** — Run keys, startup folders and the startup tasks of Store apps, disable / enable the same way Task Manager does — nothing is deleted; the boot delay Windows measured, where it logged one
- ⚙️ **Services** — asks before touching critical services like Windows Update, BITS or the print spooler; *Enable* brings back the start type a service had before
- 🗄️ **Backups & Log** — registry backups, System Restore, Revert all, log file
- 💾 **Your own selection** — save the ticked tweaks to a text file (Presets page) and tick them again after a reinstall or on a second PC

## 🛡️ Safety

- **Registry backup** before every Apply and Revert — the `.reg` files are kept in `%LOCALAPPDATA%\GameOptimizerPro\RegistryBackups` (the newest 20 of this app, plus the very first one, about 3 MB each). Double-clicking one puts the saved values back; `_remove-new-keys.reg` deletes keys that did not exist yet. If the backup can't be saved completely, the app asks before it changes anything. **A restore point** comes on top whenever an Apply removes apps
- **What a revert can't bring back** — removed apps (OneDrive, Xbox, …) and the files the cleanups deleted. Apps come back through the Microsoft Store (OneDrive: its installer, Recall: the Windows Features) or System Restore; if System Protection is off, the app asks before removing anything. Those tweaks are marked *removes app*. Deleted files stay deleted
- **SHA256 chain** — `install.ps1` only runs a script whose hash matches [CHECKSUMS.txt](CHECKSUMS.txt), and starts exactly those bytes from a folder only administrators can write to
- **No background process, no telemetry** — the check for reverted tweaks runs only when you start the app. On its own the app makes one network request: at start, a look at GitHub for a newer release (nothing is sent). The ping test only runs when you click it
- **Open source** — one readable PowerShell file; every action is logged to `%TEMP%\GameOptimizerPro_*.log`

## 📋 Requirements

- **Windows 11** or **Windows 10 22H2** (Windows-11-only tweaks are greyed out on Windows 10; policies Windows Home or Pro ignore are greyed out there, marked *Pro and up* / *Enterprise only*)
- **Windows PowerShell 5.1** — built into Windows (started from PowerShell 7, the app reopens itself there)
- **Administrator rights** — the installer asks for them

## ❓ FAQ

<details>
<summary><b>How do I undo everything?</b></summary>

**Backups & Log → Revert all** sets every setting GameOptimizerPro changed back to the Windows default (or to your own earlier value where it noted one); settings you made yourself stay. Removed apps come back through the Microsoft Store (OneDrive: its installer, Recall: the Windows Features) or the restore point *GameOptimizerPro Backup* (created before app removals) in Windows System Restore. Files the cleanups deleted stay deleted.
</details>

<details>
<summary><b>Some tweaks have a grey dot instead of a green or empty one.</b></summary>

Grey means there is nothing lasting to check (one-time cleanups), the tweak doesn't apply to this PC (for example a network adapter without that setting) or Windows can't report the status right now — for example while it is installing updates. The counters list one-time actions and “n/a” separately. **Verify status** checks again.
</details>

<details>
<summary><b>Microsoft Defender reports "HostsFileHijack".</b></summary>

That comes from *Block Telemetry Hosts* (in the Aggressive preset): Defender flags hosts entries that block Microsoft servers. Allow it in Defender, or revert the tweak — the other telemetry tweaks work without it.
</details>

<details>
<summary><b>"Running scripts is disabled on this system".</b></summary>

Only happens when you start the `.ps1` file directly. Use `powershell -ExecutionPolicy Bypass -File .\GameOptimizerPro.ps1` — the one-liner above isn't affected.
</details>

## 🧩 Also by FloDePin

[**GameOptimizerPro v2**](https://github.com/FloDePin/GameOptimizerPro-v2) — a separate desktop app (Python) with a GPU auto-tuner for overclocking and undervolting via MSI Afterburner.

## 🤝 Feedback

Found a bug or have an idea? Open an [issue](https://github.com/FloDePin/GameOptimizerPro/issues) — for bugs please add your Windows build and the log file (`%TEMP%\GameOptimizerPro_*.log`). What changed in each version: [CHANGELOG.md](CHANGELOG.md). Security issue? Please report it privately — see [SECURITY.md](SECURITY.md).

## 📄 License

[MIT](LICENSE) © FloDePin — use at your own risk. Read the descriptions before applying tweaks; a registry backup is saved automatically, plus a restore point before app removals.
