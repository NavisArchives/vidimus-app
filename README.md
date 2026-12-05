# Vidimus

A review desk for regulatory, legal and translated documents. Automated checks read an uploaded PDF and flag what looks wrong, each finding anchored to the exact passage it is about; reviewers read every finding beside its text, then approve, edit, reject or comment on it, and export a record of who decided what.

**Machines flag, people decide.** A tool only proposes. Nothing counts until a reviewer approves it, and the export separates approved corrections from unreviewed suggestions. Vidimus does not certify legal or regulatory compliance.

Every name, figure and document in this repository is invented. The sample is a four-page compliance note for a fictitious custody firm, with 19 mistakes put in on purpose.

![The review desk: the document with its findings beside it](screenshots/01-desk.jpg)

## What it does

- **Real PDFs, marks in place.** Uploaded PDFs are checked (`%PDF-` signature, size limit, private storage under random file names) and their text is extracted page by page with PDF.js. Each finding's quote is matched against its page: a unique match gets a highlight box; a quote that appears twice or not at all is marked `ambiguous` or `unresolved` instead of being guessed. Image-only scans are detected and marked `OCR required`.
- **Findings beside the page, like comments in a shared document.** Each finding is a card level with its highlight, numbered like its badge, with a key (`VD-01` …). Opened, it shows the current text, the suggested wording with the changes in green, any alternative wording from another check, the explanation, comments and every decision.
- **Filters and search** by severity, type, the check that found it and status, plus keyboard control: `j`/`k` next and previous, `a` approve, `x` reject, `e` edit, `/` search, `Esc` close.
- **Team decisions with history.** Every approve, reject, edit and comment records who and when, in a per-finding history and a workspace audit feed.
- **Several checks, one card per passage.** Findings from different checks on the same passage are merged: the most urgent severity wins, every proposed wording is kept as an option, and real disagreement between checks is flagged.
- **Translation reviews.** A source PDF and its translation are compared passage by passage (untranslated text, figures that differ) and checked against reusable glossaries of preferred and forbidden terms.
- **Dashboard, Reviews, Documents** (with versions) and **Export** as CSV, Markdown, JSON or a PDF report, generated on the server from the stored decisions. The uploaded PDF itself is never altered.
- **Phone layout.** The page at full width with badges in the margin, approve and reject from a bar at the page's foot, and the findings as a full page with a way back to the document.

| | |
|---|---|
| ![Dashboard](screenshots/02-dashboard.jpg) | ![Reviews and the history of every decision](screenshots/03-reviews.jpg) |
| ![Summary and export](screenshots/04-export.jpg) | ![Documents](screenshots/05-documents.jpg) |
| ![On a phone](screenshots/06-phone.jpg) | |

## Architecture

```text
web/  React 19 + Vite  ──  /api (cookie session + CSRF header)  ──  server/  Fastify 5 on Node 22
  review desk, PDF.js canvas,                                         auth, roles, uploads, PDF extraction
  dashboard, reviews, export                                          and anchoring, review engine, exports
            \                                                                     |
             └──────────── packages/shared/  types, Zod schemas, ─────────────────┤
                           text folding, word diff, merge                         v
                                                                  SQLite (node:sqlite) + private file storage
```

| Part | Where | What it does |
|---|---|---|
| Web app | `web/` | React 19, TypeScript, React Router 7, PDF.js. The desk, dashboard, reviews, documents, glossaries, check settings and export screens; light and dark themes. |
| API server | `server/src/app.ts` | Fastify 5 REST API (`/api/auth`, `/api/documents`, `/api/reviews`, `/api/findings`, `/api/glossaries`, `/api/providers`, `/api/dashboard`, `/api/audit`); serves the built web app in production. |
| Persistence | `server/src/db/` | SQLite through Node's built-in `node:sqlite`, WAL mode, foreign keys, versioned migrations run at start-up; uploads in a private data folder. |
| PDF anchoring | `server/src/services/pdf.ts` | Validation, text and coordinate extraction, strict quote-to-page matching (`exact`, `ambiguous`, `unresolved`), OCR detection. |
| Review engine | `server/src/services/orchestrator.ts`, `server/src/providers/` | A job queue with a concurrency limit, cancellation and crash recovery. Runs the selected checks side by side; one failing check is recorded without stopping the others. Checks: a built-in local rule analyzer (figures, dates, repeated words, glossary terms, source-to-target parity; no network), LanguageTool, and optional hosted language models, enabled only by a server-side key and used only when selected for a review. |
| Exports | `server/src/services/exports.ts` | CSV, Markdown, JSON and a PDF report (`pdf-lib`) built from the stored decisions. |
| Shared logic | `packages/shared/` | Domain types, Zod schemas for API input and for every tool response, quote folding, word diffing, merging of findings. |
| Lab desk | `lab/` | The first browser-only version of the desk: one static page (`lab/v1/index.html`) with the sample inlined, built by `lab/build.py`, which refuses any finding whose quote it cannot place exactly once. It runs the live demo. |
| Translation pipeline | `pipeline/`, `desk/`, `out/`, `sample/` | Where Vidimus started: scrape a site in each language, align the text blocks, run LanguageTool, a reviewer's list and an external QA report over them, merge into one card per block, and show source and translation side by side. |

[ARCHITECTURE.md](ARCHITECTURE.md) has the data model and the security design in detail.

## Run it

Needs Node.js 22 or newer and npm 10.

```bash
npm install
npm run build
npm start                     # http://127.0.0.1:8777
```

With hot reload (API on 8777, web on 5173):

```bash
cp .env.example .env
npm run dev                   # http://localhost:5173
```

On an empty database the server seeds the invented **Oeverlicht Custody** workspace: the sample note (`lab/sample/note.pdf`), its 19 findings, a glossary and four accounts, all with the password `vidimus-dev-password`. Turn it off with `VIDIMUS_SEED_DEMO=false`.

| Account | Role | Can |
|---|---|---|
| `lena@example.com` | admin | everything, including workspace and check settings |
| `sam@example.com` | reviewer | upload, start reviews, decide, edit, comment |
| `noah@example.com` | reviewer | upload, start reviews, decide, edit, comment |
| `auditor@example.com` | viewer | read documents, reviews and exports |

New accounts can register from the sign-in screen; each gets its own workspace.

### Settings

Copy `.env.example` to `.env`; never commit `.env`.

| Variable | Default | Purpose |
|---|---|---|
| `PORT`, `HOST` | `8777`, `127.0.0.1` | where the server listens |
| `VIDIMUS_DB_PATH` | `./data/vidimus.sqlite` | database file |
| `VIDIMUS_UPLOADS_DIR` | `./data/uploads` | private PDF storage |
| `SESSION_SECRET` | development value | cookie signing secret; set 32+ random characters in production |
| `COOKIE_SECURE` | `false` | `true` behind HTTPS |
| `MAX_UPLOAD_MB` | `25` | largest accepted PDF |
| `VIDIMUS_SEED_DEMO` | `true` | seed the invented workspace on an empty database |
| `LANGUAGETOOL_URL` | unset | a LanguageTool server, e.g. `http://127.0.0.1:8081/v2/check` |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` | unset | optional hosted model checks; keys stay on the server |

Without any key, reviews run on the local rule analyzer and nothing leaves the machine. Document text goes to an outside service only when that service is configured and selected for a review; its prompt wraps the document as untrusted input, and its answer is validated before it is stored.

### Security

Passwords are hashed with salted `scrypt`; sessions are random tokens stored as SHA-256 hashes in `HttpOnly`, `SameSite=Lax` cookies; every state-changing request needs a per-session CSRF header; roles and workspace ownership are checked on every route, file downloads included; security headers and rate limiting are on.

## Tests

| Suite | Command | Count |
|---|---|---|
| Types and build | `npm run typecheck && npm run build` | 3 workspaces |
| Unit and integration (Vitest) | `npm test` | 11 tests: shared logic (5); server (6): anchoring on the sample PDF, sign-in, CSRF, roles and workspace isolation, upload checks and OCR detection, a full review through all four exports, translation pairs, a failing check, invalid tool output and recovery of interrupted jobs |
| End to end (Playwright + axe-core) | `npm run test:e2e` | 2 tests: the full desktop flow (sign in, upload, review, highlights, decisions, reload, export, accessibility, sign out) and the phone layout |
| Visual QA (Playwright) | `npm run test:visual` | 3 tests over 10 viewports and breakpoint edges, the interactive parts, dark theme, 100–200 % zoom and an empty workspace; report in `qa/visual/REPORT.md` |
| Lab and pipeline (Python) | `python3 -m unittest discover -s tests` | 21 tests (after `pip install -r requirements.txt`) |

The Playwright suites start their own server on a temporary database and use the installed Google Chrome. The end-to-end run also refreshes the captures in `screenshots/v2/`.

## Live demo

[vidimus-desk.huizengaandy.workers.dev](https://vidimus-desk.huizengaandy.workers.dev/) still runs the **lab desk** (`lab/v1/`): the same sample and the same review flow, entirely in the browser, with the sign-in, connected checks and decisions kept in local storage. The full-stack app above needs its Node server and database, and runs locally for now.

## The lab desk and the translation pipeline

```bash
./start.command                         # lab desk at http://localhost:8777/lab/v1/
python3 lab/sample/make_pdf.py          # rebuild lab/sample/note.pdf from note.html (needs Chrome)
python3 lab/build.py                    # check every quote against the PDF, rebuild lab/v1
```

The pipeline, for a French site with Dutch and English versions:

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
languagetool-server --port 8081 &       # local LanguageTool
./run.sh                                # sample site -> scrape -> checks -> out/review-nl.html, out/review-en.html
```

Optional settings: `VIDIMUS_PROJECT` (another project file instead of `project.json`), `VIDIMUS_AUTH` (`user:password` for a site behind basic auth, never stored), `VIDIMUS_CHROME` (the browser that prints PDFs), `LT_SERVER` and `LT_DELAY` (another LanguageTool server and the pause between calls).

## Limits

- Scanned PDFs are detected but not read; an OCR step is next.
- The hosted model checks are tested with mock providers and output validation only; a live run needs keys in `.env`.
- One SQLite file suits a single server and a small team; several servers would need PostgreSQL and a shared job queue.

## Commits

Conventional Commits: `type(scope): imperative lowercase summary`, at most 72 characters, no trailing period.

## License

All rights reserved. Shared for review only.
