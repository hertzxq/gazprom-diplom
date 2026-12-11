# Procurement Workbench

A full-stack diploma prototype for turning procurement documents into reviewable Excel reports. Upload a price list and an acceptance act, review the matched line items, then download a filled workbook. A separate workflow takes payment and contract registers through a first-pass summary, manual review, and a final SME procurement report.

| Workflow | How it works |
| --- | --- |
| Document matching | Read spreadsheets or PDFs, extract rows, and reconcile line items with fuzzy matching. An optional local LLM checks ambiguous pairs. |
| SME reporting | Parse XLS and XLSX registers, classify exclusions using editable rules, and export the reviewed summary. |
| Supplier research | Start a background search by specifications or name, inspect the model's results, and export them to Excel. Review supplier results before relying on them. |

The stack is React and Vite, FastAPI, PostgreSQL, spreadsheet parsing with openpyxl and xlrd, PDF extraction with pdfplumber, OCR with Tesseract and OpenCV, and local models served by Ollama.

## Run the demo

Requires Docker with Compose. Run from the repository root.

```bash
docker compose up -d --build
```

Open [the web app](http://localhost:3000) and sign in with `admin` / `admin`. These credentials are for the local demo. The [API reference](http://localhost:8000/docs) exposes the FastAPI endpoints. If port 8000 is in use, start Compose with `BACKEND_PORT=8001` and open the API reference on port 8001.

1. Open document processing and upload both files from [the synthetic acceptance-act example](examples/dlux/).
2. Review the matching results and download the generated workbook.
3. For the reporting workflow, upload [the two synthetic registers](examples/Task2/synthetic/). See the [walkthrough](examples/README.md) for all sample scenarios.

The XLSX examples work independently of model-backed supplier search. Download the models below to try supplier search and optional LLM verification.

```bash
docker compose exec ollama ollama pull qwen2.5:1.5b
docker compose exec ollama ollama pull mistral:7b-instruct-v0.3-q4_K_M
```

## Verification

- Frontend tests from `frontend/` with Node.js 22. Run `npm ci` and `npm run test:run`.
- Backend unit tests from `backend/` with `poetry install --no-root` and `poetry run pytest -m 'not integration and not llm'`.
- Integration tests also require PostgreSQL and use a separate test database. See [the fixture](backend/tests/integration/conftest.py).
