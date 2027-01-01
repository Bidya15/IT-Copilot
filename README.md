# IT-Copilot

IT-Copilot is an agentic Retrieval-Augmented Generation (RAG) assistant designed to answer IT support questions from a private knowledge base. It combines knowledge-base retrieval, evidence grading, optional web search, query rewriting, and source verification.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Project Status](#project-status)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Planned API](#planned-api)
- [Deployment](#deployment)
- [Security and Privacy](#security-and-privacy)
- [Roadmap](#roadmap)
- [License](#license)

## Overview

IT support teams repeatedly resolve common issues such as VPN failures, password resets, printer problems, and email configuration errors. Internal procedures are often spread across PDFs, Word documents, wikis, and vendor documentation.

IT-Copilot aims to:

- Retrieve answers from approved private documents.
- Prefer grounded, organization-specific evidence.
- Use web search only when the knowledge base is insufficient.
- Rewrite weak queries and retry retrieval.
- Return clear answers with sources.
- Recommend opening a helpdesk ticket when reliable evidence cannot be found.

## How It Works

```mermaid
flowchart TD
    Start([Start]) --> Route[Route question]
    Route -->|Greeting or bot question| Direct[Generate direct response]
    Route -->|Technical question| Retrieve[Retrieve from knowledge base]
    Retrieve --> GradeKB[Grade knowledge-base evidence]
    GradeKB -->|Sufficient| GenerateKB[Generate grounded answer]
    GradeKB -->|Insufficient| Search[Search the web]
    Search --> GradeWeb[Grade web evidence]
    GradeWeb -->|Sufficient| GenerateWeb[Generate answer with sources]
    GradeWeb -->|Insufficient and retries remain| Rewrite[Rewrite query]
    Rewrite --> Retrieve
    GradeWeb -->|Maximum retries reached| Insufficient[Return insufficient-answer response]

    Direct --> End([End])
    GenerateKB --> End
    GenerateWeb --> End
    Insufficient --> End
```

The planned workflow includes:

1. **Routing** - Converts follow-up questions into standalone queries and selects the appropriate response path.
2. **Knowledge retrieval** - Searches a Pinecone index for the closest matching document chunks.
3. **Evidence grading** - Determines whether retrieved evidence is sufficient to answer the question.
4. **Web fallback** - Uses Tavily when the private knowledge base does not provide enough evidence.
5. **Query rewriting** - Improves weak queries and retries retrieval up to three times.
6. **Grounded generation** - Produces numbered steps with supporting sources.
7. **Answer verification** - Checks that the response is supported by the available evidence.
8. **Safe fallback** - Recommends creating a helpdesk ticket when evidence remains insufficient.

## Technology Stack

| Area | Technology |
| --- | --- |
| Agent orchestration | LangGraph and LangChain |
| API framework | FastAPI |
| Language model | Groq API or OpenAI |
| Embeddings | OpenAI `text-embedding-3-small` |
| Vector database | Pinecone |
| Web search | Tavily |
| Conversation memory | In-memory storage locally; PostgreSQL planned for production |
| Frontend | React with Vite (planned) |

## Project Status

The repository currently provides project documentation and Python dependency definitions. Implementation directories for the API, agent workflow, tests, and frontend have not been added yet.

| Component | Status |
| --- | --- |
| Project requirements and architecture description | Added |
| Apache 2.0 license | Added |
| Python dependency list | Added |
| Agentic LangGraph workflow | Planned |
| FastAPI chat API | Planned |
| React frontend | Planned |
| Document ingestion | Planned |
| Automated evaluation | Planned |
| Streaming responses | Planned |
| Authentication and rate limiting | Planned |
| CI/CD and deployment configuration | Planned |

## Repository Structure

```text
IT-Copilot/
|-- .gitignore
|-- LICENSE
|-- README.md
|-- requirements.txt
`-- .venv/             # Local virtual environment; not committed
```

The intended application structure is:

```text
IT-Copilot/
|-- app/
|   |-- config.py      # Application settings
|   |-- state.py       # Workflow state and schemas
|   |-- services.py    # LLM, Pinecone, and Tavily integrations
|   |-- graph.py       # LangGraph workflow
|   `-- main.py        # FastAPI application
|-- tests/
|-- frontend/          # React application
|-- requirements.txt
|-- .env.example
`-- Dockerfile
```

## Getting Started

### Prerequisites

- Python 3.12 or later
- A Groq API key or OpenAI API key
- An OpenAI API key for embeddings
- A Pinecone API key and index
- A Tavily API key
- A Pinecone index configured with 1,536 dimensions

OpenAI embeddings are required even if Groq is used for answer generation.

### Install Dependencies

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For Command Prompt, activate the environment with:

```bat
.venv\Scripts\activate.bat
```

### Run the Planned Backend

Implementation of `app/main.py` is still pending. Once it is available, the backend can be started with:

```powershell
uvicorn app.main:app --reload
```

The API documentation will be available at `http://localhost:8000/docs`.

## Configuration

Create a `.env` file based on the variables below. Keep real credentials out of source control.

```dotenv
# LLM provider
GROQ_API_KEY=
OPENAI_API_KEY=
LLM_MODEL=groq:openai/gpt-oss-120b
# Alternative: openai:gpt-4o-mini

# Embeddings
EMBED_MODEL=openai:text-embedding-3-small

# Knowledge base
PINECONE_API_KEY=
PINECONE_INDEX=it-support

# Web search
TAVILY_API_KEY=

# Optional API authentication
API_KEYS=change-me:alice

# Optional production memory store
DATABASE_URL=
```

The Pinecone index must use 1,536 dimensions because the OpenAI `text-embedding-3-small` model produces 1,536-dimensional embeddings.

## Planned API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Health check |
| `POST` | `/chat` | Ask a question using the `x-api-key` header |

Example request:

```json
{
  "question": "VPN shows error 809",
  "thread_id": "session-1"
}
```

The planned response includes:

- `answer`
- `status` (`answered` or `insufficient`)
- `sources`

## Deployment

After the FastAPI application and `Dockerfile` are implemented, a typical local deployment will be:

```powershell
docker build -t it-copilot .
docker run --env-file .env -p 8000:8000 it-copilot
```

For production:

- Store secrets in a managed secrets service.
- Set `DATABASE_URL` to a persistent PostgreSQL database.
- Serve the application over HTTPS.
- Restrict knowledge-base access and API keys.
- Add monitoring, tracing, rate limiting, and authentication.

## Security and Privacy

- Treat web content and ingested documents as untrusted prompt data.
- Redact sensitive values before web searches where possible. Basic redaction is not a complete data-loss prevention solution.
- Verify organizational data policies before sending questions or documents to external LLM and embedding providers.
- Do not store API keys in frontend code or `VITE_*` variables.
- Use server-side authentication and authorization in production.

## Roadmap

- Implement the LangGraph workflow and FastAPI backend.
- Add PDF and DOCX document ingestion.
- Build the React chat interface.
- Add streaming responses and source citations.
- Add automated retrieval and answer evaluation.
- Add persistent conversation memory.
- Add rate limits, SSO, tracing, and CI/CD.
- Add per-user document permissions.

## License

This project is licensed under the [Apache License 2.0](LICENSE).
