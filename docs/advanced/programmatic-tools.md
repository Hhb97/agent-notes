---
level: 深入
tags: [动态工具集, 工具检索, 代码编排, 沙箱, 工具选择]
summary: 工具多到塞不下时怎么办：工具检索、按阶段动态暴露、代码式编排三种做法，以及沙箱、白名单和回滚这些不可退让的执行边界。
---

# 程序化工具调用：动态工具集与代码式编排

> [!ABSTRACT] 一句话版本
> - 工具少于约 20 个时，直接全量暴露最好；再多就会**选错工具、参数乱填、提示词超长**。
> - 三种解法：**工具检索**（按语义找工具）、**按阶段暴露**（只给当前步骤需要的）、**代码式编排**（让模型写一段调用脚本）。
> - 代码式编排最省轮次，但风险也最高：代码必须在沙箱里跑，只能调白名单工具。
> - 无论哪种做法，**工具的权限校验仍在服务端**，见 [工具设计原则](#/tools/tool-design)。

## 一、问题：工具多了会怎样

把 200 个工具的定义全塞进提示词，会发生三件事：

- 提示词本身吃掉大量 token，且每轮都重复；
- 模型在相似工具间选错，例如「查询订单」与「查询订单明细」；
- 参数 schema 太多，模型开始猜字段。

典型症状是：工具越多，一次任务的调用轮次越多，但成功率反而在下降。

> [!NOTE] 先做减法
> 合并语义重复的工具、删掉长期没人用的工具，往往比引入复杂的选择机制更有效。

## 二、三种做法

| 做法 | 怎么选工具 | 适合 | 代价 |
| --- | --- | --- | --- |
| **工具检索** | 把工具描述当文档，按任务语义召回 Top-K | 工具多且领域分散 | 多一次检索，可能漏掉关键工具 |
| **按阶段暴露** | 状态机每个节点只挂载相关工具 | 流程相对固定的业务 | 需要显式管理阶段与工具集 |
| **代码式编排** | 模型生成一段脚本，脚本调用工具 | 多工具组合、批量处理 | 执行风险最高，需要沙箱与白名单 |

三种做法可以叠加：先按阶段缩小候选集，再在候选集里做检索，最后用代码编排减少往返。

## 三、代码式编排的执行边界

让模型写代码的吸引力在于：一次生成可以完成「查 A → 过滤 → 查 B → 汇总」四步，而不必四轮模型调用。但边界必须钉死：

<figure class="fig">
<svg viewBox="0 0 760 205" class="dg" role="img" aria-label="代码式编排的执行边界：模型生成脚本后进入沙箱，只能调用白名单工具，结果校验后回填上下文">
<rect class="b1" x="20" y="70" width="120" height="44" rx="9"/><text class="ts" x="80" y="92" text-anchor="middle" dominant-baseline="middle">模型生成脚本</text>
<rect class="b2" x="170" y="70" width="130" height="44" rx="9"/><text class="ts" x="235" y="92" text-anchor="middle" dominant-baseline="middle">静态检查</text>
<rect class="b3" x="330" y="70" width="130" height="44" rx="9"/><text class="ts" x="395" y="92" text-anchor="middle" dominant-baseline="middle">沙箱执行</text>
<rect class="b5" x="490" y="70" width="130" height="44" rx="9"/><text class="ts" x="555" y="92" text-anchor="middle" dominant-baseline="middle">白名单工具</text>
<rect class="b2" x="650" y="70" width="90" height="44" rx="9"/><text class="ts" x="695" y="92" text-anchor="middle" dominant-baseline="middle">结果校验</text>
<line class="l" x1="140" y1="92" x2="170" y2="92" marker-end="url(#arr)"/>
<line class="l" x1="300" y1="92" x2="330" y2="92" marker-end="url(#arr)"/>
<line class="l" x1="460" y1="92" x2="490" y2="92" marker-end="url(#arr)"/>
<line class="l" x1="620" y1="92" x2="650" y2="92" marker-end="url(#arr)"/>
<rect class="bg" x="170" y="140" width="400" height="42" rx="9"/>
<text class="ts" x="370" y="155" text-anchor="middle" dominant-baseline="middle">禁止网络任意访问、文件任意读写、动态 import</text>
<text class="ts" x="370" y="171" text-anchor="middle" dominant-baseline="middle">超时 · 输出配额 · 调用次数上限 · 幂等键</text>
<text class="ts" x="380" y="200" text-anchor="middle">脚本不是可运行代码的替代品，只是受控的编排描述</text>
</svg>
<figcaption>图 1：把模型输出当作「待审查的编排脚本」，而不是可执行程序</figcaption>
</figure>

四道检查缺一不可：

1. **静态检查**：只允许白名单函数与语法子集，禁止任意 import、网络、文件系统；
2. **沙箱执行**：墙钟超时、输出配额、调用次数上限；
3. **工具白名单**：脚本里没有的工具名直接拒绝，权限仍在服务端校验；
4. **结果校验**：输出 schema 与业务约束都要验，失败时把错误回灌给模型一次，最多重试一次。

> [!CAUTION] 不要执行模型给的任意代码
> 提示注入可以让模型生成一段看似合理的脚本。把脚本当不可信输入，沙箱和白名单是底线，见 [工具执行与沙箱](#/tools/sandbox-integration)。

## 四、案例一：200 个内部工具的报表分析

一个数据分析平台有 200 多个工具（各业务线的查询、口径、导出）。全量暴露时，工具选错率超过 20%，提示词每次约 18k token。

改造分两步：先按用户所属业务域做阶段过滤，剩下约 40 个；再对这 40 个做工具检索，每次只注入 Top-8 的定义。选错率降到 6%，提示词 token 降到约 3k。

关键点：**检索的是工具描述，不是工具名**。描述里要写清「什么时候用、什么时候别用」，见 [工具设计原则](#/tools/tool-design)。

## 五、案例二：代码式编排减少轮次

「找出近 7 天退款率最高的三个品类，并生成摘要」原本需要四轮模型调用：查数据 → 过滤 → 排序 → 总结。改成生成一段编排脚本后，一次调用完成查询与聚合，只把最终结果交回模型写摘要。

收益是延迟和成本下降；代价是需要维护脚本语法子集与沙箱。上线时保留一条兜底路径：脚本校验失败就退回逐步调用。

## 六、什么时候别用

- 工具少于 20 个：直接全量暴露，选型简单、可预测。
- 强审计场景：代码式编排的决策过程更难解释，审计成本高。
- 团队没有沙箱运维能力：不要为了省几轮调用引入一套自己管不住的执行环境。

> [!NOTE] 工具检索会漏工具
> 召回不到关键工具时，模型会「用现有工具硬凑」。评测里要单独量「正确工具是否进入候选集」，而不只是最终答案。

## 例子：200 个工具，三种做法的实际开销

任务：「把华东区上季度销售额按月汇总，和去年同期对比，生成一张表。」系统里有 200 个内部工具。

**做法一：全部工具都挂上去。**

```text
工具清单  200 × 约 120 token = 24000 token，每轮都要重发
轮次      6 轮（模型在相似的工具里反复试错）
总 token  约 160000
结果      第 3 轮选错了一个工具，拿到的是全国数据
```

工具清单比对话本身贵一个数量级，而且选不准。

**做法二：按场景动态裁剪。**

```text
先用一次小模型调用，从 200 个里选出相关的 8 个
工具清单  8 × 120 = 960 token
轮次      4 轮
总 token  约 18000
结果      正确
```

**做法三：代码式编排。**

```text
把 200 个工具的签名做成一份 API 文档（压缩表示，约 6000 token）
模型一次生成一段调用脚本：
    sales = query_sales(region="华东", quarter="2024Q3", group_by="month")
    last  = query_sales(region="华东", quarter="2023Q3", group_by="month")
    return build_table(sales, last)
轮次      1 轮生成 + 1 轮解释结果
总 token  约 12000
结果      正确
```

三者对比：

| | 工具清单开销 | 轮次 | 总 token | 风险 |
| --- | --- | --- | --- | --- |
| 全挂 | 24000/轮 | 6 | 160000 | 选错工具 |
| 动态裁剪 | 960/轮 | 4 | 18000 | 裁掉了该用的工具 |
| 代码式编排 | 6000（一次） | 2 | 12000 | **要执行生成的代码** |

做法三最省，省在两处：工具描述只发一次而不是每轮重发，以及多步编排在一次生成里完成而不是来回几轮。

但它的风险也最特别：**前两种做法里，模型最多调错工具；第三种里，模型产出的是要被执行的代码**。所以它必须配上那三道检查（白名单、静态检查、沙箱），而那三道检查本身的开发和维护成本，要算进这个方案的账里——**省下的 6000 token 一天也就几十块，而那三道闸是一个长期要维护的东西**。

## 深化：生成代码不等于允许执行任意代码

模型写的脚本本质上是一种**受控的编排描述**。它可以表达「先查 A 再查 B」，但不该表达「打开网络连到某个地址」。

判断一条边界该不该存在，问自己：**如果这段脚本完全是恶意的，最坏能造成什么？** 答不上来，说明沙箱、白名单或配额还缺一层。

> [!TIP] 把脚本纳入轨迹记录
> 记录生成了什么脚本、静态检查是否通过、执行了哪些工具调用。出问题时才能定位是模型写错还是执行环境放错。

<figure class="fig">
<svg viewBox="0 0 760 254" class="dg" role="img" aria-label="图 2：执行模型生成的编排脚本前必须通过的三道检查">
<text class="th" x="380" y="28" text-anchor="middle">生成代码可以，执行任意代码不行</text>
<rect class="b1" x="30" y="62" width="170" height="40" rx="8"/>
<text class="ts" x="115" y="82" text-anchor="middle" dominant-baseline="middle">模型生成一段脚本</text>
<line class="l" x1="200" y1="82" x2="218" y2="82" marker-end="url(#arr)"/>
<rect class="b3" x="220" y="62" width="170" height="40" rx="8"/>
<text class="ts" x="305" y="76" text-anchor="middle" dominant-baseline="middle">① 语法解析</text>
<text class="ts" x="305" y="92" text-anchor="middle" dominant-baseline="middle">只允许白名单调用</text>
<line class="l" x1="390" y1="82" x2="408" y2="82" marker-end="url(#arr)"/>
<rect class="b3" x="410" y="62" width="170" height="40" rx="8"/>
<text class="ts" x="495" y="76" text-anchor="middle" dominant-baseline="middle">② 静态检查</text>
<text class="ts" x="495" y="92" text-anchor="middle" dominant-baseline="middle">禁止导入与反射</text>
<line class="l" x1="580" y1="82" x2="598" y2="82" marker-end="url(#arr)"/>
<rect class="b2" x="600" y="62" width="130" height="40" rx="8"/>
<text class="ts" x="665" y="76" text-anchor="middle" dominant-baseline="middle">③ 沙箱执行</text>
<text class="ts" x="665" y="92" text-anchor="middle" dominant-baseline="middle">限时限资源</text>
<text class="ta" x="380" y="130" text-anchor="middle">三道都过了才执行，任何一道不过就当生成失败重来</text>
<rect class="bg" x="40" y="146" width="680" height="100" rx="9"/>
<text class="th" x="380" y="166" text-anchor="middle">为什么不能少任何一道</text>
<text class="ts" x="380" y="190" text-anchor="middle">只做白名单：模型可以用白名单里的函数拼出危险组合</text>
<text class="ts" x="380" y="212" text-anchor="middle">只做静态检查：绕过方式太多，检查永远追不上</text>
<text class="ts" x="380" y="234" text-anchor="middle">只做沙箱：沙箱逃逸是真实存在的，而且很难发现</text>
</svg>
<figcaption>图 2：三道检查是互补的，任何一道都挡不住另外两道的缺口</figcaption>
</figure>

## 常见坑

1. **工具描述只写名字**：检索不到，模型也判断不了该用哪个。
2. **工具检索只召回不校验**：关键工具没进候选集，答案必然硬凑。
3. **沙箱只限制文件系统没限制网络**：照样能把数据带出去。
4. **脚本失败无限重试**：错误回灌一次就够，再失败要退回逐步调用。
5. **没有调用次数上限**：脚本里一个循环就能把工具打爆。
6. **把生成代码当可信输入**：提示注入最容易在这里造成实质损害。

## 自测题

> [!QUESTION] 工具太多会带来哪些问题？
> 提示词 token 暴涨、模型在相似工具间选错、参数乱填；工具越多，轮次越多但成功率可能下降。

> [!QUESTION] 三种工具选择做法各适合什么场景？
> 工具检索适合领域分散的大量工具；按阶段暴露适合流程固定的业务；代码式编排适合多工具组合与批量处理，但执行风险最高。

> [!QUESTION] 代码式编排为什么必须有沙箱和白名单？
> 模型输出可能被提示注入污染，脚本属于不可信输入；沙箱限制资源与网络，白名单限制能调用的工具，权限仍在服务端校验。

> [!QUESTION] 工具检索方案要单独评什么指标？
> 正确工具是否进入候选集（工具召回率），而不只是最终答案正确率；漏掉关键工具时模型只能用现有工具硬凑。
