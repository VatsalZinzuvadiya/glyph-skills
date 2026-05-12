# Glyph Skills

Agent skills for onboarding projects to [Glyph](https://glyph.dev): install OpenTelemetry across every runnable service, then install the Glyph GitHub App so Glyph can open pull requests that fix bugs detected from telemetry.

## Install

```bash
npx skills add VatsalZinzuvadiya/glyph-skills --all
```

Or install a single skill:

```bash
npx skills add VatsalZinzuvadiya/glyph-skills --skill glyph-onboard
```

Then, from Claude Code, ask the agent to "install Glyph in this project."

## Skills

| Skill | What it does |
| --- | --- |
| `glyph-onboard` | Orchestrator. Walks the agent through enumerating every service in the repo, installing native OTel for each, and triggering the GitHub App install. |
| `glyph-github-app` | Installs the `glyph-bot` GitHub App. Walks through repo selection, permission scopes, and the `vcs.repository.url.full` ↔ installed-repo mapping that lets Glyph open PRs. |
| `otel-onboarding-style` | General OTel taste guide for Glyph. Inlined endpoint + public token, provider-neutral naming, tenant-tagged signals, no app-side LLM cost. Read first. |
| `otel-nextjs-style` | Next.js / Vercel via `@vercel/otel`, `instrumentation.ts` entrypoint, explicit `logRecordProcessor(s)`. |
| `otel-python-style` | Generic Python: module-scope tracer/meter, `tracer.start_as_current_span` as decorator and context manager, `LoggingHandler` + `LoggingInstrumentor` for the log bridge. |
| `otel-fastapi-style` | FastAPI via `FastAPIInstrumentor.instrument_app`. Centralized `init_observability(app)` before traffic. |
| `otel-livekit-style` | LiveKit voice agents: whole-session span across the shutdown callback via `trace.use_span(end_on_exit=False)`, LLM turn instrumentation, session duration histogram. |
| `otel-expo-style` | Expo / React Native: runtime guards for Expo Go, `initObservability()` before Sentry and before app registration, inlined token (no `EXPO_PUBLIC_*`). |
| `otel-supabase-edge-style` | Supabase Edge Functions (Deno isolates): tiny OTel-shaped shim emitting raw OTLP/HTTP JSON via `EdgeRuntime.waitUntil(flush())`. |
| `otel-generic-style` | Fallback for Go, Java/Kotlin, Ruby, Rust, .NET/C#, PHP, Elixir, and plain Node. Universal rules + per-language SDK pointers. |

## Conventions

- **OTLP endpoint:** `https://intake.glyph.dev` — inlined in source, never in `.env`.
- **Public ingest token:** `glyph_pk_*` — project-scoped, write-only, safe in client and mobile bundles. Same security model as a Sentry DSN.
- **GitHub App:** `glyph-bot` at `https://github.com/apps/glyph-bot/installations/new`.
- **VCS attribute:** `vcs.repository.url.full` is the most important resource attribute — it maps incidents to the repo where the PR opens.

## What each `SKILL.md` contains

Each file is a markdown prompt for a Claude Code agent. There is no runtime code, no scripts, no build step — just frontmatter (`name`, `description` with trigger phrases) and a body of rules and examples. Read any file to see exactly what the agent will do in your repo.

## License

MIT. See [`LICENSE`](LICENSE).

## Discussion

- Glyph homepage: <https://glyph.dev>
- Skills landing page: <https://skills.glyph.dev>
- Issues and contributions: <https://github.com/VatsalZinzuvadiya/glyph-skills/issues>
