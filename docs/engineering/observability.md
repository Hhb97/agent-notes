---
level: 进阶
tags: [可观测性, trace, span, 指标, 日志, 成本归因, 脱敏, OpenTelemetry]
summary: 把日志、指标、链路三支柱落到 Agent 场景：以 run_id 串起一次任务的 span 树，列出必须埋点的字段与关键指标，并说明成本归因与脱敏要求。
---

# 可观测性：链路、指标与成本归因

> [!ABSTRACT] 一句话版本
> - Agent 的一次任务跨多轮模型调用、多个工具、多次检索，排障的前提是**用同一个 run_id 把所有步骤串成一条链**。
> - 日志记「发生了什么」，指标看「整体是否健康」，链路（trace / span）回答「耗时花在哪一步、哪一步开始跑偏」。
> - 必须埋点的字段：轮次、模型档位、工具名与参数摘要、检索命中 ID、token 与耗时、错误类型、审批结果。
> - **成本要能归因**到业务 / 用户 / 模型档位；同时所有埋点都要脱敏，不能把提示词原文和密钥写进去。

## 一、一次 run 的 span 树

<figure class="fig">
<svg viewBox="0 0 760 235" class="dg" role="img" aria-label="一次 Agent 运行的 span 树：run 下分为上下文装配、模型调用、工具执行、检索、输出校验等子 span">
<rect class="b1" x="20" y="20" width="720" height="40" rx="9"/>
<text class="tb" x="380" y="40" text-anchor="middle" dominant-baseline="middle">run_id = run-1024（用户 / 租户 / 任务类型 / 总预算 / 最终结果）</text>
<rect class="b2" x="20" y="76" width="130" height="46" rx="8"/><text class="ts" x="85" y="99" text-anchor="middle" dominant-baseline="middle">step 1 · 装配</text>
<rect class="b3" x="164" y="76" width="130" height="46" rx="8"/><text class="ts" x="229" y="99" text-anchor="middle" dominant-baseline="middle">step 1 · 模型</text>
<rect class="b4" x="308" y="76" width="130" height="46" rx="8"/><text class="ts" x="373" y="99" text-anchor="middle" dominant-baseline="middle">step 1 · 工具</text>
<rect class="b2" x="452" y="76" width="130" height="46" rx="8"/><text class="ts" x="517" y="99" text-anchor="middle" dominant-baseline="middle">step 2 · 模型</text>
<rect class="b5" x="596" y="76" width="144" height="46" rx="8"/><text class="ts" x="668" y="99" text-anchor="middle" dominant-baseline="middle">输出校验 / 返回</text>
<line class="l" x1="150" y1="99" x2="164" y2="99" marker-end="url(#arr)"/>
<line class="l" x1="294" y1="99" x2="308" y2="99" marker-end="url(#arr)"/>
<line class="l" x1="438" y1="99" x2="452" y2="99" marker-end="url(#arr)"/>
<line class="l" x1="582" y1="99" x2="596" y2="99" marker-end="url(#arr)"/>
<rect class="bg" x="20" y="142" width="720" height="70" rx="10"/>
<text class="t" x="380" y="162" text-anchor="middle" dominant-baseline="middle">每个 span：开始/结束时间 · 输入摘要 · 输出摘要 · token · 状态 · 错误类型</text>
<text class="ts" x="380" y="186" text-anchor="middle">检索 span 额外记命中 chunk_id 与分数；工具 span 额外记工具名与参数摘要</text>
<text class="ts" x="380" y="204" text-anchor="middle">所有 span 共享 run_id，可回放整次任务</text>
</svg>
<figcaption>图 1：span 树让「哪一步开始跑偏」变成可查询的问题</figcaption>
</figure>

## 二、三支柱在 Agent 里的具体化

| 支柱 | 记什么 | 回答问题 |
| --- | --- | --- |
| **日志** | 结构化事件：每轮模型输出摘要、工具调用与结果、检索命中、审批结果 | 「这次到底发生了什么」 |
| **指标** | 成功率、轮次分布、P95 延迟、token、工具失败率、预算熔断次数 | 「整体健康吗、有没有趋势变化」 |
| **链路** | run → step → model / tool / retrieval / validation 的 span 树 | 「慢在哪、错在哪一步」 |

**OpenTelemetry 是通用底座**：多数框架自带 tracing 或可导出 OTel；接入统一后端后，模型、工具、检索能画在同一条链上，见 [生产级 Agent 架构全景](#/deep/agent-architecture)。

> [!TIP] 学习期的最小可用观测
> 不必一上来搭平台。先做两件事：① 打印实际发出的请求；② 给每次运行一个 ID，按顺序记录每轮的工具名、结果摘要与耗时。已经能解决大部分调试问题，见 [本地开发与调试](#/engineering/local-dev-debug)。

## 三、必须埋点的字段

| 类别 | 字段 |
| --- | --- |
| 身份与归因 | run_id、user_id（脱敏）、tenant_id、业务线、任务类型 |
| 模型 | 模型档位、提示词版本、温度等参数、输入/输出 token、耗时、是否流式 |
| 工具 | 工具名、参数摘要、执行状态、耗时、是否重试、是否幂等命中 |
| 检索 | 查询改写结果、命中 chunk_id 与分数、Top-K、是否触发权限过滤 |
| 流程 | 轮次、是否触发停止条件 / 预算上限、审批结果与等待时长 |
| 结果 | 结构化输出是否校验通过、是否拒答、最终状态 |
| 错误 | 错误类型（可恢复 / 不可恢复 / 安全拦截）、降级路径 |

## 例子：一次 run 的 span 树，带上耗时和 token

```text
run  order-assistant                     4.2s   12000 token   0.031 元
├─ advisor.memory                        0.01s
├─ advisor.rag                           0.68s
│  ├─ embed(query)                       0.09s      35 token
│  └─ vectorstore.search  topK=5         0.58s                  ← 慢
├─ llm.call #1                           1.30s    7800 token
├─ tool.queryOrder                       0.22s
├─ llm.call #2                           1.90s    4100 token
└─ advisor.memory.write                  0.08s
```

这棵树上能一眼读出来四件事：

1. **慢在哪**：两次模型调用占 3.2 秒，是大头；但 `vectorstore.search` 的 0.58 秒也不正常——topK=5 的向量查询通常在 50 毫秒以内，这里慢了十倍，值得单独查。
2. **钱花在哪**：第一次调用 7800 token，其中检索片段大概占了四千多。这是最该优化的一项。
3. **走了几轮**：两次 `llm.call`，一次工具。符合预期；如果这里出现五六次，说明在打转。
4. **哪一步没发生**：没有 `advisor.rag` 的第二次调用，说明第二轮模型没有再检索——这可能对，也可能是漏了。

必须埋上的字段，就是上面每一行后面那几列：

| 字段 | 为什么必须有 |
| --- | --- |
| 耗时 | 不然没法定位慢在哪一段 |
| token 数（输入 / 输出分开） | 成本归因的唯一依据 |
| 模型名与版本 | 对比两次运行时的第一个变量 |
| 工具名与是否成功 | 失败率要按工具分别统计 |
| run id 与 thread id | 把这棵树和用户反馈对上 |

少了最后一行最难受：用户说「刚才那次答得不对」，而你找不到是哪一次 run。**所以 run id 要能被用户看到**——哪怕只是在回答末尾加一个很短的标识。

## 四、成本归因

| 维度 | 用途 |
| --- | --- |
| 按业务线 / 功能 | 判断哪个场景值得优化 |
| 按用户 / 租户 | 配额、异常检测与计费 |
| 按模型档位 | 验证分级路由是否划算，见 [模型选型与关键参数](#/llm/model-selection) |
| 按轮次 / 工具 | 定位「循环打转」与重复检索 |
| 按失败重试 | 把无效重试的成本单独算出来 |

> [!WARNING] 成本突增通常是行为异常
> 账单突然上涨，先看轮次分布、工具调用次数与多智能体委派链，而不是先怀疑单价，见 [可靠性、成本与评测门禁](#/deep/reliability-eval)。

<figure class="fig">
<svg viewBox="0 0 760 266" class="dg" role="img" aria-label="图 2：一次运行的 token 消耗按来源拆分">
<text class="th" x="380" y="28" text-anchor="middle">一次 run 的 token 花在哪，要能拆开</text>
<rect class="b1" x="60" y="66" width="64" height="42" rx="5"/>
<text class="ts" x="92" y="87" text-anchor="middle" dominant-baseline="middle">1200</text>
<rect class="b4" x="124" y="66" width="288" height="42" rx="5"/>
<text class="ts" x="268" y="87" text-anchor="middle" dominant-baseline="middle">检索片段 5400</text>
<rect class="b3" x="412" y="66" width="192" height="42" rx="5"/>
<text class="ts" x="508" y="87" text-anchor="middle" dominant-baseline="middle">历史 3600</text>
<rect class="b" x="604" y="66" width="11" height="42" rx="3"/>
<rect class="b2" x="615" y="66" width="85" height="42" rx="5"/>
<text class="ts" x="657" y="87" text-anchor="middle" dominant-baseline="middle">输出 1600</text>
<text class="ts" x="380" y="128" text-anchor="middle">检索片段占了四成半，而其中大半没被用到</text>
<text class="ta" x="380" y="160" text-anchor="middle">没有这张拆分，优化成本只能靠猜哪里贵</text>
<rect class="bg" x="40" y="176" width="680" height="82" rx="9"/>
<text class="ts" x="380" y="194" text-anchor="middle">要埋的字段：每一段的 token 数、模型名、是否命中缓存</text>
<text class="ts" x="380" y="214" text-anchor="middle">按 run、按用户、按租户三个维度都要能聚合</text>
<text class="ts" x="380" y="234" text-anchor="middle">否则「这个月花了多少」只有一个总数，没法往下追</text>
<text class="ts" x="380" y="252" text-anchor="middle">归因做不了，降本就只剩「整体换小模型」这一招</text>
</svg>
<figcaption>图 2：最左边那条窄的是系统提示，最宽的那条才是该优化的</figcaption>
</figure>

## 五、脱敏与保留

| 风险 | 处理 |
| --- | --- |
| 提示词原文含个人信息 / 内部资料 | 只记摘要与长度，不记全文；需要全文时用受控的调试开关 |
| 工具参数含密钥、身份证、手机号 | 字段级脱敏或只记参数名与类型 |
| 模型输出含敏感内容 | 采样存储并按保留策略过期 |
| 链路数据外传到第三方 | 确认数据去向与合规要求，默认关闭不必要上报 |
| 日志保留过久 | 设定保留期与访问权限，支持按用户删除 |

## 深化：一次 run 至少要能回答四个问题

可观测性不是多打日志，而是事后能还原决策过程。一次 run 至少要能回答：

- 调用了哪些工具，按什么顺序？
- 每一步花了多少 token 和多少钱？
- 在哪一步失败，是模型判断错还是工具执行错？
- 当时上下文里放了什么，有没有关键信息被挤掉？

span 命名要稳定，否则聚合指标没有意义。脱敏必须在落盘前做——日志里一旦写入用户隐私，清理成本极高。

> [!CAUTION] 别把完整提示词直接写日志
> 提示词里常有用户数据与内部资料。记录摘要、哈希或白名单字段就够了。

## 常见坑

1. **没有统一 run_id**：出事时无法把模型、工具、检索串起来。
2. **只记最终答案**：过程回归与行为异常完全看不见。
3. **只埋技术指标不埋成本**：无法定位账单异常。
4. **日志里打印完整提示词与密钥**：观测变成泄漏源。
5. **默认 tracing 未审计**：数据悄悄上传到第三方。
6. **只看平均延迟**：长尾与长任务被掩盖，应看 P95 / P99。

## 自测题

> [!QUESTION] 为什么 Agent 观测必须以 run_id 为中心？
> 一次任务跨多轮模型调用、多个工具与检索，只有共享同一个 run_id 才能把各环节串成可回放的链路。

> [!QUESTION] 日志、指标、链路分别回答什么问题？
> 日志回答「发生了什么」，指标回答「整体是否健康」，链路回答「耗时与错误发生在哪一步」。

> [!QUESTION] 成本归因至少要做到哪几个维度？
> 业务线 / 功能、用户或租户、模型档位、轮次与工具调用、失败重试；缺了这些就无法判断优化重点。

> [!QUESTION] 观测埋点为什么要默认脱敏？
> 提示词、工具参数与模型输出常含个人信息和内部资料；只记摘要与长度，并对采样数据设保留期与访问权限。
