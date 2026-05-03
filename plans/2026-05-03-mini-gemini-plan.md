# mini-Gemini Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A lightweight Tauri v2 kiosk app that loads only gemini.google.com full-screen with no browser chrome.

**Architecture:** Single-window Tauri app with WebView loading Gemini. Window opens directly to the hardcoded URL with no address bar, tabs, or navigation controls. Each launch starts fresh.

**Tech Stack:** Tauri v2, Rust, npm

---

## File Structure

```
mini-Gemini/
├── src-tauri/
│   ├── src/main.rs          ← window config (kiosk, size, URL)
│   ├── Cargo.toml           ← tauri dependency
│   └── tauri.conf.json      ← app name, identifier, devtools, build
├── package.json             ← npm scripts
├── src/                    ← minimal frontend (redirect or empty)
├── index.html              ← entry point
└── plans/                  ← this plan
```

---

## Task 1: Scaffold Tauri v2 Project

**Files:**
- Create: `package.json`
- Create: `src-tauri/Cargo.toml`
- Create: `src-tauri/tauri.conf.json`
- Create: `src-tauri/src/main.rs`
- Create: `src/index.html`
- Create: `src/main.js` (optional, can inline)

- [ ] **Step 1: Create package.json**

```json
{
  "name": "mini-gemini",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "tauri dev",
    "build": "tauri build",
    "tauri": "tauri"
  },
  "devDependencies": {
    "@tauri-apps/cli": "^2.0.0"
  }
}
```

- [ ] **Step 2: Install Tauri CLI**

Run: `npm install`
Run: `npm install -D @tauri-apps/cli@^2.0.0`

- [ ] **Step 3: Initialize Tauri**

Run: `npx tauri init --app-name "mini-Gemini" --window-title "mini-Gemini" --dev-url "https://gemini.google.com" --frontend-dist "../src" --ci`

This creates src-tauri/ with Cargo.toml, tauri.conf.json, main.rs.

- [ ] **Step 4: Verify scaffold**

Run: `npx tauri info`
Expected: Shows Tauri v2 and Rust versions

- [ ] **Step 5: Commit**

```bash
git init && git add -A && git commit -m "feat: scaffold Tauri v2 project"
```

---

## Task 2: Configure Kiosk Window

**Files:**
- Modify: `src-tauri/tauri.conf.json`
- Modify: `src-tauri/src/main.rs`

- [ ] **Step 1: Update tauri.conf.json for kiosk**

Read `src-tauri/tauri.conf.json` first, then modify:

```json
{
  "productName": "mini-Gemini",
  "identifier": "com.mini.gemini",
  "build": {
    "devtools": true
  },
  "app": {
    "windows": [
      {
        "title": "mini-Gemini",
        "width": 1200,
        "height": 800,
        "resizable": true,
        "fullscreen": false,
        "decorations": true,
        "transparent": false,
        "url": "https://gemini.google.com"
      }
    ]
  }
}
```

- [ ] **Step 2: Update main.rs to enforce kiosk behavior**

Read `src-tauri/src/main.rs` first, then replace content:

```rust
fn main() {
    tauri::Builder::default()
        .setup(|_app| {
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

- [ ] **Step 3: Test dev mode**

Run: `npm run dev`
Expected: Window opens to gemini.google.com with standard OS decorations (close/minimize buttons). No address bar visible.

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "feat: configure kiosk window for Gemini"
```

---

## Task 3: Build for macOS

**Files:**
- Modify: `src-tauri/tauri.conf.json` (if needed)

- [ ] **Step 1: Build release binary**

Run: `npm run build`
Expected: Creates `.app` bundle in `src-tauri/target/release/bundle/macos/`

- [ ] **Step 2: Verify .app exists**

Run: `ls src-tauri/target/release/bundle/macos/`
Expected: `mini-Gemini.app`

- [ ] **Step 3: Test the app**

Double-click `.app` or run: `open src-tauri/target/release/bundle/macos/mini-Gemini.app`
Expected: Gemini loads full-screen-ish window with standard controls

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "feat: macOS build"
```

---

## Task 4: Build for Windows (from macOS via交叉编译或 CI)

**Files:**
- Modify: `src-tauri/tauri.conf.json` (if needed)

> Note: If building on macOS for Windows, install `cross` and configure Cargo.toml for Windows target. Alternatively, push to GitHub and use GitHub Actions for Windows builds.

- [ ] **Option A: GitHub Actions (recommended)**

Create `.github/workflows/build.yml`:

```yaml
name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

- [ ] **Option B: Local cross-compilation**

Run: `brew install FiloSottile/musl-cross/musl-cross`
Run: `rustup target add x86_64-unknown-linux-musl`
Modify `Cargo.toml` for Linux target, then build.

- [ ] **Commit**

```bash
git add -A && git commit -m "feat: add Windows build config"
```

---

## Task 5: Verify and Test

- [ ] **Step 1: Verify Gemini loads and is functional**
- [ ] **Step 2: Verify no address bar (kiosk mode)**
- [ ] **Step 3: Verify fresh session on each launch**
- [ ] **Step 4: Final commit**

```bash
git add -A && git commit -m "feat: mini-Gemini v1.0.0"
```

---

## Success Criteria

- [ ] App launches and loads gemini.google.com
- [ ] No address bar or tab bar visible
- [ ] Standard OS window controls (close/minimize) present
- [ ] Builds for macOS (.app)
- [ ] Builds for Windows (.exe via CI)
- [ ] Fresh session on each launch (no accumulated state)
