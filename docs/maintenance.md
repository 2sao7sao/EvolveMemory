# EvolveMemory maintenance status

Review date: **2026-11-16**. Original maintenance baseline: [`c628f00`](https://github.com/2sao7sao/EvolveMemory/commit/c628f00eb0ae5d03fee2e6d5e4208265be115a7d). PR #13 has since merged into `main@3aa4285`. This record preserves that round's evidence separately from the new controls/scope implementation slice and its local checks. Remote validation is determined by the associated implementation PR’s Checks.

## Recommendation

**Continue development toward evolving understanding.** On 2026-11-16 the user explicitly replaced the earlier confirmed-only profile decision. AI should infer and revise understanding over time, distinguish stable preferences from change and context, and adapt naturally without repeated confirmation or old-memory recitals. Project-task continuation is the first scenario; long-term collaboration and companionship are the vision.

Same-project authorized reuse, source/scope/opt-out boundaries, per-event follow-up enablement, and conditional source hints remain. The current implementation includes a real DeepSeek provider and bounded conversation host. The live project-continuation results and remaining understanding failures are tracked separately from rule/API tests in [live evaluation results](live-evaluation-results.md).

## Historical PR #16 automatic-understanding revision — local U0 checks passed

This revision replaces PR #15's universal profile review-marker requirement with evidence-backed automatic accumulation and relevant, natural adaptation. Multiple independent, available source turns are required; weak evidence stays tentative or unused rather than triggering default confirmation. Explicit corrections and counter-evidence should revise earlier inferences, and settings/source checks remain effective.

Implemented candidate details: server-granted `autonomous-v1` qualification from live scoped evidence; at least 2 real source turns, net support ≥1.2, recent 8 turns per dimension, and 30-day half-life with no permanent floor. Reads recompute live qualification. Optional ingest `turn_id` supports host-managed retry identity; omission is not idempotent. Review defaults migrate with an audit record because old same-value manual/default settings cannot be distinguished. Finite current-turn overrides and natural-style prompt guidance exist, but broad contextual understanding and response-history repetition control are not established. See the [runtime contract](runtime-reference.md#candidate-implementation-details-and-limits).

Direct profile `/correct` now records new user-provided evidence for the correction; old inference sources remain on the old version/audit rather than filtering the corrected value through the old pool. It does not fabricate a review-approval marker.

The U0 implementation on branch `feat/autonomous-understanding-20261116` passed the local checks below on 2026-11-16, using an isolated temporary data directory without provider calls. Implementation and hosted Checks are tracked in [PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16). The 115 tests / 72 subtests and CI in the historical PR #15 section belong to that older baseline, including its old profile policy, and remain separate. Broad stable/change/context reasoning, a minimal host, real provider, and natural-conversation experience remain open. See [positioning](positioning.md) and [U01–U08 acceptance](next-development-spec.md#fixed-experience-acceptance).

### Current revision local validation

| Command | Result | Evidence boundary |
| --- | --- | --- |
| `python3 -m pytest -q --tb=short` | **157 passed, 101 subtests passed** | Local rule, persistence, and HTTP TestClient regressions; subtests are not additional test methods. |
| `python3 -m unittest discover -s tests -p 'test_*.py'` | **157 passed** | Same suite using the CI-style runner. |
| `python3 -m evals.runner --suite all` | **11/11 suites**, `failures=[]` | Deterministic evaluation with no provider. |
| `python3 examples/replay_adaptive_memory.py` | **PASS** | Standalone synthetic replay, not a real-model or complete host conversation. |

Raw evidence is in the maintenance workspace `reports/EvolveMemory-understanding-validation/`: `summary.json`, `pytest.log`, `unittest.log`, `evals.log`, and `replay.log`. This is an external workspace record, not a repository-hosted artifact. The implementation PR link and remote Checks will identify the published revision.

**U0 is locally complete; U01–U08 actual-experience acceptance is not.** The next delivery step is **S1-a minimal host plus temporary context / S0-c**. Captured model-call input, final-response behavior, and longitudinal user feedback must be verified separately; a passing rule test or natural-style prompt instruction does not prove those layers.

## Original GitHub snapshot before PR #13

| Item | Evidence |
| --- | --- |
| Default branch | `main`, latest commit on 2026-06-05; latest runtime-feature commit on 2026-06-04 (`86ae868`). |
| Open issues | None returned by the repository's open-issue search on the review date. Absence of issues does not mean absence of work. |
| Open PR | [Draft #12: multi-turn conversation-memory invocation](https://github.com/2sao7sao/EvolveMemory/pull/12), head `a46a537`. It is a documentation proposal with product defaults still open, not an implemented conversation runtime. |
| Draft CI | [2026-09-04 run](https://github.com/2sao7sao/EvolveMemory/actions/runs/33837487021) failed. Its description discloses the existing clock-dependent migration test; the baseline failure was reproduced locally in this review. |
| Default-branch CI | [2026-06-05 run](https://github.com/2sao7sao/EvolveMemory/actions/runs/27003917088) succeeded at that time. It is not proof the unchanged tests still pass today. |
| Product page | [2026-06-04 Pages deployment](https://github.com/2sao7sao/EvolveMemory/actions/runs/26938850244) failed at `actions/configure-pages@v5`; upload and deployment steps were skipped. The repository Pages API returned HTTP 404 on 2026-11-16, confirming there is no configured Pages site. The optional deployment workflow is now manual-only until Pages is configured; code CI remains automatic. |

## Completed PR #13 maintenance change

### Existing behavior repaired

1. **v2 read opt-out:** after a synthetic preference was written, setting `memory_enabled=false` previously left it in both `/v2/users/{user_id}/memory/query` and `/v2/users/{user_id}/prompt-context`. Both routes now check the persisted setting before loading session memory or normalized records, then build an empty-memory response when disabled. The disabled query advertises no retrieval modes. Stored data is preserved, and re-enabling restores the prior behavior.
2. **Migration time:** `migrate_store` now accepts an optional `now` parameter and passes it to the existing active-memory filter. Existing callers still use the live clock by default. Tests supply a fixed time and separately verify that a later migration excludes the expired event while retaining the durable preference.

Scope: these changes fix the two reproduced behaviors. They do not implement PR #12, add new cross-thread access, complete fine-grained read policies, or change the legacy session-only API's settings model.

The legacy fallback mentioned in this historical section describes PR #13's baseline behavior. The newer candidate below removes implicit v2 fallback and dual-writing entirely; it does not delete the old `/sessions` store or extend v2 governance to that old API.

### Validation

| Check | Result | Scope |
| --- | --- | --- |
| Baseline `python3 -m pytest -q` | 69 passed, 1 failed | The April 16 event had expired before the live migration clock; one record was returned instead of two. |
| Updated `python3 -m pytest -q` | 72 passed, 2 subtests passed | Includes the two new test methods; normalized and legacy-fallback HTTP subcases are within the opt-out method. |
| `python3 -m unittest discover -s tests -p 'test_*.py'` | 72 passed | Same runner used by the current CI workflow. |
| `python3 -m evals.runner --suite all` | All 11 suites passed; `failures=[]` | Deterministic, provider-free seed cases only. |
| `python3 examples/replay_adaptive_memory.py` | `status: PASS`, gate 8/8 | Synthetic replay, not a live model conversation. |
| Documentation checks | Relative targets exist; `git diff --check` passes | Markdown links and whitespace, not a deployed page acceptance. |

The HTTP regressions use FastAPI TestClient. They first verify that default-enabled reads return a preference, then exercise disabling and re-enabling against normalized storage and the legacy-session fallback. They inspect candidate lists, gate output, all compiled memory sections, and the assembled prompt. No model provider was called.

The maintenance PR CI passed on 2026-11-16 at `68d12e2`: [hosted CI](https://github.com/2sao7sao/EvolveMemory/actions/runs/43888749021). This does not rerun or approve the separate draft PR #12.

## Historical PR #15 controls/scope slice — merged

The following implementation passed the local checks below and [hosted CI](https://github.com/2sao7sao/EvolveMemory/actions/runs/43906016401), then merged as [PR #15](https://github.com/2sao7sao/EvolveMemory/pull/15) at `8e3ab17`. Independent local review found no blocker within that slice. Its confirmed-only profile policy is superseded by the new user direction; other controls remain the foundation. None of these counts validate the new revision.

| Area | Implemented behavior | Local evidence and boundary |
| --- | --- | --- |
| v2 storage | Normalized-only reads/writes; no implicit legacy session fallback or dual-write. Existing `/sessions` data remains and can be explicitly migrated with `migrate_store`. | Isolation plus existing explicit-migration tests; no claims of v2 governance on the old session API. |
| Shared read controls | Both v2 context endpoints use `prepare_v2_query` and `apply_read_controls` before scoring/debug output. Keys, layers, sensitivity, and profiles without the then-required confirmation are filtered. The universal confirmation requirement is historical. | Query/prompt pairs and excluded-content assertions in `tests/test_v2_controls.py`. |
| Scope persistence and selection | Ingest adds `project_id`, `domain`, `memory_scope`; query adds `project_id`, `domain`. Session/project values match exactly, including `None` as unbound. | Save/reload/adapter, same-project record reuse, cross-project exclusion, and no omitted-identifier expansion cases. |
| Explicit sharing | `enabled_project_ids=[]` and `allow_global_memory=false` by default. Project/global reads and writes require enablement; language can narrow temporary scope only. | Disabled/enabled pairs, revocation, and temporary-language tests. |
| Profile and temporary-write controls | As merged in PR #15, profiles required a review marker; this requirement is now superseded. Temporary instructions, `auto_write=false`, and master-off still must not derive profile evidence. | Marker, disabled/expired source, and no-derived-write cases. |
| Event follow-up | `PUT /v2/users/{user_id}/memory/events/{memory_id}/followup` with `{enabled}` controls one event, off by default and constrained by global settings. | Per-event/global/scope control cases; no user-delivery receipt or concurrent quota proof. |
| Review and lifecycle | Approval rechecks current target/source state, scope, settings, and time; withdrawal returns 409/pending. Correction is ACTIVE-only; delete/forget-all cancel related pending reviews. | Inactive/missing targets, deleted/expired sources, scope opt-out, and pending-cancellation cases. |
| Evidence identity and schema | Profile evidence uses real record IDs plus source_turn_id deduplication. Existing rows survive old-schema migrations. | Record/evidence schema preservation, repeat migration, distinct-turn, and duplicate-source cases in `tests/test_scope_persistence.py`. |

Small-scale reuse of project-scoped records is not a complete cross-thread source-history system. This slice does not implement complete S1, real-model calls, user-delivery receipts, or concurrent-revocation guarantees. The prototype trusts host identity/context; this review does not establish production authentication or tenant isolation.

### Slice local validation

Verified locally on 2026-11-16 against this implementation slice, based on `main@3aa4285`:

| Command | Result | What it establishes |
| --- | --- | --- |
| `python3 -m pytest -q` | **115 passed, 72 subtests passed** | The repository's current local test cases; subtests are not 72 additional test methods. |
| `python3 -m unittest discover -s tests -p 'test_*.py'` | **115 passed** | Same suite through the CI-style runner. |
| `python3 -m evals.runner --suite all` | **11/11 suites**, `failures=[]` | Deterministic seed evaluations, no provider call. |
| `python3 examples/replay_adaptive_memory.py` | **PASS** | Existing standalone runtime replay, not a v2 host conversation or real-model acceptance. |

Evidence was captured in `reports/EvolveMemory-controls-validation/` in the maintenance workspace: `summary.json`, `pytest.log`, `unittest.log`, `evals.json`, and `replay.log`. The test files in this change provide reproducible cases; the external workspace logs are not an in-repository hosted artifact.

These results apply to this slice’s code and reproducible tests; remote Checks and merge status belong to the associated implementation PR. Local results do not complete S0-c, concurrent revocation, full dependency invalidation, S1 multi-turn delivery, or real-provider validation. The concrete interface is documented in [English](runtime-reference.md) and [Chinese](runtime-reference.zh-CN.md).

## Current live conversation slice — 2026-11-16

The host connects real DeepSeek extraction, governed v2 ingestion, candidate selection, prompt compilation, and answer generation. Each model stage sees a gate-safe projection; final source notes come from the same prompt-context snapshot, rather than an earlier query. Missing retention fails closed. The runnable fixture has 24 synthetic user turns across three sessions; both arms retain only two recent pairs. User text is synthetic, assistant text is actual API output, and no evaluation expectations enter model inputs.

Local checks on this slice, reproduced with the commands below and recorded per command, result, and evidence boundary. These are implementation checks, not user acceptance. Frozen-script real runs, failures, usage, and selected raw replies are in [live evaluation results](live-evaluation-results.md). Full private run artifacts remain in the maintenance workspace `reports/EvolveMemory-live-validation/`; they are not repository-hosted evidence.

### Live slice local validation

Recomputed on this branch with Python 3.13 and `requirements.txt`. Running the commands again is what establishes these numbers; they are not a quality score.

| Command | Result | Evidence boundary |
| --- | --- | --- |
| `python3 -m pytest -q --tb=short` | **263 passed, 249 subtests passed** | Local unit, persistence, and HTTP TestClient regressions; subtests are not additional test methods. |
| `python3 -m unittest discover -s tests -p 'test_*.py'` | **263 passed** | Same suite through the runner used by CI. |
| `python3 -m evals.runner --suite all` | **11 suites**, `failures=[]` | Deterministic seed evaluations without a provider; passing them does not establish real-model understanding. |
| `python3 examples/replay_adaptive_memory.py` | **PASS**, `gate_eval: 8/8` | Synthetic replay only; not a real-model or complete host conversation. |
| `python3 examples/run_live_conversation.py --scenario examples/scenarios/project_continuation_zh.json --api-key-file <key-file> --output <private-dir> --model deepseek-flash --max-calls 150 --max-cost-usd 2` | 48 answers / 96 calls; estimated **$0.093850** for the final run | Real billed provider calls against a synthetic user script. Not held-out validation, blind review, or owner acceptance; raw dialogue and SQLite stay in `--output`. |
| `python3 examples/run_live_conversation.py --scenario examples/scenarios/project_continuation_zh.json --api-key-file <key-file> --output <private-dir> --model deepseek-flash --max-calls 150 --max-cost-usd 2` | Re-run at `c67dfaa`: 48 answers / 121 calls; estimated **$0.127819** | Real billed calls after the polarity fix: no profile evidence created, T24/T19 recovery holds, one project fact over-rejected. Same boundary as the row above. |

The live command needs a provider key stored outside the repository and spends real credit; it is the only row here that calls a model. The frozen-script run was executed on code `a1d94e3`, where the suite reported 205 tests / 165 subtests. The deterministic counts above belong to the current branch head and are the ones a reviewer reproduces today.

The first complete run failed to recover the old decision. A subsequent run recovered it after retrieval and source fixes, while exposing remaining state extraction and temporary-preference problems. The final publication candidate was rerun after fixing provider projection boundaries. No run is discarded or relabeled as a held-out test.

## Next milestones

| Priority | Work | Acceptance / gap |
| --- | --- | --- |
| P0 / U0 | Automatic-understanding implementation and validation | 157 tests / 101 subtests, 157 unittest tests, 11 suites, replay PASS; implementation and hosted Checks: [PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16). |
| S1-a delivered / S0-c partial | Bounded real-provider host with captured requests | Finish reliable temporary-vs-lasting extraction and full current-materials-only/no-write host controls. |
| P1 / Experience | State updates and calibrated adaptation | Fix typed state extraction, one-off preference pollution, and unnecessary confirmation; validate unseen scenarios and user feedback. |
| P2 / S2–S4 | Lasting understanding beyond the initial real-provider trial | Stable/change/context cases, autonomous profile formation, repeated sampling and longitudinal user feedback remain open. |
| P2 | Complete lifecycle and deployment work | Full dependency invalidation, concurrent revocation, source-history coverage, event receipts, authentication, and production controls. |
| P2 | Restore Pages configuration | Verify a successful deployment and live URL before advertising a hosted product page. |

## README and asset use

The English and Chinese README now share a concise sequence: hero, one-line purpose, navigation, four badges, capabilities, quick start, workflow, reproducible example, status, documentation, and contribution links. Mathematical detail and API examples are preserved in [English](runtime-reference.md) and [Chinese](runtime-reference.zh-CN.md) references.

| Asset | Role |
| --- | --- |
| `assets/readme-banner.png` / `assets/readme-banner.svg` | 1600 × 600 7SAO Layer 01 hero (confirmed Tongtong `complete` pose, `#F2A2C7` memory accent); `docs/assets/readme-banner.svg` mirrors the self-contained SVG for GitHub Pages. |
| `assets/runtime_contract_map_v2.svg` | One workflow illustration in both READMEs. |
| `activation_model_v2.svg`, `semantic_gravity_model_v2.svg`, `write_governance_model_v2.svg` | Technical illustrations retained in the runtime references. |
| `docs/assets/replay_gate_summary_v2.svg` | Detailed replay illustration used on `docs/index.html`. |
| `architecture.svg`, `inference_validation_engine.svg`, `mode_matrix.svg`, `semantic_gravity_world_knowledge.svg`, `state_temporal_anomaly_model.svg` | Retained technical SVG figures; the two unreferenced legacy hero PNGs (`evolvememory-math-runtime-hero.png`, `adaptive-memory-engine-hero.png`) were removed on 2026-12-05. |

## Brand assets

Both language editions and `docs/index.html` share the 7SAO Layer 01 banner featuring the confirmed original Tongtong (`complete` pose) from `7sao-design` and the `#F2A2C7` memory accent; the earlier AI-generated laptop mascot was retired for character fidelity. [Asset inventory and provenance](../assets/brand/README.md). Existing technical figures remain separate from brand artwork.

## Tracked follow-up

[Issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19) (T23 durable project fact rejected by semantic review) and [Issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14) (broader host controls, typed state expiry, and longitudinal `U01–U08` acceptance) track open work. `.github/workflows/pages.yml` now deploys `docs/` on `main` pushes once GitHub Pages is enabled in repository settings.
