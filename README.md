# @argszero/cordis-plugin-thinking-loop-guard

Thinking-loop guard for the DeepSeek Harness (`dsh`). Detects an agent that
degrades into a **thinking loop** and reacts to break it before it burns tokens
until a human manually aborts the turn.

A "thinking loop" is one of three shapes, all of which a long-context model under
high reasoning effort can settle into:

1. **reasoning-only calls** — a step that emits only `reasoning-delta` chunks, with
   zero `text-delta` and zero `tool-call-delta`;
2. **restated-material calls** — a step that repeats most of the previous step's
   reasoning material (the same stalled conclusion re-derived in new words) while
   also emitting some text, so it *looks* like progress;
3. **self-repeating reasoning** — a single step whose own text is a low-entropy
   repetition ("好。执行。好。执行。").

Two further shapes never reach a call boundary at all — a call that bleeds for
minutes without ending, in the visible output or in its thinking — so they are cut
**from inside the stream** instead of judged after it; see [single-call
repetition](#single-call-repetition-maxrepeatedtext), [cycled
repetition](#cycled-repetition-maxrepeatedcyclechars) and [reasoning-channel
repetition](#reasoning-channel-repetition-maxrepeatedreasoningcyclechars).

The mid-stream rules measure a **shape** — a periodicity in the text. A sixth
shape is degenerate without being periodic at all: a call that keeps producing
sentences but has no new material left (twenty distinct sentences cycled, or the
same twenty shuffled), which no shape rule can see. That is measured as
**density** instead — see [reasoning that has run out of
material](#reasoning-that-has-run-out-of-material-minreasoningnoveltyratio).

## The gap it closes

The in-tree `guard/` family watches two failure modes, both **tool-call-centric**:

| Guard | Hook | Catches |
|---|---|---|
| `guard/timeout-policy` | `tools/execute` | a tool call that exceeds a declared `timeoutMs` |
| `guard/repeat-tool-reminder` | `tools/post-execute` | the model repeating the **same tool call** chain |

Neither fires when the model emits **no tool call at all** — the exact shape of a
thinking loop. When a model (observed with
`deepseek-v4.1-flash-expires-on-0910` under `max`/`high` reasoning effort and a
long context) keeps emitting low-entropy reasoning ("好。执行。好。", repeated
"Let me / Wait / Actually / Hmm"), the agent-loop `turn()` `while (true)` never
sets `turnEnds` (`StepEndReason` only carries `completed` / `max-tokens`), so the
turn never ends until the user aborts it. See
[deepseek-ai/deepseek-harness discussion #5976](https://github.com/deepseek-ai/deepseek-harness/discussions/5976).

## How it works

This plugin is a **community-side fix** that needs no harness patch. It observes
the public `llm/stream` waterfall (present on **dsh 0.1.2-rc.1 and 0.1.5-alpha.1**)
and tallies the `StreamChunk` composition of each loop-built model call. The live
`Agent` is reached from the request's `sessionId` via `ctx.agents.get(...)`,
so the guard works on the widely-installed 0.1.2-rc.1 as well as current master
(no dependency on the 0.1.5-alpha.1-only `agent/assistant-stream` seam).

- a chunk of type `text-delta` or `tool-call-delta` **resets** the counter — this
  call produced output, so it is not a thinking loop;
- a call that is **only** `reasoning-delta`, and at least `minReasoningChars`
  long, counts toward `maxThinkingSteps`.

When the threshold is crossed, it escalates:

1. `escalate: 'warn'` → `agent.inject(...)` a notice into the next pre-step;
2. `escalate: 'steer'` (default) → `agent.steer(...)` a "stop deliberating and act"
   steering message into the next step boundary;
3. `escalate: 'cancel'` → `agent.cancel(cause)` hard-aborts the active turn.

All three hold back while the session is waiting on a human — see
[Waiting on a human](#waiting-on-a-human).

`agent.steer()`, `agent.inject()`, and `agent.cancel()` are all public methods on
the live `Agent`. A listener can react but cannot veto/rewrite an in-flight step;
steer and cancel are sufficient to break the loop.

`agent.cancel()` takes the **closed** `AgentCancelCause` union (`user` / `parent`
/ `disposed` / `hook`) and this plugin hands it the `hook` member it owns —
`{ kind: 'hook', reason: <cancelCause> }` — so the persisted turn ending reads
`{ kind: 'aborted', reason: { kind: 'hook', reason: 'thinking-loop' } }`. The
configured `cancelCause` string is the member's `reason`, not a bare cause, and
the config surface is unchanged by that. See [Notes](#notes) for why the object
matters.

## Single-call low-entropy repetition (off by default since v0.4.0)

`repeatRatio` is the oldest content signal the guard has: the share of one call's
4-character windows that already appeared earlier in the same call. Since v0.4.0
it is **off by default** — `repeatRatio: 0`, which disables it, the same
convention `similarityThreshold` already used.

The reason is a measurement, made for issue
[#4](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/4). A
reporter was steered out of a turn that had just produced an ordinary table, and
attributed it to the 4-character gram being "about two Chinese words". Run on the
shipped function, whole call, at ~2,400 characters:

| text | chars | `repeatRatio` |
|---|---|---|
| ordinary Chinese deliberation | 2,400 | 0.81 |
| ordinary English prose | 2,400 | 0.82 |
| eight sentences cycled (a real stall) | 2,400 | 0.90 |
| legitimate log/table listing | 2,400 | 0.98 |
| `好。执行。` repeated | 3,000 | 1.00 |

English scores *higher* than Chinese, so a language-aware window would not have
helped. What moves the number is **length**: the same coherent Chinese material
measures 0.57 at 600 characters, 0.73 at 1,200, 0.78 at 1,800, 0.79 at 2,048 and
0.81 at 2,400. Because `minReasoningChars` is 2,048, every call this arm is
allowed to judge already sits in the range where ordinary prose scores 0.79–0.82
— so the old default of 0.5 flagged prose in both scripts, and raising it does
not fix that: 0.85 stops firing on prose but leaves the legitimate listing (0.98)
only 0.02 from a real loop (1.00). The three shapes overlap, so no threshold on
this statistic separates them.

The rule is kept rather than deleted — it is exact for the shape it was built
for, a single call cycling its own wording — and it is available on request:

```ts
ctx.plugin(thinkingLoopGuard, { repeatRatio: 0.9 })
```

Its notice also changed in the same release: it used to assert "a self-repeating
reasoning loop", which the measure never established. It now states what was
measured — an unusually high share of repeated wording inside a single call.

**What actually detects a loop is the breakers documented further down** —
`maxRepeatedText`, `maxRepeatedCycleChars`, `maxRepeatedReasoningCycleChars`,
`maxRepeatedArgumentCycleChars` and `minReasoningNoveltyRatio` — which run
mid-call and test exact shape (a repeated chunk, a repeating period, a collapsed
sentence inventory) rather than a coverage ratio.

## Single-call repetition (`maxRepeatedText`)

Everything above is judged **after a call ends** — which is structurally too late
for one reported failure:

> [discussion #2848](https://github.com/deepseek-ai/deepseek-harness/discussions/2848)
> — with a very large context, one model call repeated a single sentence for
> ~10 minutes: ~2825 identical text chunks, ~420,000 characters, until the user
> aborted it manually. No `finish` chunk, no stop reason, no `assistant/message`.

There is no call boundary to react at, so `maxRepeatedText` (default `60`) counts
consecutive **identical trimmed `text-delta` payloads** and, on the Nth, ends the
stream from inside the wrapper:

- the pending upstream deltas are abandoned (they are never flushed into the log);
- a terminal `finish` chunk with a `REPETITIVE_OUTPUT` failure is yielded, which
  fails the step through the loop's normal error path and reaches the
  `agent/request-error` waterfall, where a retry policy can act on the code;
- a steering correction is queued first, so the resumed turn is told what
  happened instead of silently continuing — and, since `0.7.0`, held back
  while the session is waiting on a human
  ([Waiting on a human](#waiting-on-a-human)).

Two facts make this expressible from a plugin, both verified against the sources
and re-checked by running the wrapper's own output through the shipped
`@deepseek-ai/dsh-llm/invariant`:

- the agent loop consumes the `llm/stream` iterable itself
  (`for await (const chunk of stream) live.push(chunk)`), so a listener's chunk
  reaches the same assembler an adapter's does;
- the invariant **requires** a terminal finish chunk and explicitly permits an
  `error`/`aborted` finish with blocks still open. A quiet `stop` finish is *not*
  an option — the breaker fires while the call's text block is open, and the
  invariant rejects that with `finished with N open block(s)`.

Anchoring matters: only the **trailing** run is counted, so an early legitimate
burst (a heading, a repeated log prefix) followed by real work does not trip it,
while a call that is stuck right now does.

There is deliberately **no model fallback and no automatic retry** by this
plugin: silently re-billing a degenerate model would be worse than the loop.

## Cycled repetition (`maxRepeatedCycleChars`)

Counting identical *deltas* only covers the period-1 case. The next report of the
same failure mode is a **cycle**, and it slips straight through:

> [discussion #7043](https://github.com/deepseek-ai/deepseek-harness/discussions/7043)
> — a long session (≈150 turns, heavy tool use, Windows, `deepseek-flash`) where
> the assistant starts emitting the same few meaningless short lines for tens of
> lines — `好。 / 发。 / 好。 / 好。`, and a mixed-language variant with
> `Emitting.` in front — **where a tool call should have been**. The user sees
> "it stopped again mid-task"; the model never stopped generating, it just
> generated nothing else. Frequency rises with session length (0 in the first
> third, most turns in the last third), and while degenerated it also produced a
> malformed edit that deleted a function body.

Measured against the previous version, that shape **never fired the breaker** —
not under any of four chunkings (one delta per line, per cycle, per four
characters, per character) and not within 40 repeats: the longest run of
consecutive identical deltas is **2**, against a threshold of 60. A delta-level
rule cannot see a cycle.

`maxRepeatedCycleChars` (default `64`) adds the missing rule at the character
level: when the tail of the call's visible output is an **exact repetition** of
one period no longer than that, spanning at least `minRepeatedCycleChars`
(default `256`), the same terminal `REPETITIVE_OUTPUT` finish cuts the stream. On
the reported shapes it fires after ~256–270 characters instead of never.

Why characters and why exactness:

- **Characters**, not lines: the reported period is 12 and 26 characters, and a
  provider that streams the same bleed with no line break at all is caught
  identically. Nothing depends on where the newlines land.
- **Exactness**, not a low-entropy ratio: measured on the same texts, a coverage
  measure reads **0.92–0.99** for the two reported shapes at a 512-character
  tail, but **0.72** for a 40-row markdown table, **0.76** for a 60-line log
  listing, **0.82** for generated CSS rows and **0.84** for a JSON dump.
  Separating "degenerate" from "legitimately repetitive" by 0.06 is not a margin
  worth truncating a user's call over. Verbatim periodicity is **0** for every
  one of those samples.
- A period must contain **at least two distinct characters**, so a long `=====` or
  `─────` rule line in a generated document is never read as a loop.

Both rules share one breaker and report which one fired in the log line
(`rule: identical-chunks` / `rule: repeating-cycle`). `maxRepeatedCycleChars: 0`
disables the cycle rule alone; `maxRepeatedText: 0` disables the chunk rule
alone.

## Reasoning-channel repetition (`maxRepeatedReasoningCycleChars`)

Both rules above watch the call's **visible output**, and this plugin's per-call
detector is documented as deliberately blind to reasoning, which revisits itself
legitimately. The next report is the failure that blindness costs:

> [discussion #9524](https://github.com/deepseek-ai/deepseek-harness/discussions/9524)
> — `deepseek-vision` channel, flash-tier model, thinking in Chinese: the
> thinking block degenerates into self-replication of the **shortest standalone
> sentence** — `好。好。好。`, or `Go. Go. Go.` at an action point — measured at a
> **longest repeated fragment run of 7298**, ~99% of one block being a single
> repeated character, the reply swallowed and the session unusable. The same
> environment, same language, with a pro-tier model: no degradation at all.

Nothing in v0.1.x could act on it, and that is structural rather than a missed
threshold:

- the visible-output breaker never receives a `reasoning-delta` at all;
- the per-call detector *does* read reasoning (`repeatRatio`), but only **after**
  the call has ended — and then needs `maxThinkingSteps` consecutive stalled
  calls before it reacts.

That is inverted for a block that is 99% one character: the worst call of the
session is the call nothing can interrupt, and by the time the post-call rule
reads it the call has already spent its whole output budget.

`maxRepeatedReasoningCycleChars` (default `64`) runs the **same periodic-tail
scan** on the reasoning channel, in a sibling detector that ends the stream with
the same terminal `REPETITIVE_OUTPUT` finish and the same pre-queued correction.
It differs from the visible rule in exactly **one** dimension:

- **A one-character period is admitted when the repeated character is content**
  (a letter or a digit). The visible rule refuses period 1 to spare `=====` and
  `─────` divider lines — and that exemption is exactly wrong here, because the
  reported mechanism collapses onto the *shortest* unit: excluding period 1 by
  inheritance would leave the decisive case (a single character repeated
  thousands of times) uncatchable while the rule *appeared* to cover the
  channel. A run of punctuation or whitespace is still read as layout, so a
  divider in a thinking block is not truncated; the mirror-image miss is stated
  rather than papered over — a bleed of a *purely* punctuation character (a
  one-character period of `。`) is not caught, and the reported mechanism always
  produces a unit containing a word.

Every other threshold is deliberately shared (`minRepeatedReasoningCycleChars`
defaults to the same `256`, and the period ceiling to the same `64`), so the
difference between the two channels is one concept a reader can check rather
than a second table of tuned constants. The two channels are separately
configurable and separately disableable.

Why the span minimum is `256`: anchored on the reporter's own measurements. The
reported bleeds are `Go. ` × 238 (≈950 characters) and a single-character run of
LRS 7298, while the same reporter's clean sessions measure LRS 1–2 — so 256
characters of an exact period fires inside every reported bleed and sits far
above the healthy readings. Measured on the guard itself, the reported shapes are
cut after ~256 characters, where the severe one had already emitted thousands of
the same unit.

What it is not: **a guard, not a fix.** It ends the degenerate call and steers
the resumed turn; it does not make a model stop being prone to collapse. That a
pro-tier model does not degrade in the same environment says the propensity is
model- and tier-side, which is why this plugin deliberately offers no fallback
model and no automatic retry.

## Tool-call arguments (`maxRepeatedArgumentCycleChars`, `maxToolArgumentChars`)

Every breaker above watches visible text or reasoning. The next report is the
channel neither of them receives:

> [discussion #14925](https://github.com/deepseek-ai/deepseek-harness/discussions/14925)
> — Windows, `dsh 0.2.2-rc.5`, a `generate_image` call with image generation
> enabled: **44,791 argument deltas over nearly fifteen minutes**, about 97% of
> them drawn from the same five short fragments (`{"pro`, `mpt": "`, `a cat`,
> `", "siz`, `e": 1}`). The arguments never formed valid JSON, the tool never
> ran, and the turn ended only when the provider dropped the stream
> (`PI_AI_ERROR`). Fifteen minutes of a session spent on a call that could not
> produce anything.

`tool-call-delta` carries neither visible text nor reasoning, so it reached no
rule at all — and the per-call detector only judges a call once it ends, which
this one never did. The gap was structural: a stream bleeding in the one channel
nothing observed.

`maxRepeatedArgumentCycleChars` (default `64`) applies the same periodic-tail
scan to a call's accumulated arguments, per tool-call block: a tail repeating one
period no longer than that, spanning at least `minRepeatedArgumentCycleChars`
(default `256`), ends the stream with the same terminal `REPETITIVE_OUTPUT`
finish and the same pre-queued correction. Blocks are keyed by their own index,
so two parallel calls are judged separately — a stuck call is cut while its
sibling keeps streaming.

`maxToolArgumentChars` (default `0`, off) is the coarse alternative for a
deployment that would rather bound the size than judge the shape: a flat
cumulative budget for one call's arguments, in characters. Both rules name the
tool in the notice and in the log line, because "a tool call was cut" is not
enough to act on when several are in flight.

The cycle rule is **on by default**, unlike the single-call `low-entropy` arm:
its verdict is exact periodicity, measured at **0** on every legitimate
generated document in the calibration set, so it does not need the opt-in that
statistic did. Set `maxRepeatedArgumentCycleChars: 0` to switch it off and keep
only an explicit budget, or set both to `0` to leave the channel unobserved.

Cutting a call mid-arguments is safe for what runs next: the loop reads the
assembled blocks only when the finish is **not** an error
(`packages/core/agent-loop/src/agent.ts`), so a truncated call is recorded as a
failed attempt and never dispatched. The half-formed call stays in the session
log; it does not execute.

## Reasoning that has run out of material (`minReasoningNoveltyRatio`)

Every rule above measures a **shape**: is the tail periodic, is the call silent,
is this step materially the previous one. The next report is a call that defeats
all of them at once:

> [discussion #9683](https://github.com/deepseek-ai/deepseek-harness/discussions/9683)
> — a single thinking block of **114,298 characters containing only twenty
> distinct sentences**, laid out two ways in the report: cycled in a fixed order,
> and in an order with no period at all. Measured over 503 comparable blocks, 19
> behaved this way.

Shape rules are structurally blind to it, which is why this is a second
**statistic** and not a looser threshold:

- the cycle rule's period ceiling is 64 characters; the reported cycle's period
  is **489**, so no tail is ever periodic and the rule reports 0 at every span;
- in the irregular case there is no period to find in the first place;
- the per-call rules ask whether a *step* is stalled, and a call like this emits
  text, so it looks like progress from the outside.

What it does not have is anything new to say. `minReasoningNoveltyRatio`
(default `0.05`) measures exactly that: the share of one call's **sentence
units** that are distinct, counted over the whole call rather than its tail.

- A **sentence unit** is the text between two sentence terminators (`.` `!` `?`
  `。` `！` `？` `…` or a newline), trimmed. Units shorter than
  `minReasoningSentenceChars` (default `8`) are dropped.
- There is **no periodicity requirement**. Order is irrelevant, which is the
  point: the cycled and the irregular layouts of #9683's block measure the same.
- **Whole units, never substrings.** This is load-bearing and was measured on
  #5976's own text: the substring `好。` occurs **4** times there while the text
  contains **3** units, because `完好。` ("intact") contains `好。` inside an
  ordinary word. A substring count reports repetitions no reader can see.
- `minReasoningSentences` (default `64`) is a floor on how many units a call must
  produce before its share is judged at all — a three-sentence call cannot
  demonstrate that it is out of material, and a short burst is normal.

### How the three numbers were picked

They are measured, not chosen (`measure-5..7.mjs` in the delivery notes):

| | measured |
|---|---|
| reported shapes | `0.0001` (one repeated sentence), `0.0043` (the twenty-sentence cycle, either order) |
| real text — 60 recorded reasoning blocks + 3,983 long assistant messages | never below **0.885** among the 96 that reach the unit floor |
| the plugin's own generated-document controls (table, CSS, JSON dump, log listing, code stubs, bullet list) | never below **0.35** |

Two orders of magnitude separate the reported shapes from real text, and `0.05`
sits in that gap — about the geometric mean of its two nearest neighbours, so the
exact value inside the gap is not load-bearing. The **unit floor** is what the
last row pins: a JSON dump repeats its own `"kind": "item",` line forty times, and
only the distinct `"id": N,` line on every record keeps the measure high — at a
floor of **10** those id lines stop counting and the same dump measures `0.025`,
i.e. it fires falsely. At 8 it measures `0.35`. It is also the smallest floor at
which a seven-character Chinese clause plus its `。` is still countable, so it is
pinned from both sides.

### What it still cannot see

Stated rather than papered over. #5976's **fifth** reported form is short
two-character fragments (`好。` / `发。` / `写。`) interleaved among ordinary
sentences — 142 of them in a 2,173-character step, against a same-session
baseline of 0–3 per thousand. Its statistic is fragment *density*, not repetition
*share*: the fragments are short enough that the unit floor drops them, and the
ordinary sentences around them keep the share high. Catching it needs the
reporter's own per-call reasoning to calibrate against, which has been asked for
and not yet received; a threshold picked without it would be a guess.

**Scope:** reasoning channel only, deliberately. The visible channel legitimately
carries generated documents whose lines repeat (the JSON dump above is exactly
that), so its repetition rules stay the two exact-period ones.

## Waiting on a human

A correction delivered while the session is paused for a person answers nobody: it
preempts the question on screen, and in the `cancel` setting it can abort the very
step the prompt belongs to. Issue
[#4](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/4) asked
for the guard to stand down in that window; since `0.7.0` it does, by default
(`deferWhileAwaitingHuman`).

Two things count as waiting on a human, and both are read from the session log
rather than from an interaction service this plugin does not inject:

| signal | opens the wait | closes it |
|---|---|---|
| a permission prompt | `approval/asked` | `approval/decided` |
| a question to the user | an `ask_user_question` `tool/call` | that call's `tool/result` |

While at least one is open:

- **a `warn`/`steer` notice is held.** The newest wins — every notice here is
  about the same loop — and it is delivered to the agent that produced it as soon
  as the last prompt closes, so the resumed turn is still told.
- **a `cancel` is withheld, not replayed.** Aborting a paused turn answers
  nothing, and delivering that abort after the human unblocked the turn would be
  worse. The guard re-fires on the following calls if the loop is real.
- **a mid-stream break still happens.** Ending one runaway call speaks to nobody,
  and its terminal `finish` chunk is stream grammar rather than a message.

`turn/end` closes every open wait. The approval pair is written inside one turn,
so a prompt that never got its `approval/decided` — a cancelled step, a window the
human closed — would otherwise mute the guard for the rest of the session.

**Boundary:** the question signal is exact in `tool-ask-user`'s default `legacy`
mode, where the call returns only after the human answers. In `timed` mode that
tool acknowledges at once and the answer arrives later, so the guard cannot see
the wait and reacts exactly as it did before `0.7.0`. A permission prompt is
unaffected by that mode and is always observed.

Set `deferWhileAwaitingHuman: false` to restore the unconditional reaction.

## Install

```sh
dsh plugin --profile <profile> add github:argszero/cordis-plugin-thinking-loop-guard
```

The git spec installs the tree this README describes; `npm install` on its own never attaches a plugin to a profile — `dsh plugin add` is what writes the row that makes it load.

Load it as an `@deepseek-ai/cordis` plugin in your `dsh` profile, or mount the
bundle patch:

```yaml
# cordis.patch.yml (already packaged in this plugin)
- insert:
    - id: thinking-loop-guard
      name: '@argszero/cordis-plugin-thinking-loop-guard'
```

## Configuration

```ts
interface Config {
  /** Consecutive stalled calls before reacting. Default 3. */
  maxThinkingSteps?: number
  /** Minimum reasoning text in one call before it is judged at all. Default 2048 chars. */
  minReasoningChars?: number
  /** Intra-call repeated-gram coverage at which a call is flagged. `0` disables it, which is the default since v0.4.0. Set it explicitly (e.g. `0.9`) to judge one call. */
  repeatRatio?: number
  /** Cross-call similarity: how much of the previous call's distinct reasoning must reappear before this call counts as a repetition. 0 disables. Default 0.8. */
  similarityThreshold?: number
  /** Action on a threshold crossing: 'warn' | 'steer' (default) | 'cancel'. */
  escalate?: 'warn' | 'steer' | 'cancel'
  /** Hold the reaction while a human is being waited on, releasing a held notice when the answer lands. Default true. */
  deferWhileAwaitingHuman?: boolean
  /** How many times one agent may be reacted to before the guard stops re-firing. Default 4. */
  maxFires?: number
  /** Cancel cause *reason* when escalate is 'cancel'. Default 'thinking-loop'. */
  cancelCause?: string
  /** Consecutive identical visible-output chunks that end the stream mid-call. 0 disables. Default 60. */
  maxRepeatedText?: number
  /** Longest repeating period of the visible output, in characters, that ends the stream mid-call. 0 disables. Default 64. */
  maxRepeatedCycleChars?: number
  /** Shortest tail span that must be an exact repetition of one period before the cycle rule fires. Default 256. */
  minRepeatedCycleChars?: number
  /** Longest repeating period of the call's REASONING, in characters, that ends the stream mid-call. 0 disables. Default 64. */
  maxRepeatedReasoningCycleChars?: number
  /** Shortest reasoning tail span that must be an exact repetition of one period before the reasoning rule fires. Default 256. */
  minRepeatedReasoningCycleChars?: number
  /** Longest repeating period of a TOOL CALL's arguments, in characters, that ends the stream mid-call. 0 disables. Default 64. */
  maxRepeatedArgumentCycleChars?: number
  /** Shortest argument tail span that must be an exact repetition of one period before the argument rule fires. Default 256. */
  minRepeatedArgumentCycleChars?: number
  /** Cumulative argument characters one tool call may stream before it is cut. 0 disables. Default 0. */
  maxToolArgumentChars?: number
  /** Shortest sentence unit of the REASONING, in characters, that counts toward the density measure. Default 8. */
  minReasoningSentenceChars?: number
  /** Sentence units a call must produce before its density is judged at all. Default 64. */
  minReasoningSentences?: number
  /** Lowest share of a call's reasoning sentence units that must be distinct before the call is judged degenerate. 0 disables. Default 0.05. */
  minReasoningNoveltyRatio?: number
  /** Error code on a mid-stream break. Default 'REPETITIVE_OUTPUT'. */
  breakCode?: string
  /** Steer the agent after a mid-stream break so the resumed turn is corrected. Default true. */
  breakCorrection?: boolean
}
```

## Notes

- Per-`Agent` state is kept in a `WeakMap`, so a disposed agent is collected and
  its counters dropped.
- **A reaction does not latch.** A single steer often does not break a strong loop,
  so after firing the run counter resets and the guard re-fires after another
  `maxThinkingSteps` stalled calls, up to `maxFires` times. Set `maxFires: 1` to
  restore the old one-shot behaviour.
- The cross-call signal is **containment of the smaller gram set**, not Jaccard
  similarity. A stuck model usually restates the previous step's material and
  appends another sentence; Jaccard would dilute that with the new material and
  read the step as progress, while containment reports the repetition directly.
- A call shorter than `minReasoningChars` is **never counted**, and what it does
  to the run depends on whether the call produced output. A reasoning-only burst
  is neither counted nor treated as progress — a brief "ok, continuing" must not
  clear a run built from substantive steps. A short call that *did* emit visible
  output **ends the run**, because output is the same signal the `reasoning-only`
  branch rests on. The counter is a count of **consecutive** stalled calls, and an
  answer in between makes any count across it non-consecutive; skipping such a
  call let two stalls stand on either side of real work and fire on a run nothing
  had continued (issue [#4](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/4),
  amplifier 1).
- Both content checks are cheap O(n) heuristics over fixed-length grams
  (language-agnostic, so CJK with no whitespace works) and run only once a call is
  already long, so cost is bounded.
- **The cancel cause must be a union member.** `AgentCancelCause` is closed
  (`packages/core/session/src/types.ts`), and the loop reads the abort signal back
  with `abortedCancelCause()` (`packages/core/agent-loop/src/agent.ts`), whose last
  branch is `default: return assertNever(cause)`. Handing it a bare string throws
  **inside the turn's `catch`**, so the `turnEnds` assignment never runs and the
  `finally` writes `turn/end` with `reason: null`. Nothing on the write path
  checks that field, so the null reaches the log — and one null reason is enough to
  make the client's turn rendering throw and blank **every** session in the list
  (discussions #8832, #9156). This plugin emits the `hook` member it owns;
  `test/cancel-cause.spec.mjs` pins the emitted object, the persisted ending, and
  the bare-string control that still reproduces `{"reason":null}`.

## Analyzing a session offline (`tools/analyze-session.mjs`)

When the guard fires — or when it *should* have fired and did not — the next
question is what the model actually did. This tool replays a **session jsonl**
through the **same `LoopDetector` the plugin runs**, so its verdict is the
installed guard's verdict, not a second opinion from a re-implementation:

```sh
node node_modules/@argszero/cordis-plugin-thinking-loop-guard/tools/analyze-session.mjs \
  ~/.dsh/sessions/<session>.jsonl
```

```text
  #   turn/step   reasonChars  textChars  chunks  verdict             fired  repeatedRun  cycleSpan  reasonCycle  novelty  argChars  break
   1  0/0                  87          0       0  reasoning-only                       0          0            0    1.000         0
   2  0/1                  87         14       1  repeated-material   repeated-material            1          0            0    1.000         0
   3  0/2                  96          2       1  progress                             1          0            0    1.000         0
   4  0/3                  92          2       1  progress                             1          0            0    0.667         0

stalled steps: 2/4  (over the 4 step(s) this tool could read — see coverage)  |  reactions: 1  |  steps that emitted text: 3
intra-call repetition: 0 call(s) would be cut mid-stream (0 by identical chunks, maxRepeatedText = 60; 0 by a repeating cycle in the visible output, ...; 0 by a repeating cycle in the reasoning, ...; 0 by exhausted material in the reasoning, ...; 0 by repeated tool-call arguments, ...)
```

The `repeatedRun` / `cycleSpan` / `reasonCycle` / `novelty` / `argChars` /
`break` columns describe the intra-call rules: [identical deltas](#single-call-repetition-maxrepeatedtext),
[cycled visible output](#cycled-repetition-maxrepeatedcyclechars), [cycled
reasoning](#reasoning-channel-repetition-maxrepeatedreasoningcyclechars),
[exhausted reasoning](#reasoning-that-has-run-out-of-material-minreasoningnoveltyratio)
and [repeated tool-call arguments](#tool-call-arguments-maxrepeatedargumentcyclechars-maxtoolargumentchars),
whose verdict also names the block that tripped and its argument size.
`novelty` is the share of the call's sentence units that were new material, read
at the moment the density rule would have fired and otherwise over the whole
call, so a `1.000` on a call that says the same three sentences says "every unit
was distinct" rather than "not measured" — the fourth call above repeats one of
its three sentences and reads `0.667`. Every
rule the plugin ships is answered here in the same release, because a rule the
plugin has and the tool does not would make the tool quietly wrong about the very
sessions it is run on. Replayed against a session shaped like discussion #2848 —
one call streaming 2825 identical text chunks — the tool reports `repeatedRun
2825 / BREAK` **while the cross-call verdict stays `progress`**, which is the
point: that failure is invisible to every per-call rule.

- Override the detector knobs to match your profile: `--similarity 0.6`,
  `--threshold 2`, `--min-chars 512`, `--max-fires 4`,
  `--max-repeated-text 60`, `--max-repeated-cycle 64`,
  `--max-repeated-reasoning-cycle 64`, `--min-reasoning-sentence-chars 8`,
  `--min-reasoning-sentences 64`, `--min-reasoning-novelty 0.05`,
  `--max-repeated-argument-cycle 64`, `--min-repeated-argument-cycle 256`,
  `--max-tool-argument 0`. `--json`
  emits the raw per-step records.
- It reads **all three** durable attempt formats: `assistant/chunk` (session
  format v1, dsh ≤ 0.1.2-rc.1), and from session format v2 (dsh ≥ 0.1.3-alpha.1,
  commit `f99b06eaed`) both `assistant/message` — one event per model call that
  committed a surface message, which is **every successful call** — and
  `assistant/attempt` (one event per call that committed none: failed, retried,
  cancelled). Those names do not overlap, so a reader can only be
  format-specific; a reader that knows only `assistant/attempt` sees the
  failures and none of the successes. Inside a compacted stream it reads
  `text-chunks`, `reasoning-chunks` and `tool-call-chunks` (the tool-call group
  keys its deltas `args` on current master and `texts` on 0.1.5/0.1.6; both are
  read), and an `assistant/message` whose stream omits a channel is completed
  from the assembled `message.content` blocks — each channel counted once, from
  the stream where the stream has it.
- Unparseable lines and unknown record types are skipped rather than guessed at,
  so a future format addition degrades to "fewer steps observed", never a wrong
  verdict — **and every skip is reported**, because a zero you cannot distinguish
  from "nothing was readable" is not a verdict:

  ```text
  stalled steps: 0/161  (over the 161 step(s) this tool could read — see coverage)
  …
  coverage: 41207 line(s) — 38902 parsed (assistant/message 38899, assistant/attempt 3), 2305 skipped
    skipped by type: user/message 12, tool/result 40, reasoning-chunks 2200, (no type) 53
    ⚠ reasoning-chunks (2200) look like assistant stream content and are NOT in the verdict —
      it covers only the 161 step(s) above. If your file flattens stream records to top-level
      lines, the tool cannot attribute them to a (turn, step); it reports them here instead of guessing.
  ```

  `--json` carries the same numbers under `coverage`, with
  `verdictScopeIncomplete` as the machine-readable flag: **read `stalled` only
  together with it.** An empty step list is reported the same way — it means the
  two readable event types are absent, not that the session was healthy.
- Your session file never leaves your machine; the tool only reads it.

## Version history

| Version | Change |
|---|---|
| 0.8.0 | **Admits the `0.3.0` line, which the shipped range refused.** By the reporter of PR [#5](https://github.com/argszero/cordis-plugin-thinking-loop-guard/pull/5) (`sf-jin-ku`, cco): the range ended at `>=0.2.3-alpha.1 <0.3.0-0`, whose comparators name no `0.3.0` tuple, so a `0.3.0` profile failed the peer check and `dsh` skipped the bundle. A new segment `>=0.3.0-alpha.1 <0.4.0-0` admits the line, and the record gains the five published versions that were admitted but unmeasured — `0.2.3-alpha.3`, `0.2.3-alpha.4`, `0.3.0-alpha.1`, `0.3.0-rc.1`, `0.3.0-rc.2` (thirty-two lines become thirty-seven). `@deepseek-ai/cordis` gains `4.2.0-alpha.2` through `4.2.0`, the builds those lines install (`~4.2.0-alpha.2` / `~4.2.0-alpha.3` / `~4.2.0-alpha.4` / `~4.2.0`), already covered by the existing `>=4.2.0-alpha.1 <5` segment. Measured on this tree with `node scripts/probe-lines.mjs --line=<v>`: `0.2.3-alpha.3`, `0.2.3-alpha.4`, `0.3.0-alpha.1`, `0.3.0-rc.1` and `0.3.0-rc.2` each report 149 passing plus one skipped (grammar cross-check), and the full suite passes 171/171 on the pinned `0.2.0-rc.2` devDeps. No source change: the `llm/stream` seam, `createUserMessage`, `isAgentLoopRequest` and `markAgentLoopRequest` are unchanged in `0.3.0-rc.2`. The upper-bound assertion moves from `<0.3.0-0` to `<0.4.0-0`. |
| 0.7.0 | **A reaction no longer talks over a question the agent is waiting on** (issue [#4](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/4), the reporter's second request). The correction is delivered into a turn that is paused for a person, which preempts the prompt on screen, and an `escalate: 'cancel'` can abort the step that prompt belongs to. The wait is observable without injecting an interaction service: `approval/asked`→`approval/decided` is an audit pair the approval service writes inside one open turn, and an `ask_user_question` `tool/call` with no `tool/result` yet is an outstanding question in that tool's default `legacy` mode. A new `session/event` listener folds both into a per-session wait; while any prompt is open a `warn`/`steer` notice is held and delivered to its own agent once the last answer lands (newest wins), and a `cancel` is withheld rather than replayed. The mid-stream break and its terminal `finish` are untouched — ending one runaway call speaks to nobody. `turn/end` closes every open wait, so a prompt that never got its decision cannot mute the guard for the rest of the session. `deferWhileAwaitingHuman` (default `true`) is the opt-out. The listener binds `session/event` by name with a narrowed structural shape rather than adding `@deepseek-ai/dsh-session` to the peer matrix, which would put all thirty-two admitted lines back through the probe; a line that never emits these events simply never defers. `test/awaiting-human.spec.mjs` holds eight arms — the control that still steers, both prompt kinds holding and releasing, an ordinary tool call holding nothing, two prompts releasing only on the last answer, the withheld cancel plus its resumption, the `turn/end` sweep, and the opt-out — and the six behaviour arms fail on `0.6.0` on their own assertions. |
| 0.6.0 | **The offline analyzer answers for the tool-call argument channel, which `0.5.0` left out.** The analyzer's job is "would the installed guard have cut this call?", and its own header states the rule that keeps that true: every breaker the plugin ships is answered here in the same release. `0.5.0` added the argument breaker and did not add it here, so the tool printed `0 call(s) would be cut mid-stream` about the exact shape the release was built for — measured on a fixture of discussion #14925's five cycling fragments, `0.5.0`'s analyzer reports `wouldBreak false` while the shipped breaker trips `repeating-tool-arguments` on the same deltas. The tool now replays the **shipped `ToolArgumentBreaker`** in stream order over each call's argument deltas, per block index, and reports `argumentChars` plus the tripping block's index, tool name and size, so a cut in one of two parallel calls is attributable. The packed `tool-call-chunks` record carries no block index of its own, so its deltas are folded onto block 0 and the README says so rather than implying a precision the format does not have. `--max-repeated-argument-cycle`, `--min-repeated-argument-cycle` and `--max-tool-argument` match the other rules' flags. `test/analyzer-arguments.spec.mjs` holds six arms — the reported shape from both durable formats, the block index and tool name, a legitimate 14,000-character payload as the false-positive control, two parallel calls where only the stuck one trips, the budget rule reporting itself, and a **drift guard** that fails by name when the schema resolves a numeric threshold the tool does not carry, which is the check that would have caught this release. The first two arms fail on `0.5.0` on their own assertions. |
| 0.5.0 | **Tool-call arguments get their own breaker** (discussion [#14925](https://github.com/deepseek-ai/deepseek-harness/discussions/14925)). One `generate_image` call streamed 44,791 argument deltas over nearly fifteen minutes, ~97% of them from five cycling fragments, and never formed JSON; the breakers above read visible text and reasoning only, so `tool-call-delta` reached none of them, and the per-call detector judges a call only after it ends — which this one never did. `maxRepeatedArgumentCycleChars` (default `64`, floor `256`) runs the periodic-tail scan on a call's accumulated arguments, keyed by block index so parallel calls are judged separately; `maxToolArgumentChars` (default `0`, off) is a flat cumulative budget for deployments that prefer a size bound. Both route into the existing terminal `REPETITIVE_OUTPUT` finish and name the tool, and the cut is safe for dispatch because the loop reads assembled blocks only when the finish is not an error. `test/tool-argument-breaker.spec.mjs` fails on `0.4.2` on its own assertions — the reported shape not cut, and the tool not named. |
| 0.4.2 | **A short call that produced output now ends the stalled run instead of being skipped** (issue [#4](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/4), amplifier 1). The entry point checked `minReasoningChars` before it looked at `hasOutput`, so a call under the floor returned early and neither counted nor reset — and the floor is 2,048, which real answers sit under: the report's own session had a normal answer at 2,026 characters. Two stalls before it and one after made three, and the guard steered at a point where the user was waiting for a decision. The output signal does not need the material floor: a call that emitted visible text or a tool call is progress by the same rule the `reasoning-only` branch uses (`!hasOutput`), so it now clears the counter. A short **reasoning-only** burst still neither counts nor resets, which is what the floor is for — its material is too thin to judge for repetition. The practical difference is that the count is now consecutive by construction: the same three-stall run separated by an answer no longer fires, and it does fire again once three stalled calls actually follow each other. `test/detection.spec.mjs` states both halves — the reasoning-only burst that must hold the run, and the answer that must end it — and the second fails on `0.4.1` on its own assertion, with no missing symbol to blame. The offline analyzer needed no change: it calls the same `observe`. |
| 0.4.1 | **Admits the `0.2.2` and `0.2.3` lines, which the shipped range refused, and the cordis build the newest of them installs.** `dsh`'s own `next` tag is `0.2.2-rc.5` and its `alpha` tag `0.2.3-alpha.2`, so every default install resolved into an `ERESOLVE`: the range ended at `>=0.2.1-alpha.1 <0.3.0-0`, whose comparators name no `0.2.2` tuple, so under npm's reading both lines were refused. `@deepseek-ai/cordis` was worse and older: `^4.0.2` refuses `4.2.0-alpha.1` under both readings and `4.0.5-alpha.1` under npm's — the builds `0.2.3-alpha.2` and `0.2.1-alpha.1` respectively install. The last segment becomes three (`<0.2.2-0`, then `0.2.2-rc.1`–`0.2.3`, then `0.2.3-alpha.1`–`0.3.0-0`) and cordis gets four, so both readings admit the same set again; `0.2.2-alpha.2`/`alpha.3` stay out because nothing was run against them. Fixing the instrument came first and is part of the release: the probe pinned each line's peers off that line's own `dsh-agent` alone, and from `0.2.2-rc.5` on `@deepseek-ai/dsh-llm` declares a peer of its own, `@deepseek-ai/dsh-error`, which `dsh-agent` never names — so the probe's tree was missing that package and the suite died with `ERR_MODULE_NOT_FOUND` before a single test ran, which reads as "the line is broken" when it is the probe that left a package out. `linePeers` now closes over whichever package declares a peer, transitively. `npm run test:probe-lines` then re-measured **every** admitted line — thirty-two, including the twelve versions published since the record was frozen on 2026-10-18 — and all pass: the fifteen lines through `0.2.0-rc.2` report 141 tests, the seventeen from `0.2.1-alpha.1` on 140 plus the one grammar arm those lines must skip. `test/peer-range.spec.mjs` gains the same computed-admission check for cordis that the dsh pair already had, and `test/peer-lines.mjs` carries a frozen cordis list beside the dsh one. |
| 0.4.0 | **The single-call `low-entropy` arm is off by default, and its notice stops claiming a loop** (issue [#4](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/4)). The reporter's source reading was correct and its diagnosis was not: `repeatRatio` saturates with length rather than biasing CJK. Measured on the shipped function at ~2,400 characters, ordinary Chinese scores 0.81 and ordinary English 0.82, a real eight-sentence cycle 0.90, a legitimate log/table 0.98 and a true `好。执行。` loop 1.00; on the same coherent material the ratio climbs 0.57 → 0.73 → 0.78 → 0.79 → 0.81 at 600/1,200/1,800/2,048/2,400 characters. Since `minReasoningChars` is 2,048, every call the arm may judge sits where prose already crosses the old default of 0.5, so neither 0.5 nor the reporter's proposed 0.7 separates, and 0.85 leaves the legitimate listing (0.98) only 0.02 from the loop (1.00) — the shapes overlap, so no threshold on this statistic works. The arm is kept rather than deleted, because it is exact for the shape it was built for; `repeatRatio: 0` (the new default) disables it, matching the convention `similarityThreshold` already used, and a brief call is still neither counted nor reset. The `low-entropy` notice now states what was measured instead of asserting "a self-repeating reasoning loop". The offline analyzer's defaults move with the plugin's and gain `--repeat-ratio`, so a recorded session can still be asked for the arm. `test/low-entropy-calibration.spec.mjs` pins the decision against 2,400-character samples of both scripts, the opt-in control, the default value, the notice wording, and the analyzer's agreement with the plugin — five of its nine arms fail on 0.3.3, each naming the behaviour this release adds. |
| 0.3.3 | **The offline analyzer reads successful model calls again.** `f99b06eaed` ("embed assistant streams in format v2", first shipped in `dsh-v0.1.3-alpha.1`) split one model call across two events: `assistant/message` for a call that committed a surface message, `assistant/attempt` for a call that committed none. The analyzer dispatched on `assistant/chunk` and `assistant/attempt` only, so every **successful** call fell through to the skipped-type inventory: on a v2 session it reported `stalled 0/N` over the failed attempts alone, and its own `⚠ … look like assistant stream content` warning then explained away the mass it had just discarded. That is precisely the reading issue [#1](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/1) was opened on, so the tool that was supposed to answer the report was reproducing it. `assistant/message` is now a third readable format, sharing one flattening path with `assistant/attempt`; when a message's compacted `stream` omits a channel, the assembled `message.content` blocks complete it, each channel counted exactly once. The four new tests pin the success path, the block fallback, the once-per-channel rule in **both** directions, and the `block-start`/`block-end`/`usage`/`finish` chunk kinds as known framing rather than format drift. Five mutations were run against them: dropping the per-channel guard survived the original "both channels in the stream" fixture — that fixture is answered by an earlier short-circuit — so a half-populated-stream test was added until it died; removing the pre-short-circuit itself is an equivalent mutant, because the per-channel guards already skip both channels. |
| 0.3.2 | **Admits the whole `0.2.1` line, which the previous range excluded — and that exclusion was a silent break, not a conservative one** (issue [#3](https://github.com/argszero/cordis-plugin-thinking-loop-guard/issues/3)). The range ended at `>=0.2.0-rc.1 <0.2.1`, and dsh drops a profile bundle whose peers are unmet rather than warning about it (`unmetRequirements`, `packages/boot/app-boot/src/plugin-compatibility.ts`): installing the plugin beside a `0.2.1` dsh would have stopped it loading on the day that line shipped. The reason it was excluded is real but was answered with the wrong instrument: commit [`f028f25667`](https://github.com/deepseek-ai/deepseek-harness/commit/f028f25667) (2026-09-30, "remove runtime invariant plugins") deleted `@deepseek-ai/dsh-invariants` and every `<pkg>/invariant` subpath, so the arm that ran the plugin's synthesized `finish` through the real stream-grammar validator had nothing to call on those lines. Refusing the line protected the suite's completeness at the user's expense — a line the suite cannot fully test is still a line a user runs. The arm now **asks the shipped module where the line still publishes it and falls back to a frozen transcription** (`test/grammar.mjs`) where upstream removed it, naming the regime in the test title; `test/grammar.spec.mjs` holds the transcription to the module on every line that has one and reports itself skipped, with that reason, where none exists. `npm run test:probe-lines` re-measured **all twenty-two admitted lines** with every dsh peer pinned to the line: the fifteen lines through `0.2.0-rc.2` pass 135 tests, and each of the seven `0.2.1` lines passes 134 with exactly that one arm skipped — start there if a future line needs the same treatment. No `engines.dsh` field was added: in `unmetRequirements` it takes the decision alone, so declaring it would turn a measured per-line claim into an untested assertion that overrides the peer data. |
| 0.3.1 | **The same code as 0.3.0, republished with a correct commit pointer.** `0.3.0` was published before its own commit existed, so the registry recorded the *previous* release's commit (`5f754cf`) as its `gitHead` — the tarball was right and the pointer was wrong, which is exactly the sort of thing a source-verifying consumer should not have to discover. No behaviour change; the file hashes of `lib/` are identical. Use this version. |
| 0.3.0 | Adds the **density rule** (`minReasoningNoveltyRatio`, default 0.05; `minReasoningSentenceChars`, default 8; `minReasoningSentences`, default 64) for discussion [#9683](https://github.com/deepseek-ai/deepseek-harness/discussions/9683): a call that keeps producing sentences but has no new material left is now cut mid-call, which no shape rule can do. The reported block is 114,298 characters containing **only twenty distinct sentences**, cycled in one layout and irregular in another — the cycle rule's period ceiling is 64 and the reported period is 489, so no tail is ever periodic and it reports 0 at every span; the irregular layout has no period at all. The measure is the share of a call's **sentence units** (text between sentence terminators `.` `!` `?` `。` `！` `？` `…` or a newline, trimmed) that are distinct, counted over the whole call rather than its tail — a different statistic over the same characters, not a looser threshold. Whole units, never substrings: on #5976's own text the substring `好。` occurs 4 times while there are 3 units, because `完好。` contains it inside an ordinary word. Calibrated on the report's own shapes (0.0001 and 0.0043), 4,043 real texts (never below 0.885 once the unit floor is reached) and this plugin's six generated-document controls (never below 0.35) — `0.05` is roughly the geometric mean of its two nearest neighbours, and the unit floor of 8 is pinned from both sides (at 10 the JSON dump control fires falsely; at 8 a 7-character Chinese clause is still countable). The fifth shape of #5976 — two-character fragments interleaved among ordinary sentences — is **not** reached, because its statistic is fragment density rather than repetition share, and the README says so with the numbers. The analyzer gains the matching `reasoningNovelty` column, `--min-reasoning-novelty` and the summary line in the same release, for the same reason 0.2.0 added `reasoningCycleSpan`. `test/reasoning-novelty.spec.mjs` covers the primitive, the substring trap, both reported layouts, the six negative controls, the independent off switch, and the `apply()` cut through the shipped `llm/invariant`. |
| 0.2.0 | Adds the **reasoning-channel breaker** (`maxRepeatedReasoningCycleChars`, default 64; `minRepeatedReasoningCycleChars`, default 256) for discussion [#9524](https://github.com/deepseek-ai/deepseek-harness/discussions/9524): a call whose **thinking** collapses onto the shortest standalone sentence (`好。好。好。`, `Go. Go. Go.`) is now cut mid-call, which no shipped rule could do — the visible-output breaker never receives a `reasoning-delta`, and the per-call detector only reads reasoning after the call has ended and then needs three consecutive stalled calls. Same algorithm and same span/period thresholds as the visible cycle rule, in a sibling detector, with one deliberate difference: a **one-character period is admitted when the repeated character is content**, because the reported mechanism collapses onto the *shortest* unit and the output rule's divider exemption would have left the decisive single-character case uncatchable. The miss that symmetry buys (a purely punctuation bleed) is documented rather than papered over. The analyzer gains the matching `reasoningCycleSpan` column in the same release, because a rule the plugin ships and the tool does not answer for would make the tool quietly wrong about the sessions it is run on. `test/reasoning-breaker.spec.mjs` covers the primitive, the period-1 decision, the false-positive controls, the `apply()` cut through the shipped `llm/invariant` (with a **reasoning** block still open), and the independent off switches. |
| 0.1.12 | **Fixes a `turn/end` corruption this plugin was producing.** `escalate: 'cancel'` handed `agent.cancel()` a bare string cast to `AgentCancelCause`, a union core treats as closed (`user` / `parent` / `disposed` / `hook`). The loop reads the abort signal back with `abortedCancelCause()`, whose last branch is `default: return assertNever(cause)` — so the out-of-union cause threw **inside the turn's `catch`**, `turnEnds` stayed `null`, and the `finally` appended `{ turn, reason: null }`. The write path does not check that field, so the null reached the log; one such record makes the client's turn rendering throw and blanks the entire session list (discussions [#8832](https://github.com/deepseek-ai/deepseek-harness/discussions/8832), [#9156](https://github.com/deepseek-ai/deepseek-harness/discussions/9156)). The guard now emits the `hook` member it owns — `{ kind: 'hook', reason: <cancelCause> }` — the same shape core writes for `deepseek-account/signed-out`; the persisted ending is `{ kind: 'aborted', reason: { kind: 'hook', reason: 'thinking-loop' } }`. The config surface is unchanged (`cancelCause` is still the string, now read as the member's `reason`). `test/cancel-cause.spec.mjs` pins the emitted object, the round-trip, and the bare-string control that still reproduces `{"reason":null}`; `scripts/witness-cancel-cause.mjs` proves the boundary across published lines (`0.1.6-alpha.2` has no `abortedCancelCause`; `0.1.7-rc.2` and `0.2.0-rc.2` do, and both now end the turn with a *readable* reason). |
| 0.1.11 | **Documentation only — no code change.** The README now documents the **v4 message-source trap** that issue #2 hit, because it is ecosystem-wide rather than specific to this plugin: a shared `{ kind: 'plugin' }` entry was still in `MessageSourceMap` through the 0.1.6 line, so a plugin built against an older line compiles clean and is refused *at write time* on a v4 session; and the two delivery paths (`steer` → `user/message`, `inject` → `agent/inbox/spliced`) are refused by different validators, so a test that covers one proves nothing about the other. Shipped as its own version rather than folded into 0.1.10 because 0.1.10 was already published and npm renders the package page from the published tarball. |
| 0.1.10 | Fixes issue #2: the injected notices now carry a **producer-owned `source.kind`**. On session format v4 both injection paths — `agent.steer(...)`, which lands as `user/message`, and `agent.inject(...)`, which lands as `agent/inbox/spliced` — stamped `kind: 'plugin'`, a source kind v4 retired. The encoder refuses that *per row* and therefore refuses the whole turn (`format v4 message requires a producer-owned source kind`), so the guard whose job is to end a loop ended the turn instead, on the first notice it ever emitted. Both paths now stamp `kind: 'plugin:thinking-loop-guard'` — the same shape the v3→v4 migration rewrites historical rows into. `test/source-kind.spec.mjs` pins both paths (reverting the kind fails it). Also in this release: the peer range admits `0.1.7-alpha.1`, which had been excluded for an artifact of how the line was measured rather than anything about the line itself, and `npm run test:probe-lines` now re-measures every claimed line with **all** of that line's dsh peers pinned — pinning only the two packages this source imports let npm derive the other peers from newer builds, which is what made an earlier probe report three good lines as broken. |
| 0.1.9 | The analyzer now **discloses what it did not read**. Issue #1's follow-up: a reporter ran it on a flattened dump, got `stalled 0/161`, and had to establish by hand that the reasoning behind those turns sits in lines the tool never parses — a silent skip and an absent event printed the same zero. Every run now ends with a coverage block (lines parsed, skipped-by-type inventory, records dropped inside parsed events) plus a warning when a skipped type's name says it carries assistant stream content, `--json` carries `verdictScopeIncomplete`, and the `stalled` line states that it covers only the steps read. Also reads the `args` key that current master uses for `tool-call-chunks` (`texts` on 0.1.5/0.1.6): missing it dropped every tool-argument delta and flipped `hasOutput` on a call whose only output was a tool call. |
| 0.1.8 | Adds the **cycle rule** (`maxRepeatedCycleChars`, default 64; `minRepeatedCycleChars`, default 256) for discussion [#7043](https://github.com/deepseek-ai/deepseek-harness/discussions/7043): a call bleeding a *cycle* of short lines no longer needs 60 byte-identical deltas to be cut. Measured, the previous version never fired on that shape under any chunking (longest identical run 2). Exact verbatim periodicity was chosen over a low-entropy ratio because the ratio only separates the loop from legitimately repetitive output by ~0.06. The breaker now logs which rule fired. |
| 0.1.7 | Admits the **0.1.3-alpha.2 line and the whole 0.1.6 line**. The shipped range had gone stale: it refused the newest dsh release, so `npm install` failed with `ERESOLVE` for a plugin whose suite passes there. Every admitted line is now one the suite has been run against with all dsh peers pinned to it. `test/peer-range.spec.mjs` computes the admitted set with `semver` instead of pattern-matching the range string. |
| 0.1.6 | Adds the **mid-stream breaker** (`maxRepeatedText`, default 60) for discussion [#2848](https://github.com/deepseek-ai/deepseek-harness/discussions/2848): one call repeating the same `text-delta` is now cut *inside* the call with a terminal `REPETITIVE_OUTPUT` finish, because the per-call detectors above cannot reach a call that never ends. The analyzer reports `repeatedRun`/`break`. |
| 0.1.5 | Ships `tools/analyze-session.mjs`, an offline session analyzer that replays a session jsonl through the same detector (both durable attempt formats). Exposes `./tools/*` in `exports`. |
| 0.1.0 | First release. Listened on `agent/assistant-stream` — **broken on 0.1.2-rc.1** (that event is 0.1.5-alpha.1-only). Issue #1. |
| 0.1.1 | Switched to the `llm/stream` waterfall (present on both lines). |
| 0.1.2 | Declared `inject = ['agents']` (without it `apply()` throws `cannot get property "agents" without inject` and every session fails to run). Fixed the base-less peer range. |
| 0.1.3 | Fixed the peer range for the 0.1.5 line (`>=0.1.2-rc.1 <0.2.0` alone admits only `0.1.2-rc.1`). |
| 0.1.4 | Fixed the **detector**: added cross-call restated-material detection, stopped resetting on incidental text output, and made reactions re-fire instead of latching. Issue #1's re-test on 0.1.2-rc.1 showed the loop recurring with 0.1.3 loaded and firing. |

## Compatibility

- **Every published dsh line from 0.1.2-rc.1 through 0.3.0-rc.2** —
  thirty-seven lines — works: each has had the full suite run against it with
  **every** dsh package pinned to that single line (`tsc` clean). That matrix is
  not a table
  kept by hand: `npm run test:probe-lines` installs each line into its own tree
  and runs it, and `test/peer-lines.mjs` is the record both it and the range test
  read.
- As of `0.8.0` the suite reports **150 tests** on the fifteen lines through
  `0.2.0-rc.2`, and **149 passing plus one skipped** on each of the twenty-two
  lines from `0.2.1-alpha.1` on. Those two figures move whenever an arm is
  added; `npm run test:probe-lines` is what produces them, and it runs every
  spec file that exercises the plugin, including this release's
  `test/awaiting-human.spec.mjs`, so a new arm is measured on all thirty-seven
  lines rather than in one of them. The skipped
  arm is the one that holds this plugin's frozen stream-grammar transcription to
  the *shipped* validator: upstream deleted that module on 2026-09-30
  (`f028f25667`, "remove runtime invariant plugins"), so from `0.2.1-alpha.1` on
  there is nothing to compare against and the arm says so by name instead of
  passing quietly. Where the line still publishes it, the comparison runs and
  passes.
- **Every older prerelease gets a loud `ERESOLVE`** rather than a silent runtime
  failure on a generation the guard was never exercised against. No published
  line is in that group by choice any more: the one exclusion this README used to
  document (`0.2.1-alpha.1`, made for the deleted invariant module) is exactly the
  mistake 0.3.2 corrects — excluding a line does not stop users from running it,
  it only stops the plugin from loading there.
- The guard does **not** depend on the `agent/assistant-stream` event that
  arrived in 0.1.5-alpha.1. It wraps the older `llm/stream` waterfall, which
  every admitted line has — that is what makes the wide support possible.
- The guard needs `@deepseek-ai/dsh-agent` / `@deepseek-ai/dsh-llm`:

  ```
  >=0.1.2-rc.1 <0.1.3 || >=0.1.3-alpha.2 <0.1.4 || >=0.1.5-alpha.1 <0.2.0 || >=0.1.6-alpha.1 <0.2.0 || >=0.1.7-alpha.1 <0.2.0 || >=0.2.0-rc.1 <0.2.1 || >=0.2.1-alpha.1 <0.2.2-0 || >=0.2.2-rc.1 <0.2.3 || >=0.2.3-alpha.1 <0.3.0-0 || >=0.3.0-alpha.1 <0.4.0-0
  ```

  and `@deepseek-ai/cordis`, across the builds those lines install:

  ```
  >=4.0.2 <4.0.5 || >=4.0.5-alpha.1 <4.0.6-0 || >=4.1.0 <4.2.0 || >=4.2.0-alpha.1 <5
  ```

### Why the peer range looks like that

Every dsh release published today is a prerelease (`0.1.2-rc.1`,
`0.1.5-alpha.1`, `0.1.5-rc.1`, …), and **a comparator only admits prereleases that
share its own `major.minor.patch` tuple**. That produces two failure modes, and
you have to avoid both:

```jsonc
// Nothing at all: 0.1.2-rc.1 is LOWER than 0.1.2, and every other
// prerelease has a different tuple.
">=0.1.2"

// Only 0.1.2-rc.1: correct lower bound, but a 0.1.5-line user then gets
// ERESOLVE because the tuple of "^0.1.5-x" is not 0.1.2.
">=0.1.2-rc.1 <0.2.0"

// What we ship: one comparator per supported tuple line.
">=0.1.2-rc.1 <0.1.3 || >=0.1.3-alpha.2 <0.1.4 || >=0.1.5-alpha.1 <0.2.0 || >=0.1.6-alpha.1 <0.2.0 || >=0.1.7-alpha.1 <0.2.0 || >=0.2.0-rc.1 <0.2.1 || >=0.2.1-alpha.1 <0.2.2-0 || >=0.2.2-rc.1 <0.2.3 || >=0.2.3-alpha.1 <0.3.0-0 || >=0.3.0-alpha.1 <0.4.0-0"
```

Several generations are in active use at once — as of this release no dsh line has
reached a stable version: `0.2.1` went to `0.2.1-rc.5`, `0.2.2` to `0.2.2-rc.5`,
`0.2.3` went to `0.2.3-alpha.4` and `0.3.0` is at `0.3.0-rc.2`, while the
individual packages carry staler `latest` tags of their own (`dsh-agent` still
says `0.1.0-rc.6`, and the newest builds sit on `next` and `alpha`) — so one
comparator per live tuple is needed. The newest comparator ends at `<0.4.0-0`
rather than at a fixed patch: `0.4.0-0` is the lowest possible `0.4.0`
prerelease, so every `0.3.0` build is admitted while the next minor line still
has to earn its place by being measured. v0.1.1 shipped
the first form and could not be installed at all (`ETARGET`); v0.1.2 shipped the
second and rejected the `0.1.5` line (`ERESOLVE`); v0.1.6 shipped a union that had
simply gone stale — it refused the `0.1.3-alpha.2` line and the whole `0.1.6`
line, newest release included, for a plugin whose suite passes on both.

That segment is written as its own comparator rather than by widening the one
before it to `>=0.2.0-rc.1 <0.3.0-0`, and the difference is not cosmetic — it
matters only on the *other* reading of the same range. Measured with `semver@7`
over the published list: `>=0.2.0-rc.1 <0.3.0-0` admits **2** of today's 54
published versions under default semantics and 23 with `includePrerelease: true`,
while the shipped segments admit the same 37 on both readings. A prerelease
passes a group
only when a comparator in the *same* `major.minor.patch` tuple carries a
prerelease tag, and `0.2.1-alpha.1` has no comparator of that tuple in the wide
form. dsh reads the range with `includePrerelease: true`
(`plugin-compatibility.ts:52`) and npm reads it without, so a range that is
correct for dsh can still make `npm install` refuse the newest line — the same
two-consumer split this file already documents for the old union, one level
finer.

The range deliberately admits **only** the lines this plugin is tested on: the
thirty-seven listed in `test/peer-lines.mjs`, and nothing else among the published
versions — `0.2.2-alpha.2` and `0.2.2-alpha.3` included, because nothing was run
against them. Everything older (`0.1.0-rc.*`, `0.1.1-rc.*`, `0.1.2-alpha.*`) gets a
loud `ERESOLVE` rather than a silent runtime failure on a generation the guard has
never been exercised against. Add a comparator for your line only after running the suite against it —
`test/peer-range.spec.mjs` computes this set with `semver` and fails if the range
and the tested set drift apart in either direction, and
`npm run test:probe-lines` is what produces that set in the first place.

### Why `inject` is required

The plugin resolves the live Agent through `ctx.agents.get(sessionId)`. Cordis
throws `cannot get property "agents" without inject` for any service read the
fiber did not declare, so the module exports `inject = ['agents']`. This is a
**runtime** guard — TypeScript compiles `ctx.agents` fine whether or not it is
declared, which is how v0.1.1 shipped crashing on activation (#1). If you fork
this plugin and add another `ctx.<service>` read, declare it in `inject` too.

### Why the reaction messages declare their own source kind (session format v4)

Session format **v4** refuses a message whose source is the retired bare
`kind: 'plugin'`, and it refuses it at write time — the whole turn fails with
`format v4 message requires a producer-owned source kind`, and the notice that
was supposed to end the loop takes the turn with it. If you are writing a plugin
that injects or steers a message, that is the failure to design against, and it
has two traps worth knowing before you meet them:

- **Your build cannot see it.** `MessageSourceMap` is what the compiler checks
  `kind` against, and through the 0.1.6 line it still carried a shared
  `plugin: { kind: 'plugin', plugin: string }` entry. So the retired literal
  type-checked against the line you happened to build on, while the v4 writer on
  your user's line refused it. At runtime the check is a threshold rather than a
  whitelist — any non-empty kind other than `'plugin'` is admitted — but the
  compiler has no such threshold: `MessageSource` is the union of everything
  declared in `MessageSourceMap`, so an undeclared kind does not compile, and
  declaring your own entry is load-bearing rather than decoration.

  ```ts
  declare module '@deepseek-ai/dsh-llm' {
    interface MessageSourceMap {
      'plugin:your-plugin': { kind: 'plugin:your-plugin' } & ContextFormed
    }
  }
  ```

- **Both delivery paths are checked, by different validators.**
  `agent.steer(...)` lands as a `user/message` row (`assertV4MessageSources`) and
  `agent.inject(...)` lands inside `agent/inbox/spliced.inserted`
  (`assertV4SourceRowAdmission`). A test that exercises one path proves nothing
  about the other — this plugin's issue #2 was reported with both affected.

Use the kind the harness's own V3→V4 migration derives for a released plugin name
(`plugin:${plugin}`, `session-format-v3-to-v4/src/sources.ts`), so a message your
plugin writes now and one migrated out of an older log of it carry the *same*
attribution instead of drifting apart. v4 preserves unknown attribution, so a
`plugin` field can stay beside `kind` and readers that match on it keep working.

## License

MIT
