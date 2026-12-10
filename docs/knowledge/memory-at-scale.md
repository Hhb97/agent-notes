---
level: 进阶
tags: [会话记忆, 高并发, 缓存, 写合并, 乐观锁, 热点, 隔离]
summary: 高并发下的会话记忆优化：读写放大从哪来、四层记忆的读写路径、写合并与缓存两个主手段，以及两个真实案例的一致性取舍。
---

# 会话记忆的高并发优化：隔离、缓存与一致性

> [!ABSTRACT] 一句话版本
> - 高并发下记忆的瓶颈不是「存不下」，而是**每轮请求都要读、写、装配**，一次对话被放大成多次 IO 和大量 token。
> - 三条主线：按完整隔离键分片、把同步写改成**合并异步写**、把记忆装配做成**可缓存的稳定前缀**。
> - 一致性靠**版本号 + 单写者**，不是靠分布式事务；记忆不是账务系统，最终一致通常够用。
> - 不同数据的一致性预算不同：**会话内最近几条消息必须强一致**，长期事实晚几秒写入通常没人察觉。

## 一、并发到底放大了什么

一轮对话看起来只是「发一句、回一句」，背后至少发生四件事：

| 动作 | 频率 | 放大来源 |
| --- | --- | --- |
| 读会话状态 | 每轮 1 次 | 多端同时打开、请求重试都会重复读 |
| 读长期记忆 | 每轮 1～3 次 | 用户画像、偏好、历史结论 |
| 写短期消息 | 每轮 1 次 | 用户消息 + 模型回复分别写 |
| 可能写长期事实 | 不定 | 抽取、校验、去重、更新 |

峰值 2000 QPS 时，这已经接近**每秒上万次存储操作**。真正的热点有三个：

- **同一会话并发**：用户多端发送、客户端超时重试，两条请求同时改一份历史；
- **热门用户**：一个高活用户的长期记忆被反复取回，缓存不命中就直接打数据库；
- **多租户共享表**：所有租户挤在同一张表上，索引前缀选错就会形成写入热点。

> [!WARNING] 先把隔离做对，再谈性能
> 缓存 key 少了 `tenant_id` 或 `user_id`，加速的结果就是串台事故。性能优化不能绕过 [记忆系统的隔离边界](#/knowledge/memory-systems)。

## 二、原理：四层记忆与两条路径

把记忆按「变化速度」分成四层，优化才有抓手：

| 层 | 变化速度 | 存放位置 | 一致性要求 |
| --- | --- | --- | --- |
| 请求内草稿 | 每轮 | 进程内存 | 不需要持久化 |
| 会话状态 | 每条消息 | 会话库 + 本地缓存 | **强一致**，不能丢最近消息 |
| 用户长期事实 | 每天 / 每周 | 画像库 + 缓存 | 最终一致，可晚几秒 |
| 共享知识 | 文档更新时 | 向量库 | 与文档版本一致，见 [文档解析与切分](#/knowledge/document-pipeline) |

两条路径要分开设计：

- **写路径**：草稿 → 校验 → 事件队列 → 按会话合并 → 批量落库；写操作带 `event_id` 与递增 `seq`。
- **读路径**：会话缓存 → 画像缓存 → 检索 Top-N → 上下文装配。装配时把稳定内容放前面，动态内容放尾部。

<figure class="fig">
<svg viewBox="0 0 760 250" class="dg" role="img" aria-label="会话记忆的读写路径：读走会话缓存与画像缓存后装配，写先进入事件队列按会话合并再批量落库">
<rect class="b1" x="20" y="46" width="110" height="44" rx="9"/><text class="ts" x="75" y="68" text-anchor="middle" dominant-baseline="middle">每轮请求</text>
<rect class="b2" x="160" y="30" width="130" height="40" rx="8"/><text class="ts" x="225" y="50" text-anchor="middle" dominant-baseline="middle">会话缓存</text>
<rect class="b2" x="160" y="92" width="130" height="40" rx="8"/><text class="ts" x="225" y="112" text-anchor="middle" dominant-baseline="middle">画像缓存</text>
<rect class="b3" x="330" y="60" width="130" height="46" rx="9"/><text class="ts" x="395" y="83" text-anchor="middle" dominant-baseline="middle">上下文装配</text>
<rect class="b1" x="500" y="60" width="100" height="46" rx="9"/><text class="ts" x="550" y="83" text-anchor="middle" dominant-baseline="middle">模型请求</text>
<rect class="b5" x="190" y="160" width="140" height="44" rx="9"/><text class="ts" x="260" y="182" text-anchor="middle" dominant-baseline="middle">事件队列</text>
<rect class="b5" x="370" y="160" width="140" height="44" rx="9"/><text class="ts" x="440" y="182" text-anchor="middle" dominant-baseline="middle">按会话合并</text>
<rect class="b3" x="550" y="160" width="150" height="44" rx="9"/><text class="ts" x="625" y="182" text-anchor="middle" dominant-baseline="middle">会话库 / 画像库</text>
<line class="l" x1="130" y1="62" x2="160" y2="50" marker-end="url(#arr)"/>
<line class="l" x1="130" y1="74" x2="160" y2="112" marker-end="url(#arr)"/>
<line class="l" x1="290" y1="50" x2="330" y2="76" marker-end="url(#arr)"/>
<line class="l" x1="290" y1="112" x2="330" y2="90" marker-end="url(#arr)"/>
<line class="l" x1="460" y1="83" x2="500" y2="83" marker-end="url(#arr)"/>
<line class="la" x1="550" y1="106" x2="330" y2="166" marker-end="url(#arr-a)"/>
<line class="l" x1="330" y1="182" x2="370" y2="182" marker-end="url(#arr)"/>
<line class="l" x1="510" y1="182" x2="550" y2="182" marker-end="url(#arr)"/>
<text class="ts" x="380" y="24" text-anchor="middle">读路径走缓存，写路径走队列；两条路径用版本号对齐</text>
<rect class="bg" x="20" y="222" width="720" height="22" rx="7"/>
<text class="ts" x="380" y="233" text-anchor="middle" dominant-baseline="middle">隔离键：tenant + user + session（+run）　·　event_id 幂等　·　seq 保序</text>
</svg>
<figcaption>图 1：读写分离是高并发记忆的基本形态，版本号是两者之间的契约</figcaption>
</figure>

## 三、优化一：写合并与异步化

同步写的问题是：每条消息都触发一次数据库写入，还要等它返回才能继续。改成 write-behind 之后：

1. 每轮先把消息写进**会话事件队列**，立即返回；
2. 按 `session_id` 聚合成批次，每 100～300 ms 或满 N 条刷一次库；
3. 每条事件带 `event_id`（去重）和 `seq`（保序），消费端按会话串行写；
4. 长期事实抽取放到另一个低频队列，不与会话消息抢资源。

> [!CAUTION] 有些状态不能异步
> 审批结果、任务完成标记、扣款或下单类副作用必须**同步持久化**。异步写只适合「晚一点写也不会改变事实」的内容。

**案例 A：10 万日活的客服 Agent。** 原来每轮同步写两次数据库，峰值时写库 CPU 打满，用户看到的是回复变慢。改造后会话消息走 200 ms 合并窗口，写操作从约 6000 次/秒降到约 400 次/秒；最近几条消息仍放在同步的会话缓存里，所以「刚说的话记不记得」没有退化。长期偏好抽取改成每 10 分钟批量处理，允许最多几分钟延迟。

## 四、优化二：缓存与热点

缓存要分三层看，而不是简单加一个 Redis：

| 层 | key | TTL | 失效方式 |
| --- | --- | --- | --- |
| 进程内会话缓存 | `tenant:user:session` | 秒级 | 写后立即失效本节点 |
| 分布式缓存 | 同上 + 版本号 | 分钟级 | 写后主动删除 + 短 TTL 兜底 |
| 提示词前缀缓存 | 稳定内容哈希 | 跟随模型服务 | 稳定前缀不变即命中 |

两个关键点：

- **装配顺序决定命中率**：系统约束、用户稳定画像放前面，轮次、时间戳、最新消息放尾部。把动态字段插进前缀，缓存命中率会断崖式下降，见 [上下文工程深入](#/deep/context-engineering)。
- **热点用户用本地缓存兜底**：热门画像放进程内 30 秒，避免所有请求都穿透到分布式缓存；代价是最多 30 秒的陈旧，对「偏好」类数据可以接受。

**案例 B：一个高活用户贡献 5000 QPS。** 每次请求都取同一份画像，Redis 被打满。处理办法是本地缓存 30 秒 + 写时广播失效，命中率从 0 升到 99% 以上；同时把画像拆成「稳定段」和「易变段」，只有稳定段参与提示词前缀缓存。

> [!TIP] 缓存 key 一定要带隔离维度
> `tenant:user:session` 一个都不能少。为了「提高命中率」把 user_id 去掉，等于把用户数据混在一起。

## 五、优化三：并发控制与一致性

同一会话的并发写，优先用**单写者**而不是锁：

- 按 `session_id` 哈希分片，同一会话的事件进同一个队列，由一个消费者顺序写；
- 跨分片的长期事实更新用**乐观锁**：记录带 `version`，更新时 CAS，冲突后按时间戳与来源裁决，不静默覆盖；
- 冲突重试只重放冲突事件，不要重写整段历史。

不要为了「绝对一致」引入分布式事务。用户能感知的是「最近两句有没有记住」和「有没有看到别人的内容」，这两件事靠会话缓存强一致和完整隔离键解决；长期事实晚几秒生效，用户通常感知不到。

**案例 C：多端同时发消息导致历史乱序。** 手机和网页同时发问，两条请求各自读到旧历史，写回时互相覆盖。改造后：写入带 `seq`（客户端或服务端生成），消费端按 `seq` 排序；读路径固定从会话缓存取最新版本，而非各自组装。覆盖问题消失，也没有引入行锁。

## 六、容量估算与观测指标

先估三笔账，再决定要不要优化：

- **存储**：日活 × 人均会话数 × 人均轮次 × 每轮字节数。10 万 × 3 × 20 × 1.5 KB ≈ 9 GB 原始；摘要压缩到 30% 后约 2.7 GB。
- **写入**：峰值 QPS × 每轮事件数。2000 QPS × 3 条事件 ≈ 6000 ops/s，合并后按批次下降。
- **上下文**：每轮注入的记忆 token 数 × QPS。这项经常比存储更贵。

上线后盯五个指标：**p95 装配延迟、缓存命中率、写合并比、版本冲突率、串台事故数**。前三个看性能，后两个看正确性。

> [!NOTE] 优化顺序别反了
> 先做隔离键和幂等，再做缓存与合并。反过来做，只是更快地把错误数据传播出去。

<figure class="fig">
<svg viewBox="0 0 760 276" class="dg" role="img" aria-label="图 2：不做写合并时记忆库规模的增长推算">
<text class="th" x="380" y="28" text-anchor="middle">不做写合并，记忆库是这样涨的</text>
<rect class="b1" x="40" y="62" width="140" height="44" rx="8"/>
<text class="ts" x="110" y="78" text-anchor="middle" dominant-baseline="middle">10 万 DAU</text>
<text class="ts" x="110" y="96" text-anchor="middle" dominant-baseline="middle">活跃用户</text>
<text class="ts" x="195" y="84" text-anchor="middle" dominant-baseline="middle">×</text>
<rect class="b2" x="210" y="62" width="140" height="44" rx="8"/>
<text class="ts" x="280" y="78" text-anchor="middle" dominant-baseline="middle">8 轮</text>
<text class="ts" x="280" y="96" text-anchor="middle" dominant-baseline="middle">人均对话</text>
<text class="ts" x="365" y="84" text-anchor="middle" dominant-baseline="middle">×</text>
<rect class="b3" x="380" y="62" width="140" height="44" rx="8"/>
<text class="ts" x="450" y="78" text-anchor="middle" dominant-baseline="middle">2 条</text>
<text class="ts" x="450" y="96" text-anchor="middle" dominant-baseline="middle">每轮写入</text>
<text class="ts" x="535" y="84" text-anchor="middle" dominant-baseline="middle">=</text>
<rect class="b4" x="550" y="62" width="170" height="44" rx="8"/>
<text class="ts" x="635" y="78" text-anchor="middle" dominant-baseline="middle">160 万条每天</text>
<text class="ts" x="635" y="96" text-anchor="middle" dominant-baseline="middle">写入量</text>
<line class="la" x1="380" y1="110" x2="380" y2="132" marker-end="url(#arr-a)"/>
<rect class="b5" x="210" y="136" width="340" height="46" rx="9"/>
<text class="th" x="380" y="154" text-anchor="middle">一年 5.8 亿条</text>
<text class="ts" x="380" y="174" text-anchor="middle">而真正有用的可能不到百分之一</text>
<text class="ta" x="380" y="208" text-anchor="middle">写合并的作用不是省存储，是让检索还能准</text>
<rect class="bg" x="40" y="222" width="680" height="46" rx="9"/>
<text class="ts" x="380" y="240" text-anchor="middle" dominant-baseline="middle">库里九成九是噪声时，再好的召回也只是在噪声里挑</text>
<text class="ts" x="380" y="260" text-anchor="middle" dominant-baseline="middle">所以写侧要去重、合并、设过期，而不是只在读侧加重排</text>
</svg>
<figcaption>图 2：记忆系统的质量上限，在写入那一刻就定了</figcaption>
</figure>

## 七、什么时候不该优化

- 日活几百、单用户单会话：直接数据库读写更简单，缓存和队列的维护成本收不回来。
- 强一致业务（审批、账务）：用同步写与事务，不要 write-behind；记忆的「最终一致」在这里不适用。
- 还在验证产品形态：先把记忆写对，等到延迟和成本真的影响用户体验再优化，见 [从 MVP 到生产](#/blueprint/delivery-roadmap)。

## 例子：一次高并发下的记忆写冲突

场景：用户在手机和网页上同时开着会话，两边几乎同时更新同一条偏好记忆。

```text
T0   记忆：{ city: "北京", version: 7 }
T1   会话 A 读到 version 7
T2   会话 B 读到 version 7
T3   会话 A 写入 { city: "上海", version 8 }   成功
T4   会话 B 写入 { phone: "138...", version 8 } 冲突
```

T4 这一步的处理方式，决定了这套系统是不是能用：

| 做法 | 结果 | 代价 |
| --- | --- | --- |
| 后写覆盖 | A 写的「上海」丢了 | 静默丢数据，最糟 |
| 版本号拒绝，报错 | B 的写入失败 | 用户感知到「记不住」 |
| 版本号拒绝，**读新版本重试** | 两条都在 | 多一次读写 |
| 字段级合并 | 两条都在，无需重试 | 要求记忆是结构化的 |

第三行是最常见的选择，它要求每次写入都带上读到的版本号，服务端做比较交换。重试一次通常就够了——同一条记忆被三个会话同时改的概率极低。

第四行更优雅，但有前提：**记忆必须是结构化的字段，不能是一整段自然语言**。如果记忆存的是「用户住在北京，电话是……」这样一段话，就没法按字段合并，只能整体覆盖或整体重试。

这也反过来说明了一件事：**记忆的存储结构不是实现细节，它决定了并发下能做到什么。** 设计时如果图省事存成一大段文本，到了并发场景就只剩「覆盖」和「重试」两个选项，而前者会丢数据、后者在热点用户上会一直冲突。

## 深化：一致性预算比一致性本身更重要

不要给所有记忆数据定同一个一致性等级：

- **最近几条会话消息**：丢一条用户就能察觉，走同步缓存，写失败要重试；
- **长期偏好与画像**：晚几秒甚至几分钟都能接受，适合异步抽取与批量更新；
- **共享知识**：与文档版本绑定，更新后要能整体失效，不能逐条慢慢过期；
- **删除请求**：必须穿透所有缓存层与索引，并且留下审计记录。

> [!TIP] 用「用户能不能察觉」分级
> 能察觉的做强一致，察觉不到的做最终一致。这比一刀切的分布式事务便宜得多，也更符合 Agent 的实际使用方式。

## 常见坑

1. **缓存 key 少了隔离维度**：高命中率换来串台事故。
2. **异步写覆盖范围过大**：把审批结果和任务完成标记也异步掉，状态永远对不上。
3. **批量写没有幂等键**：重试一次就多一条历史。
4. **动态字段插进提示词前缀**：缓存命中率归零却没有明显代码变化。
5. **版本冲突静默覆盖**：新事实和旧事实谁赢全看请求顺序。
6. **删除只删数据库**：缓存、向量索引、日志快照里还留着用户数据。

## 自测题

> [!QUESTION] 为什么会话记忆在高并发下会成为瓶颈？
> 因为每轮请求都要读会话状态、读长期记忆、写短期消息，可能还要写长期事实；QPS 被放大成数倍存储 IO，同时注入上下文的 token 也随轮次增长。

> [!QUESTION] 写合并为什么必须带 event_id 和 seq？
> event_id 保证重复投递不会写两条，seq 保证同一会话里的事件按发生顺序写回，二者共同支撑异步写入的正确性。

> [!QUESTION] 为什么说不要给所有记忆数据同一个一致性等级？
> 最近几条消息丢失用户立刻能察觉，需要强一致；长期偏好晚几秒生效没人察觉，适合异步批量。分级可以显著降低写压力。

> [!QUESTION] 一个高活用户把缓存打满时，除了加 Redis 还能做什么？
> 用进程内短 TTL 缓存兜底热点，并把画像拆成稳定段与易变段，只让稳定段参与提示词前缀缓存；同时保留写后失效与完整隔离键。
