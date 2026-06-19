# AssessAI — Technical Wiki & Project Documentation

> Last updated: June 2026 | Status: MVP In Progress | Team: VESIT

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture Decision Records](#2-architecture-decision-records)
3. [System Architecture](#3-system-architecture)
4. [Database Schema](#4-database-schema)
5. [API Reference](#5-api-reference)
6. [Frontend Structure](#6-frontend-structure)
7. [AI Agent Design](#7-ai-agent-design)
8. [Environment Setup](#8-environment-setup)
9. [What's Done](#9-whats-done)
10. [What's In Progress](#10-whats-in-progress)
11. [Roadmap (v2+)](#11-roadmap-v2)
12. [Known Issues & Decisions Pending](#12-known-issues--decisions-pending)

---

## 1. Project Overview

**AssessAI** is an AI-powered assessment and feedback automation tool for teachers. It reduces the time teachers spend on administrative work (grading, feedback, progress reports) by using LLM agents to handle the heavy lifting.

### The Core Problem
Teachers spend ~40% of their time on administrative tasks — grading papers, writing feedback, generating progress reports. This time should go to students.

### What We're Building (MVP)
A web app where a teacher can:
- Upload a batch of student answer sheets (PDF or text)
- Define a rubric (criteria + max marks per criterion)
- Get AI-generated scores + personalized feedback per student
- Navigate through answers page by page
- Store everything persistently per assignment

### What We're NOT Building in MVP
- Mobile app
- Parent-facing portal
- Handwriting recognition (OCR for handwritten sheets)
- Multi-teacher institutions / admin panel
- RAG over curriculum documents (v2)

---

## 2. Architecture Decision Records

ADRs explain *why* we made key technical choices. Future teammates shouldn't have to guess.

### ADR-001: Python (FastAPI) over Node.js for backend
**Decision:** FastAPI  
**Reason:** The `anthropic` Python SDK is first-class. Python also has better PDF/document parsing libraries (`pdfplumber`, `python-docx`). FastAPI gives us automatic `/docs` (Swagger UI) which is invaluable for a small team testing endpoints without Postman.  
**Trade-off:** Team needs to learn Python async (`async/await`) patterns.

### ADR-002: Claude API only (not OpenAI + Claude)
**Decision:** Claude (Anthropic) as the sole LLM provider for MVP  
**Reason:** Managing two LLM providers adds complexity for no clear MVP benefit. Claude is better at nuanced, long-form feedback generation. OpenAI can be added later for specific tasks (e.g., vision for handwritten sheets).  
**Trade-off:** No redundancy if Anthropic has downtime.

### ADR-003: Supabase over raw PostgreSQL
**Decision:** Supabase  
**Reason:** Team already has experience with Supabase. Gives us auth, database, storage, and RLS out of the box. Avoids managing a separate DB server.  
**Trade-off:** Supabase free tier has row limits; need to monitor.

### ADR-004: Skip RAG for MVP
**Decision:** No RAG (Retrieval-Augmented Generation) in v1  
**Reason:** RAG requires a vector store, an embedding pipeline, and chunking logic — significant complexity for beginner devs. The MVP rubric-based grading is already valuable without it. RAG will be added in v2 using pgvector (built into Supabase).  
**Trade-off:** The AI won't be able to reference curriculum documents when grading in v1.

### ADR-005: React (Vite) for frontend
**Decision:** React + Vite + plain CSS (no Tailwind for MVP)  
**Reason:** Team knows React from previous projects. Vite is fast. Keeping plain CSS reduces cognitive load for MVP.  
**Trade-off:** No design system; consistency depends on the team.

---

## 3. System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        FRONTEND                          │
│              React (Vite) — port 5173                   │
│   Login → Landing → Grading UI → Feedback View          │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTP (fetch / axios)
                        ▼
┌─────────────────────────────────────────────────────────┐
│                     BACKEND (FastAPI)                    │
│                      port 8000                           │
│                                                          │
│  /auth        — login, register, session                 │
│  /assignments — CRUD for assignments + rubrics           │
│  /submissions — upload answers, trigger grading          │
│  /grade       — Claude grading agent                     │
│  /feedback    — Claude feedback agent                    │
│  /docs        — Auto Swagger UI (free from FastAPI)      │
└───────────┬──────────────────────┬──────────────────────┘
            │                      │
            ▼                      ▼
┌───────────────────┐   ┌──────────────────────────┐
│   Supabase DB     │   │     Claude API            │
│   (PostgreSQL)    │   │  claude-sonnet-4-6        │
│                   │   │  Grading + Feedback       │
│  teachers         │   │  agents                   │
│  assignments      │   └──────────────────────────┘
│  submissions      │
│  students         │
└───────────────────┘
```

### Request Flow: Grading an Answer

```
Teacher uploads PDF
        ↓
Frontend sends file to POST /submissions/upload
        ↓
Backend extracts text (pdfplumber)
        ↓
Backend saves raw text to Supabase (submissions table)
        ↓
Teacher sets rubric in UI → clicks "Grade"
        ↓
Frontend calls POST /grade/{submission_id}
        ↓
Backend fetches submission + rubric from Supabase
        ↓
Backend calls Claude API with structured prompt
        ↓
Claude returns JSON: { score, breakdown, feedback, tips }
        ↓
Backend saves result to Supabase
        ↓
Frontend displays feedback to teacher
```

---

## 4. Database Schema

> Supabase project: to be created  
> All tables have Row Level Security (RLS) enabled

```sql
-- TEACHERS (auth users)
create table teachers (
  id          uuid primary key default gen_random_uuid(),
  name        text not null,
  email       text unique not null,
  created_at  timestamptz default now()
);

-- ASSIGNMENTS (one per exam/task)
create table assignments (
  id          uuid primary key default gen_random_uuid(),
  teacher_id  uuid references teachers(id) on delete cascade,
  title       text not null,
  question    text not null,
  rubric      jsonb not null,
  -- rubric shape: { criteria: [{ name, max_marks, description }] }
  created_at  timestamptz default now()
);

-- STUDENTS
create table students (
  id          uuid primary key default gen_random_uuid(),
  teacher_id  uuid references teachers(id),
  name        text not null,
  roll_no     text
);

-- SUBMISSIONS (one per student per assignment)
create table submissions (
  id              uuid primary key default gen_random_uuid(),
  assignment_id   uuid references assignments(id) on delete cascade,
  student_id      uuid references students(id),
  answer_text     text,           -- extracted from PDF
  raw_file_url    text,           -- Supabase storage URL
  total_score     numeric,
  max_score       numeric,
  breakdown       jsonb,          -- per-criterion scores
  feedback        text,           -- AI-generated
  improvement_tips jsonb,         -- array of strings
  graded_at       timestamptz,
  created_at      timestamptz default now()
);

-- RAG DOCUMENTS (v2 — for curriculum context)
-- create table rag_documents (
--   id          uuid primary key default gen_random_uuid(),
--   teacher_id  uuid references teachers(id),
--   filename    text,
--   embedding   vector(1536),    -- pgvector
--   chunk_text  text,
--   created_at  timestamptz default now()
-- );
```

### Rubric JSON shape (example)
```json
{
  "criteria": [
    { "name": "Accuracy", "max_marks": 4, "description": "Factual correctness of the answer" },
    { "name": "Clarity", "max_marks": 3, "description": "How clearly the answer is expressed" },
    { "name": "Depth", "max_marks": 3, "description": "Level of detail and analysis shown" }
  ]
}
```

---

## 5. API Reference

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/login` | Email + password login → returns JWT |
| POST | `/auth/register` | Create teacher account |

### Assignments
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/assignments` | List all assignments for logged-in teacher |
| POST | `/assignments` | Create new assignment with rubric |
| GET | `/assignments/{id}` | Get single assignment |
| DELETE | `/assignments/{id}` | Delete assignment |

### Submissions
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/submissions/upload` | Upload PDF → extract text → create submission |
| GET | `/submissions/{assignment_id}` | List all submissions for an assignment |
| GET | `/submissions/{id}` | Get single submission with feedback |
| POST | `/grade/{submission_id}` | Trigger AI grading for a submission |

### RAG (v2 — not built yet)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/rag/upload` | Upload curriculum PDF → chunk → embed → store |
| GET | `/rag/documents` | List uploaded RAG documents |

---

## 6. Frontend Structure

```
frontend/
├── src/
│   ├── pages/
│   │   ├── Login.jsx          ← email/username/password form
│   │   ├── Landing.jsx        ← product landing, go to dashboard
│   │   └── GradingUI.jsx      ← main grading workspace
│   ├── components/
│   │   ├── RubricBuilder.jsx  ← add/remove criteria rows
│   │   ├── AnswerViewer.jsx   ← shows extracted answer text
│   │   ├── PageNavigator.jsx  ← prev/next page buttons
│   │   ├── FeedbackPanel.jsx  ← shows AI output
│   │   └── RAGUploader.jsx    ← upload context docs (v2)
│   ├── context/
│   │   └── AuthContext.jsx    ← global auth state
│   ├── api/
│   │   └── client.js          ← all fetch calls to FastAPI
│   └── App.jsx                ← routes: / → /login → /grade
```

### Page Flow
```
/ (Landing)
    ↓ "Get Started"
/login
    ↓ authenticated
/dashboard
    ↓ select or create assignment
/grade/:assignmentId
    ↓ after grading
/results/:submissionId
```

---

## 7. AI Agent Design

### Grading Agent

**Input:** question, rubric (criteria array), student answer text  
**Output:** structured JSON with score breakdown + feedback  
**Model:** `claude-sonnet-4-6`  
**Location:** `backend/agents/grader.py`

**Prompt strategy:** System prompt sets the teacher persona. User prompt contains the question, rubric, and answer. JSON-only response enforced via explicit instruction (no markdown fences).

### Feedback Agent (v1.5)
Will be a separate call that takes the grading output and generates a longer, student-friendly feedback letter.

### Progress Agent (v2)
Will aggregate all submissions for a student across assignments and generate a progress narrative.

---

## 8. Environment Setup

### Prerequisites
- Node.js 18+ (for frontend)
- Python 3.11+ (for backend)
- A Supabase project (free tier is fine)
- An Anthropic API key

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install fastapi uvicorn anthropic supabase pdfplumber python-multipart python-jose

# Create .env
ANTHROPIC_API_KEY=sk-ant-...
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_KEY=eyJ...
SECRET_KEY=any-random-string-for-jwt

uvicorn main:app --reload       # runs on localhost:8000
# visit localhost:8000/docs for Swagger UI
```

### Frontend
```bash
cd frontend
npm create vite@latest . -- --template react
npm install
npm run dev                     # runs on localhost:5173
```

---

## 9. What's Done

- [x] Project concept defined
- [x] Stack finalized (FastAPI + React + Supabase + Claude)
- [x] Database schema designed
- [x] API endpoints planned
- [x] Frontend page structure designed
- [x] Frontend UI prototype (Login + Landing + Grading UI)
- [x] AI grading prompt designed
- [x] Technical wiki written

---

## 10. What's In Progress

- [ ] FastAPI backend scaffold (`main.py`, routes, agents)
- [ ] Supabase project creation + schema migration
- [ ] PDF text extraction (`pdfplumber`)
- [ ] Claude grading agent integration
- [ ] Frontend ↔ Backend API wiring

---

## 11. Roadmap (v2+)

| Feature | Why | Tech needed |
|---------|-----|-------------|
| RAG over curriculum | AI can reference the actual syllabus when grading | pgvector (Supabase), embedding pipeline |
| Handwritten answer scanning | Most Indian schools use handwritten exams | OpenAI Vision API or Google Document AI |
| Bulk CSV import of students | Faster onboarding | Papaparse frontend + backend CSV parser |
| Student-facing feedback portal | Students read feedback directly | New frontend route + student auth |
| Progress reports (PDF export) | Teachers need to share with parents | ReportLab (Python PDF) |
| Multi-teacher / school admin | Scale to institutions | Role-based access control (RBAC) |

---

## 12. Known Issues & Decisions Pending

| # | Issue | Status |
|---|-------|--------|
| 1 | Auth: using Supabase Auth or custom JWT? | **Pending decision** — Supabase Auth is easier, custom JWT gives more control |
| 2 | File storage: Supabase Storage vs local disk for MVP | **Pending** — Supabase Storage preferred but adds complexity |
| 3 | What if Claude returns malformed JSON? | **Pending** — need try/except + retry logic in grader.py |
| 4 | Max file size for PDF uploads | **Pending** — suggest 10MB limit for MVP |
| 5 | Rate limiting on Claude API calls | **Pending** — need to handle 429 errors gracefully |

---

*This wiki should be updated every time a major decision is made or a feature is completed. Treat it as the single source of truth for the project.*
