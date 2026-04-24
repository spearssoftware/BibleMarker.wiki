# Wiki source files for BibleMarker GitHub Wiki

These Markdown files are meant to be **copied into your GitHub wiki**. GitHub wikis are a separate git repo (e.g. `https://github.com/spearssoftware/BibleMarker.wiki.git`).

## How to add these to the GitHub wiki

**Important:** The wiki repo (`BibleMarker.wiki`) does **not** exist until you create it. GitHub creates it when you add the first wiki page. So either create the first page in the UI (Option 2 below), or: repo → **Wiki** → **New Page** → create a dummy page (e.g. "Home" with "Coming soon") → save. Then the wiki repo exists and you can clone it.

---

### Option 1: Clone the wiki repo and copy files

1. **Enable the wiki**: Repo → **Settings** → **Features** → check **Wikis**.
2. **Create the wiki** (so the repo exists): Repo → **Wiki** → **New Page** → create a page (e.g. **Home** with any content) → **Save**. Now `BibleMarker.wiki` exists.
3. **Clone the wiki repo** (HTTPS or SSH):
   ```bash
   # HTTPS
   git clone https://github.com/spearssoftware/BibleMarker.wiki.git

   # Or SSH (if you use SSH keys with GitHub)
   git clone git@github.com:spearssoftware/BibleMarker.wiki.git

   cd BibleMarker.wiki
   ```
4. **Copy the wiki pages** from this `wiki/` folder into the cloned wiki repo:
   - `Home.md` → wiki **Home** (main page)
   - `Getting-Started.md` → **Getting-Started**
   - `Highlights-and-Keywords.md` → **Highlights-and-Keywords**
   - `Inductive-Study-Tools.md` → **Inductive-Study-Tools**
   - `Gnosis-and-Reference.md` → **Gnosis-and-Reference**
   - `Backup-and-Restore.md` → **Backup-and-Restore**
   - `Keyboard-Shortcuts.md` → **Keyboard-Shortcuts**
   - `API-Keys-and-Configuration.md` → **API-Keys-and-Configuration**
   - `Building-from-Source.md` → **Building-from-Source**
5. **Commit and push:**
   ```bash
   git add .
   git commit -m "Add wiki pages from repo wiki folder"
   git push origin main
   ```
   (Use `master` if your wiki default branch is `master`.)

### Option 2: Create pages in the GitHub UI

1. On GitHub, open your repo → **Wiki** → **New Page**.
2. For each page (e.g. **Getting-Started**), create a page with that title and paste the contents of the matching `.md` file from this folder.
3. **Home** is special: create a page named **Home** and paste `Home.md` so it becomes the wiki front page.

### Option 3: Add wiki repo as a git remote and sync

From your main BibleMarker repo you can add the wiki as a remote and push this folder:

```bash
git remote add wiki https://github.com/spearssoftware/BibleMarker.wiki.git
# Or with SSH: git remote add wiki git@github.com:spearssoftware/BibleMarker.wiki.git
git subtree push --prefix=wiki wiki main
```

(You may need to adapt if the wiki repo is empty or uses a different branch; see [GitHub Wiki docs](https://docs.github.com/en/communities/documenting-your-project-with-wikis).)

---

## File → Wiki page mapping

| File in `wiki/`           | Wiki page name (URL)        |
|---------------------------|-----------------------------|
| Home.md                   | Home                        |
| Getting-Started.md        | Getting-Started             |
| Highlights-and-Keywords.md| Highlights-and-Keywords     |
| Inductive-Study-Tools.md  | Inductive-Study-Tools       |
| Gnosis-and-Reference.md   | Gnosis-and-Reference        |
| Backup-and-Restore.md     | Backup-and-Restore          |
| Keyboard-Shortcuts.md     | Keyboard-Shortcuts          |
| API-Keys-and-Configuration.md | API-Keys-and-Configuration |
| Building-from-Source.md   | Building-from-Source        |

Internal links in the markdown (e.g. `[Getting Started](Getting-Started)`) match these page names so they work in the GitHub wiki.
