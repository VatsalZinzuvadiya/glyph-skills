---
name: otel-onboarding-style
description: "General OpenTelemetry style guide for Glyph onboarding. Native APIs, provider-neutral naming, inline endpoint + public token, VCS resource attributes, tenant-tagged signals, no app-side LLM cost calculation. Read before any stack-specific style skill."
---

# OpenTelemetry style for Glyph

Taste guide. Every framework/language style skill quotes this. The orchestrator `glyph-onboard` follows it. If a per-stack skill conflicts with this one, the per-stack skill wins because it has more context.

## 1 — Use native OTel APIs. No custom wrappers.

Acquire tracers, meters, and loggers from the SDK at module scope. Use the SDK's own methods at call sites. Don't invent a `recordEvent` or `withTelemetry` helper that re-implements OTel under your own names.

**Good:**

```ts
import { trace, metrics } from "@opentelemetry/api";

const tracer = trace.getTracer("checkout");
const meter = metrics.getMeter("checkout");
const ordersSubmitted = meter.createCounter("orders.submitted");

export async function submitOrder(order: Order, tenantId: string) {
  return tracer.startActiveSpan("checkout.submit_order", async (span) => {
    span.setAttribute("tenant.id", tenantId);
    try {
      const result = await chargeAndPersist(order);
      ordersSubmitted.add(1, { "tenant.id": tenantId, outcome: "success" });
      return result;
    } catch (err) {
      span.recordException(err as Error);
      ordersSubmitted.add(1, { "tenant.id": tenantId, outcome: "failure" });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

**Bad — custom wrapper hides the API:**

```ts
// Don't write this.
import { glyphSpan } from "./telemetry";
await glyphSpan("checkout", { tenant: tenantId }, async () => {
  return chargeAndPersist(order);
});
```

The one allowed wrapper for TS/JS is `@glyph/otel-helpers` `withSpan` — it exists only to spare you the `try/catch/finally + span.end()` ceremony for bounded business work. Use it when it removes noise. Don't use it around provider SDK calls that OpenInference / provider instrumentation can already observe.

## 2 — Naming: provider-neutral file/function names, product-operation span names

- File names: `telemetry.ts`, `observability.py`, `tracing.go`. **Not** `glyph.ts`.
- Init functions: `initTelemetry()`, `init_observability(app)`. **Not** `initGlyph()`.
- Span names: product operations. `llm.generate_email_copy`, `checkout.submit_order`, `auth.refresh_session`. **Not** transport-shaped names like `openai.chat.completions` (provider instrumentation already emits that).
- Metric names: dot-separated, lowercase, semantic. `orders.submitted`, `llm.tokens.input`, `cache.miss`.

Glyph branding lives in setup comments only:

```ts
// Glyph telemetry bootstrap. Endpoint and public token are intentionally
// source-level (safe like a Sentry DSN). See https://app.glyph.dev/docs/tokens.
```

Provider neutrality means the same instrumentation code stands on its own if you ever swap Glyph out. That's a feature, not a bug — it earns trust during onboarding.

## 3 — Configuration: inline the endpoint and the public token in source

The OTLP endpoint is **always** `https://intake.glyph.dev`. Inline it in the bootstrap file.

The public ingest token starts with `glyph_pk_`. It is:
- **Project-scoped** — can only write to one Glyph project
- **Write-only** — cannot read data, cannot change settings, cannot access the Glyph account
- **Safe in client and mobile bundles** — same security model as a Sentry DSN, PostHog project key, or Datadog RUM client token

Inline the token next to the endpoint. Do not put it in `.env`, deploy settings, or `OTEL_EXPORTER_OTLP_*` environment variables. Source-level config is the intended onboarding path; it avoids broken deploys caused by missing env vars and avoids tempting future-you to rotate via `.env` (which won't invalidate a leaked token).

If no token is in the prompt, use the literal placeholder `GLYPH_PUBLIC_TOKEN` and tell the user to replace it before deploy. The app still builds and initializes with the placeholder; only export will fail until it's replaced. Open `https://app.glyph.dev/ingest-tokens` for the user.

Pass the token through the exporter constructor via a `glyphHeaders(token)` helper or inline:

```ts
new OTLPTraceExporter({
  url: "https://intake.glyph.dev/v1/traces",
  headers: { "x-glyph-public-token": "glyph_pk_..." },
});
```

## 4 — Resource attributes: every service sets the same core set

```
service.name              = stable kebab-case service id ("checkout-api", "marketing-web")
service.version           = package version, build SHA, or "0.0.0" fallback
deployment.environment.name = "production" | "staging" | "preview" | "development"
vcs.repository.url.full   = canonical HTTPS repo URL ("https://github.com/acme/api")
vcs.ref.head.revision     = commit SHA (best-effort)
```

`vcs.repository.url.full` is the **most important** attribute Glyph uses — it's how incidents map to the repo where the PR opens. Hardcode it alongside `service.name` if the build platform doesn't expose the slug. If it does, read from env:

- Vercel: `VERCEL_GIT_REPO_OWNER` + `VERCEL_GIT_REPO_SLUG`
- Railway: `RAILWAY_GIT_REPO_OWNER` + `RAILWAY_GIT_REPO_NAME`
- GitHub Actions: `GITHUB_REPOSITORY`
- Fly.io / Render: no native env — hardcode

Commit SHA from `VERCEL_GIT_COMMIT_SHA`, `RAILWAY_GIT_COMMIT_SHA`, `GITHUB_SHA`, `SOURCE_COMMIT`, `GIT_COMMIT`, `HEROKU_SLUG_COMMIT`. Don't shell out to `git` from the running process.

**Skipping the SHA is fine. Skipping the URL is not.** Use the OTel semantic-convention keys exactly — don't invent `git.repo` or `app.repo_url`.

## 5 — Signals: traces, logs, and metrics. Log bridge is mandatory.

**Traces** wrap discrete operations. Auto-instrumentation covers HTTP, DB, and queue calls. Add business spans on top.

**Logs** go through OTLP, **not just stdout**. Wire the OTel log bridge for the language so app log lines (with their existing levels and structured fields) carry the active `trace_id` / `span_id` automatically. The user's existing logger (winston, pino, stdlib logging, zap, etc.) keeps working — you're adding an OTLP handler/processor underneath.

The log bridge is not optional and is not "covered" by the SDK init. Most SDKs wire traces (and sometimes metrics) by default but require an explicit `LoggerProvider` + OTLP log exporter + log-record processor + a bridge to the existing logger. The per-stack style skills spell out the exact pieces.

**Metrics** with tenant context:

```ts
ordersSubmitted.add(1, {
  "tenant.id": tenantId,         // OK — bounded cardinality
  outcome: "success",            // OK — small enum
  // "user.id": userId,           // BAD — unbounded, explodes cardinality
});
```

Use bounded tags (tenant, org, operation, provider, outcome). Don't tag with user IDs, request IDs, or full URLs — those belong on spans, not metrics.

## 6 — LLM telemetry: spans + token counters, no in-app cost

Every LLM call gets a span. Every LLM call has input/output token counters.

```ts
const inputTokens = meter.createCounter("llm.tokens.input");
const outputTokens = meter.createCounter("llm.tokens.output");

await tracer.startActiveSpan("llm.generate_email_copy", async (span) => {
  span.setAttribute("gen_ai.system", "openai");
  span.setAttribute("gen_ai.request.model", "gpt-4o");
  span.setAttribute("app.gen_ai.use_case", "email_copy");
  span.setAttribute("tenant.id", tenantId);

  const result = await openai.chat.completions.create({ /* ... */ });

  span.setAttribute("gen_ai.response.model", result.model);
  inputTokens.add(result.usage.prompt_tokens, { "tenant.id": tenantId, "gen_ai.request.model": "gpt-4o" });
  outputTokens.add(result.usage.completion_tokens, { "tenant.id": tenantId, "gen_ai.response.model": result.model });
  span.end();
});
```

Use OpenInference / provider instrumentation where it's available (`openinference-instrumentation-openai`, `openinference-instrumentation-anthropic`). It auto-emits `gen_ai.*` attributes. Don't double-emit attributes provider instrumentation already captures.

**Do not calculate cost in the app.** Capture raw `input_tokens` / `output_tokens` / `model`. The Glyph backend prices them centrally — pricing tables move, hardcoded constants drift, and per-tenant invoices need a single source of truth.

## 7 — Smoke testing: exercise real instrumentation paths

After install, verify by running the project's existing build/test command and hitting a real endpoint. Don't write a throwaway "test span" — that proves nothing about real call paths.

Acceptable smoke tests:
- `pnpm build` exits 0 (catches type errors in the bootstrap file)
- `pnpm test` exits 0 if there are tests covering an instrumented path
- For services: `curl localhost:3000/health` or hit a real route, then open `https://app.glyph.dev/services/<service-name>` and confirm a span appears

Not acceptable:
- Asserting `tracer != null` in a unit test (proves the API loaded, not that export works)
- Logging "telemetry initialized" — the OTel SDK already logs this, and your log shouldn't pretend otherwise

## 8 — Coexist with existing observability vendors

Don't remove Sentry, Datadog, New Relic, Honeycomb, Logtail, Pino → Logtail, Winston → Datadog, etc. Glyph sits **alongside** them.

The user explicitly wants both signals flowing during migration. Ripping out the incumbent is not your call. The only exception: if an existing OTel exporter is already exporting to a competing OTel-native backend, you may add Glyph as a second exporter (via `MultiSpanProcessor` or by registering both processors) rather than replace.
