# AI AutoLEAD – ChemDiary REST API: Technical Overview (Draft)

Draft of 30 Nov 2026, spike list updated 1 Dec 2026.

This overview describes a simple REST API that lets any client create an experiment in ChemDiary from the AutoLEAD template, fill its worksheets, and close it. The API does not depend on how its client works. It owns three things: a clean REST contract, a mapping from that contract to ChemDiary fields (see the [Field Mapping Matrix](FIELD_MAPPING_MATRIX.md)), and the calls to the ChemDiary API. Behaviour that depends on the ChemDiary API is marked as a spike in section 7.

## 1. Purpose, scope and principles

**The four operations (Phase 1)**

1. **Create an experiment and fill all worksheets in one call.**
2. **Create an experiment first, then fill it later** using the unique identifier (`experimentId`) returned on create.
3. **Fill or update a worksheet** chosen from the worksheet options of the template.
4. **Close the experiment.**

**Principles**

- **Scope:** ChemDiary only. Python FastAPI in its own container (`autolead-chemdiary-api`) on SCALe, built from the shared AutoLEAD middleware template. Authentication is a simple API key.
- **Resource-oriented and small:** one resource (experiment), one sub-resource (worksheet), one read-only resource (template).
- **Same body everywhere:** the `worksheets` object is identical in create and in update, so a client learns one shape.
- **Validate everything first, then write:** a rejected call writes nothing.
- **Safe to repeat:** every write carries an Idempotency-Key, and create also carries a client `externalRef`.
- **Clear results:** every response says what was written and what was not, in words a business user can read.
- **Works on any experiment of the template:** including one a person created in ChemDiary and left empty. The API only needs its identifier, and `externalRef` is optional there.
- **Easy to extend:** a new worksheet means one model, one mapping entry and one registry line, with no new endpoint.

## 2. Endpoint structure

Version in the path (`/v1`), bumped when the template changes in a way the contract cannot absorb.

| Method and path | Purpose | Operation |
| --- | --- | --- |
| GET /v1/templates/{templateKey} | The template's worksheet options: key, name, type, mandatory | 3 |
| POST /v1/experiments | Create from the template. With `worksheets` it fills them in the same call; without it creates an empty experiment | 1 and 2 |
| GET /v1/experiments/{experimentId} | State: status, whether each worksheet is filled or unfilled, link to ChemDiary | all |
| PATCH /v1/experiments/{experimentId} | Fill or update several worksheets; only the worksheets sent change | 2 and 3 |
| PUT /v1/experiments/{experimentId}/worksheets/{worksheetKey} | Replace one worksheet | 3 |
| POST /v1/experiments/{experimentId}/close | Close the experiment | 4 |
| GET /health | Liveness for the container platform | n/a |

`close` is an action, not a field update, because it has preconditions and side effects in ChemDiary. It is the one deliberate departure from pure resource style.

**Worksheet keys** (starting set, from the template): `reactionScheme`, `procedure`, `placeholderProcedure`, `analytic`, `samples`, `containers`, `conclusion`. Field names are in the Field Mapping Matrix.

**Headers on every call**

| Header | Purpose |
| --- | --- |
| X-API-Key | API key, stored as a SCALe secret |
| Idempotency-Key | One per write, so a repeat returns the stored result |
| X-Correlation-Id | Same ID in every log line for a request |
| Content-Type: application/json | Plain JSON |

**Experiment status** (derived, not stored)

| Status | Meaning |
| --- | --- |
| created | The experiment exists and no worksheet is filled. This includes an experiment a person created in ChemDiary and left empty |
| partial | Some worksheets are written, but not every mandatory one |
| filled | Every mandatory worksheet is written; it can be closed |
| closed | Closed in ChemDiary; further writes are refused with 409 |

## 3. How the API talks to ChemDiary

The API is four layers. Only the last one knows ChemDiary.

```
app/
  main.py          FastAPI app, router registration, error handlers
  api/             Routers: experiments, templates, health. No logic.
  models/          Pydantic request and response models, one file per worksheet
  services/        Use cases: create_experiment, fill_worksheets, close_experiment
  worksheets/      Registry: worksheet key -> model + mapper (built from the matrix)
  chemdiary/       ChemDiaryClient (httpx), retries, error translation
  core/            Config from environment, API key check, idempotency, logging
tests/             Unit, contract (OpenAPI), and a mock ChemDiary
```

The service layer talks to ChemDiary only through six methods. Their ChemDiary calls are what the spikes find out.

| ChemDiaryClient method | Used by | Spike |
| --- | --- | --- |
| create_experiment(template, externalRef) | POST /experiments | 3 |
| find_by_external_ref(externalRef) | POST /experiments (idempotency) | 12 |
| get_experiment(experimentId) (including which worksheets are filled) | GET experiment; PATCH, PUT and close checks | 4 and 6 |
| list_template_worksheets(templateKey) | GET /templates | 5 |
| write_worksheet(experimentId, key, data) | POST, PATCH, PUT | 7 and 9 |
| close_experiment(experimentId) | POST close | 10 |

**What each operation does**

| Operation | Steps |
| --- | --- |
| Create and fill in one call | Validate the whole body; look up `externalRef`; create; write each worksheet; return per-worksheet results |
| Create empty | Validate; look up `externalRef`; create; return `experimentId` with status created |
| Fill later (PATCH) | Validate; get the experiment (exists, not closed); write each worksheet sent |
| Fill one worksheet (PUT) | Validate the key and body; get the experiment; write that worksheet |
| Close | Get the experiment; check mandatory worksheets are filled; close |

## 4. Examples

Illustrative only. Field names follow the matrix; values are placeholders.

**1. Create and fill in one call:** POST /v1/experiments

```json
{
  "externalRef": "run-0001",
  "template": "AutoLEAD",
  "worksheets": {
    "reactionScheme": {
      "reactants": [
        { "rxnId": "<id>", "reactant": "<name>", "role": "<value>", "materialId": "<id>", "equivalents": 1.0,
          "sampleMass": { "value": 0.0, "unit": "<unit>" } }
      ],
      "products": [ { "rxnId": "<id>", "productId": "<id>", "product": "<name>" } ]
    },
    "procedure": { "content": "<procedure text>" },
    "analytic": { "productFound": true, "chromatogram": "<file reference, to confirm>" },
    "conclusion": { "content": "<text>" }
  }
}
```

```json
{
  "experimentId": "<ChemDiary identifier>",
  "status": "filled",
  "message": "Experiment created and 4 worksheets written.",
  "worksheets": {
    "reactionScheme": { "result": "written" },
    "procedure": { "result": "written" },
    "analytic": { "result": "written" },
    "conclusion": { "result": "written" }
  }
}
```

**2. Create now, fill later:** POST /v1/experiments with no `worksheets`

```json
{ "externalRef": "run-0002", "template": "AutoLEAD" }
```

```json
{ "experimentId": "<ChemDiary identifier>", "status": "created", "message": "Experiment created. No worksheets written yet." }
```

Later: PATCH /v1/experiments/{experimentId}

```json
{ "worksheets": { "procedure": { "content": "<procedure text>" } } }
```

**3. Fill one worksheet from the template options**

First GET /v1/templates/AutoLEAD:

```json
{
  "templateKey": "AutoLEAD",
  "worksheets": [
    { "key": "reactionScheme", "name": "Reaction Scheme", "type": "tables", "mandatory": "?" },
    { "key": "procedure", "name": "Procedure", "type": "text", "mandatory": "?" },
    { "key": "analytic", "name": "Analytic", "type": "text+file", "mandatory": "?" }
  ]
}
```

Then PUT /v1/experiments/{experimentId}/worksheets/procedure:

```json
{ "content": "<procedure text>" }
```

**4. Close:** POST /v1/experiments/{experimentId}/close

```json
{ "experimentId": "<ChemDiary identifier>", "status": "closed", "message": "Experiment closed." }
```

**Rejected call, 422 (nothing written):**

```json
{
  "status": "rejected",
  "code": "VALIDATION_ERROR",
  "message": "Nothing was written. 1 field needs attention.",
  "errors": [
    { "worksheet": "reactionScheme", "path": "reactants[0].role", "code": "MISSING_MANDATORY", "message": "role is required" }
  ]
}
```

**ChemDiary failed midway, 502:**

```json
{
  "experimentId": "<ChemDiary identifier>",
  "status": "partial",
  "code": "UPSTREAM_ERROR",
  "retryable": true,
  "message": "Procedure written. Analytic could not be saved. Send the same call again.",
  "worksheets": {
    "procedure": { "result": "written" },
    "analytic": { "result": "failed", "retryable": true }
  }
}
```

**Close refused, 409:**

```json
{
  "status": "rejected",
  "code": "INCOMPLETE",
  "message": "Not closed. These worksheets are not filled: analytic, conclusion.",
  "missing": ["analytic", "conclusion"]
}
```

## 5. Status codes and error shape

One error shape everywhere: `status`, `code`, a business-readable `message`, a list of `errors` with the worksheet and field path, and `retryable` where it applies.

| Status | Code | When |
| --- | --- | --- |
| 200 / 201 | none | Written (201 for a new experiment) |
| 400 / 422 | VALIDATION_ERROR | Bad JSON, or a missing or invalid field; nothing written |
| 401 / 403 | UNAUTHORIZED | Missing or wrong API key |
| 404 | NOT_FOUND | Unknown experiment, template or worksheet key |
| 409 | EXPERIMENT_CLOSED | Write to a closed experiment |
| 409 | INCOMPLETE | Close refused because mandatory worksheets are unfilled |
| 409 | IDEMPOTENCY_CONFLICT | Same Idempotency-Key with a different body |
| 502 / 503 | UPSTREAM_ERROR | ChemDiary failed or is unreachable; `retryable` tells the client to resend the same call |

Closing an already closed experiment returns 200 with the same result, so a repeated close is harmless.

## 6. REST best practices applied

1. **Resource-oriented URLs:** plural nouns, no verbs (except the one `close` action), version in the path.
2. **Right method:** POST creates, GET reads, PATCH changes part, PUT replaces one worksheet. GET never changes anything.
3. **One body shape:** `worksheets` is the same in create and PATCH, and a worksheet is the same in PATCH and PUT.
4. **Idempotency:** the Idempotency-Key stores the key, a payload hash and the result. The same key with a different body returns 409.
5. **Strict validation with Pydantic:** reject unknown fields, check mandatory fields and allowed values, and validate the whole call before the first ChemDiary write.
6. **Stable API names:** camelCase field names that do not change when a template column is relabelled; the mapping layer translates.
7. **Meaningful status codes** and one error shape with a machine-readable `code`, a field path and a plain-language `message`.
8. **OpenAPI as the contract:** FastAPI generates it from the models; review it with the client team and run contract tests in CI.
9. **API key handling:** `X-API-Key` over TLS only, read from a SCALe secret, compared in constant time, never logged, with rotation.
10. **Typed values:** ISO 8601 dates, quantities as `{ value, unit }`, IDs as strings.
11. **Resilient upstream calls:** short timeouts and bounded retries with backoff to ChemDiary, then a clear 502 or 503.
12. **Observability:** structured logs with the correlation ID, endpoint and outcome; never log payload values or the key.
13. **Stateless container,** configuration from environment variables, as for the other AutoLEAD APIs built from the same template.
14. **Compatible changes only within a version;** a worksheet added through the registry is a compatible change.
15. **Test doubles:** a mock ChemDiary for unit and contract tests, so the API is tested without the real system.

## 7. Spikes for Phase 1

All spikes that decide the design, in the order to start them. Spikes 0 to 3 start first and run in parallel where they do not depend on each other. An experiment with no worksheet filled is a normal case: it may have been created through the API or by a person in ChemDiary, so spikes 4 and 6 check how to recognise and fill it.

| # | Spike | Question to answer | Output | Depends on |
| --- | --- | --- | --- | --- |
| 0 | Access (prerequisite) | Do we have the ChemDiary dev environment, API documentation, repo access and the SCALe non-prod namespace? | Everything the other spikes need | None |
| 1 | Authentication and permissions | How does the service authenticate to ChemDiary (service account, token lifetime)? Can the service account read and write experiments created by other users? How is the client's API key issued, stored on SCALe and rotated? | Auth design and permission model | 0 |
| 2 | Pipeline and deployment skeleton | Can a hello-world container build on the internal runners, use the internal package mirror and base images, push to the registry and run on SCALe non-prod, reachable by a client? | Working pipeline and network path | 0 |
| 3 | Create an experiment | Can ChemDiary create an experiment from the AutoLEAD template with no content, and with content? What does the template pre-fill? What is the unique identifier, and can a reference be set? | Create call sequence | 0, 1 |
| 4 | Read state and detect "unfilled" | What does an empty experiment look like (template default text, placeholders such as "[add found/not found]")? How do we tell, per worksheet, whether it is unfilled or filled? | Rule for deriving created, partial and filled | 3 |
| 5 | Template worksheet options | Can we list the template's worksheets, with type and mandatory flag, from ChemDiary, or must they be configured? | Source of the options | 3 |
| 6 | Adopt an existing experiment | Can the API fill, update and close an experiment a person created in ChemDiary, using only its identifier? Is the template and its version checked? | Rules for experiments not created by the API | 1, 3 |
| 7 | Write each worksheet type | How are the reaction scheme tables, rich-text worksheets, the Analytic variable and chromatogram file, and the Samples and Container tables written into an empty experiment? Which text format is accepted? | Call sequence per worksheet; gaps | 3, 4 |
| 8 | Template behaviour | Do API writes trigger the template automations (for example Samples and Container tables from the structure)? Which fields are calculated or read-only? | Final field and endpoint list | 7 |
| 9 | Update semantics | Does writing a worksheet again replace it or merge into it? What happens if a person edits the same experiment at the same time? | PUT and PATCH rules | 7 |
| 10 | Close an experiment | What does closing mean in ChemDiary? What does it require, and can it be done through the API? Can an experiment with nothing filled be closed, or is that refused? Can it be undone? | Close call sequence and preconditions | 3, 4 |
| 11 | Validation and limits | What does ChemDiary enforce (mandatory fields, allowed values, units)? What are its error formats, rate limits, payload sizes and timeouts? | Mandatory flags for the matrix; error mapping; limits | 7 |
| 12 | Idempotency and state | Is there a persistent store on SCALe? Can the client's `externalRef` be kept in the experiment and looked up? What replaces it for an adopted experiment (the Idempotency-Key alone)? | Idempotency design | 3 |
| 13 | Client contract check | Does the API's contract suit its first client: header and key handling, timeouts, response sizes, the need for a synchronous reply? | Agreed contract | 3 |

Start spikes 0, 1, 2 and 3 first. Spikes 4, 5 and 6 follow spike 3; run spike 6 as soon as spikes 1 and 3 are done, because it can change the design. Spike 7 follows spikes 3 and 4; spikes 8, 9 and 11 follow spike 7; spike 10 follows spikes 3 and 4. Spikes 12 and 13 can run alongside.
