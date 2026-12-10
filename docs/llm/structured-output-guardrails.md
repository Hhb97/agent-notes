---
level: 进阶
tags: [结构化输出, JSON schema, 输出校验, guardrail, 拒答, 兜底, 重试]
summary: 把「让模型返回 JSON」升级为可校验的输出工程：四级约束、输入/输出/工具三类护栏、拒答与兜底路径，以及校验失败时的有限重试策略。
---

# 结构化输出与护栏

> [!ABSTRACT] 一句话版本
> - 结构化输出有四个层级：**提示词约定 → schema 约束 → 类型映射 → 业务校验**，越往后越可靠。
> - **护栏分三层**：输入护栏（拦住不该进来的）、输出护栏（校验该出去的）、工具护栏（决定能不能执行）——最后一层才是权限边界。
> - 必须设计**拒答与兜底**：资料不足、校验失败、超预算时都要有确定行为，而不是硬给一个答案。
> - 校验失败可以有限重试，但**只重试可修正错误**，且计入预算与审计。

## 一、四级约束

| 级别 | 做法 | 可靠性 | 典型失败 |
| --- | --- | --- | --- |
| ① 提示词约定 | 「请返回 JSON，字段为…」 | 低 | 多一句客套话就解析失败 |
| ② schema 约束 | 请求里带 JSON schema / 响应格式要求 | 中高 | 字段缺失、类型漂移 |
| ③ 类型映射 | 框架把输出转成 Java 对象 / Pydantic 模型 | 高 | 复杂嵌套容易漏字段 |
| ④ 业务校验 | 检查值域、引用是否存在、是否与工具结果一致 | 最高 | — 这是最后一道 |

```text
模型文本 → 解析 → schema 校验 → 映射为对象 → 业务规则校验
                     ↓ 失败                    ↓ 失败
              有限重试（1～2 次）        拒答 / 降级 / 转人工
```

Spring AI 侧对应 `.entity(...)`，Python 侧对应 `output_type` + Pydantic，见 [工具调用与结构化输出](#/springai/tools) 与 [结构化输出、检索与评测](#/python/output-rag-eval)。

<figure class="fig">
<svg viewBox="0 0 760 215" class="dg" role="img" aria-label="输出处理流水线：模型文本经过解析、schema 校验、类型映射、业务校验，失败分支为有限重试或拒答降级">
<rect class="b1" x="20" y="70" width="110" height="46" rx="9"/><text class="ts" x="75" y="93" text-anchor="middle" dominant-baseline="middle">模型输出文本</text>
<rect class="b2" x="150" y="70" width="110" height="46" rx="9"/><text class="ts" x="205" y="93" text-anchor="middle" dominant-baseline="middle">解析 + schema</text>
<rect class="b3" x="280" y="70" width="110" height="46" rx="9"/><text class="ts" x="335" y="93" text-anchor="middle" dominant-baseline="middle">类型映射</text>
<rect class="b5" x="410" y="70" width="120" height="46" rx="9"/><text class="ts" x="470" y="93" text-anchor="middle" dominant-baseline="middle">业务规则校验</text>
<rect class="b1" x="570" y="70" width="170" height="46" rx="9"/><text class="ts" x="655" y="93" text-anchor="middle" dominant-baseline="middle">交付下游 / 展示</text>
<line class="l" x1="130" y1="93" x2="150" y2="93" marker-end="url(#arr)"/>
<line class="l" x1="260" y1="93" x2="280" y2="93" marker-end="url(#arr)"/>
<line class="l" x1="390" y1="93" x2="410" y2="93" marker-end="url(#arr)"/>
<line class="l" x1="530" y1="93" x2="570" y2="93" marker-end="url(#arr)"/>
<rect class="b4" x="150" y="150" width="240" height="44" rx="9"/>
<text class="t" x="270" y="172" text-anchor="middle" dominant-baseline="middle">失败：有限重试（可修正错误）</text>
<rect class="b4" x="410" y="150" width="240" height="44" rx="9"/>
<text class="t" x="530" y="172" text-anchor="middle" dominant-baseline="middle">失败：拒答 / 降级 / 转人工</text>
<line class="ld" x1="205" y1="116" x2="205" y2="150"/>
<line class="ld" x1="470" y1="116" x2="470" y2="150"/>
<text class="ts" x="380" y="206" text-anchor="middle">任何失败都要计入预算、日志与审计，不能静默吞掉</text>
</svg>
<figcaption>图 1：校验不是一步，而是一条带明确失败分支的流水线</figcaption>
</figure>

## 二、三类护栏

| 类型 | 拦什么 | 例子 | 局限 |
| --- | --- | --- | --- |
| **输入护栏** | 不该进入模型的请求 | 越权请求、超长输入、敏感信息、明显注入文本 | 不能替代权限判断 |
| **输出护栏** | 不该返回给用户的内容 | schema 校验、引用真实性、敏感字段脱敏、格式约束 | 校验格式不保证事实正确 |
| **工具护栏** | 不该被执行的动作 | 参数白名单、当前会话鉴权、写操作审批、幂等 | **唯一真正的权限边界** |

> [!CAUTION] 护栏叠加不等于安全
> 输入 / 输出护栏是降低误触发与减少泄漏的**辅助层**；模型仍可能绕过它们发出工具调用请求。是否执行必须由工具执行层基于当前登录身份决定，见 [评测、可观测与安全边界](#/basic/eval-safety)。

## 三、拒答与兜底

| 场景 | 期望行为 |
| --- | --- |
| 检索片段不足 / 不相关 | 「暂无可靠资料」并说明缺什么，不推测 |
| 工具不可用 | 明确告知暂无法查询，而不是编一个结果 |
| 输出校验反复失败 | 降级为「无法生成结构化结果」或转人工 |
| 超预算 / 超轮次 | 明确返回「未完成」，附已完成步骤 |
| 请求越权 | 直接拒绝并留审计告警 |

拒答要**写进系统提示 + 写进评测用例集**，否则改一次提示词就可能悄悄失效，见 [提示词工程](#/llm/prompt-engineering)。

## 例子：一天一万次调用，各级约束各失败几次

同一个抽取任务，四级约束分别跑一万次：

| 级别 | 格式错误次数 | 典型错误 | 处理成本 |
| --- | --- | --- | --- |
| 只在提示里要求 | 约 300 | 外面包了 ```json 代码块、末尾多一句解释 | 要写容错解析 |
| 带 schema 的接口 | 约 20 | 枚举值不在范围内、嵌套对象少一层 | 少量重试 |
| 加上失败重试 | 约 2 | 超长被截断，重试也救不回 | 走兜底 |
| 约束解码 | 接近 0 | — | 模型侧要支持 |

几个值得注意的地方：

**第一级那 300 次里，大半是「外面包了一层代码块」。** 这个错误有个很便宜的修法：解析前先剥掉 ```` ```json ```` 和 ```` ``` ````。加这三行代码，300 降到 80——比换一级约束划算得多。所以第一级也不是完全不能用，看你愿不愿意写那点容错。

**第二级那 20 次里，枚举值越界最常见。** schema 里写了 `status: "pending" | "done"`，模型返回 `"processing"`。这类错误重试基本能解决，但更好的做法是在提示里把枚举值的**含义**也写上——模型返回 `processing` 通常是因为它觉得这两个值都不贴切。

**第三级剩下的那 2 次是截断。** 输出太长撞上 `max_tokens`，JSON 在半截被切断。重试没用，因为还是会超。这一类要么调大上限，要么改成分批输出，要么接受走兜底。

所以真实的工程选择通常是：**第二级 + 剥代码块的容错 + 有限重试 + 明确的兜底分支**，而不是一路升到第四级。

## 四、失败重试策略

| 失败 | 是否重试 | 说明 |
| --- | --- | --- |
| 多输出了说明文字 | 是（1～2 次） | 把解析错误精简后回填，要求严格按 schema 输出 |
| 字段类型不符 | 是（有限次） | 明确给出期望类型 |
| 引用 ID 不存在 | 否 | 属于事实错误，应去掉引用或拒答 |
| 权限 / 安全校验失败 | **否** | 立即结束并告警 |
| 连续失败达到上限 | 否 | 转人工或降级，计入成本与审计 |

> [!TIP] 输出类型设计要克制
> 字段少、含义明确、避免深层嵌套与大量可选字段；复杂结果拆成多次调用。**类型校验保证格式，不保证事实**，业务校验不能省。

## 深化：四级约束的代价

从弱到强，约束手段大致分四级：自然语言要求 → 格式示例 → schema 校验 → 重试与兜底。越靠后越可靠，也越费工程。

关键细节：

- 校验失败后的重试要**把错误信息回灌**，让模型知道哪里不合要求；完全相同的重试通常得到相同的错误。
- 重试次数要设上限，超限就走兜底路径。
- 兜底值要明确：宁可返回「无法判断」，也不要返回一个合法但错误的结构。

> [!TIP] 区分两种失败
> 「格式不合法」是解析层问题，「字段值不合业务约束」是语义层问题。两者的重试提示词应该不同。

<figure class="fig">
<svg viewBox="0 0 760 314" class="dg" role="img" aria-label="图 2：四级结构化约束的可靠性与代价递增">
<text class="th" x="380" y="28" text-anchor="middle">四级约束，越往下越可靠也越贵</text>
<rect class="b1" x="40" y="62" width="190" height="34" rx="8"/>
<text class="ts" x="135" y="79" text-anchor="middle" dominant-baseline="middle">① 提示里要求 JSON</text>
<text class="ta" x="250" y="84">最便宜，也最不可靠</text>
<rect class="b2" x="40" y="108" width="190" height="34" rx="8"/>
<text class="ts" x="135" y="125" text-anchor="middle" dominant-baseline="middle">② 带 schema 的接口</text>
<text class="ta" x="250" y="130">多数模型支持，覆盖大部分场景</text>
<rect class="b3" x="40" y="154" width="190" height="34" rx="8"/>
<text class="ts" x="135" y="171" text-anchor="middle" dominant-baseline="middle">③ 解析失败就重试</text>
<text class="ta" x="250" y="176">兜住偶发，但要限次数和退避</text>
<rect class="b5" x="40" y="200" width="190" height="34" rx="8"/>
<text class="ts" x="135" y="217" text-anchor="middle" dominant-baseline="middle">④ 约束解码</text>
<text class="ta" x="250" y="222">几乎不会出格式错，但要模型侧支持</text>
<text class="ta" x="380" y="258" text-anchor="middle">大多数项目停在第二级就够，第四级留给真的不能出错的场景</text>
<rect class="bg" x="40" y="272" width="680" height="34" rx="9"/>
<text class="ts" x="380" y="289" text-anchor="middle" dominant-baseline="middle">别跳过第三级：再好的约束也会遇到超长输出被截断这种情况</text>
</svg>
<figcaption>图 2：四级不是四选一，第三级是另外三级共同的兜底</figcaption>
</figure>

## 常见坑

1. **手工 `json.loads` 模型输出**：格式漂移就崩，应升级到 schema + 类型映射。
2. **把所有失败都重试**：安全类失败被反复触发，还放大成本。
3. **没有拒答分支**：模型在没依据时只能编。
4. **把 guardrail 当鉴权**：提示词与输出校验都可被绕过。
5. **校验失败静默吞掉**：下游拿到残缺对象却无人知晓。
6. **输出类型过于复杂**：字段缺失率反而上升。

## 自测题

> [!QUESTION] 结构化输出的四级约束是什么？
> 提示词约定、schema 约束、类型映射、业务规则校验；可靠性依次提高，业务校验是最后一道。

> [!QUESTION] 为什么工具护栏才是真正的权限边界？
> 输入与输出护栏只影响进出模型的文本，模型仍可能发出工具调用请求；是否执行必须由工具层基于当前会话身份判断。

> [!QUESTION] 哪些输出失败适合有限重试？
> 可修正的格式类失败（多余说明文字、字段类型不符）；引用不存在、权限校验失败、连续失败达到上限都不应重试。

> [!QUESTION] 为什么拒答要同时写进提示词和评测集？
> 提示词提供退出路径，评测集防止后续改动把这条规则改没；两者缺一，模型在资料不足时容易重新变成「硬答」。
