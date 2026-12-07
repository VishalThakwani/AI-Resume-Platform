# AI-Resume-Platform — AI Resume Intelligence, ATS Scoring & Semantic Job Matching Engine

An end-to-end **AI Resume Analysis & Job Matching Platform** that combines **layout-aware PDF parsing**, **dense Transformer semantic embeddings**, **ATS health scoring**, and **context-grounded Generative AI** (Google Gemini) with a full-stack **ASP.NET Core 8**, **React (TypeScript)**, and **SQL Server** web application.

---

## Core Python AI / ML & NLP Architecture

Unlike legacy keyword-only ATS filters, the Python AI engine processes resumes semantically and eliminates multi-column parsing errors:

- **Layout-Aware PDF Ingestion ([`ai/pdf_parser.py`](ai/pdf_parser.py)):** Uses **PyMuPDF (`fitz`)** to extract bounding-box text blocks and sort them visually by `(page, y0, x0)` coordinates, preserving reading order across multi-column resumes before regex-based section classification (`education`, `skills`, `experience`, `projects`, `certifications`).
- **Dense Semantic Matching ([`ai/job_matcher.py`](ai/job_matcher.py)):** Encodes structured resume profiles and job descriptions into 384-dimensional dense embeddings using **`SentenceTransformers` (`all-MiniLM-L6-v2`)** and computes **cosine similarity** via **Scikit-Learn**, paired with weighted skill matching (required vs. preferred skills).
- **Automated ATS Health Scoring ([`ai/ats_analyzer.py`](ai/ats_analyzer.py)):** Evaluates contact completeness, core section coverage, and technical skill depth to generate a quantitative **0–100 ATS score** with a transparent breakdown.
- **Context-Grounded Generative AI ([`ai/gemini_analyzer.py`](ai/gemini_analyzer.py), [`ai/resume_chatbot.py`](ai/resume_chatbot.py)):** Injects verified candidate metrics, parsed skills, and job-match gaps into structured JSON contexts (`build_candidate_context`) for the **Google Gemini API (`google-genai`)** to deliver hallucination-resistant ATS gap analysis and an interactive AI Career Advisor chatbot.
- **Live Job Discovery ([`ai/job_api.py`](ai/job_api.py)):** Fetches real-time job postings via `FreeHireJobProvider` and normalizes descriptions and required skills for matching.
- **Biometric Face Authentication ([`FaceRecognitionService/main.py`](FaceRecognitionService/main.py)):** FastAPI microservice using **MTCNN**, **InceptionResnetV1 (PyTorch)**, and a **FAISS HNSW** vector index for 512-dimensional facial embedding search.

---

## System Architecture

<img width="1024" height="682" alt="image" src="https://github.com/user-attachments/assets/22890121-6c66-4466-9016-0ab859f61d8a" />


---

## Screenshots & Demo

<!-- Drag and drop your Dashboard, ATS Scorecard, Job Matcher, and AI Chatbot screenshots (or a demo .mp4) right here -->
| Candidate Dashboard | ATS Scorecard & Gap Analysis |
| :---: | :---: |
| <img width="1917" height="1032" alt="Screenshot 2026-10-09 142832" src="https://github.com/user-attachments/assets/615e80cd-af50-4b06-8820-283a40d7434d" /> | <img width="1917" height="1035" alt="Screenshot 2026-10-09 142501" src="https://github.com/user-attachments/assets/e118c543-fe4c-4255-aa79-a65bb534f29a" /> |

| Semantic Job Matching | AI Career Advisor Chatbot |
| :---: | :---: |
| <img width="1917" height="1040" alt="Screenshot 2026-10-09 142419" src="https://github.com/user-attachments/assets/6a791d91-0e9b-4f4e-a446-348019a1625f" />| <img width="1912" height="1032" alt="Screenshot 2026-10-09 142554" src="https://github.com/user-attachments/assets/c99df884-92af-47ff-80cc-fb48951132fe" /> |

---

## Tech Stack

- **AI / ML & NLP:** Python, `SentenceTransformers` (`all-MiniLM-L6-v2`), `google-genai` (Gemini API), `PyMuPDF` (`fitz`), `Scikit-Learn`, `PyTorch` (`facenet-pytorch`), `FAISS`, `FastAPI`
- **Backend API:** ASP.NET Core 8 (`net8.0`), Entity Framework Core, Microsoft SQL Server, JWT Bearer Auth, `BCrypt.Net-Next`
- **Frontend SPA:** React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons

---

## Repository Structure

```text
AI-Resume-Platform/
├── ai/                        # Python AI/ML & NLP pipeline (parser, embeddings, ATS, Gemini)
│   ├── ai_pipeline.py         # CLI entry point for end-to-end resume & job analysis
│   ├── pdf_parser.py          # PyMuPDF layout-aware block extraction & section parsing
│   ├── job_matcher.py         # all-MiniLM-L6-v2 embeddings & cosine similarity engine
│   ├── ats_analyzer.py        # Quantitative ATS scorecard (0-100)
│   ├── gemini_analyzer.py     # Context-grounded Gemini LLM gap analysis
│   ├── resume_chatbot.py      # Interactive AI career advisor
│   ├── career_recommender.py  # Role recommendation engine
│   ├── job_api.py             # FreeHire public job search integration
│   └── requirements.txt       # Python AI dependencies
├── FaceRecognitionService/    # Python FastAPI biometric service (MTCNN + ResNet + FAISS)
├── FaceRecognitionAPI/        # .NET Face Recognition service & ANN index sync
├── backend/                   # ASP.NET Core 8 Web API, EF Core DbContext & business services
└── frontend/                  # React + TypeScript + Vite + Tailwind CSS client app
```

---

## Quick Start

### 1. Run the Standalone Python AI Pipeline (CLI)
```bash
cd ai
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

# Set your Gemini API key
# PowerShell: $env:GEMINI_API_KEY="your_api_key"
# Bash: export GEMINI_API_KEY="your_api_key"

python ai_pipeline.py
```

### 2. Run the Full-Stack Web Application
**Backend (ASP.NET Core 8 + SQL Server):**
```bash
cd backend/src/ResumeAnalysis.Api
dotnet run
```
**Frontend (React + Vite):**
```bash
cd frontend
npm install
npm run dev
```
Then open `http://localhost:5173` in your browser.
