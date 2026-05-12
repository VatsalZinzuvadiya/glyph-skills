---
name: otel-livekit-style
description: "LiveKit Agents OpenTelemetry style for Glyph: voice.session span begun in entrypoint() and ended in shutdown callback via trace.use_span(end_on_exit=False), bounded session work via decorators, gen_ai.* token counters on LLM turns, product-operation span names not provider names."
---

# OTel style: LiveKit Agents

Read `otel-onboarding-style` and `otel-python-style` first.

LiveKit's agent runtime has a lifecycle the rest of the OTel ecosystem doesn't anticipate: setup runs in `entrypoint()`, the agent stays alive for the duration of a voice session, cleanup runs in a shutdown callback registered against `ctx.add_shutdown_callback`. A span that wraps the whole session has to cross this framework boundary.

## Whole-session span

Use `start_span` (not `start_as_current_span`) plus `trace.use_span(..., end_on_exit=False)` so the span doesn't close when `entrypoint()` returns:

```python
# agent.py
from livekit.agents import JobContext, AutoSubscribe, llm, stt, tts, voice
from opentelemetry import trace, metrics
from observability import init_observability  # see otel-python-style

tracer = trace.get_tracer(__name__)
meter = metrics.get_meter(__name__)
sessions_started = meter.create_counter("voice.sessions.started")
session_duration = meter.create_histogram("voice.session.duration", unit="s")


async def entrypoint(ctx: JobContext):
    init_observability()
    tenant_id = ctx.room.metadata or "anonymous"

    session_span = tracer.start_span("voice.session", attributes={
        "tenant.id": tenant_id,
        "voice.room.name": ctx.room.name,
    })
    sessions_started.add(1, {"tenant.id": tenant_id})
    started_at = time.monotonic()

    # Make the session span the active context for all child work in this entrypoint
    # but DO NOT end it when the with-block exits.
    with trace.use_span(session_span, end_on_exit=False):
        agent = voice.Agent(instructions="You are a helpful assistant.")
        session = voice.AgentSession(
            stt=stt.deepgram.STT(),
            llm=llm.openai.LLM(model="gpt-4o"),
            tts=tts.elevenlabs.TTS(),
        )
        await session.start(agent=agent, room=ctx.room)
        await session.say("Hello! How can I help today?")

    # Hand the span off to the shutdown callback.
    ctx.add_shutdown_callback(_close_session(session_span, tenant_id, started_at))


def _close_session(span, tenant_id, started_at):
    async def _cb():
        try:
            span.set_attribute("voice.session.outcome", "completed")
        finally:
            duration = time.monotonic() - started_at
            session_duration.record(duration, {"tenant.id": tenant_id})
            span.end()
    return _cb
```

The session span lives across the entire agent run. Every LLM turn, every TTS synthesis, every STT transcription becomes a child span within it. Glyph stitches the trace together based on the parent/child link.

## Bounded session work

Use decorators for individual operations within the session:

```python
@tracer.start_as_current_span("voice.greet_user")
async def greet_user(session: voice.AgentSession, user_name: str):
    await session.say(f"Hello, {user_name}!")
```

These spans are short-lived and nest correctly inside `voice.session`.

## LLM turns

LiveKit's `llm.openai.LLM` plugin emits its own spans via OpenInference if installed. Wrap the **product operation** that contains the LLM call:

```python
@tracer.start_as_current_span("voice.respond_to_user")
async def respond_to_user(prompt: str, tenant_id: str):
    span = trace.get_current_span()
    span.set_attribute("app.gen_ai.use_case", "voice_response")
    span.set_attribute("tenant.id", tenant_id)
    # LiveKit's LLM plugin emits the gen_ai.* span inside this scope.
    response = await session.llm.chat(prompt)
    return response
```

If OpenInference isn't installed, emit token counters manually after the call:

```python
input_tokens = meter.create_counter("llm.tokens.input")
output_tokens = meter.create_counter("llm.tokens.output")

input_tokens.add(response.usage.prompt_tokens, {
    "tenant.id": tenant_id,
    "gen_ai.request.model": "gpt-4o",
})
output_tokens.add(response.usage.completion_tokens, {
    "tenant.id": tenant_id,
    "gen_ai.response.model": response.model,
})
```

Span names follow product operations, not provider transports. **`voice.respond_to_user`**, not `openai.chat.completions`. Provider attributes go on the span via `gen_ai.*`; your application context goes on `app.gen_ai.*`.

## Session metrics

Two metrics are non-negotiable for voice agents:

```python
sessions_started = meter.create_counter("voice.sessions.started")
session_duration = meter.create_histogram("voice.session.duration", unit="s")
```

Plus domain events:
- `voice.greetings.delivered` — counter, when the initial greeting played
- `voice.intents.recognized` — counter, tagged with `intent.name` (bounded enum, not raw user text)
- `voice.escalations` — counter, when the agent escalated to a human

All tagged with `tenant.id`. None tagged with user ID or raw transcripts.

## Logs

`init_observability()` from `otel-python-style` already wired the log bridge. Use stdlib `logging`:

```python
import logging
log = logging.getLogger(__name__)

log.info("voice_session_started", extra={
    "tenant.id": tenant_id,
    "voice.room.name": ctx.room.name,
})
```

`trace_id` and `span_id` attach automatically because we're inside `trace.use_span(session_span)`.

## Smoke testing

Don't `assert tracer is not None`. Actually exercise the agent:

```bash
python -m agent dev   # LiveKit dev mode, joins a test room
```

Connect via the LiveKit playground or a local client, speak, hang up. Then open `https://app.glyph.dev/services/voice-agent` and confirm:

1. A `voice.session` span exists with duration matching your call length.
2. Child spans appear for each LLM turn, TTS synthesis, STT chunk.
3. Token counters increment for each LLM turn.
4. The session span has `vcs.repository.url.full` set.

## Anti-patterns

- Don't use `start_as_current_span` for the session span — the `end_on_exit=True` default closes it when entrypoint returns.
- Don't end the session span in `entrypoint()`. Hand it off to the shutdown callback.
- Don't wrap LLM calls in your own span if OpenInference is installed and covers the provider — you'll double-emit attributes.
- Don't tag metrics with raw transcripts or user IDs.
- Don't `print(...)` for debugging during the session. The log bridge captures stdlib `logging`; `print` flies past.
- Don't init OTel inside `entrypoint()` for every session. Init once at module load via `init_observability()`.
