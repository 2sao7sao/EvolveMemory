<img src="assets/cover-en.png" width="100%" alt="EvolveMemory · Can an AI remember when to stay quiet?" />

<p align="center">
  <a href="README.zh-CN.md">中文</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#quick-start">Demo</a> ·
  <a href="#build-together"><strong>Build with me</strong></a>
</p>

**EvolveMemory** lets an AI assistant decide which memories belong in the next reply. Sometimes the best sign it remembers you is something it leaves out.

> **Earlier** · “I’m nervous about my interview. Give me the bottom line first.”
>
> **Today** · “Just review my Python code. Please don’t mention the interview.”

What should survive the change of subject?

<details>
<summary><strong>See what the assistant gets to use</strong></summary>

Keep the answer direct. Leave the interview out. The replay checks the instructions passed to the assistant without generating a reply.

```text
communication_style    style_only
life_event             suppress
```

These are two of the decisions from the [offline replay](examples/adaptive_memory_replay.md). The dialogue above is translated from the Chinese fixture.

</details>

## How it works

1. **Separate the clues.** “Interview coming up” describes an event. “Bottom line first” describes how to answer. They can change independently.
2. **Decide again on each turn.** Ask for interview prep and the event can guide a follow-up. Switch to code and explicitly rule it out, and the assistant still gets the style preference.
3. **Let me change my mind.** A correction in the demo retires both the emotional state and the inferred need for support. The event stays on record. Keeping quiet for one turn and forgetting are different choices.

[See the decision rules](docs/gate-decision-rules.md) · [Inspect the replay code](memory_system/demo.py)

<a id="quick-start"></a>

## Run the demo

Python 3.11+ · Synthetic conversation · No API key

```bash
git clone https://github.com/2sao7sao/EvolveMemory.git
cd EvolveMemory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m memory_system.demo
```

Look for `life_event: follow_up` in the interview section and `life_event: suppress` in the coding section. The same memory gets two different decisions.

**A mistake worth reading about.** In one [24-turn model trial](docs/live-evaluation-results.md), the system heard “shorter isn’t always better” and learned a preference for short answers. A fix passed that replay. We're still working on [which facts deserve to last](https://github.com/2sao7sao/EvolveMemory/issues/19).

This is a local prototype without built-in authentication or tenant isolation. Use fictional examples.

<a id="build-together"></a>

## Build with me

I’m looking for people who want to work on memory over many conversations. A good first experiment is a user who usually likes short answers, asks for a deep dive today, then comes back tomorrow. What should carry over?

[Propose a three-turn test](https://github.com/2sao7sao/EvolveMemory/issues/new?template=feature_request.yml) with what you’d expect on each turn. I’d love to turn it into a replay together.

[Python & HTTP API](docs/runtime-reference.md) · [Results](docs/experiment-log.md) · [Roadmap](docs/next-development-spec.md) · [Contribute](CONTRIBUTING.md) · [MIT](LICENSE)

---

More experiments by [7SAO](https://github.com/2sao7sao) · [EvolveKB](https://github.com/2sao7sao/EvolveKB) · [Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval)
