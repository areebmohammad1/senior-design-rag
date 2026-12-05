# Test Plan

**EpistemicRAG — Local Context-Aware Knowledge Copilot with Epistemic Tracing**

**Team:** Mohammad Areeb and Patrick Caudill | **Advisor:** Dr. Andre Curtis-Trudel

Version 1.0 | December 4, 2026 | CS 5001 | QA lead: Patrick Caudill

Consolidates the December 2 plan against Requirements Document v1.0, Technical Specification v1.0 and Week 8 milestones. All 45 test IDs retained. AI assisted drafting and formatting; test execution is planned for CS 5002.

## 1. Scope

In scope: all requirements and constraints in [Requirements Document](Requirements_Document.md), with component contracts in [Technical Specification](Technical_Specification.md) and D2. Component owners write and maintain their cases; Patrick coordinates QA.

| Requirement IDs | Component and coverage |
|---|---|
| REQ-01 | C1/C2/C3/C5: Ingest PDF, TXT and Markdown into nonempty chunks with source metadata. |
| REQ-02 | C1/C2/C4: Accept nonempty document questions and return a cited answer or explicit refusal. |
| REQ-03 | C5: Retrieve up to k cosine-ranked chunks using finite 384-dimensional embeddings; default k=4. |
| REQ-04 | C4/C1: Provide valid sentence-level chunk anchors and clickable source metadata for all factual assertions displayed. |
| REQ-05 | C4/C5: Refuse without invoking Ollama when no evidence exists or top score is below tau; baseline tau=0.65. |
| REQ-06 | C2/C6: Generate locally with Ollama and enforce 30-second inference timeout. |
| REQ-07 | C1/C2: Expose local upload, query and status views and source excerpt, filename, page or section and score. |
| REQ-08 | C2/C1/Logging/Notifications: Return structured errors and preserve query on local engine failure. |
| NFR-01 | Config/C3/C5/C6: Produce zero outbound runtime network requests and bind to 127.0.0.1. |
| NFR-02 | C3/C5/C6: Require zero paid runtime services. |
| NFR-03 | C6/Config: Run CPU-only on 16 GB hardware with application resident memory at most 12 GB. |
| NFR-04 | Auth/Config/Logging/C2/C5: Reject unauthorized protected requests and retain zero full prompts, documents or secrets in routine logs. |
| NFR-05 | C4/C1: Achieve 100% valid citation anchors for displayed factual assertions; source lookup <=500 ms. |
| NFR-06 | C4/C5/C6: Evaluate 40 questions (20 grounded, 20 distractors) across tau 0.40–0.85 in 0.05 increments; report F1 and diagnostic metrics. |
| CON-01 | C3/C5/C6: No external investment or paid service; use local free-to-use stack. |
| CON-02 | Config/Auth/C3/C5/C6: Keep research documents on local host. |
| CON-03 | C4: Use evidence-linked claims and fallback when evidence is insufficient. |
| CON-04 | C6: Prefer CPU-local quantized inference over cloud acceleration. |

Out of scope: cloud inference, public hosting and paid APIs (Won't; CON-01/02/04); no Could features selected. Scanned PDFs requiring OCR and semantic correctness guarantees beyond evidence validation are not established release requirements. Do not retest internal algorithms of PyMuPDF, ChromaDB, sentence-transformers or Ollama; test their integration contracts and failures instead.

## 2. Verification and validation strategy

The team verifies every ID against its contract, prioritizing ingestion integrity, evidence gating, citation integrity and privacy. Patrick verifies C3/C4/C5; Mohammad verifies C1/C2/C6, authentication and configuration. Both review cross-component evidence. Advisor and representative research users validate US-01–04 through upload, grounded question, source inspection, refusal and offline workflow tasks; record observations and acceptance decisions without claiming prior approval. A valid anchor alone does not establish semantic support; reviewers compare each claim with its excerpt.

| Layer | Approx. cases | Coverage focus |
|---|---|---|
| Unit | 15 | Input validation, ranking, gates, citation checks, errors |
| Integration | 15 | Parsing, storage, UI/API, inference and session boundaries |
| System | 12 | Offline, resources, security, calibration and reliability |
| Acceptance | 3 | Source inspection, grounded workflow and constraint audit |

Counts are planning estimates; cases can run at multiple layers. Calibration: 20 grounded and 20 distractor questions, fixed corpus, k=4, 384 dimensions, temperature 0. Sweep tau=.40–.85 by .05 (400 question-threshold trials). Treat grounded as positive; calculate precision, recall and F1 from gate decisions. Select maximum F1 and document ties. Report retrieval relevance, citation validity, unsupported claims, latency and RSS. No additional F1 acceptance threshold is specified in Week 9. Use exact gate comparisons and stated limits without rounding away failures.

## 3. Success criteria

| Metric | Target | Measurement | Requirement |
|---|---|---|---|
| Ingestion integrity | >=1 chunk per valid fixture; zero partial/duplicate records | Index counts and metadata | REQ-01 |
| Query outcome | Every valid query returns cited answer or explicit refusal; zero empty-query acceptance | Response/status audit | REQ-02 |
| Retrieval | <=4 default matches, descending cosine; 384 finite values | Vector and rank inspection | REQ-03 |
| Provenance | 100% valid anchors | Resolve every displayed factual sentence | REQ-04, NFR-05, CON-03 |
| Evidence gate | Refuse below .65 or empty; zero inference calls; refusal <=2 s | Stub and timer | REQ-05, CON-03 |
| Inference | Local only; 30 s timeout | Adapter timing and errors | REQ-06, CON-04 |
| UI/source lookup | All required fields shown; <=500 ms | Click-to-render timer | REQ-07, NFR-05 |
| Error recovery | Structured errors; query retained on engine failure | UI and log inspection | REQ-08 |
| Network/privacy | Zero outbound runtime requests; loopback only; local storage | Connection audit and paths | NFR-01, CON-02 |
| Cost | $0 paid runtime services | Dependency/config audit | NFR-02, CON-01 |
| Resources | CPU only; <=12 GB app RSS on 16 GB host | Process-tree peak RSS | NFR-03, CON-04 |
| Security | Zero unauthorized protected requests accepted; zero sensitive log content | Token tests and sentinel scan | NFR-04 |
| Calibration | 40 questions x 10 thresholds; complete metrics | Saved results and F1 calculation | NFR-06 |

## 4. Test cases

Use fixture A and reset the isolated test store before each case unless persistence is under test. Save actual response, measurements and status by TC ID. Steps below are ordered; use real components except where a stub or fault injection is specified.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-001 | REQ-01: Upload one valid file of each format | 1. Create PDF, TXT and MD containing fixture A. 2. upload each via /api/documents. 3. inspect indexed metadata. | Each produces at least one indexed chunk with document ID | Not Run |
| TC-002 | REQ-01: Upload empty or corrupt PDF | 1. Upload zero-byte PDF and PDF containing plain text. 2. compare index counts before/after each. | Reject; no partial records | Not Run |
| TC-003 | REQ-01: Upload identical file twice | 1. Upload fixture A twice under same filename. 2. compare chunk IDs and counts. | No duplicate chunks | Not Run |
| TC-004 | REQ-02: Ask a grounded fixture question | 1. Index A. 2. ask its sample question via /api/query. 3. inspect status and provenance. | Structured answer or explicit refusal; no fabricated citation | Not Run |
| TC-005 | REQ-02: Submit empty query | 1. Submit empty string and whitespace via /api/query. 2. inspect response. | INVALID_QUERY | Not Run |
| TC-006 | REQ-02: Submit twice while pending | 1. Delay query response with stub. 2. click Submit twice. 3. count active requests. | Only one active UI request | Not Run |
| TC-007 | REQ-03: Query fixture with five ranked vectors | 1. Insert five vectors with cosine scores .9,.8,.7,.6,.5. 2. retrieve with k=4. 3. inspect order. | Four highest scores in descending order | Not Run |
| TC-008 | REQ-03: Query empty index | 1. Clear test collection. 2. retrieve with unit vector. 3. inspect returned lists. | Empty matches | Not Run |
| TC-009 | REQ-03: Insert 383-dimensional vector | 1. Call upsert with 383 finite values. 2. inspect error and record count. | Reject incompatible vector | Not Run |
| TC-010 | REQ-04: Generate fixture with valid anchors | 1. Stub generation with two fixture facts and valid chunk IDs. 2. inspect displayed sentences. | Every displayed factual assertion has valid anchor | Not Run |
| TC-011 | REQ-04: Inject unknown chunk ID | 1. Stub a factual sentence referencing nonexistent ID bogus. 2. inspect output. | Suppress claim or refuse | Not Run |
| TC-012 | REQ-04: Delete cited chunk before display | 1. Generate cited fixture answer. 2. delete its chunk before display. 3. inspect rendered output. | Revalidate and withhold invalid attribution | Not Run |
| TC-013 | REQ-05: Inject score 0.64 at tau 0.65 | 1. Set tau=.65. 2. stub retrieval score .64. 3. time query and count inference calls. | Refusal with score and threshold; zero generation calls; within 2 s | Not Run |
| TC-014 | REQ-05: Inject score 0.65 | 1. Set tau=.65. 2. stub score .65 and valid chunk. 3. count inference calls. | Evidence gate permits generation | Not Run |
| TC-015 | REQ-05: Query empty index | 1. Clear index. 2. submit fixture question. 3. time response and count inference calls. | Refusal; null score; zero generation calls; within 2 s | Not Run |
| TC-016 | REQ-06: Run local model with valid context | 1. Load local model. 2. supply fixture A context. 3. time generation and inspect response. | Local response returned for validation | Not Run |
| TC-017 | REQ-06: Simulate inference exceeding 30 s | 1. Stub local inference to delay 31 s. 2. submit query. 3. inspect timeout and retained input. | ERR_LOCAL_ENGINE_UNAVAILABLE at timeout; query retained | Not Run |
| TC-018 | REQ-06: Stop Ollama | 1. Stop Ollama. 2. submit grounded query. 3. inspect error and outbound traffic. | Explicit error; no cloud fallback | Not Run |
| TC-019 | REQ-07: Open browser and inspect citation | 1. Open local UI. 2. upload A. 3. ask sample question. 4. click citation and time rendering. | Excerpt and metadata displayed within 500 ms | Not Run |
| TC-020 | REQ-07: Upload unsupported extension | 1. Select fixture A renamed .exe. 2. submit upload. 3. inspect error. | INVALID_FILE | Not Run |
| TC-021 | REQ-07: Stop backend and submit | 1. Open UI. 2. stop backend. 3. submit sample question. 4. inspect notification. | Service unavailable notification | Not Run |
| TC-022 | REQ-08: Force engine failure | 1. Stub engine connection failure. 2. submit sample query. 3. inspect UI and sanitized logs. | Error code displayed; query retained; diagnostic logged | Not Run |
| TC-023 | REQ-08: Force storage failure | 1. Stub ChromaDB write/read failure. 2. upload A and query. 3. inspect both responses. | Structured error; no successful answer | Not Run |
| TC-024 | REQ-08: Inject unknown status | 1. Stub response status UNKNOWN. 2. submit query. 3. inspect UI notification. | Generic safe error displayed | Not Run |
| TC-025 | NFR-01: Disable network and run upload/query | 1. Disable external adapters. 2. monitor app network attempts. 3. upload A and query. | Local flow operates; zero outbound requests | Not Run |
| TC-026 | NFR-01: Request non-loopback bind | 1. Set bind address to 0.0.0.0. 2. start service. 3. inspect listener and error. | Startup rejected | Not Run |
| TC-027 | NFR-01: Stop local dependency while monitoring traffic | 1. Monitor app traffic. 2. stop Ollama. 3. submit grounded query. 4. inspect connection attempts. | Zero outbound requests | Not Run |
| TC-028 | NFR-02: Inspect dependencies and runtime configuration | 1. List dependencies, config and service endpoints. 2. check billing requirements. | No paid API or subscription required | Not Run |
| TC-029 | NFR-02: Run with no API keys | 1. Unset external API keys. 2. start local stack. 3. upload A and query. | Local flow operates | Not Run |
| TC-030 | NFR-02: Disconnect network | 1. Disconnect network. 2. stop local inference. 3. query. 4. inspect fallback and traffic. | No paid fallback | Not Run |
| TC-031 | NFR-03: Profile upload and query process tree | 1. On 16 GB host disable GPU. 2. sample app process-tree RSS during A upload and query. | Peak resident memory <=12 GB; no GPU required | Not Run |
| TC-032 | NFR-03: Profile ranked context near model limit | 1. Fill context near configured model limit using fixture copies. 2. sample RSS during query. | Peak <=12 GB or explicit resource failure | Not Run |
| TC-033 | NFR-03: Simulate memory exhaustion | 1. Inject MemoryError in inference adapter. 2. query. 3. inspect error and network attempts. | Explicit failure; no cloud fallback | Not Run |
| TC-034 | NFR-04: Submit without token | 1. Call protected upload/query endpoints without token. 2. inspect responses and index. | UNAUTHORIZED | Not Run |
| TC-035 | NFR-04: Submit altered or expired token | 1. Repeat protected requests with altered and invalidated tokens. 2. inspect responses. | Denied | Not Run |
| TC-036 | NFR-04: Inject sentinel secret into error context | 1. Inject sentinel prompt, document text and token into error context. 2. search routine logs. | Sentinel absent from diagnostic log | Not Run |
| TC-037 | NFR-05: Audit displayed assertions against indexed IDs | 1. Run fixture questions. 2. enumerate displayed factual sentences. 3. resolve every anchor to stored chunk. | 100% valid anchors | Not Run |
| TC-038 | NFR-05: Measure source lookup | 1. Click each fixture citation 10 times. 2. time click to metadata display. | <=500 ms | Not Run |
| TC-039 | NFR-05: Inject unsupported assertion with missing anchor | 1. Stub factual assertion with no anchor. 2. inspect displayed response. | Withhold or refuse | Not Run |
| TC-040 | NFR-06: Run calibration grid | 1. Freeze 40 labeled questions. 2. run each at all 10 thresholds. 3. compute F1 and record selection. | 10 thresholds evaluated; F1 recorded; selection documented | Not Run |
| TC-041 | NFR-06: Record retrieval relevance, citation validity, unsupported claims, latency and RAM | 1. For same runs record retrieval relevance, anchor validity, unsupported claims, latency and peak RSS. | Metrics reported; additional acceptance targets pending | Not Run |
| TC-042 | CON-01: Audit cost and licenses | 1. Audit dependency licenses and runtime services. 2. record costs and obligations. | Zero paid runtime services; license obligations documented | Not Run |
| TC-043 | CON-02: Inspect storage and network during query | 1. Upload A and query. 2. inspect persistence paths and app network attempts. | Local storage; zero outbound requests | Not Run |
| TC-044 | CON-03: Inject low score and invalid citation | 1. Run low-score and invalid-anchor stubs separately. 2. inspect response and inference count. | Refusal or suppression; no unsupported attribution | Not Run |
| TC-045 | CON-04: Inspect model and hardware configuration | 1. Inspect Ollama model metadata, local endpoint and CPU/GPU utilization during query. | Local quantized model; CPU execution | Not Run |

## 5. Test environment

Development: isolated local store and deterministic stubs on team laptops. Staging: integrated CPU-only 16 GB workstation, local browser, Python 3.10+, PyMuPDF, sentence-transformers (384-dimensional model), ChromaDB and Ollama with quantized Llama 3.2 3B. Pilot: same offline configuration with approved representative research documents and advisor/user tasks. No sensors or external devices required. Install dependencies and weights before disconnecting. Bind to 127.0.0.1; k=4, tau=.65, temperature=0, chunk size=500, inference timeout=30 s.

At M1 record actual OS build, browser version, CPU model, Python and package versions, Ollama version and model digest in the environment manifest; freeze them for staging and pilot. These versions are not yet selected in the design. Record test commit, fixture hashes, configuration and network capture settings. Monitor attempted outbound connections as well as successful connections; loopback traffic is permitted. Sample process-tree RSS including Ollama, excluding unrelated processes.

Fixture A: create a one-page PDF, UTF-8 TXT and Markdown with text “The sample site is Alpha. The sample count is seven.” Ask “What is the sample count?” (seven); distractor: “What is the sample temperature?” (absent). Use distinct filenames, known page/section metadata and a fresh test store. For ranking, use normalized vectors with first coordinate equal to desired cosine and second coordinate sqrt(1-score^2), remaining 382 coordinates zero; query vector first coordinate 1, others zero. Freeze the separate 40-question labeled corpus and expected evidence IDs before calibration; record hashes and labels. Use synthetic secrets only.

## 6. Pass and fail criteria

Pass if every expected result in the case and applicable Section 3 limit is met; Fail if any is violated, Blocked if a prerequisite prevents execution, Not Run before execution. For timing and resource checks retain raw measurements; do not average away violations. Explicit failure in TC-032/033 is acceptable only for the injected or out-of-limit condition; normal supported workloads must remain within 12 GB. An anchor that resolves but does not support its claim is flagged in validation. All 39 Must cases and four constraint cases must pass, with no unresolved critical defects or blocked mandatory checks. Execute the two Should calibration cases and report outcomes; document any deferral and team decision. Re-run affected cases after fixes and retain evidence.

## 7. Test schedule

Dates are Week 8 internal milestones, not official course deadlines. See [milestones](Planning/Milestones.md) and [task list](Tasklist.md).

| Milestone | Test activity | Owner | Evidence |
|---|---|---|---|
| M1 Jan 22, 2027 | Freeze contracts, fixtures and environment; review cases | Both | Manifest, reviewed cases |
| M2 Feb 5 | Parser/UI/inference unit checks TC-001–003, 016–021 | Patrick / Mohammad | Unit logs |
| M3 Feb 12 | Storage/retrieval integration TC-007–009, 023 | Patrick | Index and error logs |
| M4 Feb 26 | Gate, query and recovery TC-004–006, 013–015, 022–024 | Both | Integration results |
| M5 Mar 12 | End-to-end and citation TC-010–012, 019, 037–039 | Both | UI evidence, provenance audit |
| M6 Mar 26 | Calibration and resources TC-031–033, 040–041 | Patrick / Mohammad | Metrics CSV, RSS logs |
| M7 Apr 9 | Offline/security/cost TC-025–030, 034–036, 042–045 | Mohammad / Patrick | Network and constraint audits |
| M8 Apr 23 | Regression, stakeholder acceptance and final demo | Both; advisor review | Results, acceptance record |

## 8. Definition of done

Feature checklist:
- [ ] Requirement and component mapping retained; code reviewed by teammate.
- [ ] All mapped mandatory cases pass, including edge cases; evidence linked.
- [ ] Interface, setup and error behavior documented; no unresolved critical defects.
- [ ] Component owner and QA lead sign off.

Project checklist:
- [ ] All Must and constraint tests pass; Should results or deferrals documented.
- [ ] Integrated offline, privacy, citation and resource checks pass on staging.
- [ ] Pilot tasks and advisor/user feedback recorded; acceptance decisions documented.
- [ ] Regression results, environment manifest, README and traceability updated.
- [ ] No unresolved critical defects; both members sign off and seek advisor acceptance.
