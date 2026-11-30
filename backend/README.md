# Backend (Node.js / Express) - DocuMind AI

**Status: Partial.** Upload validation, document proxying, and AI chat proxying are implemented. Authentication, MongoDB, and chat history persistence are not started.

The main application backend and single entry point for the frontend.

## Responsibilities

Implemented:

- Accept document uploads and validate extension and MIME type.
- Enforce a 10 MB upload limit.
- Forward uploaded files to the AI service.
- Proxy document list requests to the AI service.
- Proxy chat requests to the AI service.

Not started:

- User registration, login, and JWT authentication.
- Authorization checks and protected routes.
- Document metadata storage in MongoDB.
- Chat and conversation history persistence.

## Not this service's job

- PDF text extraction, chunking, embeddings, FAISS, retrieval, and LLM calls. These belong to `ai-service/`.

## Stack

- Node.js (LTS), Express 5
- Multer for memory uploads
- Axios and FormData for AI service requests
- CORS and dotenv
- MongoDB, Mongoose, JWT, and bcrypt are not installed yet

## Directory

```
backend/
  src/
    controllers/
      ai.controller.js
      document.controller.js
    middleware/
      documentUpload.js
    routes/
      ai.routes.js
      document.routes.js
      health.routes.js
    services/
      aiService.js
      documentService.js
    config/          # currently empty
    app.js
    server.js
  .env.example
  package.json
  README.md
```

## Environment

Each service loads its own `.env` file. Copy `.env.example` to `.env` in this directory and set:

- `PORT`
- `AI_SERVICE_URL`
- `CORS_ORIGINS`

**Future, not used yet:** `NODE_ENV`, `MONGODB_URI`, `JWT_SECRET`.

## Development

```bash
cd backend
npm install
# Create .env from .env.example in this directory
npm run dev
```

`npm start` also runs the server without nodemon.

## API

- `GET /health` - backend health check.
- `GET /api/documents` - list indexed documents from the AI service.
- `POST /api/documents/upload` - validate and forward a document upload.
- `POST /api/ai/chat` - proxy a chat request to the AI service.

## Tests

Not started. `npm test` is a placeholder that exits with an error.
