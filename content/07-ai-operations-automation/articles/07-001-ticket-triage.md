---
article_id: "07-001"
title: "客服工单自动分流怎么试？先让 AI 排队，客服保留派单权"
title_en: "Testing AI Ticket Routing with Human Dispatch"
category: ai-operations-automation
subcategory: customer-support
tags: [客服, 工单分流, Zendesk, 幂等, 人工复核]
article_type: practical_operations
created_at: "2026-12-16"
updated_at: "2026-12-16"
verified_at: "2026-12-16"
next_review_at: "2027-03-16"
status: published
reviewed_by: "B01-cases"
review_score: 92
veto: false
approval_ref: "B01-07-001"
change_summary: "用七组输入测试分流建议，并设计漏单核对和回退流程。"
evidence_level: E
language: zh-CN
summary: "用只读工单和内部建议队列试验 AI 分流。处理重复通知、工单更新和漏单，比较模型与表单规则的净收益。"
evidence_notes: "仅在本地验证七组合成分流条件。模型效果、接口行为与节省工时均未实测。"
sources:
  - source_id: S01
    title: Creating and monitoring webhooks
    url: https://developer.zendesk.com/documentation/webhooks/creating-and-monitoring-webhooks/
    publisher: Zendesk
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "工单触发通知的连接方式、重复或漏投及重试"
    evidence_level: A
  - source_id: S02
    title: Tickets
    url: https://developer.zendesk.com/api-reference/ticketing/tickets/tickets/
    publisher: Zendesk
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "工单字段、工单分组、描述和更新时间戳"
    evidence_level: A
  - source_id: S03
    title: Verifying webhook authenticity
    url: https://developer.zendesk.com/documentation/webhooks/verifying/
    publisher: Zendesk
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "通知签名和签名时间戳的验证"
    evidence_level: A
---

# 客服工单自动分流怎么试？先让 AI 排队，客服保留派单权

> “导出按钮被侧栏挡住了。”客户在表单里选了“导出”，真正需要看的也许是界面组。这类分歧适合交给 AI 找出来。先测它能否减少误派，再决定是否值得增加一个服务。

[流程](#3-当前流程与目标流程) · [分流规则](#6-自动化步骤) · [故障演练](#8-异常与恢复) · [收益测算](#9-效果评估)

## 1. 业务背景与现状

设想一个支持数据导出和界面显示两类问题的小团队。值班客服逐单阅读，在原系统分配给组，接错单的组再转交。队列里最容易被忽略的损失是二次阅读、等待和重复解释。先从工单历史中抽取改派记录，区分首派错误、正常协作和客户追加问题。

## 2. 自动化目标和边界

仅为新单生成内部建议。客服仍逐单核对，在原系统派单、回复和结单。退款、账户权限、隐私、混合诉求、无法脱敏或风险不明的工单直接走人工。发现漏单未接管、越权写入、敏感信息外发或高风险漏判，立即停用建议，继续原队列值班。

## 3. 当前流程与目标流程

- 当前流程为新单进入总队列，客服阅读、选择组、派单，错误时再改派。
- 试验流程保留总队列。旁路接收新单通知，只读查看允许处理的字段，分别取得表单类别和 AI 判断。两者一致才在内部按组排列建议，有冲突就交值班员。无论有无建议，原队列都按时限巡查。

**先做盲测。** 第一轮隐藏建议，让客服照常处理。另一名同事在看不到推荐结果时依据完整记录标注首派目标，分歧由主管裁定。对比同一批工单的纯表单规则与增加模型后的结果。

## 4. 工具和组件

| 组件 | 用途与权限 | 依据 |
|---|---|---|
| Zendesk Support 触发器与 Webhook | 新单通知只发送工单号，配置由管理员复核 | [S01] |
| Tickets API v2 读取器 | 独立只读身份，限定获准范围，读取新单快照 | [S02] |
| 内部分流服务 | 校验通知、保管去重记录，写内部建议，不能写客服系统 | 本文设计、签名见 [S03] |
| 经批准的本地分类模型 | 只读脱敏文本，无工具权限，记录模型版本 | 选型和实测待完成 |

## 5. 输入、输出和数据结构

Zendesk 的 `description` 对应首条评论，主题可能为空。用 `id`、`generated_timestamp`、`status`、`group_id`、`assignee_id` 核对状态。[S02] 仅处理指定表单的新建、未指派、未被后续修改的工单。用创建记录核对版本，无法证明仍是首版就交人工。时间戳不单独充当唯一键。

内部字段 `kind` 由表单选项映射。风险检查仅在允许处理且完成脱敏后给出 `risk=false`。分类器独立阅读脱敏描述，不向它展示表单答案。限定输出 `export`、`layout`、`other` 三者之一，混合或不清楚时选最后一项。无效结构直接转人工。

## 6. 自动化步骤

1. **收单。** 通过 HTTPS 接收通知。依据签名时间戳和原始请求体验证签名 [S03]，并检查允许的时间偏差。验证通过后，以租户、工单号和固定动作“首次分流”组合成唯一键，原子登记待处理任务。持久化成功才确认接收，已登记的通知不新建任务。
2. **分组。** 工作进程领取任务，设置处理期限。先核对首版和风险，再运行分类器。下面的纯函数只判断建议队列，输入为已经校验的值。
3. **交接。** 按同一唯一键保存一条建议及对应版本，记录规则版本和过期时间。客服采纳前重读原单，字段变化、版本不明或他人已接手就撤销建议。最终派单留在原系统。

```python
def decide(kind, risk, label):
    if risk is not False:
        return "manual"
    if kind == "export" and label == "export":
        return "data"
    if kind == "layout" and label == "layout":
        return "display"
    return "manual"

checks = [
    ("export", False, "export", "data"),
    ("layout", False, "layout", "display"),
    ("export", False, "layout", "manual"),
    ("layout", True, "layout", "manual"),
    ("export", None, "export", "manual"),
    ("layout", False, "other", "manual"),
    (None, False, None, "manual"),
]
for *args, expected in checks:
    assert decide(*args) == expected
print(len(checks), "passed")
```

**实测范围**　在 Linux 容器 Python 3.11.2 默认模式下运行，输出 `7 passed`。输入是人工构造的标签，覆盖两种正常分组、标签冲突、风险命中或未知、其他类别及缺值。没有调用模型或 Zendesk，不能据此估计分类准确率。

## 7. 权限和安全

在授权环境里把签名密钥与读取凭据分开管理。风险筛查前不把原文交给模型，附件和链接一律不打开。工单文字只作分类输入。普通日志只留随机追踪号、耗时、版本、状态和原因码，映射关系限值班人员查询。试验前明确保留期限和清理责任。无法限定访问范围时只用合成数据。

## 8. 异常与恢复

Zendesk 说明通知有重复或漏投的可能。[S01] 因此核对分母要从原系统取。下表是上线前的演练要求，尚未执行。

| 注入条件 | 预期行为 | 值班动作 |
|---|---|---|
| 同一新单并发通知两次 | 单一任务、至多一条建议 | 核查唯一键 |
| 错误签名或读取权限不足 | 拒收或停止读取，记录原因 | 查授权，原队列接管 |
| 缺创建记录、模型超时 | 直接转人工，迟到结果丢弃 | 依时限处理 |
| 保存结果超时或进程停顿 | 先查唯一键，已完成则复用，过期任务转人工 | 未知状态禁止重放 |
| 漏掉一条通知 | 定期用原系统新单清单对账 | 缺失项人工补接 |
| 客户追问或客服抢先接手 | 原建议失效 | 重看当前上下文 |

建议对账间隔小于最短响应时限的一半。只读请求若短暂失败，可在期限内退避重试一次，仍失败交人工。到期任务由值班进程回收，保存结果时要求任务仍在本人领取的有效期内。

## 9. 效果评估

按同一渠道、语言和班次对比人工期与建议期。每周用原系统新单数核对覆盖率，用主管裁定的首次误派数除以全部试验新单数，同时单列建议数、建议中错误数、人工兜底数、等待时间第 95 百分位与超时数。另计抽检、重派、维护总工时和推理费用。两期实值均未知。

假设每周 300 单，每单核对比原来少用 12 秒，可少用 60 分钟。若维护和额外改派各占 40 与 25 分钟，每周反而多用 5 分钟，尚未计推理费用。这里的核对时间不含改派。若单用表单就能取得同等质量且更省时，停掉模型。

## 10. 部署、维护和回滚

先在隔离环境用合成工单演练，再经授权进入只读盲测。确认无漏接、故障全部可回退后，才由主管批准在一个班次显示建议。值班员监控积压和未匹配数量。触发停止条件时隐藏建议、暂停消费、逐单交接未结事项。更换模型或修改表单后重跑盲测。

## 11. 适用条件与局限

适合组别稳定、能回查创建记录并有人值班的团队。两个判断可能犯同一个错，因此即使一致也要复核。若每天只有少量咨询，先改表单描述和样例，可能就足够了。

## 12. 来源与更新记录

- [S01] Zendesk，[Creating and monitoring webhooks](https://developer.zendesk.com/documentation/webhooks/creating-and-monitoring-webhooks/)，连接、监控与重试章节。
- [S02] Zendesk，[Tickets](https://developer.zendesk.com/api-reference/ticketing/tickets/tickets/)，分组、首条评论、主题和字段表。
- [S03] Zendesk，[Verifying webhook authenticity](https://developer.zendesk.com/documentation/webhooks/verifying/)，签名验证章节。

2026-12-16 初稿，核对英文开发文档并测试分流判定。AI 辅助设计示例、执行测试与整理文稿。接口或授权条件变化时提前复核。

---

本文的原创代码示例随文采用 [CC BY 4.0](../../../LICENSE)。第三方材料按各自的许可使用。

[返回分类](../README.md) · [全部文章](../../../indexes/ALL_ARTICLES.md) · [手册首页](../../../README.md)
