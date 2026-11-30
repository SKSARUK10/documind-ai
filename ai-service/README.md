# AI Service (Python / FastAPI) - DocuMind AI

**Status: Implemented.** The service handles document ingestion, text extraction, chunking, embeddings, FAISS retrieval, agent tool calling, and the MCP server/client. The Python test suite passes.

The AI/ML service owns everything related to turning documents into answers.

## Responsibilities

Implemented:

- Receive PDF, CSV, XLS, and XLSX files from the Node.js backend.
- Extract text with page numbers preserved.
- Split text into overlapping chunks with page and sheet metadata.
- Generate embeddings through an OpenAI-compatible API.
- Build and query per-document FAISS indexes.
- Retrieve relevant context for a question.
- Run an agent with search, document info, and list-documents tools.
- Call an OpenAI-compatible LLM.
- Return answer text with source/page metadata.
- Run the MCP stdio server and client.

Not this service's job:

- Authentication, users, authorization, persistent chat history, and MongoDB metadata. These belong to the backend or are not started.

## Stack

- Python 3.11+, FastAPI, Uvicorn
- pypdf for PDF extraction
- pandas, openpyxl, and xlrd for CSV and Excel extraction
- OpenAI-compatible embeddings and chat completions through the openai SDK
- FAISS through langchain-community
- MCP over stdio
- Local JSON metadata stored beside each FAISS index

## Directory

```
ai-service/
  app/
    main.py
    api/
      routes/
        health.py
        documents.py
        agent.py
    core/
      config.py
    models/
      agent.py
      document.py
    services/
      agent_service.py
      chunking_service.py
      document_file_type_service.py
      document_ingestion_service.py
      document_metadata_service.py
      document_storage_service.py
      embedding_service.py
      llm_service.py
      mcp_client_service.py
      mcp_tools.py
      pdf_service.py
      query_rewrite_service.py
      text_extraction_service.py
      vector_store_service.py
    agents/          # placeholder package with empty modules
  documind_mcp/
    server.py
    client.py
  scripts/
    create_vector.py
  tests/             # 22 test files
  .env.example
  requirements.txt
  requirements-dev.txt
  pytest.ini
  README.md
```

## Environment

Each service loads its own `.env` file. Copy `.env.example` to `.env` in this directory and set:

- `ALLOWED_ORIGINS`
- `LLM_API_KEY`
- `LLM_MODEL`
- `LLM_BASE_URL`
- `EMBEDDING_MODEL`
- `STORAGE_DIR`

The documented command uses port 8000 (--port 8000).

## Requirements

- `requirements.txt` contains runtime dependencies.
- `requirements-dev.txt` contains the test dependencies and includes `-r requirements.txt`.

## Development

```bash
cd ai-service
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
pip install -r requirements-dev.txt
# Create .env from .env.example in this directory
uvicorn app.main:app --reload --port 8000
# In another terminal, from ai-service:
pytest
```

## Endpoints

- `GET /health` - health check.
- `POST /documents/upload` - upload and index a PDF, CSV, XLS, or XLSX file.
- `GET /documents` - list indexed documents from local JSON metadata.
- `POST /agent/chat` - run the agent and return an answer with sources.
- `GET /agent/tools` - list the agent tools.

## MCP

The MCP server exposes document search, document info, and document listing tools.

```bash
python -m documind_mcp.server
```

The agent calls the MCP server through `app/services/mcp_client_service.py`. The LangChain tool wrappers live in `app/services/mcp_tools.py`.

## Tests

- Tests live under `tests/`.
- The suite has 22 test files and passes with `pytest`.

## Conventions

- Python code style: ruff is not configured yet.
- Tests: `pytest` under `tests/`.
- No secrets in code. Configuration comes from `app/core/config.py` and environment variables.
