<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/AstraDB-0D1117?style=for-the-badge&logo=datastax&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
</p>

# 🧠 DeepRead AI

> **An intelligent, production-grade RAG (Retrieval-Augmented Generation) pipeline that can ingest virtually any document format, index it using hybrid search, and answer natural-language questions with pinpoint accuracy.**

DeepRead AI combines semantic vector search, keyword-based inverted indexing, and cross-encoder reranking into a single, tunable pipeline — exposed via a clean FastAPI REST API.

---

## 📑 Table of Contents

- [✨ Key Features](#-key-features)
- [🏗️ Architecture Overview](#️-architecture-overview)
- [🔧 Tech Stack](#-tech-stack)
- [📁 Project Structure](#-project-structure)
- [⚙️ Setup & Installation](#️-setup--installation)
- [🔐 Environment Variables](#-environment-variables)
- [🚀 Running the Application](#-running-the-application)
- [📡 API Reference](#-api-reference)
- [🔍 How the RAG Pipeline Works](#-how-the-rag-pipeline-works)
- [🎛️ Tunable Parameters](#️-tunable-parameters)
- [🗂️ Supported File Formats](#️-supported-file-formats)
- [🛣️ Roadmap](#️-roadmap)

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **Multi-Format Ingestion** | PDF, DOCX, PPTX, Excel (XLSX/XLS), Images (JPG/PNG), ZIP archives, and web URLs |
| **Hybrid Search** | Combines dense semantic vector search with sparse keyword inverted-index search |
| **Cross-Encoder Reranking** | Uses `BAAI/bge-reranker-base` to rerank candidates with weighted scoring for maximum relevance |
| **Automatic Translation** | Detects non-English documents and auto-translates them before indexing |
| **Link Scraping** | Extracts and scrapes hyperlinks found inside PDFs to enrich the knowledge base |
| **Vision-Based OCR** | Uses OpenAI GPT-4o-mini Vision API to extract text from images |
| **Deduplication** | Redis-backed tracking prevents re-processing of already-indexed documents |
| **Async-First Design** | Built entirely on `asyncio` for high-throughput, non-blocking I/O |
| **Tunable Pipeline** | All retrieval weights and top-k values are configurable per request via the API |

---

## 🏗️ Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT REQUEST                           │
│              POST /hackrx/run  { documents, questions }         │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                     FastAPI (api_wrapper.py)                     │
│  • Validates request (Pydantic)                                 │
│  • Downloads file from URL → temp file                          │
│  • Routes to correct processor based on file extension          │
└────────────────────────────┬─────────────────────────────────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
┌──────────────────┐ ┌─────────────┐ ┌─────────────────┐
│  STAGE 1:        │ │  Redis      │ │  Link Scraper   │
│  Text Extraction │ │  Dedup      │ │  (PDFs only)    │
│  PDF/DOCX/PPTX/  │ │  Check      │ │  aiohttp        │
│  Excel/Image/URL │ │             │ │                 │
└────────┬─────────┘ └─────────────┘ └─────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│                    STAGE 2: INDEXING (worker.py)                 │
│                                                                  │
│  ┌────────────────┐    ┌──────────────────┐   ┌──────────────┐  │
│  │  Chunking      │───▶│  Dense Embeddings │──▶│  Astra DB    │  │
│  │  (Recursive)   │    │  (OpenAI)         │   │  (Vectors)   │  │
│  └────────────────┘    └──────────────────┘   └──────────────┘  │
│         │                                                        │
│         │              ┌──────────────────┐   ┌──────────────┐  │
│         └─────────────▶│  Inverted Index   │──▶│  Astra DB    │  │
│                        │  (NLTK tokens)    │   │  (Keywords)  │  │
│                        └──────────────────┘   └──────────────┘  │
└──────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│                   STAGE 3: RETRIEVAL & ANSWERING                 │
│                                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │  Semantic    │  │  Keyword     │  │  Cross-Encoder       │   │
│  │  Search      │──│  Search      │──│  Reranker            │   │
│  │  (parallel)  │  │  (parallel)  │  │  (weighted scoring)  │   │
│  └─────────────┘  └──────────────┘  └──────────┬───────────┘   │
│                                                  │               │
│                                      ┌───────────▼───────────┐  │
│                                      │  LLM Answer Gen       │  │
│                                      │  (GPT-4o-mini, CoT)   │  │
│                                      └───────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🔧 Tech Stack

| Layer | Technology |
|---|---|
| **API Framework** | FastAPI + Uvicorn |
| **LLM & Embeddings** | OpenAI GPT-4o-mini / `text-embedding-3-small` |
| **Vector Database** | DataStax Astra DB (Cassandra-backed) |
| **Caching / Dedup** | Redis |
| **Reranker Model** | `BAAI/bge-reranker-base` (CrossEncoder via sentence-transformers) |
| **Text Splitting** | LangChain `RecursiveCharacterTextSplitter` |
| **NLP Utilities** | NLTK (tokenization, stopword removal) |
| **Document Parsing** | PyMuPDF, python-docx, python-pptx, pandas, BeautifulSoup |
| **Translation** | `langdetect` + `deep-translator` (Google Translate) |
| **Async HTTP** | aiohttp |

---

## 📁 Project Structure

```
DeepRead-AI/
├── api_wrapper.py       # FastAPI application — request handling, routing, lifecycle
├── worker.py            # Core RAG engine — extraction, indexing, retrieval, answering
├── requirements.txt     # Python dependencies
├── Procfile             # Deployment configuration (Heroku-compatible)
├── .env                 # Environment variables (not committed)
└── README.md            # You are here
```

| File | Responsibility |
|---|---|
| `api_wrapper.py` | Defines the REST API, handles file downloads, routes documents to the correct processing pipeline, and orchestrates the Q&A flow. |
| `worker.py` | Contains the full RAG pipeline: text extraction (8 formats), chunking, embedding generation, inverted index construction, hybrid retrieval, cross-encoder reranking, and LLM answer generation. |

---

## ⚙️ Setup & Installation

### Prerequisites

- **Python 3.10+**
- **Redis** — running locally or a hosted instance (e.g., Redis Cloud)
- **DataStax Astra DB** account — [Sign up free](https://astra.datastax.com)
- **OpenAI API Key** — [Get one here](https://platform.openai.com/api-keys)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/DeepRead-AI.git
cd DeepRead-AI
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> **Note:** The first run will download the `BAAI/bge-reranker-base` model (~1.1 GB) and NLTK data packages automatically.

---

## 🔐 Environment Variables

Create a `.env` file in the project root with the following variables:

```env
# Redis connection URL
REDIS_URL=redis://localhost:6379

# OpenAI API key for embeddings & LLM
OPENAI_API_KEY=sk-your-openai-api-key

# DataStax Astra DB credentials
ASTRA_DB_API_ENDPOINT=https://your-db-id-region.apps.astra.datastax.com
ASTRA_DB_APPLICATION_TOKEN=AstraCS:your-token-here
```

| Variable | Description |
|---|---|
| `REDIS_URL` | Connection string for your Redis instance |
| `OPENAI_API_KEY` | API key for OpenAI (used for embeddings via `text-embedding-3-small` and answers via `gpt-4o-mini`) |
| `ASTRA_DB_API_ENDPOINT` | Your Astra DB Data API endpoint URL |
| `ASTRA_DB_APPLICATION_TOKEN` | Application token for authenticating with Astra DB |

---

## 🚀 Running the Application

### Start Redis (if running locally)

```bash
redis-server
```

### Start the API Server

```bash
uvicorn api_wrapper:app --host 0.0.0.0 --port 8000 --reload
```

The API will be available at `http://localhost:8000`.

### Interactive Docs

Once running, visit the auto-generated API documentation:

- **Swagger UI**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **ReDoc**: [http://localhost:8000/redoc](http://localhost:8000/redoc)

---

## 📡 API Reference

### `GET /`

Health check endpoint.

**Response:**
```json
{
  "message": "DeepRead AI RAG Worker API is live"
}
```

---

### `POST /hackrx/run`

Submit a document and a list of questions. The API will ingest the document (if new), run the full RAG pipeline, and return answers.

**Request Body:**

```json
{
  "documents": "https://example.com/report.pdf",
  "questions": [
    "What is the main conclusion of the report?",
    "What methodology was used in the study?"
  ],
  "semantic_weight": 0.7,
  "keyword_weight": 0.3,
  "k_semantic": 30,
  "k_keyword": 30,
  "k_rerank": 15
}
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `documents` | `string` | ✅ | — | URL of the document to process |
| `questions` | `list[str]` | ✅ | — | Questions to answer about the document |
| `semantic_weight` | `float` | ❌ | `0.7` | Weight for semantic search in reranking |
| `keyword_weight` | `float` | ❌ | `0.3` | Weight for keyword search in reranking |
| `k_semantic` | `int` | ❌ | `30` | Number of semantic search candidates |
| `k_keyword` | `int` | ❌ | `30` | Number of keyword search candidates |
| `k_rerank` | `int` | ❌ | `15` | Number of final contexts after reranking |

**Response:**

```json
{
  "job_id": "report-a1b2c3d4",
  "answers": [
    "The main conclusion is that...",
    "The study employed a mixed-methods approach involving..."
  ]
}
```

---

## 🔍 How the RAG Pipeline Works

### 1. Document Ingestion & Text Extraction

When a new document URL is submitted, the pipeline:
1. **Downloads** the file from the provided URL to a temporary location.
2. **Detects the file type** from the URL extension and routes it to the appropriate extractor (PDF → PyMuPDF, DOCX → python-docx, etc.).
3. **Extracts raw text** from the document.
4. **Scrapes linked URLs** found inside PDFs to enrich context.
5. **Auto-translates** non-English content to English using `deep-translator`.

### 2. Chunking & Indexing

The extracted text is then processed in two parallel indexing paths:

- **Dense Vector Index**: Text is split into chunks using `RecursiveCharacterTextSplitter` (1000 chars, 100 overlap), embedded via OpenAI's `text-embedding-3-small`, and stored in Astra DB's vector collection with cosine similarity.
- **Sparse Keyword Index**: An inverted index is built by tokenizing chunks, removing NLTK stopwords, and mapping each token to the chunk IDs that contain it — stored in a separate Astra DB collection.

### 3. Hybrid Retrieval

At query time, both search strategies run **in parallel** using `asyncio.to_thread`:

- **Semantic Search**: The query is embedded and a vector similarity search retrieves the top-k candidates.
- **Keyword Search**: The query is tokenized, matched against the inverted index, and chunks are ranked by token-hit frequency.

Results are merged into a unified candidate pool with source tracking (`semantic`, `keyword`, or `both`).

### 4. Cross-Encoder Reranking

If the candidate pool is large enough, a `BAAI/bge-reranker-base` CrossEncoder scores each (query, chunk) pair. Scores are then **weighted** by source:

- Chunks found via **semantic** search → `score × semantic_weight`
- Chunks found via **keyword** search → `score × keyword_weight`
- Chunks found via **both** → `score × (semantic_weight + keyword_weight)`

The top-k reranked chunks become the final context.

### 5. LLM Answer Generation

The final context chunks are fed into **GPT-4o-mini** with a Chain-of-Thought prompt that enforces:
- Strict source adherence (no hallucination)
- Language-matched responses
- Concise, single-paragraph answers

---

## 🎛️ Tunable Parameters

All pipeline parameters can be adjusted **per request** via the API:

| Parameter | Default | Effect |
|---|---|---|
| `semantic_weight` | `0.7` | Higher values favor semantically similar chunks during reranking |
| `keyword_weight` | `0.3` | Higher values favor exact keyword matches during reranking |
| `k_semantic` | `30` | Number of candidates retrieved from vector search |
| `k_keyword` | `30` | Number of candidates retrieved from keyword search |
| `k_rerank` | `15` | Number of final context chunks passed to the LLM |

**Tuning tips:**
- For **factual/technical** documents → increase `keyword_weight` (e.g., 0.5/0.5)
- For **narrative/conceptual** documents → keep default or increase `semantic_weight`
- For **very large** documents → increase `k_semantic` and `k_keyword` to broaden the search
- For **faster responses** → lower `k_rerank` (fewer chunks = shorter LLM context)

---

## 🗂️ Supported File Formats

| Format | Extension(s) | Extraction Method |
|---|---|---|
| PDF | `.pdf` | PyMuPDF (`fitz`) + embedded URL scraping |
| Word Document | `.docx` | `python-docx` |
| PowerPoint | `.pptx` | `python-pptx` |
| Excel Spreadsheet | `.xlsx`, `.xls` | `pandas` + `openpyxl` |
| Images | `.jpg`, `.jpeg`, `.png` | OpenAI GPT-4o-mini Vision API |
| ZIP Archive | `.zip` | Recursively extracts & processes all supported files inside |
| Web Page | Any URL without a file extension | `aiohttp` + `BeautifulSoup` |

---

## 🛣️ Roadmap

- [ ] Add support for `.txt` and `.csv` file formats
- [ ] Implement streaming responses for long answers
- [ ] Add conversation memory for multi-turn Q&A
- [ ] Support batch document uploads
- [ ] Add authentication & rate limiting
- [ ] Dashboard UI for document management
- [ ] Docker containerization & docker-compose setup

---

## 📄 License

This project was built for the **Bajaj Finserv's HackRx 6.0** hackathon.
---
