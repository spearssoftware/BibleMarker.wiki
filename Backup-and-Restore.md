# Backup and Restore

Your study data (highlights, keywords, notes, observations, lists, interpretation and application worksheets) is stored **locally** in the app (IndexedDB). This page explains how to back up and restore that data.

---

## Why back up?

- **Safety** — Recover after a browser clear, new device, or reinstall.
- **Portability** — Move your data to another computer or browser.
- **Sync** — Save backup files to a folder that syncs (e.g. iCloud Drive, Google Drive, Dropbox) so you have copies elsewhere.

---

## Export backup (full data)

1. Open **Settings** (toolbar **5**).
2. Go to the **Data** (or Backup) section.
3. Click **Export backup** (or equivalent).
4. Choose where to save the file. The app will offer a default name (e.g. `biblemarker-backup-YYYY-MM-DD.json`).

The exported file is a **JSON** snapshot of your database: studies, keywords, annotations, notes, observations, interpretation/application content, lists, and app-related settings that are stored in the DB. Keep this file safe; you can restore from it later.

---

## Restore from backup

1. Open **Settings → Data**.
2. Click **Restore** (or **Import backup**).
3. Select your previously exported `.json` backup file.
4. Confirm. The app will replace current data with the backup contents (or merge, depending on the option you choose—follow the in-app prompts).

**Warning:** Restoring typically **overwrites** existing data. If you want to keep the current state, export a backup first before restoring an older one.

---

## Auto-backup (if enabled)

BibleMarker can create **automatic backups** on a schedule:

- Configure in **Settings → Data** (or Backup): enable auto-backup, set interval (e.g. daily/weekly) and **retention** (how many backups to keep).
- Backups are saved to a location you choose (e.g. a folder that syncs to the cloud).

Check the in-app Settings for the exact options in your version.

---

## Study export (readable notes)

Besides the full JSON backup, you can **export study notes** as a formatted document (e.g. Markdown). This is intended for reading or printing—observations, interpretation, application, and related notes—not for restoring back into the app. Use **Export backup** when you need a restorable copy.

---

## Where data lives

- **Web / PWA:** In the browser’s IndexedDB (per origin). Clearing site data or uninstalling the PWA can remove it—hence backups matter.
- **Desktop (Tauri):** Same logical structure (IndexedDB), but the app may store it in an app-specific directory; see the app or **[Building from-Source](Building-from-Source)** docs for details.

---

## Best practices

1. **Export a backup** after major study work or periodically (e.g. monthly).
2. **Save backups** to a synced folder (iCloud, Google Drive, etc.) so they’re not only on one device.
3. **Keep a few versions** (e.g. last 3–5 backups) in case you need to go back.
4. Before **restoring**, export the current state if you might want it later.

For API keys and self-hosting, see **[API Keys and Configuration](API-Keys-and-Configuration)**.
