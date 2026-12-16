# PolicyGPT: Intelligent PDF Q&A System using RAG, OpenAI & ChromaDB
## pdf-rag-assistant
Build a Production-Ready RAG system for intelligent Q&amp;A over PDFs (policies, contracts, resumes). Powered by OpenAI Structured Outputs, Pydantic for schema enforcement, ChromaDB for local vector storage, and a Streamlit UI. Ideal for enterprise AI in legal, banking, and HR. Scalable, deterministic, and easy to deploy locally.

## Architecture Overview

PDFs → Text Extraction → Chunking → Embeddings → ChromaDB User Query → Retrieval → Prompt → OpenAI → JSON Output → UI

## Project Strature:

pdf-rag-assistant/
│── app.py
│── main.py
│── rag/
│   ├── ingest.py
│   ├── retrieve.py
│   ├── prompt.py
│   ├── pdf_loader.py
│── models/
│   ├── schema.py
│── utils/
│   ├── openai_client.py
│── data/
│   ├── sample.pdf
│── chroma_db/
│── requirements.txt
│── README.md
│── .env

## 🔥 Key Features
- 📄 Upload and process PDF documents
- 🔍 Semantic search using embeddings (vector database)
- 🧠 RAG pipeline (Retrieval + Generation)
- 📊 Structured JSON output (Pydantic schema)
- ⚡ Fast Streamlit UI for interaction
- 🏗️ Modular and production-ready architecture

---

## ⚙️ Tech Stack

- Python 3
- OpenAI API (LLM + Embeddings)
- ChromaDB (Vector Database)
- Pydantic (Structured Output Validation)
- Streamlit (Frontend UI)
- PyPDF (PDF Parsing)

---

## 🚀 Installation & Setup

```bash
git clone https://github.com/NxtGenCodeBase/pdf-rag-assistant.git
cd policygpt

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt

# PDF-RAG-Assistant Showcase Website

A static project showcase page for the PDF-RAG-Assistant project.

## Run locally

Open `index.html` in a browser. No build step or package installation is required.

## Customize before sharing

Edit `index.html` and replace the pending GitHub, demo-video, screenshot, and report placeholders with genuine project artifacts. The page deliberately labels evaluation metrics as not measured; only publish results after running and documenting the evaluation.

## Publish with GitHub Pages

1. Create a repository for the website (or add these files to an existing repository).
2. Put `index.html` in the repository root.
3. In GitHub, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site and open the generated URL.

The page describes the inspected project stack: Python, Streamlit, OpenAI API, ChromaDB, Pydantic, pypdf, and python-dotenv. It does not claim LangChain or Pinecone are implemented.
