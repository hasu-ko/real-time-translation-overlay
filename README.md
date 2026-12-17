# Real-Time Translation Overlay for Video Games

> **Status:** Active Development (Early Stage) — Currently building the Phase 1 MVP alongside the architecture plan and roadmap.
>
> 📄 Looking for the original specification in Spanish? See [plan_de_proyecto_overlay_de_traducci_n_en_tiempo_real.md](plan_de_proyecto_overlay_de_traducci_n_en_tiempo_real.md).

An external, non-intrusive desktop application designed to translate video games in Japanese, Korean, and other languages in real time—without modifying game files or interfering with anti-cheat systems.

---

## 1. Core Principle: 100% External Architecture

To ensure broad compatibility and zero risk of anti-cheat flags, the application never injects code into the game process and never reads game memory. Instead, it:

1. Reads only the pixels that Windows already renders to the display.
2. Processes text locally with low latency.
3. Renders the translation on a transparent, click-through floating overlay window on top of the game.

> **User requirement:** The game must run in **Borderless Windowed** or **Windowed** mode, since Exclusive Fullscreen blocks external overlays on Windows.

---

## 2. Pipeline Architecture (Target: < 150–300 ms)

1. **Low-Latency Screen Capture (`Windows Graphics Capture API` / `DXGI`):**
   - Copies only the selected screen region directly from GPU memory with minimal FPS impact.
2. **Change Detector (*Diff Engine*):**
   - Compares a perceptual hash or pixel diff against the previous frame every ~150–200 ms.
   - Skips OCR and translation when on-screen text has not changed (saving ~90% compute).
3. **Specialized Local OCR:**
   - Supports both horizontal and vertical text (essential for Japanese).
   - Extracts recognized strings along with their exact bounding boxes.
4. **Cache + Translation & Morphological Analysis (NLP):**
   - Checks a local in-memory/SQLite cache first (< 1 ms latency for repeated menus or dialogue).
   - Translates full sentences and optionally breaks down individual words, readings (furigana/romanization), and definitions.
5. **Transparent Click-Through Overlay:**
   - Borderless, *Always on Top* window using `WS_EX_TRANSPARENT` on Windows so mouse clicks pass straight through to the game without stealing focus.

---

## 3. Recommended Tech Stack

| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| **App & Overlay UI** | **Tauri (Rust + React/TypeScript)** or **PySide6 (Prototype)** | Tauri keeps RAM usage minimal and provides direct Rust access to Windows APIs for screen capture and click-through windows. |
| **Inference Engine** | **ONNX Runtime + DirectML** | Hardware-accelerated GPU inference on Windows across AMD, NVIDIA, and Intel GPUs without requiring CUDA. |
| **OCR Models** | **PaddleOCR** / **MangaOCR** | PaddleOCR is fast and multilingual (JP/KR/ZH); MangaOCR excels at stylized fonts common in Japanese games. |
| **Translation & NLP** | **NLLB-200 / lightweight local LLM** + **SudachiPy / MeCab / Kiwi** | Natural sentence translation paired with offline dictionaries (JMdict, Kengdic) for word-by-word lookups. |
| **Local Database** | **SQLite** | Stores translation cache, dialogue history, and personal vocabulary lists with no server required. |

---

## 4. User Experience (UX)

The interface hides technical complexity behind **3 intuitive modes**:

- **Subtitle Box Mode:** Draw a rectangle once over the game's dialogue box. The app monitors that region and renders translations in a clean, customizable subtitle bar.
- **Magnifier / Cursor Mode:** Hold a hotkey (e.g., `Alt`) to read the area around the cursor and show a floating tooltip—ideal for inventories, items, and skill descriptions.
- **Freeze & Explore Mode:** Press a global shortcut (e.g., `Ctrl + Shift + Space`) to pause click-through, hover over individual words to inspect grammar/readings, and save vocabulary for later study.

---

## 5. Roadmap

### Phase 1: MVP — Capture, OCR & Overlay (Weeks 1–2)
- [ ] Build a transparent floating window (*Always on Top* + *Click-Through*) with a global hotkey to toggle edit/game mode.
- [ ] Implement an on-screen visual region selector.
- [ ] Connect region capture to **PaddleOCR** (via ONNX Runtime) and display detected text on the overlay.

### Phase 2: Smooth Translation & Performance (Weeks 3–4)
- [ ] Implement the **Change Detector** to avoid reprocessing static frames.
- [ ] Integrate the translation engine (local or configurable API) backed by an **SQLite** cache.
- [ ] Add overlay customization controls (opacity, font size, toggle original text + translation).

### Phase 3: Word-by-Word Immersion (Weeks 5–6)
- [ ] Integrate local tokenizers (MeCab/SudachiPy for Japanese, Kiwi for Korean) and offline dictionaries.
- [ ] Build **Magnifier / Cursor Mode**.
- [ ] Build **Freeze & Explore Mode** for interactive word lookup and vocabulary saving.

### Phase 4: Audio & Packaging (Weeks 7+)
- [ ] Capture system audio (*WASAPI Loopback*) and transcribe/translate unsubtitled dialogue with **Whisper**.
- [ ] Create a lightweight installer with on-demand language model downloads.
