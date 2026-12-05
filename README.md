# Van Shakti Vaani (वन शक्ति वाणी)

A mobile-first, Hindi voice assistant for **Chhattisgarh minor forest produce (MFP)**. Collectors
can ask, by voice or by tapping, for official support prices, work out what a harvest will earn,
find Self-Help Groups (SHGs) to sell through, and locate the nearest collection centre.

Every price, phone number and address comes from the official CGMFPFED website
(<https://www.cgmfpfed.org/new/>), TRIFED website (<https://trifed.tribal.gov.in/>) The language model only phrases answers from retrieved
records. It never generates prices, contacts or arithmetic. Questions outside that data are
declined politely in Hindi.

## Features

- **Voice and tap queries** in Hindi, with spoken answers (speech-to-text, retrieval, text-to-speech).
- **Official rates** for the full CGMFPFED produce catalogue, with source and year shown, including state-bonus notes.
- **Earnings calculator** with exact decimal arithmetic and unit-aware maths (kg and standard bag).
- **SHG directory** filtered by district.
- **Nearest collection centre (haat-bazaar phad)** on a map, with distance, call and directions links.
- **Official contacts** for the CGMFPFED head office and officers.
- **District names in any spoken spelling**, and a stop button for audio playback.
- Chhattisgarhi, Halbi and Gondi are shown as "coming soon".

## Architecture

```
Browser (React SPA) ──/api/v1/*──> FastAPI ──> OpenRouter (STT, embeddings, LLM, TTS)
                                      │
                                      └──> bundled read-only knowledge base (SQLite + embeddings)
```

```
api/index.py     Vercel Python entrypoint (re-exports the FastAPI app)
backend/         FastAPI service, managed with uv
  app/           API routes, services, retrieval
  etl/           knowledge-base build scripts (local only, never deployed)
  evals/         grounded-answer evaluation cases
  tests/         pytest suite
  data/          bundled knowledge base (SQLite + embeddings)
frontend/        React + TypeScript + Vite + Tailwind CSS
data/            ETL source snapshots and audit output
scripts/         check.ps1 (quality gates), sync-requirements.ps1
requirements.txt generated from backend/uv.lock for Vercel; do not edit by hand
vercel.json      Vercel build and routing configuration
```

### API

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| GET | `/api/v1/health` | Service health and knowledge-base snapshot date |
| GET | `/api/v1/languages` | Active and coming-soon languages |
| GET | `/api/v1/locations` | Districts, blocks and haat-bazaars |
| GET | `/api/v1/produce` | Featured produce and full catalogue |
| POST | `/api/v1/query/voice` | Audio (max 5 MB) to grounded answer card and spoken reply |
| POST | `/api/v1/query/text` | Text or tile query to grounded answer card and spoken reply |
| POST | `/api/v1/earnings/calculate` | Earnings calculation plus SHG lookup |
| GET | `/api/v1/centres/nearest` | Nearest collection centres |
| GET | `/api/v1/contacts` | Official contacts |

## Requirements

| Tool | Version |
| :--- | :--- |
| [uv](https://docs.astral.sh/uv/) | 0.13 or later (installs Python 3.12 automatically) |
| Python | 3.12 or later |
| Node.js and npm | Node 22 or later |
| [OpenRouter](https://openrouter.ai/) API key | Needed for voice, text queries and audio replies |

### Main dependencies

- **Backend:** FastAPI, httpx, NumPy, Pydantic and pydantic-settings, python-multipart.
- **Backend dev tools:** pytest, pytest-asyncio, respx, ruff, mypy, uvicorn.
- **Knowledge-base build only:** BeautifulSoup4, lxml, PyMuPDF.
- **Frontend:** React 19, React Router, Tailwind CSS 4, Leaflet and react-leaflet, lucide-react, Vite.
- **Frontend dev tools:** TypeScript, Vitest, Testing Library, oxlint.

Exact versions are pinned in `backend/uv.lock` and `frontend/package-lock.json`.

## Getting started

1. Install the dependencies:

   ```powershell
   uv --directory backend sync
   npm --prefix frontend install
   ```

2. Create the environment file and add your OpenRouter key:

   ```powershell
   copy .env.example backend\.env
   ```

3. Start the backend:

   ```powershell
   uv --directory backend run uvicorn app.main:app --reload --port 8000
   ```

4. In a second terminal, start the frontend:

   ```powershell
   npm --prefix frontend run dev
   ```

5. Open <http://localhost:5173>. Requests to `/api/*` are proxied to the backend.

### Configuration

Set these in `backend/.env`. The defaults are in `.env.example`.

| Variable | Purpose |
| :--- | :--- |
| `OPENROUTER_API_KEY` | OpenRouter key (required) |
| `OPENROUTER_BASE_URL` | OpenRouter API base URL |
| `OPENROUTER_STT_MODEL` | Speech-to-text model |
| `OPENROUTER_STT_FALLBACK_MODEL` | Multimodal fallback for transcription |
| `OPENROUTER_TTS_MODEL`, `OPENROUTER_TTS_VOICE`, `OPENROUTER_TTS_FORMAT` | Text-to-speech model, voice and format (`wav` or `pcm`) |
| `OPENROUTER_EMBEDDING_MODEL` | Must match the model used to build `kb_embeddings.npz`, or vector search is disabled |
| `OPENROUTER_RAG_MODEL` | Model that phrases grounded answers |
| `RATE_LIMIT_PER_MIN` | Requests per minute per client |
| `MAX_AUDIO_BYTES` | Maximum upload size for voice queries |

The key stays on the server. The frontend only calls same-origin `/api/v1/*` and never holds secrets.

## Testing

Run every quality gate (lock check, ruff, mypy, pytest, frontend lint, tests and build):

```powershell
./scripts/check.ps1
```

## Rebuilding the knowledge base

Only needed when the source data changes. The fetcher refuses any URL outside `cgmfpfed.org/new/`.

```powershell
cd backend
uv run --group etl python -m etl.fetch       # snapshot sources into data/raw/<date>/
uv run --group etl python -m etl.build_kb    # build the SQLite knowledge base and chunks
uv run --group etl python -m etl.embed       # build embeddings (needs OpenRouter key)
uv run --group etl python -m etl.audit       # write audit report; fails on broken invariants
```

Produce names and aliases are curated in `etl/catalog.py`. Every rate, phad and contact is parsed
from the source files. The SHG list comes from `data/manual/shg_list_hi.docx`, a Hindi
transcription of the official PDF. Bank details in it are not loaded.

## Managing Python dependencies

```powershell
uv --directory backend add <package>              # runtime
uv --directory backend add --dev <package>        # development
uv --directory backend add --group etl <package>  # knowledge-base build only
./scripts/sync-requirements.ps1                   # refresh requirements.txt for Vercel
```

## Deployment

The project deploys to Vercel. `vercel.json` builds the frontend and serves the FastAPI app as a
Python function. Set the `OPENROUTER_*` variables in the Vercel project's environment settings.

## License

Copyright (c) 2026. All rights reserved.

This is proprietary software, published for viewing and personal study only. You may not use, run,
copy, modify, share or distribute it, commercially or otherwise, without prior written permission
from the copyright holder. See [LICENSE](LICENSE) for the full terms.

## Disclaimer

Van Shakti Vaani is an independent project. It is not affiliated with, endorsed by or associated
with the Chhattisgarh State Minor Forest Produce (Trading & Development) Co-operative Federation
(CGMFPFED) or any government body. All data, names and content from cgmfpfed.org belong to their
original publisher and are not covered by this project's license. Verify rates and contacts with
the official source before relying on them.
