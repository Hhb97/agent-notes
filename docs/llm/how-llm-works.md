---
level: 基础
tags: [LLM, token, 预测下一个词, 上下文窗口, 幻觉, 预训练, 能力边界]
summary: 用「预测下一个词」这一条原理解释大模型的行为：token 与上下文窗口是什么、幻觉从哪来、为什么模型没有实时数据也不执行代码，以及这些边界如何决定 Agent 的设计。
---

# 大模型怎么工作：token、预测与幻觉

> [!ABSTRACT] 一句话版本
> - 大模型的核心动作只有一个：**根据已有文本，预测下一个最可能的 token**，然后把自己输出的 token 接回去继续预测。
> - **token 是计量单位**（计费与长度都按它算），**上下文窗口是单次请求能装下的 token 上限**，超出就装不进去。
> - **幻觉**不是「模型坏了」，而是它在没有依据时仍然必须给出一个看起来合理的续写；解决方式是给依据（RAG）与约束（拒答、校验），不是换个框架。
> - 模型**没有实时数据、没有跨请求记忆、不执行代码**——这三条边界正是 Agent 要补的东西。

## 一、从「预测下一个词」说起

把模型想象成一个极其熟练的「续写器」：给它一段文本，它输出下一个 token；把输出接回原文，再预测下一个，如此反复，直到生成结束标记或达到长度上限。

<figure class="fig">
<svg viewBox="0 0 760 210" class="dg" role="img" aria-label="大模型自回归生成：输入 token 序列，预测下一个 token，把输出接回输入继续预测">
<rect class="b1" x="20" y="60" width="170" height="48" rx="9"/><text class="tb" x="105" y="84" text-anchor="middle" dominant-baseline="middle">已有文本（token 序列）</text>
<rect class="b2" x="230" y="60" width="170" height="48" rx="9"/><text class="tb" x="315" y="84" text-anchor="middle" dominant-baseline="middle">模型预测下一个 token</text>
<rect class="b3" x="440" y="60" width="140" height="48" rx="9"/><text class="tb" x="510" y="84" text-anchor="middle" dominant-baseline="middle">输出一个 token</text>
<rect class="b5" x="620" y="60" width="120" height="48" rx="9"/><text class="tb" x="680" y="84" text-anchor="middle" dominant-baseline="middle">接回输入</text>
<line class="l" x1="190" y1="84" x2="230" y2="84" marker-end="url(#arr)"/>
<line class="l" x1="400" y1="84" x2="440" y2="84" marker-end="url(#arr)"/>
<line class="l" x1="580" y1="84" x2="620" y2="84" marker-end="url(#arr)"/>
<line class="la" x1="680" y1="108" x2="680" y2="150" marker-end="url(#arr-a)"/>
<line class="la" x1="680" y1="150" x2="105" y2="150" marker-end="url(#arr-a)"/>
<line class="la" x1="105" y1="150" x2="105" y2="108" marker-end="url(#arr-a)"/>
<text class="ts" x="390" y="144" text-anchor="middle">自回归循环：每一步都基于「之前所有 token」重新计算</text>
<text class="ts" x="390" y="186" text-anchor="middle">直到生成结束标记 / 达到 max-tokens / 触发停止条件</text>
</svg>
<figcaption>图 1：所谓「生成一段回答」，是很多次单 token 预测串起来的结果</figcaption>
</figure>

这个视角能解释很多现象：

- **为什么回答会跑偏**：前面的 token 一旦选错，后面都在错误上下文上续写。
- **为什么提示词顺序有影响**：模型只能看到「之前的」内容，越靠后的指令越靠近生成位置。
- **为什么输出有随机性**：每一步是在候选 token 上按概率采样，参数控制采样的「保守程度」，见 [模型选型与关键参数](#/llm/model-selection)。

## 二、token 与上下文窗口

| 概念 | 是什么 | 对开发的直接影响 |
| --- | --- | --- |
| **token** | 文本被切成的模型处理单元，可能是一个词、词的一部分、一个汉字或标点 | 计费、长度限制、切分都按 token 计，中文通常比英文更耗 |
| **上下文窗口** | 单次请求能容纳的 token 总量（输入 + 输出预留） | 系统提示、历史、检索片段、工具结果都在抢份额，见 [上下文工程深入](#/deep/context-engineering) |
| **输出上限** | 单次最多生成多少 token | 未预留额度会被截断，长输出要显式配置 |

> [!NOTE] 训练与推理的区别（了解即可）
> 预训练阶段模型从海量文本里学「下一个词最可能是什么」；后续对齐训练让它更会遵循指令、更符合人类偏好。**推理时参数不变**——所以 RAG 只是把资料临时拼进输入，并没有「教会」模型什么，见 [上下文、记忆与 RAG](#/basic/context-rag)。

<figure class="fig">
<svg viewBox="0 0 760 258" class="dg" role="img" aria-label="图 2：同样的内容放在上下文窗口不同位置，被真正用上的概率不同">
<text class="th" x="380" y="28" text-anchor="middle">同样一句话，放在窗口的不同位置，效果不一样</text>
<rect class="b2" x="60" y="70" width="128" height="40" rx="6"/>
<text class="ts" x="124" y="84" text-anchor="middle" dominant-baseline="middle">开头</text>
<text class="ts" x="124" y="100" text-anchor="middle" dominant-baseline="middle">系统提示放这</text>
<rect class="b3" x="188" y="70" width="128" height="40" rx="6"/>
<rect class="b4" x="316" y="70" width="128" height="40" rx="6"/>
<text class="ts" x="380" y="84" text-anchor="middle" dominant-baseline="middle">中间</text>
<text class="ts" x="380" y="100" text-anchor="middle" dominant-baseline="middle">最容易被忽略</text>
<rect class="b3" x="444" y="70" width="128" height="40" rx="6"/>
<rect class="b2" x="572" y="70" width="128" height="40" rx="6"/>
<text class="ts" x="636" y="84" text-anchor="middle" dominant-baseline="middle">结尾</text>
<text class="ts" x="636" y="100" text-anchor="middle" dominant-baseline="middle">问题放这</text>
<text class="ts" x="380" y="134" text-anchor="middle">这是经验规律，不同模型程度不同，但方向一致</text>
<text class="ta" x="380" y="170" text-anchor="middle">所以：系统提示放最前，真正的问题放最后</text>
<rect class="bg" x="40" y="186" width="680" height="64" rx="9"/>
<text class="ts" x="380" y="204" text-anchor="middle" dominant-baseline="middle">一份塞满的长上下文，中间那几千 token 很可能白付了钱</text>
<text class="ts" x="380" y="224" text-anchor="middle" dominant-baseline="middle">与其把所有文档都塞进去，不如先检索出最相关的那几段</text>
<text class="ts" x="380" y="242" text-anchor="middle" dominant-baseline="middle">这也是 RAG 比「长上下文硬塞」更划算的原因之一</text>
</svg>
<figcaption>图 2：窗口能装下，不等于装进去的都会被用上</figcaption>
</figure>

## 例子：同一个问题，三种问法差在哪

问「我们公司的年假怎么算」，三种做法：

**一、直接问。** 模型没见过你们公司的制度，但它一定会答——因为它做的是「续写最可能的下文」，而「年假按工龄计算，满一年五天」是训练数据里最常见的续写。**它不会说不知道，因为「不知道」在训练数据里不是这个问题的高频下文。**

这就是幻觉的来源：不是模型在撒谎，是它根本没有「我不知道」这个判断机制。

**二、把制度原文贴进去再问。** 答案立刻对了。因为现在「根据上面的制度，年假是……」才是最可能的续写。

**三、贴进去，但同时说「如果资料里没写就回答不知道」。** 这一句看似多余，实际是在改变「最可能的续写」：把「不知道」变成一个合法选项。实测下来，加与不加在「资料里确实没有」的那类问题上差别很大。

三种做法的成本对比：

| 做法 | 输入 token | 答对率（内部制度类问题） | 答错时的表现 |
| --- | --- | --- | --- |
| 直接问 | 20 | 近乎 0 | 编得很像真的 |
| 贴原文 | 1800 | 高 | 偶尔张冠李戴 |
| 贴原文 + 允许说不知道 | 1830 | 高 | 多数情况下会承认查不到 |

第三行只多了 30 个 token，但它改变的是**失败时的行为**——而失败时的行为，往往比成功率更决定这套系统能不能上线。

## 三、幻觉从哪来

模型被要求「无论如何在给定上下文后继续输出」。当上下文里没有依据、或依据互相矛盾时，它仍会给出一个**语言上最流畅**的续写——这就是幻觉。

| 类型 | 例子 | 主要对策 |
| --- | --- | --- |
| 事实性幻觉 | 编造不存在的订单号、政策条款 | 给依据（检索 / 工具查询）+ 要求注明出处 |
| 依据性幻觉 | 资料里没有却说「根据文档…」 | 提示词明确「资料不足时说明不知道」+ 拒答用例，见 [提示词工程](#/llm/prompt-engineering) |
| 过程性幻觉 | 声称已调用工具、已发送邮件 | 工具结果必须由代码回填，不能让模型自述执行结果，见 [核心循环与工具调用](#/basic/loop) |
| 引用性幻觉 | 编造不存在的片段 ID | 生成后按 ID 回查，见 [企业知识库助手架构](#/deep/case-kb-agent) |

> [!TIP] 一个实用的心智模型
> 把模型看成「**很有文采但没有权限、没有记忆、没有联网的实习生**」：给它资料它能总结，不给资料它也会努力编。工程上要做的就是**给依据、设边界、验结果**。

## 四、三条能力边界 → 三条 Agent 设计

| 模型做不到 | 于是 Agent 需要 |
| --- | --- |
| 获取训练数据之外的实时信息 | **工具**（查接口）与 **RAG**（查文档） |
| 记住上一次请求说过什么 | **状态 / 记忆**（每次把历史重新发一遍） |
| 执行任何动作 | **工具执行层**（代码真正执行，并做鉴权） |

这三条正好对应 [Agent 是什么](#/basic/what-is-agent) 里的四要素，也解释了为什么"换个更贵的模型"解决不了工具设计问题。

## 深化：三个设计后果

「预测下一个 token」这个机制，直接决定了 Agent 设计的三条经验：

- **token 不是字**：中文常被切成 1～2 个 token，按字数估成本会低估。预算要用实际分词器测。
- **长上下文不是免费**：注意力计算随长度增长，而且靠中间位置的信息更容易被忽略。把关键约束放在开头和结尾。
- **幻觉是机制的副产品**：模型优化的是「像不像」，不是「对不对」。用检索给证据、用工具给事实、用「不确定」兜底。

> [!NOTE]  temperature 不是准确度旋钮
> 调低随机性只能减少输出变化，不能把模型不知道的事实变成知道。不知道的时候，应该让它说不知道。

## 常见坑

1. **以为「多轮对话」是模型自带记忆**：其实是程序每次重发历史。
2. **以为长上下文模型就不需要检索**：窗口变大但噪声与成本也变大，关键信息仍可能被稀释。
3. **靠提示词一句「不要编造」治幻觉**：需要给依据、可拒答、可校验，并用用例集验证。
4. **忽略中文 token 消耗**：按字符数估算预算会明显偏低。
5. **把模型自述当执行证据**：是否执行只看工具层日志。

## 自测题

> [!QUESTION] 用一句话说明大模型在做什么？
> 根据已有 token 序列预测下一个最可能的 token，并不断把输出接回输入，自回归地生成完整回答。

> [!QUESTION] 为什么会出现幻觉？
> 模型总要在给定上下文后续写，当上下文缺乏依据时，它仍会输出语言上最流畅的内容；这是生成机制的自然结果，不是故障。

> [!QUESTION] 上下文窗口与「记忆」有什么区别？
> 窗口是单次请求的容量上限；记忆是程序为跨轮次保留什么做的工程决策，实现方式是每次请求重新带上历史。

> [!QUESTION] 模型不能执行代码，为什么 Agent 却能查数据库？
> 模型只输出工具调用请求，由你的代码执行真实查询并把结果回填进上下文，见 [核心循环与工具调用](#/basic/loop)。
