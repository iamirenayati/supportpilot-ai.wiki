# Getting Started

## 1. Prerequisites
- **Python 3.12+** and [`uv`](https://docs.astral.sh/uv/)
- **Node.js 20+** (only needed to rebuild the React frontend)
- *(Optional)* Docker Desktop / Engine for containerized runs

---

## 2. Zero-Key Local Launch (Fastest)

### Windows (PowerShell)
```powershell
git clone https://github.com/iamirenayati/supportpilot-ai.git
cd supportpilot-ai
./scripts/start.ps1
```
*(If port `8000` is occupied on your machine, run `./scripts/start.ps1 -Port 8011`.)*

### macOS / Linux
```bash
git clone https://github.com/iamirenayati/supportpilot-ai.git
cd supportpilot-ai
./scripts/start.sh
```

### Manual Setup
```bash
uv sync --group dev
npm --prefix frontend ci
npm --prefix frontend run build
uv run python -m support_agent --host 127.0.0.1 --port 8000
```

Open **`http://127.0.0.1:8000`**.

---

## 3. Docker Compose Launch

```bash
docker compose up --build
```
The container uses `Nava Market | نوا مارکت` defaults (`LLM_MODE=auto`, `EMBEDDINGS_BACKEND=hashing`) and persists SQLite data in the `support-data` volume.

---

## 4. Switching to a Live LLM

1. Copy `.env.example` to `.env` (`.env` is gitignored):
   ```bash
   cp .env.example .env
   ```
2. Set `LLM_MODE=live`, `LLM_BASE_URL`, `LLM_MODEL`, and `LLM_API_KEY`:
   - **OpenAI**: `LLM_BASE_URL=https://api.openai.com/v1`, `LLM_MODEL=gpt-4o-mini`, `LLM_REASONING_EFFORT=`
   - **Groq**: `LLM_BASE_URL=https://api.groq.com/openai/v1`, `LLM_MODEL=llama-3.3-70b-versatile` (or `llama-3.1-8b-instant`), `LLM_REASONING_EFFORT=`
   - **Local Ollama**: `LLM_BASE_URL=http://localhost:11434/v1`, `LLM_MODEL=qwen2.5:7b`, `LLM_REASONING_EFFORT=none`, `EMBEDDINGS_BACKEND=ollama`

---

## 5. Common Troubleshooting

- **Port `8000` already in use**: Run `uv run python -m support_agent --host 127.0.0.1 --port 8011` (or `./scripts/start.ps1 -Port 8011`).
- **Windows `.js` MIME type issues**: Solved automatically in `src/support_agent/api/app.py` (`_EXPLICIT_MIME` maps `.js` and `.mjs` to `text/javascript` regardless of Windows registry settings).
- **Non-reasoning models returning HTTP 400**: Clear `LLM_REASONING_EFFORT=` in `.env` so `reasoning_effort` is omitted from API payloads.
