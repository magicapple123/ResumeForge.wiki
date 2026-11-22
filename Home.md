# ResumeForge Wiki

English · [简体中文](Home.zh-CN)

Version: 2.3.0 · [Main repository](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> This Wiki is updated for 2.3.0; field-level details follow the main repository README, `docs/` and the user guide.

---

## What it is

Job-search material is scattered: a JD is in your bookmarks, the Resume exists in eight "final" files, application progress lives in notes, and interview questions are forgotten afterwards.

There is a second, more serious problem: **a generative model polishes wording and also fabricates.** The greatest risk in a Resume tool is writing something that never happened — it unravels at the first follow-up question. ResumeForge therefore separates **facts** from **wording** and manages them independently. Only entries marked "confirmed" in the Fact ledger take part in generation; school, company and project names in the output are compared entry by entry against the Profile library, and a mismatch raises an **anti-fabrication warning**. If the body still contains 【待补】 ("to fill") markers, export is blocked and the exact positions are listed.

Around that core, Jobs and Profile material are inputs, Resumes are the output, the apply desk and Job tracker handle execution and feedback, and mock interviews and interview deep dives test the result — then feed what you learn back into the Resume.

<p align="center">
  <img src="https://raw.githubusercontent.com/magicapple123/ResumeForge/main/docs/images/home-en.png" alt="ResumeForge home: checklist, Job and Resume counts and color-coded upcoming reminders" width="900">
</p>

---

## Where to start

| I want to… | Go to |
| --- | --- |
| See what it looks like without installing | **[Live demo](https://magicapple123.github.io/ResumeForge-official/demo.html)** (read-only; fictional sample data) |
| Install it on my computer | **[Quick Start](Quick-Start)** |
| Learn what each screen does | **[Feature Guide](Feature-Guide)** |
| Configure a model | **[Quick Start](Quick-Start)** → Configure a model |
| Fix a startup or dependency problem | **[FAQ](FAQ)** or **[Troubleshooting and upgrade](Troubleshooting-and-Upgrade)** |
| Know where my data goes | **[Feature Guide](Feature-Guide)** → Data and privacy |
| Load the bundled demo dataset | **[Quick Start](Quick-Start)** → the full setup walkthrough |
| Join the project | See Contributing below |
| Read the full field reference | [User guide](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md) (the authoritative source) |

---

## What's new in 2.x

### One update window on Windows

In the Windows desktop build, the update prompt at startup, Settings and the About screen now open the **same in-app update window**. Release notes follow the interface language, and the window reports download, SHA-256 verification and restart-and-install progress. Before installing, it waits for the old back end to release its listening port; if the port is still held or the process cannot be confirmed stopped, the install is blocked rather than overwriting running files. See [Troubleshooting and upgrade](Troubleshooting-and-Upgrade).

### Desktop builds on three platforms

Official builds cover Windows 10/11 (x64), macOS 14+ and Linux (x86_64 / aarch64, glibc ≥ 2.31). On startup the interface language follows the system language — Chinese systems get Chinese, other systems default to English, and a language you chose manually always wins. Linux is a single-file AppImage (or a portable archive) that you replace manually; see [Quick Start](Quick-Start) for the package matrix.

### New capabilities: recognition and voice

Scanned PDFs and certificate photos can be turned into text by the configured **recognition engine**; text PDFs still go through the local `pypdf` path. You can dictate a Profile entry and proofread it field by field before insertion. Mock interviews add configurable interviewer voices and an optional, local-only camera recording. Each of these has a short section in the [Feature Guide](Feature-Guide), with links to the main repository for field-level detail.

---

## Core concepts: why it matters

### Fact ledger: the anti-fabrication mechanism

Each claim you intend to put on a Resume is recorded with four things: the **original fact**, the **Resume wording**, **how strongly you own it** (participated / owned a module / led / project owner) and **your personal boundary**. Three gates apply:

1. Only **confirmed** entries take part in AI generation; unconfirmed claims are explicitly avoided;
2. School, company and project names in generated output are compared **entry by entry** against the Profile library, with a warning on any mismatch;
3. If the body still holds 【待补】 markers, export is blocked and the exact positions are named.

### Match analysis has no percentage

The verdict is one of five types: **Matched / Expression gap / Insufficient evidence / Real gap / To be confirmed**. A percentage makes people believe it can predict the outcome of an application, while the five verdicts explain *why* and tell you directly what to change. A separate 0–100 **reference score** is display-only, **never part of applying admission**, and always carries a disclaimer.

---

## Features at a glance

| Area | What you can do |
| --- | --- |
| Job management | Fill in a Job by hand, paste a posting, or paste a screenshot / upload a document for recognition; several postings pasted at once are split and confirmed one by one |
| Match analysis and Job selection | A structured JD reading with quotes from the original; five verdicts (no percentage) plus a display-only reference score; batch analysis and AI comparison of 2–12 Jobs |
| Profile library | 13 Sections plus a Current Plan; Plans record which Sections take part and copy no material; Custom Sections and Custom Fields can choose a paper placement |
| Fact ledger | Facts and wording are separate; only confirmed claims take part in generation and unconfirmed ones are explicitly avoided |
| Web form profile | IDs, student status, family and availability in a supplement beside your Resume material; the Web form reads it, Resume generation does not |
| AI-tailored Resume | Generation filtered by the JD, with enhancement strength, length (including **Unlimited**), font size and 6 built-in Templates |
| Write the Resume yourself | Pre-fill from your Profile, then edit freely; writing aids (STAR quantification, phrasing, polishing, translation, version diff) are computed locally |
| Quality and compliance | Duplicate, sensitive-word, exaggeration, deep-dive, compliance and ATS checks, all local and linked to the Fact ledger |
| Multi-format export | PDF / Word / HTML / Markdown / txt rendered from one shared layout result; JSON carries the full document structure; exact preview shows the exported PDF |
| Delivery pack and share pack | A zip with chosen formats and hashes; a redacted offline share pack with an optional comment-return file |
| The apply desk | Collect Jobs by keyword and city, then drive your own local browser to apply; recruiting sites are visited only when you explicitly start it |
| Web form | A dedicated browser reads a corporate form and fills text-like controls only; it **fills, it never submits** |
| Job tracker, reminders and referrals | One record per company from applied to offer; color-coded reminders and referral conversion tracking |
| Interview preparation | Personalized question bank, round-by-round mock interviews, interview deep dive against the Fact ledger and searchable Interview notes |
| Material library and Expression library | Certificates, portfolio items, links and notes with attachments; save wording you like and insert it into another Resume |
| Job search analytics | Conversion, timing, channels and Resume health, each chart with its own title and definition |
| Job assistant (Toutou) | Streaming chat that can look things up and only writes data when you explicitly ask; opens from the Toutou bubble on any page |
| Trash | 24 kinds of content go to the Trash first and can be restored; only a second confirmation really destroys anything |
| Company research | Enter a company name to get source cards plus a web brief with numbered citations; deep research is off by default and billed per query |
| External resumes | Upload a Resume made elsewhere as a read-only snapshot for text-level checks and interview material — never an editable Resume |
| Job preferences | Long-term constraints such as target role family, cities and salary floor constrain the assistant only, never Resume content |
| Login status | Check the apply browser, Web form browser and portal cookie independently; an unreadable signal says "Unknown", not "Expired" |
| Scanned-document OCR | Pictures and scans without a text layer are recognized by the configured engine; text PDFs stay on the local `pypdf` path |
| Interview camera | Optional, local-only video recording for presence feedback; off by default, video only, excluded from backups, expires after 7 days |
| Assistant memory | Seven kinds of job-search fact remembered locally; automatic extraction is off by default and each use is disclosed under the reply |
| Follow-up sweep | With task cards on, a background check lists active applications with no update for over 7 days; cards only state facts |
| Delivery receipt | After "I've submitted", a receipt shows which Resume version went out, what was filled and which manual steps remain |

The full feature list (**83 items**, with field-level detail) is in the [README feature table](https://github.com/magicapple123/ResumeForge/blob/main/README.md#-features).

---

## Data and privacy (in three points)

- **Everything stays on your machine by default.** Business data lives in a local data directory (main database `resume_forge.db`; Windows desktop builds use `%APPDATA%\ResumeForge\data`, macOS uses `~/Library/Application Support/ResumeForge/data`). Attachments and photos live in the same directory; exporting, rendering and PDF generation all happen locally.
- **Only actions you configure and trigger send requests.** Photos are never sent to a model; scanned documents are sent to DeepSeek OCR or the model provider selected in the recognition engine settings, and the setting is shown in the app. Interview camera frames go only to the model you configured for presence feedback; recordings stay on this machine and are excluded from backups.
- **It listens on the loopback address only.** This is a single-user tool with no account system; exposing it to a LAN or the internet is equivalent to publishing your database.

Two paths visit recruiting sites: the **apply desk** (collection and applying) and the **Web form**. Both connect over CDP to a browser you signed into yourself, store no password, cookie, token or verification code, and the Web form only fills — it never submits. See [Feature Guide](Feature-Guide) → Data and privacy and [SECURITY.md](https://github.com/magicapple123/ResumeForge/blob/main/SECURITY.md).

---

## Wiki pages

| Page | Contents |
| --- | --- |
| **[Quick Start](Quick-Start)** | Requirements, which build to choose, installer / one-click launcher / manual start, first-time setup (an English and a 简体中文 version of every page are linked from the sidebar) |
| **[Feature Guide](Feature-Guide)** | Features in job-search order, with the key concepts behind them |
| **[FAQ](FAQ)** | Frequent questions, error-message pointers and how to report feedback |
| **[Troubleshooting and upgrade](Troubleshooting-and-Upgrade)** | Startup failures, data backup, upgrades and rollback, including the historical 1.x → 2.0 archive |

> **Wiki versus repository docs:** this Wiki is a navigation portal, not the authoritative text. Field-level detail, architecture and prompt tuning live in the repository's [`docs/`](https://github.com/magicapple123/ResumeForge/tree/main/docs) directory and are updated together with the code.

---

## Contributing

Stack: **React + TypeScript + Ant Design 6 + Vite** (front end) / **FastAPI + SQLAlchemy 2.0 + SQLite** (back end). The front end uses pnpm 12.21.0, resolved by corepack from `packageManager`.

```powershell
cd frontend; corepack pnpm install --frozen-lockfile
cd backend;  .venv\Scripts\python.exe -m ruff check .; .venv\Scripts\python.exe -m pytest
cd frontend; pnpm run format:check; pnpm run lint; pnpm test
```

The current suite has **11,000+ test cases**, with an 80% back-end coverage gate (CI fails below it). Before starting, read [CONTRIBUTING.md](https://github.com/magicapple123/ResumeForge/blob/main/CONTRIBUTING.md) and [AGENTS.md](https://github.com/magicapple123/ResumeForge/blob/main/AGENTS.md).

- Add a test that reproduces a bug before changing the implementation;
- Update the README, `docs/user-guide.md`, the in-app guide and `CHANGELOG.md` together when user-visible behaviour changes;
- A new table or column needs an Alembic migration and a downgrade script;
- Commit messages follow Conventional Commits (`feat:` / `fix:` / `docs:` …).

**Developer index:** [Project map](https://github.com/magicapple123/ResumeForge/blob/main/docs/PROJECT_MAP.md) · [Architecture](https://github.com/magicapple123/ResumeForge/blob/main/docs/architecture.md) · [Resume document model](https://github.com/magicapple123/ResumeForge/blob/main/docs/resume-document-model.md) · [Upgrade and rollback](https://github.com/magicapple123/ResumeForge/blob/main/docs/upgrading.md) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md).

---

## License

[Apache-2.0](https://github.com/magicapple123/ResumeForge/blob/main/LICENSE) © 2026 magicapple123

- You may use it commercially, modify it, distribute it closed-source or relicense it, provided you keep the copyright and license notices, mark changed files and ship a copy of the license.
- Versions 1.0.2 and earlier were released under MIT; that license remains valid and irrevocable for those versions.
- The code license does not include a trademark license: the name "ResumeForge", the icon and the logo are not licensed with it.

If the project saved you from one avoidable mistake, a ⭐ on the repository lets the maintainer know it is worth continuing.
