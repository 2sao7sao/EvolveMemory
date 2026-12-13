# EvolveMemory · Experiments and technical notes

[Back to the project](../README.md) · [简体中文](experiment-log.zh.md)

Results refer to the revisions and environments listed below. Run commands from the repository root.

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

Full run logs, failure history, and verbatim Chinese dialogue excerpts are documented in [docs/live-evaluation-results.md](live-evaluation-results.md):

- **2026-11-16 initial host trial (`a1d94e3`, merged via [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)):** 48 answers / 96 provider calls (peak-rate estimate USD 0.093850, 0 errors; code had 205 tests / 165 subtests at that commit). Recovered the earlier local-SQLite route A decision at T24 and the T12 single-owner scope change at T19 (which the recent-only arm could not recover), but T13's negated preference ("not blanket shorter-is-better") was mis-extracted as positive `concise` evidence and promoted two wrong profiles (`detail_tolerance=low`, `cognitive_load_preference=low_load`).
- **2026-11-18 post-polarity re-run (`c67dfaa`, merged via [PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18) and [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)):** 48 answers / 121 provider calls (peak-rate estimate USD 0.127819, 0 errors). T13's negated preference no longer reinforced `concise`, zero false profiles were created (`profile_evidence` remained empty), and both T24 decision recovery and T19 scope carryover held. One durable project copy fact at T23 (`project_xiaojing_search_empty_state_copy`) was rejected by the semantic reviewer as `current_request_not_lasting_evidence` while the analogous T07 copy fact was accepted ([issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19)).

Earlier historical baselines ([PR #13](https://github.com/2sao7sao/EvolveMemory/pull/13) at 72 tests, [PR #15](https://github.com/2sao7sao/EvolveMemory/pull/15) at 115 tests / 72 subtests, [PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16) at 157 tests / 101 subtests) are preserved in [docs/maintenance.md](maintenance.md).

## Status and roadmap

Source package version is `0.5.0` (`v0.4` protocol in [PR #12](https://github.com/2sao7sao/EvolveMemory/pull/12), live host in [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17), polarity fix in [PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18), and credential history scan in [PR #20](https://github.com/2sao7sao/EvolveMemory/pull/20) are all merged on `main`).

| Area | Current state | Next acceptance step |
| --- | --- | --- |
| Project-fact semantic review | T07 import-error copy persists, but T23 search empty-state copy (`只改文字，不做项目复盘`) was rejected as turn-only in the 2026-11-18 live re-run | Separate turn-execution scope modifiers from durable project facts, add isomorphic regressions, and verify both T07 and T23 persist in a 24-turn re-run ([issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19)). |
| Preference polarity & temporary overrides | Counter-evidence polarity and `ephemeral_only` clauses implemented and re-tested on `deepseek-flash`; full `S0-c` host controls (`current-materials-only`, `no-write`) remain partial | Propagate strict no-write and current-materials-only flags end-to-end across read, prompt delivery, and derived evidence ([issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |
| Typed state & provenance explanations | `busy → available` state transitions observed on the 2026-11-18 re-run; T21 provenance explanation and multi-session expiry coverage still uneven | Harden typed state extraction/expiry across sessions and separate explicit facts from inferred preferences in user-facing explanations ([issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |
| Longitudinal understanding (`S2–S4`, `U01–U08`) | `autonomous-v1` qualification passes local rule/API tests; fixed experience acceptance `U01–U08` is **not** yet accepted | Evaluate unseen multi-turn scenarios, repeated sampling, learned semantic retrieval, and owner feedback ([next-development-spec.md](next-development-spec.md#fixed-experience-acceptance), [issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |
| Lifecycle hardening & Pages site | Active-only correction, pending-review cancellation, and `.github/workflows/pages.yml` (`docs/` deploy on `main`) are in place | Add full dependent-record invalidation, delivery receipts, and concurrent revocation ([issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |

## Boundaries (what this does not prove)

- **Research prototype, not production-ready:** EvolveMemory does not provide authentication, multi-tenant isolation, encryption at rest, streaming/concurrent revocation guarantees, or user-delivery receipts.
- **Engineering tests do not prove lived understanding:** Passing 263 unit/HTTP tests, 11 deterministic eval suites, and the synthetic replay verifies local runtime contracts, not natural multi-turn adaptation or experience criteria `U01–U08`.
- **Single-script live trial, not a general benchmark:** The 24-turn DeepSeek runs execute one frozen Chinese synthetic-user script (`examples/scenarios/project_continuation_zh.json`) with non-blind inspection. They do not establish held-out generalization, cross-model superiority, or long-term companionship quality.
- **Deterministic embedding substitute:** Candidate retrieval prior to gating currently uses `DeterministicHashEmbeddingProvider` rather than a neural embedding index.

## Documentation index

| Document | Contents |
| --- | --- |
| [Runtime reference (EN)](runtime-reference.md) · [简体中文](runtime-reference.zh-CN.md) | Retrieval math, activation decay, causal scoring, write governance, v2 HTTP API, SQLite config, and live-runner flags. |
| [Live evaluation results](live-evaluation-results.md) · [Rubric](live-evaluation-rubric.md) | Every 24-turn DeepSeek run (2026-11-16 and 2026-11-18), cost/call counts, verbatim excerpts, and remaining defects. |
| [Conversation-memory protocol](conversation-memory-invocation-spec.md) | Autonomous understanding rules, scope/source boundaries, delivery capture, and `U01–U08` acceptance criteria. |
| [Gate decision rules](gate-decision-rules.md) | Action selection rules for direct use, style policy, follow-up, constraint, clarify, summarize, and suppress. |
| [Adaptive replay walkthrough](../examples/adaptive_memory_replay.md) | Step-by-step inputs, expected gate actions, and boundaries of the offline demo. |
| [Positioning](positioning.md) · [Next development spec](next-development-spec.md) · [Phase 2 spec](phase2-optimization-spec.md) | Product direction, staged roadmap (`S0–S4`), and future design targets (targets are not measured results). |
| [Maintenance status](maintenance.md) · [Changelog](../CHANGELOG.md) | Historical PR baselines (`#13`, `#15`, `#16`, `#17`, `#18`, `#20`), asset provenance, and release history. |
