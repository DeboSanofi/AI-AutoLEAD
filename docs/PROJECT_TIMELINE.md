# AI AutoLEAD – ChemDiary Integration: Project Timeline Plan

Draft of 24 Nov 2026, updated 1 Dec 2026.

## 1. Plan at a glance

The Phase 1 integration takes about 17 weeks from today across four phases: requirements (now), spikes and architecture, development, and rollout with final documentation.

```mermaid
flowchart LR
    P1["<b>Phase 1 (now)</b><br/>Requirements, 2 weeks<br/>BRD sign-off, field mapping<br/>Owner: PO"]
    P2["<b>Phase 2</b><br/>Spikes + arch, 3 weeks<br/>ChemDiary API spikes, pipeline on SCALe<br/>Owner: tech team"]
    P3A["<b>Phase 3: Template</b><br/>3 weeks<br/>Create experiment, return ref. ID<br/>Owner: dev team"]
    P3B["<b>Phase 3: Worksheets</b><br/>5 weeks<br/>Worksheets, close, end-to-end tests<br/>Owner: dev team"]
    P4["<b>Phase 4</b><br/>Rollout + docs, 2 + 2 weeks<br/>Deploy phase 1, final documentation<br/>Owner: dev + Tech Lead"]
    P1 -->|"Gate: BRD signed off"| P2
    P2 -->|"Gate: arch docs approved"| P3A
    P3A -->|"Gate: experiment created"| P3B
    P3B -->|"Gate: worksheets filled"| P4
    P4 --> DONE(["Live and documented"])
```

Development is split into the template first, then the mandatory worksheets. Each phase closes at a gate that the Tech Lead and business confirm. The diagram is not to scale; durations are indicative and to be confirmed.

## 2. Phase details

Phase 1 (Make-side ChemDiary integration) runs in four phases, from requirements to documented rollout. Durations are indicative, in weeks from today, and need the Tech Lead's confirmation. Dates are not fixed yet.

| Phase | Goal | Key activities | Owner | Exit gate | Indicative duration |
| --- | --- | --- | --- | --- | --- |
| 1. Requirement gathering (now) | Agree what to build | Template walkthrough with business and the second Jan; field mapping API vs. ChemDiary; mandatory vs. optional fields; BRD review; user stories | Product Owner, Jan H. | BRD signed off; template frozen or change process agreed; field mapping complete | 2 weeks |
| 2. Spikes and prerequisite architecture docs | Remove technical unknowns for a simple REST API | Access first, then the Phase 1 spikes (see the BRD and Technical Overview): authentication and permissions; pipeline and deployment skeleton on SCALe non-prod; create an experiment; read state and detect unfilled worksheets; template worksheet options; adopt an experiment a person created in ChemDiary; write each worksheet type; template behaviour; update semantics; close an experiment; validation and limits; idempotency and state; client contract check. Spikes 0 to 3 start first. Then OpenAPI spec and field mapping matrix | Tech team, Tech Lead | Spike results reviewed; OpenAPI spec agreed with the client team; SCALe deployment confirmed; dev environment and credentials available | 3 weeks |
| 3a. Development: template | Create an experiment from the AutoLEAD template, empty or filled in one call | Create endpoint with `externalRef` and idempotency; GET experiment; reaction scheme tables; unit and contract tests | Dev team | Experiment created and filled from a test call; `experimentId` returned | 3 weeks |
| 3b. Development: worksheets and close | Fill each worksheet, list the template options and close | PATCH and PUT worksheet endpoints for every mandatory worksheet; template options endpoint; close endpoint; optional fields by reaction step; validation and error handling; end-to-end tests against ChemDiary dev | Dev team | All mandatory worksheets filled and an experiment closed end to end for the agreed example runs | 5 weeks |
| 4. Deployment, rollout and final documentation | Go live for Phase 1 scope and hand over | Deployment to SCALe through the internal pipeline; rollout with the first client (GBG, Biosero); business acceptance on worked examples; then API reference, runbook, architecture and user documentation | Dev team, Tech Lead, business | Phase 1 live; documentation approved and handed over | 2 weeks rollout, then 2 weeks documentation |

Out of this plan: analytics requests, registration and publishing, and event notifications (project Phases 2 and 3).

## 3. Dependencies, risks and decisions needed

**Dependencies that gate a phase**

- Template freeze (Phase 1) gates the JSON schema (Phase 2) and all development.
- ChemDiary dev environment and API credentials gate the Phase 2 spikes.
- A client test setup (a test client or sandbox) gates end-to-end tests in Phase 3b.
- Hosting pattern agreed with Gernot, Martin and Deepak gates deployment.

**Main schedule risks**

- Template changes after the schema is agreed cause rework in Phases 3a and 3b.
- The client may not hold every field the template needs, which adds data-source work.
- Dependence on Biosero availability for the interface agreement and testing.
- Scope growth into analytics and registration before Phase 1 is live.

**Decisions needed from the Tech Lead**

1. Confirm or change the indicative durations and set start dates.
2. Confirm the order: Phase 2 spikes can start in parallel with the end of requirement gathering.
3. Agree the exit gate for each phase.
4. Name the owners for the architecture documents.
