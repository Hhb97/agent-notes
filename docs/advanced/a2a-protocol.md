---
level: 深入
tags: [A2A, Agent 卡片, 任务委托, 互操作, 协议, 子代理]
summary: A2A 用 Agent Card、Task、Message 三个原语解决 Agent 之间的发现与委托；讲清一次跨 Agent 委托的时序、长任务状态机与信任边界。
---

# A2A：Agent 之间的任务委托协议

> [!ABSTRACT] 一句话版本
> - 三个协议各管一段：**MCP 管 Agent 用工具，A2A 管 Agent 找 Agent 并委托任务，AG-UI 管 Agent 与前端交互**，见 [AG-UI](#/advanced/ag-ui)。
> - A2A 的三个原语：**Agent Card**（我是谁、能做什么）、**Task**（有状态的工作单元）、**Message**（一次对话回合）。
> - 长任务靠任务状态机与流式更新，不靠客户端轮询。
> - A2A 定义「怎么说话」，**不定义信任**：签名卡片、最小权限和审计仍要自己做。

## 一、为什么需要 Agent 之间的协议

一个系统里出现多个团队、多个框架、多个厂商的 Agent 时，问题不再是「怎么调工具」，而是：

- 我怎么知道有哪些 Agent 可用、它们能做什么？
- 我怎么把一个目标委托出去，并知道它什么时候完成？
- 对面是另一家公司的服务，我怎么验证它的身份？

A2A（Agent2Agent）回答的正是这三件事。截至 2026 年，协议已发布 v1.0，并归入 Linux Foundation 旗下的 Agentic AI Foundation，与 MCP 同一治理体系；具体版本与支持情况以官方文档为准。

> [!NOTE] 和 MCP 的关系
> MCP 是 Agent 到工具的**垂直**集成；A2A 是 Agent 到 Agent 的**水平**协作。两者互补，不是替代关系，见 [MCP 协议深入](#/tools/mcp-deep)。

## 二、三个原语

| 原语 | 内容 | 类比 |
| --- | --- | --- |
| **Agent Card** | 一份 JSON 文档，通常位于 `/.well-known/agent-card.json`，声明身份、能力、技能与传输方式 | 名片 + 服务目录 |
| **Task** | 有状态的委托单元，经历 `submitted → working → input-required → completed / failed / canceled` | 工单 |
| **Message** | 任务中的一个回合，带角色与类型化内容（文本、文件、结构化数据） | 工单里的留言 |

v1.0 引入了对 Agent Card 的加密签名（JWS + 规范化 JSON），接收方可以验证这张卡片确实来自它声明的域名。**签名验证要做，否则「发现」阶段就能被伪造。**

> [!CAUTION] 能力声明不等于能力可靠
> Agent Card 说「支持退款」不代表它的权限、流程和你的合规要求一致。接入前仍要实测并做契约测试。

## 三、一次委托的时序

<figure class="fig">
<svg viewBox="0 0 760 215" class="dg" role="img" aria-label="A2A 委托时序：发现卡片、验证签名、创建任务、流式回传状态、必要时请求人工输入、最终完成">
<rect class="b1" x="20" y="52" width="120" height="44" rx="9"/><text class="ts" x="80" y="74" text-anchor="middle" dominant-baseline="middle">发起方 Agent</text>
<rect class="b2" x="180" y="20" width="180" height="38" rx="8"/><text class="ts" x="270" y="39" text-anchor="middle" dominant-baseline="middle">发现 Agent Card</text>
<rect class="b2" x="180" y="76" width="180" height="38" rx="8"/><text class="ts" x="270" y="95" text-anchor="middle" dominant-baseline="middle">验证签名与能力</text>
<rect class="b3" x="400" y="52" width="140" height="44" rx="9"/><text class="ts" x="470" y="74" text-anchor="middle" dominant-baseline="middle">接收方 Agent</text>
<rect class="b5" x="580" y="20" width="160" height="38" rx="8"/><text class="ts" x="660" y="39" text-anchor="middle" dominant-baseline="middle">Task 状态机</text>
<rect class="b5" x="580" y="76" width="160" height="38" rx="8"/><text class="ts" x="660" y="95" text-anchor="middle" dominant-baseline="middle">SSE / webhook 更新</text>
<line class="l" x1="140" y1="68" x2="180" y2="39" marker-end="url(#arr)"/>
<line class="l" x1="140" y1="82" x2="180" y2="95" marker-end="url(#arr)"/>
<line class="l" x1="360" y1="39" x2="400" y2="66" marker-end="url(#arr)"/>
<line class="l" x1="360" y1="95" x2="400" y2="82" marker-end="url(#arr)"/>
<line class="l" x1="540" y1="68" x2="580" y2="39" marker-end="url(#arr)"/>
<line class="l" x1="540" y1="80" x2="580" y2="95" marker-end="url(#arr)"/>
<rect class="bg" x="180" y="140" width="560" height="40" rx="9"/>
<text class="ts" x="460" y="160" text-anchor="middle" dominant-baseline="middle">input-required：委托方补信息或请用户确认，任务再继续</text>
<text class="ts" x="380" y="202" text-anchor="middle">对端只看到能力与消息，看不到彼此内部实现</text>
</svg>
<figcaption>图 1：发现是一次 GET，委托是一次消息，长任务靠状态更新而不是轮询</figcaption>
</figure>

注意 `input-required` 这个状态：它把「需要人来补一句」变成协议内的正式状态，而不是让任务悄悄超时失败。这对人工确认流程很关键。

## 四、长任务与流式更新

A2A 的任务是有状态的，接收方通过 SSE 或 webhook 推送状态变化，发起方不用反复轮询。这对跨组织、耗时几分钟的任务很重要。

实现上有三条经验：

- **任务 ID 要贯穿全链路**：日志、审计、重试都靠它关联；
- **状态更新可能乱序**：按版本号或时间戳排序，不要按到达顺序直接覆盖；
- **断线重连要能恢复**：重连后先取一次完整任务状态，再继续消费增量。

## 五、案例：客服 Agent 委托退款 Agent

客服 Agent 负责对话与身份核验，退款 Agent 属于另一个团队、部署在另一个域。

1. 客服 Agent 发现 `/.well-known/agent-card.json`，验证签名，确认支持退款与所需字段；
2. 创建 Task，传入订单号、用户令牌与委托原因；
3. 退款 Agent 校验权限后进入 `working`，发现超过免审额度，转入 `input-required`；
4. 客服 Agent 请用户在前端确认，把确认结果作为 Message 回传；
5. 退款执行完成，Task 变为 `completed`，双方各自留下审计记录。

要点：**权限校验发生在接收方**，发起方不能因为「对面说支持」就假定它有权执行。

## 六、落地边界

- **版本兼容**：宣称支持 A2A 不等于支持同一版本与同一组可选能力，接入前做契约测试。
- **身份与签名**：每次发现都验证卡片签名，长会话里也要重新校验，防止中途被替换。
- **最小权限**：委托只带当前任务需要的数据与令牌；敏感令牌短时效、可回收。
- **审计跨 Agent**：一次用户请求可能跨多个 Agent，日志要能用同一个 `trace_id` 串起来，见 [可观测性](#/engineering/observability)。

> [!CAUTION] 不要指望跨厂商「零改造接入」
> 协议解决的是通用语法，认证机制、扩展能力、计费模式仍有差异。先做小规模互通验证，再谈生产接入。

## 例子：一次跨团队委托，授权是怎么传的

客服 Agent（A 团队）要把退款交给退款 Agent（B 团队）。协议层面的握手只是开始：

```text
1. A 读 B 的 Agent Card
     GET https://refund.internal/.well-known/agent.json
     → { name, skills: ["refund.create"], auth: { type: "oauth2", scopes: [...] } }

2. A 拿着自己的服务身份去换一个 token
     scope = refund.create，并带上 on_behalf_of = 发起这次会话的用户

3. A 发起任务
     POST /tasks  { skill: "refund.create", input: { orderId, amount }, token }

4. B 校验三件事
     - token 有效，且 scope 包含 refund.create
     - on_behalf_of 里那个用户，确实拥有这笔订单
     - 金额在 A 被允许委托的额度内（比如单笔不超过 500）

5. B 执行，期间通过状态更新推进度；A 不轮询
```

第 4 步那三条**全都不在协议里**，是两个团队自己约定的。协议只保证第 1 和第 3 步能互通。

三条约定里最容易漏的是第二条。只校验「A 有 refund.create 权限」是不够的——那意味着 A 可以替**任何**用户发起退款。一旦 A 被提示注入，攻击者就能让它给别人的订单退款。所以 `on_behalf_of` 必须一路传到 B，并且**由 B 来校验这个用户和这笔订单的关系**，而不是信任 A 已经查过了。

第三条是额度。跨团队委托最现实的风险不是恶意，是 bug：A 的某次循环失控，连发了两百次退款请求。单笔额度加上频率限制，能把一次 bug 的影响从「赔了十万」压到「赔了五百，然后告警」。

**所以落地一个 A2A 对接，协议部分大概半天，这三条约定能讨论一周。** 这不是效率问题——它们定义的是「出了事谁负责」，本来就该慢慢谈。

## 深化：A2A 定义协议，不定义信任

协议只保证双方「说得懂」，不保证：

- 对面的 Agent Card 说的是真话（所以要验签名）；
- 对面执行的动作符合你的合规边界（所以要自己校验权限）；
- 对面返回的数据没有夹带指令（要当不可信输入处理）。

这三件事分别对应发现阶段、委托阶段和结果处理阶段。把信任检查放在这三个关口，而不是笼统地「相信协议」。

> [!TIP] 用同一份契约测所有外部 Agent
> 把身份、能力、权限、错误处理写成一组固定用例，接入任何新 Agent 前先跑一遍。

<figure class="fig">
<svg viewBox="0 0 760 282" class="dg" role="img" aria-label="图 2：A2A 协议定义了什么与没有定义什么">
<text class="th" x="380" y="28" text-anchor="middle">协议解决了「能连上」，没解决「该不该信」</text>
<rect class="bg" x="30" y="52" width="330" height="150" rx="10"/>
<text class="th" x="195" y="74" text-anchor="middle">协议定义了</text>
<text class="ts" x="195" y="104" text-anchor="middle">怎么发现对方的能力</text>
<text class="ts" x="195" y="128" text-anchor="middle">怎么发起和跟踪一个任务</text>
<text class="ts" x="195" y="152" text-anchor="middle">消息与状态的格式</text>
<text class="ta" x="195" y="180" text-anchor="middle">这些是互通问题</text>
<rect class="bg" x="400" y="52" width="330" height="150" rx="10"/>
<text class="th" x="565" y="74" text-anchor="middle">协议没定义</text>
<text class="ts" x="565" y="104" text-anchor="middle">对方该不该被信任</text>
<text class="ts" x="565" y="128" text-anchor="middle">它能代表谁去做事</text>
<text class="ts" x="565" y="152" text-anchor="middle">出了错算谁的</text>
<text class="ta" x="565" y="180" text-anchor="middle">这些要自己定</text>
<text class="ta" x="380" y="226" text-anchor="middle">跨团队、跨公司的委托，难的从来不是消息格式</text>
<rect class="bg" x="40" y="240" width="680" height="34" rx="9"/>
<text class="ts" x="380" y="257" text-anchor="middle" dominant-baseline="middle">所以落地第一件事是定授权模型，而不是先把协议跑通</text>
</svg>
<figcaption>图 2：右边那一列没定清楚，左边跑得再顺也不敢上生产</figcaption>
</figure>

## 常见坑

1. **不验证 Agent Card 签名**：发现阶段就能被伪造身份。
2. **把能力声明当授权凭据**：对面说支持，不代表它有权在你的系统里执行。
3. **按到达顺序处理状态更新**：乱序导致任务状态倒退。
4. **没有 input-required 的处理路径**：任务卡住，用户却不知道要补什么。
5. **跨 Agent 没有统一 trace_id**：出事后无法还原多跳链路。
6. **一次性传长期令牌**：委托范围超出任务需要，违反最小权限。

## 自测题

> [!QUESTION] MCP、A2A、AG-UI 各自解决什么问题？
> MCP 解决 Agent 调用工具，A2A 解决 Agent 之间发现与委托任务，AG-UI 解决 Agent 与前端的交互事件流。三者互补。

> [!QUESTION] A2A 的三个原语是什么？
> Agent Card（声明身份与能力）、Task（有状态的工作单元）、Message（任务中的一次对话回合）。

> [!QUESTION] 为什么 input-required 是重要的状态？
> 它把「需要人补信息或确认」变成协议内的正式状态，让任务能暂停等待输入再继续，而不是超时失败。

> [!QUESTION] 接入外部 Agent 时，签名验证够不够？
> 不够。签名只证明卡片来源，不证明对方有执行权限、不证明返回内容可信。仍需最小权限、输入校验和跨链路审计。
