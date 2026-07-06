# Agentic-RAG

An agentic Retrieval-Augmented Generation (RAG) web app that indexes PDF text and images using a vector database (FAISS) via backend. Users can query the knowledge base using natural language — the application uses OpenAI's GPT model to process queries and return relevant information using an agentic retrieve-and-generate pipeline.

![GitHub License](https://img.shields.io/github/license/bullig2404/Agentic-RAG?style=flat&label=License&labelColor=%23201f31)

## Get Started

- Clone the repository: `git clone https://github.com/bullig2404/Agentic-RAG.git`
- Navigate to the project directory: `cd Agentic-RAG`
- See the `README.md` in the [backend](https://github.com/bullig2404/Agentic-RAG/blob/main/backend/README.md) and [frontend](https://github.com/bullig2404/Agentic-RAG/blob/main/frontend/README.md) directories for setup instructions.

## Tech Stack

- **Backend**: Python, FastAPI, FAISS, OpenAI API
- **Frontend**: React
- **Vector DB**: FAISS (Facebook AI Similarity Search)
- **LLM**: OpenAI GPT

## Features

- PDF ingestion with text and image indexing
- Natural language querying over indexed documents
- Agentic pipeline for multi-step retrieval and response generation
- REST API backend with React frontend

## License

This project is licensed under the [MIT License](https://github.com/bullig2404/Agentic-RAG/blob/main/LICENSE).
