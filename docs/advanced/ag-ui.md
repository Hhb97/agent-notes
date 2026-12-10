---
level: 深入
tags: [AG-UI, 事件流, 前端工具, 共享状态, 人工确认, 协议]
summary: AG-UI 用统一的事件流把 Agent 接进前端：RunAgentInput、状态快照与增量、前端工具、人工中断，以及共享状态并发编辑的坑。
---

# AG-UI：把 Agent 接进前端的事件流

> [!ABSTRACT] 一句话版本
> - MCP 管工具、A2A 管 Agent 互委托、**AG-UI 管 Agent 与用户界面之间怎么说话**。
> - 核心模型是「一次输入 + 一条双向事件流」：前端发 `RunAgentInput`，后端持续推送带类型的事件。
> - 事件覆盖运行生命周期、文本、工具调用、共享状态、推理进度、子代理等；**只有基础生命周期事件是必须的**，其余按需实现。
> - 前端工具让 Agent 能调用浏览器里的函数，但**安全边界也随之前移到用户浏览器**，见 [A2A](#/advanced/a2a-protocol) 对比。

## 一、为什么前端需要协议

自己接一个 Agent 到前端，迟早都要写这些东西：打字机输出、工具调用过程展示、共享状态同步、人工确认按钮、断线重连。每个团队各写一套，后端换个框架就全废。

AG-UI（Agent-User Interaction Protocol）把这些交互标准化。截至 2026 年已发布 1.0，规范以 JSON Schema 为准，多语言 SDK 由同一份 schema 生成；具体事件清单以官方规范为准。

> [!NOTE] 传输不绑定
> SSE、WebSocket、webhook 都可以。协议约定的是事件语义与顺序，不是具体传输方式。

## 二、输入与事件

前端发起一次运行时提供 `RunAgentInput`，通常包含：历史消息、**前端注册给 Agent 调用的工具**、当前共享状态、上下文信息。

后端返回的事件按用途大致分几类：

| 类别 | 代表事件 | 用途 |
| --- | --- | --- |
| 运行生命周期 | `RUN_STARTED` / `RUN_FINISHED` / `RUN_ERROR` | 标记一次运行的边界，必须实现 |
| 文本消息 | `TEXT_MESSAGE_START` / `_CONTENT` / `_END` | 流式逐字输出 |
| 工具调用 | `TOOL_CALL_START` / `_ARGS` / `_RESULT` | 把工具过程可视化 |
| 共享状态 | `STATE_SNAPSHOT` / `STATE_DELTA` / `MESSAGES_SNAPSHOT` | 前后端状态同步 |
| 推理与活动进度 | 推理事件、活动快照 / 增量 | 展示长任务在做什么 |
| 子代理 | 子代理开始 / 结束事件 | 归属嵌套任务的事件 |
| 透传 | 原始 / 自定义事件 | 扩展与调试 |

设计上有两个实用细节：

- **快照是复位按钮**：断线重连后先让后端发一次 `STATE_SNAPSHOT`，前端整体替换状态，再继续消费增量；
- **增量用 JSON Patch**：`STATE_DELTA` 描述路径级修改，避免每次传整份状态。

## 三、一次运行的事件时序

<figure class="fig">
<svg viewBox="0 0 760 205" class="dg" role="img" aria-label="AG-UI 一次运行：前端发送 RunAgentInput，后端依次推送运行开始、文本流、工具调用、状态更新、人工中断与运行结束事件">
<rect class="b1" x="20" y="70" width="120" height="44" rx="9"/><text class="ts" x="80" y="92" text-anchor="middle" dominant-baseline="middle">前端应用</text>
<rect class="b2" x="180" y="24" width="160" height="36" rx="8"/><text class="ts" x="260" y="42" text-anchor="middle" dominant-baseline="middle">RunAgentInput</text>
<rect class="b2" x="180" y="80" width="160" height="36" rx="8"/><text class="ts" x="260" y="98" text-anchor="middle" dominant-baseline="middle">文本流事件</text>
<rect class="b2" x="180" y="136" width="160" height="36" rx="8"/><text class="ts" x="260" y="154" text-anchor="middle" dominant-baseline="middle">工具 / 状态事件</text>
<rect class="b3" x="420" y="70" width="130" height="44" rx="9"/><text class="ts" x="485" y="92" text-anchor="middle" dominant-baseline="middle">Agent 后端</text>
<rect class="b5" x="600" y="24" width="140" height="36" rx="8"/><text class="ts" x="670" y="42" text-anchor="middle" dominant-baseline="middle">人工确认事件</text>
<rect class="b5" x="600" y="116" width="140" height="36" rx="8"/><text class="ts" x="670" y="134" text-anchor="middle" dominant-baseline="middle">RUN_FINISHED</text>
<line class="l" x1="140" y1="80" x2="180" y2="42" marker-end="url(#arr)"/>
<line class="la" x1="420" y1="80" x2="340" y2="98" marker-end="url(#arr-a)"/>
<line class="la" x1="420" y1="90" x2="340" y2="154" marker-end="url(#arr-a)"/>
<line class="l" x1="550" y1="80" x2="600" y2="42" marker-end="url(#arr)"/>
<line class="l" x1="550" y1="96" x2="600" y2="134" marker-end="url(#arr)"/>
<text class="ts" x="380" y="188" text-anchor="middle">人工确认：Agent 暂停 → 前端展示控件 → 用户响应 → 运行继续</text>
</svg>
<figcaption>图 1：前端不只是显示文本，也提供工具、状态和确认入口</figcaption>
</figure>

## 四、共享状态与并发编辑

这是最容易出隐蔽 bug 的地方。假设 Agent 正在给表格第 5 行写补丁，用户同时删了第 3 行：绝对路径 `/rows/4` 的补丁就会打到错误的行上。

处理办法：

- 关键增量前面加 JSON Patch 的 `test` 操作：先校验目标值，不匹配就整批失败；
- 基于版本号或预期状态做 CAS，而不是无条件应用；
- 重连时先 `STATE_SNAPSHOT` 整体复位，再消费后续增量。

> [!CAUTION] 不要让前端「智能修正」补丁
> 路径对不上时，前端自行猜测最近的行，会造成数据偶尔串行，而且极难复现。正确做法是拒绝补丁并请求新快照。

## 五、案例：图表生成页面

用户需求是「把这组数据画成折线图，标出异常点」。

1. 前端在 `RunAgentInput.tools` 里注册 `switchChartType`、`highlightPoint` 两个前端工具；
2. Agent 流出解释文本，同时发出工具调用事件；前端收到 `TOOL_CALL_START` 后本地执行，把结果用 `TOOL_CALL_RESULT` 回填；
3. Agent 据此继续修正文案，期间用 `STATE_DELTA` 更新共享的图表配置；
4. 涉及「导出并发送给团队」时，Agent 发出人工确认事件，前端弹窗，用户确认后才继续。

整个过程中后端不需要知道前端用的是哪种图表库。

## 六、什么时候不用

- 单页面、固定模型、只显示打字机效果的 Demo：直接写 SSE 更省事。
- 强内部系统，前后端同一团队、无需复用：协议带来的约束可能大于收益。
- 对事件顺序无法严格保证的场景：先解决后端稳定性，再接协议，否则客户端会不断收到乱序事件。

## 例子：一次图表生成，前端收到的事件流

用户说「把上季度销售额按地区画个柱状图」。前端依次收到：

```text
run.start          { runId }
text.delta         "好的，我先查一下数据"
tool.call.start    { name: "querySales", args: { quarter: "2024Q3" } }
tool.call.end      { rows: 24 }
text.delta         "拿到 24 条记录，现在画图"
tool.call.start    { name: "renderChart", args: { type: "bar", data: [...] } }
                   ← 这个工具在前端执行
state.patch        { chart: { type: "bar", series: [...] } }
tool.call.end      { ok: true }
text.delta         "华东地区最高，占 38%"
run.end            { tokens: 4200, cost: 0.012 }
```

几件只有看了这个流才清楚的事：

**一、`renderChart` 是前端工具。** 它没有走服务端——模型发出调用请求，前端自己执行，把图画在画布上。好处是不用把图表数据再传一轮、不用服务端渲染；代价是这次调用服务端的审计日志里没有。

**二、`state.patch` 和 `text.delta` 是两条独立的通道。** 文字在流式输出的同时，图表已经画出来了。如果只有一条文本流，用户要等模型把话说完才能看到图。

**三、`tool.call.start` 要在界面上显示。** 第一个工具查了 24 条数据花了 1.2 秒，这期间如果界面只是转圈，用户不知道发生了什么。把「正在查询销售数据」显示出来，同样的等待时间体感完全不同。

**四、`run.end` 带上成本。** 这不一定要给终端用户看，但内部工具里显示出来很有用——它让「这次对话花了多少」变成一个所有人都看得见的数，而不是月底账单上的一个总额。

事件设计上的一条经验：**每个事件都要能独立解释界面上该变什么**。`tool.call.start` 对应「显示一条正在执行」，`state.patch` 对应「更新画布」。如果某个事件需要前端去推断上下文才知道该干什么，那它的粒度就定错了。

## 深化：前端工具把安全边界前移了

后端工具跑在你的服务器上，前端工具跑在**用户的浏览器里**。这意味着：

- 前端工具必须白名单注册，不能让 Agent 动态声明；
- 工具参数要校验，不要直接 `eval` 或拼进 DOM；
- Agent 的输入可能被提示注入污染，所以「调用前端工具」本身就是一个需要授权的动作；
- 敏感操作（下载、上传、跳转、修改本地数据）要二次确认。

> [!TIP] 把前端工具当公共 API 设计
> 假设任何恶意输入都可能调到它，再决定参数校验与权限。

<figure class="fig">
<svg viewBox="0 0 760 290" class="dg" role="img" aria-label="图 2：后端工具与前端工具在安全边界上的差别">
<text class="th" x="380" y="28" text-anchor="middle">前端能提供工具，边界就前移到了浏览器</text>
<text class="ts" x="24" y="86" dominant-baseline="middle">后端工具</text>
<rect class="b2" x="100" y="62" width="150" height="44" rx="8"/>
<text class="ts" x="175" y="80" text-anchor="middle" dominant-baseline="middle">模型请求</text>
<text class="ts" x="175" y="98" text-anchor="middle" dominant-baseline="middle">服务端执行</text>
<line class="l" x1="250" y1="84" x2="268" y2="84" marker-end="url(#arr)"/>
<rect class="b2" x="270" y="62" width="200" height="44" rx="8"/>
<text class="ts" x="370" y="80" text-anchor="middle" dominant-baseline="middle">服务端有完整上下文</text>
<text class="ts" x="370" y="98" text-anchor="middle" dominant-baseline="middle">鉴权和审计都在这里</text>
<text class="ta" x="610" y="86" text-anchor="middle">边界清晰</text>
<line class="ld" x1="24" y1="120" x2="736" y2="120"/>
<text class="ts" x="24" y="166" dominant-baseline="middle">前端工具</text>
<rect class="b4" x="100" y="142" width="150" height="44" rx="8"/>
<text class="ts" x="175" y="160" text-anchor="middle" dominant-baseline="middle">模型请求</text>
<text class="ts" x="175" y="178" text-anchor="middle" dominant-baseline="middle">浏览器执行</text>
<line class="l" x1="250" y1="164" x2="268" y2="164" marker-end="url(#arr)"/>
<rect class="b4" x="270" y="142" width="200" height="44" rx="8"/>
<text class="ts" x="370" y="160" text-anchor="middle" dominant-baseline="middle">拿的是用户的身份</text>
<text class="ts" x="370" y="178" text-anchor="middle" dominant-baseline="middle">服务端看不到这次调用</text>
<text class="ta" x="610" y="166" text-anchor="middle">边界在客户端</text>
<text class="ta" x="380" y="222" text-anchor="middle">好处是能操作页面状态，代价是这次调用服务端审计不到</text>
<rect class="bg" x="40" y="236" width="680" height="46" rx="9"/>
<text class="ts" x="380" y="254" text-anchor="middle" dominant-baseline="middle">所以前端工具只放只读和纯界面操作，写操作留在服务端</text>
<text class="ts" x="380" y="274" text-anchor="middle" dominant-baseline="middle">真要让前端发起写操作，也得走服务端接口再鉴权一次</text>
</svg>
<figcaption>图 2：前端工具的方便和它的审计盲区，是同一件事</figcaption>
</figure>

## 常见坑

1. **只显示文本不处理工具事件**：用户看到「正在调用工具」，界面却毫无变化。
2. **增量补丁没有 test 校验**：用户并发编辑时会改错对象。
3. **断线后直接续消费增量**：状态缺了一截，界面和后端越差越远。
4. **前端工具无白名单**：模型被注入后调用任意浏览器函数。
5. **忽略未知事件**：老客户端遇到新事件直接报错，破坏向后兼容。
6. **人工确认没有超时**：任务永久停在等待状态，没有回收路径。

## 自测题

> [!QUESTION] AG-UI 解决什么问题？
> 标准化 Agent 与前端之间的交互：流式文本、工具调用展示、共享状态同步、人工确认和子代理事件，让一套后端服务多种前端。

> [!QUESTION] 为什么断线重连后要先发 STATE_SNAPSHOT？
> 断线期间可能漏掉若干增量事件，先整体替换状态再继续消费增量，才能避免界面与后端状态长期不一致。

> [!QUESTION] 前端工具为什么危险？
> 它在用户浏览器里执行，输入可能被提示注入污染；必须白名单注册、校验参数，敏感操作要二次确认。

> [!QUESTION] 共享状态并发编辑时如何避免补丁打错位置？
> 在增量前加 JSON Patch 的 test 操作校验目标值，不匹配就整批失败并请求新快照，不能让前端猜测最近位置。
