---
name: otel-supabase-edge-style
description: "Supabase Edge Function OpenTelemetry style for Glyph: tiny OTel-shaped shim for the Deno runtime (native SDK lifecycle isn't supported in hosted Supabase Edge), EdgeRuntime.waitUntil for deferred OTLP export, inline endpoint + public token, three signals, provider-neutral method names."
---

# OTel style: Supabase Edge Functions

Read `otel-onboarding-style` first.

Hosted Supabase Edge runs Deno isolates that don't support the OTel JS SDK's lifecycle (background batch processors, signal handlers, `setTimeout`-driven flush). Loading `@opentelemetry/sdk-node` will fail or silently drop data.

The workaround is a small **OTel-shaped shim** that mirrors the SDK's surface (`tracer.startActiveSpan`, `span.setAttributes`, `SpanStatusCode`, `meter.createCounter`, `histogram.record`) but emits OTLP/HTTP JSON directly. Provider-neutral method names matter — they let the function read like every other OTel codebase the user sees.

## Shim design

Single file. Keep it tiny. Inline endpoint + public token. Use `EdgeRuntime.waitUntil()` for deferred export so the response returns before OTLP completes.

```ts
// telemetry.ts
const GLYPH_OTLP_ENDPOINT = "https://intake.glyph.dev";
const GLYPH_PUBLIC_TOKEN = "glyph_pk_...";

const headers = {
  "content-type": "application/json",
  "x-glyph-public-token": GLYPH_PUBLIC_TOKEN,
};

const resource = {
  "service.name": "auth-edge",
  "service.version": Deno.env.get("DEPLOY_VERSION") ?? "0.0.0",
  "deployment.environment.name": Deno.env.get("DEPLOY_ENV") ?? "production",
  "vcs.repository.url.full": "https://github.com/acme/supabase-functions",
};

export enum SpanStatusCode {
  UNSET = 0,
  OK = 1,
  ERROR = 2,
}

interface Span {
  setAttribute(key: string, value: string | number | boolean): void;
  setAttributes(attrs: Record<string, string | number | boolean>): void;
  setStatus(code: SpanStatusCode, message?: string): void;
  recordException(err: Error): void;
  end(): void;
}

let pendingSpans: any[] = [];
let pendingLogs: any[] = [];
let pendingMetrics: any[] = [];

export const tracer = {
  startActiveSpan<T>(
    name: string,
    fn: (span: Span) => Promise<T> | T,
  ): Promise<T> | T {
    const startTime = Date.now() * 1_000_000;
    const attrs: Record<string, string | number | boolean> = {};
    let statusCode = SpanStatusCode.UNSET;
    let statusMsg = "";
    const exceptions: { name: string; message: string; stack?: string }[] = [];

    const span: Span = {
      setAttribute(k, v) { attrs[k] = v; },
      setAttributes(o) { Object.assign(attrs, o); },
      setStatus(c, m) { statusCode = c; statusMsg = m ?? ""; },
      recordException(err) {
        exceptions.push({ name: err.name, message: err.message, stack: err.stack });
        statusCode = SpanStatusCode.ERROR;
      },
      end() {
        pendingSpans.push({
          name,
          startTimeUnixNano: startTime,
          endTimeUnixNano: Date.now() * 1_000_000,
          attributes: attrs,
          status: { code: statusCode, message: statusMsg },
          events: exceptions.map((e) => ({
            name: "exception",
            attributes: { "exception.type": e.name, "exception.message": e.message },
          })),
        });
      },
    };

    try {
      const result = fn(span);
      if (result instanceof Promise) {
        return result
          .catch((err) => { span.recordException(err); throw err; })
          .finally(() => span.end());
      }
      span.end();
      return result;
    } catch (err) {
      span.recordException(err as Error);
      span.end();
      throw err;
    }
  },
};

export const meter = {
  createCounter(name: string) {
    return {
      add(value: number, attrs: Record<string, string | number | boolean> = {}) {
        pendingMetrics.push({ name, value, attrs, kind: "counter", ts: Date.now() });
      },
    };
  },
  createHistogram(name: string) {
    return {
      record(value: number, attrs: Record<string, string | number | boolean> = {}) {
        pendingMetrics.push({ name, value, attrs, kind: "histogram", ts: Date.now() });
      },
    };
  },
};

export function logEvent(severity: "INFO" | "WARN" | "ERROR", body: string, attrs: Record<string, string | number | boolean> = {}) {
  pendingLogs.push({ severity, body, attrs, ts: Date.now() });
}

/**
 * Export everything accumulated during this request. Called via
 * EdgeRuntime.waitUntil so it doesn't delay the response.
 */
export async function flush(): Promise<void> {
  const traces = pendingSpans;
  const logs = pendingLogs;
  const ms = pendingMetrics;
  pendingSpans = [];
  pendingLogs = [];
  pendingMetrics = [];

  const tasks: Promise<unknown>[] = [];

  if (traces.length) {
    tasks.push(fetch(`${GLYPH_OTLP_ENDPOINT}/v1/traces`, {
      method: "POST",
      headers,
      body: JSON.stringify({ resourceSpans: [{ resource: { attributes: resourceAttrs(resource) }, scopeSpans: [{ spans: traces }] }] }),
    }).catch(() => undefined));
  }
  if (logs.length) {
    tasks.push(fetch(`${GLYPH_OTLP_ENDPOINT}/v1/logs`, {
      method: "POST",
      headers,
      body: JSON.stringify({ resourceLogs: [{ resource: { attributes: resourceAttrs(resource) }, scopeLogs: [{ logRecords: logs }] }] }),
    }).catch(() => undefined));
  }
  if (ms.length) {
    tasks.push(fetch(`${GLYPH_OTLP_ENDPOINT}/v1/metrics`, {
      method: "POST",
      headers,
      body: JSON.stringify({ resourceMetrics: [{ resource: { attributes: resourceAttrs(resource) }, scopeMetrics: [{ metrics: ms }] }] }),
    }).catch(() => undefined));
  }

  await Promise.allSettled(tasks);
}

function resourceAttrs(r: Record<string, string>) {
  return Object.entries(r).map(([key, value]) => ({ key, value: { stringValue: value } }));
}
```

## Use in a function

```ts
// supabase/functions/refresh-token/index.ts
import { tracer, meter, logEvent, flush, SpanStatusCode } from "../telemetry.ts";

const refreshes = meter.createCounter("auth.refreshes");

Deno.serve(async (req: Request) => {
  const tenantId = req.headers.get("x-tenant-id") ?? "anonymous";

  const response = await tracer.startActiveSpan("auth.refresh_token", async (span) => {
    span.setAttributes({ "tenant.id": tenantId });
    try {
      const result = await rotateToken(tenantId);
      refreshes.add(1, { "tenant.id": tenantId, outcome: "success" });
      logEvent("INFO", "token_refreshed", { "tenant.id": tenantId });
      return new Response(JSON.stringify(result), { status: 200 });
    } catch (err) {
      span.recordException(err as Error);
      refreshes.add(1, { "tenant.id": tenantId, outcome: "failure" });
      return new Response("Failed", { status: 500 });
    }
  });

  // Deferred export — response returns immediately, OTLP fires in background.
  EdgeRuntime.waitUntil(flush());
  return response;
});
```

`EdgeRuntime.waitUntil` is the key. Without it, you either block the response on OTLP completion (latency hit) or drop telemetry when the isolate freezes after returning.

## LLM telemetry

Same `gen_ai.*` semantic conventions. Counters for input/output tokens. No app-side cost.

```ts
const inputTokens = meter.createCounter("llm.tokens.input");
const outputTokens = meter.createCounter("llm.tokens.output");

await tracer.startActiveSpan("llm.summarize_thread", async (span) => {
  span.setAttributes({
    "gen_ai.system": "openai",
    "gen_ai.request.model": "gpt-4o",
    "app.gen_ai.use_case": "thread_summary",
    "tenant.id": tenantId,
  });
  const result = await openai.chat.completions.create(/* ... */);
  inputTokens.add(result.usage.prompt_tokens, { "tenant.id": tenantId, "gen_ai.request.model": "gpt-4o" });
  outputTokens.add(result.usage.completion_tokens, { "tenant.id": tenantId });
});
```

## Smoke testing

```bash
supabase functions serve refresh-token --no-verify-jwt
curl -X POST localhost:54321/functions/v1/refresh-token -H "x-tenant-id: acme"
```

Open `https://app.glyph.dev/services/auth-edge` and confirm the span appears.

For a hosted-function smoke test, deploy and hit the public URL:
```bash
supabase functions deploy refresh-token
curl https://<project>.supabase.co/functions/v1/refresh-token
```

## Anti-patterns

- Don't load `@opentelemetry/sdk-node` or `@opentelemetry/sdk-trace-node` in Supabase Edge. They'll fail or silently drop data.
- Don't omit `EdgeRuntime.waitUntil(flush())` — either you block the response or you lose telemetry.
- Don't name the shim file `glyph.ts`. Provider-neutral names — `telemetry.ts`, `observability.ts`.
- Don't extend the shim to "match the full OTel SDK." Keep it 200 lines. If you need more, you're on the wrong runtime.
- Don't reach for `OTEL_EXPORTER_OTLP_*` Deno env. Inline.
- Don't compute LLM cost. Capture raw tokens.
