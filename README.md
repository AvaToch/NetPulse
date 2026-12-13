<div align="center">

**English** | [Русский](./README.ru.md)

<img src="./assets/hero.svg" width="900" alt="NetPulse - Windows System Monitor and Diagnostic Toolkit">

<br>

[**Download EXE**](https://github.com/AvaToch/NetPulse/releases/latest/download/NetPulse.exe) · [**Latest Release**](https://github.com/AvaToch/NetPulse/releases/latest) · [**All Releases**](https://github.com/AvaToch/NetPulse/releases) · [**Report a Bug**](https://github.com/AvaToch/NetPulse/issues)

`Windows 11 x64` `Python` `Win32 API` `WebView2` `PresentMon` `psutil`

</div>

---

# NetPulse

Monitor frame times, hardware load and network latency from a desktop dashboard or an independent overlay.

NetPulse brings system telemetry and network diagnostics together while keeping ICMP latency measurements separate from TCP host reachability checks.

## 01 / Download & Releases

| Distribution | Description |
|---|---|
| [**NetPulse.exe**](https://github.com/AvaToch/NetPulse/releases/latest/download/NetPulse.exe) | Portable Windows x64 executable |
| [**SHA256SUMS.txt**](https://github.com/AvaToch/NetPulse/releases/latest/download/SHA256SUMS.txt) | Release integrity checksums |
| [**Latest Release**](https://github.com/AvaToch/NetPulse/releases/latest) | Downloads and release notes |
| [All Releases](https://github.com/AvaToch/NetPulse/releases) | Previous versions |

> [!IMPORTANT]
> Download the executable and checksum file from the same release.

Verify the executable in PowerShell:

```powershell
Get-FileHash .\NetPulse.exe -Algorithm SHA256
```

Compare the result with the matching filename in `SHA256SUMS.txt`. Do not run the executable if the hashes differ.

## 02 / Features

| Feature | Description |
|---|---|
| System monitoring | Hardware load and system performance metrics |
| Frame telemetry | Frame timing statistics through PresentMon |
| Hardware sensors | Readings provided by LibreHardwareMonitor |
| Network diagnostics | ICMP latency and unanswered probe statistics |
| Host Reachability | Independent TCP connectivity checks |
| Desktop overlay | Display selected metrics outside the main dashboard |
| Monitoring modes | Basic, Advanced and Manual configurations |

## 03 / Architecture

```text
NetPulse
├── Python Collector
│   ├── psutil
│   ├── Win32 API
│   ├── PresentMon
│   └── LibreHardwareMonitor
├── Network Diagnostics
│   ├── ICMP Echo
│   └── TCP Host Reachability
└── Presentation
    ├── WebView2 Dashboard
    └── Desktop Overlay
```

| Component | Responsibility |
|---|---|
| Python | Data collection and application coordination |
| Win32 API | Windows system integration |
| psutil | System and process statistics |
| PresentMon | Frame timing and presentation statistics |
| LibreHardwareMonitor | Hardware sensor readings |
| WebView2 | Main dashboard interface |

### Network diagnostics

NetPulse distinguishes two different measurements.

| Parameter | ICMP Ping | TCP Host Reachability |
|---|---|---|
| Purpose | Measure echo latency | Check TCP connectivity |
| Protocol | ICMP Echo | TCP |
| Port | Not applicable | Configurable, default `443` |
| Result | Latency and unanswered probes | Connection status |
| Statistics | Up to 30 recent attempts | Independent reachability result |

> [!NOTE]
> A successful TCP connection does not replace a missing ICMP response or remove it from the ICMP statistics.

- DNS resolution failures are excluded from ICMP statistics.
- TCP reachability is checked after an unanswered ICMP echo.
- A closed TCP port alone does not prove that a host is offline.
- VPN adapters may respond locally and affect interpretation.

## 04 / Requirements & Limitations

| Requirement | Details |
|---|---|
| Operating system | Windows 11 x64 |
| Runtime | Microsoft Edge WebView2 |
| Hardware monitoring | Compatible sensors and drivers |
| Frame monitoring | PresentMon compatibility |
| Network diagnostics | Network access |

> [!WARNING]
> Hardware sensor availability depends on drivers, hardware support and application privileges. Exclusive fullscreen applications may hide the overlay.

## 05 / Quick Start & User Guide

### Getting started

1. Download and verify `NetPulse.exe`.
2. Save the portable executable in a dedicated folder.
3. Launch NetPulse.
4. Select a monitoring mode.
5. Configure the metrics you want to display.

### Monitoring modes

| Mode | Recommended use |
|---|---|
| **Basic** | Everyday system monitoring |
| **Advanced** | Detailed performance and frame timing analysis |
| **Manual** | Custom selection of displayed metrics |

### Network monitoring

1. Open **Network**.
2. Choose a preset or enter a host address.
3. Specify a TCP port if required.
4. Review ICMP latency and unanswered probes.
5. Check Host Reachability separately when ICMP does not respond.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| <kbd>F10</kbd> | Toggle the desktop overlay |

### Settings and reset

Application preferences are stored in:

```text
%APPDATA%\NetPulse\settings.json
```

Use **Settings > Reset** to restore defaults.

To preserve your previous preferences, close NetPulse and rename `settings.json` before starting again.

### Uninstall

1. Exit NetPulse through the system tray.
2. Delete the portable executable.
3. Keep or remove the settings folder as needed.

## 06 / Feedback & Bug Reports

Please include:

- NetPulse version
- Windows version and build
- Hardware configuration
- Selected monitoring mode
- Steps to reproduce
- Expected and actual results

> [!CAUTION]
> Remove private addresses, credentials, personal paths and sensitive information from screenshots and logs.

| Contact | Link |
|---|---|
| GitHub Issues | [Open an issue](https://github.com/AvaToch/NetPulse/issues) |
| Email | [ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) |
| Telegram | [@avatoch](https://t.me/avatoch) |

---

<div align="center">

[**AvaToch**](https://github.com/AvaToch) · [Website](https://avatoch.github.io/) · [Releases](https://github.com/AvaToch/NetPulse/releases)

Copyright (c) 2026 AvaToch - All Rights Reserved

[License](./LICENSE)

</div>
