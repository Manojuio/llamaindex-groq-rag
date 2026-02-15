# 📚 Document RAG System using LlamaIndex + Groq

## 🚀 Overview

This project implements a Retrieval-Augmented Generation (RAG) pipeline that allows users to ask questions from PDF documents and receive grounded, context-based answers.

The system:

* Loads a PDF
* Splits content into concept-based chunks
* Converts chunks into embeddings
* Retrieves the most relevant context
* Uses an LLM (Groq) to generate structured answers

This helps simulate a document-aware AI assistant that explains concepts directly from the source material.

---

## 🧠 Features

* PDF document ingestion
* Concept-aware chunking strategy
* Semantic search using embeddings
* Context-grounded answers
* Structured response formatting
* System prompt–controlled behavior
* Low-temperature factual responses

---

## 🏗️ Architecture

```
PDF → Chunking → Embeddings → Vector Index → Retrieval → Groq LLM → Structured Answer
```

Pipeline Flow:

1. Load document
2. Split into meaningful chunks
3. Convert chunks into vector embeddings
4. Store in vector index
5. Retrieve top relevant chunks for a question
6. Generate answer using Groq model

---

## 🛠️ Tech Stack

* Python
* LlamaIndex
* Groq (LLM)
* HuggingFace Embeddings
* Chroma / Vector Store
* Jupyter Notebook

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository

```
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2️⃣ Install dependencies

If using pyproject:

```
pip install .
```

Or install manually:

```
pip install llama-index llama-index-llms-groq llama-index-embeddings-huggingface chromadb pypdf
```

### 3️⃣ Set your Groq API key

In Python:

```
import os
os.environ["GROQ_API_KEY"] = "YOUR_API_KEY"
```

Or in PowerShell:

```
setx GROQ_API_KEY "YOUR_API_KEY"
```

### 4️⃣ Add your PDF

Place any document inside:

```
/data
```

Example:

```
data/java.pdf
```

### 5️⃣ Run the project

```
python main.py
```

Or explore using:

```
notebook/rag_pipeline_experiment.ipynb
```

---

## 💬 Example Questions

* What is JVM?
* Explain inheritance in Java
* What is polymorphism?
* Difference between JDK and JRE

---

## 🎯 Design Choices

* Medium chunk size used to preserve conceptual explanations
* Overlap added to avoid breaking sentence meaning
* Low temperature for factual, grounded responses
* System prompt ensures answers come only from document context

---

## 📂 Project Structure

```
RAGPROJECT1/
├── data/                # Place PDFs here
├── notebook/            # Experiment notebook
├── main.py              # Main pipeline runner
├── pyproject.toml       # Dependencies
├── README.md            # Project documentation
└── .gitignore
```

---

## 📈 Future Improvements

* Support multiple PDFs
* Add FastAPI interface
* Implement reranking for better retrieval
* Hybrid search (semantic + keyword)

---

## 👨‍💻 Author

Built as a learning project to understand real-world RAG system design, including chunking strategy, embeddings, retrieval tuning, and prompt control.
