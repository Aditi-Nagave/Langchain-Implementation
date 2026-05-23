# LangChain Techniques Repository

Welcome to this repository focused on practical implementations of different LangChain concepts and workflows.  
This repository contains hands-on Jupyter Notebook implementations covering data ingestion, data transformation, embeddings, and vector database integrations used in modern Generative AI and RAG (Retrieval-Augmented Generation) systems.

---

# Repository Structure

```text
Langchain/
│
├── Data_Ingestion_Techniques/
│   ├── notebook1.ipynb
│   ├── notebook2.ipynb
│
├── Data_Transformation_Techniques/
│   ├── notebook1.ipynb
│   ├── notebook2.ipynb
│
├── Embedding_Techniques/
│   ├── huggingfaceEmbeddings.ipynb
│   ├── ollamaEmbeddings.ipynb
│
├── Vector_Database_Implementation_Techniques/
│   ├── notebook1.ipynb
│   ├── notebook2.ipynb
│
├── requirements.txt
└── README.md
```

---

# Topics Covered

## 1. Data Ingestion Techniques
Implementation of various methods to load and ingest data from different sources using LangChain loaders.

### Includes:
- Text file loading
- PDF loading
- CSV loading
- Web-based data loading
- Document loaders
- Structured and unstructured data ingestion

---

## 2. Data Transformation Techniques
Techniques for preprocessing and transforming documents before feeding them into LLM pipelines.

### Includes:
- Text chunking
- Recursive character splitting
- Token-based splitting
- Document cleaning
- Metadata handling
- Data preprocessing workflows

---

## 3. Embedding Techniques
Implementation of embedding models used for semantic search and Retrieval-Augmented Generation (RAG).

### Includes:
- Hugging Face embeddings
- Ollama embeddings
- Sentence Transformers
- Vector representations
- Semantic similarity concepts

### Technologies Used:
- Hugging Face
- Ollama
- LangChain

---

## 4. Vector Database Implementation Techniques
Implementation of vector databases for storing and retrieving embeddings efficiently.

### Includes:
- Vector storage
- Similarity search
- Retrieval pipelines
- Semantic search systems
- RAG architecture basics

### Vector Databases Explored:
- FAISS
- ChromaDB
- Pinecone (if implemented)
- In-memory vector stores

---

# Technologies Used

- Python
- Jupyter Notebook
- LangChain
- Hugging Face
- Ollama
- Vector Databases
- Generative AI Concepts
- NLP Techniques

---

# How to Run the Project

## 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
```

---

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Run Jupyter Notebook

```bash
jupyter notebook
```

---

# Learning Outcomes

Through this repository, you can learn:

- Fundamentals of LangChain
- Document ingestion pipelines
- Text preprocessing for LLMs
- Embedding generation
- Semantic search
- Vector databases
- Retrieval-Augmented Generation (RAG)
- Practical GenAI workflows

---

# Future Enhancements

- End-to-end RAG applications
- Chatbot implementations
- LangServe integration
- LangSmith monitoring
- Advanced vector search pipelines
- Multi-modal document handling

---

# Author

Aditi Nagave

---

# License

This project is created for learning and educational purposes.