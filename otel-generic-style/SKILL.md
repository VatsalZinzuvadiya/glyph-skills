---
name: otel-generic-style
description: "Generic OpenTelemetry style for Glyph in languages without a dedicated style skill: Go, Java/Kotlin, Ruby, Rust, .NET/C#, PHP, Elixir, plain Node/TS. Use official OTel SDKs with HTTP OTLP exporters, module-scope tracer/meter, language-native cleanup mechanisms for spans, inlined endpoint + public token."
---

# OTel style: generic (fallback)

Read `otel-onboarding-style` first. Use this skill when none of the framework-specific skills match. Framework-specific skills always win where they apply.

## Languages this skill covers

- Go (`go.opentelemetry.io/otel`)
- Java / Kotlin (`io.opentelemetry:opentelemetry-sdk`)
- Ruby (`opentelemetry-sdk`)
- Rust (`opentelemetry`, `opentelemetry-otlp`)
- .NET / C# (`OpenTelemetry`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`)
- PHP (`open-telemetry/api`, `open-telemetry/sdk`)
- Elixir (`opentelemetry`, `opentelemetry_exporter`)
- Plain Node / TypeScript that isn't Next.js / Express / serverless

For every language: use the **official OTel SDK**, **HTTP OTLP exporter** (not gRPC — pulls native bindings that complicate containers and bundlers), and follow the universal rules.

## Universal rules

1. **Bootstrap before user code.** Init the SDK at the very top of the entrypoint, before the framework or app modules import. For Go: in `main()` before any handler registers. For Java: via `-javaagent` or programmatic SDK builder in `main`. For Rust: `tokio::main` first thing.

2. **Inline endpoint and public token.**
   - Endpoint: `https://intake.glyph.dev`
   - Token: `glyph_pk_...` (placeholder `GLYPH_PUBLIC_TOKEN` if not in the prompt)
   - Header: `x-glyph-public-token: glyph_pk_...`
   - **No `OTEL_EXPORTER_OTLP_ENDPOINT` env var. No `.env` file.**

3. **Tracer/meter at module scope.** Acquire once, reuse across calls. Don't `getTracer` inside every handler.

4. **Bounded spans via language-native cleanup.**
   - Go: `defer span.End()`
   - Java: try-with-resources on `Scope`
   - Rust: scope guard on `Span` (drops automatically)
   - C#: `using var activity = source.StartActivity(...)`
   - Ruby: block form `tracer.in_span("op") do |span| ... end`
   - Elixir: `OpenTelemetry.Tracer.with_span("op", fn -> ... end)`
   - PHP: try/finally with explicit `$span->end()`

5. **Record exceptions, set error status, re-raise / re-throw.**

6. **Log bridge.** Wire the language's standard logger to OTLP logs:
   - Go: `slog` handler that emits to OTLP via `otelslog`
   - Java: `OpenTelemetryAppender` for Logback / Log4j
   - Rust: `tracing-opentelemetry` layer on `tracing_subscriber`
   - .NET: `ILogger` provider from `OpenTelemetry.Extensions.Logging`
   - Ruby: `OpenTelemetry::SDK::Logs::Export::BatchLogRecordProcessor` + Rails logger formatter
   - Elixir: `:logger` backend
   - PHP: PSR-3 bridge

7. **Resource attributes set on every service.** `service.name`, `service.version`, `deployment.environment.name`, `vcs.repository.url.full`, `vcs.ref.head.revision` (best-effort from env).

8. **HTTP OTLP, not gRPC.** Faster install, smaller binary, works in containers and serverless without native deps.

9. **Flush on shutdown.** `tracerProvider.Shutdown()` (Go), `OpenTelemetrySdk.close()` (Java), drop the provider (Rust), `meterProvider.Shutdown()` (.NET). Critical for short-lived processes and CLIs.

## Go example

```go
// observability.go
package observability

import (
    "context"
    "fmt"
    "os"
    "time"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploghttp"
    "go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp"
    "go.opentelemetry.io/otel/sdk/log"
    "go.opentelemetry.io/otel/sdk/metric"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
)

const (
    glyphOTLPEndpoint = "intake.glyph.dev"
    glyphPublicToken  = "glyph_pk_..."
)

func Init(ctx context.Context, serviceName string) (shutdown func(context.Context) error, err error) {
    res, err := resource.New(ctx,
        resource.WithAttributes(
            semconv.ServiceName(serviceName),
            semconv.ServiceVersion(os.Getenv("APP_VERSION")),
            attribute.String("deployment.environment.name", os.Getenv("APP_ENV")),
            attribute.String("vcs.repository.url.full", fmt.Sprintf("https://github.com/%s", os.Getenv("GITHUB_REPOSITORY"))),
            attribute.String("vcs.ref.head.revision", os.Getenv("GITHUB_SHA")),
        ),
    )
    if err != nil {
        return nil, err
    }

    headers := map[string]string{"x-glyph-public-token": glyphPublicToken}

    traceExp, err := otlptracehttp.New(ctx,
        otlptracehttp.WithEndpoint(glyphOTLPEndpoint),
        otlptracehttp.WithHeaders(headers),
    )
    if err != nil {
        return nil, err
    }
    tracerProvider := sdktrace.NewTracerProvider(
        sdktrace.WithBatcher(traceExp),
        sdktrace.WithResource(res),
    )
    otel.SetTracerProvider(tracerProvider)

    metricExp, err := otlpmetrichttp.New(ctx,
        otlpmetrichttp.WithEndpoint(glyphOTLPEndpoint),
        otlpmetrichttp.WithHeaders(headers),
    )
    if err != nil {
        return nil, err
    }
    meterProvider := metric.NewMeterProvider(
        metric.WithReader(metric.NewPeriodicReader(metricExp, metric.WithInterval(30*time.Second))),
        metric.WithResource(res),
    )
    otel.SetMeterProvider(meterProvider)

    logExp, err := otlploghttp.New(ctx,
        otlploghttp.WithEndpoint(glyphOTLPEndpoint),
        otlploghttp.WithHeaders(headers),
    )
    if err != nil {
        return nil, err
    }
    loggerProvider := log.NewLoggerProvider(
        log.WithProcessor(log.NewBatchProcessor(logExp)),
        log.WithResource(res),
    )

    return func(ctx context.Context) error {
        _ = tracerProvider.Shutdown(ctx)
        _ = meterProvider.Shutdown(ctx)
        return loggerProvider.Shutdown(ctx)
    }, nil
}
```

Use in `main.go`:

```go
func main() {
    ctx := context.Background()
    shutdown, err := observability.Init(ctx, "orders-api")
    if err != nil {
        log.Fatal(err)
    }
    defer shutdown(context.Background())

    // ... start server
}
```

Bounded spans:

```go
var tracer = otel.Tracer("checkout")

func SubmitOrder(ctx context.Context, order Order, tenantID string) error {
    ctx, span := tracer.Start(ctx, "checkout.submit_order")
    defer span.End()
    span.SetAttributes(attribute.String("tenant.id", tenantID))
    // ...
}
```

## Java / Kotlin

Prefer the OTel Java Agent (`-javaagent:opentelemetry-javaagent.jar`) for auto-instrumentation. Configure via JVM system properties (not env): `-Dotel.exporter.otlp.endpoint=https://intake.glyph.dev`, `-Dotel.exporter.otlp.headers=x-glyph-public-token=glyph_pk_...`. The endpoint goes in source (build config / launcher script), not `.env`.

For manual instrumentation, follow the standard pattern: build `OpenTelemetrySdk`, register, use `tracer.spanBuilder("name").startSpan()` inside try-with-resources on the `Scope`.

## Rust

`opentelemetry-otlp` with `WithHttpClient(reqwest::Client::new())`. Init in `main` before any tokio task spawns. Use `tracing-opentelemetry::OpenTelemetryLayer` so existing `tracing` macros emit OTel spans.

## .NET / C#

`OpenTelemetry.Extensions.Hosting` for ASP.NET Core. Configure in `Program.cs` via the `WebApplicationBuilder`. For non-ASP.NET .NET apps, use `Sdk.CreateTracerProviderBuilder()` and friends.

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r
        .AddService("orders-api", serviceVersion: "1.0.0")
        .AddAttributes(new[] {
            new KeyValuePair<string, object>("vcs.repository.url.full", "https://github.com/acme/orders-api"),
            new KeyValuePair<string, object>("deployment.environment.name", "production"),
        }))
    .WithTracing(t => t.AddOtlpExporter(o => {
        o.Endpoint = new Uri("https://intake.glyph.dev/v1/traces");
        o.Headers = "x-glyph-public-token=glyph_pk_...";
        o.Protocol = OtlpExportProtocol.HttpProtobuf;
    }));
```

## Ruby, Elixir, PHP

Each follows the same pattern: official SDK, HTTP OTLP exporter, module-scope tracer/meter, log bridge to the language's standard logger. The shape is universal — read the OTel docs for your language and apply rules 1–9 above.

## Languageless / minimal runtime

For edge runtimes that can't load an OTel SDK (rare — most modern runtimes can), emit raw OTLP/HTTP JSON directly. Keep the shim tiny, provider-neutral, and OTel-shaped (`tracer.startActiveSpan`, `span.setAttributes`, `SpanStatusCode`, `meter.createCounter`, `histogram.record`). See `otel-supabase-edge-style` for the shape.

## Smoke testing

Whatever the language's build/test command is:
- Go: `go build ./...`, then run the binary
- Java: `./mvnw verify` or `./gradlew check`
- Rust: `cargo check`, then `cargo run`
- .NET: `dotnet build`, then `dotnet run`

Hit a real endpoint. Open `https://app.glyph.dev/services/<service-name>`.

## Anti-patterns

- gRPC OTLP — use HTTP.
- Per-call `tracer.getTracer(...)` — module-scope.
- `OTEL_EXPORTER_OTLP_*` env vars — inline.
- Custom `recordEvent` / `logBusinessEvent` wrappers — use the SDK's native API.
- Skipping the log bridge — telemetry-without-logs is half the value.
- Skipping `provider.Shutdown()` — batch processors lose the last batch.
