# Convert BODS Data

## When to use this

- To integrate BODS with systems that don't speak BODS JSON natively
- To enable analysis that isn't practical on raw BODS statements (graph traversal, sanctions matching, SQL analytics)

## Conversion paths

| Target | Use for | Tool |
|---|---|---|
| **Neo4j** | Graph traversal, ownership chain queries, control path analysis | [bods-neo4j](https://github.com/StephenAbbott/bods-neo4j) |
| **FollowTheMoney** | Sanctions and PEP linking, OpenSanctions / OpenAleph integration | [bods-ftm](https://github.com/StephenAbbott/bods-ftm) |
| **GQL / BigQuery** | Large-scale SQL and graph analytics | [bods-gql](https://github.com/StephenAbbott/bods-gql) |
| **Tabular (CSV / SQLite / PostgreSQL / Parquet)** | Spreadsheet analysis, Pandas, downstream ETL | [bodsdata](https://github.com/openownership/bodsdata) |
| **RDF / linked data** | Knowledge graphs, SPARQL, semantic linking, wallet attestations | [BODS RDF vocabulary](https://vocab.openownership.org/) · [bodsld](https://github.com/openownership/bodsld) |
| **XML** | Legacy registry exchange formats | [bods-xml](https://github.com/StephenAbbott/bods-xml) |
| **Lance** | Columnar storage for ML and vector workloads | [bods-lance](https://github.com/StephenAbbott/bods-lance) |
| **Google AML AI** | AML model input tables | [bods-aml-ai](https://github.com/StephenAbbott/bods-aml-ai) |

[OpenCheck](https://github.com/StephenAbbott/opencheck) exports any lookup in most of these formats at once (plus Senzing entity records and BODS RDF as TriG), with a `LICENSES.md` naming every contributing source.

## Watch out for

- **Annotations are easily lost.** Many target formats have nowhere obvious to put BODS annotations, and exporters often drop them ([BODS registry learning](https://github.com/StephenAbbott/bods-registry/blob/main/learnings/2026-11-10-annotations-dropped-by-exporters.md)).
- **Meaning can shift on the way back.** Formats that reuse BODS codes outside BODS JSON can change what a code means ([learning](https://github.com/StephenAbbott/bods-registry/blob/main/learnings/2026-12-03-bods-aligned-vocabularies-change-meaning-in-transit.md); [data-standard#791](https://github.com/openownership/data-standard/issues/791)).
- **Keep provenance.** Carry each statement's `source` and licence into the target system.

## Outcome

BODS transformed into the operational format your target system expects, while preserving the underlying provenance and record structure.

## See also

- [Choose your tool](../DECISION-TREES/choose-your-tool.md)
- [Analyse ownership networks](analyse-ownership-networks.md)
