---
level: 基础
tags: [LangGraph, StateGraph, 节点, 条件边, checkpointer, interrupt, 人工确认, Python]
summary: 把 LangGraph 的四个核心词（State、Node、Edge、Checkpointer）讲清，说明它与单个 while 循环的分工，以及中断与人工确认为什么适合敏感动作。
---

# LangGraph：状态图与检查点

> [!ABSTRACT] 一句话版本
> - 当流程不再是「一个循环」，而是「先检索 → 判断 → 要么答、要么再查 → 敏感操作等人确认 → 写库」，就该用**显式状态**。
> - 四个核心词：**State**（在节点间传递的数据）、**Node**（读状态干活的函数）、**Edge**（下一步去哪，可带条件、可成环）、**Checkpointer**（每步存状态）。
> - 检查点带来**恢复、回放、时间旅行调试**；`interrupt` 带来**人工确认**。
> - 图里的一个「环」，本质上就是 [最小 Agent 循环](#/python/minimal-loop) 被显式画了出来。

> [!NOTE] 版本背景
> LangGraph 已进入 1.x 时代，是 LangChain 高层 Agent 封装之下的编排运行时。核对时间 2026-11；节点 API、检查点实现等细节以官方文档为准。

## 一、为什么需要图

单个 while 循环里，「下一步做什么」完全由模型决定。但真实业务常有硬性规则：**必须先鉴权、金额超阈值必须人工审批、失败重试最多两次**。把这些规则塞进提示词并不可靠，写进代码又会让循环里堆满 `if`。

图的价值是：**把控制流从模型手里拿回来一部分，变成可检查、可测试、可恢复的显式结构。**

<figure class="fig">
<svg viewBox="0 0 760 250" class="dg" role="img" aria-label="LangGraph 状态图示例：检索节点、判断节点条件分支到回答或再检索，敏感动作前有中断等待人工确认">
<rect class="b1" x="20" y="90" width="120" height="48" rx="10"/>
<text class="tb" x="80" y="114" text-anchor="middle" dominant-baseline="middle">检索资料</text>
<rect class="b3" x="180" y="90" width="120" height="48" rx="10"/>
<text class="tb" x="240" y="114" text-anchor="middle" dominant-baseline="middle">判断充分？</text>
<rect class="b2" x="340" y="40" width="130" height="48" rx="10"/>
<text class="tb" x="405" y="64" text-anchor="middle" dominant-baseline="middle">生成回答</text>
<rect class="b2" x="340" y="150" width="130" height="48" rx="10"/>
<text class="tb" x="405" y="174" text-anchor="middle" dominant-baseline="middle">改写再检索</text>
<rect class="b5" x="510" y="90" width="120" height="48" rx="10"/>
<text class="tb" x="570" y="114" text-anchor="middle" dominant-baseline="middle">中断审批</text>
<rect class="b1" x="650" y="90" width="90" height="48" rx="10"/>
<text class="tb" x="695" y="114" text-anchor="middle" dominant-baseline="middle">执行动作</text>
<line class="l" x1="140" y1="114" x2="180" y2="114" marker-end="url(#arr)"/>
<line class="l" x1="300" y1="104" x2="340" y2="70" marker-end="url(#arr)"/>
<text class="ts" x="320" y="76" text-anchor="middle">充分</text>
<line class="l" x1="300" y1="126" x2="340" y2="168" marker-end="url(#arr)"/>
<text class="ts" x="320" y="158" text-anchor="middle">不足</text>
<line class="l" x1="405" y1="150" x2="240" y2="138" marker-end="url(#arr)"/>
<text class="ts" x="322" y="200" text-anchor="middle">成环：回到判断节点</text>
<line class="l" x1="470" y1="64" x2="570" y2="90" marker-end="url(#arr)"/>
<line class="l" x1="630" y1="114" x2="650" y2="114" marker-end="url(#arr)"/>
<rect class="bg" x="20" y="216" width="720" height="26" rx="7"/>
<text class="ts" x="380" y="229" text-anchor="middle" dominant-baseline="middle">每走一步都由 checkpointer 保存状态：崩溃可恢复、可回放、可查看任意时刻的 State</text>
</svg>
<figcaption>图 1：条件边决定分支，环表达循环，中断插入人类决策</figcaption>
</figure>

## 二、四个核心词

| 概念 | 是什么 | 初学者类比 |
| --- | --- | --- |
| **State 状态** | 在节点之间传递的数据对象（消息列表、检索结果、重试计数） | 流水线上的工单，每站都往上写 |
| **Node 节点** | 一个函数：读 State → 干活 → 返回 State 的更新 | 流水线上的一站 |
| **Edge 边** | 下一步去哪；**条件边**按 State 决定分支，也允许成环 | 工单的流转规则 |
| **Checkpointer 检查点** | 每步把 State 存下来（内存 / SQLite / Postgres 等） | 每站都拍一张存档 |

> [!TIP] 理解「成环」就理解了 Agent 与工作流的关系
> 工作流是 DAG（不回头），Agent 循环是「根据结果回到上一步」。LangGraph 允许条件边连回前面的节点，所以同一个图既能表达固定流程，也能表达 ReAct 循环。

## 三、检查点与中断

**检查点解决的问题**：一个跑两小时的任务在第 90 分钟挂了，是从头来还是接着跑？每步存状态后，可以按运行 ID 恢复；还能回看「当时 State 里到底是什么」，这就是所谓时间旅行调试。

**中断（interrupt）解决的问题**：删除、付款、发邮件这类动作，希望在工具调用前**暂停**，把 State 存下来，等人批准或改写后再继续。这比在提示词里写「请谨慎」可靠得多，见 [安全边界](#/basic/eval-safety)。

| 能力 | 单个 while 循环 | 状态图 + 检查点 |
| --- | --- | --- |
| 分支规则 | 靠提示词或一堆 `if` | 显式条件边，可单测 |
| 崩溃恢复 | 基本从头来 | 从检查点续跑 |
| 人工审批 | 自己实现暂停与持久化 | 内建中断机制 |
| 过程回放 | 靠日志猜 | 查看任意时刻 State |
| 学习成本 | 低 | 较高（节点、reducer、状态模式） |

<figure class="fig">
<svg viewBox="0 0 760 282" class="dg" role="img" aria-label="图 2：检查点让执行可以中断并在之后恢复">
<text class="th" x="380" y="28" text-anchor="middle">检查点让「暂停到明天再继续」成为可能</text>
<rect class="b1" x="30" y="62" width="130" height="40" rx="8"/>
<text class="ts" x="95" y="82" text-anchor="middle" dominant-baseline="middle">节点 A</text>
<line class="l" x1="160" y1="82" x2="178" y2="82" marker-end="url(#arr)"/>
<rect class="b1" x="180" y="62" width="130" height="40" rx="8"/>
<text class="ts" x="245" y="82" text-anchor="middle" dominant-baseline="middle">节点 B</text>
<line class="l" x1="310" y1="82" x2="328" y2="82" marker-end="url(#arr)"/>
<rect class="b4" x="330" y="62" width="130" height="40" rx="8"/>
<text class="ts" x="395" y="82" text-anchor="middle" dominant-baseline="middle">中断点</text>
<line class="la" x1="395" y1="102" x2="395" y2="130" marker-end="url(#arr-a)"/>
<rect class="b5" x="280" y="134" width="230" height="40" rx="8"/>
<text class="ts" x="395" y="154" text-anchor="middle" dominant-baseline="middle">状态写进检查点存储</text>
<line class="la" x1="510" y1="150" x2="600" y2="106" marker-end="url(#arr-a)"/>
<rect class="b2" x="560" y="62" width="170" height="40" rx="8"/>
<text class="ts" x="645" y="82" text-anchor="middle" dominant-baseline="middle">审批后继续执行</text>
<text class="ts" x="380" y="196" text-anchor="middle">进程重启、换一台机器、隔一天再回来，都能接上</text>
<text class="ta" x="380" y="226" text-anchor="middle">靠的是状态存在图外面，而不是留在内存里</text>
<rect class="bg" x="40" y="240" width="680" height="34" rx="9"/>
<text class="ts" x="380" y="257" text-anchor="middle" dominant-baseline="middle">没有检查点的图，只是换了种写法的函数调用</text>
</svg>
<figcaption>图 2：图编排值不值得上，主要就看要不要这个能力</figcaption>
</figure>

## 四、什么时候不该用

- 一问一答、只调一两个工具 → [最小循环](#/python/minimal-loop) 更直接。
- 流程完全线性、无需暂停恢复 → 普通函数顺序调用即可。
- 团队还没吃透循环原理 → 先补原理，否则图里的每个概念都会显得抽象。

> [!WARNING] 别把「用图」当成目标
> 节点、边、reducer、检查点都是真实概念，简单任务上图往往只增加代码量与理解成本。**当且仅当你需要显式状态、恢复或人工审批时，它才划算。**

## 例子：一个需要人工审批的退款流程

用图编排表达「查订单 → 判断金额 → 超过 500 元要人审 → 执行退款」：

```python
def check(state):                       # 节点：判断
    return {"amount": query_amount(state["order_id"])}

def need_approval(state):               # 条件边：决定走哪条
    return "approve" if state["amount"] > 500 else "refund"

graph.add_node("check", check)
graph.add_node("refund", do_refund)
graph.add_conditional_edges("check", need_approval,
                            {"approve": "approve", "refund": "refund"})
graph.add_node("approve", lambda s: s)  # 空节点，靠中断停在这里
graph.compile(checkpointer=saver, interrupt_before=["approve"])
```

关键在最后一行的 `interrupt_before`。执行到 `approve` 节点之前，图会**停住并把状态写进检查点**，然后返回。这时候：

```text
进程可以退出、机器可以重启、可以过一天
审批人在后台点「同意」之后：
  graph.invoke(None, config={"configurable": {"thread_id": "..."}})
图从 approve 节点继续往下走
```

这件事用普通的 `while` 循环做不到——不是做不了审批，是做不到「**进程不用一直挂着等**」。手写循环要等审批，只能让这个请求阻塞着，或者自己实现一套状态存储和恢复逻辑，而那套逻辑就是检查点。

值得注意的三个细节：

- **`thread_id` 是恢复的钥匙。** 它标识一次具体的执行，丢了就找不回现场。它应该和业务上的某个 ID（比如工单号）绑定。
- **状态要能序列化。** 节点里往 state 里塞了一个数据库连接对象，检查点就存不下去。state 里只放数据。
- **恢复时传 `None` 而不是新输入。** 传了新输入会被当成新的一次执行，而不是继续之前那次。

## 深化：reducer 与 superstep 的坑

图的表达能力来自两个机制，也最容易在这里出错：

- **reducer 决定状态怎么合并**。并行节点写同一字段时，配错 reducer 会互相覆盖，且症状是「偶发丢数据」。
- **superstep 是同步节拍**。所有节点在同一个 superstep 里看到的是上一轮快照，节点内部读不到同轮其他节点的写入。
- **检查点要求状态可序列化**。自定义对象放进状态前，先确认能转成 JSON。

> [!NOTE] 不是所有流程都值得画成图
> 一问一答、线性步骤、团队还没理解循环原理时，先用最小循环，图的抽象成本收不回来。

## 常见坑

1. **State 设计得太大**：什么都往里塞，检查点读写变重、调试也更难。
2. **忘记 reducer 语义**：多个节点更新同一字段时，要清楚是覆盖还是累加。
3. **环没有退出条件**：和 while 循环一样会无限打转，必须设最大轮次。
4. **检查点只放内存**：进程重启就丢，生产要选持久化实现。
5. **中断后没处理拒绝路径**：人类点了「拒绝」，流程也要有明确去向。
6. **把图当万能编排**：模型仍可能调错工具，评测与护栏一样不能少。

## 自测题

> [!QUESTION] StateGraph 里的「成环」对应 Agent 的什么？
> 对应「根据上一步结果回到前面再试一次」的循环，也就是 ReAct 骨架；循环本身没变，只是被显式画成了边。

> [!QUESTION] 检查点带来哪三个实用能力？
> 崩溃后从存档恢复、回放任意时刻的状态做调试、以及支持长时间运行与人工审批时的暂停续跑。

> [!QUESTION] 为什么敏感动作适合用 interrupt 而不是提示词约束？
> 中断是代码级暂停：状态被保存、必须等人批准才继续；提示词只是建议，可能被忽略或被注入内容覆盖。

> [!QUESTION] 什么情况下 LangGraph 反而是负担？
> 一问一答、线性流程、团队尚未理解循环原理时；图的抽象成本收益不明显，先用最小循环更合适。
