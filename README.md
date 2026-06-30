# Armstrong AI

> Multi-agent educational AI system powering Armstrong's intelligent tutoring chatbot.

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.116-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-0.3-2DD4BF?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-0.6-FF6B6B?style=flat-square)
![Gemini](https://img.shields.io/badge/Google%20Gemini-2.0%2F2.5-EA4335?style=flat-square&logo=google&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-5E5BE6?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

> **Showcase repository.** This project is internal to Armstrong. No source code is published — this README documents architecture, features, and decisions.

---

## What it is

Armstrong AI is the intelligence layer behind Armstrong's e-learning platform. It's a multimodal, RAG-powered educational chatbot that understands text, images, and voice — in Arabic and English — while maintaining deep awareness of the course content, lesson, and topic the student is currently studying.

The system doesn't just answer questions. It retrieves the right context from the course material, maintains conversation history across sessions, generates voice responses in Egyptian Arabic, and adapts its tone based on the student's age group and profile.

---

## Key capabilities

### Multimodal input
- **Text** — standard Q&A, explanation requests, concept checks
- **Images** — students can send photos of diagrams, code, or handwritten notes; the AI analyzes and responds
- **Voice** — audio messages are transcribed and processed; responses can be delivered as synthesized speech

### RAG-powered course intelligence
- Course content (lessons, topics, materials) is embedded and indexed in Qdrant vector database using Google Gemini Embedding
- At query time, semantic search retrieves the most relevant course chunks
- LLM receives both the student's question and the retrieved context — answers are grounded in the actual course material, not generic AI knowledge

### Stateful conversation
- LangGraph manages conversation state as a directed graph with conditional routing
- Each student session has isolated conversation history stored in PostgreSQL (pgvector)
- Context persists across sessions — the AI remembers what was discussed previously
- Thread-based isolation: no cross-student data leakage

### Text-to-speech
- Google Gemini TTS generates voice responses in Egyptian Arabic (ar-EG)
- Leda voice, 24kHz WAV output
- Automatic cleanup keeps disk usage bounded (last 10 audio files per session)

### Adaptive responses
- Tone and vocabulary adapt to student age group and difficulty level
- Gender-aware pronoun selection in Arabic (male/female)
- Personalized by student name when provided

---

## System architecture

```
Client (Web / Mobile)
        │
        ▼
FastAPI Server (0.0.0.0:8000)
        │
        ├── /api/chat/message     → ChatController
        ├── /api/vector/create    → VectorDBController
        ├── /api/data/audio/…     → SessionController
        └── /api/config/…        → Runtime config
                │
                ▼
        ChatController
        ┌─────────────────────────────┐
        │  Detects input type         │
        │  (text / image / audio)     │
        └──────┬──────────────────────┘
               │
        ┌──────▼──────────┐    ┌─────────────────┐
        │  GraphController│    │  TTSController  │
        │  (LangGraph)    │    │  (Gemini TTS)   │
        └──────┬──────────┘    └─────────────────┘
               │
        ┌──────▼──────────────────────────────────┐
        │           LangGraph Workflow             │
        │                                         │
        │  Input → [text node] or [audio node]    │
        │        ↓                                │
        │  VectorDB search (Qdrant)               │
        │        ↓                                │
        │  Gemini 2.0/2.5 Flash generation        │
        │        ↓                                │
        │  PostgreSQL memory persistence          │
        └─────────────────────────────────────────┘
```

---

## Tech stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| API framework | FastAPI 0.116 | High-performance async REST API |
| Workflow engine | LangGraph 0.6 | Stateful conversation graphs with conditional routing |
| LLM framework | LangChain 0.3 | LLM abstractions, prompt templates, chain composition |
| LLM | Google Gemini 2.0 Flash / 2.5 Flash | Text generation, image understanding, TTS |
| Embeddings | Gemini Embedding 001 (768-dim) | Semantic vectorization of course content |
| Vector database | Qdrant Cloud | Cosine similarity search over course embeddings |
| Conversation store | PostgreSQL + pgvector | Persistent session history and thread isolation |
| TTS | Gemini TTS (ar-EG, Leda voice) | Arabic voice response generation |
| Configuration | Pydantic Settings | Type-safe environment variable management |
| Runtime config | REST API | LLM model and system prompt switchable without restart |
| Deployment | Docker + docker-compose | PostgreSQL + API server in one command |
| Load testing | Locust | Concurrent session stress testing |

---

## API reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | API info and version |
| `/health` | GET | Health check |
| `/api/chat/message` | POST | Send multimodal message, get text or audio response |
| `/api/vector/create` | POST | Index a course into Qdrant (by slug, or all courses) |
| `/api/data/audio/{session}/{file}` | GET | Download generated audio file |
| `/api/config/set-llm-model` | POST | Switch Gemini model at runtime |
| `/api/config/additional_prompt` | GET/POST | Read or update the runtime system prompt addendum |

### Chat request shape

```json
{
  "text": "اشرحلي الـ recursion",
  "media": [{ "base64_data": "...", "mime_type": "image/png" }],
  "course_slug": "embedded-systems",
  "lesson_slug": "multiplexers-wLTO",
  "topic_slug": "what-is-a-multiplexer",
  "username": "Ahmed",
  "gender": "male",
  "session_id": "user_123",
  "language": "ar"
}
```

---

## Why these choices

**LangGraph over plain LangChain chains?**  
Educational conversations aren't linear. A student might send text, then an image, then a voice message — all in the same session. LangGraph models the conversation as a stateful graph with conditional routing: different nodes handle different input types, but they all share the same session memory. A linear chain can't do that cleanly.

**Qdrant over pgvector for the vector store?**  
Course content changes frequently — new lessons are added, topics are updated. Qdrant's managed cloud service handles index updates without downtime and provides a dedicated similarity search interface. pgvector stays for conversation history, where relational queries matter more than ANN search.

**Egyptian Arabic as default?**  
Armstrong serves Egyptian learners. Generic Modern Standard Arabic feels unnatural in an educational chat context. Optimizing for Egyptian Arabic — including TTS voice selection — meaningfully improves the student experience.

---

## Team

Built by Mostafa Fathy (Head of E-Learning) and the Armstrong AI engineering team.

---

*For inquiries about this system, contact [mostafafathy.com](https://mostafafathy.com).*
