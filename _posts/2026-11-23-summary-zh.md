---
layout: default
title: "Horizon Summary: 2026-11-23 (ZH)"
date: 2026-11-23
lang: zh
---

> 从 49 条内容中筛选出 9 条重要资讯。

---

1. [OpenAI 主张困惑度可衡量智能，引发技术社区激辩](#item-1) ⭐️ 8.0/10
2. [GL.iNet 云服务漏洞被利用，路由器与 KVM 设备遭植入恶意软件](#item-2) ⭐️ 8.0/10
3. [Tim O'Reilly 称硅谷已从创造价值转向为股东价值做优化](#item-3) ⭐️ 8.0/10
4. [Raschka：从 OpenAI 损失数据看，预训练仍未陷入停滞](#item-4) ⭐️ 8.0/10
5. [智谱发布 GLM-5.4，首个采用 Loop Transformer 架构的模型](#item-5) ⭐️ 7.0/10
6. [XNU Linux 项目让完整 macOS 图形用户空间跑在 Linux 之上](#item-6) ⭐️ 7.0/10
7. [Spelunkr.tv 将互联网档案馆的冷门视频打造成 24 小时直播电视频道](#item-7) ⭐️ 7.0/10
8. [1700 万行 Lean 证明：LLM 形式化与可读性之争](#item-8) ⭐️ 7.0/10
9. [树状图揭示 1700 万行黎曼猜想 Lean 证明的真实构成](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 主张困惑度可衡量智能，引发技术社区激辩](https://openai.com/index/perplexity-and-intelligence/) ⭐️ 8.0/10

OpenAI 发布文章，主张将困惑度（perplexity，等价于交叉熵损失）确立为各模型开发者之间可比较的共享指标，并作为第一步公开了其自身预训练进展的更多信息。该文在 Hacker News 上引发大规模讨论（610 分、406 条评论），评论者指出微软的 Mustafa Suleyman 已在 OpenAI 的留出评测集上报告了 MAI-2 Base 的结果，其对数困惑度为 0.819。 如果困惑度成为通用标尺，实验室、监管机构和用户就能在评测基准日益繁多且愈发复杂之际，获得一个简单、廉价的基座模型比较工具。由于 OpenAI 将其定位为共同安全标准的基础，这一提议不仅关乎模型质量，也涉及前沿实验室之间的竞争性信息披露规范。 困惑度是模型在 token 序列上对下一个 token 预测的交叉熵的指数形式，取值范围介于 1（完美预测）与词表大小（随机猜测）之间，且仅对自回归语言模型有明确定义。社区成员强调，文章始终没有正式定义该术语；而这一趋势之所以引人注目，恰恰是因为在训练转向强化学习的情况下，交叉熵损失依然具有预测力。

hackernews · acossta · 11月22日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=50601525)

**背景**: 困惑度长期以来是评估语言模型的标准指标之一：数值越低，说明模型对留出文本中真实的后续 token 赋予了更高概率，也就是对真实数据的“意外”程度更低。交叉熵损失正是困惑度所依据的基础量，衡量模型预测分布与真实分布之间的差距。讨论还复活了一个更古老的观点——一位评论者将其追溯到 2008 年的一篇论文——即预测与压缩本质上是一回事，因此模型压缩原始数据的速率体现了它所习得的世界模型的好坏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/perplexity-and-intelligence/">Perplexity and Intelligence - OpenAI</a></li>
<li><a href="https://www.geeksforgeeks.org/nlp/perplexity-for-llm-evaluation/">Perplexity for LLM Evaluation - GeeksforGeeks</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cross-entropy">Cross-entropy - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者从技术角度展开讨论，整体态度偏向认可：有人补上了文章缺失的正式定义；有人表示，在强化学习时代交叉熵损失仍如此清晰地反映能力“相当令人震惊”，并乐见一个简单基准取代当下那些复杂繁琐的评测。也有人认为困惑度与智能的关联事后看几乎是必然的，因为从原始数据中提炼复杂世界模型正是压缩率所衡量的东西；并指出已有竞争实验室主动在 OpenAI 的评测集上提交数值。

**标签**: `#language-models`, `#perplexity`, `#AI-evaluation`, `#cross-entropy`, `#OpenAI`

---

<a id="item-2"></a>
## [GL.iNet 云服务漏洞被利用，路由器与 KVM 设备遭植入恶意软件](https://www.gl-inet.com/en-us/blogs/blog/glinet-security-notice-2026-11-20) ⭐️ 8.0/10

GL.iNet 于 11 月 20 日发布安全公告，称有未授权方利用其云远程管理服务中的一个漏洞，访问并在一部分 GL.iNet 路由器和 KVM 设备上安装了恶意软件。受影响用户报告称出现了后门和反向 shell，使攻击者能够远程访问被感染的设备。 这起事件再次提醒人们：一旦云管理的网络设备可以从公网访问，尤其是部署在服务器和 BIOS 级访问之前的带外 KVM 设备，就会成为高价值的单点失陷入口。任何通过 GoodCloud 使用 GL.iNet 路由器或 IP-KVM 设备、或依赖这类设备进行远程灾难恢复的用户，在完成核实与修补之前都应假定自己已暴露。 该公告针对的是 GL.iNet 的云远程管理服务（以 GoodCloud 品牌推广），而非纯本地管理，因此仅在局域网内管理的设备很可能不受影响——这正是评论者明确提出的疑问。这份公告的突出之处在于结构异常清晰并提供了多语言本地化版本，还引导用户使用社区工具进行核查；官方建议受影响用户更新固件并检查设备是否留有篡改痕迹。

hackernews · gregsadetsky · 11月22日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50604988)

**背景**: GL.iNet 生产便携式迷你路由器，近年还推出了廉价的 KVM-over-IP 设备，可远程控制电脑的键盘、视频和电源，甚至在操作系统崩溃时访问 BIOS。GoodCloud 是该厂商用于远程部署和管理这些设备的平台，这意味着设备需要与中心服务保持出站连接。KVM-over-IP 硬件天然敏感，因为它实际上等于把接入其中的任何机器的直接控制权交出去，因此成为攻击者眼中的高价值目标；对于希望完全避开厂商云的用户，还有 PiKVM 等开源方案以及自建部署方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/">Hackers exploit GL . iNet cloud flaw to infect routers, KVM devices</a></li>
<li><a href="https://www.gl-inet.com/pages/goodcloud">GoodCloud — GL . iNet</a></li>
<li><a href="https://pikvm.org/">KVM over IP - PiKVM</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞 GL.iNet 坦诚、清晰地以多种语言披露了问题，有人表示这比一些大型网络品牌的沟通体验更好。但也有人持更深的怀疑态度：一位评论者引用论坛帖称入侵可能至少早在一 年前就已存在，另一位则呼吁用户抛弃云连接设备，改用 OpenWrt 或自建路由器，还有人质疑云服务为何需要具备推送任意代码或脚本的能力。

**标签**: `#security`, `#networking`, `#routers`, `#vulnerability`, `#IoT`

---

<a id="item-3"></a>
## [Tim O'Reilly 称硅谷已从创造价值转向为股东价值做优化](https://www.oreilly.com/radar/what-happened-to-silicon-valley/) ⭐️ 8.0/10

2026 年 10 月 16 日，在约翰斯·霍普金斯大学举行的第二届 Margaret Levi 政治经济学讲座上，O'Reilly Media 创始人 Tim O'Reilly 梳理了硅谷如何从以客户为中心的创新，转向由股东资本主义、垄断野心和炒作驱动的价值榨取。他认为，硅谷的“机制设计者”——即制定规则、激励与接口的人——必须被问责，行业也应当追问的不是自己在玩什么游戏，而是应该玩什么游戏：即人类福祉。 这篇文章把当下的 AI 热潮重新定义为寻租的最新一章，而不是创新的全新时代，这对评估 AI 创业公司、平台经济和监管的人来说都很重要。由于作者是硅谷最受尊敬的长期观察者之一，它为行业的批评者与辩护者提供了共同的词汇——“价值创造”与“价值榨取”——以便讨论科技公司究竟应当优化什么目标。 O'Reilly 的论证建立在经济租金理论与机制设计之上，他把后者称为“逆向博弈论”：它不把规则视作既定条件去预测行为，而是追问什么样的规则能带来最好的结果。他用同样的视角审视 AI，认为技术的价值与其说取决于技术本身，不如说取决于围绕它建立的规则、激励与接口，而他认为正确的方向应当偏向开放。

hackernews · greenyouse · 11月22日 19:20 · [社区讨论](https://news.ycombinator.com/item?id=50602947)

**背景**: 机制设计是经济学的一个分支，常被称为“逆向博弈论”：博弈论把游戏规则视为既定，预测策略性参与者会如何行动；而机制设计则从期望的结果出发，反推能产生该结果的规则。O'Reilly Media 创始人 Tim O'Reilly 长期出版并记录开源运动与 Web 2.0 的发展，他用这一框架论证：市场并非应当放任自流的自然现象，而是被人为设计出来的系统，其设计者是可以被识别并追究责任的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oreilly.com/radar/what-happened-to-silicon-valley/">What Happened to Silicon Valley? – O’Reilly</a></li>
<li><a href="https://news.lavx.hu/article/tim-o-reilly-traces-silicon-valley-s-shift-from-value-creation-to-extraction">Tim O'Reilly Traces Silicon Valley's Shift From Value ...</a></li>
<li><a href="https://z-library.ec/book/wgyxBwZKLo/an-introduction-to-the-theory-of-mechanism-design.html?dsource=recommend">An Introduction to the Theory of Mechanism Design | Tilman Borgers...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者基本认同 O'Reilly 的观点，并进一步推进了论证：有人称他那句“人类福祉的游戏”才是被埋在文末的核心论点，也有人把资本主义描述为一台优化机器，而我们未能追究其机制设计者的责任。一些人补充了自己的因果解释——尤其是零利率时代让公司膨胀到畸形的规模、并驱使创业公司去押注宏大的空白领域，而如今利率回升，科技公司正借 AI 蚕食自己的核心业务——也有人持更犬儒的看法，认为硅谷的诚信一直比宣传中稀薄得多。

**标签**: `#silicon-valley`, `#tech-industry`, `#mechanism-design`, `#capitalism`, `#AI-economics`

---

<a id="item-4"></a>
## [Raschka：从 OpenAI 损失数据看，预训练仍未陷入停滞](https://sebastianraschka.com/blog/2026/pretraining-is-still-not-plateauing.html) ⭐️ 8.0/10

Sebastian Raschka 发表分析文章，依据 OpenAI 自己公布的、在留出代码数据上测得的下一词元预测损失（从 GPT-4 到 GPT-4.5 以及之后的基础模型），论证预训练并未陷入停滞。他所考察的留出损失曲线并未走平，而是随着模型代际更替持续下降。 这一结论直接反驳了一种被广泛重复的说法：预训练 Scaling 已经撞墙，未来的提升只能来自后训练、强化学习或推理阶段算力。如果跨代际的留出预训练损失仍在下降，那么实验室继续在更大规模预训练上投入的决策就依然成立，“停滞论”也更难自圆其说。 其证据范围被刻意收窄：考察的是留出代码数据上的损失，而不是综合基准分数，因为损失是衡量原始预测能力更干净、也更不容易饱和的信号。需要注意的局限在于，损失只是能力的代理指标而非能力本身，而且跨代际比较基础模型时，数据配比、分词器以及代码语料的污染情况变化都可能带来混淆。

rss · Sebastian Raschka · 11月22日 22:07

**背景**: 大语言模型以“下一词元预测”为目标进行预训练，其训练信号是交叉熵损失，即模型给正确下一个词元分配了多少概率；损失越低说明预测越准。为了判断模型是真的变强了还是在死记硬背，研究者会在未参与训练的“留出数据”上测量这一损失。Scaling law（缩放定律）则是一类经验规律，说明损失会随模型规模、数据量和算力的增加而可预测地下降；而所谓“停滞”之争，问的正是当高质量文本数据日益稀缺时，这些规律是否正在失效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/pretraining-mechanics-what-actually-happens-when-language-dalmiya-bsxtc">Pretraining Mechanics: What Actually Happens When a Language ...</a></li>
<li><a href="https://nhimg.org/glossary/held-out-evaluation/">What Is Held-Out Evaluation? Definition & Examples</a></li>
<li><a href="https://www.jonvet.com/blog/llm-scaling-laws">Scaling Laws for LLM Pretraining</a></li>

</ul>
</details>

**标签**: `#LLM pre-training`, `#scaling laws`, `#GPT models`, `#next-token prediction`, `#AI research`

---

<a id="item-5"></a>
## [智谱发布 GLM-5.4，首个采用 Loop Transformer 架构的模型](https://z.ai/blog/glm-5.4) ⭐️ 7.0/10

智谱 AI 发布了 GLM-5.4，这是一款主打编程能力的旗舰模型，官方称其为中国首个采用 Loop Transformer 架构的旗舰模型，目前已在其 Coding Plan 订阅中上线。智谱表示过去三个月同时扩大了循环机制与模型规模，管理层预计 12 月推出约 3 万亿参数的 GLM-5.5。 循环（looped）架构是当前大模型研究中颇受关注的方向之一，因为它能把推理深度与原始参数规模解耦，让规模较小的模型以更低成本获得更多迭代计算。如果智谱的方案被验证有效，这标志着从单纯扩大单次前向计算规模的路线转向，也让一家中国实验室成为最早将这一设计落地为旗舰产品的团队之一。 智谱此次将发布重点放在"通用编程"而非狭义的代码补全上，但公开材料中缺少量化的基准测试数据，这一点立刻引来评论者的批评。公司声称同时大幅扩展了循环次数与模型规模，但公告并未披露 GLM-5.4 的具体循环迭代次数与参数规模。

hackernews · foohis · 11月23日 10:06 · [社区讨论](https://news.ycombinator.com/item?id=50609685)

**背景**: Loop Transformer（循环 Transformer，也称循环式或潜在循环 Transformer）是标准 Transformer 的一种变体：它不再堆叠越来越多互不相同的层，而是让一组共享层被重复执行多次。这样模型可以在参数规模不变的情况下为每个 token 投入更多计算，相当于用推理深度换取参数效率。GLM-5.4 是智谱 GLM-5 系列的第四代迭代，此前 GLM-5 采用 7450 亿参数、激活 440 亿的混合专家（MoE）架构。相关讨论中反复提到"Agent Harness"（智能体脚手架），即为模型提供工具、记忆与执行环境的外围软件，以及模型是否在弥补这类脚手架的缺陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techinasia.com/news/chinas-zhipu-added-glm54-coding-plan">China’s Zhipu said to have added GLM-5.4 to coding plan</a></li>
<li><a href="https://panews.io/articles/01a20706-2ea1-74db-b899-b4f20f4cd322">Zhipu's GLM-5.4 Model Released, Now Available on Coding Plan</a></li>
<li><a href="https://www.emergentmind.com/topics/looped-transformer-architecture.md">emergentmind.com/topics/ looped - transformer - architecture .md</a></li>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论意见不一：有人抱怨中国模型现在动辄进入耗时的"马拉松式思考"，即便面对概念上很简单的任务也会大幅拉长完成时间，并猜测这正是它们在基准测试上缩小差距的方式。也有人认为"通用编程"更多说明模型是在通过把推理外化为可持久保存的代码产物，来绕开脚手架与上下文窗口的限制；还有人指出此次发布缺少基准数据，并质疑为何不干脆把循环思考交给脚手架去实现。

**标签**: `#LLM`, `#code-generation`, `#transformer-architecture`, `#AI-models`, `#GLM`

---

<a id="item-6"></a>
## [XNU Linux 项目让完整 macOS 图形用户空间跑在 Linux 之上](https://github.com/AFK-surf/xnulinux) ⭐️ 7.0/10

GitHub 上名为 XNU Linux（AFK-surf/xnulinux）的项目试图在 Linux 宿主之上运行完整的 OS X/macOS 图形用户空间，其做法看起来是把苹果的 XNU 内核以 Linux 内核模块（xnu.ko）的形式加载，而不是用虚拟机模拟 Mac。该项目登上 Hacker News 首页，获得 383 分和 174 条评论；早期报告称在 Apple Silicon 上的 arm64 Linux 虚拟机中，macOS 可在约 31 到 48 秒内启动到桌面，而基于 Apple Virtualization 的 macOS 虚拟机约为 49 秒。 如果它真的可用，就能让 Xcode 等 macOS 独占软件与 Linux 应用原生共存，而无需笨重的虚拟机，这与 Darling 这类“重新实现框架”的方案有本质区别。它也引出关于操作系统可移植性与平台锁定的尖锐问题：苹果的图形栈能否与其内核解耦，以及苹果能把“只允许在自己的芯片上运行”做到什么程度。 这一思路之所以可行，是因为 macOS 与 Linux 不同，并没有稳定的系统调用 ABI——苹果的用户空间库与内核是同步演进的——因此理论上可以把匹配的内核与苹果自己的用户空间一起“塞”到 Linux 之下。最大的限制在硬件：评论者指出它仍然依赖苹果硬件来提供驱动，因此在非苹果机器上，缺失的 IOKit 驱动与 GPU 加速会是难以逾越的障碍。

hackernews · mmastrac · 11月23日 03:49 · [社区讨论](https://news.ycombinator.com/item?id=50607261)

**背景**: XNU（“X is Not Unix”）是苹果用于 macOS、iOS 等系统的内核，它是融合了 Mach 微内核、BSD 组件和 IOKit 驱动框架的混合内核，并作为 Darwin 的一部分开源。但开源的只有内核——macOS 的图形用户空间（Aqua、AppKit、Finder 等）是闭源的，所以历史上在 Linux 上运行 Mac 应用要么靠虚拟机，要么靠 Darling 这类重新实现框架的兼容层（在 Linux 之上重建 Foundation、AppKit 等苹果框架）。XNU Linux 走的是第三条路：保留苹果真正的用户空间二进制，让它们运行在托管于 Linux 内的真实 XNU 内核之上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/XNU">XNU - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Darling_(software)">Darling (software) - Wikipedia</a></li>
<li><a href="https://daily.dev/posts/xnu-linux-full-os-x-gui-userspace-on-linux-f3euwvzgt">XNU Linux: Full OS X GUI Userspace on Linux - daily.dev</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论既赞叹其技术野心，也对实用性持怀疑态度：gen2brain 表示更希望有人去改进 GNUstep，并提到自己曾让同一份 Cocoa 驱动既能为 macOS 编译，也能为 Linux/BSD 上的 GNUstep 编译。miki123211 认为更有意思的方向是让苹果的用户空间直接跑在真正的 Linux 内核上，正因为 macOS 没有稳定的系统调用接口；pcwalton 则推测下一个锁定前沿可能是用只存在于硬件中的密钥加密操作系统二进制；opengears 提醒这类项目往往很快消失（并以 Stela 从 GitHub 被删除为例）。

**标签**: `#macOS`, `#XNU`, `#Linux`, `#compatibility-layers`, `#operating-systems`

---

<a id="item-7"></a>
## [Spelunkr.tv 将互联网档案馆的冷门视频打造成 24 小时直播电视频道](https://spelunkr.tv/) ⭐️ 7.0/10

Spelunkr.tv 是一个免费的网页端流媒体站点，它把互联网档案馆（Internet Archive）中被人遗忘的视频重新编排成 24 小时不间断、同步播放的直播频道，目前约有 34 个频道，内容涵盖动画片、B 级片、老广告和各种奇珍异闻，且无需注册即可观看。该项目在 Hacker News 上获得 589 分和 104 条评论，用户称赞其在性能平平的 Android TV 上播放依然非常流畅。 该项目在一个开放授权的公共档案之上重建了有线电视那种线性、共享同一时间轴的观看体验，与当下日益个性化、点播化的流媒体模式形成鲜明对照。它的走红也再次引发了一个问题：当第三方项目建立在非营利性档案馆之上时，带宽成本究竟由谁来承担。 由于同一频道的所有观众在同一时刻观看相同内容，Spelunkr 更接近传统广播电视而非视频点播服务，因此用户无法快进或暂停。官网仅宣称“永远直播、永不间断”，评论者也指出目前没有公开信息说明这些流媒体如何取源、转码以及由谁出资。

hackernews · SockThief · 11月23日 01:13 · [社区讨论](https://news.ycombinator.com/item?id=50606192)

**背景**: 互联网档案馆（Internet Archive）是一家非营利数字图书馆，存有数 PB 的公有领域及档案类媒体，其中包括成千上万小时几乎无人直接点播的老广告、教学影片和 B 级片。Spelunkr 属于“社交观看”或“后仰式”线性流媒体的典型，由节目表而非算法或搜索框决定接下来播什么。类似项目曾尝试用 BitTorrent 这类点对点分发模式来分摊大规模服务观众的成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spelunkr.tv/">SPELUNKR — Cable TV, but weirder</a></li>
<li><a href="https://spelunkr.tv/app">spelunkr on your TV — SPELUNKR</a></li>
<li><a href="https://en.wikipedia.org/wiki/Social_viewing">Social viewing - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的反响极为热烈，有用户说自己一口气看了 45 分钟 1987 年的《Headbangers Ball》，还看到了夹杂在 Def Leppard 和 Mötley Crüe 之间的 Spuds MacKenzie 老广告，也有人称赞在 Android TV 上播放顺滑。讨论中还有两点更实质的意见：一位用户形容点播式观看带来“隐隐的孤独感”，而同步频道正好填补了这一点；另一位则建议采用 P2P 流媒体架构，并质疑互联网档案馆是否在承担不成比例的托管成本。

**标签**: `#Internet Archive`, `#streaming`, `#media`, `#P2P`, `#web projects`

---

<a id="item-8"></a>
## [1700 万行 Lean 证明：LLM 形式化与可读性之争](https://micjm.com/blog/yes-17m-lines-of-lean-is-a-lot/) ⭐️ 7.0/10

一篇博客文章指出，1700 万行的 Lean 形式化证明确实规模惊人；Hacker News 评论者则提到该证明可能已缩减到 1300 万行，甚至有望很快降到 1100 万行。 随着 LLM 越来越多地生成形式化证明，证明体积与可读性正成为人类审查、理解和信任这些结果的关键瓶颈，影响数学研究、软件形式验证和 AI for Math 领域。 这类证明可由 Lean 机器检查，但篇幅可达数十万页；评论者提到的“Masullo 证明”若成立，其冗长程度与更简洁的人类证明形成鲜明对比，也说明模型能完成任务却未必理解优雅。

hackernews · seizethecheese · 11月23日 05:00 · [社区讨论](https://news.ycombinator.com/item?id=50607668)

**背景**: Lean 是一个开源证明助手和函数式编程语言，基于依赖类型论，可用于编写机器可检验的数学证明。形式验证则用形式化方法证明硬件、软件或数学对象的正确性。近期研究表明，LLM 能自动生成形式化证明，但产生的推导往往极长，因为模型寻找的是任意可检验的证明，而非优雅的证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification</a></li>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>

</ul>
</details>

**社区讨论**: 讨论中，有人追问为什么 LLM 写出的说明和证明难以面向读者，容易混淆模型已知与读者未知的信息；也有人提出，简单问题未必有简单答案，并引用 Ted Chiang 的《The Evolution of Human Science》类比超智能机器主导科研后的局面。还有评论关注证明从 1700 万行缩到 1300 万行，以及打印出来达数十万页的规模，认为这体现了模型能解决问题但尚未掌握优雅。

**标签**: `#Lean`, `#formal verification`, `#theorem proving`, `#LLMs`, `#mathematics`

---

<a id="item-9"></a>
## [树状图揭示 1700 万行黎曼猜想 Lean 证明的真实构成](https://pengowray.github.io/riemann-zeta-proof-visualizer/) ⭐️ 7.0/10

一位开发者制作了黎曼猜想 Lean 形式化的交互式树状图可视化，把约 1700 万行的整个代码库拆解成层层嵌套的矩形。这张图直观地显示出，行数的主体是早已存在的形式化数学（仅代数模块就约占 13%），而不是新写的证明本身。页面上还有一个滑块，让浏览者对整个地图取 Zeta 函数。 动辄上千百万行的数字常被用来贬低或炒作形式化工作，而这个作品说明这一指标为何容易误导：证明助手项目的主体是既有数学的库，真正新增的论证只占相对很小的一部分。它也体现了把形式化数学当作可探索数据来呈现的趋势，这对评估 AI 生成或机器验证证明的人尤为重要。 这个可视化是从证明代码库的模块结构生成的静态网页，因此矩形面积反映的是代码规模，而非数学上的重要性。Zeta 函数滑块只是一个趣味彩蛋，而整体图形反映的是某一时刻 Lean 代码库的快照，随着库的演进，各部分比例还会变化。

hackernews · pengowray · 11月23日 01:50 · [社区讨论](https://news.ycombinator.com/item?id=50606499)

**背景**: Lean 是一门函数式编程语言，也是交互式定理证明器，可以用计算机可检验的形式书写数学定义与证明；它的主要数学库 mathlib 是由社区共同构建的庞大形式化成果集合。形式化是指把非形式化的数学翻译成这种机器可检验的语言，由于每个前置定理都必须从头证明，项目会积累出极为庞大的依赖树。树状图是一种把层级数据表示为嵌套矩形的可视化方法，矩形面积与选定指标成正比——在这里就是各模块的代码行数。黎曼猜想是数学中最著名的未解问题之一，关注的是黎曼 zeta 函数零点所在的位置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://leanprover-community.github.io/">Lean community</a></li>
<li><a href="https://lean-lang.org/learn/">Learn — Lean Lang</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞这张图说明了一个要点：庞大的行数主要反映的是早已被证明的前置数学，而非新证明本身。也有人做了结构上的类比——有人把证明树比作 CPU 的版图，还有人开玩笑说任何足够复杂的 AI 证明里都藏着 emacs；另有人提议举办一场“Lean 中最短黎曼猜想证明”竞赛，理由是更短的证明或许更简单。

**标签**: `#formal-verification`, `#lean`, `#riemann-hypothesis`, `#data-visualization`, `#mathematics`

---