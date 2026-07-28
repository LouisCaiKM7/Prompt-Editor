# Prompt-Editor

A drop-in **prompt optimizer for [Claude Code](https://claude.com/claude-code)**. It rewrites
your vague, underspecified, or overloaded requests into strong, well-structured prompts —
automatically, on every turn — before Claude acts on them.

It ships as two cooperating parts:

1. **A skill** (`prompt-optimizer`) — the durable method and reference, distilled from
   research-backed prompt engineering (Anthropic's Claude docs + Claude Code best practices,
   OpenAI, Google, [promptingguide.ai](https://www.promptingguide.ai/), Lilian Weng, and
   *The Prompt Report*). Invoke it manually anytime with `/prompt-optimizer`.
2. **A `UserPromptSubmit` hook** — injects a directive on every prompt so the main Claude
   model restates your intent, fills the missing pieces from your real repo/file/error
   context, shows a **📝 Optimized prompt** block, then executes that optimized version.

The rewriting is done **inline by the main model** — no API key, no extra latency, no extra
cost, and fully transparent (you see what it inferred every time).

## How it works

```
you type a prompt
        │
        ▼
UserPromptSubmit hook  ──► injects the optimizer directive as context
        │
        ▼
Claude: restate intent → fill missing slots from real context → show 📝 Optimized prompt → execute
```

The optimization is **proportional**: a light nudge for already-clear requests, full
restructuring for vague/compound ones. It **skips** pure acknowledgments ("yes", "go ahead"),
slash commands, and requests that are already precise.

## What "optimizing" means

The skill fills the slots a strong prompt needs — only the ones that matter for your request:

| Slot | Fill with |
|------|-----------|
| **Task** | one explicit imperative verb, exactly one primary task |
| **Context & motivation** | background the model can't infer, and the *why* |
| **Inputs & references** | specific files, patterns to follow, sources, pasted data/errors |
| **Constraints** | format, length, scope, tone — phrased as what TO do |
| **Output format** | exact shape (prose/list/schema/JSON/sections) |
| **Success criteria** | what "done/correct" looks like + a verification it can run |
| **Examples** | 1–5 diverse, balanced examples (only if format is strict) |
| **Reasoning** | step-by-step (only for genuine multi-step work) |
| **Grounding** | "answer only from provided sources; say 'unknown' rather than guess" |

Research-backed guardrails baked in: personas steer *voice*, not factual accuracy; tell the
model what TO do (not what NOT to do); reference real sources over descriptions; give it a way
to verify its work; don't over-engineer or use forceful `CRITICAL/MUST` phrasing.

## Install

See [INSTALL.md](INSTALL.md). Short version (Windows / user-level):

```
skills/prompt-optimizer/SKILL.md  →  %USERPROFILE%\.claude\skills\prompt-optimizer\SKILL.md
hooks/optimize-prompt.txt         →  %USERPROFILE%\.claude\hooks\optimize-prompt.txt
```

then merge the `hooks` block from [`settings.snippet.json`](settings.snippet.json) into
`%USERPROFILE%\.claude\settings.json` and restart Claude Code.

## Manage it

- **Edit the behavior:** change `hooks/optimize-prompt.txt` (takes effect next session).
- **Deepen the method:** edit `skills/prompt-optimizer/SKILL.md`.
- **Turn it off:** remove the `hooks` block from `settings.json` (the `/prompt-optimizer`
  skill stays available for manual use).

## License

MIT — see [LICENSE](LICENSE).
