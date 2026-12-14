---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 56 条内容中筛选出 8 条重要资讯。

---

1. [DeepSeek 发布 V4.1-Flash-1214，视觉与智能体编程能力显著提升](#item-1) ⭐️ 8.0/10
2. [GitHub Sponsors 被指长期拖欠开发者数千美元打款](#item-2) ⭐️ 8.0/10
3. [微软 365 西欧区域服务降级，问题指向 Front Door 路由层](#item-3) ⭐️ 7.0/10
4. [HashiCorp HCP Terraform 周末安全事件后仍处于宕机状态](#item-4) ⭐️ 7.0/10
5. [Google Antigravity CLI 为 25 MB 任务日志在 3.5 小时内写入 287 GB](#item-5) ⭐️ 7.0/10
6. [Ask HN：开发者探讨如何应对 AI 带来的职业焦虑](#item-6) ⭐️ 7.0/10
7. [蛋白质折叠专家 AlQuraishi 谈 AI、可解释性与科学的新常态](#item-7) ⭐️ 7.0/10
8. [《自然》：OpenAI 论文称借计算机科学联系攻克数论难题](#item-8) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [DeepSeek 发布 V4.1-Flash-1214，视觉与智能体编程能力显著提升](https://api-docs.deepseek.com/zh-cn/updates/) ⭐️ 8.0/10

DeepSeek 发布了 DeepSeek-V4.1-Flash-1214，这是在其前代 DeepSeek-V4.1-Flash 以及更早的 -1017 版本基础上升级而来的开放权重模型，目前已在网页端、App 和 API 上线。社区评测显示其视觉能力有明显跃升，在 Linen.ai 的图像转 HTML 测试中取得了迄今最佳的开放权重成绩，并成为首个进入该基准帕累托前沿的开放权重模型。 如果社区给出的数据能够站得住脚，那么一款廉价、高速的“Flash”级别开放权重模型如今已在智能体编程和“视觉转代码”任务上与前沿闭源模型持平甚至超越，这将削弱闭源模型的定价能力。这也表明开放权重生态在 multimodal 与智能体任务上的竞争力正在快速增强，而不仅仅局限于纯文本基准。 在一位评论者给出的 SWE-sweep 基准中，V4.1-Flash-1214 得分 13.1%，领先 GPT-6.2 Sol（11.6%）、MiniMax M4（3.9%）、Claude Opus 5.5（3.6%）和 Kimi K3.1 Pro（2.9%），但在 Terminal-Bench 4.1 上落后于 Kimi K3.1 Pro 的 68.2%；DeepSeek 官方公布的评测目前仍较有限，BenchLM 仅收录了单个基准在两个推理强度设置下的结果。DeepSeek 将该版本定位为系统性修复前代缺陷的增量更新，而非全新架构，且据称 API 用户不会遇到破坏性变更。

hackernews · dares2573 · 12月14日 12:40 · [社区讨论](https://news.ycombinator.com/item?id=50889013)

**背景**: DeepSeek 是一家以发布可下载权重的高能力模型而闻名的中国 AI 实验室，其“Flash”产品线定位于比旗舰模型更低的成本和延迟。“开放权重”与“开源”并不等同：训练好的参数可以被下载并在本地运行，但发布时未必附带 Apache 2.0 或 MIT 这类经 OSI 认可的许可证。讨论中引用的基准——图像转 HTML 的渲染质量、SWE-sweep（软件工程与智能体编程测试）以及 Terminal-Bench（命令行智能体任务）——用于衡量模型处理真实多步骤智能体工作的能力，而非单轮问答。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek-ai/ DeepSeek - V 4 . 1 - Flash - 1214 · Hugging Face</a></li>
<li><a href="https://www.neoteo.com/en/deepseek-v41-flash-1214-update-what-changed">DeepSeek V 4 . 1 - Flash - 1214 update and benchmarks | NeoTeo</a></li>
<li><a href="https://www.pbs.org/newshour/science/whats-the-difference-between-closed-open‑source-and-open-weight-ai-a-researcher-explains">What's the difference between closed, open‑source and open ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍表示兴奋，认为此次更新的视觉能力提升显著，并给出了具体数据：图像转 HTML 取得了开放权重模型中的最佳成绩，超过 GLM 5.4，甚至还原出 LCARS 风格页面的 S 曲线特征，SWE-sweep 上也以 13.1% 领先。一位长期用户在 OpenRouter 的活动记录中发现成本下降而 token 用量大幅上升；另一位评论者则认为，只看质量的基准系统性地低估了 Flash 级别模型，因为真实用户更看重质量、成本与速度三者的权衡。

**标签**: `#DeepSeek`, `#open-weights`, `#LLM-release`, `#benchmarks`, `#vision-models`

---

<a id="item-2"></a>
## [GitHub Sponsors 被指长期拖欠开发者数千美元打款](https://tadhglewis.dev/github-sponsors-not-paid/) ⭐️ 8.0/10

开发者 Tadhg Lewis 发文称，他早在 2025 年就报告过的 GitHub Sponsors 漏洞至今仍未修复，导致开源维护者被拖欠数千美元的打款。此事发生在另一桩事件之后不久：有开发者 @hyperknot 反映 GitHub Sponsors 在一笔 1000 美元捐款中扣走了 1000 美元手续费，使打款归零；该漏洞在引发舆论关注后被 GitHub 迅速修复。 GitHub Sponsors 是资助开源工作的重要渠道，持续出现的打款失败同时损害了维护者的收入与捐助者对平台的信任。这一事件说明，单个迟迟未修复的支付漏洞所造成的下游代价可能远超欠款本身，例如项目被放弃和赞助被取消。 文章指出，GitHub 是在舆论压力下才迅速修复了“1000 美元捐款被扣 1000 美元手续费”这一备受关注的漏洞，而 Tadhg Lewis 在 2025 年报告的旧漏洞仍未解决。评论者还质疑 GitHub 迅速声称受影响用户“数量很少”的说法来得过于轻率。

hackernews · tadhglewis · 12月14日 11:52 · [社区讨论](https://news.ycombinator.com/item?id=50888574)

**背景**: GitHub Sponsors 于 2019 年推出，允许开发者与组织通过 GitHub 个人主页或仓库页面直接向开源贡献者提供资助。对许多维护者来说，它已成为其开源工作的主要收入来源，而打款则通过 GitHub 的支付基础设施完成。因此，打款是否可靠、漏洞修复是否及时，直接关系到整个赞助模式的信任基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tadhglewis.dev/github-sponsors-not-paid/">GitHub Sponsors is still not paying thousands of dollars to ...</a></li>
<li><a href="https://imasters.com/news/github-sponsors-still-leaves-open-source-developers-without-payments">GitHub Sponsors: Payment Delays Still Unresolved | iMasters</a></li>
<li><a href="https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors">Receiving sponsorships through GitHub Sponsors - GitHub Docs</a></li>

</ul>
</details>

**社区讨论**: 评论区批评声居多：多人认为延迟打款实质上等于丢钱，GitHub 应当赔付利息；也有人追问有多少项目因此悄然停摆或维护者流失。有用户表示已取消全部 GitHub Sponsors 赞助，因为不再相信钱能真正到达收款人手中；另一些人对 GitHub 迅速给出的“受影响人数很少”的说法持怀疑态度。

**标签**: `#open source`, `#github`, `#funding`, `#platform reliability`, `#developer trust`

---

<a id="item-3"></a>
## [微软 365 西欧区域服务降级，问题指向 Front Door 路由层](https://status.cloud.microsoft/#2026-12-14) ⭐️ 7.0/10

2026 年 12 月 14 日，微软报告西欧地区出现网络层面的问题，影响了多项 Microsoft 365 服务，并表示正在分析诊断数据以定位根本原因，同时评估故障转移方案。微软称大多数报告来自欧洲区域，但影响范围仍在调查中。 微软 365 的区域性服务降级会波及整个欧洲用户群体的邮件、Teams 和文档访问；此次事件也表明，共享的 Front Door 路由层一旦发生故障，无论租户自身做了多少冗余投入都可能受到影响。对站点可靠性工程师而言，这次事件是实时事故中区分服务商路由故障与租户自身问题的典型案例。 一位在 AKS 集群中运行工作负载的运维人员报告，西欧端点在约 50 分钟内出现约 40%的错误率，而完全相同的北欧部署错误率没有任何变化，说明问题出在 Azure Front Door 路由层而非租户配置。社区成员还提到当天早前 Azure DNS 曾出现部分中断，以及欧洲、中东和非洲客户在 12:00 至 14:00 UTC 之间遇到 Azure Front Door 的 5xx 错误，有人还提到同一时间段 OpenAI 也出现了问题。

hackernews · rmedaer · 12月14日 15:21 · [社区讨论](https://news.ycombinator.com/item?id=50891222)

**背景**: Azure Front Door 是微软的全球应用交付网络服务，用户的 HTTPS 请求先通过 DNS 解析到应用域名，再由其根据负载均衡、Web 应用防火墙、规则引擎和缓存配置将流量路由到后端源站。由于 Microsoft 365 服务都挂在这个共享的全球入口层之后，一旦某个区域的路由或 DNS 层出现故障，即使后端计算资源正常，也可能同时导致多项服务降级。Azure 提供了 Azure Site Recovery、Windows 365 跨区域灾难恢复等跨区域故障转移能力，但这些机制保护的是客户自身的工作负载，而非微软自己的前端路由链路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-au/azure/frontdoor/front-door-routing-architecture">Routing Architecture - Azure Front Door | Microsoft Learn</a></li>
<li><a href="https://windowsnews.ai/article/azure-front-door-outage-2025-dns-routing-collapse-disrupts-microsoft-services.386972">Azure Front Door Outage 2025: DNS Routing... - Windows News</a></li>
<li><a href="https://techcommunity.microsoft.com/blog/reliability-and-resiliency-in-azure/beyond-availability-zones---building-resilience-across-regions-with-azure/4573795">Beyond availability zones - Building resilience across ...</a></li>

</ul>
</details>

**社区讨论**: 讨论基本一致认为问题出在 Azure Front Door 路由层：一名工程师先滚动重启了入口 Pod 以排除自身原因，随后对比西欧与北欧的错误率；另一人报告欧洲、中东和非洲客户在 12:00 至 14:00 UTC 之间出现 Front Door 的 5xx 响应，并提到早前 Azure DNS 的部分中断。还有人指出 OpenAI 可能同时出现了故障，有人调侃是否该把受影响的产品叫作“MS360”，也有一位评论者借机宣传自己在法国托管、旨在替代 Microsoft 365 的项目。

**标签**: `#microsoft-365`, `#cloud-outage`, `#azure-front-door`, `#incident-response`, `#site-reliability`

---

<a id="item-4"></a>
## [HashiCorp HCP Terraform 周末安全事件后仍处于宕机状态](https://status.hashicorp.com/) ⭐️ 7.0/10

HashiCorp 的托管服务 HCP Terraform（原 Terraform Cloud）在周末发生事件后仍不可用，HashiCorp 已暂停该服务以遏制攻击者的未授权访问和数据外泄。这条仅指向状态页的新闻仍引发了两百多条评论，讨论焦点集中在故障波及范围而非状态更新本身。 HCP Terraform 是被广泛使用的 Terraform 远程后端与执行平台，因此持续多日的宕机会同时让大量组织的基设施变更停摆；正如评论者所指出的，它还可能阻碍团队迁移离开，因为迁移状态或修改 DNS 与配置恰恰需要那个已经离线的服务。此事疑似与一起仍在进行中的攻击者数据外泄事件有关，这让人们开始更广泛地质疑托管基础设施服务的波及范围与供应商锁定风险。 原始链接只是 HashiCorp 的状态页，因此实质性细节大多来自评论区：一位评论者表示自己的服务免费层被攻击者当作多条外泄通道之一，与 EC2 和 GitHub 并列；另一位引用传闻称客户无法迁出平台，因为他们根本访问不到服务来修改配置或 DNS。讨论内容相当有实质，而非噪声，多位评论者认为对 HashiCorp 这一体量的基础设施厂商而言，此事具有存亡级别的影响。

hackernews · Atreiden · 12月14日 12:58 · [社区讨论](https://news.ycombinator.com/item?id=50889233)

**背景**: HCP Terraform 是 HashiCorp 的托管服务，原名 Terraform Cloud，可远程执行 Terraform 的计划与应用，并保存状态、变量和工作区配置；它托管在 HashiCorp Cloud Platform（HCP）之上，登录、访问控制和计费等公共能力由该平台提供。由于 Terraform 可以把 HCP Terraform 当作带状态锁的远程后端，一旦把工作流集中到该服务上的团队，在服务不可用时就会失去安全执行基础设施变更的能力。Terraform 本身是开源工具，但这个托管控制面构成了所有依赖者的单一集中式依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.hashicorp.com/terraform/cloud-docs">What is HCP Terraform? - HashiCorp Developer</a></li>
<li><a href="https://developer.hashicorp.com/hcp/docs/hcp">What is HCP? | HashiCorp Cloud Platform | HashiCorp Developer What Is HCP Terraform? Definition & Examples - nhimg.org Docs overview | hashicorp/hcp - Terraform Registry Top Stories Docs overview | hashicorp/hcp | Terraform | Terraform Registry HashiCorp Confirms Hackers Breached HCP Terraform Cloud ... Introducing HCP Terraform Metrics: operational visibility at ...</a></li>
<li><a href="https://developer.hashicorp.com/terraform/language/state/remote">State: Remote Storage | Terraform | HashiCorp Developer</a></li>

</ul>
</details>

**社区讨论**: 整体情绪是批评与担忧：一位高赞评论者认为真正的教训是部署路径必须在 CI 宕机时仍然可用，好的自动化应当源于人的流程，而不是把 CI 变成不可绕开的依赖。其他人则认为这对基础设施厂商而言是存亡级事件，并称有用户因为无法访问服务修改配置而无法迁出平台；一位其服务免费层被用作外泄通道的评论者描述了自己被卷入事件叙事的感受；还有人干脆表示这服务不如别再恢复了。

**标签**: `#infrastructure`, `#outage`, `#security-incident`, `#terraform`, `#devops`, `#resilience`

---

<a id="item-5"></a>
## [Google Antigravity CLI 为 25 MB 任务日志在 3.5 小时内写入 287 GB](https://github.com/google-antigravity/antigravity-cli/issues/1641) ⭐️ 7.0/10

GitHub 上 google-antigravity/antigravity-cli 的第 1641 号 issue 指出，该 CLI 每秒都会完整重写后台任务的输出文件，导致一个孤立的后台任务在约 3.5 小时内写入了约 287 GB 数据，而日志本身只有 25 MB。报告者认为正确做法应是追加新输出而非整体覆盖，并且最好在后台任务所属回合结束后将其识别或标记为孤立任务。 该报告揭示了智能体编程工具面临的一个实际基础设施隐患：只要一个后台任务失控，就可能消耗固态硬盘标称写入寿命的相当大一部分，于是一个正确性 bug 会转化为硬件损耗问题。由于后台子智能体和长时间运行的 shell 任务已成为 AI 编程 CLI 的核心功能，这类写放大会影响到大量开发者机器。 所描述的根本原因是大约每秒一次的全文件重写而非追加写入，该 issue 还关联了关于 WAL 写放大的第 1486 号问题，说明该工具存在较普遍的磁盘 I/O 过度问题。评论者提到 OpenAI Codex 也存在类似的第 28224 号 issue 并给出了自己的固态硬盘磨损推算，还提到 Chromium 中一个（原名为 DIPS 的）子系统过去会在键盘交互时写入磁盘。

hackernews · paulgdp · 12月14日 10:40 · [社区讨论](https://news.ycombinator.com/item?id=50888073)

**背景**: Antigravity CLI 是 Google 为其 Antigravity AI 智能体框架提供的终端前端，让开发者可以直接通过键盘运行自主编程智能体、执行 shell 命令并管理后台子智能体。记录后台任务输出时，需要反复持久化已累积的输出；如果工具每次不是追加而是整体重写文件，总写入量就会随日志大小和运行时间呈平方级增长，这正是“写放大”的典型表现——一次逻辑写入变成许多次物理写入。固态硬盘都有标称寿命指标 TBW（总写入字节数，terabytes written），即在驱动器可用寿命内可写入的数据总量，因此持续每秒数千兆字节的写入速率会实实在在地缩短硬盘寿命。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-antigravity/antigravity-cli/issues/1641">A background task 's output file is rewritten in full every second while...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论（386 分、164 条评论）总体上对这类工具持批评态度，但并不停于一点：有高赞评论者表示自己仍会审阅智能体的全部输出，虽然感觉生产力提高了，但如今越来越觉得前沿大模型带来的认知负担过重；另一些人则分享了自己遭遇意外磁盘写入的经历——例如 Chromium 某子系统会在每次按键时让硬盘指示灯闪烁，以及一次 Wine/Steam 安装写入了数 TB 数据并让 MacBook Air 的固态硬盘健康度明显下降。不少读者将该 bug 与 Codex 的同类 issue 对比，并讨论硬盘活动指示灯之类的监测手段。

**标签**: `#ai-agents`, `#google-antigravity`, `#bug-report`, `#disk-io`, `#ssd-wear`, `#developer-tools`

---

<a id="item-6"></a>
## [Ask HN：开发者探讨如何应对 AI 带来的职业焦虑](https://news.ycombinator.com/item?id=50890747) ⭐️ 7.0/10

一个 Ask HN 帖子（363 分、435 条评论）邀请开发者分享应对 AI 导致失业焦虑的方法；发帖人表示自己像一具“空壳”，一方面认为 AI 炒作部分是被制造出来的，另一方面又担心白领岗位的“末日”即将来临。评论者从心理认知和实际职业建议两方面给出了回应，并未形成单一共识。 这个讨论反映了软件行业普遍存在的情绪：即使是每天使用大语言模型的工程师，也不确定这项技术究竟会增强还是取代自己，而这种不确定性已明显影响心理健康和工作动力。开发者如何化解这种焦虑，将影响他们的职业选择、技能投入以及团队采用 AI 工具的方式。 一个被反复提及的技术论点是：大语言模型在定义明确的问题上表现出色，但面对定义模糊的问题时，往往会“直奔”某个定义明确的版本，因此人的核心价值仍在于界定问题。也有人指出，工程师普遍低估了非工程师群体更愿意付费请人构建和维护系统的意愿；还有评论者建议专注软技能、架构和领域知识，把 AI 当作工具而非神谕。

hackernews · JacquesLRB · 12月14日 14:50

**背景**: 以大语言模型（如 GPT 系列）为代表的技术在写作、总结和代码生成方面进步迅速，引发了关于哪些知识型岗位面临风险的公共讨论。“Ask HN”是 Hacker News 上用于开放式社区提问的栏目，这类话题常吸引数百条来自一线工程师的评论。这里描述的焦虑与其说源于某项具体的能力评测，不如说源于难以验证威胁是否真实，从而陷入反复而无法得出结论的思虑循环。

**社区讨论**: 整体情绪偏向安抚但并不轻视问题：评论者承认经济上确实存在不确定性，同时反驳“末日论”，认为世界历史上一直在自我调整，过去一些“灵魂暗夜”式的时刻也并未带来预言中的崩塌。多位评论者给出了具体的应对建议，包括培养软技能和架构判断力、深入理解业务领域，以及有意识地使用 AI 而不是盲目信任其输出。

**标签**: `#AI anxiety`, `#future of work`, `#LLM capabilities`, `#community discussion`, `#software careers`

---

<a id="item-7"></a>
## [蛋白质折叠专家 AlQuraishi 谈 AI、可解释性与科学的新常态](https://www.quantamagazine.org/a-protein-folding-expert-would-like-a-word-with-mathematicians-20261214/) ⭐️ 7.0/10

《Quanta Magazine》发表了对结构生物学家 Mohammed AlQuraishi 的访谈，他回顾了自己亲历结构生物学领域所谓“AI 天启”的过程。他谈到了机器学习的可解释性、预测模型的前沿所在，以及在强大预测模型随手可得的时代做科学研究意味着什么。 AlQuraishi 是业界最具影响力且技术功底深厚的批评者之一，他针对 AlphaFold 等 AI 模型如何被生物学界接纳提出了独到见解，因此他的观点直接触及 AI 究竟是在重塑科学方法论、还是仅仅加速特定任务这一更广泛的问题。他关于可解释性和研究前沿的论述，其意义远超蛋白质折叠，适用于所有正在引入大型预测模型的领域。 这篇报道被定位为一场关于可解释性、研究前沿以及科学实践方式变迁的对话；同时摘要指出，目前仅能获取文章简介，因此无法评估完整访谈的技术深度。从这一框架可以看出，AlQuraishi 关注的核心并非单纯的预测精度，而是研究者能否理解并借助如今主导该领域的模型进行推理。

rss · Quanta Magazine · 12月14日 14:50

**背景**: 蛋白质折叠所探讨的是：一条线性的氨基酸链如何自发形成其三二维空间结构，这一直被视为生物学的重大难题；“折叠漏斗”图像描述了天然结构如何位于一个深自由能极小值处，而通往该状态的能量地貌崎岖不平、遍布陷阱。2020 年，AlphaFold 2 证明深度学习能够以惊人精度预测大量蛋白质结构，它采用基于注意力的架构（包括 Evoformer 模块），对多序列比对和残基对之间的关系进行推理；此后又出现了 ESMFold 等蛋白质语言模型方法。这一转变让结构预测从艰苦的实验与计算工作，变成在很大程度上由大型训练模型驱动的问题——这正是 AlQuraishi 所反思的那场剧变，也是可解释性问题变得紧迫的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Folding_funnel">Folding funnel - Wikipedia</a></li>
<li><a href="https://www.frontiersin.org/journals/bioinformatics/articles/10.3389/fbinf.2023.1120370/full">Frontiers | Before and after AlphaFold 2 : An overview of protein...</a></li>
<li><a href="https://therisingsea.org/notes/metauni/notes-li-alphafold.pdf">Understanding the significance and architecture</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#protein folding`, `#AlphaFold`, `#interpretability`, `#structural biology`

---

<a id="item-8"></a>
## [《自然》：OpenAI 论文称借计算机科学联系攻克数论难题](https://www.nature.com/articles/d41586-026-04079-8) ⭐️ 7.0/10

《自然》于 2026 年 12 月 14 日报道称，OpenAI 最新发表的论文宣称通过把数论中的著名问题与计算机科学建立联系，从而解决了这些问题。据文章摘要，这些主张令数学家们既惊讶又印象深刻，有人形容其如同出自“外星天才”之手。 如果这些主张经得起检验，这将成为人工智能在数学领域的一个重要里程碑，意味着 AI 系统能够提出真正新颖的证明思路，而不仅仅是辅助常规计算。随着 AI 实验室进一步深入基础科学，这也将加剧关于数学研究成果如何验证与归属的争论。 目前可获取的内容仅是一则附带 DOI（10.1038/d41586-026-04079-8）的简短导语，没有提供方法细节，没有点名具体问题，也未说明所宣称的证明是否经过独立验证或形式化。因此，在这些论文被审查并由领域专家检验之前，读者应将该突破的重要性视为尚未确认。

rss · Nature · 12月14日 00:00

**背景**: 数论研究整数的性质，包含数学中一些最古老的未解难题，例如关于素数和除数函数的问题。研究者早已注意到数论与计算机科学之间的深刻联系，尤其是计算复杂性理论——在该领域中，莫比乌斯函数等数论构造与电路下界、随机性等问题相关联。在 AI 方面，自动定理证明传统上依赖符号演绎，但近年来的系统越来越多地把神经推理智能体与 Lean 这类证明助手结合起来，由后者机械地认证证明的正确性。Lean 已被用于形式化重大成果，包括凝聚态数学领域的工作以及围绕费马大定理的持续努力，这为数学家提供了一种检验机器生成论证的手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Number_theory">Number theory - Wikipedia</a></li>
<li><a href="https://plato.stanford.edu/entries/computational-complexity/">Computational Complexity Theory (Stanford Encyclopedia of...)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI`, `#mathematics`, `#number theory`, `#OpenAI`, `#research breakthrough`

---