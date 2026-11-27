# Enterprise RAG Knowledge Assistant

A full-stack, multi-tenant AI knowledge assistant built with **FastAPI, React, TypeScript, PostgreSQL, and pgvector**. Enables secure document management, semantic search, and AI-powered question answering with source citations.

## Key Features

- **Document Management:** Upload, organize, share, and search PDF, Markdown, and TXT files.
- **Advanced RAG:** Hybrid vector and keyword search, semantic embeddings, and cross-encoder reranking.
- **AI Integration:** OpenRouter and OpenAI support for context-aware answers with page-level citations.
- **Authentication & Security:** Role-based access control, tenant isolation, document permissions, and secure sessions.
- **Knowledge Management:** Document collections, saved conversations, contextual follow-up questions, and answer feedback.
- **Administration:** User management, usage tracking, credit budgets, audit logs, and performance metrics.
- **Background Processing:** Asynchronous document ingestion with retries and recovery.
- **Cloud Deployment:** Vercel hosting with Neon PostgreSQL and private object storage.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS, Vite |
| Backend | Python, FastAPI |
| Database | PostgreSQL 17, pgvector |
| AI & Retrieval | Sentence Transformers, OpenRouter, OpenAI, Hybrid Search, Reranking |
| Infrastructure | Docker, Vercel, Neon |

## Quick Start

**Prerequisites:** Python 3.12, Node.js 20+, PostgreSQL 17 with pgvector.

```bash
# Install backend dependencies
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Configure environment
cp .env.example .env

# Preview database setup
python -m scripts.setup_database

# Initialize a fresh, empty database
python -m scripts.setup_database --apply
```

Configure your database and AI provider credentials in `.env` before initializing.

**Run the application** in separate terminals:

```bash
# Backend
python -m uvicorn app.main:app --reload

# Background worker
python -m scripts.ingestion_worker

# Frontend
cd frontend
npm ci
npm run dev
```

Frontend: `http://localhost:5173`  
API documentation: `http://localhost:8000/docs`

For existing installations, preserve the database and use the documented upgrade procedure instead of fresh initialization.

## Testing

```bash
python -m pytest tests/ -q

cd frontend
npm test
npm run build
```

## Deployment

Supports Vercel deployment with Neon PostgreSQL and private object storage, using separate frontend, API, and ingestion-worker services.

Production configuration requires appropriate credentials, access controls, HTTPS origins, and operational validation.

## Limitations

Image-only PDFs require external OCR. Production scaling, backup recovery, multilingual retrieval quality, and security controls require environment-specific validation.

## License

[Add the project's verified license, if applicable.]
