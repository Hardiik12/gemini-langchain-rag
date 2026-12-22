# Gemini LangChain RAG

Practical notebooks and a mixed-format DSA corpus for learning and building **Retrieval-Augmented Generation (RAG)** pipelines with **Google Gemini**, **LangChain**, **ChromaDB**, **Hybrid Retrieval (TF-IDF, BM25, RRF)**, **MongoDB**, and **pgvector**.

## Project Structure

```text
gemini-langchain-rag/
├── .env.example                  # API key template (copy to .env)
├── .gitignore
├── README.md
├── requirements.txt              # Unified Python dependencies
├── data/
│   └── documents/                # Mixed-format DSA RAG corpus
│       ├── README.txt
│       ├── PDF/                  # Searching/sorting, hashing, heaps
│       ├── Word/                 # Trees/BST, graphs/BFS/DFS
│       └── Text/                 # Complexity, arrays/strings, stacks/queues
└── notebooks/
    ├── CO3_01_Multi_Format_Basic_RAG_Gemini_Chroma.ipynb
    ├── CO3_02_Citations_and_Retrieval_Evaluation_Updated.ipynb
    ├── CO3_03_Sparse_Dense_Hybrid_Retrieval_Updated.ipynb
    ├── CO3_04_MongoDB_Chroma_Atlas_pgvector.ipynb
    ├── RAG_LangChain_DSA_Tutor.ipynb
    └── v1/                       # Earlier single-format CO3 notebooks
        ├── CO3_01_Basic_RAG_Pipeline_Gemini_LangChain_Chroma.ipynb
        ├── CO3_02_RAG_Citation_and_Retrieval_Evaluation.ipynb
        └── CO3_03_Sparse_Dense_Hybrid_Retrieval_TFIDF_BM25_RRF.ipynb
```

## Setup

1. **Create and activate a virtual environment** (Python 3.11 recommended on Intel macOS for PyTorch/Sentence-Transformers wheels):
   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install --prefer-binary -r requirements.txt
   ```

3. **Configure environment variables**:
   ```bash
   cp .env.example .env
   ```
   Add your Gemini API key to `.env`.

4. **Launch Jupyter from the project root**:
   ```bash
   jupyter lab
   ```
   > **Note:** The `CO3_01`–`CO3_03` notebooks resolve `PROJECT_ROOT = Path.cwd()`, so start Jupyter from the repository root (or update `PROJECT_ROOT` in the setup cell).

## Notebooks Overview

| Notebook | Focus |
| :--- | :--- |
| `CO3_01_Multi_Format_Basic_RAG_Gemini_Chroma.ipynb` | Load PDF, DOCX, and TXT files, create deterministic chunk IDs, embed with Gemini, and store in ChromaDB. |
| `CO3_02_Citations_and_Retrieval_Evaluation_Updated.ipynb` | Citation traceability, source verification, and retrieval evaluation metrics (Hit Rate@k, MRR). |
| `CO3_03_Sparse_Dense_Hybrid_Retrieval_Updated.ipynb` | Compare TF-IDF, BM25, Gemini dense retrieval, and Reciprocal Rank Fusion (RRF). |
| `CO3_04_MongoDB_Chroma_Atlas_pgvector.ipynb` | System-of-record patterns with MongoDB + Chroma, Atlas Vector Search, and PostgreSQL `pgvector`. |
| `RAG_LangChain_DSA_Tutor.ipynb` | End-to-end LangChain AI Tutor for DSA (Module III). |
