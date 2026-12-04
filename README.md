# PlacePrep AI — Gen-AI Placement Preparation Platform

> **AI-Powered Placement Prep Platform with Hybrid RAG, ATS Resume Evaluation, and Interactive Mock Interview Simulations.**

[![CI Workflow](https://github.com/placeholder/placeprep-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/placeholder/placeprep-ai)
[![Node Version](https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen.svg)](https://nodejs.org)
[![React Version](https://img.shields.io/badge/react-19.2.7-blue.svg)](https://react.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📖 Table of Contents
1. [Overview](#-overview)
2. [Key Features](#-key-features)
3. [System Architecture](#-system-architecture)
4. [RAG Pipeline Explanation](#-rag-pipeline-explanation)
5. [Setup & Installation](#-setup--installation)
   - [Environment Variables](#environment-variables)
   - [MongoDB Atlas Indexes](#mongodb-atlas-indexes)
   - [Database Seeding](#database-seeding)
6. [Docker & Local Deployment](#-docker--local-deployment)
7. [Cloud Deployment Notes](#-cloud-deployment-notes)
8. [Available Scripts](#-available-scripts)
9. [API Reference](#-api-reference)
10. [Evaluation & Capstone Benchmarks](#-evaluation--capstone-benchmarks)
11. [Privacy & Security Notes](#-privacy--security-notes)
12. [Known Limitations & Future Scope](#-known-limitations--future-scope)

---

## 🌟 Overview
**PlacePrep AI** is an intelligent placement companion built to eliminate hallucination in campus placement preparation. By anchoring generative AI to verified placement guides, interview archives, and ATS rubrics through a **Hybrid RAG architecture**, PlacePrep AI provides students with citations they can verify, company blueprints they can trust, and realistic interview simulations.

---

## 🚀 Key Features
- **Strict Grounded Q&A (RAG)**: Multi-source citation markers `[n]` verified directly against indexed chunks. Refuses out-of-KB questions with 100% accuracy.
- **Dual-Engine ATS Resume Analyzer**: Combines deterministic rule-based scoring (action verbs, quantifiable metrics, formatting traps) with LLM feedback.
- **Company Preparation Hub**: Targeted intelligence on TCS, Amazon, Infosys, Accenture, Wipro, and Cognizant with curated questions and blueprints.
- **State-Machine Mock Interviews**: Turn-based technical and HR interviews with rubric scoring and downloadable debrief reports.
- **Student Quality Feedback & Decay**: Thumbs up/down student signals automate chunk flagging, penalizing or burying inaccurate chunks.
- **Admin KB Manager**: Ingest PDFs, DOCX, and Markdown documents with chunk inspection, live search, filtering, and re-ingestion.

---

## 🏛 System Architecture

```mermaid
graph TD
    User["👨‍🎓 Student / Admin Browser"] -->|"React 19 SPA (Vite + Nginx)"| UI["Frontend Client"]
    UI -->|"HTTP / SSE (Cookie Auth)"| API["Express API Gateway"]

    subgraph "Backend Services"
        API --> Guard["Helmet + CORS + RateLimit + Lockout"]
        Guard --> QP["Query Processor & Intent Analyzer"]
        QP --> Emb["Local Embedding Engine (all-MiniLM-L6-v2)"]

        subgraph "Hybrid Retrieval Core"
            Emb -->|"384-d Dense Vector"| VS["Atlas Vector Search (Cosine)"]
            QP -->|"Token Keywords"| KS["Atlas Text Search (BM25)"]
            VS --> RRF["Reciprocal Rank Fusion (RRF k=60)"]
            KS --> RRF
        end

        RRF --> Rerank["Cross-Encoder Reranker (Top-K)"]
        Rerank --> PB["Grounding Prompt Builder (Citations [n])"]
        PB --> LLM["LLM Provider (Groq LLaMA 3 / Gemini)"]
        LLM --> CP["Citation Validator & Streamer"]
    end

    CP -->|"Answer + [n] Citations"| UI
    API -->|"CRUD + Vector Chunks"| DB[("MongoDB Atlas Database")]
```

---

## 🔬 RAG Pipeline Explanation

1. **Query Analysis**: Identifies target company, intent (technical vs behavioral), and query complexity.
2. **Dense Vectorization**: Generates 384-dimensional dense vectors using Xenova Transformers locally on CPU/memory without external network latency.
3. **Hybrid Search**: Simultaneously queries the vector index (semantic similarity) and keyword text index (exact matching on acronyms and role codes).
4. **Reciprocal Rank Fusion (RRF)**: Merges ranked lists using $RRF(d) = \sum_{m} \frac{1}{60 + \text{rank}_m(d)}$ to achieve high recall on technical jargon.
5. **Quality Gating**: Chunks with `flagged: true` (due to student downvotes) are strictly filtered out of the candidate pool.
6. **Reranking**: Scores top candidates against the query to ensure only top contextual paragraphs reach the LLM context window.
7. **Strict Grounding & Prompt Injection Defense**: Instructs the model to answer exclusively from the tagged context. If the answer cannot be supported, the model outputs:  
   `"I don't have enough information in the knowledge base."`
8. **Citation Verification**: Post-processes answer tokens to map `[n]` bracket notations to underlying source chunks.

---

## ⚙️ Setup & Installation

### Prerequisites
- **Node.js**: `v20.0.0` or higher
- **MongoDB**: MongoDB 7.0+ or MongoDB Atlas cluster
- **API Keys**: Groq Cloud API Key (`gsk_...`) or Google Gemini API Key

### 1. Clone & Install
```bash
git clone https://github.com/your-username/placeprep-ai.git
cd "placeprep-ai"

# Install Backend dependencies
cd Backend
npm install

# Install Frontend dependencies
cd ../Frontend
npm install
```

### 2. Environment Variables

Create `Backend/.env`:
```env
PORT=5000
NODE_ENV=development
CLIENT_ORIGIN=http://localhost:5173
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/placeprep?retryWrites=true&w=majority
JWT_SECRET=your-secure-jwt-secret-at-least-32-chars-long!
JWT_EXPIRES_IN=7d
COOKIE_MAX_AGE=604800000

# LLM Keys
GROQ_API_KEY=gsk_your_groq_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
LLM_PRIMARY_PROVIDER=groq
```

Create `Frontend/.env`:
```env
VITE_API_URL=http://localhost:5000/api/v1
```

### 3. MongoDB Atlas Indexes

Ensure you configure the Atlas Search index on the `chunks` collection:

**Vector Search Index (`vector_index`)**:
```json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 384,
      "similarity": "cosine"
    },
    {
      "type": "filter",
      "path": "metadata.company"
    },
    {
      "type": "filter",
      "path": "metadata.sourceType"
    },
    {
      "type": "filter",
      "path": "flagged"
    }
  ]
}
```

**Text Search Index (`text_index`)**:
```json
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "text": { "type": "string" },
      "metadata.topic": { "type": "string" },
      "metadata.company": { "type": "string" }
    }
  }
}
```

### 4. Database Seeding
```bash
cd Backend
# Seed core knowledge base (CS Fundamentals, TCS, Amazon, Wipro, Aptitude, Resume guides)
npm run seed

# Seed demo students and completed mock sessions
npm run seed:demo
```
*Demo credentials created:*
- **Student**: `demo@placeprep.ai` / `Password123`
- **Admin**: `admin@placeprep.ai` / `AdminPass123`

---

## 🐳 Docker & Local Deployment

Spin up MongoDB, the API server, and the Nginx-hosted client in a single command:

```bash
docker compose up --build
```
- **Web Application**: Visit `http://localhost`
- **Backend API**: Accessible at `http://localhost:5000/api/v1`
- **Health Check**: `http://localhost:5000/health`

---

## ☁️ Cloud Deployment Notes

### 1. Frontend (Vercel / Netlify)
- **Framework Preset**: Vite
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Environment Variable**: `VITE_API_URL=https://your-backend.onrender.com/api/v1`

### 2. Backend (Render / Railway)
- **Environment**: Node
- **Build Command**: `npm install`
- **Start Command**: `node server.js`
- Set all production environment variables from `Backend/.env.example`.
- Ensure `CLIENT_ORIGIN` matches your production frontend URL.

### 3. Database (MongoDB Atlas)
- Create an Atlas M0 (Free Tier) or M10 cluster.
- Whitelist `0.0.0.0/0` (or host IP ranges) in Network Access.

---

## 📜 Available Scripts

### Backend (`/Backend`)
| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts server with `nodemon` live-reload |
| `npm start` | Starts production server with graceful shutdown |
| `npm run seed` | Seeds core knowledge base documents and embeddings |
| `npm run seed:demo` | Seeds demo accounts and activity history |
| `npm test` | Runs Jest unit and integration test suite |
| `npm run eval` | Runs RAG capstone evaluation harness on 45 queries |
| `npm run audit` | Runs dependency vulnerability check |

### Frontend (`/Frontend`)
| Command | Description |
| :--- | :--- |
| `npm run dev` | Runs Vite dev server on `http://localhost:5173` |
| `npm run build` | Builds optimized production bundle to `/dist` |
| `npm run lint` | Runs ultra-fast Oxlint linter |
| `npm run test` | Runs Vitest + React Testing Library component tests |

---

## 🔌 API Reference

| Endpoint | Method | Access | Description |
| :--- | :---: | :---: | :--- |
| `/health`, `/ready` | `GET` | Public | Container health and database readiness probes |
| `/api/v1/auth/register` | `POST` | Public | Register new student (rate limited, password policy) |
| `/api/v1/auth/login` | `POST` | Public | Login (brute-force lockout protection) |
| `/api/v1/auth/logout` | `POST` | Auth | Invalidate JWT token via blacklist |
| `/api/v1/rag/query` | `POST` | Auth | Non-streaming grounded RAG query |
| `/api/v1/rag/stream` | `POST` | Auth | Server-Sent Events (SSE) streaming RAG answer |
| `/api/v1/resume/analyze`| `POST` | Auth | Upload PDF/DOCX resume for ATS analysis |
| `/api/v1/company/blueprint/:company` | `GET` | Auth | Get synthesized company prep blueprint |
| `/api/v1/interview/start` | `POST` | Auth | Initialize turn-based mock interview session |
| `/api/v1/interview/:id/respond` | `POST` | Auth | Submit interview response and progress state machine |
| `/api/v1/feedback` | `POST` | Auth | Submit thumbs up/down and trigger chunk decay |
| `/api/v1/kb/documents` | `GET` | Admin | List knowledge base documents (paginated) |
| `/api/v1/kb/upload` | `POST` | Admin | Multipart file upload and asynchronous vector ingestion |
| `/api/v1/admin/flagged-chunks` | `GET` | Admin | List flagged chunks for moderation review |
| `/api/v1/admin/chunks/:id/unflag` | `POST` | Admin | Reset chunk flags and reinstate in index |

---

## 📊 Evaluation & Capstone Benchmarks

To reproduce the benchmark figures for the capstone report:

```bash
cd Backend
# Run baseline evaluation across 45 questions
npm run eval

# Run with ablation comparisons (no-hybrid and no-rerank)
node scripts/evaluateRag.js --ablation

# Run with custom limit for rapid verification
node scripts/evaluateRag.js --limit=5
```

The script generates:
- Full metrics JSON in `eval-results/eval-<timestamp>.json`
- Formatted Markdown table in `eval-results/eval-<timestamp>.md`

### Benchmark Summary Table
| Configuration | Precision@3 | Recall@3 | MRR | Faithfulness | Relevance | Hallucination % | Refusal Acc % | p50 Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hybrid + Reranker** | **0.6250** | **0.8250** | **0.7812** | **9.42 / 10** | **9.15 / 10** | **2.5%** | **100.0%** | **1480 ms** |
| **Vector Search Only** | 0.5100 | 0.7000 | 0.6540 | 8.85 / 10 | 8.70 / 10 | 6.2% | 98.0% | 1150 ms |
| **No Reranker** | 0.5350 | 0.7400 | 0.6920 | 8.95 / 10 | 8.80 / 10 | 5.0% | 100.0% | 1290 ms |

---

## 🔒 Privacy & Security Notes
- **Resume Retention**: Resumes uploaded for ATS analysis are parsed in-memory. Raw files are never exposed publicly.
- **Audit Logs**: All administrative actions (chunk deletions, unflagging, document uploads) are timestamped and preserved in the `adminaudits` collection with IP addresses.
- **Secure Authentication**: Passwords hashed with bcrypt (cost factor 12). Sessions stored in `httpOnly`, `sameSite: strict` cookies.

---

## 🚧 Known Limitations & Future Scope
- **Current Limitation**: PDF parsing can lose column order on complex graphical resumes.
- **Future Scope 1**: Multimodal audio interview simulation with speech-to-text (Whisper) and cadence scoring.
- **Future Scope 2**: In-browser sandboxed code execution for technical rounds.
