# RAG (Retrieval-Augmented Generation)

A Retrieval-Augmented Generation (RAG) pipeline using Groq API for context-aware response generation.

## Pipelines

### 1. Ingestion Pipeline
- PDF Document Loading
- Text Splitting
- Embedding Generation
- Vector Storage

### 2. Retrieval Pipeline
- Query Processing
- Semantic Search
- Relevant Document Retrieval

### 3. Generation Pipeline
- Context Preparation
- Prompt Construction
- LLM-based Response Generation using Groq API

## Tech Stack

- **Language:** Python
- **LLM Provider:** Groq API
- **LLM Integration:** LangChain, LangChain-Groq
- **Embeddings:** Sentence Transformers (`all-MiniLM-L6-v2`)
- **Vector Database:** ChromaDB
- **Document Loading:** PyPDF
- **Text Splitting:** RecursiveCharacterTextSplitter
- **Environment Management:** Python-dotenv
- **Development Environment:** Jupyter Notebook
