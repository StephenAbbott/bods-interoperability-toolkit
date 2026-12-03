# Resources

External references for working with BODS.

## Official

- [BODS standard (v0.4)](https://standard.openownership.org/en/0.4.0/)
- [Schema reference](https://standard.openownership.org/en/0.4.0/standard/reference.html)
- [Changelog (v0.3 → v0.4)](https://standard.openownership.org/en/0.4.0/standard/changelog.html)
- [BODS RDF vocabulary (BODS for Linked Data)](https://vocab.openownership.org/) and its source, [openownership/bodsld](https://github.com/openownership/bodsld)
- [BODS GitHub](https://github.com/openownership/data-standard) and its [feature tracker](https://github.com/orgs/openownership/projects/9)
- [Open Ownership](https://www.openownership.org/)
- [Pausing development of the Beneficial Ownership Data Standard](https://www.openownership.org/en/blog/pausing-development-of-the-beneficial-ownership-data-standard/) — Open Ownership's announcement

## Community record

- [BODS registry](https://github.com/StephenAbbott/bods-registry) ([website](https://stephenabbott.github.io/bods-registry/)) — implementation profiles, documented extensions and learnings, each learning linked to the upstream issue it feeds

## Open proposals to the standard

Documentation fixes and feature requests raised on [openownership/data-standard](https://github.com/openownership/data-standard) from implementation experience. All were open on 3 December 2026; none is part of BODS v0.4 until it is merged and released, so treat them as proposals.

### Pull requests (documentation and schema)

- [#765](https://github.com/openownership/data-standard/pull/765) — document how missing values behave in serialisation
- [#768](https://github.com/openownership/data-standard/pull/768) — say that interests SHOULD have start and end dates
- [#778](https://github.com/openownership/data-standard/pull/778) — a register's own entity-type wording goes in `entityType.details`, not `subtype`
- [#779](https://github.com/openownership/data-standard/pull/779) — add `legalForm` to entity records, using ISO 20275 entity legal form (ELF) codes (feature request [#774](https://github.com/openownership/data-standard/issues/774))
- [#781](https://github.com/openownership/data-standard/pull/781) — guidance on representing professional intermediaries (issue [#626](https://github.com/openownership/data-standard/issues/626))
- [#782](https://github.com/openownership/data-standard/pull/782) — guidance on publishing in-house formats alongside BODS

### Issues

- [#752](https://github.com/openownership/data-standard/issues/752) — representing assets
- [#775](https://github.com/openownership/data-standard/issues/775) — record the number and percentage of a company's shares that are listed
- [#784](https://github.com/openownership/data-standard/issues/784) — record an entity's jurisdiction of tax residence
- [#785](https://github.com/openownership/data-standard/issues/785) — say what `share` measures on an indirect relationship
- [#791](https://github.com/openownership/data-standard/issues/791) — guidance for formats that reuse BODS codelists without publishing BODS
- [#780](https://github.com/openownership/data-standard/issues/780) — how BODS v0.4 covers the EU formats act and the AMLA customer due diligence RTS
- [#789](https://github.com/openownership/data-standard/issues/789) — how BODS v0.4 covers Switzerland's transparency register
- [#790](https://github.com/openownership/data-standard/issues/790) — implementation report: Kyckr's UBO register API uses BODS v0.4 vocabularies

## Related standards and tools

- [FollowTheMoney](https://followthemoney.tech/) — entity-centric data model used by OCCRP / OpenSanctions
- [OpenSanctions](https://www.opensanctions.org/) — consolidated sanctions and PEP data
- [Neo4j](https://neo4j.com/) — property graph database
- [RDF / SPARQL](https://www.w3.org/RDF/) — W3C linked data standards
- [GLEIF](https://www.gleif.org/) — the Legal Entity Identifier and its Level 2 relationship data
- [WE BUILD attestation rulebooks catalogue](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog) — European Business Wallet rulebooks, including Ownership, Control and UBO attestations (see [issue #315](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/315))

## Reading

- [Open Ownership Principles](https://www.openownership.org/en/principles/)
- [Open Ownership publications](https://www.openownership.org/en/publications/)
