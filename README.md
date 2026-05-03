# mini-Gemini

A lightweight kiosk app for Gemini — no browser bloat, just Gemini.

## Why

gemini.google.com gets sluggish when you've accumulated many chats. The PWA accumulates DOM state, memory leaks, and session baggage over time.

mini-Gemini solves this by launching fresh every time — a dedicated, minimal window that only knows about Gemini.

## Features

- **Kiosk mode** — Opens directly to gemini.google.com, no address bar, no tabs
- **Fresh session** — Each launch starts clean, no accumulated state
- **Lightweight** — Tauri v2 (Rust), ~3MB binary, minimal RAM footprint
- **Cross-platform** — Builds for macOS and Windows via GitHub Actions

## Install

### macOS

1. Download the latest `.app` or `.dmg` from [Releases](https://github.com/YOUR_USERNAME/mini-Gemini/releases)
2. Or run from source:
   ```bash
   git clone https://github.com/YOUR_USERNAME/mini-Gemini.git
   cd mini-Gemini
   npm install
   npm run build
   open src-tauri/target/release/bundle/macos/mini-Gemini.app
   ```

### Windows

Download the `.exe` installer from [Releases](https://github.com/YOUR_USERNAME/mini-Gemini/releases).

## Build from Source

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/mini-Gemini.git
cd mini-Gemini

# Install deps
npm install

# Development
npm run dev

# Build
npm run build
```

## Project Structure

```
mini-Gemini/
├── src/                  # Frontend (minimal HTML)
├── src-tauri/            # Rust/Tauri backend
│   ├── src/main.rs       # Entry point
│   ├── src/lib.rs        # Tauri builder config
│   ├── Cargo.toml        # Rust dependencies
│   └── tauri.conf.json   # App config (window, URL, etc.)
├── package.json          # npm scripts
└── .github/workflows/    # CI (macOS, Windows, Linux)
```

## Tech

- [Tauri v2](https://tauri.app/) — Lightweight Rust-based desktop framework
- WebView — Loads gemini.google.com directly

## License

MIT