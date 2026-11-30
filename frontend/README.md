# Frontend - DocuMind AI

**Status: Implemented.** The React application provides document upload, a document sidebar, chat, source display, and a light/dark theme. Authentication and persistent chat history are not started.

React + Vite single-page application for DocuMind AI.

## Responsibilities

Implemented:

- Upload PDF, CSV, XLS, and XLSX files and show upload status.
- List indexed documents in a sidebar and select one document.
- Ask natural-language questions about the selected document.
- Display answers together with source document and page references.
- Provide light and dark themes with the choice stored in local storage.

Not started:

- Authentication flows against the Node.js backend.
- Persistent chat history. Session history is held in the browser and is not persisted.

## Stack

- React 19
- Vite 8
- Tailwind CSS 4
- Native fetch for API requests
- Deploy target: Netlify (not started)

## Directory

```
frontend/
  src/
    components/
      ChatHeader.jsx
      ChatInput.jsx
      ChatMessage.jsx
      ChatMessages.jsx
      DocumentSidebar.jsx
      Header.jsx
      LoadingMessage.jsx
      SourceList.jsx
      icons.jsx
    hooks/
      useTheme.js
    services/
      api.js
      documents.js
    App.jsx
    index.css
    main.jsx
  public/
  index.html
  package.json
  vite.config.js
  README.md
```

## Environment

Each service loads its own `.env` file. Copy `.env.example` to `.env` in this directory and set:

- `VITE_API_BASE_URL` (default: `http://localhost:3000/api`)

## Development

```bash
cd frontend
npm install
# Create .env from .env.example in this directory
npm run dev
```

Other available scripts:

- `npm run build`
- `npm run lint`
- `npm run preview`

## Tests

Not started. No test script is defined.

## Backend

The frontend calls the Node.js backend through `VITE_API_BASE_URL`. It never calls the AI service directly.
