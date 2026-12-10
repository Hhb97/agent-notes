---
level: 进阶
tags: [embedding, 向量库, 余弦相似度, HNSW, 元数据过滤, 混合检索, 维度]
summary: 讲清 embedding 与向量库的实际职责：语义向量与相似度度量、近似最近邻索引、元数据过滤与持久化，以及维度匹配、模型更换与选型时的关键取舍。
---

# embedding 与向量库

> [!ABSTRACT] 一句话版本
> - **embedding 把文本映射成一组数字**，语义相近的文本在向量空间里距离也近；它用于「找相似」，不是「压缩原文」。
> - 向量库的职责是**存向量 + 高效找最近邻 + 按元数据过滤**；大规模时用 ANN 索引（如 HNSW）换速度，代价是近似而非精确。
> - **维度必须与 embedding 模型一致**，换模型要全量重建；不同模型的向量不能混在同一索引里比较。
> - 选型看四件事：数据规模、过滤能力、混合检索支持、运维与持久化，而不是只看 benchmark 数字。

## 一、从文本到向量

<figure class="fig">
<svg viewBox="0 0 760 215" class="dg" role="img" aria-label="文本经 embedding 模型映射为向量，语义相近的片段在向量空间中距离更近，查询时找最近邻">
<rect class="b1" x="20" y="50" width="150" height="46" rx="9"/><text class="ts" x="95" y="73" text-anchor="middle" dominant-baseline="middle">「报销多久到账」</text>
<rect class="b2" x="200" y="50" width="150" height="46" rx="9"/><text class="ts" x="275" y="73" text-anchor="middle" dominant-baseline="middle">embedding 模型</text>
<rect class="b3" x="380" y="50" width="150" height="46" rx="9"/><text class="ts" x="455" y="73" text-anchor="middle" dominant-baseline="middle">向量 [0.12, …]</text>
<line class="l" x1="170" y1="73" x2="200" y2="73" marker-end="url(#arr)"/>
<line class="l" x1="350" y1="73" x2="380" y2="73" marker-end="url(#arr)"/>
<rect class="bg" x="20" y="120" width="720" height="70" rx="10"/>
<text class="tb" x="40" y="144">向量空间（示意）</text>
<rect class="b1" x="250" y="132" width="120" height="34" rx="7"/><text class="ts" x="310" y="149" text-anchor="middle" dominant-baseline="middle">查询向量</text>
<rect class="b5" x="420" y="132" width="140" height="34" rx="7"/><text class="ts" x="490" y="149" text-anchor="middle" dominant-baseline="middle">「费用结算周期」</text>
<rect class="b2" x="590" y="132" width="120" height="34" rx="7"/><text class="ts" x="650" y="149" text-anchor="middle" dominant-baseline="middle">无关片段</text>
<line class="ld" x1="370" y1="149" x2="420" y2="149"/>
<text class="ts" x="395" y="142" text-anchor="middle">近</text>
<line class="ld" x1="560" y1="149" x2="590" y2="149"/>
<text class="ts" x="575" y="142" text-anchor="middle">远</text>
</svg>
<figcaption>图 1：检索不是关键词匹配，而是找向量空间里的最近邻</figcaption>
</figure>

| 概念 | 说明 |
| --- | --- |
| **向量维度** | 模型输出的固定长度（常见几百到几千维），配置必须与模型一致 |
| **余弦相似度** | 比较方向，常用于文本语义；归一化后与点积等价 |
| **欧氏距离 / 点积** | 其他常见度量，需与索引配置、模型训练目标匹配 |
| **归一化** | 把向量长度统一，避免文本长度影响相似度 |
| **ANN 索引** | HNSW / IVF 一类近似最近邻结构，用少量召回损失换大规模检索速度 |

> [!NOTE] embedding 不保存原文
> 向量是「语义坐标」，不能还原出原文。索引里必须同时保存 chunk 文本与元数据，才能把命中结果拼进提示词并展示引用。

## 二、向量库要提供什么

| 能力 | 为什么需要 |
| --- | --- |
| 相似度检索 Top-K | 基础能力 |
| **元数据过滤** | 权限、部门、版本、时间范围；且要**下推到检索阶段**，见 [企业知识库助手架构](#/deep/case-kb-agent) |
| 混合检索 | 向量 + 关键词，覆盖编号、型号、缩写，见 [检索优化](#/knowledge/retrieval-advanced) |
| 增删改与持久化 | 文档修订、下线、增量重建 |
| 批量写入与并发 | 离线摄取效率 |
| 可观测 | 检索延迟、命中分布、索引大小 |

## 三、选型对比

| 形态 | 适合 | 优点 | 代价 |
| --- | --- | --- | --- |
| 内存 / 轻量实现 | 学习、演示、小规模 | 零运维、起步快 | 重启即丢、无并发能力 |
| 关系库 + 向量扩展 | 已有数据库、数据规模中等 | 事务、权限、备份可复用 | 大规模检索性能需评估 |
| 专用向量数据库 | 大规模、高并发检索 | 索引与过滤能力完整 | 多一套基础设施 |
| 搜索引擎的向量能力 | 已有搜索集群、需要混合检索 | 关键词与向量一体 | 调优与运维成本 |

> [!TIP] 先问「要不要新引入一套存储」
> 若已有数据库支持向量类型且规模不大，复用它通常比引入专用向量库更划算。Spring AI 的 `VectorStore` 是可替换接口，正是为了这种切换，见 [记忆、RAG 与 MCP 落地](#/springai/rag-memory)。

## 四、关键参数与一致性

| 参数 | 说明 | 常见错误 |
| --- | --- | --- |
| 维度 | 必须与 embedding 模型输出一致 | 配置写错导致写入失败或检索无意义 |
| 距离度量 | 与模型、索引配置匹配 | 换了度量却没重建索引 |
| Top-K | 返回片段数 | 一味调大 → 噪声与成本上升 |
| 相似度阈值 | 低于阈值视为未命中 | 阈值过高导致本该拒答的也硬凑片段 |
| 索引参数 | HNSW 的建图 / 查询参数 | 追求极致速度导致召回下降 |
| 过滤条件 | 权限 / 版本 / 时间 | 放在检索之后 → 越权片段已进上下文 |

**一致性三条**：① 写入与查询用同一个 embedding 模型；② 换模型必须全量重建；③ 文档修订要按 `doc_id` 更新而非只追加，见 [文档解析与切分策略](#/knowledge/document-pipeline)。

<figure class="fig">
<svg viewBox="0 0 760 282" class="dg" role="img" aria-label="图 2：纯向量检索查不到的三类内容">
<text class="th" x="380" y="28" text-anchor="middle">纯向量检索查不到的三类东西</text>
<rect class="b4" x="40" y="62" width="170" height="38" rx="8"/>
<text class="ts" x="125" y="81" text-anchor="middle" dominant-baseline="middle">精确标识</text>
<text class="ta" x="230" y="86">订单号、型号，语义上它们都差不多</text>
<rect class="b4" x="40" y="108" width="170" height="38" rx="8"/>
<text class="ts" x="125" y="127" text-anchor="middle" dominant-baseline="middle">否定表达</text>
<text class="ta" x="230" y="132">「不含糖」和「含糖」的向量非常接近</text>
<rect class="b4" x="40" y="154" width="170" height="38" rx="8"/>
<text class="ts" x="125" y="173" text-anchor="middle" dominant-baseline="middle">罕见专名</text>
<text class="ta" x="230" y="178">模型没见过的内部缩写，编码出来是噪声</text>
<text class="ta" x="380" y="214" text-anchor="middle">所以生产检索基本都是混合的：向量召回加关键词召回</text>
<rect class="bg" x="40" y="228" width="680" height="46" rx="9"/>
<text class="ts" x="380" y="246" text-anchor="middle" dominant-baseline="middle">两路各召回一批，再用一个重排模型合并，是最常见的组合</text>
<text class="ts" x="380" y="266" text-anchor="middle" dominant-baseline="middle">只上向量库就宣布做了 RAG，最常栽在上面这三类查询上</text>
</svg>
<figcaption>图 2：这三类的共同点是「字面比语义更重要」</figcaption>
</figure>

## 例子：一个百万级知识库的参数账

10 万份文档，平均切成 10 块，共 100 万个向量。embedding 维度 1024，用 float32。

**存储：**

```text
向量本体 = 100 万 × 1024 × 4 字节 ≈ 4.1 GB
原文与元数据                      ≈ 2 GB
HNSW 索引结构（约为向量的 1.5 倍）  ≈ 6 GB
合计                             ≈ 12 GB
```

12 GB 意味着它放不进一台小机器的内存。两条出路：

- **降维。** 换成 512 维的模型，向量部分直接减半到 2 GB。代价是召回质量会掉一点——要拿评测集量，通常在一两个点以内。
- **量化。** float32 换成 int8，向量部分降到 1 GB。质量损失比降维更小，但要确认向量库支持。

**查询参数的影响：**

| 参数 | 调小 | 调大 |
| --- | --- | --- |
| `topK`（召回几条） | 漏召回 | 噪声进上下文，还更贵 |
| `efSearch`（搜索深度） | 快，但可能漏掉真正最近的 | 慢，召回更全 |
| 相似度阈值 | 什么都召回得到 | 经常一条都召回不到 |

最容易配错的是**相似度阈值**。很多人设 0.8，然后发现大量问题「查不到」。原因是不同 embedding 模型的分数分布完全不同：有的模型相关文本普遍在 0.85 以上，有的在 0.6 左右就算很相关了。

**阈值必须量出来**：拿 50 条有标准答案的问题跑一遍，看正确片段的分数落在什么区间、错误片段落在什么区间，两个分布的交叠处才是阈值。拍一个 0.8 上去，等于在没看过分布的情况下画线。

## 深化：参数不是越大越好

向量检索的效果由一整条链路决定，单点调参收益有限：

- 维度、相似度度量、归一化方式必须与 embedding 模型的训练约定一致，混用会得到无意义的分数。
- top-k 太大引入噪声，太小漏召回。用命中率曲线定 k，不要凭经验拍。
- 相似度分数**不能跨模型比较**。换模型必须重建索引，旧分数没有参考价值。

> [!CAUTION] 别忘了权限过滤
> 向量库里的相似度召回通常不带业务权限。过滤要发生在检索阶段，而不是生成答案之后再做拦截。

## 常见坑

1. **维度不匹配**：配置与模型输出不一致，写入直接失败或结果异常。
2. **新旧模型向量混用**：相似度失去意义，答案质量骤降却难以定位。
3. **权限过滤放在检索之后**：敏感内容已进入上下文。
4. **只用向量、不用关键词**：编号、条款号、专有缩写命中差。
5. **Top-K 当作质量旋钮**：越大不等于越准，应先看命中片段质量。
6. **索引无版本 / 无重建流程**：文档更新后答案长期过期。

## 自测题

> [!QUESTION] embedding 是「压缩后的原文」吗？
> 不是。它是语义坐标，无法还原原文；索引必须同时保存 chunk 文本与元数据，才能拼进提示词并做引用展示。

> [!QUESTION] 为什么元数据过滤必须下推到检索阶段？
> 否则无权片段已经被取出并送进上下文，事后过滤无法撤回信息；权限条件应作为检索请求的一部分。

> [!QUESTION] 换 embedding 模型为什么要全量重建索引？
> 不同模型的维度与向量空间不同，新旧向量之间的相似度没有可比性；必须全量重算并保留对照评测。

> [!QUESTION] 什么时候不必引入专用向量数据库？
> 数据规模不大、已有关系库支持向量类型时，复用现有存储可省掉一整套基础设施，并复用权限、事务与备份能力。
