---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 74 条内容中筛选出 22 条重要资讯。

---

1. [Dirty Wrap：Linux kTLS 漏洞可让自 v4.20 起所有内核提权至 root](#item-1) ⭐️ 9.0/10
2. [Anna's Archive 失去服务器与数据访问权后宣布关停](#item-2) ⭐️ 8.0/10
3. [“拥有你的手机”倡议呼吁真正的设备所有权](#item-3) ⭐️ 8.0/10
4. [PgBouncer 1.26.2 修复 10 个 CVE，含用密码“MD5”即可登录的认证绕过漏洞](#item-4) ⭐️ 8.0/10
5. [CVE-2026-86990：通过令牌猜测绕过 iOS 相机权限](#item-5) ⭐️ 8.0/10
6. [fast.ai 撰文：AI 忽视了数十年的“问题发现”研究](#item-6) ⭐️ 8.0/10
7. [Allstate 披露其系统遭到几乎不间断的 AI 驱动攻击](#item-7) ⭐️ 8.0/10
8. [预印本声称首个 L(1/2) 椭圆曲线离散对数算法](#item-8) ⭐️ 8.0/10
9. [加拿大 C-22 法案生效，Windscribe 因监控授权条款迁出加拿大](#item-9) ⭐️ 7.0/10
10. [PHP 预告四周期例行安全版本，将修复 CRITICAL 级漏洞](#item-10) ⭐️ 7.0/10
11. [Redis 确认遭入侵：26 个客户数据库的 8.4 MB 备份被窃取](#item-11) ⭐️ 7.0/10
12. [谷歌发布 Gemini Live 1 与 Gemini Live Duplex 1，主打实时全双工对话](#item-12) ⭐️ 7.0/10
13. [Opensky：OpenAI Skydive 的开源替代品数日内问世](#item-13) ⭐️ 7.0/10
14. [Xorg-Server 26.1.0 发布，破坏旧版 NVIDIA 驱动 ABI 兼容性](#item-14) ⭐️ 7.0/10
15. [深度调查:iOS“系统数据”存储空间里到底装了什么](#item-15) ⭐️ 7.0/10
16. [谷歌发布 Gemini Titanium：面向网络防御的限制访问前沿模型](#item-16) ⭐️ 7.0/10
17. [Latent.Space 专访 Dyno 联合创始人：用 AI 设计 AAV 基因治疗载体](#item-17) ⭐️ 7.0/10
18. [Angie Jones 谈如何构建、测试与加固 AI 智能体](#item-18) ⭐️ 7.0/10
19. [新发现材料在 0°C 实现超导刷新纪录，但需承受巨大压力](#item-19) ⭐️ 7.0/10
20. [论文提出用内核惰性重定位加速 Linux 程序加载](#item-20) ⭐️ 7.0/10
21. [systemd 采用 varlink 作为 Linux 原生配置 API](#item-21) ⭐️ 7.0/10
22. [《自然》撤稿基因编辑动物研究：作者未披露一名儿童死亡](#item-22) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Dirty Wrap：Linux kTLS 漏洞可让自 v4.20 起所有内核提权至 root](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

新披露的 Linux 内核本地提权漏洞被命名为 Dirty Wrap（CVE-2026-145930），影响自 v4.20（2018 年）至 v7.4-rc6 的所有内核，问题疑似出在内核 TLS（kTLS）实现中。研究者发布了开箱即用的可用 PoC，并声称已在 Ubuntu 22.04 和 24.04 上利用该漏洞从默认配置的 Docker 容器（无挂载、无额外 capabilities）逃逸并取得宿主机 root。 该漏洞横跨近八年的内核版本，并存在于几乎所有主流 Linux 发行版中，因此在修复内核发布之前，大量服务器、容器宿主机和多租户云实例都处于风险之中。所谓“默认配置 Docker 容器可逃逸到宿主机 root”的说法对容器与 Kubernetes 运维者尤其关键，因为容器隔离往往是本地失陷后的最后一道防线。 Dirty Wrap 被描述为一种本地漏洞，可让非特权用户篡改内核中只读文件的 page cache，实际上等于可以修改本应只读的文件，从而完成提权。披露时尚无已修复的内核版本发布；据称 Android 通常不启用 kTLS 因而暂不受影响，而 BSD 系统的情况更复杂；此外漏洞的致谢与披露时间线也被认为颇为反常。

hackernews · Lobsters · 12月17日 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**背景**: kTLS（内核 TLS）把 TLS 记录层的加解密从 OpenSSL 等用户态库搬进 Linux 内核，从而实现零拷贝发送并把加解密卸载到网卡硬件加密引擎，被广泛用于加速 HTTPS 和 VPN 流量。它自 4.13/4.20 时代进入内核；2015 年 Facebook 的 Dave Watson 首次提交 RFC 补丁集时，LWN 报道称多数评论者都对把 TLS 移入内核持怀疑态度。内核 page cache 是文件内容在内存中的副本；一旦攻击者能改写只读文件（如 setuid 二进制或 /etc/passwd）的缓存页，这种修改对整个系统立即可见，而磁盘上的文件却从未被改动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1214">oss-sec: CVE-2026-145930 "Dirty Wrap": Linux privilege ...</a></li>
<li><a href="https://kernel-internals.org/net/ktls/">Kernel TLS ( kTLS ) - Linux Kernel Internals</a></li>
<li><a href="https://cryptobriefing.com/linux-kernel-dirty-wrap-root-access/">Linux kernel flaw Dirty Wrap lets unprivileged users gain ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认可这是一个严重的本地提权漏洞，且 PoC 开箱即用，但不少人对容器逃逸的说法表示质疑，指出容器通常无法触及宿主机上的 setuid 二进制；另一些人认为更深层的问题在于网络协议栈权限过大——包括 kTLS 竟能修改只读 page cache 的写权限——并有人补充 Android 通常不启用 kTLS。还有人回溯到 2015 年 LWN 的讨论，指出当年质疑“把 TLS 放进内核”的人提出了类似担忧，并对其反常的致谢与披露时间线表示困惑。

**标签**: `#linux`, `#security`, `#vulnerability`, `#privilege-escalation`, `#ktls`

---

<a id="item-2"></a>
## [Anna's Archive 失去服务器与数据访问权后宣布关停](https://annas-archive.gl/) ⭐️ 8.0/10

规模最大、知名度最高的影子图书馆 Anna's Archive 宣布停止运营，其志愿者团队失去了对服务器和全部存储文件的访问权限，运营者认为这是一次执法行动所致。该公告于 2026 年 12 月中旬发布在项目仅存的几个域名上。 多年来，Anna's Archive 实际上充当了通往 Z-Library、Sci-Hub 和 Library Genesis 的默认搜索入口，服务那些无法通过机构订阅获取付费内容的研究者、学生和普通公众。它的消失移除了数千万册图书与论文的统一检索入口，将用户推向镜像站和后续项目，也让人严肃追问：依托 BitTorrent 的分散式保存究竟能否真正存续。 该网站本身只是一个索引与搜索引擎，其馆藏实际存在于外部种子和镜像之中——社区成员表示副本仍然存在，只是做种的人太少。一个名为 WeLib（welib.gl）的继任者已经用 Anna's 代码库的分支镜像了大部分馆藏，号称拥有约 4300 万册图书和 9800 万篇学术论文，但 Anna's 的运营者在 2025 年就指出，WeLib 既未贡献新馆藏，也未公开其代码。

hackernews · Lobsters · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**背景**: 影子图书馆是指在线提供免费数字媒体（通常是学术论文、电子书和教科书）的存储库，这些内容原本受付费墙或访问控制保护，常被称为“黑色开放获取”。Anna's Archive 源自 Pirate Library Mirror 项目，于 2022 年 Z-Library 遭执法打击后不久上线，通过聚合 Z-Library、Sci-Hub 和 Library Genesis 的目录，自称“人类历史上最大的真正开放图书馆”。Pirate Library Mirror 和 LibGen 后来被指为作者起诉 Anthropic 一案的核心盗版来源，该案以 15 亿美元和解，约合 50 万种图书每本 3000 美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>
<li><a href="https://officechai.com/ai/annas-archive-the-shadow-library-that-fed-the-ai-training-boom-says-its-shutting-down-for-good/">Anna's Archive, The Shadow Library That Fed The AI Training ...</a></li>
<li><a href="https://alternativeto.net/software/welib/about/">WeLib : Free digital library platform offering access to... | AlternativeTo</a></li>

</ul>
</details>

**社区讨论**: 评论者总体情绪是惋惜但务实：有人称自己花约 1.1 万欧元购置了一台配备 18 块 22TB 硬盘的 Dell R740xd2，每月电费约 100 欧元，用于为 Sci-Hub、Z-Library 和 LibGen 的杂志做种；也有人抱怨 Anna's 的种子分类过于粗糙，导致不想托管色情或漫画扫描件的人不愿参与做种。另一些人则推荐 WeLib 和 open-slum.org 等替代方案，还有评论者援引 David Graeber 关于“当正式制度服务不足时民间自发涌现的非正式系统”的论述。

**标签**: `#digital-preservation`, `#shadow-libraries`, `#copyright`, `#open-access`, `#decentralization`

---

<a id="item-3"></a>
## [“拥有你的手机”倡议呼吁真正的设备所有权](https://www.ownyourphone.org/) ⭐️ 8.0/10

ownyourphone.org 作为一个倡导性宣言网站上线，主张通过解锁硬件、采用开源固件与操作系统、并获得独立的安全更新来实现真正的手机所有权。该倡议在 Hacker News 上引发强烈关注，相关讨论帖获得 1212 分、319 条评论，围绕其可行性与成本影响展开辩论。 这一主张处于维修权运动、开源移动操作系统项目以及消费者对计划性淘汰和封闭设备日益不满的交汇点。若被采纳，它可能延长设备使用寿命、抑制由芯片和内存成本推动的手机涨价，并为用户提供摆脱厂商控制更新渠道的替代方案。 该网站更像一份宣言式的倡导文案，而非技术深度解析；用户还报告了几处实际问题：提交邮箱订阅通讯或支持者列表时返回“Something went wrong. Please try again later”，向 /api/register 端点发送的 POST 请求返回 HTTP 500 错误。该倡议的核心承诺——在本地购买的解锁硬件上安装开源系统后达到与闭源旗舰机相当的功能体验——仍是争议最大、最缺乏验证的部分。

hackernews · Lobsters · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**背景**: 在大多数 Android 手机上，引导加载程序（bootloader）由厂商锁定，从而阻止用户刷入自定义 ROM、内核或第三方恢复环境；解锁它是运行社区固件的前提。GrapheneOS 和 postmarketOS 等开源移动操作系统项目表明替代系统是可行的，但多数以 Android 开源项目（AOSP）为基础，并依赖厂商提供的硬件支持。与此同时，维修权相关法律日益要求厂商提供零部件、工具和手册，为“所有权”这一论点提供了法律支点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.androidguias.com/Complete-guide-on-firmwares--ROMs-and-bootloaders/">Firmwares, ROMs and Bootloader: Complete Modification Guide</a></li>
<li><a href="https://grapheneos.org/">GrapheneOS : the private and secure mobile OS</a></li>
<li><a href="https://ecyclingcentral.com/guides/right-to-repair-laws-state-guide-2026">Right to Repair Laws Explained: 2026 State-by-State Guide</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持支持态度，但在可行性上存在分歧：有人表示，在本地购买的解锁手机上安装开源系统并依靠开源安全更新，将是“真正的梦想场景”，可以抵消芯片、内存和关税带来的涨价；也有人把这场争论视为保护创新、防止大公司扼杀实验空间。另有多位用户把注意力放在具体缺陷上，报告了通讯订阅与 /api/register 端点的 HTTP 500 错误，还有人引用网站自身关于汽车与备件的类比，来强调第三方配件被封锁的问题。

**标签**: `#right-to-repair`, `#mobile`, `#open-source`, `#consumer-rights`, `#privacy`

---

<a id="item-4"></a>
## [PgBouncer 1.26.2 修复 10 个 CVE，含用密码“MD5”即可登录的认证绕过漏洞](https://www.pgbouncer.org/changelog.html#pgbouncer-126x) ⭐️ 8.0/10

PgBouncer 1.26.2（12 月 15 日发布）的安全部分全部由十个 CVE 组成，编号从 CVE-2026-145678 到 CVE-2026-145687。其中最受关注的是 CVE-2026-145678：当 auth_query 为某个用户返回 NULL 密码时，PgBouncer 1.6.0 至 1.26.1 会把字符串“md5”当作该用户的密码存储，随后直接把“md5”本身视为有效密码，从而让密码已过期或不存在的角色也能登录。 PgBouncer 是部署极为广泛的 PostgreSQL 连接池，因此这一行代码级的修复封堵的是一个据称已潜伏约 13 年、横跨众多主版本的认证绕过漏洞。任何在生产环境中通过 PgBouncer 使用 Postgres 的团队都应把它当作高优先级升级，而 auth_query 可能对已过期或已锁定角色返回 NULL 的部署风险尤其高。 在 PostgreSQL 的 MD5 认证方案中，存储的哈希格式是“md5”后接 32 位十六进制字符，因此单独的“md5”并不是一个合法摘要；问题根源在于未通过哈希校验的值被转而按明文密码来解释，新增的测试代码也说明了这一行为。整套补丁共覆盖十个 CVE，相关修复出现在 bf40512ecb279e、35a8a5768c68da 等提交中。

hackernews · wondersky · 12月17日 01:12 · [社区讨论](https://news.ycombinator.com/item?id=50928992)

**背景**: PgBouncer 是一个轻量级连接池，位于应用程序与 PostgreSQL 之间：客户端像连接 Postgres 服务器一样连接它，它要么新建一条到数据库服务器的连接，要么复用已有连接，从而大幅降低每条连接的开销。它不必把密码哈希保存在自己的 userlist.txt 中，而是可以通过 auth_query 在登录时向 PostgreSQL 查询已存储的密码哈希——本次处理 NULL 结果出错的就是这条代码路径。PostgreSQL 传统的 MD5 密码哈希以“md5”字符串加上密码与用户名的 MD5 摘要的形式存储，而不符合预期哈希格式的值又可能被当作明文密码处理，这就使一个异常存储值变成了登录绕过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pgbouncer.org/changelog.html">PgBouncer changelog</a></li>
<li><a href="https://www.postgresql.org/docs/current/auth-password.html">PostgreSQL: Documentation: 19: 20.5. Password Authentication</a></li>
<li><a href="https://www.pgbouncer.org/usage.html">PgBouncer command-line usage</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者反应夹杂着难以置信和黑色幽默，多人对这个漏洞存在了 13 年之久表示震惊，也有人庆幸自己已经不再使用 PgBouncer。讨论的核心是实际可利用性：有评论者认为没人会把数据库或连接池直接暴露在互联网上，另一些人则翻出了相关提交，并希望有人能写一篇由人类专家撰写的根因分析，讲清哈希校验失败后转按明文解释的逻辑。

**标签**: `#security`, `#CVEs`, `#PostgreSQL`, `#PgBouncer`, `#authentication`

---

<a id="item-5"></a>
## [CVE-2026-86990：通过令牌猜测绕过 iOS 相机权限](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一篇新披露的文章详细介绍了 CVE-2026-86990：这是影响 iOS、iPadOS、macOS 和 visionOS 的一个漏洞，恶意应用即使用户在权限弹窗中点击“不允许”，仍能访问相机。Apple 已于 2026 年 10 月 26 日在 iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2 与 26.7.2，以及 visionOS 27.2 中修复该问题。 该漏洞动摇了 Apple 在数亿台设备上相机授权模型的核心承诺；而且由于绕过行为下绿色相机指示灯表现如常，用户难以及时察觉相机被访问。这也凸显出，在大多数机型上，Apple 平台的安全防护依赖由软件维护的令牌，而非硬件强制执行的指示灯机制。 根据社区对该文章的分析，攻击者应用会先请求一个 `sourceToken`，然后打开“测距仪”应用以获得一个有效的相机令牌，返回时再次请求令牌，并沿着顺序递增的令牌区间回溯找到可用值，因为系统并不校验令牌归属。该攻击需要用户手动切回恶意应用，因为应用无法自行将自身置于前台，也无法在后台读取相机。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**背景**: 现代 Apple 操作系统通过名为 TCC（透明度、同意与控制）的权限系统来管控相机、麦克风和定位等敏感资源，应用首次请求时系统会弹窗征得用户明确同意。这里的“令牌”是系统颁发给应用、用于代表某项已授权能力的一种句柄式数值，如果这类数值可以被猜测或在缺少归属校验的情况下被复用，权限弹窗就形同虚设。Apple 近年来也在推动以硬件为后盾来强制实现隐私指示灯，但这一能力目前尚未覆盖大多数在用设备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://support.apple.com/guide/security/controlling-app-access-to-files-secddd1d86a6/web">Controlling app access to files in macOS - Apple Support</a></li>
<li><a href="https://hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-tcc/index.html">macOS TCC - HackTricks</a></li>

</ul>
</details>

**社区讨论**: 评论者对大多数设备上的绿色相机指示灯并非由硬件强制执行感到震惊（一位前 Apple FaceTime 工程师指出，该指示灯历史上是由使用相机的应用自行控制的），也有人表示自己仍在使用物理遮挡摄像头的方式。另一些人则抱怨文章把真正的利用链和修复版本信息埋没了，迫使评论者自己去提炼关键技术步骤和已修复版本列表。

**标签**: `#security`, `#vulnerability`, `#iOS`, `#privacy`, `#Apple`

---

<a id="item-6"></a>
## [fast.ai 撰文：AI 忽视了数十年的“问题发现”研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 8.0/10

fast.ai 发布了一篇分为两部分的文章（基于其在 NeurIPS 2026 教育分会的特邀主题演讲），指出当前 AI 一味直接给出解决方案的倾向，正在侵蚀数十年来关于有效解决问题的研究成果。该文在 Hacker News 上引发热烈讨论（503 分、210 条评论），争议集中在文章标题以及“自动化 vs. 协作”的论述框架上。 该文反驳了“AI 应独立识别并解决问题”这一普遍假设，认为来自生物学、艺术与工业设计数十年的研究表明，问题发现应与问题解决投入同等精力。这对于软件工程和教育领域如何设计人机协作流程具有重要意义——把问题界定阶段直接交给模型，可能会在不知不觉中降低产出质量。 文章引用了一个经典设计实验：被要求在 27 个物件中选出并绘制草图、限时一小时的学生明显分成两派——一半人很快选定并开始画，另一半人则花更长时间反复尝试不同的组合，甚至用掉长达 50 分钟，说明充分探索是产生好方案的前提。文章还区分了以自动化为导向的 AI 用法（人充当监督者）与协作式用法，并预告系列第二部分将聚焦人类幸福感。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**背景**: “问题发现”（problem finding）是认知科学与创造力研究中的一个概念，指判断真正值得解决的问题是什么以及如何界定它的工作，与“问题解决”（即产出方案）相区别。fast.ai 是 Jeremy Howard 创办的深度学习教育与研究机构，以通俗易懂的课程和关于 AI 发展方向的评论文章著称。NeurIPS 教育分会则是在这一机器学习顶级会议上聚焦教学与学习实践的板块。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving</a></li>
<li><a href="https://link.springer.com/article/10.1007/s42113-024-00216-6">From Empirical Problem-Solving to Theoretical Problem-Finding ...</a></li>
<li><a href="https://ieeexplore.ieee.org/document/10653701">Human-AI Collaboration in Software Engineering: Lessons ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认同文章的核心观点，但不少人对其表述方式提出异议：有人指出标题说反了，因为文章实际主张的是“AI 忽视了这些研究”而非“侵蚀了它们”；也有人认为，只要人类愿意承担识别正确问题的责任，AI 就是一个出色的伙伴。还有人用类比延伸论点，把自动化与协作的区分比作 Tesla FSD 的监督式使用与 Rivian 的方案，并特别提到那些花上最多 50 分钟探索组合方式的设计专业学生。

**标签**: `#AI`, `#problem-solving`, `#human-AI collaboration`, `#software engineering`, `#research`

---

<a id="item-7"></a>
## [Allstate 披露其系统遭到几乎不间断的 AI 驱动攻击](https://www.allstate.com/serviceupdate) ⭐️ 8.0/10

Allstate 发布服务更新公告，承认其系统遭到几乎不间断的 AI 驱动攻击，并承诺撤销滞纳金、恢复已失效的保单，并对因此次事件受影响的客户损失进行补救。这份由大型保险公司发布的公告坦诚程度罕见，在 Hacker News 上获得 499 分和 366 条评论。 这份公告表明，AI 自动化攻击已成为企业运营中的常态而非偶发事件，讨论中的从业者也表示在各规模公司都观察到同样的情况。由于 Allstate 明确承诺弥补客户的财务损失，此案还引发了一个问题：受监管行业是否应当承担与航空业类似的披露与补救义务。 Allstate 表示，即使相关中断与运营问题无关，公司也撤销了滞纳金并恢复了已失效的保单，以免客户遭受经济损失或失去保障，并承诺对进一步受影响的客户进行补救。评论者补充称，机器人据报在许多情况下已经绕过 Cloudflare 的企业级边缘防护，漏洞如今正被动态发现并利用。

hackernews · deroe · 12月16日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50921788)

**背景**: AI 赋能的网络攻击利用机器学习模型和自主智能体来自动化并加速入侵的各个阶段，包括扫描薄弱环节、串联利用漏洞，以及以机器速度对登录接口发起撞库攻击。这类攻击更难用“补丁优先”的防御方式阻挡，因为工具发现和利用新暴露面的速度往往快于组织的响应速度。大型企业通常依赖机器人缓解和 Web 应用防火墙等边缘防护，但持久且具备自适应能力的机器人会持续不断地试探这些防线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/ai-powered-cyberattacks/">Most Common AI-Powered Cyberattacks | CrowdStrike</a></li>
<li><a href="https://www.picussecurity.com/resource/blog/ai-enabled-cyber-attacks-what-they-are-and-how-to-defend-against-them">AI-Enabled Cyber Attacks: What They Are and How to Defend ...</a></li>
<li><a href="https://captcha.boxcdn.net/credential-stuffing-what-it-is-and-how-to-stop-the-attacks">Credential Stuffing : What It Is and How to Stop the Attacks</a></li>

</ul>
</details>

**社区讨论**: 讨论整体对 Allstate 比同行更透明的做法表示认可，多位从业者称所有大公司都面临同样的压力，并预测运行时 AI 防御将在几年内成为主流。一个值得注意的反驳观点认为，暴露在公网的系统一直都被机器人持续扫描，因此真正的新变化是“AI”这个标签而非现象本身；另有评论者对 AI 侵蚀开放互联网表达了更悲观的担忧。

**标签**: `#ai-security`, `#cybersecurity`, `#bot-attacks`, `#enterprise-ai`, `#incident-response`

---

<a id="item-8"></a>
## [预印本声称首个 L(1/2) 椭圆曲线离散对数算法](https://hexagonmath.org/pdf/2612.02490v1) ⭐️ 8.0/10

Hexagon Math 发布的一篇预印本提出了一个确定性经典算法，可在最坏情况下以 L_q[1/2, √12] 时间求解有限域上椭圆曲线的离散对数，声称实现了真正的 L[1/2] 亚指数复杂度，而非此前仅勉强达到亚指数的结果。 若该结果成立，这将是重大理论进展，因为椭圆曲线离散对数问题支撑着广泛部署的椭圆曲线密码学安全；不过目前天文数字般的常数意味着它尚不威胁现实密钥。 论文声称的运行时间为 exp((√12+o(1))√(ln q ln ln q))，并指出 secp256k1 因具有额外自同态而更弱，复杂度为 L[1/2, √6]，而 P-256 和 Curve25519 没有同样的削弱。该预印本尚未经过验证，常数仍属“银河级”，不过算法是确定性的，未来可能通过随机化或启发式方法加速。

rss · Lobsters · 12月16日 12:11

**背景**: 椭圆曲线离散对数问题（ECDLP）是在给定椭圆曲线上点 P 和 kP 时求出秘密标量 k，其假定困难性是 ECDSA 和 ECDH 等方案安全性的基础。L 记号描述形如 exp((c+o(1))(ln q)^a(ln ln q)^{1-a}) 的亚指数运行时间，其中 L[1/2, c] 是许多数论问题的亚指数边界。长期以来，分解和有限域离散对数已有 L[1/2] 算法，而椭圆曲线的通用经典攻击（如 Pollard rho）约需 √q 时间。secp256k1 被比特币和以太坊使用，具有可高效计算的特殊自同态，某些算法可利用这一点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hexagonmath.org/2612.02490v1">Elliptic Curve Discrete Logarithms in L [1/2] Time · Hexagon</a></li>
<li><a href="https://eprint.iacr.org/2026/3187">A Subexponential Time Algorithm for Elliptic Curve Discrete ...</a></li>
<li><a href="https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026">math/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic curves`, `#discrete logarithms`, `#algorithms`, `#security`

---

<a id="item-9"></a>
## [加拿大 C-22 法案生效，Windscribe 因监控授权条款迁出加拿大](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

加拿大的 C-22 法案（《合法访问法》）于 2026 年 12 月 16 日正式成为法律，总部位于多伦多的 VPN 服务商 Windscribe 同日宣布将在加拿大经营近 11 年后把总部迁往海外。加拿大公民自由协会警告，该法允许政府在无需司法授权的情况下，秘密强制数字服务（即时通讯应用、智能家居设备、手机和笔记本电脑）内置监控功能，并保留位置、联系人、应用使用情况等数据最长六个月。 该法开创了在无司法授权、且可秘密执行的条件下，直接向消费级技术与电信服务商施加监控义务的先例，其管辖权可能延伸至全球服务，并重塑 VPN、加密通讯应用和云服务商的合规考量。同时，此举恰逢其他司法辖区对政府监控权限的担忧升温之际，使加拿大成为检验注重隐私的公司会选择迁离而非合规的典型案例。 批评者的矛头集中于第一部分对科技公司新增的义务，以及可被秘密施加的数据保留规则；而 Windscribe 则表示，此次迁移不会改变其 VPN 服务和“无日志”政策。该法案在议会和参议院审议过程中几乎没有引起公众关注，且遭到所有反对党反对；也有评论者认为，加拿大公民自由协会的表述夸大了法案内容，称其核心其实是司法令状问题而非全面监控。

hackernews · slopinthebag · 12月16日 23:44

**背景**: C-22 法案正式名称为《合法访问法》，其前身是原本被藏在 2025 年 6 月提出的边境措施法案 C-2 末尾的一套“合法访问”机制。该法案在 2026 年 6 月 18 日凌晨结束的众议院公共安全委员会会议上完成审议，随后通过众议院并提交参议院，最终成为法律。加拿大公民自由协会与多伦多大学 Citizen Lab 联合发布分析报告，提出宪法与网络安全方面的担忧，并认为这套机制很可能在《权利与自由宪章》第 8 条关于禁止不合理搜查与扣押的保护规定下遭遇违宪挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.michaelgeist.ca/2026/05/the-lawful-access-two-headed-surveillance-monster-how-bill-c-22-went-off-the-rails/">The Lawful Access Two-Headed Surveillance Monster: How Bill ...</a></li>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>
<li><a href="https://ccla.org/category/privacy/national-security/">National Security Archives - CCLA</a></li>

</ul>
</details>

**社区讨论**: 这条约 1517 分、594 条评论的讨论串呈现出真正的争论而非一边倒的愤怒：Windscribe 创始人 yegor 遗憾法案几乎在无人关注中推进，并呼吁公众及早跟进立法进程；有评论者讨论 Windscribe、NordVPN、Surfshark、PIA 和 ProtonVPN 究竟会合规还是迁出，也有人预测法案中最严苛的条款将在宪章诉讼中受到检验。pythonRon 等评论者提出了重要反驳，他们直接阅读了法案文本，认为该法实际涉及的是令状的签发而非政府对公众的全面监控，并指责加拿大公民自由协会和 Windscribe 存在误导，呼吁民众自己读原文。

**标签**: `#privacy`, `#surveillance`, `#policy`, `#legislation`, `#canada`

---

<a id="item-10"></a>
## [PHP 预告四周期例行安全版本，将修复 CRITICAL 级漏洞](https://www.php.net/archive/2026.php) ⭐️ 7.0/10

PHP 项目发布了一则预公告，说明其下一个按四周常规周期发布的安全版本将包含一个最高严重级别（CRITICAL）的修复，并影响所有受支持的 PHP 版本。该公告属于提前预警而非具体漏洞披露，PHP 同时说明被评为 CRITICAL 的问题需要非默认配置或不常见的环境才能触发。 PHP 支撑着互联网的很大一部分，包括 Nextcloud 等自托管平台，因此一个被评为 CRITICAL 的运行时补丁会迫使管理员和下游打包方在数天内采取行动。这也凸显出每月一次的高危补丁节奏对自托管用户的压力，因为这些用户依赖 Linux 发行版和容器镜像来传递修复。 评论者澄清，这次发布与近期针对 RCE 漏洞的紧急修复并不是一回事：PHP 一直每月发布小版本补丁，真正变化的是新增的、带有“最高严重级别”措辞的提前公告。公告并未点明具体漏洞，而且 CRITICAL 评级附带了一个限定条件，即利用它需要非默认配置或不常见的环境。

hackernews · Lobsters · 12月16日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=50925121)

**背景**: PHP 是一种被广泛使用的服务端脚本语言，驱动着大量内容管理系统、论坛和自托管应用。其发布管理者大致按四周一次的节奏发布维护补丁，安全修复通常会被合并进这些计划内的版本，除非问题严重到需要触发计划外的紧急发布。由于大多数 PHP 部署运行在 Linux 发行版或容器基础镜像之上，php.net 源码包中的修复要经过发行版打包者和镜像维护者重新构建并发布自己的更新，才能真正到达最终用户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.php.net/">PHP</a></li>
<li><a href="https://eztoolset.com/the-latest-on-open-source-maintainers-in-2026/">Open Source Maintainers in 2026: Funding , AI and Security</a></li>
<li><a href="https://dev.to/ioneyrezende/php2shell-what-884000-unpatched-hosts-mean-for-the-php-runtime-you-forgot-you-were-running-he7">PHP 2Shell: what 884,000 unpatched hosts mean for... - DEV Community</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪在运维疲劳与澄清事实之间分化：一名自托管用户表示已无法承受每月一次的高危运行时补丁，正考虑弃用 Nextcloud，理由是 Ubuntu 推送缓慢以及官方 Docker 镜像的修复沟通不清晰。其他人则纠正了理解——这是例行的四周发布周期，而非近期的紧急 RCE 修复——并引用了 PHP 关于 CRITICAL 问题需要非默认或不常见环境的说明；还有评论者认为 Anthropic 等 AI 厂商应当资助 PHP 的安全工作，以免用户每个月都要打补丁。

**标签**: `#PHP`, `#security`, `#vulnerability-disclosure`, `#open-source-maintenance`, `#patch-management`

---

<a id="item-11"></a>
## [Redis 确认遭入侵：26 个客户数据库的 8.4 MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 发布安全事件披露公告，确认攻击者利用通过某个测试结果服务和 CI 工作流泄露的凭据，窃取了 26 个客户数据库合计 8.4 MB 的备份数据。该公告发布在 Redis 官方博客上，说明此次事件影响了其开发系统。 Redis 是部署极其广泛的数据基础设施供应商，其 CI 与测试工具凭据竟能触及客户备份数据，凸显出自动化流水线已成为通往生产数据的高价值攻击路径。这一事件也会促使其他基础设施厂商拿出同等程度的公开透明度，同时直接影响到那些数据库备份被泄露的客户。 被窃取的数据量为 26 个客户数据库合计仅 8.4 MB，规模之小以至于有评论者起初以为单位写错了；泄露的凭据存放在测试结果服务和 CI 工作流中，而非生产环境的密钥管理系统中。社区最关注的未解之谜是：这些凭据为何会拥有读取客户数据库备份的权限，因为按最小权限原则进行范围限定本应阻止这种情况发生。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**背景**: Redis 是一种广泛用于缓存、会话管理和队列的内存数据存储系统，其托管云服务会在供应商的基础设施上保存客户数据库的备份。CI/CD 流水线是众所周知的安全薄弱环节，因为它把自动化流程、构建元数据和部署权限集中在同一处；OWASP Top 10 CI/CD 安全风险中专门列出了“CICD-SEC-6：凭据卫生不足”，针对权限过大、长期有效或通过日志与产物泄露的密钥。现代防护手段依赖能力限定（capability scoping）与最小权限原则——这与 OAuth 作用域及范围收紧的短期 IAM 角色背后的理念一致——从而让泄露的测试凭据无法触达敏感数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.softwaresecurity.com/owasp-cicd-top-10/2022/cicd-sec-6/">CICD-SEC-6 Insufficient Credential Hygiene</a></li>
<li><a href="https://www.cloudsek.com/knowledge-base/ci-cd-credential-exposure">CI/CD Credential Exposure: What Attackers Steal From ...</a></li>
<li><a href="https://dev.to/aiexplore369zoho/llm-security-needs-capability-scoping-not-better-prompts-4j2">LLM Security Needs Capability Scoping , Not... - DEV Community</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者称赞这份披露堪称清晰与透明的典范，有人表示 HashiCorp（现属 IBM）应当引以为鉴；也有人调侃“MB”一定是打错了单位，还有人反问为什么不干脆自己托管 Redis。最核心的技术讨论则质疑：通过测试结果服务和 CI 工作流泄露的凭据，究竟是如何获得客户数据库备份的读取权限的；并有人提出了一种新的权限维度——按数据量设定配额，类似读写分离的思路，使得原本只用于抓取小部分数据的短期令牌无法下载全部历史数据。

**标签**: `#security`, `#redis`, `#data-breach`, `#incident-response`, `#access-control`

---

<a id="item-12"></a>
## [谷歌发布 Gemini Live 1 与 Gemini Live Duplex 1，主打实时全双工对话](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

谷歌发布了两款新的实时语音模型：一是已正式可用、通过 Live Interactions API 提供的语音到语音模型 Gemini Live 1；二是 Google DeepMind 首个全双工模型 Gemini Live Duplex 1，可在同一时间看、听、说。两者现已在 Google AI Studio 中开放试用，其中 Duplex 1 面向的是连续的音视频流式输入，而非传统的轮次式交互。 全双工交互（模型在说话的同时持续聆听，并能处理重叠发言、打断与插话）被普遍视为语音助手的下一个前沿方向，它不再依赖会增加延迟的“语音识别→大模型→语音合成”级联流水线。谷歌把这一类能力产品化为明确命名的模型，将对 OpenAI 的实时 API 以及专注语音的厂商形成竞争压力，也为开发实时智能体提供了基准。 Gemini Live Duplex 1 原生处理连续输入的音视频流，同时生成低延迟语音回复，具备自然的发言重叠、主动聆听提示、无缝插话与实时视觉理解能力；该模型主要针对英语优化，但支持 2000 多种音色。Gemini Live 1 则更侧重成本与规模化，提供多语言低延迟对话，支持插话、函数调用以及音频、图像和视频输入。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**背景**: 传统语音助手采用级联流水线：语音识别先把你的话转成文字，语言模型再生成回复，最后由语音合成系统朗读出来——每个环节都会增加延迟，也让打断显得笨拙。全双工模型则在说话的同时继续聆听，因此能对一声简短的“嗯”作出反应，或者在真正被打断时停下来。Gemini Live 指的是 Gemini 模型家族中面向实时交互的分支，通过 Google AI Studio 的 Live Interactions API 向开发者开放。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-1/">Gemini Live 1 - Model Card — Google DeepMind</a></li>

</ul>
</details>

**社区讨论**: 在 Hacker News 上亲自测试的网友反馈褒贬不一：有人表示对话几分钟后音频开始落后，屏幕上的文字转录比听到的声音领先两三句，体验“非常奇怪”；还有人用麦克风和扬声器（不戴耳机）让 Gemini Live 1 与自己的声音互相触发，模型虽然识别出了问题，却无法隔离自己的声音。讨论的另一条主线是对谷歌的不信任，有用户表示担心在不知情的情况下被以违反政策为由封号，因此尽量少用谷歌服务。

**标签**: `#AI`, `#Google`, `#Speech/Audio`, `#Model Releases`, `#Real-time Interaction`

---

<a id="item-13"></a>
## [Opensky：OpenAI Skydive 的开源替代品数日内问世](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

开发者 saadkamal 发布了采用 MIT 许可证的桌面代理项目 Opensky（0.8.0 版本），号称是“OpenAI Skydive 的最佳开源替代品”，在 OpenAI 的 Skydive 发布后数天内即问世。该项目支持 macOS、Windows 和 Linux，用户可通过 ChatGPT 或 Gemini Live 以语音或文本方式操控桌面，也可借助 Ollama 与 Whisper 完全离线运行，并支持 74 种语言。 Opensky 展示了开源社区能够多快地模仿并复刻一款主流闭源 AI 产品，同时它还提供了注重隐私与无障碍需求的用户所希望获得的本地推理路径。该项目在 GitHub 上迅速攀升至约 2500 星，说明市场对不绑定厂商的桌面代理需求强劲，但相关讨论也质疑这类快速构建的项目能维持多久。 据称该仓库在约两天内就积累了约 356 次提交，且来自多位贡献者，项目采用宽松的 MIT 许可证发布。批评者指出其演示视频经过加速处理——文档称任务耗时 73 秒，而视频仅 33 秒，且旁白为 AI 配音——并且宣称的毫秒级延迟仅针对语音转写环节，代理执行的各个步骤依然是串行的。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**背景**: OpenAI 于 2026 年 12 月中旬推出的 Skydive，让 ChatGPT 能够实时查看你的屏幕并操作 Mac，可接受键入或语音指令，并以低延迟将“电脑操作”与“语音交互”结合起来。实时流式语音识别在技术上颇具挑战，因为模型必须因果式地处理连续的音频片段，在听到完整句子上下文之前就预测词元。Opensky 的目标是提供类似的屏幕感知语音操控能力而不依赖专有云服务，它使用 Whisper 进行本地语音转文本，并用 Ollama 运行本地模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/saadkamal/opensky">The best open-source alternative to OpenAI Skydive - GitHub</a></li>
<li><a href="https://aiweekly.co/alerts/open-source-opensky-clone-of-openais-skydive-hits-25k-stars-days-after-launch">Open-Source Opensky Clone of OpenAI's Skydive Hits 2.5K Stars ...</a></li>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>

</ul>
</details>

**社区讨论**: 评论者对开源社区的推进速度印象深刻——有人指出约两天内有来自多位贡献者的 356 次并非琐碎的提交——从事无障碍工作的用户也赞赏其本地推理选项。但质疑同样突出：多位读者指出演示视频被加速、旁白为 AI 配音，质疑在代理步骤仍是串行的情况下毫秒级延迟的说法意义何在，并怀疑该项目在初期热度消退后是否还能保持活跃维护。

**标签**: `#open-source`, `#AI`, `#speech-recognition`, `#OpenAI`, `#realtime-multimodal`

---

<a id="item-14"></a>
## [Xorg-Server 26.1.0 发布，破坏旧版 NVIDIA 驱动 ABI 兼容性](https://lists.x.org/archives/xorg-announce/2026-December/003775.html) ⭐️ 7.0/10

Xorg-Server 26.1.0 已在 xorg-announce 邮件列表上正式宣布，这是 X11 服务器的新一个主要版本。社区成员很快指出，该版本似乎破坏了与旧版 NVIDIA 专有驱动（470xx 与 390xx 系列）的二进制兼容性，并提到 macOS 上的 XQuartz 2.8.7 和 2.9.0_beta1 已经跟进到 26.1 分支。 Xorg 仍然是许多 Linux 桌面以及 XWayland 的基础，因此一次 ABI 破坏可能让使用 Kepler 及更老 GPU 的用户无法加载驱动或启动图形会话。而这一变化恰好发生在各大发行版推动“纯 Wayland”栈的时期，受影响用户只能选择变通方案、锁定驱动版本，或转向 XLibre 分支。 由于 NVIDIA 专有 DDX 模块是针对特定服务器 ABI 编译的，版本升级会导致其加载失败；历史上常用的变通办法是在配置中启用 "IgnoreABI" 服务器标志，而 XLibre 分支则尝试自动应用这一处理。需要说明的是，此次兼容性破坏目前只是发布讨论帖中的社区观察，官方并未就此给出详细的 ABI 变更说明。

hackernews · marmight · 12月16日 19:55 · [社区讨论](https://news.ycombinator.com/item?id=50925118)

**背景**: Xorg 是 X Window System 的参考实现，这一拥有约 40 年历史的客户端/服务器显示协议长期是 Linux 及其他类 Unix 桌面的图形基础。Xorg 的硬件驱动（例如 NVIDIA 的专有驱动）以可加载模块的形式发布，并绑定特定的服务器 ABI 版本，因此驱动与服务器更新必须协调进行，ABI 变化也会导致树外驱动失效。与此同时，整个生态正在向 Wayland 迁移，X11 应用通过 XWayland 兼容层运行，一些合成器甚至完全放弃了 X11 会话支持。XLibre 是 Xorg 服务器的社区分支，定位为面向仍需 X11 和旧驱动支持用户的、维护更积极的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/X11Libre/xserver/issues/158">Fix support for proprietary Nvidia driver v57x #158 - GitHub</a></li>
<li><a href="https://github.com/X11Libre/xserver/issues/1476">25.0.0.16 breaks Nvidia 580.x driver #1476 - GitHub</a></li>
<li><a href="https://wiki.archlinux.org/title/Wayland">Wayland - ArchWiki</a></li>

</ul>
</details>

**社区讨论**: 这场有 106 条评论的讨论既包含实用提醒，也夹杂怀旧情绪：有人建议使用 Kepler 及更老硬件的用户转向 XLibre 分支，有人指出 XQuartz 也在基于 26.1 分支同步发布新版本，还有人回忆起 22 年前从 XFree86 迁移到 Xorg 的往事。另一些人则关注更大的趋势，有用户表示在 KDE Plasma 6.8 转为纯 Wayland、Plasma Login Manager 的 Wayland 版本稳定之后，终于可以从系统中彻底移除 Xorg，同时也遗憾 Steam 客户端和少数应用仍需 X11。

**标签**: `#xorg`, `#linux`, `#wayland`, `#nvidia`, `#open-source`

---

<a id="item-15"></a>
## [深度调查:iOS“系统数据”存储空间里到底装了什么](https://sebastian.io/blog/tracking-ios-storage-system-data) ⭐️ 7.0/10

一位开发者发表了一篇针对 iOS 中不透明的“系统数据”存储分类的详细技术调查,他借助“反馈”App 生成的诊断报告,并用 pymobiledevice3 从设备中提取崩溃日志,从而查明这部分空间究竟被什么占用。文章并非凭空猜测,而是完整演示了一套类似逆向工程的方法,用来逐一列出苹果从不向用户细分的缓存、日志及其他文件。 “系统数据”是一个笼统的归类,数以百万计的 iPhone 用户眼看着它膨胀到几十 GB,却既无法查看内容也无法选择性删除,有时甚至导致本来看起来还有充足空间的手机被迫卸载应用。让这部分内容变得可审计,能让用户和开发者有办法去分析和应对这个被苹果设置界面刻意留作黑箱的存储问题。 讨论中提到的一个实际障碍是,“反馈”App 虽能生成诊断归档并显示文件名与大小,却不提供分享按钮,因此只能另寻途径取回文件,例如使用 `pymobiledevice3 crash pull`。还有评论者表示文章中的另一种抓取方法对自己无效,这说明该流程在不同 iOS 版本上并不十分稳健。

hackernews · Lobsters · 12月16日 16:00 · [社区讨论](https://news.ycombinator.com/item?id=50921498)

**背景**: 在“设置 > 通用 > iPhone 储存空间”中,iOS 将占用量划分为 App、照片、媒体,以及一个名为“系统数据”的剩余类别(在 iOS 15 之前称为“其他”)。它是缓存、系统日志、诊断数据、Siri 语音、更新文件和应用临时数据的统称,通常占用 5 至 20 GB。由于苹果不提供任何明细,也不支持逐项删除,常见的建议就是清理浏览器和信息的缓存,或者作为最后手段先备份再抹掉并恢复设备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.engadget.com/2306455/what-is-iphone-storage-system-data/">What is System Data on an iPhone's storage, and ... - Engadget</a></li>
<li><a href="https://developer.apple.com/documentation/xcode/diagnosing-issues-using-crash-reports-and-device-logs">Diagnosing issues using crash reports and device logs</a></li>
<li><a href="https://blog.elcomsoft.com/2025/06/extracting-and-analyzing-apple-unified-logs/">Extracting and Analyzing Apple sysdiagnose Logs</a></li>

</ul>
</details>

**社区讨论**: 评论区的情绪以 frustration 夹杂感激为主:多人表示自己多年来一直带着 40 至 50 GB 的“系统数据”生活,尝试过抹掉并恢复设备却只短暂有效,甚至用清除 Apple Intelligence 之类的技巧来压缩它。也有人指出同样的不透明性存在于单个 App 层面——“文稿与数据”会悄悄涨到好几 GB,而设置里只有删除或卸载两个选项;此外还有人抱怨如今 App 光是安装就要占用数百 MB。

**标签**: `#iOS`, `#Apple`, `#storage`, `#reverse-engineering`, `#systems`

---

<a id="item-16"></a>
## [谷歌发布 Gemini Titanium：面向网络防御的限制访问前沿模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

谷歌发布了 Gemini Titanium，这是一个前沿网络安全模型，官方称其在网络防御方面达到最先进水平，能力覆盖漏洞发现、补丁修复、红队测试和渗透测试。该模型并非全面开放，而是通过需要审核的限制性访问渠道提供，并且是与攻击性安全公司 Wiz 合作开发的。 网络安全正成为检验前沿实验室如何“既交付又管控”危险能力的最清晰案例：它们希望防御方拥有最强的模型，同时又不让这些模型落入不可信之手。谷歌如何界定“可信客户”，将决定安全类 AI 是集中于大型企业和政府机构，还是能广泛提供给小型团队。 访问该模型需要提交申请并经过审核，发布材料将某些接近攻击性的用途列为更高风险，社区读者注意到宣传页面似乎把逆向工程看得比渗透测试更危险。有报道称 Gemini Titanium 在关键安全基准上优于 OpenAI 和 Anthropic 的竞品，但公告并未给出具体的准入标准、价格和基准分数。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**背景**: 前沿实验室如今会发布围绕“关键能力水平”构建的安全框架——即模型可能在多大程度上帮助低技能行为者发动复杂网络攻击或自主执行攻击的门槛，并在模型接近该门槛时限制部署。这催生了“可信访问”计划：通过审核的防御方在提交申请后可获得具备网络攻防能力的模型；OpenAI 也有类似的 Trusted Access for Cyber 项目。Gemini Titanium 是谷歌 DeepMind 对这一模式的跟进，把前沿模型研究与 Wiz 在真实应用中积累的实战攻击性安全测试经验结合起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz">Gemini Titanium : Frontier AI for Penetration Testing | Wiz Blog</a></li>
<li><a href="https://www.frontiermodelforum.org/technical-reports/managing-advanced-cyber-risks-in-frontier-ai-frameworks/">Managing Advanced Cyber Risks in Frontier AI Frameworks</a></li>

</ul>
</details>

**社区讨论**: 评论者总体关注但持怀疑态度：多人指出，把这类模型锁在审核门槛之后，等于把初创企业和独立开发者排除在外；也有人质疑将逆向工程视为比渗透测试更危险的风险判定，因为快速解析恶意脚本本就是防御工作的核心。一个反复出现的抱怨是，如今几乎每个主打网络安全能力的发布都需要专门申请，普通开发者不知道该怎样跟上；还有人直截了当地追问“可信客户”究竟是谁，以及情报机构和执法部门是否会成为真正的受益者。

**标签**: `#AI models`, `#cybersecurity`, `#Google Gemini`, `#AI safety policy`, `#access restrictions`

---

<a id="item-17"></a>
## [Latent.Space 专访 Dyno 联合创始人：用 AI 设计 AAV 基因治疗载体](https://latent.space/p/dyno/) ⭐️ 7.0/10

Latent.Space 发布了一期对 Dyno Therapeutics 联合创始人 Adrian Veres 与 Sam Sinai（两人曾是室友）的访谈，内容围绕该公司多年来如何用机器学习设计基因治疗递送载体展开。Sam Sinai 提出的观点——AI 模型能为生物学家做的最有价值的事就是“帮他们省下一次实验”——构成了这场对话的核心，据摘要介绍，讨论还涉及蛋白质设计、数据生成以及创业公司建设。 衣壳设计是基因治疗的核心瓶颈之一，而把机器学习的贡献定位为“减少湿实验次数”，为理解 AI 究竟如何嵌入生物学工作流提供了一个具体而务实的视角，而非通常那种生成式模型的炒作叙事。这场访谈还少见地展示了这家 AI 生物学公司如何自行生成训练数据，并围绕这一点搭建起一家创业公司。 已公开的摘录内容被截断，因此这场对话在蛋白质设计流程、数据生成策略、创业经验等方面的完整技术深度，只能从摘要中间接得知，无法直接看到。作为背景，Dyno 的 CapsidMap™ 平台结合 DNA 文库合成与下一代测序，以高通量方式测量体内基因递送性能；公司此后还发布了 Dyno-9zh、Dyno-n96 等面向中枢神经系统和肌肉递送的 AI 设计衣壳，并开放了 Dyno Psi-Phi 基础模型。

rss · Latent Space · 12月17日 02:22

**背景**: 腺相关病毒（AAV）是一种体积小、免疫原性相对较低的病毒，被广泛用作基因治疗的递送载体，而包裹在其外部的蛋白质外壳——衣壳——在很大程度上决定了遗传载荷能够到达哪些组织和细胞。由于天然衣壳的靶向性（嗜性）有限且面临预存免疫问题，业界传统上通过定向进化和大规模组合湿实验文库对其进行改造。Dyno Therapeutics 则利用 DNA 文库合成、下一代测序与机器学习来以计算方式设计新型衣壳，这一做法处在 ML 引导蛋白质设计的更广泛趋势之中，而这类方法目前仍需要实验验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dynotx.com/gene-delivery">Dyno | Gene Delivery - Dyno Therapeutics</a></li>
<li><a href="https://www.dynotx.com/news/dyno-therapeutics-launches-two-new-aav-capsids-and-ai-platform-for-rare-disease-therapeutic-development-at-the-2026-american-society-of-gene-cell-therapy-asgct-annual-meeting">Dyno Therapeutics Launches Two New AAV Capsids and AI ...</a></li>
<li><a href="https://www.nature.com/articles/s41587-024-02127-0">Machine learning for functional protein design - Nature</a></li>

</ul>
</details>

**标签**: `#AI for biology`, `#protein design`, `#gene therapy`, `#machine learning`, `#biotech startups`

---

<a id="item-18"></a>
## [Angie Jones 谈如何构建、测试与加固 AI 智能体](https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones) ⭐️ 7.0/10

在接受 The Pragmatic Engineer 播客采访时，Agentic AI Foundation 副总裁 Angie Jones 透露，Block 公司约 95% 的工程师已采用 AI 工具，但这几乎没有提升团队的交付速度。她同时分享了工程师在构建、测试和保护自有 AI 智能体方面的实用方法。 这一说法挑战了“只要几乎全员用上 AI 工具，交付自然就会变快”的假设，说明组织需要重新审视工作流程、代码评审方式和度量指标，而不只是推广工具。来自大型工程组织的这类具体数据十分罕见，同时随着团队从聊天助手转向能调用工具、自主行动的智能体，测试与安全防护方面的实用经验也变得尤为关键。 该内容属于面向实践者的播客访谈，而非技术深度解析，因此约 95% 的采用率和交付速度“几乎无变化”的结论仅为经验性观察，并未公布具体测量方法。她给出的建议强调通过工具调用检查与最终状态检查、在多次重复运行中验证智能体，并在上线前采用分阶段发布与安全审查。

rss · The Pragmatic Engineer · 12月16日 17:06

**背景**: Agentic AI Foundation（AAIF）是 Linux 基金会托管的一个开源倡议，于 2025 年 12 月 9 日宣布成立，旨在通过中立治理与共享标准推动智能体式 AI 的发展，其模式类似 Linux 基金会托管 Kubernetes、PyTorch 等项目。“Agentic AI（智能体式 AI）”指的是大模型不只是回答问题，而是能够规划多步任务、调用外部工具并与其他智能体交互的系统。由于这类智能体会自主行动，传统单元测试已不足以覆盖风险，团队越来越多地依赖针对智能体的测试方法，例如校验工具调用、在多次重复运行中检查最终状态，以及分阶段灰度上线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Agentic_AI_Foundation">Agentic AI Foundation</a></li>
<li><a href="https://aaif.io/">Agentic AI Foundation (AAIF) - Open Standards for Agentic AI</a></li>
<li><a href="https://www.ibm.com/think/topics/ai-agent-testing">AI Agent Testing | IBM</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#agentic AI`, `#developer productivity`, `#software engineering`, `#AI adoption`

---

<a id="item-19"></a>
## [新发现材料在 0°C 实现超导刷新纪录，但需承受巨大压力](https://www.economist.com/science-and-technology/2026/12/16/a-newly-discovered-material-superconducts-at-a-record-breaking-0c) ⭐️ 7.0/10

《经济学人》报道称，一种新发现的材料在 0°C（273 K）实现超导，这是迄今记录到的最高超导转变温度，超过了此前由高压下的十氢化镧（LaH10）保持的约 250 K（−23°C）的纪录。但这一成果有一个重要前提：只有在巨大压力下才能出现超导。Nature 的新闻报道显示，有三篇论文独立报告了富氢化合物在超高压条件下于 0°C 附近实现创纪录的超导温度。 室温超导是凝聚态物理延续百年的目标，因为在日常温度下能够零电阻输电的材料可能彻底改变电力传输、医学成像、磁体和电子设备。将转变温度推进到 0°C——水的冰点、普通制冷即可达到的范围——缩小了实验室极端条件与实际器件之间的差距；而且有三个研究组独立报告该结果，这使其可信度高于该领域近期屡现争议性宣称的历史所暗示的水平。 该纪录只在富氢化合物受到极端压缩时才实现，这类实验通常需要金刚石对顶砧提供远超 100 GPa（即数百万倍大气压）的压力，且样品尺寸仅为微米量级。这意味着该材料距离常压工作相去甚远，验证过程需要确认零电阻以及外加磁场对超导转变温度的抑制作用。目前这项研究尚未找到在常压和 0°C 下实现超导的途径。

rss · The Economist · 12月16日 16:25

**背景**: 超导是指材料电阻精确降为零并把磁场排出体外的状态（迈斯纳效应），1911 年首次在 4 K 的汞中被观察到。普通超导体需要低温冷却，成本高昂且限制其应用，因此寻找更高温度下的超导材料一直是长期追求的目标。自 2015 年以来，通往高超导转变温度的主要路径是富氢氢化物，如 H3S、LaH10 及相关笼状结构化合物：由于氢的轻原子振动频率高，理论预测它们可在高温下超导，但只有在被压缩到极端压力时才稳定存在。该领域还长期受到争议性甚至被撤稿的宣称困扰，因此独立复现是检验任何室温超导结果的关键一步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/d41586-026-03861-y">Superconductivity around 0 °C observed in ultra-high-pressure ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Room-temperature_superconductor">Room-temperature superconductor - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Superconductivity">Superconductivity - Wikipedia</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials science`, `#condensed matter physics`, `#high-pressure physics`, `#research`

---

<a id="item-20"></a>
## [论文提出用内核惰性重定位加速 Linux 程序加载](https://arxiv.org/abs/2612.23814) ⭐️ 7.0/10

一篇新的 arXiv 论文提出通过重新划分链接器、加载器与内核之间的工作来加速 Linux 程序启动：链接器记录每个导入符号由哪个库定义，内核借助兼容的 ELF 扩展在页面首次被访问时才应用重定位，多线程加载器则负责映射文件与解析剩余符号。在原型实现中，包括 FFmpeg、Clang 和 LibreOffice 在内的十二个程序加载速度提升了 2.7 倍至 11 倍，其中 FFmpeg 到达 main 的时间从 104 毫秒降至 20 毫秒。 进入 main 之前的启动开销是一个真实但长期被低估的成本，对于频繁启动、依赖大型共享库的短生命周期命令行工具、构建系统和容器工作负载尤为明显。由于该方案与未修改的 Linux 系统保持向后兼容且能与 ASLR 共存，如果被上游采纳，将为发行版和工具链厂商带来广泛的性能收益。 链接器会记录符号来源并以内核可应用的形式存储重定位信息，从而只为程序实际访问到的页面解析重定位——由于不再像即时重定位那样通过写时复制弄脏未被访问的页面，那些从 main 立即返回的程序退出时的私有脏内存减少了 26% 到 76%。由改造后链接器生成的文件在未修改的 Linux 内核上仍可正常加载，只是没有加速效果；与预链接（prelinking）不同，该设计与 ASLR 保持兼容。目前该投稿仅给出了基准测试数据，尚未经过同行评审验证。

rss · Lobsters · 12月16日 21:17

**背景**: 在 Linux 上，动态链接的程序由动态链接器（ld.so）负责加载，它在把控制权交给程序之前必须把所有需要的共享库映射进内存、查找每个导入符号，并应用可执行文件及其库中的全部重定位。ELF（可执行与可链接格式）是承载符号表和重定位表的标准二进制格式，而对于大型位置无关二进制文件，即时重定位可能占据 ld.so 运行时间的大部分，并把程序根本不会访问的页面弄脏。预链接（prelinking）是早期在安装时就预先算好重定位结果的尝试，但它会把固定地址写死，从而破坏地址空间随机化（ASLR），因此与 ASLR 冲突。Windows 和 macOS 已经通过页面错误处理把大量这类工作推迟到内核中完成，本文正是把这一模型移植到 Linux。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Linux-Faster-Program-Loading">Linux Program Loading 2.7x To 11x Faster With... - Phoronix</a></li>
<li><a href="https://conf.gnu-tools-cauldron.org/prg26/talk/3PPGKX/">Lazy Dynamic Linking for Linux: Deferring Relative ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dynamic_linker">Dynamic linker - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Linux`, `#dynamic linking`, `#ELF`, `#systems performance`, `#kernel`

---

<a id="item-21"></a>
## [systemd 采用 varlink 作为 Linux 原生配置 API](https://lwn.net/SubscriberLink/1107815/7c8f3ad429e15f54/) ⭐️ 7.0/10

LWN 的一篇文章分析了 systemd 正在把 varlink 协议作为 Linux 系统配置的原生、自描述 API 层来使用：systemd-hostnamed（主机名）和 systemd-logind（关机、重启、挂起）等守护进程通过 varlink 暴露功能，而不是依赖临时设计的 D-Bus 接口或各写一套的配置文件。客户端可以直接从运行中的服务发现可用接口和方法签名，无需依赖外部文档。 一套统一的、与编程语言无关的配置与自省 API，降低了编写系统配置/查询工具的门槛——只要能在 Unix socket 上收发 JSON，任何语言都能接入，无需绑定 C 库或应付 D-Bus 自省的各种怪癖。如果 varlink 成为 systemd 的首选接口，它可能改变从容器运行时到大规模机群管理等领域中 Linux 守护进程的配置、测试与自动化方式。 varlink 是一种接口描述格式与 IPC 协议的组合，传输 JSON 消息，并支持在这些消息中传递 Unix 文件描述符；systemd 还发布了自己的 varlink API 风格规范，例如输出中的枚举值使用下划线形式，而输入同时接受带连字符和下划线两种形式。varlinkctl 工具可以让用户查找 systemd 的 varlink 端点、查看其接口与函数签名并直接调用方法，但不同 systemd 版本之间存在差异。

rss · Lobsters · 12月16日 18:58

**背景**: varlink 是一种轻量的接口描述格式与协议，目标是尽可能简单地让服务同时被人和机器所访问，与更重量级的远程过程调用框架形成对比。systemd 是大多数主流 Linux 发行版使用的初始化系统与服务管理器，它已经通过一系列独立守护进程提供了主机配置（主机名、区域设置、时间、登录会话、电源管理）等大量基础设施能力。这些守护进程过去主要通过 D-Bus 驱动，D-Bus 功能强大但冗长且依赖各语言的绑定；varlink 则提供了一种更简单、面向 JSON 的替代方案，每个服务在运行时自行描述其接口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://varlink.org/">VARLINK</a></li>
<li><a href="https://systemd.io/VARLINK/">Varlink API Style</a></li>
<li><a href="https://www.cloudspress.com/how-to-inspect-and-call-systemd-varlink-apis-with-varlinkctl/">varlinkctl on Linux: Find, Inspect, and Call Varlink APIs</a></li>

</ul>
</details>

**标签**: `#systemd`, `#varlink`, `#linux`, `#configuration-management`, `#api-design`

---

<a id="item-22"></a>
## [《自然》撤稿基因编辑动物研究：作者未披露一名儿童死亡](https://www.nature.com/articles/d41586-026-04134-4) ⭐️ 7.0/10

《自然》已撤回一篇已发表的基因编辑动物研究论文，原因是作者未披露他们曾将同一实验性疗法用于中国一名女童，而该女童随后死亡。这一撤稿消息见于 2026 年 12 月 17 日在线发表的《自然》新闻文章（doi:10.1038/d41586-026-04134-4）。 这一事件凸显了转化型基因编辑研究中的透明度问题：动物数据与早期人体使用往往紧密相连，而未披露的人体给药会直接破坏已发表论文的证据基础。它也引发了关于在正式临床试验之外给患者使用未经批准的实验性疗法的监管难题，以及期刊能否在发表前发现此类未披露人体使用的疑问。 此次撤稿涉及的是一篇发表在《自然》上的动物研究，核心问题在于信息遗漏而非动物数据本身存在缺陷——作者没有提及完全相同的疗法曾被用于中国一名后来死亡的儿童。至于具体的编辑技术路径、针对的疾病、原始论文发表日期以及作者给出的遗漏理由等细节，简短摘要中并未包含，需要查阅撤稿声明本身加以核实。

rss · Nature · 12月17日 00:00

**背景**: 在学术出版中，撤稿意味着正式否定某篇论文的内容，使其结果与结论不再可信，通常原因是存在严重错误或学术不端。实验性基因疗法一般先在动物中测试，随后只有在获批的临床试验或受监管的途径（如“扩大可及”，又称“同情用药”，允许患有严重或危及生命疾病的患者尝试在研产品）下才能用于人体。期刊与监管机构都要求作者披露该疗法此前是否曾在人体中使用过，因为这类使用在伦理和科学层面都会影响对动物数据的解读。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Retraction_in_academic_publishing">Retraction (publishing) - Wikipedia</a></li>
<li><a href="https://www.fda.gov/news-events/public-health-focus/expanded-access">Expanded Access | FDA</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12898483/">From Bench to Bedside: Ethical and Clinical Best Practices ...</a></li>

</ul>
</details>

**标签**: `#gene editing`, `#research ethics`, `#scientific integrity`, `#retraction`, `#biotechnology`

---