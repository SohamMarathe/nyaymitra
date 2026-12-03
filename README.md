# NyayaMitra (न्यायमित्र)

**Agentic AI legal information platform for Indian citizens.**

*Nyaya = justice, Mitra = friend — legal information that explains, not lectures.*

NyayaMitra is an AI-powered legal information platform intended to help Indian citizens understand legal rights and procedures in accessible language. It uses a LangGraph workflow and retrieval-augmented generation (RAG) to produce responses using relevant legal source documents, with scope checks and confidence-aware response handling.

NyayaMitra provides **legal information, not legal advice**. It is not a replacement for a lawyer or registered legal professional.

---

## Why this exists

Legal information can be difficult to locate and understand because laws and procedures are often written in technical language. NyayaMitra aims to make the initial process of understanding a legal issue less confusing through a conversational interface and multilingual response generation.

## Architecture

```text
User Query
    |
    v
Scope & Safety Gate
    |---- Out of scope / unsafe ----> Rejection
    |
    v
Intent Agent
    |
    |---- Needs more information ----> Follow-up Agent
    |                                      |
    |                                      v
    |                                  Wait for reply
    |
    v
Retrieval Agent
    |---- Searches the relevant domain-specific FAISS index
    |
    v
Reasoning & Validation Agent
    |---- Checks the generated answer against retrieved material
    |---- Evaluates confidence
    |
    v
Response Agent
    |---- Formats the response in the detected language
    |---- Includes the informational-use disclaimer
```

The workflow also includes follow-up validation and session-state handling.

Full breakdown: [`docs/architecture.md`](docs/architecture.md)  
Design rationale: [`docs/design-decisions.md`](docs/design-decisions.md)

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph (`StateGraph`, conditional routing) |
| LLM | Gemini API using the `google-genai` SDK |
| Default generation model in the supplied configuration | `gemini-3.1-flash-lite` |
| Embeddings | `gemini-embedding-001` |
| Backend | FastAPI |
| Database access layer | SQLAlchemy |
| Vector search | FAISS (domain-specific indexes) |
| Frontend | Next.js (App Router), CSS |
| PDF parsing | pdfplumber |
| Language detection | langdetect |

The database connection is configured through `DATABASE_URL`. The supplied setup documentation describes SQLite as an option. Check your local `.env` and `backend/config.py` to confirm which database URL your local copy is using; this README does not claim that a particular database is currently active or populated.

Model names and other settings can be changed through environment variables. Refer to `backend/config.py` and `.env.example`.

## Languages

The backend configuration lists these supported language codes:

- English
- Hindi
- Marathi
- Bengali
- Tamil
- Telugu
- Gujarati
- Kannada

Hindi and Marathi have been tested end-to-end. The presence of the other languages in the configuration should not be interpreted as confirmation that each has been fully tested.

The knowledge-base documents are intended to be in English, while multilingual handling takes place in the query and response workflow.

## Legal domains

The backend configuration defines these domain values:

- Consumer
- Labour
- Cyber


The supplied repository contains knowledge-base folder structures for Consumer, Labour, and Cyber. It does not include populated legal source-document collections or generated FAISS indexes. The `indexes/` directory contains only a placeholder file in the supplied archive.

Accordingly, configured domains should not be confused with populated knowledge bases or retrieval-tested domains. Domain-specific indexes need to be generated locally from source documents using the ingestion pipeline.

## What makes this different from a typical RAG chatbot

1. **Reasoning and validation:** The workflow includes a reasoning and validation component that checks a draft response against retrieved material and evaluates confidence.
2. **Confidence-aware handling:** Confidence evaluation is used in response handling; low-confidence results should not be presented as certain answers.
3. **Domain-specific retrieval:** The retrieval component searches the index associated with the selected legal domain.
4. **Multilingual handling:** The application configuration includes multiple languages, with Hindi and Marathi tested end-to-end.
5. **Scope and safety checks:** A scope and safety gate checks whether a query is appropriate for the platform before the main workflow proceeds.

## Project structure

```text
nyayamitra/
├── backend/
│   ├── agents/             → scope, intent, follow-up, retrieval,
│   │                         reasoning, response and validation components
│   ├── graph/              → LangGraph state and workflow
│   ├── api/routes/         → FastAPI endpoints
│   ├── db/                 → SQLAlchemy database layer and models
│   ├── knowledge_base/     → document ingestion and retrieval
│   ├── utils/              → supporting utilities
│   └── scripts/            → standalone test scripts
├── frontend/               → Next.js chat interface
├── knowledge_base_raw/     → location for legal source documents
├── indexes/                → generated FAISS indexes (not included)
└── docs/                   → architecture and design documentation
```

## Setup

Follow [`SETUP.md`](SETUP.md) for environment configuration, dependency installation, database configuration, document preparation, ingestion, and running the backend and frontend.

You will need to configure a Gemini API key and a valid database connection. Legal source documents must be added to the relevant `knowledge_base_raw/` folders and ingested locally before the corresponding retrieval indexes are available. The source documents and generated FAISS indexes are not included in this repository.

## Limitations & ethical notes

- NyayaMitra provides legal **information**, not legal advice.
- It is not a substitute for a lawyer or registered legal professional.
- Answer quality depends on the relevance, completeness, and currency of the source documents added to the knowledge base.
- The application has not been deployed publicly.
- This is a local portfolio and learning project. It has not undergone the legal, security, or scalability review required for a public legal-information service.

## License

MIT — see [`LICENSE`](LICENSE).
