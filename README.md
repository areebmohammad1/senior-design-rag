# EpistemicRAG — Final Design Report

## Table of contents

- [1. Team names including the advisor, and a project abstract](#1-team-names-including-the-advisor-and-a-project-abstract)
- [2. Project Description](#2-project-description)
- [3. User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
- [4. Project Tasks and Timeline](#4-project-tasks-and-timeline)
- [5. ABET Concerns Essay](#5-abet-concerns-essay)
- [6. PPT Slideshow](#6-ppt-slideshow)
- [7. Self-Assessment Essays](#7-self-assessment-essays)
- [8. Professional Biographies](#8-professional-biographies)
- [9. Budget](#9-budget)
- [10. Appendix](#10-appendix)

## 1. Team names including the advisor, and a project abstract

**Team:** Mohammad Areeb (Computer Science) and Patrick Caudill (Geosciences)  
**Faculty advisor:** Dr. Andre Curtis-Trudel  
**Course:** CS 5001, Fall 2026 | December 2, 2026

**Abstract:** EpistemicRAG is a local, zero-cost knowledge copilot for private research documents. It retrieves relevant passages, generates answers using a CPU-hosted language model, links claims to source chunks, and refuses when evidence is insufficient. Spring implementation will evaluate citation validity, grounding, latency, memory and offline operation.

Status: Fall design documentation; implementation and validation planned for Spring 2027.

## 2. Project Description

EpistemicRAG addresses the need for private, auditable synthesis of local research and grant documents. It uses retrieval-augmented generation with local embeddings, ChromaDB and Ollama. The project aims to reduce unsupported claims, not guarantee factual correctness. The current D2 baseline uses a browser interface on loopback rather than a cloud service.

[Project description](Project-Description.md) | [Constraints essay](Constraints_Essay.md) | [Advisor record](Advisor_Record.md)

## 3. User Stories and Design Diagrams

The four user stories cover source attribution (US-01), offline operation (US-02), evidence-based fallback (US-03), and resource limits (US-04). See [User Stories](User_Stories.md) for actors and acceptance criteria.

- [D0 high-level design](Design_Diagrams/D0_High_Level_Design.md): [block diagram](Design_Diagrams/block_diagram_d0.png) and [data flow](Design_Diagrams/data_flow_diagram_d0.png).
- [D1 detailed design](Design_Diagrams/D1_Detailed_Design.md): [data model](Design_Diagrams/data_model_d1.png), ingestion, provenance and vector storage.
- [D2 detailed design](Design_Diagrams/D2_Detailed_Design.md): [architecture and error paths](Design_Diagrams/architecture_d2.png), browser, orchestration and inference.

D2 conventions: rectangles denote components, solid arrows normal flows and dashed red arrows error paths. D1 uses entity boxes, PK/FK labels and relationship cardinalities.

| Component | Purpose |
|---|---|
| C1 Local browser UI | Upload, query and inspect citations |
| C2 Python orchestrator | Validate, authenticate and route requests |
| C3 Ingestion | Parse documents and preserve chunk metadata |
| C4 Epistemic provenance | Gate evidence and validate citations |
| C5 Vector storage | Persist embeddings and retrieve relevant chunks |
| C6 Local Ollama inference | Generate locally from retrieved evidence |

Supporting functions: session authentication, configuration, logging and notifications.

[Requirements document](Requirements_Document.md) | [Technical specification](Technical_Specification.md) | [Test plan](Test_Plan.md)

### Traceability matrix

All rows are design targets, not measured results. Consolidated documents require team confirmation; no advisor review is claimed.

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

## 4. Project Tasks and Timeline

The spring plan allocates implementation and validation across both members. Mohammad retains overall technical leadership and Patrick retains QA leadership. The newer task allocation is proposed; dates and effort estimates require team and calendar confirmation.

[Task list](Tasklist.md) | [Milestones](Planning/Milestones.md) | [Timeline](Planning/Timeline.md) | [Effort matrix](Planning/Effort_Matrix.md) | [Work breakdown structure](Planning/Work_Breakdown_Structure.md) | [Risk register](Planning/Risk_Register.md)

Fall work includes D0-D2, ethics and presentation; planning and technical documents have been consolidated for this report. Spring work begins with ingestion and storage, then integrated querying, grounding validation, offline/resource testing and final demonstration.

## 5. ABET Concerns Essay

The design addresses economic, security and ethical constraints: zero paid services, local-only processing, and traceable claims with explicit fallback. Local execution trades inference speed for privacy and affordability. Citation validity does not prove that a source is true or that a claim is semantically supported. License compatibility and empirical validation remain open.

[ABET concerns / ethics statement](Ethics_Statement.md) | [Constraints essay](Constraints_Essay.md)

**AI disclosure:** ChatGPT assisted with drafting, formatting, consolidation, and proposing test procedures for this report and its supporting documents. The team reviewed and verified the AI-assisted content, including design decisions, effort estimates, and planned test criteria, and takes responsibility for the final documentation.

## 6. PPT Slideshow

[Presentation slides (PDF)](Presentation/EpistemicRAG_Presentation_Draft.pdf) | [Editable slides (PPTX)](Presentation/EpistemicRAG_Presentation_Draft.pptx) | [Presentation plan](Presentation/Presentation_Plan.md) | [Run sheet](Presentation/Run_Sheet.md)

The repository currently contains the deck under its draft filename. The live presentation was completed November 25; advisor feedback remains pending. [Feedback record](Presentation/Advisor_Feedback.md).

## 7. Self-Assessment Essays

Individual assessments containing peer ratings are submitted privately to Canvas and are not committed. The public reflection below excludes peer ratings.

Mohammad Areeb: This semester I developed a better understanding of translating a broad AI concept into component boundaries, interfaces and measurable acceptance criteria. I am proud of the decision to prioritize local execution and source traceability. I would improve the timing of requirements reconciliation and advisor review. The least certain element is the trade-off between grounding quality and CPU inference performance; spring evaluation will use the planned query corpus, threshold sweep and resource measurements.

Patrick Caudill: Individual public reflection pending his own contribution and confirmation. No private assessment is included here.

## 8. Professional Biographies

**Mohammad Areeb:** Computer Science student at the University of Cincinnati in the ACCEND program. Project roles include lead architect, primary developer and project coordinator, with shared documentation responsibilities.

**Patrick Caudill:** Geosciences student at the University of Cincinnati. Project roles include QA and validation, domain evaluation and shared documentation.

[Team contract](Team_Contract.md) | [Advisor record](Advisor_Record.md)

## 9. Budget

Expenses to date: **$0**, as confirmed by the team. The project uses existing personal computing resources and free-to-use local software. No donated items have been reported; donated-item value and source are not applicable, subject to team confirmation. No paid runtime service is planned.

## 10. Appendix

### References and repository records

- [Project repository](https://github.com/areebmohammad1/senior-design-rag) and [commit history](https://github.com/areebmohammad1/senior-design-rag/commits/main/).
- [Advisor record](Advisor_Record.md), [team contract](Team_Contract.md), [peer review notes](Design_Diagrams/Peer_Review_Notes.md), [presentation advisor feedback record](Presentation/Advisor_Feedback.md).
- [Test plan](Test_Plan.md); [ethics statement and references](Ethics_Statement.md); [technical specification and stack rationale](Technical_Specification.md).

### Effort evidence

| Member | Estimated fall hours | Evidence and status |
|---|---|---|
| Mohammad Areeb | 60 | [14-week notebook](notebooks/areeb_notebook.md); reconstructed estimates, subject to verification against repository history |
| Patrick Caudill | Approximately 60 (team estimate) | Shared design contributions reported; individual notebook and independent hour confirmation pending |

The team reports both members exceeded 45 hours. Patrick's individual evidence is outstanding; the shared artifacts alone do not establish his exact hours. Advisor assessment remains pending following travel-related postponement; the instructor approved an interim submission for Assignment 15.

### Spring readiness

The least certain design element is whether local CPU inference can meet grounding and performance targets simultaneously. Run the 40-query threshold sweep, inspect citation validity and semantic support, measure latency and memory, and record failures before final acceptance. Confirm library versions, licensing, session bootstrap, test criteria and milestone dates before implementation.
