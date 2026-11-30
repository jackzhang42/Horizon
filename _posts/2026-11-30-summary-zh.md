---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 54 条内容中筛选出 11 条重要资讯。

---

1. [ExpressVPN 研究人员发现公开可访问数据库中泄露近 20 亿条凭据](#item-1) ⭐️ 8.0/10
2. [TrojanMaxxing：通过权重空间编程一次性为视觉语言模型植入后门](#item-2) ⭐️ 8.0/10
3. [独立 iOS 开发者账号因自动制裁筛查被停用 69 天，无人回应](#item-3) ⭐️ 7.0/10
4. [Cloudflare Radar 数据显示仅 28.7% 的源站支持后量子 TLS](#item-4) ⭐️ 7.0/10
5. [业余天文学家借助 Claude 调试代码，在鲁宾天文台数据中发现矮行星候选体](#item-5) ⭐️ 7.0/10
6. [未经演练的故障转移只是昂贵的合规摆设](#item-6) ⭐️ 7.0/10
7. [开发者用自主 AI 智能体搭建自托管「软件工厂」](#item-7) ⭐️ 7.0/10
8. [被谷歌封禁？一个记录封号案例的网站引发 Hacker News 热议](#item-8) ⭐️ 7.0/10
9. [欧盟合规成本为何让 1 欧元邮箱无法开卖](#item-9) ⭐️ 7.0/10
10. [Knuth 长除法算法 D 中被发现存在数十年的错误](#item-10) ⭐️ 7.0/10
11. [Roc 0.1.0 版本，历经八年打磨而成](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [ExpressVPN 研究人员发现公开可访问数据库中泄露近 20 亿条凭据](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 8.0/10

ExpressVPN 研究团队称发现了一个可公开访问的数据库，其中暴露了近 20 亿条用户名与密码凭据，意味着任何找到这个未设防存储位置的人都能在无需认证的情况下读取这些数据。该发现随后在安全圈内广泛传播，后续讨论更多集中在如何上报、收录和缓解这类数据集合，而非某一家具体的受害公司。 如果这一数量属实，它将成为历来被发现暴露的最大凭据集合之一，而撞库攻击意味着任何受影响的账号都可能在被复用了相同密码的无关服务上遭到攻击。这也给数据泄露通知与索引服务带来压力，它们需要迅速决定是否以及如何公开或允许检索这样一份规模巨大、来源归属模糊的数据集。 这种规模的原始凭据转储通常包含大量重复、过期或格式错误的条目，以及由信息窃取类恶意软件采集的记录，因此真正不重复且仍然有效的登录信息往往远少于标题中的数字。要把这样的数据集收录进 Have I Been Pwned 之类的服务，还取决于发现者或数据所有者是否愿意以可用的形式移交数据，而这往往是最慢的一步。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**背景**: Have I Been Pwned（HIBP）是一项免费的泄露通知服务，用户可以查询某个邮箱地址或密码是否出现在已知的数据泄露中，并订阅在未来泄露发生时收到提醒；安全团队和开发者还会通过 API 查询它。由于被窃取的凭据常被跨站点重复使用，聚合式的泄露索引已成为标准防御工具之一，与为每个站点生成并保存独立密码的密码管理器配合使用。此外，GDPR 以及美国多州法律等法规对发生泄露的组织规定了通知时限和内容要求，因此在这类发现之后，“谁必须被通知”的问题会很快浮现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Have_I_Been_Pwned?">Have I Been Pwned? - Wikipedia</a></li>
<li><a href="https://haveibeenpwned.com/">Have I Been Pwned: Check if your email address has been ...</a></li>
<li><a href="https://www.expressvpn.com/author/research-team/">Research team - ExpressVPN</a></li>

</ul>
</details>

**社区讨论**: 评论者首先追问该数据集是否已经或能够被收录进 Have I Been Pwned，其中一人还引导希望参与这项工作的人去看另一个讨论帖。其他人则分享了实用防御做法，例如用 Syncthing 配合 KeePass 同步加密密码库，还有人贴出了另一桩数十亿用户名与密码泄露事件的相关报道以及 UpGuard 关于暴露服务器的报告，并询问如何把这些数据导入自己的数据库用于核查。

**标签**: `#security`, `#data-breach`, `#credentials`, `#privacy`, `#have-i-been-pwned`

---

<a id="item-2"></a>
## [TrojanMaxxing：通过权重空间编程一次性为视觉语言模型植入后门](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

研究人员发表了名为“TrojanMaxxing”的技术，通过直接对模型权重进行编程，一次性向视觉语言模型（VLM）中植入后门，而无需污染训练数据或运行基于梯度下降的微调流程。被修改后的模型在普通输入上表现正常，但当出现特定的触发输入时，会输出攻击者预先选定的结果。 如果后门可以在不接触训练流程的情况下一次性植入，那么对下载来的模型权重的信任，就会变得与对编译后二进制文件的信任同等重要——这对经常从 Hugging Face 等模型中心拉取权重的开放权重生态来说是一个严重隐患。它还引出一个前景：前沿大语言模型可以直接改写另一个模型的参数以服务于某个目标，这是攻击性 AI 工具链中一种质变性的新能力。 恶意行为以狭窄的触发输入为条件，因此被篡改的模型在标准基准上仍保持很高的准确率，使得常规评测几乎无法检测，迫使防御方转向权重层面的检查或来源验证。评论者还指出术语上的含混：有人认为这更像是“暗门（trapdoor）”而非经典意义上的后门；也有人质疑，考虑到 VLM 对攻击者可控输入的响应本来就不可信，操纵这种响应是否还能算作漏洞。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**背景**: 视觉语言模型（VLM）如 Qwen2.5-VL 或 Flamingo 是接收图像与文本并生成文本的多模态网络，常被部署在更大的系统流水线中。机器学习中的“后门”指的是一种隐藏行为：在普通输入上精度正常，但当存在秘密触发器时输出攻击者期望的特定结果，通常通过污染训练数据或微调来植入。而权重空间编程则直接编辑参数本身，原则上跳过了昂贵的梯度下降过程——这正是本成果“一次性”特性值得关注的原因，它意味着模型权重可以被另一个理解其结构的模型直接操控。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2008.01761">Can Adversarial Weight Perturbations Inject Neural Backdoors ?</a></li>
<li><a href="https://www.usenix.org/system/files/usenixsecurity25-li-xiang.pdf">Rowhammer-Based Trojan Injection</a></li>
<li><a href="https://aisafetyradar.org/topic/backdoors_poisoning">Backdoors & Poisoning: AI safety research · AI Safety Radar</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论对这种定性持怀疑态度，但对机制本身印象深刻。jameshart 认为这并非传统意义上的后门，因为该效应只在 VLM 部署后接收到攻击者影响的输入时才出现，而这类输入本来就不该被信任；meindnoch 则反驳说，模型就应当被当作程序二进制对待，运行不可信的模型与运行不可信的可执行文件没有区别。SCHiM 提出了国家行为体故意发布强大开放模型的角度；MattPalmer1086 认为最有趣的部分是权重空间编程——一个大语言模型无需梯度下降就能直接修改另一个模型的权重；sandbags 则认为“暗门（trapdoor）”是更贴切的叫法。

**标签**: `#AI security`, `#VLM backdoors`, `#weight-space programming`, `#adversarial machine learning`, `#model supply chain`

---

<a id="item-3"></a>
## [独立 iOS 开发者账号因自动制裁筛查被停用 69 天，无人回应](https://news.ycombinator.com/item?id=50697631) ⭐️ 7.0/10

一名独立 iOS 开发者称，Apple 于 2026 年 9 月 22 日在其应用更新处理完成 44 分钟后停用了他的 Apple Developer Program 会员资格，理由是自动化筛查将该账号标记为位于俄罗斯或白俄罗斯，并可能涉及数字资产交易。这两项标记都是错误的：该开发者是居住在阿根廷的阿根廷公民，账号是多年前用俄罗斯证件注册的，而其应用只是在展示阿根廷兑换点的公开汇率（包括 USDT）。尽管他当天就提交了阿根廷身份证、税务登记、公民证明和书面确认，但他表示 69 天来没有收到任何决定、任何解释或任何具名联系人。 此案说明，一个自动化的合规标记就能在没有人工复核、没有时间表、没有有效申诉渠道的情况下切断独立开发者的生计，这是移动开发者把全部业务放在 Apple 生态内所承担平台风险的具体例证。它也引发疑问：Apple 的制裁与反洗钱筛查流程是否经过合理校准，能否公平处理误报，尤其是对那些与受限制司法辖区有历史关联的开发者。 该开发者称，他通过电子邮件和挂号信发出了《开发者计划许可协议》下的正式通知（14 天期限过后仍无回复），开设了多个支持工单却只收到自动回复，发现其账号的电话支持即使在营业时间也显示“不可用”，并提交了 GDPR 数据访问请求，同样只得到自动确认。他还公开了自己的 Team ID（5XJCC23FML），并表示愿意立即重新验证身份。

hackernews · spichakovda · 11月30日 09:28

**背景**: 自动化制裁筛查是企业用来对照政府监控名单和受限司法辖区规则核查客户、账号与交易的合规流程；这在金融机构中是标准做法，但越来越多地被大型平台采用，而且通常倾向于“先封禁再说”。USDT 是由 Tether 发行的与美元挂钩的稳定币，广泛用于货币兑换和汇款市场，因此仅仅展示 USDT 汇率，在基于关键词的过滤器看来就可能像是“从事数字资产交易”。Apple Developer Program 是开发者在 App Store 上分发应用所必需的付费会员资格（每年 99 美元），一旦被停用，应用实际上就下架了，更新也被阻断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://complyadvantage.com/insights/automated-sanctions-screening/">Automated sanctions screening: A guide for compliance ...</a></li>
<li><a href="https://defillama.com/stablecoins">Stablecoin Market Cap Chart, Supply & Peg Data - DefiLlama</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍表示同情，并分享了类似遭遇：一位开发者花了两个月、发了 30 多封邮件，只是想支付开发者账号的注册费用，最后得到的却是一位“高级顾问”建议他退出登录再重新登录；另一位因明显的程序缺陷把订阅续到了错误的账号上，已经和支持团队邮件往返了两个多月。有人建议用完全不带俄罗斯或白俄罗斯痕迹的全新阿根廷账号重新注册（因为历史关联会持续触发自动制裁标记），也有人建议通过当地监管机构或移动应用行业协会施压，这些渠道才能真正形成压力。还有评论者认为，这场讨论说明有必要制定一部数据/账号访问“权利法案”，并对系统性违规行为施加严重后果。

**标签**: `#apple`, `#developer-accounts`, `#platform-risk`, `#sanctions-screening`, `#customer-support`

---

<a id="item-4"></a>
## [Cloudflare Radar 数据显示仅 28.7% 的源站支持后量子 TLS](https://radar.cloudflare.com/post-quantum) ⭐️ 7.0/10

Cloudflare Radar 的后量子仪表盘用于追踪 TLS 密钥交换的采用情况，其数据显示仅 28.7% 的源站支持后量子密钥协商，这一数字在 Hacker News 上引发了 336 分、175 条评论的讨论。讨论中既有真实部署经验的分享，也有围绕混合式与三层后量子加密方案的辩论。 后量子密钥交换可以防御“现在收集、以后解密”的攻击，即攻击者今天录下加密流量，等量子计算机成熟后再解密。若仅 28.7% 的源站支持后量子密钥协商，那么即便浏览器和 CDN 已越来越多地协商混合后量子密钥交换，仍有大量 Web 流量处于暴露状态。 采用率差距的主要原因是后量子 TLS 需要源站升级软件栈，例如较新的 OpenSSL/BoringSSL 和 TLS 库；而浏览器到 CDN 这一段往往已经采用 X25519MLKEM768 等混合方案。Cloudflare 自 2022 年起就在其边缘网络上支持混合密钥协商，最初使用 X25519 Kyber768，后来转向最终的 ML-KEM 标准。

hackernews · mfiguiere · 11月29日 23:31 · [社区讨论](https://news.ycombinator.com/item?id=50693569)

**背景**: 后量子密码学指的是旨在抵御经典计算机和量子计算机攻击的算法。ML-KEM 源自 Kyber，并于 2024 年由 NIST 标准化，是当前 TLS 中使用的主要后量子密钥封装机制。混合密钥交换将 X25519 等经典算法与后量子算法结合，这样即使其中一个组件日后被攻破，连接仍然安全。在 TLS 1.3 中，客户端和服务器在握手阶段协商密钥交换，因此要实现端到端的后量子保护，就必须升级源站服务器及其 TLS 库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://radar.cloudflare.com/post-quantum">Post - Quantum Encryption Worldwide | Cloudflare Radar</a></li>
<li><a href="https://en.wikipedia.org/wiki/Transport_Layer_Security">Transport Layer Security - Wikipedia</a></li>
<li><a href="https://www.netmeister.org/blog/tls-hybrid-kex.html">TLS 1.3 Hybrid Key Exchange using X 25519 Kyber 768 / ML-KEM</a></li>

</ul>
</details>

**社区讨论**: 评论者辩论了 ML-KEM、ML-DSA 等基于格的抗量子方案被攻破的风险，有人主张对真正重要的数据采用三层混合加密（X25519 + FrodoKEM + HQC），并引用 2024 年 Chen 的论文称其已接近攻破格假设。另一位用户报告说，在一个每小时约 200 次访问的站点上禁用了非混合协商，除了机器人外没有遇到客户端问题；还有人对仅 28.7% 的低采用率感到意外，并猜测——有时是胡乱猜测——AI 实验室已经暗中攻破了 RSA。

**标签**: `#post-quantum cryptography`, `#TLS`, `#encryption adoption`, `#web security`, `#Cloudflare`

---

<a id="item-5"></a>
## [业余天文学家借助 Claude 调试代码，在鲁宾天文台数据中发现矮行星候选体](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐️ 7.0/10

业余天文学家 Joshua Wolk 利用薇拉·鲁宾天文台公开发布的图像，识别出一个潜在的矮行星候选体；在整个过程中，Anthropic 的 Claude 只被用来调试他的轨道拟合代码，而并未参与真正的分析工作。该发现随后在与专业天文学家共同核验后才对外公布，天文学家 Mario Jurić 还提到，仅一周之内就有约六位业余研究者联系他，报告借助 AI 从鲁宾数据中筛出的候选目标。 这是鲁宾天文台开始反复扫描全天空并公开数据之后，预计将涌现的大量小天体发现的一个早期信号，也说明掌握普通工具的业余爱好者如今已能参与真正的研究课题。它还展现了 LLM 在科学中更现实的使用模式：不是充当分析者，而是作为编程助手，帮助非专业人士把数值计算流程跑通。 该候选体似乎位于银道面附近，那里恒星密集，使暗弱且移动缓慢的天体格外难以辨认；此外这项工作仍需专业确认，才能确定其大小、轨道，以及其质量是否足以达到流体静力平衡而被压成球形。需要强调的是，仅凭短弧段观测拟合轨道是一个经典的的最小二乘问题，常规数值算法就能很好地求解——Claude 的实际贡献是找出了这段代码里的一个 bug。

hackernews · nhatcher · 11月29日 23:39 · [社区讨论](https://news.ycombinator.com/item?id=50693649)

**背景**: 位于智利的 NSF–DOE 薇拉·C·鲁宾天文台配备了 8.4 米口径的 Simonyi 望远镜和 LSST 相机，设计目标是反复对整个可见天空成像，从而产生海量的探测数据，并且鲁宾天文台会将这些数据公开，任何人都可以检索。按照国际天文学联合会的定义，矮行星是处于流体静力平衡、但未能清空其轨道附近区域的行星级天体；目前只有五颗被正式承认（冥王星、阋神星、妊神星、鸟神星和谷神星），而还有大量候选体尚未得到确认。要发现这类天体，需要把不同夜晚观测到的少数几个位置关联起来并拟合轨道，而当观测弧段很短时，这一计算在数值上相当敏感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rubinobservatory.org/">NSF–DOE Vera C. Rubin Observatory will revolutionize the way we...</a></li>
<li><a href="https://www.lsst.org/">Rubin Observatory | Opening a digital window for discovery of the...</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_possible_dwarf_planets">List of possible dwarf planets - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍把功劳归于薇拉·鲁宾天文台而非 Claude；有人指出，在成千上万种轨道假设中拟合轨迹本就更适合数学算法而不适合 LLM，因此 Claude 的调试作用虽然符合其长处，却很难担得起标题主角的位置。一位曾在美国航空航天局计算轨道的人士对这一轮新望远镜带来小天体发现浪潮表示欢迎；还有人指出，这些业余爱好者是与专业天文学家合作核验了发现，这与以往某些卫星数据“发现”其实早已被他人找到的情形不同。

**标签**: `#astronomy`, `#LLM-assisted-research`, `#citizen-science`, `#vera-rubin-observatory`, `#AI-in-science`

---

<a id="item-6"></a>
## [未经演练的故障转移只是昂贵的合规摆设](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

bencane.com 上的一篇博文指出，故障转移和高可用机制只有在被例行演练时才能可靠工作，从未真正测试过的备份不过是昂贵的合规摆设。文章用若干真实案例支撑这一观点，其中包括常被引用的北欧银行 Nordea——据称该行长年累月、长达 14 年都没有演练过切换到备份数据中心的故障转移。 许多组织为了满足审计或合规要求而例行投入冗余数据中心和高可用集群，但一条从未演练过的故障转移路径，往往恰恰在最需要它的时候出问题。这对负责灾备计划的 SRE、平台团队和运维人员都有现实意义，因为它把测试从“打勾交差”重新定义为可靠性的核心实践。 文章的核心提醒是：仅仅触发一次故障转移并不算真正的测试。真正的演练必须验证切回（failback）路径以及依赖的基础设施，例如状态复制和防火墙规则，因为浅层的冒烟测试会掩盖那些只在回切时才暴露的问题。评论者也强调，故障转移演练应当高频且例行化，而不是罕见的“高风险大事件”。

hackernews · Lobsters · 11月29日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50689816)

**背景**: 高可用（High Availability）指系统以极少的停机时间持续对外提供服务的能力，而故障转移（failover）就是实现它的机制：当主系统失效时，把客户端流量切换到备用副本上。混沌工程（Chaos Engineering）由 Netflix 等公司的工具和实践推广开来，它通过刻意向系统注入故障来建立对系统韧性的信心。这两个概念都建立在一个前提之上——冗余路径已经在实践中被验证过，而这正是文章所指出的缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_engineering">Chaos engineering - Wikipedia</a></li>
<li><a href="https://stackoverflow.com/questions/30525712/what-is-the-difference-between-failover-vs-high-availability">What is the difference between failover vs high availability?</a></li>
<li><a href="https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GHA_failover">Failover Strategies for High Availability - US Corporate</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者普遍认同并延伸了这一论点：有人提到自己在集群中定期做滚动重启，偶尔还会直接“拔电源”（更现实的做法是通过 UPS/PDU 断电）来保持补丁更新并确认高可用真的可信；另一位则将其泛化为“任何很少被使用的路径都会腐化”，主张把可怕的故障场景拉进日常高频路径中去练习。还有评论者补充了一个细微差别：所谓“测试过一次故障转移”和真正测试并不同，他回忆一次浅层测试看起来一切正常，直到同事发现监控短暂抖动，才定位到防火墙状态未能正确回切复制的问题。

**标签**: `#high-availability`, `#site-reliability-engineering`, `#disaster-recovery`, `#chaos-engineering`, `#operations`

---

<a id="item-7"></a>
## [开发者用自主 AI 智能体搭建自托管「软件工厂」](https://kudmitry.com/articles/self-hosted-software-development-factory/) ⭐️ 7.0/10

kudmitry.com 上的一篇文章介绍了作者如何搭建一个自托管的「软件开发工厂」：自主 AI 智能体从代码仓库中领取任务、编写并审查代码，并通过自动化的反馈闭环反复迭代。该文描述的是一套个人工程实践，而非产品发布，在 Hacker News 上获得了 232 分和 110 条评论。 这篇文章是一个具体案例，展示了从「AI 代码补全」转向「把整个任务交给无人值守的智能体」的趋势，而这正是当前许多团队在尝试的模式。它引发的讨论也暴露出该领域的一个现实分歧：精心设计的编排框架是否值得其复杂度，还是说由人类掌控的简单闭环能带来更大的实际收益。 文中描述的方案用 Markdown 文件定义智能体任务，把智能体沙箱化在 Docker 容器或 micro-VM 中运行，并管理智能体对密钥的访问权限——多位评论者指出，这一架构与 Varda 等已有项目高度相似。评论者还指出，看似宏大的「工厂」一词往往掩盖了相当简单的东西，本质上就是一个自主反馈闭环，其复杂程度完全取决于搭建者自己。

hackernews · ingve · 11月29日 23:36 · [社区讨论](https://news.ycombinator.com/item?id=50693617)

**背景**: 这里的「软件工厂」指的是一条流水线：以 issue 或工单为输入，产出经过审查、可部署的代码，中间步骤由 AI 智能体完成。按照 Anthropic 的定义，智能体（agent）是能在多个步骤中借助工具半独立运行的 LLM；而「harness（框架/夹具）」则是包裹在模型外层的提示词、工具、沙箱与反馈校验等支撑结构。「Human-in-the-loop（人类在环）」指的是在关键节点由开发者审查或引导智能体的设计，例如面向 LLM 软件开发智能体的 HULA 研究框架。评论中的许多争论围绕 token 吞吐量展开，即模型每秒能生成多少 token，因为生成速度慢正是让开发者觉得自己只是在盯着进度条的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/building-effective-agents">Building effective AI agents \ Anthropic</a></li>
<li><a href="https://arxiv.org/abs/2411.12924">[2411.12924] Human-In-the-Loop Software Development Agents</a></li>
<li><a href="https://lastlight.dev/">Last Light: Self-Hosted AI Software Factory for GitHub</a></li>

</ul>
</details>

**社区讨论**: 整体情绪是感兴趣但带有怀疑。多位评论者认为人类在环才是真正的未来，智能体集群只是当前 token 吞吐量不佳的权宜之计，有人甚至把如今的生成速度比作还不如 28.8kbps 调制解调器；也有人表示，相比直接打开 Claude Code 或 Codex 干活，搭建「工厂」或完美 harness 并没有带来可衡量的时间或收入提升，还有人指出这些用 Claude Desktop 的定时任务就能实现。也有几位评论者为该方案辩护，描述了已经跑通的、简单得多的双智能体 webhook 闭环，并提到了 Varda 这样的先行项目。

**标签**: `#AI-assisted development`, `#self-hosted tooling`, `#autonomous agents`, `#software engineering`, `#developer workflows`

---

<a id="item-8"></a>
## [被谷歌封禁？一个记录封号案例的网站引发 Hacker News 热议](https://bannedfromgoogle.com/) ⭐️ 7.0/10

一个名为 BannedFromGoogle.com 的网站登上了 Hacker News 首页，该网站专门记录用户被谷歌封禁账号、Play 商店开发者后台、AdSense 和 YouTube 的案例，帖子获得约 710 分和 331 条评论。讨论很快从网站本身内容单薄，转向大量用户亲身经历的永久封号故事——这些封禁往往没有明确理由，也几乎找不到人工申诉渠道。 对开发者和中小企业来说，一个谷歌账号往往同时承载邮箱、应用分发、广告收入和云服务，因此一次封禁就可能断送生计，而且几乎没有实质性的申诉途径。这场讨论凸显出人们对平台治理不透明的普遍担忧，也说明过度依赖单一账号会给任何依托大厂基础设施的开发者带来系统性风险。 评论者描述了多种封禁情形：有人因他人对其 AdSense 广告进行点击欺诈而被封，有人的 Play 商店开发者账号被终止并牵连到其他账号与关联网服务，还有人在各部门之间被反复转接，一位用户称之为“卡夫卡式”的死循环。谷歌官方文档也确认，严重违反 Play 政策的行为可能导致跨多个注册账号及关联谷歌服务的连带处罚，而申诉一旦被驳回，整个账号将保持停用状态。

hackernews · ondas · 11月29日 23:02 · [社区讨论](https://news.ycombinator.com/item?id=50693315)

**背景**: 谷歌将许多产品绑定在同一个身份之下，因此针对某一产品（例如 AdSense 欺诈或违反 Play 商店政策）的处罚，可能波及该登录名下 Gmail、YouTube、Drive 等所有服务。用户可以通过在线表单申诉，开发者则可借助 Play Console 的帮助流程，但整个过程高度自动化，很少说明具体违规细节。由于谷歌的处罚被描述为针对“人”而非仅针对某个账号，重新注册新账号本身就构成违规，这正是讨论中所说的被“拉黑”体验的来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/accounts/answer/40695?hl=en">Your account is disabled - Google Help</a></li>
<li><a href="https://community.thunkable.com/t/my-google-play-console-account-got-terminated-what-to-do/1070569">My Google Play Console account got terminated what to do</a></li>

</ul>
</details>

**社区讨论**: 整体情绪是沮丧和怀疑：多位评论者分享了他们坚称毫无道理的永久封禁，其中一位开发者因一款塔罗牌占卜应用被永久禁止在 Play 商店发布应用，另一位自 2006 年一次 AdSense 点击欺诈事件后被拉黑，如今只能以未登录状态观看 YouTube。也有人认为更深层的问题在于结构：一位评论者建议谷歌应将 Gemini 等产品与 Gmail 账号分离，以免用账号作为要挟；另一位则称申诉过程如同“卡夫卡式”迷宫，最终还是一位具体的客服人员愿意介入才得以解决。

**标签**: `#google`, `#platform-moderation`, `#terms-of-service`, `#account-bans`, `#big-tech`

---

<a id="item-9"></a>
## [欧盟合规成本为何让 1 欧元邮箱无法开卖](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

独立开发者 Jannis Fedoruk-Betschki 在博客中解释，他为自己为小型出版者打造的每月 1 欧元、完全欧洲托管的邮箱为何无法对外销售：根据欧盟 NIS2 指令与《欧洲电子通信法典》，电子邮件托管被视同电话网络来监管，这意味着他需要在约 25 个欧盟成员国逐一注册为服务提供商。该文章在 Hacker News 上引发热议（908 分、425 条评论），讨论聚焦于监管的立法意图与法律字面要求之间的落差。 这一案例生动而具体地说明：为大型电信运营商和超大规模云厂商设计的横向欧盟法规，可能直接把微型软件企业挤出市场，哪怕这些法规背后的政策目标（网络安全、隐私保护）广受支持。这对所有打算做欧洲本地托管小生意的开发者都有现实意义，也为关于监管相称性和小企业豁免缺位的政策讨论提供了素材。 除 NIS2 注册外，作者还提到 GDPR 义务，以及在德国适用的 TKÜV 规定：服务商一旦达到 1 万个账户，就必须购置并运行 SINA 监听设备，为警方和安全部门提供合法访问接口；未达门槛时则须按请求人工配合。有评论者补充，即便只是销售少量业余电路板，也需要在每一个成员国分别完成电子废弃物（WEEE）注册。

hackernews · Lobsters · 11月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=50690685)

**背景**: NIS2 是欧盟更新后的网络安全指令，为 18 个关键行业建立统一的网络韧性法律框架，要求“关键实体”和“重要实体”向各国监管机构注册，并履行安全与事件报告义务。《欧洲电子通信法典》规范电信运营商，而电子邮件托管有可能被归入“电子通信服务”，于是小型邮件服务商就可能被套上原本为电话公司设计的电信类义务。德国的 TKÜV 则从技术和组织层面落实欧盟的电信监听要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/">Why I can't sell you a €1 email inbox | Jannis Fedoruk-Betschki</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS 2 Directive : securing network and information systems</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/eu-electronic-communications-code">EU Electronic Communications Code | Shaping Europe ’s digital future</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为文章解释清楚、NIS2 的网络安全要求本身合理，但同时争论创始人是否应当去理解欧盟法律的立法意图而非死抠字面，并把其余部分当作可管理的商业风险。也有人用具体摩擦点反驳：硬件卖家需逐国注册电子废弃物、1 万账户门槛上必须配备监听设备；还有几位指出作者态度颇为矛盾——他认同监管目标，却又记录下官僚负担如何在无人刻意决定的情况下层层堆积。

**标签**: `#eu-regulation`, `#compliance`, `#email-hosting`, `#startups`, `#gdpr`

---

<a id="item-10"></a>
## [Knuth 长除法算法 D 中被发现存在数十年的错误](https://kolja.rs/algorithm-d/) ⭐️ 7.0/10

Novak Kaluđerović 在实现《计算机程序设计艺术》中的算法 D 时发现了定理 B 的一个反例，暴露出这一经典长除法算法中存在已久的正确性错误；该问题已被加入 Knuth 的勘误表，并且在 LLVM 的实现中也发现了相关问题。 算法 D 是多精度除法的基础参考算法，其正确性缺陷可能传播到大数库、语言运行时和编译器算术中；这一发现也说明，即使是长期被信赖的教科书证明，也可能在有人构造出反例之前一直隐藏边界情况。 该错误与进制有关，只在奇数进制下出现，并且据报被 Knuth 抽象机器架构的一次变更所掩盖，这有助于解释它为何数十年未被发现。Knuth 确认了报告并更新了勘误表和定理 B，这一发现还促成了 LLVM 中相关问题的修复。

rss · Lobsters · 11月29日 18:48

**背景**: 算法 D 是 Donald Knuth《计算机程序设计艺术》第 2 卷第 4.3.1 节中给出的标准多精度长除法过程，用于对以 b 进制数字数组表示的大整数做除法。它逐一估算并修正商位，而定理 B 是这一过程正确性论证的一部分。因此，定理 B 的反例意味着某些输入可能破坏算法的正确性保证。Knuth 的勘误表是 TAOCP 的官方更正列表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lobste.rs/s/jdzzdn/decades_old_bug_knuth_s_long_division">A decades-old bug in Knuth's long division | Lobsters</a></li>
<li><a href="https://zeli.app/story/49286258">A decades-old bug in Knuth's long · 50 HN comments | Zeli</a></li>
<li><a href="https://news.lavx.hu/article/mathematician-finds-decades-old-bug-in-knuth-s-long-division-algorithm">Mathematician Finds Decades-Old Bug in Knuth's Long Division ...</a></li>

</ul>
</details>

**标签**: `#algorithms`, `#Knuth`, `#numerical-computing`, `#division`, `#bug-discovery`

---

<a id="item-11"></a>
## [Roc 0.1.0 版本，历经八年打磨而成](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc 是一门快速的函数式编程语言，经过八年的开发，终于发布了首个 0.1.0 版本。

rss · Lobsters · 11月30日 12:52

**标签**: `#programming-languages`, `#roc`, `#functional-programming`, `#language-design`, `#releases`

---