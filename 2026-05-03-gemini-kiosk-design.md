# mini-Gemini — Minimal Full-Screen Gemini Client

## Summary
A lightweight desktop app that loads only `gemini.google.com` in a minimal kiosk window — no address bar, no tabs, no extensions. Launches fresh each time to avoid UI lag from accumulated session data.

## Goals
- Eliminate Gemini PWA lag caused by DOM/memory accumulation over many chats
- Provide a dedicated, distraction-free Gemini interface
- Cross-platform: macOS and Windows
- Tiny binary (~3MB), fast startup, minimal RAM footprint

## Design

### Window Model
- Single window, no tabs, no title bar in traditional sense (just app name)
- Full-screen content area
- Optional: small floating "reset" button (bottom corner) to reload fresh
- Window controls (minimize/close) via standard OS window chrome only

### Visual
- No custom UI — renders Gemini web app exactly as-is
- Transparent to Gemini updates
- Standard OS window decorations (native close/minimize buttons)

### Core Behavior
- On launch: opens `https://gemini.google.com`
- No persistent session between launches (each launch is fresh)
- No address bar — URL is hardcoded
- No navigation (no way to go to other URLs)

### Platform Support
- macOS (primary)
- Windows (same codebase, different binary)

## Tech Stack
- **Tauri** v2 — minimal Rust-based browser wrapper
- Frontend: plain HTML redirect to Gemini (or let Tauri handle URL directly)
- No additional dependencies

## Implementation Phases
1. Scaffold Tauri app with `npm create tauri-app`
2. Configure kiosk/window settings (frameless, fixed URL)
3. Build for macOS
4. Test on macOS, then configure Windows build

## Files
- `src-tauri/src/main.rs` — window configuration
- `src-tauri/tauri.conf.json` — app metadata, window settings
- `src-tauri/Cargo.toml` — dependencies
- No frontend framework needed

## Success Criteria
- App launches in <1s
- Gemini loads and is fully functional
- No UI lag during extended use
- Builds successfully for both macOS and Windows

## Status
✅ COMPLETE (2026-05-03)
- Task 1: Scaffold Tauri v2 project
- Task 2: Configure kiosk window for Gemini
- Task 3: macOS build
- Task 4: Add GitHub Actions build workflow
- Task 5: Verify and test (final)