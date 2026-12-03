# Publish BODS Data

## When to use this

- A register, regulator or platform wants to publish beneficial ownership data as BODS
- You are mapping another data source (a register API, a bulk file, a commercial dataset) into BODS
- You need to collect declarations directly in a BODS-shaped form

## Workflow

```
Source data → Mapping → BODS statements → Validation → Publication
```

1. **Map each source record to the three record types** — entity, person and relationship — and give every record a stable `recordId`. Relationships name their `subject` and `interestedParty` by `recordId`.
2. **Carry lifecycle through `recordStatus`.** A changed record is published again with the same `recordId` and `recordStatus: "updated"`; an ended one with `recordStatus: "closed"`. Put `startDate` and `endDate` on interests where the source gives them.
3. **Say what the source does not know.** Use `unspecifiedRecord` / `unknownPerson` / `unknownEntity` and their reason codes rather than leaving a gap that reads as "no owner".
4. **Validate** before publishing (see [Validate BODS data](validate-bods-data.md)).
5. **Document any extensions** you add beyond the core schema, so consumers can read them — the [BODS registry](https://github.com/StephenAbbott/bods-registry/tree/main/extensions) has a template and validator.

## Tools and worked examples

| Starting point | Tool |
|---|---|
| UK Companies House PSC data (REST or streaming) | [bods-mapper](https://github.com/StephenAbbott/bods-mapper) |
| Declarations collected through a web form | [bods-forms](https://github.com/StephenAbbott/bods-forms) |
| OpenCorporates, Kyckr, BrightQuery, ICIJ Offshore Leaks | [bods-opencorporates](https://github.com/StephenAbbott/bods-opencorporates), [bods-kyckr](https://github.com/StephenAbbott/bods-kyckr), [bods-brightquery](https://github.com/StephenAbbott/bods-brightquery), [bods-icij-offshoreleaks](https://github.com/StephenAbbott/bods-icij-offshoreleaks) |
| A FollowTheMoney dataset | [bods-ftm](https://github.com/StephenAbbott/bods-ftm) (bidirectional) |
| Many national registers, keyed on the LEI | [OpenCheck](https://github.com/StephenAbbott/opencheck) — its per-source mappers and [monthly BODS series](https://github.com/StephenAbbott/opencheck/blob/main/docs/bods-series.md) are worked examples of change-only publication |

## Modelling questions others have hit

Implementers keep meeting the same questions. Several have proposals open on [openownership/data-standard](https://github.com/openownership/data-standard); they are not part of BODS v0.4 until merged and released.

- **Local entity-type wording** (e.g. "Private limited company") goes in `entityType.details`; `entityType.subtype` is a closed codelist — [#778](https://github.com/openownership/data-standard/pull/778)
- **Legal form** — a proposed `legalForm` field using ISO 20275 ELF codes — [#779](https://github.com/openownership/data-standard/pull/779)
- **Professional intermediaries** such as accountants, lawyers and company service providers — [#781](https://github.com/openownership/data-standard/pull/781)
- **Publishing an in-house format alongside BODS** — [#782](https://github.com/openownership/data-standard/pull/782)
- **Reusing BODS codelists without publishing BODS** — [#791](https://github.com/openownership/data-standard/issues/791)
- **Assets** such as concessions, land or vessels — [#752](https://github.com/openownership/data-standard/issues/752)

The [BODS registry learnings](https://github.com/StephenAbbott/bods-registry/tree/main/learnings) record more, each with the evidence behind it.

## See also

- [Validate BODS data](validate-bods-data.md)
- [Example dataset](../EXAMPLES/README.md)
