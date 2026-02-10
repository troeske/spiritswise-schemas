# Spiritswise Schemas

Shared product extraction schemas and API contracts for the Spiritswise platform.

## Purpose

This repo is the **single source of truth** for:
1. **Product schemas** — field definitions that drive both the crawler and AI extraction service
2. **API contracts** — OpenAPI specs for service-to-service communication

## Directory Structure

```
spiritswise-schemas/
├── schemas/              # Product extraction schemas
│   ├── whiskey.json      # Whiskey fields, quality gates, vocabularies, derivation rules
│   └── port_wine.json    # Port wine fields, quality gates, vocabularies
├── openapi/              # API contracts (OpenAPI 3.0)
│   └── ai-enhancement-service.json
├── CHANGELOG.md
└── README.md
```

## Who Uses What

| Consumer | Uses | How |
|----------|------|-----|
| **Crawler** | `schemas/*.json` | Seeds to database, drives field models, quality gates, enrichment templates |
| **AI Enhancement Service** | `schemas/*.json` (via API request) | Receives from crawler at runtime, builds LLM extraction prompts |
| **AI Enhancement Service** | `openapi/ai-enhancement-service.json` | Defines the extraction API contract |

## Schema Structure

Each product schema (`schemas/*.json`) contains:

| Section | Purpose |
|---------|---------|
| `fields` | Field definitions with type, description, examples, extraction hints |
| `field_groups` | Logical groupings of fields (basic info, tasting, cask, etc.) |
| `base_fields` | Minimum required fields for any extraction |
| `quality_gates` | Status thresholds: skeleton, partial, baseline, enriched |
| `vocabularies` | Standardized flavor/aroma terminology |
| `derivation_instructions` | Rules for AI-derived numeric ratings from prose |
| `confidence_rules` | How to assign confidence scores |
| `brand_determination` | Rules for resolving brand from name/distillery/bottler |
| `enrichment_templates` | Search templates for enriching missing fields |

## Schema Flow

```
1. Crawler loads schema from this repo → seeds to database
2. Crawler scrapes page → sends content + schema to AI service
3. AI service builds LLM prompt using schema field definitions
4. LLM extracts data following schema rules
5. AI service validates response against schema
6. Crawler receives extracted data, applies quality gates from schema
```

## Adding a New Product Type

1. Create `schemas/<product_type>.json` following the existing structure
2. Include at minimum: `fields`, `field_groups`, `base_fields`, `quality_gates`
3. Add `vocabularies` if the product type has domain-specific terminology
4. Add `derivation_instructions` if fields can be derived from prose
5. Update this README
6. Update CHANGELOG.md

## Regenerating the OpenAPI Spec

From the AI enhancement service repo:

```bash
make openapi
```

Then copy the output here:

```bash
cp openapi.json ../spiritswise-schemas/openapi/ai-enhancement-service.json
```

## Versioning

Schema changes should be documented in `CHANGELOG.md` with:
- **Breaking**: Field removed, type changed, required field added
- **Enhancement**: New field added, description improved, examples added
- **Fix**: Typo, incorrect allowed_values, wrong derivation rule
