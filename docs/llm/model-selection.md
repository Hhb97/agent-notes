---
level: 进阶
tags: [模型选型, temperature, top_p, max_tokens, 上下文长度, 模型路由, 成本延迟]
summary: 从能力、上下文、工具调用、延迟、成本与可部署性六个维度讲模型选型，梳理常见生成参数的真实作用与误区，并给出分级路由这一最实用的成本控制手段。
---

# 模型选型与关键参数

> [!ABSTRACT] 一句话版本
> - 选模型不是选「最聪明的」，而是选**与任务形态、预算、延迟、数据合规都匹配**的那一档。
> - 六个维度：推理能力、上下文长度、**工具调用 / 结构化输出支持**、延迟、成本、部署与合规。Agent 场景里第三项常被忽略却最容易翻车。
> - 参数里 `temperature` 控制随机性、`max_tokens` 控制输出上限；**不同厂商支持的参数与默认值不同**，以所用版本文档为准。
> - 最实用的成本手段是**分级路由**：简单任务走小模型，只在必要时升级。

## 一、六个选型维度

| 维度 | 要问什么 | 忽略后果 |
| --- | --- | --- |
| 推理能力 | 任务是分类/抽取，还是多步推理与规划？ | 简单任务用贵模型，或复杂任务用小模型反复失败 |
| 上下文长度 | 系统提示 + 工具清单 + 历史 + 检索片段有多大？ | 装配时被截断，关键约束丢失 |
| **工具调用 / 结构化输出** | 是否稳定支持工具调用、schema 约束、并行调用？ | Agent 循环频繁失败、参数幻觉 |
| 延迟 | 同步接口的 P95 要求是多少？ | 长任务阻塞网关 |
| 成本 | 单次任务的 token 预算是多少？ | 账单随轮次放大 |
| 部署与合规 | 数据能否出域？是否需要私有化 / 特定区域？ | 方案直接不可用 |

> [!TIP] Agent 场景的硬门槛
> 一个模型再会聊天，如果**工具调用不稳定**（漏调、参数乱编、不支持并行调用结果对齐），就不适合做 Agent 主模型。选型时先用几轮真实工具调用压测，而不是只看通用榜单。

<figure class="fig">
<svg viewBox="0 0 760 215" class="dg" role="img" aria-label="模型分级路由：入口分类后把简单任务送小模型，复杂任务升级到大模型，统一经过预算与观测">
<rect class="b1" x="20" y="70" width="120" height="48" rx="9"/><text class="tb" x="80" y="94" text-anchor="middle" dominant-baseline="middle">请求入口</text>
<rect class="b3" x="180" y="70" width="130" height="48" rx="9"/><text class="tb" x="245" y="94" text-anchor="middle" dominant-baseline="middle">难度 / 类型分类</text>
<rect class="b2" x="350" y="30" width="160" height="48" rx="9"/><text class="tb" x="430" y="54" text-anchor="middle" dominant-baseline="middle">小模型（快、便宜）</text>
<rect class="b5" x="350" y="112" width="160" height="48" rx="9"/><text class="tb" x="430" y="136" text-anchor="middle" dominant-baseline="middle">大模型（复杂推理）</text>
<rect class="bg" x="550" y="60" width="190" height="110" rx="10"/>
<text class="tb" x="645" y="86" text-anchor="middle" dominant-baseline="middle">统一治理</text>
<text class="ts" x="645" y="112" text-anchor="middle">预算 · 超时 · 降级</text>
<text class="ts" x="645" y="136" text-anchor="middle">用量与质量观测</text>
<line class="l" x1="140" y1="94" x2="180" y2="94" marker-end="url(#arr)"/>
<line class="l" x1="310" y1="84" x2="350" y2="54" marker-end="url(#arr)"/>
<line class="l" x1="310" y1="104" x2="350" y2="136" marker-end="url(#arr)"/>
<line class="l" x1="510" y1="54" x2="550" y2="90" marker-end="url(#arr)"/>
<line class="l" x1="510" y1="136" x2="550" y2="140" marker-end="url(#arr)"/>
<text class="ts" x="380" y="196" text-anchor="middle">分类本身可由规则或最便宜的模型完成：先分流，再按需升级</text>
</svg>
<figcaption>图 1：分级路由把「能力」用在真正需要的地方</figcaption>
</figure>

## 二、常见参数

| 参数 | 作用 | 建议 | 注意 |
| --- | --- | --- | --- |
| `temperature` | 采样随机性，越低越确定 | 工具调用、抽取、分类调低；创作用高一点 | **不是「聪明程度」旋钮** |
| `top_p` | 候选 token 的累积概率范围 | 一般与 temperature 二选一调整 | 两个一起大幅改动难以归因 |
| `max_tokens` | 单次输出上限 | 与预算、超时一起设；为输出预留额度 | 太小会被截断，太大浪费预算 |
| `stop` / 结束序列 | 指定停止生成的标记 | 结构化输出、批量任务有用 | 不同厂商叫法不同 |
| `seed` | 尽量复现同样输出 | 评测与回归时有用 | 通常是「尽力而为」，不保证完全一致 |
| 响应格式约束 | 要求 JSON / 指定 schema | 优先用框架的结构化输出能力 | 见 [结构化输出与护栏](#/llm/structured-output-guardrails) |
| 工具调用相关配置 | 是否允许并行、是否强制调用某工具 | 按任务选择 | 写操作并行要串行化或幂等 |

> [!NOTE] 参数不是跨厂商通用
> 上表是**概念**。具体参数名、取值范围、默认值、是否支持，各家模型服务与 SDK 版本都不同；照抄别人的配置前先查对应文档。

## 三、分级路由怎么落地

| 步骤 | 做法 |
| --- | --- |
| ① 入口分类 | 用规则或最便宜模型判断任务类型：闲聊 / 简单查询 / 复杂推理 / 越权请求 |
| ② 选择档位 | 简单任务小模型，复杂任务升级；越权请求直接拒答不进模型 |
| ③ 失败升级 | 小模型输出不合格（校验失败 / 工具调用失败）时，有限次升级重试 |
| ④ 统一治理 | 无论哪一档，都经过同一套预算、超时、降级与观测，见 [生产级 Agent 架构全景](#/deep/agent-architecture) |
| ⑤ 归因评测 | 分档位统计正确率、延迟、成本，验证路由规则是否划算 |

> [!WARNING] 别让路由变成新的复杂度
> 如果只有一个任务类型、流量也不大，先固定一个模型档位；等成本或延迟成为真实瓶颈，再引入路由与失败升级。

## 四、评测驱动的选型

选型结论必须来自**自己的用例集**，而不是通用榜单：

| 指标 | 说明 |
| --- | --- |
| 任务正确率 | 用业务用例集测，含边界与反例 |
| 工具调用成功率 | 选对工具、参数合法、结果对齐 |
| 结构化输出合规率 | schema 校验通过比例 |
| P50 / P95 延迟 | 区分同步与长任务 |
| 单次成本 | 平均 token 与费用，含失败重试 |
| 越权 / 危险动作 | 必须为零，一票否决 |

## 深化：分级路由的真实成本

分级路由省钱的前提是「简单题真的简单」。误判的成本是不对称的：把难题路由给小模型，往往要重试、返工、再升级，比一开始就调用强模型更贵。

- 便宜模型适合分类、改写、抽取、格式转换这类可验证任务。
- 规划、工具选择、多步推理这类任务，要优先保证指令遵循能力。
- 实测三项：工具调用稳定性、结构化输出遵循率、长上下文退化程度。榜单分数替代不了这三项。

> [!TIP] 路由要有「升级出口」
> 小模型输出置信度低、校验失败或工具调用报错时，直接升级到强模型，不要在同一档里反复重试。

<figure class="fig">
<svg viewBox="0 0 760 282" class="dg" role="img" aria-label="图 2：三种模型使用策略的月成本与质量对比">
<text class="th" x="380" y="28" text-anchor="middle">分级路由省的是什么：把账算出来</text>
<text class="ts" x="24" y="77" dominant-baseline="middle">全用大模型</text>
<rect class="b4" x="170" y="62" width="480" height="30" rx="5"/>
<text class="ts" x="410" y="77" text-anchor="middle" dominant-baseline="middle">月成本 100%，质量达标</text>
<text class="ts" x="24" y="115" dominant-baseline="middle">全用小模型</text>
<rect class="b2" x="170" y="100" width="60" height="30" rx="5"/>
<text class="ts" x="240" y="115" dominant-baseline="middle">月成本 12%，但有 15% 的请求答不好</text>
<text class="ts" x="24" y="153" dominant-baseline="middle">分级路由</text>
<rect class="b3" x="170" y="138" width="130" height="30" rx="5"/>
<text class="ts" x="310" y="153" dominant-baseline="middle">月成本 27%，质量接近全大模型</text>
<text class="ta" x="380" y="196" text-anchor="middle">关键假设：八成请求其实是简单的，小模型就能答对</text>
<rect class="bg" x="40" y="210" width="680" height="64" rx="9"/>
<text class="ts" x="380" y="228" text-anchor="middle" dominant-baseline="middle">这个「八成」要靠评测量出来，不能拍脑袋</text>
<text class="ts" x="380" y="248" text-anchor="middle" dominant-baseline="middle">量不出来的时候，分级路由只是把质量问题换成了成本问题</text>
<text class="ts" x="380" y="266" text-anchor="middle" dominant-baseline="middle">所以顺序是：先有评测集，再谈路由</text>
</svg>
<figcaption>图 2：路由省下的钱，等于那八成请求降级带来的差价</figcaption>
</figure>

## 常见坑

1. **只看通用榜单**：不看工具调用稳定性，Agent 上线后频繁失败。
2. **温度调高期待「更聪明」**：只会更随机，工具参数更容易漂移。
3. **同时改多个参数**：无法归因，评测失去意义。
4. **不给输出预留额度**：长回答被截断，下游解析失败。
5. **换模型不重跑用例集**：提示词与工具描述往往要跟着调整。
6. **忽略合规与数据出域**：技术方案再好也可能不可用。

## 自测题

> [!QUESTION] Agent 场景选模型时最容易被忽略的维度是什么？
> 工具调用与结构化输出的稳定性（是否漏调、参数是否合法、并行结果能否对齐）；它直接决定循环能否可靠跑完。

> [!QUESTION] temperature 调高会让模型更聪明吗？
> 不会。它提高采样随机性，适合创作；在工具调用和抽取任务里反而会增加参数漂移与格式不稳定。

> [!QUESTION] 分级路由为什么能降低成本？
> 大量请求其实是闲聊、简单分类或查询，用便宜档位即可；只在校验失败或判定为复杂任务时升级，把贵模型的用量集中在必要处。

> [!QUESTION] 为什么选型结论必须来自自己的用例集？
> 通用榜单不反映你的提示词、工具 schema、领域术语与权限约束；只有用业务用例集测正确率、工具成功率、延迟与成本，结论才成立。
