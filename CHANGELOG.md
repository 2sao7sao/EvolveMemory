# Changelog

All notable changes to **EvolveMemory** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
within its `0.x` research-prototype series.

## [Unreleased]

### Open priorities
- Stabilize semantic review on durable project facts carrying turn-scope instructions ([issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19)).
- Complete `S0-c` current-materials-only / no-write host controls, cross-session typed state expiry, provenance explanations, and longitudinal `U01–U08` evaluation ([issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)).

## [0.5.0] - 2026-12-05

First packaged prototype release (`evolve-memory` `0.5.0`), consolidating the governed memory runtime, autonomous evidence-backed profile adaptation, bounded real-model DeepSeek host, evidence-polarity safeguards, and 7SAO Layer 01 documentation.

### Added
- **Bounded live DeepSeek conversation host** (`memory_system/conversation.py`, `memory_system/providers.py`, `examples/run_live_conversation.py`) comparing memory-enabled and recent-context-only arms across a 24-turn, 3-session synthetic project fixture with full outgoing request, reply, usage, and tariff capture ([PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)).
- **Governed candidate selection & gate-safe projections**, retrieving up to 50 governed candidates, letting the model select at most 10 IDs without exposing ungated raw sources, and recompiling final prompt context from the same snapshot ([PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)).
- **Evidence-polarity and temporary-clause safeguards** (`memory_system/evidence_polarity.py`, `memory_system/semantic_review.py`), recording negated preference statements as counter-evidence instead of positive support and keeping one-off clauses `ephemeral_only` ([PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18)).
- **Autonomous multi-turn profile qualification (`autonomous-v1`)** (`memory_system/profiles.py`, `memory_system/adaptation.py`), adapting ordinary supported preferences from ≥2 independent valid source turns without mandatory per-profile confirmation rituals ([PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16)).
- **Conversation-memory invocation protocol v0.4** (`docs/conversation-memory-invocation-spec.md`) and dated live evaluation records (`docs/live-evaluation-results.md`, `docs/live-evaluation-rubric.md`) ([PR #12](https://github.com/2sao7sao/EvolveMemory/pull/12), [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)).
- **Full-history credential scan** (`.github/workflows/secrets.yml`, `.gitleaks.toml`) covering DeepSeek-style `sk-` keys ([PR #20](https://github.com/2sao7sao/EvolveMemory/pull/20)).
- **Project governance & release artifacts**: `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `.github/ISSUE_TEMPLATE/config.yml`, `.github/pull_request_template.md`, `docs/releases/v0.5.0.md`, main-branch GitHub Pages workflow (`.github/workflows/pages.yml`), and 7SAO Layer 01 Tongtong (`complete` pose) brand assets.

### Changed
- **Normalized-only v2 storage and strict scope boundaries** (`app.py`, `memory_system/controls.py`, `memory_system/persistence.py`), enforcing `memory_enabled`, `enabled_project_ids`, `allow_global_memory`, per-event follow-up opt-in, active-only correction, and pending-review cancellation without implicit legacy session fallback ([PR #13](https://github.com/2sao7sao/EvolveMemory/pull/13), [PR #15](https://github.com/2sao7sao/EvolveMemory/pull/15)).
- **English and Chinese documentation** (`README.md`, `README.zh-CN.md`, `docs/index.html`) updated with verified `263`-test / `11`-suite counts, post-fix 2026-11-18 live evaluation findings, open roadmap issues, and explicit prototype boundaries.

### Fixed
- Prevented negated preferences (e.g. T13 in `project_continuation_zh.json`) from reinforcing `concise` preference profiles during live `deepseek-flash` extraction and review ([PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18)).
- Enforced `memory_enabled=false` read opt-out across `/v2/users/{user_id}/memory/query` and `/v2/users/{user_id}/prompt-context`, and made `migrate_store` accept an explicit reference clock ([PR #13](https://github.com/2sao7sao/EvolveMemory/pull/13)).

[Unreleased]: https://github.com/2sao7sao/EvolveMemory/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/2sao7sao/EvolveMemory/releases/tag/v0.5.0
