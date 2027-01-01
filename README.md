# Mediaforge Studio (Windows x64)

All-in-one, offline-first desktop media suite for **SWF batch rendering, video editing, audio extraction, 4K/8K AI image upscaling, watermark removal, and watch-folder automation**.

> **[Download Latest Release (v1.0.0)](https://github.com/danish0753/mediaforge-studio-releases/releases/latest)**  
> Closed Beta · Windows 10/11 (64-bit) · Local / Offline Processing

---

## Included Tools & Features

### 1. SWF Converter (Swivel Batch Rendering Engine)
- **Batch Queue Rendering:** Queue multiple `.swf` files with pause/resume/stop, live ETA tracking, retry failed, undo remove, drag-to-reorder, and live card or resizable compact table views.
- **Native & Manual Resolution:** Render at the SWF's exact native dimensions (including portrait `1080×1920` and square) or switch to **Manual `W × H`** with swap (`⇄`) and quick-fill (`720p` / `1080p` / `2K`) controls.
- **Frame Rate & Formats:** `Original`, `24`, `30`, or `60 FPS` export to **MP4 (H.264/AAC)**, **Apple ProRes 4444 (.MOV with Alpha)**, **WebM Alpha (VP9)**, **Animated GIF (2-pass HD palette)**, and **Animated WebP**.
- **Per-File Customization:** Override format, resolution, FPS, trim range, **external audio dubbing**, and **Chroma Key / transparent background** per item.
- **Auto-Merge & Merge Renders:** Automatically combine completed batch renders into one video (custom output name) or run standalone **Merge Renders**.
- **GPU Acceleration & Audio FX:** Auto-detects `NVIDIA NVENC`, `AMD AMF`, `Intel QuickSync`, or CPU (`libx264`), plus loudness normalization and voice/noise/bass filters.
- **Smart Conflict Handling:** Choose `Keep Done`, `Overwrite`, or `Skip Existing` when outputs already exist.

### 2. Video Editor & Merger
- **18 Export Formats:** `MP4`, `MP4 HEVC (H.265)`, `MKV`, `MKV HEVC`, `MOV`, `ProRes 4444`, `WebM (VP9/Opus)`, `FLV`, `FLV Flash`, `AVI`, `WMV`, `TS`, `OGV`, `3GP`, `M4V`, `GIF`, `WebP`, and `APNG`.
- **Trim, Sequence & Merge:** Visual clip sequence strip, drag-to-reorder batch merging, per-clip trim & settings, and project backup import/export.
- **60 FPS Optical Flow Interpolation:** Fast zero-PNG **VapourSynth + MVTools** motion smoothing pipe.
- **Watermarks & Gemini / Veo Cleaner:** Add custom image/animated logo overlays with 9-point placement and opacity/scale controls, or auto-detect and remove Gemini / Veo watermarks.
- **A/B Comparison Player:** Side-by-side playback modal to compare source vs rendered video before exporting.

### 3. Audio Extractor & Mastering
- **Batch Extraction & Formats:** Pull audio from SWF, Video, or Audio files into **MP3**, **WAV (Lossless)**, **AAC**, **FLAC (Lossless)**, or **OGG (Vorbis)**.
- **Per-File Overrides:** Customize format, bitrate (`128k`–`320k`), loudness normalization, and audio filter (`Clear Voice`, `Remove Noise`, `Extra Bass`, `Balanced`) globally or per track.
- **-16 LUFS Loudness Normalization & Audio Merge:** Balance track loudness automatically or combine multiple tracks into a single file.
- **Live Spectrum Preview Deck:** Built-in audio playback bar with real-time canvas waveform/spectrum visualizer.

### 4. AI Image Upscaler (Real-ESRGAN 4K / 8K)
- **Offline 4K / 8K Upscaling:** Vulkan-accelerated **Real-ESRGAN** supporting `2K`, `4K`, `8K`, `2x`, `3x`, `4x`, and custom max-edge modes with optional two-pass scaling.
- **Multiple AI Models & Presets:** `Auto Smart`, `Real-ESRGAN x4plus`, `Real-ESRNet x4plus`, `Real-ESRGAN Anime (2D/Logo)`, and `AnimeVideo v3 (Fast Bulk)` plus 1-click presets (`4K Photo Crisp`, `8K Master PNG`, `2D / Line Art`, `Fast Bulk WebP`).
- **Per-Image Settings:** Switch between `All Images` and `Selected Image` in the inspector (`Apply to All` / `Reset`) so bulk batches can use different settings per file.
- **Topaz-Style Live Crop Preview & Compare:** Preview cropped results live before running the full batch, and inspect finished outputs in the **Before / After Comparison Modal**.
- **Full Queue Controls:** Alpha channel preservation, face count detection, live thumbnail tiles, multi-select checkboxes (`Ctrl+A` / `Delete`), drag-to-reorder rows, resizable/reorderable columns, and `UndoToast` recovery.

### 5. Watermark Eraser (Dedicated Images & Videos Workspace)
- **Images Tab (LaMa ONNX AI):** Interactive brush and **selectable / movable / resizable / deletable box masks** for clean offline object & watermark removal.
- **Adobe Animate `Edit with...` Workflow:** Open images directly from external apps, edit & save with **`Save & Update Original` (`Ctrl+S`)** (safe atomic overwrite + automatic backup & **`Revert Original`**).
- **Direct Upscaler Handoff:** Send cleaned images straight to the **Image Upscaler** queue in one click.
- **Videos Tab:** Dedicated batch video watermark removal with interactive box selection and **Gemini / Veo auto-detect** cleaning.

---

## Watch Folder Automation
Drop `.swf` files into a chosen folder and let Mediaforge Studio pick them up automatically:
- **Live Monitoring + Fallback Scan:** Uses real-time file watching plus a periodic 15-second fallback scan so no file is missed.
- **Safe File-Unlock Check:** Waits until Windows finishes writing/copying a file before queuing it.
- **Auto-Start Rendering:** Optionally start converting newly detected `.swf` files automatically.
- **Overwrite Modified SWFs:** Detects file size/timestamp changes and re-queues updated SWFs automatically.
- **Status & Quick Actions:** Live monitoring indicator, quick **Open Folder**, and **Clear Recent History** controls.

---

## Complete Settings Center (9 Panels)

| Group | Panel | Controls Included |
|---|---|---|
| **General** | **Appearance** | Dark / Light spatial themes, **5 accent colors** (`Indigo`, `Cyan`, `Amber`, `Emerald`, `Rose`), and **Lite Motion** mode for low-spec PCs |
| **General** | **Mini Widget** | Floating drop capsule toggle, edge auto-hide & dock side (`Auto`, `Left`, `Right`), default drop action (`SWF → Video` / `Audio Only`), audio format & conflict policy defaults, after-start behavior (`Compact Progress` / `Dock to Edge`), and reset widget position |
| **General** | **System & Tray** | **Launch at Login** (installed builds), launch mode (`Tray + Widget`, `Tray Only`, `Full Window`), **Close to Tray**, full quit action, and **Settings Backup Export / Import** (with missing-path auto-reset) |
| **General** | **Automation** | **Watch Folder** (auto-start, overwrite modified SWFs, live status), **When Done** (`Open Output Folder`, `Auto-Merge Batch`, **Auto-Shutdown PC**), and **5 Completion Sounds** (`Chime`, `Bell`, `Arcade`, `Gentle`, `Mute`) with **Test** preview |
| **SWF Converter** | **Output** | Default output folder and **File Naming Templates** (`{filename}`, `{filename}_{resolution}_{fps}`, `[Rendered]_{filename}`, `{filename}_{resolution}`, `{filename}_{date}`) |
| **SWF Converter** | **Render Engine** | GPU encoder (`Auto`, `NVIDIA NVENC`, `AMD AMF`, `Intel QuickSync`, `CPU`), **Chroma Key** background removal color presets, **Show / Hide Swivel Render Window**, and render timeout control |
| **SWF Converter** | **Watermark** | Logo image picker, 9-point placement grid, scale `%`, opacity `%`, and **Scope** selector (`Both`, `SWF Only`, `Video Only`) |
| **Application** | **Downloads** | On-demand AI model downloads (`LaMa FP32`), engine update checks, Electron cache cleanup, and **SHA-256 verified in-app app updates** |
| **Application** | **About** | App/runtime versions, engine readiness status, keyboard shortcuts reference, third-party licenses, data folder shortcut, and **Welcome Tutorial** launcher |

---

## Desktop Integration & Shortcuts
- **Windows Explorer Right-Click Menus:** Cascading context menu (`Add to Batch Queue`, `Add to Audio Extractor`, `Add to Image Upscaler`) across **31 file extensions**, plus `Send To` shortcuts.
- **Keyboard Shortcuts:** `Ctrl+O` (browse), `Ctrl+A` (select all), `Ctrl+Enter` (start batch), `Ctrl+S` (save & update original), `Delete` (remove selected), `Esc` (close dialog).
- **Security & Integrity:** Built-in cryptographic integrity verification (`integrityGuard`) seals core backend and UI files on every build.

---

## Supported Formats
| Category | Extensions |
|---|---|
| **SWF Vector** | `.swf` |
| **Video** | `.mp4`, `.m4v`, `.mkv`, `.mov`, `.avi`, `.flv`, `.webm`, `.wmv`, `.asf`, `.ts`, `.mts`, `.m2ts`, `.mpg`, `.mpeg`, `.vob`, `.3gp`, `.ogv` |
| **Audio** | `.mp3`, `.wav`, `.aac`, `.flac`, `.ogg`, `.m4a`, `.wma`, `.opus` |
| **Images** | `.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp` |

---

## Install Note (Windows SmartScreen)
Because this closed-beta installer is unsigned, Windows may show **"Windows protected your PC"** on first launch. Click **More info → Run anyway** to proceed. Check the **SHA-256** hash on the release page to verify file integrity.

## In-App Updates
Mediaforge Studio automatically checks `releases/latest/download/updates.json` for newer versions, verifies the downloaded installer's **SHA-256 checksum**, and upgrades cleanly in place while preserving your settings and downloaded models.