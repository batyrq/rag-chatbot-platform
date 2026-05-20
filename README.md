# RAG Chatbot Platform

Upload PDF, TXT, or Markdown documents and chat with them using AI — fully in-browser RAG powered by Groq API.

## How It Works

1. **Upload documents** — PDF, TXT, or Markdown files are processed entirely in your browser
2. **Text extracted & chunked** — documents are split into ~500-character overlapping chunks
3. **TF-IDF retrieval** — when you ask a question, the most relevant chunks are ranked using TF-IDF scoring
4. **Top chunks sent to Groq** — the best-matching context is included in the prompt
5. **Answer with citations** — the AI responds and cites which document and chunk it used

## Features

- **Multi-document support** — upload and query multiple documents simultaneously
- **File formats** — PDF (via pdf.js), TXT, and Markdown
- **TF-IDF retrieval** — in-browser keyword scoring to find relevant chunks without an embeddings API
- **Source citations** — every AI answer shows which document and chunk number was referenced
- **Chat history** — recent conversation turns are included for follow-up questions
- **Settings panel** — configurable chunk size, retrieval count, temperature, and history length
- **localStorage persistence** — uploaded documents and chunks survive page refresh
- **Responsive design** — works on mobile with a collapsible sidebar drawer
- **Dark modern UI** — built with plain HTML/CSS/JS, no frameworks

## How to Use

1. Get a free Groq API key at [console.groq.com](https://console.groq.com)
2. Open `index.html` in any modern browser (no server required)
3. Paste your Groq API key in the sidebar
4. Upload one or more documents (PDF, TXT, or MD)
5. Type your question and start chatting

## Tech Stack

- **Vanilla JS / HTML / CSS** — no frameworks, no build tools, single file
- **pdf.js** — PDF text extraction via CDN
- **TF-IDF retrieval** — custom in-browser implementation
- **Groq API** — `llama-3.3-70b-versatile` model for fast inference

## License

MIT
