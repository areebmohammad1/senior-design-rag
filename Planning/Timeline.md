# Table 1 — Timeline (Draft)

# EpistemicRAG — Assignments #5 and #6 (ADVISOR-REVIEW DRAFT)

**Project:** Local Context-Aware Knowledge Copilot with Epistemic Tracing (EpistemicRAG)  
**Team:** Mohammad Areeb (Computer Science); Patrick Caudill (Geosciences)  
**Advisor:** Dr. Andre Curtis-Trudel  
**Repository:** https://github.com/areebmohammad1/senior-design-rag  

> **NOT FINAL / NOT READY FOR CANVAS.** Ownership, hours, calendar dates, course deliverable dates, and dependencies are proposed planning assumptions, not team approvals. Confirm with Patrick, the advisor, and the official course calendar. D2 may add or revise tasks. The instructor requires the team's own decisions for design traceability and rationale.

**Scheduling assumptions:** Proposed Spring 2027 implementation; date ranges contain ~20% contingency within each task window, not 20% additional hours. Protected blocks appear in Milestones.md. Calendar dates and dependency feasibility require team review.

| ID | Task statement | Owner | Start | Complete | Dependencies |
|---|---|---|---|---|---|
| T1 | Specify C1 User Interface (UI) interaction and citation inspection behavior | Areeb | 2027-01-11 | 2027-01-17 | None |
| T2 | Specify C2 Orchestration & Session Manager configuration, logging, and error flow | Areeb | 2027-01-11 | 2027-01-17 | None |
| T3 | Specify C3 Document Ingestion Engine parsing and metadata edge cases | Patrick | 2027-01-11 | 2027-01-17 | None |
| T4 | Develop C3 Document Ingestion Engine PDF, TXT, and MD parsing | Patrick | 2027-01-18 | 2027-01-29 | T3 |
| T5 | Develop C3 Document Ingestion Engine chunking and 384-dimensional embeddings | Patrick | 2027-02-01 | 2027-02-12 | T4 |
| T6 | Develop C5 Vector Storage Engine ChromaDB indexing and persistence | Patrick | 2027-02-01 | 2027-02-12 | T3 |
| T7 | Develop C1 User Interface (UI) document upload and query interaction | Areeb | 2027-01-25 | 2027-02-05 | T1 |
| T8 | Develop C2 Orchestration & Session Manager local query and ingestion workflows | Areeb | 2027-02-08 | 2027-02-19 | T2, T7 |
| T9 | Integrate C6 Local Inference Daemon quantized Ollama inference and timeouts | Areeb | 2027-01-25 | 2027-02-05 | T2 |
| T10 | Develop C4 Epistemic Provenance Coordinator threshold evaluation and fallback | Patrick | 2027-02-15 | 2027-02-26 | T5, T6 |
| T11 | Develop C4 Epistemic Provenance Coordinator citation verification and provenance map | Patrick | 2027-03-01 | 2027-03-12 | T10 |
| T12 | Test C2 Orchestration & Session Manager end-to-end local workflow | Areeb | 2027-03-01 | 2027-03-12 | T5, T6, T8, T9, T10 |
| T13 | Validate C4 Epistemic Provenance Coordinator grounded claims and refusal behavior | Patrick | 2027-03-15 | 2027-03-26 | T11, T12 |
| T14 | Benchmark C6 Local Inference Daemon CPU latency and 12 GB RAM constraint | Areeb | 2027-03-15 | 2027-03-26 | T12 |
| T15 | Test C1–C6 offline operation, network egress, and dependency failures | Areeb | 2027-03-29 | 2027-04-09 | T13, T14 |
| T16 | Document C1–C6 setup, demonstration, and acceptance-criteria verification | Patrick | 2027-04-12 | 2027-04-23 | T13, T14, T15 |

## Milestone dates

- M0: User Stories / D0 / D1 — 2026-11-09
- M1: D2 and consolidated Assignment #4 — TBD (official course due date)
- M2: Assignments #5/#6 planning package — TBD (official course due date)
- M3: Ingestion and local storage prototype — 2027-02-12
- M4: Offline end-to-end question answering — 2027-03-12
- M5: Grounding and fallback validation — 2027-03-26
- M6: Offline and performance verification — 2027-04-09
- M7: Final integrated demonstration — 2027-04-23
- M8: Week 14 course progress report — TBD (official Week 14 deadline)

**Likely dependency chain to verify:** T3 → T4 → T5 → T10 → T11 → T13 → T16. The critical path cannot be certified until task estimates, calendars, and dependency logic are approved.
