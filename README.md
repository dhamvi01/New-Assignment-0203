
# Document Question Answering System (RAG-based)

## Overview

This repository contains a **Retrieval-Augmented Generation (RAG)** based system that enables users to ask natural language questions over a collection of documents (PDFs). The system retrieves relevant document chunks using vector similarity search and generates grounded answers using a Large Language Model (LLM).

The solution demonstrates core principles of modern **LLM-powered systems**, including document ingestion, embedding generation, vector storage, retrieval orchestration, and answer synthesis.

---

## a. Quick Setup Instructions

### Prerequisites

* Python **3.10+**
* Git
* OpenAI API key (or compatible LLM provider)

---

### 1️ Clone the Repository

```bash
git clone <repo-url>
cd <repo-name>
```

---

### 2️ Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows
```

---

### 3️ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️ Set Environment Variables

```bash
export OPENAI_API_KEY=your_api_key_here
```

(or use `.env` file)

---

### 5️ Run the Notebook / Script

```bash
python app.py
```

Ask questions against the loaded documents and receive contextual answers.

---

## b. Architecture Overview

### High-Level Architecture

```
User Query
    |
    v
Retriever (Vector Search)
    |
    v
Relevant Document Chunks
    |
    v
LLM (Answer Generation)
    |
    v
Final Answer + Sources
```

### Components

* **Document Loader**: Loads PDFs and extracts text
* **Text Splitter**: Breaks documents into overlapping chunks
* **Embedding Model**: Converts text into dense vectors
* **Vector Store**: Stores and retrieves vectors using similarity search
* **LLM**: Generates final answers grounded in retrieved context

---

## c. Productionization & Scalability (AWS / GCP / Azure)

To productionize this solution, the following would be required:

### Infrastructure

* **API Layer**: FastAPI / Flask for inference
* **Containerization**: Docker
* **Compute**:

  * AWS ECS / EKS
  * Azure App Service / AKS
  * GCP Cloud Run / GKE

### Storage

* Object Storage:

  * AWS S3 / Azure Blob / GCS
* Managed Vector DB:

  * Pinecone / Weaviate / Qdrant / Azure AI Search

### CI/CD

* GitHub Actions for:

  * Testing
  * Embedding refresh
  * Model updates
  * Automated deployment

### Scalability

* Horizontal scaling via stateless APIs
* Async request handling
* Caching frequent queries
* Background ingestion pipelines

---

## d. RAG / LLM Approach & Decisions

### Choices Considered

| Component     | Options Considered          | Final Choice       |
| ------------- | --------------------------- | ------------------ |
| LLM           | GPT-3.5, GPT-4, Open-source | GPT-4              |
| Embeddings    | OpenAI, HuggingFace         | HuggingFace MiniLM |
| Vector DB     | FAISS, Chroma, Pinecone     | Chroma             |
| Orchestration | LangChain, Custom           | LangChain          |

---

### Final Decisions & Rationale

* **LLM**: GPT-4 chosen for better reasoning and answer quality
* **Embeddings**: Lightweight sentence transformer for cost and speed
* **Vector DB**: Chroma for simplicity and local persistence
* **Chunking Strategy**: Overlapping chunks to preserve semantic continuity

---

### Prompt & Context Management

* Strict context injection from retrieved chunks
* No hallucination-prone free generation
* Sources attached to each response

---

### Guardrails

* Max token limits
* Retrieval-only grounding
* Query length checks

---

### Quality & Observability (Planned)

* Answer relevance scoring
* Retrieval hit-rate tracking
* Token usage logging

---

## e. Key Technical Decisions

* **Separation of concerns**: Ingestion, retrieval, and generation are modular
* **Chunk size tuning**: Balanced retrieval recall vs precision
* **Local vector persistence**: Faster iteration during development
* **Return source documents**: Improves explainability and trust

---

## f. Engineering Standards Followed

### Followed

* Modular, readable code
* Clear variable naming
* Reproducible environment setup
* Version-controlled experiments

### Skipped (Due to Time)

* Unit tests
* Advanced prompt evaluation
* Load testing
* Role-based access control

---

## g. Use of AI Tools in Development

AI tools were used to:

* Refine prompts and retrieval strategies
* Debug LangChain integration issues
* Improve code structure and documentation
* Validate architectural decisions

All outputs were reviewed and adapted manually.

---

## h. What I’d Do Differently With More Time

* Add automated evaluation (RAGAS / LLM-as-judge)
* Implement semantic caching
* Add document-level metadata filtering
* Build a UI (Streamlit / React)
* Enable online learning / feedback loops
* Add drift detection on embeddings

---

## Summary

This project demonstrates a **practical, extensible RAG system** with strong foundations for production deployment on any major cloud provider. The architecture is modular, explainable, and aligned with current industry best practices for LLM-powered applications.


