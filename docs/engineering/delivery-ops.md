---
level: 进阶
tags: [配置管理, 密钥, CI/CD, 灰度, 回滚, SLO, 多环境, 提示词版本]
summary: 讲清 Agent 上线后的交付与运维：配置与密钥分层、提示词与用例集版本化、CI 门禁、部署形态、灰度回滚与 SLO 值班，并给出常见发布事故。
---

# 交付与运维：配置、CI/CD 与灰度

> [!ABSTRACT] 一句话版本
> - Agent 的「代码」不只是代码：**提示词、工具 schema、模型档位、评测用例集**都是需要版本化与回滚的发布物。
> - 配置分三层：**静态配置**（依赖 / 结构）、**环境配置**（地址 / 超时 / 预算）、**密钥**（环境变量或密钥服务，绝不进仓库）。
> - CI 门禁顺序：格式校验 → 单测 / 集成测试 → 索引与链接自检 → 评测冒烟与安全反例 → 灰度 → 全量。
> - 灰度与回滚要能**独立切换提示词版本与模型档位**，否则出问题时只能全量回滚代码。

## 一、发布流水线

<figure class="fig">
<svg viewBox="0 0 760 210" class="dg" role="img" aria-label="Agent 发布流水线：提交后依次经过静态校验、单测集成测试、评测冒烟与安全反例、灰度观察、全量发布，并保留快速回滚">
<rect class="b1" x="20" y="60" width="110" height="46" rx="9"/><text class="ts" x="75" y="83" text-anchor="middle" dominant-baseline="middle">提交变更</text>
<rect class="b2" x="146" y="60" width="110" height="46" rx="9"/><text class="ts" x="201" y="83" text-anchor="middle" dominant-baseline="middle">静态校验</text>
<rect class="b3" x="272" y="60" width="120" height="46" rx="9"/><text class="ts" x="332" y="83" text-anchor="middle" dominant-baseline="middle">单测 / 集成</text>
<rect class="b4" x="408" y="60" width="130" height="46" rx="9"/><text class="ts" x="473" y="83" text-anchor="middle" dominant-baseline="middle">评测 + 安全反例</text>
<rect class="b5" x="554" y="60" width="90" height="46" rx="9"/><text class="ts" x="599" y="83" text-anchor="middle" dominant-baseline="middle">灰度</text>
<rect class="b1" x="660" y="60" width="80" height="46" rx="9"/><text class="ts" x="700" y="83" text-anchor="middle" dominant-baseline="middle">全量</text>
<line class="l" x1="130" y1="83" x2="146" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="256" y1="83" x2="272" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="392" y1="83" x2="408" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="538" y1="83" x2="554" y2="83" marker-end="url(#arr)"/>
<line class="l" x1="644" y1="83" x2="660" y2="83" marker-end="url(#arr)"/>
<rect class="bg" x="20" y="132" width="720" height="52" rx="10"/>
<text class="t" x="380" y="152" text-anchor="middle" dominant-baseline="middle">发布物：代码 · 提示词版本 · 工具 schema · 模型档位 · 评测用例集 · 配置</text>
<text class="ts" x="380" y="172" text-anchor="middle">任一层异常可单独切换 / 回滚，不必全量回退代码</text>
</svg>
<figcaption>图 1：把「提示词也算发布物」是 Agent 交付与传统服务最大的差别</figcaption>
</figure>

## 二、配置与密钥分层

| 层 | 内容 | 放哪 |
| --- | --- | --- |
| 静态配置 | 依赖版本、框架结构、工具注册清单 | 代码仓库，纳入版本管理 |
| 环境配置 | 模型地址、超时、预算上限、检索 Top-K、灰度比例 | 配置中心 / 环境变量，按环境区分 |
| **密钥** | API Key、数据库口令、MCP Token | 密钥管理服务，**绝不进仓库 / 日志 / 截图** |
| 发布物版本 | 提示词版本、工具 schema 版本、模型档位 | 可独立切换的配置项 |

> [!CAUTION] 密钥泄漏的正确处置是轮换
> 删掉提交记录并不能让密钥失效。一旦进入公开仓库，第一时间**轮换密钥**，再清理历史与加忽略规则，见 [术语速查与准备](#/start/glossary)。

**提示词也要版本化**：改动提示词会显著改变行为，必须能回答「线上跑的是哪一版」「上一版指标是多少」，见 [提示词工程](#/llm/prompt-engineering)。

## 三、CI 里跑什么

| 阶段 | 检查 | 成本 |
| --- | --- | --- |
| 静态校验 | 文档登记、H1 一致、链接、索引是否最新（本站的 `check.py`） | 极低 |
| 单测 / 集成 | 工具与编排逻辑、真实装配链路（用替身） | 低 |
| 评测冒烟 | 少量关键正例 + 全部安全反例 | 中 |
| 全量评测 | 发布前或定期，含质量与成本指标 | 较高 |
| 安全门禁 | 越权 / 未审批写操作 / 注入类指标一票否决 | — |

> [!TIP] 把「内容正确性」也纳入 CI
> 像本站这样的笔记站点，链接失效、索引过期、页面未登记都是真实故障；`tools/check.py` 在每次 push 自动跑，就是最简单有效的一道门禁。

## 四、部署与灰度

| 关注点 | 做法 |
| --- | --- |
| 依赖与运行时 | 锁定依赖（BOM / 锁文件），容器化，镜像可复现 |
| 短任务 | 同步链路，配好网关超时与线程池，见 [生产级 Agent 架构全景](#/deep/agent-architecture) |
| 长任务 | 独立 worker / 工作流引擎，状态持久化，按 run_id 查询，别用 HTTP 超时兜底 |
| 灰度维度 | 按租户 / 用户比例 / 任务类型；可单独灰度新提示词或新模型档位 |
| 观察指标 | 正确率抽检、P95 延迟、单次成本、工具失败率、拒答率、安全告警 |
| 快速回滚 | 配置开关即可回退提示词 / 模型 / 工具集，代码回滚作为最后手段 |

## 例子：一次提示词改动，走完整条流水线

改动：在系统提示里加一句「回答时先给结论，再给依据」。

看起来只是一句话，走完的流程是这样的：

| 步骤 | 做了什么 | 耗时 | 挡住过什么 |
| --- | --- | --- | --- |
| 1. 提交到 Git | 提示词在仓库里，不在配置中心 | — | 让改动有 diff、有评审人 |
| 2. 提示词快照测试 | 比对拼出来的 prompt | 5 秒 | 曾发现占位符写错导致变量没替换 |
| 3. 评测集回归 | 60 条用例 | 3 分钟 | 这次掉了 2 条：答案变简短后漏了必须提到的免责声明 |
| 4. 修正后重跑 | 补一句「免责声明必须保留」 | 3 分钟 | 60/60 通过 |
| 5. 灰度 10% | 对比两组的采纳率 | 1 天 | — |
| 6. 全量 | 配置中心生效，记录操作人与版本 | 即时 | — |

第 3 步是这条流水线存在的全部理由。**「先给结论」这个改动看起来只会让回答更清楚，实际却让模型省略了结尾的免责声明**——这种副作用不跑评测集根本发现不了，而它在合规上是个事故。

两条由此而来的纪律：

**一、提示词必须进 Git。** 放在配置中心里直接改，就跳过了步骤 1 到 4。很多团队的做法是「提示词在配置中心，改了立即生效」，这等于让一个能改变系统行为的东西绕过了全部质量门。正确做法是：**Git 是唯一来源，配置中心只是分发渠道**，由流水线推送而不是人手改。

**二、灰度要对比业务指标，不是技术指标。** 这次改动的技术指标（延迟、错误率、token 数）几乎没变，真正变化的是「答案被采纳的比例」。只看技术指标的灰度，等于没灰度。

## 五、SLO 与值班

| 指标 | 关注 |
| --- | --- |
| 可用性 | 成功返回率、降级触发率 |
| 延迟 | P50 / P95 / P99，同步与长任务分开 |
| 成本 | 单次任务平均 token、预算熔断次数 |
| 质量 | 抽检正确率、拒答率异常波动 |
| 安全 | 越权拦截数、审批拒绝率、注入告警 |
| 可恢复性 | 长任务恢复成功率、检查点写入失败率 |

告警要能定位到 **run_id**，并附最近的发布物版本变更，否则「昨晚变差了」很难归因，见 [可观测性](#/engineering/observability)。

<figure class="fig">
<svg viewBox="0 0 760 292" class="dg" role="img" aria-label="图 2：哪些改动必须走发布流程，哪些可以热更新">
<text class="th" x="380" y="28" text-anchor="middle">改什么要走发布，改什么可以热更</text>
<rect class="bg" x="30" y="52" width="330" height="160" rx="10"/>
<text class="th" x="195" y="74" text-anchor="middle">必须走发布流程</text>
<text class="ts" x="195" y="104" text-anchor="middle">工具的实现与权限</text>
<text class="ts" x="195" y="128" text-anchor="middle">模型调用的编排逻辑</text>
<text class="ts" x="195" y="152" text-anchor="middle">输出 schema 的结构</text>
<text class="ta" x="195" y="184" text-anchor="middle">改错了是功能故障</text>
<rect class="bg" x="400" y="52" width="330" height="160" rx="10"/>
<text class="th" x="565" y="74" text-anchor="middle">可以热更，但要有审计</text>
<text class="ts" x="565" y="104" text-anchor="middle">提示词文本</text>
<text class="ts" x="565" y="128" text-anchor="middle">模型与温度等参数</text>
<text class="ts" x="565" y="152" text-anchor="middle">检索的条数与阈值</text>
<text class="ta" x="565" y="184" text-anchor="middle">改错了是质量劣化</text>
<text class="ta" x="380" y="236" text-anchor="middle">右边这列更危险：改一下立刻生效，而且不一定有人发现</text>
<rect class="bg" x="40" y="250" width="680" height="34" rx="9"/>
<text class="ts" x="380" y="267" text-anchor="middle" dominant-baseline="middle">所以热更那一列也要有版本号、有操作人、有一键回滚</text>
</svg>
<figcaption>图 2：质量劣化没有堆栈，只能靠版本记录倒查</figcaption>
</figure>

## 深化：配置与灰度的两条纪律

第一，密钥与提示词模板必须分离。改一句文案不该触发密钥轮换，轮换密钥也不该改动业务配置。

第二，灰度按租户或场景切，不按请求随机切。同一用户前后两次请求走不同版本，会让问题复现变得几乎不可能。

回滚时别忘了数据与索引版本：代码退回去了，但提示词模板、向量索引和记忆数据还是新版，行为依然回不去。

> [!TIP] 发布单上写清「怎么判断成功」
> 灰度期间看哪个指标、达到什么值才放量、什么情况立即回滚，都要提前定好。

## 常见坑

1. **只把代码当发布物**：提示词改了却没版本、没回归、没法回滚。
2. **密钥写进配置仓库**：泄漏后需要轮换，代价极高。
3. **全量评测放进每次提交**：CI 变慢变贵，最后被绕过。
4. **长任务用 HTTP 超时兜底**：连接断了任务还在跑，状态无处可查。
5. **灰度只能整体开关**：提示词与模型无法独立回退。
6. **没有基线对照**：灰度期间无法判断「是不是变差了」。

## 自测题

> [!QUESTION] 为什么说提示词也是发布物？
> 改提示词会显著改变行为，与改代码等价；必须版本化、可灰度、可回滚，并用固定用例集对比指标。

> [!QUESTION] 配置为什么要分静态 / 环境 / 密钥三层？
> 变更频率与安全级别不同：结构与依赖随代码走，地址与预算按环境变，密钥必须放密钥服务且绝不进仓库。

> [!QUESTION] 长任务部署为什么不能用 HTTP 超时兜底？
> 连接断了任务仍可能在执行；需要独立 worker / 工作流引擎、持久化状态与按 run_id 查询，超时按任务层级单独设。

> [!QUESTION] 灰度期间至少要看哪些指标？
> 抽检正确率、P95 延迟、单次成本、工具失败率、拒答率与安全告警，并与上一版基线对比。
