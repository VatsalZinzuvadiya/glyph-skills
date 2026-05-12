---
name: otel-python-style
description: "Python OpenTelemetry style for Glyph: module-scope tracer/meter acquisition, tracer.start_as_current_span as decorator and context manager, OTLP log bridge via LoggerProvider + LoggingHandler + LoggingInstrumentor, BatchLogRecordProcessor flushed on shutdown, gen_ai.* token counters."
---

# OTel style: Python

Read `otel-onboarding-style` first. Use this skill for any Python service: Flask, Django, Celery workers, plain CLIs, AI agent scripts. For FastAPI specifically, use `otel-fastapi-style`. For LiveKit agents, use `otel-livekit-style`.

## Bootstrap

Centralize the SDK setup in one module called once at process start. Bootstrap must run before the framework imports — top of `main.py`, top of the entrypoint, or via `python -X importtime ...` if you want strict ordering.

```python
# observability.py
import os
import logging
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk._logs import LoggerProvider, LoggingHandler
from opentelemetry.sdk._logs.export import BatchLogRecordProcessor
from opentelemetry._logs import set_logger_provider
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter
from opentelemetry.exporter.otlp.proto.http._log_exporter import OTLPLogExporter
from opentelemetry.instrumentation.logging import LoggingInstrumentor

GLYPH_OTLP_ENDPOINT = "https://intake.glyph.dev"
GLYPH_PUBLIC_TOKEN = "glyph_pk_..."  # replace before deploy

HEADERS = {"x-glyph-public-token": GLYPH_PUBLIC_TOKEN}

_initialized = False


def init_observability() -> None:
    global _initialized
    if _initialized:
        return

    resource = Resource.create({
        "service.name": "ingest-worker",
        "service.version": os.getenv("APP_VERSION", "0.0.0"),
        "deployment.environment.name": os.getenv("APP_ENV", "development"),
        "vcs.repository.url.full": "https://github.com/acme/ingest-worker",
        "vcs.ref.head.revision": os.getenv("GITHUB_SHA", ""),
    })

    tracer_provider = TracerProvider(resource=resource)
    tracer_provider.add_span_processor(BatchSpanProcessor(
        OTLPSpanExporter(endpoint=f"{GLYPH_OTLP_ENDPOINT}/v1/traces", headers=HEADERS)
    ))
    trace.set_tracer_provider(tracer_provider)

    metric_reader = PeriodicExportingMetricReader(
        OTLPMetricExporter(endpoint=f"{GLYPH_OTLP_ENDPOINT}/v1/metrics", headers=HEADERS)
    )
    metrics.set_meter_provider(MeterProvider(resource=resource, metric_readers=[metric_reader]))

    logger_provider = LoggerProvider(resource=resource)
    logger_provider.add_log_record_processor(BatchLogRecordProcessor(
        OTLPLogExporter(endpoint=f"{GLYPH_OTLP_ENDPOINT}/v1/logs", headers=HEADERS)
    ))
    set_logger_provider(logger_provider)

    handler = LoggingHandler(level=logging.INFO, logger_provider=logger_provider)
    logging.getLogger().addHandler(handler)
    logging.getLogger().setLevel(logging.INFO)

    LoggingInstrumentor().instrument(set_logging_format=False)

    _initialized = True


def shutdown_observability() -> None:
    """Flush exporters before process exit. Critical for short-lived CLIs / workers."""
    trace.get_tracer_provider().shutdown()
    metrics.get_meter_provider().shutdown()
```

Guard against double-init for processes that fork (uvicorn workers, gunicorn, Celery prefork). The `_initialized` flag works for in-process re-entry; forked processes start fresh.

## Bounded work

`tracer.start_as_current_span` doubles as a decorator and a context manager:

```python
from opentelemetry import trace, metrics

tracer = trace.get_tracer(__name__)
meter = metrics.get_meter(__name__)
ingested = meter.create_counter("events.ingested")


@tracer.start_as_current_span("ingest.process_event")
async def process_event(event: dict, tenant_id: str):
    span = trace.get_current_span()
    span.set_attribute("tenant.id", tenant_id)
    span.set_attribute("event.type", event["type"])
    try:
        await persist(event)
        ingested.add(1, {"tenant.id": tenant_id, "outcome": "success"})
    except Exception as exc:
        span.record_exception(exc)
        ingested.add(1, {"tenant.id": tenant_id, "outcome": "failure"})
        raise
```

For dynamic span names use the context manager form:

```python
with tracer.start_as_current_span(f"ingest.{event['type']}") as span:
    span.set_attribute("tenant.id", tenant_id)
    ...
```

Module-scope `tracer` and `meter`. Don't reacquire on every call.

## Error handling

Record exceptions, set error status, re-raise. The `Status` / `StatusCode` import is awkward but mandatory for proper error coloring:

```python
from opentelemetry.trace import Status, StatusCode

try:
    risky()
except Exception as exc:
    span.record_exception(exc)
    span.set_status(Status(StatusCode.ERROR, str(exc)))
    raise
```

`@tracer.start_as_current_span` records exceptions automatically when used as a decorator. Manual recording is for `with` blocks.

## Logs

The OTel log bridge is wired in `init_observability()`. Existing `logging` calls already flow through it:

```python
import logging
log = logging.getLogger(__name__)

log.info("event_processed", extra={"tenant.id": tenant_id, "event.id": event_id})
```

The `LoggingInstrumentor` injects `trace_id` / `span_id` into the record. The `LoggingHandler` ships it to Glyph via OTLP.

Mistakes to avoid:
- `logging.basicConfig(...)` after `init_observability()` — it replaces handlers, dropping the OTLP handler.
- Configuring loggers via `dictConfig` without including the OTLP handler.
- Setting the root logger level to `WARNING` — the OTLP handler can't surface what the root filter drops.

## Short-lived processes: flush before exit

For CLIs, Celery tasks, AWS Lambda, scheduled jobs — anything that exits within seconds of starting — call `shutdown_observability()` before the process terminates, or wire it into `atexit`:

```python
import atexit
init_observability()
atexit.register(shutdown_observability)
```

Without this, `BatchLogRecordProcessor` and `BatchSpanProcessor` drop the last batch when the process exits.

## Metrics

Bounded tags only — tenant, operation, outcome, provider, model. Never user IDs or request IDs on metrics; those belong on spans.

```python
events_ingested = meter.create_counter(
    "events.ingested",
    unit="event",
    description="Events accepted by the ingestion worker.",
)
ingestion_latency = meter.create_histogram(
    "ingest.latency",
    unit="s",
    description="End-to-end ingestion latency.",
)
```

## LLM telemetry

Use OpenInference where available (`openinference-instrumentation-openai`, etc.). If not:

```python
input_tokens = meter.create_counter("llm.tokens.input")
output_tokens = meter.create_counter("llm.tokens.output")

with tracer.start_as_current_span("llm.classify_intent") as span:
    span.set_attribute("gen_ai.system", "openai")
    span.set_attribute("gen_ai.request.model", "gpt-4o")
    span.set_attribute("app.gen_ai.use_case", "intent_classification")
    span.set_attribute("tenant.id", tenant_id)

    response = client.chat.completions.create(...)

    span.set_attribute("gen_ai.response.model", response.model)
    input_tokens.add(response.usage.prompt_tokens, {
        "tenant.id": tenant_id, "gen_ai.request.model": "gpt-4o"
    })
    output_tokens.add(response.usage.completion_tokens, {
        "tenant.id": tenant_id, "gen_ai.response.model": response.model
    })
```

No cost calculation in the app.

## Smoke testing

For a worker:
```bash
python -m ingest_worker --once
```

For a CLI:
```bash
my-cli --help    # exercises init, not real telemetry
my-cli ingest test.json   # exercises real path
```

Then open `https://app.glyph.dev/services/<service-name>`.

## Anti-patterns

- Don't reacquire `trace.get_tracer(...)` in every function — module-scope, once.
- Don't `logging.basicConfig` after init.
- Don't gate init behind `if __name__ == "__main__":` only — Celery and gunicorn import the module, they don't run it as main.
- Don't `OTEL_EXPORTER_OTLP_ENDPOINT` via env. Inline.
- Don't add `try/except` around `init_observability()`. Let it fail.
- Don't write a custom `log_with_span(span, level, msg)` helper. Use stdlib `logging` — the bridge handles correlation.
