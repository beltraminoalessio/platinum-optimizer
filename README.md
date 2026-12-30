# Platinum+ Optimizer v10.1 & Toolbox v2.1

<p align="center">
  <a href="https://github.com/beltraminoalessio/platinum-optimizer"><img src="https://platinum.optimizer.workers.dev/badge/release.svg" alt="Latest Release v10.1"></a>
  <a href="https://sourceforge.net/projects/platinum-optimizer/"><img src="https://platinum.optimizer.workers.dev/badge/sourceforge.svg" alt="SourceForge Downloads"></a>
  <a href="https://platinum.optimizer.workers.dev"><img src="https://platinum.optimizer.workers.dev/badge/direct.svg" alt="Direct and iex Downloads"></a>
  <a href="https://platinum.optimizer.workers.dev/platinum.ps1?download=1"><img src="https://platinum.optimizer.workers.dev/badge/download.svg" alt="Direct Download PLATINUM.ps1"></a>
  <a href="https://github.com/beltraminoalessio/platinum-optimizer/releases"><img src="https://img.shields.io/github/downloads/beltraminoalessio/platinum-optimizer/total?style=flat-square&color=161616&labelColor=0c0c0c&label=Downloads" alt="GitHub Downloads"></a>
  <a href="https://discord.com/invite/rMZPgAJvPF"><img src="https://platinum.optimizer.workers.dev/badge/discord.svg" alt="Discord Channel"></a>
</p>

<p align="center">
  <img src="https://i.ibb.co/Xf5NGKBX/1-main-menu.png" alt="Platinum+ Optimizer v10.1 Main Menu" width="760">
</p>

A single-file, open-source PowerShell script (`PLATINUM.ps1`) for Windows 7 SP1, 8, 8.1, 10, and 11 that lowers input delay, stabilizes frame times, configures native Timer Resolution (no external `.exe`), strips background telemetry and bloat, and ships with a live hardware dashboard and repair toolbox in the same TUI.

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
- **4K Wallpapers:** [platinum.optimizer.workers.dev/wallpaper.html](https://platinum.optimizer.workers.dev/wallpaper.html)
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
> If you are still on **V9.5** or any older `.cmd` build, stop using it and switch to **`PLATINUM.ps1` (v10.1)**. Legacy `.cmd` releases are no longer updated and lack the refactored routines, native Timer Resolution, Windows 7/8/8.1 support, unified Toolbox v2.1, and VSS rollback handling.

---

## Interface & Workflow

<p align="center">
  <img src="https://i.ibb.co/8DfWYYm7/2-select-mode.png" alt="Platinum+ Optimizer v10.1 Mode Selection" width="760">
</p>

Launching `PLATINUM.ps1` opens a single keyboard- and mouse-friendly TUI:

- **`[1]` Platinum+ Optimizer `[NEW] v10.1`** — Pick **Quick Optimization** (recommended automatic setup) or **Advanced Mode** (14 interactive steps before anything changes).
- **`[2]` Platinum+ Toolbox `[NEW] v2.1`** — Live hardware overview plus 52 repair, toggle, cleaner, Timer Resolution, and installer tools across 7 categories.
- **`[C]` Changelog** — Built-in release notes for Optimizer and Toolbox.
- **`[A]` About & Credits** — Official links (Website, SourceForge, Discord, Telegram) and author contacts.

### Advanced Mode (14 Steps)

<p align="center">
  <img src="https://i.ibb.co/MDGgw5J3/3-advanced-mode.png" alt="Platinum+ Optimizer v10.1 Advanced Mode" width="760">
</p>

Every step explains what the option does, flags side effects (such as breaking Store or Xbox), shows your current selection, and lets you step back with `ESC` before any modification runs.

<details>
<summary><strong>See all 14 Advanced Mode options</strong></summary>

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
| 14 | **Timer Resolution** | 5040 (0.504 ms) [Recommended] / 5020 / 5060 / 5080 / Custom (0.500–1.000 ms) / Skip | 5040 (0.504 ms) |

</details>

### Live Execution Dashboard

<p align="center">
  <img src="https://i.ibb.co/PZwzhZqc/4-live-dashboard.png" alt="Platinum+ Optimizer v10.1 Live 23-Stage Optimization Dashboard" width="760">
</p>

Nothing runs silently. During execution the TUI displays detected hardware (CPU architecture, ISA, cache, RAM speed/channels, GPU driver, display, audio, NIC, Secure Boot/TPM/VBS state), live per-stage timings, a scrollable execution log, pass/skip/warn/fail counters, and ETA. On completion it writes a numbered report to your Desktop (`PLATINUM_REPORT_<N>_<yyyyMMdd_HHmmss>.log`) and reboots after 4 seconds.

<details>
<summary><strong>See all 23 optimization stages</strong></summary>

1. **Hardware Detection** — Identifies CPU (Intel / AMD Zen 1–6, Hybrid P+E, 3D V-Cache, ISA), GPU (NVIDIA / AMD / Intel, hybrid GPU, Strix Halo), AMD XDNA 2 NPU, RAM, storage (`pci.sys` NVMe `MaxVec`, Intel VMD, DRAM-less HMB), DeviceGuard UEFI Lock / CET / VBS, fail-safe BitLocker, and language-independent Laptop / Modern Standby (S0ix) via `GetPwrCapabilities`.
2. **Restore Point & FastBoot** — Creates a Windows VSS System Restore Point (when enabled) and disables Fast Startup and hibernation.
3. **BCD, VBS & Hyper-V** — Clears legacy risky APIC/timer/quietboot flags so boot UI stays visible, and adaptively disables Hyper-V / VBS / HVCI while preserving Secure Boot, UEFI-Locked firmware, and Win11 24H2+ CET (`KernelShadowStacks`) systems.
4. **Kernel & Scheduler** — Tunes scheduler quantum (`0x26`) and timer behavior while safely skipping optional CLI utilities (`logman.exe`, `fltmc.exe`, etc.) if absent on custom/lite builds.
5. **MMCSS Priority** — Adjusts Multimedia Class Scheduler Service priorities for games.
6. **Memory, CFG & Mitigations** — Tunes memory management, large pages (Desktop `< 26100` non-VBS), CFG, and CPU/OS-adaptive speculative execution mitigations (never collides with active VBS/CET; toggleable in Toolbox).
7. **NTFS, Minifilters & Dump** — Optimizes NTFS settings, minifilters, SSD TRIM, fail-safe BitLocker `dumpfve`/`BDESVC`, and crash dump configuration.
8. **NVMe & StorPort** — Calibrates NVMe queues to real PCI `MaxVec` on Desktop DRAM drives, preserves firmware auto-negotiation on Laptops/S0ix/VMD/DRAM-less SSDs, and applies safe 64 MB `HmbAllocationPolicy = 2` on Win11 24H2+ DRAM-less SSDs.
9. **Input, HID & USB Power** — Configures HID/input queues (`0x64`), preserves user mouse/trackpad speed, sensitivity, and DPI curves (auto-healing legacy broken 1:1 curves), removes keyboard-lag triggers (`LowLevelHooksTimeout`, Idle IFEO on overlays, GameInput auto-stop), keeps `USB IOC on all TDs = 0` by default, and preserves S0ix/DRIPS USB4/Audio power transitions on Laptops.
10. **TCP/IP & NIC Tuning** — Calibrates TCP/IP and RSS parameters, preserves NDIS filter drivers (`Ndu`/`NdisCap`/`NetSetupSvc`/`lltdio`/`rspndr`/`MsLldp`) at Manual to prevent Code 56, protects Wi-Fi & Laptop/S0ix Modern Standby/WDF states, and gates aggressive Ethernet offload/interrupt-moderation overrides strictly to Desktop wired NICs.
11. **HD Audio Latency** — Keeps Desktop audio controllers out of D3Cold while preserving S0ix APU/HDMI audio power domains on Laptops.
12. **MSI-X & IRQ Affinity** — Uses `pci.sys`-verified MSI-X (respecting explicit INF `MSISupported=0` and vendor `MessageNumberLimit`), keeps `USBXHCI` on native affinity (`-UseDefault`) to eliminate keyboard latency, keeps Laptop/iGPU/Hybrid displays, Wi-Fi/Laptop NICs, SATA, Audio, and Windows 7/8/8.1 controllers on safe INF defaults, and applies exclusive 1-to-1 core pinning on Desktops (`>= 6` physical cores).
13. **WDDM, DWM & DirectX** — Adaptively configures HAGS (HAGS-capable Desktop dGPUs only), native Win11 24H2+ DWM MPO debounce (no 0-FPS black screens), and DirectX settings (Win10/11 guarded).
14. **GPU Driver & DRS Profile** — Applies hardware-adaptive AMD / NVIDIA / Intel tweaks (preserving `AMD External Events Utility`, Intel HDCP/`cplspcon`/`igfxCUIService`, and Laptop eDP/ULPS/Vega iGPU stability). Automatically detects **NVIDIA App** — when installed, skips NVAPI DRS profile overrides and preserves NVIDIA App services, tasks, and startup entries so it stays 100% functional; otherwise applies the embedded NVIDIA DRS (`.nip`) performance profile.
15. **Compute, ISA & NPU** — Applies CUDA / HIP / ISA compute settings and AMD XDNA 2 NPU configuration when detected.
16. **Power Policy** — Installs the `Platinum+ Optimizer V10.1` power plan, sets CPPC / EPP=0, and leaves deep idle C-states enabled by default (`LockMaxIdleClocks = false`).
17. **Windows Update & Drivers** — Applies the chosen Windows Update policy (`DisableKeepStore` default keeps Store & Xbox working).
18. **Privacy, AI & Telemetry** — Disables telemetry, diagnostic policies, Win32 Copilot/AI features, and feeds/widgets (handles UCPD policy blocks).
19. **Services & ETW Logging** — Disables unnecessary background services and ETW loggers (plus printing/scanner if selected).
20. **Tasks, Apps & Startup** — Cleans non-essential scheduled tasks, startup entries, bloat apps, and third-party telemetry/updaters.
21. **Expert Mode Handlers** — *(Advanced Mode only — 22 stages in Quick Mode)* Applies your choices from the 14-step wizard.
22. **Maintenance Agent & Timer Resolution** — Deploys `PlatinumCleaner`, `StoreGuard` (Win10/11), and the native zero-EXE `\PlatinumTimerResolution` boot task (`5040` / `0.504 ms` default in Quick Mode or your chosen Advanced Mode value) under `%ProgramData%\PlatinumCleaner\`.
23. **Report Export** — Writes the full execution log to your Desktop.

</details>

---

## Platinum+ Toolbox v2.1

<p align="center">
  <img src="https://i.ibb.co/0jdSYFF0/5-toolbox-overview.png" alt="Platinum+ Toolbox v2.1 System Overview" width="760">
</p>

Integrated directly inside `PLATINUM.ps1`. Opens to a live System Overview (CPU, RAM, GPU, Storage, Motherboard, Windows, Network, Power Plan, Secure Boot, VBS/HVCI, and Cleaner status) with 52 tools organized into 7 sections so you can revert, repair, or toggle settings anytime without re-running the optimizer.

### Customize Windows Services & Tweaks On Demand

<p align="center">
  <img src="https://i.ibb.co/xKfdbv39/toolbox-windows-services.png" alt="Platinum+ Toolbox v2.1 Windows Services and Tweaks" width="760">
</p>

Inspect live service and tweak states in real time and change Windows Update, Microsoft Store, Xbox & Game Bar, Timer Resolution, Telemetry, Search, Notifications, Time Sync, Cloud Clipboard, or System Tweaks individually whenever you need, with automatic ACL unlocking and `PlatinumStoreGuard` sync.

<details>
<summary><strong>Browse all 52 tools across 7 categories</strong></summary>

- **Platinum Cleaner (3):** Switch between Standard and FiveM Edition (`PlatinumCleaner & StoreGuard`), Run PlatinumCleaner Now, Inspect Cleaner Status & Tasks.
- **Anti-Cheat & FiveM (5):** Anti-Cheat & Hypervisor Fix (Vanguard / EAC), Fix Game Launchers (Battle.net / Epic / Steam / Riot), FiveM Services & Audio Fix (restores audio/BT services, backs up and resets `settings.xml`, clears FiveM cache, checks/installs `xaudio2_7.dll` via DirectX), FiveM PC-Check Live Verifier, Fix GTA 5 Crash and Black Screen (removes 23 unstable Memory Management registry values).
- **Windows Services (8):** Windows Update Controls, Microsoft Store Services, Xbox Services & Game Bar, Telemetry & Diagnostics, Windows Search & Indexing, Push Notifications & Action Center, Windows Time & Clock Sync, Cloud Clipboard Sync.
- **Network & Devices (7):** Bluetooth Controller & Devices, Wi-Fi & Hotspot Services, Print Spooler & Scanner Services, UPnP & Network Discovery, Remote Desktop Services (RDP), Windows Hello / Biometrics / SmartCard, Location & Device Sensors.
- **System Tweaks (10):** Power Plan & Idle Clocks, **Timer Resolution** *(native task: 5040/5020/5060/5080 presets, custom 0.500–1.000 ms, enable/disable/remove)*, Speculative Execution Mitigations, GPU Scheduling (HAGS) & FlipQueue, Hardware MPO (Multi-Plane Overlay), NVIDIA Driver Profile, Fast Startup & Hibernation, Microsoft Edge Controls, Microsoft OneDrive Controls, Visual Effects & Transparency.
- **Bug Fixes (8):** Fix Explorer Crash, Fix WebView2, System Restore Point Fix, Fix Windows Store & App Installer, Fix VPN & Proxy, **Fix Network, Ethernet & Code 56** *(Code 56 / Ethernet / Complete / Deep `netcfg -d` Reset)*, Fix Discord Screen Share *(NVIDIA GPU only)*, **Fix BSOD & Black Screen (`0x139` / `0x133` / Display)**.
- **Apps & Libraries (11):** Winget, WebView2 Runtime, DirectX Web Setup, Visual C++ Redistributable (x64), Brave, Google Chrome, Mozilla Firefox, Microsoft Edge, LibreWolf, Ungoogled Chromium, Add Store & Xbox Services to LTSC *(opens `LTSC-Add-MicrosoftStore` on GitHub)*.

</details>

---

## What's New (December 27, 2026)

### Platinum+ Optimizer v10.1

- **Added:** Native **Timer Resolution** with zero external `.exe` (`NtSetTimerResolution` + `GlobalTimerResolutionRequests=1` via `\PlatinumTimerResolution`): Quick Mode automatically applies **5040 (0.504 ms / 504 µs)**; Advanced Mode (Step 14/14) lets you pick `5040 [Recommended]`, `5020`, `5060`, `5080`, Custom (`0.500–1.000 ms`), or Skip, with direct descriptions and a clear safety warning banner.
- **Added:** Full **Windows 7 SP1, Windows 8 & Windows 8.1** compatibility — PowerShell 3.0–5.1 shims (`cfgmgr32` PnP, `Schedule.Service` COM tasks, WMI/CIM fallbacks), BSOD-safe kernel/driver guards (leaving Windows 10 & 11 100% unchanged), and `PlatinumLegacyVtBridge` for a faithful 16-color TUI inside classic Win7/8/8.1 `conhost.exe`.
- **Added:** Direct **Discord Channel** and **Telegram Channel** links in `About & Credits` and a muted-orange **`[NEW]`** badge in the Main Menu.
- **Improved:** Automatic **NVIDIA App** detection (`Test-PtNvidiaAppInstalled`) — when NVIDIA App is installed, applies all other optimizations while skipping NVAPI DRS profile changes and preserving NVIDIA App services, tasks, UWP package, and startup entries.
- **Fixed:** **Mouse & trackpad DPI / sensitivity drift** — preserves your Windows speed/threshold/curve settings and auto-heals the legacy broken 1:1 curve back to Windows stock defaults.
- **Fixed:** **Keyboard input lag** — removed `nvcontainer.exe` and overlay processes from Idle IFEO, moved interactive launchers to BelowNormal, removed `LowLevelHooksTimeout=1000`, switched `USBXHCI` to native MSI-X affinity (`-UseDefault`), and removed `GameInputSvc`/`GameInputRedistService` from StoreGuard idle auto-stop.
- **Fixed:** **Windows 11 classic `conhost.exe` dashed vertical borders** by prioritizing `Platinum Mono` ahead of `Cascadia Mono` for gap-free GDI box drawing.

### Platinum+ Toolbox v2.1

- **Added:** Native **Timer Resolution** module under **System Tweaks** (`sys_timerres`) with live OS timer probing, presets (`5040`, `5020`, `5060`, `5080`), custom input (`0.500–1.000 ms`), enable/disable task, and full removal/default restore — **52 tools across 7 categories**.
- **Added:** Direct **Discord Channel** and **Telegram Channel** links in `About & Credits`.
- **Improved:** Full **Windows 7, 8 & 8.1** `conhost.exe` TUI parity via `PlatinumLegacyVtBridge` and direct, plain-English descriptions for Timer Resolution.
- **Fixed:** Windows 11 classic `conhost.exe` dashed vertical borders via `Platinum Mono` priority, and safe fallbacks for PowerShell 3.0–5.1 / Win7–8.1 APIs.

---

## Official 4K Wallpapers

<p align="center">
  <a href="https://platinum.optimizer.workers.dev/wallpaper.html">
    <img src="https://platinum.optimizer.workers.dev/image/overview/site-6-wallpaper.jpg" alt="Platinum+ Optimizer 4K Wallpaper Gallery" width="760">
  </a>
</p>

Browse and download **26 official 4K (`3840×2160`) Platinum wallpapers** directly from [platinum.optimizer.workers.dev/wallpaper.html](https://platinum.optimizer.workers.dev/wallpaper.html) — full-screen zoomable preview and direct lossless-quality HTTPS download.

---

## Security, VirusTotal & Hashes

<p align="center">
  <a href="https://www.virustotal.com/gui/file/a30e1b6245ccbb8c0e4757bcf006d11738d3e4c25cc6f93b94b4c49dca7b7171" target="_blank">
    <img src="https://platinum.optimizer.workers.dev/image/virustotal.png?v=20261229" alt="VirusTotal Scan Report for PLATINUM.ps1" width="760">
  </a>
</p>

- **File:** `PLATINUM.ps1` (~2.17 MB, plain-text PowerShell)
- **VirusTotal:** **1 / 61** heuristic detection (`BehavesLike.PS.Dropper.vr`) — [View Full Scan Report](https://www.virustotal.com/gui/file/a30e1b6245ccbb8c0e4757bcf006d11738d3e4c25cc6f93b94b4c49dca7b7171)
- **MD5:** `4625b24d73b10359bb6461f6f309236e`
- **SHA-1:** `654c13009aef233cf2da7d9d100ef8ed08f20e74`
- **SHA-256:** `a30e1b6245ccbb8c0e4757bcf006d11738d3e4c25cc6f93b94b4c49dca7b7171`

Verify your downloaded copy in PowerShell:

```powershell
Get-FileHash ".\PLATINUM.ps1" -Algorithm SHA256
```

### Why the Heuristic Flag?

No compiled `.exe`, no hidden `.dll`, no obfuscation, no telemetry. `PLATINUM.ps1` is plain text you can open and audit line by line. One generic antivirus heuristic (`BehavesLike.PS.Dropper.vr`) flags it because it:

1. Requires Administrator privileges.
2. Compiles C# helpers in memory (`Add-Type`) to call native Windows APIs (`advapi32.dll`, `kernel32.dll`, `ntdll.dll`, `setupapi.dll`, `cfgmgr32.dll`) and NVIDIA's `nvapi64.dll`.
3. Writes local plain-text PowerShell maintenance/timer worker scripts (`PlatinumCleaner.ps1`, `PlatinumTimerRes.ps1`) and modifies registry keys, services, scheduled tasks, and Group Policy entries.

---

## Compatibility & Notes

- **Operating System:** Windows 7 SP1, Windows 8, Windows 8.1, Windows 10 (1809 / build 17763 through 22H2 — Home, Pro, Enterprise, LTSC), and Windows 11 (21H2 through current builds — Home, Pro, Enterprise). Supports Windows PowerShell 3.0–5.1 and PowerShell 7+ (including Microsoft Store / MSIX builds). On Windows 7/8/8.1, unsupported Win10+ kernel/driver tweaks are skipped automatically and the TUI runs via a native 16-color `conhost.exe` VT bridge without altering anything on Windows 10/11.
- **Hardware:** Intel, AMD (Zen 1–6, 3D V-Cache, XDNA 2 NPU, Strix Halo), and NVIDIA (with automatic **NVIDIA App** detection that preserves NVIDIA App and skips DRS overrides). Laptops are detected automatically via chassis/battery — mouse/trackpad DPI stays untouched, deep idle C-states stay enabled by default, and Advanced Mode warns before disabling Wi-Fi.
- **Anti-Cheat (Vanguard, EAC, BattlEye, FACEIT):** Preserves Secure Boot and protects anti-cheat services without installing unsigned drivers. Note that Quick Optimization disables **Hyper-V, VBS, and HVCI** for lower latency; if you play titles that require HVCI (such as Riot Vanguard or FACEIT), leave Hyper-V enabled in **Advanced Mode (Step 10)** or re-enable it via **Toolbox v2.1 → Anti-Cheat & FiveM → Anti-Cheat & Hypervisor Fix** (reboot required).
- **Speculative Execution Mitigations:** Quick Optimization disables Spectre v2 / Meltdown / Downfall mitigations (`DisableSpeculativeMitigations = $true`) on Win10/11. You can turn them back on at any time in **Toolbox v2.1 → System Tweaks → Speculative Execution Mitigations**.
- **Microsoft Store & Windows Update:** The default `DisableKeepStore` mode stops automatic OS/driver updates while keeping Microsoft Store and Xbox functional.
- **Rollback:** A Windows VSS System Restore Point is created automatically before changes run, and individual services/settings (including Timer Resolution) can be reversed inside Toolbox v2.1.

> [!NOTE]
> Designed for stock Windows installs. On heavily stripped custom ISOs or systems that already have multiple third-party optimizers stacked, results and compatibility cannot be guaranteed.

---

## Disclaimer

- Provided "as is", without any warranty. **Use at your own risk.**
- Modifying registry keys, services, power plans, scheduler settings, and security mitigations can increase CPU/GPU temperatures or cause instability on unsupported configurations.
- Always back up important files before running system-level changes, even with System Restore enabled.
- Windows is a registered trademark of Microsoft Corporation. Platinum+ Optimizer is an independent, non-commercial open-source project and is not affiliated with Microsoft.
