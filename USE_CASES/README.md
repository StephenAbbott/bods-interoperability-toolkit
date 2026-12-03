# Use Cases

Real-world scenarios where BODS interoperability matters, each with a working example you can open today.

| Use case | What BODS does there | Worked example |
|---|---|---|
| **Customer due diligence / KYB** | One BODS graph assembled from many registers, keyed on the LEI, with risk signals and exports for downstream compliance systems | [OpenCheck](https://opencheck.world/) ([code](https://github.com/StephenAbbott/opencheck), [registry profile](https://github.com/StephenAbbott/bods-registry/blob/main/implementations/opencheck.md)) |
| **Registry publication** | A register's own records mapped once, canonically, and reused by several applications | [bods-mapper](https://github.com/StephenAbbott/bods-mapper) for UK Companies House PSC data |
| **Real-time change monitoring** | Each new filing becomes a `new`, `updated` or `closed` statement the moment it is made | [BODS stream](https://bods.stream/) ([code](https://github.com/StephenAbbott/bods-stream)) |
| **Ownership history** | `statementDate`, `recordStatus` and interest dates rebuild who owned a company, and when | [BODS timeline](https://github.com/StephenAbbott/bods-timeline); the [OpenCheck monthly BODS series](https://github.com/StephenAbbott/opencheck/blob/main/docs/bods-series.md) |
| **Commercial data in a BODS shape** | A UBO API that uses BODS v0.4 vocabularies without publishing BODS JSON, and a converter back to BODS | [Kyckr registry profile](https://github.com/StephenAbbott/bods-registry/blob/main/implementations/kyckr.md), [bods-kyckr](https://github.com/StephenAbbott/bods-kyckr), [data-standard#790](https://github.com/openownership/data-standard/issues/790) |
| **Research and policy analysis** | Comparing registers and corporate group data on one model | [bods-analysis](https://github.com/StephenAbbott/bods-analysis) |
| **Sanctions and PEP linking** | BODS joined with OpenSanctions / FollowTheMoney data | [bods-ftm](https://github.com/StephenAbbott/bods-ftm); OpenCheck's related-party screening |
| **Investigative journalism** | Tracing cross-border ownership from leaks and registers | [bods-icij-offshoreleaks](https://github.com/StephenAbbott/bods-icij-offshoreleaks); the [Azerbaijani Laundromat dataset](https://github.com/StephenAbbott/opencheck/releases/tag/dataset-azerbaijani-laundromat-2026-10-06) |
| **Digital business wallets** | BODS v0.4 and the BODS RDF vocabulary as the semantic reference for Ownership, Control and UBO attestations in the European Business Wallet | WE BUILD Consortium [issue #315](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/315) and [pull request #316](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/pull/316) |
| **AI agents** | Agents answering ownership questions with tools that return BODS and say what they could not read | [OpenCheck MCP server and skill](https://github.com/StephenAbbott/opencheck/tree/main/skills/opencheck-due-diligence), [beneficial-ownership-data](https://github.com/StephenAbbott/beneficial-ownership-data) |
| **Procurement screening** | Checking suppliers against beneficial ownership data | *Worked example wanted — contributions welcome* |

Know of another implementation? Record it in the [BODS registry](https://github.com/StephenAbbott/bods-registry).
