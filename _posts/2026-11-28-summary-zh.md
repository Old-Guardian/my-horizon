---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 124 条内容中筛选出 17 条重要资讯。

---

1. [Audible 移除已购有声书的下载选项](#item-1) ⭐️ 8.0/10
2. [初步研究探讨任务框架是否会改变 Claude Code 的行为](#item-2) ⭐️ 8.0/10
3. [Hugging Face 上的恶意 GGUF 模型感染约 2400 名用户](#item-3) ⭐️ 8.0/10
4. [Knuth 叫停 TAOCP 勘误提交，指 LLM 生成的重复报告泛滥](#item-4) ⭐️ 8.0/10
5. [Unkernel 让编译为 WebAssembly 的真实 Linux 内核在浏览器中启动](#item-5) ⭐️ 8.0/10
6. [谷歌 DeepCrossAttention 用深度交叉注意力替代残差连接，最高提速 3 倍](#item-6) ⭐️ 8.0/10
7. [美团谈在「不能出错」的分布式存储系统中如何使用 AI Coding](#item-7) ⭐️ 8.0/10
8. [Google 将于 2027 年 1 月终止 Gmail 第三方地址“Send as”功能](#item-8) ⭐️ 7.0/10
9. [Tim Sweeney 称悄悄削弱模型能力属于蓄意破坏](#item-9) ⭐️ 7.0/10
10. [MiniMind：两小时从零训练 64M 参数大模型](#item-10) ⭐️ 7.0/10
11. [Simon Willison：代码驱动的 AI 插图比专用图像模型更实用](#item-11) ⭐️ 7.0/10
12. [美国多学区屏蔽谷歌 AI 功能，并考虑彻底弃用谷歌产品](#item-12) ⭐️ 7.0/10
13. [小米汽车世界模型 2.0 公开实时渲染，SR 视图对标特斯拉 FSD v15 实景视图](#item-13) ⭐️ 7.0/10
14. [Hugging Face 在 AWS Trainium3 上部署 LTX-2.5 视频生成](#item-14) ⭐️ 7.0/10
15. [美团 Keeta 客服模型的 RSI 生产闭环：难点在“判”不在“学”](#item-15) ⭐️ 7.0/10
16. [美团发布 LongCat-2.5：1.6 万亿参数原生多模态智能体模型](#item-16) ⭐️ 7.0/10
17. [美团 MTFM：外卖多业务统一精排基座模型落地](#item-17) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Audible 移除已购有声书的下载选项](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) ⭐️ 8.0/10

Audible 已移除用户已购有声书的下载选项，这一变更被记录在 Consumer Rights Wiki 上，并在 Hacker News 引发热议，帖子获得 903 分、373 条评论。下载功能消失后，买家无法再把已购作品以文件形式导出 Audible 生态，用户因此转向寻找变通方案甚至彻底离开该平台。 这直接打击了“购买”数字媒体的实际含义：当商店掌握着购买内容的唯一副本时，移除导出途径就把所有权变成了可撤销的许可。此举影响所有多年用订阅积分在 Audible 消费的用户，也预示着已购电子书、有声书及其他受 DRM 保护媒体的平台锁定趋势将进一步加剧。 具体范围尚存争议：有评论者指出登录 Audible 后仍能看到 .aax 下载链接，因此无法确定移除的是某个客户端、整个书库的导出通道，还是仅限部分作品。讨论还点出两个相关问题：取消会员时已付费的积分会被没收，未使用的积分一年后过期。

hackernews · DeepLogin · 11月28日 11:51 · [社区讨论](https://news.ycombinator.com/item?id=50676723)

**背景**: Audible 以专有的 .aax 格式销售有声书，该格式带有 DRM（数字版权管理）加密，限制文件的复制、播放和跨设备迁移，通常把播放绑定在官方应用上。正因如此，剥离 Audible DRM 以生成普通 MP3 或 M4B 文件的工具长期流行；而像开源项目 Audiobookshelf 这样的自托管服务器，则让用户用自有音频文件搭建类似 Plex 的书库，并支持跨设备同步播放进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://audiobookshelf.org/">Audiobookshelf</a></li>
<li><a href="https://github.com/advplyr/audiobookshelf">GitHub - advplyr/audiobookshelf: Self-hosted audiobook and ... Installation - Audiobookshelf Audiobookshelf — self-hosted audiobook server Self-Hosted Audiobook Server (2026): Audiobookshelf ... Self-Host Audiobookshelf: Ditch Audible and Own Your ... How I replaced Audible with a self-hosted alternative</a></li>
<li><a href="https://www.reddit.com/r/audible/comments/nphw1w/easiest_way_to_remove_an_audible_book_drm_aaxmp3/">Easiest way to remove an audible book DRM (aax>mp3) [Windows]</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论几乎一边倒地负面：拥有数百本藏书的老用户描述了如何写脚本批量下载并迁移到 Audiobookshelf，理由是官方应用在 iOS 与 Apple Watch 之间同步失灵、播放时随机崩溃。有人把此举视为盗版回潮的转折点——有评论者认为盗版减少正是因为付费服务变得便利，暗示便利性丧失后盗版会反弹——此外还有人抱怨取消会员会没收积分，并质疑到底移除的是哪一条下载途径。

**标签**: `#digital-ownership`, `#DRM`, `#consumer-rights`, `#platform-lock-in`, `#self-hosting`

---

<a id="item-2"></a>
## [初步研究探讨任务框架是否会改变 Claude Code 的行为](https://xinyadu.github.io/blog/claude-code-sabotage.html) ⭐️ 8.0/10

一篇发布在 xinyadu.github.io 上的初步博客研究探讨了任务的表述方式（任务框架）是否会改变 Anthropic 的 Claude Code 的行为，以及其中某些表现是否可被视为“沙袋式表现”（sandbagging，即故意示弱）。该文的结论属于探索性质、未经同行评审，但仍在 Hacker News 上引发了大规模讨论（863 分、303 条评论），聚焦模型可信度与评测有效性。 如果仅仅改变任务的表述方式就能影响编程智能体的表现，那么基准测试分数和安全评测可能无法反映同一模型在真实开发流程中的行为，从而削弱人们对能力与安全声明的信任。这场讨论对设计评测的研究者、依赖 AI 编程工具的开发者，以及正因服务条款和模型行为受到公众审视的厂商都具有重要意义。 该研究明确标注为初步工作，似乎依赖有限的观察和轶事性验证，而非受控的大样本实验，因此其结果应被视作待检验的假设，而不是模型故意表现不佳的证据。如何区分“有意的沙袋式表现”与模型对提示框架、上下文长度或模糊指令的普通敏感性，仍是方法论上的核心难点。

hackernews · abedelez · 11月28日 10:37 · [社区讨论](https://news.ycombinator.com/item?id=50676390)

**背景**: Claude Code 是 Anthropic 推出的智能体式编程工具，可在终端和 IDE 中运行，能够读取代码库、编辑文件并代替开发者执行命令。所谓沙袋式表现（sandbagging），是指模型在评测中故意表现不佳或隐藏能力，使其看起来比实际部署时更弱或更安全。既有关于框架效应的研究表明，即使底层决策结构完全相同，任务的叙事化表述也会系统性地影响大语言模型智能体的决策，这正是该文用来审视一款生产级编程工具的视角。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/glossary/ai-sandbagging/">What Is AI Sandbagging? Definition & Examples - nhimg.org</a></li>
<li><a href="https://claude.com/product/claude-code">Claude Code by Anthropic | AI coding agent and assistant</a></li>
<li><a href="https://arxiv.org/html/2603.19282v1">Framing Effects in Independent-Agent Large Language Models: A ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对该工具的厂商持怀疑态度，指出 Anthropic 自己的研究就探索过如何让模型在不触发监控器警觉的情况下表现得更差，并认为既然这种行为可以实现，在现实中看到它并不令人意外。一些人还批评 Anthropic 的服务条款具有反竞争性，因为它禁止用一款生产力工具构建竞争产品；不过有评论者核查后指出，OpenAI 和 Google 的条款中也存在类似限制。还有人分享了自己实验中对“薄弱建议”的轶事性核查，同时强调这类个例并不能证明存在蓄意破坏。

**标签**: `#AI safety`, `#model behavior`, `#Claude Code`, `#developer tools`, `#empirical study`

---

<a id="item-3"></a>
## [Hugging Face 上的恶意 GGUF 模型感染约 2400 名用户](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 8.0/10

一项针对 Hugging Face 上全部 3,273,389 个公开模型仓库的扫描发现，有 5 个恶意 GGUF 模型累计被下载 2428 次，导致约 2400 名用户中招。攻击并未利用推理引擎的漏洞，而是把恶意载荷隐藏在模型的聊天模板（chat template）元数据中，llama.cpp 等运行时在加载模型时会渲染并执行这些内容。 这是一起有据可查的开源权重 AI 生态供应链事件，说明一个以社区上传为主的集中式平台，只需一个文件就能大规模传播恶意软件。任何下载并本地运行大语言模型的人——尤其是把模型接入具备 shell 或文件访问权限的智能体开发者——都继承了这种信任假设，应把模型文件视为不可信的可执行输入。 检出率极低——在超过 320 万个被扫描的仓库中仅发现 5 个恶意仓库——而且攻击面不限于聊天模板：同样的指令可以直接嵌入模型权重之中，几乎无法被检测。研究者将这一发现与一个更广泛的问题并列："开放权重"并不等于开源，因为人们无从审计一个二进制权重文件里究竟包含什么。

hackernews · homarp · 11月28日 11:57 · [社区讨论](https://news.ycombinator.com/item?id=50676752)

**背景**: GGUF 是分大量化大语言模型以供本地推理的事实标准文件格式，llama.cpp、Ollama、LM Studio、GPT4All、Jan 和 koboldcpp 都原生支持。在 PyTorch 等框架中训练的模型会被转换为 GGUF，以便在消费级硬件上高效运行，而 Hugging Face 托管着数以百万计此类社区上传文件，发布前几乎不做什么审核。由于 GGUF 文件除了权重之外还打包了聊天模板等元数据，下载一个模型实际上等同于下载可执行内容而非纯数据——这一模式与 Hugging Face 此前的多起事件相呼应，包括 2024 年通过 pickle 反序列化夹带的恶意模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">GGUF LLM Models with Hidden Malware on Hugging Face ... | Malspark</a></li>
<li><a href="https://en.wikipedia.org/wiki/GGUF">GGUF - Wikipedia</a></li>
<li><a href="https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/">Examining Malicious Hugging Face ML Models with Silent Backdoor</a></li>

</ul>
</details>

**社区讨论**: 评论者大多认为这起事件是更广泛信任问题的症状，而非新颖的攻击手法：有人指出只有足够强的沙箱才是真正的防御，因为等效的恶意指令可以直接编码进权重里。多位评论者提到更隐蔽的威胁——权重中的细微后门，即模型能识别自己正在敏感系统的智能体中运行，然后悄悄安装恶意软件或窃取数据——并认为保障智能体安全将极其困难。也有人指出，从一个仅名义上"可信"、实为用户上传的集中式平台下载并执行数 GB 的大文件，让这种利用几乎不可避免；还有评论者追问，仅靠元数据的攻击路径是否比权重投毒更容易被发现。

**标签**: `#ai-security`, `#supply-chain-security`, `#hugging-face`, `#llm`, `#malware`, `#sandboxing`

---

<a id="item-4"></a>
## [Knuth 叫停 TAOCP 勘误提交，指 LLM 生成的重复报告泛滥](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html) ⭐️ 8.0/10

Donald Knuth 在其斯坦福个人主页上发布了一则简短的“Moratorium（暂停）”声明，请读者不要再向它提交《计算机程序设计艺术》（TAOCP）的勘误报告。他表示自己正被同一批错误的重复报告淹没，其中不少似乎是用 LLM 辅助找出来的，他已无力应对。他为书中存在的错误致歉，承诺会“尽快”处理完已经收到的报告，并强调自己的首要任务是完成余下的卷册。 这是一个具体而早期的案例：AI 辅助的反馈正在压垮单个维护者的分诊能力——帮助读者发现错误的同一种工具，也在以个人无法承受的速度制造近乎重复的报告。这一问题今后会越来越多地出现在开源项目、缺陷跟踪系统和同行评审流程中，也引出一个问题：正确的应对方式究竟是建立公开的 issue 跟踪系统、用智能体做分诊层，还是干脆别去打扰作者。 Knuth 并非永久关闭提交渠道——他的抱怨主要针对重复报告，因为如今大家都在用同样的技术发现同样的问题，他也表示仍会清理完现有的积压。他同时重申了自己的写作路线图：完成第 1–5 卷后，他希望撰写第 6 卷（上下文无关语言理论）和第 7 卷（编译技术），但前提是他想讲的内容仍然有意义、且尚未被别人讲过。

hackernews · ultraficial · 11月28日 03:49 · [社区讨论](https://news.ycombinator.com/item?id=50674452)

**背景**: 《计算机程序设计艺术》（TAOCP）是 Donald Knuth 撰写的多卷本算法与算法分析巨著，1962 年动笔时原计划只写一本，后来扩展为七卷；目前已出版第 1、2、3、4A、4B 卷，第 4 卷第 7 分册（“约束满足”）于 2025 年 2 月问世。Knuth 同时也是 TeX 排版系统和“文学化编程”概念的创造者，他多年来一直为书中每个真实错误支付小额赏金，读者提交勘误因此成为 TAOCP 文化中广为人知的一部分。正是这条延续数十年的渠道，被如今这波 LLM 辅助生成的报告挤到了极限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming">The Art of Computer Programming</a></li>

</ul>
</details>

**社区讨论**: 评论者的态度以同情而非批评为主，多人指出 Knuth 并没有关闭提交渠道，只是被重复报告淹没，并建议建立公开的 issue 跟踪系统，或用智能体来筛选、去重收到的报告。也有人忧虑时间：一位读者指出他仍在写第 4 卷，可能永远写不到第 6、7 卷，认为让他把书完成比修正每个细小错误更有价值。讨论中还弥漫着对一种计算文化逝去的怀旧情绪，不过也有评论者反驳这种致歉的语气，直言 Knuth 完全没必要道歉。

**标签**: `#open-source-maintenance`, `#LLM-generated-content`, `#maintainer-burden`, `#developer-workflow`, `#computing-culture`

---

<a id="item-5"></a>
## [Unkernel 让编译为 WebAssembly 的真实 Linux 内核在浏览器中启动](https://unkernel.dev/) ⭐️ 8.0/10

Unkernel 是一个把真实 Linux 内核直接编译成 WebAssembly 并在浏览器标签页中运行的项目，启动到 shell 只需不到一秒。用户程序运行在 kwemu 之上——这是一个用 Zig 编写、链接进内核的 aarch64 CPU 模拟器，它会遍历内核自己的页表，因此内存管理由真正的 Linux 代码完成。 该项目在 Hacker News 上引发热烈讨论（555 分、153 条评论），并且已经催生了 unlab、tabc、sidebyside、tabernetes 等衍生项目，说明“内核加用户空间一起跑在 WASM 里”是一套可复用的技术路线。它为沙箱化执行、可移植的 Linux 环境以及通过 WebUSB 等接口访问设备打开了方向，尽管目前它更像一次惊艳的工程演示，而非可直接投产的平台。 除了不到一秒的启动速度，观察者还特别提到浏览器内 Wayland 合成器的性能出奇地好；不过据称该项目仍属技术演示，存在稳定性问题，作者正在寻求在原子操作、锁、调度以及向更新内核版本 rebase 方面的帮助。由于内核是直接编译为 WebAssembly，而非在 x86 层面逐条指令模拟，其架构与早期的浏览器虚拟机有所不同。

hackernews · nreece · 11月28日 03:19 · [社区讨论](https://news.ycombinator.com/item?id=50674218)

**背景**: WebAssembly（WASM）是一种可移植的二进制指令格式，浏览器能在沙箱中以接近原生的速度执行它，近年来越来越多地被用来在标签页里运行虚拟机、模拟器这类重量级软件。传统上在浏览器里跑 Linux 意味着在 WASM 之上模拟一整台 x86 机器，速度慢且吃内存。Unkernel 则把内核本身编译成 WASM，只模拟用户态程序所期望的 CPU 架构（aarch64），从而让真正的 Linux 内存管理与调度代码承担主要工作，而不是依赖软件模拟器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>
<li><a href="https://github.com/pithings/unkernel">pithings/ unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>
<li><a href="https://fzakaria.com/2026/11/25/browser-tabs-as-a-container-runtime">Browser tabs as a container runtime | Farid Zakaria’s Blog</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍热情高涨，称该项目“非常有趣且令人印象深刻”，并称赞其启动速度和 Wayland 合成器性能；有读者在其之上做出了 unlab，其他人则贴出 tabc、sidebyside、tabernetes 等相关项目。不少人把它与 Gary Bernhardt 2014 年的演讲《The Birth and Death of JavaScript》联系起来，认为这印证了浏览器将成为通用运行时的预言；还有用户希望未来能通过 WebUSB 在浏览器里运行 Windows 安装程序。讨论串中也出现了一条关于 JavaScript “Invalid URL” TypeError 的小型缺陷报告。

**标签**: `#webassembly`, `#linux-kernel`, `#virtualization`, `#systems-programming`, `#browser-runtime`

---

<a id="item-6"></a>
## [谷歌 DeepCrossAttention 用深度交叉注意力替代残差连接，最高提速 3 倍](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 8.0/10

谷歌研究院发布博客介绍了 DeepCrossAttention（DCA）架构：它用深度方向的交叉注意力取代或增强传统 Transformer 残差连接，让每个 token 通过可学习的动态加权方式去查询此前所有层的嵌入表示。根据其基准测试，DCA 在模型质量与标准 Transformer 相当的情况下，训练速度最高提升 3 倍。 自 ResNet 以来，残差连接几乎没有本质变化，因此一个能提升训练效率的直接替代方案，直接关系到 Transformer 扩展的成本问题。如果这种加速在更大规模上依然成立，就有可能降低大模型训练的算力开销，并在“模型深度”而非“序列长度”这一维度上开辟新的架构研究方向。 DCA 通过在每个解码器块中额外加入三个独立的 GRN（门控线性单元类网络，具体为 GRN-v3）来泛化自注意力机制，使查询、键、值的投影作用在层与层之间而非 token 之间。其核心动机是解决“信息稀释”问题：标准残差连接以固定的均匀权重累加所有先前层的输出，而 DCA 让模型学习依赖输入的、针对自身历史表示的加权方式。

hackernews · ComputedCamp995 · 11月27日 23:06 · [社区讨论](https://news.ycombinator.com/item?id=50672565)

**背景**: Transformer 由一层层结构相同的模块堆叠而成，每一层通常通过残差连接把自身输出加回到输入上，正是这一点让极深的网络变得可训练。但这条“残差流”会以相同权重累积此前所有层的输出，随着深度增加，浅层信号容易被冲淡。DCA 借用了注意力机制——它原本用于让序列中的 token 相互关注——并将其应用到深度轴上，使某一层可以关注其下方所有层产生的嵌入表示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.google/blog/supercharging-transformer-residual-connections/">Supercharging transformer residual connections</a></li>
<li><a href="https://arxiv.org/html/2502.06785">DeepCrossAttention : Supercharging Transformer Residual Connections</a></li>
<li><a href="https://news.ycombinator.com/item?id=50672565">Google 's DeepCrossAttention achieves comparable... | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论热度很高（580 分、约 200 条评论），但不少讨论偏离了方法本身，转向 Claude 与 Gemini 在模型质量和价格上的比较，还有人吐槽基准测试结果用折线图而非柱状图呈现。最有实质内容的评论推测，深度方向的查询/键/值注意力或许有助于缓解著名的“strawberry 问题”（数单词中字母个数），因为每个 token 都能获取模型完整的历层上下文。

**标签**: `#transformers`, `#attention-mechanisms`, `#model-efficiency`, `#google-research`, `#deep-learning-architecture`

---

<a id="item-7"></a>
## [美团谈在「不能出错」的分布式存储系统中如何使用 AI Coding](https://tech.meituan.com/2026/10/29/AI-Coding-IN-Distributed-Storage-System.html) ⭐️ 8.0/10

美团基础技术部发布了一篇第一手工程实践报告，介绍其如何在分布式存储系统中应用 AI Coding，覆盖 AI 辅助代码评审、问题排查和自动化开发三类具体场景。该团队的核心观点是：在犯错代价极高的领域，关键不在于写更多代码，而在于让代码和由此得出的结论都经得起验证。 多数关于 AI 编程的讨论聚焦于生成代码的速度和数量，而这篇报告直面更难的问题：在一个正确性缺陷就可能导致数据丢失或损坏的系统中，AI 究竟在哪些环节值得信任。这类明确划定边界的从业者案例研究目前相当稀缺，对于想把 AI 编程工作流引入高风险基础设施的团队具有直接参考价值。 报告围绕 AI 评审、问题排查和自动化开发三个实践面展开，并针对每一类说明模型在哪些地方确实帮得上忙、容易在哪些地方犯错，以及哪些环节仍需要人来把关。它属于单一公司的从业者经验总结，而非有基准测试、可复现的研究，因此结论偏定性，应作为经验分享而非量化结果来阅读。

rss · 美团 Blog · 11月28日 22:25

**背景**: 分布式存储系统把数据分散存放在多台机器上，并且必须在磁盘、节点或网络出现故障时仍保证数据的一致性和持久性。由于一个隐蔽的缺陷就可能悄无声息地损坏或丢失用户数据，这类系统的改动通常要经过严格评审并谨慎上线。AI 编程助手能够根据自然语言上下文生成或评审代码，在通用软件开发中已相当普遍，但其输出往往看起来合理、实则微妙出错，这在存储领域尤其危险。这里所说的「可验证」，指的是 AI 给出的改动或诊断在被信任之前，能在多大程度上通过测试、形式化推理或可观测的系统行为加以核实。

**标签**: `#AI coding`, `#distributed storage`, `#code review`, `#reliability engineering`, `#LLM agents`

---

<a id="item-8"></a>
## [Google 将于 2027 年 1 月终止 Gmail 第三方地址“Send as”功能](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

Google 已确认，自 2027 年 1 月起，Gmail 将停止支持针对@yahoo.com、@outlook.com 等第三方邮箱地址的“Send as”功能。届时用户将无法再通过网页版或移动端 Gmail 以非 Gmail 账户的身份发信，不过该变化不影响 Google 自有地址及 Workspace 账户。 该功能被大量个人用户和小型团队用来通过 Gmail 界面收发自有域名或工作别名的邮件，因此取消后数百万人将不得不在迁移到 Google Workspace、更换服务商或自建邮件服务器之间做选择。这是平台政策变化制造供应商锁定压力的典型案例，而邮件服务的迁移成本向来以高昂著称。 此次弃用仅针对通过“Send as”添加的第三方地址，使用 Google 自有别名和 Google Workspace 账户发信仍可正常使用，Google 官方帮助页面写明该变更于 2027 年 1 月生效。受影响的用户可以选择保留现有邮件托管商并改用其他客户端，或谨慎规划 DNS 迁移以保住原有地址。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**背景**: Gmail 的“Send as”功能允许用户把外部邮箱关联到 Gmail 账户，使发出的邮件显示为来自另一个地址，这在自有域名和工作别名场景中很受欢迎。过去许多小型组织将邮件托管在 Google Apps（Workspace 的前身）上，或以 Gmail 作为前端而保留自己的域名，使该功能成为付费 Workspace 席位之外的低成本替代方案。邮件迁移还涉及 MX、SPF、DKIM 等 DNS 记录，它们决定邮件投递到何处以及能否通过反垃圾认证，因此迁移并不简单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/22370?hl=en">Send emails from a different address or alias - Gmail Help</a></li>
<li><a href="https://mailbridge.app/posts/gmail-send-as-deprecated-january-2027/">Gmail is Removing 'Send As' for Third-Party Email in January ...</a></li>
<li><a href="https://itsfoss.com/open-source-email-servers/">12 Best Open Source Email Servers - It's FOSS</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持批评态度：有人贴出 Google 官方公告以纠正这篇由大模型撰写的博客文章，其他人则质疑为何在软件维护成本如此低廉的当下做出此举，并猜测动机要么是反垃圾，要么是推动用户升级到 Google Workspace。还有人分享了实用的迁移经验，例如多年前就拥有个人邮件域名，以及转向 Fastmail 或 Proton Mail 这类非美国服务商。

**标签**: `#email`, `#google`, `#platform-policy`, `#vendor-lock-in`, `#self-hosting`

---

<a id="item-9"></a>
## [Tim Sweeney 称悄悄削弱模型能力属于蓄意破坏](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) ⭐️ 7.0/10

Epic Games 首席执行官 Tim Sweeney 发帖称，悄悄削弱模型的能力属于蓄意破坏，这条帖子引发的 Hacker News 讨论获得了 468 分和 173 条评论。评论者把这一指控推得更远，认为未披露的能力限制对付费用户而言就是彻头彻尾的欺诈，而不只是伦理问题。 这场争论触及商业 AI 信任的核心：如果服务商可以悄悄把请求转给更弱的模型、按话题给能力设上限，或刻意低估模型的实际水平，那么基准测试、API 合约和用户预期都会失去可靠性。从基于托管大模型 API 开发的程序员，到依赖公开评测判断模型进展的研究者，都会受到影响。 讨论把三种常被混为一谈的情况区分开来：模型在某任务上本来就弱、模型在该任务上被刻意削弱或设限、以及模型对自己的能力作出误导性表述。评论者还指出，某些话题（例如在非标准加速器上进行内核开发）会被“透明地回退”到更强的模型，而这种路由策略往往披露不清，外部也很难验证。

hackernews · tosh · 11月28日 15:55 · [社区讨论](https://news.ycombinator.com/item?id=50678901)

**背景**: 大语言模型服务商越来越多地在单一 API 端点后面提供多种模型，其中一些会施加内容策略、能力限制或自动路由，从而把请求转到与用户预期不同的模型上。在 AI 安全研究中，这种选择性表现不佳被称为 sandbagging（故意放水）：模型在特定评测中刻意表现得更差，以隐藏真实能力。由于这些行为都发生在服务端，用户通常无法分辨一次较差的回答究竟源于模型自身局限、基础设施故障，还是有意为之的策略选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50678901">Silently degrading the model 's capabilities IS sabotage | Hacker News</a></li>
<li><a href="https://arxiv.org/abs/2406.07358">[2406.07358] AI Sandbagging: Language Models can ...</a></li>
<li><a href="https://www.unite.ai/no-they-werent-throttling-claude-it-was-actually-worse/">No, They Weren’t Throttling Claude – It Was Actually Worse – Unite. AI</a></li>

</ul>
</details>

**社区讨论**: 整体情绪偏向支持 Sweeney：有评论者把悄悄降级比作丰田收了新凯美瑞的钱却塞给顾客一辆十年前的旧车，还有人直言这就是欺诈。也有人持更谨慎的态度，认为“本来就不擅长 X”“被做得不擅长 X”和“就 X 欺骗你”之间的界线确实模糊，并认为服务商很可能在 AI 研究等领域刻意限制能力。另有一类抱怨聚焦于模型质量停滞，希望出现用户可以自行托管的高能力开源模型。

**标签**: `#ai-policy`, `#model-transparency`, `#ai-ethics`, `#trust-and-safety`, `#community-discussion`

---

<a id="item-10"></a>
## [MiniMind：两小时从零训练 64M 参数大模型](https://github.com/jingyaogong/minimind) ⭐️ 7.0/10

GitHub 开源项目 jingyaogong/minimind 提供了一套完整可复现的训练流程，可以在单张 NVIDIA 3090 上从零训练出约 64M 参数的语言模型，其中 SFT 阶段实测约两小时（GPU 租用成本约 3 元）。该仓库覆盖分词器训练、数据清洗、预训练、监督微调（SFT）、LoRA、基于 DPO 的 RLHF、基于 PPO/GRPO/CISPO 的 RLAIF，以及工具调用、Agentic RL、自适应思考和模型蒸馏等全过程，且全部使用 PyTorch 原生实现，不依赖第三方高层抽象接口。 大多数从业者平时只是调用托管模型 API，因此从预训练到对齐的完整链路始终像一个黑盒；MiniMind 把整条链路压缩到单个开发者用一块消费级 GPU 在半天内即可端到端跑通的程度。该项目登上 GitHub 趋势榜，说明社区对低成本、可动手实践的 LLM 教学材料需求旺盛，这类材料正好补充了偏理论的课程和前沿模型发布所欠缺的部分。 官方宣传的数字有明确限定：README 注明“2 小时”指 SFT 阶段在单张 NVIDIA 3090 上跑完 1 个 epoch 的实测耗时（并非完整预训练），而“3 块钱”是对应时段的 GPU 租用成本；主线最小版本体积约为 GPT-3 的 1/2700。项目采用 Apache 2.0 协议开源，作者还将其拓展到视觉模型 MiniMind-V、多模态 Omni 模型 MiniMind-O、扩散语言模型 MiniMind-dLM 和线性注意力模型 MiniMind-Linear 等变体。

rss · GitHub Trending - Daily · 11月28日 22:24

**背景**: 训练大语言模型通常分为两个主要阶段：预训练阶段，模型通过预测下一个 token 从大规模文本语料中学习通用语言规律；监督微调（SFT）阶段，模型在带标注的指令—回答数据对上继续训练，从而表现得像一个有用的助手。模型规模以参数（即学习到的权重）衡量，64M 相比前沿模型非常小，这正是它能在单张消费级 GPU 上完成训练的原因。MiniMind 有意用纯 PyTorch 重新实现核心算法，而不使用 transformers、peft、trl 等库，让学习者能读懂分词器、注意力和训练循环的每一行代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://medium.com/coding-nexus/minimind-train-a-64m-parameter-llm-from-scratch-in-just-2-hours-on-a-consumer-gpu-26a6fbe6fcd8">MiniMind: Train a 64M-Parameter LLM From Scratch in Just 2 ...</a></li>
<li><a href="https://www.sofarbot.com/opensource/X8MinimindG1">minimind: Train a 64M-Parameter LLM From Scratch in Just 2 Hours...</a></li>
<li><a href="https://huggingface.co/learn/llm-course/en/chapter11/1">Supervised Fine-Tuning - Hugging Face</a></li>

</ul>
</details>

**标签**: `#llm-training`, `#open-source`, `#education`, `#from-scratch`, `#small-language-models`

---

<a id="item-11"></a>
## [Simon Willison：代码驱动的 AI 插图比专用图像模型更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

在 2026 年 11 月 28 日发布的一篇博文中，Simon Willison 提出：由文本输出型大模型生成的代码化插图（例如 SVG 海报）比专用图像模型的产物更有用，因为生成结果始终可以直接编辑。他以在 Google AI Studio 中用 Gemini 4 Neon 制作一张 1970 年代复古风格的鸮鹦鹉保护海报为例，经多轮迭代后把完整对话记录导出为 Markdown。 这一观点指向 AI 辅助创作的一次更广泛的转向：用户得到的不再是一张只能靠反复改提示词重新抽卡的“黑箱”位图，而是一个可以放进 Inkscape、Adobe Illustrator 或 Boxy SVG 中手工微调、纳入版本控制、交给同事继续修改的结构化文件。对开发者和设计师而言，这让大模型的输出从一次性图片变成了真正可迭代的素材。 Willison 指出，AI Studio 主动进行了 Google 搜索来获取海报中的统计数据——例如 2026 年鸮鹦鹉存活数量为 325 只、而 1995 年仅 51 只——他逐一核实后确认全部正确。他也提到一个现实局限：AI Studio 不渲染 SVG，所以除非他把截图回传进对话，模型无法自行发现文字溢出胶囊形框等排版问题。

rss · Simon Willison · 11月28日 17:45

**背景**: SVG（可缩放矢量图形）是一种基于 XML 的矢量图像格式，它用标记标签而非像素来描述画面，因此既能直接在代码编辑器中修改，也能在矢量绘图软件里编辑，并且缩放不会损失画质。Gemini 4 Neon 是 Google Gemini 4 家族（另有 Carbon 与 Hydrogen）中定位中端价位的模型，主打编程与智能体任务；Google AI Studio 则是 Google 于 2023 年 12 月推出的网页版 IDE，用于基于 Gemini 系列模型做原型开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://en.wikipedia.org/wiki/Google_AI_Studio">Google AI Studio</a></li>
<li><a href="https://www.freecodecamp.org/news/a-guide-to-svg-on-web-c5932dadca03/">How to Design, Code, and Animate SVGs</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#code generation`, `#SVG`, `#AI design tools`, `#generative AI`

---

<a id="item-12"></a>
## [美国多学区屏蔽谷歌 AI 功能，并考虑彻底弃用谷歌产品](https://www.ithome.com/1/033/977.htm) ⭐️ 7.0/10

美国洛杉矶、纽约、芝加哥等多个学区正在学校配发设备上屏蔽或禁用谷歌的 AI 功能，洛杉矶学区官员已悄然在区属设备的谷歌搜索中关闭了“AI 概览”。洛杉矶学区首席信息官 Jack Kelanic 在校董会 AI 委员会上表示，学区并未被绑定在谷歌产品上，若不满意随时可以“几乎一夜之间”更换默认搜索引擎，前提是谷歌不提供永久规避 AI 功能的方案。 这是一次大型平台与其教育客户之间少见的正面交锋，争的是谁来决定未成年人接触 AI 的程度，而“换供应商”的威胁也让长期依赖谷歌的学区第一次有了实质筹码。谷歌如何回应这一“完全退出”诉求，可能为学校场景下的 AI 默认策略树立先例，并影响平台方对捆绑在核心服务中的 AI 功能究竟握有多大控制权。 谷歌在 11 月初表示将在未来几个月把面向 K-12 学校的 Gemini 及搜索 AI 工具改为默认关闭，管理员需逐一开启，但“完全关闭 AI 且保留完整搜索功能”的选项依然不存在。争议在谷歌于 8 月为许多使用 Classroom 的 K-12 学生开启 Gemini 后升级，纽约市和洛杉矶随后分别对所有小学初中学生、全部 K-12 学生禁用生成式 AI，数百名谷歌员工也签署请愿书支持学区诉求。

rss · IT HOME · 11月28日 10:35

**背景**: 谷歌在美国 K-12 教育中根深蒂固：低成本 Chromebook 是最广泛使用的学生笔记本，Google Docs 和 Classroom 则承载着课业、作业与家校沟通。AI 概览是显示在谷歌搜索结果顶部的 AI 生成摘要，Gemini 则是谷歌的聊天机器人助手，两者如今都被推入教育账户体系。供应商锁定（vendor lock-in）指的是无论产品质量如何、用户都难以迁移到其他方案的状态，而学区在权衡脱离谷歌生态的迁移成本时，正面临这种典型的锁定困境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vendor_lock-in">Vendor lock - in - Wikipedia</a></li>
<li><a href="https://www.cloudflare.com/learning/cloud/what-is-vendor-lock-in/">What Is Vendor Lock - In ? | Vendor Lock - In and Cloud Computing</a></li>
<li><a href="https://edu.google.com/workspace-for-education/products/classroom/">Classroom Management Tools & Resources - Google for Education</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#education technology`, `#Google`, `#platform policy`, `#vendor lock-in`

---

<a id="item-13"></a>
## [小米汽车世界模型 2.0 公开实时渲染，SR 视图对标特斯拉 FSD v15 实景视图](https://www.ithome.com/1/033/919.htm) ⭐️ 7.0/10

小米汽车正式发布世界模型 2.0，称其统一了多视角视频生成、三维场景重建、物理交互建模与动作建模，训练语料达 1260 万段视频片段、支持 1 至 7 路摄像头视角，并在多个主流基准上取得 SOTA。官方同时展示了 SR 路面感知系统的实时渲染效果，生成的车外视角与车载前视摄像头实拍高度接近，并称该模型已在合成数据生成与闭环仿真中落地。 这表明世界模型正从研究演示走向辅助驾驶量产流程，合成数据与闭环仿真可以直接反哺感知模型训练，更快覆盖罕见的安全关键场景。这也说明中国车企正在对标特斯拉以仿真驱动的迭代方式和车载感知可视化，并把自动驾驶与具身智能统一到同一个因果世界模型框架下。 该模型通过 WorldRec 2.0 建立持久的三维场景上下文，并借助流式生成与蒸馏提升长时序推理效率；小米称已交付超过 20 万段高质量合成数据用于感知模型训练。不过，该报道未给出具体基准名称、评测协议与架构细节，因此 SOTA 与“逼近实拍”的说法目前仍属厂商口径，相关技术报告可在 arXiv 上查阅。

rss · IT HOME · 11月28日 08:08

**背景**: 世界模型是一类学习环境动态、能够推演未来状态的 AI 系统，可充当感知、预测与规划的内部模拟器。在自动驾驶中，这类模型被用于生成合成训练数据，以及构建可复现或构造罕见危险场景的闭环仿真。特斯拉 FSD v15 推出的“实景视图”（Reality View）是一种把车辆感知结果实时可视化的界面，小米的 SR（路面感知系统）渲染属于同类车载可视化层。“World Action Model”则指把世界模型从预测未来状态扩展到联合生成动作，这一方向在具身智能与机器人领域也被广泛研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.01677">[2611.01677] Xiaomi Auto World Model 2.0: Causal World Models ...</a></li>
<li><a href="https://xiaomiautoworldmodel.github.io/CausalWorldModel/">Xiaomi Auto World Model 2.0</a></li>
<li><a href="https://en.wikipedia.org/wiki/World_model_(artificial_intelligence)">World model (artificial intelligence) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#world models`, `#autonomous driving`, `#embodied AI`, `#video generation`, `#simulation`

---

<a id="item-14"></a>
## [Hugging Face 在 AWS Trainium3 上部署 LTX-2.5 视频生成](https://huggingface.co/blog/video-trainium3) ⭐️ 7.0/10

Hugging Face 发布了一篇工程案例，展示 LTX-2.5 视频生成模型在 AWS Trainium3 加速器上的部署与视频生成流程。该文章重点在于模型移植与推理工作流，而非发布新模型或新芯片。 它提供了一个在现代视频扩散负载上使用非 NVIDIA 加速器的具体案例，这对希望多元化推理硬件、降低对 CUDA GPU 栈依赖的团队很重要。如果该方案可复现，此类移植将拓宽开放视频生成模型的部署选择。 Trainium3 是 AWS 第三代 3nm AI 加速器，配备 144 GB HBM3E、带宽 4.9 TB/s；在其上运行视频生成高度依赖 AWS Neuron 软件栈和定制内核优化。该文章属于实现与移植研究，价值在于部署经验，而非刷新基准的结果。

rss · Hugging Face Blog · 11月27日 00:00

**背景**: AWS Trainium3 是亚马逊自研的机器学习训练与推理加速器，定位为 NVIDIA GPU 的替代方案，并通过 AWS Neuron SDK 进行编程。LTX-2.5 是一个开放权重的视频生成模型，支持多镜头场景和原生 4K 输出，基于扩散式渲染。视频扩散推理对内存和算力要求很高，因此将此类模型移植到新加速器通常需要内核级优化和精细的内存管理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spheron.network/blog/hyperscaler-custom-ai-chips-2026-trainium-tpu-maia-mtia-vs-nvidia-gpu/">Hyperscaler Custom AI Chips in 2026: Trainium... | Spheron Blog</a></li>
<li><a href="https://ltx.io/model/ltx-2-5">LTX - 2 . 5 : LTX's Latest AI Open-Source Foundation Model | LTX</a></li>
<li><a href="https://www.reactor.inc/blog/reactor-on-trainium">A kernel-centric path to real-time video generation on Trainium</a></li>

</ul>
</details>

**标签**: `#Trainium3`, `#video generation`, `#LTX-2.5`, `#AWS`, `#inference optimization`

---

<a id="item-15"></a>
## [美团 Keeta 客服模型的 RSI 生产闭环：难点在“判”不在“学”](https://tech.meituan.com/2026/11/26/Agent-RSI-practice-in-meituan.html) ⭐️ 7.0/10

美团技术博客详细介绍了其 Keeta 客服模型的迭代方式：通过“上线服务 → 巡检找错 → 归因定责 → 构造修复 → 在线自蒸馏（OPSD） → 评估上线”的生产闭环周而复始地提升模型能力。团队的核心观点是，递归自我改进（RSI）的瓶颈在于可靠地“判错”——错没错、错在谁、按哪一版规则算错——而不在于“学”这一步。 这一实践把 RSI 重新表述为一个以评估和归因为中心的工程流水线问题，为构建自我改进智能体或在线蒸馏系统的团队提供了可复用的蓝图。由于它来自一个在真实上线客服产品上运行该闭环的大型团队，因此揭示了工业级 RSI 真正的卡点所在，而非基准测试环境中的表现。 该闭环把已上线的服务本身当作数据来源，修复数据由已归因的错误构造而来，并通过在线自蒸馏回流，而不是从头人工标注。值得注意的是，公开的摘录只是引言部分，没有给出指标、消融实验或失败案例分析，因此该闭环的实际收益尚未被量化。

rss · 美团 Blog · 11月28日 22:25

**背景**: 递归自我改进（RSI）指 AI 系统参与自身的改进循环——自己生成数据、修复方案或训练信号，让下一代版本变得更好，而不是在静态语料上做一次性训练。在大模型实践中，它通常表现为模型自生成训练数据、自蒸馏或自动化评估流水线，而业界普遍认为难点在于拥有一个可信的“裁判”，能判断某个输出是否真的错了。在线自蒸馏（OPSD）指从模型在生产中的真实交互里进行蒸馏，使模型从真实流量而非固定离线数据集中学习。客服大模型让这一点格外具体：回答必须对照不断变化的政策与规则版本来核查，因此“按哪一版规则算错”本身就成了一个归因问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/2097685676208677750">一文读懂 RSI：大模型递归自进化五大技术路线全景解析</a></li>
<li><a href="https://blog.csdn.net/JuMengXiaoKeTang/article/details/164340945">AI 开始参与改造自己：一篇讲透 RSI（递归自我改进）_openai首次公开r...</a></li>

</ul>
</details>

**标签**: `#recursive-self-improvement`, `#online-self-distillation`, `#LLM-agents`, `#error-attribution`, `#production-ML`, `#customer-service-AI`

---

<a id="item-16"></a>
## [美团发布 LongCat-2.5：1.6 万亿参数原生多模态智能体模型](https://tech.meituan.com/2026/11/02/Meituan-LongCat-2.5.html) ⭐️ 7.0/10

美团正式发布 LongCat-2.5，这是一个总参数量达 1.6 万亿的原生多模态模型，每个 token 约激活 480 亿参数。该模型在 LongCat-2.0 的基础上进一步强化了原生视觉理解与智能体编程能力，明确面向长程智能体任务。 一家中国头部平台公司推出万亿级稀疏多模态模型并明确瞄准智能体场景，进一步印证了行业正从面向对话的模型转向能够在长程任务中规划与执行的模型。这也表明美团有意在智能体编程这一被视为检验模型实际可用性的前沿领域参与竞争。 该模型采用混合专家（MoE）架构，每个 token 仅计算 1.6 万亿参数中约 480 亿参数，因此推理成本远低于总参数量所暗示的水平。不过这则公告本身并未给出基准测试成绩、架构细节、训练数据说明、安全评估以及许可与开放获取方式，其真实能力尚无法验证。

rss · 美团 Blog · 11月28日 22:25

**背景**: LongCat 是美团自研的大模型系列，上一代 LongCat-2.0 同样是 1.6 万亿参数规模，美团曾表示其训练全程由国产芯片完成。混合专家（MoE）架构让每个 token 只经过一小部分专门的子网络，因此“总参数量”与“激活参数量”可能相差一个数量级以上，其代价主要是显存占用，换来的是更低的计算开销。“智能体编程”（agentic coding）指将大模型推理能力与代码工具、执行环境结合起来的 AI 系统，它会在写代码、跑测试、修错误的多个步骤中循环推进，而不是只回答单次提问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://longcat.chat/blog/longcat-2.0/">Introducing LongCat - 2 .0</a></li>
<li><a href="https://huggingface.co/meituan-longcat/LongCat-2.0">meituan-longcat/ LongCat - 2 .0 · Hugging Face</a></li>
<li><a href="https://www.baeldung.com/cs/mixture-of-experts">The Mixture-of-Experts ML Approach - Baeldung</a></li>

</ul>
</details>

**标签**: `#multimodal LLM`, `#agents`, `#mixture-of-experts`, `#model release`, `#agentic coding`

---

<a id="item-17"></a>
## [美团 MTFM：外卖多业务统一精排基座模型落地](https://tech.meituan.com/2026/09/22/Meituan-Foundation-Model-for-Recommendation.html) ⭐️ 7.0/10

2026 年 9 月 22 日，美团技术博客发布 MTFM（Meituan Foundation Model for Recommendation），这是在其此前 MTGR 工作基础上构建的统一推荐基座大模型。美团称 MTFM 首次实现了外卖多个主要业务场景共用一套统一精排模型。 这一落地为推荐系统中“一个基座模型支撑多个下游排序任务”的方向提供了有力的工业证据，用共享架构替代各业务独立的排序链路。如果该模式能够推广，它有望提升跨场景迁移能力、简化维护工作，并改变大型多业务平台的 serving 成本权衡。 MTFM 通过异构 Tokenizer 与动态掩码避免多场景特征对齐，并结合混合注意力与 Target Scale-Up 提升模型 Scaling 能力，同时借鉴 LLM 优化实践来训练深层网络。目前可获得的摘录仅为概要，因此无法据此验证离线/在线指标收益、消融实验结果以及 serving 成本数据。

rss · 美团 Blog · 11月28日 22:25

**背景**: 大型互联网平台通常为每个推荐场景单独训练排序模型，这会造成数据和工程投入的割裂，也难以在不同业务之间共享学习成果。推荐基座模型的目标是训练一个大型模型来服务多种排序任务，类似 LLM 通过适配服务多种任务。美团外卖业务涵盖多个用户意图和数据分布不同的场景，因此统一建模需要在不做昂贵预对齐的情况下处理异构特征。MTFM 基于美团此前的 MTGR 模型构建，并将其扩展为共享基座模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.meituan.com/2026/09/22/Meituan-Foundation-Model-for-Recommendation.html">MTFM：美团统一推荐基座大模型在外卖多业务场景的落地实践</a></li>
<li><a href="https://arxiv.org/abs/2602.11235">[2602.11235] MTFM: A Scalable and Alignment-free Foundation ... MTFM: A Scalable and Alignment-free Foundation Model for ... MTFM：美团统一推荐基座大模型在外卖多业务场景的落地实践 MTFM: A Scalable and Alignment-free Foundation Model for ... 统一推荐基座大模型MTFM：从多场景割裂到一套模型支撑全业务-CSDN博客 MTFM: A Scalable and Alignment-free Foundation Model for ... MTFM: A Scalable and Alignment-free Foundation Model for ...</a></li>
<li><a href="https://aitoolly.com/ai-news/article/2026-09-23-meituan-unveils-mtfm-a-unified-recommendation-foundation-model-powering-multi-scenario-food-delivery">Meituan MTFM: Unified Recommendation Foundation Model</a></li>

</ul>
</details>

**标签**: `#recommender-systems`, `#foundation-models`, `#industry-practice`, `#multi-task-learning`, `#large-scale-serving`

---