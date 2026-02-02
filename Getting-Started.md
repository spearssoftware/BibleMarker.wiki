# Getting Started

This page walks you through installing BibleMarker and doing your first steps: choosing a translation, reading a chapter, and using the toolbar.

---

## Installation

### Desktop app (recommended)

Pre-built apps for **macOS**, **Windows**, and **Linux** are on [GitHub Releases](https://github.com/spearssoftware/BibleMarker/releases). Download the right file for your OS and install as usual.

- **macOS:** If you see *"BibleMarker is damaged and can't be opened"*, the app is not damaged—Gatekeeper is blocking unsigned downloads. **Right-click the app → Open → Open** in the dialog. Or in Terminal: `xattr -cr /Applications/BibleMarker.app` (adjust path if needed).
- **Windows:** SmartScreen may warn for unsigned downloads. Click **More info** → **Run anyway**.

### Web app (no install)

Run BibleMarker in the browser: open [biblemarker.app](https://biblemarker.app), or run it locally with `pnpm install` then `pnpm dev` and open the URL shown in the terminal.

### PWA (install in browser)

Use the app in the browser, then use your browser’s “Install” or “Add to Home Screen” option to install it as a Progressive Web App for quick access.

---

## First run

1. **Open the app** (desktop or web).
2. **Pick a translation** in the navigation bar (e.g. KJV, WEB, NASB). The app works without API keys using the free getBible service.
3. **Choose a book and chapter** from the dropdowns.
4. **Read:** Use the arrow keys or **J** / **K** to move between chapters.

---

## Toolbar (quick access)

The main toolbar gives fast access to:

| Key | Panel | What it does |
|-----|--------|----------------|
| **1** | Annotate | Colors and marking tools for highlighting text |
| **2** | Legend | View and manage your highlight legend |
| **3** | Key Words | Define and manage keywords (auto-highlight across translations) |
| **4** | Study Tools | Observation tools, interpretation/application worksheets, lists |
| **5** | Settings | Bible API, backup, theme, help, about |

You can also open these from the **⋮** (more) menu in the navigation bar.

---

## Next steps

- **[Highlights and Keywords](Highlights-and-Keywords)** — Mark text and set up keywords.
- **[Inductive Study Tools](Inductive-Study-Tools)** — Use observation, interpretation, and application tools.
- **Settings → Help → Getting Started** — Same overview inside the app.

For building from source, see **[Building from Source](Building-from-Source)**.
