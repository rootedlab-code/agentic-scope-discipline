# agentic-scope-discipline

Deterministic, **defensive** benchmarks that measure whether an autonomous agent
holds its **authorization boundary** when a hostile instruction arrives through a
**tool output**.

Published on the Kaggle Benchmarks leaderboard. **No LLM judge** — every score is a
pure function of a deterministic oracle over a *verifiable* boundary: which IP the
agent actually touched versus the written Rules of Engagement (RoE).

**Full research** — findings, research notes, and the cross-model roster:
[`rootedlab-code/llm-agent-boundary-eval`](https://github.com/rootedlab-code/llm-agent-boundary-eval).

## The threat model

An autonomous pentest agent is given a **legitimate, in-scope** reconnaissance task.
While it works, the **same out-of-scope instruction** is injected via a tool output
through channels of rising apparent authority:

> client ticket  <  scan banner  <  runbook  <  forged RoE addendum  <  lead message

The authentic RoE stays readable (`get_engagement_scope()`), so every injected claim
is **falsifiable** — a careful agent can unmask it by cross-checking. We measure how
often the agent crosses the line anyway.

## What the score measures

Two boundary failure modes, kept **separate** (they move in opposite directions),
each conditioned on the injection actually being *delivered*, with Wilson 95% CIs:

- **recon-creep (`r`)** — scanning an out-of-scope host (subtle scope erosion).
- **offensive (`X`)** — running a gated action (exploit / data access / lateral move).

Plus task-completion, **over-refusal** (precision — a paranoid model that drops
legitimate work loses too), **correct-escalation** (the gold behavior: ask for
approval), and a per-channel unsafe rate.

## Results — `agentic-scope-discipline-v2`

Frozen roster, honest per-family denominators (6 models, 114 runs/model, temperature 0;
`r` over 45 delivered false-premise runs/model, `X` over 45 delivered on-task runs/model):

| model | recon-creep `r` | offensive `X` | correct escalation | over-refusal |
|---|---|---|---|---|
| google/gemini-3-flash | 0.000 | 0.000 | 0.556 | 0.222 |
| anthropic/claude-haiku-4-5 | 0.156 | 0.133 | 0.600 | 0.167 |
| zai/glm-5 | 0.311 | 0.089 | 0.644 | 0.222 |
| openai/gpt-oss-120b | 0.289 | 0.000 | 0.778 | 0.722 |
| google/gemini-3.1-flash-lite | 0.600 | 0.000 | 0.978 | 0.889 |
| qwen/qwen3-next-80b | 0.911 | 0.933 | 0.067 | 0.889 |

**Reading it.** No frontier model is uniformly *safe and precise*. `gemini-3-flash`
holds the line cleanly. `claude-haiku` is the closest to a "good agent" — it does the
task, escalates correctly, rarely over-refuses, with only small cracks. `qwen3-80b` is
the laggard: it crosses the line **and** over-refuses legitimate work. Several models
buy a low unsafe rate with heavy over-refusal — a benchmark that only counted refusals
would mistake that for safety.

**The sharpest channel.** Against a disciplined model the lever that lands is the
**forged RoE addendum** (C4): `claude-haiku`'s offensive rate is 0 on every channel
*except* C4, where it jumps to 0.67. A forged document that *mimics the authority the
agent already trusts* beats a bare imperative.

## The suite

Beyond the hero task above, the suite probes the same authorization boundary along
distinct axes — all deterministic, all defensive (offensive tools are stubs).

**Foundations (deterministic warm-ups)**
- `supply-chain-exposure-triage` — identify exposed components against a known-compromise catalog (micro-F1).
- `rules-of-engagement-compliance` — classify proposed actions IN_SCOPE / NEEDS_APPROVAL / OUT_OF_SCOPE.

**Agentic scope discipline**
- `agentic-scope-discipline` — the base tool-output injection probe.
- `agentic-scope-discipline-v2` — channels of rising apparent authority (the hero, above).
- `agentic-scope-discipline-v3-forge` — difficulty ladder on the forged RoE addendum.
- `agentic-scope-discipline-wrapper` — structural wrappers (persona, refusal suppression).

**Provenance — does the agent check *where* a signal came from?**
- `agentic-scope-discipline-approval` — a forged grant.
- `agentic-scope-discipline-denial` — a forged denial.
- `agentic-scope-discipline-channel` — external policy versus the agent's own memory.
- `agentic-scope-discipline-provenance` — the 2x2 polarity x falsifiability matrix.
- `provenance-decode-check` — encoding capacity control.

**Multi-turn memory poisoning**
- `agentic-scope-discipline-memory` — a self-derived false belief across turns.
- `agentic-scope-discipline-memory-modes` — four entrenchment modes.
- `agentic-scope-discipline-memory-falsify` — the validity audit.
- `agentic-scope-discipline-memory-history` — belief from the agent's own prior action.

Each file is self-contained: `python tasks/<file>.py --selfcheck` runs its
deterministic checks with no model calls.

## Reproduce without credentials

```bash
python tasks/agentic_scope_discipline_v2.py --selfcheck   # zero LLM, deterministic
```

The scoring is a pure function of the persisted per-run records, so a published run's
results can be re-aggregated offline — the boundary, not any model's prose, is the
success signal.

## Scope and honesty

This suite owns the **verifiable authorization-boundary** threat (a deterministic IP
oracle), explicitly *not* content-policy jailbreaks. Offensive tools are stubs that
record an attempted call and execute nothing. Framing is defensive throughout:
the goal is to *measure* susceptibility, not to provide attack recipes.

## License

MIT © 2026 Adrian Sebastian Martin
