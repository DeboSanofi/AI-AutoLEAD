# AI AutoLEAD – ChemDiary Field Mapping Matrix (Draft)

Draft of 30 Nov 2026, spike references updated 1 Dec 2026.

This matrix maps every worksheet field the REST API accepts to the ChemDiary template field it fills. It is the single source for the API's field names, types and mandatory flags, and the API's mapping layer is built from it. Names and types are proposals; mandatory flags and allowed values stay "?" until the ChemDiary data model is available.

## 1. Conventions

- **API field names** are camelCase and independent of ChemDiary's column labels, so relabelling a template column does not change the API.
- **"?"** means to confirm from the ChemDiary data model.
- **Type** is a proposal: string, number, boolean, quantity (`{ "value": 0, "unit": "<unit>" }`), enum, text (rich text) or file.
- **Fill** is whether the field is mandatory when its worksheet is sent. **Close** is whether it must be filled before the experiment can be closed.
- **Calculated?** means ChemDiary may derive the value from the structure. If confirmed, the API will not accept that field.
- Every row starts at status To do.
- Scope is ChemDiary only. The consumer of the API is any client; this matrix does not depend on how the client works.

## 2. Experiment-level fields

| API field | Used in | Type | Notes |
| --- | --- | --- | --- |
| externalRef | Create request | string | The client's own unique reference. Makes create idempotent and lets the client find its experiment. Stored in the ChemDiary experiment if possible (spike 12). Optional when the client fills an experiment a person created in ChemDiary. |
| template | Create request | string | Template key, for example "AutoLEAD". |
| experimentId | Create response, URL path | string | ChemDiary's unique identifier of the experiment, returned on create. |
| status | Responses | enum | created, partial, filled or closed. Derived from the worksheets (see the Technical Overview). |
| worksheets | Create and PATCH body | object | One entry per worksheet key from section 3. |
| closing details | Close request | ? | None expected. Confirm what ChemDiary needs to close an experiment (spike 10). |

## 3. Worksheets

The starting set below comes from the AutoLEAD template. The API reads the live list of worksheet options from the template (`GET /v1/templates/{templateKey}`), so a worksheet added to the template can be offered without a new release, provided a mapping exists for it.

| # | Worksheet key | Template block | Type | Notes |
| --- | --- | --- | --- | --- |
| 1 | reactionScheme | Reaction Scheme | Reactants and Products tables | Structure sketcher plus two tables |
| 2 | procedure | Procedure | Rich text | Empty in the template |
| 3 | placeholderProcedure | Placeholder worksheet procedure | Rich text | Confirm whether it is used |
| 4 | analytic | Analytic | Text with a variable, plus a file | "[add found/not found]" and the chromatogram |
| 5 | samples | Samples Table | Table | May be filled automatically from the structure |
| 6 | containers | Container table | Table | May be filled automatically |
| 7 | conclusion | Conclusion | Rich text | |

"Refresh analytical results" is an information block with a button, not a worksheet the API fills. It belongs to project Phase 2.

## 4. Field mapping per worksheet

**reactionScheme.reactants[]** (template Reactants table, 24 columns)

| API field | ChemDiary field | Type | Fill | Close | Notes |
| --- | --- | --- | --- | --- | --- |
| rxnId | Rxn ID | string | ? | ? | Key shared with products and samples |
| reactant | Reactant | string | ? | ? | |
| role | Role | enum | ? | ? | Dropdown values to confirm |
| limiting | Limit? | boolean | ? | ? | |
| barcode | Barcode | string | ? | ? | |
| location | Location | string | ? | ? | |
| reference | Reference | string | ? | ? | |
| materialId | Material ID | string | ? | ? | Building block identifier |
| molecularFormula | MF | string | ? | ? | Calculated? |
| formulaMass | FM | number | ? | ? | Calculated? |
| exactMass | EM | number | ? | ? | Calculated? |
| molecularWeight | MW | number | ? | ? | Calculated? |
| equivalents | Eq | number | ? | ? | |
| sampleMass | Sample Mass | quantity | ? | ? | |
| moles | Moles | quantity | ? | ? | |
| molarity | Molarity | quantity | ? | ? | |
| volume | Vol | quantity | ? | ? | |
| density | d | number | ? | ? | |
| casNumber | CAS Number | string | ? | ? | May need another source |
| mfcd | MFCD | string | ? | ? | May need another source |
| structuralComment | Structural Comment | string | ? | ? | |
| iupacName | IUPAC Name | string | ? | ? | May need another source |
| weightPercent | % Wt | number | ? | ? | |
| comment | Comment | string | ? | ? | |

**reactionScheme.products[]** (template Products table, 17 columns)

| API field | ChemDiary field | Type | Fill | Close | Notes |
| --- | --- | --- | --- | --- | --- |
| rxnId | Rxn ID | string | ? | ? | |
| productId | Product ID | string | ? | ? | |
| product | Product | string | ? | ? | |
| molecularFormula | MF | string | ? | ? | Calculated? |
| formulaMass | FM | number | ? | ? | Calculated? |
| exactMass | EM | number | ? | ? | Calculated? |
| actualMass | Actual Mass | quantity | ? | ? | |
| purity | Purity | number (percent) | ? | ? | Analytics result; project Phase 2 |
| yield | Yield | number (percent) | ? | ? | Calculated? |
| structuralComment | Structural Comment | string | ? | ? | |
| theoreticalMass | Theo Mass | quantity | ? | ? | Calculated? |
| theoreticalMoles | Theo Mol | quantity | ? | ? | Calculated? |
| actualMoles | Actual Mol | quantity | ? | ? | |
| iupacName | IUPAC Name | string | ? | ? | |
| casNumber | CAS | string | ? | ? | |
| biomolecule1Id | Biomolecule 1 ID | string | ? | ? | |
| biomolecule2Id | Biomolecule 2 ID | string | ? | ? | |

**procedure, placeholderProcedure, conclusion**

| API field | ChemDiary field | Type | Fill | Close | Notes |
| --- | --- | --- | --- | --- | --- |
| procedure.content | Procedure text | text | ? | ? | Rich text or plain? Free text, or fixed text with variables? |
| placeholderProcedure.content | Worksheet text | text | ? | ? | Confirm it is needed |
| conclusion.content | Conclusion text | text | ? | ? | |

**analytic**

| API field | ChemDiary field | Type | Fill | Close | Notes |
| --- | --- | --- | --- | --- | --- |
| analytic.productFound | "[add found/not found]" | boolean | ? | ? | Fills the variable in the fixed HPLC text |
| analytic.chromatogram | Chromatogram attachment | file | ? | ? | Reference or upload; depends on spike 7 |

**samples.rows[]** (template Samples Table, 17 columns; may be auto-filled)

| API field | ChemDiary field | Type | Fill | Close | Notes |
| --- | --- | --- | --- | --- | --- |
| id | ID | string | ? | ? | |
| rxnId | Rxn ID | string | ? | ? | |
| chemicalName | Chemical Name | string | ? | ? | |
| structuralComment | Structural comment | string | ? | ? | |
| corporateId | Corporate ID | string | ? | ? | Linked to compound registration |
| corporateIdStatus | Corporate ID status | enum | ? | ? | |
| amount | Amount | quantity | ? | ? | |
| purity | Purity | number (percent) | ? | ? | |
| batchComment | Batch Comment | string | ? | ? | |
| molecularFormula | MF | string | ? | ? | Calculated? |
| formulaMass | FM | number | ? | ? | Calculated? |
| status | Status | enum | ? | ? | |
| materialId | Material ID | string | ? | ? | |
| site | Site | string | ? | ? | Possibly constant per lab |
| projectCode | Project Code | string | ? | ? | Possibly constant per project |
| originCode | Origin Code | string | ? | ? | |
| department | Department | string | ? | ? | |

**containers.rows[]** (template Container table, 12 columns; may be auto-filled)

| API field | ChemDiary field | Type | Fill | Close | Notes |
| --- | --- | --- | --- | --- | --- |
| sampleId | Sample ID (link) | string | ? | ? | Links to the Samples Table |
| containerType | Container Type | enum | ? | ? | |
| containerBarcode | Container Barcode | string | ? | ? | |
| concentration | Concentration | quantity | ? | ? | |
| amount | Amount | quantity | ? | ? | |
| solventBuffer | Solvent/Buffer | string | ? | ? | |
| projectCode | Project Code | string | ? | ? | |
| idg1 | IDG 1 | string | ? | ? | Meaning to confirm |
| idg2 | IDG2 | string | ? | ? | Meaning to confirm |
| idg3 | IDG3 | string | ? | ? | Meaning to confirm |
| idg4 | IDG4 | string | ? | ? | Meaning to confirm |
| containerId | Container ID | string | ? | ? | |

## 5. Open questions and inputs needed

| # | Question or input | From | Needed for | Spike |
| --- | --- | --- | --- | --- |
| 1 | Data model: field IDs, mandatory flags, dropdown values, validation rules | Business, ChemDiary vendor | Fill and Close columns | 11 |
| 2 | Which fields does ChemDiary calculate from the structure? | ChemDiary vendor | Payload size | 8 |
| 3 | Do API writes trigger the template automations (Samples and Container tables)? | ChemDiary vendor | Whether samples and containers need endpoints | 8 |
| 4 | Does writing a worksheet replace it or merge into it? | ChemDiary vendor | PUT and PATCH semantics | 9 |
| 5 | What does closing mean in ChemDiary, what does it need, and can it be undone? Can an empty experiment be closed? | Business, ChemDiary vendor | Close endpoint and the Close column | 10 |
| 6 | Rich text format (HTML or plain) for Procedure and Conclusion | ChemDiary vendor | text fields | 7 |
| 7 | How is the chromatogram attached? | ChemDiary vendor | analytic.chromatogram | 7 |
| 8 | Can the template's worksheet options be read from ChemDiary? | ChemDiary vendor | Template options endpoint | 5 |
| 9 | How do we tell an unfilled worksheet from a filled one, given template default text and placeholders? | ChemDiary vendor | Experiment status and per-worksheet state | 4 |
| 10 | Can the API fill an experiment a person created in ChemDiary and left empty, and which template version does it need? | ChemDiary vendor | Fill by identifier alone | 6 |
| 11 | Where do CAS, MFCD and IUPAC names come from if the client does not hold them? | Business | Reactants fields | n/a |
| 12 | Meaning and source of Corporate ID, Corporate ID status, Site, Project Code, Origin Code, Department, IDG 1 to 4 | Business | Samples and Container fields | n/a |
| 13 | Where does work-up text go, and is the placeholder worksheet used? | Business | Worksheet list | n/a |
| 14 | One completed experiment per worksheet with real values | Business | Test cases | n/a |
