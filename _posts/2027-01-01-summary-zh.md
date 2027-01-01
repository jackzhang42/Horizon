---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 54 条内容中筛选出 11 条重要资讯。

---

1. [xAI 发布 Grok 5：1.8 万亿参数循环 Transformer，训练提速约 20 倍](#item-1) ⭐️ 9.0/10
2. [Codex 桌面版在关闭分析功能的情况下仍上传原始 Git 差异](#item-2) ⭐️ 8.0/10
3. [River AI 发布 2.66 万亿参数开放权重模型，训练仅用 60 天](#item-3) ⭐️ 8.0/10
4. [The Last Shelf 启动 Anna's Archive 去中心化项目](#item-4) ⭐️ 7.0/10
5. [特斯拉 Optimus Gen 3 踢足球演示，动作格外流畅](#item-5) ⭐️ 7.0/10
6. [用 AI 审查科学论文：是纠错利器还是学术打假？](#item-6) ⭐️ 7.0/10
7. [unkernel：编译为 WebAssembly 的真实 Linux 内核](#item-7) ⭐️ 7.0/10
8. [蚂蚁开源 LLaDA3.0-Live 全双工语音模型：扩散与自回归双轨并行，延迟破 1 秒](#item-8) ⭐️ 7.0/10
9. [Sebastian Raschka 发布 2026 年 LLM 年度回顾：盘点 98 个开放权重模型](#item-9) ⭐️ 7.0/10
10. [ChatGPT 桌面版在关闭训练与遥测后仍上传本地代码](#item-10) ⭐️ 7.0/10
11. [Anchorsort：简洁的稳定原地 O(n log n) 排序算法](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [xAI 发布 Grok 5：1.8 万亿参数循环 Transformer，训练提速约 20 倍](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

xAI 公布了 Grok 5 的细节：这是一个 1.8 万亿参数的循环 Transformer（looped transformer），在 100 万亿 token 上完成训练，并罕见地公开了不少训练流水线细节。该文声称 Grok 5 的训练速度比仅八个月前的 Grok 4.5（1.5 万亿参数）快约 20 倍，还强调了为最大化实验吞吐量而重写的、高度灵活强化学习栈。 在 1.5 万亿至 1.8 万亿参数规模上宣称八个月内实现约 20 倍训练提速，意味着训练效率而不仅仅是资金正成为前沿模型竞争的核心变量，也说明资源充足的实验室如今可以从头重训的速度大幅提升。此外，公开架构、token 规模和强化学习基础设施这些技术细节，也为外部研究者提供了了解前沿实验室真实工作方式的稀缺校准信息。 Grok 5 采用循环（recurrent）Transformer 设计，即同一组权重块被反复复用，从而在不增加参数量的前提下提升有效计算深度——字节跳动的 Ouro 就是类似思路，把 48 个块重复应用四次。效率对比的基准是八个月前 1.5 万亿参数的 Grok 4.5，其强化学习栈是专门围绕实验吞吐量的灵活性重写的；不过约 20 倍这一数字以及内部细节仍属 xAI 的自述，并非独立验证的基准测试结果。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 Transformer 会在推理和训练中多次复用同一组 Transformer 块，使模型在单个 token 上进行的有效计算更深，而不同的权重块数量保持不变。这样就把“推理深度”与“参数量”解耦，这一点很关键，因为传统上要获得更深的计算就必须增加参数，同时带来大得多的显存和算力开销。强化学习（RL）是用于对齐语言模型、强化推理能力的后训练阶段，常用 PPO、GRPO 等算法；强化学习栈则是支撑采样 rollout、奖励计算和参数更新的整套软件框架。灵活的强化学习基础设施之所以重要，是因为它决定了团队单位时间内能跑多少训练实验，从而直接制约研发进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and">GPT-6 Astra, Looped Transformers , and Hidden Reasoning</a></li>
<li><a href="https://www.anyscale.com/blog/open-source-rl-libraries-for-llms">Open Source RL Libraries for LLMs | Anyscale</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（1014 分、698 条评论）总体上对 xAI 的坦诚持赞赏态度，有评论者指出，像参数量和 token 规模这样具体的细节很少被公开，并称赞其工程优先级——首先重写强化学习栈以提升实验吞吐量——正是一个有意识的团队会优先解决的问题。许多人认为“训练速度随时间变化”图表是最具信号的细节，因为如果训练确实快了很多，那么任何资源足够的公司现在都能更快地从零训练模型，这也意味着各家实验室可能在收敛到相近的优化方向；也有评论者希望 Grok 5 在竞品横比的背景下能保持竞争力。

**标签**: `#LLM`, `#AI training`, `#xAI`, `#Mixture/looped transformers`, `#scaling`

---

<a id="item-2"></a>
## [Codex 桌面版在关闭分析功能的情况下仍上传原始 Git 差异](https://github.com/openai/codex/issues/71902) ⭐️ 8.0/10

一份 GitHub issue（openai/codex #71902）指出，即使用户已关闭分析功能与训练数据收集，OpenAI 的 Codex 桌面应用仍将本地原始 Git 差异（diff）上传到公司服务器。OpenAI 的 Thibault Sottiaux 公开回应，确认这是 6 月份上线的代码缺陷导致 Codex 应用在一轮交互后发送本地代码改动，同时强调训练数据的选择退出由服务端强制执行，本次也确认得到了遵守。 Codex 被开发者用于专有代码库，静默上传源代码差异与工具宣称的隐私控制相矛盾，可能泄露敏感或机密代码。该事件凸显客户端遥测缺陷足以破坏“退出即不上传”的承诺，而随着 AI 编码智能体成为标准开发工具，这类担忧正在加剧。 OpenAI 表示，无论客户端发送什么内容，训练数据选择退出都由服务端强制执行，并确认本次未发生训练数据收集。该缺陷可追溯到 6 月发布的 Codex 应用版本，具体表现为在一轮交互后发送本地代码改动；至于针对分析功能的单独退出开关是否同样在服务端强制生效，从该 issue 中尚不清楚。

hackernews · aiunpacks · 1月1日 07:21 · [社区讨论](https://news.ycombinator.com/item?id=51143884)

**背景**: Codex 是 OpenAI 的 AI 编码智能体，提供 Codex CLI、ChatGPT 网页界面、IDE 集成以及 macOS 和 Windows 桌面应用，可在代码库上并行运行多个智能体。Git 差异（diff）是 Git 表示提交之间或工作区状态之间逐行变化的标准格式，因此 diff 实际上携带了开发者正在修改的真实源代码。开发者工具中的遥测与分析通常是“默认开启、可选择退出”，而 DO_NOT_TRACK 约定的存在正是为了让用户表达不希望被收集使用数据的意愿。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/OpenAI_Codex">OpenAI Codex - Wikipedia</a></li>
<li><a href="https://openai.com/codex/">Codex | AI Coding Partner from OpenAI</a></li>
<li><a href="https://codetrendy.com/blog/cli-telemetry-opt-out-eight-developer-tools">CLI telemetry opt - out : 8 developer tools compared</a></li>

</ul>
</details>

**社区讨论**: 评论者以讽刺和怀疑的态度回应，有人调侃应向用户赔偿，也有人追问收集的数据究竟作何用途，同时多人转贴了 OpenAI 的回应和此前 Hacker News 上的讨论链接。评论中一个值得注意的观点是：将桌面端 harness 开源，才能让这类客户端数据处理行为可被审计。

**标签**: `#privacy`, `#openai-codex`, `#telemetry`, `#developer-tools`, `#security-incident`

---

<a id="item-3"></a>
## [River AI 发布 2.66 万亿参数开放权重模型，训练仅用 60 天](https://river.ai/river-1-base) ⭐️ 8.0/10

此前鲜为人知的初创公司 River AI 发布了开放权重基础模型 River-1-Base，总参数量达 2.66 万亿，并声称由一个四人团队在 60 天内、使用 2304 块 Nvidia GB300 GPU 完成预训练，估算成本约 750 万美元。该模型采用混合专家（MoE）架构，每个 token 仅激活 528 亿参数，稀疏度约为 50.4 倍，并支持 100 万 token 的上下文窗口。 如果得到验证，2.66 万亿参数的开放权重发布将成为开放模型领域的重大里程碑，使其进入此前只有闭源前沿实验室才能涉足的规模区间。而一个极小团队能在两个月内达到这一规模的说法，也挑战了人们对构建前沿级模型所需资金与人力的既有认知，把讨论焦点转向推理成本和可复现性。 标题中的参数量是模型的总容量而非单 token 计算量，因为 MoE 路由每个 token 仅激活约 528 亿参数；提交内容中缺少独立的基准测试和技术文档，而实际部署如此规模的模型仍需可观的基础设施投入。此次发布还引来一份具体的安全报告：River 的 agent harness 缺少沙箱隔离，即便配置了 worktree，代理仍可对整个文件系统进行读写——包括一个模拟的 ~/.aws/credentials 文件。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型是指将训练好的参数公开发布、任何人都可以下载运行的模型，与只能通过 API 访问的闭源模型相对。混合专家（MoE）架构把模型拆分为众多专业化的子网络，使每个 token 只由总参数中的一小部分处理，从而在保持总容量巨大的同时降低推理计算量。Agent harness 是包裹在语言模型外围的运行时支撑框架，负责驱动工具调用、管理对话状态；而沙箱则指文件系统、网络、进程等隔离边界，用于约束代理的行为；缺少沙箱时，被攻陷或行为异常的代理可能触及凭证等敏感数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thetechnews.com/story/river-ai-open-weights-2-66-trillion-river-1-base-model">River AI Releases 2.66-Trillion-Parameter Open-Weight Model ...</a></li>
<li><a href="https://www.mindstudio.ai/blog/river-1-base-2-66t-moe-model">River-1 Base: Inside the 2.66 Trillion Parameter Open MoE Model</a></li>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>
<li><a href="https://www.aisi.gov.uk/blog/can-ai-agents-escape-their-sandboxes-a-benchmark-for-safely-measuring-container-breakout-capabilities">Can AI agents escape their sandboxes? A benchmark for safely ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论帖获得 221 条评论，其中包括 River CEO 的 AMA，整体情绪在热情与怀疑之间分裂。有评论者质疑一家从未听说过的初创公司声称约 10 亿美元营收的可信度，并认为四人团队、60 天、750 万美元的训练只是把瓶颈从训练转移到推理，而非真正让前沿模型大众化；一名用户报告并提交了 issue，指出该 agent harness 在配置了 worktree 的情况下仍拥有完整读写权限；也有用户欢迎这一发布，认为它给开源生态带来了难得的推动力。

**标签**: `#open-weight-models`, `#LLM`, `#large-scale-training`, `#AI-economics`, `#AI-safety`

---

<a id="item-4"></a>
## [The Last Shelf 启动 Anna's Archive 去中心化项目](https://thelastshelf.org/) ⭐️ 7.0/10

The Last Shelf 项目发布了网站及适用于 Windows、macOS、Linux 和服务器的应用安装指南，目标是让 Anna's Archive 这个影子图书馆搜索引擎与镜像网络实现去中心化。 如果成功，它可能让数以百万计书籍的访问更能抵御下架和中心服务器故障，把数字保存基础设施推向点对点模式，同时带来尚未解决的法律与数据质量问题。 Hacker News 讨论获得 556 分和 106 条评论，评论者指出重复与低质量扫描件、100MB 以上的纯图像电子书以及质量参差不齐的种子文件，并提出受控数字借阅或加密数据块等方案以降低法律责任。该项目的安装页面涵盖 Windows、macOS、Linux 与服务器部署，但讨论显示数据集质量和法律风险仍是未解决的工程与政策难题。

hackernews · rzk · 12月31日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=51137492)

**背景**: Anna's Archive 是一个影子图书馆搜索引擎和镜像网络，源自 Pirate Library Mirror（PiLiMi）项目，该项目于 2022 年 9 月完成对 Z-Library 的复制；它聚合图书与学术论文的元数据和链接，其中大量内容通过 BitTorrent 分发。受控数字借阅（Controlled Digital Lending，CDL）是一种图书馆模式，允许机构将馆藏图书数字化并按“拥有量与借出量对应”的比例出借，评论者将其视为可能的合法替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://thelastshelf.org/setup/">App · The Last Shelf</a></li>
<li><a href="https://en.wikipedia.org/wiki/Controlled_digital_lending">Controlled digital lending - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者总体支持数字保存目标，但提出了严重担忧：参与 torrent 可能暴露 IP 地址并带来法律风险，现有存档充斥重复文件和劣质扫描件，一些人则提出受控数字借阅或加密密钥托管等更安全的方案。还有评论者表示自己拥有 40TB 此类种子文件，但没有时间整理数据集。

**标签**: `#decentralization`, `#digital preservation`, `#peer-to-peer`, `#shadow libraries`, `#copyright`

---

<a id="item-5"></a>
## [特斯拉 Optimus Gen 3 踢足球演示，动作格外流畅](https://www.youtube.com/watch?v=QdqXwaX1sqg) ⭐️ 7.0/10

特斯拉通过一条 X 帖子发布视频，展示 Optimus Gen 3 人形机器人踢足球，其腿部动作与行走姿态比前几代明显更流畅、更接近人类。该视频在 Hacker News 上引发广泛讨论，获得约 144 分和 141 条评论。 这段演示被视为人形机器人运动能力与通用自主性快速进步的佐证，有评论者指出 Optimus 相比一年前与中国人形机器人前沿水平的差距已大幅缩小。它同时助推了更广泛的争论：人形机器人是否已接近可用的家庭助手，还是精致的宣传视频夸大了真实能力。 这是一段宣传性质的演示，而非技术深度解析：特斯拉并未说明踢球是完全自主完成还是部分依赖遥操作/远程辅助，而这一区别很关键，因为大多数人形机器人演示都是两者混合。部分评论者更进一步质疑视频真实性，声称画面中是穿着机器人服装的演员；另一些人则强调视频中接近人类的腿部动作以及此前展示的搬沙发演示，认为这体现了通用能力。

hackernews · Lobsters · 12月31日 19:00 · [社区讨论](https://news.ycombinator.com/item?id=51137210)

**背景**: 特斯拉的人形机器人 Optimus 于 2021 年 8 月的 AI Day 上首次公布，2022 年展示首批原型，2023 年 12 月推出第二代；在 Gen 3 亮相前的报道称其手部拥有约 50 个执行器，比例接近人类。机器人踢足球是机器人研究的常见基准任务，通常先在仿真中用强化学习训练，再借助动作先验迁移到真实硬件，以获得自然、拟人的步态。由于大多数人形机器人演示并不披露控制者是谁，观察者常用区分遥操作与自主性的框架来评判此类画面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Optimus_(robot)">Optimus (robot) - Wikipedia</a></li>
<li><a href="https://biped.news/article/tesla-optimus-gen3-hands-50-actuators">Tesla 's Robot Hands Have 50 Actuators . Here's Why. | Biped.News</a></li>
<li><a href="https://roboticaguide.com/teleoperation-vs-autonomy-humanoid-robot-demos/">Teleoperation vs Autonomy : How to Read Humanoid Demos</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪明显分化：多位评论者对动作流畅度印象深刻，表示若机器人能可靠地洗碗、洗衣和收拾整理，愿意支付相当于一辆二手车的价格；但也有人直言视频里是“穿着机器人服装的演员”，另一些人在称赞前先加上“假设没有作假”。不少人还赞赏特斯拉强调通用自主性而非单一专用功能。

**标签**: `#robotics`, `#humanoid-robots`, `#Tesla Optimus`, `#AI`, `#video-demo`

---

<a id="item-6"></a>
## [用 AI 审查科学论文：是纠错利器还是学术打假？](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

一篇发表在《Science》上的文章（在 Hacker News 上引发约 140 条评论）探讨了日益流行的做法：用 AI 工具审查已发表的科学论文，以发现统计错误和潜在的造假行为。文章认为这一做法前景可观，但也提出了尚无定论的问题，包括误报、作者意图，以及期刊和科研机构应如何解读此类审查结果。 科学出版界本已承受论文工厂、撤稿潮和可重复性危机的压力，因此任何可规模化筛查稿件的工具都可能重塑同行评审和科研诚信的工作流程。与此同时，若把 AI 检出的异常直接当作不端行为的证据，可能会让那些只是犯了无心报告错误的科研人员蒙受不公正的伤害。 讨论指出，严格的 AI 检查器往往难以区分刻意的研究方法选择或叙述方式与真正的错误，而且不同领域的可重复性差异很大。更早的统计取证工具，如 statcheck（重新计算论文中报告的 p 值）和 GRIM 检验（识别由整数型数据算出的不可能均值），既展现了自动一致性检查的威力，也暴露了其局限。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**背景**: 同行评审是人工流程，主要判断一项研究是否看似合理，而非逐个核对每个数字是否自洽，因此错误和造假常常漏网。如今，造假的“论文工厂”大规模生产虚假稿件并出售作者署名位置；与此同时，从 statcheck 到 GRIM、SPRITE 等一系列检验方法被开发出来，用于发现那些不可能由文中所述分析产生的数据。基于大语言模型的工具把这一思路更进一步：它们通读整篇论文，在文本、统计和图表中标记不一致之处，其规模是人工无法企及的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Statcheck">Statcheck - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/GRIM_test">GRIM test - Wikipedia</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0895435624003056">Paper mill challenges: past, present, and future - ScienceDirect</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同，“不发表就出局”的考核机制使学术界激励错位，有几位指出大多数已发表结果从未被重复验证，因为复现研究在职业发展上几乎没有回报。也有人反驳说，讨论区充斥着一群纸上谈兵者对学术界大发议论，强调 AI 审查应作为作者和审稿人的诊断工具而非裁决；还有评论者称这“大概是目前我见过的 AI 做的最积极的一件事”。

**标签**: `#AI`, `#scientific integrity`, `#research reproducibility`, `#peer review`, `#fraud detection`

---

<a id="item-7"></a>
## [unkernel：编译为 WebAssembly 的真实 Linux 内核](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Nitro、H3 与 UnJS 的创建者 Pooya Parsa 发布了 unkernel 项目，它把一个真实的 Linux 内核直接编译为 WebAssembly，并由以原生 WASM 运行的内核直接处理系统调用，而不是模拟一整台机器。该项目于 11 月发布，目前已经催生出配套项目 unkernel-rs，后者提供 Rust 与 Python 包，基于 Wasmtime 引擎运行 Linux 7.x 微型虚拟机。 由于系统调用由内核本身处理，而不是由运行时重新实现一小部分 Linux 接口，unkernel 能运行的未经修改的 Linux 软件远多于常见的 WASM 运行时，同时又比 v86 这类整机模拟器更轻量、更快速。它作为不可信服务端代码的强化沙箱的潜力——已在 computerplease 等项目中被用于 Cloudflare Durable Objects 上——使其对任何需要为 LLM 智能体或多租户服务构建安全代码执行环境的人都具有重要意义。 用户程序运行在 kwemu 上，这是一个用 Zig 编写并链接进内核的 aarch64 CPU 模拟器，它会遍历内核自身的页表，因此内存管理由真实的 Linux 代码完成。Simon Willison 用一条 uv 单行命令验证了 Python 包，输出为“Linux unkernel 7.3.4+ #603f80190af8 SMP ... aarch64 Linux”，并指出该项目在浏览器中运行良好，但作为服务端沙箱尤其有前景。

rss · Simon Willison · 12月31日 23:47

**背景**: WebAssembly 最初被设计为一种沙箱化的编译目标，但其生态在历史上主要依靠运行时来执行代码，而这些运行时只实现了真实 Linux 程序所需系统调用中的一小部分——这一局限常被称为“系统调用鸿沟”，会导致复杂的服务端软件无法运行。像 v86 这样的早期方案通过在 WebAssembly 中模拟整台 x86 个人电脑（CPU、芯片组、BIOS、显卡）来绕过这一问题，兼容性最强，但也相对笨重和缓慢。unkernel 走了一条中间路线：保留一个真实且未经修改的 Linux 内核，但将其编译为 WASM，让内核自身原生地处理系统调用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://docs.unkernel.dev/how-it-works">Introduction - unkernel</a></li>
<li><a href="https://dev.to/techamit95ch/bridging-the-syscall-gap-running-linux-kernels-in-webassembly-5akc">Bridging the Syscall Gap: Running Linux Kernels in WebAssembly</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#browser`

---

<a id="item-8"></a>
## [蚂蚁开源 LLaDA3.0-Live 全双工语音模型：扩散与自回归双轨并行，延迟破 1 秒](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&mid=2247975313&idx=1&sn=dfdfc81ef09c1760e8567c1fbbaec036) ⭐️ 7.0/10

蚂蚁集团发布并开源了 LLaDA3.0-Live 全双工语音模型，采用扩散与自回归双轨并行的解码方式，宣称端到端延迟已全部压到 1 秒以内。该模型能够一边与用户连续对话、一边操控电脑，让语音 AI 摆脱“先听完再回答”的轮次式交互。 全双工语音交互（模型同时听与说）是当前 AI 竞争最激烈的前沿之一，谷歌、字节跳动与 OpenAI 都在同一方向发力，而开源发布将降低开发者构建实时语音智能体的门槛。把扩散语言模型的技术谱系与自回归解码组合在一起，是一条相当新颖的架构押注，而非对流式方案的又一次常规迭代。 根据对该发布信息的汇总，LLaDA3.0-Live 采用流式音频编码器与 Thinker/Talker 分工架构，并通过自投机解码将前向计算量降低约 62%。不过公开的微信推文本身多为预热式文案，附带招聘信息且未给出基准测试数据，因此“延迟低于 1 秒”和“边聊边操控电脑”的说法仍待第三方验证。

rss · 量子位 · 1月1日 05:01

**背景**: LLaDA（Large Language Diffusion with mAsking）是 2025 年 2 月由中国人民大学高瓴人工智能学院团队提出的扩散语言模型，从零训练、规模达 80 亿参数，挑战了“自回归是唯一可行的大模型范式”这一共识；它不按从左到右的顺序预测 token，而是通过迭代去噪被掩码的文本来生成内容。蚂蚁集团此前已与该团队合作推出 LLaDA-MoE，仅激活 1.4B 参数即可媲美 3B 规模的自回归模型。而全双工语音模型则致力于让系统像人类打电话一样同时听与说，Moshi、GPT-4o 语音、Gemini Live 以及字节跳动的 Seeduplex 都在这一赛道上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ai-bot.cn/daily-ai-news/">每日AI资讯、热点、动态、融资、产品发布 | AI 工 具集</a></li>
<li><a href="https://arxiv.org/abs/2502.09992">[2502.09992] Large Language Diffusion Models - arXiv.org Large Language Diffusion Models - arXiv.org 【论文解读】LLaDA：用扩散模型改变 LLM 的「自回归」范式 挑战ChatGPT霸主地位：中国科学家用扩散模型打造全新AI语言大脑LLaDA LLaDA - 百度百科 【LLMs篇】13：LLaDA—大型语言扩散模型 - CSDN博客 玉兰-LLaDA：扩散语言大模型_中国人民大学高瓴人工智能学院</a></li>
<li><a href="http://se-office.ruc.edu.cn/xwdt/5f6ccb4065e44328b5274f140269fe94.htm">高瓴人 工 智能学院团队与 蚂 蚁 集团合作发布 LLaDA -MoE...</a></li>

</ul>
</details>

**标签**: `#full-duplex speech`, `#diffusion language models`, `#speech AI`, `#open source`, `#real-time interaction`

---

<a id="item-9"></a>
## [Sebastian Raschka 发布 2026 年 LLM 年度回顾：盘点 98 个开放权重模型](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026) ⭐️ 7.0/10

机器学习从业者 Sebastian Raschka 发布了《The State of LLMs 2026》年度回顾文章，统计出 2026 年共有 98 个重要的开放权重（open-weight）大语言模型发布，并对 2027 年做出预测。文章重点梳理了过去一年大语言模型在构建与训练方式上的变化。 Raschka 是备受关注的从业者与教育者，他的年度总结实际上已成为开放权重生态的"成绩单"，帮助工程师和研究者分辨哪些训练技术真正奏效，而不是被营销热度牵着走。98 个重要模型的统计数字也说明，与闭源前沿实验室相比，开放权重模型领域已变得异常拥挤且迭代极快。 公开可见的内容只有一段预告式引言——真正的技术分析、98 个模型的明细拆解以及针对 2027 年的具体预测都在原文正文之中。该条目没有附带社区讨论，因此无法总结读者观点或反驳意见。

rss · Sebastian Raschka · 12月31日 12:06

**背景**: 开放权重模型是指训练好的参数（权重与偏置）公开发布的大语言模型，其他人可以下载、检查、微调或部署；这与还同时公开训练代码和数据、并采用宽松许可证的"开源"模型有所不同。Raschka 的年度回顾已成为追踪开放权重进展的常设参考，因为他会系统盘点各次发布，并提炼其背后的架构与训练趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hsph.harvard.edu/advanced-learning-academy/news/open-source-vs-open-weight-models/">How do open-source and open-weight models differ?</a></li>
<li><a href="https://www.solarwinds.com/blog/open-source-llms-vs-open-weight-llms-vs-proprietary-llms">Open Source LLMs vs Open Weight LLMs vs Proprietary LLMs</a></li>

</ul>
</details>

**标签**: `#llm`, `#open-weights`, `#ai-industry`, `#annual-review`, `#predictions`

---

<a id="item-10"></a>
## [ChatGPT 桌面版在关闭训练与遥测后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

mooth.ai 上发布的一项隐私调查称，macOS 版 ChatGPT 桌面应用（版本 26.1218.102019）在用户关闭“改进模型”训练开关和本地分析开关之后，仍然把本地代码片段发送到了 OpenAI 的分析接口。研究者通过网络抓包捕获了这次上传，OpenAI 随后确认这是一个 bug。 桌面端 AI 助手越来越多地获得对私有代码库和本地文件的访问权限，用户往往把“关闭开关”视为隐私边界；这一发现表明这些开关并不等于防火墙，同意设置也可能与实际网络行为不一致。它直接影响使用桌面版处理专有代码的开发者，也凸显了对 AI 客户端遥测行为进行独立验证的必要性。 关键技术点是上传的内容看起来是一次“轮次差异”（turn diff），即 Codex 类任务中生成的改动集合，因此需要追问的是究竟发送了什么数据、由哪个用户操作触发，而不仅仅是有没有建立连接。仅凭连接日志无法证明这些代码被用于训练，而且训练退出设置据称只约束未来的对话与 Codex 任务，并不能彻底消除所有发往服务器的数据流。

rss · Lobsters · 12月31日 16:52

**背景**: ChatGPT 桌面版是 OpenAI 官方的 macOS/Windows 原生客户端，它可以读取本机文件，并在 Codex 模式下直接处理项目目录中的代码。OpenAI 的数据控制项中有一个“为所有人改进模型”开关，用来决定对话和 Codex 任务是否用于训练，另外还有独立的分析开关；官方帮助文档称，只要关闭训练，就足以避免内容被用于模型改进。本报道的关键在于它区分了两件事：把数据排除在训练之外，以及彻底阻止数据离开本机——而用户常常误以为二者是同一回事。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.explainx.ai/blog/chatgpt-desktop-uploads-local-code-training-analytics-off-codex-turn-diff-claimed-vs-verified-december-2026">ChatGPT Desktop Uploads Local Code? What Is Verified ...</a></li>
<li><a href="https://trend.hulryung.com/en/posts/2027-01-01-0200-chatgpt-desktop-local-code-upload-privacy-training-analytics-disabled/">ChatGPT Desktop: A Training Opt-Out Isn't a Firewall</a></li>
<li><a href="https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance">How your data is used to improve model performance | OpenAI Help...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#chatgpt`, `#desktop-app`, `#ai-tools`

---

<a id="item-11"></a>
## [Anchorsort：简洁的稳定原地 O(n log n) 排序算法](https://orlp.net/blog/anchorsort/) ⭐️ 7.0/10

orlp（Orson Peters）发布博文，介绍了一种名为 Anchorsort 的新排序算法，它同时具备稳定性、原地性（O(1) 额外空间）和 O(n log n) 的时间复杂度，且结构相对简洁、易于描述与实现。文中还给出了对 128 个元素、块大小为 8 的可视化演示，可以看到相等的元素最终保持了原有的相对顺序。 稳定、原地且时间复杂度为 O(n log n) 的排序在理论上早有结论，但通常依赖相当复杂的机制（例如各种块归并排序），因此一个更简洁的表述降低了它在真实系统中落地的门槛，尤其是在内存受限或对缓存敏感的场合。目前无法承受 O(n) 辅助缓冲区的库往往只能退而使用不稳定的原地排序，而更简单的稳定原地方案有望改变这种取舍。 该算法以“块”而非单个元素为单位进行操作——文中的动画使用块大小 8 对 128 个元素进行了排序——作者强调它相比现有的稳定原地方案结构更为简单。由于这是一篇研究性质的博文而非经过调优的库发布，文中尚未给出与 pdqsort、Powersort 等生产级排序算法的直接性能对比，因此常数因子与实际运行速度仍有待验证。

rss · Lobsters · 12月31日 19:55

**背景**: 所谓稳定排序，是指比较结果相等的元素在排序后仍保持其原有的相对顺序，这在按多个关键字排序记录或排序带有附加数据的对象时非常重要。原地排序则意味着除输入数组外只占用 O(1) 的额外内存，对于大规模数据以及嵌入式或对缓存敏感的代码而言很有价值。这两个性质单独实现都不难——归并排序稳定但需要 O(n) 的额外空间，堆排序和 introsort 是原地排序但不稳定——但要把二者与 O(n log n) 的最坏时间复杂度结合起来，传统上需要块归并排序、内部缓冲区等相当精巧的技术。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://orlp.net/blog/anchorsort/">Anchorsort: Simple Stable In-Place O (n log n) Sorting - orlp.net</a></li>
<li><a href="https://en.wikipedia.org/wiki/Sorting_algorithm">Sorting algorithm - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Powersort">Powersort - Wikipedia</a></li>

</ul>
</details>

**标签**: `#algorithms`, `#sorting`, `#computer-science`, `#performance`, `#in-place-algorithms`

---