# Findings: Why Langfuse scores aren't showing up via OTel span attributes

## Symptom

`DatasetItemRunner.setScoreAttribute()` sets `langfuse.score.<name>`,
`langfuse.score.<name>.dataType`, and `langfuse.score.<name>.comment` on the
`dataset-item-run` root span before it's exported over OTLP to
`https://us.cloud.langfuse.com/api/public/otel/v1/traces`. Traces, inputs,
outputs, sessions, and tags from the same span all show up correctly in the
Langfuse dashboard — but the scores never appear on the trace.

## Root cause

This is a Langfuse backend limitation, not a bug in this repo's attribute
naming or formatting. Langfuse's OTLP ingestion endpoint currently has **no
score-handling logic at all**:

- Tracked as an open (unimplemented) feature request:
  [langfuse/langfuse discussion #14652 — "Map `langfuse.score.*` span
  attributes to scores on the OTLP ingestion
  path"](https://github.com/orgs/langfuse/discussions/14652) (opened
  2026-06-30).
- Per that discussion, the backend's `OtelIngestionProcessor` has no score
  handling, and `attributes.ts` defines no `langfuse.score.*` keys at all.
  Any `langfuse.score.*` attribute we send over OTLP rides along as an
  unrecognized attribute and is silently dropped — it never becomes a score
  row, regardless of exact key spelling (`.dataType` vs `.data_type`, etc.).
- Confirmed against Langfuse's own docs: the official ["Ingest experiment
  spans with
  OpenTelemetry"](https://langfuse.com/integrations/native/opentelemetry/experiments)
  guide does **not** mention attribute-based scoring at all. It instead
  instructs callers to attach scores via the **Scores API**
  (`POST /api/public/scores`), using the root span's `traceId` as `traceId`
  and its `spanId` as `observationId`.

So the fix isn't a different attribute name — attribute-based scoring isn't
wired up on the ingestion path yet for *any* client.

## Why the Python SDK's `span.score()` "just works"

The Python snippet below (using the official `langfuse` package) does appear
to score spans successfully:

```python
with langfuse.start_as_current_observation(as_type="span", name="my-operation") as span:
    span.score(name="correctness", value=0.9, data_type="NUMERIC", comment="Factually correct")
    span.score_trace(name="overall_quality", value=0.95, data_type="NUMERIC")
```

This does **not** contradict the finding above. `span.score()` is not a thin
wrapper over `set_attribute()` — the Langfuse Python SDK (v3+) is a full
client. When `.score()` is called, the SDK captures the current span's
`trace_id` / `observation_id` from OTel context and sends a dedicated
`score-create` event through Langfuse's **ingestion API**
(`/api/public/ingestion`, the same backend path the plain `/api/public/scores`
Scores API and `create_score()` use) — entirely separate from the generic
OTLP attribute mapper that silently drops unknown attributes.

If you bypassed the Langfuse Python SDK and instead used vanilla
`opentelemetry-sdk` + a generic `OTLPSpanExporter`, manually calling
`span.set_attribute("langfuse.score.correctness", 0.9)` and exporting to the
same `/api/public/otel/v1/traces` endpoint, it would fail identically to the
Java code in this repo — the gap is server-side, not SDK/language-side.

## Could we do this from Python instead?

Yes, but only by using the **official `langfuse` Python package** as a real
client (`get_client()` / `Langfuse(...)`), not by having a Python process
manually set OTel span attributes and push them over generic OTLP — that path
hits the exact same unimplemented backend logic described above.

A Python option would look like: after the Java app finishes an item and
emits its `traceId` (already logged/returned via `RunResult`), a Python
script calls:

```python
langfuse.create_score(
    trace_id=trace_id,
    observation_id=observation_id,  # the itemSpan's OTel spanId
    name="execution_success",
    value=1,
    data_type="BOOLEAN",
)
```

This works, but it means running a second language/runtime and a
cross-process handoff of `traceId`/`spanId` purely to make one HTTP call that
Java's `java.net.http.HttpClient` (already used in `HttpUtil`) can make just
as easily. There's no functional advantage to introducing Python here — the
Java app already knows `itemSpan.getSpanContext().getTraceId()` /
`.getSpanId()` and already has `HttpUtil.sendPostRequest()` wired up with
Langfuse auth and rate limiting.

## Recommended path (not yet implemented)

Keep the `langfuse.score.*` span attributes for local debugging (harmless,
just currently a no-op on ingestion), and additionally POST each score
directly to `POST /api/public/scores` from `DatasetItemRunner`, using:

- `traceId` = `itemSpan.getSpanContext().getTraceId()` (already computed)
- `observationId` = `itemSpan.getSpanContext().getSpanId()`
- `id` = the existing deterministic `score.id()` (idempotent upsert on
  re-run, same property the current attribute-based code already relies on)
- `name`, `value`, `dataType`, `comment` = from `EvaluationScore`

This mirrors exactly what `span.score()` does internally in the Python SDK,
using infrastructure (`HttpUtil`, `EvaluationScore`) that already exists in
this codebase.
