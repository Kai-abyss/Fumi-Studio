<div align="center">

# FumiStudio-Translate 1.0

<sub>Developed by **Tragos Spathi**</sub>

**All-in-One AI Manga Translation, Redraw (Inpainting) & Typesetting Studio — Lightweight, 100% Portable on Windows**

[![Studio](https://img.shields.io/badge/Studio-Tragos%20Spathi-b91c1c)](#)
[![Version](https://img.shields.io/badge/Version-1.0-blueviolet)](#)
[![Platform](https://img.shields.io/badge/Platform-Windows%2064--bit-blue)](#)
[![Built With](https://img.shields.io/badge/Built%20with-Rust%20%2B%20egui%20%2B%20ONNX-orange)](#)
[![Languages](https://img.shields.io/badge/Manga-JA%20%7C%20ZH%20%7C%20KO%20%7C%20EN%20%E2%86%92%20VI-purple)](#)
[![GPU](https://img.shields.io/badge/Acceleration-DirectML%20GPU%20%2F%20CPU-green)](#)

[Tiếng Việt](README.md) | **English** | [简体中文](README_ZH.md) | [日本語](README_JA.md) | [한국어](README_KO.md)

*Inspired by **BallonTranslator** & **TyperTools** — built from the ground up in **Rust** so it runs smoothly even on 8 GB RAM integrated-graphics laptops with zero Python, PyTorch, or CUDA installation required.*

</div>

---

## Table of Contents
- [Highlights](#highlights)
- [4-Stage Automated AI Pipeline](#4-stage-automated-ai-pipeline)
- [Photoshop-Style Redraw & Image Editing Suite](#photoshop-style-redraw--image-editing-suite)
- [Photoshop-Grade Typesetting & Text FX](#photoshop-grade-typesetting--text-fx)
- [Designed for Low-End PCs](#designed-for-low-end-pcs)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Folder Structure & System Requirements](#folder-structure--system-requirements)
- [Step-by-Step User Guide](#step-by-step-user-guide)
- [Building from Source](#building-from-source)
- [Acknowledgements](#acknowledgements)

---

## Highlights

- **100% Portable Plug-and-Play:** Just launch `FumiStudio-Translate 1.0.exe` (~8.3 MB) — no Python, Conda, PyTorch, or NVIDIA CUDA required. Automatically accelerates via **DirectML GPU** (NVIDIA / AMD / Intel) and gracefully falls back to **CPU** on laptops without a dedicated GPU.
- **One-Click Automation or Precision Manual Editing:** Supports both 1-click automation (`Run Page` / `Run Chapter`) and a full suite of Photoshop-grade brushes, healing tools, selections, bubble alignment, and text FX.
- **Manga, Manhua, Manhwa & Long Webtoon Strips:** Supports `PNG`, `JPEG`, `WebP`, and `BMP`; automatic tall-strip slicing for 10,000–25,000 px Webtoon images plus a continuous **Webtoon** scroll view.
- **Flexible Import & Export:** Open folders, individual images, or drag-and-drop **`.ZIP` / `.CBZ`** archives directly onto the window; export translated or cleaned images (`WebP`, `PNG`, `JPG`, `.ZIP`/`.CBZ`), import/export `.txt` scripts, and run chapter-wide **Find & Replace**.
- **3 Modern UI Themes:** Instant switching between **Slate Pro (Dark)**, **Clean Light**, and **Midnight Studio (Violet)**.

---

## 4-Stage Automated AI Pipeline

Each stage can be individually toggled in **`AI Steps (4/4)`**:

### 1. Text Detection & Speech Bubble Segmentation
- **Comic Text Detector (CTD — Full 3-Head Fusion: `blk` + `det DBNet` + `seg`):**
  - Accurately detects dialogue inside speech bubbles, stylized/calligraphic Chinese titles, numbers, and floating SFX that single-head YOLO detectors often miss.
  - **Border-Safe Mask Dilation:** Expands text masks cleanly while automatically stopping before dark speech-bubble outlines so borders stay intact.
- **Speech Bubble Segmentation (`bubble-seg.onnx` — `YOLO11n-seg`, 11 MB):**
  - Fine-tuned to **split joined double bubbles** (figure-8 bubbles & merged square/rectangular narration boxes) before OCR so dialogue never gets scrambled across bubbles.
  - Automatically classifies bubble shapes (`Round/Oval`, `Diamond`, `Spiky/Shout`, `Rectangle`), strips speech tails, and extracts a 24-row contour profile for optical centering.
  - Rescues missed dark text strokes inside clean white bubbles before OCR & cleaning.
  - Standalone 1-click **`Align Bubbles`** button centers all frames on the page without touching cleaned artwork or translations.

### 2. Offline Multilingual OCR
Two offline ONNX OCR engines available directly on the top bar:

| Engine | Best For | Notes |
| :--- | :--- | :--- |
| **★ Manga-OCR (JA)** | Japanese Manga | INT8 ONNX (~111 MB, CPU 0 VRAM). Excels at vertical Japanese text, furigana, and stylized manga fonts. |
| **⚡ MIT48px (Multilingual)** | Chinese / English / Korean / Japanese | Fast multilingual OCR. Automatically selected whenever source language is set to Chinese, English, or Korean. |

### 3. Translation
- **None (OCR & Cleaning Only) + Gemini Web Clipboard Auto-Watch:** Copy numbered dialogues to Gemini Web and copy the reply — FumiStudio watches the clipboard and pastes translations straight into each bubble.
- **Google Translate:** Fast, free translation with no API key required.
- **Gemini API & OpenAI / DeepSeek / Ollama:** Context-aware LLM translation using previous pages (`history_pages`), custom **Glossary** (`source->translation`), and **Custom Prompts**.

### 4. Smart Inpainting / Redraw
Switch freely between **3 inpainting engines**:
- **★ LaMa Manga (FP32):** Runs at native 1:1 resolution (up to `768px`) on CPU (`0 VRAM`), faithfully reconstructing manga line art, hair, clothing, and SFX backgrounds.
- **AOT (DirectML GPU):** Ultra-fast GPU inpainting for large chapters.
- **PatchMatch (Pure-Rust Content-Aware Fill):** Zero extra model size, fast Photoshop-style texture filling.

**Built-in smart redraw enhancements:**
- **Dual-Ring BFS Uniform Background Detection:** Cleans solid/gradient speech bubbles in `< 1 ms` while rejecting white-outlined SFX, B&W line art, and screentones so they are never painted over with ugly solid white.
- **White-Halo Absorption for Floating SFX:** Automatically absorbs thin white outlines around floating text over gray/colored/dark artwork so AI reconstructs the true artwork instead of white blobs (with dual guards protecting small bordered white speech bubbles).
- **2D Periodic Pattern Reconstruction:** Detects and restores repeating bubble patterns (dots, diagonal stripes, hearts) even over smooth gradients.
- **Poisson Seamless Color/Tone Matching + 4px Anti-Ghost Feather:** Eliminates rectangular patch seams on shaded gray or warm sepia panels without leaking ghost text near mask edges.

---

## Photoshop-Style Redraw & Image Editing Suite

All tools live on the left toolbar with 4 instant view modes (**`1-Original`** · **`2-Cleaned`** · **`3-Translated`** · **`4-Mask`**) and hold **`Space`** anytime to peek at the original page:

| Tool | Shortcut | Capabilities |
| :--- | :---: | :--- |
| **Pan / Hand** | — | Pan & zoom canvas; double-click any bubble to jump straight into its translation box. |
| **Text / Box Edit** | `T` | Move, resize, rotate boxes (hold `Shift` for `15°` steps), `Ctrl+Click` or toggle `Multi-select` to batch-edit fonts/styles. |
| **Draw New Box** | — | Manually draw a text box and run single-box OCR/translation (`Translate Box`). |
| **Smart Healing Brush** | `J` | 3 modes: **Spot Healing** (instant Photoshop-style heal + `Preserve Grain` frequency separation for WebP/JPEG scans), **Source Healing** (`Alt+Click` source texture + Poisson tone match), and **AI Redraw**. Right-click drag restores original pixels. |
| **AI Redraw Rect** | — | Drag a rectangle to run AI redraw directly on the region (right-click drag restores original). |
| **Lasso Selection** | `L` | Freehand selection → `✦ AI Redraw`, drag inside to **Copy & Feather-Paste**, Fill Color, or Fill Pattern. |
| **Magic Wand** | `W` | Click inside speech bubbles (`Shift+Click` to add bubbles), live **`Tolerance (0–180)`** and **`Edge Offset (-15..+15px)`**, `Include Interior Text`, `Clear White (Del)`, `Fill BG`, `Fill Color`, `✦ AI Redraw`, and TyperTools-style **`⊞ Align Text`**. |
| **White Eraser / Color Brush** | `E` / `B` | Quick bubble cleanup or custom-color painting with opacity & hardness sliders. |
| **Clone Stamp** | `S` | Manual texture cloning just like Photoshop. |
| **Pattern / Screentone Fill** | — | Paint dots, stripes, screentones, or sampled artwork patterns with optional gradient backgrounds. |
| **Blur Brush** | — | Soften local transitions and shading. |
| **Line / Bezier Curve** | — | Redraw panel borders, crisp ink lines, or tapered Bezier curves. |
| **Eyedropper** | `I` | Sample any canvas color for brushes, text fill, stroke, or Outer Glow. |

---

## Photoshop-Grade Typesetting & Text FX

Located in the **`Font & Style`** tab:

- **Fast Font & Preset Workflow:**
  - Auto-scans Windows fonts + local `fonts/` folder using true TTF/OTF/TTC display names.
  - Supports `+ Add Font`, instant search, **1-click Pinned Fonts**, and **Quick Presets** (plus saving custom presets).
  - Clear apply scope: **`Current Page Only`** (default — never leaks onto other pages), **`Whole Chapter`**, or selected box(es) only.
- **Contour-Aware DP Layout & TyperTools Align:**
  - Automatically wraps lines to match round, oval, diamond, and spiky bubble contours while preventing orphan single words on the last line.
  - Shrink-only `Auto-fit` prevents text from bloating into borders; **`⊞ Align (Wand)`** (`Ctrl+Shift+A`) strips speech tails and optically centers text.
  - Automatic fallback rendering for comic symbols (`♥`, `♡`, `♪`, `★`) — zero missing-glyph boxes (`☐`).
- **Crisp Typography & Rotation:**
  - **Faux Bold (`B`)**, **Faux Italic (`I`, 14°)**, **ALL CAPS (`TT`)**, **Vertical Text (JA/ZH)**, and **`2× SSAA`** rotated rendering (zero blur, zero dark halo).
  - Automatically switches to crisp `Nearest` pixel magnification at zoom **`≥ 200%`** just like Photoshop.
- **3 Photoshop Layer Style FX (strictly Outside — NEVER shrinks or squeezes text):**
  1. **Outside Stroke (`0–20px`):** Exact subpixel 2D EDT for razor-sharp, gap-free circular outlines at any width.
  2. **Outer Glow:** Color + **`Size (0–30px)`** + **`Spread (0–100%)`** via fast 3-pass separable Gaussian blur.
  3. **Drop Shadow:** Color + **`Blur (0–20px)`** + **`Offset X / Y (-20..20px)`**.

---

## Designed for Low-End PCs

Engineered to stay fast and stable on everyday laptops (8 GB RAM, CPU-only):
- **Automatic AI RAM Unloading:** Automatically frees idle ONNX models from RAM/VRAM after `N` minutes (default: 1 min) and reloads seamlessly on demand.
- **Non-Freezing CPU Thread Cap:** CPU-heavy models (LaMa Manga, Manga-OCR) cap worker threads so Windows stays responsive.
- **Compact & Crash-Safe:** Executable is ~`8.3 MB`, full model pack is ~`630 MB`; includes **Auto-save**, atomic `.bak` backups, crash session recovery, and a built-in Windows Defender exclusion helper.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `T` / `J` / `L` / `W` / `E` / `B` / `S` / `I` | Switch tools (Text / Healing / Lasso / Magic Wand / Eraser / Brush / Clone / Eyedropper) |
| Hold `Space` | Peek at original image |
| `A` / `D` or `←` / `→` | Previous / Next page |
| `Ctrl + Z` | Undo |
| `Ctrl + S` | Save project (`project.fumi.json` + `.fumi_clean`) |
| `Ctrl + Shift + A` | Align text to speech bubble with Magic Wand |
| `Ctrl + Click` (on box) | Multi-select / deselect text boxes |
| `Double-click` (on box) | Jump directly to the translation input box |
| `Del` | Delete selected box, or clear Magic Wand selection to white |
| `Esc` | Clear Lasso / Magic Wand selection |
| `F11` | Toggle fullscreen |

---

## Folder Structure & System Requirements

**Minimum Requirements:**
- OS: Windows 10 / 11 (64-bit)
- RAM: 8 GB minimum (16 GB recommended for 100+ high-res page chapters)
- GPU: Optional (any DirectX 12 / DirectML GPU accelerates detection & AOT)

**Portable Folder Layout:**
```text
FumiStudio/
├── FumiStudio-Translate 1.0.exe              # Main executable (Rust + egui)
├── onnxruntime.dll             # ONNX Runtime library (DirectML + CPU)
├── config.json                 # User settings, pinned fonts, style presets
├── fonts/                      # Custom fonts directory (auto-loaded & pinned ★)
└── models/
    ├── comictextdetector.onnx  # 3-head text block, line & pixel mask detector (CTD)
    ├── bubble-seg.onnx         # Speech bubble segmentation & double-bubble splitter (YOLO11n-seg)
    ├── mit48pxctc_ocr.onnx     # Multilingual OCR (EN / ZH / JA / KO)
    ├── alphabet-all-v5.txt     # Vocabulary for MIT48px OCR
    ├── manga-ocr/              # Japanese Manga-OCR (INT8 ONNX offline)
    │   ├── encoder.onnx
    │   ├── decoder.onnx
    │   └── vocab.txt
    ├── lama-manga.onnx         # High-quality manga inpainting model (FP32)
    └── aot.onnx                # Fast GPU inpainting model (DirectML)
```

---

## Step-by-Step User Guide

### 1. Open Comics & Run 1-Click Automation
1. Launch **`FumiStudio-Translate 1.0.exe`**.
2. Load your chapter by clicking **`Open Folder`**, **`Open Image`**, **`Open ZIP/CBZ`**, or **dragging and dropping** a folder / `.zip` / `.cbz` directly onto the window.
3. Configure the top toolbar:
   - **Source → Target Language:**
     - Japanese manga: select **`日本語 (Japanese)`** → automatically switches OCR to **`★ Manga-OCR (JA)`**.
     - Chinese / Korean / English comics: select **`中文 (Chinese)`** / **`한국어 (Korean)`** / **`English`** → automatically switches OCR to **`⚡ MIT48px (Multilingual)`**.
   - **Redraw Engine:**
     - **`★ LaMa Manga (FP32)`** *(recommended)*: best quality for manga line art, hair, and SFX (CPU, 0 VRAM).
     - **`AOT (GPU)`**: ultra-fast DirectML GPU inpainting for large chapters.
     - **`PatchMatch`**: lightweight pure-Rust fill for low-end PCs.
   - **Selective stages:** open **`AI Steps (4/4)`** to toggle Detect / OCR / Inpaint / Translate individually.
4. Click **`▶ Run Page`** (current page) or **`▶▶ Run Chapter`** (batch-process the chapter or a custom page range).

### 2. Translation Workflows (API or Free Gemini Web)
- **Option A — Free Gemini Web (Clipboard Auto-Watch):**
  1. Set Translator to **`None (OCR & Cleaning Only)`** and run the page/chapter.
  2. In the **`Text & Translate`** tab (right panel), copy the numbered source lines.
  3. Paste into **Gemini Web** asking it to keep the numbering, then **Copy** the response.
  4. Return to FumiStudio — it detects the clipboard automatically and **fills every bubble in order**.
- **Option B — Automated API Translation:**
  1. Choose **`Google Translate`** (free, no key needed), or **`Gemini API`** / **`OpenAI / DeepSeek / Ollama`**.
  2. Open **`⚙ Settings → Translation`** to add your API key, enable multi-page context (`history_pages`), define a **Glossary** (`source->translation`), and set a custom prompt.

### 3. Manual Redraw & Difficult SFX Cleanup
Hold **`Space`** anytime to compare with the original page, press **`Ctrl+Z`** to undo, and **Right-click drag** with `Brush (J)` or `AI Redraw Rect` to restore original pixels selectively:
- **Fast bubble cleanup:** Pick **Magic Wand (`W`)** → click inside a bubble (`Shift+Click` to add more bubbles) → tune **`Tolerance`** and **`Edge Offset (-15..+15px)`** → press **`Del`** (`Clear White`) or **`✦ AI Redraw`**.
- **Shaded backgrounds, skin & smooth gradients:** Pick **Smart Healing Brush (`J`)**:
  - **`Spot Healing`**: paint directly over text (enable **`Preserve Grain`** to keep authentic WebP/JPEG scan grain).
  - **`Source Healing`**: **`Alt+Click`** a clean nearby area to sample texture, then paint over text with automatic Poisson brightness/color matching.
  - **`AI Redraw`**: paint a freehand mask for LaMa/AOT redraw.
- **SFX over complex line art:** Drag **`AI Redraw Rect`** or trace with **`Lasso (L)`** → click **`✦ AI Redraw`**. Inside a `Lasso` selection, you can also **drag the patch** to copy and feather-paste clean artwork elsewhere.
- **Restore patterns or panel ink lines:** Use **`Pattern / Screentone Fill`**, **`Clone Stamp (S)`**, or **`Line / Bezier Curve`**.

### 4. Editing Translations, Bubble Alignment & Typesetting
1. **Quick edit:** **Double-click** any text box on the canvas to focus its **`Translation`** input immediately.
2. **TyperTools-style bubble centering:**
   - Select a box and press **`Ctrl+Shift+A`** (or **`⊞ Align (Wand)`** under `Font & Style`) to strip speech tails and center text along the bubble contour.
   - Or click **`Align Bubbles`** on the top bar to re-align all frames on the page at once.
3. **Batch font & style editing without affecting other pages:**
   - In **`Font & Style`**, the default apply scope is **`Current Page Only`** (switch to `Whole Chapter` only when you want chapter-wide changes).
   - To style several boxes at once: **`Ctrl+Click`** boxes on canvas (or toggle **`Multi-select`**) → click a **Quick Preset** or **Pinned Font** → click **`Clear Selection`**.
4. **Typography & Photoshop FX:**
   - Toggle **`B`** (Bold), **`I`** (Italic), **`TT`** (ALL CAPS), **`Vertical`**, or drag the top rotation handle (hold **`Shift`** for `15°` snaps).
   - Make text pop over busy artwork using **`Outside Stroke (0–20px)`**, **`Outer Glow`** *(try `Size: 6–12px`, `Spread: 40–60%`)*, and **`Drop Shadow`** — text size and wrapping stay 100% unchanged.

### 5. Saving Projects, Find & Replace & Exporting
- **Save / Resume:** Press **`Ctrl+S`** (or rely on `Auto-save`). Progress is saved in `project.fumi.json` + `.fumi_clean` so reopening the folder resumes instantly.
- **Batch name fixes:** Use **`Find & Replace`** to update character names/terms across the entire chapter.
- **Export:** Go to **`Export`**, pick format (**`WebP`**, **`PNG`**, **`JPG`**, or **`.ZIP`/`.CBZ`**), choose **Translated** or **Cleaned** output, set the scope, and export.

### 6. Quick Troubleshooting
- **Chinese text recognized as Japanese?** Switch Source Language to **`中文 (Chinese)`** (or OCR to **`⚡ MIT48px`**); `Manga-OCR` is Japanese-only.
- **Magic Wand (`W`) spills outside a bubble?** The bubble border has a gap — lower **`Tolerance`** or use **`Lasso (L)`** instead.
- **8 GB RAM PC slowing down on long chapters?** Enable **Auto-Unload AI RAM (1 min)** in **`⚙ Settings → Memory`**, or use **`PatchMatch`** / **`AOT GPU`** for faster redraws.

---

## Building from Source

Requires Rust toolchain (`x86_64-pc-windows-msvc` or `x86_64-pc-windows-gnullvm`):

```powershell
# Run fast unit tests
cargo test --release

# Build release executable
cargo build --release
```

Place `FumiStudio-Translate 1.0.exe` alongside `onnxruntime.dll` and the `models/` directory for portable execution.

---

## Acknowledgements

Built with **Rust** (`eframe`/`egui 0.31`, `ort 2.0`, `image 0.25`, `ab_glyph`, `zip`), FumiStudio-Translate 1.0 is powered by open-source manga AI models:
- **Comic Text Detector** (`dmMaze/comic-text-detector`)
- **Manga Image Translator — MIT48px OCR, AOT & LaMa Manga** (`zyddnys/manga-image-translator`)
- **Manga-OCR** (`kha-white/manga-ocr`, INT8 ONNX build)
- **YOLO11-seg Speech Bubble Segmentation** (fine-tuned on Manga109 & joined-bubble datasets)
- Workflow & UX inspiration from **BallonTranslator** and **TyperTools**

---

<div align="center">

**© 2026 Tragos Spathi** — Developed by **Tragos Spathi**

</div>
