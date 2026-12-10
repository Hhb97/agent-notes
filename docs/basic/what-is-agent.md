---
level: 基础
tags: [Agent, 一次问答, 自主循环, 四要素, ReAct, 入门]
summary: 用「一次问答 vs Agent」的对照讲清 Agent 到底多做了什么，拆出模型、工具、循环、状态四个组成部分，并说明什么情况下根本不需要 Agent。
---

# Agent 是什么：从一次问答到自主循环

> [!ABSTRACT] 一句话版本
> - **Agent 不是更聪明的模型，而是一种程序结构**：让模型决定下一步做什么，由代码执行，再把结果喂回去，直到任务完成。
> - 四个组成部分：**模型**（推理）、**工具**（执行）、**循环**（接着做）、**状态**（记得做过什么）。
> - 多出来的能力是「查实时数据 + 产生副作用 + 失败后自己换一种做法」，代价是**多轮调用、更多 token、更难排查**。
> - 关键认知：**模型不会执行任何代码**，它只输出一次工具调用请求。这点想通，Agent 就不神秘了。

## 一、从一次问答说起

普通的「问一句、答一句」只能做两件事：改写文字、凭训练记忆编内容。但真实需求往往是「查一下订单 A-1001 到哪了」「把这份文档总结后存进知识库」——需要**读外部数据**和**执行动作**，而大模型本身做不到。

| | 一次问答 | Agent |
| --- | --- | --- |
| 调用模型次数 | 1 次 | 多次，直到满足停止条件 |
| 谁决定下一步 | 用户 | 模型 |
| 能不能查实时数据 | 不能 | 能（通过工具） |
| 能不能产生副作用 | 不能 | 能（写库、发消息、下单） |
| 失败后怎么办 | 让用户重试 | 可以换一种做法重试 |
| 主要风险 | 答错 | 答错 + **做错事** + 费用失控 |

> [!TIP] 一句话判断需不需要 Agent
> 如果任务的步骤**事先就能写死**（查一次接口 → 格式化 → 返回），用普通代码调用模型即可；只有「下一步取决于上一步的结果、且无法预先枚举」时，才需要把决定权交给模型。

## 二、四个组成部分

<figure class="fig">
<svg viewBox="0 0 760 260" class="dg" role="img" aria-label="Agent 的四要素：模型负责决定，工具负责执行，循环负责反复，状态负责记忆">
<rect class="bg" x="20" y="20" width="720" height="220" rx="12"/>
<text class="th" x="380" y="44" text-anchor="middle">Agent（你的程序）</text>
<rect class="b1" x="40" y="70" width="150" height="60" rx="10"/>
<text class="tb" x="115" y="92" text-anchor="middle" dominant-baseline="middle">模型</text>
<text class="ts" x="115" y="114" text-anchor="middle">决定下一步</text>
<rect class="b2" x="40" y="150" width="150" height="60" rx="10"/>
<text class="tb" x="115" y="172" text-anchor="middle" dominant-baseline="middle">工具</text>
<text class="ts" x="115" y="194" text-anchor="middle">真正执行动作</text>
<rect class="b3" x="305" y="70" width="150" height="60" rx="10"/>
<text class="tb" x="380" y="92" text-anchor="middle" dominant-baseline="middle">循环</text>
<text class="ts" x="380" y="114" text-anchor="middle">做完再看结果</text>
<rect class="b5" x="305" y="150" width="150" height="60" rx="10"/>
<text class="tb" x="380" y="172" text-anchor="middle" dominant-baseline="middle">状态</text>
<text class="ts" x="380" y="194" text-anchor="middle">记得做过什么</text>
<rect class="b4" x="570" y="70" width="150" height="60" rx="10"/>
<text class="tb" x="645" y="92" text-anchor="middle" dominant-baseline="middle">停止条件</text>
<text class="ts" x="645" y="114" text-anchor="middle">轮次 · 时间 · 预算</text>
<rect class="b4" x="570" y="150" width="150" height="60" rx="10"/>
<text class="tb" x="645" y="172" text-anchor="middle" dominant-baseline="middle">人工确认</text>
<text class="ts" x="645" y="194" text-anchor="middle">敏感动作前暂停</text>
<line class="l" x1="190" y1="100" x2="305" y2="100" marker-end="url(#arr)"/>
<line class="l" x1="190" y1="180" x2="305" y2="180" marker-end="url(#arr)"/>
<line class="la" x1="455" y1="100" x2="570" y2="100" marker-end="url(#arr-a)"/>
</svg>
<figcaption>图 1：四要素之外，还必须有停止条件与人工确认这两道护栏</figcaption>
</figure>

- **模型（Model）**：推理引擎。输入上下文，输出文本或一次工具调用请求。
- **工具（Tools）**：你写的普通函数，例如 `queryOrder(id)`、`searchDocs(keyword)`。模型只看到名字、描述、参数说明。
- **循环（Loop）**：反复执行「问模型 → 看它要不要调工具 → 调 → 结果追加进上下文 → 再问」。详见 [核心循环与工具调用](#/basic/loop)。
- **状态（State）**：对话历史、中间结果、已执行步骤。没有状态，多轮任务就会失忆；管理方式是 [上下文、记忆与 RAG](#/basic/context-rag) 的主题。

**「自主性」来自你写的循环，不是模型突然有了意志。**

## 三、三种骨架，先认识第一种

| 骨架 | 怎么走 | 适合 |
| --- | --- | --- |
| **ReAct 循环** | 观察 → 思考 → 行动 → 再观察，循环到给出答案 | 大多数任务，初学者从这里开始 |
| **Plan-and-Execute** | 先让模型列计划，再逐条执行 | 步骤多、耗时长的任务 |
| **图编排** | 把步骤画成节点与边，显式管理状态 | 流程固定、需要暂停 / 审批 / 恢复，见 [LangGraph](#/python/langgraph) |

三者不冲突：图编排里的一个「环」，本质上就是 ReAct 循环被显式画了出来。

## 四、什么时候不该用 Agent

- 步骤确定、可以写死的流程 → 普通代码 + 一次模型调用。
- 只需要文本改写、分类、抽取 → 一次调用 + [结构化输出](#/python/output-rag-eval) 就够了。
- 对延迟和成本极度敏感 → 多轮调用会成倍增加 token 与耗时。
- 动作不可逆且无法加人工确认 → 先解决流程与权限问题，再谈自动化。

> [!WARNING] 多智能体别急着上
> 「多个 Agent 分工」听起来很酷，但每个额外 Agent 都意味着更多轮模型调用、更多 token、更难排查的错误。**大多数看起来需要多 Agent 的任务，其实是一个工具设计良好的单 Agent。**

<figure class="fig">
<svg viewBox="0 0 760 280" class="dg" role="img" aria-label="图 2：工作流由代码决定下一步，Agent 由模型决定下一步">
<text class="th" x="380" y="28" text-anchor="middle">区别只有一条：下一步由谁决定</text>
<rect class="bg" x="30" y="52" width="330" height="150" rx="10"/>
<text class="th" x="195" y="74" text-anchor="middle">工作流</text>
<rect class="b1" x="55" y="96" width="80" height="30" rx="7"/>
<text class="ts" x="95" y="111" text-anchor="middle" dominant-baseline="middle">步骤 A</text>
<line class="l" x1="135" y1="111" x2="153" y2="111" marker-end="url(#arr)"/>
<rect class="b1" x="155" y="96" width="80" height="30" rx="7"/>
<text class="ts" x="195" y="111" text-anchor="middle" dominant-baseline="middle">步骤 B</text>
<line class="l" x1="235" y1="111" x2="253" y2="111" marker-end="url(#arr)"/>
<rect class="b1" x="255" y="96" width="80" height="30" rx="7"/>
<text class="ts" x="295" y="111" text-anchor="middle" dominant-baseline="middle">步骤 C</text>
<text class="ts" x="195" y="160" text-anchor="middle">路线写死在代码里</text>
<text class="ts" x="195" y="184" text-anchor="middle">可预测、可测试、便宜</text>
<rect class="bg" x="400" y="52" width="330" height="150" rx="10"/>
<text class="th" x="565" y="74" text-anchor="middle">Agent</text>
<rect class="b2" x="425" y="96" width="90" height="30" rx="7"/>
<text class="ts" x="470" y="111" text-anchor="middle" dominant-baseline="middle">模型</text>
<line class="la" x1="515" y1="111" x2="556" y2="96" marker-end="url(#arr-a)"/>
<line class="la" x1="515" y1="111" x2="556" y2="120" marker-end="url(#arr-a)"/>
<line class="la" x1="515" y1="111" x2="556" y2="144" marker-end="url(#arr-a)"/>
<rect class="b3" x="560" y="86" width="130" height="20" rx="5"/>
<text class="ts" x="625" y="96" text-anchor="middle" dominant-baseline="middle">工具 A</text>
<rect class="b3" x="560" y="110" width="130" height="20" rx="5"/>
<text class="ts" x="625" y="120" text-anchor="middle" dominant-baseline="middle">工具 B</text>
<rect class="b3" x="560" y="134" width="130" height="20" rx="5"/>
<text class="ts" x="625" y="144" text-anchor="middle" dominant-baseline="middle">工具 C</text>
<text class="ts" x="565" y="168" text-anchor="middle">每一步由模型现场决定</text>
<text class="ts" x="565" y="190" text-anchor="middle">灵活，但不可预测、更贵</text>
<text class="ta" x="380" y="224" text-anchor="middle">不确定该走哪条路，才需要 Agent；路线固定就别用</text>
<rect class="bg" x="40" y="238" width="680" height="34" rx="9"/>
<text class="ts" x="380" y="255" text-anchor="middle" dominant-baseline="middle">很多「Agent 项目」做不下去，是因为它本来就该是一条工作流</text>
</svg>
<figcaption>图 2：画得出固定箭头的，就不该交给模型去决定</figcaption>
</figure>

## 例子：同一个退款请求，两种做法各走几步

用户说：「我上周买的鞋子不合适，想退。」

**工作流版本**，五步写死在代码里：

```text
1. 意图识别 → 命中「退款」
2. 查该用户最近 7 天订单
3. 判断是否在退货期内
4. 创建退款单
5. 回复结果
```

一次模型调用（只用在第 1 步），其余都是普通代码。成本约 0.002 元，耗时 800 毫秒，而且每次都一样。

**Agent 版本**，步骤由模型决定：

| 轮次 | 模型做了什么 | 为什么工作流做不到 |
| --- | --- | --- |
| 1 | 调 `queryRecentOrders` | 一样 |
| 2 | 发现有 3 笔订单，**反问用户是哪一双** | 这个分支没法预先写死 |
| 3 | 拿到答复，调 `checkRefundEligible` | 一样 |
| 4 | 符合条件，调 `createRefund` 并回复 | 一样 |

四轮模型调用，成本约 0.03 元，耗时 6 秒——**比工作流贵 15 倍，慢 7 倍**。

那到底该选哪个？看第 2 轮那个分支的占比：

- 如果 95% 的用户上周只买了一件东西，那它是个长尾。工作流加一条「查到多笔就转人工」的兜底，就能覆盖 95% 的量，剩下 5% 走人工，总成本仍然只有 Agent 版本的零头。
- 如果一半的用户都有多笔订单、而且还会追问「那运费退不退」「能不能换货」，分支组合爆炸，工作流就要写几十个 if，这时候 Agent 才真正划算。

**决定因素不是「哪个更先进」，是那些写不死的分支占多大比例。**

## 深化：判断要不要 Agent 的两个问题

做方案评审时，先用两个问题把范围框住：

1. **下一步是否取决于上一步的非枚举结果？** 如果流程能写死，用普通代码调用一次模型就够了。
2. **动作是否有副作用？** 写库、发消息、下单这类操作，先设计权限、幂等与人工确认，再谈自动化。

成本账同样要提前算：一次问答只有 1 次模型调用，ReAct 循环一轮可能调用 3～10 次。把**最大轮次、最大耗时、最大预算**同时写进停止条件，只限制轮次挡不住模型在两个工具之间反复横跳。

> [!TIP] 一个反例
> 「查一次接口 → 格式化 → 返回」看起来像 Agent，但步骤完全确定。把它做成 Agent，只会增加延迟、成本和不可复现性。

## 常见坑

1. **把 Agent 当更强的聊天机器人**：期待它「什么都能做」，却没有提供任何工具，结果只能编内容。
2. **循环没有停止条件**：模型在两个工具之间来回打转，账单悄悄上涨。
3. **忘记状态**：每轮都只发当前问题，模型「失忆」，反复问同样的信息。
4. **工具设计成万能函数**：一个 `doEverything(param)`，模型无法判断该传什么，见 [MCP 与工具生态](#/basic/mcp)。
5. **跳过评测**：只看一两次对话「感觉还行」，上线后才发现它经常调错工具。

## 自测题

> [!QUESTION] Agent 与一次问答最本质的差别是什么？
> 是否有一个由程序驱动的多轮循环，让模型根据上一步结果决定下一步；以及是否拥有能读数据、能产生副作用的工具。模型本身没有变强。

> [!QUESTION] 模型「调用了工具」这句话准确吗？
> 不准确。模型只输出工具调用请求（工具名 + 参数），真正执行的是你的代码，因此鉴权、校验、幂等都必须写在工具里。

> [!QUESTION] 为什么必须有停止条件？
> 模型可能误判而反复调用工具；最大轮次、最大耗时、最大预算能防止无限循环与费用失控。

> [!QUESTION] 什么情况下应该放弃 Agent 方案？
> 流程可预先写死、只需文本处理、延迟成本敏感、或动作不可逆且无法加人工确认时。
