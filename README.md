# AI Assistant (Gemini API + Screen Share Privacy)

A lightweight, always-on-top **Electron desktop AI assistant** powered by the **Google Gemini API** (`@google/generative-ai`), featuring **Windows screen-share privacy**, **voice input & audio transcription**, **bilingual (Hindi & English) responses**, and **global keyboard shortcuts**.

---

## Features

- **Google Gemini Integration**: Chat with Gemini models with automatic fallback across supported models (`gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-flash-lite-latest`).
- **Screen Share Privacy (Windows)**: Uses `user32.dll` (`SetWindowDisplayAffinity` via `koffi`) so the assistant window stays hidden from screen sharing and screen capture tools while remaining visible on your monitor.
- **Voice Input & Transcription**: Record audio directly from a selectable microphone and transcribe speech (Hindi & English) using Gemini's audio understanding.
- **Always-on-Top Floating UI**: Frameless dark-themed window hidden from the Windows taskbar (`skipTaskbar: true`) with system tray controls.
- **Quick Window Positioning**: Snap the assistant to the **Left**, **Right**, or **Center** of your screen via titlebar buttons, tray menu, or hotkeys.
- **Windows Dual-Stack Network Fix**: Forces IPv4-first DNS resolution (`dns.setDefaultResultOrder('ipv4first')`) in Node.js to avoid `fetch failed` errors on Windows.

---

## Tech Stack

- **Desktop Framework**: [Electron](https://www.electronjs.org/) (`^28.0.0`)
- **AI SDK**: [`@google/generative-ai`](https://www.npmjs.com/package/@google/generative-ai) (`^0.24.1`)
- **Native FFI (Screen Privacy)**: [`koffi`](https://koffi.dev/) (`^3.0.2`)
- **Environment Config**: [`dotenv`](https://www.npmjs.com/package/dotenv) (`^17.4.2`)

---

## Setup & Installation

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

### 2. Clone & Install
```bash
git clone https://github.com/GautamSinghChauhan/ai-assistant-.git
cd ai-assistant-
npm install
```

### 3. Configure Environment Variables
Create a `.env` file in the project root and add your Gemini API key:
```env
GEMINI_API_KEY=your_gemini_api_key_here
```

> **Note:** `.env` is listed in `.gitignore` and will not be committed to Git.

### 4. Run the App
```bash
npm start
```
Or for dev mode:
```bash
npm run dev
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + H` | Show / Hide the assistant window |
| `Ctrl + Shift + Space` | Focus window & trigger voice recording |
| `Ctrl + Shift + Left` | Move window to the left |
| `Ctrl + Shift + Right` | Move window to the right |
| `Ctrl + Shift + Down` | Move window to the center |
| `Enter` | Send message |
| `Shift + Enter` | Insert new line |

*(On macOS, `Ctrl` maps to `Cmd` via `CommandOrControl`.)*

---

## Project Structure

```text
├── src/
│   ├── main.js        # Electron main process, tray, shortcuts, Gemini API & screen privacy
│   ├── preload.js     # Context bridge exposing safe IPC APIs to renderer
│   └── index.html     # Floating chat UI, model selector, mic controls & markdown formatting
├── package.json       # Project metadata, scripts & dependencies
├── .gitignore         # Ignored files (.env, node_modules, build artifacts)
└── README.md          # Project documentation
```

---

## License

This project is licensed under the **MIT License** (see `package.json`).
