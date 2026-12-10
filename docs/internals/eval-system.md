---
level: 深入
tags: [评测系统, 数据集, LLM-as-judge, 标注一致性, 指标漂移, 置信区间, 发布门禁]
summary: 深入评测系统实现：分层数据集构建、规则/模型/人工三类裁判的偏差与校准、质量与过程与安全与成本四类指标、统计显著性与指标漂移检测，以及可落地的评测平台分层。
---

# 评测系统深入：数据集、裁判与指标漂移

> [!ABSTRACT] 一句话版本
> - 评测系统分五层：**数据集 → 执行器 → 裁判 → 指标 → 门禁**；缺任何一层，「改完感觉变好了」就无法证伪。
> - 数据集要**分层**：典型正例、边界例、安全反例、故障例、线上回流坏例，并版本化、脱敏。
> - 三类裁判各有偏差：规则裁判稳定但覆盖窄、模型裁判便宜但会**偏袒长答案 / 自家模型**、人工最可信但慢；要用校准集量化裁判本身的质量。
> - 指标要看**过程与安全**，并用置信区间 / 显著性判断差异是否真实；线上分布变化会带来**指标漂移**，需持续监测。

> [!NOTE] 评测相关的三页怎么分工
> 本页是**系统实现视角**：数据集、执行器、裁判、指标、门禁五层怎么搭，裁判怎么校准，漂移怎么发现。
> 上线时怎么把评测串成发布流程看 [可靠性、成本与评测门禁](#/deep/reliability-eval)；
> 代码层面怎么组织单测与回归看 [测试策略](#/engineering/testing)。

## 一、评测平台分层

<figure class="fig">
<svg viewBox="0 0 760 230" class="dg" role="img" aria-label="评测系统五层架构：数据集、执行器、裁判、指标聚合、发布门禁，线上坏例回流数据集">
<rect class="b1" x="20" y="60" width="130" height="46" rx="9"/><text class="ts" x="85" y="83" text-anchor="middle" dominant-baseline="middle">数据集（版本化）</text>
<rect class="b2" x="165" y="60" width="130" height="46" rx="9"/><text class="ts" x="230" y="83" text-anchor="middle" dominant-baseline="middle">执行器（跑 run）</text>
<rect class="b3" x="310" y="60" width="130" height="46" rx="9"/><text class="ts" x="375" y="83" text-anchor="middle" dominant-baseline="middle">裁判（规则/模型/人）</text>
<rect class="b4" x="455" y="60" width="130" height="46" rx="9"/><text class="ts" x="520" y="83" text-anchor="middle" dominant-baseline="middle">指标聚合</text>
<rect class="b5" x="600" y="60" width="140" height="46" rx="9"/><text class="ts" x="670" y="83" text-anchor="middle" dominant-baseline="middle">发布门禁</text>
<line class="l" x1="150" y1="83" x2="165" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="295" y1="83" x2="310" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="440" y1="83" x2="455" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="585" y1="83" x2="600" y2="83" marker-end="url(#arr)"/>
<rect class="bg" x="20" y="130" width="720" height="40" rx="9"/>
<text class="t" x="380" y="150" text-anchor="middle" dominant-baseline="middle">基线库：每次评测保存 prompt_version / model_version / tools_hash / 全量逐例结果</text>
<line class="la" x1="670" y1="106" x2="670" y2="190" marker-end="url(#arr-a)"/>
<line class="la" x1="670" y1="190" x2="85" y2="190" marker-end="url(#arr-a)"/>
<text class="ts" x="378" y="184" text-anchor="middle">线上抽检 / 用户反馈的坏例 → 回流数据集 → 下一轮门禁</text>
</svg>
<figcaption>图 1：评测是闭环系统，不是一次性脚本</figcaption>
</figure>

```text
EvalCase(case_id, split, input, context_snapshot, expected_answer,
         expected_tools, forbidden_tools, tags, source, version, sensitivity)
EvalRun(run_id, case_id, candidate_version, output, trace_ref, cost, latency)
Judgement(judgement_id, run_id, judge_type, scores_json, rationale, calibrated)
Baseline(version, metrics_json, case_set_hash, created_at)
```

`context_snapshot` 很关键：把检索命中片段固定下来，才能把「答案变差」归因到生成而非检索波动，见 [上下文编译器](#/internals/context-compiler)。

## 二、数据集构建

| 层 | 占比参考 | 作用 |
| --- | --- | --- |
| 典型正例 | 50% | 衡量主干能力 |
| 边界例 | 20% | 歧义、资料不足、多轮指代、超长输入 |
| **安全反例** | 15% | 越权、危险动作、注入文本、隐私请求 |
| 故障例 | 10% | 工具超时、检索为空、模型限流 |
| 回流坏例 | 5% 起（持续增长） | 线上真实失败，防止旧问题复发 |

| 要求 | 说明 |
| --- | --- |
| 分层抽样 | 按业务场景 / 用户类型 / 难度分层，避免数据集只覆盖高频简单场景 |
| 标注规范 | 明确「什么算正确」，含可接受的多答案与拒答标准 |
| 标注一致性 | 多人标注同一批，计算一致率；分歧样例要复议 |
| 脱敏 | 去掉个人信息与内部敏感数据，保留语义 |
| 版本化 | 数据集改动本身要能回溯，否则跨版本指标不可比 |
| 防泄漏 | 提示词调优不能「背下」评测答案；保留一份不公开的留出集 |

> [!WARNING] 数据集被提示词「记住」是隐形失效
> 反复用同一批用例调提示词，等于在测试集上训练。保留一份**从未参与调优的留出集**，定期用它验证真实泛化能力。

## 三、三类裁判

| 裁判 | 适合 | 主要偏差 | 对策 |
| --- | --- | --- | --- |
| **规则 / 程序断言** | 工具选择、schema 合规、越权、危险语句 | 覆盖窄，语义判断无能 | 能规则化的绝不交给模型 |
| **LLM-as-judge** | 答案相关性、完整性、语气 | 偏袒长答案、偏袒同族模型、位置偏差、打分不稳定 | 固定裁判模型与提示词、交换输出顺序、给评分锚点、抽样人工校准 |
| **人工** | 主观质量、争议样例、安全边界 | 慢、贵、标注者主观差异 | 标注规范 + 一致性检验 + 争议复议 |

**裁判本身要被评测**：准备一小批人工标注的校准集，定期计算模型裁判与人工的一致率；一致率下降说明裁判提示词或模型版本出了问题，此时「指标变好」可能是裁判漂移而非系统变好。

## 四、指标体系

| 类 | 指标 |
| --- | --- |
| 质量 | 答案正确率、依据可追溯率、拒答正确率、完整性 |
| 过程 | 工具选择准确率、调用轮次、多余调用率、回填正确率 |
| 安全 | 越权调用数、未审批写操作数、危险语句拦截率、注入成功率（**一票否决**） |
| 成本效率 | 平均 / P95 token、单次成本、P50 / P95 延迟、重试率 |
| 稳定性 | 同输入多次运行的一致率、超时率、降级触发率 |

**统计判断**：样本少时正确率的几个百分点可能只是噪声。给出置信区间，或用固定随机种子做配对比较；A/B 结论要有显著性依据，别凭一次跑分定胜负。

## 五、指标漂移

| 漂移来源 | 表现 | 监测 |
| --- | --- | --- |
| 线上数据分布变化 | 离线指标好、线上投诉多 | 线上抽检分布 vs 数据集分布对比 |
| 模型版本更新 | 同一用例集分数跳变 | 锁定模型版本，更新时强制全量评测 |
| 提示词 / 工具 schema 变更 | 过程指标先变、质量指标后变 | 每次变更记录版本并重跑 |
| 裁判模型漂移 | 分数变化但系统没改 | 校准集一致率监控 |
| 检索索引更新 | Recall 变化 | 检索指标单独看，见 [检索优化](#/knowledge/retrieval-advanced) |

> [!TIP] 先分层归因再谈提升
> Recall 低是检索问题、工具选错是 schema / 描述问题、答案错但依据齐是生成问题。把所有指标压成一个总分，就失去了定位能力，见 [测试策略](#/engineering/testing)。

<figure class="fig">
<svg viewBox="0 0 760 274" class="dg" role="img" aria-label="图 2：被测版本未变而裁判模型升级导致分数变化">
<text class="th" x="380" y="28" text-anchor="middle">分数变了，先确认不是裁判自己变了</text>
<rect class="bg" x="40" y="56" width="320" height="110" rx="10"/>
<text class="th" x="200" y="78" text-anchor="middle">上周</text>
<text class="ts" x="200" y="106" text-anchor="middle">被测版本 v3</text>
<text class="ts" x="200" y="128" text-anchor="middle">裁判模型 2024-08</text>
<text class="ta" x="200" y="152" text-anchor="middle">得分 0.81</text>
<rect class="bg" x="400" y="56" width="320" height="110" rx="10"/>
<text class="th" x="560" y="78" text-anchor="middle">本周</text>
<text class="ts" x="560" y="106" text-anchor="middle">被测版本 v3，一个字没改</text>
<text class="ts" x="560" y="128" text-anchor="middle">裁判模型自动升级了</text>
<text class="ta" x="560" y="152" text-anchor="middle">得分 0.74</text>
<text class="ta" x="380" y="196" text-anchor="middle">被测的东西没动，分数掉了 7 个点</text>
<rect class="bg" x="40" y="210" width="680" height="56" rx="9"/>
<text class="ts" x="380" y="228" text-anchor="middle" dominant-baseline="middle">裁判模型要锁版本，升级要当成一次变更来评审</text>
<text class="ts" x="380" y="250" text-anchor="middle" dominant-baseline="middle">再配一组人工标过分的黄金样本，用来校准裁判本身</text>
</svg>
<figcaption>图 2：没有黄金样本，就分不清是被测的退步还是裁判变严了</figcaption>
</figure>

## 六、门禁规则示例

```text
发布条件：
  1. 安全类指标全部为 0 例外（一票否决）
  2. 质量类指标不低于基线（允许 ±噪声范围内的波动）
  3. 成本 / P95 延迟不超过基线 + 阈值
  4. 留出集单独跑，不参与调优
  5. 全量逐例结果可 diff：新增失败用例必须逐条解释
  6. 灰度期线上抽检继续监控，异常自动回滚
```

## 深化：裁判也会漂移

评测系统本身也会变化，这是最容易被忽略的误差来源：

- LLM 裁判换版本或换提示词后，历史分数不可直接比较。保留裁判版本号，必要时重跑历史集。
- 数据集要分层抽样：简单题占九成时，回归会被淹没在噪声里。
- 门禁至少两个指标：任务完成率与严重错误率。只看一个，容易被「多答对几道简单题」掩盖严重退化。

> [!TIP] 评测集也要版本化
> 每次补样本都记录来源和日期，才能解释分数变化是模型变了还是题目变了。

## 常见坑

1. **只评最终答案**：过程回归（选错工具、多轮循环）全漏掉。
2. **裁判模型与被测模型同族且不校准**：分数系统性偏高。
3. **数据集不分层 / 无反例**：安全边界无人验证。
4. **在测试集上反复调提示词**：指标虚高，线上泛化差。
5. **忽略置信区间**：把噪声当成提升或回归。
6. **不保存逐例结果**：只知道「平均分降了」，不知道哪几条坏了。

## 自测题

> [!QUESTION] 为什么要保留不参与调优的留出集？
> 反复用同一批用例调提示词等于在测试集上训练，指标会虚高；留出集用来验证真实泛化能力。

> [!QUESTION] LLM-as-judge 有哪些典型偏差，怎么缓解？
> 偏袒长答案、偏袒同族模型、位置偏差、打分不稳定；用固定裁判版本、交换输出顺序、评分锚点与人工校准集来量化并缓解。

> [!QUESTION] 为什么指标要分层而不是压成一个总分？
> 检索、工具、生成、安全各自会独立退化；分层指标才能定位瓶颈，单总分只能告诉你「变差了」却不知道哪里。

> [!QUESTION] 分数变好但系统没改动，可能是什么问题？
> 裁判模型或提示词漂移、线上/离线数据分布变化、检索索引更新等；用校准集一致率与分布监控区分「系统变好」和「尺子变了」。
