<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-27272a?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-18181b?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=NetPulse&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="NetPulse">

# NetPulse

Track frame times, hardware load and network latency in a desktop panel or overlay.

<a href="https://github.com/AvaToch/NetPulse/releases/latest"><img src="https://img.shields.io/badge/Download-18181b?style=for-the-badge&labelColor=09090b" alt="Download"></a> <a href="https://github.com/AvaToch/NetPulse/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Architecture

A Python collector feeds a WebView2 dashboard and a separate overlay. PresentMon supplies frame data. LibreHardwareMonitor supplies sensor readings.

## Requirements and limitations

Windows 11 x64 and WebView2. Sensor support depends on drivers and privileges. Exclusive fullscreen may hide the overlay. VPN adapters can answer locally.

## Quick Start & User Guide

1. From the same release download [NetPulse.exe](https://github.com/AvaToch/NetPulse/releases/latest/download/NetPulse.exe) and [SHA256SUMS.txt](https://github.com/AvaToch/NetPulse/releases/latest/download/SHA256SUMS.txt). Compare the PowerShell hash with the matching filename. Stop if it differs.

   ```powershell
   Get-FileHash .\NetPulse.exe -Algorithm SHA256
   ```

2. Save the portable EXE in its own folder and launch it. Start in Basic mode. Choose Advanced for frame times or Manual to select metrics.

3. Open Network, choose a preset or enter a host and optional port. ICMP shows echo latency and unanswered probes over up to 30 attempts. DNS failures are excluded.

4. After an unanswered echo, Host Reachability checks TCP on the chosen port (default 443). TCP success leaves the ICMP miss intact. A closed port alone cannot establish that the host is down. F10 toggles the overlay.

5. Use Reset in Settings to restore defaults. To remove, exit from the tray and delete the portable EXE. Rename `%APPDATA%\NetPulse\settings.json` while closed to preserve your old preferences.

## Feedback & Bug Reports

Include the app version, Windows build, steps, expected result and actual result. Remove keys, personal paths and private data from screenshots and logs.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/NetPulse/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
