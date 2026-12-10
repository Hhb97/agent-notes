---
level: 深入
tags: [Agentic RAG, 检索路由, 自我纠错, 多跳问答, 评测]
summary: 从「一次检索一次生成」升级到让模型决定检索什么、何时继续、何时停：四个控制点、循环写法、成本账与两个案例。
---

# Agentic RAG：让模型决定检索什么、何时停

> [!ABSTRACT] 一句话版本
> - 传统 RAG 只做一次检索；**Agentic RAG 把检索变成模型可调用的工具**，让模型决定查什么、查几次、什么时候停。
> - 四个控制点：**路由、查询改写、结果自评、纠错重查**。每个控制点都能单独评测，别一锅端。
> - 收益来自多跳问题；代价是延迟、token 和更多失败路径，所以必须有**停止条件与预算上限**。
> - 检索过程本身要进入 [轨迹级评测](#/advanced/trajectory-eval)，只看最终答案会掩盖很多问题。

## 一、传统 RAG 的天花板

一次检索一次生成，在三类问题上会明显失效：

| 问题类型 | 表现 | 根因 |
| --- | --- | --- |
| 查询歧义 | 用户问「它的最新版本」，检索到三款产品 | 查询词缺上下文，单次检索无法消歧 |
| 多跳问题 | 先查产品 → 再查版本 → 再查兼容表 | 一次检索拿不到跨文档的依赖链 |
| 信息冲突 | 新旧两份文档都被召回，答案自相矛盾 | 没有版本判断与来源裁决 |

解法不是把 top-k 调大。top-k 越大，噪声越多，模型更容易被无关片段带偏。

## 二、四个可以独立开关的控制点

| 控制点 | 做什么 | 什么时候值得加 |
| --- | --- | --- |
| **路由** | 判断问题要不要检索、检索哪个库 | 有知识库、工具库、业务库多个来源时 |
| **改写** | 把口语问题改写成检索友好的查询 | 用户说法与文档术语差异大时 |
| **自评** | 判断召回片段是否足以回答 | 长文档、片段质量不稳定的场景 |
| **纠错重查** | 换关键词、换库、分解子问题再查 | 多跳或前一轮明显不充分时 |

关键是**每个控制点单独做实验**。四个一起上，效果好坏无法归因。

> [!TIP] 先量「该有的片段有没有进来」
> 检索命中率是上限，生成质量只是逼近这个上限。命中率不达标时，先调切分和检索，别急着让模型多想几轮。

## 三、循环怎么写

把检索封装成一个工具，外层用一个受控循环：

```text
question → 判断是否需要检索
         → 生成查询 → 检索 → 自评
         → 不足则改写/分解 → 再检索
         → 足够则生成答案（附来源）
```

<figure class="fig">
<svg viewBox="0 0 760 210" class="dg" role="img" aria-label="Agentic RAG 循环：问题先路由，检索后自评，不足则改写重查，达到停止条件后生成答案">
<rect class="b1" x="20" y="62" width="110" height="44" rx="9"/><text class="ts" x="75" y="84" text-anchor="middle" dominant-baseline="middle">用户问题</text>
<rect class="b2" x="160" y="62" width="120" height="44" rx="9"/><text class="ts" x="220" y="84" text-anchor="middle" dominant-baseline="middle">路由 / 改写</text>
<rect class="b3" x="310" y="62" width="120" height="44" rx="9"/><text class="ts" x="370" y="84" text-anchor="middle" dominant-baseline="middle">检索工具</text>
<rect class="b5" x="460" y="62" width="120" height="44" rx="9"/><text class="ts" x="520" y="84" text-anchor="middle" dominant-baseline="middle">充分性自评</text>
<rect class="b2" x="610" y="62" width="130" height="44" rx="9"/><text class="ts" x="675" y="84" text-anchor="middle" dominant-baseline="middle">生成 + 来源</text>
<line class="l" x1="130" y1="84" x2="160" y2="84" marker-end="url(#arr)"/>
<line class="l" x1="280" y1="84" x2="310" y2="84" marker-end="url(#arr)"/>
<line class="l" x1="430" y1="84" x2="460" y2="84" marker-end="url(#arr)"/>
<line class="l" x1="580" y1="84" x2="610" y2="84" marker-end="url(#arr)"/>
<line class="la" x1="520" y1="106" x2="520" y2="146" marker-end="url(#arr-a)"/>
<rect class="b5" x="380" y="146" width="150" height="38" rx="8"/><text class="ts" x="455" y="165" text-anchor="middle" dominant-baseline="middle">换词 / 分解子问题</text>
<line class="la" x1="380" y1="165" x2="220" y2="108" marker-end="url(#arr-a)"/>
<text class="ts" x="380" y="24" text-anchor="middle">不充分</text>
<rect class="bg" x="20" y="192" width="720" height="16" rx="6"/>
<text class="ts" x="380" y="200" text-anchor="middle" dominant-baseline="middle">停止条件：最大轮次 · 最大检索次数 · 无新片段 · 预算耗尽</text>
</svg>
<figcaption>图 1：检索是一个可回退的工具，不是一个固定步骤</figcaption>
</figure>

三个停止条件必须同时存在：

1. **轮次上限**：防止模型在「再查一次」里循环；
2. **无新片段**：两轮召回集合高度重叠就停，别浪费调用；
3. **预算上限**：token 或金额达到阈值就基于现有证据回答，并说明限制。

## 四、成本与延迟账

每多一轮检索，增加的不只是向量库查询：还有一次模型判断、一次结果注入、更多上下文 token。

- 单跳事实问题：传统 RAG 更划算，Agentic RAG 只是多花钱。
- 多跳问题：Agentic RAG 的优势在于**能拿到传统 RAG 根本拿不到的证据**。
- 优化手段：缓存查询结果、把自评做成小模型或规则、限制每次注入的片段数量。

> [!NOTE] 别让自评也用大模型
> 自评常常只需判断「有没有片段包含这个实体/日期」，用规则或小模型更省。只有判断语义相关性时才值得用强模型。

<figure class="fig">
<svg viewBox="0 0 760 282" class="dg" role="img" aria-label="图 2：固定检索与模型自主决定检索次数的成本延迟对比">
<text class="th" x="380" y="28" text-anchor="middle">能自己决定再查一次，代价是轮次不确定</text>
<rect class="bg" x="30" y="52" width="330" height="150" rx="10"/>
<text class="th" x="195" y="74" text-anchor="middle">固定一次检索</text>
<text class="ts" x="195" y="104" text-anchor="middle">一次检索加一次模型调用</text>
<text class="ts" x="195" y="128" text-anchor="middle">延迟可预测，约 1.5 秒</text>
<text class="ts" x="195" y="152" text-anchor="middle">多跳问题答不了</text>
<text class="ta" x="195" y="180" text-anchor="middle">成本固定</text>
<rect class="bg" x="400" y="52" width="330" height="150" rx="10"/>
<text class="th" x="565" y="74" text-anchor="middle">模型自己决定检索几次</text>
<text class="ts" x="565" y="104" text-anchor="middle">1 到 5 次，平均 2.3 次</text>
<text class="ts" x="565" y="128" text-anchor="middle">P99 延迟可能到 8 秒</text>
<text class="ts" x="565" y="152" text-anchor="middle">多跳问题能答对</text>
<text class="ta" x="565" y="180" text-anchor="middle">成本是前者的两三倍</text>
<text class="ta" x="380" y="226" text-anchor="middle">所以要设轮次上限，并把「检索了几次」当成指标盯住</text>
<rect class="bg" x="40" y="240" width="680" height="34" rx="9"/>
<text class="ts" x="380" y="257" text-anchor="middle" dominant-baseline="middle">平均 2.3 次听着不多，但它意味着 P99 用户要多等好几秒</text>
</svg>
<figcaption>图 2：自主检索买到的是答对率，付出的是延迟的方差</figcaption>
</figure>

## 五、案例一：多跳产品兼容查询

用户问「A 产品 3.2 版能不能接 B 网关的 v2 接口」。一次检索通常只召回 A 的产品页。

1. 第一轮检索 A 产品页，自评发现缺版本兼容信息；
2. 改写成「A 3.2 兼容列表」，命中一份版本矩阵；
3. 从矩阵里抽到「网关 v2 需插件 X」，再查插件 X 的支持范围；
4. 三轮证据齐了才生成答案，并附三条来源。

如果第一步就停，答案会是听起来合理但未经证实的一句话。这个案例要进回归集：把「只查一次就答」的行为判为失败。

## 六、案例二：信息冲突的处理

同一批文档里同时有旧版和新版说明，检索两版都返回。处理顺序应该是：

1. 看元数据里的生效时间与版本号，优先新版；
2. 时间无法判断时，明确列出两种口径，让用户确认；
3. 不要让模型「挑一个看起来更新的」——它判断版本号并不可靠。

> [!CAUTION] 纠错重查不是无限重试
> 连续两轮无新片段就必须停。否则模型会在同一个库房里反复换词，成本涨得很快，答案却不会更好。

## 深化：检索也是工具，要进轨迹评测

只看最终答案，无法区分「碰巧答对」和「按正确路径答对」。把每次检索记录下来：

- 检索了哪个库、用了什么查询词、召回哪些片段 ID；
- 自评结论是什么，为什么决定继续或停止；
- 最终答案引用了哪几条片段。

这些字段让你可以断言「遇到兼容类问题必须先查版本矩阵」，而不只是断言答案文本。见 [轨迹级评测](#/advanced/trajectory-eval)。

> [!TIP] 把失败案例变成查询样例
> 线上答错的问题，把「有效查询词」加入查询改写的小样本库，比重写整段提示词更有效。

## 常见坑

1. **只调 top-k 不调切分**：召回上限没提高，参数怎么调都在噪声里打转。
2. **四个控制点一起上**：无法归因，出了问题不知道关哪个。
3. **没有停止条件**：模型反复「再查一次」，延迟和账单同时失控。
4. **自评总是说「不充分」**：自评提示词过于保守，导致每道题都查三轮。
5. **不记录检索轨迹**：答错后无法复现是哪一轮走偏。
6. **忽略版本元数据**：新旧文档同时被引用，答案自相矛盾。

## 自测题

> [!QUESTION] Agentic RAG 和传统 RAG 的本质区别是什么？
> 传统 RAG 是一次检索一次生成；Agentic RAG 把检索变成模型可调用的工具，模型决定查询、轮次和停止时机，适合多跳与歧义问题。

> [!QUESTION] 为什么必须有「无新片段」这个停止条件？
> 两轮召回高度重叠时继续检索只是重复消耗 token 和延迟，不会带来新证据；及时停止并基于现有证据回答更划算。

> [!QUESTION] 四个控制点为什么要逐个做实验？
> 路由、改写、自评、纠错各自影响不同环节；同时上线无法归因效果与退化，也无法定位是哪一环引入噪声。

> [!QUESTION] 新旧文档冲突时该怎么处理？
> 用元数据里的生效时间与版本裁决，优先新版；无法判断时列出两种口径让用户确认，不让模型凭措辞猜。
