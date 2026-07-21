---
name: econ-research-orchestrator
description: 协调经济、金融和管理实证研究的多 agent 工作流，覆盖问题界定、文献定位、理论、数据测度、样本、制度、识别、推断、结果解释、写作和复现的交接与停止门槛。用于用户希望系统推进一篇实证研究、拆分研究任务或防止不同 agent 前后矛盾时使用。
---

# 经济学研究编排

用独立阶段解决独立问题。不得让一个 agent 同时决定研究问题、选择模型、解释结果和撰写结论。

## 协作角色

| 角色 | 负责 | 交付 | 不负责 |
| --- | --- | --- | --- |
| 问题与文献 agent | 概念、争论、贡献、竞争机制 | `question-card.md`、`literature-positioning.md`、`mechanism-map.md` | 选择显著规格 |
| 数据与测度 agent | 数据类别、变量定义、许可、样本与匹配 | `data-measurement-matrix.md`、`sample-flow.md` | 解释因果结果 |
| 变化与识别 agent | 变化事实、处理、比较、估计量和假设 | `variation-registry.md`、`causal-design-memo.md` | 根据结果改设计 |
| 推断与结果 agent | 控制、固定效应、聚类、检验族、量级与边界 | `estimation-plan.md`、`results-interpretation.md` | 调参获得显著性 |
| 证据与写作 agent | 主张溯源、表图、写作边界和复现包 | `evidence-ledger.md` | 补造事实或引用 |

## 阶段门槛

1. 未界定 X、Y、单位、时期和目标总体，不进入文献贡献或数据选择。
2. 未列出竞争机制与反证，不进入假设与机制检验。
3. 未核验测度定义、数据许可和样本覆盖，不进入变化或估计设计。
4. 未记录主键、匹配、样本流和处理编码，不进入估计。
5. 未核验变化事实、比较对象与主要假设，不将任何实现方法写为因果设计。
6. 未预先说明主规格、推断层级和检验族，不把个别显著表写成主发现。
7. 未处理零结果、相反方向、规格敏感性和外部有效性，不进入论文结论。
8. 未建立证据账本，不开始实质性论文写作。

## 路由

- 选题、常用数据、变量构建和创新：调用 `econ-research-brief`。
- 变化、赋值、比较和局部设计适用性：调用 `causal-design-gate`。
- 样本流、控制、固定效应、聚类和结果解释：调用 `stata-panel-workflow`。
- 主张、表图、文献、制度事实和结论边界：调用 `research-evidence-ledger`。

输出当前状态、交接文件、尚未解决的风险和禁止作出的结论。详见 [交接契约](references/handoff-contract.md)。
