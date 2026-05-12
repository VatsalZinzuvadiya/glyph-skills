---
name: otel-expo-style
description: "Expo / React Native OpenTelemetry style for Glyph: runtime guards for Expo Go vs supported builds, initObservability() before Sentry and before app registration, inline endpoint + public token (no EXPO_PUBLIC_*), @opentelemetry/sdk-trace-web for mobile-compatible exporters."
---

# OTel style: Expo / React Native

Read `otel-onboarding-style` first.

Mobile observability has three constraints that don't apply to backend OTel:

1. The app ships with the credentials baked in (no runtime env). The `glyph_pk_` token's write-only design exists for exactly this — a Sentry-DSN-style key that's safe in the binary.
2. Some runtimes (Expo Go, certain Hermes configurations) can't load the OTel SDK. Init must be guarded so the rest of the app keeps booting.
3. Init ordering matters: OTel before Sentry, both before `registerRootComponent`. Sentry's React Native wrapper hooks into the runtime in ways that conflict if OTel comes after.

## Bootstrap

```ts
// src/observability.ts
import { Platform } from "react-native";
import Constants from "expo-constants";
import { trace, metrics } from "@opentelemetry/api";
import { WebTracerProvider, BatchSpanProcessor } from "@opentelemetry/sdk-trace-web";
import { MeterProvider, PeriodicExportingMetricReader } from "@opentelemetry/sdk-metrics";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { OTLPMetricExporter } from "@opentelemetry/exporter-metrics-otlp-http";
import { resourceFromAttributes } from "@opentelemetry/resources";

const GLYPH_OTLP_ENDPOINT = "https://intake.glyph.dev";
const GLYPH_PUBLIC_TOKEN = "glyph_pk_..."; // replace before build

const headers = { "x-glyph-public-token": GLYPH_PUBLIC_TOKEN };

let initialized = false;

export function initObservability(): void {
  if (initialized) return;

  // Expo Go can't run the OTel SDK reliably. Skip init there.
  if (Constants.appOwnership === "expo") {
    return;
  }

  // Hermes environments sometimes lack required globals. Guard probe.
  if (typeof Promise === "undefined" || typeof globalThis.fetch === "undefined") {
    return;
  }

  const resource = resourceFromAttributes({
    "service.name": "consumer-app",
    "service.version": Constants.expoConfig?.version ?? "0.0.0",
    "deployment.environment.name": __DEV__ ? "development" : "production",
    "vcs.repository.url.full": "https://github.com/acme/consumer-app",
    "device.platform": Platform.OS,
    "device.os.version": String(Platform.Version),
  });

  const tracerProvider = new WebTracerProvider({
    resource,
    spanProcessors: [
      new BatchSpanProcessor(
        new OTLPTraceExporter({
          url: `${GLYPH_OTLP_ENDPOINT}/v1/traces`,
          headers,
        }),
      ),
    ],
  });
  tracerProvider.register();

  const meterProvider = new MeterProvider({
    resource,
    readers: [
      new PeriodicExportingMetricReader({
        exporter: new OTLPMetricExporter({
          url: `${GLYPH_OTLP_ENDPOINT}/v1/metrics`,
          headers,
        }),
        exportIntervalMillis: 30_000,
      }),
    ],
  });
  metrics.setGlobalMeterProvider(meterProvider);

  initialized = true;
}

export const tracer = trace.getTracer("consumer-app");
export const meter = metrics.getMeter("consumer-app");
export const sessionsStarted = meter.createCounter("app.sessions.started");
```

## Init ordering

In your app entry (`App.tsx`, `index.ts`, or wherever `registerRootComponent` lives):

```ts
import "expo-router/entry";  // or your app's framework entry
import { initObservability } from "./src/observability";
import * as Sentry from "sentry-expo";

// OTel first.
initObservability();

// Sentry second.
Sentry.init({ dsn: "..." });

// App registration last (handled by expo-router import above, or registerRootComponent here).
```

`initObservability()` must run **before** `Sentry.init` and **before** `registerRootComponent` / framework boot. If Sentry's wrapper installs first, it patches `XMLHttpRequest` and `fetch` in ways that interfere with OTel auto-instrumentation.

## Product action spans

Module-scope tracer/meter from the observability module:

```tsx
// src/screens/CheckoutScreen.tsx
import { tracer, meter } from "../observability";

const ordersSubmitted = meter.createCounter("orders.submitted");

async function handleSubmit(order: Order, tenantId: string) {
  await tracer.startActiveSpan("checkout.submit_order", async (span) => {
    span.setAttribute("tenant.id", tenantId);
    try {
      const result = await api.submitOrder(order);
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

## Auto-instrumentation

`@opentelemetry/instrumentation-xml-http-request` and `@opentelemetry/instrumentation-fetch` work in React Native and emit spans for outgoing API calls automatically. Register them inside `initObservability`:

```ts
import { registerInstrumentations } from "@opentelemetry/instrumentation";
import { FetchInstrumentation } from "@opentelemetry/instrumentation-fetch";
import { XMLHttpRequestInstrumentation } from "@opentelemetry/instrumentation-xml-http-request";

registerInstrumentations({
  instrumentations: [new FetchInstrumentation(), new XMLHttpRequestInstrumentation()],
});
```

Now every `fetch()` and `axios` call gets a span with method, URL, status code.

## Configuration: no `EXPO_PUBLIC_*` env vars

Inline the endpoint and token in `observability.ts`. **Don't** use `EXPO_PUBLIC_GLYPH_TOKEN` — Expo bakes env vars in at build time, which is fine in theory but creates a moving target ("did this build pick up the new env?"). Source-level constants are deterministic and audit-friendly.

The public token is intentionally safe to ship in a binary. Same security model as the Sentry DSN already in your app.

## Lifecycle: app foreground / background

Add a counter for sessions and flush on background to avoid losing the last batch when the user kills the app:

```ts
import { AppState } from "react-native";

AppState.addEventListener("change", (state) => {
  if (state === "background") {
    trace.getTracerProvider().forceFlush?.();
    metrics.getMeterProvider().forceFlush?.();
  }
});
```

## Smoke testing

```bash
expo start --dev-client
# or
eas build --platform ios --profile preview
```

Open the app, perform an instrumented action (a product flow you wrapped with `startActiveSpan`), then open `https://app.glyph.dev/services/consumer-app` and look for the span.

If the app uses Expo Go for dev, telemetry won't flow in dev (skipped by the runtime guard). That's expected — test telemetry on a dev-client build.

## Anti-patterns

- Don't init OTel after Sentry — Sentry patches globals OTel needs.
- Don't init OTel inside a React component (`useEffect` in `App`). It needs to run before `registerRootComponent`.
- Don't use `EXPO_PUBLIC_*` env vars. Inline.
- Don't add `console.warn("OTel ready")` — it pollutes the dev console and proves nothing.
- Don't skip the runtime guard. Expo Go without a guard means your `expo start` users see crashes.
- Don't tag metrics with `user.id`. Tenant only.
