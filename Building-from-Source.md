# Building from Source

This page describes how to clone, build, and run BibleMarker from source—either the **web app** or the **desktop app** (Tauri).

---

## Prerequisites

- **Node.js** (LTS recommended)
- **pnpm** — Enable with:  
  `corepack enable` then `corepack prepare pnpm@latest --activate`
- **Desktop only:** **Rust** ([rustup](https://rustup.rs)) and platform dev tools:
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

## Web app

- **Development:**  
  `pnpm dev`  
  Open the URL shown in the terminal (e.g. http://localhost:5173).

- **Production build:**  
  `pnpm build`  
  Output is in `dist/`. Serve with any static host or `pnpm preview` to test.

---

## Desktop app (Tauri)

- **Development (with hot reload):**  
  `pnpm tauri:dev`

- **Production build:**  
  `pnpm tauri:build`  
  Installers and binaries are under `src-tauri/target/release/bundle/` (e.g. `.app` on macOS, `.exe` on Windows).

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
