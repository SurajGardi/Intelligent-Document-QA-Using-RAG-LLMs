# Intelligent Document QA Using RAG & LLMs

An intelligent document question-answering application built using **Retrieval-Augmented Generation (RAG)** and **Large Language Models (LLMs)**.

The application enables users to upload PDF documents, extract and process their content, retrieve semantically relevant information, and generate context-aware answers using a locally running LLM through Ollama.

The project combines document processing, semantic search, vector databases, and generative AI to provide an interactive document-based question-answering experience.

---

## Project Overview

Traditional keyword-based document searching can make it difficult to find specific information across lengthy documents.

This project addresses that challenge through a Retrieval-Augmented Generation (RAG) approach. Instead of relying entirely on the LLM's pre-trained knowledge, the application retrieves relevant information from the uploaded document and uses that information as context when generating an answer.

### Key Features

- **PDF Document Processing:** Extract textual content from uploaded PDF documents.
- **Text Chunking:** Divide extracted content into smaller, manageable text segments.
- **Semantic Embeddings:** Generate vector representations of text using Sentence Transformers.
- **Vector Search:** Store and retrieve semantically relevant text chunks using FAISS.
- **Retrieval-Augmented Generation:** Provide retrieved document context to an LLM for answer generation.
- **Local LLM Integration:** Integrate Ollama with the Llama 3 model for locally generated responses.
- **Interactive Interface:** Provide a user-friendly document interaction experience using Streamlit.

---

## System Architecture

The application follows a Retrieval-Augmented Generation workflow.

```mermaid
flowchart TD
    A["Upload PDF Document"] --> B["PDF Text Extraction"]
    B --> C["Text Chunking"]
    C --> D["Sentence Transformer Embeddings"]
    D --> E["FAISS Vector Database"]
    F["User Question"] --> G["Question Embedding"]
    G --> H["Semantic Similarity Search"]
    E --> H
    H --> I["Retrieve Relevant Text Chunks"]
    I --> J["Build Context for LLM"]
    J --> K["Ollama - Llama 3"]
    K --> L["Generate Context-Aware Answer"]
    L --> M["Display Answer in Streamlit"]
```

---

## How It Works

The application processes documents and user questions through the following stages.

### 1. PDF Document Upload and Extraction

- The user uploads a PDF document through the Streamlit interface.
- The application extracts textual content from the uploaded document.
- The extracted text becomes the input for subsequent processing.

### 2. Text Chunking

- The extracted document content is divided into smaller text segments.
- Chunking makes document content easier to process and retrieve.
- These segments form the searchable units of the document.

### 3. Embedding Generation

- Sentence Transformers are used to convert text chunks into numerical vector representations.
- These embeddings capture semantic information from the text.
- Similarity between document content and user questions can then be evaluated in vector space.

### 4. Vector Database and Semantic Search

- FAISS is used to store and search vector representations.
- A user's question is converted into an embedding.
- Semantic similarity search identifies the most relevant document chunks.

### 5. Retrieval-Augmented Generation

- Retrieved text chunks are supplied as context to the language model.
- Ollama provides the local LLM integration.
- Llama 3 generates an answer using the retrieved document context.

### 6. Answer Presentation

- The generated response is returned through the Streamlit interface.
- Users can interact with the application and ask questions about the uploaded document.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application interface |
| Retrieval-Augmented Generation (RAG) | Combines document retrieval with LLM generation |
| Large Language Models (LLMs) | Context-aware answer generation |
| Sentence Transformers | Semantic embedding generation |
| FAISS | Vector storage and similarity search |
| Ollama | Local LLM execution and integration |
| Llama 3 | Language model used for response generation |
| PDF Processing Library | Extracting text from PDF documents |

---

## Project Structure

```text
Intelligent-Document-QA-Using-RAG-LLMs/
│
├── README.md
├── .gitignore
├── requirements.txt
├── .env.example
│
├── app.py
│
├── src/
│   ├── __init__.py
│   ├── document_loader.py
│   ├── text_splitter.py
│   ├── embeddings.py
│   ├── vector_store.py
│   └── rag_pipeline.py
│
├── assets/
│   └── screenshots/
│
├── data/
│   └── sample_documents/
│
└── tests/
```

*Note: This is the proposed organization of the repository. Update the structure to match the actual implementation files.*

---

## Installation and Setup

### Prerequisites

Before running the application, ensure that the following are installed:

- Python 3.x
- pip package manager
- Git
- Ollama
- Llama 3 model available through Ollama

### 1. Clone the Repository

```bash
git clone https://github.com/SurajGardi/Intelligent-Document-QA-Using-RAG-LLMs.git
```

Navigate into the project directory:

```bash
cd Intelligent-Document-QA-Using-RAG-LLMs
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

### 4. Configure Ollama

Install Ollama and ensure its local service is running.

Download the required Llama 3 model:

```bash
ollama pull llama3
```

Verify the model:

```bash
ollama list
```

The model name and Ollama configuration should match the application code.

### 5. Run the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

Open the local URL displayed in the terminal to access the application.

*Note: Replace `app.py` with the actual Streamlit entry-point filename if it is different.*

---

## Key Concepts Demonstrated

This project provides practical implementation experience with the following concepts:

- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)
- Document ingestion and PDF text extraction
- Text preprocessing and chunking
- Semantic search and vector embeddings
- Sentence Transformers
- FAISS vector indexing and similarity retrieval
- Local LLM integration using Ollama
- Context-aware prompt construction
- Interactive application development using Streamlit

---

## Potential Applications

The document question-answering workflow can be adapted for:

- Research paper exploration
- Technical documentation search
- Academic document assistance
- Business report analysis
- Internal knowledge-base question answering
- Policy and procedure document exploration

These are potential applications of the approach, not claims that each has been separately implemented or tested in this project.

---

## Limitations and Considerations

- Answer quality depends on the quality and relevance of the extracted document text.
- Scanned PDFs may require OCR support if they do not contain extractable text.
- Retrieval quality depends on the embedding model, chunking strategy, and search configuration.
- LLM responses may contain inaccuracies, so important information should be verified against the original document.
- Local model execution requires sufficient system resources.
- The application should not be treated as a substitute for professional review of critical documents.

---

## Future Enhancements

- Support for multiple document formats.
- Multi-document question answering.
- Improved chunking and retrieval strategies.
- Metadata-based filtering and document management.
- Display of retrieved source passages alongside answers.
- Conversation history and multi-turn question answering.
- Improved evaluation of retrieval relevance and answer quality.
- Deployment through a suitable cloud or local hosting environment.

---

## Author

**Suraj Gardi**

M.Sc. Computer Science | Aspiring Software Developer

- GitHub: [SurajGardi](https://github.com/SurajGardi)

---

**If you find this project useful, consider giving the repository a star!**