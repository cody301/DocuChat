
# 📄 DocuChat AI – Chat with Your PDFs

An AI-powered PDF question-answering system that allows users to upload PDF documents and interact with their content through natural language conversations.

DocuChat AI uses hybrid search, semantic embeddings, keyword-based retrieval, cross-encoder reranking, and an open-source Large Language Model (LLM) to generate detailed, context-aware answers with source references.

## 🚀 Features

- **PDF Upload:** Upload and process PDF documents.
- **AI-Powered Chat:** Ask questions and receive answers based on uploaded documents.
- **Hybrid Search:** Combines vector similarity search and BM25 keyword search.
- **Smart Reranking:** Uses a cross-encoder to improve the relevance of retrieved passages.
- **Source References:** Provides document and page references for retrieved information.
- **Context Awareness:** Supports follow-up questions using conversation history.
- **Open-Source LLM:** Uses Qwen 2.5 Instruct for answer generation.
- **Free Google Colab Setup:** Designed to run using Google Colab with a T4 GPU runtime.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Google Colab | Development and execution environment |
| PyMuPDF | PDF text extraction |
| ChromaDB | Vector database |
| Sentence Transformers | Text embeddings |
| BGE Small EN | Semantic embedding model |
| BM25 | Keyword-based retrieval |
| Cross-Encoder | Search result reranking |
| Qwen 2.5 Instruct | AI answer generation |
| Transformers | LLM integration |
| FastAPI | Backend API |
| Uvicorn | API server |

## 🧠 How It Works

DocuChat AI follows a Retrieval-Augmented Generation (RAG) architecture.

1. **PDF Upload:** Users upload PDF documents through the chatbot interface.
2. **Text Extraction:** PyMuPDF extracts text from the uploaded PDF files.
3. **Text Chunking:** Extracted text is divided into smaller overlapping chunks.
4. **Embedding Generation:** Sentence Transformers converts text chunks into vector embeddings.
5. **Vector Storage:** ChromaDB stores the embeddings along with document names and page numbers.
6. **Hybrid Retrieval:** Vector search and BM25 keyword search retrieve relevant passages.
7. **Reranking:** A cross-encoder ranks the retrieved passages based on relevance.
8. **Answer Generation:** Qwen 2.5 generates answers using the retrieved document context.
9. **Source References:** Relevant document names and page numbers are included in the retrieved source information.

## 📂 Project Structure

```text
DocuChat-AI/
│
├── rag_chatbot_colab_free_v2.ipynb
│   └── Main Google Colab notebook
│
└── README.md
    └── Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Open Google Colab

Upload the notebook to Google Colab or open it directly from your GitHub repository.

### 3. Enable GPU Runtime

In Google Colab:

- Navigate to Runtime.
- Select Change runtime type.
- Choose T4 GPU.
- Click Save.

### 4. Run the Notebook

Execute all notebook cells in order.

The required Python libraries and AI models will be installed or downloaded automatically.

### 5. Launch the Chatbot

After successful execution, the notebook generates a public access link to open the DocuChat AI application.

Upload your PDF documents and start asking questions!

## 📦 Main Dependencies

- pymupdf
- chromadb
- sentence-transformers
- rank-bm25
- accelerate
- transformers
- fastapi
- uvicorn
- torch

## ⚠️ Limitations

- Requires a GPU-enabled Google Colab runtime.
- Scanned PDFs without an existing text layer are not supported by the current text extraction pipeline.
- Model downloads require an internet connection.
- Google Colab runtime availability and resource limits may affect execution.
- The vector database is stored in the Colab environment by default and may not persist between sessions.

## 🔮 Future Enhancements

- Support for additional document formats such as DOCX and TXT.
- OCR support for scanned PDF documents.
- Persistent cloud-based document storage.
- Improved chat interface and user experience.
- Multi-user support and authentication.
- Conversation export and chat history management.
- Support for multiple open-source language models.

## 🎯 Project Objective

The main objective of DocuChat AI is to make information retrieval from PDF documents easier, faster, and more interactive.

Instead of manually searching through lengthy documents, users can simply ask questions and receive detailed answers generated from the uploaded content.

## 👨‍💻 Author

**Abiel Mathai**

Student Project | Artificial Intelligence & Machine Learning

## 📜 License

This project is intended for educational and learning purposes.

---

⭐ If you find this project interesting, consider giving the repository a star!
