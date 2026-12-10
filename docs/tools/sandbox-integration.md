---
level: 进阶
tags: [工具执行层, 沙箱, 参数白名单, 幂等, 超时, 外部集成, 审计]
summary: 讲清工具执行层作为唯一权限边界要做的六件事，以及代码执行沙箱、外部系统集成的常见形态、失败回填与审计设计。
---

# 工具执行、沙箱与外部集成

> [!ABSTRACT] 一句话版本
> - **工具执行层是唯一真正产生副作用的地方**：鉴权、参数白名单、幂等、超时、沙箱、审计六件事集中在这里做。
> - 模型发来的参数一律**不可信**：身份从当前会话取，参数按白名单校验，权限在工具内部重新判断。
> - 执行代码 / 访问文件 / 发网络请求的能力必须放进**受限沙箱**（文件系统、网络、时间、资源配额）。
> - 外部集成优先走「只读、限量、可审计」的形态；失败要结构化回填，让模型能判断重试还是收尾。

## 一、执行层的六道检查

<figure class="fig">
<svg viewBox="0 0 760 215" class="dg" role="img" aria-label="工具执行层六道检查：身份鉴权、参数白名单、读写与审批、幂等、沙箱与超时、执行与审计">
<rect class="b4" x="20" y="60" width="105" height="46" rx="9"/><text class="ts" x="72" y="83" text-anchor="middle" dominant-baseline="middle">身份鉴权</text>
<rect class="b4" x="137" y="60" width="105" height="46" rx="9"/><text class="ts" x="189" y="83" text-anchor="middle" dominant-baseline="middle">参数白名单</text>
<rect class="b4" x="254" y="60" width="105" height="46" rx="9"/><text class="ts" x="306" y="83" text-anchor="middle" dominant-baseline="middle">读写 / 审批</text>
<rect class="b4" x="371" y="60" width="105" height="46" rx="9"/><text class="ts" x="423" y="83" text-anchor="middle" dominant-baseline="middle">幂等键</text>
<rect class="b4" x="488" y="60" width="105" height="46" rx="9"/><text class="ts" x="540" y="83" text-anchor="middle" dominant-baseline="middle">沙箱 / 超时</text>
<rect class="b2" x="605" y="60" width="135" height="46" rx="9"/><text class="ts" x="672" y="83" text-anchor="middle" dominant-baseline="middle">执行 + 审计</text>
<line class="l" x1="125" y1="83" x2="137" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="242" y1="83" x2="254" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="359" y1="83" x2="371" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="476" y1="83" x2="488" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="593" y1="83" x2="605" y2="83" marker-end="url(#arr)"/>
<rect class="bg" x="20" y="132" width="720" height="58" rx="10"/>
<text class="t" x="380" y="152" text-anchor="middle" dominant-baseline="middle">任一检查不通过 → 结构化拒绝（FORBIDDEN / INVALID_PARAM / NEED_APPROVAL）</text>
<text class="ts" x="380" y="176" text-anchor="middle">失败信息回填给模型，但不含堆栈、连接串、内部表结构</text>
</svg>
<figcaption>图 1：模型只能请求，能不能做由这条链决定</figcaption>
</figure>

| 检查 | 内容 | 若省略 |
| --- | --- | --- |
| 身份鉴权 | 从当前会话取 user_id / tenant_id，不信任模型传参 | 越权访问他人数据 |
| 参数白名单 | 类型、值域、长度、允许的表 / 路径 / 命令 | 注入与越权 |
| 读写分离与审批 | 写操作单独标记，敏感动作中断等待人工确认 | 误操作产生副作用 |
| 幂等 | 写工具带幂等键，重复请求返回同一结果 | 超时重试造成重复扣款 / 发送 |
| 沙箱与超时 | 代码执行、文件、网络、CPU / 内存、时间上限 | 资源耗尽、逃逸、拖垮服务 |
| 审计 | 调用方、工具名、参数摘要、结果、耗时、run_id | 出事无法还原 |

> [!CAUTION] 提示词不是权限控制
> 「请不要删除数据」只是降低误触发概率。模型受注入影响或判断失误时仍会发出调用请求；**拦截必须在执行层**，见 [评测、可观测与安全边界](#/basic/eval-safety)。

## 二、沙箱形态

| 能力 | 主要风险 | 限制手段 |
| --- | --- | --- |
| 代码执行 | 任意读写、网络外联、无限循环 | 独立进程 / 容器、只读文件系统、网络白名单、CPU / 内存 / 时间配额 |
| 文件访问 | 读到敏感目录 | 限定工作目录、路径规范化校验、禁止符号链接逃逸 |
| 数据库 | 写操作、全表扫描 | 只读账号、视图、静态校验、`LIMIT` 与超时，见 [Text-to-SQL 智能体架构](#/deep/case-text2sql) |
| HTTP 调用 | SSRF、数据外传 | 目标域名白名单、禁止内网地址、响应大小限制 |
| 外部 API | 重复副作用 | 幂等键、限流、重试退避 |

**沙箱的输出也要当数据**：执行结果里可能夹带指令文本，回填前做精简与结构化，见 [提示词工程](#/llm/prompt-engineering)。

<figure class="fig">
<svg viewBox="0 0 760 302" class="dg" role="img" aria-label="图 2：四种沙箱形态的隔离强度与各自挡得住的风险">
<text class="th" x="380" y="28" text-anchor="middle">隔离强度与代价，选一个够用的</text>
<rect class="b4" x="40" y="62" width="180" height="34" rx="8"/>
<text class="ts" x="130" y="79" text-anchor="middle" dominant-baseline="middle">同进程执行</text>
<text class="ta" x="240" y="84">几乎没有隔离，只适合可信代码</text>
<rect class="b3" x="40" y="104" width="180" height="34" rx="8"/>
<text class="ts" x="130" y="121" text-anchor="middle" dominant-baseline="middle">独立子进程</text>
<text class="ta" x="240" y="126">挡得住崩溃，挡不住读本机文件</text>
<rect class="b2" x="40" y="146" width="180" height="34" rx="8"/>
<text class="ts" x="130" y="163" text-anchor="middle" dominant-baseline="middle">容器</text>
<text class="ta" x="240" y="168">挡住文件和网络，但共享内核</text>
<rect class="b1" x="40" y="188" width="180" height="34" rx="8"/>
<text class="ts" x="130" y="205" text-anchor="middle" dominant-baseline="middle">微虚机</text>
<text class="ta" x="240" y="210">内核也隔离，启动慢、成本高</text>
<text class="ta" x="380" y="246" text-anchor="middle">先问要挡什么：误删文件、跑满 CPU、还是内核提权</text>
<rect class="bg" x="40" y="260" width="680" height="34" rx="9"/>
<text class="ts" x="380" y="277" text-anchor="middle" dominant-baseline="middle">超时和资源上限是四种形态都要配的，它和隔离强度无关</text>
</svg>
<figcaption>图 2：隔离强度按威胁选，不是越强越好</figcaption>
</figure>

## 三、外部系统集成模式

| 形态 | 适合 | 注意 |
| --- | --- | --- |
| 同进程调用业务 Service | 简单、低延迟 | 权限与事务复用现有体系（Spring AI 常见，见 [Spring AI 全景](#/springai/overview)） |
| 独立工具服务 | 多 Agent 复用、权限隔离 | 网络超时、鉴权传递、服务治理 |
| MCP Server | 跨语言 / 跨客户端复用 | 协议与能力协商，见 [MCP 协议深入](#/tools/mcp-deep) |
| 消息队列 / 异步任务 | 长耗时、可重试 | 需要 run_id、结果回传与状态查询 |
| 只读数据视图 | 报表 / 分析类 | 天然规避写风险 |

## 例子：一个「跑一段分析代码」的工具，要配哪些限制

需求：让助手能跑一段 Python 做数据分析。只给沙箱是不够的，要配的是一组数字：

| 限制项 | 配多少 | 不配会怎样 |
| --- | --- | --- |
| 执行超时 | 30 秒 | 一个 `while True` 占住一个容器 |
| 内存上限 | 512 MB | 一行 `[0] * 10**9` 把节点打满 |
| CPU 配额 | 1 核 | 挖矿脚本、死循环拖垮同机其他任务 |
| 磁盘写入 | 100 MB，且只能写 `/tmp` | 写满磁盘，或者改掉别的文件 |
| 网络 | 默认禁止，白名单放行 | 数据外带，或者当跳板机 |
| 进程数 | 32 | fork 炸弹 |
| 输出大小 | 64 KB | 一个 `print` 循环把上下文撑爆 |

最后一行最容易漏，而且它的后果很特别：**它不会打挂沙箱，而是会打挂你的 Agent**。模型执行了一段打印十万行的代码，这十万行要作为工具结果回填进上下文——于是这一轮直接超了窗口，整个会话崩掉。

几个实践上的细节：

- **超时要从外面计时，不能靠沙箱内部。** 进程卡死时它自己报不了超时。
- **「网络默认禁止」比看起来重要。** 分析任务九成九不需要联网，而一旦放开，沙箱的隔离价值就打了对折——代码跑不出来，数据可以传出去。
- **容器要一次性。** 每次执行起一个新的、跑完就销毁，而不是复用一个常驻容器。复用意味着上一次执行留下的文件和状态会被下一次看见，这既是安全问题也是正确性问题。

这组数字应该写在配置里而不是代码里，因为**它们需要按场景调**：内部开发者用的助手可以放宽到 5 分钟 2 GB，面向外部用户的必须收紧到 10 秒 256 MB。

## 四、失败与回填

| 情形 | 回填给模型什么 | 是否重试 |
| --- | --- | --- |
| 参数不合法 | `INVALID_PARAM` + 期望格式 | 有限次自纠正 |
| 权限拒绝 | `FORBIDDEN` + 通用说明 | 否，记告警 |
| 下游超时 | `UPSTREAM_ERROR` | 退避重试一次（仅幂等工具） |
| 需要审批 | `NEED_APPROVAL` + 暂停状态 | 等人确认后继续 |
| 执行成功 | 精简后的结构化结果 | — |

**所有路径都要计入预算与审计**；重试只针对可恢复错误，见 [可靠性、成本与评测门禁](#/deep/reliability-eval)。

## 深化：沙箱不是银弹

沙箱隔离的是文件系统、网络和进程权限，它挡不住「在授权范围内做错事」。

- 代码执行要设墙钟超时与输出配额，防止死循环刷屏把上下文撑爆。
- 外部系统优先用幂等键加回调确认，不要「调用返回成功」就认为业务已生效。
- 沙箱内产生的文件要标注生命周期，否则临时文件会越积越多。

> [!CAUTION] 别把沙箱当鉴权
> 沙箱里的进程仍然会以某个身份访问外部 API。身份与权限要在工具层校验，不能依赖沙箱边界。

## 常见坑

1. **信任模型传来的 user_id**：越权的主要来源。
2. **写工具无幂等键**：重试产生重复副作用。
3. **沙箱开着网络出口**：代码执行变成数据外传通道。
4. **错误回填带堆栈**：泄漏内部结构。
5. **所有错误都重试**：权限拒绝被反复触发。
6. **工具层没有 run_id**：无法把一次任务的各环节串起来。

## 自测题

> [!QUESTION] 为什么工具执行层是唯一真正的权限边界？
> 模型只发出调用请求，提示词与输出护栏都可被绕过；是否执行、以谁的身份执行、能执行多久，只有执行层能决定。

> [!QUESTION] 代码执行类工具至少要限制哪几类资源？
> 文件系统（只读 / 限定目录）、网络（白名单）、CPU 与内存、执行时间，以及可用的系统调用；否则容易造成逃逸或资源耗尽。

> [!QUESTION] 为什么权限拒绝类错误不能重试？
> 重试不会改变权限结果，只会放大风险与成本；应结构化回填、结束流程并留告警审计。

> [!QUESTION] 沙箱执行结果为什么也要精简和结构化？
> 结果会回填进上下文，既可能占用预算，也可能夹带提示注入文本；只保留模型需要的字段，并当作不可信数据。
