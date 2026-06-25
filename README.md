<div align="center">

# 🧠 TalentMatch AI

### AI-Powered Resume Screening & Candidate Ranking Platform

**Stop reading resumes manually. Let AI rank your candidates.**

[![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Neon PostgreSQL](https://img.shields.io/badge/Neon-Serverless_PostgreSQL-00E699?style=for-the-badge&logo=postgresql&logoColor=white)](https://neon.tech/)
[![AI Powered](https://img.shields.io/badge/AI_Powered-Sentence_Transformers-FF6B6B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/sentence-transformers)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com/)

</div>

---

## 📌 Project Overview

Hiring teams waste **hundreds of hours** manually reading resumes. Studies show recruiters spend an average of **7 seconds** per resume — missing qualified candidates and creating bias. TalentMatch AI eliminates this bottleneck.

**TalentMatch AI** is a full-stack, production-grade recruitment intelligence platform that uses **semantic AI** to automatically screen, score (0–100), and rank candidates against a job description. Recruiters upload a JD and up to 50 resumes, and TalentMatch AI delivers ranked shortlists with detailed skill-gap analysis, hiring recommendations, and interactive analytics — all in seconds.

### The Problem It Solves

| Without TalentMatch AI | With TalentMatch AI |
|------------------------|---------------------|
| ⏱️ Hours of manual resume reading | ⚡ Candidates ranked in seconds |
| 🎲 Subjective, inconsistent scoring | 📊 Objective, reproducible AI scores |
| 🔍 Easy to miss qualified candidates | ✅ Every resume analyzed equally |
| 📋 No structured insights | 🧠 Skill gap + strengths + weaknesses |
| 🗂️ Data scattered across tools | 🗄️ Centralized in Neon PostgreSQL |

---

## ✨ Key Highlights

<table>
<tr>
<td align="center"><b>🤖 AI Resume Screening</b></td>
<td align="center"><b>🔗 Semantic Matching</b></td>
<td align="center"><b>⚡ FastAPI Backend</b></td>
</tr>
<tr>
<td>Multi-factor AI scoring using sentence embeddings, skill analysis, experience matching, and project relevance</td>
<td>384-dimensional vector embeddings via <code>all-MiniLM-L6-v2</code> compute true semantic similarity beyond keyword matching</td>
<td>Async FastAPI backend with SQLAlchemy ORM, JWT auth, rate limiting, and auto-generated OpenAPI docs</td>
</tr>
<tr>
<td align="center"><b>🎨 Next.js Frontend</b></td>
<td align="center"><b>🐘 Neon Serverless PostgreSQL</b></td>
<td align="center"><b>📊 Analytics Dashboard</b></td>
</tr>
<tr>
<td>React 19 + Next.js 15 App Router with Tailwind CSS, Framer Motion animations, Radix UI components, and full dark mode</td>
<td>Serverless Postgres from Neon powers all persistent storage — scales to zero on idle, instant branching for dev/prod parity</td>
<td>Score distributions, hiring funnel, skill gap heatmaps, and candidate comparison — all rendered with Recharts</td>
</tr>
</table>

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Next.js 15, React 19, TypeScript | App Router SSR/CSR hybrid frontend |
| **Styling** | Tailwind CSS, Framer Motion, Radix UI | Responsive UI with animations |
| **State** | Zustand | Lightweight global state management |
| **Backend** | FastAPI, Python 3.11+ | High-performance async REST API |
| **ORM** | SQLAlchemy 2.x | Type-safe database access layer |
| **Database** | **Neon Serverless PostgreSQL** | Cloud-native persistent storage |
| **AI / NLP** | Sentence Transformers, spaCy, TF-IDF | Semantic matching & resume parsing |
| **Auth** | JWT (python-jose), bcrypt | Stateless token authentication |
| **File Parsing** | PyMuPDF, python-docx | PDF and DOCX resume extraction |
| **Deployment** | Vercel + Render + Neon | Fully managed cloud stack |

---

## 🚀 How It Works

TalentMatch AI turns the traditional, slow hiring funnel into an intelligent, automated pipeline:

```
📋 Job Description                    📄 Resumes (up to 50)
     │                                       │
     ▼                                       ▼
 ┌─────────────────────────────────────────────────┐
 │              JD & Resume Parsing                │
 │  spaCy NLP extracts: skills, experience,        │
 │  education, projects, keywords                  │
 └──────────────────────┬──────────────────────────┘
                        │
                        ▼
 ┌─────────────────────────────────────────────────┐
 │           AI Embedding Generation               │
 │  sentence-transformers/all-MiniLM-L6-v2         │
 │  → 384-dim vectors for JD + each resume         │
 └──────────────────────┬──────────────────────────┘
                        │
                        ▼
 ┌─────────────────────────────────────────────────┐
 │            Multi-Factor Scoring                 │
 │  Semantic Similarity  ×50  (cosine distance)    │
 │  Skill Match          ×20  (required coverage)  │
 │  Experience Match     ×15  (years comparison)   │
 │  Education Match      ×10  (degree level)       │
 │  Project Relevance    ×5   (portfolio check)    │
 └──────────────────────┬──────────────────────────┘
                        │
                        ▼
 ┌─────────────────────────────────────────────────┐
 │         Stored in Neon PostgreSQL               │
 │  Scores, embeddings, insights, rankings         │
 │  persisted with full audit trail                │
 └──────────────────────┬──────────────────────────┘
                        │
                        ▼
 ┌─────────────────────────────────────────────────┐
 │         Ranked Results Dashboard                │
 │  📊 Score breakdown  🏆 Hire recommendations    │
 │  🔍 Skill gap report 📥 CSV/Excel export        │
 └─────────────────────────────────────────────────┘
```

### Step-by-Step User Flow

| Step | Action | What Happens |
|------|--------|-------------|
| **1. Upload JD** | Paste text or upload PDF/DOCX | FastAPI parses requirements, extracts skills, generates embeddings |
| **2. Upload Resumes** | Drag & drop up to 50 files | PyMuPDF/python-docx extracts structured candidate data |
| **3. Run AI Analysis** | Click "Analyze" | Scoring engine runs all 5 factors per candidate |
| **4. View Rankings** | Dashboard auto-ranks candidates | Sorted by composite score with ✅/⚠️/❌ recommendations |
| **5. Drill Down** | Click any candidate | Full score breakdown, strengths, weaknesses, skill gaps |
| **6. Export** | Download results | Formatted CSV or Excel with all scores and insights |
| **7. Analytics** | View analytics tab | Score distributions, funnel visualization, team-level insights |

---

## 🐘 Powered by Neon Serverless PostgreSQL

TalentMatch AI uses **[Neon](https://neon.tech)** as its primary database in production — not as an afterthought, but as a foundational infrastructure choice.

### Why Neon?

Traditional PostgreSQL requires provisioning always-on servers. For a recruitment platform that sees bursty, unpredictable usage — a recruiter might upload 50 resumes at once, then not touch the platform for days — Neon's serverless architecture is the right fit.

| Neon Feature | How TalentMatch AI Benefits |
|---|---|
| **Serverless scaling** | Database scales to zero during idle periods, no wasted compute costs |
| **Instant branching** | Development, staging, and production databases from the same logical cluster |
| **Connection pooling** | Handles the connection bursts from FastAPI's async workers without config overhead |
| **Managed PostgreSQL** | Full Postgres compatibility — SQLAlchemy ORM works unchanged vs. local Postgres |
| **SSL by default** | Secure connections enforced out of the box (`?sslmode=require`) |
| **Sub-second cold start** | Even after idle scale-down, queries resume in milliseconds |

### What's Stored in Neon

Every piece of application state lives in Neon PostgreSQL:

```sql
-- Recruiters and authentication sessions
users                 → id, email, hashed_password, created_at

-- Job descriptions with extracted NLP data
job_descriptions      → title, content, required_skills[], preferred_skills[],
                        required_experience_years, parsed_keywords[], embedding_vector

-- Candidate profiles extracted from resumes
candidates            → name, email, resume_text, years_of_experience,
                        education_level, projects[], certifications[], embedding_vector

-- Normalized skill entries (many-to-one)
candidate_skills      → candidate_id, skill_name, proficiency_level

-- AI scoring results and recommendations
analysis_results      → candidate_id, jd_id, total_score, skills_score,
                        experience_score, education_score, keyword_score,
                        project_score, embedding_similarity, recommendation,
                        matched_skills[], missing_skills[], strengths[],
                        weaknesses[], ai_summary, rank, created_at
```

### Neon in the Deployment Stack

```
Developer Machine
      │
      │ push
      ▼
  GitHub Repo
      │
      ├──────────────────────► Vercel (Frontend - Next.js)
      │                              │
      │                              │ HTTPS API calls
      │                              ▼
      └──────────────────────► Render (Backend - FastAPI)
                                     │
                                     │ SQLAlchemy + SSL
                                     ▼
                              Neon PostgreSQL
                           (Serverless, auto-scaling)
```

Setting up the Neon database takes under 2 minutes:

```bash
# 1. Create a free project at https://neon.tech
# 2. Copy your connection string — it looks like:
DATABASE_URL=postgresql://user:password@ep-xxx.us-east-1.aws.neon.tech/talentmatch?sslmode=require

# 3. SQLAlchemy connects to it identically to local Postgres:
engine = create_engine(DATABASE_URL)
```

No special drivers, no configuration changes. Neon speaks standard PostgreSQL.

---

## 🏗️ Production Architecture

```mermaid
graph TB
    subgraph Client["🌐 Client Layer"]
        Browser["Browser / Mobile"]
    end

    subgraph Frontend["🎨 Frontend — Vercel"]
        Next["Next.js 15<br/>React 19 + TypeScript"]
        Tailwind["Tailwind CSS<br/>Framer Motion<br/>Radix UI"]
        Zustand["Zustand State"]
    end

    subgraph Backend["⚙️ Backend — Render"]
        FastAPI["FastAPI<br/>Python 3.11+"]
        Auth["JWT Auth<br/>bcrypt"]
        AI["AI Scoring Engine<br/>sentence-transformers<br/>spaCy · TF-IDF"]
        Parser["Resume Parser<br/>PyMuPDF · python-docx"]
        ORM["SQLAlchemy ORM"]
    end

    subgraph Database["🐘 Database — Neon"]
        Neon["Neon Serverless<br/>PostgreSQL"]
        Tables["users · job_descriptions<br/>candidates · candidate_skills<br/>analysis_results"]
    end

    subgraph Storage["📁 File Storage"]
        Files["Resume Files<br/>PDF · DOC · DOCX"]
    end

    Browser -->|HTTPS| Next
    Next -->|REST API calls| FastAPI
    FastAPI --> Auth
    FastAPI --> Parser
    Parser --> AI
    AI --> ORM
    ORM -->|SSL connection| Neon
    Neon --- Tables
    Parser --> Files
    FastAPI --> Files
```

---

## 🤖 AI Scoring Algorithm

The scoring engine combines **semantic vector similarity** with **deterministic rule-based matching** into a single composite score:

```
Final Score (0–100) =
  Embedding Similarity    × 50%  →  semantic meaning alignment
  + Skill Match           × 20%  →  required skills coverage
  + Experience Match      × 15%  →  years of experience gap
  + Education Match       × 10%  →  degree level comparison
  + Project Relevance     ×  5%  →  portfolio technology overlap
```

### Score Breakdown (out of 100)

| Component | Weight | Max Points | Method |
|-----------|--------|------------|--------|
| Skills Match | 40% | 40 | Exact + fuzzy skill matching |
| Experience Match | 25% | 25 | Year-ratio with partial credit |
| Education Match | 15% | 15 | Degree-level hierarchy map |
| Keyword Similarity | 10% | 10 | JD keyword presence scan |
| Project Relevance | 10% | 10 | Technology overlap in projects |

### Semantic Embedding Details

- Model: **`sentence-transformers/all-MiniLM-L6-v2`** (384-dimensional vectors)
- Both resume text and JD are converted to dense vectors
- **Cosine similarity** captures semantic meaning, not just keyword overlap
- Graceful fallback chain: sentence-transformers → TF-IDF → keyword overlap

### Hiring Recommendations

| Score Range | Recommendation | Meaning |
|-------------|----------------|---------|
| ≥ 85 | 🟢 **Highly Recommended** | Strong match, prioritize for interview |
| 70–84 | 🔵 **Recommended** | Good fit, worth interviewing |
| 50–69 | 🟡 **Consider** | Partial match, assess specific gaps |
| < 50 | 🔴 **Not Recommended** | Significant misalignment |

---

## 📁 Project Structure

```
talentmatch-ai/
├── frontend/                    # Next.js 15 + React 19 + TypeScript
│   ├── src/
│   │   ├── app/                 # App Router pages
│   │   │   ├── page.tsx         # Landing page
│   │   │   ├── login/           # Login page
│   │   │   ├── register/        # Register page
│   │   │   └── dashboard/       # Protected dashboard
│   │   │       ├── page.tsx     # Dashboard home
│   │   │       ├── upload/      # JD + resume upload wizard
│   │   │       ├── candidates/  # Candidate list + detail view
│   │   │       ├── analytics/   # Analytics dashboard (Recharts)
│   │   │       └── compare/     # Side-by-side candidate comparison
│   │   ├── components/          # Reusable React components
│   │   ├── lib/                 # API client, utilities
│   │   ├── store/               # Zustand state management
│   │   └── types/               # TypeScript definitions
│   ├── tailwind.config.ts
│   └── package.json
│
└── backend/                     # FastAPI + SQLAlchemy
    ├── app/
    │   ├── main.py              # FastAPI app entry point + CORS
    │   ├── config.py            # Settings (Pydantic BaseSettings)
    │   ├── database.py          # SQLAlchemy engine + Neon connection
    │   ├── models/              # ORM model definitions
    │   ├── schemas/             # Pydantic request/response schemas
    │   ├── routers/             # API route handlers
    │   │   ├── auth.py          # POST /auth/register, /auth/login
    │   │   ├── jd.py            # POST/GET /jd (job descriptions)
    │   │   ├── resumes.py       # POST /resumes/upload (multipart)
    │   │   ├── analysis.py      # POST /analyze/{jd_id} (AI scoring)
    │   │   ├── analytics.py     # GET /analytics/{jd_id}
    │   │   └── export.py        # GET /export/csv, /export/excel
    │   ├── services/            # Core business logic
    │   │   ├── resume_parser.py # PyMuPDF + spaCy extraction
    │   │   ├── jd_parser.py     # JD text/file parsing + NLP
    │   │   ├── ai_scorer.py     # AI scoring engine (5-factor)
    │   │   └── export_service.py# CSV/Excel generation
    │   └── utils/
    │       ├── security.py      # JWT + bcrypt password hashing
    │       └── file_handler.py  # Upload validation + storage
    ├── scripts/
    │   └── seed.py              # Demo data seeding script
    ├── uploads/                 # Local file storage (dev)
    ├── requirements.txt
    └── Dockerfile
```

---

## 🌟 Features

| Feature | Description |
|---------|-------------|
| 🔐 **JWT Authentication** | Secure recruiter login/register with 24h token lifetime |
| 📤 **Bulk Resume Upload** | Drag-and-drop up to 50 resumes (PDF/DOC/DOCX) simultaneously |
| 🤖 **AI Scoring Engine** | 5-factor scoring using sentence-transformers + rule-based NLP |
| 📊 **Analytics Dashboard** | Score distributions, skill gaps, hiring funnel — powered by Recharts |
| 🏆 **Candidate Ranking** | Automatic rank assignment with ✅/⚠️/❌ hire recommendations |
| 🔍 **Skill Gap Analysis** | Per-candidate breakdown of matched vs. missing required skills |
| ⚖️ **Candidate Comparison** | Side-by-side comparison of up to N candidates across all metrics |
| 📥 **Export** | Formatted CSV and Excel export with complete score data |
| 🌙 **Dark Mode** | Full dark/light theme with system preference detection |
| 📱 **Responsive Design** | Mobile-first layout that works across all screen sizes |
| ⚡ **API Documentation** | Auto-generated Swagger UI and ReDoc at `/docs` and `/redoc` |

---

## ⚙️ Setup & Installation

### Prerequisites

- **Node.js** 18+ and npm
- **Python** 3.11+
- **Neon account** (free tier at [neon.tech](https://neon.tech)) — or local PostgreSQL 14+
- **Docker** (optional, for containerized setup)

---

### 🐍 Backend Setup

```bash
# 1. Navigate to backend directory
cd backend

# 2. Create and activate virtual environment
python -m venv venv
source venv/bin/activate       # macOS/Linux
venv\Scripts\activate          # Windows

# 3. Install Python dependencies
pip install -r requirements.txt

# 4. Download spaCy NLP model (~12MB)
python -m spacy download en_core_web_sm

# 5. Configure environment variables
cp .env.example .env
# Edit .env — set DATABASE_URL to your Neon connection string
# and generate a secure SECRET_KEY

# 6. Start the development server
uvicorn app.main:app --reload --port 8000
```

The API will be available at `http://localhost:8000`
- 📚 **Swagger UI**: `http://localhost:8000/docs`
- 📖 **ReDoc**: `http://localhost:8000/redoc`
- ❤️ **Health Check**: `http://localhost:8000/health`

---

### ⚛️ Frontend Setup

```bash
# 1. Navigate to frontend directory
cd frontend

# 2. Install Node.js dependencies
npm install

# 3. Configure environment
cp .env.local.example .env.local
# Edit: NEXT_PUBLIC_API_URL=http://localhost:8000

# 4. Start the development server (Turbopack enabled)
npm run dev
```

Frontend will be available at `http://localhost:3000`

---

### 🐳 Docker Setup (Full Stack)

```bash
# From the project root:

# 1. Configure backend environment
cp backend/.env.example backend/.env
# Set DATABASE_URL to your Neon connection string

# 2. Build and start all services
docker-compose up --build

# Services started:
# ● Frontend  →  http://localhost:3000
# ● Backend   →  http://localhost:8000
# ● (Database hosted on Neon — no local Postgres container needed)
```

---

### 🌱 Seed Demo Data

```bash
cd backend
python scripts/seed.py

# Creates:
# ✅ Demo recruiter: demo@talentmatch.ai / demo123456
# ✅ 1 sample job description (Senior Full Stack Engineer)
# ✅ 4 sample candidates with full AI analysis results
```

---

## 🔑 Environment Variables

### Backend (`backend/.env`)

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | Neon/PostgreSQL connection string | `postgresql://...` |
| `SECRET_KEY` | JWT signing secret (generate a strong random key in production) | `change-me-...` |
| `ALGORITHM` | JWT algorithm | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime | `1440` (24h) |
| `UPLOAD_DIR` | Local file storage path | `uploads` |
| `MAX_FILE_SIZE_MB` | Maximum resume file size | `10` |
| `EMBEDDING_MODEL` | Sentence Transformer model name | `all-MiniLM-L6-v2` |
| `USE_OPENAI_EMBEDDINGS` | Use OpenAI embeddings instead of local | `false` |
| `OPENAI_API_KEY` | OpenAI API key (optional enhancement) | — |
| `USE_S3_STORAGE` | Use AWS S3 for file persistence | `false` |

### Frontend (`frontend/.env.local`)

| Variable | Description | Default |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Backend API base URL | `http://localhost:8000` |

---

## 📡 API Reference

All endpoints are prefixed with `/api/v1/`. Full interactive documentation at `/docs`.

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/auth/register` | — | Register new recruiter account |
| `POST` | `/auth/login` | — | Authenticate and receive JWT |
| `GET` | `/auth/me` | ✅ | Get current user profile |
| `POST` | `/jd/` | ✅ | Create job description from text |
| `POST` | `/jd/upload` | ✅ | Create job description from file |
| `GET` | `/jd/` | ✅ | List all job descriptions |
| `GET` | `/jd/{id}` | ✅ | Get a specific job description |
| `POST` | `/resumes/upload` | ✅ | Upload resumes (multipart/form-data) |
| `GET` | `/resumes/{jd_id}/list` | ✅ | List resumes for a JD |
| `GET` | `/resumes/download/{id}` | ✅ | Download original resume file |
| `POST` | `/analyze/{jd_id}` | ✅ | Trigger AI analysis for a JD |
| `GET` | `/analyze/candidates/{jd_id}` | ✅ | Get ranked candidate results |
| `GET` | `/analyze/candidate/{id}` | ✅ | Get detailed candidate analysis |
| `GET` | `/analytics/{jd_id}` | ✅ | Get analytics and aggregated stats |
| `GET` | `/export/csv/{jd_id}` | ✅ | Export results as CSV |
| `GET` | `/export/excel/{jd_id}` | ✅ | Export results as formatted Excel |
| `GET` | `/health` | — | Service health check |

---

## 🗄️ Database Schema

All tables are stored and managed in **Neon Serverless PostgreSQL**:

```sql
-- Recruiter accounts
users
  id, email, hashed_password, full_name, is_active, created_at

-- Job descriptions with parsed NLP data
job_descriptions
  id, user_id, title, company, content, required_skills,
  preferred_skills, required_experience_years, required_education,
  parsed_keywords, embedding_vector, created_at

-- Candidates extracted from uploaded resumes
candidates
  id, jd_id, filename, name, email, phone, linkedin_url, github_url,
  resume_text, years_of_experience, education_level, current_role,
  projects, certifications, embedding_vector, created_at

-- Skill entries per candidate (normalized)
candidate_skills
  id, candidate_id, skill_name, proficiency_level

-- AI scoring results (the core output)
analysis_results
  id, candidate_id, jd_id, total_score, skills_score, experience_score,
  education_score, keyword_score, project_score, embedding_similarity,
  recommendation, matched_skills, missing_skills, strengths,
  weaknesses, ai_summary, rank, created_at
```

---

## 🚀 Deployment

TalentMatch AI is built for the modern managed cloud stack — no server configuration required.

### Frontend → Vercel

```bash
# Option 1: CLI deployment
cd frontend
npm run build
npx vercel --prod

# Option 2: Connect GitHub repo to Vercel dashboard
# Set environment variable:
#   NEXT_PUBLIC_API_URL = https://your-backend.onrender.com
```

### Backend → Render

1. Create a new **Web Service** on [Render](https://render.com)
2. Connect your GitHub repository
3. Set **Root Directory**: `backend`
4. **Build Command**: `pip install -r requirements.txt && python -m spacy download en_core_web_sm`
5. **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
6. Add all environment variables from `backend/.env.example`

### Database → Neon PostgreSQL

Neon handles all database infrastructure — no provisioning, no patching, no connection management.

```bash
# 1. Create a free account at https://neon.tech
# 2. Create a new project named "talentmatch-ai"
# 3. Copy the connection string from the dashboard:
DATABASE_URL=postgresql://user:password@ep-xxx.us-east-2.aws.neon.tech/talentmatch?sslmode=require

# 4. Set this as DATABASE_URL on Render
# 5. SQLAlchemy auto-creates all tables on first startup
```

> **Why Neon for production?**
> Neon's serverless model means TalentMatch AI pays for what it uses. The recruitment platform has inherently unpredictable traffic — a recruiter might run 50 analyses at 9am and nothing until tomorrow. Neon's auto-scaling and scale-to-zero means zero idle waste, while still delivering sub-second query performance when it matters.

---

## 🔒 Security

| Concern | Implementation |
|---------|---------------|
| **Password storage** | bcrypt hashing via `passlib` — salted, one-way |
| **Authentication** | JWT with HS256 signing, 24h expiry |
| **Database connections** | SSL enforced on all Neon connections (`?sslmode=require`) |
| **SQL injection** | Prevented by SQLAlchemy ORM parameterization |
| **File uploads** | Extension + MIME-type validation, size limits enforced |
| **CORS** | Configurable allowed origins in `config.py` |
| **Input sanitization** | Filename sanitization, regex validation on all inputs |
| **Container security** | Docker containers run as non-root user |
| **Rate limiting** | `slowapi` middleware limits requests per IP |

---

## 🧪 Testing

```bash
cd backend

# Install test dependencies
pip install pytest pytest-asyncio httpx

# Run the test suite
pytest tests/ -v

# Smoke test the running API
curl http://localhost:8000/health
# → {"status": "healthy", "version": "1.0.0"}
```

---

## 📝 Technical Notes & Assumptions

1. **Embedding model cold start**: The `all-MiniLM-L6-v2` model (~90MB) is downloaded on first startup and cached. Subsequent starts are instant.
2. **Resume parsing accuracy**: NLP extraction is heuristic-based. Complex multi-column PDF layouts or scanned images may reduce extraction fidelity.
3. **File storage**: Local filesystem by default in development. AWS S3 integration is fully stubbed in `file_handler.py` and can be activated by setting `USE_S3_STORAGE=true`.
4. **spaCy model**: `en_core_web_sm` must be downloaded post-install (included in the Dockerfile for production builds).
5. **Neon connection pooling**: Neon supports PgBouncer-compatible connection pooling. For high-concurrency workloads, use the `-pooler` connection string endpoint provided in the Neon dashboard.
6. **OpenAI embeddings**: The scoring engine has an optional upgrade path to use OpenAI's `text-embedding-ada-002` model. Set `USE_OPENAI_EMBEDDINGS=true` and provide `OPENAI_API_KEY`.

---

## 🤝 Contributing

Contributions are welcome! Please follow the standard GitHub flow:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes with clear, descriptive commits
4. Run tests: `pytest tests/ -v`
5. Push your branch: `git push origin feature/your-feature-name`
6. Open a Pull Request with a clear description of your changes

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for full details.

---

<div align="center">

**Built with ❤️ using Next.js, FastAPI, and Neon Serverless PostgreSQL**

[🐘 Try Neon Free](https://neon.tech) · [📚 FastAPI Docs](https://fastapi.tiangolo.com) · [⚡ Next.js Docs](https://nextjs.org/docs)

</div>
