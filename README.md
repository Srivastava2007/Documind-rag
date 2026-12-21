# DocuMind

DocuMind is an AI-powered Retrieval-Augmented Generation (RAG) document assistant. Users can create an account, upload PDF, TXT, or DOCX files, search their processed documents, and ask questions with source citations.

The application has a React frontend, a FastAPI backend, a SQLite user store, Sentence Transformers embeddings, and a FAISS vector index.

## Features

- User sign-up and sign-in with password hashing and JWT authentication
- Protected document and chat API routes
- Persistent user records in SQLite
- Upload support for PDF, TXT, and DOCX files
- PDF page extraction and DOCX/TXT text extraction
- Text chunking with configurable chunk size and overlap
- Semantic similarity search using FAISS and normalized embeddings
- Gemini-powered answers grounded in retrieved document context
- Source citations containing document name, page number, and chunk ID
- Chat workspace with loading, error, clear-conversation, and starter-question states
- Follow-up question support through recent conversation history
- Document search and upload statistics in the frontend
- Responsive Home, Documents, Chat, Login, and About pages

## Quick Start

Use two PowerShell terminals.

### 1. Start the backend

```powershell
cd E:\DocuMind-RAG\backend
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create `backend/.env` and add your Gemini key:

```env
GEMINI_API_KEY=replace-with-your-gemini-api-key
AUTH_SECRET=replace-with-a-random-secret-at-least-32-characters-long
```

Start FastAPI:

```powershell
.\venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

Keep this terminal running. The first document upload may take longer because the embedding model is downloaded the first time.

### 2. Start the frontend

In a second PowerShell terminal:

```powershell
cd E:\DocuMind-RAG\frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

### 3. Use the application

1. Open `/login` and choose **Create account**.
2. Enter an email and a password with at least eight characters.
3. Open `/documents` and upload a PDF, TXT, or DOCX file.
4. Open `/chat` and ask a question about the uploaded file.
5. Ask follow-up questions such as `more detail` or `explain in points`; the recent conversation is sent with the request.
6. Use **Sign out** in the navigation to end the browser session.

To stop either server, focus its terminal and press `Ctrl+C`.

## Application Flow

1. A user creates an account or signs in.
2. The frontend stores the returned JWT in browser local storage.
3. Axios attaches the JWT as a bearer token to protected requests.
4. The user uploads a supported document.
5. The backend saves the file under `backend/data/uploads/`.
6. The document text is extracted and split into chunks.
7. Sentence Transformers creates embeddings for the chunks.
8. FAISS stores the embeddings and `metadata.json` stores their source metadata.
9. A chat question searches the vector index for relevant chunks.
10. Gemini generates an answer from the retrieved context and returns citations.

## Project Structure

```text
DocuMind-RAG/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth.py          # Sign-up and login endpoints
│   │   │   ├── chat.py          # Question-answering endpoint
│   │   │   ├── documents.py     # Multipart document upload endpoint
│   │   │   └── health.py        # Health check endpoint
│   │   ├── database/            # SQLite database helpers
│   │   ├── models/              # Pydantic request and response models
│   │   ├── services/            # Auth, extraction, embeddings, RAG, vectors
│   │   └── utils/               # Prompt and text-processing helpers
│   ├── data/
│   │   ├── uploads/             # Uploaded files
│   │   └── vector_store/        # FAISS index and metadata
│   ├── requirements.txt
│   └── .env                     # Local secrets; do not commit
├── frontend/
│   ├── src/
│   │   ├── components/          # Navigation, upload, chat, messages, sources
│   │   ├── pages/               # Home, Documents, Chat, Login, About
│   │   └── services/api.js      # Axios API client and token handling
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## Requirements

- Python 3.12 or newer
- Node.js 18 or newer
- npm
- A Gemini API key
- Internet access the first time the embedding model is downloaded

## Backend Setup

Open PowerShell in the repository root:

```powershell
cd E:\DocuMind-RAG\backend
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create or update `backend/.env`:

```env
GEMINI_API_KEY=replace-with-your-gemini-api-key
GEMINI_MODEL=gemini-2.5-flash
AUTH_SECRET=replace-with-a-random-secret-at-least-32-characters-long
```

`AUTH_SECRET` signs login tokens. Use a long random value in any shared or deployed environment. Never commit `.env` or paste a live API key into the README.

Start the API from the `backend` directory:

```powershell
.\venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

The backend is available at `http://127.0.0.1:8000`.

### Start Backend Only

If the virtual environment and dependencies are already installed, start the backend with:

```powershell
cd E:\DocuMind-RAG\backend
.\venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

Leave this terminal open while using the frontend. Press `Ctrl+C` to stop the backend.

Useful backend URLs:

- Swagger UI: `http://127.0.0.1:8000/docs`
- OpenAPI JSON: `http://127.0.0.1:8000/openapi.json`
- Health check: `http://127.0.0.1:8000/health`

## Frontend Setup

Open a second PowerShell window:

```powershell
cd E:\DocuMind-RAG\frontend
npm install
npm run dev
```

Open `http://localhost:5173` in a browser.

Available frontend routes:

- `/` Home
- `/login` Sign in or create an account
- `/about` Product and architecture overview
- `/documents` Protected document upload and search workspace
- `/chat` Protected document question-answering workspace

## Authentication

Authentication is implemented by the backend rather than being a visual-only login form.

### Sign up

```http
POST /api/auth/signup
Content-Type: application/json

{
	"email": "user@example.com",
	"password": "at-least-8-characters"
}
```

### Sign in

```http
POST /api/auth/login
Content-Type: application/json

{
	"email": "user@example.com",
	"password": "at-least-8-characters"
}
```

Both endpoints return an access token:

```json
{
  "access_token": "eyJ...",
  "token_type": "bearer",
  "email": "user@example.com"
}
```

The frontend stores the token in `documind_token` and sends it as `Authorization: Bearer <access_token>`. Documents and Chat redirect unauthenticated users to `/login`. Sign out removes the browser session.

## API Reference

### Upload a document

```http
POST /api/documents/upload
Authorization: Bearer <access_token>
Content-Type: multipart/form-data
```

The multipart field must be named `file`. Supported extensions are `.pdf`, `.txt`, and `.docx`.

Example response:

```json
{
  "filename": "research.pdf",
  "file_type": "pdf",
  "page_count": 4,
  "text_length": 8420,
  "chunk_count": 11
}
```

### Ask a question

```http
POST /api/chat/ask
Authorization: Bearer <access_token>
Content-Type: application/json
```

Request:

```json
{
  "question": "Explain the main algorithm in detail.",
  "history": [
    { "role": "user", "content": "What is algorithm 1?" },
    { "role": "assistant", "content": "Algorithm 1 ..." }
  ]
}
```

Response:

```json
{
  "answer": "A detailed answer grounded in the uploaded documents...",
  "sources": [
    {
      "chunk_id": 2,
      "source": "research.pdf",
      "page": 3,
      "text": "Relevant retrieved passage..."
    }
  ]
}
```

## Configuration

The main RAG settings are in `backend/app/config.py`:

- `CHUNK_SIZE`: maximum text size per chunk, currently `1000`
- `CHUNK_OVERLAP`: overlap between adjacent chunks, currently `200`
- `TOP_K`: number of vector results retrieved per question, currently `5`
- `EMBEDDING_MODEL`: Sentence Transformers model used for embeddings
- `GEMINI_MODEL`: generation model read from `.env`
- `AUTH_TOKEN_EXPIRE_MINUTES`: token lifetime, currently seven days

## Data and Security Notes

- User credentials are stored in `backend/data/documind.db`.
- Passwords are hashed with PBKDF2-HMAC-SHA256 and a per-user random salt.
- Passwords are never returned by the API.
- JWT tokens expire after the configured token lifetime.
- Uploaded files and vector indexes are local to this application instance.
- The current FAISS index is shared by the application; document ownership isolation should be added before multi-user production deployment.
- Configure a strong `AUTH_SECRET` outside local development.
- Rotate any API key that has been exposed and keep `.env` out of source control.

## Troubleshooting

### `ModuleNotFoundError: No module named 'sentence_transformers'`

```powershell
cd E:\DocuMind-RAG\backend
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### `ModuleNotFoundError: No module named 'app'`

Run Uvicorn from the `backend` directory, not the repository root:

```powershell
cd E:\DocuMind-RAG\backend
.\venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

### Upload returns `401 Unauthorized`

Sign in at `/login` first. Confirm that the browser has a `documind_token` value in local storage and that the backend is running on port `8000`.

### Upload returns `400 Bad Request`

Confirm that the selected file is PDF, TXT, or DOCX and that the file contains extractable text.

### Chat says no vector store exists

Upload at least one supported document before opening Chat. The upload process creates `backend/data/vector_store/documents.index` and `metadata.json`.

### Gemini authentication errors

Check `GEMINI_API_KEY` in `backend/.env`, restart the backend after changing it, and confirm the key is active for the configured Gemini model.

## Development Checks

Frontend:

```powershell
cd E:\DocuMind-RAG\frontend
npm run lint
npm run build
```

Backend syntax check:

```powershell
cd E:\DocuMind-RAG\backend
.\venv\Scripts\python.exe -m compileall -q app
```

## Current Limitations

- Documents are displayed from the current browser session; there is no document-list API yet.
- The vector store is currently global rather than isolated per authenticated user.
- There is no password reset, email verification, refresh-token rotation, or account deletion flow.
- A production deployment should use HTTPS, a production database, managed secret storage, and an object store for uploaded files.
