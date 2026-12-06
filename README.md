# 🎥 Live Video Wallpaper for Windhawk - DreamScene Look (`wh-live-wallpaper-dreamscene`)

> **Hardware-Accelerated Live Desktop Wallpaper for Windows 10 & 11**  
> Play local videos directly on your desktop like classic Windows DreamScene, using zero-copy GPU decoding (`Media Foundation` + `Direct3D 11`) with a built-in real-time performance profiler.

[![Original Author: AKS HAY](https://img.shields.io/badge/Author-AKS%20HAY-blue.svg?style=for-the-badge)](https://github.com/sysakshay) [![Maintainer: LT](https://img.shields.io/badge/Maintainer-ielti-purple.svg?style=for-the-badge)](https://github.com/ielti) [![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-green.svg?style=for-the-badge)](LICENSE) [![Platform: Windhawk](https://img.shields.io/badge/Platform-Windhawk-orange.svg?style=for-the-badge)](https://windhawk.net/)

---

## 📸 Previews & Screenshots (Tested on Windows 10 22H2)

| 🎬 **Live Video Wallpaper Options** | 📊 **Real-Time Performance Profiler HUD** |
| :---: | :---: |
| <img src="previews/preview1.png" width="420" alt="Preview 1 - Live Video Wallpaper Playback"> | <img src="previews/preview4.png" width="420" alt="Preview 2 - Performance Profiler HUD"> |
| *Granular playback settings and fine-tuning for power users* | *Live wall-clock FPS, VRAM usage, and microsecond pipeline<br>breakdown (`Ctrl+Alt+D`)* |

| 📂 **Interactive File Picker (`Ctrl+Alt+G`)** | ⚡ **Smart Battery & Occlusion Saving** |
| :---: | :---: |
| <img src="previews/preview3.png" width="420" alt="Preview 3 - Interactive File Picker"> | <img src="previews/preview2.png" width="420" alt="Preview 4 - Battery and Occlusion Saving"> |
| *Instantly pick any local<br>`.mp4`, `.m4v`, `.mov`, `.wmv`, `.webm`<br>video on the fly* | *Auto-pauses when gaming, maximized apps cover desktop, or on battery* |

---

## ✨ Why this mod?

Unlike standalone animated wallpaper software that bundles hundreds of megabytes of external runtimes and decoders, **Live Video Wallpaper** integrates directly into `explorer.exe` via [Windhawk](https://windhawk.net/) in a single lightweight C++ source file (< 1 MB). By utilizing native **Windows Media Foundation** and **Direct3D 11**, it decodes and composites video frames directly on the GPU:

* 🚀 **Zero-Copy GPU Rendering:** Video frames are decoded on hardware and presented using DXGI flip-model swap chains (`DXGI_SWAP_EFFECT_FLIP_DISCARD`) for tear-free desktop playback.
* 🛡️ **Smart Occlusion Detection:** Pauses rendering when top-level or maximized application windows fully cover the desktop (`P95` CPU check < 0.1 ms).
* 🔋 **Battery-Aware Power Saving:** Automatically adapts when running on laptop battery power—choose whether to pause completely, throttle to 15 FPS, or continue normal playback.
* ⚡ **Reliable Cold-Boot & First-Frame Presentation:** Re-arms the render pipeline upon `CANPLAY` and re-probes `WorkerW` during early Windows startup so the initial frame renders cleanly even when starting in paused/battery mode or after restarting `explorer.exe`.
* 🎨 **Flexible Scaling:** Choose between `Fill / Stretch`, `Cover / Zoom`, and `Fit` (letterbox) to match your display aspect ratio without distortion.
* 🖥️ **Multi-Monitor Layout (`Span` & `Clone`):** Span a single continuous video across all displays, or mirror the same video on each monitor with independent aspect-ratio scaling (`Fill`, `Cover`, `Fit`).
* 🛠️ **Auto-Recovery:** Built-in resilience against D3D device-loss events (`DXGI_ERROR_DEVICE_REMOVED`) and Media Foundation decode stalls.

---

## 🎞️ Supported Video Formats & Compatibility

While the interactive file picker (`Ctrl + Alt + G`) supports multiple video containers, playback efficiency and hardware acceleration depend on your GPU decoders and installed Windows Media Foundation components:

- **Recommended (`.mp4`, `.m4v`):** Best overall stability, seamless looping, and lowest CPU/battery usage via native H.264/HEVC hardware decoding across virtually all Windows 10 & 11 systems.
- **System- & Hardware-Dependent (`.mov`, `.wmv`, `.webm`):** Supported for convenience, though smooth playback requires an unstripped Windows installation and matching GPU hardware support:
  - **`.webm`:** Requires stock Windows *Web Media Extensions* / *VP9 Video Extensions* (often missing on stripped or LTSC Windows builds) and a GPU with hardware VP9/AV1 decoding to prevent high `explorer.exe` CPU usage.
  - **`.mov`:** Works reliably with standard H.264/HEVC streams; specialized editing codecs (such as Apple ProRes) and transparent alpha channels are not supported by native Media Foundation.
  - **`.wmv`:** Supported natively on Windows, though newer GPUs without legacy VC-1 hardware decoding may fall back to software (CPU) decoding.

---

## 🚀 Quick Start & First-Time Setup

The ready-to-compile single-file Windhawk mod is **[live-video-wallpaper.wh.cpp](live-video-wallpaper.wh.cpp)**.

### 1️⃣ Prerequisites
1. Download and install **[Windhawk](https://windhawk.net/)** (if you haven't already).
2. Ensure you are running **Windows 10** or **Windows 11**.

### 2️⃣ Installing the Mod
1. Open **Windhawk** and click **Create a new mod** (or edit your existing `Live Video Wallpaper` mod).
2. Copy the entire contents of **[live-video-wallpaper.wh.cpp](live-video-wallpaper.wh.cpp)** and paste it into the Windhawk code editor.
3. Click **Compile mod** and exit editing mode to activate it.

### 3️⃣ Setting Your First Wallpaper
There are two easy ways to pick your video:
* **Interactive Hotkey (Recommended):** Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>G</kbd> anywhere while looking at your desktop. A Windows file picker dialog will pop up—simply choose any supported local video file (`.mp4` recommended) to start playback immediately.
* **Via Windhawk Settings:** Go to the mod details page in Windhawk, click the **Settings** tab, and paste the full path to your video file under **Local Video Path**.

---

## 🎮 Controls & Hotkeys

| Hotkey | Action | Description |
| :--- | :--- | :--- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>G</kbd> | **📂 Open File Picker** | Show a file dialog to pick and load a new video (`.mp4`, `.m4v`, `.mov`, `.wmv`, `.webm`) without leaving the desktop. |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> | **👁️ Toggle Visibility** | Hide and pause the video layer and its audio, or show and resume them. |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>D</kbd> | **📊 Toggle Profiler HUD** | Toggle the real-time diagnostics overlay on or off (works even while paused). |

---

## 📊 Built-In Performance Profiler HUD (`Ctrl + Alt + D`)

Enable the profiler hotkey in the mod settings, then press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>D</kbd> to bring up the diagnostics overlay:

* 🟢 / 🟡 / 🔴 **Color-Coded Health Indicators:** Instantly spot bottlenecks or warnings.
* ⏱️ **Frame Timing Diagnostics:** Displays true wall-clock `FPS`, rolling average `Frame Time`, and `P95` / `P99` frame time percentiles.
* 💾 **Memory & Resource Tracking:** Live breakdown of dedicated `VRAM`, shared system RAM, working set size, commit charge, and active D3D/Media Foundation COM objects (`Textures`, `SwapChains`, `MediaEngines`, `Surfaces`).
* 🔬 **Microsecond Pipeline Timers:** High-precision timing across `Decode`, `TransferVideoFrame`, `CopyResource`, `Present`, and `Occlusion` checks.
* 🎯 **Bottleneck Diagnosis:** Real-time diagnostics reporting exact system states (`GPU Idle`, `Bound by Decode`, `Present blocked by DWM`, `Battery Paused`, etc.).

---

## 💡 Compatibility Tip: 7+ Taskbar Tweaker

If you use **7+ Taskbar Tweaker** (using task scheduler method) alongside this mod on Windows 10 and notice its options appear greyed out after a cold boot, delay its startup in **Task Scheduler** (`At log on`) by **12 seconds**. This gives `explorer.exe`, D3D11, and Media Foundation enough time to finish initializing the desktop shell before 7+ Taskbar Tweaker hooks into the taskbar.

---

## ⚙️ Mod Settings Configuration

In the Windhawk **Settings** tab for this mod, you can customize the following options:

* **Local video path (`videoPath`):** Full file path to any `.mp4`, `.m4v`, `.mov`, `.wmv`, `.webm` file on your disk.
* **Fit mode (`fitMode`):**
  * `fill`: Scale and stretch the video to fill the entire monitor.
  * `cover`: Fill the screen without stretching; crop edges when needed.
  * `fit`: Letterbox the video while preserving its original aspect ratio.
* **Display layout (`displayLayout`):**
  * `span`: Span one continuous video across all connected screens.
  * `clone`: Show the same video independently on each screen (with per-monitor scaling and cropping).
* **Battery saving mode (`batteryMode`):**
  * `pause`: Stops video processing completely when unplugged from AC power (maximum battery savings).
  * `drop`: Reduce target frame rate to 15 FPS while on battery.
  * `normal`: Continues playback using your configured target frame rate without power-saving throttling.
* **Target frame rate (`targetFps`):** Choose between `monitor` (sync exactly with display V-Sync refresh rate), `60`, `30`, `24` or `15` FPS.
* **Mute audio output (`audioMuted`):** Whether to mute audio tracks embedded in your video files (on by default).
* **Audio volume (`audioVolume`):** Audio output volume percentage from `0` to `100` (`100` by default).
* **Occlusion check interval (`occlusionInterval`):** Polling frequency for desktop occlusion safety-net checks (`fast`: 100 ms, `normal`: 250 ms, `relaxed`: 500 ms).
* **Hotkeys:** Enable or disable `Ctrl+Alt+D` (profiler, off by default) independently.

---

## 🔬 Technical Highlights for Developers

* **Offscreen Render Target Composition:** Transfers decoded Media Foundation frames into an offscreen B8G8R8A8_UNORM render target before copying to the DXGI flip-model swap chain (DXGI_SWAP_EFFECT_FLIP_DISCARD), preventing buffer-rotation artifacts when throttling to 24 or 30 FPS.
* **DXGI Flip-Model RTV Caching:** Caches D3D11 render target views while tracking swap-chain buffer rotation in `Fit` mode.
* **Resilient Boot & Device-Loss Recovery:** Handles delayed `WorkerW` initialization during cold boots, dynamically switches between child and top-level fallback windows, and rebuilds D3D11/Media Foundation pipelines automatically after GPU resets or stalled streams.
* **Paused-State First-Frame Guarantee:** Forces presentation of the initial video frame before honoring battery or occlusion pauses, preventing blank wallpapers after `explorer.exe` restarts on battery power.
* **Allocation-Free Profiler Stats:** Ring-buffer frame-time percentiles (`P95`/`P99`) run on fixed stack buffers with an atomic fast-path (`std::memory_order_relaxed`) that incurs negligible overhead when the HUD is disabled.
* **$O(1)$ Section Timers:** Profiler section lookups bypass linear string comparisons via pooled pointer-equality checks inside hot rendering loops.
* **Handle-Safe Resource Management:** Caches GDI font handles (`HFONT`) and desktop host handles (`WorkerW` / `SHELLDLL_DefView`) across frames while using RAII guards (`HRGNGuard`) to prevent GDI region handle leaks.
* **Configurable Occlusion Screening:** Combines `SetWinEventHook` foreground/minimize listeners with adjustable polling intervals (`100ms`–`500ms`) and bounding-box screening to skip invisible or non-overlapping windows before querying DWM attributes.
* **Virtual-Desktop SwapChain with Per-Monitor Composition:** Uses a single virtual-desktop DXGI flip-model swap chain while dynamically mapping per-monitor bounds (`EnumDisplayMonitors`) to support independent `Clone` scaling, gap clearing on uneven monitor setups, and per-monitor occlusion regions.

---

## `Update Now` v1.1.2-ext.1 (Hotfix & Stability)

- **Instant Resume After Minimize:** Re-arms the render timer immediately in `UpdatePlaybackState()` upon unpausing and triggers an uncached occlusion check on `EVENT_SYSTEM_MINIMIZEEND`, eliminating post-minimize playback delays and false stall recoveries.
- **RTV Cache Lifetime Safety:** Replaces raw pointer comparison with a `ComPtr<ID3D11Texture2D>` (`tempRTVTex`) and clears it in `ResetRTVs()`, preventing stale RenderTargetView reuse if a new texture reuses a freed memory address.
- **Startup Failure Cleanup:** Properly closes `g_threadReadyEvent`, `g_shutdownEvent`, and deletes `g_pathLock` if `CreateThread` fails in `Wh_ModInit()`, preventing handle and `CRITICAL_SECTION` leaks.
- **File Picker Initial Directory:** Automatically opens the `Ctrl+Alt+G` file dialog in the currently active wallpaper's directory via `lpstrInitialDir`.

## 🆕 What's New in This Patched Fork (`v1.1.2-ext`)

This update focuses on frame-pacing stability, power-saving frame-rate caps, and cold-boot reliability:

- ❄️ **Cold-Boot `WorkerW` & Swap Chain Resilience:** Added periodic `WM_SPAWN_WORKER` re-probing during early boot and rebuilt the DXGI flip-model swap chain when transitioning from top-level fallback to `WorkerW` child mode. Extended the initial load timeout to 15s (gated on `EVENT_CANPLAY`) and preserved retry counts across attempts to prevent infinite recovery loops under heavy startup load.
- 🖼️ **Fixed Missing First Frame When Paused or Restarting Explorer:** Re-armed the render timer via `UpdatePlaybackState()` on `EVENT_CANPLAY` and forced a paused-frame redraw upon `WorkerW` re-attachment, ensuring the opening frame reliably appears after an `explorer.exe` restart or when running on battery power without toggling the HUD.
- 📂 **Persistent & Safe `Ctrl+Alt+G` Video Selection:** Saved interactive file-picker selections to the registry so chosen wallpapers persist across reboots and Explorer restarts, prevented unrelated Windhawk setting updates from reverting to the older `videoPath` field, and guarded critical section access if the mod is unloaded while the file dialog is open.
- ⌨️ **Streamlined Hotkey Settings & Visibility State Sync:** Kept the file picker (`Ctrl+Alt+G`) and visibility (`Ctrl+Alt+H`) hotkeys always active, synchronized `Ctrl+Alt+H` hidden state tracking with `UpdatePlaybackState()` and `Recover()` to prevent unexpected audio/video resumes, and made `Ctrl+Alt+D` opt-in (disabled by default).
- 🎛️ **Added 24 FPS Option, Manual Volume & Occlusion Interval:** Added 24 FPS to the **Target frame rate (FPS)** dropdown (`Monitor / VSync`, `60`, `30`, `24`, `15`), updated **Audio volume** to accept exact `0–100` numeric values, and exposed configurable occlusion polling intervals (`100ms`–`500ms`).
- 🔒 **Thread-Safe Profiler & Flip-Model GDI Overlay:** Synchronized profiler section timers across threads, enabled instant HUD redraws while paused, and routed GDI overlay rendering through a GDI-compatible offscreen staging texture for DXGI flip-model compatibility.
- 🖥️ **Multi-Monitor Rendering & Occlusion Optimization:** Redrew per-monitor layout rendering (including paused-state) and region-based multi-monitor occlusion detection on top of the offscreen flip-model pipeline.

---

## 👤 Author & Credits

- **Original Author:** AKS HAY [sysakshay](https://github.com/sysakshay)
- **Maintainer & Patched Fork:** LT [ielti](https://github.com/ielti)
- **Twitter / X:** [@iamtouchingyou](https://twitter.com/iamtouchingyou)
- **License:** [GPL-3.0](LICENSE)