# CPQ BOM Analyzer

FastAPI service that reviews an enterprise bill of materials against ingested policy and compatibility documents.

`POST /analyze` embeds the BOM, retrieves the nearest pgvector chunks (optionally filtered by product line and region), and asks the model for strict JSON:

- risks, with severity and a recommended action
- missing parts
- suggested upsells
- required approvals

Every item has to include evidence: source title, document id, chunk id, and a short quote. The system prompt tells the model to answer "Insufficient evidence" when the retrieved context does not support a claim.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Liveness |
| `POST` | `/ingest` | Chunk and embed documents from a filesystem path |
| `POST` | `/analyze` | Review BOM text |
| `GET` | `/sources/{doc_id}` | Inspect one ingested document |

## Stack

Python, FastAPI, SQLAlchemy, PostgreSQL, pgvector, OpenAI embeddings and chat.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Create the database named in `.env`, apply `scripts/init_db.sql`, set `OPENAI_API_KEY`, then:

```bash
uvicorn app.main:app --reload
```

`.env` is gitignored. Keep API keys and database passwords out of the repo.
