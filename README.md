# ZeroLag Overlay v15.4 — Zero-Copy GPU Game & Screen Capture Recorder

**ZeroLag Overlay** is a lightweight, zero-lag Windows 10/11 game & screen recorder built in Python + WebView2 + FFmpeg. It uses **DirectX Desktop Duplication (`ddagrab`)** with **True Zero-Copy GPU encoding (`av1_nvenc` / `hevc_nvenc` / `h264_nvenc`)** to preserve maximum in-game FPS while recording with **320 kbps WASAPI Stereo Audio**.

## Key Features
- **Zero-Copy GPU Pipeline:** Captures DirectX frames directly on the GPU without CPU/RAM roundtrips on native resolution, plus automatic resolution scaling (`8K`, `4K`, `2K`, `1080p`, `9:16 Shorts`).
- **Multi-Encoder Auto-Detection:** Supports `av1_nvenc` (RTX 40/50), `hevc_nvenc`, `h264_nvenc`, AMD AMF (`hevc_amf`/`h264_amf`), Intel QuickSync (`qsv`), and CPU fallback (`libx264`).
- **True Segment Pause & Auto-Pause (`F10`):** Pauses and resumes seamlessly into a single concatenated file. Automatically pauses when switching away from the game in `Game Only` mode or when Windows UAC / Login / Credential prompts appear.
- **Privacy Mode (`Game Only`):** Hides the overlay panel, HUD badge, and Windows cursor from recordings using `SetWindowDisplayAffinity`.
- **Live Hardware Telemetry (`F7`):** Displays real-time Refresh/FPS, Frame Time (`ms`), GPU Load / Temp / Power (`W`) / Clock (`MHz`), CPU Load / Clock (`GHz`) / Power (`W`), and System RAM usage + speed (`MHz`).
- **Audio & Webcam PiP *(Community Testing / PRs Welcome)*:** Supports `Game Audio Only (320k AAC)`, `Game + Mic (Mixed)`, `Game + Mic (2 Tracks)`, and auto-detected DirectShow Webcam Picture-in-Picture overlay.

## Global Hotkeys

| Shortcut | Action |
| :--- | :--- |
| **`F9`** | Start Recording |
| **`F8`** | Stop & Save Recording |
| **`F10`** | Pause / Resume Recording |
| **`F11`** | Instant PNG Screenshot |
| **`F7`** | Cycle Top-Right Telemetry HUD |
| **`F6`** | Mute / Unmute Microphone |
| **`Alt + X`** | Hide / Show Sidebar Overlay |
| **`Ctrl + Shift + X`** | Exit Application |

## Windows SmartScreen / Smart App Control Note
- **Running `ZeroLag_Overlay_v15.4.exe`:** Download the `.exe` directly from the repository (or Releases). If Windows SmartScreen appears on first launch, click **More info** -> **Run anyway** (or right-click the `.exe` -> **Properties** -> check **Unblock**). Ensure `ffmpeg.exe` is in your system `PATH` or in the same folder.
- **Windows 11 Smart App Control:** If Smart App Control blocks unsigned `.exe` files on your PC/laptop, download the repository (`Code -> Download ZIP`) and double-click **`START_ZEROLAG.bat`** to launch directly from Python source.

## License & Copyright
**Proprietary Freeware & Source-Available (All Rights Reserved).** Free to download and use for personal, non-commercial purposes. Commercial resale, monetization, or unauthorized redistribution is strictly prohibited. See the `LICENSE` file for full terms.
