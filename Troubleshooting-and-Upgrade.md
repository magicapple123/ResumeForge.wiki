# Troubleshooting and upgrade

English · [简体中文](Troubleshooting-and-Upgrade.zh-CN)

Version: 2.3.0 · [Main repository](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> This Wiki is updated for 2.3.0; field-level details follow the main repository README, `docs/` and the user guide.

Startup failures, backups, updates and rollback. Use the **Pages** tree on the right to jump between sections.

---

## Contents

- Troubleshooting a failed startup
- The model will not connect
- Upgrading to a new version
- From 1.x to 2.0: full-package archive + a fresh database
- Data backup and recovery
- Migration and rollback
- Complete uninstall
- Which files to keep
- Related documents

---

## Troubleshooting a failed startup

### Step 1: capture the full output

On startup failure the window does **not** close by itself (`start.cmd` pauses before exiting), so you can read the message. If it flashes by, run the launcher manually:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-ResumeForge.ps1
```

### Step 2: read the last lines of the log

| File | Corresponds to |
| --- | --- |
| `runtime/backend.stderr.log` | Back-end startup failure |
| `runtime/frontend.stderr.log` | Front-end startup failure |

The console prints the tail directly. Logs and temporary process records live in `runtime/` (not committed to Git).

### Step 3: act on the message

| Message | Cause | What to do |
| --- | --- | --- |
| Dependency install failed | Network (PyPI / pnpm registry slow or timing out); pip errors are now classified by reason | Follow the one action shown; see [FAQ](FAQ) → Dependency installation failures |
| "Incomplete package; the back end cannot start" | Extracted files are incomplete | Re-download the full archive and verify its `.sha256` |
| Missing `pnpm-lock.yaml` | The launcher was not started from the project root, or an old npm-era archive is in use | Double-click `start.cmd` from the root; use `corepack pnpm install --frozen-lockfile` (pnpm 12.21.0) |
| Port already in use | Another program or a leftover process | The launcher clears its own recorded process; otherwise choose another port |
| Python 3.14 error | No cp314 wheels | Use 3.11–3.13; the launcher prepares a supported version |
| macOS "Developer cannot be verified" | Installers and scripts are unsigned | Right-click → Open, or `xattr -dr com.apple.quarantine <path>` |
| macOS double-click does nothing | The unzip tool dropped the executable bit | Run `bash start.command` |

> Linux AppImage: if a missing tray icon used to leave the app on "Startup failed", that is fixed in 2.2.1 — the app now falls back to another icon or skips the tray, and the window and back end start normally.

### Ports

The one-click launcher uses back-end port **8005** by default (the built front end is served same-origin, so Node is not needed at runtime); manual development uses back end `8000` and front end `5173` — **`5173` is only for dev mode**.

```text
Windows：start.cmd -BackendPort 8010 -FrontendPort 5174 -NoBrowser
macOS：  bash start.command --backend-port 8010 --no-browser
```

Parameters are **space-separated** (`-BackendPort=8010` is not recognised). The launcher fixes the front-end proxy to the back end of that run and ends only processes it recorded and verified (PID, start time and command line all match). **Do not start two instances on the same port.**

---

## The model will not connect

The full decision chain is in [AI troubleshooting](https://github.com/magicapple123/ResumeForge/blob/main/docs/ai-troubleshooting.md). The most frequent cases:

### "Test connection" fails

1. **Address:** a remote endpoint must use **HTTPS**; HTTP is allowed only for loopback addresses such as `http://localhost:11434`;
2. **Protocol:** choose the right API protocol — OpenAI-compatible (Chat Completions) vs Anthropic native (Messages) vs OpenAI Responses (experimental);
3. **Key:** if you changed `Base URL`, enter the API key again (the old value may be a masked placeholder);
4. **Local services without authentication** (Ollama / LM Studio) can leave the key empty;
5. **3xx response:** the message now tells you the redirect target and asks you to set `Base URL` to the final address, or points out a missing / extra `/v1`.

### Timeouts

Increase the timeout in Settings, check whether your company network needs a proxy, and note that a local model loading for the first time is slow. Settings offers three outbound modes, a two-route test and a certificate-store switch; configuration, system and registry proxies are now interpreted through one consistent path.

### Empty output / missing body

Reasoning models count thinking tokens against the output budget, so a tight budget can leave the body empty. Tick **Unlimited** for max output tokens, or set a larger number. **"Unlimited" is not truly unlimited** — `max_tokens` is simply omitted and the provider's own default may be smaller than a value you could set.

### Image recognition does not work

Image attachments use the OpenAI Chat Completions `image_url` format. Whether images are understood depends on the model and provider — check multimodal support in the provider's docs first. For scans without a text layer, configure the **recognition engine** instead (Auto / OCR only / Vision only).

### JSON parsing fails / generated content is too thin

These are prompt-level tuning topics; see [Prompt tuning](https://github.com/magicapple123/ResumeForge/blob/main/docs/prompt-tuning.md).

---

## Upgrading to a new version

### What counts as a safe upgrade

One principle: **program files and data are separate.**

| | Location | On upgrade |
| --- | --- | --- |
| **Program files** | Install directory / repository directory | Replaced |
| **Data** | Data directory (main database `resume_forge.db`) | **Untouched** |
| **Configuration** | `backend/.env` | **Untouched** |

Get new code in, install its dependencies, and leave `data/` and `.env` where they are. The data directory is Git-ignored, so a normal `git pull --ff-only` does not overwrite it. Silent installs now wait for the application to really exit (up to 60 seconds) before removing the old version; if the port is still held or the process cannot be confirmed stopped, the install is blocked instead of overwriting running files.

### One-click update

In the project root, double-click `update.cmd` (Windows) / `update.command` (macOS), or run `bash update.sh` (Linux). This applies to portable and source builds — installer builds have no project directory and use the in-app update window below.

| Install form | Script behaviour |
| --- | --- |
| Git clone | `git pull --ff-only`, then sync back-end and front-end dependencies (pnpm 12.21.0) |
| Archive / portable build | Download the latest source archive and replace program files |

Neither case touches `data/`, `.env`, `runtime/`, `backend/.venv/` or `frontend/node_modules/`.

**See what it would do without changing files:**

```powershell
powershell -File scripts\Update-ResumeForge.ps1 -DryRun        # Windows
bash scripts/macos/update.sh --dry-run                          # macOS
```

Windows-only: `powershell -File scripts\Update-ResumeForge.ps1 -SkipDependencies` pulls code without installing dependencies.

### In-app update (Windows desktop)

The update prompt at startup, **Settings → Updates & help → Check for updates**, and **About** all open the same **in-app update window**:

- About 1.5 seconds after startup, one check runs. A prompt appears **only if a newer version really exists** and you have not chosen "Later" or "Skip this version". It shows current and latest version, package size, release notes (3 lines, expandable) and download progress. Release notes follow the interface language and render inline code, links and formatted link text inside bold, with Markdown symbols in code shown literally.
- Three exits: **Later** (quiet for 24 hours), **Skip this version** (never prompt for that release again), and **Hide** while downloading (closes the window, download continues in the background — reopen it from Settings → View update progress).
- Download, SHA-256 verification and restart-and-install feedback all happen inside the window. Only after the checksum matches does **Restart and install** appear. If you hide a download and want it back, use the Settings entry.
- **Desktop builds no longer use the in-page zip overwrite.** The desktop app hands the update to its native shell, which selects `ResumeForge-Setup-<version>.exe`; portable builds select `-windows.zip`. The page-level entry keeps the "update available" notice with a **Go to update** button. On non-Windows platforms the main button is **Download package**, and "Restart and install" never appears.
- Installs restart the app automatically, with one historical exception: **the upgrade from an older version into 2.2.0 did not auto-restart** — open the app once manually if that is your starting point. If an install fails, the next launch says "the update did not install" and offers manual download and the log.
- Before a silent install, the app waits up to 60 seconds for itself to exit; the confirmation dialog also says that data lives in the user directory and is not overwritten.
- macOS keeps its manual guidance. **Linux** is a single-file AppImage mounted on a read-only squashfs: download the `x86_64` / `arm64` build and **replace the running file manually** — the app cannot rewrite itself in place.

### Stuck download / proxy environments

In a proxy environment the desktop updater uses Electron's network stack (system proxy / PAC / authenticated proxy), with a total limit of 60 minutes on slow links and two 45-second stall checks. When a stall is detected it says "download is not making progress" instead of a generic failure. Browser and portable update downloads follow the outbound and proxy settings in Settings. A manual **Update now** during an in-flight background check now waits for that check to finish and then runs its own; only one update flow can run at a time, so repeated clicks no longer start parallel downloads. If a download still stops, use the manual download link from the update window and verify its `.sha256`.

### Did the update really happen? Check the version actually running

Do not rely on a "done" message. In 2.3.0, the Windows updater's PowerShell failure was fixed: detached from the desktop process it could exit "successfully" while the installer never ran. The Windows updater writes progress to `runtime/update.log` and the result (in progress / success / failure + reason) to `runtime/update-status.json`; the next UI launch reports the real outcome and points at the log on failure. The macOS `update.sh` prints to the terminal only and has neither file.

If a dependency sync failed because a file was locked (the app was not fully closed, or antivirus held `node_modules`), double-click `stop.cmd` / `stop.command` and run the update again. A failed install now surfaces at the next launch instead of looking like "the app closed and never came back".

### User data snapshot before program files are replaced

Both platforms' updaters snapshot user data into `backend/data/pre-update/<timestamp>/` before replacing program files:

- **Windows:** besides the old `*.db` copies, a full verified zip is produced (database + attachments + fonts + global model configuration), in the same format as "Export all datasets". **A failed snapshot aborts the update.** Cross-major snapshots use a `pre-major-<timestamp>` directory and are never rotation-cleaned.
- **macOS:** only `*.db` (with `-wal` / `-shm` / `-journal`), `*.json` pointers and `datasets/*.db` are copied; there is no full zip or archive verification, and a failed snapshot only warns.

Ordinary snapshots keep the most recent **3**.

### What happens automatically after an upgrade

The back end runs pending migrations on start, creating a consistency backup in the data directory's `backups/` first. **Inline formatting was upgraded to structured rich text:** disk documents no longer contain `{@…}` markers, and a client from before that upgrade will lose inline styles when reading the new text (bold, size, color, links). This migration is **one-way** — save once and the old marker form is gone. Roll back with a full zip backup of the database; do not try to re-assemble the marker strings. The `backups/` directory is **not cleaned automatically** — each file is a complete database copy, so remove older ones yourself once rollback is no longer needed.

### Known exceptions when upgrading from an older version

Check this list before reporting a failed upgrade:

- **1.x → 2.0:** whole-package archive plus a fresh empty database — see the next section;
- **Older version → 2.2.0:** no automatic restart after install; open the app once manually;
- **Inline rich text:** older clients drop inline styles after the one-way upgrade; roll back from a zip backup;
- **Exact preview:** bitmap token widths changed, so the first Exact preview after an upgrade re-renders once;
- **Linux AppImage:** no in-place self-update — replace the running file by hand;
- **Portable / source builds:** `package-lock.json` / `npm ci` no longer apply; use `corepack pnpm install --frozen-lockfile` with `pnpm-lock.yaml`.

---

## From 1.x to 2.0: full-package archive + a fresh database

**Historical migration.** 2.0 did not upgrade a 1.x database in place and did not back-fill any data:

1. **Detect:** a database with business tables but no `app_schema_epoch` table is treated as a pre-2.0 database;
2. **Archive the whole package:** using the same logic as "Export all datasets", write a zip (database snapshot, attachments, fonts and global model configuration) into `legacy-archive/<timestamp>/package/`;
3. **Verify the archive:** the zip must be readable and the active database inside must pass `PRAGMA quick_check`;
4. **Move the old database:** `resume_forge.db` (with `-wal` / `-shm`), `active.json` and `datasets/` move to `files/` under the same archive directory; `user_files/`, `referral_images/` and `fonts/` stay put;
5. **Create an empty database and migrate:** 1.x releases only warned and never moved data; 2.0 starts from a blank Profile library.

**Any failure aborts startup and leaves the original database byte-for-byte unchanged.** The archive directory looks like this (`<data directory>` is `backend/data/`, or `%APPDATA%\ResumeForge\data` / `~/Library/Application Support/ResumeForge/data` for desktop builds):

```text
<data directory>/legacy-archive/<timestamp>/
├─ ARCHIVE-README.txt
├─ package/
└─ files/
   ├─ resume_forge.db
   ├─ datasets/
   └─ active.json (if present)
```

### How to roll back (to 1.0.2)

1. Quit the application;
2. Rename the new 2.x `resume_forge.db` as a safety copy;
3. Move the contents of the archive's `files/` back to their original locations;
4. Start with the **1.0.2** code and dependencies.

The zip in `package/` is a safety copy — **do not delete it**.

### 1.x backup packages are not imported

Importing a 1.x-era backup into 2.0 or later is refused outright, with a pointer to open it in ResumeForge 1.0.2. This is deliberate: the new database is separate, and 1.x data is never moved into it. Packages exported by 2.3.0 itself import normally.

### Keeping both generations

Use **two code copies (double clone)**, each with `RF_DATA_DIR` pointing at a different data directory. Do not keep switching one `backend/data/` back and forth between generations. The archive directory follows `RF_DATA_DIR` (`$RF_DATA_DIR/legacy-archive/`).

> Full steps are in [Upgrade and rollback](https://github.com/magicapple123/ResumeForge/blob/main/docs/upgrading.md).

---

## Data backup and recovery

### Recommended: in-app datasets

**Settings → "Data & storage" → Datasets → Export current dataset** (or **Export all datasets**). The zip holds that Dataset's full database snapshot, attachments, fonts and global model configuration:

- **Format 6** (current) adds fonts to format 5, which carries global model configuration; "Exclude API keys" now strips all credentials (model, ASR and search keys);
- **Import backup as new dataset** only **adds** a Dataset and never changes the current one — switch only after checking it;
- Each package is verified with SHA-256; a bad one is skipped and named, the rest restore normally;
- Versions ≤1.0.2 refuse format 4 and later and ask you to upgrade; 2.x refuses 1.x backup packages;
- Login state is never included.

### Command line

```powershell
cd backend
$env:PYTHONUTF8 = "1"
.venv\Scripts\python.exe scripts\backup_database.py
```

### Multiple datasets

Keep several Datasets on one machine and switch between them — for different career directions, or to separate personal data from a demo setup.

### Restore

In-app restore first writes a copy of the current database into the data directory's `backups/`, then performs the restore.

### Whole-directory copy

If you copy the entire data directory rather than a dataset package, copy all of it:

`resume_forge.db` (and `-wal` / `-shm`) · `user_files/` · `referral_images/` · `datasets/` · `backups/` · `fonts/` · `active.json`

**Copying only the main database loses attachments and other Datasets** — attachments and photos live in sibling directories.

---

## Migration and rollback

### How migrations run

2.0 uses a single baseline migration `0001_baseline_v2`, with the schema generation recorded in the one-row `app_schema_epoch` table (`epoch = 2`):

1. Read the epoch first: a missing `app_schema_epoch` with business tables means a pre-2.0 database (archive → verify → move → create → migrate);
2. **`epoch > 2`** → startup is refused (the database came from a newer program);
3. **`epoch == 2`** → revisions decide whether a migration is needed; when user data exists and revisions are pending, a consistency backup is taken in `backups/` first.

> Do not edit the database schema by hand. The published baseline is never rewritten; schema changes are new migrations chained after it.

### Rollback

Every file in the data directory's `backups/` is a complete database copy:

1. Stop the service completely (`stop.cmd` / `stop.command`);
2. Copy the chosen backup over `resume_forge.db` (save the current file first);
3. Restart.

> Going from 2.x back to 1.x does **not** work this way — the schemas are incompatible. Use the archived database with 1.0.2 as described above.

### What not to do

| Do not | Why |
| --- | --- |
| `git clean -fdx` | Deletes the Git-ignored data directory |
| Delete the whole project directory and copy a new one over | Portable builds keep their data inside the project directory |
| Expose the back end to a LAN / public network | No account system or permission model; exposing it publishes the database |

---

## Complete uninstall

### Portable / source build

| Platform | Uninstall | Notes |
| --- | --- | --- |
| Windows | Double-click `uninstall.cmd` | **Removes** `.venv`, `node_modules`, `dist`, `runtime` and caches; **keeps** `backend\data` and `backend\.env`; source and docs stay |
| Windows (including data) | `uninstall.cmd -Purge` | Also deletes the data directory |
| macOS | Delete the project directory | No `uninstall.command`; nothing was installed system-wide |

Both Windows modes list the paths first and require typing `YES`.

### Installer build

Uninstall through the system on Windows (Apps list) or drag the app to Trash on macOS. The data directory lives outside the install directory (`%APPDATA%\ResumeForge\` / `~/Library/Application Support/ResumeForge/`); delete it manually for a complete cleanup. The data is in its `data/` subdirectory.

### Only stop the service

- Windows portable: `stop.cmd`; macOS portable: `stop.command`;
- Or click **Exit** in the page header;
- In installer builds, closing the window only minimizes to the tray — choose **Quit the app** from the tray / menu bar icon.

All of these end only ResumeForge processes the launcher recorded and verified; other projects are unaffected.

---

## Which files to keep

When upgrading or migrating, these are **yours** and must be kept:

| Path | Contents |
| --- | --- |
| The whole data directory (`backend/data/`, desktop: `%APPDATA%\ResumeForge\data` / `~/Library/Application Support/ResumeForge/data`) | Main database `resume_forge.db`, `user_files/`, `referral_images/`, `datasets/`, `fonts/`, `backups/`, `legacy-archive/` |
| `backend/.env` | Optional server environment variables (no API keys — those are in the database) |
| Files you exported | Dataset packages, delivery packs, offline share packs, Resume exports |

Safe to delete / regenerated: `backend/.venv` · `frontend/node_modules` · `frontend/dist` · `runtime/`.

> Keeping only `resume_forge.db` is not enough — attachments, photos, fonts and other Datasets live in sibling directories.

---

## Related documents

| Document | Use |
| --- | --- |
| [Upgrade and rollback](https://github.com/magicapple123/ResumeForge/blob/main/docs/upgrading.md) | Full upgrade, archive update and rollback procedures |
| [Data and backup formats](https://github.com/magicapple123/ResumeForge/blob/main/docs/operations.md) | Dataset package structure, format numbers and import verification |
| [AI troubleshooting](https://github.com/magicapple123/ResumeForge/blob/main/docs/ai-troubleshooting.md) | Model connection, timeout and odd-output paths |
| [FAQ](FAQ) | Frequent questions |
| [Quick Start](Quick-Start) | Installation, startup, ports and uninstall |
| [Feature Guide](Feature-Guide) | Where each feature lives |

Still stuck? Use the [issue templates](https://github.com/magicapple123/ResumeForge/tree/main/.github/ISSUE_TEMPLATE) and include the version, your system and steps to reproduce.
