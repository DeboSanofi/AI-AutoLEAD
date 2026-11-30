# AI AutoLEAD – ChemDiary REST API: Scenarios (Draft)

Draft of 30 Nov 2026, spike references updated 1 Dec 2026.

Four scenarios show how a client uses the REST API to create, fill and close experiments in ChemDiary, and how the API reports success or failure. The scenarios describe the API and its calls to ChemDiary only; nothing here depends on how the client works. The ChemDiary calls behind each step are confirmed by the spikes in the [Technical Overview](TECHNICAL_OVERVIEW.md); field names are in the [Field Mapping Matrix](FIELD_MAPPING_MATRIX.md).

## 1. Who is involved

| Persona or system | Role | What they care about |
| --- | --- | --- |
| API client | Any system that calls the REST API (the first one is the lab orchestration software) | A fast, clear answer: written, partly written, or rejected |
| REST API | Validates the call, makes the ChemDiary calls, reports the result | No duplicate or half-filled experiments |
| ChemDiary (ELN) | Holds the AutoLEAD experiment and its worksheets | Data lands in the right worksheets |
| Lab scientist | Reads the experiment in ChemDiary afterwards | A complete, correct record without typing |
| Product owner and tech team | Run and fix the service | Logs with a correlation ID, clear error codes |

Every write carries an `X-API-Key` and an `Idempotency-Key`. The `worksheets` body has the same shape in create and in update.

## 2. Scenario 1: create the experiment and fill all worksheets in one call

The client has everything it needs and wants a finished experiment from a single request.

```mermaid
sequenceDiagram
    participant C as API client
    participant A as REST API
    participant CD as ChemDiary

    C->>A: POST /v1/experiments (externalRef, template, worksheets)
    A->>A: Check API key and validate every worksheet
    alt Invalid
        A-->>C: 422 VALIDATION_ERROR, nothing written, fields listed
    else Valid
        A->>CD: Look up externalRef
        alt Already exists
            CD-->>A: Existing experiment
            A-->>C: 200 with the same experiment (repeat is harmless)
        else New
            A->>CD: Create experiment from the AutoLEAD template
            CD-->>A: experimentId
            loop For each worksheet sent
                A->>CD: Write the worksheet
                CD-->>A: Saved or error
            end
            alt All written
                A-->>C: 201 experimentId, status filled, result per worksheet
            else ChemDiary failed midway
                A-->>C: 502 UPSTREAM_ERROR, written and failed worksheets, retryable
            end
        end
    end
```

**Success:** 201 with the `experimentId`, status `filled` and a result for each worksheet.

**Failure:** An invalid body changes nothing and lists every field that needs attention. If ChemDiary fails midway, the response names the worksheets that were written and the ones that failed. Sending the same call again resumes safely, because the `externalRef` finds the existing experiment and each write replaces its worksheet.

## 3. Scenario 2: create the experiment first, fill it later

The client only has a reference at first. It creates an empty experiment, keeps the `experimentId`, and fills the experiment later.

```mermaid
sequenceDiagram
    participant C as API client
    participant A as REST API
    participant CD as ChemDiary

    C->>A: POST /v1/experiments (externalRef, template, no worksheets)
    A->>CD: Create experiment from the AutoLEAD template
    CD-->>A: experimentId
    A-->>C: 201 experimentId, status created

    Note over C,CD: Later, with the same experimentId
    C->>A: PATCH /v1/experiments/{experimentId} (worksheets)
    A->>A: Validate every worksheet sent
    A->>CD: Get the experiment
    alt Unknown experiment
        A-->>C: 404 NOT_FOUND
    else Already closed
        A-->>C: 409 EXPERIMENT_CLOSED, nothing changed
    else Open
        loop For each worksheet sent
            A->>CD: Write the worksheet
        end
        A-->>C: 200 status partial or filled, result per worksheet
    end
```

**Success:** The first call returns status `created`. The later PATCH returns `partial` if mandatory worksheets are still missing, or `filled` when every mandatory worksheet is written.

**Failure:** An unknown `experimentId` returns 404, a closed experiment returns 409, and an invalid body returns 422 with nothing changed. Worksheets not in the PATCH are left as they are. The same PATCH works on an experiment a person created in ChemDiary and left empty, using only its `experimentId` (spike 6).

## 4. Scenario 3: fill a worksheet chosen from the template's options

The client first asks which worksheets the template offers, then fills the one the user chose.

```mermaid
sequenceDiagram
    participant C as API client
    participant A as REST API
    participant CD as ChemDiary

    C->>A: GET /v1/templates/AutoLEAD
    A->>CD: Read the template's worksheets
    CD-->>A: Worksheets
    A-->>C: 200 worksheet options (key, name, type, mandatory)

    Note over C: The user picks a worksheet
    C->>A: PUT /v1/experiments/{experimentId}/worksheets/{worksheetKey}
    A->>A: Check the key is an option and validate the body
    alt Unknown key, unknown experiment or invalid body
        A-->>C: 404 or 422, nothing written
    else Experiment closed
        A-->>C: 409 EXPERIMENT_CLOSED, nothing changed
    else Valid
        A->>CD: Replace the worksheet content
        CD-->>A: Saved
        A-->>C: 200 result for the worksheet, status partial or filled
    end
```

**Success:** The worksheet is replaced and the response gives the experiment's new status.

**Failure:** A key that is not in the template's options returns 404. If ChemDiary fails, the response is 502 with `retryable` true and the same call can be sent again.

## 5. Scenario 4: close the experiment

```mermaid
sequenceDiagram
    participant C as API client
    participant A as REST API
    participant CD as ChemDiary

    C->>A: POST /v1/experiments/{experimentId}/close
    A->>CD: Get the experiment and its worksheets
    alt Unknown experiment
        A-->>C: 404 NOT_FOUND
    else Already closed
        A-->>C: 200 status closed (repeat is harmless)
    else Mandatory worksheets missing
        A-->>C: 409 INCOMPLETE, missing worksheets listed
    else Complete
        A->>CD: Close the experiment
        alt Closed
            CD-->>A: Closed
            A-->>C: 200 status closed
        else ChemDiary refused or failed
            CD--xA: Error
            A-->>C: 502 or 409 with the reason, nothing assumed closed
        end
    end
```

**Success:** 200 with status `closed`. A repeated close returns the same answer.

**Failure:** If mandatory worksheets are unfilled, the response lists exactly which ones, so the client can fill them and close again. What closing means in ChemDiary and what it requires is spike 10.

## 6. How the API reports success and failure

Every response has the same shape: a `status`, a `code` when something went wrong, and a `message` written for a business reader. The ChemDiary experiment itself is the record: a worksheet is either written or it is not.

| Outcome | HTTP status | `status` and `code` | What the client learns | Support sees |
| --- | --- | --- | --- | --- |
| Complete | 200 or 201 | created, partial, filled or closed | The experiment ID, the status and a result for each worksheet | Log line with the correlation ID |
| Rejected | 400 or 422 | rejected, VALIDATION_ERROR | Which worksheet and field need attention; nothing was written | Log line; trend of rejection reasons |
| Not allowed now | 404 or 409 | rejected, NOT_FOUND, EXPERIMENT_CLOSED, INCOMPLETE or IDEMPOTENCY_CONFLICT | Why the call cannot be done and what is missing | Log line |
| Partial or unavailable | 502 or 503 | partial, UPSTREAM_ERROR, `retryable` | Which worksheets were written and which failed; send the same call again | Error with correlation ID; alert on repeated failures |

**Business-readable messages (proposed wording)**

- Success: "Experiment created and 4 worksheets written."
- Rejected: "Nothing was written. Reaction Scheme: role is required in reactant 1."
- Failed midway: "Procedure written. Analytic could not be saved. Send the same call again."
- Close refused: "Not closed. These worksheets are not filled: Analytic, Conclusion."

**Principles**

1. A rejected call never changes ChemDiary.
2. Every message names the worksheet and the field.
3. A failure midway is reported with exactly what was written, so nothing is silently half-filled.
4. A repeated call is always safe.

## 7. Open decisions

| # | Decision | Options | Owner |
| --- | --- | --- | --- |
| 1 | How an update is applied to a worksheet | Replace the whole worksheet (proposed), or merge fields (spike 9) | Tech Lead |
| 2 | What a close does and requires | Depends on ChemDiary (spike 10) | Business, Tech Lead |
| 3 | Where the template's worksheet options come from | Read from ChemDiary, or configured in the API (spike 5) | Tech Lead |
| 4 | Behaviour on missing mandatory fields in a PATCH | Reject the whole call (proposed), or write what is valid | Tech Lead, business |
| 5 | Where the idempotency record is kept | A store on SCALe, or the `externalRef` in the experiment (spike 12) | Tech Lead |
| 6 | Whether edits are allowed after close | Refuse with 409 (proposed), or allow | Business |
| 7 | Whether the API may fill experiments a person created in ChemDiary | Yes, by identifier (proposed, spike 6), or only experiments it created | Business, Tech Lead |
