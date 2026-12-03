# BODS Interoperability Toolkit

**Practical tools and workflows for publishing, validating, transforming and using Beneficial Ownership Data Standard (BODS) v0.4 data across real-world systems.**

This repository brings together tools, mappings, datasets and implementation patterns that make BODS data usable in:

- Registry systems
- Procurement and anti-corruption workflows
- AML / compliance and customer due diligence pipelines
- Investigative and OSINT analysis
- Graph and linked data environments
- Digital identity and business wallets

*Last reviewed: 3 December 2026.*

---

## 🚀 Start here

What do you want to do?

- [Publish BODS data from a register or form](WORKFLOWS/publish-bods-data.md)
- [Validate BODS data](WORKFLOWS/validate-bods-data.md)
- [Convert BODS into usable formats](WORKFLOWS/convert-bods-data.md)
- [Analyse ownership networks](WORKFLOWS/analyse-ownership-networks.md)
- [Integrate BODS into an existing system](WORKFLOWS/integrate-with-external-systems.md)
- [See BODS interoperability in action](https://opencheck.world/) — paste an LEI or a company name into **OpenCheck** to fan out across 81 national and international corporate data sources, mapped into BODS v0.4 with deterministic risk signals.

Not sure which tool fits? See the [tool decision tree](DECISION-TREES/choose-your-tool.md). Want worked examples? See the [use cases](USE_CASES/README.md).

---

## 🧭 Choose your workflow

| If you want to… | Go here |
|----------------|--------|
| Produce BODS from a register, a form or another data model | [WORKFLOWS/publish-bods-data.md](WORKFLOWS/publish-bods-data.md) |
| Validate BODS data | [WORKFLOWS/validate-bods-data.md](WORKFLOWS/validate-bods-data.md) |
| Convert BODS into other formats | [WORKFLOWS/convert-bods-data.md](WORKFLOWS/convert-bods-data.md) |
| Analyse ownership networks | [WORKFLOWS/analyse-ownership-networks.md](WORKFLOWS/analyse-ownership-networks.md) |
| Integrate BODS into systems | [WORKFLOWS/integrate-with-external-systems.md](WORKFLOWS/integrate-with-external-systems.md) |

---

## 🏗 Architecture overview

```
   Registers · forms · bulk data · APIs (Companies House, GLEIF, Kyckr, OpenCorporates…)
                                        │
                                        ▼
                                  [ BODS JSON ]
                                        │
                                        ▼
                                  [ Validation ]
                                        │
   ┌──────────────┬──────────────┬──────┴───────┬──────────────┬──────────────┐
   ▼              ▼              ▼              ▼              ▼              ▼
 Neo4j      FollowTheMoney   GQL / BigQuery   BODS RDF     Tabular / XML   AML AI
   │              │              │              │              │              │
   ▼              ▼              ▼              ▼              ▼              ▼
Graph queries  Sanctions &   SQL / graph    Knowledge      Spreadsheets,  Compliance
              investigations  analytics     graphs, SPARQL  ETL, legacy    models
```

BODS acts as an **interoperability layer** between beneficial ownership data and downstream systems.

---

## 👥 Who this is for

- Registry implementers
- Procurement / anti-corruption practitioners
- AML / compliance engineers
- Data journalists / investigators
- Developers working with structured ownership data
- People designing ownership attestations for digital wallets

---

## 🔧 Tools

### Demos & applications

- **OpenCheck** — [github.com/StephenAbbott/opencheck](https://github.com/StephenAbbott/opencheck) · [live demo](https://opencheck.world/) — customer due diligence checks powered by the LEI, open corporate data and BODS v0.4. Queries GLEIF, derives cross-source identifiers and fans out across 81 national and international sources; exports BODS as JSON, JSONL, XML, CSV, Excel, Senzing, FollowTheMoney, a BigQuery property graph, Google AML AI tables, a Neo4j Cypher script and BODS RDF (TriG). Also offers an MCP server for AI agents (see [AI & skills](#-ai--skills))
- **BODS stream** — [github.com/StephenAbbott/bods-stream](https://github.com/StephenAbbott/bods-stream) · [bods.stream](https://bods.stream/) — watch UK beneficial ownership change in real time: every Companies House PSC streaming event mapped to BODS v0.4 statements and shown as a BOVS diagram, with the `new` / `updated` / `closed` record lifecycle
- **BODS timeline** — [github.com/StephenAbbott/bods-timeline](https://github.com/StephenAbbott/bods-timeline) — who owned it, and when: five years of beneficial ownership changes for notable UK companies, reconstructed from Companies House PSC data and mapped to BODS v0.4

### Publishing & mapping

- **bods-mapper** — [github.com/StephenAbbott/bods-mapper](https://github.com/StephenAbbott/bods-mapper) — shared, canonical mapper from UK Companies House PSC data to BODS v0.4 (all 86 natures-of-control codes, cessation lifecycle), used by OpenCheck and BODS stream
- **BODS Forms** — [github.com/StephenAbbott/bods-forms](https://github.com/StephenAbbott/bods-forms) — user-friendly form that produces valid BODS v0.4 data, with live schema validation and BOVS diagrams

### Validation & testing

- **BODS Validator** — [github.com/StephenAbbott/bods-validator](https://github.com/StephenAbbott/bods-validator) — validate and visualise beneficial ownership data against BODS v0.4
- **lib-cove-bods** — [github.com/openownership/lib-cove-bods](https://github.com/openownership/lib-cove-bods) — Open Ownership's validation library (schema plus additional checks), also usable from the command line as `libcovebods`
- **BODS Fixtures** — [github.com/StephenAbbott/bods-fixtures](https://github.com/StephenAbbott/bods-fixtures) — canonical BODS v0.4 fixture pack for testing BODS adapters
- **pytest-bods-fixtures** — [github.com/StephenAbbott/pytest-bods-fixtures](https://github.com/StephenAbbott/pytest-bods-fixtures) — pytest plugin: parametrised fixture over the canonical bods-fixtures v0.4 conformance pack

### Conversion & interoperability

- **Neo4j integration** — [github.com/StephenAbbott/bods-neo4j](https://github.com/StephenAbbott/bods-neo4j) — bidirectional converter between BODS v0.4 and Neo4j, with UBO detection, corporate group mapping and circular ownership analysis
- **FollowTheMoney** — [github.com/StephenAbbott/bods-ftm](https://github.com/StephenAbbott/bods-ftm) — bidirectional converter between BODS v0.4 and the FollowTheMoney data model used by OpenSanctions, OpenAleph and others
- **GQL / BigQuery** — [github.com/StephenAbbott/bods-gql](https://github.com/StephenAbbott/bods-gql) — convert BODS v0.4 data for querying with GQL (ISO/IEC 39075) on BigQuery
- **BODS RDF** — [vocab.openownership.org](https://vocab.openownership.org/) · [github.com/openownership/bodsld](https://github.com/openownership/bodsld) — Open Ownership's BODS v0.4 RDF vocabulary and guidance on converting BODS JSON to linked data
- **BODS XML** — [github.com/StephenAbbott/bods-xml](https://github.com/StephenAbbott/bods-xml) — convert BODS v0.4 JSON to XML
- **BODS Lance** — [github.com/StephenAbbott/bods-lance](https://github.com/StephenAbbott/bods-lance) — convert BODS v0.4 data to the Lance columnar format
- **BODS ➡️ Google AML AI** — [github.com/StephenAbbott/bods-aml-ai](https://github.com/StephenAbbott/bods-aml-ai) — transform BODS v0.4 data into Google Anti Money Laundering AI input format
- **ICIJ Offshore Leaks ➡️ BODS** — [github.com/StephenAbbott/bods-icij-offshoreleaks](https://github.com/StephenAbbott/bods-icij-offshoreleaks) — transform ICIJ Offshore Leaks Database records into BODS v0.4, with Neo4j export support
- **OpenCorporates ➡️ BODS** — [github.com/StephenAbbott/bods-opencorporates](https://github.com/StephenAbbott/bods-opencorporates) — transform OpenCorporates relationship data into BODS v0.4
- **BrightQuery ➡️ BODS** — [github.com/StephenAbbott/bods-brightquery](https://github.com/StephenAbbott/bods-brightquery) — transform BrightQuery's corporate ownership data from opendata.org into BODS v0.4
- **Kyckr ➡️ BODS** — [github.com/StephenAbbott/bods-kyckr](https://github.com/StephenAbbott/bods-kyckr) — transform Kyckr relationship data into BODS v0.4

### Analysis

- **bods-analysis** — [github.com/StephenAbbott/bods-analysis](https://github.com/StephenAbbott/bods-analysis) — reproducible analysis of BODS and corporate group data: the OECD-UNSD MEIP Global Register, MEIP tested against the UK PSC register, and Estonia's beneficial owners tested against its shareholder lists
- **bodsdata** — [github.com/openownership/bodsdata](https://github.com/openownership/bodsdata) — convert BODS JSON to CSV, SQLite, PostgreSQL and Parquet
- **bodsanalysis** — [github.com/openownership/bodsanalysis](https://github.com/openownership/bodsanalysis) — notebooks and code for analysing data published to BODS
- **bodsriskdetection** — [github.com/openownership/bodsriskdetection](https://github.com/openownership/bodsriskdetection) — proof-of-concept demonstrating the use of BODS in an RDF format for risk detection

### 🤖 AI & skills

- **beneficial-ownership-data** — [github.com/StephenAbbott/beneficial-ownership-data](https://github.com/StephenAbbott/beneficial-ownership-data) — expert Claude skill for beneficial ownership data, BODS, policy context and country registers. Latest release: [v1.19.0](https://github.com/StephenAbbott/beneficial-ownership-data/releases/tag/v1.19.0) (beneficial ownership access status for 75 jurisdictions, 2026 regulatory context, register reuse lessons from OpenCheck)
- **bods-skill** — [github.com/StephenAbbott/bods-skill](https://github.com/StephenAbbott/bods-skill) — Claude skill providing expert reference for BODS v0.4
- **OpenCheck MCP server and skill** — the MCP server at `https://api.opencheck.world/mcp` gives agents search, lookup, ownership and BODS export tools; the [opencheck-due-diligence skill](https://github.com/StephenAbbott/opencheck/tree/main/skills/opencheck-due-diligence) sets out the call order and how to read the answers honestly

---

## 📦 Open BODS datasets

Published BODS v0.4 data you can download and use to test tools. Check each release for its licence.

- **OpenCheck monthly BODS series** — [docs](https://github.com/StephenAbbott/opencheck/blob/main/docs/bods-series.md) · editions [2026-11](https://github.com/StephenAbbott/opencheck/releases/tag/bods-series-2026-11) and [2026-12](https://github.com/StephenAbbott/opencheck/releases/tag/bods-series-2026-12) — every LEI in GLEIF's Golden Copy with its consolidation parents and reporting exceptions, published as changes only, one edition a month, using `recordStatus` `new` / `updated` / `closed`
- **Estonia** — [dataset-estonia-2026-10-25](https://github.com/StephenAbbott/opencheck/releases/tag/dataset-estonia-2026-10-25) — every Estonian LEI holder joined to the e-Business Register's shareholders, officers and declared beneficial owners
- **Azerbaijani Laundromat** — [dataset-azerbaijani-laundromat-2026-10-06](https://github.com/StephenAbbott/opencheck/releases/tag/dataset-azerbaijani-laundromat-2026-10-06)
- How these are built: [OpenCheck datasets documentation](https://github.com/StephenAbbott/opencheck/blob/main/docs/datasets.md)

---

## 🧱 Standard development & community

- **BODS registry** — [github.com/StephenAbbott/bods-registry](https://github.com/StephenAbbott/bods-registry) · [website](https://stephenabbott.github.io/bods-registry/) — a community record of BODS in use: implementation profiles (OpenCheck, Kyckr), a registry of schema extensions with a validator, and dated learnings that feed the standard's [issue tracker](https://github.com/openownership/data-standard/issues). Recent learnings include [what the OECD's IPI MCAA field list shows about representing assets](https://github.com/StephenAbbott/bods-registry/pull/4), raised on [data-standard#752](https://github.com/openownership/data-standard/issues/752)
- **Proposals to the standard** — documentation and feature proposals open on [openownership/data-standard](https://github.com/openownership/data-standard), listed in [RESOURCES](RESOURCES/README.md#open-proposals-to-the-standard)
- **European Business Wallet** — BODS v0.4 and the BODS RDF vocabulary are proposed as the semantic reference for the WE BUILD Consortium's Ownership, Control and UBO attestation rulebooks: [issue #315](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/315) and [pull request #316](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/pull/316)

---

## 🔄 Key workflows

**Publish:** register / form / API → mapper → BODS

**Validate:** BODS → Validator or lib-cove-bods → clean dataset

**Convert:**
- Graph → Neo4j
- Sanctions → FollowTheMoney
- Analytics → GQL / BigQuery
- Tabular → bodsdata
- Linked data → BODS RDF

**Analyse:**
- Ownership chains
- Control structures
- Changes over time
- Network risks

**Integrate:**
- Procurement systems
- Registries
- AML / due diligence pipelines
- Knowledge graphs
- AI agents
- Business wallets

---

## 🌐 Why this matters

Transforming BODS into graph, tabular and linked data formats enables:

- AI applications
- Cross-dataset linking
- Scalable risk detection
- Real-world operational use

---

## 📚 Resources

- [Beneficial Ownership Data Standard v0.4](https://standard.openownership.org/en/0.4.0/)
- [BODS schema reference](https://standard.openownership.org/en/0.4.0/standard/reference.html)
- [BODS RDF vocabulary](https://vocab.openownership.org/)
- [BODS GitHub](https://github.com/openownership/data-standard)
- [Open Ownership](https://www.openownership.org/)
- More in [RESOURCES](RESOURCES/README.md)

---

## 🤝 Contributing

Contributions welcome:

- Data mappings
- Conversion tools
- Documentation
- Example datasets
- Use cases

Open an issue or pull request. Implementations of BODS and lessons learned from them are best recorded in the [BODS registry](https://github.com/StephenAbbott/bods-registry).
