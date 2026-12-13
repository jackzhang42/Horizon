---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 44 条内容中筛选出 10 条重要资讯。

---

1. [OpenAI 宣称证明 abc 猜想并完成 Lean 形式化](#item-1) ⭐️ 10.0/10
2. [联发科 Wi-Fi 驱动漏洞：可绕过 WPA2/WPA3 认证、恢复 SAE 密钥](#item-2) ⭐️ 9.0/10
3. [Casey Handmer 用 GPU 流水线在阿尔茨海默病论文中发现重复图像](#item-3) ⭐️ 8.0/10
4. [Raschka 梳理欧洲在开放权重大模型发展脉络中的角色](#item-4) ⭐️ 8.0/10
5. [麻省理工扩展黎曼猜想页面引发 HN 关于 AI 数学证明的激辩](#item-5) ⭐️ 7.0/10
6. [Safe C 项目为 C 和 C++ 带来编译期内存安全检查](#item-6) ⭐️ 7.0/10
7. [电磁故障注入攻击成功提取博世智能家居设备固件](#item-7) ⭐️ 7.0/10
8. [Simon Willison 发布 datasette-auth-atproto，支持用 Bluesky 账号登录 Datasette](#item-8) ⭐️ 7.0/10
9. [Bcachefs v1.40.0 完成从 C 到 Rust 的全面转换](#item-9) ⭐️ 7.0/10
10. [密码学博客呼吁读者共同抵制《STOP CSAM 法案》](#item-10) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 宣称证明 abc 猜想并完成 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 于 2026 年 12 月 11 日发布预印本，声称证明了 abc 猜想并提供了 Lean 形式化证明，同一批成果还包括扩展黎曼猜想（ERH）的证明。此次发布紧随 Levent Alpöge 在 12 月 7 日预告的、借助 Claude 得到的若干相关问题结果之后。 若该证明成立，将解决数论中最核心的未解问题之一，并立即推出大量丢番图方程与算术结论，同时成为 AI 辅助数学发现的里程碑。三周内出现两个与黎曼猜想相关的证明，也会加剧各实验室在 AI 数学领域的证明竞赛。 据社区统计，完整 Lean 证明（不含 mathlib）约 10 万行，其中 abc 部分约 2.7 万行、超越性部分约 7 万行；同批成果还包含 ERH 与 Schanuel 猜想。需要强调，这仍是尚未经同行评审的预印本声明，形式化代码也需独立检查。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Joseph Oesterlé 与 David Masser 于 1985 年提出：对互素的整数 a + b = c，abc 的不同素因子乘积不能比 c 小太多，精确地说对任意 ε>0 有 max(|a|,|b|,|c|) ≤ C_ε · rad(abc)^{1+ε}。它被视为数论中最重要的未解问题之一，因为若成立可推出许多著名猜想与定理。Lean 是带依赖类型论的证明助手和函数式编程语言，其内核可机械地逐步检查形式化证明。扩展黎曼猜想则断言，对每个数域 K，其戴德金 zeta 函数 ζ_K 的所有非平凡零点实部都为 1/2。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://lean-lang.org/">Lean Programming Language</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论（约 597 分、560 条评论）参与度很高：评论者惊叹三周内出现两个不同的黎曼猜想相关证明，质疑 Levent Alpöge 为何预告结果却不发布，并指出 Lean 证明约 10 万行、同批还包含 ERH 与 Schanuel 猜想。整体情绪既兴奋于 AI 驱动的数学发现，也对相互竞争的主张和形式化细节保持审视。

**标签**: `#number-theory`, `#abc-conjecture`, `#Lean`, `#formal-verification`, `#AI-for-mathematics`

---

<a id="item-2"></a>
## [联发科 Wi-Fi 驱动漏洞：可绕过 WPA2/WPA3 认证、恢复 SAE 密钥](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

oss-security 邮件列表披露了 MediaTek mt_wifi 接入点驱动中的多个漏洞，包括 WPA2/WPA3 认证绕过、从空中恢复 WPA3 SAE 密钥以及预认证拒绝服务。攻击者无需 Wi-Fi 密码即可加入网络、注入明文帧，并可通过复用此前登录过的 WPA3 客户端 MAC 地址来重放陈旧的 SAE 登录状态。 MediaTek 的 SoC 被大量消费级路由器、接入点和 OpenWrt 设备采用，因此这些预认证漏洞可能影响非常庞大的设备存量。由于该绕过在 WPS 关闭时仍然有效，且 SAE 密钥恢复直接针对 WPA3 本身，关闭 WPS 或启用 WPA3 等常见加固建议并不能缓解该问题。 该认证绕过利用了 WPS 已禁用网络中的 WPS 厂商元素，而 SAE 密钥恢复攻击直接针对 WPA3 本身，并不需要降级到旧协议。据报道，存在漏洞的认证、WPA2/WPA3 握手、WPS 和密钥生成逻辑运行在内核驱动中，作者还发布了名为 SAEnguine 的详细分析。

hackernews · Lobsters · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2 和 WPA3 是主要的 Wi-Fi 安全协议；WPA3 的 SAE 握手旨在抵御离线字典攻击，而 WPS 是一项便利功能，历史上多次出现绕过漏洞。MediaTek 的 mt_wifi 驱动是许多路由器和 OpenWrt 构建中使用的厂商接入点驱动，负责处理 Wi-Fi 认证与加密。预认证漏洞可在设备证明身份之前被利用，因此处于无线电范围内的攻击者无需任何凭据即可触发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi-Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://sesamedisk.com/mediatek-mt-wifi-wpa3-bypass/">MediaTek Router Bug: Wi-Fi Access Without a Password - Sesame Disk</a></li>

</ul>
</details>

**社区讨论**: 评论者对影响范围表示震惊，指出 MediaTek 几乎是路由器和接入点的标准供应商，并且被 OpenWrt 大量使用。有人用多年前一个在 WPS“关闭”时仍可利用的 WPS 绕过漏洞，以及一个据称未获得 CVE 编号的类似 Broadcom Wi-Fi 协议栈漏洞来作对比；还有人询问 UniFi、TP-Link Omada、Firewalla 和 MikroTik 等准专业设备是否受影响。

**标签**: `#security`, `#wifi`, `#vulnerability`, `#mediatek`, `#networking`

---

<a id="item-3"></a>
## [Casey Handmer 用 GPU 流水线在阿尔茨海默病论文中发现重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 搭建了一套自制的 GPU 加速图像匹配流水线，把某位研究者已发表论文中的每一个图像区域与其他所有区域逐一比对，并能容忍裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换。他把该工具用于阿尔茨海默病文献，报告在多位知名研究者的论文中发现了几十处重复使用的图表，每完成一次全量扫描的成本不到 100 美元，只需单块 GPU 运行几天。 这项工作表明，对科学文献进行系统性的图像取证筛查如今已便宜到一个人就能完成，这直接让人质疑出版商和期刊为何不在每篇投稿时运行同类检查。由于阿尔茨海默病淀粉样蛋白研究此前已多次被图像操纵丑闻冲击，自动化重复检测可能会影响外界对该领域已发表成果的信任程度。 该流水线的匹配刻意容忍各种变换，因此能捕捉那些经过裁剪、缩放、旋转、镜像、重新着色或对比度反转、而非原样复制的重复像素。被标记的比例约为所检查文献的 0.1%，Handmer 和评论者都认为这一数字只是下限而非真实发生率；同时实际障碍依然存在——被撤稿的论文往往丢失了图表文件，许多 NIH 作者手稿则从未包含图表文件。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 重复使用或复制的图表分区是生物医学论文中有问题图像最常见的特征之一，它可能源于图表拼接时的无心之失或文件标注错误，也可能来自蓄意伪造；一系列备受关注的丑闻使图像取证成为一个被认可的研究方向，Elisabeth Bik 等人是该领域的代表人物。近重复检测通常依赖感知哈希或 SIFT 之类的局部特征匹配，后者通过比对图像小块，能够在缩放和重新着色后依然识别出相似内容。GPU 让大规模成对比较变得可行，这一技术已被用于病理图像交叉比对等领域。阿尔茨海默病的淀粉样蛋白研究尤其受到不端行为调查的冲击，最臭名昭著的是 2006 年《自然》关于 Aβ*56 的论文被撤稿。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://link.springer.com/article/10.1007/s11760-024-03490-w">A fast and efficient large-scale near duplicate image ...</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0306457325000287">Effective near-duplicate image detection using perceptual ...</a></li>

</ul>
</details>

**社区讨论**: 一位领域内研究者（pcrh）认同 0.1% 属于低估——并非所有造假都涉及图像重复，而且只检查了知名研究者——但他认为问题并未到灾难性程度，并补充说淀粉样蛋白相关实验最容易与造假联系在一起并不令人意外。有评论者建议把该方法扩展到全文献的两两图像比对，也有人指出撤稿论文和 NIH 手稿常常缺少图表文件；还有读者批评 Handmer 依赖 AI 生成的文风，让这篇本有价值的文章读起来很费劲。

**标签**: `#scientific-integrity`, `#image-forensics`, `#research-fraud`, `#computer-vision`, `#alzheimers-research`

---

<a id="item-4"></a>
## [Raschka 梳理欧洲在开放权重大模型发展脉络中的角色](https://sebastianraschka.com/blog/2026/open-weight-llms-mistral-llama-qwen.html) ⭐️ 8.0/10

Sebastian Raschka 发表了一篇技术博客，梳理了以 RMSNorm 和 DeltaNet 为代表的欧洲研究成果如何进入 Mistral 7B、LLaMA 和 Qwen3-Next 等主流开放权重模型的技术谱系。文章还指出，Mistral 7B 本身就是美国与中国研究思想的融合产物，而非纯粹的欧洲原创。 这篇分析把开放权重大模型的发展重新定义为一种真正跨地域的协作，其中欧洲的贡献被嵌入到通常被归功于美国或中国实验室的模型中。对于希望判断开放权重生态中影响力与竞争优势究竟位于何处的研究者和政策制定者来说，这一视角很有价值。 RMSNorm 用简单的均方根缩放取代了 LayerNorm 的均值中心化，在保留方向信息的同时降低了计算开销，这正是它被 LLaMA 系列架构采用的原因。该文属于解释性的技术分析，而非新模型发布或基准测试结果，因此其价值在于谱系梳理，而非提供新的实验证据。

rss · Sebastian Raschka · 12月13日 15:48

**背景**: 开放权重大模型是指训练好的参数可公开下载、允许他人运行、微调或在其基础上继续开发的模型，Mistral 7B、Meta 的 LLaMA 系列和阿里巴巴的 Qwen 系列都是典型代表。LayerNorm、RMSNorm 这类归一化层位于每个 Transformer 模块内部，用于稳定并加速训练；RMSNorm 是其中一种简化变体，在 LLaMA 采用后被广泛沿用。DeltaNet 属于较新的线性注意力机制家族，目标是降低长上下文推理的成本，近期如 Qwen3-Next 等模型已采用融入该机制的混合架构。Raschka 的文章把这些基础构件追溯回最初提出它们的欧洲研究者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RMSNorm">RMSNorm</a></li>
<li><a href="https://grokipedia.com/page/RMSNorm">RMSNorm</a></li>
<li><a href="https://www.emergentmind.com/topics/root-mean-square-layer-normalization-rmsnorm">RMSNorm : Efficient Neural Normalization</a></li>

</ul>
</details>

**标签**: `#open-weight LLMs`, `#Mistral`, `#LLaMA`, `#Qwen`, `#AI research`

---

<a id="item-5"></a>
## [麻省理工扩展黎曼猜想页面引发 HN 关于 AI 数学证明的激辩](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

麻省理工学院（MIT）托管的一个关于扩展黎曼猜想（ERH）的参考页面（math.mit.edu/~drew/erh/）登上 Hacker News 首页，获得 441 分和 251 条评论。讨论很快超出数论本身，转向 AI 生成的证明、“氛围数学”（vibe-mathing）以及经 Lean 形式化验证的结果等话题。 这场讨论表明，AI 系统宣称证明长期未解定理，正迫使数学家思考机器生成的证明是否还保留了传统证明的教学价值与概念洞察。讨论同时放大了对共享形式化数学基础设施（如 Lean 的 mathlib）的呼声，这可能改变整个领域发布与检验成果的方式。 扩展黎曼猜想将黎曼假设推广到数域的戴德金 zeta 函数，断言每个非平凡零点的实部都等于 1/2，即位于临界线上。评论者还指出，他们看到的 AI 证明摘要中包含多个 “sorry” 占位符——这是 Lean 中表示承认存在未填补缺口的标记，意味着证明实际上并未完成。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**背景**: 黎曼猜想是数学中最著名的未解难题之一，它猜测黎曼 zeta 函数的所有非平凡零点实部都为 1/2。扩展黎曼猜想则通过戴德金 zeta 函数，把这一猜想从整数推广到一般的数域。Lean 等形式化验证工具及其社区数学库 mathlib 让数学家可以用代码书写证明，由内核机械地检查每一步，而 AI 系统正越来越多地被用于协助生成这类证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://cacm.acm.org/research/formally-verified-mathematics/">Formally Verified Mathematics – Communications of the ACM</a></li>
<li><a href="https://chierhu.medium.com/lean-for-science-how-formal-proofs-can-change-mathematics-ai-and-scientific-computing-cc383c9ce020">Lean for Science: How Formal Proofs Can Change Mathematics , AI...</a></li>

</ul>
</details>

**社区讨论**: 评论者整体参与度高但观点分化：有人把 AI 写证明比作“氛围编程”，预测它未来会变得更精炼、更易读；也有人质疑，机器给出长期未证定理的证明，是否还具备人类证明所带来的层层理解。还有人呼吁建立像 mathlib 这样的共享基础而非各自为战，提到某播客中介绍的系统化 Lean 验证流程，并把“sorry”占位符视为证明不完整的警示信号。

**标签**: `#mathematics`, `#riemann-hypothesis`, `#number-theory`, `#ai-theorem-proving`, `#formal-verification`

---

<a id="item-6"></a>
## [Safe C 项目为 C 和 C++ 带来编译期内存安全检查](https://safe-c-project.github.io/) ⭐️ 7.0/10

Safe C 项目发布了 Safe C 与 Safe C++，这是名为 safecc 和 safec++ 的两款编译期静态检查器，能够在不引入垃圾回收器的情况下提供达到 Rust 级别强度的内存安全保证。该方法要求开发者对 C 代码进行标注，或在受限的 C++ 子集内编写代码，同时仍允许经过检查的新代码与未经检查的遗留代码互操作。 数十亿行 C 和 C++ 代码支撑着操作系统、浏览器和嵌入式软件，而内存安全漏洞始终是最常被利用的漏洞类别之一。一个能够渐进式采用的检查器——无需完全用 Rust 重写，也无需维护第二套工具链——将使大型组织加固既有代码库变得切实可行得多。 据评论者分析，该设计将所有可变长度数据放入 std::vector，内置数组仅允许在编译期已知长度的情况下使用，并将 view（C++ 中相当于切片）建模为借用，借助 C++23 的特性来表达大部分类 Rust 语义。但从现有材料看不出借用究竟是如何被验证的，而且项目自身的表述也暗示现有代码需要大量升级——尽管这种升级可能是可自动化的。

hackernews · rurban · 12月13日 05:21 · [社区讨论](https://news.ycombinator.com/item?id=50873078)

**背景**: 内存安全指的是指针始终指向有效、大小正确且已分配的内存；缓冲区溢出和悬垂指针等违规行为是大量严重安全漏洞的根源。Rust 通过编译期的借用检查实现强保证，验证引用始终有效、可变访问与只读访问不会冲突，且任何引用都不会比它所指向的数据存活更久。C 和 C++ 语言本身并不提供此类保证，因此像本项目这样的工作试图把等效的静态分析附加到既有编译器和代码之上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Memory_safety">Memory safety - Wikipedia</a></li>
<li><a href="https://nhimg.org/glossary/borrow-checking/">What Is Borrow Checking ? Definition & Examples</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者参与度高但态度审慎，指出已有许多类似尝试，而本项目建立在 Fil-C 以及 GCC 长期提供的 access 属性（用于参数边界检查）等既有工作之上。不少人赞赏其务实的做法——可以将不安全的遗留代码与受检查的新代码混合使用，并认为维护 C++/Rust 绑定和两套工具链对多数项目来说根本不可行。也有人质疑借用检查究竟如何实现，并提醒旧代码将面临繁重的迁移工作。

**标签**: `#memory-safety`, `#c++`, `#c`, `#static-analysis`, `#compilers`

---

<a id="item-7"></a>
## [电磁故障注入攻击成功提取博世智能家居设备固件](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 7.0/10

研究者 vegantransistor（veganmosfet）在 GitHub 上发布的一篇逆向工程文章展示了如何利用电磁故障注入（EMFI）攻击博世智能家居设备中的 EFM32 微控制器，从而重新打开被锁定的调试接口并导出固件。作者还附上了一篇将此手法用于西门子设备的后续文章链接。 这篇文章表明，相对低成本的物理攻击就能突破厂商用来保护固件机密的调试锁定机制，这对任何评估消费级物联网硬件真实安全水平的人都具有重要意义。它同时也为“维修权”提供了论据：如果固件可以被提取和理解，设备就更易于维修，也更不容易变成电子垃圾。 EMFI 是一种非侵入式技术，通过在芯片附近施加高强度磁场脉冲来诱发局部瞬态故障，在不与目标信号线发生任何电气接触的情况下短暂扰乱其执行流程。在本例中，该毛刺被用来绕过 EFM32 微控制器的读出保护，使调试端口重新可用；不过这种方法需要精确的时序控制、高压脉冲电路以及精确对准芯片的线圈。

hackernews · flotwig · 12月13日 04:34 · [社区讨论](https://news.ycombinator.com/item?id=50872883)

**背景**: 许多微控制器都带有调试接口（如 SWD/JTAG），厂商在出货前会将其禁用或加密码保护，以防攻击者直接接上探针读出固件。故障注入攻击会在恰当时机故意破坏某条指令或某次内存读取，使芯片跳过保护检查或读错数值，从而解锁调试接口。EMFI 是这一思路的磁学版本，因为无需对电路板做物理改动而颇受欢迎——相比之下，电压毛刺攻击往往需要切断走线或提供被操纵的核心电压。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://veganmosfet.github.io/2023/12/02/BoschSmartHome_Part2.html">Bosch Smart Home Part 2: Extracting the Firmware of a Smart Home...</a></li>
<li><a href="https://github.com/fgsect/EM-Fault-It-Yourself">GitHub - fgsect/EM- Fault -It- Yourself : EM- Fault It Yourself : Building...</a></li>
<li><a href="https://circuitcellar.com/research-design-hub/electromagnetic-fault-injection/">Electromagnetic Fault Injection - Circuit Cellar</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者反应热烈：原作者现身分享相关工作，其他人则希望设备本身可维修，而不必诉诸此类攻击手段，还有几位讨论了廉价的 DIY EMFI 装置（PicoEMP、ChipWhisperer 价格过高，以及自制的简易高压线圈）。一个反复出现的反驳观点是，有些设备会物理性地烧断或切断调试接口，因而可能对这类攻击免疫。

**标签**: `#hardware-security`, `#fault-injection`, `#firmware-extraction`, `#reverse-engineering`, `#right-to-repair`

---

<a id="item-8"></a>
## [Simon Willison 发布 datasette-auth-atproto，支持用 Bluesky 账号登录 Datasette](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison 发布了 datasette-auth-atproto 0.1，这是一个新的 Datasette 插件，为任意 AT Protocol 身份增加了“使用 Bluesky 登录”选项；同时作为其 Advent 系列第 12 天的内容，他还配了一期讲解 Datasette 权限体系的视频。用户在 /-/atproto 页面输入类似 alice.bsky.social 的 handle 或 DID 即可登录，无需事先配置任何 OAuth 提供方。 与 datasette-auth-github 等早期插件不同，这个插件安装后即可直接使用，因为它不需要在第三方服务注册 OAuth 应用，大幅降低了为 Datasette 实例加上身份验证的门槛。它还展示了去中心化身份的一种实用方式：任何 AT Protocol 账号都能作为登录凭证，这对需要用 Datasette 发布私有或受权限控制数据的用户尤其有价值。 该插件支持 Datasette 0.65.x 以及 Datasette 1.0a48 及以上版本，需与 Datasette 安装在同一环境中。登录流程通过解析 DID/handle 完成，而不是依赖预先注册的 OAuth 客户端，因此身份声明的可信度取决于 AT Protocol 的登录流程本身，而非某个服务专属的密钥。

rss · Simon Willison · 12月12日 23:54

**背景**: Datasette 是 Simon Willison 开发的开源数据探索与发布工具，内置了一套较为完整的认证与权限系统，并允许插件进行扩展。AT Protocol（ATproto）是 Bluesky 背后开放的联邦式社交网络协议，每个账号都拥有 handle 和一个持久化的去中心化标识符（DID）。datasette-auth-atproto 让 Datasette 实例可以直接接受这些 AT Protocol 身份作为登录凭证，其特别之处在于传统登录插件通常需要先在 GitHub 之类的提供方注册 OAuth 应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-auth-atproto">GitHub - datasette/datasette-auth-atproto: Sign into ...</a></li>
<li><a href="https://pypi.org/project/datasette-auth-atproto/">datasette-auth-atproto · PyPI</a></li>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Bluesky`, `#AT Protocol`, `#authentication`, `#permissions`

---

<a id="item-9"></a>
## [Bcachefs v1.40.0 完成从 C 到 Rust 的全面转换](https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089) ⭐️ 7.0/10

由 Kent Overstreet 主导的 bcachefs 项目发布了题为“And now we are Rust”的公告，宣布 1.40.0 版本完成整个文件系统——包括用户态工具与内核模块——从 C 到 Rust 的迁移。Phoronix 称该文件系统如今已是“100% Rust”，v1.40.0 标签于 12 月 12 日创建。 这使 bcachefs 成为首批完全用 Rust 编写的、面向生产环境的 Linux 文件系统之一，也为自 2020 年起在内核中推进的 Rust for Linux 工作提供了有力背书。如果后续表现稳定，这次转换可能成为其他考虑转向内存安全语言的内核子系统的参考范本。 迁移的用户态部分实际上早于内核部分完成——bcachefs 1.38.6 就已提供基于 Rust 的用户态实现，而内核内代码当时仍是 C。项目将这次重写定位为提升可移植性以及未来形式化验证的基础；不过这是对一个尚年轻的文件系统进行的大规模重写，真正的考验在于稳定性与代码审查的严格程度。

rss · Lobsters · 12月13日 08:37

**背景**: bcachefs 是由 Kent Overstreet 主导的 Linux 写时复制（COW）文件系统，提供 Btrfs 和 ZFS 常见的特性，如快照、原生压缩、基于 ChaCha20/Poly1305 的加密、校验和以及多设备 RAID 配置。Rust for Linux 是 2020 年启动的项目，旨在让内存安全的 Rust 语言能够与 C 一起用于 Linux 内核；Rust 支持已被合入主线内核，并逐步被驱动和子系统采纳。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Bcachefs-100p-Rust">Bcachefs Now "100% Rust" With Conversion Complete From C</a></li>
<li><a href="https://linuxiac.com/bcachefs-is-now-an-entirely-rust-based-filesystem/">Bcachefs Is Now an Entirely Rust-Based Filesystem - Linuxiac</a></li>
<li><a href="https://en.wikipedia.org/wiki/Bcachefs">Bcachefs - Wikipedia</a></li>

</ul>
</details>

**标签**: `#bcachefs`, `#Rust`, `#filesystems`, `#Linux`, `#open source`

---

<a id="item-10"></a>
## [密码学博客呼吁读者共同抵制《STOP CSAM 法案》](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/) ⭐️ 7.0/10

密码学工程博客于 2026 年 12 月 11 日发表文章，呼吁读者反对《STOP CSAM 法案》，指出该法案几乎没有获得主流关注，且这项源自参议院的提案如今即将在众议院表决。作者呼吁读者在法案推进之前致信本州参议员和众议员表达反对意见。 批评者认为该法案可能使端到端加密服务的运营者面临刑事或民事责任，这将影响所有依赖安全通信的用户；而此前试图将其附加到《国防授权法案》（NDAA）等必须通过的立法上的做法，也说明加密政策之争可能在不引人注意的情况下推进。由于该法案在公众关注度极低的情况下推进，文章作者认为技术界基于事实的反对声音是当前最主要的制约力量。 《STOP CSAM 法案》由参议员德宾（Durbin）和霍利（Hawley）于 2023 年 5 月提出，并提交参议院司法委员会审议；包括 EFF、EPIC、美国公民自由联盟（ACLU）、互联网协会、NetChoice 和进步商会等反对者认为，该法案宽泛的措辞可能意味着仅仅提供加密应用就会招致诉讼或指控，从而实际上迫使服务商去扫描一切内容。这种激励结构使得那些无法读取用户消息的服务反而成为成本最低、最容易被告上法庭的目标。

rss · Lobsters · 12月13日 05:20

**背景**: CSAM 是“儿童性虐待材料”的英文缩写，打击此类内容在网络上的传播几乎没有人会反对。争议在于手段：端到端加密意味着服务提供商实际上无法看到消息内容，因此任何要求在加密消息中检测 CSAM 的强制规定，要么需要为所有人破坏加密，要么需要在内容加密之前于用户自己的设备上扫描——即所谓的“客户端扫描”，安全研究者警告这会形成一种通用的监控能力。《STOP CSAM 法案》正是近年来围绕“加密与儿童安全”这一权衡展开博弈的多个立法载体之一，且常常被作为附加条款塞进更大的法案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/STOP_CSAM_Act">STOP CSAM Act - Wikipedia</a></li>
<li><a href="https://supporters.eff.org/civicrm/mailing/view?reset=1&id=11872">Tell Congress: Don’t Scan Us, and Don't Outlaw Encryption. Stop the...</a></li>
<li><a href="https://epic.org/documents/epic-statement-on-the-stop-csam-act/">EPIC Statement on the STOP CSAM Act – EPIC – Electronic Privacy...</a></li>

</ul>
</details>

**标签**: `#encryption`, `#privacy`, `#policy`, `#CSAM`, `#legislation`

---