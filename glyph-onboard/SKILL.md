---
name: glyph-onboard
description: "Onboard a project to Glyph by installing OpenTelemetry traces/logs/metrics across every app and service in the repo, then installing the Glyph GitHub App so Glyph can open PRs that fix bugs. Triggers on requests like 'install Glyph', 'set up Glyph', 'add Glyph telemetry', 'onboard this repo to Glyph', 'instrument with OpenTelemetry for Glyph', 'wire Glyph into this project'."
---

# Glyph onboarding

Wire OpenTelemetry traces, logs, and metrics into the user's project so telemetry streams to Glyph, then install the Glyph GitHub App so the PR-write half of Glyph works. Cover **every app and service in the repo** — not just the one the user is currently sitting in.

Prefer native OpenTelemetry APIs and the framework's documented bootstrap over custom helper layers. If a specific stack stumps you, search the OTel docs for that language; don't guess.

Before editing, read the applicable companion skills:

- `otel-onboarding-style` for general OTel taste (read first — every other style skill quotes it).
- `otel-python-style` for Python services.
- `otel-fastapi-style` for FastAPI services.
- `otel-livekit-style` for LiveKit agents.
- `otel-nextjs-style` for Next.js / Vercel apps.
- `otel-expo-style` for Expo / React Native apps.
- `otel-supabase-edge-style` for Supabase Edge Functions.
- `otel-generic-style` for any other language (Go, Java/Kotlin, Ruby, Rust, .NET/C#, PHP, Elixir, plain Node, …) — use this as the fallback when none of the above match.
- `glyph-github-app` for the GitHub App install in Step 4.

## Step 0 — Endpoint and public token handling

The **OTLP endpoint** is always `https://intake.glyph.dev` and goes directly in the bootstrap source.

The **Glyph public ingest token** starts with `glyph_pk_`. It is project-scoped, write-only, and intentionally safe to include in application source, including browser and mobile bundles. Treat it like a PostHog project token, Sentry DSN, or Datadog RUM client token: it can send telemetry to one project, but cannot read data, change settings, or access the Glyph account.

Inline the public token as a constant next to the endpoint. Do not put it in `.env` files, deploy settings, or generated shell commands; source-level config is the intended onboarding path and avoids broken deploys from missing env vars.

When an OTLP exporter requires headers, pass the public token through the exporter constructor. Prefer a neutral helper such as `glyphHeaders(token)` so the token only appears in one setup block.

Two paths, no questions asked:

### Public token in the prompt

If the invoking prompt contains a `glyph_pk_...` token, validate the prefix and inline it in every telemetry bootstrap file you write. Do not print the full token in chat; it will be visible in the code diff like any other public client token.

### No public token

Use the literal `GLYPH_PUBLIC_TOKEN` placeholder in source and open `https://app.glyph.dev/ingest-tokens` so the user can copy their public ingest token. Tell them to replace the placeholder in the generated bootstrap file before deploying.

Keep working with the placeholder. The app should still build and initialize; telemetry export may be rejected until the placeholder is replaced.

## Step 1 — Map every app/service in the repo

Before instrumenting anything, enumerate what's here. Check workspace manifests (`pnpm-workspace.yaml`, root `package.json` `workspaces`, `go.work`, Cargo workspace, Python `pyproject.toml` workspace setups, `apps/*` and `services/*` conventions). Identify each service: web frontend, API, workers, background jobs, CLIs, sample/demo apps, mobile apps, Supabase and/or server functions. Mobile and serverless/edge functions are in scope; do not skip them merely because they are client-side or short-lived. Skip pure type/config packages with no runtime entry point. Do not skip any runnable services or leave them "out of scope": instrument absolutely everything in this run; there may be no follow-up.

Show the user the list before you start, so they can correct it.

## Step 2 — For each service, install native OTel and bootstrap

**Use the language's native OpenTelemetry SDK.** Don't reach for vendor wrappers or hand-rolled helpers when an official package exists. Examples of what "native" means here: `@opentelemetry/sdk-node` for Node servers, `@vercel/otel` for normal Next.js/Vercel apps (sdk-node breaks Next's webpack and misses the framework bootstrap), `@opentelemetry/sdk-trace-web` + browser/mobile-compatible exporters for Vite/SPA/Expo, `opentelemetry-instrumentation-*` + `opentelemetry-sdk` for Python, `go.opentelemetry.io/otel` for Go.

No broad wrapper APIs. Avoid reusable helpers like `sendGlyphSpan`, `recordCounter`, `recordLog`, `startTelemetrySpan`, or `withTelemetry`. Acquire native tracers/meters/loggers at module scope and use the SDK's own APIs directly. In TypeScript/JavaScript, use the `@glyph/otel-helpers` `withSpan` helper for bounded business spans when the package is installable — it spares you the `try/catch/finally + span.end()` ceremony. If the package can't be installed (constrained edge runtimes), keep a tiny provider-neutral shim that uses OTel-shaped method names: `tracer.startActiveSpan`, `span.setAttributes`, `SpanStatusCode`, `meter.createCounter`, `histogram.record`. Do not use helpers around provider SDK calls that OpenInference/provider instrumentation can observe directly.

Wire all three signals — traces, logs, metrics. **Logs go through OTLP, not just stdout** — set up the OTel log bridge for the language so app logs (with their existing log levels and structured fields) carry the active `trace_id` / `span_id` automatically. The user's existing logger keeps working; you're just adding an OTLP handler/processor underneath.

The log bridge is not optional and is not "covered" by the SDK init alone — most language SDKs and framework wrappers wire traces (and sometimes metrics) by default but require an **explicit** `LoggerProvider` + OTLP log exporter + log-record processor + a bridge to the existing logger. Examples: Python stdlib needs `LoggerProvider` + `OTLPLogExporter` + `LoggingHandler` attached to the root logger (and `LoggingInstrumentor` for trace correlation on existing records); Node needs `@opentelemetry/sdk-logs` + an instrumentation for the project's logger (`pino`/`winston`/`bunyan`); `@vercel/otel` requires the `logRecordProcessor(s)` option — without it, no logs leave the process. The companion style skills spell out the exact pieces per stack — read them.

Common log-bridge mistakes to actively check for:
- Handler attached to a named logger when the app uses the root logger (or vice versa) — nothing flows.
- Default level filter (e.g. WARNING) swallowing the INFO/DEBUG lines the user actually wants in Glyph.
- `BatchLogRecordProcessor` not flushed on shutdown → short-lived CLIs, serverless, and edge functions drop the last batch. Wire `shutdown()` / `forceFlush()` into the runtime's exit hook.
- An existing vendor transport (Pino → Logtail, Winston → Datadog, etc.) left in place is fine and expected — but make sure you're bridging from the *logger*, not adding a second transport that double-emits the same line through a different formatter.
- Logs emitted outside any span will arrive without `trace_id` / `span_id`. That is correct and expected; do not "fix" it by starting throwaway spans around log calls.

Bootstrap rules:
- The bootstrap file must run before any framework imports. Use the language/framework's documented hook (`--import` flag, `instrumentation.ts`, top-of-`main.py` import, etc.).
- Inline the endpoint (`https://intake.glyph.dev`) and public ingest token directly in the bootstrap source. Do not read from `process.env.OTEL_EXPORTER_OTLP_*` or write any `.env` files. (See the framework-specific style skills for the exact shape per stack.)
- Use HTTP OTLP exporters, not gRPC. gRPC pulls in native bindings that break bundlers and complicate containers.
- Use the project's existing package manager (detect via lockfile).
- Prefer idempotent edits. If a config file already exists, edit don't overwrite.
- Set resource attributes on the OTel resource for every service: `service.name`, `service.version`, `deployment.environment.name`, and **`vcs.repository.url.full`** — the canonical https URL of the repo (e.g. `https://github.com/acme/api`). The repo URL is the **most important attribute Glyph reads** — it's how an incident maps to the repo where the PR will open. Hardcode it alongside `service.name` if the build platform doesn't expose the slug; if it does (Vercel `VERCEL_GIT_REPO_OWNER` + `VERCEL_GIT_REPO_SLUG`, Railway `RAILWAY_GIT_REPO_OWNER` + `RAILWAY_GIT_REPO_NAME`, GitHub Actions `GITHUB_REPOSITORY`), prefer reading from env. Also set **`vcs.ref.head.revision`** (commit SHA) on a best-effort basis from whatever env the runtime already injects (`VERCEL_GIT_COMMIT_SHA`, `RAILWAY_GIT_COMMIT_SHA`, `GITHUB_SHA`, `SOURCE_COMMIT`, `GIT_COMMIT`, `HEROKU_SLUG_COMMIT`, …). Do not shell out to `git` from the running process. Skipping the SHA is fine, skipping the URL is not. Use the OTel semantic-convention keys exactly — do not invent `git.repo` / `app.repo_url`.

Framework rules:
- **Next.js / Vercel:** use `instrumentation.ts` with `@vercel/otel` `registerOTel(...)` as the bootstrap. Do not substitute a raw `@opentelemetry/sdk-node` / `NodeSDK` bootstrap unless the repo already uses that architecture and you are extending it. Use `@opentelemetry/api` tracers/meters inside route handlers only where auto-instrumentation is blind. **`registerOTel` does not export logs by default** — pass `logRecordProcessor` (v1) / `logRecordProcessors` (v2) with an `OTLPLogExporter` from `@opentelemetry/exporter-logs-otlp-http`, or no logs will leave the process. Match the option name to the installed `@vercel/otel` major version.
- **Expo / React Native:** preserve existing Expo Go / unsupported-runtime guards. In supported builds, call `initObservability()` before Sentry and before app registration / `registerRootComponent`. Inline the endpoint + `glyph_pk_` token in the observability module; do not use `EXPO_PUBLIC_*` env vars for Glyph.
- **Supabase Edge Functions:** native Deno OpenTelemetry does not work in hosted Supabase Edge today. Use the tiny OTel-shaped shim pattern; keep exporter endpoint/headers in one setup area and avoid Glyph-specific function/file names.
- **Python / FastAPI:** use native instrumentation such as `FastAPIInstrumentor.instrument_app(app)` rather than replacing request handling with manual middleware.
- **Python / LiveKit:** lifecycle spans that cross shutdown callbacks may use `start_span` + `trace.use_span(..., end_on_exit=False)` and end in the shutdown callback. Bounded work should still use decorators or context managers.

**Coexist with existing observability vendors. Don't remove Sentry, Datadog, New Relic, Honeycomb, Logtail, Pino transports, etc.** OTel sits alongside them. The user explicitly wants both signals flowing during migration; ripping out the incumbent is not your call.

## Step 3 — Add custom spans, metrics, and logs around business operations

Identify the domain seams worth instrumenting and add a span at each:

- **HTTP / RPC handlers**: auto-instrumentation gets you a request span; add a business span inside named for the operation (`checkout.submit_order`, not `POST /v1/orders`).
- **Queue consumers**: span per message processed, tagged with queue name + tenant.
- **LLM calls**: span per call. Input + output token counters with `gen_ai.*` semantic conventions (read `otel-onboarding-style` for the canonical shape). Use OpenInference where it covers your provider; only emit attributes provider instrumentation doesn't already capture.
- **Auth flows**: span per sign-in / token refresh / permission check, with `auth.outcome` attribute.
- **Payment flows**: span per charge / refund / webhook, tagged with gateway + tenant + amount currency (not amount value — that's PII-adjacent and high cardinality).
- **Background jobs**: span per job execution; bridge the job's existing logger so retries carry `trace_id`.

Tracer/meter acquisition at module scope, never per-call. Tenant/org context on every business metric. Don't tag metrics with user IDs, request IDs, or full URLs — those belong on spans.

LLM token counters use `gen_ai.*` (provider-level) + `app.gen_ai.*` (your application-level grouping like `app.gen_ai.use_case`). Do not calculate cost in the app — capture raw token counts and let the Glyph backend price them centrally.

## Step 4 — Install the Glyph GitHub App

OTel install gets telemetry flowing into Glyph. The GitHub App install is what lets Glyph **open PRs that fix bugs** — the half of Glyph that makes it different from Superlog, Sentry, or Datadog.

Hand off to the `glyph-github-app` skill for the install walkthrough. Summary:

1. Open `https://github.com/apps/glyph-bot/installations/new` for the user.
2. User selects the repo(s) Glyph should be allowed to open PRs against. Start with **one** repo — the one whose `vcs.repository.url.full` you just set in Step 2.
3. After GitHub redirects back, confirm the install by opening `https://app.glyph.dev/repos`. The repo should appear in the list.
4. If `vcs.repository.url.full` doesn't match a repo Glyph is installed on, the PR-write side won't fire even if traces arrive. This is the most common onboarding bug — surface it explicitly to the user.

## Step 5 — Verify the integration

Run the project's existing build/test command to catch type errors and broken imports. Detect the command via lockfile or `Makefile`:
- `package.json` → `pnpm build` / `npm run build` / `yarn build`
- `pyproject.toml` → `pytest` or `python -m <entry>`
- `go.mod` → `go build ./...`
- `Cargo.toml` → `cargo check`

Then hit a real endpoint or exercise a real call path. Open `https://app.glyph.dev/services/<service-name>` and confirm spans appear.

**Do not write a throwaway "test span"** — it proves nothing about real call paths and adds noise to the codebase the user has to clean up later.

## Anti-patterns to avoid

- Don't `console.log` "telemetry initialized" — the OTel SDK already logs lifecycle events on its own logger, and pretending otherwise hides real init failures.
- Don't gate OTel behind a feature flag during onboarding. The point of install is "telemetry flows." If you need a flag for export rate later, add it after.
- Don't add `try/catch` around span creation or SDK init. Let it fail loudly during install — silent failures lead to "we onboarded but no data" support tickets weeks later.
- Don't move credentials to `.env` "to be safe." The public token is intentionally a code-level constant. Moving it to env breaks the onboarding contract.
- Don't `pnpm remove` the user's existing observability vendor. Glyph coexists.
- Don't invent `git.repo` / `app.repo_url` — use the OTel semantic-convention keys `vcs.repository.url.full` and `vcs.ref.head.revision` exactly.
- Don't create a `glyph.ts` or `Glyph.tsx`. Files stay provider-neutral (`telemetry.ts`, `observability.ts`).
- Don't tag metrics with user IDs, request IDs, or full URLs.
- Don't calculate LLM cost in the app. Capture `input_tokens` / `output_tokens` / `model` and stop.
