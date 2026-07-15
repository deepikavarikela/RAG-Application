# Retrieval-Augmented Generation (RAG) Application

## Project Overview

This project implements a Retrieval-Augmented Generation (RAG) pipeline that answers user questions based on the content of a PDF document. Instead of relying solely on the language model's knowledge, the application retrieves the most relevant document chunks and uses them as context to generate accurate responses.

The project is implemented in Google Colab using LangChain, FAISS, Hugging Face Embeddings, and Groq's Llama 3.1 model.

---

## Features

- Load PDF documents
- Split documents into smaller text chunks
- Generate embeddings using Hugging Face
- Store embeddings in FAISS Vector Database
- Retrieve relevant document chunks
- Generate context-aware answers using Groq Llama 3.1
- Prompt-based Retrieval-Augmented Generation

---

## Technologies Used

- Python
- Google Colab
- LangChain
- FAISS
- Hugging Face Embeddings
- Groq API
- Llama 3.1 8B Instant
- PyPDF

---

## Workflow

1. Load PDF document
2. Split the document into chunks
3. Generate text embeddings
4. Store embeddings in FAISS
5. Retrieve relevant chunks based on the user's query
6. Pass the retrieved context to the LLM
7. Generate the final response

---

## Installation

```bash
pip install langchain
pip install langchain-community
pip install langchain-groq
pip install faiss-cpu
pip install sentence-transformers
pip install pypdf
```

---

## Example

### Query

```
When did IPL start?
```

### Response

```
The IPL started in 2008.
```

---

## Results

- Successfully implemented an end-to-end RAG pipeline.
- Improved response accuracy by retrieving relevant document context.
- Demonstrated semantic search using FAISS.
- Generated context-aware responses using Groq Llama 3.1.
