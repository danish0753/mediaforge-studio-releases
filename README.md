# Mediaforge Studio (Windows x64)

All-in-one, offline-first desktop media suite for **SWF batch rendering, video editing, audio extraction, 4K/8K AI image upscaling, and watermark removal**.

> **[Download Latest Release (v1.0.0)](https://github.com/danish0753/mediaforge-studio-releases/releases/latest)**  
> Closed Beta · Windows 10/11 (64-bit) · Local / Offline Processing

---

## Included Tools & Features

### 1. SWF Converter (Swivel Batch Rendering Engine)
- **Batch Queue Rendering:** Queue multiple `.swf` files with pause/resume/stop, ETA tracking, retry failed, undo remove, drag-to-reorder, and live card or resizable compact table views.
- **Native & Manual Resolution:** Render at the SWF's exact native dimensions (including portrait `1080×1920` and square) or switch to **Manual `W × H`** with swap (`⇄`) and quick-fill (`720p` / `1080p` / `2K`) controls.
- **Frame Rate & Formats:** `Original`, `24`, `30`, or `60 FPS` export to **MP4 (H.264/AAC)**, **Apple ProRes 4444 (.MOV with Alpha)**, **WebM Alpha (VP9)**, **Animated GIF (2-pass HD palette)**, and **Animated WebP**.
- **Per-File Customization:** Override format, resolution, FPS, trim range, **external audio dubbing**, and **Chroma Key / transparent background** per item.
- **Auto-Merge & Watch Folder:** Automatically merge rendered outputs into one video (or run standalone **Merge Renders**) and auto-enqueue new SWFs from a watched folder.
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

### 6. Productivity, Integration & Appearance
- **Floating Mini Drop Widget:** Always-available edge-docking drop drawer for quick SWF → Video or Audio conversion without opening the main window.
- **Windows Explorer Integration:** Cascading right-click context menu (`Add to Batch Queue`, `Add to Audio Extractor`, `Add to Image Upscaler`) across **31 extensions**, plus `Send To` shortcuts.
- **Themes & Performance:** Dark / Light spatial themes, 6 accent colors, **Lite Motion** mode for low-spec PCs, collapsible right inspector, and first-launch **Welcome Tutorial**.
- **Keyboard Shortcuts:** `Ctrl+O` (browse), `Ctrl+A` (select all), `Ctrl+Enter` (start batch), `Ctrl+S` (save & update original), `Delete` (remove selected), `Esc` (close dialog).
- **Built-In Downloads & Auto-Updater:** On-demand AI model downloads (`LaMa FP32`), cache cleanup, SHA-256 verified in-app updates, and cryptographic integrity verification.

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