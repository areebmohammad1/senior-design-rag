# Risk Register (Draft)

# EpistemicRAG — Assignments #5 and #6 (ADVISOR-REVIEW DRAFT)

**Project:** Local Context-Aware Knowledge Copilot with Epistemic Tracing (EpistemicRAG)  
**Team:** Mohammad Areeb (Computer Science); Patrick Caudill (Geosciences)  
**Advisor:** Dr. Andre Curtis-Trudel  
**Repository:** https://github.com/areebmohammad1/senior-design-rag  

> **NOT FINAL / NOT READY FOR CANVAS.** Ownership, hours, calendar dates, course deliverable dates, and dependencies are proposed planning assumptions, not team approvals. Confirm with Patrick, the advisor, and the official course calendar. D2 may add or revise tasks. The instructor requires the team's own decisions for design traceability and rationale.

| ID | Category | Likelihood | Impact | Strategy | Risk | Mitigation | Owner | Trigger |
|---|---|---|---|---|---|---|---|---|
| R1 | Technical | High | High | Reduce | Ollama model too slow or exceeds RAM | Benchmark early with quantized model; limit context and monitor RSS | Areeb | T9 or T14 benchmark fails |
| R2 | Technical | Medium | High | Reduce | Retrieved text fails to support citations | Run grounded/OOD evaluation; inspect snippets and refuse unsupported answers | Patrick | Citation audit shows unsupported claims |
| R3 | External | Medium | High | Avoid | Network access during runtime | Pre-download weights; disable external calls; run offline socket test | Areeb | Any outbound connection recorded |
| R4 | Team | Medium | Medium | Reduce | Uneven workload or availability | Weekly effort log; reassign tasks and protect milestone buffers | Both | >15% effort imbalance or missed check-in |
| R5 | Technical | Medium | Medium | Reduce | Scanned PDFs contain no extractable text | Detect zero chunks; return explicit unsupported-input error; defer OCR | Patrick | Ingestion yields zero extracted text |
| R6 | External | Medium | High | Reduce | Academic deadlines/exams or co-op interrupt work | Verify course calendar; reserve protected blocks; move noncritical tasks | Both | Conflict with scheduled exam or deadline |
| R7 | Technical | Medium | High | Reduce | Local ChromaDB persistence corrupt or inaccessible | Test write/read failure; surface StorageError and backup test corpus | Patrick | Write/read integrity test fails |

High-impact risks R1, R3, R6 are reflected in early inference tests, offline verification and protected milestone buffers; confirm the final schedule after calendar review.
