## Nextwork RAG API

Simple Retrieval-Augmented Generation (RAG) API built with **FastAPI**, **ChromaDB**, and **Ollama**.  
It stores documents in a local Chroma vector database and uses an Ollama LLM (configured as `tinyllama`) to answer questions based on the stored knowledge.

---

### Features

- **/add**: Add arbitrary text to the Chroma-backed knowledge base.
- **/query**: Ask a question; the API retrieves the most relevant document and asks the LLM to respond using that context.
- **Persistent storage**: Uses `./db` as a persistent Chroma database.
- **Docker-first**: Dockerfile provided to build and run the whole stack easily.

---

### Architecture Overview

- `app.py`
  - Initializes `FastAPI`.
  - Connects to a persistent Chroma client at `./db` and uses a collection named `docs`.
  - Configures an Ollama client pointing to `http://host.docker.internal:11434`.
  - Exposes:
    - `POST /query`: takes a question `q` (string), retrieves the top document from Chroma, and calls Ollama (`tinyllama`) with the document as context.
    - `POST /add`: takes a `text` (string), assigns a UUID, and inserts it into the `docs` collection.
- `embed.py`
  - Initializes the same Chroma client and collection.
  - Reads the contents of `k8s.txt`.
  - Adds it to Chroma (id `"k8s"`) as an initial document.
- `Dockerfile`
  - Python 3.11 base image, installs deps (`fastapi`, `uvicorn`, `chromadb`, `ollama`).
  - Copies `app.py`, `embed.py`, `k8s.txt`.
  - Runs `embed.py` once at build time to seed the DB.
  - Runs the API with Uvicorn on port `8000`.

---

### Prerequisites

- **Python**: 3.10+ (3.11 recommended if running without Docker).
- **Ollama**:
  - Installed and running on the host machine.
  - Accessible from the container as `http://host.docker.internal:11434`.
  - The `tinyllama` model pulled:

```bash
ollama pull tinyllama
ollama serve
```

- **Docker** (optional but recommended for a clean environment).

---

### Local Development (without Docker)

1. **Create and activate a virtual environment** (optional but recommended):

```bash
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # macOS / Linux
```

2. **Install dependencies**:

```bash
pip install fastapi uvicorn chromadb ollama
```

3. **Seed the Chroma DB** (optional – only needed once or when you change `k8s.txt`):

```bash
python embed.py
```

4. **Run the API**:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`.

---

### Running with Docker

1. **Build the image**:

```bash
docker build -t nextwork-rag-api .
```

2. **Run the container**:

```bash
docker run --rm -p 8000:8000 nextwork-rag-api
```

> Note: Ensure the Ollama service is running on the host as `http://host.docker.internal:11434` so the container can reach it.

The API will be available at `http://localhost:8000`.

---

### API Usage

#### 1. Add Knowledge (`POST /add`)

- **Endpoint**: `POST /add`
- **Body** (form or JSON field `text`):

Example with `curl` (form-encoded):

```bash
curl -X POST "http://localhost:8000/add" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "text=Kubernetes is a container orchestration platform used to manage containers at scale."
```

Expected response (example):

```json
{
  "status": "success",
  "message": "Content added to knowledge base",
  "id": "generated-uuid-here"
}
```

#### 2. Query the Knowledge Base (`POST /query`)

- **Endpoint**: `POST /query`
- **Body** (form or JSON field `q`): your question.

Example with `curl` (form-encoded):

```bash
curl -X POST "http://localhost:8000/query" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "q=What is Kubernetes used for?"
```

Example response:

```json
{
  "answer": "Kubernetes is a container orchestration platform used to manage containers and applications at scale..."
}
```

---

### Notes & Limitations

- **Model**: Hard-coded to `tinyllama` in `app.py`. Change the model name if you want to use a different Ollama model.
- **Context size**: Currently only the **top 1** document from Chroma is used as context.
- **Schema**: Inputs are plain strings (`q` for questions, `text` for knowledge). There is no explicit Pydantic model yet.
- **Error handling**: Basic error handling for `/add`; `/query` assumes Chroma and Ollama respond correctly.

---

### Extending the Project

Some potential improvements:

- Add Pydantic request/response models for stricter typing and validation.
- Support multiple documents per query and concatenate or summarize them before sending to the LLM.
- Add authentication (API keys, JWT, etc.) if exposing publicly.
- Add endpoints to list or delete documents from the Chroma collection.

