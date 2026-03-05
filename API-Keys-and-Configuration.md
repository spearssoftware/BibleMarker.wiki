# API Keys and Configuration

BibleMarker supports several Bible text providers. Two work without any API key, so the app is immediately usable out of the box.

---

## Bible providers at a glance

| Provider | Key Required | Notes |
|----------|-------------|-------|
| **getBible** | No | Default; many translations (KJV, WEB, ASV, YLT, Darby, etc.) |
| **BibleGateway** | No | Web scraper; access to many popular translations |
| **Biblia** | Yes | NASB, ESV, NIV, NKJV, and more; 5,000 calls/day free |
| **ESV API** | Yes | ESV (Crossway); free tier available |
| **SWORD modules** | No | Local Z-Text files on device; fully offline |

---

## No-key providers

### getBible

- **getBible** is enabled by default.
- Pick a translation from the navigation bar; the app fetches from the public getBible API.
- Previously fetched chapters are cached locally for offline reading.

### BibleGateway

- Enabled alongside or instead of getBible—no registration required.
- Uses a web scraper to retrieve text; requires an internet connection per fetch (no separate API key or account).

---

## Optional: Biblia API

**Biblia** gives access to NASB, ESV, NIV, NKJV, and more.

1. Sign up at [biblia.com/api](https://biblia.com/api).
2. Free tier: 5,000 calls/day.
3. In BibleMarker: **Settings → Bible → API Configuration**, then add your Biblia API key.

---

## Optional: ESV API

**ESV API** (Crossway) provides the ESV translation.

1. Register at [api.esv.org](https://api.esv.org).
2. Free tier available.
3. In BibleMarker: **Settings → Bible → API Configuration**, then add your ESV API key.

---

## SWORD modules (local)

SWORD is a local, fully offline option. You provide Z-Text format Bible module files (from the SWORD project or compatible tools) and the app reads them directly—no network calls or API key needed. Configure the module path in **Settings → Bible**.

---

## Self-hosting getBible (advanced)

For full control, privacy, or offline use, you can **self-host** getBible Bible data and point the app at your own server.

- The getBible project is open source (GPL-3.0). Data can be served from the [getBible v2](https://github.com/getbible/v2) repository.
- Options include:
  - **Static file server** — Serve the JSON files with any HTTP server (e.g. Python `http.server`, Node `http-server`, nginx) with CORS enabled.
  - **Custom backend** — Build a small server that implements the same URL structure as getBible.
  - **Docker** — Run nginx (or similar) in a container serving the v2 data.

Detailed steps, URL patterns, and CORS notes are in the repo: **[docs/GETBIBLE_SELF_HOSTING.md](../docs/GETBIBLE_SELF_HOSTING.md)**. After your server is running, configure the app (e.g. in settings or environment) to use your base URL instead of the public getBible API.

---

## Where to set keys and URLs

- **Inside the app:** **Settings → Bible** (or **API Configuration**). Enter provider (Biblia, ESV, getBible) and key or base URL as prompted.
- **Self-hosted getBible:** Use the same settings area to set the getBible base URL when you run your own instance.

---

[← Back to Home](Home)
