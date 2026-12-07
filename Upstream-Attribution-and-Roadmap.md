# Upstream Attribution and Roadmap

## 1. Upstream Provenance

SupportPilot AI is built openly and transparently atop:
- **Repository**: [`Sanoy24/ai-support-agent`](https://github.com/Sanoy24/ai-support-agent)
- **Commit SHA**: `efa6350197869a0ea0de220f7663e4cd7973fc58`
- **License**: MIT License — Copyright (c) 2026 Yonas Mekonnen

### Preserved Upstream Core
- FastAPI application lifecycle, `/healthz`, `/api/chat`, `/api/store`, SPA/widget serving, and password-protected `/api/admin/*`
- SQLAlchemy ORM base models and SQLite WAL configuration
- Heading-aware Markdown chunking, `KnowledgeIndex`, `OllamaEmbedder`, `FastEmbedEmbedder`
- `OpenAICompatibleModel` HTTP client with retry/fallback routing
- `StoreClient` protocol, `MockStore`, `ShopifyStore`, and `lookup_order_for_customer`
- Core Telegram Bot API polling loop, HTML formatting, and typing indicator

### Original Extensions (Amir Hossein Enayati)
- Persian NLP normalization, suffix stripping, bilingual synonyms, and PII/token masking (`text_norm.py`)
- Synthetic Iranian e-commerce dataset (**Nava Market | نوا مارکت**): 30 bilingual products, 100 orders, 18 bilingual policy docs (`scripts/generate_demo_data.py`)
- Bounded agent workflow (`classify -> retrieve_or_tool -> validate -> respond_or_escalate`), prompt-injection guardrails, 5 new typed tools (8 total), and structured `RunTrace`
- Zero-key `DeterministicSupportModel` simulator running over the real agent/tool/RAG loop
- Session-isolated `/api/demo/*` workspace, `PendingApproval` queue, `SimulatedTicket`, and human takeover AI pause
- Official Meta Instagram Messaging API adapter (`instagram.py`) + enhanced Telegram webhook/dedup/command support
- Persian-first RTL/LTR React 19 + Tailwind CSS v4 SaaS interface, 22 new tests, and 24-case evaluation harness

---

## 2. Roadmap (Post-MVP P2 Ideas)
- Dense multilingual Persian/English embeddings (`BAAI/bge-m3` via Ollama or FastEmbed) alongside lexical hashing fallback
- Live LLM benchmark matrix comparing `llama-3.3-70b-versatile`, `gpt-4o-mini`, and `qwen2.5` on `evals/eval_corpus.json`
- PostgreSQL + Redis deployment profile for multi-worker webhook scaling
- WhatsApp Business Cloud API adapter implementing the same `InboundMessage` contract
