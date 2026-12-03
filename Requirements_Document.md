# Requirements Document

**EpistemicRAG | Mohammad Areeb and Patrick Caudill | Advisor: Dr. Andre Curtis-Trudel**

Version 0.1 — December 2, 2026 — consolidated draft for team confirmation; AI-assisted formatting and consolidation. No implementation or test execution claimed.

## Purpose and scope
Local document ingestion, retrieval, cited synthesis and abstention through the loopback browser interface confirmed by the team. No cloud fallback.

## Stakeholders and user goals
See [User Stories](User_Stories.md): US-01 academic researcher (source verification); US-02 compliance officer (privacy); US-03 grant program manager (auditable synthesis); US-04 low-resource workstation user (memory).

## Glossary
RAG: retrieval-augmented generation; chunk: source passage; embedding: 384-dimensional vector; cosine similarity: retrieval ranking score, not truth probability; tau: evidence threshold; provenance: link from assertion to source; loopback: local-only network interface; F1: harmonic mean of precision and recall; resident memory: RAM occupied by application processes.

## Functional requirements

| ID | The system shall | Priority | Source | Verification |
|---|---|---|---|---|
| REQ-01 | Ingest PDF, TXT and Markdown into nonempty chunks with source metadata. | Must | US-01/03; FR-01 | Planned test in matrix |
| REQ-02 | Accept nonempty document questions and return a cited answer or explicit refusal. | Must | US-01/03; FR-02 | Planned test in matrix |
| REQ-03 | Retrieve up to k cosine-ranked chunks using finite 384-dimensional embeddings; default k=4. | Must | US-01; FR-03 | Planned test in matrix |
| REQ-04 | Provide valid sentence-level chunk anchors and clickable source metadata for all factual assertions displayed. | Must | US-01; FR-04; AC-01.1 | Planned test in matrix |
| REQ-05 | Refuse without invoking Ollama when no evidence exists or top score is below tau; baseline tau=0.65. | Must | US-03; FR-05; AC-01.2 | Planned test in matrix |
| REQ-06 | Generate locally with Ollama and enforce 30-second inference timeout. | Must | US-01/03; FR-06; AC-01.3 | Planned test in matrix |
| REQ-07 | Expose local upload, query and status views and source excerpt, filename, page or section and score. | Must | US-01/03; FR-07 | Planned test in matrix |
| REQ-08 | Return structured errors and preserve query on local engine failure. | Must | US-03; FR-08 | Planned test in matrix |

## Non-functional requirements

| ID | The system shall | Priority | Source | Verification |
|---|---|---|---|---|
| NFR-01 | Produce zero outbound runtime network requests and bind to 127.0.0.1. | Must | US-02; NFR-01 | Planned test in matrix |
| NFR-02 | Require zero paid runtime services. | Must | US-02; constraints; NFR-02 | Planned test in matrix |
| NFR-03 | Run CPU-only on 16 GB hardware with application resident memory at most 12 GB. | Must | US-04; NFR-03 | Planned test in matrix |
| NFR-04 | Reject unauthorized protected requests and retain zero full prompts, documents or secrets in routine logs. | Must | US-02; NFR-04 | Planned test in matrix |
| NFR-05 | Achieve 100% valid citation anchors for displayed factual assertions; source lookup <=500 ms. | Must | US-01; NFR-05; AC-01.1 | Planned test in matrix |
| NFR-06 | Evaluate 40 questions (20 grounded, 20 distractors) across tau 0.40–0.85 in 0.05 increments; report F1 and diagnostic metrics. | Should | US-01/03/04; NFR-06 | Planned test in matrix |

## Inherited constraints

| ID | The system shall | Priority | Source | Verification |
|---|---|---|---|---|
| CON-01 | No external investment or paid service; use local free-to-use stack. | Inherited | US-02/04; Constraints: Economic | Planned test in matrix |
| CON-02 | Keep research documents on local host. | Inherited | US-02; Constraints: Security | Planned test in matrix |
| CON-03 | Use evidence-linked claims and fallback when evidence is insufficient. | Inherited | US-01/03; Constraints: Ethical | Planned test in matrix |
| CON-04 | Prefer CPU-local quantized inference over cloud acceleration. | Inherited | US-04; Constraints: Trade-off | Planned test in matrix |

## MoSCoW summary
Must: REQ-01–08 and NFR-01–05 (retained from D2, not reprioritized without team approval). Should: NFR-06. Could: no confirmed optional features. Won’t: cloud inference, public hosting, paid APIs.

## Assumptions and open questions
Team to confirm exact software versions, session bootstrap, benchmark corpus and additional performance thresholds before spring implementation. Existing D2 priorities retained; unusually large Must set needs team review. FR-01–08 map directly to REQ-01–08; NFR IDs unchanged; acceptance criteria incorporated above.
