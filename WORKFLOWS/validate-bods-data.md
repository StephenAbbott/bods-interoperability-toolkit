# Validate BODS Data

## When to use this

- Before publishing data
- Before converting BODS into another format
- When debugging data issues reported by downstream consumers

## Steps

1. Run a BODS validator against your dataset:
   - [bods-validator](https://github.com/StephenAbbott/bods-validator) — validate and visualise in the browser
   - [lib-cove-bods](https://github.com/openownership/lib-cove-bods) — Open Ownership's library; `pip install libcovebods`, then `libcovebods jsv data.json` for schema errors and `libcovebods af data.json` for fields the schema does not define
   - For an adapter you are building, test against [bods-fixtures](https://github.com/StephenAbbott/bods-fixtures) with [pytest-bods-fixtures](https://github.com/StephenAbbott/pytest-bods-fixtures)
2. Review reported schema and content errors
3. Fix structural issues and revalidate until the dataset is clean

## Common issues

- **Dangling references** — a relationship's `subject` or `interestedParty` names a `recordId` that no statement in the dataset carries
- **v0.3 shapes under a v0.4 label**, for example:
  - `describedByEntityStatement` / `describedByPersonStatement` wrappers instead of a plain `recordId`
  - `incorporatedInJurisdiction` instead of `jurisdiction`
  - `statementType` instead of `recordType`
  - interest type codes written the v0.3 way (`voting-rights` rather than `votingRights`)
  - an address `country` given as a bare string rather than a `{name, code}` object
- **Missing v0.4 required fields** — `declarationSubject`, `recordId`, `recordType`, `recordStatus`, `recordDetails.isComponent`, `publicationDetails`
- **Closed codelists** — `entityType.subtype` and the `names[].type` values are closed; local wording belongs in `details` fields
- **Undocumented extension fields** — fields the schema does not define are allowed but should be documented (see the [BODS registry](https://github.com/StephenAbbott/bods-registry/tree/main/extensions))
- **`statementId` equal to `recordId`** — valid, but it hides consumers that join on the wrong id (see [data-standard#776](https://github.com/openownership/data-standard/issues/776))

## Output

A clean, valid BODS dataset ready for publication, conversion or analysis.

## See also

- [Publish BODS data](publish-bods-data.md)
- [Convert BODS data](convert-bods-data.md)
- [BODS changelog (v0.3 → v0.4)](https://standard.openownership.org/en/0.4.0/standard/changelog.html)
