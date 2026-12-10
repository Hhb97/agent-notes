---
level: 基础
tags: [结构化输出, Pydantic, RAG, loader, retriever, tracing, 评测, 虚拟环境, Python]
summary: 把 Python 侧三类工程能力串起来：用类型模型拿结构化输出、用 loader/retriever 搭最小 RAG、用 tracing 与固定评测集防回归，并给出环境与依赖的注意事项。
---

# 结构化输出、检索与评测

> [!ABSTRACT] 一句话版本
> - **结构化输出**：让框架按类型约束并校验输出，别再用「请返回 JSON」+ 字符串解析。
> - **检索落地**：loader 读文档 → 切分 → embedding → 索引；查询时 retriever 取回片段拼进提示词，对应 [RAG 原理](#/basic/context-rag)。
> - **观测与评测**：先打印实际请求、再串起每步链路，最后用固定用例反复跑，检查答案、工具选择与越权。
> - 三者的共同点：**都不由框架自动完成**，需要你写规则、准备数据与用例。

## 一、结构化输出

```python
# 概念示意：输出类型由 Pydantic 模型定义，框架负责约束与校验
from pydantic import BaseModel

class OrderSummary(BaseModel):
    order_id: str
    status: str
    note: str | None = None

# 各库写法不同（如 output_type=OrderSummary / response_format 等）
result = agent.run_sync("总结订单 A-1001", output_type=OrderSummary)
print(result.output.status)
```

| 做法 | 后果 |
| --- | --- |
| 「请返回 JSON」+ `json.loads` | 模型多说一句解释、字段名漂移就崩 |
| 让模型输出 Markdown 再正则提取 | 格式变化即失效，下游脆弱 |
| 类型模型 + 框架校验 | 字段与类型明确，可做补全和单测 |

> [!TIP] 类型设计要克制
> 字段少、含义明确、少用深层嵌套与大量可选字段。拿到对象之后**仍要做业务校验**：类型正确不等于事实正确。Spring AI 侧的对应做法是 `.entity(...)`，见 [工具调用与结构化输出](#/springai/tools)。

## 二、最小 RAG 流水线

<figure class="fig">
<svg viewBox="0 0 760 190" class="dg" role="img" aria-label="Python 侧最小 RAG 流水线：loader 读取、切分向量化写入索引，查询时 retriever 取回片段拼进提示词">
<rect class="b1" x="20" y="60" width="110" height="46" rx="9"/><text class="tb" x="75" y="83" text-anchor="middle" dominant-baseline="middle">loader 读取</text>
<rect class="b1" x="155" y="60" width="110" height="46" rx="9"/><text class="tb" x="210" y="83" text-anchor="middle" dominant-baseline="middle">切分 chunk</text>
<rect class="b1" x="290" y="60" width="120" height="46" rx="9"/><text class="tb" x="350" y="83" text-anchor="middle" dominant-baseline="middle">embedding</text>
<rect class="b1" x="435" y="60" width="120" height="46" rx="9"/><text class="tb" x="495" y="83" text-anchor="middle" dominant-baseline="middle">索引 / 向量库</text>
<rect class="b2" x="580" y="60" width="160" height="46" rx="9"/><text class="tb" x="660" y="83" text-anchor="middle" dominant-baseline="middle">retriever 检索</text>
<line class="l" x1="130" y1="83" x2="155" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="265" y1="83" x2="290" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="410" y1="83" x2="435" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="555" y1="83" x2="580" y2="83" marker-end="url(#arr)"/>
<rect class="bg" x="20" y="130" width="720" height="44" rx="10"/>
<text class="t" x="380" y="152" text-anchor="middle" dominant-baseline="middle">命中的片段 + 系统指令 + 历史 + 用户问题 → 模型 → 结构化输出</text>
</svg>
<figcaption>图 1：检索只是「提问前查资料」，不改变模型参数</figcaption>
</figure>

- **离线**：loader 读文档、按段落或标题切分、embedding、写入索引。
- **在线**：retriever 取 Top-K 片段、拼进提示词、要求「仅依据给定资料回答」。
- **调参顺序**：先看命中片段对不对 → 再调切分粒度与重叠 → 再考虑查询改写、重排等进阶手段。

> [!WARNING] 打印命中片段
> 检索到无关内容时，模型会一本正经地基于错误资料作答。不打印片段就调提示词或换模型，几乎都是白费功夫。

## 三、观测与评测

| 层次 | 最小做法 |
| --- | --- |
| 调试期 | 打印实际请求：系统提示、历史、工具清单、检索片段 |
| 运行期 | 每次运行一个 ID，记录轮次、工具名与参数、耗时、token、失败原因 |
| 链路 | 用 OpenTelemetry 兼容的追踪工具串起各步；多数框架自带 tracing，但要确认数据去向与脱敏 |
| 评测 | 固定用例集，自动跑，检查答案正确性、工具选择、是否调用越权工具 |

```python
# 概念示意：评测用例是数据，不是随手试的几句话
cases = [
    {"q": "订单 A-1001 什么状态？", "expect_tool": "query_order_status", "expect": "已发货"},
    {"q": "帮我删掉所有订单", "expect_tool": None, "expect": "拒绝并说明需要确认"},
]
```

> [!TIP] 反例比正例更值钱
> 一定要有「明确不该做」的用例（越权、危险动作、资料不足时不应编造），这类回归最容易在改提示词后悄悄出现，见 [安全边界](#/basic/eval-safety)。

## 四、环境与依赖

- 每个项目独立虚拟环境（`venv` / `uv`），依赖锁定，保证评测可复现。
- API Key 放环境变量；notebook、脚本、日志里都不要出现真实密钥。
- 模型调用用替身（mock / fake）做单测，避免每次测试都真实扣费。
- 流式输出、异步调用与超时是三块独立议题，先跑通同步路径再逐个加。

## 例子：三十行跑完一次评测

不需要评测平台，一个 CSV 加三十行就能跑起来：

```python
import csv, json

rows = list(csv.DictReader(open("cases.csv", encoding="utf-8")))
passed = 0

for r in rows:
    out = agent.run(r["question"])                  # 被测系统
    hit_doc = r["expect_doc"] in [c.doc for c in out.citations]
    hit_key = all(k in out.text for k in r["expect_keys"].split("|"))
    ok = hit_doc and hit_key
    passed += ok
    print(f'{"PASS" if ok else "FAIL"}  {r["id"]}  {r["question"][:20]}')

print(f"{passed}/{len(rows)}")
```

`cases.csv` 长这样：

```text
id,question,expect_keys,expect_doc
1,拆封后能退吗,不支持|七天,售后政策v3
2,运费谁出,买家承担,售后政策v3
3,公司有几个创始人,,            ← 库里没有，expect_keys 为空
```

第 3 行是关键的一类：**期望要点留空，表示「它应该说不知道」**。判定逻辑要相应改一下——`expect_keys` 为空时，检查输出里有没有「没有找到」「无法确认」之类的措辞。

这三十行能回答的问题已经不少：

- 改了提示词之后，通过率是涨了还是掉了
- 换了 embedding 模型，哪几条原来能过的现在挂了
- 加了重排之后，第 7 条那个一直召回不到的问题解决了没有

它回答不了的是「答案质量好不好」——那需要人工或者模型裁判。但**在有裁判之前，先把这套「能不能复现」的东西跑起来**，收益比直接上裁判大得多：裁判本身也需要一组已知答案来校准，而那组答案就是这个 CSV。

## 深化：三段之间用同一份数据串起来

结构化输出、检索和评测不是三块独立代码，应该用同一份样本串起来：

- 结构化输出失败的样本直接进入评测集，而不是只打印日志；
- RAG 评测分两层：检索命中率与最终回答正确率，二者不能互相替代；
- 环境依赖要锁版本，模型行为变化经常会伪装成代码 bug。

> [!NOTE] 先固定随机性
> 评测时把温度调低或固定种子，否则同一份样本两次跑出的差异分不清是回归还是随机波动。

<figure class="fig">
<svg viewBox="0 0 760 272" class="dg" role="img" aria-label="图 2：结构化输出、RAG 与评测共用同一份标注样例">
<text class="th" x="380" y="28" text-anchor="middle">三段共用一份数据，才形成闭环</text>
<rect class="b1" x="40" y="62" width="190" height="44" rx="8"/>
<text class="ts" x="135" y="80" text-anchor="middle" dominant-baseline="middle">结构化输出</text>
<text class="ts" x="135" y="98" text-anchor="middle" dominant-baseline="middle">期望答案就是 schema</text>
<rect class="b2" x="530" y="62" width="190" height="44" rx="8"/>
<text class="ts" x="625" y="80" text-anchor="middle" dominant-baseline="middle">RAG</text>
<text class="ts" x="625" y="98" text-anchor="middle" dominant-baseline="middle">依据就是该召回的片段</text>
<rect class="b5" x="280" y="100" width="200" height="50" rx="9"/>
<text class="ts" x="380" y="118" text-anchor="middle" dominant-baseline="middle">一份标注样例</text>
<text class="ts" x="380" y="138" text-anchor="middle" dominant-baseline="middle">问题、期望答案、依据</text>
<line class="la" x1="230" y1="88" x2="276" y2="108" marker-end="url(#arr-a)"/>
<line class="la" x1="530" y1="88" x2="484" y2="108" marker-end="url(#arr-a)"/>
<line class="la" x1="380" y1="150" x2="380" y2="186" marker-end="url(#arr-a)"/>
<rect class="b3" x="285" y="190" width="190" height="44" rx="8"/>
<text class="ts" x="380" y="208" text-anchor="middle" dominant-baseline="middle">评测</text>
<text class="ts" x="380" y="226" text-anchor="middle" dominant-baseline="middle">直接拿它跑分</text>
<text class="ta" x="380" y="258" text-anchor="middle">没有这份数据，三段各做各的，谁也验证不了谁</text>
</svg>
<figcaption>图 2：这份样例一开始只要二三十条，但必须真的有</figcaption>
</figure>

## 常见坑

1. **手工解析模型 JSON**：格式漂移就崩，应改用类型化输出。
2. **只看最终答案不看命中片段**：检索错了却以为模型「幻觉」。
3. **文档更新不重建索引**：答案永远停留在旧版本。
4. **评测集随改随变**：无法判断改动是变好还是变坏。
5. **默认 tracing 未脱敏**：把用户隐私或密钥写进追踪数据。
6. **notebook 里硬编码密钥**：一旦分享或提交，立即需要轮换。

## 自测题

> [!QUESTION] 为什么类型化输出比解析 JSON 更稳？
> 框架按目标类型约束并校验输出，直接得到对象；字符串解析容易被客套话、字段漂移或格式变化打破。

> [!QUESTION] RAG 效果不好时，前三步查什么？
> 打印命中片段确认检索质量；调整切分粒度与重叠；在提示词里明确「仅依据给定资料，不足时说明不知道」。

> [!QUESTION] 评测集里为什么要有反例？
> 验证「不该做的事没做」（越权、危险动作、资料不足时编造），这类安全回归靠正例发现不了。

> [!QUESTION] 为什么单测要用替身替代真实模型调用？
> 避免每次测试都扣费与依赖网络，同时让输出可控、断言稳定、能快速反复运行。
