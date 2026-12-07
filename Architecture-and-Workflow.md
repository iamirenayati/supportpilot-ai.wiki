# Architecture and Bounded Workflow

SupportPilot AI extends the `Sanoy24/ai-support-agent` FastAPI + SQLAlchemy core with a bounded state machine, bilingual Persian NLP normalization, 8 typed tools, and an omnichannel event pipeline.

---

## 1. End-to-End Architecture

```mermaid
flowchart LR
    Web["Web Chat & Widget"] --> Norm["Channel Normalizer & Persian Norm"]
    TG["Telegram Bot API"] --> Norm
    IG["Instagram Messaging API (HMAC)"] --> Norm
    Norm --> Svc["SupportService (Session Isolation & Takeover)"]
    Svc --> Agent["SupportAgent Bounded Workflow"]
    Agent --> LLM["OpenAI-Compat / Ollama OR Deterministic Simulator"]
    Agent --> RAG["Bilingual KnowledgeIndex (18 Policies + 30 Products)"]
    Agent --> Tools["8 Typed Tools (Ownership & Simulated Approvals)"]
    Svc --> DB["SQLite WAL / Postgres"]
```

---

## 2. Bounded Agent Workflow (`SupportAgent.reply`)

Every turn executes within `max_steps=6` and emits a structured `RunTrace` (no chain-of-thought or secrets):

1. **Pre-Execution Guardrail**: Detects prompt-injection / secret-exfiltration / ownership-bypass attempts (`route="guardrail_decline"`).
2. **`classify`**: Detects customer language (`fa` vs `en`) and prepares conversation context.
3. **`retrieve_or_tool`**: Calls typed tools or searches the bilingual `KnowledgeIndex`.
4. **`validate`**: Enforces ownership checks, tracks failed order lookups (max 3), and flags unanswered knowledge gaps.
5. **`respond_or_escalate`**: Returns grounded reply with citations, queues a `PendingApproval` / `SimulatedTicket`, or triggers `hand_off_to_human`.

---

## 3. Typed Tool Inventory (`src/support_agent/agent/tools.py`)

| Tool | Ownership Check | Side Effect / Output |
| :--- | :--- | :--- |
| `lookup_order` | Order # + Email | Read-only `OrderView` (strips email/phone) |
| `lookup_shipment` | Order # + Email | Carrier, tracking code, shipped/ETA dates |
| `check_product_availability` | Public catalog | Bilingual match with SKU, price, stock qty, returnable flag |
| `check_return_eligibility` | Order # + Email | Evaluates 7-day delivery window & hygiene/food exclusions |
| `create_support_ticket` | Session-scoped | Logs `SimulatedTicket` (`TKT-XXXX`) in SQLite |
| `propose_refund_or_cancellation` | Order # + Email | Creates `PendingApproval` (`status="pending"`) + handoff |
| `search_help_center` | Public KB | Returns top similarity-scored policy/product excerpts |
| `hand_off_to_human` | Conversation | Logs `Handoff` category & factual summary |

---

## 4. Persian Normalization & Bilingual Hashing RAG

Implemented in `src/support_agent/text_norm.py` and `src/support_agent/knowledge/embeddings.py`:

- **Character & Digit Normalization**: Maps Arabic `ي`/`ى`/`ئ` → `ی`, `ك` → `ک`, `ة`/`ۀ` → `ه`, strips diacritics and tatweel, and normalizes Persian/Arabic digits (`۰-۹`, `٠-٩`) to ASCII `0-9`.
- **Half-Space (`\u200c`) Handling**: Preserves ZWNJ for display (`normalize_for_display`) while normalizing spacing for index/query matching (`normalize_persian`).
- **Cross-Lingual Tokenization**: Strips common Persian prefixes/suffixes (`می`, `ها`, `های`, `ترین`), filters Persian/English stopwords, adds 3-gram subwords for Persian tokens, and injects bilingual synonym tags (`مرجوع` ↔ `return`, `تیپاکس`/`پست` ↔ `shipping`, `شبا`/`استرداد` ↔ `refund`) so messy Persian questions retrieve relevant bilingual docs even in dependency-free `hashing` mode.
