---
layout: default
title: "Horizon Summary: 2026-11-22 (ZH)"
date: 2026-11-22
lang: zh
---

> 从 36 条内容中筛选出 12 条重要资讯。

---

1. [黎曼假设 Lean 形式化证明的验证文件已发布](#item-1) ⭐️ 10.0/10
2. [C++26 技术工作再次完成：2026 年 11 月 ISO C++ 巴西会议报告](#item-2) ⭐️ 8.0/10
3. [分析预测 Anthropic 2028 年电力结构为 87%天然气、11%燃煤](#item-3) ⭐️ 7.0/10
4. [OpenRouter 因数据处理违规下架三家推理服务商](#item-4) ⭐️ 7.0/10
5. [Rust GUI 下一百个：实践建议引发热议](#item-5) ⭐️ 7.0/10
6. [Upload2Shell（CVE-2026-125396）：文档上传处理可致 Shell 执行](#item-6) ⭐️ 7.0/10
7. [gopgext 展示如何用 Go 构建 PostgreSQL 扩展](#item-7) ⭐️ 7.0/10
8. [Muru：mod_wsgi 作者打造的 AI 辅助 Rust ASGI/WSGI 服务器](#item-8) ⭐️ 7.0/10
9. [Sebastian Raschka 梳理美中开放权重大模型反馈循环](#item-9) ⭐️ 7.0/10
10. [博主发现显示器导致下载速度下降 75%](#item-10) ⭐️ 7.0/10
11. [开发者将 PostgreSQL 打包成单一自包含二进制文件](#item-11) ⭐️ 7.0/10
12. [Microsoft 365 故障事后复盘报告在 Lobsters 上分享](#item-12) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [黎曼假设 Lean 形式化证明的验证文件已发布](https://math.mit.edu/~drew/grh/) ⭐️ 10.0/10

一份（广义）黎曼假设的 Lean 形式化证明的验证文件已在 math.mit.edu/~drew/grh/ 发布，让外部研究者可以拿到所需材料独立复检该证明，而不必仅凭信任接受它。社区成员还发布了配套工具“Riemann at Home”，可以在普通家用 CPU 上运行验证，并把结果上传到一个全球排行榜。 黎曼假设若被机器检验通过的证明所确认，将是数学上具有范式转移意义的成果；而这起事件同时也是对“该在多大程度上信任 AI 辅助证明流水线”的一次检验。由于据称该证明在很大程度上有大语言模型参与，这次发布把讨论的焦点从“定理是否为真”转向了“独立内核与独立人类能否确认它”。 据讨论称，这次形式化覆盖了现代数学中相当大的一部分内容，因此其意义不仅限于 GRH 本身，也关乎数学基础与形式化的实践。验证过程不仅依赖对 Lean 内核的信任，还依赖 Con Leche、Con-Ron 等自带一致性证明的替代内核；批评者也指出，此前曾有伪证（例如关于 Collatz 猜想的伪证）通过了号称相互独立的检查器。

hackernews · Bluestein · 11月21日 15:54 · [社区讨论](https://news.ycombinator.com/item?id=50590441)

**背景**: Lean 是一个开源证明助手，也是一种基于带归纳类型的构造演算的依值类型编程语言；在其中定理以形式对象的形式陈述和证明，并由一个小的可信内核逐步检查。因此，数学的形式验证把一个庞大的证明化简为内核检查问题，这正是“验证文件”和多个独立内核之所以重要的原因。Lean 已被用于大型形式化项目，而近来的 AI 系统已能生成 Lean 证明，使得独立检查成为决定结果是否可信的瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>
<li><a href="https://cacm.acm.org/research/formally-verified-mathematics/">Formally Verified Mathematics – Communications of the ACM</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：有人警告存在一种“单一文化”，即同一个 AI 既写了证明、又向 Lean 与 Con Leche 内核提交代码、还搭建了那个指示它自我验证的网站；但也有人反驳说，在多个独立内核和自洽性证明存在的情况下，要让 GRH 为假，就必须有一个同时影响一致性证明和定理证明的缺陷。也有人强调形式化了如此多数学内容的更广泛意义，并称赞人类专家（Levent）始终在流程之中，同时提醒检查器并不像常说的那样彼此独立。

**标签**: `#Riemann Hypothesis`, `#Lean theorem prover`, `#formal verification`, `#mathematics`, `#AI-assisted proofs`

---

<a id="item-2"></a>
## [C++26 技术工作再次完成：2026 年 11 月 ISO C++ 巴西会议报告](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/) ⭐️ 8.0/10

Herb Sutter 报告称，ISO C++ 委员会在 2026 年 11 月于巴西 Búzios 举行的会议上第二次完成 C++26 的技术工作；此前该委员会已在 2026 年 3 月首次完成这项工作。 C++26 是使用最广泛的系统编程语言之一的下一个重要版本，因此其技术工作的完成意味着新的语言和库特性将逐步进入编译器与生产代码，影响操作系统、嵌入式系统、游戏引擎和高性能应用等领域。 这一里程碑被称为“再次”完成技术工作，因为 C++26 已在 2026 年 3 月完成过一次，最终草案为 N5050；正式 ISO 发布仍需经过后续投票和行政流程，而 C++26 的值得关注特性包括反射、std::execution、ranges 以及安全性改进。

rss · Lobsters · 11月21日 13:57

**背景**: C++ 由 ISO/IEC JTC1/SC22/WG21（通常称为 ISO C++ 委员会）负责标准化，该委员会每年举行三次为期一周的完整会议，并通过提案、工作组和投票来制定标准。C++26 接续 C++23，是 ISO C++ 标准的下一个修订版本。“完成技术工作”意味着委员会已经完成技术内容的设计与批准，而作为 ISO 标准的正式发布还需经过后续流程。Herb Sutter 是资深的 C++ 标准参与者，曾于 2002 年至 2025 年担任 ISO C++ 委员会主席，并担任 Standard C++ Foundation 和 CppCon 的主席。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/">C++26 is done (again)! — Trip report: November 2026 ISO C++ ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/C++26">C++26 - Wikipedia</a></li>
<li><a href="https://isocpp.org/std/meetings-and-participation">Meetings and Participation : Standard C++</a></li>

</ul>
</details>

**标签**: `#C++`, `#C++26`, `#ISO standards`, `#programming languages`, `#standards committee`

---

<a id="item-3"></a>
## [分析预测 Anthropic 2028 年电力结构为 87%天然气、11%燃煤](https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/) ⭐️ 7.0/10

Better Data Center Project 的一篇分析拆解了 Anthropic 不断扩张的算力设施将如何获得电力，预测到 2028 年其约 87% 的电力来自天然气、11% 来自燃煤。该文同时考察了自建“自带电力”（BYOP）发电和电网供电两部分，认为最终形成的电力结构以化石燃料为主。 多家 AI 实验室曾承诺用清洁能源匹配其算力增长，因此“领先实验室到 2028 年电力仍以化石燃料为主”的预测削弱了这些气候承诺，也凸显 AI 建设潮与电网承载能力之间的碰撞。这一议题关系到公用事业公司、面临电费上涨的普通用户，以及需要决定如何分配稀缺并网名额的监管机构。 该分析将自建发电与电网供电分开统计，这一点很关键：燃气轮机在审批和部署上远快于新建电网接入或可再生能源项目，因此天然气成为快速推进的 AI 数据中心园区的默认过渡方案。这些数字是基于公开披露及推算的容量规划所作出的预测，而非实测数据，因此应被视为方向性估计而非精确预测。

hackernews · happosai · 11月22日 08:57 · [社区讨论](https://news.ycombinator.com/item?id=50597612)

**背景**: 大型 AI 数据中心的用电规模相当于一座小城市，而最快获得这些电力的方式往往是自建专用发电设施，即“自带电力”（BYOP，bring your own power）模式，而不是在并网排队中等待数年。天然气电厂和燃气轮机因此受到青睐，因为它们可以快速选址并投入运行，尽管会排放二氧化碳和甲烷。超大规模云厂商通常通过签署可再生能源购电协议（PPA）来对冲，但这类合同并不总能保证在数据中心实际运行的时段，当地电网真的在供应无碳电力。

**社区讨论**: Hacker News 的评论者总体持批评态度：有人表示，如果个人能用屋顶光伏跑起 Qwen 这类模型，Anthropic 至少也该做点什么；也有人强调，数据中心耗电的庞大规模是多数人难以想象的。多位评论者对能力最强的 AI 实验室未能解决自身能源与气候足迹表示不满，还有人认真发问：本已紧张的美国电网和普通电费用户是否能承受这样的负荷。

**标签**: `#ai-energy-use`, `#data-centers`, `#climate-change`, `#energy-grid`, `#sustainability`

---

<a id="item-4"></a>
## [OpenRouter 因数据处理违规下架三家推理服务商](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) ⭐️ 7.0/10

OpenRouter 披露了通过金丝雀令牌（canary token）对其推理服务商进行排查时发现的数据处理违规事件，已下架三家服务商、取消 125 个接口的零数据保留（ZDR）资格，并通知了可能受影响的客户。此次披露紧随上游服务商提示词泄露的报告，其中包括 Together AI 的一起安全事件。 OpenRouter 是被广泛使用的路由层，开发者可通过单一 API 访问数百个模型，因此它的零数据保留承诺实际上是为成千上万个处理敏感数据的下游应用提供的信任担保。这一事件表明，此类承诺可能在上游服务商层面悄然失效，迫使各团队重新审视整个大模型推理市场中的供应商尽职调查与数据处理假设。 这些发现来自金丝雀令牌研究：向请求中注入唯一标记令牌，再追踪其去向，以检测提示词是否被记录、留存或转发给第三方。共有三家服务商被移出平台、125 个接口失去 ZDR 资格，说明问题相当普遍，并非仅局限于单一供应商。

hackernews · sdko · 11月22日 02:14 · [社区讨论](https://news.ycombinator.com/item?id=50595554)

**背景**: OpenRouter 是一个 AI API 网关，可将单次请求路由到由数十家上游推理服务商托管的数百个模型之一，并提供统一计费和模型对比功能。零数据保留（ZDR）是一项合同承诺，即服务商在推理完成后不会存储提示词或响应，通常需要与供应商直接协商，或由路由平台代表其上游合作伙伴作出保证。由于路由平台位于开发者与多个服务商之间，用户往往无法核实究竟是哪个上游方真正处理了自己的数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/">Data Processing Incidents on Inference Providers</a></li>
<li><a href="https://openrouter.ai/blog/insights/zero-data-retention/">Zero Data Retention (ZDR): What It Means for AI APIs</a></li>
<li><a href="https://guptadeepak.com/zero-data-retention-ai-providers/">Zero Data Retention: What AI Providers Actually Promise</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧明显：有人表示，暴露范围之广已让其彻底放弃考虑使用 OpenRouter，理由是平台对自身推广哪些服务商、如何分类缺乏内部尽职调查。也有人认可 OpenRouter 的应对，但认为最强的 ZDR 保护是与推理服务商直接签约，并指出小公司负担不起这样的合同，最终仍只能“信任”供应商。多位参与者提到近期 Together AI 的提示词泄露事件，并推测超低价模型可能是数据采集的“蜜罐”；一位受影响用户则指出更深层的问题——部分列出的服务商只是把提示词转发给上游，而非自行提供推理服务。

**标签**: `#AI privacy`, `#inference providers`, `#data security`, `#zero data retention`, `#OpenRouter`

---

<a id="item-5"></a>
## [Rust GUI 下一百个：实践建议引发热议](https://linebender.org/blog/next-100-guis/) ⭐️ 7.0/10

Linebender 的 Raph Levien 发表了《Advice for the next 100 Rust GUIs》，总结构建 Rust GUI 框架与应用的经验教训，该文登上 Hacker News 首页并获得 170 分和 71 条评论。 Rust 的 GUI 生态仍分散在立即模式与保留模式等不同路线之间，因此来自知名框架作者的经验可以帮助框架开发者和应用开发者少走弯路。 Hacker News 讨论串还提到了文章可能未覆盖的替代方案，包括由前 Qt 工程师打造、基于 DSL 并使用 Skia 进行桌面渲染的快速工具包 Slint，以及基于 gpui-fast 的新保留模式项目 Native Shell。评论者还指出，自研 GUI 涉及文本选择、文本换行和光标定位等隐藏的复杂性。

hackernews · Lobsters · 11月21日 21:17 · [社区讨论](https://news.ycombinator.com/item?id=50593737)

**背景**: Rust 的 GUI 开发分为立即模式与保留模式两大类：egui 等立即模式库在每一帧重新绘制界面，而 iced、Slint 等保留模式框架则维护持久的控件树。Linebender 是一个专注于 Rust GUI 与 2D 图形渲染的项目组织，其贡献者参与过影响 Rust 桌面 UI 构建方式的框架和渲染器。由于 Rust 没有单一标准 GUI 工具包，这类比较与建议文章会受到正在选型的开发者的广泛关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Immediate_mode_(computer_graphics)">Immediate mode (computer graphics) - Wikipedia</a></li>
<li><a href="https://rust.codeguides.io/desktop-gui/rust-gui-architecture-models/">Rust GUI Architecture Models - Rust SME Cookbook</a></li>
<li><a href="https://blog.logrocket.com/state-rust-gui-libraries/">The state of Rust GUI libraries - LogRocket Blog</a></li>

</ul>
</details>

**社区讨论**: 讨论整体积极，但也补充了保留意见：评论者称赞 Slint 的速度和基于 DSL 的数据绑定，并对快速迭代的 Native Shell 项目表示兴奋。一位正在自研 Rust GUI 的开发者描述了在需要实现文本选择、换行和光标定位后进度多么缓慢，这印证了文章的观点：GUI 的细节成本远比看上去高。

**标签**: `#Rust`, `#GUI`, `#UI frameworks`, `#software engineering`, `#rendering`

---

<a id="item-6"></a>
## [Upload2Shell（CVE-2026-125396）：文档上传处理可致 Shell 执行](https://pwn.ai/upload2shell) ⭐️ 7.0/10

安全研究人员公开披露了 CVE-2026-125396，代号“Upload2Shell”，这是一处涉及 Ghostscript 风格文档处理的“上传即 Shell”漏洞，NVD 条目和相关社区讨论也已出现。 任何接收不可信上传并将其交给 Ghostscript 类转换器处理的服务（如 PDF 缩略图、预览生成、打印管线）都可能面临远程代码执行风险，因此该披露对虚拟主机、CMS 和文档管理运营者尤为重要。 该公告的时间线和排版被批评为难以阅读，评论者要求用清晰表格列出受影响软件、版本和补丁日期；其根本问题在于 PostScript 是一门完整的编程语言，而 Ghostscript 的伪沙箱已被多次证明并不可靠。

hackernews · f311a · 11月21日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50592097)

**背景**: Ghostscript 是广泛使用的 PostScript 和 PDF 解释器，为 LibreOffice、GIMP 等工具以及 CUPS 打印服务提供文档转换能力，也常被服务器用来把上传的 PDF 转成图片或缩略图。由于 PostScript 实际上是一门编程语言，精心构造的文档可能诱使解释器执行攻击者控制的操作，而 Ghostscript 历史上多次出现严重 RCE 漏洞——例如 CVE-2024-29510 影响了直至 10.03.0 的版本。因此，安全建议越来越倾向于用严格的沙箱隔离这类转换器，而不是依赖解释器自带的沙箱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wordfence.com/blog/2026/10/wordfence-argus-discovers-critical-vulnerability-in-ghostscript-the-program-that-turns-uploaded-pdfs-into-thumbnails-on-your-server/">Wordfence Argus Discovers Critical Vulnerability in Ghostscript , the...</a></li>
<li><a href="https://linuxsecurity.com/news/security-vulnerabilities/closing-the-door-on-cve-2024-29510">Ghostscript 10.03.0: Critical RCE Threat in Document Conversion</a></li>
<li><a href="https://ghostscript.readthedocs.io/en/gs10.08.0/Use.html">Using Ghostscript — Ghostscript 10.08.0 documentation</a></li>

</ul>
</details>

**社区讨论**: 评论者强调，Ghostscript 的长期安全问题源于它要执行一门完整语言却只有很弱的伪沙箱；有人主张在处理不可信输入时，应把 Ghostscript、ImageMagick、ffmpeg 这类数据直通工具放在严格的 seccomp+landlock 白名单沙箱中运行。另有多人批评公告本身难以阅读，呼吁用清晰的时间线或表格列出受影响版本和补丁日期，而不是叙述式的案例研究文字。

**标签**: `#security`, `#vulnerability-disclosure`, `#ghostscript`, `#sandboxing`, `#image-processing`

---

<a id="item-7"></a>
## [gopgext 展示如何用 Go 构建 PostgreSQL 扩展](https://jespino.github.io/gopgext/) ⭐️ 7.0/10

由 jespino 发布的项目与指南 gopgext 展示了如何用 Go 构建 PostgreSQL 扩展：它会生成 C 互操作代码、SQL 安装脚本和扩展控制文件，以产出可加载的共享库。相关文章称，gopgext 使用 TinyGo 将 Go 代码编译为原生代码，并链接到 PostgreSQL 的扩展接口中。 PostgreSQL 的扩展生态传统上以 C 为中心，因此让 Go 开发者能编写扩展的工具可能显著扩大贡献者群体，并推动新的数据库功能出现。与此同时，这种做法也引发疑问：Go 的运行时和并发模型是否适合数据库内部对延迟敏感的数据面工作。 生成的产物包括 C 互操作层、SQL 安装脚本和 PostgreSQL 扩展控制文件，因此开发者无需手写 C 适配层，但仍然依赖 C 和 PostgreSQL 原生扩展 ABI。Go 代码通过 TinyGo 编译为原生共享库，而不是作为独立服务运行。

hackernews · valyala · 11月21日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50591260)

**背景**: PostgreSQL 扩展通常是由服务器加载的共享库，并通过 C 语言函数、钩子以及 fmgr、SPI 等服务端编程接口暴露功能。编写扩展通常需要 C、基于 Makefile/PGXS 的构建配置、扩展控制文件，以及用于注册函数和其他对象的 SQL 脚本。Go 可以生成原生代码，但如何安全地接入 PostgreSQL 的 C ABI 以及内存和运行时约定才是难点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theprotec.com/blog/build-postgresql-extensions-in-go-with-gopgext/">Build PostgreSQL extensions in Go Without Hand-Written C Code</a></li>
<li><a href="https://www.postgresql.org/docs/current/xfunc-c.html">PostgreSQL : Documentation: 19: 36.10. C -Language Functions</a></li>
<li><a href="https://pkg.go.dev/github.com/microo8/plgo">plgo package - github.com/microo8/plgo - Go Packages postgresql - How to build a Postgres extension using cgo ... Code sample pgx package - github.com/jackc/pgx/v5 - Go Packages PostgreSQL: Documentation: 19: 36.18. Extension Building ... PostgreSQL: Documentation: 18: 36.17. Packaging Related ... Load Libraries in Azure Database for PostgreSQL Flexible ...</a></li>

</ul>
</details>

**社区讨论**: 评论者感兴趣但也持怀疑态度：有人认为 Go 擅长 Kubernetes、网络代理等平台层任务，而 PostgreSQL 扩展属于数据面代码；还有人提到同一作者用 Go 写 Linux 内核模块的实验作为相关工作。讨论还跑题到了 Go gopher 和 Ferris the crab 等吉祥物，以及 PostgreSQL 是否适合做向量数据库的问题。

**标签**: `#PostgreSQL`, `#Go`, `#database extensions`, `#systems programming`, `#tooling`

---

<a id="item-8"></a>
## [Muru：mod_wsgi 作者打造的 AI 辅助 Rust ASGI/WSGI 服务器](https://simonwillison.net/2026/Nov/21/muru/) ⭐️ 7.0/10

mod_wsgi 的创造者 Graham Dumpleton 发布了 Muru，这是一个由 AI 辅助编写、基于 Rust 的新服务器，用于在开发和生产环境中运行 ASGI 与 WSGI 两类 Python 应用。自 2026 年 11 月 4 日起，他已连续发布了约 18 篇极为详尽的设计与开发文章，记录该项目的架构和进展。 这位曾定义了「Python 应用如何在 Apache 下运行」的作者，如今抛开 Apache 的种种限制，从零重新思考 Python Web 托管方式，这可能为 Python Web 生态带来一个以 Rust 为动力、可替代 Gunicorn 与 Uvicorn 的现代服务器。而这种异常透明的开发日志，也使其成为 AI 辅助系统工程的一个宝贵案例。 已发布的文章涵盖了诸多具体机制，例如「一次导入、多次 fork」的 worker 模型、开发环境中的 HTTPS 支持、同时运行 WSGI 与 ASGI、无需重启即可发布新版本、不依赖服务网格的灰度发布、缩容到零、与 Kubernetes 协同而非绕开它，以及带请求追踪的页面工具栏。该项目目前仍处于非常早期的阶段，尚未达到可用于生产的发布状态。

rss · Simon Willison · 11月21日 23:56

**背景**: WSGI 是长期以来 Python Web 服务器与同步 Python Web 应用之间的标准接口，也是 Graham Dumpleton 二十年前以 Apache HTTP Server 模块形式实现的 mod_wsgi 所遵循的规范。ASGI 则是它的异步精神继承者，支持异步框架以及 WebSocket 等协议。Muru 用 Rust 重新实现了这一服务层，而 Dumpleton 采用的是与他在此前 Python 包 wrapture 上相同的「AI 辅助 + 详尽记录」方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mod_wsgi">mod_wsgi - Wikipedia</a></li>
<li><a href="https://github.com/GrahamDumpleton/mod_wsgi">GitHub - GrahamDumpleton/mod_wsgi: Source code for Apache/mod ... Twenty years of mod_wsgi, and what comes next - Graham Dumpleton About - Graham Dumpleton mod_wsgi - Wikipedia Graham Dumpleton - Aficionado in all things Python ... - LinkedIn GrahamDumpleton/mod_wsgi | DeepWiki</a></li>
<li><a href="https://grahamdumpleton.me/posts/2026/11/twenty-years-of-mod-wsgi/">Twenty years of mod_wsgi, and what comes next - Graham Dumpleton</a></li>
<li><a href="https://grahamdumpleton.me/posts/2026/08/introducing-wrapture/">Introducing wrapture - Graham Dumpleton</a></li>

</ul>
</details>

**标签**: `#Python`, `#ASGI`, `#WSGI`, `#Rust`, `#Web Servers`

---

<a id="item-9"></a>
## [Sebastian Raschka 梳理美中开放权重大模型反馈循环](https://sebastianraschka.com/blog/2026/us-china-open-weight-feedback-loop.html) ⭐️ 7.0/10

Sebastian Raschka 发布博客文章，梳理美国与中国开放权重大语言模型如何相互影响，并用 2021 至 2026 年的架构发展时间线加以说明。 文章将美中 AI 竞争重新表述为迭代式反馈循环，而非单向技术转移，强调开放权重发布如何让架构思想跨生态传播并影响未来模型设计。 该分析是围绕架构思想年表展开、具有技术依据的评论，而非同行评审研究或新模型发布，因此其价值在于综合梳理而非原创基准测试。

rss · Sebastian Raschka · 11月21日 14:06

**背景**: 开放权重大语言模型是指其训练后的参数（主要是权重和偏置）被公开发布的模型，其他人可以下载、运行、研究，有时还能修改。这比完全开源范围更窄，因为训练数据、代码和文档未必全部公开。大语言模型本身是在大量文本上训练的神经网络，用于语言生成及相关任务，其架构决定了注意力、层和参数如何组织。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model? - Stanford HAI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>

</ul>
</details>

**标签**: `#open-weight LLMs`, `#LLM architectures`, `#US-China AI`, `#machine learning`, `#AI research trends`

---

<a id="item-10"></a>
## [博主发现显示器导致下载速度下降 75%](https://blog.tymscar.com/posts/studiodisplayethernet/) ⭐️ 7.0/10

一篇由 tymscar 撰写的博客调查了作者的显示器配置如何将以太网下载速度削减 75%，并记录了找出问题根源的排查步骤。 这件事提醒人们，网络性能问题可能源自网络协议栈之外——显示器、电源、线缆和接地都可能影响以太网信号完整性，而且通常需要系统化排查才能找到原因。 报告的症状是吞吐量严重下降约 75%，而不是链路完全中断，这符合电磁干扰或接地环路等信号完整性问题导致重传和链路重新协商的情况。由于该条目本身只提供了标题性结果，具体硬件组合和最终修复方案需查看原博客。

rss · Lobsters · 11月21日 15:03

**背景**: 基于双绞铜缆的以太网传输低电压差分信号，这些信号可能受到附近电气噪声的干扰。来自显示器、电源或其他设备的电磁干扰（EMI）会破坏信号，而接地环路——不同电位的多条接地路径——可能在线缆屏蔽层上引入噪声或电流。当物理链路质量下降时，网络可能重传数据帧或重新协商到更低速度，用户看到的就是下载变慢，而不是明显的断网。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Electromagnetic_interference">Electromagnetic interference - Wikipedia</a></li>
<li><a href="https://www.getek.com/ethernet-cable-interference-causes-and-prevention/">Ethernet Cable Interference: Causes and Prevention</a></li>
<li><a href="https://learn.microsoft.com/en-us/answers/questions/4058618/why-is-my-monitor-drastically-slowing-down-my-inte">why is my monitor drastically slowing down my internet ...</a></li>

</ul>
</details>

**标签**: `#networking`, `#hardware`, `#troubleshooting`, `#ethernet`, `#debugging`

---

<a id="item-11"></a>
## [开发者将 PostgreSQL 打包成单一自包含二进制文件](https://progrium.xyz/articles/2026/single-binary-postgres) ⭐️ 7.0/10

Jeff Lindsay（progrium）发表了一篇文章，讲述他如何将 PostgreSQL 这一通常由服务端、客户端工具、库文件和数据目录等多部分组成系统，构建并运行成单一二进制文件。文章详细介绍了把这个数据库压缩成一个可分发的可执行文件所需的打包工作。 单一二进制打包能显著降低分发那些需要真实关系型数据库的软件的难度，因为用户不再需要单独安装和配置 PostgreSQL 服务端。这也契合嵌入式数据库与“每用户一库”的更大趋势——从测试中使用的嵌入式 PostgreSQL 库，到 Neon 这类为每个用户或项目创建独立数据库的平台。 要把 PostgreSQL 塞进一个二进制文件，通常需要静态链接其依赖并使构建产物可重定位，这样无论被放在何处都能找到自身的 share、库文件和时区数据；而像 pgvector 这样的扩展还需要在构建后针对正确的 pg_config 追加编译。文章属于深入的系统工程实践记录，而非 PostgreSQL 官方支持的发布方式，因此复现者应预期需要针对具体平台做适配工作。

rss · Lobsters · 11月21日 19:32

**背景**: PostgreSQL 传统上以一组二进制文件加上共享库和数据目录的形式安装，服务端进程需要与 psql 等客户端工具分开启动。静态链接会把所需的共享库直接打进可执行文件，使其不依赖系统安装的版本；可重定位构建则进一步避免写死绝对路径。zonky 的 embedded-postgres 等工具早已让 JVM 项目无需外部依赖即可运行真实的 PostgreSQL，但它们仍是在解包并管理一套常规的 PostgreSQL 发行版，而不是产出一个单独的文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stackoverflow.com/questions/17329796/linking-to-static-libraries-to-build-static-executable">postgresql - Linking to static libraries to build static ...</a></li>
<li><a href="https://www.postgresql.org/docs/current/install-make.html">PostgreSQL: Documentation: 19: 17.3. Building and ...</a></li>

</ul>
</details>

**标签**: `#postgres`, `#databases`, `#single-binary`, `#systems`, `#software-engineering`

---

<a id="item-12"></a>
## [Microsoft 365 故障事后复盘报告在 Lobsters 上分享](https://tianyin.github.io/misc/pir_microsoft_365_11-12-2026.pdf) ⭐️ 7.0/10

一份分析 Microsoft 365 故障的事后复盘报告以 PDF 形式发布，并被分享到 Lobsters 技术社区，同时开设了讨论帖。该提交本身只给出了报告标题和 Lobsters 评论链接，并未概述故障细节。 大型云服务故障的事后复盘报告对于研究大规模可靠性、事件响应以及广泛使用的生产力平台失效模式的工程师具有重要价值。Microsoft 365 在企业中的广泛使用意味着，此类故障的教训可以为 Microsoft 自身系统之外的韧性规划提供参考。 现有材料未包含报告的具体根因、时间线、受影响服务或修复措施，因为提交内容仅链接到 PDF 和 Lobsters 评论。读者需要打开报告本身才能评估分析的技术深度。

rss · Lobsters · 11月21日 12:22

**背景**: Microsoft 365 是微软的云端生产力套件，包括 Outlook、Teams、SharePoint 和 Office 应用，其故障可能影响数百万企业用户。事后复盘报告在站点可靠性工程中通常称为 postmortem，是对事件发生过程、原因以及防止再次发生的措施进行结构化审查。Lobsters 是一个面向计算领域的链接聚合社区，用户在此提交和讨论技术文章，提交内容按 outage、postmortem 等预定义标签组织。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sre.google/sre-book/example-postmortem/">Google SRE: Incident Postmortem Example for Outage Resolution</a></li>
<li><a href="https://www.atlassian.com/incident-management/postmortem">Incident Postmortem: Process & Best Practices | Atlassian</a></li>
<li><a href="https://lobste.rs/about">About - Lobsters Powerful Data Integration & Automation Tools | Lobster GitHub - lobsters/lobsters: Computing-focused community ... Home - Lobster Technologies lobsters/lobsters: self-host the Rails link aggregator Lobsters Tech Community - Awesome Homelab</a></li>

</ul>
</details>

**标签**: `#outage`, `#postmortem`, `#Microsoft 365`, `#reliability`, `#incident-response`

---