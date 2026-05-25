# paper-store

**Research Paper DB — Vector Store + Metadata Store**

Local, edge-first storage for research papers. No cloud required — everything fits on a 1 TB SSD.

## Components
- `vector_db.py` — ChromaDB persistent vector store (cosine similarity, HNSW index)
- `paper_store.py` — SQLite async metadata store (title, authors, keywords, abstracts)

## Storage
- `data/chroma/` — ChromaDB vector files
- `data/papers.db` — SQLite database

## Part of
[joseph-isaac-kaggle](https://github.com/joseph-isaac-kaggle) — multi-agent Kaggle RAG system
