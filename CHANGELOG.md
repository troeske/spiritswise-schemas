# Changelog

All notable changes to the Spiritswise schemas will be documented in this file.

## [1.1.0] - 2026-02-10

### Crawler Integration — Restore crawler-specific schema keys

The AI service optimization in 1.0.0 removed keys that the crawler uses internally for
deterministic extraction, validation, and search query building. This release adds them back
so the shared schemas serve both consumers.

#### Added (whiskey + port_wine)
- **Per-field `min_confidence`** — Per-field confidence threshold overrides (used by `FieldConstraintValidator`)
- **Per-field `structured_data_aliases`** — HTML element-to-field name mappings (used by `StructuredDataExtractor`)
- **Per-field `unit_conversions`** — Unit normalization rules for ABV, volume, etc. (used by `StructuredDataExtractor`)
- **Top-level `search_disambiguation_term`** — Product type disambiguation for search queries (used by `EnrichmentQueryBuilder`)
- **Top-level `identity_differentiators`** (port_wine) — Numeric identity validation rules for cross-contamination prevention (used by `EntityMatchValidator`)

#### Added (new schema)
- **brand_default.json** — Brand enrichment schema (11 fields, quality gates, image extraction config, search templates)

#### Preserved from 1.0.0
- All AI service optimizations (`extraction_hint`, `confidence_rules`, `calibration_rule`) retained unchanged

---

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
