# Medical RAG Pipeline

[![CI](https://github.com/iamarkos/med-rag-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/iamarkos/med-rag-pipeline/actions/workflows/ci.yml)

Privacy-first semantic search over clinical notes. Uploaded notes are encrypted
while they queue, stripped of personal data by a background worker, turned into
vectors, and stored in Postgres with pgvector, so a clinician can search by
**meaning** without the search index ever holding a name, a date of birth or an
address. The long-term goal is a full RAG system: answers to clinical questions
that cite the passages they came from.

> **Work in progress, and a learning project.** It uses **synthetic data only**.
> It is not a medical device, and it must not be given real patient data.

## Contents

- [How it works](#how-it-works)
- [Privacy design](#privacy-design)
- [Redaction quality](#redaction-quality)
- [Quick start](#quick-start)
- [API](#api)
- [Development](#development)
- [Project layout](#project-layout)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)

## How it works

The system keeps two planes apart. The **original plane** is for the clinician:
the real, unredacted file, kept where it was uploaded. The **search plane** is
for retrieval and, later, the LLM: only redacted text and its vectors.

```mermaid
flowchart LR
    C[Clinician] -->|"upload + patient_ref"| API[FastAPI]
    API -->|original file| OS[(Original store)]
    API -->|"encrypted text"| R[(Redis queue)]
    R --> W[Celery worker]
    W -->|"redact PII, embed"| DB[(Postgres + pgvector)]
    C -->|search| API
    API -->|vector search| DB
    C -->|open original| API
    API -.->|read| OS
```

What happens to a note:

1. **Upload.** `POST /upload` accepts a `.txt`, `.csv` or `.pdf` and a
   pseudonymous `patient_ref` such as `P-0042`. The same reference always maps
   to the same patient.
2. **Keep the original.** The file is saved in the original store under a random
   `source_ref`. The uploaded filename is never kept.
3. **Queue it encrypted.** The extracted text is encrypted with Fernet before it
   is sent to Redis, so the queue only ever holds ciphertext.
4. **Process it.** A Celery worker decrypts the text, removes personal data
   with Presidio, embeds the redacted text with `all-MiniLM-L6-v2`, and saves
   the result. Only the redacted copy is stored.
5. **Search.** `GET /search` embeds the question with the same model and returns
   the closest notes by cosine distance (pgvector `<=>`).

A document moves through `pending` → `processing` → `completed`, or `failed`
with a short, fixed `error_code`.

## Privacy design

| Decision | Why |
| --- | --- |
| Patients are known only by a pseudonymous `patient_ref` | The link to a real person stays outside this project. |
| Uploaded filenames are discarded; each file gets a random `source_ref` | A name like `John_Smith_labs.pdf` would leak exactly what redaction removes. |
| Text is encrypted (Fernet) before it enters Redis | A queue is easy to inspect; ciphertext makes that harmless. |
| Redis is not published, and Postgres listens on `127.0.0.1` only | Nothing is reachable from the network by accident. |
| Only fixed error codes are stored, returned and logged, never exception messages | Exception messages can contain pieces of the note. |
| Originals live behind an `OriginalStore` interface (a local folder in the demo) | A real deployment would point it at the hospital's own system instead of copying documents. |
| Search and the future LLM see only redacted text | The model never needs the real identifiers. |

**This is pseudonymization, not anonymization.** Redacted notes can still
identify a person by context, for example a rare disease in a small town, so
under GDPR they must still be treated as personal data.

## Redaction quality

Redaction is measured, not assumed. A seeded generator produces 130 invented
clinical notes with an answer key of 830 labelled personal-data items
(`tests/data/`). The report counts every item as hidden, partly hidden or
missed.

| Entity type | Recall |
| --- | --- |
| `PERSON` | 98% |
| `LOCATION` | 86% |
| `DATE_TIME` | 100% |
| `PHONE_NUMBER` | 100% |
| `EMAIL_ADDRESS` | 100% |
| `MEDICAL_RECORD_NUMBER` | 100% |
| **Overall** | **97% recall, 99% precision** |

Recall is the share of personal data that got hidden. Precision is the share of
redactions that really were personal data. Out of the box, Presidio scored 49%
recall and 92% precision on the same corpus. The improvement came from a larger
spaCy model (`en_core_web_lg`), custom recognizers for dates, record numbers,
street addresses, `SURNAME, First` names and local phone numbers, and filters
for known false alarms (blood pressures read as phone numbers, `Crohn's disease`
read as a person).

**Read these numbers with care.** The notes are synthetic and in English, and
the formats were written alongside the patterns, so real notes will score lower.
The report is a regression guard and a way to compare changes, not a promise
about real-world performance.

Reproduce the table:

```bash
pytest -m redaction -s
```

CI runs it too and fails if recall drops below the target for any type
(`MINIMUM_RECALL` in `tests/test_redaction_quality.py`).

## Quick start

You need Docker with Compose. Everything else runs in containers.

**1. Create your settings file.**

```bash
cp .env.example .env
```

Edit `.env`:

- set `POSTGRES_PASSWORD` (and the password inside `DATABASE_URL` to match);
- set `TEXT_ENCRYPTION_KEY` to a freshly generated key:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

(No local Python? Use
`docker run --rm python:3.11-slim sh -c "pip install -q cryptography && python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'"`.)

Never commit `.env`. It is already in `.gitignore`.

**2. Start everything.**

```bash
docker compose up --build
```

The first build is slow: it downloads PyTorch and the spaCy model, and the
worker downloads the embedding model the first time it starts. Compose runs the
database migrations automatically, then starts the API, the worker, Postgres and
Redis. The interactive API docs are at <http://localhost:8000/docs>.

**3. Try it with a synthetic note.**

```bash
cat > note.txt <<'NOTE'
Patient: ROSSI, Maria
DOB: 14 March 1957
MRN: A-482193
Presented to the clinic with chest pain and shortness of breath on exertion.
Seen by Dr. Okafor. Contact: 555-0142.
NOTE

# Upload (returns 202 with a task_id, database_id and source_ref)
curl -F "file=@note.txt;type=text/plain" -F "patient_ref=P-0042" \
  http://localhost:8000/upload

# Watch it move to "completed" (use the database_id from the upload response)
curl http://localhost:8000/documents/1

# Search by meaning
curl -G http://localhost:8000/search --data-urlencode "query=cardiac symptoms"
```

The search response contains the stored, redacted text, so you can see what the
index holds: names, dates, record numbers and phone numbers replaced by
placeholders such as `<PERSON>` and `<DATE_TIME>`.

```json
{
  "query": "cardiac symptoms",
  "results": [
    {
      "id": 1,
      "name": "document-1",
      "source_ref": "src-…",
      "extracted_data": {
        "symptoms": ["cardiac distress"],
        "word_count": 31,
        "redacted_text": "Patient: <PERSON>\nDOB: <DATE_TIME>\nMRN: <MEDICAL_RECORD_NUMBER> …"
      }
    }
  ]
}
```

(The shape is exact; the values depend on the models.)

**4. Stop.**

```bash
docker compose down        # keep the data
docker compose down -v     # also delete the database and stored originals
```

## API

| Method and path | Purpose |
| --- | --- |
| `POST /upload` | Multipart form: `file` (`text/plain`, `text/csv` or `application/pdf`) and `patient_ref` (`P-` followed by 3 to 10 digits). Returns `202` with `task_id`, `database_id`, `patient_ref` and `source_ref`. |
| `GET /task/{task_id}` | The Celery job's outcome. Never returns exception text. |
| `GET /documents/{id}` | `status` and, if it failed, `error_code`. The database is the source of truth. |
| `GET /documents/{id}/original` | The real, **unredacted** file for the clinician. **No login yet**, so never expose this beyond a local demo. |
| `GET /search?query=…` | The three closest completed documents, with their redacted text. |

Error codes: `QUEUE_UNAVAILABLE`, `DOCUMENT_NOT_FOUND`, `DECRYPTION_FAILED`,
`REDACTION_FAILED`, `EMBEDDING_FAILED`, `SAVE_FAILED`, `DATABASE_UNAVAILABLE`,
`TASK_CRASHED`.

## Development

Python 3.11. To run the tools on your own machine instead of in Docker:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install ruff mypy
docker compose up -d db          # Postgres on 127.0.0.1:5433
```

`.env.example` already points `DATABASE_URL` and `TEST_DATABASE_URL` at that
port.

**Tests.**

```bash
pytest                    # fast tests (about a hundred), no heavy models
pytest -m redaction -s    # the real redaction quality report (slow)
```

- Tests run against their own database, `TEST_DATABASE_URL`, whose name must end
  in `_test`. It is created and migrated automatically, so the migrations are
  tested too, and its tables are emptied before and after every test. Never
  point it at your real database.
- Each test gets a throwaway encryption key and a temporary folder for originals.
- The processing tests replace the models with instant stand-ins, so they run
  without downloading anything.

**Code quality**, the same checks CI runs:

```bash
ruff format --check .
ruff check .
mypy app/                # strict typing
```

**Database migrations** use Alembic:

```bash
alembic upgrade head
alembic revision --autogenerate -m "describe the change"
```

## Project layout

```
app/
  main.py            FastAPI endpoints
  celery_app.py      Celery instance (no models, so the API can import it cheaply)
  worker.py          Celery task; loads the models once at start-up
  processing.py      The work for one document, as plain testable functions
  pii.py             Presidio analyzer, false-alarm filters, redact_pii()
  pii_patterns.py    Custom recognizers: dates, record numbers, addresses, names, phones
  embeddings.py      One shared embedding model for the worker and the API
  crypto.py          Fernet encryption for text in the queue
  patients.py        Pseudonymous patient lookup and creation
  original_store.py  OriginalStore interface + local-folder implementation
  models.py          SQLAlchemy models (Patient, ClinicalDocument)
  database.py        Engine, session factory, get_db dependency
  status.py          Document statuses and error codes
  config.py          Settings read from the environment
alembic/versions/    Database migrations
tests/
  data/              The synthetic corpus and its answer key
  synthetic_notes.py Seeded generator for that corpus
  redaction_report.py  Recall/precision evaluation behind `pytest -m redaction`
```

## Known limitations

These are known and deliberate for now, not oversights.

- **No authentication.** Anyone who can reach the API can open originals.
- **Originals are stored unencrypted** in the demo's local folder.
- **Synthetic, English-only data.** Real notes will redact worse than the table
  above.
- **Misses that remain:** lone first names (`Grace`, `Sofia`) and small place
  names the model does not know (`Riverton`).
- **Dates become `<DATE_TIME>`,** so intervals such as "three days after
  surgery" cannot be computed from the redacted text.
- **One vector per note.** The embedding model reads about 256 tokens, so the
  end of a long note barely affects its vector. Chunking is the next step.
- **The `symptoms` field is a placeholder** keyword rule, not real extraction.
- **A worker crash mid-task** can leave a document in `processing`.
- **Intake is basic:** no upload size limit, the file type is taken from the
  request header, PDFs are parsed in the API process, and scanned PDFs (no OCR)
  produce empty text without being marked failed.
- **A typo in `patient_ref`** silently links the note to a different patient.
- Containers run as root and some dependencies are unpinned.

## Roadmap

| Phase | Theme | Status |
| --- | --- | --- |
| 1 | Reliable foundations: settings from the environment, migrations on start, shared embedding loader, honest status and retries, an isolated test database | Done |
| 2 | Privacy by design: encrypted queue, pseudonymous patients, source references, original-store interface | Done |
| 3 | Redaction you can measure: synthetic corpus, recall/precision report, more identifiers and custom recognizers | Done (per-patient date shifting and a review queue are optional and not planned yet) |
| 4 | Retrieval that works: overlapping chunks, a labelled evaluation set (recall@k, MRR), an HNSW index with a similarity cutoff and patient filter, embedding-model comparison, safer intake | Next |
| 5 | Answers with citations: LLM choice, `POST /ask`, guardrails, citations, replacing the keyword extractor, faithfulness checks | Planned |
| 6 | Hardening and write-up: login with roles, logs without patient content, container and dependency hygiene, threat model, demo script | Planned |
