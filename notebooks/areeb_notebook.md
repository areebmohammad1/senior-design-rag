# CS 5001 Design Notebook

**Mohammad Areeb | EpistemicRAG | Fall 2026**

Team: Mohammad Areeb and Patrick Caudill | Advisor: Dr. Andre Curtis-Trudel

Reconstructed weekly entries: this draft uses the project records and my approximate 60-hour semester estimate. Weekly allocations and the timing of activities are estimates to be verified against my records before submission.

## Week 1 — Project definition (reconstructed)

**Work:** Worked with Patrick on the project concept and scope.

**Decision:** Focus on local knowledge retrieval with source attribution.

**Hours (estimated):** 3

**Blockers:** Scope and feasibility needed clarification.

## Week 2 — Team organization (reconstructed)

**Work:** Worked on team roles and the project description.

**Decision:** Use shared documentation, with technical leadership and QA responsibilities identified in the team contract.

**Hours (estimated):** 3

**Blockers:** Coordination and role boundaries.

## Week 3 — Advisor and constraints (reconstructed)

**Work:** Prepared the advisor record, team contract and constraints essay.

**Decision:** Use free local software and consumer hardware; prioritize privacy over cloud inference speed.

**Hours (estimated):** 4

**Blockers:** CPU and memory limitations.

## Week 4 — User stories (reconstructed)

**Work:** Worked on user stories and acceptance criteria.

**Decision:** Define document ingestion, grounded querying and source inspection as user-facing goals.

**Hours (estimated):** 4

**Blockers:** Turning broad goals into measurable criteria.

## Week 5 — D0 architecture (reconstructed)

**Work:** Worked on the high-level block and data-flow diagrams.

**Decision:** Separate ingestion, retrieval, generation and citation responsibilities.

**Hours (estimated):** 5

**Blockers:** Clarifying interfaces between modules.

## Week 6 — D1 detailed design (reconstructed)

**Work:** Worked on the data model, interfaces and technology rationale.

**Decision:** Use local embeddings and ChromaDB with document and chunk metadata.

**Hours (estimated):** 5

**Blockers:** Maintaining consistent data and interface definitions.

## Week 7 — D2 detailed design (reconstructed)

**Work:** Worked on detailed architecture, requirements mapping and error behavior.

**Decision:** Use a local browser interface and localhost backend in the detailed design.

**Hours (estimated):** 6

**Blockers:** Reconciling component names and failure paths.

## Week 8 — Planning (reconstructed)

**Work:** Reviewed the design as a basis for spring tasks and responsibilities.

**Decision:** Keep implementation separate from fall design work.

**Hours (estimated):** 3

**Blockers:** Formal planning deliverable remained outstanding.

## Week 9 — Requirements consolidation (reconstructed)

**Work:** Reviewed existing user stories and D2 requirements as inputs to formal documentation.

**Decision:** Preserve measurable criteria and stable identifiers.

**Hours (estimated):** 3

**Blockers:** Standalone requirements and specification remained outstanding.

## Week 10 — Test planning (reconstructed)

**Work:** Considered how design criteria could be verified in spring.

**Decision:** Use planned checks for retrieval, citations, resource usage and offline operation.

**Hours (estimated):** 3

**Blockers:** No implementation results available; formal test plan remained outstanding.

## Week 11 — Ethics and review (reconstructed)

**Work:** Worked on the ethics statement and reviewed design feedback.

**Decision:** Retain local privacy and evidence-based fallback behavior; clarify evaluation metrics.

**Hours (estimated):** 5

**Blockers:** Need to validate grounding and performance empirically.

## Week 12 — Presentation preparation (reconstructed)

**Work:** Prepared slides, presentation plan, recording and advisor feedback request.

**Decision:** Explain design and planned evaluation without claiming implementation results.

**Hours (estimated):** 6

**Blockers:** Advisor feedback pending.

## Week 13 — Presentation and advisor assessment (reconstructed)

**Work:** Completed the live presentation and followed up on advisor assessment.

**Decision:** Document pending assessment and submit the signed form when received.

**Hours (estimated):** 5

**Blockers:** Advisor travel delayed the scheduled meeting.

## Week 14 — Final report assembly (reconstructed)

**Work:** Worked on consolidating repository documents, planning and traceability for the final report.

**Decision:** Use the current D2 design and mark tests as not run.

**Hours (estimated):** 5

**Blockers:** Outstanding documentation and end-of-semester deadlines.

**Total estimated hours: 60**

## Summary

This semester I contributed to the design of EpistemicRAG with Patrick, from project definition and constraints through architecture, detailed design, ethics, presentation and final documentation. The main trade-off was balancing local privacy and zero cost against CPU performance and reliable grounding. Spring work will focus on implementation and testing; the design targets have not yet been experimentally verified.
