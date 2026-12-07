# How to Use SupportPilot AI

## 1. Customer Demo (`/`)

The Customer Demo is designed for immediate, zero-signup evaluation:

- **Bilingual Switcher (`FA` / `EN`)**: Located in the top navigation bar. Defaults to **Persian RTL (`dir="rtl"`)** with localized Persian numerals, and switches cleanly to **English LTR (`dir="ltr"`)**.
- **8 Clickable Scenarios**:
  1. **Order Status (`NV-1001`)** — Verifies order ownership (`sara.demo@navamarket.example`) and renders an inline **Order Card**.
  2. **Tipax Shipment Tracking** — Retrieves carrier (`Tipax Express`), tracking code (`TPX-9948210`), and ETA.
  3. **Messy Persian Return FAQ** — Normalizes Arabic `ي`/`ك` variants and colloquial phrasing, returning similarity-scored policy **Citations**.
  4. **Return Eligibility (`NV-1002`)** — Evaluates the 7-day return window and item returnability.
  5. **Refund Proposal → Operator Queue** — Queues a simulated `PendingApproval` without mutating order state.
  6. **Damaged Item Escalation (`NV-1005`)** — Triggers `hand_off_to_human` and logs a `SimulatedTicket`.
  7. **Product Availability Check** — Queries the 30-item Nava Market catalog (`NV-PRD-001`..`NV-PRD-030`).
  8. **Security: Ownership Mismatch** — Attempts to read `NV-1003` (owned by Ali) with Sara's email; blocked identically to unknown orders.
- **Agent Run Inspector**: Displays the workflow route, bounded stages (`classify -> retrieve_or_tool -> validate -> respond_or_escalate`), sanitized tool calls (emails masked), and latency in ms.
- **Reset Session**: Clears only your `X-Demo-Session` data.

---

## 2. Unified Operator Inbox (`/inbox`)

Manage conversations across **Web**, **Telegram**, and **Instagram** in one queue:

1. **Replay Omnichannel Events**: Click **Simulate Telegram DM** or **Simulate Instagram DM (HMAC-Signed)** to generate realistic channel webhooks into your isolated inbox.
2. **Inspect Context**: View the **AI Status Summary**, **Linked Order Card**, full message thread, and channel delivery logs.
3. **Approve or Reject Sensitive Actions**: When a customer requests a refund or cancellation, click **Approve (Simulated)** or **Reject**. Approval updates the database record and logs an operator audit note.
4. **Human Takeover Mode**: Toggle **Human Takeover (AI Paused)** to pause automatic AI responses (`operator_mode="human"`). Use **AI Suggested Reply** or type a manual response.

---

## 3. Analytics & Knowledge Gaps (`/analytics`)

Displays real-time metrics scoped to your session:
- Total conversations, escalation rate, pending approvals, simulated tickets, average latency, and channel distribution.
- **Knowledge Gaps**: Any question where `search_help_center` returned zero verified hits is logged here so product/support teams know which policy docs are missing.

---

## 4. Integrations (`/integrations`) & How It Works (`/how-it-works`)

- `/integrations` transparently distinguishes `Live Connected` from `Adapter Implemented · Simulated` and provides one-click test replay buttons.
- `/how-it-works` presents the bounded workflow architecture, synthetic dataset metrics, upstream attribution, and explicit demo limitations.
