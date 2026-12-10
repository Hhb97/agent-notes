---
level: 基础
tags: [概念映射, Spring AI, Python, ChatClient, LangGraph, 迁移, 对照表]
summary: 把 Spring AI 与 Python 生态里同一件事的不同叫法按五层排成对照表，说明两边心智模型的差异、最终发出的请求为什么是同一份，以及映射关系在哪三处会失效。
---

# Spring AI ↔ Python 概念映射

> [!ABSTRACT] 一句话版本
> - 两边解决的是**同一套问题**：调模型、给工具、带记忆、查资料、管流程、看链路。差别是包装方式与命名。
> - Spring AI 的心智模型是 **Bean + 自动配置 + 注解 + 接口抽象**；Python 侧是 **函数 + 显式循环 + 装饰器 / 类型模型**。
> - 最核心的对应：`ChatClient` ↔ 模型 SDK / Agent 对象；`Advisor` ↔ 中间件 / 回调钩子；`@Tool` ↔ 工具 schema；`VectorStore` ↔ retriever / 索引。
> - **两边最终发给模型的是同一份请求体**，所以调试起手式也相同：先把报文打印出来。
> - 映射不是处处成立：记忆语义、工具 schema 表达力、流式与工具调用的交错，这三处会失效。

> [!NOTE] 分工
> 本页只回答「同一件事两边各叫什么、心智模型差在哪」。具体怎么写见 [Spring AI 全景](#/springai/overview) 与 [Python 生态全景](#/python/overview)；「该选哪条栈」见 [选型与上线检查清单](#/compare/checklist)。

## 一、同一套原理，两套名字

<figure class="fig">
<svg viewBox="0 0 760 240" class="dg" role="img" aria-label="Spring AI 与 Python 生态的概念分别映射到同一套 Agent 通用原理">
<rect class="b2" x="20" y="40" width="210" height="150" rx="12"/>
<text class="th" x="125" y="66" text-anchor="middle">Spring AI（Java）</text>
<text class="ts" x="125" y="94" text-anchor="middle">ChatClient · Advisor</text>
<text class="ts" x="125" y="118" text-anchor="middle">@Tool · ChatMemory</text>
<text class="ts" x="125" y="142" text-anchor="middle">VectorStore · MCP starter</text>
<text class="ts" x="125" y="166" text-anchor="middle">Micrometer 观测</text>
<rect class="b5" x="530" y="40" width="210" height="150" rx="12"/>
<text class="th" x="635" y="66" text-anchor="middle">Python 生态</text>
<text class="ts" x="635" y="94" text-anchor="middle">SDK / Agent 对象 · 钩子</text>
<text class="ts" x="635" y="118" text-anchor="middle">装饰器 / schema · messages</text>
<text class="ts" x="635" y="142" text-anchor="middle">loader / retriever · MCP client</text>
<text class="ts" x="635" y="166" text-anchor="middle">tracing · OpenTelemetry</text>
<rect class="bg" x="270" y="70" width="220" height="90" rx="12"/>
<text class="th" x="380" y="96" text-anchor="middle">通用原理</text>
<text class="ts" x="380" y="120" text-anchor="middle">模型 · 工具 · 循环 · 状态</text>
<text class="ts" x="380" y="142" text-anchor="middle">上下文 · 检索 · 评测 · 护栏</text>
<line class="l" x1="230" y1="115" x2="270" y2="115" marker-end="url(#arr)"/>
<line class="la" x1="530" y1="115" x2="490" y2="115" marker-end="url(#arr-a)"/>
<text class="ts" x="380" y="216" text-anchor="middle">先掌握中间这层，两边的名字只是标签</text>
</svg>
<figcaption>图 1：换栈时不变的是中间那套原理</figcaption>
</figure>

## 二、概念映射表

按「一次调用会经过的五层」分组，比一张长表更容易记。

**① 调用与提示**

| 要做的事 | Spring AI | Python 生态 | 对应原理页 |
| --- | --- | --- | --- |
| 调一次模型 | `ChatModel` / `ChatClient` | 厂商 SDK / Agent 对象 | [Agent 是什么](#/basic/what-is-agent) |
| 组装提示词 | `.system()` `.user()` `.prompt()` | `messages` 列表 / 提示模板 | [术语速查](#/start/glossary) |
| 调用前后加逻辑 | `Advisor` 链 | 中间件 / 回调钩子 / 包装函数 | [ChatClient 与 Advisor](#/springai/chatclient) |
| 流式输出 | `.stream()` | 流式响应 / 异步迭代 | [ChatClient 与 Advisor](#/springai/chatclient) |
| 换模型 / 分级路由 | 换 starter 或 `ChatModel` 实现 | 换 client 或在路由层分流 | [模型选型与关键参数](#/llm/model-selection) |

**② 工具**

| 要做的事 | Spring AI | Python 生态 | 对应原理页 |
| --- | --- | --- | --- |
| 暴露工具 | `@Tool` + `MethodToolCallbackProvider` | 装饰器 / 字典 schema / Pydantic 模型 | [工具调用与结构化输出](#/springai/tools) |
| 外部工具复用 | MCP client / server starter | MCP client 库 | [MCP 与工具生态](#/basic/mcp) |
| 工具太多要筛选 | 业务代码里按场景裁剪工具清单 | 动态工具集 / 代码式调用 | [动态工具集](#/advanced/programmatic-tools) |
| 让模型执行代码 | 外部沙箱服务 | 外部沙箱服务 / 解释器工具 | [沙箱与代码执行](#/tools/sandbox-integration) |

**③ 上下文与检索**

| 要做的事 | Spring AI | Python 生态 | 对应原理页 |
| --- | --- | --- | --- |
| 结构化输出 | `.entity(OrderSummary.class)` | `output_type` + Pydantic 模型 | [结构化输出与护栏](#/llm/structured-output-guardrails) |
| 会话历史 | `ChatMemory` + 记忆 Advisor | `messages` / session / 状态 | [记忆系统](#/knowledge/memory-systems) |
| 文档检索 | 文档 ETL + `VectorStore` + 问答 Advisor | loader → embedding → 索引 → retriever | [上下文、记忆与 RAG](#/basic/context-rag) |
| 让模型决定检不检索 | 把检索器注册成一个工具 | 把 retriever 包成 tool | [Agentic RAG](#/advanced/agentic-rag) |

**④ 编排与协作**

| 要做的事 | Spring AI | Python 生态 | 对应原理页 |
| --- | --- | --- | --- |
| 显式流程编排 | 业务代码里组织循环 / 高层 Agent 抽象 | LangGraph `StateGraph` + checkpointer | [LangGraph](#/python/langgraph) |
| 暂停等人确认 | 业务代码实现中断点 | LangGraph `interrupt` / `needs_approval` | [评测、可观测与安全边界](#/basic/eval-safety) |
| 拆子任务给子代理 | 自己组织多个 `ChatClient` 调用 | 子图 / 子 Agent / handoff | [子代理与任务分解](#/advanced/subagents) |
| 跨服务委托任务 | 走 HTTP / 消息中间件，或 A2A | A2A 客户端 / 服务端 | [A2A 协议](#/advanced/a2a-protocol) |
| 把过程推给前端 | SSE / WebSocket 自己定协议 | AG-UI 等事件协议 | [AG-UI](#/advanced/ag-ui) |

**⑤ 工程化**

| 要做的事 | Spring AI | Python 生态 | 对应原理页 |
| --- | --- | --- | --- |
| 依赖与配置 | BOM + starter + `application.yml` | 虚拟环境 + 依赖文件 + 环境变量 | [Spring AI 全景](#/springai/overview) |
| 可观测 | Micrometer / Observation | tracing / OpenTelemetry | [可观测性](#/engineering/observability) |
| 看清一次运行的每一步 | 自己落执行记录 + 链路追踪 | 轨迹导出 / trace 回放 | [轨迹评测](#/advanced/trajectory-eval) |
| 超时、重试、线程池 | `RestClient` / `WebClient` 配置 | httpx / 异步客户端配置 | [交付与运维](#/engineering/delivery-ops) |

> [!NOTE] 不要强求一一对应
> 有些能力在一边是框架内建、另一边要自己写（例如检查点在 Spring AI 侧通常落到业务层）。这张表用于**建立直觉**，不是严格的 API 对照手册。

## 三、最终发出去的是同一份请求

对照表之所以成立，是因为两边包装得再不一样，**离开进程的那份 HTTP 报文结构是一样的**：模型名、`messages` 数组、`tools` 的 JSON Schema、`tool_choice` 与 `stream` 开关。框架负责把你写的东西翻译成它，翻译完差异就消失了。

<figure class="fig">
<svg viewBox="0 0 760 290" class="dg" role="img" aria-label="Spring AI 与 Python 最终发给模型的是同一份请求体">
<rect class="b2" x="20" y="48" width="180" height="62" rx="10"/>
<text class="tb" x="110" y="72" text-anchor="middle" dominant-baseline="middle">Spring AI</text>
<text class="tm" x="110" y="96" text-anchor="middle">ChatClient + @Tool</text>
<rect class="b5" x="20" y="150" width="180" height="62" rx="10"/>
<text class="tb" x="110" y="174" text-anchor="middle" dominant-baseline="middle">Python</text>
<text class="tm" x="110" y="198" text-anchor="middle">SDK + 工具 schema</text>
<rect class="bg" x="260" y="30" width="250" height="200" rx="12"/>
<text class="th" x="385" y="56" text-anchor="middle">同一份请求体</text>
<text class="tm" x="288" y="90">model</text>
<text class="tm" x="288" y="114">messages[]</text>
<text class="tm" x="288" y="138">tools[] schema</text>
<text class="tm" x="288" y="162">tool_choice · stream</text>
<text class="ts" x="385" y="200" text-anchor="middle">框架的差别到这里就结束了</text>
<rect class="b1" x="570" y="99" width="170" height="62" rx="10"/>
<text class="tb" x="655" y="123" text-anchor="middle" dominant-baseline="middle">模型服务</text>
<text class="ts" x="655" y="147" text-anchor="middle">只看报文，不看框架</text>
<line class="l" x1="200" y1="79" x2="260" y2="100" marker-end="url(#arr)"/>
<line class="l" x1="200" y1="181" x2="260" y2="160" marker-end="url(#arr)"/>
<line class="la" x1="510" y1="130" x2="570" y2="130" marker-end="url(#arr-a)"/>
<text class="ts" x="385" y="262" text-anchor="middle">调试第一步：把这份报文原样打印出来，两边通用</text>
</svg>
<figcaption>图 2：换栈换的是组装方式，不是发出去的东西</figcaption>
</figure>

> [!TIP] 一个通用的调试起手式
> 不管哪边，第一步都是**把实际发给模型的请求打印出来**：系统提示、历史、工具清单、检索片段。两边的大量「模型不听话」，根因都是它压根没收到那段内容。

## 四、心智模型的三个差异

| 维度 | Spring AI | Python 生态 |
| --- | --- | --- |
| 组装方式 | 依赖注入：Bean 由容器创建、自动配置生效 | 显式构造：对象与循环由你写 |
| 扩展点 | 接口 + 注解 + Advisor 链 | 函数 + 装饰器 + 回调 / 中间件 |
| 类型保障 | 编译期 Java 类型 + `.entity(...)` | Pydantic 运行时校验 + 类型标注 |
| 出问题先查 | 自动配置有没有生效、Advisor 顺序、Bean 是否注册 | 实际发出去的 `messages` 与工具 schema |
| 学习入口 | 「哪个 starter、哪个 Bean」 | 「这条循环长什么样」 |

## 五、两个迁移方向，各三件事

**Java → Python**：补上运行时校验，工具参数不再有编译器兜底；循环与停止条件要自己写，没有框架替你管；排查重点从「Bean 有没有生效」改成盯 `messages` 与工具 schema。

**Python → Java**：给每个工具补 DTO 与显式 schema，字典传参在 Java 侧站不住；接受「对象不是你 new 的」，排查从自动配置与 Bean 注册开始；Advisor 有明确的顺序语义，不能当成随手挂的回调。

两个方向共同要避免的三条，见 [核心循环与工具调用](#/basic/loop)：

1. **以为框架自动管循环与停止条件**：两边都要你决定何时停、超限怎么办。
2. **把提示词约束当权限控制**：`请谨慎` 不是鉴权，两边都必须把校验写进工具内部，见 [工具设计](#/tools/tool-design)。
3. **把「换栈」当成「换原理」**：RAG 仍是先检索再拼提示词，MCP 仍是工具协议，评测仍要固定用例。

## 例子：同一个功能，两套写法对照着看

需求：带记忆的问答，再挂一个工具。

**Python（以 Pydantic AI 为例）：**

```python
agent = Agent("qwen-plus", system_prompt="你是订单助手")

@agent.tool_plain
def query_order(order_id: str) -> dict:
    """按订单号查询订单"""
    return fetch(order_id)

result = agent.run_sync(q, message_history=history)
history = result.all_messages()
```

**Java（Spring AI）：**

```java
ChatClient client = builder
    .defaultSystem("你是订单助手")
    .defaultTools(new OrderTools())
    .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
    .build();
String answer = client.prompt().user(q).call().content();
```

逐项对上：

| 概念 | Python | Java |
| --- | --- | --- |
| 系统提示 | `system_prompt` | `.defaultSystem()` |
| 工具注册 | 装饰器 | `@Tool` 注解 + `.defaultTools()` |
| schema 生成 | 类型注解 | 方法签名 + 注解 |
| 记忆 | 手动传 `message_history` | `MessageChatMemoryAdvisor` |
| 横切逻辑 | 装饰器或中间件 | Advisor 链 |

**最大的心智差异在记忆那一行。** Python 侧通常是「你自己拿着历史，每次传进去」——显式、可控，但也意味着多线程或多会话时要自己管。Java 侧是「Advisor 替你从 ChatMemory 里取」——省事，但第一次用的人常常不知道历史是从哪来的，调试时要先搞清楚 Advisor 链。

**第二个差异是横切逻辑。** Python 的装饰器是函数级的，Java 的 Advisor 是链式环绕的——后者更像 AOP，顺序有意义（见 [ChatClient 与 Advisor](#/springai/chatclient)），前者更直接。

**但最终发出去的 HTTP 请求是同一份。** 两边拼出来的 messages 数组、tools 数组，字段名和结构完全一致。所以真遇到对不上的问题，最可靠的排查方式是**两边各打印一次最终请求体，直接 diff** ——这比对着两套 API 文档猜快得多。

## 深化：映射表在哪三处会失效

对照表在「角色」层面成立，但有三处两边的**语义**真的不同，照着表直接搬会出问题。

**① 记忆的隔离与淘汰语义不同。** 两边都叫「记忆」，但默认行为差别很大：Spring AI 的 `ChatMemory` 常见实现是进程内按 conversationId 存，重启即失；Python 侧的状态往往挂在图的 checkpointer 上，换一种 checkpointer 行为就变。迁移时必须显式回答三个问题——**存哪、按什么键隔离、超长怎么淘汰**——而不是假设对面有同样的默认值。多实例部署下这三个问题会直接变成串话事故，见 [高并发下的会话记忆](#/knowledge/memory-at-scale)。

**② 工具 schema 的表达力不对等。** Java 的 DTO 能表达的约束（嵌套泛型、枚举、金额精度）和 Pydantic 能表达的并不完全重合，而两边最终都要降级成一份 JSON Schema 发给模型。**能被模型看见的只有降级后的那份**：Java 侧的 `List<Map<String, Object>>` 到了 schema 里往往只剩一个模糊的 object，模型自然传错参。反过来 Pydantic 的联合类型与自定义校验器，迁到 Java 要拆成多个重载方法或显式类型字段。

**③ 流式与工具调用的交错方式不同。** 开了 `stream` 之后，工具调用的参数是分片到达的，要拼完整才能执行。Spring AI 在 `.stream()` 路径上对工具调用的处理与阻塞路径并不等价，Python 各 SDK 的分片事件格式也各不相同。**先用非流式把工具链跑通，再加流式**，否则很难分清是模型没调对工具，还是分片没拼对。

## 常见坑

- **按名字猜能力**：名字相似不代表行为一致（例如两边「记忆」的默认存储与隔离方式不同）。
- **忽略版本**：两边框架都在快速迭代，映射表只描述角色，不保证具体类名。
- **横向对比过早**：还没吃透一条栈就对照，容易把两边名字记混；建议顺序见 [学习大纲与路线](#/start/outline)。
- **照抄另一边的抽象层级**：把 Spring 的 Advisor 概念硬套到一个十行 Python 脚本上，只会增加复杂度。

## 自测题

> [!QUESTION] `Advisor` 在 Python 侧大致对应什么？
> 对应中间件 / 回调钩子 / 包装函数这类「在模型调用前后统一插入逻辑」的机制，而不是某个固定类。

> [!QUESTION] 两边调试的第一步为什么相同？
> 因为无论框架怎么包装，离开进程的都是同一份报文：模型名、messages、tools 的 JSON Schema、tool_choice 与 stream。先打印实际请求，才能区分「没收到」和「没听懂」。

> [!QUESTION] 从 Python 迁到 Spring AI，最需要改变的心智模型是什么？
> 从「显式构造对象与循环」转为「Bean 由容器创建、靠 starter 自动配置与注解注册」，排查重点变成配置是否生效、Bean 是否注册、Advisor 顺序是否正确。

> [!QUESTION] 概念映射在哪三处会失效？
> 记忆的隔离与淘汰语义、工具 schema 降级后的表达力、流式下工具调用分片的拼装方式。这三处要按目标栈重新设计，不能照搬。

> [!QUESTION] 为什么说「能被模型看见的只有降级后的 schema」？
> 不管源语言的类型多丰富，发出去的只有一份 JSON Schema。源类型里表达不进 schema 的约束（泛型、精度、自定义校验）对模型不存在，必须在工具内部再校验一次。
