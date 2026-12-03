# Examples

## `minimal-bods-dataset.json`

A minimal BODS v0.4 dataset showing all three record types. It validates against the v0.4 schema with no errors (checked with `libcovebods jsv` and `libcovebods af`).

- **Entity record** — Acme Holdings Ltd, a UK registered company
- **Person record** — Jane Smith, a known person with UK nationality
- **Relationship record** — Jane Smith holds a 75% shareholding and 75% of the voting rights in Acme Holdings Ltd

Use this as a starting point for:

- Testing validators
- Prototyping conversions (Neo4j, FTM, RDF, tabular)
- Understanding the v0.4 record structure

For a fuller set of test cases, use [bods-fixtures](https://github.com/StephenAbbott/bods-fixtures). For real data, see the [OpenCheck datasets](https://github.com/StephenAbbott/opencheck/blob/main/docs/datasets.md).

## Notes on v0.4

- Every statement has a `recordType` (`entity`, `person` or `relationship`) and a `recordDetails` object whose shape follows it.
- A relationship names its `subject` and `interestedParty` by their **`recordId`**, as plain strings. The v0.3 `describedByEntityStatement` / `describedByPersonStatement` wrappers are gone.
- `recordId` and `recordStatus` track a record's lifecycle across immutable statements. To update a record, publish a new statement (new `statementId`) with the same `recordId` and `recordStatus: "updated"`; to end it, `"closed"`.
- `declarationSubject` is the `recordId` of the entity the ownership network is about, on every statement in that network.
- `publicationDetails` (publication date, BODS version, publisher) is required on every statement.
- An entity's country is `jurisdiction` (v0.3 used `incorporatedInJurisdiction`), and an address's `country` is a `{name, code}` object.
- `source.type` is an array of codes (e.g. `["officialRegister"]`).
- Interest type codes are camelCase (`votingRights`), not hyphenated (`voting-rights` was v0.3).
- `entityType.subtype` is a closed codelist. A register's own wording ("Private limited company") goes in `entityType.details`.
