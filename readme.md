### Conversation Q&A Chatbot
This project implements a Conversational Question Answering (QA) system that allows users to interact with documents in a chat-like manner. It integrates large language models (LLMs) with retrieval-augmented generation (RAG) techniques to provide accurate, context-aware responses.

# 🚀 Features
- Conversational QA with memory (chat history preserved).
- Uses Llama3-8b-8192 (via Groq API) for natural language generation.
- HuggingFace embeddings (all-MiniLM-L6-v2) for semantic similarity.
- Chroma vector database for efficient document retrieval.
- Web document ingestion via BeautifulSoup (bs4).
- Example dataset: Lilian Weng’s blog on AI agents.

-- In many Q&A applications we want to allow the user to have a back-and-forth conversation, meaning the application needs some sort of "memory" of past questions and answers, and some logic for incorporating those into its current thinking.

In this guide we focus on adding logic for incorporating historical messages. Further details on chat history management is covered in the previous videos.

We will cover two approaches:

- Chains, in which we always execute a retrieval step;
- Agents, in which we give an LLM discretion over whether and how to execute a retrieval step (or multiple steps).

# 🛠️ Technology Stack
- Python 3.10+
- LangChain – Orchestration framework for LLM apps.
- Groq LLM API – For fast inference using ChatGroq.
- HuggingFace Transformers – Embeddings model (all-MiniLM-L6-v2).
- ChromaDB – Vector storage and similarity search.
- BeautifulSoup4 (bs4) – HTML parsing for web content

# 📖 Methods
1. Document Loading
    - Web pages are fetched and parsed using WebBaseLoader with bs4.
2. Text Chunking
    - Documents are split into smaller chunks using RecursiveCharacterTextSplitter to optimize retrieval.
3. Embeddings
    - Chunks are encoded into vector embeddings using HuggingFace’s all-MiniLM-L6-v2.
4. Vector Store (Retriever)
    - Embeddings are stored in Chroma and queried via similarity search.
5. LLM Integration
    - ChatGroq (Llama3-8b-8192) is used to answer questions based on retrieved chunks.
6. Conversational Memory
    - The system maintains chat history for contextual responses.

# Example workflow:
- Load documents from a URL or local file.
- Ask a question in natural language.
- Get a context-aware answer from the LLM.

# 📌 Future Improvements
- Support for multiple document sources (PDFs, local text files).
- UI with Streamlit/Gradio for interactive demos.
- Fine-tuning with custom domain-specific datasets.