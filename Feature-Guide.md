# Feature Guide

English · [简体中文](Feature-Guide.zh-CN)

Version: 2.3.0 · [Main repository](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> This Wiki is updated for 2.3.0; field-level details follow the main repository README, `docs/` and the user guide.

Features follow the order of a real job search. **Each section ends with a link to the authoritative text in the repository** for field-level detail.

---

## Contents

- Interface tour
- Common actions: drag and drop and context menus
- Configure models
- Home: what should I do next
- Company research
- Complete your Profile
- Plans and Sections
- Fact ledger: the core of anti-fabrication
- Add and manage Jobs
- Match analysis, batch analysis and AI Job comparison
- Create, edit and export Resumes
- Versions / variants / bilingual
- Export forms
- External resumes
- The apply desk
- Login status
- Web form
- Job tracker
- Referrals / reminders / Interview notes
- Interview prep: question bank, mock interview, deep dive
- Job assistant
- Assistant memory
- Job preferences
- Knowledge base and Material library
- Job search analytics
- Trash
- Data and privacy

---

## Interface tour

The left navigation follows usage order: find Jobs → make Resumes → apply and follow up → prepare interviews → my data → system. **Home** shows the current workload. On first launch the interface language follows the system language; you can change it under Settings → "Appearance & language", and desktop shell text (tray menus, tooltips, the close card) follows it too.

The page header holds the model dropdown (single-click switches, double-click only tests the connection), the Dataset dropdown, the theme control (light / dark / follow system), your avatar and the exit control. **Global search** (`Ctrl/⌘+K`) searches Jobs, Resumes, referrals, reminders, Interview notes, the Fact ledger, the Material library and Skills in one box without locking the page; `Ctrl/⌘+Shift+P` opens the command palette.

The web build can be deployed under a subpath, and page switches keep the configured address prefix. Settings now has **nine groups in left-hand navigation plus a settings search**: type "camera", "snapshot" or "voice" to jump to the matching group and highlight it; old deep links still work. Press **Alt+H** for **Hint mode**: all `ⓘ` hints expand inline so you can read them on one screen; press it again, press `Esc`, shift focus or change page to exit.

Modules you do not use can be switched off under Settings → "Appearance & language" → "Interface and navigation" — that only hides the entry, it never deletes data; Home and Settings stay. See the [feature overview](https://magicapple123.github.io/ResumeForge-official/en/docs.html#shortcuts) and [README screenshots](https://github.com/magicapple123/ResumeForge/blob/main/README.md#a-look-at-the-interface).

---

## Common actions: drag and drop and context menus

Drop files from your file manager onto job recognition, candidate-job screenshots, Material library attachments, Resume photos, assistant attachments, skill packs or dataset backups. Dropping anywhere in the window routes by extension: `.zip` imports a Dataset, `.csv` imports a Job sheet, `.json` starts a hand-written Resume; unsupported types are reported, never silently ignored (an HTML template is now reported as unsupported).

Right-click a Job card, Resume card, material card, assistant conversation/message or Workbench template to open the same list as "More actions". Lists and history entries also offer **Batch select**, then select and delete in one go.

> [User guide → common actions](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md)

---

## Configure models

See [Quick Start](Quick-Start) → Configure a model for the 22 presets and three API protocols. Two additional points: **Unlimited** max output tokens only omits `max_tokens` (the provider's own ceiling still applies), and **image attachments** use `image_url`, so multimodal support depends on the model. The **outbound preview** shows what is about to be sent (target service, categories, attachments, excluded fields, page text), keeps that text in memory only, and **Model usage** lists calls and tokens per task / model — an unknown token count is never shown as 0.

The read-only **Model window reference** lists 14 model rules with real context windows and official docs links; the current model is marked "Current" and says where its window came from (manual / reference / conservative). Models not in the table say "unknown models are estimated at 128,000".

> [Official docs → model presets](https://magicapple123.github.io/ResumeForge-official/en/docs.html#model-presets)

---

## Home: what should I do next

Home groups quick entries in the order you use them. The **upcoming reminders** card embeds a compact month calendar and color-codes urgency (overdue / within 24 hours / within 3 days / later). The **Tasks** card sits below it: waiting-for-approval first, then in progress, at most 3 items, with "Finished" collapsed. Its master switch is Settings → "Memory & skills" → "Task cards"; turning it off stops new cards and hides the card but keeps the data. A reminder coming due can generate a "Prepare: …" task card.

> [Official docs → Home](https://magicapple123.github.io/ResumeForge-official/en/docs.html#home)

---

## Company research

**What it is:** on `/research`, enter a company name (role and JD optional) to get two blocks — source cards (official site, recent news, company profile) and a web brief with numbered citations you can expand back to the original page. **When to use it:** before applying or interviewing, when you want evidence about the company rather than intuition. **One boundary:** "Deep research" is off by default, runs multiple rounds and is billed per query; the page reports search count and elapsed time, and a failed brief never swallows the cards. Field detail: [official docs → research](https://magicapple123.github.io/ResumeForge-official/en/docs.html#research).

---

## Complete your Profile

My Profile is read-only until you click "Edit profile". Paste a whole Resume and use "Recognize and fill", or paste a screenshot / select a pdf or docx; text is extracted locally, results are proofread before they are written and recognition can be cancelled. With **Voice note**, dictate an entry in the Resume editor: transcription plus parsing produce a field-by-field proofreading dialog before insertion as an editable Entry. Header fields and plain-text Sections are never inserted by voice, and the clip limit comes from the service's `max_seconds`.

### 13 Sections

| # | Section | Shape |
| --- | --- | --- |
| 1 | Basic information | Single (always first) |
| 2 | Education | Multiple |
| 3 | Experience | Multiple |
| 4 | Projects | Multiple |
| 5 | Skills | Multiple |
| 6 | Campus activities | Multiple |
| 7 | Honors & awards | Multiple |
| 8 | Summary | Single |
| 9 | Academic achievements | Multiple |
| 10 | Research Projects | Multiple |
| 11 | Intellectual Property | Multiple |
| 12 | Certifications & Qualifications | Multiple |
| 13 | Language proficiency | Multiple |

Default Fields cannot be renamed or deleted but can be hidden; you can add Custom Fields, with at most 200 Entries per Section. Sections and Entries can be drag-reordered (arrow keys work too). Saving merges only what you changed. Certificate numbers stay local — they never enter model input, Web form data or the printed Resume. Up to 8 photos are stored; clicking a thumbnail picks the one used, and photos are never sent to a model.

> [Official docs → Profile sections](https://magicapple123.github.io/ResumeForge-official/en/docs.html#profile-sections)

---

## Plans and Sections

### Current Plan: which Sections take part

A **Plan** records only "a name plus which Sections take part" and copies no Profile material — editing in one Plan is immediately visible in all Plans. The **Current Plan** dropdown decides which Sections later Resume creations, generations and Web form runs read; saved Resumes and drafts in progress are untouched. You cannot switch Plans while editing; the default Plan always exists and cannot be deleted. A new Plan starts with every Section hidden except Basic information. Plans can only **remove** material, never add to what may be sent.

### Show / hide, collapse and Material only

| Action | Effect |
| --- | --- |
| Hide Section | Removes it from the Current Plan, excluding it from generation, export and Web form; the value is kept and can be restored from "Hidden Sections" (Basic information cannot be hidden) |
| Collapse Section | Only folds the interface — collapsed Fields with values still reach the AI and the paper |
| Hide Field | Not displayed at all; remains visible and restorable in "Hidden Fields" |
| Material only | A Custom Field used for generation and Web form filling but **never printed** |

### Six paper placements on paper

| Placement | Where on paper | Typical content |
| --- | --- | --- |
| Title line | First line of an Entry, left, bold | School / major, company / Role, project name |
| Metadata | Right of the Entry head (or next line), gray | Dates, degree, institution, patent number |
| Gray fields before body | Short gray fields before the body | GPA, core courses |
| Body | Black text block (bullets or paragraphs) | Work content, project description, Summary |
| Gray fields after body | Short gray fields after the body | Study format, tech stack, team size |
| Hidden | Kept as data, never printed | Material you may use later |

Placements are stored with the Resume, not with your Profile: dragging a Field does not change My Profile, and Profile edits do not move Fields in existing Resumes. Header Fields have their own placement groups (Name line / Text next to name / Job intent / Contact line / Photo / Hidden). Photos are a separate cell now — the Photo cell in "Page setup" holds size plus a "Border & position" button; to hide a photo, use **Remove photo**. The crop dialog's first mode is now **Free** and is the default.

### Custom Sections and Custom Fields

Any Section, including the 13 built-in ones, accepts Custom Fields with a paper placement. Custom Fields can be named; a blank name shows a generic "unnamed field" label and the raw `custom:` prefix is no longer exposed. You can also create Custom Sections (open-source contributions, for example); they sort last, print as their own block and carry a "Custom" badge on My Profile.

### One experience, one place

The "Filling rules" table at the top of My Profile decides where a piece of experience belongs: a labor contract and a manager go to Experience, clubs and volunteering to Campus activities, papers to Academic achievements, funded projects to Research Projects, deliverable products and repositories to Projects, competitions and scholarships to Honors & awards, credentials to Certifications & Qualifications, language exams to Language proficiency, patents to Intellectual Property. The same experience in two Sections prints twice.

### Web form profile

My Profile has two horizontal tabs: Resume material and **Web form profile** (IDs, family, student status, health and availability). You can paste a whole screen of Web form fields to recognize them; known fields are filled, new ones are listed for confirmation. Resume generation does not read it; Web form filling reads both it and Resume basics. Attachment fields hold text notes only — upload the file by hand.

> [Official docs → plans](https://magicapple123.github.io/ResumeForge-official/en/docs.html#profile-plans) · [user guide → My Profile](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md)

---

## Fact ledger: the core of anti-fabrication

This is the most important difference from an ordinary Resume tool. Each claim records four things:

| Field | Meaning |
| --- | --- |
| Original fact | What actually happened |
| Resume wording | How you intend to write it |
| Ownership | Participated / owned a module / led / project owner |
| Personal boundary | What was not yours and what you will not elaborate on |

### Three gates

1. Only **confirmed** entries take part in AI generation; unconfirmed claims are explicitly avoided;
2. School, company and project names in generated output are compared **entry by entry** against the Profile library, with an **anti-fabrication warning** on mismatch;
3. If the body still holds 【待补】 markers, export is blocked and the exact positions are named.

**Source verification** shows which Profile Entry a piece of content came from and at which revision; if it is not linked, it says so — it never guesses from textual similarity. **Fact locks** pin name / organization / dates / numbers / responsibility boundaries: an AI rewrite that tries to move them is rejected with a value-by-value list, while your own edits are unrestricted. Fact ledger entries can also link **related material Entries** and an **evidence source**; unlinked entries are marked "will not enter generation" and automatic links are marked "auto-linked, please verify".

### Interview deep dive: can I defend this claim?

Confirmed claims are stress-tested one by one. The criteria are fixed **before** you see the question, and the result is **verified / partly verified / unverified / contradictory** instead of a score. You get a list of what to shore up and a re-practice queue with new angles rather than repeated questions.

> [User guide → Fact ledger](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md)

---

## Add and manage Jobs

In **Job Square**, "Add manually" offers three paths: fill in fields, paste a full posting and use "Recognize and fill", or paste a screenshot / upload a pdf or docx. Several postings pasted at once are split and confirmed one by one; skill tags are extracted and the source is noted. Right-click → Batch select lets you set status or delete in bulk. **This manual path does not visit recruiting sites.**

### Candidate jobs

Park postings you have not vetted yet (text or screenshot), import them into Jobs in one click, or let the assistant import them for you.

### JD breakdown

Generates a structured requirement summary, quotes from the original posting and general preparation advice from the posting alone — it does not read your Profile. That distinguishes it from match analysis.

> [Official docs → jobs](https://magicapple123.github.io/ResumeForge-official/en/docs.html#jobs-manual)

---

## Match analysis, batch analysis and AI Job comparison

**Match analysis** compares your Profile and Resume with the JD line by line:

| Verdict | Meaning |
| --- | --- |
| Matched | Direct evidence in your Profile |
| Expression gap | You have the fact but the Resume does not say it |
| Insufficient evidence | Relevant experience does not fully support the requirement |
| Real gap | You do not have it |
| To be confirmed | Needs your input before a verdict is possible |

The five verdicts carry **no percentage**. A 0–100 **reference score** with five sub-scores is display-only, **never part of applying admission** and carries a disclaimer. **Batch analysis** analyses ticked Jobs one by one and sorts by reference score; **AI Job comparison** ranks 2–12 Jobs side by side and explains why. Both can run in the background and save results to Analysis history.

> [Official docs → match](https://magicapple123.github.io/ResumeForge-official/en/docs.html#match-five)

---

## Create, edit and export Resumes

Three ways in:

| Entry point | Best for | Notes |
| --- | --- | --- |
| AI-tailored Resume | A clear JD and facts filtered by it | Starts from the Job detail |
| Write the Resume yourself | You control every sentence | Pre-filled from your Profile, with the JD alongside |
| General Resume | Direction not settled; need a reusable draft | From the Resume Center header, not linked to a Job |

<p align="center">
  <img src="https://raw.githubusercontent.com/magicapple123/ResumeForge/main/docs/images/workbench-en.png" alt="Resume workbench: typography and page overview on the left, Resume content in the middle and exact A4 preview on the right" width="900">
</p>

### Common ground across the three entry points

Tabs and visible Fields follow the Current Plan and are frozen into that Resume at creation. **Document mode** chooses Standard Resume (1–3 pages) or **Long CV** (up to 10 pages); both offer **Unlimited** at the end of the length range, which means no committed limit but still a 10-page rendering protection cap. Switching from Long CV back to Standard clamps over-long output and warns you. AI generation runs in the background with a stage bar; you may close the dialog while it runs. Generating several Resumes at once dedupes by Job, runs up to 4 at a time with 50 queued; cancelling affects only the selected Resume and closing the dialog keeps the rest running.

### The three workbench panes

The left pane holds Typography settings (Template / Layout preset / Styles), **Resume structure**, history, bilingual versions and the Expression library; the middle pane edits content; the right pane previews. A change in one updates all three. **Undo / redo buttons** now sit in the action bar, sharing the history stack with `Ctrl/⌘+Z` and `Ctrl/⌘+Shift+Z`; hover shows which step will be undone and the buttons gray out when the stack is empty. Unsaved edits are kept as a **draft for this session** (`sessionStorage`) and offered for restore on the next open of the same tab — never written to disk, never uploaded, never silently applied.

Layout diagnosis tells you how full the page is and suggests changes in order (reflow → structure → spacing / font size → trim content → add pages); layout optimization gives up to 3 distinct candidates under your constraints. Pagination can be set per Section or Entry ("start on a new page / keep together"), and the page overview measures the same pipeline as the real PDF. Save conflicts offer "use the latest / compare differences / save a copy". Source verification and Fact locks work here too. The photo cell lives under Typography settings now; use **Remove photo** to hide a photo.

### Revise with AI

At the bottom of the preview, give instructions and **only what you asked about changes**; leave the box empty and the whole Resume is regenerated with the same facts and new wording. Job suggestions can be accepted one by one.

### Writing aids

STAR quantification, a phrasing generator, multi-style polishing, Chinese ↔ English translation and version diffing (computed locally). Right-click a selected passage → "AI polish" changes only that passage and shows the result before writing.

### Quality and compliance checks

Duplicate detection, sensitive words, exaggeration risk, interview deep-dive risk, compliance and local ATS checks — all linked to the Fact ledger. The ATS check carries a disclaimer: it is not a real recruiting-system result.

### Templates and layout presets

Hand-made Templates and HTML import are retired; old Templates still render. Layout comes from Workbench → Layout presets (line height, margins, block spacing, accent color, font-size factor), the workbench's local typography (this Resume only) and **Try and compare**, which puts two Templates side by side using your content with real page counts and overflow — adopting writes to history.

> [Official docs → workbench](https://magicapple123.github.io/ResumeForge-official/en/docs.html#skills) · [user guide → creation and editing](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md)

---

## Versions / variants / bilingual

### Named versions

"Versions" at the top of the workbench stores current content and typography as an **immutable snapshot**; compare fields as "old value → new value" and restore any point. Restoring creates a **new current version** without changing history or already-sent records.

### Job variants

The same experience needs different emphasis for different Jobs. A Job variant is edited independently (derived from the current Resume or a career scenario), can **selectively sync** only the content paths you tick, and can hold **independent layout** and be exported directly.

### Bilingual versions and glossary

Field-by-field Chinese / English comparison; translation candidates are generated per Field and **accepted item by item** (only the chosen language variant is written). A Dataset-level glossary pins fixed translations for names, companies and skills; deleting a glossary entry moves it to the Trash. Candidates are generated in batches so a long Resume does not time out, and "Translation preview" is read-only.

> [Official docs → versions](https://magicapple123.github.io/ResumeForge-official/en/docs.html#write-versions)

---

## Export forms

The dialog starts with **Delivery pack** or **Individual files**. A pack bundles chosen formats into one zip (optionally with Delivery originals and a hash manifest); individual files export one by one with progress. Both share one layout result and Export configuration, so fields and order agree across PDF / Word / HTML / Markdown; JSON carries the full document structure with placements and typography. **Exact** preview shows the actual PDF the export engine produces; over-limit output is truncated at the cap and never silently shrinks the font. Exported PDF and Word files carry **no logo and no footer**; only the share pack's `resume.html` has the "Made with ResumeForge · date" line.

### Offline share pack

A redacted HTML / PDF plus a read-only snapshot and a comment-return file, either read-only or commentable. Commentable packs support object annotations: import the returned `annotations.json`, mark each resolved or ignored, and re-link annotations whose object changed. Annotations never enter any applying artifact.

### Resume history

Every generated and hand-written Resume is kept, can be favorited, filtered by source and Job link, annotated and exported again. One Job can link several Resumes, and Job ↔ Resume navigation works both ways.

> [Official docs → export](https://magicapple123.github.io/ResumeForge-official/en/docs.html#export-forms)

---

## External resumes

**What it is:** Resume Center → "External resumes" uploads a PDF / Word / txt / Markdown Resume made elsewhere and keeps a **read-only snapshot**: the original previews and saves as-is, and its extracted text gets a text-level check (placeholders, numbers, contact details, length, weak wording, plus keyword coverage when a JD is present — no total score). **When to use it:** you want feedback on a Resume you did not build here, or material for a mock interview ("Use for interview"). **One boundary:** it is never converted into an editable Resume, never enters the workbench, and never takes part in export or automatic applying; deleting it sends it to the Trash. Field detail: [official docs → Resume Center](https://magicapple123.github.io/ResumeForge-official/en/docs.html#generate-center).

---

## The apply desk

> Only the apply desk and the Web form visit recruiting sites. Both require explicit configuration and an explicit start — there is no unattended run.

### Collect

Collect Jobs by keyword and city in the background; site filters (job type, salary, experience, education, industry, company size, funding stage) are read from the site itself, labeled with their source and checked before use — unchecked values are marked "not applied". Collection keeps running when you change pages, can be paused and notifies you when finished. The "Auto collect" settings are now one card with a foldable pacing summary.

### Apply

Confirm Jobs, start the apply-desk browser in its own window and **scan in once** yourself; only Jobs whose source is inside a recruiting site are accepted. You can choose Chrome, Edge or a custom browser path. Each Job has progress plus pause / resume / stop, repeated failures trip a circuit breaker, and failures can be diagnosed. The queue's "reference score + admission" are merged into one **Match** column, and the dedicated browser is a two-line card. The apply desk connects over CDP to a browser you signed into yourself and stores no password, cookie, token or verification code.

### Submitted and delivery receipt

On a **successful** apply record, click "I've submitted": it adds an "applied" tracker entry (never downgrades a later stage), schedules a follow-up 7 days later and freezes a delivery snapshot. The **receipt** turns that snapshot into an inspectable record — which Resume version went out, to whom, which export artifact and page count, which fields were filled, Fact-ledger doubts and the manual steps still missing. Three states: **waiting on you > has doubts > ready**.

> [Official docs → apply desk](https://magicapple123.github.io/ResumeForge-official/en/docs.html#apply)

---

## Login status

**What it is:** the apply browser, the Web form browser and the portal cookie are three independent logins. The panel at the top of the apply desk gives each one a row with **Check**, **Log in again** (browser rows really open the login page; the cookie row gives a paste box) and **Check all** (in series, so two browsers never fight for focus). **When to use it:** before applying or filling a form, instead of discovering an expired login from a failed run. **One boundary:** opening the panel only reads the cache — it never checks automatically, because a check opens a browser window. When no login signal can be read it says **Unknown**, not "Expired"; the same source is not checked twice within 60 seconds. Field detail: [official docs → login status](https://magicapple123.github.io/ResumeForge-official/en/docs.html#apply-login-status).

---

## Web form

Use a **separate dedicated browser** to fill corporate forms. Type a URL and press Enter to open a new tab and manage URL history without clobbering pages you already have open; the address bar has no magnifier button. The initial screen is three horizontal action cards plus "How to fill" / "Recently filled" columns, and the toolbar sticks flush to the content area.

- Two modes: read the whole page and confirm each value, or click a field and confirm a suggestion next to it;
- **It fills, it never submits**, and passwords / verification codes are never filled. It only writes text-like controls — dropdowns, radio buttons, checkboxes and date pickers are listed as "needs your click";
- Unrecognized fields can be handed to the AI, which receives **page text and field names only, never your Profile values**;
- At the end you see a success rate (fields filled / readable fields) and can export redacted diagnostics without Resume values.

### Relaxed mode (off by default)

Once you explicitly enable it, relaxed mode matches unrecognized text inputs (including Custom Fields) by label and context and clicks dropdown / popover options with strict matching and read-back verification. Low-confidence candidates are left unticked; consents still need your confirmation; date pickers and file uploads are never touched. **Relaxed matching can pick wrong — proofread after filling.**

### Learnt while filling

Both entry points can remember a field ResumeForge did not know: batch mode shows one summary prompt (everything ticked and "General" by default), while point-and-fill shows "Remember this" beside each box. Each entry chooses **General** / **Scenario** / **This time**. The only destination is the **Web form profile** — Resume Fields are never learnt, and passwords, verification codes and other people's details are intercepted. Everything stays local and is never read during Resume generation.

> [Official docs → Web form](https://magicapple123.github.io/ResumeForge-official/en/docs.html#webform)

---

## Job tracker

One record per company walks from "applied → screening → assessment → interview → offer". Jobs applied through the apply desk are recorded automatically; paste an email, text message or screenshot to recognize progress and preview it before writing. Status moves forward only (rejections excepted), and ordinary auto-acknowledgements are not read as interviews. Records can be exported as CSV / JSON.

**Follow-up sweep:** with Settings → "Assistant & AI behaviour" → "Task cards" on, a background check looks at active applications with no update for over 7 days. 7–21 days produces a **follow-up list card**, over 21 days a **confirm-status card** (the two never overlap), at most 5 companies per card. The card only states facts ("N days since you applied; no status change recorded") and never claims the other side replied. Marking a company "contacted / they replied / stop following up" records only your decision and never changes tracker status.

> [Official docs → Job tracker](https://magicapple123.github.io/ResumeForge-official/en/docs.html#tracker)

---

## Referrals / reminders / Interview notes

### Referral management

Record the referrer, contact, relationship, channel, referral code and note images. The list is color-coded by status, and the **referral conversion rate** is derived from the Job tracker: reaching interview or later counts as a conversion.

### Calendar reminders

Set reminders for applications, interviews and referrals; they fire locally and are color-coded by urgency (overdue / within 24 hours / within 3 days / later). Home shows upcoming reminders with a compact month view. New reminders default to "1 hour later", validate that the time is in the future and keep related fields in a collapsed area; the list has an overdue marker and a time-range filter (all / overdue / today / later).

### Interview notes

Capture real interview experience (company, Job, questions, retrospective), search it and open the full text from a card. Notes can be written back into Resume improvements.

> [Official docs → reminders](https://magicapple123.github.io/ResumeForge-official/en/docs.html#reminder)

---

## Interview prep: question bank, mock interview, deep dive

### Personalized question bank

Generates basics / project deep-dive / questions-for-HR per Job, with a reference answer for any single question. Real interview questions can be used to reverse-engineer Resume edits.

### Mock interview

Set the Job, difficulty and interviewer style, then answer round by round while the interviewer comments and probes; the report gives per-dimension scores and advice. **Rounds** are now **Auto (default)** or a specified 3–12; interviewer style and custom persona share one group, and filling in a persona disables style with an explanation (the persona takes priority). You can pause a round (the timer stops), continue a session and inspect history without polluting the workbench; Job-side material now only offers "choose from records".

In a **realtime voice call**, the interviewer is read aloud by cloud TTS (default voice Cherry), synthesized sentence by sentence with the next one prefetched. If synthesis fails, times out or credentials are missing, the app falls back to the browser voice **and says why on screen**. Nine parameters (voice / rate / volume / pause threshold / auto-send / barge-in sensitivity and others) are stored locally, apply immediately and can be reset. With auto-send off, each transcript becomes an **editable bubble** you can fix, re-say (latest segment only) or discard; a submitted answer can be **revised and re-asked**.

**Interview camera** is off by default: it records video only (no audio), stays on this machine, is excluded from backups and expires after 7 days. Up to 12 frames sampled every 15 seconds go to the configured model for presence feedback; the report's "Camera and expression (experimental)" section does not count toward the total.

### Interview deep dive

See Fact ledger → Interview deep dive above: criteria fixed before the question, and "verified / partly verified / unverified / contradictory" instead of a score.

> [Official docs → interview](https://magicapple123.github.io/ResumeForge-official/en/docs.html#interview) · [interview guide](https://github.com/magicapple123/ResumeForge/blob/main/docs/INTERVIEW_GUIDE.md)

---

## Job assistant

The assistant answers in streaming chat, can be linked to a Job / Resume / Profile and knows the local time and weekday. It can look up reminders, referrals, Interview notes, the knowledge base and analytics, and **only writes data when you explicitly ask**. **Web search** is a permission, not an automatic first query: the model decides whether to search; depth is Summary (0 pages), **Standard (2 pages, default)** or In-depth (5 pages); Tavily / Jina Reader are optional sources that send nothing without a key, and results carry dates. **Session-only** settings can override preferences for one conversation.

### Toutou bubble and conversations

Single-click the **Toutou** bubble to open the assistant, double-click for the clipboard (snippets stored only in your local browser). Sidebar and floating chats keep separate histories. Conversations can be renamed, pinned, favorited, grouped, archived, exported as Markdown or saved to the Material library. A separate switch controls whether text selection floats an action bar; turning it off leaves the bubble itself and click-to-open intact.

### Skills

Create, import and edit Skills (a prompt plus knowledge files) in Workbench → Skills: import a single `.md` as a prompt or a `.zip` with knowledge files. Skills are now **enabled per conversation**: a new conversation starts with none, you tick chips / "+ Skill" in the input area, up to 8 at a time, and a selected skill applies **only to the next message** — tick again for each message. The library's "enabled" column and switch are gone. Creating or modifying a Skill still always asks for confirmation, and compaction summaries carry the prompts of skills you used.

### Data permissions

The old binary "assistant relaxed mode" is replaced by four tiers in Settings → "Assistant & AI behaviour": **view only / relaxed read / can edit / full access**. The input area can override them for the current conversation; relaxed or full access shows an amber notice and the first switch into a write tier asks once for confirmation. API keys are never sent in any mode, and skills always keep their own confirmation step.

> [Official docs → assistant](https://magicapple123.github.io/ResumeForge-official/en/docs.html#assistant)

---

## Assistant memory

**What it is:** the assistant can remember seven kinds of job-search fact across conversations; each item can be edited, deleted or set to "never use" (disabled, not deleted, gray and restorable). **When to use it:** when you are tired of repeating the same constraints — note that automatic extraction is off by default, so you choose what is remembered. **One boundary:** "Don't remember this conversation" means neither read nor write memory for that chat, and a message that used memory shows "Referenced N memories" below it, expandable to inspect. Field detail: [official docs → assistant](https://magicapple123.github.io/ResumeForge-official/en/docs.html#assistant).

---

## Job preferences

**What it is:** Settings → "Assistant & AI behaviour" → "Job preferences" stores long-term constraints — target role family, cities, salary floor, work mode, employment type, excluded companies and industries, banned words, length, tone, availability, this-conversation-only and other kinds (13 in all). **When to use it:** a new conversation should not start from zero. **One boundary:** one entry equals one value you confirmed on the card ("always" or "this conversation only") — the assistant saying "noted" does not count; entries can be edited, trashed or rolled back one version, and preferences **only constrain the assistant, never Resume content or the Fact ledger**. Field detail: [official docs → assistant](https://magicapple123.github.io/ResumeForge-official/en/docs.html#assistant).

---

## Knowledge base and Material library

| | Knowledge base | Material library |
| --- | --- | --- |
| Holds | Written, reusable content: interview summaries, Resume tips, strategy, company and industry knowledge | Loose material: certificates, portfolio items, links, notes, with attachments |
| Organization | Categories, tags and Markdown previews | Cards with details; a "File copies" tab |
| Operations | Search, add, edit, delete (to Trash) | Central management; click a card for details |
| Assistant | Can search, add and edit | Can read and cite |

### File copies

The "File copies" tab shows a copy of every file you stored (images and PDFs preview inline; other types open in their system app). Copies live in the local application data directory and are rebuilt when you switch Datasets or migrate. The Material library accepts images / PDF / Word (docx) / txt / md / json / csv through one "Add attachment" entry (`.doc` asks you to save as `.docx` first); each row offers preview / copy / save as, and originals are kept. Scans with no text layer are recognized according to the recognition engine and can return text; a scanned PDF with no extractable text warns but can still be saved.

### Expression library

Save wording you like (results / methods / outcomes / summaries), search by keyword, type, language and Job tag, and insert it into another Resume in one click (it becomes a new Entry you can keep editing).

> [Official docs → material library](https://magicapple123.github.io/ResumeForge-official/en/docs.html#materials)

---

## Job search analytics

The analytics sidebar has four themes:

| Theme | Content |
| --- | --- |
| Conversion and blockers | Funnel, active / no update for 7+ days / no next step; channel conversion, time from applied to current stage (median), same-company repeat applications and stop-loss list, Resume version effect with sample size, weekly application goal, generation cost in tokens and time |
| Timing and pace | Monthly trend, weekday distribution, reminders by urgency |
| Channels and destinations | Referral conversion, most-applied companies |
| Resume and health | Open items in Resumes and the Fact ledger |

Every chart is its own block with its own title and definition; trends cover 1 / 3 / 6 months, the board fetches a full 12 months in one request with segmented navigation, and **Export CSV** writes UTF-8 with BOM so Excel opens Chinese columns correctly. "Stalled" now means no change of status since the last update. Records without an application date are named rather than counted as zero.

> [Official docs → analytics](https://magicapple123.github.io/ResumeForge-official/en/docs.html#analytics)

---

## Trash

**24 kinds** of content go to the Trash first, including Jobs, candidate Jobs, Resumes, Apply records, claims, Material library items, assistant conversations, referrals, reminders, Interview notes, share packs, Web form fill records, expression assets, Plans, Custom Sections, Custom Fields, Profile Entries, question-bank history, retrospective history, knowledge base and glossary. The two newest kinds are **Job preferences** and **External resumes**. Batch restore / permanent delete and one-item restore are supported; only a second confirmation really destroys anything.

> [Official docs → trash](https://magicapple123.github.io/ResumeForge-official/en/docs.html#trash)

---

## Data and privacy

This tool handles ID numbers, phone numbers, company names and Resume text, so the boundaries come first:

- **Everything stays on your machine by default.** The main database is `resume_forge.db` in the local data directory; attachments, photos, fonts and backups are in the same directory; export, rendering and PDF generation are local. Local semantic search downloads a model once (about 110–126 MB, SHA-256 verified) and keeps Profile text on the machine.
- **Requests leave only when you configure a target and trigger the action.** Photos are never sent to a model. Scans go to DeepSeek OCR or the provider chosen in the recognition engine settings — the old wording "only to providers you configured yourself" is no longer accurate. Interview camera frames go to your configured model, and recordings stay local and out of backups. The "External connections" page lists 7 credentials and 4 system sources with masked keys; clearing a value in place removes it immediately and changes take effect at once.
- **Two paths visit recruiting sites:** the apply desk and the Web form, both over CDP to a browser you signed into yourself, with no password, cookie, token or verification code stored. Web form fills but never submits.
- **Backups no longer leak keys.** "Exclude API keys" strips model, ASR and search keys; login state is never included. Share packs can be redacted in one click; exported PDF / Word carry no logo or footer.
- **It listens on the loopback address only.** There is no account or permission system; do not expose it to a LAN or the internet.

### Do I need to be online?

No. Apart from the two recruiting-site paths and generation actions you trigger (including the assistant's web search), everything works offline; a local model keeps even generation on your machine. Any semantic-search failure — download, checksum, offline, invalid key, HTTP errors — falls back to keyword search, and Settings states the reason.

### Where are API keys stored?

In the local SQLite `app_setting` table. On **Windows** keys are DPAPI-encrypted (bound to user and machine); on other platforms they remain in plaintext. Normal reads return a mask and a temporary reveal is available only from a page connected directly to the local back end. The Settings → "Outbound preview" shows what is about to leave and **Model usage** shows calls and tokens per task / model. Security issues go through [SECURITY.md](https://github.com/magicapple123/ResumeForge/blob/main/SECURITY.md), never a public issue.

> [Official docs → privacy](https://magicapple123.github.io/ResumeForge-official/en/docs.html#privacy-save)

---

## More

- Full field reference: [user guide](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md)
- Concise list of all features: [README feature table](https://github.com/magicapple123/ResumeForge/blob/main/README.md#-features) (83 items)
- Installation, startup and uninstall: [Quick Start](Quick-Start)
- Backup, upgrades and rollback: [Troubleshooting and upgrade](Troubleshooting-and-Upgrade)
- Frequent questions: [FAQ](FAQ)
