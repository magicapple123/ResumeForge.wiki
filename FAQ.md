# FAQ

English · [简体中文](FAQ.zh-CN)

Version: 2.3.0 · [Main repository](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> This Wiki is updated for 2.3.0; field-level details follow the main repository README, `docs/` and the user guide.

Use the **Pages** tree on the right to jump between sections; the list below is the full outline.

---

## Contents

- Installation and startup
- macOS
- Dependency installation failures
- Features and usage
- Data and privacy
- Contributing and feedback

---

## Installation and startup

### Which operating systems are supported? Is there a Linux build?

Official support covers **Windows 10/11 (x64)**, **macOS 14+** and **Linux (x86_64 / aarch64, glibc ≥ 2.31 — Ubuntu 22.04+, Debian 12+, Fedora 38+ and similar)**. macOS 13 and earlier are no longer officially supported: the app may still start there, but it is untested and gets no support. Intel Macs run the app and can use **remote** semantic search, but not the local model.

Linux has no one-click installer; use the single-file AppImage, the `-linux.zip` portable archive with `bash start.sh / stop.sh / update.sh`, or run from source. See [Quick Start](Quick-Start).

### Do I need an internet connection?

No. Apart from the **apply desk** (collection and applying) and the **Web form** — the two paths that visit recruiting sites — and generation actions you trigger yourself (including the assistant's web search), everything works offline. A local model such as Ollama / LM Studio keeps generation on your machine too. The optional local semantic model needs a one-off download of roughly 110–126 MB.

### Do I need an API key?

No. Job parsing, Profile parsing, the five match verdicts, version diffing, quality and compliance checks, template rendering and all export formats are **local rules** and work offline. Only generation actions need a model: AI-tailored Resume, JD breakdown, mock interview, Job assistant and interview deep dive.

### Which Jobs are supported? Technical roles only?

Every kind of Job. The sample data deliberately uses marketing operations, and the skill vocabulary covers programming / front end / back end / databases / cloud native as well as office tools, cross-industry professional skills (finance, HR, user operations…), certifications and general abilities — non-technical roles get skill tags too.

### Double-clicking `start.cmd` does nothing / flashes?

On startup failure the window does not close by itself (`start.cmd` pauses before exiting), so read the message and take a screenshot. If it really flashes by, run it manually for the full output:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-ResumeForge.ps1
```

The console prints the last lines of `runtime/backend.stderr.log` or `runtime/frontend.stderr.log` directly.

### What if the port is already in use?

The launcher first ends its **own recorded and verified** old process (PID, start time and command line all match). Only a different program holding the port needs manual action — choose another port:

```bat
start.cmd -BackendPort 8010
start.cmd -BackendPort 8010 -FrontendPort 5174
```

Parameters are **space-separated**; `-BackendPort=8010` is not recognised. Do not start two instances on the same port.

### "Incomplete package; the back end cannot start"?

The extracted files are incomplete (a directory was missed or the archive was truncated). Download the complete archive again and verify it against the matching `.sha256`.

### First launch says the lock file is missing?

The front end uses **pnpm 12.21.0** with `pnpm-lock.yaml`. `npm ci` and `package-lock.json` no longer apply to 2.3.0. Start by double-clicking `start.cmd` **from the project root** — the launcher switches to `frontend/` and installs dependencies automatically:

```powershell
corepack pnpm install --frozen-lockfile
```

If those commands are unavailable, update to the current release. Desktop installers and portable archives need no manual front-end dependency installation at all.

### Is Python 3.14 supported?

Not yet. Locked back-end dependencies have no cp314 wheels, so installation falls back to source compilation and fails. Supported versions are **3.11 – 3.13**; a launcher on a machine with only 3.14 prepares a supported version automatically.

### Which address should I open?

**Portable / source builds** are served same-origin from the back end at **`http://127.0.0.1:8005`**; Node is not needed at runtime. **Desktop installers** open a native window with no address to remember. `5173` is only used in dev mode (`-FrontendMode dev` / `--frontend-mode dev`).

### Where can I see release notes and update history?

[CHANGELOG.md](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) and the [Releases page](https://github.com/magicapple123/ResumeForge/releases). In the Windows desktop app, the startup prompt, **Settings → Updates & help** and **About** open the same in-app update window; release notes follow the interface language. **Success is determined by the version actually running**, not by a "done" message — check it in Settings → About, and see [Troubleshooting and upgrade](Troubleshooting-and-Upgrade) if an install did not take.

### How do I switch between Chinese and English?

The first-launch language follows the system language: Chinese systems get Chinese; other systems (including C locale, Japanese and German) default to English; if you have ever chosen a language yourself, that choice wins. Change it under **Settings → Appearance & language**. Desktop tray menus, tooltips and the close card follow the interface language.

---

## macOS

### "Developer cannot be verified" / double-click does nothing?

Installers and scripts are **unsigned and not notarised**, so macOS blocks them once. This is not a code defect; handle it once, either way:

1. In Finder, **right-click `start.command` (or the app) → Open**, then confirm once more;
2. Or run `xattr -dr com.apple.quarantine <path>` in a terminal.

If a double-click does nothing (some unzip tools drop the executable bit), run `bash start.command` in the project directory. **Do not disable security software or change system security settings.**

### Do I need Python or Homebrew on macOS?

No. Missing Python and Node.js are downloaded as **portable** copies into `runtime/tools/`: nothing is written to `/usr/local`, no administrator password is needed and Homebrew / nvm are untouched. Deleting the project directory is a clean uninstall. The dmg installer assembles a Python runtime online on first launch (a few minutes); daily use afterwards does not need the network.

### How do I stop and uninstall on macOS?

- **Stop:** double-click `stop.command`; on an installed build, quit from the menu bar.
- **Uninstall:** delete the project directory (macOS has no `uninstall.command` and installs nothing system-wide). For the dmg build, drag the app to Trash; user data in `~/Library/Application Support/ResumeForge/data` must be deleted manually for a complete cleanup.

### Security software blocked the download?

First check the build. A **portable archive** (`-windows.zip` / `-macos.zip` / `-linux.zip`) or a `git clone` contains source, scripts and docs — no executable binary — so the archive itself is rarely flagged. An **installer** (`.exe`, `.dmg`, `.AppImage`) is a binary and, being unsigned, is blocked once on first launch: on Windows use **More info → Run anyway**, on macOS right-click the app in Applications and choose **Open**.

What can genuinely be intercepted is the **first launch**, which downloads portable Python and Node over HTTPS and verifies the official SHA-256 before unpacking into the project's own `runtime/`. If the hash matches and the file is still blocked, report the file name and log via [Issues](https://github.com/magicapple123/ResumeForge/issues). Disabling security software is not recommended.

---

## Dependency installation failures

### Back-end dependencies will not install

Usually a network issue — the default PyPI source can be slow or time out. The launcher now classifies pip failures by reason and shows only **this attempt's** cause plus one action (hash mismatch, proxy, missing mirror version, disk full, permissions or network). The fastest workaround is a mirror:

```powershell
backend\.venv\Scripts\python.exe -m pip install -i https://mirrors.aliyun.com/pypi/simple -r backend\requirements.txt
```

### Front-end dependencies will not install

In the `frontend` directory:

```powershell
corepack pnpm install --frozen-lockfile
corepack pnpm install --registry=https://registry.npmmirror.com
```

The lock file is `pnpm-lock.yaml`. Do not run `npm ci` or expect `package-lock.json`; `--no-audit` / `--no-fund` are not valid pnpm options.

### My company network needs a proxy

The outbound and proxy settings now offer three choice cards (follow system / direct / custom), a real "Switch to direct" button, a two-route connection test and a "Trust system certificate store" switch. Update downloads in the browser and portable builds follow these settings, and the desktop updater uses the system proxy / PAC / authenticated proxy through Electron's network stack, with a 60-minute total limit and a 45-second stall warning ("download is not making progress"). If an update is stuck, see [Troubleshooting and upgrade](Troubleshooting-and-Upgrade) → Stuck download / proxy environments. A diagnostic export records only host, category and duration for the last 50 failed outbound requests.

### Automatic Python / Node.js preparation failed

Preparation needs network access and can take a while the first time. If network, policy or architecture prevents it, install Python 3.11–3.13 from [python.org](https://www.python.org/downloads/windows/) or Node.js from [nodejs.org](https://nodejs.org/) manually and start again.

### pip installation failed — what does the error mean?

The title names the reason for **this** failure and one action to take, rather than a generic five-step checklist: hash mismatch, proxy, mirror missing the version, disk full, permission denied or network timeout. Follow that one action, then retry the launcher. Full pip output is kept in `runtime/pip-install.log`.

---

## Features and usage

### Will multiple Jobs and Resumes get mixed up?

No. One Job can link several Resumes and a Resume shows the Job it targets. Resume Center filters by source (AI-generated / written by you) and by whether a Job is linked; Favorites gathers the important ones and the Trash catches accidental deletions.

### Why is there no match percentage?

Because a score makes people believe it can predict the outcome of an application. The five verdicts (**Matched / Expression gap / Insufficient evidence / Real gap / To be confirmed**) explain *why* and tell you directly what to change. The 0–100 **reference score** is display-only, never feeds into admission, and carries a disclaimer.

### Can the AI fabricate content in my Resume?

Three safeguards: only entries marked "confirmed" in the Fact ledger take part as facts; unconfirmed claims are explicitly avoided; and school, company and project names in the output are compared against the Profile library, with a warning on any mismatch. If 【待补】 placeholders remain, export is blocked and the locations are named.

### Will automatic applying apply on its own?

No. Only the **apply desk** and the **Web form** visit recruiting sites, and both need explicit configuration and an explicit start from you — there is no unattended run. Statuses move forward only (except rejections), repeated failures trip a circuit breaker, the apply desk accepts only Jobs whose source is inside a recruiting site, and the Web form fills but never submits.

### Can one Dataset manage different career directions?

Yes, in two ways: a **Plan** decides which Sections take part in this run (it copies no Profile material), and **Datasets** keep completely separate data on the same machine — for example "internet roles" and "state-owned enterprises".

### Why do edits in the editor not show up in the export?

Switch the preview to **Edit** mode and click the paper content to locate the structured **Field**: change the Field, then save before exporting. To see exactly what will be sent out, switch the preview to **Exact** — it renders the same PDF as the export engine. After an upgrade, the first Exact preview may re-render once because bitmap tokens changed.

### Why does the page count change when I switch from Long CV to Standard Resume?

Standard Resume is capped at 3 pages. Switching back from Long CV (up to 10 pages) clamps the extra pages to 3 and warns you. To keep the content, reduce margins / line spacing / font size, use layout optimization, or save the content as a Job variant.

### Is "Unlimited length" really unlimited?

No. "Unlimited" means you have not committed to a page limit; rendering still has a 10-page protection cap and says so honestly when reached. Draft previews now show over-limit pages with their body text and a red "over the limit, not included in export" mark; PDF / Word / HTML exports still truncate at the limit.

### Does dark mode make exported Resumes dark?

No. Dark mode affects the application interface and the workbench draft canvas; exported PDF / HTML / Word files and `Ctrl+P` output remain black on white.

### Why does dragging in an HTML template do nothing?

Hand-made Templates and HTML import have been retired; old Templates still render as before. Use the Workbench → Layout presets and the workbench's typography settings instead. A dragged HTML file is reported as an unsupported type.

### Does web search run by itself when I turn it on?

No. Turning on web search only means "allowed to go online"; the model decides when to search. The default depth is **Standard** (reads 2 pages), which gives fuller body text but a slower first response and more requests — choose **Summary** (0 pages) for the old behaviour, or **In-depth** (5 pages). Optional Tavily / Jina Reader sources send nothing until you configure a key, and results carry dates.

### Why does the export not include a logo or footer?

Exported PDF and Word Resumes stay clean — no logo and no footer text. Only the `resume.html` in an offline share pack carries one "Made with ResumeForge · date" line.

### Where do I see the Tasks card?

On the Home page, below upcoming reminders: waiting-for-approval first, then in progress, at most 3 items, with "Finished" collapsed. The master switch is **Settings → "Memory & skills" → "Task cards"**: turning it off stops new cards and hides the card on Home but keeps existing data. See the [Feature Guide](Feature-Guide) → Home.

### How does voice input work? Does it send anything automatically?

Configure a transcription provider under **Settings → "Voice & interview" → "Voice transcription"**, then click the microphone in the assistant input, mock-interview answer box or review follow-up. Recognised text only fills the input and **you send it yourself**; per-clip limits are 3 minutes (1 minute for follow-ups). Audio goes to the provider you configured and is not stored by the app. Mock interviews can also use a realtime voice call with configurable interviewer speech.

---

## Data and privacy

### Where is my data stored?

In the local data directory: main database `backend/data/resume_forge.db`; Windows desktop builds use `%APPDATA%\ResumeForge\data`, macOS uses `~/Library/Application Support/ResumeForge/data`. Attachments, photos, custom fonts and backups are in the same directory.

### Are API keys safe?

Keys are stored in the local SQLite `app_setting` table. On **Windows** they are DPAPI-encrypted (bound to the current user and machine); on other platforms they remain in plaintext. Normal configuration reads return only a mask, and a temporary reveal is available only to a page connected directly to the local back end. **Do not expose the back end to a LAN or the internet.** The "Exclude API keys" option in a dataset backup now strips **all** credentials, including ASR and search keys; keys are masked in the "External connections" page and clearing a value in place removes it immediately.

### Are photos sent to a model?

No. Photos stay on your machine; only the minimum text needed for a generation is sent. Scanned documents are different — see the next question.

### Where are scanned documents sent?

It depends on the **recognition engine** you chose in Settings: **Auto** sends scans to DeepSeek OCR when a key is configured; **OCR only** requires that key and fails loudly without it; **Vision only** sends images to the model provider you configured and **never** makes an OCR request. Text PDFs still go through local `pypdf`. The settings page shows which engine is active, and the outbound preview shows what is about to leave.

### Why is it local-only?

There is no account system or permission model, and business data (including ID and phone numbers) is not encrypted at rest. Multi-user access would need authentication, TLS and auditing first, which is outside the scope of this release. The app listens on the loopback address only.

### Can I take my data with me?

Yes. **Settings → "Data & storage" → Datasets → Export current dataset** produces a zip with a full database snapshot, attachments, fonts and the global model configuration; **Import backup as new dataset** restores it on another machine. Import only **adds** a Dataset and never changes the current one. Format 5 carries global model configuration, format 6 also carries fonts; keys are included by default but can be unticked, and login state is never included.

### Can 2.3.0 import a backup made by 1.x?

No. A 1.x package has no `app_schema_epoch`, so 2.0 and later (including 2.3.0) refuse it and tell you to open it with ResumeForge 1.0.2. Packages exported by 2.3.0 itself import normally. This is a deliberate historical rule, not a sign of corruption.

### After upgrading from 1.x, where did my data go?

**Historical migration:** the whole data directory is archived under `legacy-archive/<timestamp>/` after verification, then a new empty 2.0 database is created — no data is moved or back-filled. The old database remains in `legacy-archive/<timestamp>/files/` with a zip in `package/` as a safety copy; use 1.0.2 to open it. Full steps are in [Troubleshooting and upgrade](Troubleshooting-and-Upgrade).

### Will an upgrade lose my data?

Upgrades within the same major version leave the database alone; migrations run on next start after a consistency backup in `backend/data/backups/`. Two 2.x-specific notes: inline formatting was upgraded once to structured rich text, so **older clients will drop inline styles when opening the new data** — roll back with a full zip backup, never by re-creating the old markers; and the one upgrade **from an old version into 2.2.0** did not auto-restart the app, so if that is your starting point, open it manually once. The 1.x → 2.0 whole-package archive is the other historical exception. See [Troubleshooting and upgrade](Troubleshooting-and-Upgrade).

### The update download is stuck at 0% / nothing happens?

In a proxy environment, the desktop updater now uses Electron's network stack, so system proxies, PAC and authenticated proxies work; it waits up to 60 minutes on slow links and says "download is not making progress" after 45 seconds without bytes. A manual "Update now" arriving while a background check is in flight now waits and then runs again. Only one update flow can run at a time, so repeated clicks no longer start parallel downloads. Check [Troubleshooting and upgrade](Troubleshooting-and-Upgrade) → Stuck download / proxy environments.

### The app did not restart after an update?

Check the version actually running before concluding the update failed. If you upgraded **from an older version into 2.2.0**, that one update did not auto-restart — open the app once manually. Later installs restart automatically. If the install truly failed, the next launch displays "the update did not install" with manual download and log entry points.

---

## Contributing and feedback

### How do I report a problem or request a feature?

Use the [issue templates](https://github.com/magicapple123/ResumeForge/tree/main/.github/ISSUE_TEMPLATE) and include the version, your system and steps to reproduce. Describe the *use case* — that helps prioritisation more than "please add X". **Security issues go through a private channel** (see [SECURITY.md](https://github.com/magicapple123/ResumeForge/blob/main/SECURITY.md)); do not disclose exploitable details in a public issue.

### How do I contribute?

Issues and pull requests are welcome. Read [CONTRIBUTING.md](https://github.com/magicapple123/ResumeForge/blob/main/CONTRIBUTING.md) and [AGENTS.md](https://github.com/magicapple123/ResumeForge/blob/main/AGENTS.md) first. The suite has 11,000+ tests and an 80% back-end coverage gate; front-end dependencies are installed with `corepack pnpm install --frozen-lockfile`.

---

## Still stuck?

| Problem type | Where to go |
| --- | --- |
| Startup errors, ports, logs | **[Troubleshooting and upgrade](Troubleshooting-and-Upgrade)** |
| Model connection, timeouts, odd output | [AI troubleshooting](https://github.com/magicapple123/ResumeForge/blob/main/docs/ai-troubleshooting.md) |
| How to fill a field on a given screen | [User guide](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md) |
| Which screen has each feature | **[Feature Guide](Feature-Guide)** |
| Changing the code | [Project map](https://github.com/magicapple123/ResumeForge/blob/main/docs/PROJECT_MAP.md) |
