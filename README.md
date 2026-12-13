<div align="center">

# 🧠 Care Giver

### A health companion for elderly parents — no app to install.

[![HackOdisha 6.0](https://img.shields.io/badge/HackOdisha-6.0-00F5D4?style=for-the-badge)](https://hackodisha.devfolio.co)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

**Photo in. Structured history out. Reminders in their language. Alerts for their caregiver.**

[Demo](#-demo) · [Features](#-features) · [Quick Start](#-quick-start) · [How to Use](#-how-to-use) · [Architecture](#️-architecture)

</div>

---

## 📖 Table of Contents

- [The Problem](#-the-problem)
- [The Solution](#-the-solution)
- [Demo](#-demo)
- [Features](#-features)
- [Architecture](#️-architecture)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#-project-structure)
- [Quick Start](#-quick-start)
- [Environment Variables](#-environment-variables)
- [Database Schema](#️-database-schema)
- [API Reference](#-api-reference)
- [How to Use](#-how-to-use)
- [Testing](#-testing)
- [Safety Principles](#️-safety-principles)
- [Roadmap](#️-roadmap)
- [Contributing](#-contributing)
- [Team](#-team)
- [License](#-license)
- [Disclaimer](#️-disclaimer)

---

## 🎯 The Problem

**Elderly parents forget doses. Their caregivers have no clean picture of what's happening.**

Prescriptions pile up on the fridge. Lab reports vanish into WhatsApp threads. The son or daughter has to *interrupt their parent's day* to ask "did you take your BP medicine?" — and neither side enjoys it.

Existing health apps assume the elderly will:

- Install a new app
- Remember a password
- Navigate a dashboard designed for 25-year-olds

**They won't.** The elderly already live inside one app they know: **Telegram**.

---

## 💡 The Solution

**HealthMemory meets parents where they already are.**

- 🧓 **The parent** sends a photo of a prescription or lab report to a Telegram bot. No app. No password. No new UI to learn.
- 🧠 **The bot** extracts medications, doses, and lab values — stores them, remembers them, acts on them.
- ⏰ **Reminders** arrive in the parent's own language (**Hindi, Urdu, Odia, English**) — text or voice note.
- 🚨 **Missed dose?** The caregiver gets a quiet, actionable alert.
- 📊 **The caregiver** opens a web dashboard and sees six months at a glance: adherence, trends, timeline, and a body overview that pulses when a medication is logged.

> **No install. No password. No learning curve. Just a chat they already know.**

---

## 🎬 Demo

| Resource | Link |
|---|---|
| 📹 **Demo video** (2–3 min) | https://youtu.be/6fBspNxbgU4?si=1SjDea2nKS4ASJmR |
| 🚀 **Live dashboard** | https://caregiver-fawn.vercel.app/ |
| 🤖 **Telegram bot** | [@Respite_care_bot](https://t.me/Respite_care_bot) |
| 📦 **Devfolio submission** | _[Devfolio project URL]_ |

---

## ✨ Features

### 🧓 For the Parent (Telegram)

| Feature | Description |
|---|---|
| 📸 **Prescription extraction** | Photo of a prescription → structured JSON (meds, doses, schedule) |
| 🧪 **Lab report extraction** | Photo of a lab report → values with units and dates |
| ⏰ **Medication reminders** | Cron-based, sent at the right time in the right language |
| 💧 **Water reminders** | Optional, configurable |
| ✅ **One-tap confirmation** | "Taken ✅" / "Skip" inline buttons |
| 🗣️ **Voice notes** | STT-in, TTS-out *(nice-to-have)* |
| 💬 **Chat with own history** | *"Has my sugar gone up since March?"* |
| 🚨 **Red-flag escalation** | Chest pain, very high values → "call your doctor now" |

### 👨‍👩‍👧 For the Caregiver (Web)

| Feature | Description |
|---|---|
| 👥 **Patient switcher** | Toggle between parents / grandparents |
| 📊 **Lab trend charts** | One chart per lab value — Glucose, HbA1c, BP, Cholesterol |
| 💊 **Adherence panel** | 7-day taken/missed bars, per-medication status |
| 🫀 **Body overview** | SVG anatomy that pulses the affected organ when a med is clicked |
| 📜 **Timeline** | Every event (dose, lab, report) in one chronological feed |
| 💬 **Telegram mirror** | See the bot conversation without opening Telegram |
| 🔔 **Alert history** | Every missed dose and red-flag, timestamped |
| 📱 **Mobile-first** | Fully responsive, works from phone to tablet to desktop |
| 🌐 **Multi-language** | Hindi, Urdu, Odia, English |

---

## 🏗️ Architecture

```
┌─────────────────────┐
│  Parent's Telegram  │
│  (photo / text)     │
└──────────┬──────────┘
           │
           ▼
┌──────────────────────────────────────────────┐
│  Python Backend (FastAPI + python-telegram-bot) │
│                                              │
│  ┌────────────────┐    ┌────────────────┐   │
│  │ Vision LLM     │    │  APScheduler   │   │
│  │ (photo → JSON) │    │  (reminders,   │   │
│  └────────────────┘    │   missed doses)│   │
│                        └────────────────┘   │
│  ┌────────────────┐    ┌────────────────┐   │
│  │  Chat Handler  │    │  Safety Rules  │   │
│  │  (history Q&A) │    │  (never diag.) │   │
│  └────────────────┘    └────────────────┘   │
└──────────┬───────────────────────────────────┘
           │
           ▼
┌───────────────────────┐
│  Supabase (Postgres)  │
│                       │
│  users                │
│  caregivers           │
│  medications          │
│  doses                │
│  health_records       │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────────────┐
│  React Caregiver Dashboard    │
│  (Vite · Recharts · Vercel)   │
└───────────────────────────────┘
```

**AI Gateway:** All LLM calls route through [Prune](https://www.withprune.com) — one endpoint, one key, provider keys stay private.

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Bot** | Python 3.11 · `python-telegram-bot` · `APScheduler` | Telegram integration, reminders |
| **Backend API** | FastAPI · Uvicorn · Pydantic | REST endpoints for the dashboard |
| **AI (extraction)** | Vision LLM via Prune | Prescription/lab photo → structured JSON |
| **AI (chat)** | Featherless via Prune | History-grounded Q&A |
| **Database** | Supabase (Postgres + RLS) | Users, meds, doses, records |
| **Caregiver UI** | React 18 · Vite · Recharts · CSS Modules | Dashboard, charts, timeline |
| **Hosting (bot)** | Railway / Render | Always-on process for polling + cron |
| **Hosting (frontend)** | Vercel | Static deploy |
| **Languages** | Hindi · Urdu · Odia · English | Multi-lingual UX |

---

## 📁 Project Structure

```
healthmemory/
├── bot/                          # Python backend + Telegram bot
│   ├── app/
│   │   ├── main.py               # FastAPI entrypoint
│   │   ├── telegram_bot.py       # /start, photo, text handlers
│   │   ├── scheduler.py          # APScheduler jobs (reminders, missed)
│   │   ├── extraction.py         # Vision LLM → structured JSON
│   │   ├── chat.py               # History-grounded Q&A
│   │   ├── safety.py             # Red-flag rules, refusal patterns
│   │   ├── i18n.py               # Hindi / Urdu / Odia / English strings
│   │   └── db.py                 # Supabase client
│   ├── tests/
│   │   ├── test_extraction.py
│   │   ├── test_safety.py
│   │   └── fixtures/             # 5 fake prescriptions, 5 fake labs
│   ├── requirements.txt
│   ├── pyproject.toml
│   └── Dockerfile
│
├── web/                          # React caregiver dashboard
│   ├── src/
│   │   ├── components/
│   │   │   ├── PatientSwitch.jsx
│   │   │   ├── LabChart.jsx
│   │   │   ├── AdherenceBar.jsx
│   │   │   ├── BodySvg.jsx
│   │   │   ├── Timeline.jsx
│   │   │   └── TelegramFeed.jsx
│   │   ├── pages/
│   │   │   ├── Landing.jsx
│   │   │   ├── Onboarding.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── lib/
│   │   │   ├── supabase.js
│   │   │   └── format.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
│
├── .env.example
├── .gitignore
├── README.md
└── LICENSE
```

---

## 🚀 Quick Start

### Prerequisites

Before you begin, make sure you have:

- **Python 3.11+** — [Download](https://www.python.org/downloads/)
- **Node.js 20+** — [Download](https://nodejs.org/)
- **Git** — [Download](https://git-scm.com/)
- A **Telegram bot token** — from [@BotFather](https://t.me/BotFather) (takes 2 minutes)
- A **Supabase project** — [Free tier](https://supabase.com)
- A **Prune API key** — [Sign up](https://www.withprune.com/hackodisha)

### 1. Clone the repository

```bash
git clone https://github.com/nazil561/OS.git healthmemory
cd healthmemory
```

### 2. Set up the Telegram bot

1. Open Telegram, search **@BotFather**
2. Send `/newbot`
3. Give it a name (e.g., `HealthMemory Bot`) and a username (must end with `bot`, e.g., `healthmemory_bot`)
4. **Copy the token** — it looks like `7123456789:AAH...`
5. Save it for step 3

### 3. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in the values (see [Environment Variables](#-environment-variables) for what each one does).

### 4. Start the backend (Python)

```bash
cd bot
python -m venv .venv

# Linux / macOS:
source .venv/bin/activate

# Windows:
.venv\Scripts\activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```

**Expected output:**
```
INFO:     Uvicorn running on http://0.0.0.0:8001
INFO:     Bot polling started for @healthmemory_bot
INFO:     Scheduler: 4 reminder jobs loaded
```

Now open Telegram and send `/start` to your bot. It should respond with a greeting.

### 5. Start the frontend (React)

Open a **new terminal**, keep the backend running:

```bash
cd web
npm install
npm run dev
```

**Expected output:**
```
  VITE v5.x  ready in 312 ms
  ➜  Local:   http://localhost:5173/
```

Open **http://localhost:5173** in your browser. You'll see the landing page.

### 6. Verify it works end-to-end

| Step | Action | Expected |
|---|---|---|
| 1 | Open http://localhost:5173 | Landing page loads |
| 2 | Click **"Get Started"** | Onboarding form appears |
| 3 | Fill in a test patient + one medication | Redirects to dashboard |
| 4 | Click the medication row | Target organ pulses on the body |
| 5 | Send `/start` to the bot on Telegram | Bot replies with greeting |
| 6 | Send a photo of any prescription | Bot replies with extracted meds |

If any step fails, see [Troubleshooting](#-troubleshooting).

---

## 🔐 Environment Variables

Create a `.env` file at the repo root. **Never commit it.**

```env
# ─── Telegram ────────────────────────────────────
TELEGRAM_BOT_TOKEN=7123456789:AAH...           # from @BotFather
CAREGIVER_CHAT_ID=123456789                    # your Telegram user ID
BOT_LANGUAGE=english                           # english | hindi | urdu | odia

# ─── Supabase ────────────────────────────────────
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_SERVICE_KEY=eyJ...                    # backend only — NEVER expose
VITE_SUPABASE_URL=https://xxxxx.supabase.co    # exposed to frontend
VITE_SUPABASE_ANON_KEY=eyJ...                  # exposed to frontend

# ─── AI Gateway (Prune) ──────────────────────────
PRUNE_API_KEY=pn_...                           # from withprune.com dashboard
PRUNE_BASE_URL=https://api.withprune.com/v1
EXTRACTION_MODEL=gpt-4o-vision                 # or any vision model on Prune
CHAT_MODEL=featherless/llama-3-70b             # or any chat model on Prune

# ─── Backend ─────────────────────────────────────
BACKEND_PORT=8001
BACKEND_URL=http://localhost:8001
CORS_ORIGINS=http://localhost:5173             # comma-separated

# ─── Safety ──────────────────────────────────────
ENABLE_RED_FLAG_ALERTS=true
EMERGENCY_KEYWORDS=chest pain,unconscious,severe bleeding
```

> ⚠️ **Security:** `.env` is in `.gitignore`. `SUPABASE_SERVICE_KEY` and `PRUNE_API_KEY` must **never** be exposed to the frontend. Only `VITE_*` prefixed variables are bundled into the React build.

---

## 🗄️ Database Schema

Run this in the Supabase SQL editor:

```sql
-- Users (the elderly parent)
create table users (
  id uuid primary key default gen_random_uuid(),
  telegram_chat_id bigint unique not null,
  name text not null,
  age int,
  language text default 'english',
  created_at timestamptz default now()
);

-- Caregivers (the son/daughter)
create table caregivers (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references users(id) on delete cascade,
  telegram_chat_id bigint,
  name text,
  phone text,
  created_at timestamptz default now()
);

-- Medications
create table medications (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references users(id) on delete cascade,
  name text not null,
  dose text,
  schedule text,              -- "08:00,20:00" or "twice daily"
  duration_days int,
  created_at timestamptz default now()
);

-- Doses (one row per scheduled dose)
create table doses (
  id uuid primary key default gen_random_uuid(),
  medication_id uuid references medications(id) on delete cascade,
  user_id uuid references users(id) on delete cascade,
  scheduled_at timestamptz not null,
  taken_at timestamptz,
  status text default 'pending',  -- pending | taken | missed | skipped
  created_at timestamptz default now()
);

-- Health records (labs, reports, notes)
create table health_records (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references users(id) on delete cascade,
  record_type text not null,      -- lab | prescription | note | report
  title text,
  values jsonb,                   -- { glucose: 128, hba1c: 6.9, unit: "mg/dL" }
  record_date date,
  source text default 'telegram',
  raw_image_url text,
  created_at timestamptz default now()
);

-- Row-level security
alter table users enable row level security;
alter table caregivers enable row level security;
alter table medications enable row level security;
alter table doses enable row level security;
alter table health_records enable row level security;

-- Example RLS policy (per caregiver's own patient)
create policy "caregivers_own_patients" on users
  for select using (
    id in (
      select user_id from caregivers
      where telegram_chat_id = current_setting('app.caregiver_chat_id')::bigint
    )
  );
```

---

## 📡 API Reference

Base URL: `http://localhost:8001` (dev) · `https://api.healthmemory.app` (prod)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Liveness probe |
| `POST` | `/api/extract` | Extract structured data from a photo |
| `GET` | `/api/patients` | List all patients for a caregiver |
| `GET` | `/api/patients/:id` | Get one patient's profile |
| `GET` | `/api/patients/:id/doses` | Get doses (7-day, 30-day) |
| `GET` | `/api/patients/:id/labs` | Get lab trends (per metric) |
| `GET` | `/api/patients/:id/timeline` | Get chronological events |
| `GET` | `/api/patients/:id/adherence` | Get adherence percentage + bars |
| `POST` | `/api/chat` | Chat with patient's history |
| `POST` | `/api/webhook/telegram` | (Optional) Webhook mode instead of polling |

### Example: Extract a prescription

```bash
curl -X POST http://localhost:8001/api/extract \
  -H "Content-Type: multipart/form-data" \
  -F "file=@prescription.jpg"
```

**Response:**

```json
{
  "medications": [
    { "name": "Metformin", "dose": "500mg", "schedule": "08:00,20:00" },
    { "name": "Amlodipine", "dose": "5mg", "schedule": "09:00" }
  ],
  "confidence": 0.94,
  "needs_confirmation": true
}
```

---

## 🎮 How to Use

### 🧓 For the Parent (Telegram)

**1. First contact**

Send `/start` to [@Respite_care_bot](https://t.me/Respite_care_bot).

The bot asks:

```
Namaste! 🙏
What language do you prefer?
[हिंदी] [اردو] [ଓଡ଼ିଆ] [English]
```

Pick one. Then:

```
What's your name?
```

Reply with the name. Setup done.

**2. Send a prescription**

Take a photo of the prescription. Send it to the bot. The bot replies:

```
I found 3 medications:

1. Metformin 500mg — 8 AM and 8 PM
2. Amlodipine 5mg — 9 AM
3. Vitamin D3 1000IU — 1 PM

Is this correct?  [✅ Yes]  [❌ Fix]
```

Tap **Yes**. Reminders are now scheduled.

**3. Daily reminders**

At 8 AM, the bot sends:

```
Time for Metformin (500mg) 💊
[✅ Taken]  [⏭ Skip]
```

Tap **Taken**. Logged. Done.

**4. Ask about your history**

```
You: Has my sugar gone up since March?
Bot: Your fasting glucose was 156 in June, and 128 this week.
     That's a decrease of 28 mg/dL. Good progress! 
     (Not a diagnosis — discuss with your doctor.)
```

**5. Missed dose → caregiver alert**

If a dose isn't confirmed within 60 minutes of its scheduled time, the caregiver gets:

```
🚨 Ammi missed Vitamin D3 at 1 PM today.
Last taken: Dec 9.
[📞 Call]  [💬 Message]
```

---

### 👨‍👩‍👧 For the Caregiver (Web)

**1. Open the dashboard**

Visit [your Vercel URL] or `http://localhost:5173` in dev.

**2. First-time onboarding**

Fill in:

- Patient name, age, relation
- Conditions (checkboxes: Diabetes, Hypertension, COPD, etc.)
- Medications (name, dose, time, purpose)

Click **Continue**.

**3. The dashboard**

You'll see four sections:

| Section | What it shows |
|---|---|
| **Left: Profile + Meds + Telegram** | Active patient, today's doses, bot conversation mirror |
| **Center: Lab Trends** | One chart per value — switch with tabs |
| **Right: Body Overview** | SVG anatomy, orgto pulse on med click |
| **Bottom: Timeline** | Every event in chronological order |

**4. Click a medication**

Say you click **Metformin**. The dashboard:

- Pulses the **pancreas** and **liver** green (its target organs)
- Shows a toast: *"Metformin → Pancreas · Liver"*
- If the med was **missed**, it pulses red instead

**5. Switch patients**

Click **Abbu** in the top-right patient switcher. The entire dashboard updates.

**6. Reset for a demo**

Click **NEW PATIENT** in the top-right → onboarding clears → form appears again.

---

## 🧪 Testing

### Backend

```bash
cd bot
pytest -v
```

Covers:
- Prescription extraction (5 fixtures)
- Lab report extraction (5 fixtures)
- Safety rule enforcement (never diagnoses, always escalates red flags)
- Scheduler logic (missed dose detection)

### Frontend

```bash
cd web
npm test
```

Covers:
- Component rendering
- Chart data formatting
- Patient switcher state

### Linting

```bash
# Backend
cd bot && ruff check . && mypy app/

# Frontend
cd web && npm run lint
```

---

## 🛡️ Safety Principles

HealthMemory is **not a diagnostic tool**. These rules are enforced in `bot/app/safety.py` and tested in CI:

1. **Never diagnoses** — no "you have X". The bot reflects, reminds, and directs — nothing more.
2. **Red flags escalate** — chest pain, severe dizziness, glucose > 300 mg/dL, BP > 180/120 → *"Call your doctor now"* + caregiver alert.
3. **No dosage advice** — *"take an extra pill"* is **never** generated. Doctor consult only.
4. **Transparent extraction** — every extracted value is shown back for user confirmation.
5. **Data ownership** — caregiver can export (JSON) or delete all data from the dashboard.
6. **No data sale** — nothing is sent to third parties beyond Prune/Supabase for processing.
7. **Emergency routing** — if keywords like *"chest pain"* or *"unconscious"* appear, the bot replies with India's emergency number (112) before anything else.

**Every response** includes a footer: *"Not medical advice. Consult your doctor."*

---

## 🗺️ Roadmap

### Shipped (Hackathon MVP)
- [x] Telegram bot with `/start` and photo handler
- [x] Prescription/lab extraction via Vision LLM
- [x] Medication reminders via APScheduler
- [x] Missed dose → caregiver alert
- [x] Caregiver dashboard: timeline, charts, adherence, body overview
- [x] Multi-language (Hindi, Urdu, Odia, English)
- [x] Safety rules + red-flag escalation

### Planned (Post-hackathon)
- [ ] Voice notes (STT in, TTS out)
- [ ] Drug interaction warnings
- [ ] One-page PDF summary + QR for the next doctor visit
- [ ] Water tracking streaks
- [ ] WhatsApp channel (pending Meta Business API)
- [ ] On-device extraction model (privacy-first, no cloud)
- [ ] Apple Health / Google Fit integration
- [ ] Family group sharing (multiple caregivers per patient)

---

## 🤝 Contributing

This was built during HackOdisha 6.0. Contributions welcome after the event:

```bash
# 1. Fork the repo
# 2. Create a feature branch
git checkout -b feature/your-feature

# 3. Commit with clear messages
git commit -m "feat: add drug interaction warnings"

# 4. Push and open a PR
git push origin feature/your-feature
```

**Commit convention:** [Conventional Commits](https://www.conventionalcommits.org/) — `feat:`, `fix:`, `docs:`, `refactor:`, `test:`.

**Before pushing:**
- `pytest` passes (backend)
- `npm test && npm run lint` passes (frontend)
- No `.env` or secrets committed
- README updated if you add a feature

---

## 👥 Team

| Name | Role | GitHub |
|---|---|---|
| **Mohamed** | Caregiver web page · design system · frontend architecture | [@nazil561](https://github.com/nazil561) |
| **Jayesh** | AI backend · extraction · chat · safety rules | [@jayu2301](https://github.com/jayu2301) |
| **Tony** | Memory & timeline · Supabase schema · data API | _[@handle]_ |
| **Noor fathima** | Demo video· Presentation | _[@handle]_ |
| **Frosty** | Presentation . Bot Tester | [_[@FrostCodes-dev]_(https://github.com/FrostCodes-dev)|

Built at **HackOdisha 6.0** · December 12–14, 2026.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for the full text.

You are free to use, modify, and distribute this code — including commercially — as long as you retain the copyright notice.

---

## ⚠️ Disclaimer

> **SIMULATION AND AWARENESS ONLY.**
>
> HealthMemory is a **caregiver awareness tool** — **not a medical device**. It is **not intended for diagnosis, treatment, or clinical decision-making**.
>
> All extracted lab values and medication schedules are for organizational purposes only. Always verify with a licensed clinician. If the patient experiences symptoms or an emergency, **contact a clinician or emergency services immediately**.
>
> In India: **112** (emergency) · **108** (ambulance)
> In Pakistan: **1122** (Rescue) · **115** (Edhi)
>
> The developers assume **no liability** for medical outcomes resulting from use of this software.

---

<div align="center">

**Built with 🩺 and ☕ at HackOdisha 6.0**

⭐ **Star this repo if it helped you** ⭐

</div>
