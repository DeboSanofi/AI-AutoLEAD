# AI AutoLEAD – ChemDiary Integration: Draft BRD

Draft of 24 Nov 2026, updated 1 Dec 2026.

AI AutoLEAD needs a simple REST API that lets a client (first the lab orchestration software GBG) create experiments in the ELN ChemDiary, fill their worksheets and close them, with no human data entry. This draft is based on the onboarding call of 13 Nov 2026 (transcript only) and is for review by the Tech Lead and Product Managers.

## 1. Purpose and background

- **Programme:** AI AutoLEAD builds a largely automated early-discovery lab that covers the full Design–Make–Test–Analyze cycle. Design is compound design, Make is chemistry/synthesis, Test is biology assays, and Analyze feeds results back into the next design.
- **What is new:** Test (biology) is already well automated at the site. The Make (chemistry) lab is the new part: two large Hamilton stores, plus reaction, work-up, purification and analytics stations.
- **The problem:** Every Make step must still be documented in the ELN. GBG (Green Button Go, the control software from the lab vendor Biosero) runs the physical workflow, but calling ChemDiary directly would need about 20 steps per worksheet and make GBG workflows unreadable.
- **The ask:** Build a REST API (working name "AutoLEAD–ChemDiary API") that any client calls with structured JSON, and that translates each call into the multiple ChemDiary API calls needed to create, fill and close an experiment.
- **Starting point:** An AutoLEAD-specific ChemDiary template, built with the ChemDiary vendor, is reported to be 95–99% complete. The field mapping between the API and the template is documented in the Field Mapping Matrix.

## 2. Scope and phasing

Phase 1 is deliberately narrow: create, fill and close experiments through the API, with no business logic in the API.

| Phase | In scope | Notes |
| --- | --- | --- |
| 1 (now) | Create an experiment from the AutoLEAD template, empty or filled in one call; fill or update worksheets by `experimentId`; list the template's worksheet options; close the experiment | No workflow logic in the API; the client decides what to send and when |
| 2 | Initiate analytical requests (offline analytics tasks) and return the purity result to the client | Orchestrator then decides on compound registration and publishing |
| 3 | Event and notification callbacks to the client as required | Mechanism (direct response vs. webhook plus callback) to be agreed with Biosero |

**Out of scope for Phase 1:**

- Workflow orchestration or decision logic (owned by the client).
- Any target system other than ChemDiary; this project covers the ChemDiary integration only.
- Review and signing of experiments, which the ChemDiary API does not cover per the call. Registration and publishing are expected to be automatic, with a reference to the responsible lab head agreed with the patent department.

## 3. Stakeholders and systems

| Name / system | Role | Notes |
| --- | --- | --- |
| Jan Heinrichs | Business lead, AutoLEAD (DE) | Owns template, user sessions and field mapping |
| Martin Trott | Technical / programme lead (DE) | Defines the middleware concept and scope |
| Second "Jan" (chemist user) | Business user | Will walk through the template manually; same first name as the lead, so use surnames in invites |
| Debosmita Bose | Product Owner (IN) | Translates this into user stories; coordinates developers |
| Gernot, Deepak | Technical contacts | Input on hosting and deployment of the middleware |
| GBG (Green Button Go) | Lab orchestration software | Provided by Biosero; the first client of the API |
| ChemDiary | Make-side ELN | Target system for this project |
| ChemDiary vendor | Template and API support | Referred to as "RAVI"/"Reviti" in the transcript; confirm exact name |
| Patent department | Governance | Agreed automatic registration/publishing with lab-head reference |

## 4. Business requirements

| ID | Requirement | Phase | Priority |
| --- | --- | --- | --- |
| BR-01 | A client can create an experiment from the AutoLEAD template with one call and receive its unique identifier (`experimentId`) | 1 | Must |
| BR-02 | A client can create the experiment and fill all worksheets in the same call | 1 | Must |
| BR-03 | A client can create an experiment without content, and can fill any empty experiment (including one a person created in ChemDiary) using its `experimentId` | 1 | Must |
| BR-04 | A client can fill or update a single worksheet, chosen from the template's worksheet options | 1 | Must |
| BR-05 | The API lists the template's worksheet options (key, name, type, mandatory) | 1 | Must |
| BR-06 | A client can close an experiment; the API refuses and lists what is missing if mandatory worksheets are unfilled | 1 | Must |
| BR-07 | The API validates all mandatory fields and values before any write and rejects the whole call if invalid | 1 | Must |
| BR-08 | Every response gives a result per worksheet and a business-readable message on success and on failure | 1 | Must |
| BR-09 | Repeating a call with the same idempotency key returns the same result and never duplicates data | 1 | Must |
| BR-10 | Field mapping between the API and the ChemDiary template is documented, with gaps identified | 1 | Must |
| BR-11 | The API is a containerised Python FastAPI service on SCALe with simple API key authentication | 1 | Should |
| BR-12 | A client can initiate analytical requests and receive the purity result | 2 | Should |
| BR-13 | Compound registration and publishing can be triggered automatically, with a lab-head reference | 2 | Should |
| BR-14 | Event notifications where required | 3 | Could |

## 5. High-level solution and data flow

```mermaid
flowchart LR
    GBG["API client<br/>first client: GBG (Biosero)<br/>decides what to send and when"]
    MW["Middleware API (new)<br/>one endpoint per worksheet<br/>maps JSON to ChemDiary<br/>no workflow logic in Phase 1"]
    CD["ChemDiary (ELN)<br/>AutoLEAD template<br/>experiment, worksheets"]
    GBG -- "JSON request" --> MW
    MW -- "API calls" --> CD
    MW -- "experimentId, results" --> GBG
```

The client sends structured JSON; the API validates it, makes the ChemDiary calls and returns the experiment identifier and a result for each worksheet. Phase 2 also returns the analytics purity result.

## 6. Prerequisites

Development can start once the template is frozen, the field mapping is agreed and a ChemDiary dev environment is reachable.

| # | Prerequisite | View | Owner | Needed before |
| --- | --- | --- | --- | --- |
| P1 | Template walkthrough call with the business and the second Jan, covering a full run-through of all worksheets | Business | Debosmita, Jan H. | User stories |
| P2 | Final AutoLEAD template frozen (or change process agreed) | Business | Jan H. | Development |
| P3 | Field mapping: API fields vs. ChemDiary template fields; list of gaps and extra sources | Business | Jan H., users | API contract |
| P4 | Worked example of a manually filled experiment per worksheet, with expected values | Business | Second Jan | Test cases |
| P5 | Agreement on mandatory vs. optional fields per reaction step | Business | Jan H., users | API contract |
| P6 | Patent department decision on automatic registration/publishing and lab-head reference confirmed | Business | Jan H. | Phase 2 |
| P7 | Access to AutoLEAD Teams site and latest presentation deck | Business | Jan H. | Now |
| P8 | ChemDiary dev environment, API documentation, a service account, repo access and the SCALe non-prod namespace | Technical | Martin, ChemDiary vendor | Spikes |
| P9 | Phase 1 technical spikes completed (see below) | Technical | Tech team | Development |
| P10 | OpenAPI spec and JSON schema per template block, reviewed with Biosero | Technical | Tech team, Biosero | Development |
| P11 | Deployment note: SCALe non-prod now, prod namespace still to be defined, and the network path from the lab to the service | Technical | Gernot, Martin, Deepak | Development |
| P12 | Non-functional targets: availability, expected call volume, logging and audit trail | Technical | Tech Lead | Design |
| P13 | Client test setup (a test client or sandbox) to run end-to-end tests | Technical | Biosero | Integration test |

**Design principle:** a simple REST API (Python FastAPI container on SCALe, built from the shared AutoLEAD middleware template) with few endpoints, plain JSON, a simple API key, no workflow logic, an idempotency key on every write, and validation of the whole call before anything is written to ChemDiary. The API does not depend on how its client works.

**Technical spikes for Phase 1** (full detail in the [Technical Overview](TECHNICAL_OVERVIEW.md))

An experiment with no worksheet filled is a normal case, whether the API created it or a person did in ChemDiary. Spikes 4 and 6 check how to recognise and fill it.

| # | Spike | Question to answer | Output |
| --- | --- | --- | --- |
| 0 | Access (prerequisite) | Do we have the ChemDiary dev environment, API documentation, repo access and the SCALe non-prod namespace? | Everything the other spikes need |
| 1 | Authentication and permissions | How does the service authenticate to ChemDiary, and can it read and write experiments created by other users? How is the client's API key issued, stored on SCALe and rotated? | Auth design and permission model |
| 2 | Pipeline and deployment skeleton | Can a hello-world container build on the internal runners, push to the registry and run on SCALe non-prod, reachable by a client? | Working pipeline and network path |
| 3 | Create an experiment | Can ChemDiary create an experiment from the template with no content and with content? What does the template pre-fill? What is the unique identifier? | Create call sequence |
| 4 | Read state and detect "unfilled" | What does an empty experiment look like? How do we tell, per worksheet, whether it is unfilled or filled? | Rule for created, partial and filled |
| 5 | Template worksheet options | Can we list the template's worksheets from ChemDiary, or must they be configured? | Source of the options |
| 6 | Adopt an existing experiment | Can the API fill, update and close an experiment a person created in ChemDiary, using only its identifier? | Rules for experiments not created by the API |
| 7 | Write each worksheet type | How are the reaction scheme tables, rich-text worksheets, the Analytic variable and chromatogram file, and the Samples and Container tables written? | Call sequence per worksheet; gaps |
| 8 | Template behaviour | Do API writes trigger the template automations? Which fields are calculated or read-only? | Final field and endpoint list |
| 9 | Update semantics | Does writing a worksheet again replace it or merge? What if a person edits at the same time? | PUT and PATCH rules |
| 10 | Close an experiment | What does closing mean, what does it require, can an empty experiment be closed, and can it be done through the API? | Close call sequence and preconditions |
| 11 | Validation and limits | What does ChemDiary enforce (mandatory fields, values, units)? What are its error formats and limits? | Mandatory flags for the matrix; error mapping |
| 12 | Idempotency and state | Is there a persistent store on SCALe? If not, can the client's `externalRef` be kept in the experiment? What replaces it for an adopted experiment? | Idempotency design |
| 13 | Client contract check | Does the contract suit its first client (keys, timeouts, response sizes, synchronous reply)? | Agreed contract |

Start spikes 0, 1, 2 and 3 first. Spikes 4, 5 and 6 follow spike 3 (spike 6 as soon as spikes 1 and 3 are done, because it can change the design); spike 7 follows spikes 3 and 4; spikes 8, 9 and 11 follow spike 7; spike 10 follows spikes 3 and 4; spikes 12 and 13 can run alongside.

## 7. Assumptions, risks, open questions and next steps

**Assumptions**

- The client holds any workflow logic; the API only validates, maps and writes data.
- The ChemDiary vendor's API catalogue covers everything needed except review/signing.
- Lab processes are harmonised enough that a fixed set of worksheets covers all reactions.

**Risks**

- The client may not hold every field the template needs (e.g. building-block properties), so extra data sources may be required.
- Template changes after API design cause rework; the template is not yet frozen.
- Offline analytics currently needs a manual click in ChemDiary to retrieve data, which complicates Phase 2 automation.
- Scope will grow quickly beyond Phase 1; the team said it will "get complicated soon enough".
- Two people named Jan and unclear vendor names in the transcript risk confusion in invites and contracts.

**Open questions**

- What does closing an experiment mean in ChemDiary, and can it be done through the API (spike 10)?
- Who is the named lab head for automatic registration and publishing?
- What call volume and latency are expected per experiment?
- Which hosting and deployment pattern will the middleware use?

**Next steps**

1. Schedule the template walkthrough with the business (Debosmita to organise).
2. Debosmita to speak with Martin and Gernot on how the Leap-side deliverable is packaged.
3. Jan H. to request access for Debosmita to the AutoLEAD Teams site and share the latest presentation.
4. Call with Gernot, Martin and Deepak on hosting and deployment of the middleware.
5. Set up a regular stand-up once the walkthrough is done.
