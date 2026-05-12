---
name: otel-fastapi-style
description: "FastAPI OpenTelemetry style for Glyph: FastAPIInstrumentor.instrument_app for native middleware, centralized init_observability(app) called before traffic, module-scope tracer/meter, OTLP log bridge via LoggingHandler + LoggingInstrumentor, gen_ai.* token counters, no in-app LLM cost."
---

# OTel style: FastAPI

Read `otel-onboarding-style` and `otel-python-style` first.

## Native instrumentation, not custom middleware

Use `FastAPIInstrumentor.instrument_app(app)`. Don't write a manual `BaseHTTPMiddleware` to extract span context — the native instrumentor already does context propagation, parent-span linking, route templating, and exception recording.

```python
# observability.py
import os
from fastapi import FastAPI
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
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.logging import LoggingInstrumentor
import logging

GLYPH_OTLP_ENDPOINT = "https://intake.glyph.dev"
GLYPH_PUBLIC_TOKEN = "glyph_pk_..."  # replace before deploy

HEADERS = {"x-glyph-public-token": GLYPH_PUBLIC_TOKEN}


def init_observability(app: FastAPI) -> None:
    resource = Resource.create({
        "service.name": "orders-api",
        "service.version": os.getenv("APP_VERSION", "0.0.0"),
        "deployment.environment.name": os.getenv("APP_ENV", "development"),
        "vcs.repository.url.full": "https://github.com/acme/orders-api",
        "vcs.ref.head.revision": os.getenv("RAILWAY_GIT_COMMIT_SHA", ""),
    })

    # Traces
    tracer_provider = TracerProvider(resource=resource)
    tracer_provider.add_span_processor(
        BatchSpanProcessor(
            OTLPSpanExporter(
                endpoint=f"{GLYPH_OTLP_ENDPOINT}/v1/traces",
                headers=HEADERS,
            )
        )
    )
    trace.set_tracer_provider(tracer_provider)

    # Metrics
    metric_reader = PeriodicExportingMetricReader(
        OTLPMetricExporter(
            endpoint=f"{GLYPH_OTLP_ENDPOINT}/v1/metrics",
            headers=HEADERS,
        )
    )
    metrics.set_meter_provider(MeterProvider(resource=resource, metric_readers=[metric_reader]))

    # Logs — the bridge that's easy to forget.
    logger_provider = LoggerProvider(resource=resource)
    logger_provider.add_log_record_processor(
        BatchLogRecordProcessor(
            OTLPLogExporter(
                endpoint=f"{GLYPH_OTLP_ENDPOINT}/v1/logs",
                headers=HEADERS,
            )
        )
    )
    set_logger_provider(logger_provider)

    handler = LoggingHandler(level=logging.INFO, logger_provider=logger_provider)
    logging.getLogger().addHandler(handler)
    logging.getLogger().setLevel(logging.INFO)

    LoggingInstrumentor().instrument(set_logging_format=False)

    # FastAPI native middleware — does context propagation, route templating, exception recording.
    FastAPIInstrumentor.instrument_app(app)
```

## Entrypoint

Call `init_observability(app)` before the app handles any traffic — before `uvicorn` starts, before any route is registered if possible:

```python
# main.py
from fastapi import FastAPI
from observability import init_observability

app = FastAPI(title="Orders API")
init_observability(app)

# Routes can be imported after init — instrumentation patches them when they register.
from routes import orders, users
app.include_router(orders.router)
app.include_router(users.router)
```

## Bounded business work

Acquire module-scope tracer/meter once. Use `tracer.start_as_current_span` as a decorator on async handlers and helper functions:

```python
# routes/orders.py
from opentelemetry import trace, metrics

tracer = trace.get_tracer(__name__)
meter = metrics.get_meter(__name__)
orders_submitted = meter.create_counter("orders.submitted")


@tracer.start_as_current_span("checkout.submit_order")
async def submit_order(order: Order, tenant_id: str):
    span = trace.get_current_span()
    span.set_attribute("tenant.id", tenant_id)
    try:
        result = await charge_and_persist(order)
        orders_submitted.add(1, {"tenant.id": tenant_id, "outcome": "success"})
        return result
    except Exception as exc:
        span.record_exception(exc)
        orders_submitted.add(1, {"tenant.id": tenant_id, "outcome": "failure"})
        raise
```

The FastAPI instrumentor adds a parent span for the incoming request — your `submit_order` span nests inside it naturally.

## LLM call sites

Use OpenInference where it covers your provider (`openinference-instrumentation-openai`, `openinference-instrumentation-anthropic`). It auto-emits `gen_ai.*` attributes and the token-usage span events.

Wrap the **product operation** that contains the LLM call:

```python
@tracer.start_as_current_span("llm.generate_email_subject")
async def generate_email_subject(prompt: str, tenant_id: str) -> str:
    span = trace.get_current_span()
    span.set_attribute("app.gen_ai.use_case", "email_subject")
    span.set_attribute("tenant.id", tenant_id)
    response = await openai.chat.completions.create(...)  # nested OpenInference span
    return response.choices[0].message.content
```

Add token counters only if OpenInference doesn't cover the provider:

```python
input_tokens = meter.create_counter("llm.tokens.input")
output_tokens = meter.create_counter("llm.tokens.output")

input_tokens.add(usage.prompt_tokens, {
    "tenant.id": tenant_id,
    "gen_ai.request.model": "gpt-4o",
})
output_tokens.add(usage.completion_tokens, {
    "tenant.id": tenant_id,
    "gen_ai.response.model": response.model,
})
```

No app-side cost calculation. Glyph backend prices centrally.

## Coexistence with Sentry

If the app uses `sentry-sdk`, leave it alone. Sentry's FastAPI integration and the OTel FastAPI instrumentor coexist — both wrap the request handler, both record exceptions, both work.

The only thing to watch for: if Sentry is configured with `traces_sample_rate > 0`, its tracing may compete with OTel for context propagation. Set `sentry_sdk.init(traces_sample_rate=0, ...)` if you want OTel to own tracing. Don't make that change unilaterally — surface it to the user.

## Smoke testing

```bash
uvicorn main:app --reload
curl localhost:8000/health
```

Open `https://app.glyph.dev/services/orders-api` and confirm the span for the health request appears with `vcs.repository.url.full` set.

## Anti-patterns

- Don't write a `BaseHTTPMiddleware` that starts a span on `__call__`. The instrumentor does this with full context.
- Don't set `OTEL_EXPORTER_OTLP_ENDPOINT` in `.env`. Inline in `observability.py`.
- Don't `logging.basicConfig(...)` after `init_observability` — it removes the `LoggingHandler` you just attached.
- Don't decorate every function with `@tracer.start_as_current_span`. Only decorate domain seams; let auto-instrumentation cover transport.
- Don't pass `instrument_app(app, excluded_urls=...)` to hide errors. Fix the errors instead.
