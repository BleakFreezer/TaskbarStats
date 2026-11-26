# TaskbarStats

A tiny, text-only system monitor for Windows 11. It sits on your taskbar (or floats on top of your screen) and shows the metrics you choose — CPU, RAM, iGPU, storage, network and battery — in plain, tidy text. No panels, no skins, no clutter.

<!-- Add screenshots to /docs and uncomment:
![Taskbar mode](docs/taskbar.png)
![Floating overlay](docs/overlay.png)
-->

## Features

- **Two display modes**
  - **Taskbar** – transparent text that blends into the taskbar, positioned by **anchor** (`Left` / `Center` / `Right`) plus a precise **X/Y offset** in `pt` or `px`.
  - **Floating Overlay** – always-on-top text you can drag anywhere on screen; optional dark translucent background; position is remembered.
- **Two layouts per mode** – *Stacked* (2 rows on the taskbar, one metric per line in the overlay) or *Horizontal* (single row with thin separators). Labels and values are aligned in columns.
- **Granular metrics** – every category and every sub-item has its own checkbox.
- **Lightweight by design** – only the sensors you enable are sampled; no background services; no ornaments.
- **Doesn't get in the way** – hidden from Alt+Tab, click-through when locked, hides in fullscreen apps (taskbar mode).
- **Theme-aware text color** (Dark/Light) or a custom color; font family and size are configurable.
- **Auto-run** at sign-in via Task Scheduler (elevated, no UAC prompt at login) or the registry as a fallback.
- Settings are saved to a plain `config.json`.

## Metrics

| Category | Options |
|---|---|
| **CPU** | Utilization (%), Frequency (GHz), Temperature (°C), Power (W) |
| **RAM** | Utilization (%), Used / Total (GB) |
| **GPU** (integrated) | Utilization (%), Temperature (°C) |
| **Storage** (main drive) | Utilization (%), Free / Total (GB), Read / Write speed (MB/s) |
| **Network** | Download ↓, Upload ↑ (auto unit: B/s, KB/s, MB/s, GB/s) |
| **Battery** | Charge / discharge rate in watts (`+` charging, `-` discharging) |

If a sensor is unavailable, it shows `N/A` — or is hidden automatically if you enable *Hide metrics when sensor is unavailable*.

## Requirements

- Windows 10 / 11 (x64)
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (for the framework-dependent build)
- **Administrator rights are needed for CPU temperature and power readings** (see below)

## Installation

**From a release**

1. Download `TaskbarStats-win-x64.zip` from the [Releases](../../releases) page.
2. Extract `TaskbarStats.exe` anywhere and run it.
3. Right-click the tray icon → **Settings…** to choose your metrics.

**From source**

```powershell
git clone https://github.com/YOUR_USERNAME/TaskbarStats.git
cd TaskbarStats/TaskbarStats
dotnet run -c Release
```

## Usage

Right-click the tray icon:

| Item | What it does |
|---|---|
| **Settings…** | Open the settings window |
| **Floating Overlay Mode** | Quick toggle between Taskbar and Floating Overlay |
| **Unlock / Lock Position** | When unlocked, drag the widget with the mouse. When locked, clicks pass through to whatever is underneath |
| **Reset Position** | Taskbar mode: offsets back to 0. Overlay mode: back to the default corner |
| **Restart as Administrator** | Relaunch elevated so temperature/power sensors work |
| **Exit** | Quit |

### Positioning (Taskbar mode)

Pick an **anchor** (`Left`, `Center`, `Right` — right sits next to the tray/clock) and fine-tune with **Offset X / Y** (positive X = right, positive Y = down; negative values are allowed). Dragging while unlocked is saved back as an offset from the anchor. Changes in the *Layout & Position* tab are previewed live.

> On Windows 11 the taskbar icons are centered by default, so the `Center` anchor may overlap them — use the offset to nudge the text aside.

### Floating Overlay

Text-only overlay that stays above regular windows. Choose *Stacked* (one metric per line) or *Horizontal*, and set the background opacity from 0 % (fully blended) to 100 %. Unlock from the tray menu, drag it where you want, and lock it again.

> Overlays can't draw over exclusive-fullscreen games. Borderless/windowed modes work.

## Sensors and Administrator rights

- CPU **temperature**, **power** and (on many CPUs) **clock** readings come from [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), which uses a kernel driver that requires elevation. Without it those values show `N/A`.
- CPU **frequency** has a non-admin fallback (base clock × *% Processor Performance*), so it still works unelevated.
- CPU utilization, RAM, storage and network use lightweight Win32 / .NET calls and need no elevation.
- Some antivirus products flag hardware-monitoring drivers. This is a known property of that kind of library; review the source and build it yourself if you prefer.
- Integrated GPU support targets **Intel** iGPUs and **AMD APUs**. Discrete NVIDIA GPUs are ignored; some iGPUs don't expose temperature.

## Auto-run

Enable **Start with Windows** in *Settings → General*.

- Preferred: a **Task Scheduler** task with highest privileges. It starts at sign-in without a UAC prompt, so sensors work. You'll see one UAC prompt when enabling it.
- Fallback: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (no elevation; some sensors may be `N/A`).

## Configuration

Settings live in `config.json` next to the executable (or in `%AppData%\TaskbarStats` if that folder isn't writable). Everything can be changed from the Settings window; the file is plain JSON if you prefer editing it:

```json
{
  "Cpu":     { "Enabled": true,  "Utilization": true, "Frequency": false, "Temperature": false, "Power": false },
  "Ram":     { "Enabled": true,  "Utilization": true, "Capacity": false },
  "Gpu":     { "Enabled": false, "Utilization": true, "Temperature": false },
  "Storage": { "Enabled": false, "Utilization": true, "Capacity": false, "Speed": false, "DriveLetter": "" },
  "Network": { "Enabled": true,  "Download": true, "Upload": true },
  "Battery": { "Enabled": false, "Rate": true },
  "Ui": {
    "Mode": "Taskbar",
    "FontFamily": "Segoe UI",
    "FontSize": 9,
    "AutoTextColor": true,
    "CustomColor": "#FFFFFF",
    "ShowSeparator": true,
    "UpdateIntervalMs": 1000,
    "HideUnavailable": false,
    "Locked": true,
    "TaskbarLayout": "Stacked",
    "Anchor": "Right",
    "OffsetX": 0,
    "OffsetY": 0,
    "OffsetUnit": "Pt",
    "OverlayLayout": "Stacked",
    "OverlayOpacity": 60,
    "FloatX": null,
    "FloatY": null
  },
  "AutoStart": false
}
```

## Build

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```powershell
# Small single-file exe (needs the .NET 8 Desktop Runtime on the target machine)
dotnet publish TaskbarStats/TaskbarStats.csproj -c Release -r win-x64 --self-contained false `
  -p:PublishSingleFile=true -o publish

# Fully standalone (no runtime needed, much larger file)
dotnet publish TaskbarStats/TaskbarStats.csproj -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -o publish
```

A GitHub Actions workflow (`.github/workflows/build.yml`) builds on every push and attaches the zip to a release when you push a tag such as `v1.1.0`.

## Project layout

```
TaskbarStats/
├─ Program.cs                  entry point, single instance, tray icon and menu
├─ OverlayForm.cs              transparent widget (taskbar + floating modes), layout and drawing
├─ SettingsForm.cs             tabbed settings window
├─ HardwareMonitorService.cs   sensor sampling and text formatting
├─ ConfigManager.cs            config model and config.json handling
├─ StartupManager.cs           auto-run (Task Scheduler / registry)
├─ Native.cs                   Win32 P/Invoke declarations
└─ TaskbarStats.csproj
```

## Notes on memory usage

The app avoids background work and only samples what you enable, and it trims its working set periodically. Actual memory usage depends on which sensors are active — enabling hardware sensors (temperature/power/iGPU) loads LibreHardwareMonitor and uses noticeably more than the basic CPU/RAM/network metrics.

## Known limitations

- The widget is a floating window positioned over the taskbar, not embedded in it. If the taskbar is auto-hidden, the widget follows it.
- Only the primary monitor's taskbar is used in Taskbar mode.
- Network totals count physical adapters only (Ethernet, Wi-Fi, cellular); VPN and virtual adapters are excluded to avoid double counting.

## Acknowledgements

- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0) for hardware sensor access.

## License

[MIT](LICENSE)
