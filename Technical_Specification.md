# Technical Specification

**EpistemicRAG | Mohammad Areeb and Patrick Caudill | Advisor: Dr. Andre Curtis-Trudel**

## Version and change log

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-02 | Consolidated D0–D2 and requirements-to-test mappings | EpistemicRAG team |
| 1.0 | 2026-12-04 | Formalized documentation for Assignment 9; retained IDs and approved priorities | EpistemicRAG team |

AI assistance supported drafting, consolidation and formatting. Implementation and test execution are scheduled for spring 2027.


Traces to Requirements Document v1.0 ([source](Requirements_Document.md)).

## Architecture summary
 EpistemicRAG lets a researcher upload local documents, ask questions through a browser on `127.0.0.1`, retrieve relevant chunks from a local vector store, and generate answers using a local Ollama model with traceable citations. D0 established the six-component architecture. D1 detailed C3 ingestion, C4 epistemic provenance, and C5 vector storage, including their data entities, algorithms, and interfaces. D2 completes C1 browser UI, C2 orchestration, C6 inference, and supporting session, configuration, and logging functions; it adds failure paths, traceability, rationale, and peer-review actions.


See [D0](Design_Diagrams/D0_High_Level_Design.md), [D1](Design_Diagrams/D1_Detailed_Design.md), [D2](Design_Diagrams/D2_Detailed_Design.md).

## Interfaces and data formats


D1 remains authoritative for C3, C4, C5 and the persistent entities **Document, Chunk, Embedding, Query, Citation**. The following completes the other D0 components and glue functions. Internal functions below are *proposed signatures*, not implemented code.

| Component | Data model | Behavior | Interface / errors |
|---|---|---|---|
| **C1 — Local browser UI** | No persistent data; transient input, response, citation, and request-status state | Accept document/query; validate basic input; call C2; show answer, sources, and errors | `POST /api/documents`, `POST /api/query`, `GET /api/status`; `INVALID_FILE`, `INVALID_QUERY`, `SERVICE_UNAVAILABLE` |
| **C2 — Python orchestrator** | No new persistent entities; uses D1 entities; in-memory request state | Authenticate, validate, route uploads to C3, queries to C4/C5, evidence to C6, and results to C1 | `handle_upload(file)`, `handle_query(query, options)`; `UNAUTHORIZED`, `INGESTION_FAILED`, `RETRIEVAL_FAILED`, `GENERATION_FAILED` |
| **C6 — Local Ollama inference** | No project-specific persistent data; local model artifacts managed by Ollama | Check local model availability; generate from question + retrieved evidence; return text or explicit failure | `generate_response(question, context_chunks, model_name)`; `MODEL_UNAVAILABLE`, `INFERENCE_TIMEOUT`, `RESOURCE_EXHAUSTED` |
| **Session authentication** | Ephemeral local session token; no user-account database | Initialize session and validate protected requests; bind service to loopback | `initialize_session()`, `validate_session(token)`; `INVALID_SESSION`, `UNAUTHORIZED` |
| **Configuration** | Local configuration file/values (model, `k`, threshold, storage path, bind address) | Load at startup; validate allowed ranges; refuse unsafe network bind | `load_config()`, `validate_config()`; `INVALID_CONFIG`, `UNSAFE_BIND` |
| **Logging** | Local diagnostic events stored in `logs/copilot_error.log`; no full documents, prompts, or secrets | Record operation ID, timestamp, status, and error code; log local Ollama failures while excluding sensitive content | `log_event(operation, status, error_code)`; `LOG_WRITE_FAILED` |
| **Notifications** | No persistent data | In-app progress, success, warning, and error messages through C1; no email/push service | `display_status(request_id, status, message)`; `UI_UNAVAILABLE` |

### Browser API endpoints

| Method and path | Input | Output | Error behavior |
|---|---|---|---|
| POST /api/documents | Local file upload | Ingestion status and chunk count | INVALID_FILE or INGESTION_FAILED |
| POST /api/query | JSON query and retrieval options | Answer, status and citations | INVALID_QUERY, INVALID_CONFIG or GENERATION_FAILED |
| GET /api/status | Local status request | Service availability and request status | SERVICE_UNAVAILABLE |
| POST /api/generate (Ollama, local) | Formatted prompt and generation options | Local generated token stream | ERR_LOCAL_ENGINE_UNAVAILABLE or timeout |

Protected browser requests require a valid local session; unauthorized requests are rejected. Browser traffic stays on loopback.

**Example browser-facing query contract:**

```json
{"query":"What does the document conclude?","top_k":4,"similarity_threshold":0.65}
```

**Response shape (illustrative, not an actual result):**

```json
{"status":"success","answer":"...","citations":[{"chunk_id":"chunk_001","document_id":"doc_001"}]}
```

**D0 interface review:** C1 communicates only with C2, never directly with ChromaDB or Ollama. Use one structured query object rather than many positional parameters. C2 passes retrieved chunk IDs and source text to C6; citation verification remains under C4, not the language model. No network-facing service or cloud fallback is allowed. Configuration changes are initially backend-managed rather than exposed as unrestricted browser controls.




| Entity | Key Attributes | Component |
| :--- | :--- | :--- |
| Document | `document_id` (PK), `file_name`, `file_type`, `file_hash` | C3 |
| Chunk | `chunk_id` (PK), `document_id` (FK), `chunk_index`, `text`, `page_number`, `section` | C3, C5 |
| Embedding | `chunk_id` (PK/FK), `vector` (float32[384]), `model_id` | C5 |
| Query | `query_id` (PK), `query_text`, `threshold` | C4 |
| Citation | `citation_id` (PK), `query_id` (FK), `chunk_id` (FK), `sentence_index`, `similarity_score` | C4 |

**Relationships:** Document (1) → Chunk (0..*); Chunk (1) → Embedding (1, once indexed); Query (1) → Citation (0..*); Chunk (1) → Citation (0..*). Each chunk belongs to one document, and each citation references one query and one source chunk. These relationships support US-01 and US-03.




Components C3, C5, and C4 communicate through in-process Python methods, preserving D0 interfaces I2–I5. C4 communicates with the local Ollama daemon through I6. All data remains on the local workstation.

### Internal methods and parameters

| Interface / Method | Inputs (Type, Requirement, Range) | Outputs | Errors |
| :--- | :--- | :--- | :--- |
| I2: `ingest_document()` (C3) | `file_path: str` (required; existing `.pdf`, `.md`, `.txt`); `chunk_size: int` (optional, default 500, > 50) | `{"ingest_status": bool, "chunk_count": int}` | `INVALID_FILE` (missing/unsupported); `IngestionError` (parsing failure) |
| I3: `upsert_chunks()` (C5) | `chunks: list[dict]` (required); `embeddings: list[list[float]]` (required; each vector length 384, finite values) | `{"upsert_count": int, "status": str}` | `INVALID_EMBEDDING` (dimension/values); `StorageError` (write failure) |
| I4: `retrieve_chunks()` (C5) | `query_vector: list[float]` (required, length 384); `top_k: int` (optional, default 4, 1–20) | `{"matched_chunks": list[dict], "scores": list[float]}` | `INVALID_QUERY_VECTOR`; `StorageError`; empty store returns empty lists |
| I5: `generate_grounded_response()` (C4) | `user_query: str` (required, nonempty); `confidence_threshold: float` (optional, default 0.65, range 0.40–0.85) | `{"status": str, "grounded_response": str, "provenance_map": dict, "top_score": float \| null}` | `INVALID_QUERY`; `INVALID_THRESHOLD`; `ERR_LOCAL_ENGINE_UNAVAILABLE` |
| I6: Ollama `/api/generate` (C6) | `formatted_prompt: str` (required); `temperature: float` (optional, 0–1, default 0) | Local token stream containing generated text | `ERR_LOCAL_ENGINE_UNAVAILABLE` (connection failure/30 s timeout) |

**Response schemas:**

- `matched_chunks`: list of objects containing `chunk_id: str`, `text: str`, `document_id: str`, `file_name: str`, `page_number: int | null`, `similarity_score: float` (cosine similarity, unitless).
- `scores`: list of cosine similarity floats aligned with `matched_chunks`, ordered from highest to lowest.
- `provenance_map`: dictionary keyed by citation anchor, with values containing `chunk_id: str`, `file_name: str`, `page_number: int | null`, `similarity_score: float`, and `verbatim_snippet: str`.
- `top_score`: highest retrieved similarity (unitless), or `null` when no matches exist.
- `status`: `success` or `low_confidence`; operational failures raise the listed error codes.

### Example request and response (I5)

**Request:**

```json
{
  "user_query": "What were the outcomes of award HRD-2026?",
  "confidence_threshold": 0.65
}
```

**Successful response (illustrative):**

```json
{
  "status": "success",
  "grounded_response": "Milestone M2 was completed [Ref: Chunk_882].",
  "top_score": 0.78,
  "provenance_map": {
    "Chunk_882": {
      "chunk_id": "Chunk_882",
      "file_name": "Grant_Report_2026.pdf",
      "page_number": 14,
      "similarity_score": 0.78,
      "verbatim_snippet": "Milestone M2 was successfully completed on schedule."
    }
  }
}
```

**Low-confidence response:** If all scores fall below the threshold, return `status = "low_confidence"`, an explicit refusal in `grounded_response`, an empty `provenance_map`, and the highest score (or `null` if the corpus is empty). Ollama is not invoked (AC-01.2).

**Versioning:** Internal method contracts use semantic versioning beginning at `1.0.0`, tracked in the repository. Renaming required parameters, changing field types, removing response fields, or changing error semantics constitutes a breaking change requiring a major version increment.

---


D1 internal threshold range 0.40–0.85 is retained for calibration; D2 configuration allows 0–1 generally. The query override contract uses the D1 range; the general configuration validator retains the D2 range.

## Technology stack


The team will build EpistemicRAG-specific ingestion orchestration, thresholding, and provenance validation while reusing established local libraries for parsing, embeddings, and vector storage.

| Component / Function | Decision | Library / License | Maturity, Performance, and Fit |
| :--- | :--- | :--- | :--- |
| C3: Document parsing | Reuse | PyMuPDF / AGPL-3.0 or commercial | Mature, efficient PDF text extraction; license obligations require review before distribution. |
| C3: Text chunking and metadata | Build | Python / PSF License | Lightweight custom logic preserves page references and deterministic chunk IDs. |
| C3: Embedding generation | Reuse | sentence-transformers / Apache-2.0 | Established library supporting local CPU inference and 384-dimensional embeddings with a compatible model. |
| C5: Vector indexing and persistence | Reuse | ChromaDB / Apache-2.0 | Established local vector store with cosine similarity search and metadata filtering. |
| C4: Threshold calibration | Build | Python / PSF License | Small, testable algorithm tailored to the 40-query evaluation protocol. |
| C4: Citation mapping and validation | Build | Python / PSF License | Project-specific logic required to enforce chunk-ID provenance and reject invalid anchors. |
| C4/C6: Local LLM inference | Reuse | Ollama / MIT; Llama 3.2 / Meta Llama 3.2 Community License | Local CPU inference through loopback; model weights have separate licensing terms. |

**Licensing and deployment:** All dependencies must be installed and model weights downloaded before entering air-gapped operation. PyMuPDF's AGPL obligations must be reviewed; if unsuitable, the team can evaluate a permissively licensed PDF parser. Runtime execution must generate zero outbound network requests (US-02).

---



Stack mapping: parser and embeddings REQ-01; ChromaDB REQ-03; Python provenance REQ-04/05; Ollama REQ-06 and NFR-03; loopback UI REQ-07/NFR-01.

## Known constraints
CON-01 excludes paid APIs; CON-02 excludes remote storage; CON-03 requires evidence gate and citation validation; CON-04 requires CPU-local quantized inference.

## Traceability matrix
| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Ingest PDF, TXT and Markdown into nonempty chunks with source metadata. | C1/C2/C3/C5 | Designed | TC-001, TC-002, TC-003 |
| REQ-02 | Accept nonempty document questions and return a cited answer or explicit refusal. | C1/C2/C4 | Designed | TC-004, TC-005, TC-006 |
| REQ-03 | Retrieve up to k cosine-ranked chunks using finite 384-dimensional embeddings; default k=4. | C5 | Designed | TC-007, TC-008, TC-009 |
| REQ-04 | Provide valid sentence-level chunk anchors and clickable source metadata for all factual assertions displayed. | C4/C1 | Designed | TC-010, TC-011, TC-012 |
| REQ-05 | Refuse without invoking Ollama when no evidence exists or top score is below tau; baseline tau=0.65. | C4/C5 | Designed | TC-013, TC-014, TC-015 |
| REQ-06 | Generate locally with Ollama and enforce 30-second inference timeout. | C2/C6 | Designed | TC-016, TC-017, TC-018 |
| REQ-07 | Expose local upload, query and status views and source excerpt, filename, page or section and score. | C1/C2 | Designed | TC-019, TC-020, TC-021 |
| REQ-08 | Return structured errors and preserve query on local engine failure. | C2/C1/Logging/Notifications | Designed | TC-022, TC-023, TC-024 |
| NFR-01 | Produce zero outbound runtime network requests and bind to 127.0.0.1. | Config/C3/C5/C6 | Designed | TC-025, TC-026, TC-027 |
| NFR-02 | Require zero paid runtime services. | C3/C5/C6 | Designed | TC-028, TC-029, TC-030 |
| NFR-03 | Run CPU-only on 16 GB hardware with application resident memory at most 12 GB. | C6/Config | Designed | TC-031, TC-032, TC-033 |
| NFR-04 | Reject unauthorized protected requests and retain zero full prompts, documents or secrets in routine logs. | Auth/Config/Logging/C2/C5 | Designed | TC-034, TC-035, TC-036 |
| NFR-05 | Achieve 100% valid citation anchors for displayed factual assertions; source lookup <=500 ms. | C4/C1 | Designed | TC-037, TC-038, TC-039 |
| NFR-06 | Evaluate 40 questions (20 grounded, 20 distractors) across tau 0.40–0.85 in 0.05 increments; report F1 and diagnostic metrics. | C4/C5/C6 | Designed | TC-040, TC-041 |
| CON-01 | No external investment or paid service; use local free-to-use stack. | C3/C5/C6 | Designed | TC-042 |
| CON-02 | Keep research documents on local host. | Config/Auth/C3/C5/C6 | Designed | TC-043 |
| CON-03 | Use evidence-linked claims and fallback when evidence is insufficient. | C4 | Designed | TC-044 |
| CON-04 | Prefer CPU-local quantized inference over cloud acceleration. | C6 | Designed | TC-045 |

## Advisor review
The faculty advisor is Dr. Andre Curtis-Trudel. A review of these consolidated documents has not been recorded; therefore no advisor-driven changes or review date are claimed. The November 23 meeting was postponed due to travel delays. See [advisor record](Advisor_Record.md) and [presentation feedback record](Presentation/Advisor_Feedback.md). D2 separately records peer-review-driven evaluation clarifications; these are not attributed to the advisor.
