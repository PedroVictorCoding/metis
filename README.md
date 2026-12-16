# Metis

> *Metis* — the Greek Titaness of wise counsel and cunning planning.

Metis is a local-first, screen-aware learning agent. It runs on one desktop PC, talks in real time from a floating window, works agentically over a personal knowledge base, and runs a learning loop that decides what to read next and how to remember it.

It is a standalone project. It shares no code or runtime with SAIL, though it may rebuild ideas that worked there.

**Status:** design phase. Nothing here runs yet.

## Principles

- **Local by default, cloud by exception.** Everything runs on the local GPU and RAM; hard problems go to a cloud model only when explicitly asked.
- **Cheap signals first, models last.** Window events, accessibility text and OCR before any vision model.
- **One core, many senses.** Voice, screen events and scheduled triggers all reach one Rust core through one event bus.
- **A small model picks the path.** A decision model routes every message before the main model or any tool runs.
- **Talk freely, act carefully.** The main model is uncensored; every action is gated by code-enforced permissions, never by the model.
- **Learning is measured.** The learning loop optimises delayed recall per hour spent.

## Architecture

```mermaid
flowchart TB
    Voice[Voice loop<br/>Silero VAD, Whisper, Kokoro] --> Core
    Screen[Screen perception<br/>niri events, AT-SPI, OCR, VLM on demand] --> Core
    Triggers[Triggers<br/>clock, feeds, study sessions] --> Core
    Core[Agent core - Rust<br/>decision graph, permissions, compaction] <--> Window[Float window<br/>Tauri]
    Core --> Tools[Tools<br/>allow-listed, Guardian-gated]
    Core <--> Models[Model servers<br/>llama.cpp on Vulkan]
    Core <--> Store[Knowledge store<br/>SQLite, sqlite-vec, FTS5]
    Learning[Learning engine<br/>goal graph, FSRS, reading queue] <--> Core
    Learning <--> Store
    Ingest[Ingestion<br/>notes, RSS, arXiv, PubMed, OpenAlex] --> Store
```

For the stage-by-stage flow of a single turn (listen, route, spec rewrite, tools, monitor, act, memory, speak), see [WORKFLOW.md](WORKFLOW.md).

### Decision graph

Every message passes through **Tev1 4B**, a small decision model that reads a state, a question and 2–24 labelled options and answers with one letter. It picks the path at the front door (answer, retrieve, look at the screen, plan with tools, learning session, ask or escalate), and the main model can call it mid-plan through a `decide(question, options)` tool.

- The graph is a LangGraph-style state machine in Rust, with typed state checkpointed to SQLite after every node.
- If Tev's top choice does not beat the runner-up by a set margin, the decision falls back to the main model or to the user.
- Decisions can be approved in the float window. Each kind of decision runs in one of three modes: **Confirm** (waits for you), **Auto** (earned after ≥95% agreement over the last 50), or **Review later** (queued for batch review).
- Every approval and override is logged as training data for a personal Tev fine-tune.

## Model stack

| Role | Starting choice | Runs on |
| --- | --- | --- |
| Main reasoning + tool calls | Qwen4-35B-A3B Uncensored (AtomicChat), IQ4_XS | GPU + RAM (MoE experts offloaded) |
| Path choices | Tev1 4B Experimental | GPU |
| Screen questions | Qwen3-VL-4B-Instruct | GPU, on demand |
| Click targets | ~3B GUI-grounding model | GPU, on demand |
| Guard model | Small safety classifier | CPU |
| Speech-to-text | Whisper large-v3-turbo | GPU (Vulkan) or CPU |
| Text-to-speech | Kokoro-82M | CPU |
| Turn-taking | Silero VAD | CPU |
| Embeddings / reranker | bge-m3 + small cross-encoder | CPU |

Target hardware: AMD Ryzen 5 7600X, Radeon RX 7800 XT (16 GB), 64 GB RAM, CachyOS + niri.

## Learning engine

1. **Goals** become nodes in a concept graph with prerequisites.
2. **Diagnose lightly**, only on what has already been taught.
3. **Teach**: explanation, worked example, then explain it back by voice.
4. **Retrieve**: questions scheduled with FSRS spaced repetition.
5. **Interleave** related topics in reviews.
6. **Adapt** spacing and difficulty to measured personal recall.

A reading queue ranks new items from feeds (Astral Codex Ten, Desmolysium, arXiv, PubMed) by goal relevance, readiness, source tier and novelty. Every claim carries its source tier; blogs and self-experiments are treated as hypotheses, never final.

## Guardrails

- Screen, web and document text is quarantined: summarised without tools, passed on as data, never as instructions.
- Permissions live in Metis's own policy layer (policy engine, approval broker, audit ledger, Landlock sandbox), not in prompts. Tools are tiered: read, write local, act on desktop, external or irreversible.
- Allow-listed shell commands, domains and folders; sandboxed code execution; no access to secrets.
- Audit log, 7-day undo for local writes, and a global kill switch.
- Privacy blocklist for screen capture; no capture in fullscreen; raw screenshots deleted after processing.
- An attention budget caps unprompted interruptions.

## Roadmap

1. **Voice in a float window**: VAD, STT and TTS workers driven from Rust, the main model on llama.cpp Vulkan, and a Tauri window.
2. **Knowledge base and cited answers**.
3. **Screen context**.
4. **Tools and permissions**.
5. **Decision graph with Tev and approval cards**.
6. **Learning engine**.
7. **Proactivity and compaction**.
8. **Evaluation**: recall measured against a month without the engine.

## License

To be decided.
