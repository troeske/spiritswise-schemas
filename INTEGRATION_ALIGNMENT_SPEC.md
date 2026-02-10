# Integration Alignment Spec — Crawler ↔ AI Enhancement Service

**Version:** 1.2
**Date:** 2026-02-10
**Shared Schemas Repo:** `troeske/spiritswise-schemas` (v1.1.0)
**Scope:** Align the crawler (`spiritswise-web-crawler`) and AI Enhancement Service (`spiritswise-ai-enhancement-service`) on the shared schema format and the `/api/v2/extract/` contract.

> **v1.1 — AI Service Review Notes**
>
> This version includes feedback from the AI service codebase audit. Each section
> has an `[AI SERVICE REVIEW]` annotation where the original proposal was confirmed,
> corrected, or rejected with rationale. See Section 7 for the revised priority table.

> **v1.2 — Crawler Audit Notes**
>
> This version incorporates findings from a codebase-level audit of both the
> crawler and the shared schemas repo. Changes include: S-1.1b corrected from
> "verify" to active cleanup; structured hints format mapping documented;
> `domain_context` and `extraction_summary` coverage added; `is_list_page`
> migration strategy specified; `schema_metadata` promoted to P1; garbled
> A-3a/A-3b status text fixed; temperature range standardized.

---

## 1. Schema Key Standardization

### 1.1 `extraction_hint` vs `extraction_hints` vs `extraction_prompt`

Three different key names exist for the same concept: per-field instructions for the AI extractor.

| Key | Schema | Type | Used by |
|-----|--------|------|---------|
| `extraction_hint` | whiskey (8 fields), port_wine (52 fields) | `string` | AI service prompt builder |
| `extraction_hints` | brand_default (11 fields) | `array[string]` | Nobody — AI service reads `extraction_hint` |
| `extraction_prompt` | Shared whiskey (2 fields: `awards`, `images`), local crawler fixtures | `string` | AI service prompt builder (fallback — reads `extraction_hint` OR `extraction_prompt`) |

**Decision:** Standardize on **`extraction_hint`** (singular, string). This is what the AI service prompt builder reads.

> **[AI SERVICE REVIEW]:** Agreed. The prompt builder reads `extraction_hint` with `extraction_prompt` as a fallback:
> ```python
> hint = field.get("extraction_hint") or field.get("extraction_prompt")
> ```
> Standardizing on `extraction_hint` is correct. No AI service code changes needed — A-1.1a confirmed, A-1.1b removed (see below).

> **[v1.2 CRAWLER AUDIT]:** The `awards` and `images` fields in shared `schemas/whiskey.json` have **both** `extraction_hint` AND `extraction_prompt` keys (lines 107-108, 153-154). The v1.1.0 merge was incomplete — these 2 stale `extraction_prompt` keys remain. S-1.1b is changed from "verify" to active cleanup.

#### Owner: Shared Schemas Repo

| Task | File | Change |
|------|------|--------|
| S-1.1a | `schemas/brand_default.json` | Rename `extraction_hints` → `extraction_hint` on all 11 fields. Join array items into a single string with `"; "` separator. |
| S-1.1b | `schemas/whiskey.json` | **Remove** 2 stale `extraction_prompt` keys on `awards` (L107) and `images` (L153). These fields already have `extraction_hint` — the `extraction_prompt` is redundant. |
| S-1.1c | `schemas/port_wine.json` | Verify no `extraction_prompt` or `extraction_hints` keys remain. (Confirmed clean — 52 `extraction_hint` fields, 0 `extraction_prompt`.) |

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-1.1a | `crawler/fixtures/whiskey_schema_optimized.json` | Replace with shared repo `schemas/whiskey.json` content (after S-1.1b cleanup). |
| C-1.1b | `crawler/fixtures/port_wine_schema_optimized.json` | Replace with shared repo `schemas/port_wine.json` content. |
| C-1.1c | `crawler/fixtures/brand_enrichment_schema.json` | Update inner `schema` blob to match shared repo `schemas/brand_default.json` (after S-1.1a). |
| C-1.1d | `crawler/fixtures/product_type_schemas.json` | Regenerate from shared repo schemas. This Django fixture wraps the raw schemas — must stay in sync. |

#### Owner: AI Service

| Task | File | Change | Status |
|------|------|--------|--------|
| A-1.1a | Prompt builder | Confirm it reads `extraction_hint` (singular, string). | **CONFIRMED — no change needed.** Reads `extraction_hint` with `extraction_prompt` fallback. |
| ~~A-1.1b~~ | ~~Schema loader~~ | ~~Handle both `extraction_hint` and `extraction_hints` during migration window.~~ | **REMOVED — not needed.** AI service has no schema loader. Schemas come via API request. Once S-1.1a standardizes the shared repo, all schemas will use `extraction_hint`. |

---

### 1.2 Dead top-level key: `extraction_hints`

`schema_builder.get_extraction_hints()` reads a top-level `extraction_hints` key from `ProductTypeSchema.schema`. This key does **not exist** in any schema (whiskey, port_wine, brand_default, or the Django fixtures). The method always returns `''`.

No callers outside the `SchemaBuilder` class and its tests reference this method.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-1.2a | `crawler/services/schema_builder.py` | Delete `get_extraction_hints()` (L155-170) and `aget_extraction_hints()` (L349-351). Dead code — the top-level key it reads doesn't exist. |
| C-1.2b | `crawler/tests/unit/test_schema_builder.py` | Delete `test_get_extraction_hints_returns_hints` and `test_get_extraction_hints_empty_for_unknown`. |

> **[AI SERVICE REVIEW]:** Agreed. Pure crawler-side cleanup.

---

## 2. OpenAPI Contract Gaps

The OpenAPI spec (`openapi/ai-enhancement-service.json`) defines the `/api/v2/extract/` contract. There are gaps in both directions.

### 2.1 Crawler sends fields not in spec

The crawler sends these fields that the OpenAPI spec does not define. They either need to be added to the spec (if the AI service uses them) or removed from the crawler (if it doesn't).

| Field | Sent by crawler | Purpose | Recommendation | AI Service Review |
|-------|----------------|---------|----------------|-------------------|
| `source_data.headings` | String (newline-joined page headings) | Gives AI context about page structure | **Add to spec** — useful for extraction quality | **AGREED** |
| `source_data.truncated` | Boolean (true when content was truncated) | Tells AI that content is incomplete | **Add to spec** — AI should know when context is partial | **AGREED** |
| `options.response_format` | `"json"` (conflict resolution only) | Forces JSON output from AI | ~~Add to spec~~ | **REJECTED — see below** |
| `options.temperature` | `0.1` (conflict resolution only) | Low temp for deterministic decisions | **Add to spec** — formalize what already works | **AGREED (already works)** |

> **[AI SERVICE REVIEW — `options.response_format`]:** Rejected. OpenAI provider hardcodes `{"type": "json_object"}` internally. Anthropic provider doesn't use this parameter. JSON output is an implementation detail of each provider, not a caller-controlled option. Exposing it creates a false contract — the caller thinks they're controlling the format, but the provider ignores it or already does it.
>
> **[AI SERVICE REVIEW — `options.temperature`]:** Already works via undocumented passthrough. Both providers read `request.options.get("temperature", 0.1)`. Formalizing it in the serializer just documents what already works.

#### Owner: AI Service

| Task | File | Change | Status |
|------|------|--------|--------|
| A-2.1a | `SourceData` serializer | Add optional `headings` field (`string`, nullable). Add optional `truncated` field (`boolean`, default `false`). | **ACCEPTED** |
| A-2.1b | `ExtractionOptions` serializer | Add optional `temperature` field (`number`, nullable, 0.0–2.0). | **ACCEPTED (temperature only, not response_format)** |
| A-2.1c | `openapi/ai-enhancement-service.json` | Regenerate after A-2.1a/b. | **ACCEPTED** |

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-2.1a | `crawler/services/ai_client_v2.py` | Stop sending `options.response_format`. It is ignored by the AI service — providers handle output format internally. |

---

### 2.2 Spec defines fields crawler doesn't send

These fields exist in the spec but the crawler never sends them. They represent integration opportunities.

| Field | Spec definition | Crawler status | Priority |
|-------|----------------|----------------|----------|
| `structured_hints` | Nullable object — pre-extracted deterministic data | **Not sent** — crawler merges deterministic data client-side after AI call | **P1 — see Section 3** |
| `options.schema_metadata` | Nullable object — top-level schema metadata (`confidence_rules`, `derivation_instructions`) | **Not sent** — these keys live in schema but aren't forwarded | **P1 — see note below** |
| `preferred_provider` | Enum: `openai`, `anthropic`, null | **Not sent** — crawler doesn't select provider | **P3 — nice to have** |

> **[AI SERVICE REVIEW]:** Agreed on priorities. All three are already implemented and functional on the AI service side — this is purely crawler adoption work.

> **[v1.2 CRAWLER AUDIT — `schema_metadata` promoted to P1]:** The `confidence_rules` and `derivation_instructions` in the schema tell the AI how to score confidence for explicitly stated vs. inferred vs. derived values, and how to derive numeric ratings from prose descriptions using calibration rules. Without forwarding these, the AI uses its own defaults, which may conflict with the crawler's `QualityAwareMerger` confidence expectations. This is a data quality issue — project priority #1. Implementing alongside structured hints maximizes extraction quality gains.

#### Owner: Crawler (when ready to adopt)

| Task | File | Change | Priority |
|------|------|--------|----------|
| C-2.2a | `crawler/services/ai_client_v2.py` | Send `structured_hints` in `_build_request()` and `_build_schema_request()`. See Section 3 for details. | P1 |
| C-2.2b | `crawler/services/ai_client_v2.py` | Send `options.schema_metadata` with `confidence_rules` and `derivation_instructions` from schema. Load via `SchemaBuilder`. | P1 |
| C-2.2c | `crawler/services/ai_client_v2.py` | Accept optional `preferred_provider` parameter, forward to API. | P3 |

---

### 2.3 Crawler expects response fields not in spec

The crawler reads these fields from the response, but the OpenAPI spec doesn't guarantee them.

| Field | Crawler reads | Purpose | Recommendation | AI Service Review |
|-------|--------------|---------|----------------|-------------------|
| `processing_time_ms` | `float` | Latency tracking, logging | **Add to spec** | **AGREED** — already tracked internally as `latency_ms` in `ExtractionResult`, just not exposed |
| `token_usage` | `object` (`input_tokens`, `output_tokens`) | Cost tracking | **Add to spec** | **AGREED** — already tracked internally as `TokenUsage` (`prompt_tokens`, `completion_tokens`, `total_tokens`), just not serialized |
| `is_list_page` | `boolean` | List page detection for multi-product logic | ~~Add to spec~~ | **REJECTED — see below** |
| `products[].confidence` | `float` (0.0–1.0) | Per-product overall confidence | **Add to spec** | **AGREED** — can be computed as mean of `field_confidences` |
| `products[].product_type` | `string` | Product type classification by AI | ~~Add to spec~~ | **REJECTED — see below** |
| `extraction_summary` | `object` | Top-level summary statistics | **Add to spec** | Undiscussed — see v1.2 note |

> **[AI SERVICE REVIEW — `is_list_page`]:** Rejected. This is a crawling/page-structure concept, not an extraction concept. The AI service returns `is_multi_product` (whether the AI detected multiple products in the content). Whether the page is a "list page" is the crawler's determination from its own page analysis, URL patterns, etc. The AI shouldn't be classifying page types.
>
> **[AI SERVICE REVIEW — `products[].product_type`]:** Rejected. This field was **intentionally removed** in the V2 architecture. The service is product-type agnostic by design — the caller sends the schema and already knows the product type. Re-adding it contradicts the V2 principle. The crawler should use its own `product_type` value, not ask the AI to echo it back.

> **[v1.2 CRAWLER AUDIT — `extraction_summary`]:** The OpenAPI spec defines `extraction_summary` on both `ExtractedProduct` (per-product) and `ExtractionResponse` (top-level). The crawler reads the top-level `extraction_summary` at `ai_client_v2.py:1269`. Neither was mentioned in v1.0/v1.1. This field is already in the OpenAPI spec, so no AI service change is needed — it just needs acknowledgement here.

> **[v1.2 CRAWLER AUDIT — `is_list_page` migration]:** The rejection is architecturally sound. However, `is_list_page` is used in 5+ crawler files (`smart_crawler.py`, `page_classifier.py`, `search_fetcher.py`, plus 20+ test references). The crawler already sets `is_list_page` from its own page analysis in `smart_crawler.py:260` — the AI response value was never the sole source. Migration should: (1) stop reading `is_list_page` from AI response, (2) keep the field on `ExtractionResultV2` dataclass as crawler-determined, (3) populate it from `SmartCrawler`'s own page analysis and/or `is_multi_product` from the AI response as a signal.

#### Owner: AI Service

| Task | File | Change | Status |
|------|------|--------|--------|
| A-2.3a | `ExtractionResponse` serializer | Add optional fields: `processing_time_ms` (`number`), `token_usage` (`object`, nullable with `prompt_tokens`/`completion_tokens`/`total_tokens`). | **ACCEPTED** |
| A-2.3b | `ExtractedProduct` serializer | Add optional field: `confidence` (`number`, 0.0–1.0). | **ACCEPTED** |
| A-2.3c | `openapi/ai-enhancement-service.json` | Regenerate after A-2.3a/b. | **ACCEPTED** |

> **Note on `token_usage` field naming:** The AI service tracks `prompt_tokens`/`completion_tokens`/`total_tokens` internally (matching OpenAI/Anthropic SDK naming). The spec proposed `input_tokens`/`output_tokens`. The response will use the internal naming (`prompt_tokens`, `completion_tokens`, `total_tokens`) for consistency with provider SDKs. The crawler should adapt its `_parse_response()` accordingly.

> **[v1.2 NOTE]:** The crawler currently stores `token_usage` as a raw dict and does not access individual keys. The naming change has no immediate impact, but C-2.3a should still align the type annotation `Dict[str, int]` to document the expected keys.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-2.3a | `crawler/services/ai_client_v2.py` | Update `_parse_response()` to read `token_usage.prompt_tokens`/`completion_tokens`/`total_tokens` (not `input_tokens`/`output_tokens`). Update `ExtractionResultV2.token_usage` type annotation to document expected keys. |
| C-2.3b | `crawler/services/ai_client_v2.py` | Stop reading `is_list_page` from AI response. Keep field on `ExtractionResultV2` dataclass — populate from crawler's own `SmartCrawler` page analysis and/or `is_multi_product`. Remove reads of `products[].product_type` — use crawler's own `product_type` value. |

---

### 2.4 `domain_context` — undocumented in v1.0/v1.1

> **[v1.2 CRAWLER AUDIT]:** The crawler actively sends `domain_context` to the AI service (`ai_client_v2.py:609,797`), loaded from `ProductTypeSchema` via `SchemaBuilder.get_domain_context()` or from `entity_hint`. The OpenAPI spec defines it as an optional `string` (nullable, max 5000 chars). Both sides already use it, but it was not mentioned in v1.0 or v1.1.

| Field | Sent by crawler | In OpenAPI spec | AI service uses it | Status |
|-------|----------------|-----------------|-------------------|--------|
| `domain_context` | Yes — loaded from schema or entity_hint | Yes — optional string | Yes — injected into prompt | **Already aligned — no changes needed.** |

No tasks required — both sides are already in agreement. Documented here for completeness.

---

## 3. Structured Hints Integration

> **[AI SERVICE REVIEW]:** This section describes the structured hints feature as a "P1 opportunity" to be built. **It is already fully implemented on the AI service side.** The only work is on the crawler side — start sending the hints.

### Already implemented in AI service:

- `structured_hints` field in `ExtractionRequestSerializer` with validation (50KB max, valid keys: `json_ld`, `open_graph`, `spec_table`, `meta_tags`, `source_confidence`)
- `build_structured_hints_section()` in `v2_extraction_prompts.py` formats hints into LLM prompt
- `hint_tracker.py` computes `hints_confirmed`/`hints_overridden`/`hints_extended` by comparing AI output against provided hints
- Response serializer returns all three counters
- Both OpenAI and Anthropic providers pass hints through to prompt formatting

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

### 3.1 Structured hints format mapping

> **[v1.2 CRAWLER AUDIT]:** The crawler's `StructuredDataExtractor` output and the AI service's expected `structured_hints` input use **different structures**. A translation layer is required.

**Crawler `StructuredExtractionResult` output** (field-grouped):
```python
{
    "fields": {"abv": 43.0, "name": "Lagavulin 16"},
    "confidences": {"abv": 0.95, "name": 0.95},
    "sources": {"abv": "json_ld", "name": "json_ld"},
    "json_ld_raw": {...}
}
```

**AI service expected `structured_hints` input** (source-grouped, valid keys: `json_ld`, `open_graph`, `spec_table`, `meta_tags`, `source_confidence`):
```python
{
    "json_ld": {"name": "Lagavulin 16", "abv": 43.0},
    "open_graph": {"name": "Lagavulin 16", "image_url": "https://..."},
    "spec_table": {"volume_ml": 700},
    "source_confidence": {"json_ld": 0.95, "open_graph": 0.90, "spec_table": 0.92}
}
```

The crawler's `sources` dict already tracks which extraction layer each field came from (`"json_ld"`, `"open_graph"`, `"spec_table"`, `"definition_list"`, `"breadcrumb"`). The translation inverts the grouping from field→source to source→fields.

**Mapping rules:**
- `"json_ld"` and `"json_ld_additional"` sources → `"json_ld"` key
- `"open_graph"` source → `"open_graph"` key
- `"spec_table"` source → `"spec_table"` key
- `"definition_list"` source → `"spec_table"` key (closest match — both are HTML key-value structures)
- `"breadcrumb"` source → `"meta_tags"` key (closest match — both are page-level metadata)
- `"source_confidence"` → aggregate per-source confidence (use the extractor's constants: JSON-LD=0.95, OG=0.90, table/DL=0.92, breadcrumb=0.80)

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-3a | `crawler/services/ai_client_v2.py` `_build_request()` | Accept optional `structured_hints: Dict[str, Any]` parameter. Add to payload as `"structured_hints": structured_hints` when present. |
| C-3b | `crawler/services/ai_client_v2.py` `_build_schema_request()` | Same as C-3a. |
| C-3c | `crawler/services/ai_client_v2.py` `extract()` | Accept optional `structured_hints` parameter, pass through to `_build_request()`. |
| C-3d | `crawler/services/ai_client_v2.py` `extract_with_schema()` | Accept optional `structured_hints` parameter, pass through to `_build_schema_request()`. |
| C-3e | Enrichment pipeline callers | Pass formatted `structured_hints` when calling `AIClientV2.extract()`. Exact call sites TBD based on enrichment consolidation progress. |
| C-3f | `crawler/services/ai_client_v2.py` `_parse_response()` | Read `hints_confirmed`, `hints_overridden`, `hints_extended` from response. Log them. Optionally expose via `ExtractionResultV2`. |
| C-3g | `crawler/services/enrichment_fetcher.py` | Add `_format_hints_for_api(result: StructuredExtractionResult) -> Dict[str, Any]` method to convert field-grouped extractor output to source-grouped format matching AI service's expected `structured_hints` keys. See mapping rules above. |

#### Owner: AI Service

| Task | File | Change | Status |
|------|------|--------|--------|
| ~~A-3a~~ | ~~Extraction view~~ | ~~Inject hints into prompt~~ | **ALREADY IMPLEMENTED.** `build_structured_hints_section()` in `v2_extraction_prompts.py` formats hints into LLM prompt. |
| ~~A-3b~~ | ~~Response builder~~ | ~~Populate hint counters~~ | **ALREADY IMPLEMENTED.** `hint_tracker.py` computes `hints_confirmed`/`hints_overridden`/`hints_extended` by comparing AI output against provided hints. |

#### Owner: Crawler (response handling)

See C-3f above.

---

## 4. Conflict Resolution Endpoint Gap

The crawler's `resolve_field_conflict()` method reuses `/api/v2/extract/` for conflict resolution by sending a prompt as `source_data.content` with `type: "text"`, plus non-standard `options.response_format` and `options.temperature` fields.

This works but is a misuse of the extraction endpoint — it's sending a prompt, not source content, and expecting a structured resolution, not extracted products.

### Options:
1. **Formalize in current endpoint** — add `temperature` to `ExtractionOptions` (Section 2.1). Minimum change.
2. **New endpoint** — `POST /api/v2/resolve-conflict/` with its own request/response schema. Cleaner but more work.

**Recommendation:** Option 1 for now. Conflict resolution is a low-volume operation (only triggered when two sources disagree on an identity field). A dedicated endpoint can come later if usage grows.

> **[AI SERVICE REVIEW]:** Agreed with Option 1. `temperature` will be formalized (A-2.1b). `response_format` is rejected — providers handle output format internally. The crawler should stop sending `response_format` (C-2.1a).
>
> Note: The crawler sends `type: "text"` for conflict resolution, but the AI service `TypeEnum` only accepts `cleaned_text`, `structured_html`, `raw_html`. The crawler should send `type: "cleaned_text"` instead.

#### Owner: AI Service

Tasks A-2.1b and A-2.1c cover this.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-4a | `crawler/services/ai_client_v2.py` `resolve_field_conflict()` | Change `type: "text"` to `type: "cleaned_text"`. Stop sending `options.response_format`. |

---

## 5. TypeEnum Deployed vs Spec

~~The OpenAPI spec defines `TypeEnum` as `["cleaned_text", "structured_html", "raw_html"]`. The deployed VPS (as of 2026-02-10) only accepts `raw_html` — the other two return 400.~~

> **[AI SERVICE REVIEW]:** This claim is **incorrect**. The AI service serializer accepts all three types:
> ```python
> TYPE_CHOICES = [
>     ("cleaned_text", "Cleaned Text"),
>     ("structured_html", "Structured HTML"),
>     ("raw_html", "Raw HTML"),
> ]
> ```
> All three pass validation. There is no code that rejects `cleaned_text` or `structured_html`. If the crawler received 400 errors, the cause was elsewhere (authentication, content format, missing required fields, etc.) — not the type enum.
>
> **Task A-5a is removed.** No fix needed.

#### Owner: AI Service

~~| Task | File | Change |~~
~~|------|------|--------|~~
~~| A-5a | `SourceData` serializer / view | Accept `cleaned_text` and `structured_html` content types as defined in the spec. |~~

**No changes needed.** All three types already accepted.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-5a | Debug investigation | If 400 errors occur when sending `cleaned_text`, capture the full error response body. The issue is likely missing required fields or malformed payload, not the type enum. |

---

## 6. Schema Consumption Strategy

### Crawler

The crawler loads schemas into `ProductTypeSchema` Django model via `python manage.py loaddata`. The fixture files wrap the raw schema in Django fixture format (`model`, `pk`, `fields.schema`).

**Strategy:** The crawler repo keeps its Django fixture files but they are **generated from** the shared repo schemas. A build step or management command wraps `schemas/whiskey.json` → `crawler/fixtures/product_type_schemas.json`.

#### Owner: Crawler

| Task | File | Change |
|------|------|--------|
| C-6a | New management command | `sync_schemas_from_repo` — reads raw JSON from a configurable path (default: `../spiritswise-schemas/schemas/`), wraps in Django fixture format, writes to `crawler/fixtures/product_type_schemas.json`. |
| C-6b | `requirements.txt` or git submodule | Add `spiritswise-schemas` as a dependency (git submodule, pip package, or simple file copy in CI). Mechanism TBD based on deployment pipeline. |

### AI Enhancement Service

> **[AI SERVICE REVIEW]:** The AI service does **not** load schemas from files. It receives the full schema in every API request from the caller. The `fixtures/` files in the AI service repo are **test data only** (used by E2E tests). There is no schema loader and none is needed.
>
> The schema is a required field in the request body:
> ```python
> if not schema:
>     raise ValueError("Schema is required but was not provided.")
> ```
>
> **Tasks A-6a and A-6b are removed.** The architecture is API-driven, not file-driven.

~~#### Owner: AI Service~~

~~| Task | File | Change |~~
~~|------|------|--------|~~
~~| A-6a | Schema loader | Read schemas from shared repo path. |~~
~~| A-6b | Dependency | Add `spiritswise-schemas` as a dependency. |~~

**No changes needed.** AI service receives schemas via API. Test fixtures can optionally be synced from the shared repo but this is not a functional requirement.

---

## 7. Implementation Priority (Revised)

| Priority | Tasks | Rationale | Status |
|----------|-------|-----------|--------|
| **P0 — Schema sync** | S-1.1a–c, C-1.1a–d | Eliminate key name inconsistencies and stale `extraction_prompt` keys. Prerequisite for everything else. | AI service confirmed — no AI changes needed |
| ~~P0 — TypeEnum fix~~ | ~~A-5a~~ | ~~Unblocks E2E testing~~ | **REMOVED — all three types already accepted. Crawler should debug 400 errors separately.** |
| **P1 — OpenAPI alignment (request)** | A-2.1a–c | Add `headings`, `truncated`, `temperature` to spec. | AI service work needed |
| **P1 — OpenAPI alignment (response)** | A-2.3a–c | Expose `processing_time_ms`, `token_usage`, per-product `confidence`. | AI service work needed |
| **P1 — Crawler contract fixes** | C-2.1a, C-2.3a–b, C-4a | Stop sending `response_format`. Fix `type: "text"` → `"cleaned_text"`. Migrate `is_list_page` to crawler-determined. Align `token_usage` field names. | Crawler-only |
| **P1 — Dead code cleanup** | C-1.2a–b | Remove dead `get_extraction_hints()` method. | Crawler-only |
| **P1 — Structured hints adoption** | C-3a–g | Start sending hints. Build format translation (C-3g). **AI service side already fully implemented.** | Crawler-only |
| **P1 — Schema metadata forwarding** | C-2.2b | Forward `confidence_rules`/`derivation_instructions` to AI service. Directly impacts extraction confidence accuracy. | Crawler-only |
| **P3 — Provider selection** | C-2.2c | Nice to have — allows crawler to prefer Anthropic vs OpenAI per request. | Crawler-only |
| **P3 — Conflict endpoint** | Future | Dedicated endpoint for field conflict resolution. Low priority. | Future |

---

## 8. Noted Gaps (Low Priority / Informational)

### 8.1 `extraction_schema` redundancy

The OpenAPI request requires both `extraction_schema` (list of field name strings) AND `schema` (full field definitions). Field names can be derived from the schema objects, making `extraction_schema` potentially redundant. If the two lists diverge, behavior is undefined. The AI service should document which takes precedence, or the redundancy should be eliminated in a future API version.

### 8.2 Content length limits

The OpenAPI spec defines `maxLength: 100000` characters for `source_data.content`. The crawler's `ContentPreprocessor` enforces an 8000-token limit (~32,000 chars). These differ by ~3x. Not a bug — the API limit is a safety bound, the preprocessor limit is for token cost control — but worth noting for anyone debugging truncation issues.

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
| `extraction_prompt` | AI service (fallback) | Old key name, read as fallback by prompt builder | Yes (whiskey `awards`/`images` only — needs fix S-1.1b) |
| `min_confidence` | Crawler | Per-field confidence floor override (`FieldConstraintValidator`) | Yes |
| `structured_data_aliases` | Crawler | HTML element → field name mappings (`StructuredDataExtractor`) | Yes |
| `unit_conversions` | Crawler | Unit normalization rules (`StructuredDataExtractor`) | Yes |
| `minimum` / `maximum` | Crawler | Numeric bounds (`FieldConstraintValidator`) | Yes |
| `vocabulary_ref` | Crawler | Reference to `vocabularies` section (`SchemaBuilder`) | Yes |
| `items` | Both | Array item type | Yes |

### Request-level fields:

| Field | Consumer | Purpose | In OpenAPI spec? |
|-------|----------|---------|------------------|
| `source_data.content` | AI service | Page content to extract from | Yes |
| `source_data.type` | AI service | Content type enum | Yes |
| `source_data.source_url` | AI service | URL context for extraction | Yes |
| `source_data.headings` | AI service | Page structure context | No (pending A-2.1a) |
| `source_data.truncated` | AI service | Incomplete content flag | No (pending A-2.1a) |
| `domain_context` | AI service | Product-type context injected into prompt | Yes |
| `structured_hints` | AI service | Pre-extracted deterministic data | Yes |
| `extraction_schema` | AI service | List of field names to extract | Yes |
| `schema` | AI service | Full field definitions | Yes |
| `options.detect_multi_product` | AI service | Multi-product detection toggle | Yes |
| `options.max_products` | AI service | Max products to extract (1–50, default 20) | Yes |
| `options.temperature` | AI service | LLM temperature control | No (pending A-2.1b) |
| `options.schema_metadata` | AI service | Top-level schema metadata | Yes |
| `preferred_provider` | AI service | AI provider preference | Yes |

### Response-level fields:

| Field | Consumer | Purpose | In OpenAPI spec? |
|-------|----------|---------|------------------|
| `success` | Crawler | Request success flag | Yes |
| `is_multi_product` | Crawler | Multiple products detected | Yes |
| `product_count` | Crawler | Number of products | Yes |
| `products` | Crawler | Extracted product list | Yes |
| `products[].extracted_data` | Crawler | Field values | Yes |
| `products[].field_confidences` | Crawler | Per-field confidence | Yes |
| `products[].extraction_summary` | Crawler | Per-product stats | Yes |
| `products[].confidence` | Crawler | Overall product confidence | No (pending A-2.3b) |
| `extraction_summary` | Crawler | Top-level stats | Yes |
| `processing_time_ms` | Crawler | Latency tracking | No (pending A-2.3a) |
| `token_usage` | Crawler | Cost tracking (`prompt_tokens`/`completion_tokens`/`total_tokens`) | No (pending A-2.3a) |
| `error` | Crawler | Error message | Yes |
| `error_code` | Crawler | Machine-readable error code | Yes |
| `provider_used` | Crawler | Which AI provider served request | Yes |
| `was_fallback` | Crawler | Whether fallback provider was used | Yes |
| `fallback_reason` | Crawler | Why preferred provider failed | Yes |
| `overall_confidence` | Crawler | Weighted average confidence | Yes |
| `hints_provided` | Crawler | Whether hints were sent | Yes |
| `hints_confirmed` | Crawler | Hints confirmed by AI | Yes |
| `hints_overridden` | Crawler | Hints overridden by AI | Yes |
| `hints_extended` | Crawler | Fields beyond hints | Yes |

---

## Appendix B: AI Service Tasks Summary

Accepted tasks for the AI service:

| Task | Description | Section |
|------|-------------|---------|
| A-2.1a | Add `headings` (string, nullable) and `truncated` (boolean) to `SourceDataSerializer` | 2.1 |
| A-2.1b | Add `temperature` (number, nullable, 0.0–2.0) to `ExtractionOptionsSerializer` | 2.1 |
| A-2.1c | Regenerate `openapi.json` | 2.1 |
| A-2.3a | Add `processing_time_ms` (number) and `token_usage` (object) to `ExtractionResponseSerializer` | 2.3 |
| A-2.3b | Add `confidence` (number, 0.0–1.0) to `ExtractedProductSerializer` | 2.3 |
| A-2.3c | Regenerate `openapi.json` | 2.3 |

Removed tasks (already implemented or not needed):

| Task | Reason |
|------|--------|
| A-1.1b | No schema loader exists. Schemas come via API. |
| A-3a, A-3b | Structured hints already fully implemented. |
| A-5a | All three TypeEnum values already accepted. |
| A-6a, A-6b | No schema loader needed. API-driven architecture. |

---

## Appendix C: Crawler Tasks Summary

| Task | Description | Section | Priority |
|------|-------------|---------|----------|
| **P0 — Schema sync** | | | |
| S-1.1a | Rename `extraction_hints` → `extraction_hint` in `brand_default.json` | 1.1 | P0 |
| S-1.1b | Remove 2 stale `extraction_prompt` keys from `whiskey.json` | 1.1 | P0 |
| S-1.1c | Verify `port_wine.json` clean (confirmed) | 1.1 | P0 |
| C-1.1a | Replace crawler whiskey fixture with shared repo schema | 1.1 | P0 |
| C-1.1b | Replace crawler port_wine fixture with shared repo schema | 1.1 | P0 |
| C-1.1c | Update crawler brand fixture to match shared repo | 1.1 | P0 |
| C-1.1d | Regenerate `product_type_schemas.json` | 1.1 | P0 |
| **P1 — Contract fixes** | | | |
| C-1.2a | Delete dead `get_extraction_hints()` method | 1.2 | P1 |
| C-1.2b | Delete associated tests | 1.2 | P1 |
| C-2.1a | Stop sending `options.response_format` | 2.1 | P1 |
| C-2.3a | Align `token_usage` field names | 2.3 | P1 |
| C-2.3b | Migrate `is_list_page` to crawler-determined; remove `product_type` read | 2.3 | P1 |
| C-4a | Fix `type: "text"` → `"cleaned_text"`, remove `response_format` in conflict resolution | 4 | P1 |
| **P1 — Quality improvements** | | | |
| C-2.2b | Forward `schema_metadata` (`confidence_rules`, `derivation_instructions`) | 2.2 | P1 |
| C-3a–d | Add `structured_hints` parameter to AIClientV2 methods | 3 | P1 |
| C-3e | Pass formatted hints from enrichment pipeline | 3 | P1 |
| C-3f | Parse hint counters from response | 3 | P1 |
| C-3g | Build `_format_hints_for_api()` translation method | 3.1 | P1 |
| **P3** | | | |
| C-2.2c | Accept `preferred_provider` parameter | 2.2 | P3 |
| **Deferred** | | | |
| C-5a | Debug 400 errors on `cleaned_text` if they recur | 5 | As-needed |
| C-6a | Schema sync management command | 6 | When CI pipeline is defined |
| C-6b | Shared repo dependency mechanism | 6 | When CI pipeline is defined |
