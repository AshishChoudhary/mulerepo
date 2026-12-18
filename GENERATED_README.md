# Synthetic auction MuleSoft KM test repository

Original sample files reconstructed from the supplied consolidated text: 21.
Generated: 20 Mule projects, 100 distinct HTTP method/path operations.

## Structure
`generated-auction-apis/<domain>/<resource>-sapi/` contains a Maven POM, RAML contract, Mule XML, and dev configuration.
`API_INVENTORY.csv` lists all new endpoints. `DEPENDENCIES.json` contains *conceptual* business relationships, not implemented HTTP calls.

## Important limitations
- Synthetic examples for indexing, code search, static analysis and KM benchmarking; not production-ready.
- SQL tables and columns must be created; no database DDL is included.
- Original sample contains some inconsistent project naming, unresolved RAML/Exchange dependencies and credentials; copied properties have sensitive DB fields redacted.
- Generated XML uses simple direct HTTP listeners, not APIKit routing; RAML contracts are separate reference files.
- No Maven, Mule runtime, integration, MUnit or end-to-end execution tests have been performed.
- POST/PATCH/DELETE responses are generic acknowledgements; RAML response bodies should be reconciled before runtime deployment.
- All 20 projects use port 8081 by default and require unique ports when run together.
- Review all original sample files for other confidential values before sharing.
