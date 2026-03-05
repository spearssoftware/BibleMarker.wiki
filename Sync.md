# Sync (iCloud)

BibleMarker can sync your study data between **macOS** and **iOS** devices using iCloud Documents. This is optional—the app works fully offline on a single device without it.

---

## How it works

BibleMarker uses a **journal-based sync engine**. When you make changes (highlight, add a keyword, write a note, etc.), the app writes a small JSON journal file to a sync folder inside iCloud Drive. When you open the app on another device, it reads those journal files and applies the changes to its local SQLite database.

Key properties:
- The SQLite database is **never** placed in iCloud—only the compact journal change files are synced.
- Sync happens when the app is open; it does not require any background daemon.
- Journal files from both devices are merged, so edits on both sides are preserved.

---

## Setup

1. Ensure **iCloud Drive** is enabled on all devices (macOS: System Settings → Apple ID → iCloud → iCloud Drive; iOS: Settings → [your name] → iCloud → iCloud Drive).
2. Open BibleMarker on your Mac.
3. Go to **Settings → Sync**.
4. Enable iCloud sync and choose (or confirm) the sync folder location inside iCloud Drive.
5. On your iPhone/iPad, open BibleMarker, go to **Settings → Sync**, and enable sync pointing to the same iCloud folder.

The next time both devices are online and the app is open, changes will propagate.

---

## Conflict resolution

Because journal files record discrete changes (not full snapshots), most edits from different devices merge automatically. If the same verse or keyword is modified differently on both devices before they sync, the most-recently-modified value wins.

---

## Troubleshooting

- **Changes not appearing:** Make sure iCloud Drive is not paused and both devices have synced the iCloud folder. Check **Settings → Sync** for status.
- **Sync disabled on iOS:** Check that BibleMarker has permission to access iCloud Drive in iOS Settings → Privacy & Security → iCloud Drive.
- **Large backlog:** If devices have been offline for a long time, allow a few minutes after reconnecting for all journal files to download and apply.

---

## Sync vs. Backup

Sync is not a substitute for backups:
- **Sync** keeps two devices in sync in real-time.
- **Backup** (export/import) gives you a full point-in-time snapshot you can restore from.

Use both for the best protection. See **[Backup and Restore](Backup-and-Restore)** for backup instructions.

---

[← Back to Home](Home)
