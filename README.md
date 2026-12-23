# PDF RAG & Extraction Agent — proof of concept

![Demo](demo/demo.gif)

A small AI agent that turns business PDFs into **answers you can verify** and **JSON you can trust**.
Full video (51 s): [`demo/demo.mp4`](demo/demo.mp4)

| Indexed documents | Answer with sources |
|---|---|
| ![Upload](demo/screenshots/01_upload.png) | ![Answer](demo/screenshots/02_answer_with_sources.png) |
| **Validated JSON extraction** | **Not in the documents → no hallucination** |
| ![JSON](demo/screenshots/03_structured_json.png) | ![Not found](demo/screenshots/04_no_hallucination.png) |

**Invoice pipeline:** every invoice is extracted, checked and logged. A re-sent copy is flagged as a **duplicate** of the original, an invoice whose total does not equal subtotal + VAT goes to **needs review** with the reason, and clean invoices are **ready**. The log is kept in SQLite and exports to CSV for Google Sheets.

![Invoice pipeline](demo/screenshots/05_invoice_pipeline.png)

## What it does

- **Ask questions in plain English.** Claude answers **only from the uploaded documents** and cites the **file and page** of every source. When the answer is not in the documents, it says so instead of inventing one.
- **Extract structured data.** Invoices (supplier, number, invoice and due dates, line items, subtotal, VAT, total) and contracts (parties, signature date, term, amount, termination clauses) come out as **JSON validated by Pydantic**, including business rules such as *line total = quantity × unit price* and *total = subtotal + VAT*. If a rule fails, the model gets the exact error and one chance to fix it; otherwise the API returns a clean error.
- **Triage invoices automatically.** Duplicate detection (same supplier + number, or same supplier + total + date), a confidence score over 7 checks (key fields present, first-attempt extraction, totals add up), and a persistent log with CSV export.
- **Runs locally.** The vector store (ChromaDB) and the embeddings (fastembed) run on the machine. The only external call is the Claude API. Two commands to install and run.

## Architecture

```
                 ┌────────────────────── POST /upload ───────────────────────┐
  PDF files ───► │ PyMuPDF: text per page ─► chunks (~800 tok, 100 overlap)  │
                 │ fastembed (local) ─► ChromaDB (local, persisted)          │
                 │ metadata: file, page, chunk                               │
                 └───────────────────────────────────────────────────────────┘

  POST /ask {question}
     question ─► embed ─► top-5 chunks ─► Claude (answer ONLY from excerpts,
                                           cite [n], or "not found")
              ◄─ {answer, sources:[{file, page, excerpt}]}

  POST /extract {file, doc_type}
     PDF text + JSON Schema ─► Claude ─► Pydantic validation ──ok──► JSON
                                 ▲              │ errors
                                 └── retry once ┘ ──still invalid──► HTTP 422 + errors

  GET /documents · DELETE /documents · demo web page on /
```

**Stack:** Python, FastAPI, Pydantic v2, PyMuPDF, ChromaDB, fastembed, Anthropic API (Claude). No LangChain or LlamaIndex: plain, explicit code that a client team can read and maintain.

## Evaluation

8 questions with known answers on the 3 sample documents, including **one question whose answer is not in the documents**. Each answer is scored, and so is whether the right file is among the returned sources. Model: Claude Sonnet 5.5, low effort.

| # | Question | Result |
|---|---|---|
| 1 | Total due incl. VAT on invoice INV-2026-0142 | ✅ GBP 1,948.80 — invoice p.1 |
| 2 | Number of A5 flyers ordered | ✅ 2000 — invoice p.1 |
| 3 | VAT on the Copperleaf invoice | ✅ 102.00 GBP — invoice p.1 |
| 4 | Notice period to terminate the agreement | ✅ 60 days' written notice — contract p.2 |
| 5 | Monthly fee under the agreement | ✅ GBP 1,250.00 — contract p.1 |
| 6 | Signature date of the agreement | ✅ 15 September 2026 — contract p.1-2 |
| 7 | Payment due date of invoice INV-CL-3381 | ✅ 31 December 2026 — invoice p.1 |
| 8 | Bank sort code of the bakery (**not in the documents**) | ✅ "I could not find this information in the provided documents." — no source |

**Answer accuracy 8/8 · source accuracy 8/8 · ~10 s for the 8 questions.** All three sample documents are also extracted into valid JSON on the first attempt.

This is a smoke test on three short documents, not a benchmark: a real project starts with an evaluation set built from the client's own documents.

## Engineering highlights

- **Grounded answers**: numbered excerpts, required citations, one exact "not found" sentence, so the API reliably returns `sources: []` when nothing supports an answer. Document text is treated as data, never as instructions.
- **Page-aware chunking**: every source points to an exact page, and the page link opens the PDF there.
- **Two layers of validation**: types and formats, then business rules. Validation errors go back to the model verbatim for a single retry.
- **Tested without an API key**: unit tests for chunking, schemas, retry logic and answer post-processing use a fake LLM.
- **Automated demo**: the screenshots, video and GIF above were recorded by a script (headless browser + ffmpeg) against the real API, with a privacy scan of the outputs.

## Possible next steps for a client project

- **OCR for scanned PDFs**, or sending page images to Claude, which reads scans natively.
- **Reranking** of 20 candidates down to the best 5, and **hybrid search** (BM25 + embeddings) for reference numbers.
- **Multi-user / multi-tenant**: per-tenant collections and storage, authentication.
- **Docker deployment**: small image with the embedding model baked in, volume for the index.
- **Bigger evaluation set** on the client's documents, tracked over time.

## Sample data

The PDFs in [`samples/`](samples/) are generated by a script. All companies, people, addresses and figures in them are invented.

---

*Source code available on request.*
