# API Keys and Configuration

BibleMarker works **without any API keys** using the free **getBible** service. To use more translations (e.g. NASB, ESV, NIV, NKJV), you can add optional API keys. You can also self-host getBible data for full offline control.

---

## Using the app without API keys

- **getBible** is enabled by default and requires no key.
- Many translations are available (KJV, WEB, ASV, Darby, YLT, etc.). Pick a translation from the navigation bar; the app fetches text from the public getBible API.

---

## Optional: Biblia API

**Biblia** gives access to NASB, ESV, NIV, NKJV, and more.

1. Sign up at [biblia.com/api](https://biblia.com/api).
2. Free tier: 5,000 calls/day.
3. In BibleMarker: **Settings → Bible → API Configuration** (or equivalent), then add your Biblia API key.

---

## Optional: ESV API

**ESV API** (Crossway) provides the ESV translation.

1. Register at [api.esv.org](https://api.esv.org).
2. Free tier available.
3. In BibleMarker: **Settings → Bible → API Configuration**, then add your ESV API key.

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
