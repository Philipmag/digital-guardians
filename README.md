# 🛡️ Digital Guardians

[![CI](https://github.com/Philipmag/digital-guardians/actions/workflows/ci.yml/badge.svg)](https://github.com/Philipmag/digital-guardians/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> An accessible online-safety platform for seniors: a scam-message analyzer
> and a step-by-step digital-literacy Learning Center, built to be usable by
> people aged 60–70 with no technical background.

## What it does

Digital Guardians helps seniors check whether a suspicious email, text or
social message is a scam, and teaches them how to stay safe online. A senior
pastes a message into the analyzer and gets a plain-English verdict
(safe / suspicious / scam), the warning signs found, and calm, concrete next
steps — no jargon, no alarming language. The Learning Center walks through
email basics, passwords, spotting scams and safe browsing one small step at a
time, with progress indicators, text-to-speech narration, adjustable text
size and high-contrast mode throughout.

## Results

- **92% scam-detection accuracy** in the pilot with **15 seniors**
  (verify: the labelled test set behind this figure is not in this repo —
  see "Current status" below).
- **$5,000 Impact Microgrant** from Service Corps Canada.
- Built and led by **Philip Magok** — Project Manager and Program Lead,
  **September 2025 – January 2026** — as a five-session digital-literacy
  course including an AI-literacy module (verify: the taught course was five
  sessions; the Learning Center in this repo holds 11 self-paced tutorials
  in 4 categories and does not include the AI-literacy module — confirm
  where that module lives).
- Philip Magok, Trent University, B.Sc. Computer Science and Business
  Administration, GPA 3.3, graduating May 2027.

## Current status — read before you run it

- **The frontend works standalone.** Open `index.html` and the analyzer and
  Learning Center run entirely in the browser (see "How it works").
- **The backend API is not connected to the frontend yet.** There is no
  `fetch()` call to the API anywhere in the frontend, and the backend's
  GPT-4 step is designed but not wired up: `aiAnalyzer.js` holds the prompt
  and response schema, but the live call is commented out and analysis
  currently falls back to the rule engine. The API is real and runnable, and
  its rule-based analysis works — it just isn't what the page you open uses.
- **No live demo.** There is no deployed instance linked here.
- **No seed data.** The database schema creates empty tables; tutorials,
  alerts and glossary entries need to be added before those endpoints return
  anything (see "How to run").

## How it works

```
Senior pastes a message
        │
        ▼
┌─────────────────────────────┐
│  Frontend (script.js)       │  in-browser rule engine: 9 pattern
│  ScamDetectionEngine        │  groups (urgency, authority, payment,
│  safe / warning / danger    │  personal-info requests, links, sender,
└─────────────────────────────┘  greetings, grammar, threats)
        │  (no backend call yet — see above)
        ▼
┌─────────────────────────────┐
│  Backend API (Express)      │  POST /v1/analyze
│  1. ruleEngine.js           │  weighted rules → verdict + confidence
│  2. aiAnalyzer.js           │  GPT-4 deep analysis (designed, not
│     (fallback: rules)       │  connected — returns rule result today)
│  3. plain-English summary   │  reassurance + what-to-do steps
└─────────────────────────────┘
        │
        ▼
  Analysis logged by SHA-256 hash only (no message content stored)
```

**The rule engine** (`backend/src/services/ruleEngine.js`) scores a message
against nine weighted indicator categories (e.g. unusual payment requests
0.30, grandparent-scam signals 0.35, threats 0.25) plus a list of known
spoofed domains, and maps the total to a verdict: score ≥ 0.70 scam,
≥ 0.40 suspicious, below 0.20 safe. It is deterministic, instant, and costs
nothing per check — which is why it runs first and why the browser version
can work offline. **The AI step** (`backend/src/services/aiAnalyzer.js`) is
designed to take over ambiguous cases with a structured prompt returning
scam type, red flags and manipulation tactics as JSON, plus a second prompt
that rewrites the verdict into reassuring plain English for a 60–70-year-old
reader; today it falls back to the rule engine.

**The Learning Center** (`learning.html` + `learning.js`) is 11 tutorials in
4 categories — Email Basics (2), Passwords (3), Spotting Scams (4), Safe
Browsing (2) — each broken into 5–6 single-action steps with a progress bar,
a "key point" per step, and optional read-aloud narration via the Web Speech
API. Tutorial content is currently hardcoded in `learning.js`; the backend
has matching `tutorials` / `tutorial_steps` / `quizzes` tables and
`GET /v1/tutorials` endpoints for a database-backed version.

**Accessibility** is built in, not bolted on: 18px base font, a text-size
cycle (normal / +25% / +50%), high-contrast toggle, text-to-speech with
speed control, full keyboard navigation, ARIA live regions that announce
results to screen readers, and preferences saved in `localStorage`.

**Privacy:** the analysis endpoint stores only a SHA-256 hash of the message
(plus verdict, score and a truncated hash of the IP) in `analysis_logs` — no
message content, no raw IP. Note: `POST /v1/report-scam` is the exception —
it stores the submitted message text and contact email as the user sends it.

## API at a glance

| Endpoint | What it does |
|---|---|
| `GET /health` | Health check |
| `POST /v1/analyze` | Analyze a message (`message_content`, `message_type`); 10/min |
| `GET /v1/tutorials` (+ `?category=` `?difficulty=`) | List published tutorials |
| `GET /v1/tutorials/:id` · `GET /v1/tutorials/:id/quiz` · `POST /v1/tutorials/:id/quiz/submit` | Tutorial, quiz, quiz answers |
| `GET /v1/alerts` · `GET /v1/alerts/:id` | Current scam alerts |
| `GET /v1/glossary` (+ `?search=` `?letter=`) | Glossary terms |
| `POST /v1/feedback` · `POST /v1/report-scam` | Feedback on a result; report a scam |
| `POST /v1/tts/generate` | Text-to-speech request (5/min; returns no audio today — the frontend uses the Web Speech API instead) |
| `POST /v1/auth/register` · `/login` · `/logout` · `/refresh` | Email/password auth; 15-min JWT access token, 30-day httpOnly refresh cookie |
| `GET` / `POST /v1/users/me/progress` | Learning progress (session-based; see note in "Current status" — no code path creates a session row yet, so saving progress needs session issuance to be finished) |

Cross-cutting: `helmet` security headers, CORS allow-list from `CORS_ORIGIN`,
global rate limit (10 requests/min), per-endpoint limits, `express-validator`
input validation, parameterized SQL throughout, bcrypt (cost 12) password
hashing, structured JSON logging (Winston), and an error handler that hides
internals in production.

## How to run

Prerequisites: Node.js ≥ 18, PostgreSQL 15+.

### Frontend (no setup)

```bash
git clone https://github.com/Philipmag/digital-guardians
cd digital-guardians

# Option 1 — open index.html directly in a browser
# Option 2 — serve it (needed if your browser blocks localStorage on file://)
python3 -m http.server 5500
# then open http://localhost:5500
```

The Learning Center is at `learning.html`.

### Backend API

```bash
cd backend
cp .env.example .env
# Edit .env and set at minimum:
#   DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/digitalguardians
#   JWT_SECRET=<a long random string — required; the server will not
#   start in production without it>
npm install

# Create the database and tables (12 tables, no seed data — tutorials,
# alerts and glossary start empty until you insert rows)
psql "$DATABASE_URL" -f src/db/schema.sql

npm start        # node src/index.js — listens on $PORT (default 3000)
npm run dev      # nodemon, for development

# Check it is up:
curl http://localhost:3000/health
# Analyze a message:
curl -X POST http://localhost:3000/v1/analyze \
  -H 'Content-Type: application/json' \
  -d '{"message_content": "URGENT: your CRA account will be closed. Pay by gift card now.", "message_type": "sms"}'
```

Notes:
- The server exits if it cannot reach Postgres (`SELECT NOW()` runs before
  it starts listening) — create the database first.
- `OPENAI_API_KEY` in `.env.example` is only needed once the AI step in
  `aiAnalyzer.js` is connected; the API runs without it today.
- `redis` is listed in `package.json` but no code uses it yet (verify:
  removing it from dependencies is safe unless a Redis-backed limiter is
  planned).
- There are no tests yet (`npm test` runs Jest with zero test files) and no
  `package-lock.json` — both worth adding before calling this done.

## Project structure

```
digital-guardians/
├── index.html            # Homepage + scam analyzer form
├── learning.html         # Learning Center page
├── script.js             # In-browser scam engine, results UI, speech, a11y wiring
├── accessibility.js      # Text size / contrast / narration controls (single owner)
├── learning.js           # Tutorial content (11 tutorials) + tutorial controller
├── styles.css / learning.css / accessibility.css
├── assets/               # Logo goes here as logo.png (currently missing — header
│                         # and footer reference it; see assets/README.txt)
├── backend/
│   ├── package.json      # Express API; scripts: start, dev, test (jest, no tests yet)
│   ├── .env.example      # All config; copy to .env (never commit .env)
│   └── src/
│       ├── index.js      # App setup: helmet, CORS, rate limits, routes, startup
│       ├── db/
│       │   ├── index.js      # pg pool + query/transaction helpers
│       │   └── schema.sql    # 12 tables: users, sessions, tutorials, steps,
│       │                     # quizzes, progress, analysis_logs, feedback,
│       │                     # alerts, glossary, scam_reports, refresh_tokens
│       ├── routes/           # analyze, tutorials, alerts, glossary, feedback,
│       │                     # tts, auth, progress
│       ├── services/
│       │   ├── ruleEngine.js # Weighted regex rules + spoof domains + scoring
│       │   └── aiAnalyzer.js # GPT-4 prompts + fallback explanations
│       ├── middleware/       # rateLimiter (global/analyze/TTS), errorHandler
│       └── utils/logger.js   # Winston structured logging
└── .github/workflows/ci.yml  # Syntax-checks backend + frontend on push/PR
```

## Approach — how it was built

**Why a static frontend plus a separate API.** The audience is seniors on
shared or older devices, so the page a senior actually opens has no build
step, no framework and no network dependency: plain HTML/CSS/JS that works
from any static host (or straight from `index.html`). The Express API holds
everything that needs a server — scoring that should stay consistent,
logging, auth and progress — behind versioned `/v1/` routes, so the frontend
can be swapped or the API deployed independently later.

**Why rules first, AI second.** The rule engine is the product's spine, not a
placeholder: it answers in milliseconds, costs nothing, works offline, and
its verdicts are explainable ("this message creates urgency; scammers do
that to make you act fast"). The AI step exists in the design for the cases
rules handle badly — novel social engineering, subtle impersonation — where a
model's judgement is worth the latency and cost. The code runs rules first
and only escalates ambiguous messages, which is the right cost/latency
trade-off for a free community tool.

**Why plain English is a feature, not copy.** Every user-facing string is
written for a 60–70-year-old non-technical reader: verdicts are "This Looks
Like a Scam", not "PHISHING DETECTED"; explanations give one reason and one
action; results end with reassurance ("You did the right thing by
checking"). The design assumes the user is anxious, not careless, and the
language follows from that.

**Why accessibility is in the code, not a plugin.** Text size, contrast and
narration are first-class state (persisted in `localStorage`, announced via
ARIA live regions, keyboard-operable) because the target users are the ones
most likely to need them. The 18px base font and one-action-per-step
tutorial design are the same decision at the layout level.

**Why hash, don't store.** Seniors paste messages that may contain account
numbers, names and phone numbers. The analysis path stores a SHA-256 hash
for duplicate detection and a truncated IP hash — enough to measure what
scams are circulating, not enough to reconstruct anyone's inbox.

**Why this stack.** Node + Express because the whole team worked in
JavaScript and the API is thin CRUD plus one scoring function; PostgreSQL
because progress, quizzes and logs are relational and the schema (JSONB for
preferences and indicators, full-text search on the glossary) fits it well;
no ORM, so the SQL stays visible and reviewable. The trade-off is that the
repo is currently two systems that look like one — a self-contained frontend
and an unconnected API — and the next step is either connecting them or
saying so plainly (see "Current status").

## Roadmap

- [ ] Connect the frontend analyzer to `POST /v1/analyze` (single verdict
      vocabulary across frontend and API) and connect the GPT-4 step.
- [ ] Add a labelled test corpus and a Jest suite for the rule engine, so
      the accuracy figure is reproducible from this repo.
- [ ] Seed data for tutorials, alerts and glossary; finish session issuance
      so progress saving works.
- [ ] Deploy the API (Railway/Render) and link the live demo here.
- [ ] Add `assets/logo.png` (referenced but missing) and fix the `#contact`
      / `#privacy` links.

## License

MIT — see [LICENSE](LICENSE).
