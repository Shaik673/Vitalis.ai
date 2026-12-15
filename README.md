# Vitalis AI

**Personal Health Intelligence Platform for Skin Diagnostics, Nutrition Analysis, and Metabolic Vitals**

[![Frontend](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%206-61DAFB?style=flat-square&logo=react&logoColor=061017)](frontend/package.json)
[![Backend](https://img.shields.io/badge/Backend-FastAPI%200.115-009688?style=flat-square&logo=fastapi&logoColor=white)](backend/app/main.py)
[![AI/ML](https://img.shields.io/badge/AI%2FML-TensorFlow%202.19%20%2B%20MediaPipe-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)](backend/requirements.txt)
[![LLM](https://img.shields.io/badge/LLM-Groq%20API-111827?style=flat-square)](backend/app/main.py)
[![Database](https://img.shields.io/badge/Database-SQLite%203-003B57?style=flat-square&logo=sqlite&logoColor=white)](backend/app/main.py)

---

## Overview

**Vitalis AI** is a full-stack personal wellness intelligence application that brings **CNN-based facial skin analysis**, **meal nutrition scoring**, **body composition and metabolic calculations**, **trend analytics**, and a **contextual AI support assistant (Vita AI)** into a single web interface.

### The Problem It Solves

Personal wellness data is typically fragmented across disconnected tools—one app for skincare tracking, another for macro estimation, and separate calculators for BMI or basal metabolic rate—making it difficult to spot cross-domain patterns or turn raw numbers into practical daily habits. Vitalis AI unifies these three health pillars under one user profile, persists analysis history in SQLite, visualizes weekly progress and category momentum, exports multi-page PDF health reports, and provides domain-aware guidance via Vita AI.

> **Disclaimer:** Vitalis AI provides general wellness insights and educational guidance, not medical diagnosis or clinical advice.

---

## Key Features

### Implemented Capabilities

| Module | Implemented Functionality | AI / Computation Engine |
| :--- | :--- | :--- |
| **Authentication & Onboarding** | Email/password sign-in and sign-up, profile setup (name, age, country, state, gender), and custom photo upload (`< 900 KB`) or generated SVG initials avatar. | FastAPI + SQLite (`users` table), SHA-256 salted password hashing, `localStorage` session state. |
| **Skin Analysis** | Photo upload (drag-and-drop / file picker) or live webcam capture with real-time face-oval alignment and 5-second auto-capture countdown. Displays overall skin score (`30–98`), 8 metric circles, interactive face-region annotations, expandable insights, and routine/lifestyle/diet recommendations. | **Client:** `@mediapipe/tasks-vision` (`FaceDetector` BlazeFace short-range).<br>**Server:** TensorFlow/Keras CNN (`backend/skin_analysis_model.h5`, MobileNetV2 base) across 8 classes, with deterministic fallback if TensorFlow is unavailable. |
| **Food Analysis** | Meal photo selection, meal description notes, and goal selection (`general health`, `fitness`, `weight management`). Visualizes calories, protein, carbs, fats, sugar, sodium, macro distribution chart, and ingredient/allergen flags. | Keyword-based nutritional estimation (`fresh`, `sweet`, `mixed` profiles) + **Groq LLM** structured JSON recommendations (`Nutrition Balance`, `Safety & Allergens`, `Goal-Based Tips`) with rule-based fallback. |
| **Body Vitals** | Computes `BMI`, `BMR`, `Body Fat %`, `Visceral Fat %`, `Estimated Body Age`, `Trunk Subcutaneous Fat %`, `Skeletal Muscle %`, and `Overall Ideal Weight` alongside a 7-day progress chart and action plan. | Mifflin-St Jeor (`BMR`), Deurenberg (`Body Fat %`), and anthropometric formulas + **Groq LLM** recommendations (`Balanced Diet`, `Exercise`, `Recovery & Lifestyle`) with rule-based fallback. |
| **Analytics Dashboard & PDF Export** | Tracks Activity Score, consistency streak, calories tracked, goal completion gauge, current vs. previous week comparison chart, category momentum, consistency heatmap, insights, badges, and filterable leaderboard. | FastAPI SQLite aggregation (`activities` + `saved_reports`) + Recharts visualizations + client-side 7-page **jsPDF** report export. |
| **Vita AI Support Widget** | Floating conversational assistant present across Home, Dashboard, Skin, Food, and Vitals views with short-term chat history and automatic awareness of the user's saved dashboard reports when relevant. | **Groq Chat Completions API** (`qwen/qwen3.8-27b` default) with live `chatbotContext` injection for personal progress queries. |
| **Community QR Integration** | Footer QR code linking to the project's Discord community invite via backend redirect. | `qrcode[pil]` PNG streaming (`GET /qr/discord`) + `307` redirect (`GET /redirect/discord`). |

### Current Implementation Scope vs. Planned Features

To reflect the codebase accurately:
- **Real AI / ML implemented today:** TensorFlow/Keras CNN image classification for skin (`skin_analysis_model.h5`), MediaPipe BlazeFace video alignment in the browser, and Groq LLM inference for food recommendations, body vitals coaching, and Vita AI support chat.
- **Heuristic / Local logic implemented today:** Food nutrition values are estimated from meal description/filename keywords rather than a food computer-vision model; dashboard weather tips and leaderboard peer entries use static/deterministic reference data combined with the user's live saved score.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React `19.0.0`, Vite `6.0.7`, Recharts `2.15.0`, Lucide React `0.468.0`, jsPDF `4.2.1`, CSS3 |
| **Backend** | Python `3.12`, FastAPI `0.115.6`, Uvicorn `0.34.0`, Pydantic (`email-validator 2.2.0`), `python-multipart 0.0.20`, Pillow `11.2.1`, NumPy `2.1.3`, `qrcode[pil] 7.4.2` |
| **AI / ML** | TensorFlow `2.19.0` (Keras `.h5` MobileNetV2 skin model), `@mediapipe/tasks-vision 0.10.35` (BlazeFace), Groq OpenAI-compatible API (`qwen/qwen3.8-27b`) |
| **Database** | SQLite 3 (`backend/vitalis.sqlite3`, auto-initialized on startup) |
| **Deployment & Tooling** | Vercel (SPA with `frontend/vercel.json` rewrites), Render (`render.yaml` & `.python-version`), GitHub |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend (React 19 + Vite)"]
        UI["Auth, Profile, Home, Analysis Pages & Dashboard"]
        MP["MediaPipe FaceDetector<br/>(Camera Alignment)"]
        Charts["Recharts Visualizations<br/>& jsPDF 7-Page Export"]
        Chat["Vita AI Support Widget"]
    end

    subgraph API["Backend (FastAPI - backend/app/main.py)"]
        Router["REST Endpoints & CORS"]
        CNN["TensorFlow / Keras CNN<br/>(skin_analysis_model.h5)"]
        Calc["Metabolic & Heuristic Engines<br/>(Vitals Formulas + Meal Scoring)"]
        QR["QR Code Generator<br/>(qrcode + Pillow)"]
    end

    subgraph Data["Storage & External Services"]
        DB[("SQLite 3<br/>users, activities, saved_reports")]
        Groq["Groq Cloud API<br/>(Chat & JSON Recommendations)"]
    end

    UI --> Router
    MP --> UI
    Charts --> UI
    Chat --> Router
    Router --> CNN
    Router --> Calc
    Router --> QR
    Router --> DB
    Calc --> Groq
    Router --> Groq
```

### AI & Analysis Pipeline Details

1. **Skin CNN Model (`backend/skin_analysis_model.h5`)**:
   - **Architecture:** `Sequential` model built on `mobilenetv2_1.00_224` (`2,257,984` non-trainable parameters) followed by `GlobalAveragePooling2D`, `Dense(128)`, `Dropout`, and `Dense(8)` (`165,000` trainable parameters; `2,422,986` total).
   - **Input / Output:** Accepts `224x224x3` RGB images normalized to `[0, 1]` and outputs probabilities for 8 classes: `clear_skin`, `oily_skin`, `wrinkle`, `dark_circles`, `chubby`, `double_chin`, `sharp_jawline`, and `attractive`.
   - **Scoring:** Computes a weighted composite score (`30–98`), classifies each attribute as `Good`, `Average`, or `Needs Attention`, and maps findings to facial region overlays and skincare recommendations.
2. **Groq LLM Integration (`backend/app/main.py`)**:
   - Reads `GROQ_API_KEY` and `GROQ_MODEL` (defaulting to `qwen/qwen3.8-27b`) from `.env` or environment variables.
   - Powers structured JSON coaching (`groq_json_recommendations`) for Food Analysis and Body Vitals, and conversational Q&A (`groq_text_reply`) for Vita AI, falling back gracefully to deterministic metric-sensitive advice if no key is configured or an API error occurs.

---

## Application Workflow

```mermaid
flowchart TD
    A["Sign In / Sign Up<br/>(/auth/signin, /auth/signup)"] --> B{"Profile Complete?"}
    B -- No --> C["Profile Onboarding<br/>(/profile)"]
    B -- Yes --> D["Home & Navigation Cockpit"]
    C --> D

    D --> E["Skin Analysis<br/>(Upload or MediaPipe Camera)"]
    D --> F["Food Analysis<br/>(Meal Notes + Goal)"]
    D --> G["Body Vitals<br/>(Height, Weight, Age, Gender)"]

    E --> H["CNN Inference (/analysis/skin)<br/>Logs activity"]
    F --> I["Nutrition Heuristic + Groq JSON<br/>(/analysis/food)"]
    G --> J["Metabolic Formulas + Groq JSON<br/>(/analysis/vitals)"]

    H & I & J --> K["Save Report (/reports/save)<br/>Persists to saved_reports"]
    K --> L["Analytics Dashboard (/dashboard/{user_id})<br/>Charts, Momentum, Streaks, PDF Export"]
    L --> M["Vita AI Assistant (/support/chat)<br/>Injects live chatbotContext"]
```

---

## Database Schema

`init_db()` automatically initializes `backend/vitalis.sqlite3` on FastAPI startup with three tables:

| Table | Purpose | Key Columns |
| :--- | :--- | :--- |
| `users` | Account credentials & profile metadata | `id`, `email` (unique), `password_hash`, `full_name`, `age`, `country`, `state`, `gender`, `avatar`, `created_at` |
| `activities` | Lightweight log of every analysis run | `id`, `user_id` (FK), `kind` (`skin`/`food`/`vitals`), `score`, `created_at` |
| `saved_reports` | Full JSON payloads saved by the user for dashboard trends & PDF export | `id`, `user_id` (FK), `kind`, `score`, `title`, `payload` (JSON), `created_at` |

---

## API Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns service health status and active SQLite database path. |
| `POST` | `/auth/signin` | Authenticates an existing user (or creates a new local record if the email is not yet registered). |
| `POST` | `/auth/signup` | Registers a new user in SQLite or returns `409` if email exists with a mismatched password. |
| `POST` | `/profile` | Updates profile details (`fullName`, `email`, `age`, `country`, `state`, `gender`, `avatar`). |
| `POST` | `/analysis/skin` | Runs `skin_analysis_model.h5` (or fallback) on an uploaded face image (`multipart/form-data`). |
| `POST` | `/analysis/food` | Estimates meal nutrition from description/image filename and generates goal-based guidance. |
| `POST` | `/analysis/vitals` | Computes BMI, BMR, body fat, visceral fat, muscle %, body age, ideal weight, and action plan. |
| `POST` | `/reports/save` | Saves a `skin`, `food`, or `vitals` report JSON payload to `saved_reports` and `activities`. |
| `GET` | `/dashboard/{user_id}` | Returns aggregated stats, weekly/comparison series, category momentum, saved reports, and `chatbotContext`. |
| `POST` | `/support/chat` | Handles Vita AI chat queries with domain awareness and optional live dashboard context injection. |
| `GET` | `/qr/discord` | Streams a generated PNG QR code linking to `{PUBLIC_API_URL}/redirect/discord`. |
| `GET` | `/redirect/discord` | Redirects (`307`) to the Vitalis AI Discord community invite. |

---

## Project Structure

```text
vitalis-ai/
├── .gitignore
├── .python-version              # Pins Python 3.12 for TensorFlow 2.19.0 compatibility
├── package.json                 # Root helper scripts (dev, backend, install:all, build)
├── render.yaml                  # Render blueprint for backend deployment
├── README.md
├── backend/
│   ├── .env.example             # Backend environment variable template
│   ├── requirements.txt         # FastAPI, Uvicorn, TensorFlow 2.19, Pillow, NumPy, qrcode
│   ├── skin_analysis_model.h5   # Pre-trained MobileNetV2-based 8-class skin CNN
│   └── app/
│       └── main.py              # FastAPI application, SQLite setup, ML & Groq logic
└── frontend/
    ├── .env.example             # Frontend environment variable template
    ├── index.html
    ├── package.json             # React 19, Vite 6, MediaPipe, Recharts, jsPDF, Lucide
    ├── package-lock.json
    ├── vercel.json              # SPA routing rewrites for Vercel
    └── src/
        ├── main.jsx             # React application, pages, charts, PDF export, Vita AI widget
        └── styles.css           # Application theme and responsive styling
```

---

## Installation & Local Setup

### Prerequisites

- **Python 3.12** (recommended; pinned in `.python-version` because `tensorflow==2.19.0` does not install on Python 3.13+/3.14)
- **Node.js 18+** and **npm**
- **Groq API Key** (optional; required for live LLM recommendations and Vita AI chat responses, otherwise rule-based fallbacks are used)

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/Shaik673/Vitalis.ai.git
cd vitalis-ai
```

**Install frontend packages:**

```bash
npm --prefix frontend install
```

**Create a Python 3.12 virtual environment and install backend packages:**

```powershell
# Windows PowerShell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
```

```bash
# macOS / Linux
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

### 2. Environment Variable Configuration

Create a root `.env` file (or export environment variables in your shell) using the templates in [`backend/.env.example`](backend/.env.example) and [`frontend/.env.example`](frontend/.env.example). Never commit `.env` files or real API keys.

#### Backend Variables

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `GROQ_API_KEY` | API key for Groq Chat Completions (optional; fallback activates if omitted) | `your_groq_api_key_here` |
| `GROQ_MODEL` | Groq model ID for recommendations & Vita AI chat | `qwen/qwen3.8-27b` |
| `HOST` | Bind host for Uvicorn | `127.0.0.1` (local) / `0.0.0.0` (prod) |
| `PORT` | Port for FastAPI server | `8000` |
| `PUBLIC_API_URL` | Public base URL used inside the `/qr/discord` QR target | `http://127.0.0.1:8000` |
| `FRONTEND_ORIGINS` | Comma-separated CORS allowed frontend origins | `http://127.0.0.1:5173,http://localhost:5173` |

#### Frontend Variables (`frontend/.env`)

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `VITE_API_URL` | Base URL of the FastAPI backend | `http://127.0.0.1:8000` |

### 3. Run Locally

**Start the Backend API (Terminal 1):**

```powershell
# Windows PowerShell (with virtual environment activated)
$env:GROQ_API_KEY="your_groq_api_key_here"
python backend\app\main.py
```

```bash
# macOS / Linux (or using Uvicorn from repository root)
export GROQ_API_KEY="your_groq_api_key_here"
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

**Start the Frontend Web App (Terminal 2):**

```bash
npm --prefix frontend run dev
```

- Web App: `http://127.0.0.1:5173`
- API Server: `http://127.0.0.1:8000`
- Interactive API Docs (Swagger UI): `http://127.0.0.1:8000/docs`
- SQLite DB: created automatically at `backend/vitalis.sqlite3`

---

## Deployment

### Frontend (Vercel)

1. Push this repository to GitHub and import it in Vercel.
2. Set **Root Directory** to `frontend`.
3. Configure build settings:
   - **Framework Preset:** `Vite`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Add environment variable `VITE_API_URL=https://your-render-backend.onrender.com` and redeploy.
5. [`frontend/vercel.json`](frontend/vercel.json) handles client-side SPA fallback routing.

### Backend (Render)

1. Create a new Blueprint in Render using [`render.yaml`](render.yaml), or create a Web Service manually from the repository root:
   - **Build Command:** `pip install -r backend/requirements.txt`
   - **Start Command:** `uvicorn backend.app.main:app --host 0.0.0.0 --port $PORT`
   - **Health Check Path:** `/health`
2. Set Render environment variables:
   - `GROQ_API_KEY=your_groq_api_key_here`
   - `GROQ_MODEL=qwen/qwen3.8-27b`
   - `HOST=0.0.0.0`
   - `PUBLIC_API_URL=https://your-render-backend.onrender.com`
   - `FRONTEND_ORIGINS=https://your-vercel-app.vercel.app` (comma-separated if including preview URLs)
3. Ensure no `PYTHON_VERSION` override conflicts with `.python-version` (`3.12`), as Render prioritizes the `PYTHON_VERSION` env var over `.python-version`.
4. Note: Render free instances may sleep on inactivity, SQLite storage is ephemeral to the local instance, and TensorFlow requires sufficient memory during build/runtime.

---

## Testing & Verification

The repository does not currently include an automated `pytest` or frontend unit test suite. Verify functionality after setup with the following checks:

1. **Frontend Production Build:**
   ```bash
   npm --prefix frontend run build
   ```
2. **Backend Health & OpenAPI Check:**
   - Start the backend and confirm `GET http://127.0.0.1:8000/health` returns `{"ok": true, ...}`.
   - Open `http://127.0.0.1:8000/docs` to inspect and test endpoints interactively.
3. **End-to-End Feature Checklist:**
   - Create an account and complete profile onboarding.
   - Run **Skin Analysis** with an uploaded image (and optionally webcam alignment) and verify `CNN model` badge and 8 metric circles appear.
   - Run **Food Analysis** and **Body Vitals**, then click **Save report** on each.
   - Open **Dashboard**, verify trends/category momentum update, and test **Export activity PDF**.
   - Open the **Vita AI** widget and verify contextual chat responses.

---

## Screenshots & Demo

> Add screenshots or a recorded walkthrough here once deployed (e.g., Auth Onboarding, Skin Face-Mesh Annotations, Food Macro Breakdown, Body Vitals Composition, and Analytics Dashboard).

| View | Description |
| :--- | :--- |
| **Auth & Onboarding** | Email sign-in/sign-up card and profile setup with custom or generated SVG avatar. |
| **Skin Analysis** | MediaPipe webcam alignment oval, CNN score circles, and facial region overlays. |
| **Food & Vitals** | Macro donut chart, allergen/safety tags, metabolic gauges, and action plans. |
| **Dashboard & PDF** | Weekly comparison area charts, consistency heatmap, leaderboard, and 7-page PDF export. |

---

## Future Enhancements

- **Vision-Based Food Recognition:** Replace keyword-based meal nutrition heuristics with a multimodal vision model or food classifier for accurate calorie and macro detection from meal photos.
- **Hardened Authentication & Sessions:** Upgrade from static-salt SHA-256 + `localStorage` state to per-user password hashing (`bcrypt`/`argon2`) and JWT or HTTP-only session authentication.
- **Production Database Migration:** Migrate from local SQLite (`backend/vitalis.sqlite3`) to managed PostgreSQL (e.g., Render PostgreSQL or Supabase) for persistent cloud storage.
- **Real-Time Integrations:** Connect a live weather API for regional skincare/activity guidance and aggregate real opt-in user scores on the community leaderboard.
- **Automated Test Suite:** Add `pytest` + FastAPI `TestClient` API tests and Playwright/Vitest frontend integration tests in CI.
