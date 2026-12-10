---
level: 深入
tags: [子代理, 任务分解, 编排器, 并行, 上下文隔离, 失败传播]
summary: 编排器—工人模式的适用边界、任务契约、上下文与预算隔离，以及两个真实案例：并行竞品调研与双角色代码审查。
---

# 子代理与任务分解：编排器—工人模式

> [!ABSTRACT] 一句话版本
> - 子代理不是「让模型更聪明」，而是**用并行和上下文隔离换时间、换质量**。
> - 最常见形态是编排器—工人：编排器拆任务、发契约、收结论；工人只负责一个子目标。
> - 三条硬约束：**只回结论不回过程、每个子代理独立预算、失败必须显式传播**。
> - 大多数「看起来需要多 Agent」的任务，一个工具设计良好的单 Agent 就够，见 [多智能体架构](#/deep/multi-agent)。

## 一、什么时候真的需要

先问三个问题，答不上来就别拆：

| 问题 | 回答「是」才拆 |
| --- | --- |
| 子任务能不能并行？ | 多个只读调研、多个独立文件分析 |
| 上下文会不会互相污染？ | 长对话里混杂多个不相干主题 |
| 是否需要不同角色视角？ | 生成者与审查者、开发与测试 |

把「我想让 Agent 更聪明」当成理由，通常只会得到更多 token 和更难排查的轨迹。

## 二、三种拓扑

| 拓扑 | 结构 | 适合 | 代价 |
| --- | --- | --- | --- |
| **编排器—工人** | 一个主 Agent 分发，多个工人并行 | 可分解的调研、批量分析 | 主 Agent 的分解质量决定上限 |
| **流水线** | A 的输出固定交给 B | 生成 → 审查 → 汇总 | 一个环节卡住，整条流水线等 |
| **对等互审** | 两个角色互相质疑后收敛 | 代码审查、方案论证 | 调用次数翻倍，容易无意义往返 |

生产里最常见的是混合形态：**外层用图管理审批与恢复，内层用编排器—工人处理可并行的子任务**，见 [工作流编排模式](#/deep/agent-workflow)。

## 三、任务契约要写清五件事

子代理之间的通信不要用「你看着办」，用结构化契约：

| 字段 | 内容 |
| --- | --- |
| `task_id` | 唯一标识，用于回传与去重 |
| `goal` | 可验证的目标，不是「调研一下」 |
| `input` | 证据、上下文、限制条件 |
| `expected_output` | 输出 schema 与长度上限 |
| `budget` | 轮次、token、超时、允许的工具集 |

<figure class="fig">
<svg viewBox="0 0 760 230" class="dg" role="img" aria-label="编排器把任务拆给三个子代理，各自带预算与工具集，只回结构化结论，失败信号回到编排器">
<rect class="b1" x="300" y="26" width="160" height="46" rx="9"/><text class="ts" x="380" y="49" text-anchor="middle" dominant-baseline="middle">编排器：拆解与汇总</text>
<rect class="b2" x="40" y="116" width="180" height="52" rx="9"/><text class="ts" x="130" y="134" text-anchor="middle" dominant-baseline="middle">工人 A：竞品价格</text><text class="ts" x="130" y="153" text-anchor="middle" dominant-baseline="middle">只读检索 · 800 token</text>
<rect class="b2" x="290" y="116" width="180" height="52" rx="9"/><text class="ts" x="380" y="134" text-anchor="middle" dominant-baseline="middle">工人 B：功能对比</text><text class="ts" x="380" y="153" text-anchor="middle" dominant-baseline="middle">只读检索 · 800 token</text>
<rect class="b2" x="540" y="116" width="180" height="52" rx="9"/><text class="ts" x="630" y="134" text-anchor="middle" dominant-baseline="middle">工人 C：用户评价</text><text class="ts" x="630" y="153" text-anchor="middle" dominant-baseline="middle">只读检索 · 800 token</text>
<line class="l" x1="340" y1="72" x2="130" y2="116" marker-end="url(#arr)"/>
<line class="l" x1="380" y1="72" x2="380" y2="116" marker-end="url(#arr)"/>
<line class="l" x1="420" y1="72" x2="630" y2="116" marker-end="url(#arr)"/>
<line class="la" x1="130" y1="116" x2="320" y2="76" marker-end="url(#arr-a)"/>
<line class="la" x1="380" y1="116" x2="380" y2="76" marker-end="url(#arr-a)"/>
<line class="la" x1="630" y1="116" x2="440" y2="76" marker-end="url(#arr-a)"/>
<text class="ts" x="380" y="200" text-anchor="middle">只回结论 + 证据引用；过程留在子代理自己的上下文里</text>
<rect class="bg" x="20" y="212" width="720" height="16" rx="6"/>
<text class="ts" x="380" y="220" text-anchor="middle" dominant-baseline="middle">失败传播：超时 / 无证据 / 越权 → 编排器决定重试、跳过或升级人工</text>
</svg>
<figcaption>图 1：子代理的价值在于隔离上下文和并行，不在于「多想一会儿」</figcaption>
</figure>

## 四、上下文与预算隔离

三条经验能挡掉大部分问题：

- **只回结论**：子代理把完整过程留在自己的上下文，回传给编排器的只有结构化结论与证据引用。把整段对话互相转发，上下文会立刻爆炸。
- **独立预算**：每个子代理有自己的轮次与 token 上限。一个工人卡死不能拖垮其他工人。
- **共享状态单一写入者**：多个工人不要同时写同一份状态；由编排器汇总后统一写入，见 [状态持久化](#/internals/durability)。

> [!WARNING] 并行只给只读工具
> 多个工人同时执行写操作，等于并发下单。写操作要收拢到编排器，或者带幂等键并串行执行。

## 五、失败传播

子代理失败有三种，处理方式不同：

| 失败 | 处理 |
| --- | --- |
| 超时 / 限流 | 按退避重试一次，仍失败则标记为「证据缺失」 |
| 找不到证据 | 返回明确的「无证据」，不要编一个结论 |
| 越权 / 工具报错 | 立即停止该工人，升级人工，不自动换工具绕过 |

编排器拿到部分成功的结果时，要显式说明「哪些子任务没完成」，而不是把成功部分拼成一个看似完整的答案。

<figure class="fig">
<svg viewBox="0 0 760 282" class="dg" role="img" aria-label="图 2：子代理失败时主代理的三种处理策略">
<text class="th" x="380" y="28" text-anchor="middle">一个子代理失败了，主代理怎么办</text>
<rect class="b2" x="40" y="62" width="190" height="38" rx="8"/>
<text class="ts" x="135" y="81" text-anchor="middle" dominant-baseline="middle">忽略，继续往下</text>
<text class="ta" x="250" y="86">适合「三个里有两个成功就够」</text>
<rect class="b3" x="40" y="108" width="190" height="38" rx="8"/>
<text class="ts" x="135" y="127" text-anchor="middle" dominant-baseline="middle">只重试那一个</text>
<text class="ta" x="250" y="132">要限次数，否则整体延迟不可控</text>
<rect class="b4" x="40" y="154" width="190" height="38" rx="8"/>
<text class="ts" x="135" y="173" text-anchor="middle" dominant-baseline="middle">整体判定失败</text>
<text class="ta" x="250" y="178">适合每一路都必不可少的场景</text>
<text class="ta" x="380" y="214" text-anchor="middle">选哪个取决于一个问题：少一路结果，答案还成立吗</text>
<rect class="bg" x="40" y="228" width="680" height="46" rx="9"/>
<text class="ts" x="380" y="246" text-anchor="middle" dominant-baseline="middle">不定这条策略，默认行为通常是「卡在那里等到超时」</text>
<text class="ts" x="380" y="266" text-anchor="middle" dominant-baseline="middle">而主代理的超时，往往比所有子代理加起来还长</text>
</svg>
<figcaption>图 2：失败策略要和任务契约写在一起，不是出事时再想</figcaption>
</figure>

## 六、案例一：并行竞品调研

把一个「对比三款产品」的任务拆成价格、功能、评价三个工人，各自只读检索，800 token 上限，要求返回 `{结论, 证据链接, 置信度}`。总耗时从串行的约 3 分钟降到并行的约 1 分钟，且每个工人的证据都能单独复核。

关键在汇总阶段：编排器不是把三段结论拼接，而是**按字段对齐**——三家的价格、功能、评价各占一列，缺的格子标注「无证据」。

## 七、案例二：双角色代码审查

生成者提交补丁，审查者只拿到「diff + 需求 + 测试输出」，不拿到生成者的思考过程。审查者必须输出三类结论：阻塞问题、建议修改、无异议项。有阻塞问题时回到生成者，最多两轮，超过就升级人工。

隔离上下文在这里很关键：如果审查者看到生成者「我觉得这样没问题」的推理，会更容易跟着认同，失去独立判断的价值。

## 深化：多代理提高的是并行与隔离，不是智能

单个模型的能力不会因为「多开几个实例」而提升。子代理真正带来的是：

- 时间：独立子任务并行；
- 质量：不同角色看到不同上下文，减少互相锚定；
- 稳定：一个子任务的失败被限制在局部。

代价是更多的调用、更复杂的轨迹、更难复现的错误。所以拆之前先问：**我要的到底是并行、隔离，还是「更聪明」？** 第三种通常靠提示词、工具和上下文质量解决。

> [!TIP] 先手写一次编排
> 用固定函数模拟三个工人的输出，先验证汇总逻辑和失败路径，再接真实模型。

## 常见坑

1. **把整段历史转发给子代理**：上下文爆炸，还把无关信息带进去。
2. **子代理同时写共享状态**：并发覆盖，症状是偶发丢数据。
3. **没有任务契约**：输出格式不一，编排器只能靠猜。
4. **失败被吞掉**：部分成功被拼成完整答案，用户不知道缺了什么。
5. **无限互审**：两个角色来回质疑没有终止条件，成本失控。
6. **为了多 Agent 而多 Agent**：单 Agent 加几个好工具就能解决，却上了三层编排。

## 自测题

> [!QUESTION] 什么情况下才值得引入子代理？
> 子任务能并行、上下文需要隔离、或需要不同角色视角时。若只是希望「更聪明」，应先改善提示词、工具与上下文质量。

> [!QUESTION] 任务契约至少包含哪些字段？
> task_id、可验证的 goal、输入证据、期望输出 schema、预算与允许工具集。缺预算和工具集最容易导致成本失控与越权。

> [!QUESTION] 为什么子代理只回结论不回过程？
> 过程留在子代理自己的上下文里即可；把完整对话互相转发会让上下文迅速膨胀，并把噪声带给编排器。

> [!QUESTION] 部分子任务失败时编排器应该怎么做？
> 显式标注哪些子任务未完成，按失败类型重试、跳过或升级人工，不能把成功部分拼成一个看似完整的答案。
