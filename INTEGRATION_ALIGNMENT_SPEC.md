# Integration Alignment Spec — Crawler ↔ AI Enhancement Service

**Version:** 1.0
**Date:** 2026-02-10
**Shared Schemas Repo:** `troeske/spiritswise-schemas` (v1.1.0)
**Scope:** Align the crawler (`spiritswise-web-crawler`) and AI Enhancement Service (`spiritswise-ai-enhancement-service`) on the shared schema format and the `/api/v2/extract/` contract.

---

## 1. Schema Key Standardization

### 1.1 `extraction_hint` vs `extraction_hints` vs `extraction_prompt`

Three different key names exist for the same concept: per-field instructions for the AI extractor.

| Key | Schema | Type | Used by |
|-----|--------|------|---------|
| `extraction_hint` | whiskey (8 fields), port_wine (52 fields) | `string` | AI service prompt builder |
| `extraction_hints` | brand_default (11 fields) | `array[string]` | Nobody — AI service reads `extraction_hint` |
| `extraction_prompt` | Local crawler whiskey (some fields), local port_wine (52 fields) | `string` | Nobody — was the old key name, never read by code |

**Decision:** Standardize on **`extraction_hint`** (singular, string). This is what the AI service prompt builder reads.

#### Owner: Shared Schemas Repo

| Task | File | Change |
|------|------|--------|
| S-1.1a | `schemas/brand_default.json` | Rename `extraction_hints` → `extraction_hint` on all 11 fields. Join array items into a single string with `"; "` separator. |
| S-1.1b | `schemas/whiskey.json` | Verify no `extraction_prompt` or `extraction_hints` keys remain. (Already clean after v1.1.0 merge.) |
| S-1.1c | `schemas/port_wine.json` | Verify no `extraction_prompt` or `extraction_hints` keys remain. (Already clean after v1.1.0 merge.) |

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-1.1a | `crawler/fixtures/whiskey_schema_optimized.json` | Replace with shared repo `schemas/whiskey.json` content (eliminates stale `extraction_prompt` keys). |
| C-1.1b | `crawler/fixtures/port_wine_schema_optimized.json` | Replace with shared repo `schemas/port_wine.json` content (eliminates stale `extraction_prompt` keys). |
| C-1.1c | `crawler/fixtures/brand_enrichment_schema.json` | Update inner `schema` blob to match shared repo `schemas/brand_default.json` (after S-1.1a). |
| C-1.1d | `crawler/fixtures/product_type_schemas.json` | Regenerate from shared repo schemas. This Django fixture wraps the raw schemas — must stay in sync. |

#### Owner: AI Service

| Task | File | Change |
|------|------|--------|
| A-1.1a | Prompt builder | Confirm it reads `extraction_hint` (singular, string). No change expected. |
| A-1.1b | Schema loader | If brand schemas are loaded, handle both `extraction_hint` (new) and `extraction_hints` (legacy) during migration window, then drop `extraction_hints` support. |

---

### 1.2 Dead top-level key: `extraction_hints`

`schema_builder.get_extraction_hints()` reads a top-level `extraction_hints` key from `ProductTypeSchema.schema`. This key does **not exist** in any schema (whiskey, port_wine, brand_default, or the Django fixtures). The method always returns `''`.

No callers outside the `SchemaBuilder` class and its tests reference this method.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-1.2a | `crawler/services/schema_builder.py` | Delete `get_extraction_hints()` (L155-170) and `aget_extraction_hints()` (L349-351). Dead code — the top-level key it reads doesn't exist. |
| C-1.2b | `crawler/tests/unit/test_schema_builder.py` | Delete `test_get_extraction_hints_returns_hints` and `test_get_extraction_hints_empty_for_unknown`. |

---

## 2. OpenAPI Contract Gaps

The OpenAPI spec (`openapi/ai-enhancement-service.json`) defines the `/api/v2/extract/` contract. There are gaps in both directions.

### 2.1 Crawler sends fields not in spec

The crawler sends these fields that the OpenAPI spec does not define. They either need to be added to the spec (if the AI service uses them) or removed from the crawler (if it doesn't).

| Field | Sent by crawler | Purpose | Recommendation |
|-------|----------------|---------|----------------|
| `source_data.headings` | String (newline-joined page headings) | Gives AI context about page structure | **Add to spec** — useful for extraction quality |
| `source_data.truncated` | Boolean (true when content was truncated) | Tells AI that content is incomplete | **Add to spec** — AI should know when context is partial |
| `options.response_format` | `"json"` (conflict resolution only) | Forces JSON output from AI | **Add to spec** — conflict resolution needs structured output |
| `options.temperature` | `0.1` (conflict resolution only) | Low temp for deterministic decisions | **Add to spec** — useful for resolution consistency |

#### Owner: AI Service

| Task | File | Change |
|------|------|--------|
| A-2.1a | `SourceData` serializer | Add optional `headings` field (`string`, nullable). Add optional `truncated` field (`boolean`, default `false`). |
| A-2.1b | `ExtractionOptions` serializer | Add optional `response_format` field (`string`, nullable, enum: `["json"]`). Add optional `temperature` field (`number`, nullable, 0.0–2.0). |
| A-2.1c | `openapi/ai-enhancement-service.json` | Update `SourceData` and `ExtractionOptions` schemas to match A-2.1a/b. |

#### Owner: Crawler

No changes — crawler already sends these fields.

---

### 2.2 Spec defines fields crawler doesn't send

These fields exist in the spec but the crawler never sends them. They represent integration opportunities.

| Field | Spec definition | Crawler status | Priority |
|-------|----------------|----------------|----------|
| `structured_hints` | Nullable object — pre-extracted deterministic data | **Not sent** — crawler merges deterministic data client-side after AI call | **P1 — see Section 3** |
| `options.schema_metadata` | Nullable object — top-level schema metadata (`confidence_rules`, `derivation_instructions`) | **Not sent** — these keys live in schema but aren't forwarded | **P2** |
| `preferred_provider` | Enum: `openai`, `anthropic`, null | **Not sent** — crawler doesn't select provider | **P3 — nice to have** |

#### Owner: Crawler (when ready to adopt)

| Task | File | Change | Priority |
|------|------|--------|----------|
| C-2.2a | `crawler/services/ai_client_v2.py` | Send `structured_hints` in `_build_request()` and `_build_schema_request()`. See Section 3 for details. | P1 |
| C-2.2b | `crawler/services/ai_client_v2.py` | Send `options.schema_metadata` with `confidence_rules` and `derivation_instructions` from schema. Load via `ConfigService`. | P2 |
| C-2.2c | `crawler/services/ai_client_v2.py` | Accept optional `preferred_provider` parameter, forward to API. | P3 |

---

### 2.3 Crawler expects response fields not in spec

The crawler reads these fields from the response, but the OpenAPI spec doesn't guarantee them.

| Field | Crawler reads | Purpose | Recommendation |
|-------|--------------|---------|----------------|
| `processing_time_ms` | `float` | Latency tracking, logging | **Add to spec** |
| `token_usage` | `object` (`input_tokens`, `output_tokens`) | Cost tracking | **Add to spec** |
| `is_list_page` | `boolean` | List page detection for multi-product logic | **Add to spec** |
| `products[].confidence` | `float` (0.0–1.0) | Per-product overall confidence | **Add to spec** |
| `products[].product_type` | `string` | Product type classification by AI | **Add to spec** |

#### Owner: AI Service

| Task | File | Change |
|------|------|--------|
| A-2.3a | `ExtractionResponse` serializer | Add optional fields: `processing_time_ms` (`number`), `token_usage` (`object`, nullable with `input_tokens`/`output_tokens`), `is_list_page` (`boolean`, default `false`). |
| A-2.3b | `ExtractedProduct` serializer | Add optional fields: `confidence` (`number`, 0.0–1.0), `product_type` (`string`, nullable). |
| A-2.3c | `openapi/ai-enhancement-service.json` | Update `ExtractionResponse` and `ExtractedProduct` schemas to match A-2.3a/b. |

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-2.3a | `crawler/services/ai_client_v2.py` | Add defensive defaults for all fields in `_parse_response()` — already done via `.get()` with defaults. No code change needed, but add a comment referencing the OpenAPI field names. |

---

## 3. Structured Hints Integration (P1 Opportunity)

The biggest untapped integration feature. The crawler already runs `StructuredDataExtractor` to deterministically extract data from JSON-LD, Open Graph tags, spec tables, and definition lists — **before** calling the AI. Currently this data is merged client-side after the AI response. The spec supports sending it **with** the request as `structured_hints` so the AI can confirm, override, or extend them.

### Current flow (client-side merge):
```
HTML → StructuredDataExtractor → deterministic_data
HTML → ContentPreprocessor → AIClientV2 → ai_data
deterministic_data + ai_data → QualityAwareMerger → final_data
```

### Proposed flow (server-side awareness):
```
HTML → StructuredDataExtractor → deterministic_data (structured_hints)
HTML → ContentPreprocessor → AIClientV2(structured_hints=deterministic_data) → ai_data
                                                                                ↑ AI sees hints,
                                                                                  confirms/overrides
deterministic_data + ai_data → QualityAwareMerger → final_data
```

**Benefit:** The AI knows what was already extracted deterministically and can focus on filling gaps rather than re-extracting the same data. The response includes `hints_confirmed`, `hints_overridden`, `hints_extended` counters for observability.

**Client-side merge still happens** — `QualityAwareMerger` still runs with its confidence-based logic. The hints just give the AI better context.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-3a | `crawler/services/ai_client_v2.py` `_build_request()` | Accept optional `structured_hints: Dict[str, Any]` parameter. Add to payload as `"structured_hints": structured_hints` when present. |
| C-3b | `crawler/services/ai_client_v2.py` `_build_schema_request()` | Same as C-3a. |
| C-3c | `crawler/services/ai_client_v2.py` `extract()` | Accept optional `structured_hints` parameter, pass through to `_build_request()`. |
| C-3d | `crawler/services/ai_client_v2.py` `extract_with_schema()` | Accept optional `structured_hints` parameter, pass through to `_build_schema_request()`. |
| C-3e | Enrichment pipeline callers | Pass `StructuredDataExtractor` output as `structured_hints` when calling `AIClientV2.extract()`. Exact call sites TBD based on enrichment consolidation progress. |

#### Owner: AI Service

| Task | File | Change |
|------|------|--------|
| A-3a | Extraction view | When `structured_hints` is present, inject them into the prompt as pre-extracted values the AI should confirm/override. |
| A-3b | Response builder | Populate `hints_confirmed`, `hints_overridden`, `hints_extended` counters by comparing AI output against provided hints. |

#### Owner: Crawler (response handling)

| Task | File | Change |
|------|------|--------|
| C-3f | `crawler/services/ai_client_v2.py` `_parse_response()` | Read `hints_confirmed`, `hints_overridden`, `hints_extended` from response. Log them. Optionally expose via `ExtractionResultV2`. |

---

## 4. Conflict Resolution Endpoint Gap

The crawler's `resolve_field_conflict()` method reuses `/api/v2/extract/` for conflict resolution by sending a prompt as `source_data.content` with `type: "text"`, plus non-standard `options.response_format` and `options.temperature` fields.

This works but is a misuse of the extraction endpoint — it's sending a prompt, not source content, and expecting a structured resolution, not extracted products.

### Options:
1. **Formalize in current endpoint** — add `response_format` and `temperature` to `ExtractionOptions` (Section 2.1). Minimum change.
2. **New endpoint** — `POST /api/v2/resolve-conflict/` with its own request/response schema. Cleaner but more work.

**Recommendation:** Option 1 for now. The conflict resolution is a low-volume operation (only triggered when two sources disagree on an identity field). A dedicated endpoint can come later if usage grows.

#### Owner: AI Service

Tasks A-2.1b and A-2.1c cover this.

#### Owner: Crawler

No changes needed — already sends these fields.

---

## 5. TypeEnum Deployed vs Spec

The OpenAPI spec defines `TypeEnum` as `["cleaned_text", "structured_html", "raw_html"]`. The deployed VPS (as of 2026-02-10) only accepts `raw_html` — the other two return 400.

#### Owner: AI Service

| Task | File | Change |
|------|------|--------|
| A-5a | `SourceData` serializer / view | Accept `cleaned_text` and `structured_html` content types as defined in the spec. The content preprocessing strategy may differ by type (e.g., `cleaned_text` needs no further cleaning, `raw_html` may need preprocessing). |

#### Owner: Crawler

No changes — crawler already sends the correct `ContentType` enum values. Once A-5a is deployed, all three types will work.

---

## 6. Schema Consumption Strategy

Both services need to consume schemas from the shared repo. The mechanism differs.

### Crawler

The crawler loads schemas into `ProductTypeSchema` Django model via `python manage.py loaddata`. The fixture files wrap the raw schema in Django fixture format (`model`, `pk`, `fields.schema`).

**Strategy:** The crawler repo keeps its Django fixture files but they are **generated from** the shared repo schemas. A build step or management command wraps `schemas/whiskey.json` → `crawler/fixtures/product_type_schemas.json`.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-6a | New management command | `sync_schemas_from_repo` — reads raw JSON from a configurable path (default: `../spiritswise-schemas/schemas/`), wraps in Django fixture format, writes to `crawler/fixtures/product_type_schemas.json`. |
| C-6b | `requirements.txt` or git submodule | Add `spiritswise-schemas` as a dependency (git submodule, pip package, or simple file copy in CI). Mechanism TBD based on deployment pipeline. |

### AI Enhancement Service

The AI service reads schemas for prompt construction and field validation.

**Strategy:** Same shared repo, consumed directly or as a pip-installable package.

#### Owner: AI Service

| Task | File | Change |
|------|------|--------|
| A-6a | Schema loader | Read schemas from shared repo path. Accept both raw JSON format (from shared repo) and any internal format. |
| A-6b | Dependency | Add `spiritswise-schemas` as a dependency (same mechanism as crawler). |

---

## 7. Implementation Priority

| Priority | Tasks | Rationale |
|----------|-------|-----------|
| **P0 — Schema sync** | S-1.1a, C-1.1a–d, A-1.1a | Eliminate key name inconsistencies. Prerequisite for everything else. |
| **P0 — TypeEnum fix** | A-5a | Unblocks E2E testing — crawler sends `cleaned_text` which VPS rejects. |
| **P1 — OpenAPI alignment** | A-2.1a–c, A-2.3a–c | Formalize fields both sides already use. No behavior change, just contract accuracy. |
| **P1 — Dead code cleanup** | C-1.2a–b | Remove dead `get_extraction_hints()` method. |
| **P2 — Structured hints** | C-3a–f, A-3a–b | Biggest quality improvement opportunity. Requires both sides. |
| **P2 — Schema metadata** | C-2.2b | Forward `confidence_rules`/`derivation_instructions` to AI service. |
| **P3 — Provider selection** | C-2.2c | Nice to have — allows crawler to prefer Anthropic vs OpenAI per request. |
| **P3 — Conflict endpoint** | Future | Dedicated endpoint for field conflict resolution. Low priority. |

---

## Appendix A: Field-by-field key inventory

Per-field keys used by each consumer:

| Per-field key | Consumer | Purpose | In shared schemas? |
|---------------|----------|---------|---------------------|
| `type` | Both | Field data type | Yes |
| `description` | Both | Field semantics (AI uses for extraction, crawler for logging) | Yes |
| `required` | Both | Whether field is mandatory | Yes |
| `examples` | AI service | Example values for prompt | Yes |
| `allowed_values` | Both | Enum constraints (AI uses for extraction, crawler for validation) | Yes |
| `derive_from` | AI service | Derivation rules for AI; crawler uses `DeriveFromEngine` separately | Yes |
| `extraction_hint` | AI service | Per-field extraction instruction for prompt builder | Yes (whiskey, port_wine) |
| `extraction_hints` | Nobody (bug) | **Should be `extraction_hint`** | Yes (brand_default — needs fix S-1.1a) |
| `extraction_prompt` | Nobody (stale) | Old key name, never read by code | No (local crawler fixtures only — eliminated by C-1.1a/b) |
| `min_confidence` | Crawler | Per-field confidence floor override (`FieldConstraintValidator`) | Yes |
| `structured_data_aliases` | Crawler | HTML element → field name mappings (`StructuredDataExtractor`) | Yes |
| `unit_conversions` | Crawler | Unit normalization rules (`StructuredDataExtractor`) | Yes |
| `minimum` / `maximum` | Crawler | Numeric bounds (`FieldConstraintValidator`) | Yes |
| `vocabulary_ref` | Crawler | Reference to `vocabularies` section (`SchemaBuilder`) | Yes |
| `items` | Both | Array item type | Yes |
