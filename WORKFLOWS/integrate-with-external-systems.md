# Integrate BODS into Systems

## Use cases

- Procurement platforms (supplier due diligence)
- Corporate registries (publishing and consuming UBO data)
- AML, sanctions monitoring and customer due diligence systems
- Data journalism and investigative pipelines
- AI agents that answer ownership questions
- Digital business wallets that carry ownership, control and UBO attestations

## Approach

1. **Validate** — confirm the BODS data is well-formed before anything else
2. **Convert** — transform BODS into the format the target system expects
3. **Integrate** — load into the pipeline, with a refresh strategy for new statements

## Considerations

- **Append-only semantics.** BODS statements are immutable: a change is a new statement with the same `recordId` and `recordStatus: "updated"`, and an ended record is published as `"closed"`. Decide whether to surface only the latest version of each record or to retain history. [BODS stream](https://github.com/StephenAbbott/bods-stream) and the [OpenCheck monthly series](https://github.com/StephenAbbott/opencheck/blob/main/docs/bods-series.md) show both.
- **Identity resolution.** BODS identifiers (`scheme` + `id`) link entities across datasets; the LEI and national register numbers are the strongest keys. People usually need extra matching, and a name match is evidence, not an identity.
- **Provenance and licences.** Every statement carries a `source`. Preserve it, and the licence of each source — downstream users need to know where a claim came from and how they may reuse it.
- **Agents.** The [OpenCheck MCP server](https://github.com/StephenAbbott/opencheck/tree/main/skills/opencheck-due-diligence) exposes lookups and BODS exports to AI agents, and the [beneficial-ownership-data](https://github.com/StephenAbbott/beneficial-ownership-data) and [bods-skill](https://github.com/StephenAbbott/bods-skill) skills give them the background.
- **Wallets and verifiable credentials.** The WE BUILD Consortium's European Business Wallet rulebooks for Ownership, Control and UBO attestations are being aligned with BODS v0.4 and the [BODS RDF vocabulary](https://vocab.openownership.org/) ([issue #315](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/315), [pull request #316](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/pull/316)).

## Outcome

BODS becomes part of your operational systems, not just a publication artifact.

## See also

- [Validate BODS data](validate-bods-data.md)
- [Convert BODS data](convert-bods-data.md)
