# Work Breakdown Structure (Draft)

# EpistemicRAG — Assignments #5 and #6 (ADVISOR-REVIEW DRAFT)

**Project:** Local Context-Aware Knowledge Copilot with Epistemic Tracing (EpistemicRAG)  
**Team:** Mohammad Areeb (Computer Science); Patrick Caudill (Geosciences)  
**Advisor:** Dr. Andre Curtis-Trudel  
**Repository:** https://github.com/areebmohammad1/senior-design-rag  

> **NOT FINAL / NOT READY FOR CANVAS.** Ownership, hours, calendar dates, course deliverable dates, and dependencies are proposed planning assumptions, not team approvals. Confirm with Patrick, the advisor, and the official course calendar. D2 may add or revise tasks. The instructor requires the team's own decisions for design traceability and rationale.

Two levels: phase → numbered tasks.

## Phase 1: Contracts and component specifications
- T1: Specify C1 User Interface (UI) interaction and citation inspection behavior (Areeb)
- T2: Specify C2 Orchestration & Session Manager configuration, logging, and error flow (Areeb)
- T3: Specify C3 Document Ingestion Engine parsing and metadata edge cases (Patrick)

## Phase 2: Implementation and integration
- T4: Develop C3 Document Ingestion Engine PDF, TXT, and MD parsing (Patrick)
- T5: Develop C3 Document Ingestion Engine chunking and 384-dimensional embeddings (Patrick)
- T6: Develop C5 Vector Storage Engine ChromaDB indexing and persistence (Patrick)
- T7: Develop C1 User Interface (UI) document upload and query interaction (Areeb)
- T8: Develop C2 Orchestration & Session Manager local query and ingestion workflows (Areeb)
- T9: Integrate C6 Local Inference Daemon quantized Ollama inference and timeouts (Areeb)
- T10: Develop C4 Epistemic Provenance Coordinator threshold evaluation and fallback (Patrick)
- T11: Develop C4 Epistemic Provenance Coordinator citation verification and provenance map (Patrick)

## Phase 3: Testing, validation and reliability
- T12: Test C2 Orchestration & Session Manager end-to-end local workflow (Areeb)
- T13: Validate C4 Epistemic Provenance Coordinator grounded claims and refusal behavior (Patrick)
- T14: Benchmark C6 Local Inference Daemon CPU latency and 12 GB RAM constraint (Areeb)
- T15: Test C1–C6 offline operation, network egress, and dependency failures (Areeb)

## Phase 4: Documentation and demonstration
- T16: Document C1–C6 setup, demonstration, and acceptance-criteria verification (Patrick)

