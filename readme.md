Free-Tier Website Chatbot with RAG
Overview

This project implements a fully self-hostable Retrieval-Augmented Generation (RAG) chatbot that can answer questions about the content of a small website (≤200 pages).
It uses entirely free-tier tools and open-source components, without relying on paid APIs.

The system follows the standard RAG pipeline:
Scrape → Clean & Chunk → Embed & Index → Retrieve & Generate → Chat UI

Features

Supports dynamic and static pages using Selenium + Requests.

HTML → Markdown conversion with content cleaning (removes menus, ads, headers, footers, scripts, forms, iframes).

Semantic chunking based on headings and token length.

Embeddings with Gemini embeddings (multi-language, free-tier).

LLM generation using LLaMA 3 (170B) via LangChain with real-time streaming.

FastAPI backend exposing RAG endpoints.

React frontend for a lightweight chat interface.

Folder Structure
.
├── scraper/            # Python crawler & chunking scripts
├── rag_service/        # FastAPI backend for embeddings & RAG
├── web/                # React frontend for chat UI
├── .env.example        # Environment variables
└── README.md           # This file

1. Scraper

The scraper handles both static and dynamic content:

Requests: for fast retrieval of static pages.

Selenium: for dynamic pages rendered via JavaScript.

Polite crawling: respects robots.txt, rate-limits requests, and avoids duplicate pages using canonical URLs.

Logs URLs and responses for auditing.

2. HTML Cleaning & Chunking

We clean and chunk content using Python, BeautifulSoup, Markdownify, and tiktoken.

Example Chunking Script


Highlights:

Converts HTML → clean Markdown.

Removes non-content elements (ads, menus, headers/footers, scripts, forms).

Splits text into semantic chunks based on headings and token limits.

Generates checksum for each chunk for integrity.

3. Embeddings & Indexing

Used Gemini embeddings for multi-language support and free usage.

Stored embeddings in a local vector database (FAISS or Chroma).

Supports re-indexing when content changes.

Gemini advantages:

Handles multiple languages.

Free-tier accessible.

Produces high-quality embeddings for semantic search.

4. Retrieval & Generation

Retrieval via top-k semantic search from the vector database.

Generation via LLaMA 3 170B using LangChain for:

Streaming token responses.

Integration with retrieved sources.

Transparent answers with URL citations and text snippets.

LLaMA 3 advantages:

Fully open-source.

Efficient streaming for real-time chat.

Can run locally on suitable hardware.

5. Web Interface

Built with React, providing:

Input box + send button / shortcut.

Streaming chat area for LLM responses.

Sidebar showing sources (URLs + snippets).

Error banner for LLM/API issues.

Minimal dependency design for fast performance.


6. Setup Instructions

Clone repo:

git clone <repo_url>
cd project


Edit .env variables as needed.

Run Scraper:

python scraper/crawl_and_chunk.py


Start RAG service:

uvicorn rag_service.main:app --reload --port 8000


Start React frontend:

cd web
npm install
npm start


Use Chatbot via React frontend. Example prompts included.

7. Limitations

Suitable for small websites (≤200 pages).

LLaMA 3 170B requires sufficient local hardware (GPU recommended for smooth streaming).

Free-tier Gemini embedding limits may affect very large datasets.

✅ Fully local, free-tier RAG chatbot with streaming and citations!