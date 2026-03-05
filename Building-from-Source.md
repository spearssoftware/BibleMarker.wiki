# Building from Source

This page describes how to clone, build, and run BibleMarker from source. BibleMarker is a **desktop app** (Tauri); the frontend is built with Vite and runs inside the desktop shell.

---

## Prerequisites

- **Node.js** (LTS recommended)
- **pnpm** — Enable with:  
  `corepack enable` then `corepack prepare pnpm@latest --activate`
- **Rust** ([rustup](https://rustup.rs)) and platform dev tools:
  - **macOS:** Xcode Command Line Tools (`xcode-select --install`)
  - **Windows/Linux:** See [Tauri prerequisites](https://tauri.app/start/prerequisites)

---

## Clone and install

```bash
git clone https://github.com/spearssoftware/BibleMarker.git
cd BibleMarker
pnpm install
```

---

## Desktop app (Tauri)

- **Development (with hot reload):**
  `pnpm run tauri:dev`
  This starts the Vite dev server and the Tauri window; frontend changes hot-reload.
  **Note:** Always use `pnpm run tauri:dev` (not bare `pnpm tauri dev`), as the script sets required environment variables.

- **Production build:**
  `pnpm run tauri:build`
  Installers and binaries are under `src-tauri/target/release/bundle/` (e.g. `.app` on macOS, `.exe` on Windows).

---

## iOS app (Tauri + Xcode)

iOS builds require macOS with Xcode installed and an Apple Developer account.

- **Development (iOS Simulator):**
  `pnpm run ios:dev`

- **Production build:**
  `pnpm run ios:build`

See [Tauri iOS prerequisites](https://tauri.app/start/prerequisites) for full setup instructions.

---

## Version and scripts

- App version is driven by **package.json** `version`. Use `pnpm version:sync` to sync it across configs if needed.
- **Other scripts:**  
  - `pnpm generate-icons` — Generate app icons  
  - `pnpm lint` — Run ESLint  

---

## Platform-specific guides

- **macOS (opening downloaded app, code signing, notarization):**  
  See **[docs/MAC_APP_GUIDE.md](../docs/MAC_APP_GUIDE.md)** in the repo.
- **Windows (code signing for installers):**  
  See **[docs/WINDOWS_CODE_SIGNING.md](../docs/WINDOWS_CODE_SIGNING.md)**.

---

## Project layout

- `src/` — React app (components, stores, lib, types)
- `src-tauri/` — Tauri (Rust) desktop app and config
- `docs/` — Extra documentation (macOS, Windows, getBible, icons, etc.)

---

[← Back to Home](Home)
