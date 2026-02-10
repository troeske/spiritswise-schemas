# Changelog

All notable changes to the Spiritswise schemas will be documented in this file.

## [1.0.0] - 2026-02-10

### Initial Release

Extracted schemas from `spiritswise-web-crawler` and `spiritswise-ai-enhancement-service` into a shared repo.

#### Schemas
- **whiskey.json** — 55+ fields, 10 field groups, flavor wheel vocabulary, quality gates, derivation rules
- **port_wine.json** — Port wine fields, Douro Valley specifics, port style classifications

#### Optimizations included (from AI service tuning)
- `initial_taste` extraction hints for concrete flavor terms
- `wood_type` disambiguation from cask types
- `awards` structured object format with extraction hints
- `confidence_rules` for explicit vs. inferred vs. derived values
- `derivation_instructions` calibration rule (keyword = anchor, not +1)

#### API Contracts
- **ai-enhancement-service.json** — OpenAPI 3.0 spec for `POST /api/v2/extract/`
