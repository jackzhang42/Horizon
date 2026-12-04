---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 97 条内容中筛选出 13 条重要资讯。

---

1. [Qwen 发布 Qwen4-35B-A3B：1M 原生上下文的开源权重 MoE 模型](#item-1) ⭐️ 8.0/10
2. [未经修改的 748B DeepSeek-v4.1-Flash 在单张 RTX 4090 上运行](#item-2) ⭐️ 8.0/10
3. [Sebastian Raschka 解析开放权重模型落后前沿闭源模型多少](#item-3) ⭐️ 8.0/10
4. [Superlogical 正式向所有用户开放 Rex 终端](#item-4) ⭐️ 8.0/10
5. [Tailscale v1.106 引入后量子密钥交换，保护隧道流量](#item-5) ⭐️ 8.0/10
6. [Cloudflare 承诺在 2027 年实现全网后量子化](#item-6) ⭐️ 8.0/10
7. [MiniMax-M4 发布：开源多模态 MoE 模型宣称在华为芯片上实现 3 倍服务效率](#item-7) ⭐️ 8.0/10
8. [OpenEuroLLM 发布 Prelude 9B：一款完全开放的欧洲基础模型](#item-8) ⭐️ 8.0/10
9. [NixOS 26.11 发布，引发关于回滚安全性与软件包剧变的讨论](#item-9) ⭐️ 8.0/10
10. [前 Deno 核心成员发文批评项目衰落](#item-10) ⭐️ 8.0/10
11. [工程师离开大厂，用 AI 编程智能体独自打造物理引擎](#item-11) ⭐️ 7.0/10
12. [棋手可通过落子时间被指纹识别](#item-12) ⭐️ 7.0/10
13. [研究者险些复原 eMudhra 的 d=4 弱 RSA 私钥](#item-13) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Qwen 发布 Qwen4-35B-A3B：1M 原生上下文的开源权重 MoE 模型](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 在 Hugging Face 上发布了 Qwen4-35B-A3B，这是一个开放权重的混合专家（MoE）模型，总参数 35B、每个 token 大约激活 3B，并具备 100 万 token 的原生上下文窗口。该版本还引入了基于线性注意力的多 token 预测（MTP）组件，Unsloth 几乎同步放出了量化后的 GGUF 权重。 一个具备 1M 上下文、且规模有望在高端消费级设备或小型服务器上运行的开放权重模型，为自建部署者和小型团队提供了替代纯 API 长上下文模型的选项。再加上量化权重几乎同步到位，它能直接接入此前围绕 Qwen3.8-27B 形成的本地推理与微调生态。 Unsloth 已发布 GGUF 量化版本，并附带各量化档位的质量分析图表，方便用户挑选合适体积；在 Artificial Analysis 的 Intelligence Index v5.0.2 上，该模型得分 25，落后于 Mistral Large 4 的 26 分和 Qwen3.8-Flash-Next 的 28 分。每个 token 仅约 3B 的激活参数让推理成本远低于其 35B 的总规模，但基准差距说明它是强力的本地生产力工具，而非前沿水平的竞争者。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**背景**: 混合专家（MoE）架构把模型拆成许多专精子网络，每个 token 只路由到其中少数几个，因此总参数量可以很大而单 token 计算量保持较小——“35B-A3B”即表示总参数 35B、激活参数约 3B。原生 1M token 上下文意味着模型在训练阶段就针对超长输入设计，而非事后扩展上限，这对整库代码或长文档任务很关键。量化（GGUF、INT8/INT4）通过压缩权重让大模型能装进消费级 GPU 或 CPU，但会带来一定质量损失，因此各量化档位的质量对比格外受关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://www.sevydevy.com/learn/llm-quantization-explained">LLM Quantization Explained : INT8, INT4 and Quality Loss | SevyDevy</a></li>
<li><a href="https://blog.bervice.com/what-does-a-200k-context-window-mean-and-why-do-large-language-models-have-limits/">What Does a 200K Context Window Mean and Why Do Large ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对 1M 原生上下文与线性注意力 MTP 的组合表示兴奋，并迅速分享了 Unsloth 的 GGUF 权重、量化分析以及 Artificial Analysis 的基准页面。一些实践者认为它适合作为家庭实验室与自动化场景的主力模型——擅长管理服务器和家居自动化，但在严肃编程与架构判断上仍弱于商业模型；也有人预测它会像 Qwen3.8-27B 那样催生微调生态，并期待更大规模的 Qwen4 版本。

**标签**: `#LLM`, `#Qwen`, `#open-weights`, `#MoE`, `#quantization`

---

<a id="item-2"></a>
## [未经修改的 748B DeepSeek-v4.1-Flash 在单张 RTX 4090 上运行](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 8.0/10

Axel Labs 发布的一篇研究文章展示了如何在单张消费级 RTX 4090 上运行完整、未经修改的 748B 参数 DeepSeek-v4.1-Flash 模型，方法是将主机内存卸载（offloading）推到极限，据称依赖约 500GB 系统内存。该演示表明，无需任何量化或模型改造，仅用一块 GPU 加大容量 DDR 内存即可服务一个前沿规模的模型。 它拓展了“消费级硬件”推理的边界，说明模型规模的瓶颈正越来越多地取决于内存容量与带宽，而非 GPU 数量。这对无力承担多卡节点、却希望试验超大开源权重模型的小型团队和研究者意义重大。 最容易被忽略的是成本：该方案需要约 500GB 内存，有评论估算这部分内存价格约 2 万美元，因此单张 RTX 4090 反而是整套配置中最便宜的部件。由于权重需通过 PCIe 从系统内存流式加载，这一方法是用吞吐和延迟换取容量，因此更像是可行性验证而非高性能服务配置。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**背景**: DeepSeek-v4.1-Flash 是 DeepSeek 全新架构家族中体量最小的模型，具备原生视觉理解能力，定位为更快推理与更低成本；其 Hugging Face 页面将其描述为 763B 参数的图文转文本模型。此类模型远超 RTX 4090 的 24GB 显存，因此卸载技术会把大部分权重留在 CPU 内存中，并在每次前向计算时按需将层传输到 GPU。卸载是一个已有大量研究的领域，PowerInfer、HeadInfer 等工作都在优化哪些参数或 KV 缓存应放在 GPU、哪些应放在主机内存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.deepseek.com/en/news/deepseek-v4-1-flash/">DeepSeek | Introducing DeepSeek-V4.1-Flash: smarter, faster ...</a></li>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek-ai/DeepSeek-V4.1-Flash · Hugging Face</a></li>
<li><a href="https://arxiv.org/html/2312.12456v2">PowerInfer: Fast Large Language Model Serving with a Consumer ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对这种系统工程成就表示赞叹，但质疑其实用性：有人点出“约 2 万美元内存”这一隐藏前提，也有人认为认真优化 NVMe 卸载才是更现实的方向。其他人分享了自己的配置——32 核 Epyc、512GB DDR4 加四块 GPU，通过 Project Maya 运行量化版本，解码速度约 40 token/s；另有一个 Maya 的 PR 据称在 7900XTX 搭配淘汰的 Tesla T10 上达到相近解码速度——并表示很想直接试用这套推理引擎。

**标签**: `#LLM inference`, `#model offloading`, `#consumer GPU`, `#DeepSeek`, `#systems optimization`

---

<a id="item-3"></a>
## [Sebastian Raschka 解析开放权重模型落后前沿闭源模型多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表了一篇题为《How far behind are open-weight models?》的博客分析，把公开可下载权重的模型与前沿闭源模型进行对比，该文在 Hacker News 上引发约 570 分、459 条评论的热议。讨论很快超出了文章给出的时间差数字本身，转向应该如何衡量这一差距以及创新究竟朝哪个方向流动。 开放权重与闭源模型之间的差距大小，直接决定团队能否现实地自行部署能力足够的模型，而不必按 token 付费调用 API，这关系到成本结构、数据隐私以及主权 AI 或本地化部署的可行性。它同时也会影响政策叙事，即究竟哪些实验室在真正推动前沿、哪些只是在跟随。 该对比主要建立在基准测试分数图表之上，评论者认为这类图表可能低估能力的非线性跃升，也很难说明一个稍旧的模型在配套护栏下是否已足以胜任特定任务。讨论还指出，从闭源模型输出中蒸馏是缩小差距的重要手段；此外评论中提到的若干模型名称似乎有误，因此那些以月为单位的具体估计值应谨慎看待。

hackernews · Sebastian Raschka · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开放权重模型是指公开训练好的神经网络参数，使任何人都能下载、微调并在自有硬件上运行，例如 Llama、Qwen、DeepSeek、Gemma 和 Mistral。这与开源模型不同——后者通常还提供源代码、文档，有时还包括训练数据——也与只能通过 API 访问的完全闭源模型不同。“前沿”模型指的是某一时刻能力最强的系统，通常来自 OpenAI、Anthropic、Google DeepMind 等资源雄厚的实验室，业界常用标准化基准以及 METR 等机构发布的能力随时间变化曲线来衡量进展。知识蒸馏则是让较小的“学生”模型模仿更强的“教师”模型，是把前沿水平的能力迁移到更便宜、可公开获取的模型上的主要手段之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://promptengineering.org/llm-open-source-vs-open-weights-vs-restricted-weights/">Openness in Language Models : Open Source vs Open Weights vs ...</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://arxiv.org/abs/2402.13116">A Survey on Knowledge Distillation of Large Language Models What is LLM Distillation? - GeeksforGeeks MiniLLM: On-Policy Distillation of Large Language Models GitHub - predibase/llm_distillation_playbook: Best practices ... Distilling step-by-step: Outperforming larger language models ... Knowledge distillation and dataset distillation of large ... What is AI model distillation, and why is it so hard to stop?</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同这个问题很重要，但质疑文章的叙事框架：有人指出“竞赛”心态容易催生肤浅的基准分数比较，而两年前的模型在配套护栏下已足以完成许多任务；也有人认为真实差距约为 6 至 7 个月，并指出自 9 月以来西方实验室的能力曲线似乎呈现超指数增长，而中国模型尚未出现同样的曲线变化。另一些人强调信息不对称，指出闭源实验室同样在吸收开放侧的创新，例如 DeepSeek R1 工作中提出的 GRPO；还有多位开发者表示，如今便宜的开放模型配合缓存命中已能覆盖他们几乎全部的日常使用，每月花费仅几美元。

**标签**: `#open-weight models`, `#AI/ML`, `#benchmarking`, `#LLM research`, `#model distillation`

---

<a id="item-4"></a>
## [Superlogical 正式向所有用户开放 Rex 终端](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 8.0/10

由 HashiCorp 与 Ghostty 的创造者 Mitchell Hashimoto 创立的 Superlogical 公司，在经历测试期后正式向所有人开放 Rex。Rex 是一款面向 macOS 的原生终端与多路复用器，同时提供 Windows、Linux 和 iOS 客户端，每个应用既可运行自带的 Rex 服务器，也能连接任意其他 Rex 服务器，包括通过 SSH 连接。 这次发布之所以受到关注，是因为它出自一位在终端工具领域战绩卓著的开发者，并且主张用一个工具覆盖本地终端、远程服务器、移动设备和编码智能体。如果被广泛采用，它有望把目前分散在 tmux、Ghostty、SSH 客户端和各类移动终端应用中的工作流整合起来。 Rex 可免费下载，将终端模拟器与多路复用器整合在一个原生应用中，可以直接替代现有的终端或多路复用器配置。默认情况下，Linux 和 FreeBSD 上的 Rex 服务器只监听 Unix socket，Windows 上则只监听仅限账户所有者访问的命名管道，因此要从另一台机器连接，必须显式配置网络监听。

hackernews · Lobsters · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**背景**: tmux、screen 这类终端多路复用器可以让一个终端会话承载多个窗口和面板，并在断开连接后继续在后台运行，这对通过 SSH 进行远程工作至关重要。Mitchell Hashimoto 是 HashiCorp（Terraform、Vagrant）的联合创始人，之后又开发了 Ghostty 终端模拟器；Superlogical 是他在 HashiCorp 之后创办的公司，Rex 是它的第一款产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.superlogical.com/updates/rex-available-to-everyone">Rex is now available to everyone — Superlogical</a></li>
<li><a href="https://www.superlogical.com/rex/docs/linux/remote-access">Remote Access · Rex Docs - superlogical.com</a></li>
<li><a href="https://www.bitdoze.com/superlogical-rex/">Superlogical Rex : Ghostty Creator's Terminal Multiplexer</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的反响总体积极，但在产品定位和信任问题上存在分歧：测试用户称赞其移动端连接能力和由智能体驱动的窗口管理是重大升级，另一些人则追问 Rex 相比 tmux 加移动应用究竟解决了什么新问题，还有多位评论者表示不愿使用一款闭源、能看到自己所有输入内容的终端。

**标签**: `#terminal`, `#developer-tools`, `#remote-access`, `#SSH`, `#product-launch`

---

<a id="item-5"></a>
## [Tailscale v1.106 引入后量子密钥交换，保护隧道流量](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 发布 v1.106 版本，在其基于 WireGuard 的隧道中引入后量子密钥交换，使流量能够抵御“先收集、后解密”（HNDL）攻击。该后量子交换是叠加在现有握手之上的，而不是完全替换 WireGuard 的 Noise 协议。 Tailscale 在企业与个人开发者中被广泛使用，因此默认提供后量子密钥交换意味着用户无需更换 VPN 技术栈即可获得抗量子隧道能力。对于那些需要在无法升级的基础设施上传输尚未支持后量子密码（PQC）的遗留应用的机构来说，这一点尤为重要。 从讨论来看，该改动提供的是抗量子的临时密钥交换，但并未将抗量子能力扩展到 WireGuard Noise 握手的全部安全属性；该交换在理论上仍存在中间人（MITM）攻击风险，不过 MITM 并不属于 HNDL 威胁模型的范围。该保护仅覆盖隧道内的流量，隧道之外的路段以及静态存储的数据仍需另行处理。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**背景**: 后量子密码学（PQC）指的是旨在抵御未来量子计算机攻击的公钥算法。“先收集、后解密”是一种攻击策略：对手今天把加密流量录制并长期保存，等到量子解密变得可行时再还原，因此需要在多年内保持机密的流量如今就已面临风险。WireGuard 使用 Noise 协议框架的 IKpsk2 握手来协商会话密钥，而该握手基于经典椭圆曲线 Diffie-Hellman，因此本身不具备抗量子能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>
<li><a href="https://icandothese.com/docs/tech/networking/noise_and_wireguard/">Noise and WireGuard | ICDT</a></li>

</ul>
</details>

**社区讨论**: 有密码学背景的评论者认可这一务实做法，指出该设计以 Noise 握手的完全抗量子性为代价，换取了抗量子的临时密钥交换——它在理论上可被中间人攻击，但足以应对 HNDL。企业用户强调了在尚未支持 PQC 的基础设施中隧道传输未就绪应用的价值；也有人提出了与该公告无关的担忧，如 Tailscale 的 Cookie 同意横幅，以及对对称密钥（AES）后门的猜测性疑虑，还有人认为整件事不过是类似“千年虫”的炒作。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-6"></a>
## [Cloudflare 承诺在 2027 年实现全网后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 公布了名为“Project Quantum Leap（量子跃迁计划）”的方案，目标是到 2027 年让其整个网络实现完全后量子化，也就是说在 Cloudflare 边缘节点终止的连接将不再依赖 RSA 或椭圆曲线密码，而改用抗量子的密钥交换与签名算法。公司把这个时间点定位为必须达成的迁移期限，而非研究性目标；其 CEO 还表示，用户应当假定任何使用 RSA 或椭圆曲线密码的系统都已被攻破。 由于大量网站使用 Cloudflare 来终止 TLS 连接，在其边缘节点把后量子握手设为默认，会倒逼整个生态——浏览器、TLS 库、源站服务器以及物联网客户端——以远快于自愿采用的速度去兼容新算法。这同时把“先收集、后解密”（harvest now, decrypt later）的风险从理论担忧变成了现实期限，凡流量经过 Cloudflare 的组织都被卷入其中。 此次迁移的核心是 X25519MLKEM768 这类混合密钥交换，以及 NIST 标准化的 ML-KEM 和 ML-DSA 算法；其中最困难的部分仍是证书链签名，因为它取决于证书颁发机构和长期存在的信任存储。方案还带来密钥与签名体积变大、握手开销上升等实际工程问题；而且目前尚无密码学意义上可用的量子计算机，因此这项工作属于预防性准备，而非应对已发生的安全事件。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 后量子密码指的是这样一类公钥算法：它们被设计用来抵御足够强大的、运行 Shor 算法的量子计算机的攻击，而这类量子计算机能高效求解 RSA 与椭圆曲线密码所依赖的整数分解和离散对数问题。NIST 已于 2024 年敲定首批三项后量子密码标准，而保障 HTTPS 的 TLS 协议正是这些算法必须落地的地方，只有这样才能让 Web 流量端到端受到保护。通常用来解释“为什么在量子计算机尚未出现前就启动迁移”的，是莫斯卡定理（Mosca's theorem），它把迁移所需时间与数据的保密寿命放在一起比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/TLS_protocol">TLS protocol</a></li>
<li><a href="https://www.ncsc.gov.uk/guidance/pqc-migration-timelines">Timelines for migration to post-quantum cryptography</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（784 分、415 条评论）整体上支持这一举措，但对叙事框架持怀疑态度：多位评论者追问，在尚无可用量子计算机、且所援引的紧迫性其实来自 AI 辅助密码分析的背景下，为什么把“后量子”当作核心限定词，毕竟后量子设计从来不是为了对抗 AI 攻击。也有人提醒不要因此自满或走向集中化，认为不使用 Cloudflare 的站点必须自行推进迁移，并应把“去中心化与安全性兼容”作为优先事项；还有一条高赞评论链接到一篇批评“弱化版密码算法如何被标准化”的文章。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#quantum computing`

---

<a id="item-7"></a>
## [MiniMax-M4 发布：开源多模态 MoE 模型宣称在华为芯片上实现 3 倍服务效率](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 发布了 MiniMax-M4，这是一个开放权重、原生多模态的混合专家（MoE）模型，总参数达 2.74 万亿，每 token 激活参数为 660 亿，上下文窗口达 100 万 token。在配套博客中，MiniMax 宣称在 100 token/秒的输出速度下，M4 部署于华为 950DT 上的吞吐量是运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，尽管该华为芯片的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。 这一核心宣称的重点与其说是模型本身的绝对能力，不如说是国产芯片上的推理服务经济性；如果可复现，它将削弱“前沿推理必须依赖 NVIDIA 硬件与 CUDA 生态”这一假设。这一前景对整个人工智能开放权重生态、面临出口管制的中国实验室，以及 NVIDIA 在推理市场的地位都有重要意义。 这些效率数字来自 MiniMax 自家博客，尚未经过独立验证，而且对比是在固定的 100 token/秒输出速度下进行的，而非基于硬件原始规格。社区成员还指出，此前的 MiniMax 模型（M2 和 M3）存在过拟合基准测试的嫌疑，因此即便 M4 的架构与权重已公开，其能力宣称仍值得审慎看待。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）是一种模型架构，其中包含许多专门化的子网络（即“专家”），每个 token 只被路由到其中一小部分，因此总参数量可以非常庞大，而每 token 的计算量却保持较低——这正是 M4 拥有 2.74 万亿总参数、却只有 660 亿激活参数的原因。华为的昇腾（Ascend）系列是中国最主要的国产 AI 加速芯片，用于替代 NVIDIA GPU，但它采用自有的软件栈而非 CUDA，因此为其移植和优化模型历来是一大难题。MiniMax 的宣称实质上是在说，这一差距已经缩小到足以支撑有竞争力的推理吞吐量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing & Providers | OpenRouter</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论呈现分歧：一些人称华为芯片上的成本效率“简直疯狂”，认为真正的突破在于国产芯片的软件栈（包括 DeepSeek 团队开源的配套工具），它让中国的开源模型得以摆脱 NVIDIA 与 CUDA 生态继续发展，并有人指出这正是黄仁勋所警告的情形。另一些人则呼吁谨慎，表示 M2 和 M3 明显过拟合基准测试，在实际编码任务中不如 Kimi K2.7/K3.1，不过对 M4 各推理档位的早期实测被评价为“相当不错”。

**标签**: `#MiniMax-M4`, `#Mixture-of-Experts`, `#multimodal models`, `#Huawei chips`, `#open-weight models`

---

<a id="item-8"></a>
## [OpenEuroLLM 发布 Prelude 9B：一款完全开放的欧洲基础模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 联盟发布了其首个官方模型 Prelude 9B，这是一个仅支持文本的稠密基础模型，训练数据量约 10 万亿 token。此次发布以 Apache 2.0 许可证开放了基础模型、退火前与退火后的检查点、中间检查点、训练数据、训练配置与代码、W&B 训练日志以及评估结果，指令微调版本预计将在未来几周内推出。 大多数“开放”模型只公布最终权重，而这次发布连同数据、代码、日志和全部检查点一并开放，为研究者研究训练动态与可复现性提供了极为完整的素材。同时，它也是欧洲在人工智能领域追求技术主权的一次具体实践，背后有 EuroHPC JU 的超级算力支持。 Prelude 9B 是基础模型而非对话模型，团队建议在聊天场景使用前先进行微调，指令微调版本尚未发布。后续的 32B 模型已在开发中，其训练进度可通过 OpenEuroLLM 在 Hugging Face 上的 Space 公开跟踪，延续了该项目强调训练过程可观察性的思路。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: OpenEuroLLM 是一个致力于构建开放语言模型的欧洲联盟，Prelude 9B 是其规划中模型家族的第一个成员。“稠密”指的是模型对每个 token 都会激活全部参数，这与把每个 token 路由到部分参数的专家混合（MoE）架构不同。检查点是训练过程中保存的模型权重（有时还包括优化器状态）快照，可用于恢复训练、回滚到先前状态或发布中间版本；而“退火”指的是训练末段降低学习率的阶段，通常会换用质量更高的数据配比，之后模型才算训练完成。这些训练所用的算力来自 Leonardo、LUMI 等欧洲超级计算机，由 EuroHPC 联合执行体资助。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM... | OpenEuroLLM</a></li>
<li><a href="https://cisoclub.ru/evropejskij-konsorcium-openeurollm-vypustil-otkrytuju-bazovuju-model-prelude-9b/">OpenEuroLLM выпустил открытую базовую модель Prelude 9 B</a></li>
<li><a href="https://deepchecks.com/glossary/machine-learning-checkpointing/">What is Machine Learning Checkpointing? Deep Learning Models</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍欢迎又一个真正开放的发布，有人强调训练与数据准备代码全部开源、训练过程完全公开可见，才让它称得上“真正的开源”，也有人指出 32B 模型的训练已经可以实时围观。质疑主要集中在两点：这类倡议的实际影响力往往有限，以及其背后动机可能只是为了获取欧洲的科研经费；但也有人认为，对欧洲技术主权而言，这一象征性信号或许比眼前的评测成绩更重要。

**标签**: `#open-source`, `#LLM`, `#Europe`, `#AI`, `#machine-learning`

---

<a id="item-9"></a>
## [NixOS 26.11 发布，引发关于回滚安全性与软件包剧变的讨论](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 8.0/10

NixOS 26.11 已正式发布，本次版本带来了规模可观的软件包变动：社区成员统计该周期内约有 8000 个软件包被新增、25000 个被更新、3000 个被移除。该公告迅速登上 Hacker News 热榜，吸引了前 Ubuntu 核心开发者以及使用 NixOS 九年的老用户参与讨论。 NixOS 是少数基于声明式、可复现模型构建的主流发行版之一，因此每次发布都能反映这一模型能在多大程度上超越极客自用的场景。讨论揭示了一个真实的转变：基础设施工程师正从 Ubuntu 等传统发行版迁移过来，部分原因在于 NixOS 内建的代际回滚机制让实验性操作——包括由 AI 驱动的系统改动——风险大大降低。 最具体的争议点在于软件包数量：一位在家庭实验室运行 NixOS 的用户质疑，8000 个新增和 3000 个移除的包在质量与稳定性上究竟如何，并坦言自己大概只用到那些久经考验的标准包。另一方面，也有人证明贡献流程依然健康——至少有一位评论者表示，他提交给 NixOS 生态的头两个贡献都随本次版本一同发布。

hackernews · Lobsters · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**背景**: NixOS 是构建在 Nix 包管理器之上的 Linux 发行版。Nix 由 Eelco Dolstra 于 2003 年创建，使用纯函数式语言把构建过程描述为可复现的 derivation。NixOS 用户不直接就地修改系统，而是编写一份涵盖软件包、服务、用户和硬件设置的声明式配置文件，系统据此构建。每次构建都会在 Nix store 中生成一个新的“代际”（generation），用户可以随时启动或回滚到任意历史代际——这比 apt 或 yum 的临时性回滚支持要强得多。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nixos.org/guides/how-nix-works/">How Nix Works | Nix & NixOS</a></li>
<li><a href="https://wiki.nixos.org/wiki/NixOS_system_configuration">NixOS system configuration - Official NixOS Wiki</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nix_(package_manager)">Nix (package manager) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区情绪总体非常积极，但并非没有批评。一位评论者称 NixOS 是“最适合 AI 时代的操作系统”，因为内建的回滚机制消除了让 AI 把系统搞到无法启动的恐惧，并预测 NixOS 未来可能通过把脚本细节藏进“高级”设置而走向主流。一位曾参与发布团队、SRU 团队以及云与服务器团队的前 Ubuntu Core 开发者，则带着复杂心情描述了自己转向 NixOS 的过程；与此同时，也有人对软件包剧烈变动下的质量表示担忧。

**标签**: `#NixOS`, `#Linux distributions`, `#package management`, `#operating systems`, `#open source`

---

<a id="item-10"></a>
## [前 Deno 核心成员发文批评项目衰落](https://kitsonkelly.com/posts/demise-of-deno) ⭐️ 8.0/10

前 Deno 核心团队成员 Kitson Kelly 发表了题为《The Demise of Deno》的文章，分析了他所认为的项目衰落和战略失误。 来自内部人士的批评具有不同寻常的分量，因为在 Node.js 和 Bun 的竞争下，它可能影响开发者、贡献者和企业如何看待 Deno 的长期方向。 该条目是一篇观点和项目分析文章，而非版本发布或基准测试报告；现有摘要未列出具体技术失败，因此其价值主要来自 Kelly 的直接经验和战略论证。

rss · Lobsters · 12月3日 15:23

**背景**: Deno 是一个基于 V8 引擎和 Rust 构建的开源 JavaScript、TypeScript 和 WebAssembly 运行时，由 Node.js 最初创造者 Ryan Dahl 和 Bert Belder 共同创建。它被定位为现代、默认安全的 Node.js 替代方案，后来又加入了 npm 兼容性和 Deno Deploy 边缘平台。它与 Node.js 以及 Bun 等较新的运行时存在竞争关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Deno_(software)">Deno (software) - Wikipedia</a></li>
<li><a href="https://deno.com/">Deno , the drop-in JavaScript runtime for Node developers</a></li>
<li><a href="https://github.com/denoland/deno">GitHub - denoland/deno: A modern runtime for JavaScript and ... Get started with Deno | Deno Docs Deno (software) - Wikipedia Installation | Deno Docs Deno Land Inc. · GitHub Roll your own JavaScript runtime | Deno</a></li>

</ul>
</details>

**标签**: `#deno`, `#javascript`, `#runtime`, `#project-management`, `#opinion`

---

<a id="item-11"></a>
## [工程师离开大厂，用 AI 编程智能体独自打造物理引擎](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一位拥有 23 年硬件经验的机械/产品设计工程师今年 4 月离开大厂，借助 LLM 编程智能体独自构建了一个第一性原理的工程物理引擎，累计进行了 1000 多次智能体会话、产出约 30 万行代码。在项目第二周，更新一代前沿模型让他耗时五个月搭建的 89 步无状态智能体流水线大部分过时，他因此将其精简到 15 步、删掉约 10 万行代码，同时把引擎扩展到新的领域。 这篇帖子提供了一个详细的一手样本，说明一个并非软件专业出身的个人借助智能体编程工具能走多远；同时它也表明，智能体外围脚手架可能因模型升级而迅速贬值，这对重金投入自建流水线的团队是一个规划风险。相关讨论也进一步推动了“哪些软件岗位真正会被 AI 自动化冲击”这一更广泛的争论。 该架构做了职责切分：LLM 只负责构造符号残差方程 R(x) = 0，而所有数学计算和求解寻优都交给独立的确定性求解器，从而把数值正确性留在模型之外。作者还提到测试套件规模约为产品代码的 75%，并把核心工程难题归结为如何在 1000 多次智能体会话中防止架构漂移。

hackernews · James_Stryker_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**背景**: 编程智能体是由 LLM 驱动的循环，能够读取代码库、修改文件、运行测试并迭代；但由于每次会话可用的上下文有限，它们容易逐渐偏离原本的设计意图，研究者将这一现象称为“架构漂移”，并尝试用架构提取上下文加确定性 CI 门禁来约束。一种常见的缓解范式是让 LLM 把自然语言意图翻译成形式化问题，再由确定性求解器给出经过验证的答案，而不是让模型自己完成数学计算。所谓无状态流水线，是指每一步只把结构化产物传给下一步、彼此不保留记忆，因此能力更强的模型往往可以用一次自由形式的智能体调用替代大量手工搭建的步骤。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aclanthology.org/2026.groundlm-1.76.pdf">Agents Out of Bounds: A Taxonomy of Architectural Drift and a ...</a></li>
<li><a href="https://rioworld.org/why-ai-generated-code-drifts-in-style-and-architecture-across-sessions">Why AI-Generated Code Drifts in Style and Architecture Across ...</a></li>
<li><a href="https://deploy.co/news/combining-llms-and-formal-solvers-for-reliable-ai-decisions">Combining LLMs and formal solvers for reliable AI decisions</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为这篇文章表述清晰、与自身经历高度吻合，有人形容 AI 把琐碎工作拿走后，剩下的全是“接连不断的艰难取舍”。也有人提出不同看法：一位认为原有脚手架并非白做，因为它为智能体提供了必要的上下文；另一位警告最先受冲击的是那些只需拼接组件、编写简单业务流的岗位；还有人质疑“智能体在某些任务上将始终不如人类”这一假设是否成立。

**标签**: `#AI coding agents`, `#LLM engineering`, `#software architecture`, `#career transition`, `#Hacker News discussion`

---

<a id="item-12"></a>
## [棋手可通过落子时间被指纹识别](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings) ⭐️ 7.0/10

healeycodes.com 上的一篇博客文章表明，仅凭落子时间模式就能重新识别网络象棋玩家，对 GM、IM 等有称号棋手的识别率达到 34.1%。分析还发现，所谓“tilt”（失利后心态失衡、表现下滑）会体现在计时数据中，即使实际着法没有明显变化。 这一结果给出了行为去匿名化的具体案例：即使是化名账号，也可能通过平台例行记录的元数据泄露身份。这对国际象棋网站以及任何记录交互时间的在线服务都有隐私影响，从游戏到网页浏览和文本选择皆然。 该指纹并不只是平均落子速度；落子时间的先后顺序携带显著信号，而有称号棋手通常被描述为比其他棋手更难被指纹识别。报告称有称号棋手的识别率为 34.1%，说明仅凭计时数据已具有实际效果但仍不完美。

hackernews · healeycodes · 12月3日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50747426)

**背景**: 行为指纹识别通过人的行为模式（如击键动态、步态或控制组使用习惯）而非显式姓名或账号来识别个体。去匿名化则是把化名活动重新关联到真实身份的过程。在线国际象棋是理想的试验场，因为平台会记录每一步棋和每一次计时变化；此前的轶事还表明，类似信号可用于识别《星际争霸》职业选手的小号，或根据二战电报员的“发报手法”（fist）识别其身份。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings">Fingerprinting Chess Players by Their Move Timings</a></li>
<li><a href="https://news.ycombinator.com/item?id=50747426">Fingerprinting Chess Players by Their Move Timings | Hacker News</a></li>
<li><a href="https://www.machucavalley.tech/blog/fingerprinting-chess-players-move-timings/">Your Clock is Ticking: Can Your Move Timings Give You Away?</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者认为这一结果可信，并类比了通过控制组使用模式识别《星际争霸》职业选手小号，以及根据“发报手法”识别二战电报员。有人提出一种实用缓解办法：在已经想好着法后随机延迟提交，一位评论者估计这可将基于着法类型的识别率从 75.5% 降到 51.5%。还有人好奇同样的方法能否追踪网页滚动或文本选择，并有多人称赞作者的博客。

**标签**: `#privacy`, `#fingerprinting`, `#chess`, `#de-anonymization`, `#behavioral-analysis`

---

<a id="item-13"></a>
## [研究者险些复原 eMudhra 的 d=4 弱 RSA 私钥](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 7.0/10

安全研究者 Hanno Böck 在其博客中撰文，讲述自己如何几乎复原了一把私钥指数 d=4 的极弱 RSA 私钥，该密钥与印度认证机构 eMudhra 相关。文章复盘了整个排查过程，暗示问题出在密钥生成阶段选用了灾难性的弱参数，而非 RSA 算法本身的缺陷。 一旦认证机构的密钥可以仅凭公开信息被还原，那么由它签发的所有证书与签名都可被伪造，从而动摇 TLS、代码签名以及具有法律效力的数字签名的信任基础。这起事件提醒人们，认证机构的密钥生成规范仍是整个 PKI 生态中真实存在且影响巨大的攻击面。 私钥指数 d=4 意味着该密钥满足 e·d ≡ 1 (mod λ(n))，其对应的公钥指数 e 会异常巨大；而如此小的 d 在低于约 n^0.25/3 时，可直接用 Wiener 攻击等经典格方法还原。不过文章标题说的是“几乎”而非真正找回，因此实际可利用性取决于具体证书的细节以及检索差在哪一步。

rss · Lobsters · 12月3日 22:33

**背景**: RSA 密钥由公钥指数 e 与私钥指数 d 组成，二者通过模数 n 相关联；其安全性依赖于 d 足够大以至于无法被实际推导出来，因为任何拿到 d 的人都能以密钥持有者的身份解密或签名。小私钥指数攻击（Wiener 攻击及其后续扩展）早在多年前就已被提出，原因正是有实现者为了加快解密速度而选择了极小的 d。eMudhra 是依据印度《信息技术法》获得许可的认证机构，负责签发数字签名证书并运营 PKI 基础设施，因此其密钥生成强度直接关系到所签发证书的可信度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://emudhra.com/en-in/faq/emudhra-ca-certifying-authority">eMudhra as Certifying & Certificate Authority | eMudhra - India</a></li>
<li><a href="https://security.stackexchange.com/questions/2335/should-rsa-public-exponent-be-only-in-3-5-17-257-or-65537-due-to-security-c">cryptography - Should RSA public exponent be only in {3, 5, 17, 257 or...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security`, `#RSA`, `#vulnerability disclosure`, `#PKI`

---