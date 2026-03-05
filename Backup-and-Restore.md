# Backup and Restore

Your study data (highlights, keywords, notes, observations, lists, interpretation and application worksheets) is stored **locally** in a SQLite database on your device. This page explains how to back up, restore, and optionally sync that data.

---

## Why back up?

- **Safety** — Recover after a reinstall, new device, or data loss.
- **Portability** — Move your data to another computer.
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

## iCloud Sync (macOS / iOS)

On **macOS and iOS**, BibleMarker can sync your study data between devices using iCloud Documents via a journal-based sync engine. Changes are written as small journal files to a sync folder in iCloud Drive; the other device applies them when it opens the app.

- Enable sync in **Settings → Sync**.
- The SQLite database itself is never placed in iCloud—only the journal change files are synced, keeping the database safe from concurrent cloud writes.
- See **[Sync](Sync)** for setup details and conflict resolution notes.

---

## Where data lives

Data is stored locally in a SQLite file in the app's data directory (`biblemarker.db`). Clearing app data or uninstalling can remove it—hence backups matter.

---

## Best practices

1. **Export a backup** after major study work or periodically (e.g. monthly).
2. **Save backups** to a synced folder (iCloud, Google Drive, etc.) so they're not only on one device.
3. **Keep a few versions** (e.g. last 3–5 backups) in case you need to go back.
4. Before **restoring**, export the current state if you might want it later.

For API keys and self-hosting, see **[API Keys and Configuration](API-Keys-and-Configuration)**.
