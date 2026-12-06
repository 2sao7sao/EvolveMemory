## Summary

- What changed and why?
- Related issue(s):

## Verification

Paste the actual output summary from the commands you ran locally:

- [ ] `python -m unittest discover -s tests -p 'test_*.py'`
- [ ] `python -m evals.runner --suite all`
- [ ] `python examples/replay_adaptive_memory.py`

## Scope & Safety Checklist

- [ ] All fixtures and examples are synthetic; no real user conversations, SQLite/JSON stores, or API keys are included.
- [ ] Claims in documentation match measured outputs and explicitly state what was **not** tested or proven.
- [ ] Privacy, scope isolation, and correction/retirement behavior were checked for regressions.
