---
name: otel-nextjs-style
description: "Next.js/Vercel OpenTelemetry style for Glyph: instrumentation.ts entrypoint, @vercel/otel bootstrap, native @opentelemetry/api call sites, inline endpoint + public ingest token, explicit logRecordProcessor for OTLP logs, no raw NodeSDK replacement."
---

# OTel style: Next.js / Vercel

Read `otel-onboarding-style` first.

## Bootstrap: `instrumentation.ts` with `@vercel/otel`

Use `@vercel/otel` as the bootstrap. Do not substitute a raw `@opentelemetry/sdk-node` / `NodeSDK` setup unless the repo already uses that architecture and you're extending it — `sdk-node` breaks Next's webpack bundling and misses framework-provided instrumentation (route handlers, edge runtime, fetch).

```ts
// instrumentation.ts
import { registerOTel, OTLPHttpJsonTraceExporter } from "@vercel/otel";
import { OTLPLogExporter } from "@opentelemetry/exporter-logs-otlp-http";
import { SimpleLogRecordProcessor } from "@opentelemetry/sdk-logs";
import { OTLPMetricExporter } from "@opentelemetry/exporter-metrics-otlp-http";

const GLYPH_OTLP_ENDPOINT = "https://intake.glyph.dev";
const GLYPH_PUBLIC_TOKEN = "glyph_pk_..."; // replace before deploy

const headers = { "x-glyph-public-token": GLYPH_PUBLIC_TOKEN };

export function register() {
  registerOTel({
    serviceName: "marketing-web",
    attributes: {
      "service.version": process.env.npm_package_version ?? "0.0.0",
      "deployment.environment.name": process.env.VERCEL_ENV ?? "development",
      "vcs.repository.url.full":
        process.env.VERCEL_GIT_REPO_OWNER && process.env.VERCEL_GIT_REPO_SLUG
          ? `https://github.com/${process.env.VERCEL_GIT_REPO_OWNER}/${process.env.VERCEL_GIT_REPO_SLUG}`
          : "https://github.com/acme/marketing-web",
      "vcs.ref.head.revision": process.env.VERCEL_GIT_COMMIT_SHA ?? "",
    },
    traceExporter: new OTLPHttpJsonTraceExporter({
      url: `${GLYPH_OTLP_ENDPOINT}/v1/traces`,
      headers,
    }),
    // v2 of @vercel/otel — for v1 use `logRecordProcessor` (singular).
    logRecordProcessors: [
      new SimpleLogRecordProcessor(
        new OTLPLogExporter({
          url: `${GLYPH_OTLP_ENDPOINT}/v1/logs`,
          headers,
        }),
      ),
    ],
    metricReader: undefined, // pass an OTLP metric reader if you emit business metrics
  });
}
```

**Check the installed `@vercel/otel` major version.** v1 uses `logRecordProcessor` (singular); v2 uses `logRecordProcessors` (array). Picking the wrong option name silently drops logs — they neither error nor emit.

## Route handler call sites

Use `@opentelemetry/api` directly. Acquire tracer/meter at module scope. Use auto-instrumentation where it applies (HTTP, fetch, DB clients via instrumentation packages); add business spans only where auto-instrumentation is blind.

```ts
// app/api/checkout/route.ts
import { NextResponse } from "next/server";
import { trace, metrics } from "@opentelemetry/api";

const tracer = trace.getTracer("checkout");
const meter = metrics.getMeter("checkout");
const ordersSubmitted = meter.createCounter("orders.submitted");

export async function POST(req: Request) {
  const tenantId = req.headers.get("x-tenant-id") ?? "anonymous";

  return tracer.startActiveSpan("checkout.submit_order", async (span) => {
    span.setAttribute("tenant.id", tenantId);
    try {
      const body = await req.json();
      const result = await processOrder(body);
      ordersSubmitted.add(1, { "tenant.id": tenantId, outcome: "success" });
      return NextResponse.json(result);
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

Or use `@glyph/otel-helpers` `withSpan` to skip the `try/catch/finally` boilerplate:

```ts
import { withSpan } from "@glyph/otel-helpers";

export async function POST(req: Request) {
  return withSpan(tracer, "checkout.submit_order", async (span) => {
    const tenantId = req.headers.get("x-tenant-id") ?? "anonymous";
    span.setAttribute("tenant.id", tenantId);
    const body = await req.json();
    return NextResponse.json(await processOrder(body));
  });
}
```

`withSpan` records exceptions, sets error status, and ends the span automatically.

## Logging

Use `@opentelemetry/api-logs` for structured app logs that should reach Glyph. Don't replace `console.*` everywhere — keep it for local dev hints — but log domain events through the OTel logger.

```ts
import { logs } from "@opentelemetry/api-logs";

const logger = logs.getLogger("checkout");

logger.emit({
  severityText: "INFO",
  body: "order_submitted",
  attributes: {
    "tenant.id": tenantId,
    "order.id": orderId,
    "order.currency": "INR",
  },
});
```

The active span's `trace_id` and `span_id` attach automatically because the call happens inside `startActiveSpan`. Don't manually attach them.

If the app uses `pino` or `winston`, add `@opentelemetry/instrumentation-pino` or `@opentelemetry/instrumentation-winston` so existing log calls get `trace_id` injection — don't ask the user to rewrite their loggers.

## LLM call sites

Use OpenInference for the provider SDK. Don't re-wrap calls that already get instrumented:

```ts
// Don't wrap this in a manual span — `openinference-instrumentation-openai`
// already emits the span with gen_ai.* attributes.
const completion = await openai.chat.completions.create({ /* ... */ });
```

Wrap the **product operation** that contains the LLM call, not the call itself:

```ts
await tracer.startActiveSpan("llm.generate_email_subject", async (span) => {
  span.setAttribute("app.gen_ai.use_case", "email_subject");
  span.setAttribute("tenant.id", tenantId);
  const completion = await openai.chat.completions.create({ /* ... */ });
  return completion.choices[0].message.content;
});
```

The OpenInference span nests inside; provider attributes (`gen_ai.system`, `gen_ai.request.model`, token counts) come from it, your application context (`app.gen_ai.use_case`, `tenant.id`) comes from yours. No duplication.

## Edge runtime

For routes with `export const runtime = "edge"`, `@vercel/otel` still works — it auto-detects the runtime and uses fetch-based exports. No code change required.

If you can't load `@vercel/otel` in a specific edge function for some reason, use the OTel-shaped shim pattern (see `otel-supabase-edge-style`).

## Smoke testing

- `pnpm typecheck` (or `tsc --noEmit`) — catches typos in `instrumentation.ts`.
- `pnpm build` — catches export shape mismatches (e.g. `logRecordProcessor` vs `logRecordProcessors`).
- `pnpm dev` then hit a real route. Open `https://app.glyph.dev/services/<service-name>` and look for the span.

Do not assert `trace.getTracer(...)` returns truthy in a unit test — that proves the API loaded, not that export works.

## Anti-patterns

- Don't replace `@vercel/otel` with raw `NodeSDK` in a vanilla Next.js project — it breaks the framework bootstrap.
- Don't add `OTEL_EXPORTER_OTLP_ENDPOINT` / `OTEL_EXPORTER_OTLP_HEADERS` to `.env`. Inline them in `instrumentation.ts`.
- Don't write `try { register() } catch {}` around the call in `instrumentation.ts` — let it fail loud during build/dev.
- Don't `console.log("OTel ready")` from `register()`. The SDK already emits its own lifecycle logs.
- Don't tag metrics with the request URL or user ID. Tenant and outcome only.
