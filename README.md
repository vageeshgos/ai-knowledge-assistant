# 🧠 AI Knowledge Assistant

An **AI-powered knowledge base assistant** using RAG (Retrieval-Augmented Generation), LangChain, and vector search to answer questions from your own documents.

---

## 📌 What is this project?

Upload your PDFs or documents, and ask questions in natural language. The assistant finds the most relevant sections using vector similarity search and generates precise answers using an LLM — no hallucinations, grounded in your data.

---

## 🗂️ Project Structure

| File | Description |
|---|---|
| `streamlit_app.py` | Main Streamlit web app |
| `requirements.txt` | Python dependencies |

---

## ✨ Features

- Upload and index your own documents (PDF, TXT)
- Semantic vector search with FAISS / ChromaDB
- RAG pipeline for accurate, source-grounded answers
- Clean Streamlit chat interface
- Supports multiple LLM backends

---

## 🛠️ Tech Stack

- Python
- LangChain
- FAISS / ChromaDB (Vector Store)
- HuggingFace Embeddings
- Streamlit
- OpenAI / Groq LLM

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

---

## 👤 Author

**Vageesh Goswami** — AI/ML Developer from Jaipur, India
[LinkedIn](https://www.linkedin.com/in/vageesh-goswami/) | [Portfolio](https://vageesh-goswami.netlify.app)
