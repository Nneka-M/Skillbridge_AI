# SkillBridge AI Service

## What is SkillBridge?

SkillBridge is a career development tool that helps people figure out exactly what they need to learn to land their dream job.

You upload your CV, pick a role you want (e.g. "AI/ML Engineer"), and SkillBridge reads your resume, compares it against real job market data from hundreds of actual job postings, and tells you:

- **How competitive you are right now** — a score out of 100 showing how well your current skills match what employers are actually hiring for
- **What's holding you back** — the specific skills you're missing, ranked by how often they appear in real job listings (so you know what to learn first)
- **What you already have** — a clear breakdown of your existing skills and qualifications
- **Where you stand** — whether you're at entry, mid, or senior level for that role, and a plain-English summary of your profile

Think of it as a brutally honest career coach that's read thousands of job descriptions so you don't have to.

---

## Technical Overview

A two-part AI-powered career development tool:

- **`app.py`** — Gradio frontend deployed to Hugging Face Spaces. Provides a UI for uploading a CV (PDF/DOCX), selecting a target role, and displaying AI-driven analysis results.
- **FastAPI backend** — Handles AI processing via Gemini and vector search via Qdrant. Exposes REST endpoints consumed by the Gradio app and other clients.

---

## app.py — Gradio Frontend

Pings the backend on load to warm it up (Render free tier spins down on inactivity), then lets users:

1. Upload a CV (PDF or DOCX)
2. Select a target role from a predefined list
3. Click **Analyze My Resume** to get back:
   - **Employability Score** — circular gauge with match label (Strong Match / Developing / Needs Work)
   - **Skill Gaps** — prioritized list (CRITICAL → LOW) with market demand % and reasoning
   - **Your Skills** — extracted skills by category + education
   - **Profile Summary** — experience level (Beginner / Intermediate / Advanced) and summary text

**Run locally:**
```bash
python app.py
```

**Environment:**
- `AI_SERVICE_URL` — URL of the FastAPI backend (default: `https://your-service.onrender.com`)

---

## FastAPI Backend

**Run:** `uvicorn main:app --reload --port 8001`

### Endpoints

#### Resume Analysis
- **POST** `/v1/analyze-resume`  
  CV file upload + target role. Returns employability score, matched/missing skills, experience level, education, and summary.

#### Skill Gap Analysis
- **POST** `/v1/analyze-skill-gap`  
  Current skills → target role. Returns prioritized gaps with learning stages.

#### Roadmap Generation
- **POST** `/v1/generate-roadmap`  
  Target role + experience level. Returns learning roadmap with stages and milestones.

#### Code Review
- **POST** `/v1/review-code`  
  Code submission. Streams review as SSE events. Final `complete` event contains structured JSON (issues, strengths, suggestions).

#### Copilot (Chat)
- **POST** `/v1/chat` — Send message, get response
- **GET** `/v1/chat/{id}` — Get session info
- **DELETE** `/v1/chat/{id}` — Clear session

### Environment
- `GEMINI_API_KEY` — Required
- `QDRANT_URL` — Vector DB (default: `http://localhost:6333`)

All responses follow standard contract format: `{ status, data, error }`.
