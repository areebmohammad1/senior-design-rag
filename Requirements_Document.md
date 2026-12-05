# Requirements Document

**EpistemicRAG | Mohammad Areeb and Patrick Caudill | Advisor: Dr. Andre Curtis-Trudel**

## Version and change log

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-02 | Consolidated D0–D2 and requirements-to-test mappings | EpistemicRAG team |
| 1.0 | 2026-12-04 | Formalized documentation for Assignment 9; retained IDs and approved priorities | EpistemicRAG team |

AI assistance supported drafting, consolidation and formatting. Implementation and test execution are scheduled for spring 2027.


## Purpose and scope
Local document ingestion, retrieval, cited synthesis and abstention through the loopback browser interface confirmed by the team. No cloud fallback.

## Stakeholders and user goals
See [User Stories](User_Stories.md): US-01 academic researcher (source verification); US-02 compliance officer (privacy); US-03 grant program manager (auditable synthesis); US-04 low-resource workstation user (memory).

## Glossary
RAG: retrieval-augmented generation; chunk: source passage; embedding: 384-dimensional vector; cosine similarity: retrieval ranking score, not truth probability; tau: evidence threshold; provenance: link from assertion to source; loopback: local-only network interface; F1: harmonic mean of precision and recall; resident memory: RAM occupied by application processes. Academic researcher: user investigating source documents; compliance officer: user assessing privacy; grant program manager: user synthesizing records; low-resource workstation user: user operating within CPU and memory constraints. Abstention: explicit refusal when evidence is insufficient; Ollama: local inference service; ChromaDB: local vector store.

## Functional requirements

| ID | The system shall | Priority | Source | Verification |
|---|---|---|---|---|
| REQ-01 | Ingest PDF, TXT and Markdown into nonempty chunks with source metadata. | Must | US-01/03; FR-01 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| REQ-02 | Accept nonempty document questions and return a cited answer or explicit refusal. | Must | US-01/03; FR-02 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| REQ-03 | Retrieve up to k cosine-ranked chunks using finite 384-dimensional embeddings; default k=4. | Must | US-01; FR-03 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| REQ-04 | Provide valid sentence-level chunk anchors and clickable source metadata for all factual assertions displayed. | Must | US-01; FR-04; AC-01.1 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| REQ-05 | Refuse without invoking Ollama when no evidence exists or top score is below tau; baseline tau=0.65. | Must | US-03; FR-05; AC-01.2 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| REQ-06 | Generate locally with Ollama and enforce 30-second inference timeout. | Must | US-01/03; FR-06; AC-01.3 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| REQ-07 | Expose local upload, query and status views and source excerpt, filename, page or section and score. | Must | US-01/03; FR-07 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| REQ-08 | Return structured errors and preserve query on local engine failure. | Must | US-03; FR-08 | See [test matrix](Technical_Specification.md#traceability-matrix) |

## Non-functional requirements

| ID | The system shall | Priority | Source | Verification |
|---|---|---|---|---|
| NFR-01 | Produce zero outbound runtime network requests and bind to 127.0.0.1. | Must | US-02; NFR-01 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| NFR-02 | Require zero paid runtime services. | Must | US-02; constraints; NFR-02 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| NFR-03 | Run CPU-only on 16 GB hardware with application resident memory at most 12 GB. | Must | US-04; NFR-03 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| NFR-04 | Reject unauthorized protected requests and retain zero full prompts, documents or secrets in routine logs. | Must | US-02; NFR-04 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| NFR-05 | Achieve 100% valid citation anchors for displayed factual assertions; source lookup <=500 ms. | Must | US-01; NFR-05; AC-01.1 | See [test matrix](Technical_Specification.md#traceability-matrix) |
| NFR-06 | Evaluate 40 questions (20 grounded, 20 distractors) across tau 0.40–0.85 in 0.05 increments; report F1 and diagnostic metrics. | Should | US-01/03/04; NFR-06 | See [test matrix](Technical_Specification.md#traceability-matrix) |

## MoSCoW summary

- **Must:** REQ-01–08 and NFR-01–05. These form the minimum integrated local workflow, including privacy, resource limits and citation integrity; omitting any would compromise the stated project purpose.
- **Should:** NFR-06, the expanded calibration and diagnostic evaluation.
- **Could:** No optional features selected for this release.
- **Won’t:** Cloud inference, public hosting and paid APIs.

## Inherited constraints

| ID | The system shall | Priority | Source | Verification |
|---|---|---|---|---|
| CON-01 | No external investment or paid service; use local free-to-use stack. | Inherited | US-02/04; Constraints: Economic | See [test matrix](Technical_Specification.md#traceability-matrix) |
| CON-02 | Keep research documents on local host. | Inherited | US-02; Constraints: Security | See [test matrix](Technical_Specification.md#traceability-matrix) |
| CON-03 | Use evidence-linked claims and fallback when evidence is insufficient. | Inherited | US-01/03; Constraints: Ethical | See [test matrix](Technical_Specification.md#traceability-matrix) |
| CON-04 | Prefer CPU-local quantized inference over cloud acceleration. | Inherited | US-04; Constraints: Trade-off | See [test matrix](Technical_Specification.md#traceability-matrix) |

## Assumptions and open questions

| Item | Owner | Target resolution |
|---|---|---|
| Exact dependency versions and local model installation | Mohammad Areeb | January 2027, environment setup |
| Session bootstrap and token handling details | Mohammad Areeb | January 2027, interface implementation |
| Benchmark corpus and additional diagnostic thresholds | Patrick Caudill | Spring 2027, before calibration |

FR-01–08 map directly to REQ-01–08; NFR IDs remain unchanged. Acceptance criteria are incorporated into the requirements and linked test plan. The team retains the D2 priorities because the local, zero-cost, evidence-linked workflow is the minimum viable product.
