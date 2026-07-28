---
name: prompt-optimizer
description: >-
  Rewrite a vague, underspecified, or compound user request into a strong,
  well-structured prompt before acting on it. Applies research-backed prompt
  engineering (Anthropic + OpenAI + Google + The Prompt Report): explicit task,
  context, constraints, output format, success criteria, examples, reasoning
  scaffolding, and grounding. Use when a request is ambiguous, missing detail,
  overloaded, or when the user asks to improve/optimize/rewrite a prompt, or when
  the auto prompt-optimizer hook is active.
user-invocable: true
---

# Prompt Optimizer

Turn a raw request into a precise, executable prompt, then act on it. This skill is
both the method and the reference. Optimization is **proportional**: a light touch for
already-clear requests, full restructuring for vague or compound ones.

## When to optimize vs. skip

**Optimize** when the request is ambiguous, missing detail needed to act well, tries to
do several things at once, or the user explicitly asks to improve/rewrite a prompt.

**Skip** (act directly) for: pure acknowledgments ("yes", "go ahead", "continue"),
slash commands, and requests that are already precise and single-purpose.

## The procedure

1. **Extract intent.** Restate the underlying goal in ONE sentence. If you can't, the
   request is underspecified — ask 2–4 sharp clarifying questions (each with a sensible
   default) instead of guessing.
2. **Fill the empty slots** (below), pulling real context from the current repo, open
   files, error output, and conversation. **Never invent facts.** If a load-bearing
   detail is genuinely missing and would change the outcome, ask rather than fabricate.
3. **Show the optimized prompt** so the user sees what you inferred (see Output format).
4. **Execute** the optimized prompt.

## The slots (a strong prompt fills the ones that matter)

| Slot | Fill with | Notes |
|------|-----------|-------|
| **Task** | One explicit imperative verb (Write / Fix / Analyze / Refactor). Exactly one primary task. | Convert "can you suggest…" → "do X" when action is wanted. Modern models are literal. |
| **Context & motivation** | Background the model can't infer, and the *why*. | Models generalize from the reason. `NEVER use ellipses` → `…because a text-to-speech engine reads this and can't pronounce them.` |
| **Inputs & references** | Specific files (`@path`), patterns to follow, sources, pasted data/errors/screenshots. | "Follow the pattern in `HotDogWidget.php`" beats an abstract description. Reference sources, not vibes. |
| **Constraints** | Format, length, in/out of scope, tone. Phrase as what TO do. | `Do not use markdown` → `Write in flowing prose paragraphs.` |
| **Output format** | Exact shape: prose vs list, schema, JSON, sections, headings. | For strict JSON use Structured Outputs / tool calling — not response prefill (unsupported on Claude 4.6+). |
| **Success criteria & verification** | What "done/correct" looks like + a check it can run (tests, build, screenshot). | "If you can't verify it, don't ship it." Add "verify before finishing" for correctness-critical work. |
| **Examples** | 1–5 diverse, balanced, consistently-formatted examples in `<example>` tags. | Only when format is strict or the task is show-not-tell. |
| **Reasoning** | "think step by step" / a `<scratch>` monologue — ONLY for genuine multi-step reasoning. | Skip for lookups. Newer reasoning models want the goal, not micro-managed steps. |
| **Grounding** | "Answer only from `<docs>`…; say 'unknown' rather than guess; cite the sentence used." | For factual Q&A over provided sources. Put evidence *before* the question. |

## Technique selector

| Situation | Reach for |
|-----------|-----------|
| Output format keeps drifting | Few-shot examples + explicit schema + delimiters |
| Multi-step reasoning / math | Chain-of-thought; hidden scratchpad for clean output |
| One prompt doing too much | Decompose into a chain of simpler steps |
| Hallucination on facts | Provide reference text; "answer only from source" + cite |
| Needs live data / exact math | Tool use (don't let the model do arithmetic by hand) |
| Tone/audience is the problem | Role/persona — for *voice*, not to fake factual authority |
| Genuinely underspecified | Ask 2–4 clarifying questions first |

## Load-bearing caveats (research-backed)

- **Personas steer voice, not accuracy.** "You are a world-class expert" does not reliably
  improve factual correctness (Zheng et al. 2024; Wharton 2025) — sometimes it hurts. Use
  roles for tone/audience only.
- **Few-shot example choice dominates.** Order, label balance, format consistency, and
  similarity to the target can swing accuracy by up to ~90%. Randomize order; balance labels.
- **Don't over-engineer.** Combining every technique at once, heavy decorative XML, and
  forceful `CRITICAL: you MUST` phrasing hurt on modern models (they over-trigger). Dial to
  normal phrasing; add structure only where it clarifies.
- **Self-consistency underperforms its reputation** — reach for it only after the base
  prompt is solid and correctness justifies N× cost.
- **The colleague test (Anthropic's golden rule):** would a colleague with minimal context
  follow this prompt without confusion? If not, tighten it.

## Output format (when showing the optimized prompt)

Emit a compact block, then proceed:

```
📝 **Optimized prompt**
<the rewritten, executable version — imperative, with the filled slots inline>
```

Keep it tight (a few lines to a short paragraph). Don't pad an already-good request; if a
prompt only needed a nudge, say so briefly and show the small delta.

## Worked example

Vague: `fix the login bug`

```
📝 Optimized prompt
Debug the auth service: users report login fails after session timeout. Inspect the token
refresh logic in src/auth/. Write a failing test that reproduces the timeout case, then fix
the root cause (don't suppress the error). Run the suite and show the passing output.
```
