# Channel Integrations

SupportPilot AI normalizes **Web**, **Telegram**, and **Instagram** messages into a single `InboundMessage` schema (`src/support_agent/channels/base.py`) and enforces database-backed idempotency (`ProcessedChannelEvent`).

---

## 1. Web Chat & Embeddable Widget

- **Customer Demo API**: `POST /api/demo/chat` with mandatory `X-Demo-Session` isolation header.
- **Storefront Widget**: Served at `/widget.js` and `POST /api/chat`, with configurable `ALLOWED_ORIGINS` CORS.

---

## 2. Telegram Bot API (`src/support_agent/channels/telegram.py`)

Official spec: https://core.telegram.org/bots/api

- **Mutually Exclusive Modes**: Set `TELEGRAM_MODE=polling` OR `TELEGRAM_MODE=webhook` (never both simultaneously).
- **Webhook Security**: `POST /api/channels/telegram/webhook` returns `409` if mode is not `webhook`, verifies `X-Telegram-Bot-Api-Secret-Token` via `hmac.compare_digest` (`403` on mismatch), and deduplicates by `update_id`.
- **Commands**:
  - `/start`, `/help`: Sends bilingual store greeting.
  - `/new`: Closes current open conversation so the next message starts fresh.
  - `/human`: Escalates immediately and switches `operator_mode` to `"human"` (pausing AI auto-replies).
- **Safety Lock**: Real Bot API calls only occur when `TELEGRAM_LIVE_SEND=true` and `TELEGRAM_BOT_TOKEN` is set.

---

## 3. Official Meta Instagram Professional Messaging API (`src/support_agent/channels/instagram.py`)

Official specs:
- https://developers.facebook.com/docs/instagram-platform/
- https://developers.facebook.com/docs/instagram/platform/instagram-api/changelog/

- **Account Type**: Supports **Instagram Professional (Business or Creator)** accounts only—zero scraping or unofficial login flows.
- **Webhook Verification (`GET /api/channels/instagram/webhook`)**: Validates `hub.mode=subscribe` and `hub.verify_token` before echoing `hub.challenge`.
- **Signature Verification (`POST /api/channels/instagram/webhook`)**: Reads raw request body bytes and validates `X-Hub-Signature-256: sha256=<hex>` using `hmac.compare_digest` and `INSTAGRAM_APP_SECRET` (`403` on missing/invalid signature).
- **Event Filtering & Deduplication**: Ignores `message.is_echo == true` and self-sent messages; deduplicates retries by `message.mid`.
- **24-Hour Messaging Window**: `is_within_messaging_window()` verifies the customer messaged within the last 24 hours before permitting outbound Graph API replies (`POST https://graph.instagram.com/{version}/{ig_account_id}/messages`).
- **Signed Local Simulator**: `POST /api/demo/channels/instagram/simulate` constructs and verifies a real HMAC-SHA256 webhook payload for safe end-to-end testing without Meta App Review credentials.
