# Quick Start

English · [简体中文](Quick-Start.zh-CN)

Version: 2.3.0 · [Main repository](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> This Wiki is updated for 2.3.0; field-level details follow the main repository README, `docs/` and the user guide.

Get ResumeForge running from scratch. No account, no sign-in and no API key are needed to start using it.

---

## Desktop installer (Windows `.exe` / macOS `.dmg`)

Download from [Releases](https://github.com/magicapple123/ResumeForge/releases) or the [website](https://magicapple123.github.io/ResumeForge-official/):

| Platform | File | After installing |
| --- | --- | --- |
| Windows 10/11 (x64) | `ResumeForge-Setup-<version>.exe` | Install, then launch from the Start menu |
| macOS 14+ (Intel or Apple Silicon) | `ResumeForge-<version>-x64.dmg` / `-arm64.dmg` | Drag the app into Applications and launch it there |

- A desktop build is a **native window with the back end built in** — no command line and no address to remember. Closing the window shows a card offering **Minimize to tray** or **Quit the app**; you can check "Remember my choice". The "Start when you sign in" switch is available in Settings on desktop builds.
- **Data lives in the user directory**: `%APPDATA%\ResumeForge\data` on Windows, `~/Library/Application Support/ResumeForge/data` on macOS. Replacing program files does not overwrite it; the historical 1.x → 2.0 archive is the exception, described in [Troubleshooting and upgrade](Troubleshooting-and-Upgrade).
- **The packages are unsigned and not notarised.** On Windows, SmartScreen says "Windows protected your PC" → **More info → Run anyway**; on macOS, "Apple could not verify…" → in Applications, **right-click the app → Open**. Do not disable security software for this. SignPath test signing is wired up, but the production certificate is still pending, so current Release packages remain unsigned.
- **On macOS, the first launch assembles a Python runtime online** (a few minutes, internet required); everyday use afterwards does not depend on the network. Apple Silicon machines use the arm64 package, Intel machines the x64 package. Intel Macs run the app and can use **remote** semantic search, but not the local model.
- **Updates:** about 1.5 seconds after startup, the app checks once. Only when a newer version really exists and you have not chosen "Later" or "Skip this version" does an update window appear: current and latest version, package size, release notes (three lines, expandable) and download progress. "Restart and install" appears only after the `.sha256` check passes. **Later** stays quiet for 24 hours, **Skip this version** stops prompting for that release, and **Hide** while downloading only closes the window while the download continues. Up to date means no prompt at all; on non-Windows platforms the main button is **Download package** instead.

---

## Which build should I choose

| Build | Form | Use case |
| --- | --- | --- |
| `ResumeForge-Setup-<version>.exe` | Windows installer with a shortcut | Most Windows users |
| `ResumeForge-<version>-x64.dmg` / `-arm64.dmg` | macOS installer | Most macOS users (x64 for Intel, arm64 for Apple Silicon) |
| `ResumeForge-<version>-windows.zip` | Windows portable archive; writes nothing outside its folder | No installation, USB drive, moving between machines |
| `ResumeForge-<version>-macos.zip` | macOS portable archive; double-click `start.command` | Trying it without a dmg |
| `ResumeForge-<version>-linux.zip` | Linux portable archive; `bash start.sh` | Trying it without installing |
| `ResumeForge-<version>-x86_64.AppImage` / `-arm64.AppImage` | Linux single-file app; mark executable and run | Most Linux users (glibc ≥ 2.31; Ubuntu 22.04+, Debian 12+, Fedora 38+ and similar) |
| `ResumeForge-<version>-all.zip` | All **three** portable archives in one file | Windows, macOS and Linux machines |
| Source (`git clone`) | Run it yourself; needs Python and Node.js | Reading or modifying the source |

Each release file ships a matching `.sha256`. Verify with `Get-FileHash .\ResumeForge-<version>-windows.zip -Algorithm SHA256` on Windows or `shasum -a 256 <file>` on macOS / Linux, and compare with the value in the file. Desktop installers and portable archives need no manual front-end dependency installation; that is only for a manual source setup.

---

## Requirements

| Dependency | Version |
| --- | --- |
| Python | **3.11 – 3.13** |
| Node.js | **≥ 20.19.0** |
| pnpm | **12.21.0**, resolved by corepack from `packageManager` (no separate pnpm install needed) |

> Python 3.14 is **not supported yet**: locked back-end dependencies have no cp314 wheels, so installation falls back to source compilation and fails. If only 3.14 is installed, the launcher prepares a supported version automatically. With an installer or a one-click launcher you do not need to install Python or Node.js yourself.

---

## Option 1: one-click launcher (portable / source)

Unpack the portable archive, or clone the repository:

```powershell
git clone https://github.com/magicapple123/ResumeForge.git; cd ResumeForge
```

### Windows: double-click `start.cmd`

On first run the launcher prepares Python and Node.js runtimes, creates the back-end virtual environment, installs missing dependencies, starts the back end and opens the browser. Later runs just open the project. Front-end dependencies are installed with `pnpm install --frozen-lockfile` (corepack resolves pnpm 12.21.0; the lock file is `pnpm-lock.yaml`).

### macOS: double-click `start.command`

Same steps as Windows, with a few macOS specifics:

- **Nothing needs pre-installing, and no `sudo` is used.** Missing runtimes are downloaded as **portable** copies into `runtime/tools/`; nothing is written to `/usr/local`, no administrator password is needed and Homebrew / nvm are untouched. Deleting the project directory is a clean uninstall.
- The **first double-click may be blocked** (unsigned): in Finder, **right-click `start.command` → Open** and confirm once, or run `xattr -dr com.apple.quarantine .` in the project directory.
- If a double-click **does nothing** (some unzip tools drop the executable bit), run `bash start.command` in a terminal instead.

### Which address to open

Portable archives and source checkouts already contain the built front end in `frontend/dist`, served same-origin by the back end; **Node is not needed at runtime**. Open **`http://127.0.0.1:8005`**. Port `5173` is used only in dev mode (`-FrontendMode dev` / `--frontend-mode dev`), described under manual start.

---

## Closing and uninstalling

| Action | How |
| --- | --- |
| Stop (portable / source) | Windows: `stop.cmd`; macOS: `stop.command`; or click **Exit** in the page header |
| Quit (desktop installer) | Closing the window shows a card: **Minimize to tray** or **Quit the app**, with "Remember my choice" |
| Uninstall (Windows portable / source) | `uninstall.cmd` removes generated files (`.venv`, `node_modules`, `dist`, `runtime` and caches) and keeps `backend\data` and `backend\.env`; `uninstall.cmd -Purge` also removes data |
| Uninstall (macOS portable / source) | Delete the project directory; there is no `uninstall.command` and nothing was installed system-wide |
| Uninstall (installer build) | Use the system uninstall entry on Windows; drag the app to Trash on macOS. Data lives outside the install directory — delete `%APPDATA%\ResumeForge\` / `~/Library/Application Support/ResumeForge/` manually for a complete cleanup |

Both Windows uninstall modes list the paths first and require you to type `YES`. `stop.cmd` and the page-header **Exit** only end ResumeForge processes that the launcher recorded and verified (PID, start time and command line all match).

---

## Ports and parameters

The one-click launcher listens on `http://127.0.0.1:8005`. Extra parameters are passed through, **space-separated**; `-BackendPort=8010` is not recognised:

```text
Windows：start.cmd -BackendPort 8010 -FrontendPort 5174 -NoBrowser
macOS：  bash start.command --backend-port 8010 --no-browser
macOS：  bash scripts/macos/start.sh --backend-port 8010 --no-browser
```

Advanced Windows form: `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-ResumeForge.ps1 -BackendPort 8010`.

The launcher ends only its own recorded, verified old process before restarting; manual action is needed only when a different program holds the port. **Do not start two instances on the same port.** Logs and process records are in `runtime/` (not committed to Git).

---

## What the launcher prepares

**Windows:** it first tries `winget` to silently install Python 3.11–3.13 and Node.js LTS for the current user; if `winget` is unavailable or fails, it downloads fixed-version official installers / portable ZIPs and **verifies SHA-256** before use. Node.js is unpacked into the Git-ignored `runtime/tools/` for this project only.

**macOS:** it always prepares **portable** runtimes in `runtime/tools/` and never touches system interpreters. Mirrors are preferred but digests are pinned in the repository and checked one by one, with official sources as fallback. Runtimes that already meet the version requirement are reused, never overwritten. Preparation needs network access on first run, but never modifies `backend/data/` or `.env`.

---

## Option 2: start manually (development / troubleshooting / Linux)

Use this when you want control over every step, or on Linux where the one-click launcher is not part of the release.

### Backend

```powershell
cd backend
py -3 -m venv .venv
$env:PYTHONUTF8 = "1"
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

On macOS / Linux, replace the Windows paths with `.venv/bin/python ...` and use `export PYTHONUTF8=1` in Git Bash. The database is created at `backend/data/resume_forge.db` on first start; all environment variables in [`backend/.env.example`](https://github.com/magicapple123/ResumeForge/blob/main/backend/.env.example) have defaults.

### Frontend

In a second terminal:

```powershell
cd frontend
corepack pnpm install --frozen-lockfile
pnpm run dev
```

`pnpm run dev` opens `http://localhost:5173` with `/api` proxied to port 8000. In dev mode, hold **Alt+Shift (Windows) / Option+Shift (macOS)** and click an element to jump to its source line with code-inspector. A production deployment cannot just copy `dist`: the static server needs SPA history fallback and same-origin `/api` forwarding to the back end.

---

## Configure a model (optional)

> **No model needed to start.** Job parsing, Profile parsing, the five match verdicts, version diffing, quality and compliance checks, template rendering and every export format are **local rules** and work offline. Only generation actions (AI-tailored Resume, JD breakdown, mock interview, Job assistant, interview deep dive) require a model; with Ollama / LM Studio, generation stays on your machine.

Open **Settings → "AI models"** in the sidebar, choose a built-in preset (which fills in the endpoint and model name) or "Custom model", enter the API key and click **Test connection**. There are **22 built-in presets** (DeepSeek, Qwen, Doubao, Zhipu GLM, SiliconFlow, Kimi, Tencent Hunyuan, OpenAI, Claude, Gemini, Baidu Qianfan, iFlytek Spark, MiniMax, OpenRouter, StepFun, Ollama, Grok, Mistral, LM Studio, Groq, Together AI, Perplexity). The Settings page has **nine groups in left-hand navigation plus a settings search** — type "camera", "snapshot" or "voice" to jump to the matching group; old deep links still work.

- API protocol choices: **OpenAI-compatible (Chat Completions, default) / Anthropic native (Messages) / OpenAI Responses (experimental)**. Saved configurations are unaffected; the "provider protocol support" matrix has the details.
- Remote endpoints must use **HTTPS**; HTTP is allowed only for loopback addresses. Changing the `Base URL` of a saved configuration requires entering the API key again. Local services without authentication (Ollama, LM Studio) can leave the key empty.
- Each settings section has **Restore defaults**, which first shows a "current value → default value" snapshot before resetting that group.

---

## Optional configuration

### Configure voice transcription

In **Settings → "Voice & interview" → "Voice transcription"**, configure an OpenAI-compatible transcription service (endpoint, model, key). Then the assistant input, the mock-interview answer box and interview-review follow-ups support dictation: recognised text **only fills the input** and **you send it yourself**. Per-clip limits are 3 minutes for the assistant and answer box, 1 minute for follow-ups. Audio goes to the provider you configured; the app does not store it. See [Feature Guide](Feature-Guide) → Mock interview for the realtime call options.

### Configure the recognition engine

In **Settings → "External connections" → "Recognition engine"**, choose **Auto** (OCR when a DeepSeek key is set), **OCR only** (fails loudly without a key) or **Vision only** (**never** sends an OCR request). OCR is not limited by the bitmap budget: it allows up to 100 MB / 1,000 pages / 180 seconds and reports real page progress. There is no cancel endpoint — the panel only offers "stop waiting", and disconnecting does not stop billing. Text PDFs still use local `pypdf`. See [Feature Guide](Feature-Guide) → Data and privacy for what is sent where.

### Configure semantic search

In **Settings → "AI models" → "Semantic search"**, choose a local model (about 110–126 MB, downloaded once, SHA-256 verified, data never leaves the machine) or a named remote configuration (new / edit / copy / delete, up to 20; local ↔ remote with one click; clearing a key only clears the selected entry). Whitelisted Profile text only — never name, phone or email. **Any failure falls back to keyword search** and Settings shows the reason. Intel Macs have no local model; remote search works there.

---

## Walk through the full flow

On first launch a step-by-step guide appears; close it and reopen it any time from "User guide" at the bottom of the sidebar. The welcome wizard's "Load sample data" now loads the **complete demo dataset shipped with the release**; clicking it again reuses the same dataset.

1. **My Profile** → **13 Sections + a Current Plan**. Paste a whole Resume and use "Recognize and fill", or paste a screenshot / choose a pdf or docx (text is extracted locally). A Plan only decides which Sections take part; switching it does not change saved Resumes or drafts.
2. **Jobs** → add one by hand, or paste a posting / screenshot / document. This path **does not visit recruiting sites**; check title, company, responsibilities, requirements and the apply link before saving.
3. **Match analysis** → compares your Profile with the JD and gives the five verdicts plus a display-only reference score.
4. **Resume Center** → AI-tailored Resume, hand-written Resume or General Resume.
5. **Resume workbench** → left column adjusts typography and length (Standard Resume or Long CV, with **Unlimited** at the end of the range); middle column edits content; right column's **Exact** preview shows the PDF the export engine will produce. Then export.

> **Web form profile** is a separate area for IDs, student status, family and availability. Resume generation does not read it; it is used only for Web form filling, and fields learned while filling are stored there.

---

## Run tests

```powershell
cd backend
.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.venv\Scripts\python.exe -m ruff check .
.venv\Scripts\python.exe -m pytest --cov=app --cov-config=../pyproject.toml
```

```bash
cd frontend
corepack pnpm install --frozen-lockfile
pnpm test
pnpm run format:check
pnpm run lint
pnpm run build
```

The suite has **11,000+ test cases** with an 80% back-end coverage gate; exact counts are reported by each CI run.

---

## If something goes wrong

| Symptom | Where to go |
| --- | --- |
| Dependencies will not install (usually network) | **[FAQ](FAQ)** → Dependency installation failures |
| Startup error, port in use, macOS double-click or "unverified developer" | **[Troubleshooting and upgrade](Troubleshooting-and-Upgrade)** → Startup failures |
| Model connection failure or timeout | **[Troubleshooting and upgrade](Troubleshooting-and-Upgrade)** → The model will not connect |
| Historical migration: 1.x → 2.0 whole-package archive | **[Troubleshooting and upgrade](Troubleshooting-and-Upgrade)** → From 1.x to 2.0 |

> On startup failure the window does **not** close by itself (`start.cmd` pauses before exiting), so you can read the message and take a screenshot before reporting it.
