<img src="assets/cover-zh.png" width="100%" alt="EvolveMemory · AI 记得你的事。它知道何时不该提吗？" />

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#how-it-works">怎么做</a> ·
  <a href="#quick-start">亲手试试</a> ·
  <a href="#build-together"><strong>一起长期共建</strong></a>
</p>

**EvolveMemory** 让 AI 助手决定，这一轮对话里，哪些记忆该派上用场。有时，你发现它记得你，恰恰是因为有件事它没提。

> **之前** · “我最近准备面试，有点焦虑。” “回答直接一点，先给结论。”
>
> **今天** · “今天只帮我 review Python 代码，不用提面试。”

换了话题，哪些记忆应该跟过来？

<details>
<summary><strong>点开看它留下了什么</strong></summary>

继续先给结论，别提面试。下面是[离线回放](examples/adaptive_memory_replay.md)里两条真实的决策记录。程序检查会给助手哪些提示，这一步不生成回答。

```text
communication_style    style_only
life_event             suppress
```

</details>

<a id="how-it-works"></a>

## 它怎么决定该说什么？

1. **把两件事分开记。** “最近要面试”是一件事，“先给结论”是一种表达偏好，它们可以分别改变。
2. **每次重新判断。** 你问怎么准备面试，它可以顺着上次的话题追问。你只想看代码，也明确说了别提面试，它就只沿用表达偏好。
3. **允许你纠正它。** 样例里，一次纠正让系统同时停用“当前情绪”和据此推断的“需要安慰”。面试这件事仍然保留。今天不提和永久忘掉，是两个不同的选择。

[查看判断规则](docs/gate-decision-rules.md) · [查看回放源码](memory_system/demo.py)

<a id="quick-start"></a>

## 亲手试试

Python 3.11+ · 模拟对话 · 无需 API 密钥

```bash
git clone https://github.com/2sao7sao/EvolveMemory.git
cd EvolveMemory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m memory_system.demo
```

找找输出里的 `life_event`。面试准备环节是 `follow_up`，代码审查环节是 `suppress`。同一条记忆得到了两种不同的处理。

**它也闹过一个很典型的误会。** 在一次 [24 轮模型实验](docs/live-evaluation-results.md)里，用户说“并非越短越好”，系统却记成了“偏爱短回答”。修正后这次回放通过了。现在还有个难题，[什么信息值得长期保留](https://github.com/2sao7sao/EvolveMemory/issues/19)？

当前是本地原型，未提供内置身份认证和多租户隔离。请使用虚构对话。

<a id="build-together"></a>

## 一起把它做下去

我想找愿意长期研究 AI 记忆的伙伴。我们可以先试三轮对话。一个人平时喜欢简短回答，今天特意要求展开讲，明天再来时，助手该怎么答？

[写下你的三轮测试](https://github.com/2sao7sao/EvolveMemory/issues/new?template=feature_request.yml)，告诉我你期待每一轮发生什么。我们可以一起把它做成反复能跑的测试。

[Python 与 HTTP 接口](docs/runtime-reference.zh-CN.md) · [实验记录](docs/experiment-log.zh.md) · [路线图](docs/next-development-spec.md) · [参与贡献](CONTRIBUTING.md) · [MIT](LICENSE)

---

[7SAO](https://github.com/2sao7sao) 的另外两个独立实验 · [EvolveKB](https://github.com/2sao7sao/EvolveKB) · [Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval)
