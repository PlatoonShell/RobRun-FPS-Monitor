# RobRun‑FPS‑Monitor

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-db2777?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-9333ea?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0369a1?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0891b2?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

**RobRun‑FPS‑Monitor** is a lightweight, cross‑platform application that captures and displays real‑time frames‑per‑second (FPS) statistics for any running process or game. Built with a focus on stability, low overhead, and user‑friendly configuration, it is ideal for developers, QA teams, and gamers who need accurate performance metrics without intrusive instrumentation.

---

## Overview

Modern PC gaming and simulation environments demand precise performance monitoring to maintain smooth visual output, identify bottlenecks, and optimize rendering pipelines. RobRun‑FPS‑Monitor fills this niche by providing:

- **Low‑impact FPS measurement** that works on Windows, Linux, and macOS.
- **Process‑agnostic tracking**: attach to any executable or window.
- **Customizable polling intervals** to balance accuracy against CPU usage.
- **Exportable logs** in CSV, JSON, and plain text for post‑mortem analysis.
- **Integrated alerting** (visual and audible) when frame rates drop below user‑defined thresholds.
- **Extensible architecture**: plug‑in support for custom data collectors and visualizers.

The project is released under the MIT license, encouraging community contributions, forks, and commercial use. The core logic is written in Rust for performance and safety, while the UI is built with the Electron framework for rapid cross‑platform development.

---

## Key Features

- **Real‑time FPS Display**
 A floating overlay shows current FPS, average FPS over the last 60 s, and peak FPS. The overlay is non‑intrusive, configurable in size, color, and transparency.

- **Multi‑Process Support**
 Attach to multiple processes simultaneously. Each process receives its own overlay and log file.

- **Dynamic Resolution Detection**
 Automatically detects changes in screen resolution or window size and adjusts measurement windows accordingly.

- **High‑Resolution Timing**
 Uses platform‑specific high‑resolution timers (QueryPerformanceCounter on Windows, clock_gettime on Linux, mach_absolute_time on macOS) to avoid jitter in FPS calculation.

- **Customizable Thresholds & Alerts**
 Set minimum FPS thresholds. When FPS falls below the threshold, the overlay changes color and an optional sound is played.

- **Export & Reporting**
 Log files can be exported in CSV, JSON, or plain text. The CSV format is ready for import into Excel, Google Sheets, or any data‑analysis pipeline.

- **Plugin System**
 Developers can write Rust or JavaScript plugins to add new metrics (e.g., GPU temperature, CPU load) or visualizations. The plugin API is documented in the `docs/` directory.

- **No Root Privileges Needed**
 On Windows, the application runs with standard user rights. On Linux, it uses `ptrace` only when necessary and falls back to user‑space timing when unavailable.

- **Cross‑Platform GUI**
 The Electron UI is responsive on Windows, Linux, and macOS, with native look‑and‑feel adaptations.

---

## Configuration

RobRun‑FPS‑Monitor is configured via a simple `config.json` file located in the application directory. The file is human‑readable and can be edited with any text editor. Below is the default configuration with extensive comments.

```json
{
 // General application settings
 "app": {
    "debug": false,                // Set to true to enable verbose logging
    "language": "en-US"            // Locale for UI strings
 },

 // Overlay appearance
 "overlay": {
    "font": "Arial",
    "size": 14,
    "color": "#00FF00",
    "background": "rgba(0, 0, 0, 0.5)",
    "position": "top-left",        // Options: top-left, top-right, bottom-left, bottom-right
    "opacity": 0.8,
    "borderRadius": 5
 },

 // FPS measurement parameters
 "measurement": {
    "pollIntervalMs": 16,          // Polling interval in milliseconds (≈60 Hz)
    "maxFrames": 120,              // Number of frames to keep for moving average
    "threshold": 30                // Minimum FPS before alert triggers
 },

 // Audio alert configuration
 "alert": {
    "enabled": true,
    "soundFile": "alert.wav",      // Path relative to application directory
    "volume": 0.7                  // 0.0 – 1.0
 },

 // Logging options
 "logging": {
    "enabled": true,
    "directory": "./logs",
    "format": "csv",               // Options: csv, json, txt
    "rotate": {
      "enabled": true,
      "sizeMB": 10,                // Rotate log after reaching this size
      "maxFiles": 5                // Keep up to 5 rotated files
    }
 },

 // Plugin configuration
 "plugins": [
    // Example: { "path": "./plugins/gpu_temp_plugin.dll", "enabled": true }
 ],

 // Process attachment rules
 "processes": [
    // Example: { "name": "mygame.exe", "attach": true }
 ]
}
```

### Editing the Configuration

1. Open `config.json` in a text editor.
2. Modify values as needed.
 *Note: Changing the `pollIntervalMs` to a lower value increases accuracy but may raise CPU usage.*
3. Save the file.
4. Restart the application to apply changes.

---

## Usage Steps

### 1. Launch the Application

Double‑click the executable (`RobRun-FPS-Monitor.exe` on Windows, `RobRun-FPS-Monitor` on Linux/macOS). The main window appears with a menu bar and a list of attached processes.

### 2. Attach to a Process

- **Automatic Attachment**
 If the `processes` section in `config.json` contains entries, the application will automatically attach when the corresponding executables launch.

- **Manual Attachment**
 1. Click **File → Attach Process**.
 2. Select the target executable from the list or browse to its location.
 3. The overlay will appear over the target window immediately.

### 3. Monitor FPS

The overlay displays:
- **Current FPS** (instantaneous).
- **Average FPS** over the configured window (`maxFrames`).
- **Peak FPS** since attachment.

The overlay updates every `pollIntervalMs` milliseconds.

### 4. Export Logs

1. In the main window, select the process of interest.
2. Click **File → Export Log**.
3. Choose destination and format (CSV, JSON, TXT).
4. The file contains timestamps, frame counts, and FPS values.

### 5. Configure Alerts

1. Open **Settings → Alerts**.
2. Toggle **Enabled**.
3. Choose a sound file or leave the default.
4. Set the **Threshold** FPS value.
5. When FPS dips below this value, the overlay turns red and the sound plays.

### 6. Use Plugins

1. Place the plugin binary (DLL on Windows, SO on Linux, DYLIB on macOS) in the `plugins/` directory.
2. Add an entry to the `plugins` array in `config.json`.
3. Restart the application.
4. The new metric will appear in the overlay and logs.

---

## Troubleshooting

| Symptom | Likely Cause | Remedy |
|---------|--------------|--------|
| **No overlay appears** | Overlay blocked by compositor or window manager. | Ensure the target window is not full‑screen exclusive mode. On Windows, enable “Desktop Composition” in Display settings. |
| **FPS values are zero or extremely low** | Measurement thread is not receiving frame callbacks. | Verify that the target process renders frames. Try increasing `pollIntervalMs` to 33 ms. |
| **High CPU usage** | Polling interval too short. | Increase `pollIntervalMs` (e.g., 33 ms or 50 ms). |
| **Log files not created** | Logging disabled or directory missing. | Confirm `logging.enabled` is true and the `logs/` directory exists with write permissions. |
| **Alert sound does not play** | Audio device muted or volume set too low. | Check system audio settings. Increase `alert.volume`. |
| **Plugin fails to load** | Wrong architecture or missing dependencies. | Ensure the plugin binary matches the host OS (32‑bit vs 64‑bit). Verify any external DLLs or shared libraries are present. |
| **Application crashes on start** | Corrupted `config.json`. | Rename or delete `config.json` and restart; the application will regenerate a default file. |
| **Overlay flickers** | Rapid resolution changes or multi‑monitor setup. | Disable “Dynamic Resolution Detection” in settings or pin the overlay to a specific monitor. |

---
