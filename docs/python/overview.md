---
level: 基础
tags: [Python, LangChain, LangGraph, LlamaIndex, Pydantic AI, OpenAI Agents SDK, 选型]
summary: 给 Python 侧框架画一张分层地图，说明各自管哪一层、什么时候根本不需要框架，并给出按问题复杂度递进的选型方法。
---

# 生态地图与选型

> [!ABSTRACT] 一句话版本
> - Python 是 AI 生态最密集的语言，代价是**选择太多**。初学者最容易犯的错：还没写过一个循环，就先花一周挑框架。
> - 分层看：**模型 SDK**（发请求）→ **组件库**（模型 / 检索器 / 工具集成）→ **编排运行时**（状态图、检查点）→ **高层封装**（现成 Agent 骨架）。
> - **LangGraph 是底层状态编排层，高层 `create_agent` 之类的封装构建在它之上**；LlamaIndex 偏检索，Pydantic AI 偏类型安全，OpenAI Agents SDK 偏快速上手。
> - 选型只需回答两个问题：**控制流有多复杂？要不要跨厂商可移植？**

> [!NOTE] 版本背景
> 核对时间 2026-11：LangChain / LangGraph 已进入 1.x 时代，各库仍在快速迭代。本页描述的是**分工与定位**，具体 API 与包名以官方文档为准。

## 一、分层地图

<figure class="fig">
<svg viewBox="0 0 760 280" class="dg" role="img" aria-label="Python Agent 生态分层：模型 SDK、组件库、编排运行时、高层封装与横切工具">
<rect class="bg" x="20" y="20" width="720" height="54" rx="10"/>
<text class="tb" x="36" y="40">高层封装</text>
<rect class="b1" x="150" y="30" width="166" height="34" rx="7"/><text class="ts" x="233" y="47" text-anchor="middle" dominant-baseline="middle">create_agent / Deep Agents</text>
<rect class="b1" x="324" y="30" width="150" height="34" rx="7"/><text class="ts" x="399" y="47" text-anchor="middle" dominant-baseline="middle">OpenAI Agents SDK</text>
<rect class="b1" x="482" y="30" width="112" height="34" rx="7"/><text class="ts" x="538" y="47" text-anchor="middle" dominant-baseline="middle">Pydantic AI</text>
<rect class="b1" x="602" y="30" width="122" height="34" rx="7"/><text class="ts" x="663" y="47" text-anchor="middle" dominant-baseline="middle">CrewAI</text>
<rect class="bg" x="20" y="86" width="720" height="54" rx="10"/>
<text class="tb" x="36" y="106">编排运行时</text>
<rect class="b2" x="150" y="96" width="200" height="34" rx="7"/><text class="ts" x="250" y="113" text-anchor="middle" dominant-baseline="middle">LangGraph（状态图 · 检查点）</text>
<text class="ts" x="380" y="113" dominant-baseline="middle">负责显式状态、分支、暂停恢复与人工审批</text>
<rect class="bg" x="20" y="152" width="720" height="54" rx="10"/>
<text class="tb" x="36" y="172">组件与集成</text>
<rect class="b3" x="150" y="162" width="150" height="34" rx="7"/><text class="ts" x="225" y="179" text-anchor="middle" dominant-baseline="middle">LangChain 集成包</text>
<rect class="b3" x="312" y="162" width="150" height="34" rx="7"/><text class="ts" x="387" y="179" text-anchor="middle" dominant-baseline="middle">LlamaIndex 检索</text>
<text class="ts" x="480" y="179" dominant-baseline="middle">模型适配 · 文档加载 · 向量库 · 工具集</text>
<rect class="bg" x="20" y="218" width="720" height="48" rx="10"/>
<text class="tb" x="36" y="238">模型层</text>
<text class="ts" x="150" y="238" dominant-baseline="middle">各厂商原生 SDK：发请求 · 收响应 · 处理工具调用报文</text>
</svg>
<figcaption>图 1：上层依赖下层，但你可以从最底层直接开始</figcaption>
</figure>

## 二、各管一层

| 名字 | 本质 | 适合 | 不适合 |
| --- | --- | --- | --- |
| **模型厂商原生 SDK** | 发请求、收响应、处理工具调用报文 | 学习原理、极简任务 | 流程复杂后样板代码爆炸 |
| **LangChain** | 组件与集成库，并提供高层 Agent 封装 | 需要大量现成集成 | 只想写十行代码时 |
| **LangGraph** | 底层**状态图编排运行时**：节点、边、检查点、中断 | 长流程、暂停恢复、人工审批 | 简单一问一答 |
| **LlamaIndex** | 以**检索 / RAG** 为中心的文档索引与查询 | 知识库问答为主 | 与检索无关的任务 |
| **Pydantic AI** | 类型安全的轻量 Agent 库 | 重视类型检查与可测试性的工程 | 需要庞大集成生态 |
| **OpenAI Agents SDK** | 轻量原语：Agent、handoff、guardrail、tracing | 已深度使用 OpenAI、追求快速上手 | 强要求多厂商可移植 |
| **CrewAI / AutoGen** | 多智能体角色协作 | 探索多角色分工 | 单 Agent 就能搞定的任务 |

> [!TIP] 一条经验法则
> **能用一个循环解决的，别上图；需要暂停、回放、人工确认时，才上 LangGraph。** 大多数看起来需要多 Agent 的任务，其实是一个工具设计良好的单 Agent。

## 三、按两个问题选型

| 问题 | 答案 | 建议 |
| --- | --- | --- |
| 控制流有多复杂？ | 单个循环、几步就结束 | 裸 SDK 或 Pydantic AI / OpenAI Agents SDK |
| | 有分支、成环、长任务、要人工审批 | [LangGraph](#/python/langgraph) |
| 要不要跨厂商可移植？ | 不在意，深度绑定一家 | 该厂商的 Agents SDK 最省事 |
| | 在意，未来可能换模型 | 模型无关的库 + 统一适配层 |
| 任务以什么为主？ | 查文档、知识库 | LlamaIndex 或自己搭检索 |
| | 调接口、执行动作 | 工具调用 + 循环即可 |

**别在挑框架上花一周**：先用 [不用框架的最小 Agent 循环](#/python/minimal-loop) 把原理跑通，再按上面两个问题做选择，依据会清楚得多。

<figure class="fig">
<svg viewBox="0 0 760 272" class="dg" role="img" aria-label="图 2：用两个问题判断该手写循环还是上框架">
<text class="th" x="380" y="28" text-anchor="middle">两个问题就能定下用不用框架</text>
<rect class="b1" x="250" y="56" width="260" height="36" rx="8"/>
<text class="ts" x="380" y="74" text-anchor="middle" dominant-baseline="middle">需要暂停、恢复、人工审批吗</text>
<line class="la" x1="430" y1="92" x2="600" y2="120" marker-end="url(#arr-a)"/>
<rect class="b5" x="500" y="124" width="240" height="40" rx="8"/>
<text class="ts" x="620" y="138" text-anchor="middle" dominant-baseline="middle">需要</text>
<text class="ts" x="620" y="154" text-anchor="middle" dominant-baseline="middle">上图编排，比如 LangGraph</text>
<line class="la" x1="330" y1="92" x2="180" y2="120" marker-end="url(#arr-a)"/>
<rect class="b1" x="40" y="124" width="280" height="36" rx="8"/>
<text class="ts" x="180" y="142" text-anchor="middle" dominant-baseline="middle">工具很多、流程会分叉吗</text>
<line class="la" x1="120" y1="160" x2="90" y2="192" marker-end="url(#arr-a)"/>
<rect class="b2" x="30" y="196" width="220" height="40" rx="8"/>
<text class="ts" x="140" y="210" text-anchor="middle" dominant-baseline="middle">是</text>
<text class="ts" x="140" y="226" text-anchor="middle" dominant-baseline="middle">轻量框架，省掉样板</text>
<line class="la" x1="240" y1="160" x2="300" y2="192" marker-end="url(#arr-a)"/>
<rect class="b3" x="270" y="196" width="220" height="40" rx="8"/>
<text class="ts" x="380" y="210" text-anchor="middle" dominant-baseline="middle">否</text>
<text class="ts" x="380" y="226" text-anchor="middle" dominant-baseline="middle">手写循环就够了</text>
<text class="ta" x="380" y="258" text-anchor="middle">从最底层开始，等真的被样板代码烦到了再上框架</text>
</svg>
<figcaption>图 2：先回答这两个问题，再去比较框架的功能清单</figcaption>
</figure>

## 四、环境与依赖

```bash
# 概念示意：每个项目独立虚拟环境
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install <按所选框架>
```

- 依赖锁定到文件中，保证评测和复现时环境一致。
- API Key 放环境变量，不写进 notebook、脚本或仓库。
- Jupyter 适合探索，但正式代码建议放进模块，方便测试与版本管理。

## 例子：同一个需求，三层分别要写多少代码

需求：一个能查订单、能记住上下文的助手。

**只用模型 SDK（最底层）：**

```text
要自己写的：消息列表管理、工具 schema 生成、工具分发、
            结果回填、停止条件、重试、日志
大约         150 到 250 行
```

全是样板，但每一行你都知道它在干什么。调试时不用猜框架做了什么。

**用轻量框架（中间层）：**

```text
要自己写的：工具函数本身、系统提示、几行装配
大约         40 到 60 行
省掉的       schema 自动从类型注解生成、循环与回填由框架管
```

**用图编排框架（上层）：**

```text
要自己写的：节点函数、状态定义、边的条件、检查点存储配置
大约         80 到 120 行
多出来的     状态 schema、reducer、检查点后端
换来的       暂停恢复、人工审批、分支可视化
```

有意思的是第三行**代码量反而比中间层多**。图编排不是更省事，它是用更多的结构换来了「能中断」这个能力。如果你不需要中断，这些结构就是纯成本。

一条很实际的路线：**第一个 Agent 用最底层写**。两百行不算多，而且走完一遍之后，你对「框架到底替你做了什么」会有具体的认识——后面选框架时就不会被功能清单牵着走。等到第三、第四个 Agent，样板代码确实烦了，再往上走一层。

反过来，一上来就用图编排框架的常见后果是：出了问题不知道是自己写错了还是框架行为不符预期，而这两者的排查方式完全不同。

## 深化：什么时候才值得上框架

从裸循环升级到框架的信号很明确：你开始手写状态持久化、并行工具分发、断点恢复和人工审批，而且这些代码开始变复杂。

- 框架的价值用「少写了多少重复代码」衡量，不用「名气多大」衡量。
- 抽象越厚，升级时你要处理的兼容变化越多。
- 概念在栈之间是可迁移的：工具 schema、停止条件、上下文预算，换框架之后仍然存在。

> [!NOTE] 先跑通裸循环
> 没写过最小循环就直接上框架，出问题时很难判断是框架行为还是原理没想清。

## 常见坑

> [!WARNING] 五个高频问题
> - **先挑框架后写循环**：遇到问题分不清是框架还是原理。
> - **把 LangChain 和 LangGraph 当二选一**：一个是组件与高层封装，一个是底层编排运行时，常一起用。
> - **一个服务混用两个 Agent 框架**：概念、状态、追踪各自一套，排查成本翻倍。
> - **为简单任务上图**：节点、边、reducer 的学习成本超过了收益。
> - **只看星标选型**：框架流行度不等于和自己任务的契合度。

## 自测题

> [!QUESTION] LangChain 与 LangGraph 的分工是什么？
> LangGraph 是底层状态图运行时，负责显式状态、分支、检查点与中断；LangChain 提供组件集成，并在此之上提供 `create_agent` 这类高层封装。

> [!QUESTION] 什么时候根本不需要框架？
> 任务只是一个循环加少量工具、流程可预判时，裸 SDK 更直接、依赖更少、也更容易排查。

> [!QUESTION] 为什么建议先手写一次最小循环？
> 因为所有框架都在包装同一条「问模型 → 调工具 → 回填 → 再问」的循环；理解它之后，才知道框架替你省了什么。

> [!QUESTION] LlamaIndex 适合什么任务？
> 以文档索引、检索、知识库问答为主的任务；若核心是调接口执行动作，用工具调用与循环更合适。
