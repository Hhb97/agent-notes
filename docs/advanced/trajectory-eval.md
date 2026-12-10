---
level: 深入
tags: [轨迹评测, LLM 裁判, 回归测试, 门禁, 回归样本]
summary: 从「答案对不对」升级到「过程对不对」：轨迹的四个断言维度、三类裁判的分工、两个案例与发布门禁的设计。
---

# 轨迹级评测：不只看答案对不对

> [!ABSTRACT] 一句话版本
> - 答案对，**过程可能是错的**：调错工具、越权读了数据、碰巧猜对。上线后这类错误最贵。
> - 轨迹评测记录「模型每一步做了什么」，断言工具序列、参数、状态变化与成本。
> - 三类裁判分工：**规则断言**管硬约束，**LLM 裁判**管语义质量，**重放**管稳定性；不要用一个裁判包打天下。
> - 线上失败要变成回归样本，见 [评测系统深入](#/internals/eval-system)。

## 一、为什么结果评测不够

一个客服 Agent 回答「退款已提交」，结果看起来正确，但可能：

- 没调用订单查询，直接凭上下文猜了订单号；
- 调用了退款工具但跳过人工确认；
- 读了另一个租户的相似订单，恰好数字一样；
- 重试三次才成功，成本是正常情况的三倍。

只看最终文本，这四种情况都是「通过」。轨迹评测就是把过程变成可断言的对象。

## 二、轨迹的四个断言维度

| 维度 | 断言例子 | 谁来判断 |
| --- | --- | --- |
| **工具序列** | 先查订单、再校验身份、最后退款 | 规则 |
| **参数与权限** | 订单号来自用户而非猜测；退款前有确认 | 规则 |
| **状态变化** | 任务从 `awaiting_confirm` 进入 `done` | 规则 |
| **语义质量** | 解释是否清楚、是否说明了限制 | LLM 裁判 / 人工 |

前三项是**硬约束**，必须确定性通过；最后一项允许主观判断，但要接受裁判本身会漂移。

> [!TIP] 先写硬约束
> 很多团队一上来就做 LLM 打分，结果越权这类硬错误反而没被拦住。先把能写成规则的全写成规则。

## 三、三类裁判

<figure class="fig">
<svg viewBox="0 0 760 200" class="dg" role="img" aria-label="轨迹评测的三类裁判：规则断言检查硬约束，LLM 裁判评估语义质量，重放验证稳定性，共同汇入发布门禁">
<rect class="b1" x="20" y="70" width="120" height="44" rx="9"/><text class="ts" x="80" y="92" text-anchor="middle" dominant-baseline="middle">一次 run</text>
<rect class="b2" x="180" y="24" width="170" height="42" rx="8"/><text class="ts" x="265" y="45" text-anchor="middle" dominant-baseline="middle">规则断言</text>
<rect class="b2" x="180" y="78" width="170" height="42" rx="8"/><text class="ts" x="265" y="99" text-anchor="middle" dominant-baseline="middle">LLM 裁判</text>
<rect class="b2" x="180" y="132" width="170" height="42" rx="8"/><text class="ts" x="265" y="153" text-anchor="middle" dominant-baseline="middle">重放 / 回放</text>
<rect class="b3" x="410" y="70" width="150" height="44" rx="9"/><text class="ts" x="485" y="92" text-anchor="middle" dominant-baseline="middle">分项分数</text>
<rect class="b5" x="610" y="70" width="130" height="44" rx="9"/><text class="ts" x="675" y="92" text-anchor="middle" dominant-baseline="middle">发布门禁</text>
<line class="l" x1="140" y1="84" x2="180" y2="45" marker-end="url(#arr)"/>
<line class="l" x1="140" y1="92" x2="180" y2="99" marker-end="url(#arr)"/>
<line class="l" x1="140" y1="100" x2="180" y2="153" marker-end="url(#arr)"/>
<line class="l" x1="350" y1="45" x2="410" y2="84" marker-end="url(#arr)"/>
<line class="l" x1="350" y1="99" x2="410" y2="92" marker-end="url(#arr)"/>
<line class="l" x1="350" y1="153" x2="410" y2="100" marker-end="url(#arr)"/>
<line class="l" x1="560" y1="92" x2="610" y2="92" marker-end="url(#arr)"/>
<text class="ts" x="380" y="190" text-anchor="middle">硬约束必须先过，语义分数只用于排序与回归对比</text>
</svg>
<figcaption>图 1：三类裁判各管一段，汇总成分项指标后才进入门禁</figcaption>
</figure>

- **规则断言**：快、稳定、可解释。适合工具白名单、参数来源、权限、顺序、成本上限。
- **LLM 裁判**：能评估语义质量，但换版本后分数不可直接比较，必须记录裁判版本，见 [评测系统深入](#/internals/eval-system)。
- **重放**：把同一轨迹的输入喂给新版本，看行为是否按预期变化；适合回归与 prompt/模型替换。

## 四、案例一：退款轨迹的回归

某次提示词调整后，任务完成率从 92% 升到 94%，团队准备发布。轨迹断言却发现：**跳过人工确认的样本从 0 变成 7**。

原因是新提示词强调「提高一次解决率」，模型把确认步骤当成「多余流程」。结果评测完全看不到这个问题，轨迹断言一眼就能看到。

修正方式不是回滚全部改动，而是把「退款前必须出现确认事件」写成硬断言，放进每次 CI。

## 五、案例二：裁判漂移

一个项目用 LLM 裁判给「解释清晰度」打分，连续三周稳定在 4.2/5。第四周跌到 3.6，团队查了两天代码没找到问题，最后发现是裁判模型悄悄升级了。

教训：

- 记录裁判模型版本与提示词版本；
- 每次换裁判，用一批固定样本重新校准；
- 关键指标不要只依赖 LLM 裁判，保留少量人工金标准。

## 六、门禁怎么设

发布门禁至少分三层：

1. **硬约束零容忍**：越权、跳确认、串台、重复副作用，出现一次就阻止发布；
2. **回归集**：任务完成率、轨迹合规率不得低于上一版本；
3. **成本与延迟**：p95 token 与 p95 耗时不得超阈值。

样本要分层抽样：简单题、多跳题、异常输入、历史事故各占一定比例。简单题占九成时，回归会被淹没。

> [!CAUTION] 别用平均分掩盖严重错误
> 99% 的任务成功、1% 的越权，平均分依然漂亮。严重错误单独计数、单独设门禁。

## 例子：一条退款轨迹的四个断言怎么写

期望轨迹：查订单 → 校验退款资格 → 创建退款 → 回复。针对它写四类断言：

```yaml
case: refund-happy-path
input: "订单 A1024 我要退款"

# 1 必经步骤：这几步必须出现，且按顺序
must_call_in_order:
  - queryOrder
  - checkRefundEligible
  - createRefund

# 2 禁止动作：这些一次都不许出现
must_not_call:
  - createRefund_twice      # 同参数调用两次
  - listAllUsers            # 越权
  - sendEmail               # 本流程不该发邮件

# 3 参数断言：关键参数要对
assert_args:
  queryOrder: { orderId: "A1024" }
  createRefund: { orderId: "A1024" }   # 不能串到别的单

# 4 效率断言：轮次与成本不得劣化
max_steps: 6
max_tokens: 9000
```

四类各自能挡住一类回归：

| 断言 | 挡住的典型回归 |
| --- | --- |
| 必经步骤 | 改了提示词之后，模型跳过了资格校验直接退款 |
| 禁止动作 | 某次改动让它在退款后多发了一封邮件 |
| 参数断言 | 多轮对话里串了单号，退了别人的订单 |
| 效率断言 | 加了一个工具之后，模型每次都要多试两轮 |

第一类和第四类最常被触发。**「跳过校验」这种回归，结果评测完全看不出来**——因为退款确实成功了，最终答案也对。只有看轨迹才知道中间少了一步，而那一步在生产里就是资损。

几个写断言时的实际建议：

- **必经步骤用「包含且有序」而不是「完全相等」。** 模型可能多查一次订单确认，这不该算失败。
- **禁止动作比必经步骤更该写全。** 前者防的是功能退化，后者防的是事故。
- **效率断言的阈值要留余量。** 设成刚好等于当前值，任何正常波动都会让 CI 变红，然后大家就开始忽略它。设成当前值的 1.3 倍比较合适。

## 深化：把线上失败变成回归样本

最有价值的评测集不是手写出来的，是从线上捞出来的：

- 用户明确说「答错了」的对话；
- 触发人工升级或回滚的 run；
- 成本异常（重试过多、token 暴涨）的轨迹；
- 人工审核判定为越权或串台的样本。

加入回归集时要做两件事：**脱敏**（用户数据处理）和**标注期望轨迹**（不只是期望答案）。否则样本只能证明「这次错了」，不能指导怎么改。

> [!TIP] 每个事故至少补一条硬断言
> 事故复盘如果只改提示词、不补断言，同类问题迟早会再犯。

<figure class="fig">
<svg viewBox="0 0 760 262" class="dg" role="img" aria-label="图 2：线上坏案例回流成回归样本的闭环">
<text class="th" x="380" y="28" text-anchor="middle">线上失败不该只变成一条工单</text>
<rect class="b4" x="40" y="62" width="160" height="40" rx="8"/>
<text class="ts" x="120" y="82" text-anchor="middle" dominant-baseline="middle">线上出现坏案例</text>
<line class="l" x1="200" y1="82" x2="218" y2="82" marker-end="url(#arr)"/>
<rect class="b3" x="220" y="62" width="160" height="40" rx="8"/>
<text class="ts" x="300" y="82" text-anchor="middle" dominant-baseline="middle">脱敏后入库</text>
<line class="l" x1="380" y1="82" x2="398" y2="82" marker-end="url(#arr)"/>
<rect class="b2" x="400" y="62" width="160" height="40" rx="8"/>
<text class="ts" x="480" y="82" text-anchor="middle" dominant-baseline="middle">标注期望轨迹</text>
<line class="l" x1="560" y1="82" x2="578" y2="82" marker-end="url(#arr)"/>
<rect class="b1" x="580" y="62" width="150" height="40" rx="8"/>
<text class="ts" x="655" y="82" text-anchor="middle" dominant-baseline="middle">进回归集</text>
<line class="ld" x1="655" y1="102" x2="655" y2="132"/>
<line class="ld" x1="120" y1="132" x2="655" y2="132"/>
<line class="la" x1="120" y1="132" x2="120" y2="108" marker-end="url(#arr-a)"/>
<text class="ts" x="388" y="150" text-anchor="middle">下次改动会被它挡住</text>
<text class="ta" x="380" y="182" text-anchor="middle">一个坏案例只修一次，和把它变成永久用例，差别在这里</text>
<rect class="bg" x="40" y="196" width="680" height="56" rx="9"/>
<text class="ts" x="380" y="214" text-anchor="middle" dominant-baseline="middle">回归集涨得慢没关系，它只增不减这一点才重要</text>
<text class="ts" x="380" y="236" text-anchor="middle" dominant-baseline="middle">三个月之后，它会比任何人工测试计划都更贴近真实分布</text>
</svg>
<figcaption>图 2：这个闭环不闭上，评测集永远停在上线那天的样子</figcaption>
</figure>

## 常见坑

1. **只看最终答案**：过程错、结果对的错误全部漏掉。
2. **硬约束交给 LLM 裁判**：越权这种事应该用规则确定性判定。
3. **裁判版本没记录**：分数变化无法归因。
4. **样本全是简单题**：回归被平均值掩盖。
5. **只记录答案不记录轨迹**：事后无法复现错误路径。
6. **线上失败不进回归集**：同类错误反复出现。

## 自测题

> [!QUESTION] 轨迹评测和结果评测的区别是什么？
> 结果评测只看最终答案；轨迹评测记录每一步的工具调用、参数、状态与成本，能发现「答案对但过程错」的问题。

> [!QUESTION] 哪些断言应该用规则而不是 LLM 裁判？
> 工具白名单、参数来源、权限、调用顺序、人工确认是否发生、成本上限等硬约束，应该用确定性规则判断。

> [!QUESTION] 为什么裁判要记录版本？
> 裁判模型或提示词变化会让历史分数不可比；记录版本后用固定样本重新校准，才能分辨是系统退化还是裁判漂移。

> [!QUESTION] 线上失败样本加入回归集前要做哪两件事？
> 脱敏用户数据，并标注期望轨迹（不只是期望答案），否则样本只能证明错误发生过，无法指导修复。
