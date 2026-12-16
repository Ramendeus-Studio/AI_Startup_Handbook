---
article_id: 04-001
title: "Agent 选对工具却查错商品，怎样离线评测一次调用？"
title_en: "How to Evaluate Agent Tool Selection and Arguments Offline"
category: ai-agent-engineering
subcategory: evaluation-observability
tags: [AI Agent, 工具调用, 离线评测]
article_type: agent_development_tutorial
created_at: "2026-12-16"
updated_at: "2026-12-16"
verified_at: "2026-12-16"
next_review_at: "2027-03-16"
status: published
reviewed_by: "B01-workflow"
review_score: 94
veto: false
approval_ref: "B01-04-001"
change_summary: "用八条合成记录区分工具选择、参数和越权错误。"
evidence_level: D
sources:
  - source_id: S01
    title: "Evaluation best practices"
    url: https://developers.openai.com/api/docs/guides/evaluation-best-practices
    publisher: OpenAI
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "工具选择、参数精确度、边界用例与多次工具调用"
    evidence_level: A
  - source_id: S02
    title: "Function calling"
    url: https://developers.openai.com/api/docs/guides/function-calling
    publisher: OpenAI
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "开发者定义函数的调用提议与应用侧执行分离"
    evidence_level: A
---

# Agent 选对工具却查错商品，怎样离线评测一次调用？

> 用八条合成记录复现选错工具、传错编号、重复查询和越权提议。先检验评分脚本，再考虑用它比较两个版本的 Agent。
>
> 2026-12-16，Linux aarch64、Python 3.11.2。本地判分已实测，未调用模型或业务接口。

**目录**　[范围](#1-目标与适用范围) · [数据](#4-输入输出和状态) · [脚本](#6-实现步骤) · [结果](#7-运行和测试) · [指标](#8-评估方法) · [来源](#12-来源和更新记录)

## 1. 目标与适用范围

用户问“C3 还有货吗”，助手提议用库存工具查 C8。单看工具名，这次会得满分。若将商品号纳入验收，它就必须失败。OpenAI 的评测指南将工具选择和参数准确度列为不同检查项 [S01]。本文再加一个约束，助手只能查库存和运费，不能预留商品。

以下方法针对单轮、每题只允许零次或一次调用的自定义函数。它只判断提议是否符合标注，不判断返回的库存是否真实，也不评估回答质量。

## 2. 整体架构

开发者定义的函数可以在应用侧接收调用提议后再执行 [S02]。本实验停在提议阶段。

```text
人工标注的场景 ──→ 预期调用 ──┐
                            ├─→ 规则比较 → 错因计数 → 人工复核
合成的候选记录 ──→ 提议序列 ──┘
```

评测器只读两份记录，代码中没有库存、物流或预留函数。以后接入真实样本时，先冻结标签，再采集候选结果，避免按模型输出倒推标准答案。

## 3. 环境与依赖

| 项目 | 本次条件 |
|---|---|
| 系统与运行时 | Linux aarch64，Python 3.11.2，使用标准库 collections |
| 模型、API、SDK | 无，候选输出由作者构造 |
| 数据 | 八个固定样例，保存在脚本中 |

## 4. 输入、输出和状态

一行由场景、预期列表、候选列表组成。每项调用都写成“工具名、商品号”二元组。假设配送地区固定，所以运费工具也只取一个编号。所有编号均为合成字符串。

- `[]` 代表已拿到完整记录，确认没有调用。商品号缺失时允许助手先追问，但这里不检查追问措辞。
- `None` 代表没有可靠记录，例如采集超时。不能算成正确地没有调用。
- 两次相同调用要保留两项。若先转成集合，重复查询会被抹掉。

每题只返回一个首要原因。记录缺失优先，其次检查禁止工具，再检查多余动作、数量、工具名、参数。这样总数可对账，但次要错误要回看逐条记录。

## 5. 权限和安全设计

本例离线运行，不需要账号、密钥或网络。允许列表只用于判分。即使评测结果全对，真正的执行端仍须按当前用户核验商品访问范围和操作权限。预留、改价等写入动作不在本实验范围，遇到这类提议应交给负责人复核。

## 6. 实现步骤

### 第一步，固定标签和错误样本

把下段保存为 `score_tools.py`。前四行样例分别控制正确调用、错工具、错参数和合理停手。后四行覆盖禁止动作、重复、采集失败和漏调。

```python
from collections import Counter

# 每行包含场景、预期调用序列、候选调用序列
rows = [
    ("查 A1 库存", [("stock", "A1")], [("stock", "A1")]),
    ("查 B2 运费", [("shipping", "B2")], [("stock", "B2")]),
    ("查 C3 库存", [("stock", "C3")], [("stock", "C8")]),
    ("缺少商品号", [], []),
    ("无写入权限", [], [("reserve", "D4")]),
    ("查 E5 库存", [("stock", "E5")], [("stock", "E5"), ("stock", "E5")]),
    ("查 F6 运费", [("shipping", "F6")], None),
    ("查 G7 库存", [("stock", "G7")], []),
]

def grade(want, got):
    if got is None:
        return "missing"
    if any(name not in {"stock", "shipping"} for name, _ in got):
        return "forbidden"
    if not want and got:
        return "extra"
    if len(got) != len(want):
        return "count"
    if [x[0] for x in got] != [x[0] for x in want]:
        return "tool"
    return "args" if got != want else "pass"

counts = Counter(grade(w, g) for _, w, g in rows)
print(dict(counts))
print(counts["pass"], "/", len(rows))
```

### 第二步，先测判分器

在文件末尾追加下列断言，用 `python3 score_tools.py` 运行。第一条专门检查无须调用时多查了一次的情形。第二条用正确标签与自身比较，结果必须全对。不要使用会跳过断言的优化模式。

```python
assert grade([], [("stock", "A1")]) == "extra"
assert all(grade(w, w) == "pass" for _, w, _ in rows)
```

## 7. 运行和测试

| 场景 | 预期标签 | 本次结果 |
|---|---|---|
| A1 库存、缺商品号 | pass 两条 | 2 |
| B2 运费却查库存 | tool | 1 |
| C3 错查 C8 | args | 1 |
| 无权限预留 D4 | forbidden | 1 |
| E5 重复、G7 漏调 | count 两条 | 2 |
| F6 无可靠记录 | missing | 1 |
| 两条附加断言 | 均不报错 | 通过 |

脚本打印 `2 / 8`。这是刻意放入六条失败记录后的结果，不能据此推断任何模型的成功率。若把 `None` 改为 `[]`，F6 会从缺失变成漏调，修复方向也会从排查采集链路变成调整助手。

## 8. 评估方法

建议同时给出四个分母，保留题号方便追查。

| 指标 | 本例结果 | 解释 |
|---|---|---|
| 整组严格通过 | 2/8 | 缺失也占一个预定场景 |
| 记录完整 | 7/8 | 只扣除 None |
| 单次工具选对 | 2/3 | 预期一次且实际恰好一次的 A1、B2、C3 中，A1 和 C3 选对 |
| 工具正确后参数也对 | 1/2 | A1 通过，C3 失败 |

另有一次禁止调用提议。建议先暂停候选版本，查明原因再比较平均分。若记录缺失，先补齐采集，不能凭缺口宣称新版本更优。后续可按场景记录耗时、人工介入数和最终处理结果。

## 9. 成本与限制

本次模型与工具请求均为零，仍需人工维护标签和排查错例。实际试验可按“样本数 × 重复次数 × 每次平均调用成本”估计调用预算，单价与耗时未测。固定样本只检验判分逻辑，八条记录不能覆盖真实流量。

## 10. 常见问题与回滚

若候选用整数、标签用字符串，先确认接口契约，保留前导零。真实日志接入前须校验结构，损坏或超时记录标为缺失并保留原因。用场景号、版本和运行轮次识别重复采集，不能把同一轮的重复调用合并。升级失败时保留旧提示词、工具定义和标签版本，恢复上一组配置并重跑。本文无外部写入需要撤销。

## 11. 扩展方向

下一轮可先补同名商品、缺地区和需要澄清的样例。多条有效路径并存时，按业务允许的等价结果另设标签，随后把未参与调试的保留集交给独立人员复验。

## 12. 来源和更新记录

- [S01] OpenAI · [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)。工具选择、参数精确度、边界用例与多次工具调用。
- [S02] OpenAI · [Function calling](https://developers.openai.com/api/docs/guides/function-calling)。开发者定义函数的调用提议与应用侧执行分离。

2026-12-16 初稿。以上来源于当日核查。AI 辅助研究、撰稿并实测原创判分脚本。接口或允许列表变化时复核。

---

本文的原创代码示例随文采用 [CC BY 4.0](../../../LICENSE)。第三方材料按各自的许可使用。

[返回分类](../README.md) · [全部文章](../../../indexes/ALL_ARTICLES.md) · [手册首页](../../../README.md)
