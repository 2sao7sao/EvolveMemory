<img src="assets/readme-banner.png" alt="EvolveMemory — 结合语境记住重要之事，审慎克制地使用记忆" width="100%" />

<p align="center">
  <a href="https://github.com/2sao7sao">7SAO</a> 自进化 Agent 能力栈第 1 层 ·
  <strong><a href="https://github.com/2sao7sao/EvolveMemory">EvolveMemory</a>（对人的理解）</strong> ·
  <a href="https://github.com/2sao7sao/EvolveKB">EvolveKB</a>（知识执行） ·
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval">Lean-4-Agent-Eval</a>（契约验收）
</p>

# EvolveMemory

**让 AI 在长期相处中形成、修正对人的理解，并自然适配对话的记忆运行时。**

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="docs/runtime-reference.zh-CN.md">文档</a> ·
  <a href="docs/live-evaluation-results.md">实测结果</a> ·
  <a href="#状态与路线">路线</a> ·
  <a href="#边界当前尚未证明的部分">边界</a>
</p>

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveMemory/actions/workflows/ci.yml"><img src="https://github.com/2sao7sao/EvolveMemory/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI 工作流状态" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-F2A2C7" alt="MIT 许可证" /></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/python-3.11%2B-F2A2C7" alt="Python 3.11+" /></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/v0.5.0-research_prototype-F2A2C7" alt="v0.5.0 研究原型" /></a>
</p>

## 为什么做 EvolveMemory

长期协作需要的不只是存取零散事实：助手应当跨独立对话累积稳定偏好的证据，识别情境例外与阶段变化，在被纠正后真正改变内部状态，并在不该提起旧事时保持安静。EvolveMemory 用可检查的证据链、写入治理、用途门控与审计日志来探索这一控制层。项目任务续接是首个有界验证场景；长期协作、陪伴与知己式体验是愿景。

| 能力 | `main` 分支当前范围 |
| --- | --- |
| 形成与修正理解 | 基于独立来源轮次自动累积并适配画像（`autonomous-v1`），不默认逐条追问确认；否定表达记为反证而非正向支持（[PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16)、[PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18)）。 |
| 治理写入 | 支持规则抽取、外部 `llm_payload` 或真实 DeepSeek 提案，经结构、保留期、极性与语义复核校验后执行创建、合并、送审、拒绝或仅当轮保留（[PR #15](https://github.com/2sao7sao/EvolveMemory/pull/15)、[PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)）。 |
| 控制用途 | 将检索到的候选记忆编译为直接事实、仅风格策略、按需开启的事件追问线索、隐式约束、澄清、摘要或显式抑制。 |
| 纠错与审计 | 提供规范化 SQLite 与 JSON 存储、session/project/global 作用域隔离、审查队列、活跃记录纠错、删除、forget-all 与审计导出。 |
| 离线与真实模型复现 | 无 API Key 的确定性回放与 11 套种子评测，以及对比「记忆组 vs. 仅近期上下文组」的 24 轮 `deepseek-flash` 真实对话宿主（[实测记录](docs/live-evaluation-results.md)）。 |

## 快速开始

需要 Python 3.11+。本地示例、单元测试与确定性评测均无需模型 API Key。

```bash
git clone https://github.com/2sao7sao/EvolveMemory.git
cd EvolveMemory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m memory_system.demo
```

预期输出包含 `status: PASS`、`active_memories_before_correction: 7`、`accepted_candidates: 4/4` 与 `gate_eval: 8/8`。这些是固定合成回放断言，不代表生产质量或通用基准分数。

启动本地 FastAPI 原型服务：

```bash
python -m uvicorn app:app --reload
```

打开 `http://127.0.0.1:8000/docs` 查看接口文档。SQLite 配置与 Python 调用方式见[运行时参考](docs/runtime-reference.zh-CN.md#developer-surface)。

### 真实 DeepSeek 对话

安装依赖后，可运行 24 轮**合成用户脚本 + 真实 `deepseek-flash` 回答**（对比记忆组与仅近期上下文组），密钥须存放在仓库外的私有文件中：

```bash
python examples/run_live_conversation.py \
  --api-key-file /absolute/private/path/deepseek-key.txt \
  --model deepseek-flash \
  --output data/live-runs/run-01
```

请勿将密钥写入仓库或命令历史；`--output` 目录必须不存在或为空（`data/live-runs/` 已加入 `.gitignore`）。默认限制为 **150 次逻辑调用保护**与 **USD 2 估算费用保护**（并非服务商账单硬上限，重试或失败请求仍可能产生计费）。运行完成后可查看 `transcript.html`、`transcript.md`、`provider_calls.jsonl` 与 `manifest.json`。参数与边界详见[真实运行契约](docs/runtime-reference.zh-CN.md#live-deepseek-conversation)。

## 工作原理

```text
用户输入 → 候选提案 → 极性与保留期校验 → 写入治理 → 作用域隔离存储（SQLite/JSON）
当前问题 → 作用域检索 → 使用门控 → 回答策略 → 编译后的 Prompt 上下文
用户反馈 → 纠错 / 退役 / forget-all → 审计日志
```

<img src="assets/runtime_contract_map_v2.svg" alt="记忆运行模式：观察、写入、检索、适配、纠错与审计" width="100%" />

检索分数本身不授予进入 Prompt 的权限；使用门控决定每条记忆能否以及以何种方式影响当前回答。真实对话宿主在单个 session 内仅保留最近两组用户/助手对话，跨 session 自动清空；记忆组抽取候选并校验极性与保留期限，经 v2 治理写入后检索最多 50 条受控候选，由模型在门控安全投影上选择最多 10 个 ID，再回到同一受控查询与 Prompt 编译路径复核后生成回答。门控前的初始候选排序目前仍使用确定性哈希 embedding 替身。详见[运行时参考](docs/runtime-reference.zh-CN.md)、[门控规则](docs/gate-decision-rules.md)与[对话记忆协议](docs/conversation-memory-invocation-spec.md)。

## 当前验证证据

### 本地确定性验证（2026-12-05，提交 `ce9e9a6`，Python 3.11.7）

在全新虚拟环境中离线复现（不调用外部模型）：

```bash
python examples/replay_adaptive_memory.py
python -m unittest discover -s tests -p 'test_*.py'
python -m evals.runner --suite all
```

如需运行 `pytest` 并统计子测试数量（`python -m pip install pytest pytest-subtests`）：

```bash
python -m pytest -q
```

| 命令 | 实测输出（`ce9e9a6`） | 证据范围 |
| --- | --- | --- |
| `python -m unittest discover -s tests -p 'test_*.py'` | **263 个测试通过**（`OK`） | 单元、SQLite/JSON 持久化、作用域隔离、极性判断与 FastAPI `TestClient` 回归（与 CI 运行器一致）。 |
| `python -m pytest -q` | **263 passed, 249 subtests passed** | 同一测试集通过 `pytest-subtests` 展开统计 `subTest` 用例。 |
| `python -m evals.runner --suite all` | **11/11 套评测通过**，`failures: []` | 无 provider 的确定性种子集：门控动作、回放指标、画像证据、回答策略、事件技能、Prompt 安全、抽取校验、写入决策、隐私抑制、检索数学与 v2 写入。 |
| `python -m memory_system.demo` / `python examples/replay_adaptive_memory.py` | **PASS**（`accepted_candidates: 4/4`，`gate_eval: 8/8`） | 独立合成回放（面试事件线索、结论先行风格、明确免提抑制与敏感状态退役）。 |

### 24 轮 DeepSeek 真实模型试验（合成用户脚本，按日期归档）

完整运行表、失败记录与未删改对话节选见 [docs/live-evaluation-results.md](docs/live-evaluation-results.md)：

- **2026-11-16 首轮真实宿主试验（`a1d94e3`，随 [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17) 合入）：** 48 条回答 / 96 次调用（峰值费率估算 USD 0.093850，0 错误；当时提交对应 205 tests / 165 subtests）。T24 成功找回早期本地 SQLite 路线 A 决定、理由与延后项，T19 正确沿用 T12 改为仅本人试用的范围（仅近期上下文对照组无法找回）；但 T13 对「不是一概觉得越短越好」的否定被误抽为正向 `concise` 证据，促生两条错误画像（`detail_tolerance=low`、`cognitive_load_preference=low_load`）。
- **2026-11-18 极性修复后复跑（`c67dfaa`，随 [PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18) 与 [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17) 合入）：** 48 条回答 / 121 次调用（峰值费率估算 USD 0.127819，0 错误）。T13 否定表达不再反向强化旧偏好，未生成错误画像（最终 `profile_evidence` 为空），T24 旧决定恢复与 T19 范围延续继续成立；但 T23 的持续性项目文案事实（`project_xiaojing_search_empty_state_copy`）因句尾「只改文字，不做项目复盘」被语义复核误拒为单轮指令，而同构的 T07 文案修改被接受（见 [issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19)）。

更早期的历史切片基线（[PR #13](https://github.com/2sao7sao/EvolveMemory/pull/13) 72 tests、[PR #15](https://github.com/2sao7sao/EvolveMemory/pull/15) 115 tests / 72 subtests、[PR #16](https://github.com/2sao7sao/EvolveMemory/pull/16) 157 tests / 101 subtests）保留在 [docs/maintenance.md](docs/maintenance.md)。

## 状态与路线

当前源码包版本为 `0.5.0`（准备作为首个标签版本发布；`v0.4` 协议 [PR #12](https://github.com/2sao7sao/EvolveMemory/pull/12)、真实宿主 [PR #17](https://github.com/2sao7sao/EvolveMemory/pull/17)、极性修复 [PR #18](https://github.com/2sao7sao/EvolveMemory/pull/18) 与历史密钥扫描 [PR #20](https://github.com/2sao7sao/EvolveMemory/pull/20) 均已合入 `main`）。

| 领域 | 当前状态 | 下一步验收标准 |
| --- | --- | --- |
| 项目事实语义复核稳定性 | T07 导入报错文案正常入库，但 2026-11-18 复跑中 T23 搜索空态文案因附带「只改文字，不做项目复盘」被误判为一次性指令而拒写 | 区分当轮输出形式限定与持续有效的项目事实，补齐同构正反例回归，并在 24 轮复跑中同时保留 T07 与 T23（[issue #19](https://github.com/2sao7sao/EvolveMemory/issues/19)）。 |
| 偏好极性与临时范围控制 | 否定反证与 `ephemeral_only` 子句已合入并通过 `deepseek-flash` 复验；完整 `S0-c` 宿主级控制（仅看当前材料、本轮禁写）仍未闭环 | 将只读/禁写与仅当前材料约束贯穿读取、模型输入投影与派生证据写入（[issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)）。 |
| 类型化状态与来源解释 | 2026-11-18 复跑已观察到 `busy → available` 更新，但跨 session 状态过期与 T21 事实/推断来源区分仍不稳定 | 固化跨 session 类型化状态更新与过期回归，在解释界面与回答中明确区分直接事实与推断偏好（[issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)）。 |
| 长期理解与体验验收（`S2–S4`、`U01–U08`） | `autonomous-v1` 自动画像通过本地规则/API 回归；固定体验标准 `U01–U08` **尚未验收** | 引入未见多轮脚本、多次采样、真实语义检索与所有者长期使用反馈（[体验标准](docs/next-development-spec.md#fixed-experience-acceptance)、[issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)）。 |
| 生命周期完备性与文档站 | 活跃态纠错、待审取消与 `.github/workflows/pages.yml`（`main` 推送部署 `docs/`）已就绪 | 合并后在仓库 Settings 启用 GitHub Pages；后续补齐完整依赖失效、交付回执与并发撤销（[issue #14](https://github.com/2sao7sao/EvolveMemory/issues/14)）。 |

## 边界（当前尚未证明的部分）

- **研究原型，非生产级服务：** 当前仓库不包含身份鉴权、多租户隔离、静态加密、流式/并发撤销原子保证或客户端交付回执。
- **工程测试不等于真实相处体验：** 263 个单元/接口测试、11 套确定性评测与合成回放只能证明本地契约不退化，不能代替自然多轮适配或 `U01–U08` 体验验收。
- **单脚本实测不代表泛化优势：** 24 轮 DeepSeek 运行基于单一冻结的合成中文脚本（`examples/scenarios/project_continuation_zh.json`）与非盲人工复核，不构成留出集泛化证明、跨模型对比优势或长期陪伴质量结论。
- **检索仍用确定性替身：** 门控前的初始候选召回排序仍使用 `DeterministicHashEmbeddingProvider`，尚未接入真实语义向量检索。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [运行时参考（中文）](docs/runtime-reference.zh-CN.md) · [English](docs/runtime-reference.md) | 检索评分公式、激活衰减、因果相关性、写入治理、v2 HTTP 接口、SQLite 配置与真实运行参数。 |
| [真实评测结果](docs/live-evaluation-results.md) · [评分量表](docs/live-evaluation-rubric.md) | 2026-11-16 与 2026-11-18 全部 24 轮 DeepSeek 运行记录、调用成本、原始对话节选与待修缺陷。 |
| [对话记忆调用协议](docs/conversation-memory-invocation-spec.md) | 自主理解规则、来源与作用域边界、交付捕获协议及 `U01–U08` 体验验收矩阵。 |
| [门控决策规则](docs/gate-decision-rules.md) | 直接使用、风格策略、事件追问、约束、澄清、摘要与抑制的判定条件。 |
| [自适应回放说明](examples/adaptive_memory_replay.md) | 离线回放的逐步输入、预期门控动作与可证明边界。 |
| [产品定位](docs/positioning.md) · [下一阶段规范](docs/next-development-spec.md) · [Phase 2 设计](docs/phase2-optimization-spec.md) | 产品方向、分阶段路线（`S0–S4`）与后续架构设计目标（设计目标非实测结果）。 |
| [维护状态](docs/maintenance.md) · [变更日志](CHANGELOG.md) | 历史 PR 基线（`#13`、`#15`、`#16`、`#17`、`#18`、`#20`）、品牌素材来源与版本记录。 |

## 贡献与相关项目

参见 [CONTRIBUTING.md](CONTRIBUTING.md)、[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) 与 [SECURITY.md](SECURITY.md)。请仅使用合成样例；切勿提交真实对话、本地 SQLite/JSON 数据文件、API 密钥或私有运行产物（`.github/workflows/secrets.yml` 会扫描完整 Git 历史中的凭据）。

[7SAO](https://github.com/2sao7sao) 自进化 Agent 能力栈同系仓库：
- **[EvolveKB](https://github.com/2sao7sao/EvolveKB)**（第 2 层 · 知识执行）：将文档编译为带证据链、可执行、可追踪且经审查演进的 Agent Playbook。
- **[Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval)**（第 3 层 · 契约验收）：将验收标准转化为可检查的契约、数据集重算与 Lean 4 形式化裁决。

这三个仓库目前均为 Stage 0 独立原型，不宣称已集成为完整产品。

## 许可证

基于 [MIT License](LICENSE) 开源。
