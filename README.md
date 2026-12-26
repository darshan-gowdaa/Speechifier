<div align="center">

<a href="https://speech-to-text-next.vercel.app/">
  <img src="docs/screens/desktop-home.png" alt="Speechifier — offline browser text-to-speech reader landing page" width="100%" />
</a>

# Speechifier

Privacy-first, offline-capable text-to-speech reader that turns PDF, DOCX, Markdown, and plain text files into natural browser speech—zero uploads, zero cloud latency.

<p align="center">
  <a href="https://speech-to-text-next.vercel.app/">
    <img src="https://shieldcn.dev/badge/Live%20App-Open-6366F1.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=6366F1&valueColor=FFFFFF" alt="Live App" />
  </a>
  <a href="https://github.com/darshan-gowdaa/Speechifier/stargazers">
    <img src="https://shieldcn.dev/github/stars/darshan-gowdaa/Speechifier.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=8B5CF6&valueColor=FFFFFF&logo=github&logoColor=C4B5FD" alt="Stars" />
  </a>
  <a href="https://github.com/darshan-gowdaa/Speechifier/network/members">
    <img src="https://shieldcn.dev/github/forks/darshan-gowdaa/Speechifier.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=475569&valueColor=F8FAFC&logo=git&logoColor=CBD5E1" alt="Forks" />
  </a>
  <a href="package.json">
    <img src="https://shieldcn.dev/badge/Next.js-16.3-111827.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=334155&valueColor=F8FAFC&logo=nextdotjs&logoColor=FFFFFF" alt="Next.js 16.3" />
  </a>
  <a href="package.json">
    <img src="https://shieldcn.dev/badge/React-19.2-3B82F6.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=3B82F6&valueColor=FFFFFF&logo=react&logoColor=DBEAFE" alt="React 19.2" />
  </a>
  <a href="package.json">
    <img src="https://shieldcn.dev/badge/TypeScript-5-3178C6.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=3178C6&valueColor=FFFFFF&logo=typescript&logoColor=FFFFFF" alt="TypeScript 5" />
  </a>
  <a href="package.json">
    <img src="https://shieldcn.dev/badge/Tailwind%20CSS-4-06B6D4.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=06B6D4&valueColor=083344&logo=tailwindcss&logoColor=CFFAFE" alt="Tailwind CSS 4" />
  </a>
  <a href="src/app/sw.ts">
    <img src="https://shieldcn.dev/badge/PWA-Serwist-4F46E5.svg?mode=dark&radius=999&font=geist&split=true&height=28&fontSize=12&labelColor=18181B&labelTextColor=F8FAFC&color=4F46E5&valueColor=FFFFFF" alt="Offline PWA" />
  </a>
</p>

**[Open Live App](https://speech-to-text-next.vercel.app/)** · **[Run Locally](#getting-started)**

<sub>[Why Speechifier](#why-speechifier) · [Features](#key-features) · [Screenshots](#screenshots) · [How It Works](#how-it-works) · [Tech Stack](#tech-stack) · [Structure](#project-structure) · [Getting Started](#getting-started) · [Notes](#browser--offline-notes)</sub>

</div>

---

> [!NOTE]
> Everything runs inside your browser. Uploaded PDF, DOCX, Markdown, and TXT files (up to 50 MB) are parsed locally with `pdf.js` (same-origin Web Worker) and `mammoth.js`, then spoken using the native Web Speech API (`SpeechSynthesis`). No document bytes leave your device.

## Why Speechifier

| Capability | Speechifier | Cloud TTS Services | Built-in Browser Read Aloud |
| --- | --- | --- | --- |
| Document privacy | 100% client-side; zero uploads | Files sent to remote servers | Usually web pages only |
| Supported inputs | PDF, DOCX, MD, TXT (up to 50 MB) + pasted text | Varies; often paywalled | Current tab / selection |
| PDF canvas & word sync | Bounding-box overlays with click-to-seek | Rarely included | No PDF bounding-box sync |
| Long-read stability | 35-word prosody-aware chunking + Wake Lock | Server-streamed | Can stall on long text |
| Offline usage | Installable Serwist PWA (`src/app/sw.ts`) | Requires internet | Partial / OS-dependent |
| Cost & accounts | Free, no account required | Usage caps / subscriptions | Free |

## Key Features

- **100% On-Device Parsing** — Extracts PDF, DOCX, Markdown, and plain text locally using same-origin workers (`public/pdf.worker.min.mjs`) and `mammoth.js`.
- **Upload or Paste** — Drag-and-drop directly onto the viewport, browse files up to 50 MB, or paste raw text into the modal.
- **Simple Player Mode** — Minimal dark glass card featuring a live 5-strand `<canvas>` audio visualizer, scaled current-word display, progress scrubbing, speed (`0.5x–2.0x`), pitch (`0.5–2.0`), and system voice picker.
- **Detailed Reader Mode** — Distraction-free paper layout for MD/TXT/DOCX and real rendered PDF pages via `pdfjs-dist` with bounding-box overlays.
- **Word Highlighting & Click-to-Seek** — Warm yellow highlight tracks the spoken word; click any word to jump playback immediately to that offset.
- **Smart Auto-Scroll** — Centers the active word while speaking and pauses smoothly when you scroll manually, surfacing a floating **Resume auto-scroll** pill.
- **Automatic Language Detection** — Stopword heuristic scans the opening 1,000 characters (`en`, `es`, `fr`, `de`, `it`) to select a matching system voice.
- **Background Playback Persistence** — Combines the Screen Wake Lock API with a looping silent audio fallback to keep mobile and background tabs active.
- **Keyboard Shortcuts** — Press `Space` to play/pause inside the reader and `Escape` to return to the player view.
- **Offline PWA Support** — Precaches app assets via `@serwist/next` for standalone install and offline access.

---

## Screenshots

Captured directly from the live deployment at **[speech-to-text-next.vercel.app](https://speech-to-text-next.vercel.app/)**.

### Desktop (1280 x 800)

| Upload & Paste Modal | Simple Player & Visualizer |
| :---: | :---: |
| <img src="docs/screens/desktop-uploader.png" alt="Speechifier desktop upload modal with Upload File and Paste Text tabs" width="100%" /> | <img src="docs/screens/desktop-player.png" alt="Speechifier desktop simple player with active sine-wave visualizer speaking Speechifier" width="100%" /> |
| Drag-and-drop PDF, DOCX, MD, or TXT (up to 50 MB) or paste text | Real-time 5-strand waveform reacting to pitch and rate during playback |

| Detailed Reader (Word Highlight & Sidebar) |
| :---: |
| <img src="docs/screens/desktop-reader.png" alt="Speechifier desktop detailed reader with warm yellow word highlight on Why and right control sidebar" width="100%" /> |
| Paper-style Markdown/text view with active word highlight, zoom (`60%–300%`), speed, pitch, and voice controls |

### Mobile

| <img src="docs/screens/mobile-home.png" alt="Speechifier mobile landing page" width="220" /> | <img src="docs/screens/mobile-uploader.png" alt="Speechifier mobile upload modal" width="220" /> | <img src="docs/screens/mobile-player.png" alt="Speechifier mobile player view" width="220" /> |
| :---: | :---: | :---: |
| **Landing** | **Upload Modal** | **Simple Player** |

---

## How It Works

```mermaid
flowchart LR
  Input["PDF / DOCX / MD / TXT / Paste"] --> Extract["useDocumentExtractor.ts"]
  Extract -->|"pdf.js Web Worker / mammoth / File.text()"| Text["Extracted Text"]
  Text --> TTS["useTTS.ts (SpeechSynthesis)"]
  Text --> Reader["DetailedReader / PDFViewer"]
  TTS -->|"onboundary word events"| Viz["StrandsVisualizer (Canvas)"]
  TTS -->|"charIndex + currentWord"| Reader
```

| Pillar | File | Implementation |
| --- | --- | --- |
| **Document Extraction** | `src/hooks/useDocumentExtractor.ts` | Loads `pdfjs-dist` with same-origin worker `/pdf.worker.min.mjs` (auto-copied in `next.config.ts`) for PDFs, `mammoth.extractRawText()` on `ArrayBuffer` for DOCX, and native `File.text()` for TXT/MD. |
| **Speech Engine** | `src/hooks/useTTS.ts` | Wraps `window.speechSynthesis` with 35-word prosody-aware chunking (splitting at sentence/newline boundaries while keeping exact char offsets), stopword language detection (`en`, `es`, `fr`, `de`, `it`), recursive `speakChunk` chaining, Screen Wake Lock, and a silent base64 WAV `Audio` loop for background persistence. |
| **Audio Visualizer** | `src/components/atoms/Visualizer.tsx` | Drives 5 overlapping envelope-pinched sine waves on `<canvas>` via `requestAnimationFrame`. Each `onboundary` word event spikes amplitude based on pitch and decays inversely with reading rate while scaling the active word. |
| **Reader & PDF Sync** | `src/hooks/useReaderLogic.ts`, `src/hooks/usePDFLogic.ts` | Maps spoken `currentWord` and `charIndex` back to exact DOM spans or PDF word bounding boxes for highlighting, click-to-seek (`speakFromWord`), page tracking, and auto-scrolling. |

---

## Tech Stack

| Layer | Technology | Version (`package.json`) |
| --- | --- | --- |
| **Framework** | Next.js (App Router, `--webpack`) | `16.3.1` |
| **UI Library** | React / React DOM | `19.2.8` |
| **Language** | TypeScript | `^5` |
| **Styling** | Tailwind CSS + PostCSS | `^4` |
| **PDF Parsing & Rendering** | `pdfjs-dist` (local Web Worker) | `^6.2.108` |
| **DOCX Parsing** | `mammoth` | `^1.12.1` |
| **Speech Synthesis** | Web Speech API (`SpeechSynthesis`) | Native browser API |
| **Offline / PWA** | `@serwist/next` & `serwist` | `^9.5.12` |
| **Icons & Fonts** | `@remixicon/react`, `next/font` (`Inter`, `Instrument Serif`) | `^4.9.0` |
| **Linting** | ESLint + `eslint-config-next` | `^9` / `16.3.1` |

---

## Project Structure

```text
Speechifier/
├── docs/screens/                  # Committed desktop & mobile screenshots
├── public/
│   ├── hero-video.mp4             # Ambient hero background video
│   ├── pdf.worker.min.mjs         # Same-origin pdf.js Web Worker
│   └── sw.js                      # Generated Serwist service worker
├── src/
│   ├── app/
│   │   ├── globals.css            # Tailwind v4 utilities & reader/hero styles
│   │   ├── layout.tsx             # Root metadata, viewport & Inter font
│   │   ├── manifest.ts            # PWA web manifest
│   │   ├── page.tsx               # Main app shell (hero, player, reader)
│   │   └── sw.ts                  # Serwist service worker source
│   ├── components/
│   │   ├── atoms/Visualizer.tsx   # 5-strand canvas waveform visualizer
│   │   ├── molecules/             # HeroBanner, HeroVideo, SiteHeader
│   │   └── organisms/             # HomeUploader, PlayerCard, DetailedReader, PDFViewer, ReaderSidebar
│   └── hooks/                     # useHomeLogic, useDocumentExtractor, useTTS, useReaderLogic, usePDFLogic
├── next.config.ts                 # Copies pdf.worker.min.mjs & configures Serwist
├── package.json
└── vercel.json                    # COOP/COEP security headers
```

---

## Getting Started

Install dependencies:

```bash
git clone https://github.com/darshan-gowdaa/Speechifier.git
cd Speechifier
npm ci
```

Run the development server (uses `next dev --webpack`):

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in Chrome, Edge, or Safari.

### Available Scripts

| Command | Action |
| --- | --- |
| `npm run dev` | Starts Next.js dev server with webpack (`Serwist` SW disabled in dev) |
| `npm run build` | Builds production bundle and compiles `public/sw.js` |
| `npm start` | Serves the production build |
| `npm run lint` | Runs ESLint across the project |

---

## Browser & Offline Notes

- **Voice availability:** Voices come from your OS and browser via `window.speechSynthesis.getVoices()`. Chrome, Edge, and Safari provide the broadest voice selection and `onboundary` word-tracking support.
- **Same-origin worker:** `next.config.ts` copies `pdfjs-dist/build/pdf.worker.min.mjs` into `public/` automatically when absent so PDF parsing works without CDN requests.
- **Isolation headers:** `vercel.json` sets `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`.
- **Service worker:** Disabled during `npm run dev` and enabled in production builds (`npm run build`).
- **License:** No `LICENSE` file is currently committed to this repository; contact [@darshan-gowdaa](https://github.com/darshan-gowdaa) before redistributing.

---

<div align="center">
  <sub>Built and maintained by <a href="https://github.com/darshan-gowdaa">Darshan Gowda G S</a> · <a href="https://www.darshan-gowdaa.tech/">darshan-gowdaa.tech</a></sub>
</div>
