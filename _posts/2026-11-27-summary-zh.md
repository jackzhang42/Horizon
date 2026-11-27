---
layout: default
title: "Horizon Summary: 2026-11-27 (ZH)"
date: 2026-11-27
lang: zh
---

> 从 76 条内容中筛选出 5 条重要资讯。

---

1. [面向 AMD 显卡的 llama.cpp 分支：挖掘廉价高带宽 GPU 的推理潜力](#item-1) ⭐️ 7.0/10
2. [RansomwareHelp 首席技术官因秘密支付赎金被控电信欺诈](#item-2) ⭐️ 7.0/10
3. [博客呼吁打造主流且可形式化验证的编程语言](#item-3) ⭐️ 7.0/10
4. [Clay 人工智能负责人谈低成本 GTM 智能体的构建](#item-4) ⭐️ 7.0/10
5. [报道称 70 年几何悬案——照明猜想以六页证明告破](#item-5) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [面向 AMD 显卡的 llama.cpp 分支：挖掘廉价高带宽 GPU 的推理潜力](https://devnull.land/amd-specific-llama-cpp) ⭐️ 7.0/10

一个专门针对 AMD 显卡的 llama.cpp 分支被发布，并配有详细的技术文章，目标是在 2018 年前后的 gfx906 数据中心系列（MI50 / Radeon VII）以及较新的 RDNA 显卡等廉价 AMD 硬件上实现快速的大模型推理。该帖子在 Hacker News 上引发了约 377 分、90 条评论的热烈讨论。 二手市场上约 200 美元的旧款 AMD 数据中心显卡即可提供 32GB HBM2 显存和约 1 TB/s 的带宽，这种“每美元带宽”性价比连售价超过 3000 美元的当代消费级显卡都难以匹敌，因此经过调优的分支让自托管用户运行大模型的成本大幅降低。这也说明社区维护的推理代码可以延长那些已被厂商基本放弃的硬件的使用寿命。 gfx906 显卡没有张量核心，也不原生支持 bf16，因此优化工作主要集中在手工调优的矩阵运算内核、量化方案以及对老旧 ROCm 软件栈的兼容处理上。由于 AMD 已逐步停止对 gfx906（包括 MI50 和 Radeon VII）的官方 ROCm 支持，这类分支基本上需要自行承担后端维护工作。

hackernews · julianlam · 11月26日 17:11 · [社区讨论](https://news.ycombinator.com/item?id=50657265)

**背景**: llama.cpp 是一个开源 C/C++ 大模型推理库，由 Georgi Gerganov 于 2023 年 3 月发起，并与 GGML 张量库共同开发，如今已成为包括 Ollama 和 LM Studio 在内的几乎所有本地推理工具的事实标准内核。gfx906 是 AMD 用于其 7nm “Vega 20” 芯片的 GPU 架构，涵盖 Instinct MI50 数据中心卡和 Radeon VII。这类显卡计算性能一般，但配备了 HBM2（高带宽显存），因此在 LLM 解码这类受显存带宽制约的负载上依然很有吸引力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Llama.cpp">Llama.cpp</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/llama.cpp: LLM inference in C/C++</a></li>
<li><a href="https://en.wikipedia.org/wiki/Amd_MI50">Amd MI50</a></li>

</ul>
</details>

**社区讨论**: 评论者基本认同这类显卡的性价比，并给出了实测数据：一位 R9700 用户报告在 4 比特量化模型下预填充约 2400 tok/s、解码 150 tok/s，并能在显存中同时运行三条 20 万上下文的智能体任务流；一位 MI100 用户则称借助 Claude 将 Nvidia 内核移植到 ROCm 后，Qwen3.8 的吞吐量提升了两到三倍，并对移植内核做了数值验证。讨论还延伸到 llama.cpp 作为“模型动物园”的通用性，以及某个 M1 移植版本使部分模型速度提升约三倍，反映出社区对多硬件后端调优的普遍需求。

**标签**: `#llama.cpp`, `#AMD GPUs`, `#LLM inference`, `#local LLMs`, `#GPU optimization`

---

<a id="item-2"></a>
## [RansomwareHelp 首席技术官因秘密支付赎金被控电信欺诈](https://krebsonsecurity.com/2026/11/cto-of-ransomwarehelp-indicted-for-wire-fraud/) ⭐️ 7.0/10

美国罗德岛州的一个联邦大陪审团对现年 52 岁的 Juan Ricardo Palacio Escobar 提起电信欺诈指控，他是总部位于佛罗里达州的 RansomwareHelp 公司联合创始人兼首席技术官。检方指控该公司向客户宣称自己从不与攻击者谈判或支付赎金——这一承诺甚至写在其官网首页上——但私下却秘密向威胁行为者转账赎金。 此案的关键在于检验：当一家事件响应厂商的服务在技术上确实“交付了结果”，但其市场承诺却是虚假的，这是否构成刑事欺诈，从而可能为勒索软件谈判与数据恢复行业的运作方式确立判例。这也凸显了快速扩张的勒索软件恢复行业中普遍存在的信任问题——受害者往往无法核实中间商究竟替他们做了什么。 据 KrebsOnSecurity 报道，RansomwareHelp 在大约六年时间里一直宣传其专有的“高级密码学工具”和解密服务，声称可以完全避开赎金谈判。本案的起因之一是一家遭到 Lockbit 攻击的小型会计师事务所向该公司支付了诊断费求助；评论者还指出，文章描述了一次涉及虚构受害者和虚构勒索软件团伙的行动，最初报价约为 13,000 美元，另加 2,750 美元诊断费。

hackernews · Bender · 11月26日 17:47 · [社区讨论](https://news.ycombinator.com/item?id=50657645)

**背景**: 勒索软件是一种加密受害者文件、并索要加密货币以换取解密密钥的恶意程序。围绕这一威胁，已经形成了一个由事件响应和“勒索软件恢复”公司组成的产业，其中一些公司会代表受害者与攻击者谈判甚至支付赎金，另一些则以“绝不支付赎金”作为卖点。电信欺诈是美国联邦罪行，指通过跨州电子通信，以实质性的虚假承诺或陈述骗取钱财的行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2026/11/cto-of-ransomwarehelp-indicted-for-wire-fraud/">CTO of ‘RansomwareHelp’ Indicted for Wire Fraud – Krebs on Security</a></li>
<li><a href="https://www.crime-research.org/news/2026/11/ransomwarehelp-cto-indicted-wire-fraud-ransomware-negotiation/">Co-Founder of 'RansomwareHelp' Indicted for Wire Fraud Over ...</a></li>
<li><a href="https://www.ransomwarehelp.com/services/">Services - Ransomware Help</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论出人意料地具有分析性，不少人质疑这些事实是否真的达到了电信欺诈的法律门槛：wongarsu 指出欺骗行为很明显，但“欺诈意图”较为模糊，因为客户确实以自己接受的价格拿回了数据。avodonosov 认为仅 2% 的微薄利润（约 13,000 美元赎金上加了约 260 美元）以及诊断费是站得住脚的；lordnacho 则建议，只要在合同中明确写明授权支付赎金，就完全可以避免这个问题。也有少数人觉得这件事颇具黑色幽默，或对居然有人为该公司的做法辩护感到不解。

**标签**: `#cybersecurity`, `#ransomware`, `#fraud`, `#cybercrime`, `#business-ethics`

---

<a id="item-3"></a>
## [博客呼吁打造主流且可形式化验证的编程语言](https://blainehansen.me/post/mainstream-verifiable-language/) ⭐️ 7.0/10

Blaine Hansen 在 blainehansen.me 发表博客文章，主张业界需要一门主流的、可形式化验证的编程语言，而不是仅限于小众研究工具的方案。该文在 Hacker News 上引发热烈讨论（175 分、159 条评论），议题涵盖现有验证工具以及形式化证明是否真能带来更可靠的软件。 形式化验证工具已存在数十年，但一直局限于安全关键领域和分布式系统等细分场景，因此一门主流化的“验证优先”语言可能改变普通开发者思考正确性的方式。这场讨论也恰逢大语言模型让 Dafny、Lean 等面向证明的工具对非专家变得更易上手的时机。 评论者指出该领域已有大量先行工作，包括 Dafny、SPARK Ada、Why3、Verus、Frama-C 和 TLA+，它们分别针对不同的语言和验证风格。也有人主张走别的路线，例如 thomasahle 的 ProgLib 试图成为“编程界的 MathLib”，允许把用 Python、C++、Rust 或 SystemVerilog 写的代码导入 Lean 中进行证明，而不必把代码迁移到新语言。

hackernews · Lobsters · 11月27日 05:22 · [社区讨论](https://news.ycombinator.com/item?id=50663089)

**背景**: 形式化验证是指用数学逻辑和自动定理证明器来证明程序满足某项规约，而不仅仅是在若干样例输入上做测试。由 Leslie Lamport 开发的 TLA+ 是一种形式化规约语言，用于对并发与分布式系统建模和检查，已被 AWS、微软和 CrowdStrike 等公司采用，它描述的是设计而非可执行代码。另一类方法依赖更具表达力的类型系统，例如 Lean、Coq（现名 Rocq）、Agda、F* 和 Idris 等语言中的依赖类型，其中类型可以依赖于值并编码逻辑命题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/TLA+">TLA+ - Wikipedia</a></li>
<li><a href="https://www.learntla.com/">Learn TLA+ — Learn TLA+</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dependent_type">Dependent type - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪褒贬参半但参与度很高：一位评论者引用 Knuth 的告诫——代码只是被证明正确、并未真正运行过——并认为 TLA+ 规约有时并未实质提升软件质量，把烂代码归因于组织与审美层面的问题。另一位评论者 porcoda 指出“主流”来自采用而非设计目标，并追问为何早期面向验证的语言始终小众；spankalee 则表示文中描述的语言与他正在开发的 Zena 项目相似，该项目面向 WebAssembly GC，部分动机是为 AI 生成的代码提供沙箱化执行环境。

**标签**: `#formal-verification`, `#programming-languages`, `#type-systems`, `#software-reliability`, `#TLA+`

---

<a id="item-4"></a>
## [Clay 人工智能负责人谈低成本 GTM 智能体的构建](https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/) ⭐️ 7.0/10

在 Latent Space 的一篇访谈中，Clay 人工智能负责人 Jeff Barg 详细介绍了公司如何构建 GTM 智能体，包括企业资格筛选的经济性，并提出了一个引人注目的说法：大约 1500 美元就能对全球每一家公司完成资格筛选。 它从实践者角度具体展示了智能体系统如何应用于 GTM 工作流，使数据丰富、评分和外联能够大规模自动化，这会影响 B2B 销售与营销团队以及构建智能体基础设施的初创公司。 Barg 还强调了产品设计上的经验，例如客户不喜欢模型选择器，这表明智能体产品应把模型选择抽象掉；访谈还涉及 Clay 智能体化 GTM 系统背后的基础设施决策。

rss · Latent Space · 11月26日 23:02

**背景**: Clay 是一个收入平台，结合数据丰富、名单构建、账户评分和个性化外联，帮助 B2B 团队执行 GTM“打法”。GTM 智能体是自动化 GTM 流程部分环节的 AI 智能体，从研究公司到确定账户优先级和起草外联内容。随着越来越多厂商加入智能体功能，一个关键产品问题是应向用户暴露多少模型选择，还是将其隐藏在托管工作流之后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.clay.com/">Clay | Build systems to grow revenue</a></li>
<li><a href="https://fast.io/resources/topics/clay-gtm-agents/">Clay and GTM Agents Guides | Fastio</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#GTM`, `#LLM infrastructure`, `#product design`, `#startups`

---

<a id="item-5"></a>
## [报道称 70 年几何悬案——照明猜想以六页证明告破](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652745406&idx=2&sn=108a5e867a8bd75f7e51a3e8087a9232) ⭐️ 7.0/10

一篇发布于微信公众号的中文科普文章声称，一个悬置约 70 年的几何难题已被一份仅约六页的证明解决。标题中"点亮 8 颗太阳"的说法指向三维凸体的经典照明问题，其中猜想的上界正是 2^d = 8 个光源。 照明猜想由 Boltyanski 与 Hadwiger 约在 1960 年各自独立提出，是凸几何与组合几何中的基础性未解难题；一份简短而清晰的证明既因解决问题本身、也因论证的精简而值得关注。此类结果会引起离散几何学者的兴趣，并可能影响相关的覆盖与填装问题。 目前可见的正文严重残缺，并混杂了与之无关的推广类 RSS 片段，因此无法从该来源核实证明本身、作者身份与其确切适用范围；在预印本或期刊版本出现之前，读者应将该说法视为未经证实。所涉及的经典命题是：任意 d 维凸体最多可由 2^d 个点光源照亮；该猜想在低维情形以及许多特殊类型的凸体上已被证明成立。

rss · 新智元 · 11月27日 03:29

**背景**: 在照明问题中，若凸体外部的点光源与该边界点连成的射线不穿过凸体内部，则该边界点被这盏光源照亮；照亮整个表面所需的最少光源数称为照明数。Boltyanski 与 Hadwiger 在 1960 年猜想：在 d 维空间中该数值不超过 2^d，而平行多面体说明这个界是紧的。该问题还有一个等价表述，即用原凸体的同形缩小副本去覆盖它，因此它处于几何学与组合学的交汇处。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hadwiger_conjecture_(combinatorial_geometry)">Hadwiger conjecture (combinatorial geometry) - Wikipedia</a></li>
<li><a href="https://www.mathconjectures.com/conjectures/DG-006">Hadwiger–Levi Illumination Conjecture · Math Conjectures</a></li>
<li><a href="https://www.fields.utoronto.ca/talk-media/1/85/74/slides.pdf">Notes on the illumination parameters of convex bodies</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#geometry`, `#conjecture`, `#proof`, `#research`

---