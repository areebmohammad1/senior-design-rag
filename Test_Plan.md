# Test Plan

**EpistemicRAG | Mohammad Areeb and Patrick Caudill | Advisor: Dr. Andre Curtis-Trudel**

Version 0.1 — December 2, 2026 — consolidated draft for team confirmation; AI-assisted formatting and consolidation. No implementation or test execution claimed.

## Scope
All IDs in [requirements](Requirements_Document.md); component mappings in [specification](Technical_Specification.md). Exclude cloud services, public deployment and internal third-party library correctness.

## Verification and validation strategy
Team verifies component contracts and integrated flows; advisor/users validate citation inspection and grounded synthesis. Proposed layers: unit (validation and gates), integration (ingestion/storage/inference), system (offline and resource tests), acceptance (researcher tasks). Calibration uses 40 questions and ten thresholds; report F1, latency, RAM, citation validity and unsupported claims.

## Success criteria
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

## Test cases
| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-001 | REQ-01: Upload one valid file of each format | 1. Reset local fixture or test double. 2. Upload one valid file of each format. 3. Capture response, timing or diagnostic evidence. | Each produces at least one indexed chunk with document ID | Not Run |
| TC-002 | REQ-01: Upload empty or corrupt PDF | 1. Reset local fixture or test double. 2. Upload empty or corrupt PDF. 3. Capture response, timing or diagnostic evidence. | Reject; no partial records | Not Run |
| TC-003 | REQ-01: Upload identical file twice | 1. Reset local fixture or test double. 2. Upload identical file twice. 3. Capture response, timing or diagnostic evidence. | No duplicate chunks | Not Run |
| TC-004 | REQ-02: Ask a grounded fixture question | 1. Reset local fixture or test double. 2. Ask a grounded fixture question. 3. Capture response, timing or diagnostic evidence. | Structured answer or explicit refusal; no fabricated citation | Not Run |
| TC-005 | REQ-02: Submit empty query | 1. Reset local fixture or test double. 2. Submit empty query. 3. Capture response, timing or diagnostic evidence. | INVALID_QUERY | Not Run |
| TC-006 | REQ-02: Submit twice while pending | 1. Reset local fixture or test double. 2. Submit twice while pending. 3. Capture response, timing or diagnostic evidence. | Only one active UI request | Not Run |
| TC-007 | REQ-03: Query fixture with five ranked vectors | 1. Reset local fixture or test double. 2. Query fixture with five ranked vectors. 3. Capture response, timing or diagnostic evidence. | Four highest scores in descending order | Not Run |
| TC-008 | REQ-03: Query empty index | 1. Reset local fixture or test double. 2. Query empty index. 3. Capture response, timing or diagnostic evidence. | Empty matches | Not Run |
| TC-009 | REQ-03: Insert 383-dimensional vector | 1. Reset local fixture or test double. 2. Insert 383-dimensional vector. 3. Capture response, timing or diagnostic evidence. | Reject incompatible vector | Not Run |
| TC-010 | REQ-04: Generate fixture with valid anchors | 1. Reset local fixture or test double. 2. Generate fixture with valid anchors. 3. Capture response, timing or diagnostic evidence. | Every displayed factual assertion has valid anchor | Not Run |
| TC-011 | REQ-04: Inject unknown chunk ID | 1. Reset local fixture or test double. 2. Inject unknown chunk ID. 3. Capture response, timing or diagnostic evidence. | Suppress claim or refuse | Not Run |
| TC-012 | REQ-04: Delete cited chunk before display | 1. Reset local fixture or test double. 2. Delete cited chunk before display. 3. Capture response, timing or diagnostic evidence. | Revalidate and withhold invalid attribution | Not Run |
| TC-013 | REQ-05: Inject score 0.64 at tau 0.65 | 1. Reset local fixture or test double. 2. Inject score 0.64 at tau 0.65. 3. Capture response, timing or diagnostic evidence. | Refusal with score and threshold; zero generation calls; within 2 s | Not Run |
| TC-014 | REQ-05: Inject score 0.65 | 1. Reset local fixture or test double. 2. Inject score 0.65. 3. Capture response, timing or diagnostic evidence. | Evidence gate permits generation | Not Run |
| TC-015 | REQ-05: Query empty index | 1. Reset local fixture or test double. 2. Query empty index. 3. Capture response, timing or diagnostic evidence. | Refusal; null score; zero generation calls; within 2 s | Not Run |
| TC-016 | REQ-06: Run local model with valid context | 1. Reset local fixture or test double. 2. Run local model with valid context. 3. Capture response, timing or diagnostic evidence. | Local response returned for validation | Not Run |
| TC-017 | REQ-06: Simulate inference exceeding 30 s | 1. Reset local fixture or test double. 2. Simulate inference exceeding 30 s. 3. Capture response, timing or diagnostic evidence. | ERR_LOCAL_ENGINE_UNAVAILABLE at timeout; query retained | Not Run |
| TC-018 | REQ-06: Stop Ollama | 1. Reset local fixture or test double. 2. Stop Ollama. 3. Capture response, timing or diagnostic evidence. | Explicit error; no cloud fallback | Not Run |
| TC-019 | REQ-07: Open browser and inspect citation | 1. Reset local fixture or test double. 2. Open browser and inspect citation. 3. Capture response, timing or diagnostic evidence. | Excerpt and metadata displayed within 500 ms | Not Run |
| TC-020 | REQ-07: Upload unsupported extension | 1. Reset local fixture or test double. 2. Upload unsupported extension. 3. Capture response, timing or diagnostic evidence. | INVALID_FILE | Not Run |
| TC-021 | REQ-07: Stop backend and submit | 1. Reset local fixture or test double. 2. Stop backend and submit. 3. Capture response, timing or diagnostic evidence. | Service unavailable notification | Not Run |
| TC-022 | REQ-08: Force engine failure | 1. Reset local fixture or test double. 2. Force engine failure. 3. Capture response, timing or diagnostic evidence. | Error code displayed; query retained; diagnostic logged | Not Run |
| TC-023 | REQ-08: Force storage failure | 1. Reset local fixture or test double. 2. Force storage failure. 3. Capture response, timing or diagnostic evidence. | Structured error; no successful answer | Not Run |
| TC-024 | REQ-08: Inject unknown status | 1. Reset local fixture or test double. 2. Inject unknown status. 3. Capture response, timing or diagnostic evidence. | Generic safe error displayed | Not Run |
| TC-025 | NFR-01: Disable network and run upload/query | 1. Reset local fixture or test double. 2. Disable network and run upload/query. 3. Capture response, timing or diagnostic evidence. | Local flow operates; zero outbound requests | Not Run |
| TC-026 | NFR-01: Request non-loopback bind | 1. Reset local fixture or test double. 2. Request non-loopback bind. 3. Capture response, timing or diagnostic evidence. | Startup rejected | Not Run |
| TC-027 | NFR-01: Stop local dependency while monitoring traffic | 1. Reset local fixture or test double. 2. Stop local dependency while monitoring traffic. 3. Capture response, timing or diagnostic evidence. | Zero outbound requests | Not Run |
| TC-028 | NFR-02: Inspect dependencies and runtime configuration | 1. Reset local fixture or test double. 2. Inspect dependencies and runtime configuration. 3. Capture response, timing or diagnostic evidence. | No paid API or subscription required | Not Run |
| TC-029 | NFR-02: Run with no API keys | 1. Reset local fixture or test double. 2. Run with no API keys. 3. Capture response, timing or diagnostic evidence. | Local flow operates | Not Run |
| TC-030 | NFR-02: Disconnect network | 1. Reset local fixture or test double. 2. Disconnect network. 3. Capture response, timing or diagnostic evidence. | No paid fallback | Not Run |
| TC-031 | NFR-03: Profile upload and query process tree | 1. Reset local fixture or test double. 2. Profile upload and query process tree. 3. Capture response, timing or diagnostic evidence. | Peak resident memory <=12 GB; no GPU required | Not Run |
| TC-032 | NFR-03: Profile ranked context near model limit | 1. Reset local fixture or test double. 2. Profile ranked context near model limit. 3. Capture response, timing or diagnostic evidence. | Peak <=12 GB or explicit resource failure | Not Run |
| TC-033 | NFR-03: Simulate memory exhaustion | 1. Reset local fixture or test double. 2. Simulate memory exhaustion. 3. Capture response, timing or diagnostic evidence. | Explicit failure; no cloud fallback | Not Run |
| TC-034 | NFR-04: Submit without token | 1. Reset local fixture or test double. 2. Submit without token. 3. Capture response, timing or diagnostic evidence. | UNAUTHORIZED | Not Run |
| TC-035 | NFR-04: Submit altered or expired token | 1. Reset local fixture or test double. 2. Submit altered or expired token. 3. Capture response, timing or diagnostic evidence. | Denied | Not Run |
| TC-036 | NFR-04: Inject sentinel secret into error context | 1. Reset local fixture or test double. 2. Inject sentinel secret into error context. 3. Capture response, timing or diagnostic evidence. | Sentinel absent from diagnostic log | Not Run |
| TC-037 | NFR-05: Audit displayed assertions against indexed IDs | 1. Reset local fixture or test double. 2. Audit displayed assertions against indexed IDs. 3. Capture response, timing or diagnostic evidence. | 100% valid anchors | Not Run |
| TC-038 | NFR-05: Measure source lookup | 1. Reset local fixture or test double. 2. Measure source lookup. 3. Capture response, timing or diagnostic evidence. | <=500 ms | Not Run |
| TC-039 | NFR-05: Inject unsupported assertion with missing anchor | 1. Reset local fixture or test double. 2. Inject unsupported assertion with missing anchor. 3. Capture response, timing or diagnostic evidence. | Withhold or refuse | Not Run |
| TC-040 | NFR-06: Run calibration grid | 1. Reset local fixture or test double. 2. Run calibration grid. 3. Capture response, timing or diagnostic evidence. | 10 thresholds evaluated; F1 recorded; selection documented | Not Run |
| TC-041 | NFR-06: Record retrieval relevance, citation validity, unsupported claims, latency and RAM | 1. Reset local fixture or test double. 2. Record retrieval relevance, citation validity, unsupported claims, latency and RAM. 3. Capture response, timing or diagnostic evidence. | Metrics reported; additional acceptance targets pending | Not Run |
| TC-042 | CON-01: Audit cost and licenses | 1. Reset local fixture or test double. 2. Audit cost and licenses. 3. Capture response, timing or diagnostic evidence. | Zero paid runtime services; license obligations documented | Not Run |
| TC-043 | CON-02: Inspect storage and network during query | 1. Reset local fixture or test double. 2. Inspect storage and network during query. 3. Capture response, timing or diagnostic evidence. | Local storage; zero outbound requests | Not Run |
| TC-044 | CON-03: Inject low score and invalid citation | 1. Reset local fixture or test double. 2. Inject low score and invalid citation. 3. Capture response, timing or diagnostic evidence. | Refusal or suppression; no unsupported attribution | Not Run |
| TC-045 | CON-04: Inspect model and hardware configuration | 1. Reset local fixture or test double. 2. Inspect model and hardware configuration. 3. Capture response, timing or diagnostic evidence. | Local quantized model; CPU execution | Not Run |

## Test environment
CPU-only 16 GB workstation, local browser, Python, ChromaDB, sentence-transformers and Ollama with quantized Llama 3.2 3B. Exact OS/library/model versions and seeded fixtures to be recorded before execution. Development uses local fixtures and test doubles; staging uses integrated offline workstation; pilot uses approved representative research documents.

## Pass and fail criteria
Pass only when expected result is met; otherwise Fail, or Blocked if prerequisite unavailable. All Must cases must pass before release; no unresolved critical defects. Additional thresholds and fixture details require team approval.

## Test schedule
Proposed: unit tests during component implementation; integration after ingestion/retrieval/inference integration; system and acceptance before spring review and Expo. Owners and dates must match confirmed planning tables. Evidence: logs, measurements and test reports.

## Definition of done
Proposed checklist for team approval: implementation reviewed; mapped tests passed; documentation updated; no critical defects; team sign-off; project acceptance reviewed with advisor.
