# Table 1 — Timeline

**Project:** EpistemicRAG — Local Context-Aware Knowledge Copilot with Epistemic Tracing  
**Team:** Mohammad Areeb and Patrick Caudill  
**Advisor:** Dr. Andre Curtis-Trudel  
**Repository:** https://github.com/areebmohammad1/senior-design-rag

January 11–April 23, 2027. Reserve 18% of each task window’s working capacity for rework; the final two days leading into each spring milestone are protected integration/recovery blocks, with no new feature work. These blocks overlap task windows and are not additional effort. T12 tests the integrated workflow in parallel with T11; final citation integration is checked at M5 after both tasks finish.

| ID | Task statement | Owner | Start | Complete | Dependencies | Task buffer |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | Specify C1 User Interface (UI) interaction and citation inspection behavior | Areeb | 2027-01-11 | 2027-01-17 | None | 18% capacity |
| T2 | Specify C2 Orchestration & Session Manager configuration, logging, and error flow | Areeb | 2027-01-11 | 2027-01-17 | None | 18% capacity |
| T3 | Specify C3 Document Ingestion Engine parsing and metadata edge cases | Patrick | 2027-01-11 | 2027-01-17 | None | 18% capacity |
| T4 | Develop C3 Document Ingestion Engine PDF, TXT, and MD parsing | Patrick | 2027-01-18 | 2027-01-29 | T3 | 18% capacity |
| T5 | Develop C3 Document Ingestion Engine chunking and 384-dimensional embeddings | Patrick | 2027-02-01 | 2027-02-12 | T4 | 18% capacity |
| T6 | Develop C5 Vector Storage Engine ChromaDB indexing and persistence | Patrick | 2027-02-01 | 2027-02-12 | T3 | 18% capacity |
| T7 | Develop C1 User Interface (UI) document upload and query interaction | Areeb | 2027-01-25 | 2027-02-05 | T1 | 18% capacity |
| T8 | Develop C2 Orchestration & Session Manager local query and ingestion workflows | Areeb | 2027-02-08 | 2027-02-19 | T2, T7 | 18% capacity |
| T9 | Integrate C6 Local Inference Daemon quantized Ollama inference and timeouts | Areeb | 2027-01-25 | 2027-02-05 | T2 | 18% capacity |
| T10 | Develop C4 Epistemic Provenance Coordinator threshold evaluation and fallback | Patrick | 2027-02-15 | 2027-02-26 | T5, T6 | 18% capacity |
| T11 | Develop C4 Epistemic Provenance Coordinator citation verification and provenance map | Patrick | 2027-03-01 | 2027-03-12 | T10 | 18% capacity |
| T12 | Test C2 Orchestration & Session Manager end-to-end local workflow | Areeb | 2027-03-01 | 2027-03-12 | T5, T6, T8, T9, T10 | 18% capacity |
| T13 | Validate C4 Epistemic Provenance Coordinator grounded claims and refusal behavior | Patrick | 2027-03-15 | 2027-03-26 | T11, T12 | 18% capacity |
| T14 | Benchmark C6 Local Inference Daemon CPU latency and 12 GB RAM constraint | Areeb | 2027-03-15 | 2027-03-26 | T12 | 18% capacity |
| T15 | Test C1–C6 offline operation, network egress, and dependency failures | Areeb | 2027-03-29 | 2027-04-09 | T13, T14 | 18% capacity |
| T16 | Document C1–C6 setup, demonstration, and acceptance-criteria verification | Patrick | 2027-04-12 | 2027-04-23 | T13, T14, T15 | 18% capacity |

## Milestone completion dates

| ID | Milestone | Completion | Protected block (2027) |
| --- | --- | --- | --- |
| F1 | Project definition, team contract, advisor record and constraints | Fall 2026 (Weeks 1–3) | — |
| F2 | User stories and D0 | Fall 2026 (Weeks 4–5) | — |
| F3 | D1 detailed design | Fall 2026 (Week 6) | — |
| F4 | D2 detailed design | Fall 2026 (Week 7) | — |
| F5 | Ethics statement | Fall 2026 (Week 11) | — |
| F6 | Presentation materials and live presentation | 2026-11-25 | — |
| F7 | Advisor assessment | 2026-11-25 (due) | — |
| F8 | Final design report | 2026-12-02 | — |
| F9 | Planning, requirements and test plan submissions | 2026-12-04 (target) | — |
| M1 | Component contracts | 2027-01-22 | Jan 21–22 |
| M2 | Parsing and interface prototype | 2027-02-05 | Feb 4–5 |
| M3 | Ingestion and local storage prototype | 2027-02-12 | Feb 11–12 |
| M4 | Orchestration and fallback | 2027-02-26 | Feb 25–26 |
| M5 | Offline end-to-end question answering | 2027-03-12 | Mar 11–12 |
| M6 | Grounding and performance validation | 2027-03-26 | Mar 25–26 |
| M7 | Offline and reliability verification | 2027-04-09 | Apr 8–9 |
| M8 | Final integrated demonstration | 2027-04-23 | Apr 22–23 |

**Critical dependency chain:** T3 → T4 → T5 → T10 → T11/T12 → T13 → T15 → T16. T6, T8 and T9 must also finish before T12; T14 must finish before T15. The chain identifies the controlling integration sequence in the planned calendar, not a resource-leveled CPM calculation.

**Risk controls:** R1: early inference check T9 and benchmark T14; R2: T11/T13 citation audit; R3: T15 offline verification; R6: protected milestone blocks and weekly schedule review; R7: T6 persistence and T15 failure checks. Winter break precedes January 11; exam and co-op conflicts are handled by moving noncritical work within the protected capacity.
