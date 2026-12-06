<p align="center">
  <img width="256" height="256" alt="app" src="https://github.com/user-attachments/assets/f60394af-d66c-452a-af83-8d424edf223b" />
</p>

<h1 align="center">Røbin's Optimizer</h1>

<p align="center">
  A Windows 10/11 optimizer with a modern dark UI and smooth animations.<br>
  Every change is backed up first and can be undone with one switch.
</p>

<p align="center">
  <a href="https://github.com/R0bin-00/Robins-Optimizer/releases/latest"><b>⬇ Download the latest release</b></a> ·
  <a href="https://www.youtube.com/@R%C3%B8bin-o8d4t">YouTube</a> ·
  <a href="https://discord.gg/QW6yr9AH9H">Discord</a>
</p>

---

## What's new in 2.3

- **Windows ISO tab**: download Windows 11 Home or Pro straight from Microsoft's servers (via UUP dump) and build the ISO on your PC
- **Windows Apps tab**: uninstall preinstalled apps with a tick, or bring removed apps back with *Install selected*
- **Windows Settings tab**: switch off app permissions, background activity, telemetry and other things that cost performance
- **Customize tab**: power details, theme, Start menu, updates, context menu, region and sound

## What's new in 2.2

- **Repair tab**: fix Windows problems (system files, Windows Update, network, apps, disk and more), including DISM component store repair
- **BIOS & Firmware tab**: check your firmware settings, restart straight into the BIOS/UEFI and optimize boot and power settings on the Windows side
- **Input Delay tab**: tweaks that reduce input lag, including key repeat delay and rate, 1:1 mouse and no USB power saving
- **More apps in the installer**: Battle.net, AnyDesk, NVIDIA Control Panel, Python 3.13, GitHub Desktop, Sucrose Wallpaper Engine and Windhawk
- **Cleanup**: new **Select all** button, and the Windows component store is now at the very top of the list
- **Overview**: shows your PC specs at a glance (Windows, CPU, RAM, GPU and storage)

## Highlights

- **Real state, not guesses**: every switch reads the actual value from the registry or system.
- **Backup first**: original values are saved before anything changes, and each tweak can be switched off again.
- **One-click performance profile**, boost presets, or tweaks picked one by one.
- **Custom UI**: borderless rounded window, collapsible animated sidebar, global tweak search.
- **Self-updating**: checks GitHub releases and updates itself (SHA-256 verified, GitHub downloads only).

## Features

### Overview
- **Your PC**: Windows version and build, CPU, RAM, GPU and storage at a glance.
- **Performance profile**: Game Mode on, Game Bar/DVR off, lean visual effects, 1:1 mouse, Delivery Optimization off, multimedia scheduler, Ultimate Performance power plan.
- **Clean system** shortcut.
- **Apply all recommended** or **apply all tweaks**. Defender is never part of "all".
- **Defender tweaks** as a separate action with a clear warning.
- **System status**: admin rights, Windows version, winget, number of active tweaks.
- **About & updates**: update check plus a quiet automatic check shortly after startup.
- **Spotify Controller** card (can be closed).

### Tweaks: 18 categories, 500+ switches, with search
| Category | What it covers |
|---|---|
| Privacy & Security | Telemetry, advertising, suggestions, search, app permissions, network hardening |
| Energy | Power plan, hibernation, USB / PCIe / Wi-Fi power saving, timeouts |
| Gaming & Performance | Game Mode, mouse, scheduler, services, memory, visual effects |
| Update | Restart behavior, drivers, deferral, Store and Insider settings |
| Notifications | Tips, lock screen, welcome screens, toasts |
| Sound | Startup sound, volume ducking, beeps, voice activation |
| Privacy (Extended) | More telemetry, content delivery, cross-device, permissions |
| Security (Defender) | Defender, SmartScreen, attachment scanning *(lowers protection)* |
| CPU/Kernel Mitigations | VBS, Credential Guard, Spectre/Meltdown mitigations |
| AI / Copilot / Recall | Copilot, Recall, AI components and policies |
| Explorer / UI | Explorer, taskbar, Start, context menus |
| Visuals / Animations | Animations, effects, wallpaper quality, window behavior |
| Hardware | Bluetooth, printing, Wi-Fi |
| Apps & Bloatware | Store, OneDrive, Edge, Teams and other preinstalled apps |
| Services | Telemetry, legacy and unused services (set to disabled + stopped) |
| Scheduled Tasks | Telemetry, sync, diagnostics and maintenance tasks |
| System & Features | Hyper-V, optional Windows features, hypervisor boot option, OneDrive |
| Other | Everything else |

Each category has an **"Apply recommended"** button. Tweak types include registry values, services, scheduled tasks, Appx packages, Windows features (DISM), BCD options, device-level settings, power plans / powercfg and OneDrive removal.

### Performance
- **Boost presets**: *Safe boost* (low-risk speed-ups that don't cost any features) and *Gaming boost* (adds latency tweaks for desktops). Both show how many of their tweaks are active, and each has its own **Undo**.
- **Power plans**: activate, duplicate, rename, delete, plus import / export `.pow` files.
- **USB power management**: block or allow "turn off this device to save power" for all USB devices (or root hubs only), with **Restore original**.
- Extra performance switches.

### Input Delay
Mouse and keyboard tweaks for less input lag: fast key repeat (delay and rate of your choice), 1:1 mouse and no USB power saving.

### Apps & Overlays
Debloat options for **Discord**, **Steam** and **Spotify**. Everything is optional and most of it is reversible:
- Disable autostart (the entry is switched off, not deleted)
- Quit completely on close (Discord)
- Disable the Steam overlay, Steam library low-performance mode
- No track-change notifications, hide friend feed, limit the stream cache to 1 GB (Spotify)
- Run apps with low background priority
- Clear caches / logs / crash dumps, remove old Discord versions
- Optional: turn off hardware acceleration

### Network
- DNS provider switcher (applies to all connected adapters) and **DNS speed test**
- Flush DNS cache
- Reset network stack (Winsock / TCP-IP)
- Latency tweaks (e.g. Nagle)

### Cleanup
Scans first, then removes only what you tick. Use **Select all** to tick everything in the list with one click. The **Windows component store (WinSxS)** has its own cleanup button at the very top. The list below covers user/Windows temp, Windows Update download cache, Delivery Optimization cache, error reports and crash dumps, log files, thumbnail cache, GPU shader caches (NVIDIA / AMD / Intel / DirectX), browser caches (Chrome, Edge, Brave, Vivaldi, Firefox) and the Recycle Bin. Documents, passwords, cookies and history are never touched.

### System & Disk
- Live CPU / RAM load and uptime
- Drive overview, SSD/HDD detection, TRIM status + enable TRIM, optimize drives
- Biggest memory users: end a program with one click (system processes and this app are protected)
- Memory & storage tweaks

### Windows Settings
Switches off app permissions, background activity, telemetry and other things that cost performance, all in one place and each one reversible.

### Customize
Power details, theme, Start menu, updates, context menu, region and sound.

### Windows Apps
Shows the apps installed on your PC. Tick the ones you want to uninstall, or tick removed apps and press **Install selected** to get them back.

### Windows ISO
Downloads Windows 11 Home or Pro directly from Microsoft's servers (using the public [UUP dump](https://uupdump.net) service) and builds the ISO on your PC. The tab fetches a small download script from uupdump.net, which runs in a console window **only after you start it**.

### Repair
Fix common Windows problems in one place: system files, Windows Update, network, apps, disk and more. Includes DISM repair of the Windows component store.

### BIOS & Firmware
- Shows the state of important firmware settings (e.g. virtualization, TPM, memory speed)
- **Restart into BIOS / UEFI** with one click
- Optimizes the Windows side of boot and power settings

### Autostart
Lists startup entries and turns them on or off the same way Task Manager does (StartupApproved). Nothing is deleted.

### Installer (winget)
One-click multi-install of current versions, sorted by category:

| Category | Apps |
|---|---|
| Games & Communication | Discord, Steam, Spotify, Epic Games Launcher, Battle.net |
| Browser & Security | Brave, Malwarebytes, Proton VPN |
| Tools | Revo Uninstaller, 7-Zip, PowerToys, HWiNFO, WhoCrashed, Rufus, OCCT, OBS Studio, NVCleanstall, AnyDesk, NVIDIA Control Panel |
| Development | Visual Studio Code, Python 3.13, GitHub Desktop |
| Customization | Sucrose Wallpaper Engine, Windhawk |

### Utilities
Quick access to Task Manager, Device Manager, Disk Management, Services, Resource Monitor, System Information, Disk Cleanup and Windows Update / Startup settings. Also includes handy terminal commands (flush DNS, IP config, ping, `sfc /scannow`, DISM repair), PowerShell snippets and useful download links. Snippets that download external scripts are only run when you click them.

### Backup & Undo
- Create a Windows **restore point**
- **Reset all tweaks** to the backed-up original values
- Backups are stored in `%APPDATA%\WindowsOptimizerPro`

## ⏳ First start

The first start can take a few seconds. The program unpacks itself and Windows scans the file before it opens, so please be patient and don't start it multiple times. Later starts are usually faster.

## ⚠️ Antivirus warnings (false positives)

Some antivirus programs flag `Robins-Optimizer.exe` as malware. **These are false positives.** I report them to the vendors, and **Kaspersky has already confirmed the false positive and is removing the detection.** Detections can change from build to build.

Why it happens:
- The .exe is packed with **PyInstaller**, which bundles Python and the program into one file that unpacks itself when it starts. Malware uses the same packer, so some scanners flag *every* PyInstaller file.
- The app is **not code-signed**, because a signing certificate costs several hundred euros a year.
- An optimizer **asks for admin rights and changes registry values, services and scheduled tasks**. Heuristics treat that as "suspicious behavior", even though that's exactly what the tool is supposed to do.

What you can do:
- **Only download from the official [Releases page](https://github.com/R0bin-00/Robins-Optimizer/releases/latest).** The built-in updater also only downloads from there and checks the SHA-256 hash.
- **Check the scan yourself:** [VirusTotal report](https://www.virustotal.com/gui/file/HIER_VOLLEN_SHA256_HASH_EINSETZEN). Every new build has a different hash, so the link always belongs to one specific release.
- **Windows SmartScreen** ("Windows protected your PC"): click **More info → Run anyway**.
- **Questions?** Ask on [Discord](https://discord.gg/QW6yr9AH9H).

## Requirements

- Windows 10 / 11 (64-bit)
- Administrator rights for most tweaks (the app asks for them on start)

## Self-update

The app checks the latest release of this repository on GitHub and offers to update itself. Downloads come from GitHub releases only and are verified with SHA-256 before they are installed.

## More from me

- 🎵 **[Spotify Controller](https://github.com/R0bin-00/Spotify-Controller)**: my other tool, a sleek little remote for Spotify
- 🎥 [YouTube](https://www.youtube.com/@R%C3%B8bin-o8d4t)
- 💬 [Discord](https://discord.gg/QW6yr9AH9H): questions, bugs, ideas

## Disclaimer

This tool changes system settings. Create a restore point first (Backup & Undo). Disabling Defender or services lowers security, and apps or features you remove can't be brought back with Undo. Use at your own risk. The software is provided "as is", without warranty of any kind.

## License

Copyright (c) 2026 R0bin-00. All rights reserved.
