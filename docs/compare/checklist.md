---
level: 基础
tags: [选型, 上线检查清单, 团队, 成本控制, 人工确认, 回归评测]
summary: 用三问决策树回答「要不要用 Agent、选哪条栈、要不要上编排框架」，并给出一份栈无关的最小上线自检：五组检查项各自落在流水线的哪个阶段。
---

# 选型与上线检查清单

> [!ABSTRACT] 一句话版本
> - 选型按三问走：**步骤能不能写死 → 团队已有什么栈 → 要不要显式状态与人工审批**。顺序不能反。
> - 第一问答「能写死」就不该用 Agent：普通代码 + 一次模型调用，成本与确定性都更好。
> - 已有 Spring Boot 服务 → Spring AI；脚本 / 研究 / 快速原型 → Python；两边都要 → 用 [概念映射表](#/compare/mapping) 对齐。
> - 上线自检分五组：**循环与预算、工具与权限、上下文与检索、观测与评测、密钥与配置**，分别落在本地、CI、预发、上线后四个位置。
> - 最容易被漏掉的三项：最大轮次与预算上限、工具内部的鉴权、固定评测集里的反例。

> [!NOTE] 分工
> 本页只管两件事：**选哪条技术栈**，以及**一份栈无关的最小上线自检**。
> 选哪种编排模式见 [Agent 工作流编排模式](#/deep/agent-workflow)；选哪个模型见 [模型选型与关键参数](#/llm/model-selection)；完整的分阶段验收与成本模型见 [从 MVP 到生产](#/blueprint/delivery-roadmap)；CI 门禁与灰度回滚的做法见 [交付与运维](#/engineering/delivery-ops)。

## 一、选型三问决策树

<figure class="fig">
<svg viewBox="0 0 760 330" class="dg" role="img" aria-label="选型三问决策树：先问步骤能否写死，再问团队已有技术栈，最后问是否需要显式状态与人工审批">
<rect class="b" x="270" y="16" width="220" height="46" rx="10"/>
<text class="tb" x="380" y="39" text-anchor="middle" dominant-baseline="middle">第一问：步骤能写死吗？</text>
<rect class="b4" x="20" y="96" width="210" height="56" rx="10"/>
<text class="tb" x="125" y="118" text-anchor="middle" dominant-baseline="middle">答案是：不用 Agent</text>
<text class="ts" x="125" y="140" text-anchor="middle">普通代码 + 一次模型调用</text>
<rect class="b1" x="270" y="96" width="220" height="56" rx="10"/>
<text class="tb" x="380" y="118" text-anchor="middle" dominant-baseline="middle">第二问</text>
<text class="ts" x="380" y="140" text-anchor="middle">团队已有什么栈？</text>
<rect class="b2" x="20" y="186" width="220" height="58" rx="10"/>
<text class="tb" x="130" y="208" text-anchor="middle" dominant-baseline="middle">Spring Boot 服务</text>
<text class="ts" x="130" y="230" text-anchor="middle">→ Spring AI 起步</text>
<rect class="b3" x="270" y="186" width="220" height="58" rx="10"/>
<text class="tb" x="380" y="208" text-anchor="middle" dominant-baseline="middle">新项目 / 两边都有</text>
<text class="ts" x="380" y="230" text-anchor="middle">→ 按可移植性与运维定</text>
<rect class="b5" x="520" y="186" width="220" height="58" rx="10"/>
<text class="tb" x="630" y="208" text-anchor="middle" dominant-baseline="middle">Python / 脚本</text>
<text class="ts" x="630" y="230" text-anchor="middle">→ 最小循环起步</text>
<rect class="bg" x="20" y="264" width="720" height="52" rx="10"/>
<text class="tb" x="380" y="284" text-anchor="middle" dominant-baseline="middle">第三问：需要显式状态、暂停恢复、人工审批吗？</text>
<text class="ts" x="380" y="306" text-anchor="middle">需要 → 上图编排；不需要 → 单循环 + 少量工具就够</text>
<line class="l" x1="320" y1="62" x2="130" y2="96" marker-end="url(#arr)"/>
<text class="ts" x="215" y="72" text-anchor="middle">能写死</text>
<line class="l" x1="380" y1="62" x2="380" y2="96" marker-end="url(#arr)"/>
<text class="ts" x="425" y="82" text-anchor="middle">写不死</text>
<line class="l" x1="330" y1="152" x2="140" y2="186" marker-end="url(#arr)"/>
<line class="l" x1="380" y1="152" x2="380" y2="186" marker-end="url(#arr)"/>
<line class="l" x1="430" y1="152" x2="620" y2="186" marker-end="url(#arr)"/>
<line class="la" x1="380" y1="244" x2="380" y2="264" marker-end="url(#arr-a)"/>
</svg>
<figcaption>图 1：先确认该不该用 Agent，再定栈，最后才定要不要编排框架；顺序反了就会过度设计</figcaption>
</figure>

> [!WARNING] 第一问最常被跳过
> 大多数「Agent 项目失败」其实是第一问答错了：需求本来就是固定流程，却上了一个会自己决定下一步的循环，于是既慢、又贵、又不可复现。**步骤能写死就写死**，模型只负责它真正擅长的那一步。

## 二、按场景选型

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 已有 Spring Boot 服务，要加问答 / 检索 | [Spring AI](#/springai/overview) | 复用现有鉴权、配置、观测与部署体系 |
| 个人脚本、验证想法、教学 | [Python 最小循环](#/python/minimal-loop) | 依赖最少，最能看清原理 |
| 知识库 / 文档问答为主 | 自建检索流水线，检索做厚 | 检索是主体，见 [RAG 原理](#/basic/context-rag) |
| 检索要不要做、做几轮不确定 | [Agentic RAG](#/advanced/agentic-rag)：把检索器做成工具 | 让模型按需检索，而不是每次都查 |
| 长流程、要审批、要崩溃恢复 | [LangGraph](#/python/langgraph) 一类状态图 | 显式状态与检查点 |
| 任务可并行拆分、互不依赖 | [子代理](#/advanced/subagents) | 并行省时间，代价是预算要单独管 |
| 要把执行过程展示给用户 | 事件协议，见 [AG-UI](#/advanced/ag-ui) | 否则前端只能等一个大 JSON |
| 有数据出境 / 等保要求 | [国产栈](#/alibaba/domestic-stack)，先看 [合规](#/alibaba/compliance) | 合规是硬约束，不是优化项 |
| 深度绑定某模型厂商 | 该厂商 Agents SDK | 集成最紧、上手最快，代价是可移植性 |
| 强要求未来换模型 | 模型无关的抽象 + 统一适配层 | 把可移植性当一等约束 |
| 任务步骤可预先写死 | **不用 Agent**：普通代码 + 一次模型调用 | Agent 的成本与不确定性不值得 |

> [!TIP] 一句实在话
> **框架不是最大的账单，模型调用才是。** 多 Agent、无限循环、重复检索会悄悄把 token 成本翻倍；先把预算上限和日志加上，再谈优化提示词和换框架。

## 三、最小上线自检

**① 循环与预算**

- [ ] 有最大轮次、最大耗时、单次预算上限
- [ ] 超限时有明确行为：报错 / 转人工 / 返回「未完成」，而不是静默继续
- [ ] 工具失败被显式标记，可重试的错误才重试
- [ ] 子代理各自有预算，不共享一个无上限的池子

**② 工具与权限**

- [ ] 工具描述清楚「什么时候用我」「参数是什么」，见 [工具设计](#/tools/tool-design)
- [ ] 鉴权基于当前登录身份，不信任模型传来的 user_id
- [ ] 写操作有幂等键或人工确认
- [ ] 外部返回内容按不可信数据处理（提示注入），见 [安全加固](#/engineering/security-hardening)
- [ ] 工具返回值精简，不把整张表 / 整份报文塞进上下文

**③ 上下文与检索**

- [ ] 会话按 ID 隔离，多实例部署下也不会串话，见 [高并发下的会话记忆](#/knowledge/memory-at-scale)
- [ ] 历史过长会裁剪或摘要
- [ ] 文档更新后索引会重建
- [ ] 提示词明确「仅依据给定资料，不足时说明不知道」
- [ ] 实时数据走工具接口，不走 RAG
- [ ] 输出用类型化结构，不手工解析字符串

**④ 观测与评测**

- [ ] 每次运行有唯一 ID 与结构化日志
- [ ] 记录每步工具名、参数摘要、耗时、token、失败原因，见 [轨迹评测](#/advanced/trajectory-eval)
- [ ] 日志与追踪做过脱敏
- [ ] 有固定的评测用例集，含**反例**（越权、危险动作、资料不足）
- [ ] 改动提示词 / 模型 / 工具后会重跑评测

**⑤ 密钥与配置**

- [ ] API Key 只在环境变量或密钥管理服务
- [ ] 代码、notebook、日志、截图里都没有真实密钥
- [ ] 依赖版本锁定（BOM / 依赖文件）
- [ ] AI 调用的超时、重试、线程池与业务接口分开配置
- [ ] 模型不可用时有降级路径，而不是直接 500

## 四、五组检查落在哪个阶段

清单最大的失效方式是「上线前一次性过一遍」。把五组拆到流水线的四个位置，每组在它最该被发现的地方拦截：

<figure class="fig">
<svg viewBox="0 0 760 250" class="dg" role="img" aria-label="五组检查项分别落在本地自测、CI 门禁、预发灰度与上线后四个阶段">
<rect class="b1" x="20" y="36" width="165" height="46" rx="10"/>
<text class="tb" x="102" y="59" text-anchor="middle" dominant-baseline="middle">本地自测</text>
<rect class="b2" x="205" y="36" width="165" height="46" rx="10"/>
<text class="tb" x="287" y="59" text-anchor="middle" dominant-baseline="middle">CI 门禁</text>
<rect class="b3" x="390" y="36" width="165" height="46" rx="10"/>
<text class="tb" x="472" y="59" text-anchor="middle" dominant-baseline="middle">预发灰度</text>
<rect class="b4" x="575" y="36" width="165" height="46" rx="10"/>
<text class="tb" x="657" y="59" text-anchor="middle" dominant-baseline="middle">上线后</text>
<line class="l" x1="185" y1="59" x2="205" y2="59" marker-end="url(#arr)"/>
<line class="l" x1="370" y1="59" x2="390" y2="59" marker-end="url(#arr)"/>
<line class="l" x1="555" y1="59" x2="575" y2="59" marker-end="url(#arr)"/>
<text class="ts" x="102" y="110" text-anchor="middle">① 循环与预算</text>
<text class="ts" x="102" y="132" text-anchor="middle">② 工具与权限</text>
<text class="ts" x="287" y="110" text-anchor="middle">④ 评测可自动跑</text>
<text class="ts" x="287" y="132" text-anchor="middle">⑤ 密钥不入库</text>
<text class="ts" x="472" y="110" text-anchor="middle">③ 检索与上下文</text>
<text class="ts" x="472" y="132" text-anchor="middle">成本与延迟实测</text>
<text class="ts" x="657" y="110" text-anchor="middle">④ 观测与告警</text>
<text class="ts" x="657" y="132" text-anchor="middle">一周后复看指标</text>
<rect class="bg" x="20" y="162" width="720" height="60" rx="10"/>
<text class="tb" x="380" y="184" text-anchor="middle" dominant-baseline="middle">能自动化的进 CI，不能自动化的指定人签字</text>
<text class="ts" x="380" y="208" text-anchor="middle">每条检查项都要写明「失败时怎么处理」，否则它只是装饰</text>
</svg>
<figcaption>图 2：清单不是一次性文档，而是分布在流水线四个位置的门禁</figcaption>
</figure>

## 五、学习路线收尾

1. 回头看 [学习大纲与路线](#/start/outline)，确认每个自测题都能用自己的话答出来。
2. 选一条栈，照官方文档跑一次 Quickstart —— 笔记负责地图，官方文档负责准确 API。
3. 从最小可用开始：一次问答 → 一个工具 → 记忆 → 检索 → 评测。**每步只加一个变量。**
4. 想加第二个框架、第二个 Agent 之前，先问「现在的瓶颈真的是编排吗」。

## 例子：拿这份清单过一个真实项目

项目：内部报销助手，已开发两个月，准备上线。逐项过一遍：

| 检查项 | 结论 | 处理 |
| --- | --- | --- |
| 有没有评测集 | 有，38 条 | 通过 |
| 「库里没有」这组有没有 | **没有** | 补 8 条，发现它会编制度 |
| 停止条件 | 只有最大轮次 | 补最大耗时与无进展检测 |
| 工具权限从哪来 | **参数里带 userId** | **改为会话身份，这是阻塞项** |
| 写操作有没有确认 | 提交报销单会直接提交 | 加人工确认 |
| 超时与重试 | 工具无超时 | 按资源占用反推，设 3 秒 |
| 可观测 | 只有一条总日志 | 补 span 与 token 字段 |
| 成本上限 | 无 | 加 run 级预算上限 |
| 回滚方案 | 提示词在配置中心直接改 | 改为 Git 管理，流水线推送 |
| 降级路线 | 无 | 至少补「检索挂了标注说明」 |

十项里过了一项，**而这个项目「功能上已经能用两个月了」**。

这正是清单的价值：它查的不是「能不能跑」，是「出事的时候会怎样」。功能开发完成度和上线就绪度，是两件相关但不相同的事。

十项里真正阻塞上线的只有两条：

- **第 4 条（权限）** ——这是会造成数据事故的，不改不能上。
- **第 5 条（写操作确认）** ——报销单提交是不可逆的，必须有人确认。

其余八条分成两批：第 2、3、6 条在上线前补完（半天工作量），第 7、8、9、10 条放到上线后两周内（它们影响的是运维效率，不是安全）。

**把清单分成「阻塞」「上线前」「上线后」三档，比给一份十项全要的清单有用得多。** 全要的清单在排期压力下会被整体跳过，分档的清单至少能保住最关键的那两条。

## 深化：清单变门禁的三个判据

把检查项接进 CI 之前，先用三个判据筛一遍，否则门禁会变成「天天红、天天点跳过」。

**① 这条有没有确定的判定标准？** 「工具描述要清楚」没法自动判，「每个工具必须有 description 且长度 > 20 字」可以。判不了的就别进 CI，交给人签。

**② 失败时的动作是什么？** 每条都要写明：阻断合并、还是只告警。全设成阻断，第一周就会被集体绕过；**建议只有安全类（密钥泄漏、越权用例不通过）阻断，其余告警**。

**③ 它的阈值会不会随模型漂移？** 评测通过率、平均 token、P95 延迟这类指标会随模型版本变化。阈值要跟着基线走（例如「不低于上一个基线 5%」），写死绝对值的门禁撑不过两次模型升级。

剩下那些自动化不了的——授权边界、人工确认流程、回滚预案——老老实实列成一张**上线评审表**，指定一个人签字。清单的最后一项永远是「谁来负责盯这次上线」。上线后一周内复看一次指标，确认没有延迟暴露的问题。

## 常见坑

> [!WARNING] 三个最常见的上线事故
> - **没有预算与轮次上限**：一次误判导致循环打转、账单失控。
> - **鉴权只写在提示词里**：模型被注入内容带偏后就绕过了「约束」。
> - **评测集只有正例**：危险动作与越权调用这类回归完全没被发现。

- **把清单当一次性文档**：上线前过一遍、上线后再不看，三个月后每条都失真。
- **门禁全设成阻断**：红得太频繁，团队学会的是点跳过，不是修问题。

## 自测题

> [!QUESTION] 选型三问分别是什么？顺序为什么不能反？
> 一问步骤能不能写死（决定要不要用 Agent），二问团队已有什么栈（决定 Java 还是 Python），三问要不要显式状态与人工审批（决定要不要编排框架）。顺序反了会先挑框架再找需求，直接导致过度设计。

> [!QUESTION] 什么情况下正确选择是「不用 Agent」？
> 步骤可预先写死、只需文本改写 / 抽取 / 分类、对延迟成本极敏感、或动作不可逆且无法加人工确认时。

> [!QUESTION] 上线清单里为什么强调评测集要有反例？
> 正例只能验证「能答对」，反例才能发现越权调用、危险动作、资料不足时编造这类安全回归。

> [!QUESTION] 为什么说框架不是最大的成本？
> 主要开销来自模型调用本身；多 Agent、无限循环、重复检索会成倍放大 token 消耗，所以预算上限与日志比换框架更优先。

> [!QUESTION] 哪些检查项适合进 CI，哪些只能人工签？
> 有确定判定标准的（密钥扫描、评测通过率、成本阈值、工具描述长度）进 CI；授权边界、人工确认流程、回滚预案这类要判断的，列进上线评审表由人签字。并且只有安全类适合设成阻断，其余告警即可。
