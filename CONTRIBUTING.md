# Contributing to EvolveMemory

EvolveMemory is a governed memory runtime research prototype (**Layer 01** of the 7SAO agent stack). Contributions should improve memory write governance, polarity/retention validation, scoped retrieval, memory-use gating, natural adaptation, correction/audit controls, or reproducible evaluation.

## Development Setup

Requires Python 3.11+:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests -p 'test_*.py'
python -m evals.runner --suite all
python examples/replay_adaptive_memory.py
```

If you prefer `pytest` with subtest reporting:

```bash
python -m pip install pytest pytest-subtests
python -m pytest -q
```

## Good Contributions

| Area | Examples |
| --- | --- |
| Write governance & polarity | Separating turn-scope instructions from durable project facts ([#19](https://github.com/2sao7sao/EvolveMemory/issues/19)), contradiction handling, counter-evidence, and review rules. |
| Use gate & adaptation | More precise direct, style-only, follow-up, hidden-constraint, clarify, and suppress decisions. |
| Conversation host & state | Strict `S0-c` no-write / current-materials-only propagation and cross-session typed state expiry ([#14](https://github.com/2sao7sao/EvolveMemory/issues/14)). |
| Privacy & lifecycle | Scope isolation, sensitive memory suppression, active-record correction, forget-all, and audit export. |
| Evals | Multi-turn noisy conversations, stale memory, correction conflicts, and multilingual synthetic fixtures. |

## Quality & Honesty Bar

- Add deterministic tests for every runtime behavior change.
- Add or update eval cases in `evals/cases/` when changing gate, extraction, or write semantics.
- Keep all demos and fixtures synthetic and free of private user data.
- Never commit local SQLite files, session JSON, API keys (`sk-...`), or live-run directories (`.github/workflows/secrets.yml` scans full commit history).
- Report exact reproduced numbers and keep explicit "what this does not prove" boundaries; do not upgrade prototype results into production or general-superiority claims.

## Pull Request Checklist

- `python -m unittest discover -s tests -p 'test_*.py'` passes.
- `python -m evals.runner --suite all` passes (`11/11` suites, `failures=[]`).
- `python examples/replay_adaptive_memory.py` reports `status: PASS`.
- `README.md`, `README.zh-CN.md`, or `docs/` are updated for user-facing contract changes.
- See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).
