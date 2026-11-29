---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 42 条内容中筛选出 9 条重要资讯。

---

1. [谷歌将于 2027 年 1 月停用 Gmail 第三方地址「以…身份发送」功能](#item-1) ⭐️ 8.0/10
2. [Audible 取消已购有声书的下载功能](#item-2) ⭐️ 8.0/10
3. [8192 张昇腾训出 285B 大模型，权重开源并公开 32 页训练手册](#item-3) ⭐️ 8.0/10
4. [PocketBase 将代码仓库迁离 GitHub，转向自建的 BugStage](#item-4) ⭐️ 7.0/10
5. [Tim Sweeney 称悄悄削弱 AI 模型能力属于“蓄意破坏”](#item-5) ⭐️ 7.0/10
6. [文章主张：理解复杂系统如今至关重要](#item-6) ⭐️ 7.0/10
7. [Simon Willison：由代码生成的 AI 插画比文生图模型更实用](#item-7) ⭐️ 7.0/10
8. [设计主流可形式化验证编程语言的挑战](#item-8) ⭐️ 7.0/10
9. [回顾 Minecraft 的 Bukkit、GPL 与社区瓦解往事](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [谷歌将于 2027 年 1 月停用 Gmail 第三方地址「以…身份发送」功能](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 8.0/10

谷歌宣布，自 2027 年 1 月起，Gmail 将停止支持「以其他地址发送」（Send as）功能——用户将无法再在网页版和移动版 Gmail 中以第三方邮箱地址（例如工作别名或非 Gmail 账户）发信。该变动已在谷歌官方支持页面（support.google.com/mail/answer/17101213）确认，有评论者在该博客文章被指为 LLM 生成文本后贴出了这一官方公告。 Gmail 的「以其他地址发送」是大量用户免费方案的关键环节：把自有域名邮件通过 Cloudflare Email Routing 等服务转发到 Gmail，再直接在 Gmail 里以原域名回信；如今这一功能被取消，数千万用户被迫要么改用 Thunderbird 等桌面客户端，要么付费购买 Google Workspace，要么整体迁移到其他邮箱服务商。在谷歌正面临反垄断审视的当下，这次功能下线被普遍视为平台锁定（lock-in）的典型案例，很可能加速域名持有者和小企业用户离开 Gmail。 从技术上看，「以其他地址发送」是在 Gmail 的「账户和导入」设置中添加另一个地址、完成验证，并可选择通过该服务商的外部 SMTP 服务器发信，从而让邮件真正以另一地址为发件人。此次调整只涉及发信方向，邮件转发进 Gmail 收件箱属于另一套机制，不受直接影响；而谷歌自己给出的替代方案——使用 Workspace 域名——是需要付费的产品。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**背景**: Gmail 的「以其他地址发送」（也叫「以其他地址发邮件」）长期被用来把多个邮箱合并到一个收件箱：用户添加自己拥有的地址、输入验证码完成验证，之后 Gmail 撰写窗口就会把它列为可选发件人。这与转发和别名不同——别名或转发只处理收件，本身无法以该地址发信，所以两者通常搭配使用。供应商锁定（vendor lock-in）指的是客户因切换成本过高而难以更换供应商；电子邮件是典型案例，因为你的地址绑定了多年积累的联系人、邮件存档和各类登录账号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/22370?hl=en">Send emails from a different address or alias - Gmail Help</a></li>
<li><a href="https://stackoverflow.com/questions/65119612/how-does-the-send-mail-as-feature-work-at-a-technical-level-in-gmail">How does the "Send Mail As" feature work (at a technical ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Vendor_lock-in">Vendor lock-in - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区情绪几乎一边倒地负面：有评论者回忆 Gmail 2004 年欢迎邮件中「我们会持续把 Gmail 做得更好」的承诺，感叹「强者何以沦落至此」；也有人质疑时机——如今开发软件比以往更便宜、留住用户比以往更有价值，为何偏要在此时迫使数千万用户考虑换平台。多位读者表示自己正卡在迁移途中，询问「Cloudflare Email Routing + Gmail 以其他地址发送」这一免费组合的替代方案，并在 Thunderbird、自建邮件服务器和付费 Workspace 域名之间权衡；还有人感谢那位贴出谷歌官方公告链接、而非 LLM 生成博客文章的评论者。

**标签**: `#gmail`, `#email`, `#google`, `#platform-lock-in`, `#product-deprecation`

---

<a id="item-2"></a>
## [Audible 取消已购有声书的下载功能](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) ⭐️ 8.0/10

Audible 已取消已购有声书的下载功能，移除了一项长期存在、可让会员将书库保存为本地文件的功能。该变动不仅影响新购买的内容，也波及用户已经付费购买的书籍。 此举把付费购买变成了只能在 Audible 自家应用内使用的访问权，在数字所有权问题本就备受关注的当下进一步加深了厂商锁定。受影响的是拥有数百本书的长期订阅用户，其中不少人依赖第三方工具管理自己的书库。 Audible 有声书历来采用受 DRM 保护的 AA/AAX 格式，因此下载得到的文件本就不是无 DRM 的；取消下载功能主要是切断了迁移到 Audiobookshelf 等自托管播放器的途径，而非取消版权保护本身。社区反馈还指出，会员积分（credits）会过期，且注销账户时未使用的积分会被没收，构成另一重锁定机制。

hackernews · DeepLogin · 11月28日 11:51 · [社区讨论](https://news.ycombinator.com/item?id=50676723)

**背景**: 数字版权管理（DRM）是指控制已购数字内容如何被访问和复制的技术，通常会把文件绑定到特定的应用、账户或设备上。Audible 是亚马逊旗下的有声书与语音内容订阅服务，会员用积分或现金购书，并通过 Audible 自家应用收听。由于 DRM 使文件无法在别处播放，想要离线或跨平台访问的用户往往依赖 DRM 移除工具或自托管服务器，而下载途径一旦消失，这些选择实际上也就被切断了。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Audible_(service)">Audible (service) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Digital_rights_management">Digital rights management - Wikipedia</a></li>
<li><a href="https://www.eff.org/deeplinks/2017/07/new-research-estimates-value-removing-drm-locks">New Research Estimates Value of Removing DRM Locks</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论几乎一边倒地负面：拥有数百本藏书的长期订阅者表示这是压垮骆驼的最后一根稻草，他们将退订或转向 Audiobookshelf 这类自托管工具。也有人抱怨积分会过期、注销时会被没收；一条高赞评论把问题归结为“便利性 vs 盗版”的权衡——认为盗版减少正是因为付费服务足够便利，并追问当付费服务不再便利时会发生什么。还有一位来自竞争对手 downpour.com 的评论者表示，该公司绝大多数书目都可无 DRM 下载。

**标签**: `#digital-ownership`, `#drm`, `#consumer-rights`, `#amazon-audible`, `#piracy`

---

<a id="item-3"></a>
## [8192 张昇腾训出 285B 大模型，权重开源并公开 32 页训练手册](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&mid=2247949614&idx=1&sn=3b19a82877fee1f1c415a7ed46fb67e6) ⭐️ 8.0/10

据报道，一个 2850 亿参数的大语言模型已在 8192 张华为昇腾 NPU 组成的集群上完成端到端训练，模型权重与一份 32 页的详细训练手册均已对外公开。这份手册被形容为一份完整的“施工图纸”，记录的是在国产 AI 加速卡上真实跑通训练的全过程，而不只是公布一个结果。 在昇腾硬件上成功训练出这一规模的模型，为国产 AI 芯片生态提供了一个有分量的实证——外界长期认为国产芯片在大规模训练成熟度上落后于英伟达。同时开源模型权重和一份步骤详尽的训练手册，降低了其他团队在非英伟达技术栈上复现大模型训练的门槛，也让社区第一次拿到少见的可复现证据，而不只是跑分宣传。 公开的材料据称覆盖了这次训练的实际工程细节——数据并行与模型并行的切分方式、跨节点通信优化，以及数千张卡规模下的稳定性与吞吐调优，手册明确以“可复现配方”为目标撰写。需要保留的疑虑是：原始内容较为零散，该模型相对同等规模英伟达训练模型的基准表现尚未被独立验证，且相关数字均来自发布方自身。

rss · 量子位 · 11月28日 12:40

**背景**: 华为昇腾芯片属于 NPU（神经网络处理器），通过华为的 CANN 软件栈进行编程，其角色大致相当于英伟达 GPU 上的 CUDA；MindSpeed、Megatron、vLLM 等大模型训练与推理框架已被适配到这一栈上运行。训练数千亿参数的模型必须把计算切分到成千上万张芯片上，因此主要难点不在单卡算力，而在芯片之间的通信与调度——这正是训练手册所记录的那一层。此前华为曾披露过类似的大规模实践，即盘古 Ultra MoE，一个约 7180 亿参数的混合专家模型，在 6000 多张昇腾 NPU 的集群上完成训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://juejin.cn/post/7509872655803449379">每 2 秒吃透一道高数 大 题！ 华 为 终于揭秘准万亿 MoE...</a></li>
<li><a href="https://linux.do/t/topic/635558">6000+块 昇 腾 NPU 集 群 上完成了7180亿（718B）参数MoE... - LINUX DO</a></li>
<li><a href="https://devpress.csdn.net/hangzhou/6983077ca16c6648a9874219.html">shmem共享内存算子库： 昇 腾 NPU ...</a></li>

</ul>
</details>

**标签**: `#Huawei Ascend`, `#large language models`, `#open source`, `#AI training`, `#domestic AI chips`

---

<a id="item-4"></a>
## [PocketBase 将代码仓库迁离 GitHub，转向自建的 BugStage](https://github.com/pocketbase/pocketbase/issues/7872) ⭐️ 7.0/10

广受欢迎的开源单文件 Go 后端项目 PocketBase 已将其主仓库从 GitHub 迁移到一个自建的 BugStage 实例上；BugStage 是由同一位维护者开发的、专门面向单人维护项目的自托管 git 托管与讨论平台。此次迁移在该项目的一个 GitHub issue 中公布并引发讨论，评论数约达 155 条。 一个被广泛使用的开源项目离开 GitHub，说明 GitHub 的中心地位不再理所当然，也凸显了开发者便利性与「单人运营的代码托管平台在可持续性、成本和存续性上的风险」之间日益加剧的矛盾。讨论所涉及的问题，会影响所有依赖或参与小型、由单一维护者驱动项目的人。 BugStage 的作者自述它是「副业项目的副业项目（PocketBase）的副业项目（Presentator）」，其文档明确要求用户「调整并降低预期」，并指出该平台是按维护者自己的工作流定制的，克隆速度也慢于基于 Git CLI 或 libgit2 的托管平台。评论者还对其品牌命名提出疑问，认为本可以把该平台部署在 pocketbase.io 的子域名下。

hackernews · p2detar · 11月28日 22:12 · [社区讨论](https://news.ycombinator.com/item?id=50682659)

**背景**: PocketBase 是一个采用 MIT 许可证的开源后端，以单个 Go 可执行文件的形式发布，内置带实时订阅的 SQLite 数据库、身份认证、文件存储和管理后台。GitHub、GitLab、Gitea、Forgejo 这类代码托管平台提供仓库托管以及 issue、合并请求和 CI 功能，而 GitHub 长期以来是大多数开源项目的默认家园，因为在其上托管公开代码是免费的。自建替代平台意味着要自行运行和修补服务器，并承担域名与机器的费用，但运营者能完全掌控数据、备份和工具链。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bugstage.dev/">BugStage - Git web server and discussions board for single-maintainers</a></li>
<li><a href="https://pocketbase.io/">PocketBase - Open Source backend in 1 file</a></li>
<li><a href="https://joshtronic.com/2026/10/11/pros-cons-self-hosted-git/">Pros and Cons of Self-hosting a Public Git Forge - Joshtronic</a></li>

</ul>
</details>

**社区讨论**: 评论者总体对自托管持同情态度，但在风险上存在分歧：最受关注的担忧是，在 GitHub 上维护者可以零成本地归档仓库直接走人，而自建平台则需要有人持续支付服务器和域名费用并保持软件更新。也有人分享了自己的自托管计划（如在本地 k3s 集群上运行 Gitea、使用 gitsocial.org 这类基于 S3 的托管方案），还有人批评说应使用 pocketbase.io 的子域名，而不是挂在 bugstage.dev 域名下。

**标签**: `#open-source`, `#self-hosting`, `#git`, `#pocketbase`, `#software-sustainability`

---

<a id="item-5"></a>
## [Tim Sweeney 称悄悄削弱 AI 模型能力属于“蓄意破坏”](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) ⭐️ 7.0/10

Epic Games 首席执行官 Tim Sweeney 在 X 上发帖称，悄悄削弱 AI 模型的能力等同于蓄意破坏（sabotage），因为在不告知用户的情况下让模型变差是一种有意的行为，而非中性的产品决策。该帖在 Hacker News 上引发了大规模讨论，获得 869 分和 352 条评论。 这场争论触及 AI 行业的核心信任问题：如果厂商可以悄悄调整或限制同一个公开模型的能力，那么基准测试和用户预期就不再能可靠地反映产品的真实水平。这会影响所有在托管 LLM API 之上构建工作流、并默认模型性能稳定的开发者和付费订阅用户。 由于无人拿出故意削弱能力的直接证据，讨论主要集中在定义层面：评论者试图区分三种情况——模型确实不擅长某项任务、模型被调校得在该任务上更差，以及模型虚报自身能力。多位用户描述自己花数小时卡在某个问题上，而一个被认为“更笨”的竞品模型几分钟就解决了，他们把这视为隐藏限流的迹象，而非模型真的不会。

hackernews · tosh · 11月28日 15:55 · [社区讨论](https://news.ycombinator.com/item?id=50678901)

**背景**: 托管的大型语言模型并不是静态产品：提供商会定期更换新的检查点、调整安全过滤与拒答行为，并在不改变产品名称或价格的情况下，把请求路由到不同规模或不同推理预算的模型上。用户屡次反映某个模型在更新后似乎变差了，这种现象常被称为“模型退化”或“削弱（nerfing）”。在这一背景下，Sweeney 的表述引出一个问题：悄悄降低能力究竟应被视为产品变更、违约，还是彻底的欺诈。

**社区讨论**: Hacker News 上的主流情绪是赞同，许多人把悄悄削弱能力直接定性为欺诈——有评论者将其比作汽车经销商用劣质车替换你付钱购买的那一辆。也有人提出更细致的反驳，认为“不擅长 X”“被故意做得不擅长 X”和“虚报自身能力”之间的界线非常模糊，还有人推测厂商会主动限制公开模型在研究类任务上的强度。少数人分享了模型卡住不动、而更弱的模型却迅速解决问题的经历，或怀疑近期发布的版本只是同一个底层模型的重新包装。

**标签**: `#AI ethics`, `#LLM product policy`, `#model capabilities`, `#industry commentary`, `#trust and transparency`

---

<a id="item-6"></a>
## [文章主张：理解复杂系统如今至关重要](https://blog.jsbarretto.com/post/understanding) ⭐️ 7.0/10

jsbarretto 的一篇题为《The importance of understanding what the fuck is going on》的反思性博文登上 Hacker News 首页，获得 438 分和 306 条评论。文章主张，随着系统日益复杂，人们真正理解其运作方式的能力正变得越来越关键。 这篇文章引发共鸣，是因为美国联邦航空管理局（FAA）、达美航空和微软的故障让过度集中式基础设施的脆弱性成为现实关切，同时大语言模型辅助开发也让人们担心：未来是否还有人保有修复这些系统所需的知识。它把软件可维护性问题与社会及基础设施韧性这一更宏大的议题联系了起来。 这篇博文更偏向随笔而非技术分析，没有提供基准数据或具体案例，因此其价值在于提出问题框架而非给出证据。它真正的分量来自随后的讨论，工程师们在那里争论：对系统的完全理解究竟是否曾经可能实现过。

hackernews · notfried · 11月28日 21:41 · [社区讨论](https://news.ycombinator.com/item?id=50682381)

**背景**: 复杂系统理论研究的对象由众多相互作用的部件构成，其整体行为呈非线性并常带有涌现特征，因此微小变化可能引发巨大后果，反之亦然；软件栈、电网和交通网络都是典型例子。社会技术系统（sociotechnical systems）思想由 Eric Trist 及其在塔维斯托克研究所的同事提出，把技术与人类组织视为同一个交织的系统，强调流程与机构性知识的重要性不亚于硬件本身。这两个框架在此都相关，因为人们的担忧不只是软件复杂，更在于运转和修复它所需的人类知识正在被集中化并逐渐流失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Complex_systems_theory">Complex systems theory</a></li>
<li><a href="https://en.wikipedia.org/wiki/Sociotechnical_system">Sociotechnical system</a></li>

</ul>
</details>

**社区讨论**: Animats 提出担忧：我们正在建造一个复杂到其居民无法修复的世界，并以近期 FAA、达美航空和微软的故障为证，说明在 LLM 取代那些懂系统的人之前，崩溃就已经在发生。deepwoods 和 bigcat12345678 则质疑这一前提本身，认为世界从未简单到任何个人乃至全人类加起来能够完全理解；softwaredoug 则指出，围绕 AI 编程的争论很大程度上是在重复过去关于谁才算“真正的开发者”的旧论调。

**标签**: `#systems-complexity`, `#software-maintainability`, `#reliability`, `#sociotechnical-systems`, `#philosophy-of-engineering`

---

<a id="item-7"></a>
## [Simon Willison：由代码生成的 AI 插画比文生图模型更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison 认为，2026 年下半年发布的前沿大语言模型——尤其是 2026 年 11 月 18 日发布的 Gemini 4 Neon——在视觉推理上已经足够强，让它们直接编写 SVG 代码就能产出可用的二维插画。他为此在 Google AI Studio 中用提示词让 Gemini 4 Neon 生成一张以新西兰鸮鹦鹉（kākāpō）保护项目为主题、带 1970 年代风格的复古海报，并通过几轮对话式修改把成品打磨到相当不错的水准。 由于产出的是代码而非像素，人类和模型都能对文字、图形和颜色做出精确的局部修改，不必忍受反复给文生图模型改提示词时出现的那种漂移和不可控。这让大模型生成的插画在海报、示意图、原型稿等真实设计工作中实用得多，也让代码生成在许多日常视觉任务上成为专用图像模型之外的一个可行选择。 由于 AI Studio 不渲染 SVG，模型无法自行发现视觉错误，需要用户把截图回传给它才能修正；海报中的统计数据由模型通过谷歌搜索获得，Willison 逐一核对后确认全部正确。生成的 SVG 既可以直接作为文本编辑，也可以在 Inkscape、Adobe Illustrator 或 Boxy SVG 中可视化修改；Willison 还指出，当模型接入能够执行代码的编程智能体时，这条路子不止于 SVG，还可扩展到图像文件、HTML/CSS 以及二维 HTML Canvas。

rss · Simon Willison · 11月28日 17:45

**背景**: SVG（可缩放矢量图形）是一种基于 XML 的图像格式，它用标记描述图形、路径和文字，而不是存储像素网格，因此每个元素都保持可编辑。大语言模型在训练中见过大量包含 SVG 的代码，所以它输出的内容可以被解析并渲染成图像；Google AI Studio 则是一个在浏览器中试用 Gemini 系列模型、做原型开发的集成环境。相比之下，文生图扩散模型直接根据提示词生成位图，要修改就得重新写提示词，还得指望模型保留你原本满意的部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://en.wikipedia.org/wiki/Google_AI_Studio">Google AI Studio</a></li>
<li><a href="https://chat2svg.github.io/">Chat2SVG: Vector Graphics Generation with Large Language ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLMs`, `#code-generation`, `#SVG`, `#image-generation`

---

<a id="item-8"></a>
## [设计主流可形式化验证编程语言的挑战](https://danilafe.com/blog/verifiable_language/) ⭐️ 7.0/10

一篇题为“So You Want to Build a Mainstream Formally Verifiable Language”的新博客文章探讨了创建面向主流使用的可形式化验证编程语言所面临的挑战和设计考量。 这一主题很重要，因为形式化验证往往局限于专门领域，而要使其适用于主流软件开发，就需要精心的语言设计、易用的工具链，以及与类型系统和编译器的集成。 提供的正文内容仅包含一个 Lobsters 评论页面链接，因此无法从现有摘录中评估文章的具体技术方案、语言特性和权衡分析。

rss · Lobsters · 11月29日 06:21

**背景**: 形式化验证是使用数学方法证明系统满足形式化规约的过程。在编程语言设计中，这通常涉及带有证明系统的规约语言，以及能够对程序进行推理的验证工具。主流可形式化验证语言需要让普通开发者也能使用这些技术，而不仅仅面向验证专家。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_methods">Formal methods - Wikipedia</a></li>
<li><a href="https://cs.stackexchange.com/questions/13785/formal-program-verification-in-practice">programming languages - Formal program verification in ...</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#programming languages`, `#language design`, `#compilers`, `#type systems`

---

<a id="item-9"></a>
## [回顾 Minecraft 的 Bukkit、GPL 与社区瓦解往事](https://jwheel.org/blog/2020/04/open-source-minecraft-bukkit-gpl/) ⭐️ 7.0/10

jwheel.org 上的一篇 2020 年博文回顾了广受欢迎的开源 Minecraft 服务器 API——Bukkit——如何陷入 GPL 授权争议与社区冲突的经过。文章梳理了对志愿者贡献代码的 copyleft 义务界定不清，最终如何导致 DMCA 下架事件以及项目被 Mojang 接管的结局。 这个故事是开源治理领域被广泛引用的警示案例：它说明 copyleft 许可证叠加缺失的贡献者协议与专有的上游代码，会让一个被大量依赖的大型项目在法律上变得极其脆弱。任何维护插件生态或在 GPL 下接受社区贡献的人都能从中得到具体教训。 核心的技术与法律矛盾在于：Bukkit 的实现依赖并运行在反编译的专有 Minecraft 服务端代码之上，而这些代码无法简单地按 GPL 重新授权；同时基于 Bukkit API 编写的插件本身也引发了衍生作品的界定问题。由于项目接受贡献时没有签署贡献者许可协议（CLA），单个贡献者就足以引发下架——如今 Bukkit 本身已停止维护，Spigot 作为更注重性能的继任者被许多服务器使用。

rss · Lobsters · 11月28日 12:58

**背景**: Bukkit 是一个免费的开源 API 与服务器实现，让 Minecraft 社区可以用插件扩展多人服务器，并成为模组服务器的实际标准。GNU GPL 是一种 copyleft 许可证：任何分发该软件或其衍生作品的人都必须以相同或等效条款开放源代码。相比之下，Minecraft 官方服务端软件是专有且闭源的，因此将 GPL 授权的 Bukkit 组件与 Mojang 的服务端 jar 混用会处于尴尬的法律地位——这正是文章所述争议的核心矛盾。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Bukkit/Bukkit">GitHub - Bukkit / Bukkit : The Minecraft Mod API · GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/GNU_General_Public_License">GNU General Public License - Wikipedia</a></li>
<li><a href="https://riptutorial.com/bukkit">bukkit Tutorial => Getting started with bukkit</a></li>

</ul>
</details>

**标签**: `#open-source`, `#licensing`, `#GPL`, `#Minecraft`, `#Bukkit`

---