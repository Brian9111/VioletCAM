# VioletCAM
Violet CAM — Modern Windows System Monitor
# Violet CAM — Modern Windows System Monitor

<p align="center">
  <img src="1.png" alt="Violet CAM Preview" width="880" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-8B5CF6?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/.NET%20Framework-4.x%20WPF-C084FC?style=flat-square" alt="Framework" />
  <img src="https://img.shields.io/badge/Dependencies-None-6366F1?style=flat-square" alt="Dependencies" />
  <img src="https://img.shields.io/badge/Theme-Dark%20%26%20Light%20Purple-D946EF?style=flat-square" alt="Theme" />
</p>

**Violet CAM** is a sleek, ultra-lightweight desktop hardware monitor for Windows inspired by **NZXT CAM** — built with only the essential telemetry you actually need, wrapped in a distinctive modern purple interface with **Dark & Light Mode** support.

No installers, no Chromium/Electron bloat, no background services — just a **single portable `.exe`**.

---

## Features

- **CPU Monitor**: Real-time load gauge, dynamic clock speed (`MHz`), cores/threads info, load status, and automatic **Temperature (°C)** & **Fan (RPM)** support when sensors are available *(auto-hides unavailable bars to keep the layout clean)*.
- **GPU Monitor**: Native **NVIDIA NVML** integration (`nvml.dll`) for near-zero CPU overhead — live load gauge, temperature, clock speed, fan percentage, VRAM usage, and power draw (with automatic fallback to `nvidia-smi` and Windows `PerformanceCounter`).
- **RAM Monitor**: Circular load gauge with used/total and free memory readouts.
- **Network Monitor**: Real-time upload/download throughput with a live dual-series **sparkline chart**, adapter link speed, and most active network app indicator.
- **Storage Monitor**: Automatic detection of all fixed drives (`C:\`, `D:\`, `G:\`, etc.) with gradient usage bars and free/total summaries.
- **Top Processes**: Interactive sortable table grouped by application name — click **CPU**, **GPU**, **RAM**, **Download**, or **Upload** headers to sort live.
- **Modern Purple Themes + Dark / Light Mode**:
  - Instant **Dark / Light Mode** toggle.
  - **3 Switchable Themes**: `Electric Violet`, `Royal Fuchsia`, and `Cosmic Indigo`.
  - Automatically remembers your selected theme and mode.
- **Custom Frameless Window**: Draggable header, resize support, custom rounded scrollbar, embedded multi-resolution `.ico` and circular brand logo.

---

## Requirements

- **OS:** Windows 10 / Windows 11 (x64)
- **Runtime:** Built-in **.NET Framework 4.x** (already preinstalled on Windows)
- **GPU Telemetry:** Direct `nvml.dll` support for NVIDIA GPUs (with automatic fallbacks)

---

## Optional: CPU Temperature & Fan RPM Sensors

Windows restricts raw access to motherboard fan RPM and CPU package temperatures without a signed sensor driver. **Violet CAM** automatically detects and reads from any of these sources if present:

1. **`LibreHardwareMonitorLib.dll`** placed next to the executable (with PawnIO driver + running as Administrator)
2. **HWiNFO64** with **Shared Memory Support** enabled
3. **LibreHardwareMonitor / OpenHardwareMonitor** running in the background (WMI)
4. **Windows ACPI Thermal Zones** (automatic fallback for temperature)

> **Note:** Exact per-process network Download/Upload rates on Windows require elevated ETW telemetry, so the table displays total real network throughput honestly without fabricating per-app speeds.

---

## Build from Source

No Visual Studio required — uses the built-in Windows `csc.exe` compiler:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

Or specify a custom output filename:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1 -OutFile "VioletCAM.exe"
```

---

## Screenshots

<p align="center">
  <img src="1.png" alt="Violet CAM Dashboard" width="880" />
</p>

---

## License

MIT License — free to use, modify, and share.
