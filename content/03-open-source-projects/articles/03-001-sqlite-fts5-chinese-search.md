---
article_id: 03-001
title: "中文 FAQ 搜不到“退款”，换 SQLite FTS5 分词器有用吗？"
title_en: "Why SQLite FTS5 Misses Short Chinese Search Terms"
category: open-source-projects
subcategory: data-and-rag
tags: [SQLite, FTS5, 中文检索]
article_type: open_source_review
created_at: "2026-12-16"
updated_at: "2026-12-16"
verified_at: "2026-12-16"
next_review_at: "2027-01-16"
status: published
reviewed_by: "B01-workflow"
review_score: 93
veto: false
approval_ref: "B01-03-001"
change_summary: "在同一批中文标题上比较 unicode61 和 trigram 的漏检情况。"
evidence_level: D
sources:
  - source_id: S01
    title: "SQLite FTS5 Extension"
    url: https://sqlite.org/fts5.html
    publisher: SQLite
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "§4.3.1、§4.3.3、§4.3.4 的默认词元、英语词干、三元组及短串限制"
    evidence_level: A
  - source_id: S02
    title: "SQLite: Top-level Files of trunk"
    url: https://sqlite.org/src/dir?ci=trunk
    publisher: SQLite
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "Fossil 主干、LICENSE.md、C 源码布局及 Git 镜像身份"
    evidence_level: A
  - source_id: S03
    title: "Release History Of SQLite"
    url: https://sqlite.org/changes.html
    publisher: SQLite
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "2026-12-07 的 3.55.0 发布条目"
    evidence_level: A
  - source_id: S04
    title: "SQLite: Timeline"
    url: https://sqlite.org/src/timeline
    publisher: SQLite
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "2026-12-15 16:02 主干提交 c4b3ee0d69，FTS5 游标处理"
    evidence_level: A
  - source_id: S05
    title: "SQLite 3.40.1 LICENSE.md"
    url: https://raw.githubusercontent.com/sqlite/sqlite/version-3.40.1/LICENSE.md
    publisher: SQLite
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "测试对应上游标签的弃权声明"
    evidence_level: A
  - source_id: S06
    title: "License Information"
    url: https://raw.githubusercontent.com/sqlite/sqlite/master/LICENSE.md
    publisher: SQLite
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "镜像 master 的 ext 目录范围与构建代码例外"
    evidence_level: A
  - source_id: S07
    title: "SQLite Copyright"
    url: https://sqlite.org/copyright.html
    publisher: SQLite
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "交付库的公共领域声明与司法辖区限制"
    evidence_level: A
  - source_id: S08
    title: "sqlite3 — DB-API 2.0 interface for SQLite databases"
    url: https://docs.python.org/3.11/library/sqlite3.html
    publisher: Python Software Foundation
    source_type: official_primary
    accessed_at: "2026-12-16"
    supports: "sqlite3.connect 的 :memory: 设置和占位符用法"
    evidence_level: A
---

# 中文 FAQ 搜不到“退款”，换 SQLite FTS5 分词器有用吗？

> 本地实测中，改用 trigram 后能从连续中文里找到“退款流程”，却连单独写出的“退款”也找不到。选型前，建议把两字词、长子串和同义改写分开测试。
>
> 2026-12-16 核查。部分实测，SQLite 3.40.1，未对比吞吐。

**目录**　[项目](#1-项目概览) · [复现](#5-安装与部署) · [授权](#7-license-与商业使用条件) · [试用决策](#10-适用建议) · [来源](#12-来源与更新记录)

## 1. 项目概览

| 项目 | 核查结果 |
|---|---|
| 项目与维护者 | SQLite 项目的 FTS5 全文检索模块，由 SQLite 开发团队维护，核心用 C 编写 [S01] [S02] [S07] |
| 正式仓库与文档 | [Fossil 主干](https://sqlite.org/src/dir?ci=trunk) · [FTS5 手册](https://sqlite.org/fts5.html)。GitHub 上是镜像 [S02] |
| 可见发布记录 | 核查时官方历史首项为 3.55.0，2026-12-07 发布，本文未运行该版 [S03] |
| 授权 | 上游将 SQLite 交付库置于公共领域，部分构建文件有例外 [S06] [S07] |

## 2. 项目解决的问题

假设你在做一个商家的离线帮助中心。用户输入“退款”，标准标题是“跨境退款流程说明”。如果检索阶段一条也找不到，后面的回答模型就没有这篇材料可用。先检查候选文档里有没有正确标题，才能决定预算花在切词、补别名还是调整回答上。

## 3. 核心功能

| 机制 | 为什么会影响结果 | 验证 |
|---|---|---|
| 默认 unicode61 | 相邻的字母类字符可以连成一个词元，连续汉字未必在词义边界断开 | [S01]，§5 已测 |
| trigram | 按连续三个字符构建词元，能匹配较长子串，少于三个字符的全文查询没有命中 | [S01]，§5 已测 |
| Porter | 按英语词干处理词形，官方把设计范围限定在英语 | [S01]，未测 |

## 4. 技术架构与依赖

应用把标题写入 FTS5 虚拟表，在进程内用 MATCH 查询。实验只依赖 Python 标准库 sqlite3 及带 FTS5 和 trigram 支持的 SQLite。连接使用 `:memory:` [S08]，不需账号、联网、显卡或持久化文件。全文表包含可检索内容，生产中仍需规划原文、索引、更新和删除的同步。

## 5. 安装与部署

### 5.1 前置条件

实测环境为 Linux aarch64、Python 3.11.2、运行库 SQLite 3.40.1。请用目标产品实际打包的 Python 重跑，系统命令行工具可能使用另一份库。

### 5.2 安装步骤

本次使用已有运行环境，无安装步骤。将下段保存为 `faq_probe.py`，执行 `python3 faq_probe.py`。出现模块或分词器不可用时，记录第一行版本并停止，请维护者核查构建选项。不要凭版本号假定功能存在。

```python
import sqlite3

db = sqlite3.connect(":memory:")
print(sqlite3.sqlite_version)
docs = ["跨境退款流程说明", "退款 流程", "换货流程说明", "跨境退货流程"]
for mode in ("unicode61", "trigram"):
    db.execute(f"CREATE VIRTUAL TABLE faq USING fts5(body, tokenize='{mode}')")
    db.executemany("INSERT INTO faq VALUES (?)", [(s,) for s in docs])
    for q in ("退款", "退款流程", "退钱", "跨境退款流程说明"):
        sql = "SELECT rowid FROM faq WHERE faq MATCH ? ORDER BY rowid"
        print(mode, q, [i for i, in db.execute(sql, (q,))])
    db.execute("DROP TABLE faq")
db.close()
```

### 5.3 运行与验证

下表是本次返回的文档序号，按插入顺序从 1 编起。空集表示没有返回行。

| 查询 | unicode61 | trigram |
|---|---|---|
| 退款 | 2 | 空集 |
| 退款流程 | 空集 | 1 |
| 退钱 | 空集 | 空集 |
| 跨境退款流程说明 | 1 | 1 |

第 2 行文档特意加了空格，它让默认分词器识别出“退款”，同时打断了连续的“退款流程”。第 4 行文档含“退货”，业务上可能与退款相关，是否应该返回要让客服标注。以上结果仅限 MATCH，不能外推到 LIKE 或其他查询语法。

## 6. 项目维护状态

2026-12-16 查阅上游动态记录，看到 12 月 15 日主干提交 `c4b3ee0d69` 涉及 FTS5 游标处理 [S04]，时间晚于上述发布条目。不能认定 3.55.0 已包含它。未核实全部未结问题、镜像归档状态和 PR 数量，现有记录仅表明近期有维护活动。

## 7. License 与商业使用条件

| 对象 | 核查边界 |
|---|---|
| SQLite 代码 | 3.40.1 上游标签有 LICENSE.md 弃权声明 [S05]。镜像 master 的说明列出 ext 扩展源码 [S06]。上游声明支持复制、修改和再分发交付库，包括商业场景 [S07] |
| 构建与分发 | 上述声明未对交付库列出署名或相同方式共享条件。部分构建代码另有许可，Python、发行包补丁和专利范围未逐项审计。需按实际分发清单和当地规则另核 |
| 内容 | 四条合成标题不涉及外部模型、数据集或素材。客户文档的索引与展示需独立授权 |

如目标地区对公共领域认定有限制，请先核实 [S07]。不能据此认定整个应用可自由商用。

## 8. 安全、隐私和成本

示例中表名固定，分词器来自固定列表，查询值参数化。MATCH 仍会解释全文表达式 [S01]，对外接口需区分字面搜索和高级语法，限制输入长度并处理语法错误。试点限定一份获准语料，各客户分开检索。记录索引字节数、重建时间和查询延迟，四条样例不足以估算生产成本。

## 9. 优势与局限

在同一进程就能做对照实验，替换配置后失败原因也能定位。但两种配置都没把“退钱”映射到“退款”。这组数据没有验证语义匹配、相关度排序或大规模并发。

## 10. 适用建议

1. 从获准的历史查询里按两字词、长子串、同义表达分组。让业务人员预先标注每条查询可接受的文档编号和必须为空的反例。
2. 固定文档与排序条件，分别计算各组有答案查询中前三条至少包含一个正确编号的比例。无答案组单独记误返回数，避免靠多返回刷高命中。
3. 若两字词是必达项，先试受控别名表做精确匹配。长子串可试 trigram。同义改写集中在少量术语时先补词表。仍大量漏检再比较语义检索，另核运行成本和数据权限。

## 11. 最终评价

建议小团队将 FTS5 用作本地字面检索基线。保留现有入口并行试跑，关键查询退步就切回原路径。仅凭长词命中的改善，不建议把所有请求切到 trigram。

## 12. 来源与更新记录

- [S01] SQLite · [SQLite FTS5 Extension](https://sqlite.org/fts5.html)。§4.3.1、§4.3.3、§4.3.4 的默认词元、英语词干、三元组及短串限制。
- [S02] SQLite · [SQLite: Top-level Files of trunk](https://sqlite.org/src/dir?ci=trunk)。Fossil 主干、LICENSE.md、C 源码布局及 Git 镜像身份。
- [S03] SQLite · [Release History Of SQLite](https://sqlite.org/changes.html)。2026-12-07 的 3.55.0 发布条目。
- [S04] SQLite · [SQLite: Timeline](https://sqlite.org/src/timeline)。2026-12-15 16:02 主干提交 c4b3ee0d69，FTS5 游标处理。
- [S05] SQLite · [SQLite 3.40.1 LICENSE.md](https://raw.githubusercontent.com/sqlite/sqlite/version-3.40.1/LICENSE.md)。测试对应上游标签的弃权声明。
- [S06] SQLite · [License Information](https://raw.githubusercontent.com/sqlite/sqlite/master/LICENSE.md)。镜像 master 的 ext 目录范围与构建代码例外。
- [S07] SQLite · [SQLite Copyright](https://sqlite.org/copyright.html)。交付库的公共领域声明与司法辖区限制。
- [S08] Python Software Foundation · [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3.11/library/sqlite3.html)。sqlite3.connect 的 :memory: 设置和占位符用法。

2026-12-16 初稿。以上来源于当日核查。AI 辅助研究、撰稿和执行原创示例。版本、许可或分词器变化时重新核查。

---

本文的原创代码示例随文采用 [CC BY 4.0](../../../LICENSE)。第三方材料按各自的许可使用。

[返回分类](../README.md) · [全部文章](../../../indexes/ALL_ARTICLES.md) · [手册首页](../../../README.md)
