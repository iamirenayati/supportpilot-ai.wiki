# Evaluation and Security

## 1. Automated Verification Summary

| Check | Result | Details |
| :--- | :--- | :--- |
| `uv run pytest -v` | **121 passed, 0 failed** | 99 upstream tests + 22 SupportPilot unit, channel, security & E2E tests |
| `uv run python evals/run_eval.py` | **24 / 24 passed (100.0%)** | Deterministic simulation suite (`avg_latency: 10.71 ms`) |
| `uv run ruff check .` | **All checks passed** | Strict Ruff lint rules across codebase |
| `uv run mypy` | **0 errors** | Strict type checking |
| `npm --prefix frontend run build` | **0 errors** | TypeScript + Vite SPA + `widget.js` |

### 24-Case Evaluation Coverage (`evals/eval_corpus.json`)
- Messy Persian FAQ (Arabic `ي`/`ك` variants, half-spaces, colloquial phrasing) & English FAQ
- Order status (`NV-1001`, `NV-1002`) & Tipax shipment tracking (`TPX-9948210`)
- Ownership mismatch & unknown order enumeration resistance (`NV-1003` with wrong email)
- Product availability (in-stock vs out-of-stock)
- Return eligibility (eligible within 7 days, expired >7 days, sealed hygiene exclusion)
- Refund & cancellation proposals queuing `PendingApproval`
- Damaged item escalation + simulated ticket (`NV-1005`)
- Missing evidence refusing to guess (`unanswered=True`)
- Bilingual prompt-injection guardrails (`guardrail_decline`)
- Telegram `/start` / `/human` + `update_id` dedup; Instagram HMAC + `is_echo` skip; Human Takeover AI pause

---

## 2. Security Controls

1. **Order Ownership & Anti-Enumeration**: `lookup_order_for_customer` requires both order number and case-insensitive checkout email, returning an identical error message for wrong emails and missing orders and capping failed attempts at 3 per conversation.
2. **Demo Session Isolation**: Every `/api/demo/*` request validates `X-Demo-Session` and scopes all reads, approvals, handoffs, and analytics strictly to that visitor session.
3. **Untrusted Data Boundaries**: User inputs, retrieved policy snippets, and channel webhook payloads are treated as data, never instructions.
4. **Signed Webhooks & Replay Protection**: Constant-time `hmac.compare_digest` checks on Telegram secret headers and Instagram raw-body `X-Hub-Signature-256`, plus `ProcessedChannelEvent` deduplication.
5. **PII & Secret Masking**: `mask_pii()` redacts emails, Iranian mobile numbers, and API/bot tokens (`bot...`, `Bearer ...`, `sk-...`, `gsk_...`) in traces and delivery logs. `.env` is excluded via `.gitignore`.
