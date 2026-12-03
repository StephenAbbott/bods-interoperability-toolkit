# Analyse Ownership Networks

## When to use this

- Investigations into corporate structures
- Risk detection across ownership chains
- Tracing ultimate beneficial owners through layered entities
- Seeing how ownership changed over time

## Workflow

```
BODS statements → Graph representation → Graph queries
```

Each entity and person record becomes a node, and each relationship record becomes an edge carrying its interests: type, share, `directOrIndirect`, `beneficialOwnershipOrControl` and dates. Relationships name their `subject` and `interestedParty` by `recordId`, so build the graph on `recordId` and keep the latest statement of each record (or every statement, if you want history).

## Example questions

- Who ultimately controls a given entity?
- What are the indirect ownership chains between a person and an entity?
- Are there circular ownership structures?
- Which entities share beneficial owners?
- Where do ownership chains cross jurisdictions?
- Who owned this company on a given date, and when did that change?

## Tools

- **Neo4j** — [bods-neo4j](https://github.com/StephenAbbott/bods-neo4j): property graph with Cypher queries, UBO detection and circular ownership analysis
- **FollowTheMoney** — [bods-ftm](https://github.com/StephenAbbott/bods-ftm): entity-centric graph used by OCCRP / OpenSanctions
- **RDF stores** — the [BODS RDF vocabulary](https://vocab.openownership.org/) for SPARQL queries; [bodsriskdetection](https://github.com/openownership/bodsriskdetection) shows risk patterns
- **GQL on BigQuery** — [bods-gql](https://github.com/StephenAbbott/bods-gql)
- **Notebooks** — [bods-analysis](https://github.com/StephenAbbott/bods-analysis) and [bodsanalysis](https://github.com/openownership/bodsanalysis)

## Things to be careful with

- **`share` on an indirect relationship has two readings** — the share the interested party holds in the intermediary, or its integrated share in the subject — and registers use both ([data-standard#785](https://github.com/openownership/data-standard/issues/785)).
- **Consolidation is not ownership.** GLEIF Level 2 parents are accounting consolidation; don't add their links to shareholdings as if they were percentages.
- **Absence is not a finding.** A company with no owner in the data may be exempt, may have withheld it, or the source may not publish owners at all. Read the unspecified-record reasons.

## Worked examples

- [OpenCheck](https://opencheck.world/) — lookups across 81 sources, with integrated ownership along each path computed per source
- [BODS timeline](https://github.com/StephenAbbott/bods-timeline) — ownership history reconstructed from Companies House PSC filings
- [bods-analysis](https://github.com/StephenAbbott/bods-analysis) — the OECD-UNSD MEIP register, the UK PSC register and Estonia's register compared

## See also

- [Convert BODS data](convert-bods-data.md) — to get your BODS into a graph in the first place
- [Integrate with external systems](integrate-with-external-systems.md)
