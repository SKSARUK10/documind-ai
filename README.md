# DocuMind AI

> **Status: the core RAG pipeline, agent tools, MCP integration, and React UI are implemented. Authentication, MongoDB, chat history persistence, Docker, CI/CD, and production deployment are not started.**

DocuMind AI is a full-stack AI document assistant that allows users to upload documents and ask natural-language questions about their content. The system is built around a React frontend, a Node.js/Express backend, a Python FastAPI AI service, a RAG (Retrieval-Augmented Generation) pipeline, and FAISS vector search.

### Current status

- **Implemented:** multi-format upload (PDF, CSV, XLS, XLSX), text extraction, chunking with page tracking, embeddings, FAISS retrieval, LLM answers with source metadata, agent tool calling, MCP server and client, Node proxy routes, React chat UI and document sidebar, light and dark theme, and the Python test suite.
- **Partial:** multiple documents per question. The API accepts multiple document IDs; the UI selects one document.
- **Not started:** authentication (JWT), MongoDB, chat history persistence, Docker, CI/CD, production deployment, backend tests, and frontend tests.
- **Metadata:** a local JSON metadata store is implemented. MongoDB is not started.
- **Chat history:** session history is held in the browser and is not persisted.

---

## 1. Overview

DocuMind AI targets a single, clear job: turn a pile of documents into something you can have a conversation with. A user uploads a document, the system extracts and indexes its content, and the user can then ask questions in plain language and receive answers grounded in the document, together with the page information the answer came from.

The project is split into three deployable services so that each layer can be learned, tested, and scaled independently:

- **Frontend (React + Vite)** - user interface.
- **Main backend (Node.js + Express)** - upload validation, request proxying, and application APIs.
- **AI service (Python + FastAPI)** - document processing, chunking, embeddings, FAISS retrieval, agent tools, and LLM interaction.

The AI service stores document metadata as local JSON files next to each FAISS index. MongoDB is not used yet.

## 2. Problem Statement

Working with long documents is slow and error-prone. Readers must scan hundreds of pages to answer a single question, and generic chatbots cannot cite where an answer came from, which makes their output untrustworthy for research, legal, technical, or academic material.

DocuMind AI addresses this by combining:

1. **Retrieval** - only the relevant slices of a document are considered.
2. **Grounding** - answers are produced from retrieved context, not from model memory alone.
3. **Attribution** - each answer carries source/page information so it can be verified.

## 3. Project Goals

- Build a clean, multi-service architecture that separates web application concerns from AI concerns.
- Maintain a working RAG pipeline: document -> text -> chunks -> embeddings -> FAISS -> context -> LLM -> answer.
- Return answers with source/page metadata, not just prose.
- Keep the codebase approachable for a MERN developer who is concurrently learning Python, FastAPI, and AI engineering.
- Progress in small, verifiable increments rather than one large build.
- Leave the system ready for later additions: authentication, MongoDB-backed metadata, persistent chat history, Docker, and deployment.

## 4. Feature Status

| Feature | Status | Notes |
| --- | --- | --- |
| Project structure and documentation | Implemented | Repository structure, docs, and service READMEs. |
| FastAPI foundation | Implemented | `/health`, config loading, CORS, and tests. |
| Multi-format upload (PDF, CSV, XLS, XLSX) | Implemented | Extension and MIME validation in the AI service and Node backend. |
| PDF, CSV, and Excel text extraction | Implemented | `pypdf` for PDF; `pandas` with `openpyxl` and `xlrd` for spreadsheets. |
| Chunking with page tracking | Implemented | Page and sheet metadata are retained on every chunk. |
| Embeddings | Implemented | OpenAI-compatible embeddings API. |
| FAISS vector index and retrieval | Implemented | Per-document FAISS index with similarity search. |
| LLM answers with source citations | Implemented | Answers include document name and page metadata rendered by the UI. |
| Agent tool calling | Implemented | Search, document info, and list-documents tools. |
| MCP server and client | Implemented | Stdio MCP server and client used by the agent. |
| Node upload validation and 10 MB limit | Implemented | Multer memory upload with type and size checks. |
| Node proxy routes | Implemented | Document list, upload, and chat proxy to the AI service. |
| React chat UI and document sidebar | Implemented | Upload, document selection, chat, and source display. |
| Dark and light theme | Implemented | Theme toggle with local storage persistence. |
| Document metadata (local JSON) | Implemented | `metadata.json` stored beside each FAISS index. |
| Multiple documents per question | Partial | The API accepts multiple document IDs; the UI selects one document. |
| Authentication (JWT) | Not started | No auth code or dependencies. |
| MongoDB | Not started | No MongoDB code or dependencies. |
| Chat history persistence | Not started | Session history is held in the browser and is not persisted. |
| Backend tests | Not started | The backend test script is a placeholder. |
| Frontend tests | Not started | No test script is defined. |
| Docker | Not started | Placeholder README only. |
| CI/CD | Not started | Placeholder README only. |
| Production deployment | Not started | No deployment configuration. |
| Python tests | Implemented | The Python test suite passes. |

## 5. Architecture

```
React Frontend
      |
Node.js / Express API
      |
Python / FastAPI AI Service
      |
Document processing -> chunking -> embeddings -> FAISS
      |
MCP tools (stdio server)
      |
LLM (OpenAI-compatible API)
      |
Answer + source metadata
```

**Key decision:** Node.js remains the main application backend; FastAPI owns AI-related processing only. Rationale and per-service responsibilities are documented in [`docs/architecture.md`](docs/architecture.md).

The agent calls MCP tools through the stdio client in `ai-service/app/services/mcp_client_service.py`. The MCP server is `ai-service/documind_mcp/server.py`.

## 6. Technology Stack

| Layer | Technology | Notes |
| --- | --- | --- |
| Frontend | React 19, Vite 8, Tailwind CSS 4 | Deploy target: Netlify. |
| Main backend | Node.js, Express 5 | Uses Multer, Axios, FormData, CORS, and dotenv. |
| AI service | Python 3.11, FastAPI | Uses pypdf, pandas, openpyxl, and xlrd for ingestion. |
| Database | Local JSON metadata | MongoDB is not started. |
| Vector search | FAISS | Accessed through `langchain-community`. |
| Document storage | Local disk | Files and indexes are stored under the AI service storage directory. |
| LLM | OpenAI-compatible API | Provider, model, and base URL are configurable through environment variables. |
| Containerization | Docker | Not started. |
| Version control | Git / GitHub | Repository: https://github.com/SKSARUK10/documind-ai.git |

## 7. RAG Workflow

1. User uploads a PDF, CSV, XLS, or XLSX file through the React frontend.
2. Node.js validates the extension and MIME type, enforces a 10 MB limit, and forwards the file to the FastAPI AI service.
3. FastAPI extracts text and preserves page numbers; spreadsheet extraction also preserves sheet names.
4. Text is split into overlapping chunks; each chunk keeps its page and sheet metadata.
5. Chunks are converted into embeddings through an OpenAI-compatible API.
6. The embeddings and chunks are written to a per-document FAISS index, with local JSON metadata stored beside it.
7. At question time, the question is rewritten when needed and the MCP search tool retrieves the most relevant chunks.
8. Retrieved context and the question are sent to the LLM with a prompt that requires grounded answers.
9. The response is returned with answer text and source metadata: document name and page.
10. The React UI renders the answer and its sources. Session history is held in the browser and is not persisted.

## 8. Project Structure

```
documind-ai/
  frontend/
    src/
      components/
      hooks/
      services/
  backend/
    src/
      controllers/
      middleware/
      routes/
      services/
  ai-service/
    app/
      api/routes/
      core/
      models/
      services/
      agents/          # placeholder package
    documind_mcp/
    scripts/
    tests/
    requirements.txt
    requirements-dev.txt
  docs/
  docker/              # placeholder README only
  .github/workflows/   # placeholder README only
  .env.example
  README.md
  LICENSE
```

Each service has its own README and its own `.env.example` file.

## 9. Status Summary

Implemented:

- Multi-format ingestion, text extraction, chunking, embeddings, and FAISS retrieval.
- RAG answers with document and page sources.
- Agent tool calling and MCP server/client integration.
- Node upload validation, proxy routes, and React chat UI.
- Local JSON document metadata.
- Light and dark theme.
- Python test suite.

Partial:

- Multiple documents per question. The API accepts multiple IDs; the UI selects one.

Not started:

- Authentication (JWT).
- MongoDB.
- Persistent chat history.
- Backend and frontend tests.
- Docker, CI/CD, and production deployment.

## 10. Environment Variables

Each service loads its own `.env` file. Copy the matching `.env.example` inside each service directory. Do not commit real `.env` files.

AI service (`ai-service/.env`):

- `ALLOWED_ORIGINS`
- `LLM_API_KEY`
- `LLM_MODEL`
- `LLM_BASE_URL`
- `EMBEDDING_MODEL`
- `STORAGE_DIR`

Backend (`backend/.env`):

- `PORT`
- `AI_SERVICE_URL`
- `CORS_ORIGINS`

Frontend (`frontend/.env`):

- `VITE_API_BASE_URL`

The documented command uses port 8000 (--port 8000).

**Future, not used yet:** `NODE_ENV`, `MONGODB_URI`, `JWT_SECRET`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`.

- These are placeholders for work that is not started.
- Real `.env` files are ignored by `.gitignore`.
- Never commit API keys, secrets, or connection strings.

## 11. Local Development

Prerequisites: Node.js (LTS), Python 3.11+, Git. MongoDB is not required for the current local setup.

```bash
# 1. Clone
git clone https://github.com/SKSARUK10/documind-ai.git
cd documind-ai

# 2. AI service
cd ai-service
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
pip install -r requirements-dev.txt
# Create ai-service/.env from ai-service/.env.example
uvicorn app.main:app --reload --port 8000
# In another terminal, from ai-service:
pytest

# 3. Backend
cd ../backend
npm install
# Create backend/.env from backend/.env.example
npm run dev

# 4. Frontend
cd ../frontend
npm install
# Create frontend/.env from frontend/.env.example
npm run dev
```

## 12. Testing

- **Python service:** `pytest` under `ai-service/tests/`. The Python test suite passes.
- **Node backend:** not started. `npm test` is a placeholder that exits with an error.
- **Frontend:** not started. No test script is defined.
- **Integration and RAG quality evaluation:** not started.
- **CI:** not started.

## 13. Deployment

Status: Not started.

Intended free-tier targets:

| Component | Target |
| --- | --- |
| React frontend | Netlify |
| Node.js backend | Render |
| FastAPI AI service | Render |
| MongoDB | MongoDB Atlas (not used yet) |
| Files | Local disk; Cloudinary is not used yet |
| Secrets | Platform environment variables, never in Git |

Docker, CI/CD, and deployment are not started.

## 14. Security

Implemented:

- Secrets live in environment variables; `.env` files are git-ignored.
- Uploads are validated by extension and MIME type, with a 10 MB limit in the Node backend.
- CORS is restricted to configured origins.
- Uploaded files and indexes are stored under the AI service storage directory and are not served as static files.

Not started:

- JWT authentication and password hashing.
- Rate limiting and request-size limits beyond the upload limit.
- Dependency and secret scanning.
- Dedicated prompt-injection defenses. The answer prompt is grounded in retrieved context, but retrieved content is still treated as untrusted input.

## 15. Future Improvements

- Streaming answers over SSE or WebSocket.
- Hybrid search (BM25 + vectors) and re-ranking.
- Multi-document selection in the UI.
- Persistent chat history.
- Authentication and MongoDB-backed metadata.
- Docker, CI/CD, and deployment.
- Cost and latency optimization: caching, smaller embedding models, and index compression.
- Observability: tracing of retrieval quality, token usage, and latency.

## 16. License

MIT - see [LICENSE](LICENSE).
