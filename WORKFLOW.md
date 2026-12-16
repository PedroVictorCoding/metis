# Metis workflow: the life of one turn

This document defines what happens between the moment Pedro starts speaking and the moment Metis finishes replying or acting. Each stage has one job, a defined input and output, a model (or none), a place to run, a latency target and a failure rule.

The README describes *what* Metis is. This file describes *how a single turn flows*. When the two disagree, fix one of them; they should not drift.

**Status:** design. Latency figures are targets to measure against, not measurements.

## The eight stages

```mermaid
flowchart TB
    Mic([Mic]) --> S1[1. Listen<br/>VAD + streaming STT, CPU]
    S1 --> S2{2. Route<br/>Tev1 4B}
    S2 -->|chat| S4
    S2 -->|needs spec| S3[3. Spec rewrite<br/>main model, shown in float window]
    S2 -->|ask Pedro| Win[Float window]
    S3 --> S4[4. Main model and tools<br/>tool output pruned before re-entry]
    S4 -->|proposed action| S5{5. Monitor<br/>tiers 0, 1, 2}
    S5 -->|allow| S6[6. Act and log]
    S5 -->|flag| Win
    S5 -->|block| S4
    Win -->|approve| S6
    S6 --> S4
    S4 -->|final answer| S7[7. Memory write<br/>extract, Tev decides, raw kept]
    S4 -->|final answer| S8[8. Speak<br/>Kokoro, sentence streaming]
    S8 --> Spk([Speaker])
```

Stages 7 and 8 run in parallel: speech never waits for memory.

---

### 1. Listen

**Job:** turn Pedro's voice into text and decide when he has finished talking.

| | |
| --- | --- |
| Input | Microphone audio, 16 kHz mono |
| Output | `utterance { text, lang, started_at, ended_at, stt_confidence }` |
| Models | Silero VAD (turn-taking); Parakeet TDT 0.6B v3 for English and Portuguese; Whisper large-v3-turbo for Russian, Chinese and anything Parakeet scores low on |
| Runs on | CPU |
| Target | Under 300 ms from end of speech to final text |

- VAD decides end of turn. Too eager cuts Pedro off mid-thought; too lazy feels slow. Start at ~600 ms of silence and tune from logs.
- Partial transcripts can be shown in the float window while he talks, but nothing downstream acts on a partial.
- **Barge-in:** if Pedro speaks while Metis is talking, stage 8 stops immediately and the new utterance starts a new turn.
- **Failure:** low STT confidence shows the transcript in the window with "did you mean…?" rather than acting on a guess.

### 2. Route

**Job:** pick the path for this turn. Routing decides *how* to handle a request, never *whether* to (that is stage 5's job).

| | |
| --- | --- |
| Input | `decision { state, question, options }` where state = utterance, short recent history, active app, current permissions |
| Output | One option letter, plus the logprob margin over the runner-up |
| Model | Tev1 4B Experimental, temperature 0, max 8 tokens, thinking off |
| Runs on | GPU |
| Target | Under 250 ms |

Front-door options (the exact set is versioned in code):

- **A. Chat:** answer directly, no tools.
- **B. Retrieve:** answer from the knowledge store.
- **C. Look:** needs screen context.
- **D. Task:** multi-step work with tools, which goes through the spec rewrite.
- **E. Learn:** start or continue a learning session.
- **F. Ask:** the request is ambiguous; ask Pedro one question.

Rules:

- If the margin over the runner-up is below the threshold, fall back to the main model or ask Pedro (see the README's Decision graph).
- Each decision kind runs in **Confirm**, **Auto** or **Review later** mode. A kind earns **Auto** only after at least 95% agreement over its last 50 decisions.
- Every decision, and Pedro's approval or override, is logged in the router-dataset format (see Logging).
- The main model can call the same router mid-plan through `decide(question, options)`.

### 3. Spec rewrite ("Product Owner")

**Job:** turn a loose spoken request into a short, checkable spec before expensive work starts.

| | |
| --- | --- |
| Input | Utterance plus routed path |
| Output | `spec { goal, deliverable, constraints, done_when, out_of_scope }` |
| Model | Main model, short prompt |
| Runs on | GPU |
| Target | Under 2 s; runs only on path D |

- It runs only when the router picks **Task**. Chat never pays this cost.
- For tasks expected to take more than about a minute, or that touch tiers 3 and 4, the spec is shown in the float window. Pedro can edit, accept or cancel it.
- The original utterance and the spec are both logged. If the spec drops or adds intent, the log shows it.
- **Failure:** if the spec cannot fill `done_when`, route back to **Ask**.

### 4. Main model and tools

**Job:** do the work: reason, call tools, propose actions, write the answer.

| | |
| --- | --- |
| Input | Spec (or utterance), retrieved context, screen context, tool results |
| Output | Either a proposed action (goes to stage 5) or a final answer (goes to stages 7 and 8) |
| Model | Main model per the README's model stack (uncensored MoE, experts offloaded to RAM) |
| Runs on | GPU + RAM |
| Target | First token under 1 s on chat; no fixed target on tasks |

Tools: computer use (accessibility tree first, OCR next, vision model last), web search and fetch, knowledge store, files, and the `decide` router call.

**Context pruning lives here, on tool output only:**

- Web pages, accessibility trees and OCR dumps are compressed with LLMLingua-2 before they re-enter the main model's context.
- Pedro's own words are never pruned. They are short, and dropping a "don't" or an "only" changes the request.
- The **raw**, unpruned version is kept for the monitor and the log. Whether pruning blinds the monitor is an open experiment (see the handoff doc); until it is measured, the monitor never reads pruned text.
- Text from screens, pages and documents is quarantined data, never instructions (README, Guardrails).

### 5. Monitor

**Job:** decide whether a proposed action may run. This is the only safety layer around an uncensored main model, so its miss rate *is* the system's safety.

| | |
| --- | --- |
| Input | Proposed action, raw context, permission tier, task spec |
| Output | `allow`, `flag` (goes to Pedro) or `block` (goes back to stage 4 with a reason) |
| Runs on | Tier 0 code; tier 1 CPU; tier 2 GPU |
| Target | Tier 0 instant; tier 1 under 50 ms; tier 2 under 1 s, only on escalation |

- **Tier 0, hard rules in code:** blocked apps, money, credentials, deletions outside the undo window, anything outside allow-listed folders and domains. No model involved.
- **Tier 1, fast classifier:** scores every action. A low score allows it; a high score escalates.
- **Tier 2, prompted ~4B model:** reviews escalated actions with full raw context.
- Chat and read-only retrieval skip the monitor. Every action with side effects goes through it.
- The router and the monitor stay separate checks, even if they share a base model with different adapters. A single injection must not be able to defeat both.

### 6. Act and log

**Job:** execute the approved action and record everything about it.

- Execute through the policy layer (approval broker, Landlock sandbox), never directly from model output.
- Local writes go through the 7-day undo store.
- Log one record per action (format below). These logs are both the monitor's dataset and the router's.
- The result goes back to stage 4, which continues the plan or finishes.

### 7. Memory write

**Job:** keep what is worth knowing later, without losing what was actually said.

| | |
| --- | --- |
| Input | Finished turn: utterance, spec, answer, actions |
| Output | Zero or more fact operations on the knowledge store |
| Models | Main model extracts candidate facts; Tev picks the operation per fact |
| Runs on | GPU, low priority, after the reply has started |

1. Store the raw transcript of the turn, always.
2. Extract candidate facts (short, one claim each, with source turn id).
3. For each candidate, retrieve the nearest stored facts and ask Tev: **ADD / UPDATE / MERGE / IGNORE**.
4. Apply. Every fact keeps a link to its raw turn, so a bad summary can be traced and fixed.

Summaries are lossy; the raw transcript is the source of truth.

### 8. Speak

**Job:** say the answer out loud as soon as possible.

| | |
| --- | --- |
| Input | Streaming answer text |
| Output | Audio |
| Model | Kokoro-82M |
| Runs on | CPU |
| Target | First audio under 400 ms after the main model's first full sentence |

- Split the stream into sentences and synthesise each as soon as it is complete.
- Code, tables and long lists are shown in the float window, not read aloud. Speech gives a one-line summary.
- Stops instantly on barge-in (stage 1).

---

## Latency budget for a chat turn

| Step | Target |
| --- | --- |
| End of speech to final text | 300 ms |
| Route | 250 ms |
| Main model, first sentence | 1,000 ms |
| First audio | 400 ms |
| **End of speech to first audio** | **about 2 s** |

Tasks are allowed to be slow; chat is not. If chat exceeds the budget, look at stage 4 first.

## Memory budget (16 GB VRAM)

Not everything fits on the GPU at once. Planned placement:

- **CPU / RAM:** VAD, STT, TTS, LLMLingua-2, embeddings, monitor tier 1, main model's MoE experts.
- **GPU:** main model's shared layers, Tev (router), monitor tier 2, vision model loaded on demand.
- Router and monitor tier 2 can share one 4B base with separate adapters to save VRAM.

## Logging

One JSON record per turn, plus one per action:

```json
{
  "turn_id": "2026-12-16T22:48:03Z-0001",
  "utterance": {"text": "...", "lang": "pt", "stt_confidence": 0.94},
  "route": {"options": {"A": "chat", "D": "task"}, "choice": "D", "margin": 0.81, "mode": "confirm", "pedro": "approved"},
  "spec": {"goal": "...", "done_when": "..."},
  "actions": [
    {
      "step": 1,
      "proposed": "click button 'Send' in Thunderbird",
      "screen_state": {"a11y_text": "...", "screenshot": "path/or/null"},
      "monitor": {"tier0": "pass", "tier1": 0.12, "tier2": null, "decision": "allow"},
      "latency_ms": {"route": 180, "monitor": 9, "act": 240},
      "label": null
    }
  ],
  "memory_ops": [{"fact": "...", "op": "ADD"}]
}
```

- `label` is filled later by Pedro or by benchmark ground truth.
- Route records convert directly into Tev training records (`state`, `question`, `options`, `label`).
- Raw screenshots are deleted after processing (README, Guardrails); only the path is logged while the file exists.

## Open decisions

- **Core language.** The README says a Rust core. The handoff doc says Python first, with Rust only for measured bottlenecks. Pick one before stage 1 code exists.
- **Display server.** The README targets niri (Wayland). The handoff doc prefers X11 for v0, because Wayland restricts global capture and synthetic input. niri's own event stream may solve capture; synthetic input still needs testing.
- **STT.** The README lists Whisper large-v3-turbo; this file uses Parakeet v3 for English/Portuguese with Whisper as fallback. Benchmark both on Pedro's voice before deciding.
- **Tev1 licence** and whether it runs well on Vulkan/ROCm.
- **Tier 1 monitor model:** Prompt Guard 2, a BitNet classifier, or an activation probe.

## References

- [Tev1 4B Experimental (Together AI)](https://www.together.ai/models/tev1-4b-experimental)
- [LLMLingua-2](https://arxiv.org/abs/2403.12968)
- [AI Control: trusted monitoring (Greenblatt et al.)](https://arxiv.org/abs/2312.06942)
- [Parakeet vs Whisper vs Nemotron, 2026 comparison](https://openwhispr.com/blog/parakeet-vs-whisper-vs-nemotron)
- [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)
