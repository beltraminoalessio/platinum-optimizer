# Platinum+ Optimizer v10.0 & Toolbox v2.0

<p align="center">
  <a href="https://github.com/beltraminoalessio/platinum-optimizer"><img src="https://img.shields.io/badge/Latest_Release-v10.0-161616?style=flat-square&labelColor=0c0c0c" alt="Latest Release v10.0"></a>
  <a href="https://sourceforge.net/projects/platinum-optimizer/"><img src="https://img.shields.io/sourceforge/dt/platinum-optimizer?style=flat-square&logo=sourceforge&logoColor=c4c4c4&label=SourceForge%20Downloads&color=161616&labelColor=0c0c0c" alt="SourceForge Downloads"></a>
  <a href="https://platinum.optimizer.workers.dev"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fplatinum.optimizer.workers.dev%2Fstats%2Fbadge&style=flat-square&color=161616&labelColor=0c0c0c" alt="Direct and iex Downloads"></a>
  <a href="https://github.com/beltraminoalessio/platinum-optimizer/releases"><img src="https://img.shields.io/github/downloads/beltraminoalessio/platinum-optimizer/total?style=flat-square&color=161616&labelColor=0c0c0c&label=Downloads" alt="GitHub Downloads"></a>
  <a href="https://discord.com/invite/rMZPgAJvPF"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2FrMZPgAJvPF%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord%20Channel&logo=discord&logoColor=c4c4c4&color=161616&labelColor=0c0c0c&style=flat-square" alt="Discord Channel"></a>
</p>

<p align="center">
  <img src="https://i.ibb.co/yFmWmM3F/1-main-menu.png" alt="Platinum+ Optimizer v10.0 Main Menu" width="760">
</p>

A single-file, open-source PowerShell script (`PLATINUM.ps1`) for Windows 10 and 11 that lowers input delay, stabilizes frame times, strips background telemetry and bloat, and ships with a live hardware dashboard and repair toolbox in the same TUI.

---

## Quick Start

Open **Windows PowerShell (64-bit, Run as Administrator)** — `Win + X` → Terminal (Admin) — and run:

```powershell
irm platinum.optimizer.workers.dev/install | iex
```

Prefer to inspect the file before running it? Download `PLATINUM.ps1` directly:

- **Direct Download:** [PLATINUM.ps1](https://platinum.optimizer.workers.dev/install?download=1)
- **SourceForge Mirror:** [SourceForge — Platinum+ Optimizer](https://sourceforge.net/projects/platinum-optimizer/)
- **View Raw Source:** [platinum.optimizer.workers.dev/install](https://platinum.optimizer.workers.dev/install)

Once downloaded, right-click the file or run it from an elevated 64-bit PowerShell window:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\PLATINUM.ps1
```

> [!TIP]
> Jump straight into the Toolbox without opening the main menu by passing `-Toolbox`, or run read-only hardware diagnostics with `-ProbeOnly`.

---

## Official Links

- **Website:** [platinum.optimizer.workers.dev](https://platinum.optimizer.workers.dev)
- **GitHub:** [beltraminoalessio/platinum-optimizer](https://github.com/beltraminoalessio/platinum-optimizer)
- **SourceForge Mirror:** [Platinum+ Optimizer](https://sourceforge.net/projects/platinum-optimizer/)
- **Direct Download:** [PLATINUM.ps1](https://platinum.optimizer.workers.dev/install?download=1)
- **Community & Support:** [Discord](https://discord.com/invite/rMZPgAJvPF) | [Telegram Group](https://t.me/+ZFaJNGzQDQ0wYjY0)
- **Email:** [platinumoptimizerhelp@gmail.com](mailto:platinumoptimizerhelp@gmail.com)
- **Donations:** [PayPal](https://paypal.me/PlatinumOptimizer) | Ko-fi ([Aledect](https://ko-fi.com/aledect) · [STEFANO83223](https://ko-fi.com/stefano_rtx_4060_laptop))
- **YouTube:** [Aledect](https://www.youtube.com/@aledect) · [STEFANO83223](https://www.youtube.com/@STEFANO_MOR_MUSIC4452)
- **Authors:** [@STEFANO83223](https://t.me/STEFANO83223) (Owner & Tweak Dev) · [@Aledect](https://t.me/Aledect) (Web Dev)

---

> [!WARNING]
> If you are still on **V9.5** or any older `.cmd` build, stop using it and switch to **`PLATINUM.ps1` (v10.0)**. Legacy `.cmd` releases are no longer updated and lack the refactored routines, unified Toolbox v2.0, and VSS rollback handling.

---

## Interface & Workflow

<p align="center">
  <img src="https://i.ibb.co/2YHsKpkv/2-select-mode.png" alt="Platinum+ Optimizer v10.0 Mode Selection" width="760">
</p>

Launching `PLATINUM.ps1` opens a single keyboard- and mouse-friendly TUI:

- **`[1]` Platinum+ Optimizer `v10.0`** — Pick **Quick Optimization** (recommended automatic setup) or **Advanced Mode** (13 interactive steps before anything changes).
- **`[2]` Platinum+ Toolbox `v2.0`** — Live hardware overview plus 49 repair, toggle, cleaner, and installer tools across 7 categories.
- **`[C]` Changelog** — Built-in release notes for Optimizer and Toolbox.
- **`[A]` About & Credits** — Official links and author contacts.

### Advanced Mode (13 Steps)

<p align="center">
  <img src="https://i.ibb.co/DfD6p1Vf/3-advanced-mode.png" alt="Platinum+ Optimizer v10.0 Advanced Mode Step 4 of 13" width="760">
</p>

Every step explains what the option does, flags side effects (such as breaking Store or Xbox), shows your current selection, and lets you step back with `ESC` before any modification runs.

<details>
<summary><strong>See all 13 Advanced Mode options</strong></summary>

| # | Setting | Available Choices | Quick Mode Default |
|---:|---|---|---|
| 1 | **System Restore Point** | Create VSS restore point / Skip | Create restore point |
| 2 | **Microsoft Edge** | Leave untouched / Disable background & telemetry / Uninstall (keep WebView2) | Disable background |
| 3 | **Edge WebView2 Runtime** | Leave untouched / Uninstall completely | Leave untouched |
| 4 | **Windows Update** | Leave untouched / Security patches only / Disable (keep Store & Xbox) / Disable ALL | Disable (keep Store & Xbox) |
| 5 | **Microsoft Store** | Leave untouched / Disable services / Disable & Uninstall | Leave untouched |
| 6 | **Xbox & Gaming Services** | Leave untouched / Disable services / Disable & Uninstall Xbox apps & Game Bar | Leave untouched |
| 7 | **Printing & Scanner** | Leave untouched / Disable all print & scan services | Disable print & scan |
| 8 | **Bluetooth** | Leave untouched / Disable all Bluetooth services | Leave untouched |
| 9 | **Wi-Fi & Wireless** | Leave untouched / Disable Wi-Fi, Hotspot & Airplane Mode *(shows Laptop Alert)* | Leave untouched |
| 10 | **Hyper-V & Virtualization** | Leave untouched / Disable Hyper-V & Virtualization | Disable Hyper-V |
| 11 | **Microsoft OneDrive** | Leave untouched / Disable (keep installed) / Disable & Force-uninstall | Uninstall |
| 12 | **Windows Notifications** | Leave untouched / Disable all notification services globally | Leave untouched |
| 13 | **Visual Effects** | Keep default / Disable transparency / Disable transparency & visual effects | Keep default |

</details>

### Live Execution Dashboard

<p align="center">
  <img src="https://i.ibb.co/fV4N2rth/4-live-dashboard.png" alt="Platinum+ Optimizer v10.0 Live 23-Stage Optimization Dashboard" width="760">
</p>

Nothing runs silently. During execution the TUI displays detected hardware (CPU architecture, ISA, cache, RAM speed/channels, GPU driver, display, audio, NIC, Secure Boot/TPM/VBS state), live per-stage timings, a scrollable execution log, pass/skip/warn/fail counters, and ETA. On completion it writes a numbered report to your Desktop (`PLATINUM_REPORT_<N>_<yyyyMMdd_HHmmss>.log`) and reboots after 4 seconds.

<details>
<summary><strong>See all 23 optimization stages</strong></summary>

1. **Hardware Detection** — Identifies CPU (Intel / AMD Zen 1–6, 3D V-Cache, ISA), GPU (NVIDIA / AMD / Intel, hybrid GPU, Strix Halo), AMD XDNA 2 NPU, RAM, storage, and chassis/battery (laptop detection).
2. **Restore Point & FastBoot** — Creates a Windows VSS System Restore Point (when enabled) and disables Fast Startup and hibernation.
3. **BCD, VBS & Hyper-V** — Configures boot parameters and optionally disables Hyper-V / VBS / HVCI while preserving Secure Boot.
4. **Kernel & Scheduler** — Tunes scheduler quantum (`0x26`) and timer behavior.
5. **MMCSS Priority** — Adjusts Multimedia Class Scheduler Service priorities for games.
6. **Memory, CFG & Mitigations** — Tunes memory management, large pages, CFG, and speculative execution mitigations (toggleable in Toolbox).
7. **NTFS, Minifilters & Dump** — Optimizes NTFS settings, minifilters, SSD TRIM, and crash dump configuration.
8. **NVMe & StorPort** — Tunes NVMe and StorPort storage queues and power handling.
9. **Input, HID & USB Power** — Configures HID/input handling and disables USB power saving.
10. **TCP/IP & NIC Tuning** — Disables NIC power saving and calibrates TCP/IP and RSS parameters.
11. **HD Audio Latency** — Keeps audio devices out of aggressive D3 power-down states.
12. **MSI-X & IRQ Affinity** — Configures interrupt affinity and MSI-X behavior for devices.
13. **WDDM, DWM & DirectX** — Configures HAGS, MPO (kept enabled by default), `FlipQueueSize = 1`, DWM, and DirectX settings.
14. **GPU Driver & DRS Profile** — Applies vendor-specific AMD / NVIDIA / Intel tweaks and embeds an NVIDIA DRS (`.nip`) performance profile when an NVIDIA GPU is active.
15. **Compute, ISA & NPU** — Applies CUDA / HIP / ISA compute settings and AMD XDNA 2 NPU configuration when detected.
16. **Power Policy** — Installs the `Platinum+ Optimizer V10.0` power plan, sets CPPC / EPP=0, and leaves deep idle C-states enabled by default (`LockMaxIdleClocks = false`).
17. **Windows Update & Drivers** — Applies the chosen Windows Update policy (`DisableKeepStore` default keeps Store & Xbox working).
18. **Privacy, AI & Telemetry** — Disables telemetry, diagnostic policies, Win32 Copilot/AI features, and feeds/widgets (handles UCPD policy blocks).
19. **Services & ETW Logging** — Disables unnecessary background services and ETW loggers (plus printing/scanner if selected).
20. **Tasks, Apps & Startup** — Cleans non-essential scheduled tasks, startup entries, bloat apps, and third-party telemetry/updaters.
21. **Expert Mode Handlers** — *(Advanced Mode only — 22 stages in Quick Mode)* Applies your choices from the 13-step wizard.
22. **Maintenance Agent** — Deploys `PlatinumCleaner` and `StoreGuard` (`%ProgramData%\PlatinumCleaner\`), executed headless via `conhost.exe --headless` on Windows 10 1809+.
23. **Report Export** — Writes the full execution log to your Desktop.

</details>

---

## Platinum+ Toolbox v2.0

<p align="center">
  <img src="https://i.ibb.co/k6vhswnk/5-toolbox-overview.png" alt="Platinum+ Toolbox v2.0 System Overview" width="760">
</p>

Integrated directly inside `PLATINUM.ps1`. Opens to a live System Overview (CPU, RAM, GPU, Storage, Motherboard, Windows, Network, Power Plan, Secure Boot, VBS/HVCI, and Cleaner status) with 49 tools organized into 7 sections so you can revert, repair, or toggle settings anytime without re-running the optimizer.

<details>
<summary><strong>Browse all 49 tools across 7 categories</strong></summary>

- **Platinum Cleaner (3):** Switch between Standard and FiveM Edition (`PlatinumCleaner & StoreGuard`), Run PlatinumCleaner Now, Inspect Cleaner Status & Tasks.
- **Anti-Cheat & FiveM (5):** Anti-Cheat & Hypervisor Fix (Vanguard / EAC), Fix Game Launchers (Battle.net / Epic / Steam / Riot), FiveM Services & Audio Fix (restores audio/BT services, backs up and resets `settings.xml`, clears FiveM cache, checks/installs `xaudio2_7.dll` via DirectX), FiveM PC-Check Live Verifier, Fix GTA 5 Crash and Black Screen (removes 23 unstable Memory Management registry values).
- **Windows Services (8):** Windows Update Controls, Microsoft Store Services, Xbox Services & Game Bar, Telemetry & Diagnostics, Windows Search & Indexing, Push Notifications & Action Center, Windows Time & Clock Sync, Cloud Clipboard Sync.
- **Network & Devices (7):** Bluetooth Controller & Devices, Wi-Fi & Hotspot Services, Print Spooler & Scanner Services, UPnP & Network Discovery, Remote Desktop Services (RDP), Windows Hello / Biometrics / SmartCard, Location & Device Sensors.
- **System Tweaks (9):** Power Plan & Idle Clocks, Speculative Execution Mitigations, GPU Scheduling (HAGS) & FlipQueue, Hardware MPO (Multi-Plane Overlay), NVIDIA Driver Profile, Fast Startup & Hibernation, Microsoft Edge Controls, Microsoft OneDrive Controls, Visual Effects & Transparency.
- **Bug Fixes (6):** Fix Explorer Crash, Fix WebView2, System Restore Point Fix, Fix Windows Store & App Installer, Fix VPN & Proxy, Fix Discord Screen Share *(NVIDIA GPU only)*.
- **Apps & Libraries (11):** Winget, WebView2 Runtime, DirectX Web Setup, Visual C++ Redistributable (x64), Brave, Google Chrome, Mozilla Firefox, Microsoft Edge, LibreWolf, Ungoogled Chromium, Add Store & Xbox Services to LTSC *(opens `LTSC-Add-MicrosoftStore` on GitHub)*.

</details>

---

## What's New (December 14, 2026)

### Platinum+ Optimizer v10.0

- **Added:** Unified standalone single-file codebase in `PLATINUM.ps1`.
- **Added:** Redesigned PowerShell TUI with mouse support, built-in Changelog, and Credits.
- **Improved:** Cleaned and refactored core optimization routines.
- **Improved:** Classic `conhost.exe` rendering, font handling, and window scaling.
- **Fixed:** Compatibility bugs across services, scheduled tasks, and policies.
- **Fixed:** Window clipping, border gaps, and Esc/mouse input issues.

### Platinum+ Toolbox v2.0

- **Added:** Integrated directly inside `PLATINUM.ps1` (no external scripts needed).
- **Added:** Live System Overview, modular views, Credits, and Main Menu return.
- **Improved:** Refactored TUI engine, faster startup, and live state probing.
- **Improved:** Window auto-fit, centering, and `conhost.exe` visual parity.
- **Fixed:** Privilege, probe, and module compatibility edge cases.
- **Fixed:** UI state desyncs, focus flickers, and scroll glitches.

---

## Security, VirusTotal & Hashes

<p align="center">
  <a href="https://www.virustotal.com/gui/file/f3c78d61708b68039e548c6aebbe913db1ded53a4255981950bab313f0fa4366" target="_blank">
    <img src="https://i.ibb.co/mCBLPrvm/6-virustotal-final.png" alt="VirusTotal Scan Report for PLATINUM.ps1" width="760">
  </a>
</p>

- **File:** `PLATINUM.ps1` (~1.94 MB, plain-text PowerShell)
- **VirusTotal:** **2 / 61** heuristic detections — [View Full Scan Report](https://www.virustotal.com/gui/file/f3c78d61708b68039e548c6aebbe913db1ded53a4255981950bab313f0fa4366)
- **MD5:** `4aceed9f9ecaff31d650271b2b2996d5`
- **SHA-1:** `cb684df12d76f54aa38e03b242c8b042064bb1f1`
- **SHA-256:** `f3c78d61708b68039e548c6aebbe913db1ded53a4255981950bab313f0fa4366`

Verify your downloaded copy in PowerShell:

```powershell
Get-FileHash ".\PLATINUM.ps1" -Algorithm SHA256
```

### Why the Heuristic Flags?

No compiled `.exe`, no hidden `.dll`, no obfuscation, no telemetry. `PLATINUM.ps1` is plain text you can open and audit line by line. Some antivirus heuristics flag it because it:

1. Requires Administrator privileges.
2. Compiles C# helpers in memory (`Add-Type`) to call native Windows APIs (`advapi32.dll`, `kernel32.dll`, `setupapi.dll`) and NVIDIA's `nvapi64.dll`.
3. Modifies system privileges, registry keys, services, scheduled tasks, and Group Policy entries.

---

## Compatibility & Notes

- **Operating System:** Windows 10 (1809 / build 17763 through 22H2 — Home, Pro, Enterprise, LTSC) and Windows 11 (21H2 through current builds — Home, Pro, Enterprise). Requires 64-bit Windows PowerShell.
- **Hardware:** Intel, AMD (Zen 1–6, 3D V-Cache, XDNA 2 NPU, Strix Halo), and NVIDIA. Laptops are detected automatically via chassis/battery — deep idle C-states stay enabled by default and Advanced Mode warns before disabling Wi-Fi.
- **Anti-Cheat (Vanguard, EAC, BattlEye, FACEIT):** Preserves Secure Boot and protects anti-cheat services without installing unsigned drivers. Note that Quick Optimization disables **Hyper-V, VBS, and HVCI** for lower latency; if you play titles that require HVCI (such as Riot Vanguard or FACEIT), leave Hyper-V enabled in **Advanced Mode (Step 10)** or re-enable it via **Toolbox v2.0 → Anti-Cheat & FiveM → Anti-Cheat & Hypervisor Fix** (reboot required).
- **Speculative Execution Mitigations:** Quick Optimization disables Spectre v2 / Meltdown / Downfall mitigations (`DisableSpeculativeMitigations = $true`). You can turn them back on at any time in **Toolbox v2.0 → System Tweaks → Speculative Execution Mitigations**.
- **Microsoft Store & Windows Update:** The default `DisableKeepStore` mode stops automatic OS/driver updates while keeping Microsoft Store and Xbox functional.
- **Rollback:** A Windows VSS System Restore Point is created automatically before changes run, and individual services/settings can be reversed inside Toolbox v2.0.

> [!NOTE]
> Designed for stock Windows installs. On heavily stripped custom ISOs or systems that already have multiple third-party optimizers stacked, results and compatibility cannot be guaranteed.

---

## Disclaimer

- Provided "as is", without any warranty. **Use at your own risk.**
- Modifying registry keys, services, power plans, scheduler settings, and security mitigations can increase CPU/GPU temperatures or cause instability on unsupported configurations.
- Always back up important files before running system-level changes, even with System Restore enabled.
- Windows is a registered trademark of Microsoft Corporation. Platinum+ Optimizer is an independent, non-commercial open-source project and is not affiliated with Microsoft.
