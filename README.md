# PDF-RAG-Assistant

**Maintainer:** EHTISHAM SIDDIQUI

A PDF question-answering application built with Retrieval-Augmented Generation (RAG), OpenAI, ChromaDB, Pydantic, and Streamlit. It extracts text from uploaded PDF documents, retrieves relevant passages, and generates structured answers with source references and a confidence value.

## Features

- Upload and process PDF documents.
- Extract text from PDF files.
- Split extracted text into overlapping chunks.
- Store document chunks in ChromaDB for semantic retrieval.
- Generate answers using an OpenAI chat model.
- Validate structured answer data with Pydantic.
- Interact with the application through a Streamlit interface.

## Project structure

```text
PDF-RAG-Assistant/
├── app.py
├── main.py
├── models/
│   └── schema.py
├── rag/
│   ├── ingest.py
│   ├── pdf_loader.py
│   ├── prompt.py
│   └── retrieve.py
├── utils/
│   └── openai_client.py
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Requirements

- Python 3.9 or later
- An OpenAI API key

## Installation

Create and activate a virtual environment.

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Configure the OpenAI API key

Set the `OPENAI_API_KEY` environment variable before running the application.

**Windows PowerShell:**

```powershell
$env:OPENAI_API_KEY = "your-api-key"
```

**macOS/Linux:**

```bash
export OPENAI_API_KEY="your-api-key"
```

Do not commit API keys or other secrets to Git. The `.env` file is ignored by Git; if you prefer using one, create it locally and load it with `python-dotenv` in your application.

## Run the application

Start the Streamlit interface:

```bash
streamlit run app.py
```

Upload a PDF through the interface, wait for ingestion to complete, then enter a question about the document.

## How it works

1. **PDF loading:** `rag/pdf_loader.py` extracts text from the uploaded PDF.
2. **Chunking and ingestion:** `rag/ingest.py` divides the text into overlapping chunks and adds them to a ChromaDB collection using OpenAI embeddings.
3. **Retrieval:** `rag/retrieve.py` searches the vector collection for relevant chunks.
4. **Prompt construction:** `rag/prompt.py` builds a prompt from the question and retrieved context.
5. **Answer generation:** `utils/openai_client.py` calls the OpenAI API and requests JSON output.
6. **Validation:** `models/schema.py` defines the Pydantic schema used to validate the answer.

## Configuration and limitations

- The current implementation uses the OpenAI `text-embedding-3-small` embedding model and `gpt-4.1-mini` chat model.
- The current ChromaDB client is created in-process. Persistence and production deployment configuration may need to be added for a long-running deployment.
- The ingestion code creates a collection at import time and uses chunk indexes as IDs. Re-ingestion and multi-document workflows may require additional handling.
- The answer schema expects `answer`, `sources`, and `confidence` fields. Review the retrieval and prompt behavior against your own PDFs before relying on results.

## Project showcase website

A static project showcase page for the PDF-RAG-Assistant project.

### Run the showcase locally

Open `index.html` in a browser. No build step or package installation is required.

### Customize before sharing

Edit `index.html` and replace the pending GitHub, demo-video, screenshot, and report placeholders with genuine project artifacts. The page deliberately labels evaluation metrics as not measured; only publish results after running and documenting the evaluation.

### Publish with GitHub Pages

1. Create a repository for the website (or add these files to an existing repository).
2. Put `index.html` in the repository root.
3. In GitHub, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site and open the generated URL.

The page describes the inspected project stack: Python, Streamlit, OpenAI API, ChromaDB, Pydantic, pypdf, and python-dotenv. It does not claim LangChain or Pinecone are implemented.

### Project evidence (C10)

| Evidence | Status |
| --- | --- |
| Public GitHub repository with code and setup | Verify after publishing |
| 3–5 minute document Q&A demo with citations | Pending |
| 8–10 screenshots of upload, questions, answers and evaluation | Pending |
| 1–2 page evaluation report covering 500+ queries, accuracy, relevance and hallucination fixes | Not measured yet |
| Project report covering problem, tools, chunking and embeddings | Pending |

GitHub Pages hosts the static showcase only; the Streamlit application must be run separately.

## License and attribution

This project includes the Mozilla Public License 2.0. The complete license text is provided in [LICENSE](LICENSE). Keep the license and applicable copyright or attribution notices with distributed copies and modifications. See https://mozilla.org/MPL/2.0/ for the license terms.

**Maintainer:** EHTISHAM SIDDIQUI


## Project Demo Video

Watch the PDF-RAG-Assistant application demonstration covering PDF upload, document processing, AI-generated answers, source citations and evaluation results.

[Watch Demo Video on Google Drive](https://drive.google.com/drive/folders/1SwmlblGVCape8zYH23f9ab9VTXiXnppB?usp=sharing)

