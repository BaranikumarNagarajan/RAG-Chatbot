# 🧠 RAG_Powered_Doc_Query_Agent
**Context-Aware AI Chatbot for Document Question-Answering using Embeddings and Local LLMs**

**RAG_Powered_Doc_Query_Agent** is a lightweight **Retrieval-Augmented Generation (RAG)** demo that allows users to upload documents, extract content, and query them intelligently.  
It combines **document ingestion**, **semantic embeddings**, **Qdrant vector storage**, and **LLM-based reasoning** to deliver context-aware answers from your own data.

---

## 🚀 Key Features

- 📄 **Multi-Format Document Support** — Upload **PDF**, **DOCX**, or **plain text**
- ✂️ **Automatic Text Chunking** — Splits long documents into optimized chunks
- 🧩 **Embeddings Generation** — Uses Hugging Face MiniLM or custom models
- 🗄️ **Vector Search with Qdrant** — High-performance semantic retrieval
- 🤖 **LLM-Based Answer Composition** — Generates intelligent, context-aware responses
- 💻 **Frontend Included** — Simple web interface served via FastAPI

---

## 📁 Repository Overview

| Path | Description |
|------|--------------|
| `app.py` | Flask demo (legacy version) |
| `server/app.py` | Main **FastAPI** application (recommended) |
| `server/config.py` | Configuration file (Qdrant, Hugging Face, chunking, etc.) |
| `embeddings.py` | Embedding model adapters (Hugging Face, Gemma, etc.) |
| `utils.py` | Helpers for text extraction, chunking, embedding, and LLM calls |
| `requirements.txt` | Python dependencies |
| `static/`, `templates/` | Flask frontend assets |
| `uploads/` | Example uploaded documents |

---

## ⚙️ Quick Setup (Windows PowerShell)

### 1️⃣ Create and activate a virtual environment
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
2️⃣ Install dependencies
pip install -r requirements.txt
3️⃣ Configure environment variables or server/config.py
Variable	Description	Example
QDRANT_URL	Qdrant endpoint	https://<host>:6333
QDRANT_API_KEY	Qdrant API key	—
COLLECTION_NAME	Vector collection name	docquery_vectors
HF_API_KEY	Hugging Face key	—
HF_EMBEDDING_MODEL	Embedding model	sentence-transformers/all-MiniLM-L6-v2
CHUNK_SIZE	Text chunk size	500
TOP_K	Retrieved chunk count	5
4️⃣ Run the FastAPI server

Run from the project root:

python -m uvicorn server.app:app --reload --host 0.0.0.0 --port 8000


💡 Tip: Always run from the root directory to avoid relative import errors.

🌐 API Endpoints
Method	Endpoint	Description
GET	/	Serves the frontend (index.html)
POST	/upload	Upload and index a document
POST	/query	Ask a question and get an AI-generated answer
GET	/health	Check Qdrant and LLM connectivity
Example: Upload a file
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/upload -InFile .\file.pdf -ContentType 'multipart/form-data'

Example: Query the AI
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/query -Body (@{ question = 'What is the main topic?' } | ConvertTo-Json) -ContentType 'application/json'

🧰 Qdrant Configuration

Point IDs use UUID strings to avoid invalid ID errors.

Default embedding dimension: 384 (MiniLM).

Example Qdrant endpoint:

https://8df6794d-55d2-44b4-a98e-5281e6c13079.us-west-2-0.aws.cloud.qdrant.io:6333

🩺 Troubleshooting
Issue	Cause	Solution
attempted relative import with no known parent package	Wrong directory	Run via uvicorn from repo root
value ... is not a valid point ID	Invalid Qdrant ID type	Use uuid.uuid4() for point IDs
Qdrant connection errors	Invalid URL or API key	Verify configuration and endpoint
“LLM backend not available”	LLM not running	Start Ollama or set OLLAMA_API_URL

🧪 Use GET /health to verify system connections.

🔒 Security & Best Practices

🚫 Do not commit secrets in server/config.py

🔐 Use .env files or environment variables (supports python-dotenv)

🧼 Sanitize uploaded files before storage

⚙️ Add rate limiting and CORS restrictions for production deployments

🧩 Development Roadmap

✅ Replace hard-coded keys with environment variables

🧪 Add unit tests for text extraction and embedding

🧰 Add run_server.ps1 helper script

⚙️ Integrate CI/CD pipeline (linting and tests)

🖥️ Enhance FastAPI frontend (server/frontend/index.html)

🐳 Deployment with GitHub Container Registry (GHCR)
1️⃣ Push your repository to GitHub

The included GitHub Action builds and publishes the image to GHCR as:
ghcr.io/<OWNER>/rag_powered_doc_query_agent:latest

2️⃣ Run the container locally
docker pull ghcr.io/<OWNER>/rag_powered_doc_query_agent:latest
docker run --rm -p 8000:8000 --env-file .env ghcr.io/<OWNER>/rag_powered_doc_query_agent:latest

3️⃣ Deploy with Docker Compose

Use docker-compose.prod.yml to reference the published image for production.


