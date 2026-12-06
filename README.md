<img src="assets/readme-banner.png" alt="EvolveMemory — Remember with context. Use memory with care." width="100%" />

<p align="center">
  Layer 01 of the <a href="https://github.com/2sao7sao">7SAO</a> self-evolving agent stack ·
  <strong><a href="https://github.com/2sao7sao/EvolveMemory">EvolveMemory</a> (person)</strong> ·
  <a href="https://github.com/2sao7sao/EvolveKB">EvolveKB</a> (knowledge) ·
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval">Lean-4-Agent-Eval</a> (verification)
</p>

# EvolveMemory

**A memory runtime for AI that learns about people over time, revises its understanding, and adapts naturally.**

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="docs/runtime-reference.md">Docs</a> ·
  <a href="docs/live-evaluation-results.md">Live eval</a> ·
  <a href="#status-and-roadmap">Roadmap</a> ·
  <a href="#boundaries-what-this-does-not-prove">Boundaries</a>
</p>

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveMemory/actions/workflows/ci.yml"><img src="https://github.com/2sao7sao/EvolveMemory/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI workflow status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-F2A2C7" alt="MIT license" /></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/python-3.11%2B-F2A2C7" alt="Python 3.11+" /></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/v0.5.0-research_prototype-F2A2C7" alt="v0.5.0 research prototype" /></a>
</p>

## Why EvolveMemory

Long-term collaboration needs more than storing and injecting raw facts: an assistant should accumulate evidence for stable preferences, recognize situational exceptions and change, accept corrections without repeating old traits, and stay silent when a memory does not belong in the current turn. EvolveMemory explores that control layer with inspectable evidence, governed writes, permissioned use gates, and full audit trails. Project-task continuation is the first bounded test scenario; long-term collaboration and companionship are the vision.

| Capability | Current scope on `main` |
| --- | --- |
| Form and revise understanding | Accumulates evidence across independent source turns (`autonomous-v1`) without mandatory per-profile confirmation prompts; records counter-evidence on negated preferences ([PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16), [PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18)). |
| Govern writes | Accepts rule extraction, caller-supplied `llm_payload`, or real DeepSeek proposals through schema, retention, polarity, and semantic review checks before creating, merging, queuing for review, or keeping turn-only ([PR #15](https://github.com/2sao7sao/EvolveMemory/pull/15), [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)). |
| Gate memory use | Compiles retrieved candidates into direct facts, style-only policy, opt-in event follow-up cues, hidden constraints, clarification, summary, or explicit suppression. |
| Correct and inspect | Normalized SQLite and JSON stores, scoped session/project/global isolation, review queue, active-record correction, deletion, forget-all, and audit export. |
| Reproduce offline and live | Provider-free deterministic replay and 11 seed eval suites, plus a bounded 24-turn `deepseek-flash` host comparing memory-enabled and recent-context-only arms ([live evaluation results](docs/live-evaluation-results.md)). |

## Quick start

Requires Python 3.11+. The local demo, unit suite, and deterministic evals run offline without a model API key.

```bash
git clone https://github.com/2sao7sao/EvolveMemory.git
cd EvolveMemory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m memory_system.demo
```

Expected output includes `status: PASS`, `active_memories_before_correction: 7`, `accepted_candidates: 4/4`, and `gate_eval: 8/8`. These are fixed synthetic replay assertions, not a benchmark quality score.

Start the local FastAPI prototype:

```bash
python -m uvicorn app:app --reload
```

Open `http://127.0.0.1:8000/docs` for the OpenAPI schema. See the [runtime reference](docs/runtime-reference.md#developer-surface) for normalized SQLite configuration and Python usage.

### Live DeepSeek conversation

To reproduce the 24-turn **synthetic user script with real `deepseek-flash` responses** (comparing memory-enabled vs. recent-context-only arms), supply an external key file outside the repository:

```bash
python examples/run_live_conversation.py \
  --api-key-file /absolute/private/path/deepseek-key.txt \
  --model deepseek-flash \
  --output data/live-runs/run-01
```

Keep credentials outside the repository; `--output` must be a new or empty directory (`data/live-runs/` is gitignored). Defaults enforce a **150 logical-call guard** and a **USD 2 estimated-cost guard** (not a hard provider billing cap; retries and failed requests may still be billed by the provider). After completion, inspect `transcript.html`, `transcript.md`, `provider_calls.jsonl`, and `manifest.json`. See the [live-run contract](docs/runtime-reference.md#live-deepseek-conversation).

## How it works

```text
user turn → proposals → polarity & retention checks → write governance → scoped SQLite/JSON store
query → scoped retrieval → memory-use gate → response policy → compiled prompt context
feedback → correction / retirement / forget-all → audit log
```

<img src="assets/runtime_contract_map_v2.svg" alt="Memory runtime modes: observe, write, retrieve, adapt, correct, and audit" width="100%" />

Retrieval score alone never grants prompt permission; the memory-use gate decides how (or whether) each record may shape the turn. In the live conversation host, each arm retains only the last two user/assistant pairs within a session and clears them across session boundaries. The memory arm extracts proposals, checks evidence polarity and retention, writes through v2 governance, retrieves up to 50 governed candidates, asks the model to select at most 10 IDs from gate-safe projections, and re-runs those IDs through the governed query and prompt-compilation path before answering. Initial candidate ranking before gating still uses a deterministic hash embedding substitute. Details: [runtime reference](docs/runtime-reference.md), [gate decision rules](docs/gate-decision-rules.md), and [conversation-memory protocol](docs/conversation-memory-invocation-spec.md).

## Current evidence

### Deterministic local verification (2026-12-05, commit `ce9e9a6`, Python 3.11.7)

Run in a clean virtual environment with no provider calls:

```bash
python examples/replay_adaptive_memory.py
python -m unittest discover -s tests -p 'test_*.py'
python -m evals.runner --suite all
```

To run with `pytest` and subtest counting (`python -m pip install pytest pytest-subtests`):

```bash
python -m pytest -q
```

| Command | Verified output (`ce9e9a6`) | Scope of evidence |
| --- | --- | --- |
| `python -m unittest discover -s tests -p 'test_*.py'` | **263 tests passed** (`OK`) | Unit, SQLite/JSON persistence, scope isolation, polarity, and FastAPI `TestClient` regressions (same runner as CI). |
| `python -m pytest -q` | **263 passed, 249 subtests passed** | Identical test suite with `unittest.TestCase.subTest` cases counted via `pytest-subtests`. |
| `python -m evals.runner --suite all` | **11/11 suites passed**, `failures: []` | Deterministic seed suites covering gate actions, replay metrics, profile evidence, response policy, event skills, prompt safety, extraction, write decisions, privacy, retrieval math, and v2 ingest. |
| `python -m memory_system.demo` / `python examples/replay_adaptive_memory.py` | **PASS** (`accepted_candidates: 4/4`, `gate_eval: 8/8`) | Standalone synthetic session replay (event cue, style preference, explicit no-mention suppression, and sensitive-state retirement). |

### Live 24-turn DeepSeek trials (synthetic user script, dated records)

Full run logs, failure history, and verbatim Chinese dialogue excerpts are documented in [docs/live-evaluation-results.md](docs/live-evaluation-results.md):

- **2026-11-16 initial host trial (`a1d94e3`, merged via [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)):** 48 answers / 96 provider calls (peak-rate estimate USD 0.093850, 0 errors; code had 205 tests / 165 subtests at that commit). Recovered the earlier local-SQLite route A decision at T24 and the T12 single-owner scope change at T19 (which the recent-only arm could not recover), but T13's negated preference ("not blanket shorter-is-better") was mis-extracted as positive `concise` evidence and promoted two wrong profiles (`detail_tolerance=low`, `cognitive_load_preference=low_load`).
- **2026-11-18 post-polarity re-run (`c67dfaa`, merged via [PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18) and [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)):** 48 answers / 121 provider calls (peak-rate estimate USD 0.127819, 0 errors). T13's negated preference no longer reinforced `concise`, zero false profiles were created (`profile_evidence` remained empty), and both T24 decision recovery and T19 scope carryover held. One durable project copy fact at T23 (`project_xiaojing_search_empty_state_copy`) was rejected by the semantic reviewer as `current_request_not_lasting_evidence` while the analogous T07 copy fact was accepted ([issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19)).

Earlier historical baselines ([PR #13](https://github.com/2sao7sao/EvolveMemory/pull/13) at 72 tests, [PR #15](https://github.com/2sao7sao/EvolveMemory/pull/15) at 115 tests / 72 subtests, [PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16) at 157 tests / 101 subtests) are preserved in [docs/maintenance.md](docs/maintenance.md).

## Status and roadmap

Source package version is `0.5.0` (prepared as the first tagged release; `v0.4` protocol in [PR #12](https://github.com/2sao7sao/EvolveMemory/pull/12), live host in [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17), polarity fix in [PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18), and credential history scan in [PR #20](https://github.com/2sao7sao/EvolveMemory/pull/20) are all merged on `main`).

| Area | Current state | Next acceptance step |
| --- | --- | --- |
| Project-fact semantic review | T07 import-error copy persists, but T23 search empty-state copy (`只改文字，不做项目复盘`) was rejected as turn-only in the 2026-11-18 live re-run | Separate turn-execution scope modifiers from durable project facts, add isomorphic regressions, and verify both T07 and T23 persist in a 24-turn re-run ([issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19)). |
| Preference polarity & temporary overrides | Counter-evidence polarity and `ephemeral_only` clauses implemented and re-tested on `deepseek-flash`; full `S0-c` host controls (`current-materials-only`, `no-write`) remain partial | Propagate strict no-write and current-materials-only flags end-to-end across read, prompt delivery, and derived evidence ([issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |
| Typed state & provenance explanations | `busy → available` state transitions observed on the 2026-11-18 re-run; T21 provenance explanation and multi-session expiry coverage still uneven | Harden typed state extraction/expiry across sessions and separate explicit facts from inferred preferences in user-facing explanations ([issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |
| Longitudinal understanding (`S2–S4`, `U01–U08`) | `autonomous-v1` qualification passes local rule/API tests; fixed experience acceptance `U01–U08` is **not** yet accepted | Evaluate unseen multi-turn scenarios, repeated sampling, learned semantic retrieval, and owner feedback ([next-development-spec.md](docs/next-development-spec.md#fixed-experience-acceptance), [issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |
| Lifecycle hardening & Pages site | Active-only correction, pending-review cancellation, and `.github/workflows/pages.yml` (`docs/` deploy on `main`) are in place | Enable GitHub Pages in repository settings after merge; add full dependent-record invalidation, delivery receipts, and concurrent revocation ([issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |

## Boundaries (what this does not prove)

- **Research prototype, not production-ready:** EvolveMemory does not provide authentication, multi-tenant isolation, encryption at rest, streaming/concurrent revocation guarantees, or user-delivery receipts.
- **Engineering tests do not prove lived understanding:** Passing 263 unit/HTTP tests, 11 deterministic eval suites, and the synthetic replay verifies local runtime contracts, not natural multi-turn adaptation or experience criteria `U01–U08`.
- **Single-script live trial, not a general benchmark:** The 24-turn DeepSeek runs execute one frozen Chinese synthetic-user script (`examples/scenarios/project_continuation_zh.json`) with non-blind inspection. They do not establish held-out generalization, cross-model superiority, or long-term companionship quality.
- **Deterministic embedding substitute:** Candidate retrieval prior to gating currently uses `DeterministicHashEmbeddingProvider` rather than a neural embedding index.

## Documentation index

| Document | Contents |
| --- | --- |
| [Runtime reference (EN)](docs/runtime-reference.md) · [简体中文](docs/runtime-reference.zh-CN.md) | Retrieval math, activation decay, causal scoring, write governance, v2 HTTP API, SQLite config, and live-runner flags. |
| [Live evaluation results](docs/live-evaluation-results.md) · [Rubric](docs/live-evaluation-rubric.md) | Every 24-turn DeepSeek run (2026-11-16 and 2026-11-18), cost/call counts, verbatim excerpts, and remaining defects. |
| [Conversation-memory protocol](docs/conversation-memory-invocation-spec.md) | Autonomous understanding rules, scope/source boundaries, delivery capture, and `U01–U08` acceptance criteria. |
| [Gate decision rules](docs/gate-decision-rules.md) | Action selection rules for direct use, style policy, follow-up, constraint, clarify, summarize, and suppress. |
| [Adaptive replay walkthrough](examples/adaptive_memory_replay.md) | Step-by-step inputs, expected gate actions, and boundaries of the offline demo. |
| [Positioning](docs/positioning.md) · [Next development spec](docs/next-development-spec.md) · [Phase 2 spec](docs/phase2-optimization-spec.md) | Product direction, staged roadmap (`S0–S4`), and future design targets (targets are not measured results). |
| [Maintenance status](docs/maintenance.md) · [Changelog](CHANGELOG.md) | Historical PR baselines (`#13`, `#15`, `#16`, `#17`, `#18`, `#20`), asset provenance, and release history. |

## Contributing and related projects

See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md). Keep all examples synthetic; never commit real conversations, local SQLite/JSON stores, API keys, or private run directories (`.github/workflows/secrets.yml` scans full git history for credentials).

Sibling repositories in the [7SAO](https://github.com/2sao7sao) self-evolving agent stack:
- **[EvolveKB](https://github.com/2sao7sao/EvolveKB)** (Layer 02 · Knowledge): turns documents into evidence-backed playbooks that agents can execute, trace, and update through review.
- **[Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval)** (Layer 03 · Verification): turns acceptance rubrics into checkable contracts, datasets, and Lean 4 verdicts.

These three repositories are standalone Stage 0 prototypes today, not a claim of an already-integrated product.

## License

Licensed under the [MIT License](LICENSE).
