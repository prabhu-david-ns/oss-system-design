# DwarfStar (`antirez/ds4`) — system design

**Repo:** [antirez/ds4](https://github.com/antirez/ds4) · MIT · C · ~24.7k GitHub stars (2026-12-19)
**Pinned commit:** `0aaea5a238fb41a35106a551e73c8409dfb751ac`

DwarfStar is a self-contained local inference engine optimized for a few large models — DeepSeek V4 Flash/PRO, GLM 5.2/5.3 and Qwen3.8 Flash Next — on hardware people own. It is deliberately **not a general GGUF runner**: model loading, prompt rendering, KV state, HTTP server and coding agent are built and tested together (`README.md:12-18`).

---

## 1. System map

![DwarfStar system map](diagrams/ds4-system-map.png)

*Interactive: [ds4-system-map.html](diagrams/ds4-system-map.html) · Vector: [ds4-system-map.svg](diagrams/ds4-system-map.svg)*

Five binaries share one engine core:

| Binary | Role | Source |
|---|---|---|
| `ds4` | interactive CLI (linenoise REPL) | `ds4_cli.c:2260` |
| `ds4-server` | HTTP API + batching | `ds4_server.c:15835` |
| `ds4-agent` | headless coding-agent loop | `ds4_agent.c:13515` |
| `ds4-bench` | speed benchmark | `ds4_bench.c:625` |
| `ds4-eval` | eval harness | `ds4_eval.c:4732` |

The Makefile links the same `CORE_OBJS` into all five binaries (`Makefile:78`, `Makefile:97-110`). Frontends call the engine through a narrow public surface: `ds4_engine` (loaded model) and `ds4_session` (one mutable inference timeline); callers hand full token prefixes to `ds4_session_sync()` and the session owns KV state and logits (`ds4.h:11-17`, `ds4.h:63-64`, `ds4.h:441`).

Around the engine:

- **Model files** — GGUF weights/metadata are mapped into the engine; `model_map_span_vec_*` builds the resident/streamed span map (`ds4.c:7980`).
- **KV checkpoints** — `ds4_kvstore` persists session checkpoints keyed by a hash of the *rendered byte prefix*, not the token sequence (`ds4_kvstore.h:37-40`); the HTTP server opens this store for its prefixes (`ds4_server.c:11159-11163`).
- **SSD expert streaming** — when routed experts do not fit in RAM, streaming plans pick how many experts stay cached (`ds4_ssd.h:26-32`); routed-expert locality feeds the cache policy (`ds4.c:1515-1519`, `ds4.c:1619-1630`).
- **Backends** — Metal is the primary target, with CUDA (DGX Spark / multi-GPU), ROCm (Strix Halo) and a CPU fallback (`README.md:23-27`, `ds4.h:19-23`).
- **Multi-node scale** — tensor parallel mirrors `ds4_session_sync()` / `ds4_session_eval()` across two rank-locked engines and exchanges partial block outputs through a shared slab (`ds4_tp.h:11-24`, `ds4.c:75086-75108`); distributed mode splits layer ranges across coordinator/worker (`ds4_distributed.h:10-14`, `ds4.c:75261-75268`).

---

## 2. One decode step

![DwarfStar decode step sequence](diagrams/ds4-decode-sequence.png)

*Interactive: [ds4-decode-sequence.html](diagrams/ds4-decode-sequence.html) · Vector: [ds4-decode-sequence.svg](diagrams/ds4-decode-sequence.svg)*

A caller hands `ds4_session_sync()` the full token prefix (`ds4.h:441`). Inside the session:

1. The engine checks whether the prefix extends the current checkpoint; if so, only the suffix is evaluated, otherwise KV state is rebuilt from scratch (`ds4.h:438-439`, `ds4.c:75339-75343`, `ds4.c:75377-75379`).
2. Forward decode runs for the new positions (`ds4.c:77275`, `ds4.c:77521`), producing logits at the last token.
3. The caller samples the next token via `ds4_session_sample()` / `ds4_sample_logits()` with temperature, top-k, top-p and min-p (`ds4.c:76485-76500`); temperature ≤ 0 falls back to greedy argmax (`ds4.c:44590`).

This is why the frontend stays thin: CLI, server and agent all use the same sync/sample loop rather than touching tensor internals (`ds4_cli.c:575`, `ds4_server.c:12437`, `ds4_agent.c:5331`).

---

## 3. Session sync: reuse, extend, or rebuild

![Session sync workflow](diagrams/ds4-sync-guard-workflow.png)

*Interactive: [ds4-sync-guard-workflow.html](diagrams/ds4-sync-guard-workflow.html)*

`ds4_session_sync()` is the key boundary and its guard is small:

- **Reject early** — missing prompt, empty prompt, `prompt->len >= ctx_size`, or cancellation return an error / `DS4_SESSION_SYNC_INTERRUPTED` before touching the graph (`ds4.c:75247-75259`).
- **Reuse/extend** — a checkpoint that is a prefix of the incoming prompt lets only the suffix be evaluated (`ds4.h:438-439`, `ds4.c:75339-75343`).
- **Rebuild** — a non-matching prefix resets the graph/KV state and replays the prompt (`ds4.c:75377-75379`).
- **Mirroring** — in tensor-parallel mode the leader forwards the sync to the worker and runs the lockstep path (`ds4.c:75086-75108`).

---

## 4. Where the complexity lives (tradeoffs)

- **Model-specific vs general runner.** ds4 does not try to load arbitrary GGUF models; it specializes for a few model families and expects its own GGUF artifacts (`README.md:5-15`). That keeps the code narrow and lets loader, quant kernels, prompt rendering and agent loop be tuned together — at the cost of model portability.
- **One large core, thin frontends.** The engine lives in one 85,327-line `ds4.c` translation unit (`ds4.c`), while five binaries wrap it with narrow responsibilities (`Makefile:97-110`). A narrow `ds4.h` boundary (`ds4.h:11-17`, `ds4.h:63-64`) lets HTTP/CLI/agent code evolve without exposing tensor internals, but changes inside the core touch a very large file.
- **Memory is the real architecture.** Three layers cooperate: in-session KV state, persistent rendered-prefix checkpoints (`ds4_kvstore.h:37-40`), and SSD streaming of routed experts with locality hotlists (`ds4_ssd.h:26-32`, `ds4.c:1515-1519`). Scale-out extends the same engine contract over multiple machines via tensor parallel or pipeline distributed mode (`ds4_tp.h:11-24`, `ds4_distributed.h:10-14`).

---

## Source anchors

All line references are against `antirez/ds4` at `0aaea5a238fb41a35106a551e73c8409dfb751ac`.

| Claim | Anchor |
|---|---|
| Five binaries / shared core objects | `Makefile:78`, `Makefile:97-110` |
| Public engine boundary | `ds4.h:11-17`, `ds4.h:63-64`, `ds4.h:441` |
| Engine create / tokenizer / sync / eval / sample | `ds4.c:70435`, `ds4.c:43204`, `ds4.c:75078`, `ds4.c:77275`, `ds4.c:76485` |
| Session sync limits / reuse / rebuild | `ds4.c:75247-75259`, `ds4.c:75339-75343`, `ds4.c:75377-75379` |
| KV checkpoint store | `ds4_kvstore.h:37-40`, `ds4_server.c:11159-11163` |
| SSD expert streaming | `ds4_ssd.h:26-32`, `ds4.c:1515-1519`, `ds4.c:1619-1630` |
| Tensor parallel / distributed | `ds4_tp.h:11-24`, `ds4.c:75086-75108`, `ds4_distributed.h:10-14`, `ds4.c:75261-75268` |
| Hardware targets | `README.md:23-27`, `ds4.h:19-23` |

*Diagrams generated with [archify](https://github.com/tt-a1i/archify) and checked against source. Upstream repo retains its MIT license.*
