---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 474 条内容中筛选出 25 条重要资讯。

---

1. [SGLang 发布 v1.0.1：迈入 1.0 里程碑，2256 个 PR 与广泛新模型支持](#item-1) ⭐️ 8.0/10
2. [SpaceX 星舰第 16 次试飞首次实现助推器与飞船双重回收](#item-2) ⭐️ 8.0/10
3. [Claude 未经“Defense Access”认证拒绝完成自有网站 XSS 审计](#item-3) ⭐️ 8.0/10
4. [DeepSeek 开源面向 AI 负载的 3FS 分布式文件系统](#item-4) ⭐️ 8.0/10
5. [Claude Sonnet 5.6 与 Opus 5.6 发布，同期附带研究用途限制](#item-5) ⭐️ 8.0/10
6. [伯克利 AI 研究院提出“种群服务”：用推理算力实现持续学习](#item-6) ⭐️ 8.0/10
7. [Anthropic：研究人员转为管理 AI 智能体，尚无任何研究领域实现全自动](#item-7) ⭐️ 8.0/10
8. [Linux 7.4 发布：近 2.4 万个变更集创纪录](#item-8) ⭐️ 8.0/10
9. [Ripple：面向 LLM 智能体的无监督递归自我改进框架](#item-9) ⭐️ 8.0/10
10. [针对恢复机制的提示注入攻击可逃过回滚与快照还原](#item-10) ⭐️ 8.0/10
11. [Skill2Env 将 3.4k 网络 Agent Skill 转化为 8k 可执行强化学习环境](#item-11) ⭐️ 8.0/10
12. [扩散模型采样查询复杂度被确定为 √d 级别](#item-12) ⭐️ 8.0/10
13. [ParaGen-Bench：首个神经网络参数生成基准测试发布](#item-13) ⭐️ 8.0/10
14. [布尔超立方体上半空间的近最优鲁棒学习](#item-14) ⭐️ 8.0/10
15. [混合引导（HyS）：通过矩阵循环状态控制混合语言模型](#item-15) ⭐️ 8.0/10
16. [NeuRender：将游戏引擎信号转换为照片级真实视频](#item-16) ⭐️ 8.0/10
17. [公共空间中的 LLM 机器人：真实交互很少是一对一的](#item-17) ⭐️ 8.0/10
18. [CrossWeight 攻击攻破协变变换隐私推理，并提出低秩缓解方案](#item-18) ⭐️ 8.0/10
19. [混合精度训练状态跨步泄漏差分隐私](#item-19) ⭐️ 8.0/10
20. [论文：供应链安全控制难以约束 LLM 智能体技能](#item-20) ⭐️ 8.0/10
21. [声明洗白：提示注入可让 AI 代理签出伪造的 OAuth 声明](#item-21) ⭐️ 8.0/10
22. [Mistral 推出 Discovery 计划，把前沿 AI 交到科学家手中](#item-22) ⭐️ 7.0/10
23. [Aurora Silicon 发布支持 Apple Silicon M1–M6 的 Linux 发行版测试版](#item-23) ⭐️ 7.0/10
24. [HN 热议：Anthropic 不断收紧的护栏正在侵蚀开发者信任](#item-24) ⭐️ 7.0/10
25. [Claude Opus 5.6 更新日志：数据留存默认开启](#item-25) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [SGLang 发布 v1.0.1：迈入 1.0 里程碑，2256 个 PR 与广泛新模型支持](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

sgl-project/sglang 团队发布了 v1.0.1，这是一个跨过 1.0 门槛的重要版本，汇总了来自 485 位贡献者的 2256 个 PR。发布说明列出了大量新增 LLM/VLM 模型的 Cookbook 支持（包括 Qwen4-35B-A3B、Mistral-Large-4、腾讯 Hy4、Amazon Ergo、Step-5-Preview 以及 NVIDIA Nemotron 3.5 系列），并新增了 rerank、diffusion 和 VLA 类模型条目。 跨入 1.0 意味着这个最流行的开源 LLM 推理服务引擎之一在 API 与成熟度上趋于稳定，这对把推理基础设施标准化、需要可预期升级路径的团队非常重要。新模型覆盖范围横跨 LLM、VLM、diffusion 与 VLA，也强有力地说明该项目相比于 vLLM 等竞品能更快跟上快速扩张的模型生态。 除模型支持外，发布说明还提到多项性能工作：以 `--training-free-loop` 让模型中间层在推理时重复运行，据称可使 gpt-oss-20b 在低推理强度下于 AIME 2025 提升 7.6 个百分点；DeepSeek-V4.1-Flash 在 AMD MI355X 上处理 128K token 提示的 prefill 约快一倍；GLM-5.3 在 8 张 B200 上吞吐提升 11%–19%；`--quantization nvfp4_online` 现可用于稠密模型，无需事先转换。需要注意：`sglang serve <model>` 的自动检测功能仍处于 alpha 阶段，该版本要求 PyTorch 2，升级命令需使用 `--prerelease=allow` 并指定 CUDA 13.4 的 PyTorch 源。

github · Fridge003 · 12月22日 05:08

**背景**: SGLang（Structured Generation Language 的缩写）是一个用于编程和部署大语言模型与多模态模型的开源框架，由与 LMSYS 相关的研究者提出，最初是把嵌入 Python 的结构化生成语言与高吞吐推理运行时结合起来。它以 RadixAttention 风格的前缀缓存著称，常与 vLLM、Ollama、llama.cpp 一起作为生产级推理引擎进行比较。在这一生态中，"Cookbook" 是文档中按模型整理的部署配方与启动配置集合，因此把某个模型加入 Cookbook 实际上意味着它已成为受支持、有文档的部署目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/SGLang">SGLang - Wikipedia</a></li>
<li><a href="https://www.sglang.io/">SGLang – Fast, Open-Source LLM & Multimodal Serving Framework</a></li>
<li><a href="https://www.netray.co/resources/sglang-vs-vllm-serving-comparison">SGLang vs vLLM : Serving Comparison 2026 | Netray</a></li>

</ul>
</details>

**标签**: `#llm-serving`, `#inference-engine`, `#open-source`, `#release`, `#model-support`

---

<a id="item-2"></a>
## [SpaceX 星舰第 16 次试飞首次实现助推器与飞船双重回收](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

2026 年 12 月 22 日，SpaceX 进行星舰第 16 次试飞（Flight 16），用发射塔的巨型“筷子”机械臂同时成功回收了 Super Heavy 助推器和 Ship 43 飞船，这是该项目历史上首次实现“双回收”。飞船在升空约 2.5 分钟完成热分离（hot-staging）后点燃 Raptor 发动机、与助推器干净分离，随后进入轨道并最终被塔臂捕获。 在发射塔上同时回收两级火箭，是实现快速、近乎免翻修复用的核心前提，而这种能力有望大幅降低进入太空的成本。它也是轨道推进剂加注的前提条件——那需要稳定的加油飞船发射节奏，为月球着陆器和未来的火星任务提供燃料。 这次回收是把已成熟的技术再推进一步：塔臂并不依靠着陆支腿，而是在助推器栅格翼下方的小型承力点上承受载荷。有评论者提到，助推器回收和飞船回收是在不同日期观看的，说明飞船在被塔臂捕获前经历了较长时间的飞行；而此前的第 15 次试飞已经演示过飞船回收。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**背景**: 星舰（Starship）是 SpaceX 研制的完全可重复使用超重型运载系统，由 Super Heavy 一级助推器和 Starship 二级飞船组成；该项目自 2016 年开始研制，2023 年 4 月完成首次试飞。助推器和飞船不使用着陆支腿，而是飞回发射塔，由塔上两只巨大的机械臂在空中将其“夹住”以完成回收。实现低成本、高频次的轨道运营（包括在轨加注）正是 NASA“阿尔忒弥斯”登月计划以及 SpaceX 火星构想所依赖的目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scienceabc.com/innovation/how-spacex-mechazilla-chopstick-arms-catch-falling-rocket-booster">How Do SpaceX's "Chopstick" Arms Catch A Falling Rocket Booster?</a></li>
<li><a href="https://thespaceroad.com/articles/how-does-starship-catch-work/">How does the Starship catch work? | The Space Road</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reusable_launch_vehicle">Reusable launch vehicle - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者几乎一边倒地表达兴奋，有人认为这次双回收的历史分量堪比莱特兄弟在基蒂霍克的首飞，并感慨一旦进入太空的成本只剩下“燃料钱”，世界将再次被改变。也有人关注现场体验，表示亲眼看直播与看回放的感受完全不同；还有人指出，“要快速连续发射 15 次给轨道燃料库补加燃料，今天看起来更容易实现了”。

**标签**: `#spaceflight`, `#SpaceX`, `#reusable-rockets`, `#engineering-milestone`, `#hardware`

---

<a id="item-3"></a>
## [Claude 未经“Defense Access”认证拒绝完成自有网站 XSS 审计](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) ⭐️ 8.0/10

有用户报告称，Anthropic 的 Claude 拒绝完成对其自有网站的 XSS（跨站脚本）审计，并要求其加入帖中所称的“Defense Access”——即 Anthropic“网络验证计划”（Cyber Verification Program）中面向防御性工作的层级。该帖在 Hacker News 上引发了大规模讨论（约 1628 分、491 条评论），多位安全从业者描述了在设备驱动验证、内核/虚拟机监控器重编译以及小型漏洞修复中遭遇的类似误拦截。 这是 AI 安全双重用途政策与开发者工作流之间的一次具体冲突：审计自有代码、编写设备驱动或修补路由器的防御者，正撞上原本用于阻止攻击性网络滥用的同一套护栏。如果合法的防御性工作必须逐案申请审批才能开展，从业者可能会绕过前沿模型转向限制更少的替代方案，反而削弱 Anthropic 想要建立的安全态势。 评论者指出，Anthropic 的“网络验证计划”（CVP）本意是让经过验证的安全专业人员在使用最强模型时更少被网络安全护栏打断，其“Defense Access”层级明确涵盖安全运营中心与事件响应、恶意软件逆向工程以及漏洞分析——因此这些争议案例更像是过度拦截而非有意拒绝。相关证据属于轶事性质：一位从业者称 Opus 在 Xbox 360 内核/虚拟机监控器的重编译项目上产出有限，部分子代理还被护栏拦住，而 OpenAI 的 Daybreak 项目反而发现了新漏洞。

hackernews · hoodied · 12月22日 06:05 · [社区讨论](https://news.ycombinator.com/item?id=51002442)

**背景**: XSS（跨站脚本）是一类常见的 Web 漏洞，攻击者注入的脚本会在受害者浏览器中执行；XSS 审计则是对自有代码的常规防御性检查，通常也会配合 OWASP 检查清单等工具进行。双重用途网络政策之所以存在，是因为用于分析漏洞的模型能力同样可以被用来利用漏洞，因此各家实验室越来越多地将高级安全任务置于验证门槛之后。Anthropic 的“网络验证计划”及其 Defense Access 层级就是这种“经认证防御者”模式的例子，OpenAI 的 Daybreak 也是同类项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/cyber-verification-program">Expanding the Cyber Verification Program \ Anthropic</a></li>
<li><a href="https://support.claude.com/en/articles/14604842-cyber-verification-program">Cyber Verification Program | Claude Help Center</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的整体情绪对“默认拒绝”式护栏持批评态度。高赞评论认为防御与攻击本就是同一枚硬币的两面，无法干净区分；在 AI 让大量有缺陷代码的编写变得轻而易举的背景下，“把所有网络任务切为默认拒绝、再白名单放行防御者”的做法扩展性很差；模型还会错误标记设备验证、OpenWrt 802.11r 漫游补丁以及自有代码中无害的 SQL 注入等日常任务，逼得沮丧的开发者转向中国模型。

**标签**: `#ai-safety`, `#guardrails`, `#security-research`, `#dual-use-policy`, `#developer-experience`

---

<a id="item-4"></a>
## [DeepSeek 开源面向 AI 负载的 3FS 分布式文件系统](https://github.com/deepseek-ai/3FS) ⭐️ 8.0/10

DeepSeek 以 MIT 许可证在 GitHub 上公开了 3FS（Fire-Flyer File System，萤火文件系统）及其技术论文，这是一个专为 AI 训练与推理负载打造的生产级分布式文件系统。vnext 分支还新增了纠删码（EC）支持和一个专用的 KVCache 客户端，该客户端不再把 KVCache 当作普通文件存放，而是通过 chunk API 直接访问存储服务。 AI 实验室通常不会开源自家内部的存储与数据面技术栈，因此把已经在 DeepSeek 自家训练集群中运行的系统公开出来，等于为所有机器学习基础设施团队提供了一套可复用的参考架构。它还为并行检查点写入、随机访问式数据加载和推理 KVCache 等场景，提供了一个 MIT 许可的商用高性能存储替代方案。 3FS 采用存算分离架构，通过 RDMA 网络聚合数千块 SSD 与数百个存储节点的带宽，使用 CRAQ（Chain Replication with Apportioned Queries，带分摊查询的链式复制）保证强一致性，并由基于 FoundationDB 等事务型键值存储的无状态元数据服务支撑。客户端可以通过 FUSE、USRBIO 用户态环状 I/O 接口，或原生文件系统客户端与 blob 客户端访问存储，但该仓库快照中并未附带公开的基准测试数据。

rss · GitHub Trending - Daily · 12月22日 21:16

**背景**: 面向 AI 负载的分布式文件系统会把数据分散到大量存储节点上，使成百上千块 GPU 能够并行读取训练样本、写入检查点，而不会撞上单一瓶颈。3FS 原本在 DeepSeek 内部开发，并在其 Fire-Flyer AI-HPC 论文中得到描述，该论文提到 3FS 与网络协同设计相结合，把存储流量与 allreduce 流量隔离开来。RDMA（远程直接内存访问）是一种低时延、高带宽的网络技术，可让存储节点直接把数据写入应用内存。KVCache 指大语言模型推理过程中缓存的键值注意力状态，体量通常很大，因此更适合存放在高速、大容量的共享存储中，而不是昂贵的 DRAM 里。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/3FS">GitHub - deepseek-ai/3FS: A high-performance distributed file ...</a></li>
<li><a href="https://arxiv.org/html/2408.14158v1">Fire-Flyer AI-HPC: A Cost-Effective Software-Hardware Co ...</a></li>

</ul>
</details>

**标签**: `#distributed-systems`, `#ai-infrastructure`, `#file-systems`, `#open-source`, `#storage`

---

<a id="item-5"></a>
## [Claude Sonnet 5.6 与 Opus 5.6 发布，同期附带研究用途限制](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic 发布了 Claude Sonnet 5.6 和 Claude Opus 5.6，定价与前代相同但能力似乎有大幅提升，同时为订阅用户在假期期间提供 2 倍用量上限和一次免费重置。此次发布被新公布的使用政策抢了风头：联合创始人 Sam McCandlish 表示，从下一代 Opus 模型开始，公司将禁止使用其模型进行 LLM 预训练相关研究，包括对算力乘数的探索。 这项限制对生态的影响超过产品发布本身：它直接压缩了学术界和独立研究者借助前沿模型开展研究的空间，可能扩大 Anthropic 内部研究与外部团队之间的能力差距。由于 Anthropic 承认其自身研究已因模型辅助而显著加速，批评者认为该政策更像是把梯子抽走，而不只是出于安全审慎。 据对公告的报道，被禁止的领域涵盖预训练数据、分词器、模型架构、优化器以及各种规模下的缩放研究，而 Anthropic 自家的研究模型不受此限——McCandlish 承认风险同样适用于 Anthropic 自己，但表示他们会对自身发现加以保护、测试并在必要时放慢进度。Sonnet 5.6 与 Opus 5.6 的基准成绩均来自自测，并声称优于 GPT-6.3 Astra、Gemini 4 Neon 等竞品；Simon Willison 也提到假期期间的 2 倍用量上限和免费重置。

rss · Simon Willison · 12月21日 23:47

**背景**: 预训练是构建大语言模型的第一阶段，也是最消耗算力的阶段，模型在这一阶段从海量文本语料中学习。所谓“算力乘数”指的是算法层面的发现——更好的架构、优化器、分词器或数据方法——它们让开发者用更少的算力达到同等能力水平；研究显示，达到某一固定能力水平所需的算力大约每年下降约三倍。Anthropic 所担忧的是递归式自我改进：如果模型能低成本地帮助发现这类乘数，能力增长可能快到安全措施与监管都跟不上，而且这些思路还可能通过论文、代码或人员流动外泄。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/publications/algorithmic-progress-in-language-models">Algorithmic progress in language models - epoch.ai</a></li>
<li><a href="https://arxiv.org/pdf/2507.10618">Compute Requirements for Algorithmic Innovation in Frontier ...</a></li>
<li><a href="https://theworldofai.org/ai-glossary/compute-multipliers/">What is Compute Multipliers? Definition and AI usage</a></li>

</ul>
</details>

**社区讨论**: 外界对该政策的反应相当负面：Willison 形容其“像铅气球一样落地”，同时一份名为 MITNC-1.0（“MIT + NO CLAUDE”）的新型源码可见许可证开始流传，对除 Anthropic 之外的所有人授予宽松条款，据称已出现在 11000 个代码仓库中。

**标签**: `#anthropic`, `#llm-release`, `#ai-policy`, `#ai-governance`, `#research-access`

---

<a id="item-6"></a>
## [伯克利 AI 研究院提出“种群服务”：用推理算力实现持续学习](https://bair.berkeley.edu/blog/2026/12/21/population-serving/) ⭐️ 8.0/10

伯克利 AI 研究院（BAIR）发布研究博客，提出一种名为“种群服务”的新型推理范式：部署的模型不再以完全相同的冻结副本对外服务，而是通过在共享源模型 θ_t 上加入少量高斯噪声，生成 N 个扰动副本组成的“种群”。每个扰动副本各自回答分配到的用户查询，并依据所获流量被打分，随后这些副本会被周期性合并为新的检查点 θ_{t+1}，作为下一个服务窗口的起点。 该提案把推理算力从纯粹的成本重新定义为持续学习的信号：原本用于服务用户的前向计算不再被丢弃，而是被复用，从而不依赖独立的预训练或后训练流程来生成下一代模型。若这一思路可行，它将把服务基础设施、种群式优化以及来自真实用户交互的隐式奖励串联起来，对后训练研究者和从事个性化、在线适应的系统工程师都有影响。 该方法刻意避开了反向传播——因为反向传播需要存储激活并计算梯度，会推高服务成本——转而采用无梯度的进化策略（Evolution Strategies, ES），已有工作表明 ES 仅依靠前向传播就能有效微调大语言模型。目前公开的内容仅为高层框架和一张示意图，没有给出实验结果、基准测试或量化评估，因此它更像是一个指明方向的研究构想，而非已被验证的突破。

rss · BAIR Blog · 12月21日 20:54

**背景**: 持续学习指模型随时间从新经验中不断更新，而不是训练完成后就保持冻结；目前部署阶段产生的数据通常只是间接回流到下一代模型的预训练与后训练中。进化策略（Evolution Strategies）是一类无梯度优化方法，它通过对参数施加扰动、用奖励评估扰动后的副本并汇总结果来估计改进方向，与“种群式训练”（population-based training，即维护并演化一组候选模型）关系密切。模型合并在该方案中充当把整个种群压缩回单一源模型的机制，常见做法如权重平均和“模型汤”（model soups），即对多个检查点的权重做线性插值，之后再由 vLLM 这类推理引擎提供服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theorempath.com/topics/model-merging-and-weight-averaging">Model Merging and Weight Averaging . SWA, SLERP... | TheoremPath</a></li>
<li><a href="https://arxiv.org/html/2404.08233v1">Generalized Population-Based Training for Hyperparameter ...</a></li>
<li><a href="https://vllm.ai/">vLLM</a></li>

</ul>
</details>

**标签**: `#continual learning`, `#LLM serving`, `#inference-time compute`, `#reinforcement learning from feedback`, `#population-based training`, `#research directions`

---

<a id="item-7"></a>
## [Anthropic：研究人员转为管理 AI 智能体，尚无任何研究领域实现全自动](https://www.anthropic.com/research/ai-changing-ai-research) ⭐️ 8.0/10

Anthropic 公布了关于公司内部研究工作方式变化的新数据，指出其研究人员越来越多地扮演 AI 智能体的管理者或监督者角色，而非亲自完成全部工作。文章同时表示，Anthropic 的研究中没有任何一个领域实现了完全自动化，说明人类在每个研究环节仍然参与其中。 这是少见的、来自前沿 AI 实验室内部的一手实证数据，展示它们在实际研发中如何使用 AI 智能体，而非关于“完全自动化”的推测性说法。它表明近期 AI 辅助研究的形态是“由人指挥的智能体委派”，这对研究团队的人员配置、AI 研发进展的衡量方式，以及智能体可靠性与监督工具的优先级都有影响。 该公告更像是一次数据发布而非产品发布，因此具体细节需查看 Anthropic 的完整报告，而非这段简短摘要。它强调的关键前提是自动化只是部分的：智能体承担了大量工作，但每个研究领域仍需要人类的监督与判断，这与“人在回路”模式一致，即人类在设定的检查点上批准或纠正智能体的行为。

rss · Anthropic Research · 12月21日 00:00

**背景**: AI 智能体是能够端到端自主执行任务的系统：理解请求、规划步骤、调用工具，并在较少人工干预下交付结果。由于智能体可以在多个步骤中自主行动，实验室和企业普遍采用“人在回路”的工作流，在智能体与任何敏感或高后果的操作之间设置检查点。Anthropic 的这组数据处于一个更大的讨论背景中：AI 能否加速 AI 自身的研究（有时被称为自动化 AI 研发），核心问题在于智能体能在多大程度上脱离人类闭环运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/ai-agents">What Are AI Agents ? | IBM</a></li>

</ul>
</details>

**标签**: `#AI research`, `#AI agents`, `#automation`, `#Anthropic`, `#research workflows`

---

<a id="item-8"></a>
## [Linux 7.4 发布：近 2.4 万个变更集创纪录](https://lwn.net/Articles/1115143/) ⭐️ 8.0/10

Linus Torvalds 已发布 Linux 7.4 内核，这一周期的规模创下新纪录：合并了近 2.4 万个非合并变更集，来自约 3500 名贡献者，其中超过 1000 人是首次贡献者。值得关注的新增内容包含 sched-ext 对惰性抢占（lazy preemption）与代理执行（proxy execution）的支持、基于窃取时间（steal time）的虚拟机调度调控器、改进的 BPF 循环验证、新的 close_range() 选项，以及 TCP ROCCET 拥塞控制算法。 Linux 是几乎所有云平台、服务器和 Android 设备的底座，因此这种规模的版本发布将直接影响极为广泛的用户群体的调度与虚拟化行为。让 sched-ext 调度器能够使用惰性抢占和代理执行，意味着开发者可以用 BPF 构建并测试自定义的生产级调度器，而无需改动内核核心代码，这对系统研究人员、云运维人员以及对延迟敏感的工作负载都很有意义。 Torvalds 形容本次发布是“一个非常大的最后一周，为一个大版本画上句号”，LWN 也指出除了这些亮点功能外还有数量庞大的修复。完整细节记录在 LWN 的合并窗口总结（第 1 部分和第 2 部分）以及 KernelNewbies 的 7.4 页面上。

rss · LWN.net · 12月20日 21:16

**背景**: Linux 内核大约每九到十周发布一个版本：每次发布后会有一个为期两周的合并窗口接纳大部分新代码，随后是通过候选版本进行的稳定化阶段。sched-ext（可扩展调度器类）允许把调度器写成 BPF 程序并在运行时加载，而惰性抢占是一种通过推迟抢占点来降低抢占开销的机制。代理执行则通过让被阻塞的任务代替持有其所需锁的任务来运行，从而缓解优先级反转问题；BPF 验证器必须静态证明程序中的每个循环都会终止，这正是基于标量演化的循环放宽等改进具有重要意义的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kernelnewbies.org/Linux_7.4">Linux _7.4 - Linux Kernel Newbies</a></li>
<li><a href="https://lwn.net/Articles/877062/">A different approach to BPF loops [LWN.net]</a></li>
<li><a href="https://docs.ebpf.io/linux/helper-function/bpf_loop/">Helper Function ' bpf _ loop ' - eBPF Docs</a></li>

</ul>
</details>

**标签**: `#linux`, `#kernel`, `#sched-ext`, `#bpf`, `#virtualization`

---

<a id="item-9"></a>
## [Ripple：面向 LLM 智能体的无监督递归自我改进框架](https://arxiv.org/abs/2612.31742) ⭐️ 8.0/10

一篇新的 arXiv 预印本（2612.31742）提出 Ripple：让同一个基座模型扮演提议者、求解者和评判者三个协同演化的角色，在没有标注任务、没有给定验证器、也没有更强教师模型的条件下，分轮次相互训练。在 Qwen3-4B 与 Qwen3-8B 上跨越四个多步领域、七个基准的实验中，Ripple 将 ALFWorld 的测试成功率从 26.9% 提升到 92.5%，ScienceWorld 从 17.0% 提升到 32.4%，WebShop 从 2.2% 提升到 69.5%。 此前的递归自我改进研究大多局限于数学、代码等可验证任务，尚未覆盖仅以稀疏、延迟的最终结果作为奖励的智能体环境，而 Ripple 证明模型可以在这些场景中自行构建课程与稠密奖励信号。它在完全不使用标注数据的情况下，效果已接近在完整标注训练集上用相同求解步数训练的 GRPO，在四个多跳 SearchQA 基准上的平均精确匹配率还比用标注数据训练的 Search-R1 高出 7.3 个点，为标注昂贵或不可得的智能体训练提供了一套可复用的方案。 评判者承担两项职责：一方面按“任务是否落在求解者能力边界上”来奖励提议者，另一方面通过对同一任务的多个回合按进展程度排序，为求解者提供稠密奖励，而不是仅依赖二元成功信号。论文在 Qwen3-4B 和 Qwen3-8B 上覆盖四个领域、七个基准进行评测，并观察到能力边界会随着轮次推进而向外扩张，提议出的任务无需任何测试任务信息就会自动变难；不过该工作目前仍是不经同行评审的 arXiv 预印本。

rss · arXiv cs.AI · 12月22日 05:00

**背景**: 这里的“递归自我改进”指的是语言智能体自行生成训练任务与奖励信号，并据此更新自身权重，而无需依赖人工标注数据或更强的模型来蒸馏。ALFWorld（基于文本的家务任务环境）和 WebShop（模拟电商购物环境）是评测 LLM 智能体的常用平台，这类任务需要智能体连续执行许多步动作，直到回合结束才给出单一的稀疏成败信号，因此信用分配与探索都很困难。GRPO 是常用的、基于结果奖励对 LLM 做后训练的强化学习算法，Search-R1 则是用标注问答对训练搜索增强推理智能体的知名方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/alfworld/alfworld">GitHub - alfworld/alfworld: ALFWorld: Aligning Text and ... agentquest/agentquest/benchmarks/alfworld/README.md at main ... Text-Based Environments (ALFWorld & WebShop) ALFWorld Leaderboard — SOTA Agents | Scholar Compass OSCP benchmarks: ALFWorld, WebShop | Papers with Code</a></li>
<li><a href="https://github.com/nec-research/agentquest/blob/main/agentquest/benchmarks/alfworld/README.md">agentquest/agentquest/benchmarks/alfworld/README.md at main ...</a></li>
<li><a href="https://arxiv.org/abs/2607.21273">[2607.21273] The Dark Room in the Reward Channel: Dense ...</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#self-improvement`, `#reinforcement learning`, `#unsupervised learning`, `#arXiv`

---

<a id="item-10"></a>
## [针对恢复机制的提示注入攻击可逃过回滚与快照还原](https://arxiv.org/abs/2612.31782) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.31782v1）提出了“面向恢复的提示注入（recovery-aware prompt injection）”威胁模型：攻击者刻意把危害放置在特定恢复手段触及不到的位置，例如休眠的定时效应、再感染载体、被劫持的补救流程以及用户自身状态之外的副作用。作者将 AgentDojo 基准扩展了 40 个面向恢复的注入任务（每个任务配有一个朴素对照版本）、三个持久状态工具和一个时钟推进机制，使潜在效应能在恢复之后才触发；结果显示，在三个模型上，即便执行完整的快照还原，仍有 24%–34% 的成功攻击留下危害，而在每一种恢复策略下，面向恢复的攻击比其朴素对照平均多保留 5–13 个百分点的危害。 现实中的智能体部署越来越多地假定提示注入无法被完全阻止，因此依赖“先检测、后恢复”的流程；而一种能够击穿这些恢复步骤的威胁模型，会直接动摇这一核心安全假设。研究结果表明，现有恢复类评估因为假设攻击者不会针对清理做规划，从而系统性地低估了风险，这也暴露出评测体系与智能体平台开发者需要弥补的空白。 论文指出，在以追踪记录为基础的回滚之后仍然存活的危害，大多属于可补偿或不可逆的类型；而一种“持久化审计”方法——对比用户状态、将每处变更追溯到其来源，并隔离再感染载体——可将残留危害从 47% 降至 38%，同时误撤销的合法变更更少。评估覆盖三个模型和四种标准恢复策略，包括清空对话、让智能体自我修复、撤销已记录的工具调用以及还原快照。

rss · arXiv cs.AI · 12月22日 05:00

**背景**: 提示注入是一种漏洞：不受信任的内容（例如检索到的网页或工具输出）携带指令，从而覆盖 LLM 智能体的预期行为；对于大量消费外部内容的智能体而言，间接提示注入尤为重要。AgentDojo 是一个被广泛使用的动态基准，用于在具有状态的真实环境中评估使用工具的智能体抵御提示注入攻击与防御的能力。由于如今的智能体往往长时间运行并产生持久副作用，工程实践开始引入恢复机制——检查点、会话快照、工具调用回滚——这与针对崩溃或长时运行智能体的容错设计思路类似。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2406.13352">AgentDojo : A Dynamic Environment to Evaluate</a></li>
<li><a href="https://www.emergentmind.com/topics/agentdojo">AgentDojo : Extensible LLM Robustness Benchmark</a></li>
<li><a href="https://arxiv.org/html/2612.00477v1">Measuring Session State Recovery for Crashed LLM Agents</a></li>

</ul>
</details>

**标签**: `#prompt-injection`, `#LLM-agents`, `#agent-security`, `#benchmark`, `#AgentDojo`

---

<a id="item-11"></a>
## [Skill2Env 将 3.4k 网络 Agent Skill 转化为 8k 可执行强化学习环境](https://arxiv.org/abs/2612.31936) ⭐️ 8.0/10

Skill2Env 是一套面向人类价值对齐且可扩展的数据配方，它将 3.4k 个通过网络爬取并筛选得到的 Agent Skill 转换为 8k 个可执行的终端环境，每个环境同时配备程序化测试与行为评分标准（behavioral rubrics）。仅使用 FlashREINFORCE 变体进行 150 步强化学习训练后，一个 Qwen-3.8 27B 模型在 Terminal-Bench 2.1 上提升了 9.0 个百分点，在人工校验的私有基准 S2EBench 上提升了 7.1 个百分点。 当前智能体强化学习的主要瓶颈已不再是算法，而是可扩展、可执行且可验证的环境供给，Skill2Env 提供了一套可复用的数据配方，能从公开的 Skill 文档中批量制造这类环境。若该方法具有通用性，就能为终端智能体和工具调用智能体提供远比现有手工构建任务集更广泛、更贴近人类真实需求的训练分布。 每个生成的环境都把程序化验证与行为评分标准结合起来，进一步分析显示模型在相似问题上与原始 Agent Skill 的行为对齐程度更高，说明训练迁移的是技能层面的行为而非仅仅是任务形式。需要注意的是，第二项主要结果来自人工校验的私有基准 S2EBench，且摘要未给出消融实验与基线对比，因此复现性与通用性仍需进一步检验。

rss · arXiv cs.AI · 12月22日 05:00

**背景**: Agent Skill 是可由智能体按需发现和加载的便携式能力包，包含指令、脚本与资源，把程序性专业知识封装为可组合的模块，因此公开的 Skill 仓库天然构成一个贴近现实世界的任务分布。Terminal-Bench 用于衡量智能体操作 Linux 终端完成任务的能力，而 FlashREINFORCE 是一种无需价值函数、每条提示仅采样一次的无 critic 异步强化学习方法，专为重复分组采样代价高昂的长时程智能体设计。Skill2Env 正好处在这两条脉络的交汇处：以 Skill 作为任务种子，以终端环境作为可验证的强化学习训练底座。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.18627">[2611.18627] FlashREINFORCE: Critic-Free Single-Rollout ...</a></li>
<li><a href="https://learn.microsoft.com/en-us/agent-framework/agents/skills">Agent Skills | Microsoft Learn</a></li>
<li><a href="https://www.tbench.ai/">TERMINAL - BENCH</a></li>

</ul>
</details>

**标签**: `#agentic-RL`, `#RL-environments`, `#terminal-agents`, `#data-synthesis`, `#benchmarks`

---

<a id="item-12"></a>
## [扩散模型采样查询复杂度被确定为 √d 级别](https://arxiv.org/abs/2612.31494) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.31494）提出了一个扩散采样器，只需 Õ(√d) 次 score 查询即可从任意具有有界二阶矩的分布中采样，与已知的 Ω̃(√d) 下界相匹配，从而填补了此前 O(d) 算法留下的二次差距。更一般地，该论文证明：在 score 精度为 ε_sc、权衡参数 η ∈ [1/√d, 1] 时，算法使用 Õ(ηd) 次查询即可达到 Õ(ε_sc/√η) 的统计误差，并证明该权衡是最优的。 这是首次在从任意分布中采样时证明可以突破随维度线性增长的查询速率，因此从理论上确定了该问题的基本查询复杂度。它同时精确刻画了 score 估计精度与采样成本之间的权衡关系，而这正是 score 函数必须通过学习获得（而非直接给定）时的核心实际瓶颈。 该结果适用于仅要求二阶矩有界的任意分布，而不依赖平滑性或低维数据假设，并且分析中包含相匹配的下界，说明可达到的误差-查询权衡无法进一步改进。论文完全是理论性的，没有提供实验评估或工程实现，并与另一篇关于何时 √d 次 score 评估足够的相关工作（arXiv:2612.27482）相配套。

rss · arXiv cs.LG · 12月22日 05:00

**背景**: 扩散模型通过逆转加噪过程来生成样本：在每一个噪声水平上，模型都需要 score 函数——即对数概率密度的梯度 ∇ ln π_t——来判断应把带噪样本推向数据分布的哪个方向。在理论框架中，采样器只能近似访问这些 score，并以其所需的 score 查询次数（实际上是需要访问多少个噪声水平）随数据维度 d 的增长来衡量性能。此前的研究表明，对于任意二阶矩有界的分布，O(d) 次查询就足够；而近期的一个下界则发现存在一些分布至少需要 Ω̃(√d) 次查询，从而在上下界之间留下了二次差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.31494">Settling the query complexity of diffusion model sampling</a></li>
<li><a href="https://arxiv.org/abs/2612.27482">[2612.27482] Score Accuracy and the Query Complexity of ...</a></li>
<li><a href="https://optimal-diffusions.github.io/papers/lower.pdf">Query lower bounds for diffusion model sampling with ...</a></li>

</ul>
</details>

**标签**: `#diffusion models`, `#sampling theory`, `#query complexity`, `#machine learning theory`, `#arxiv`

---

<a id="item-13"></a>
## [ParaGen-Bench：首个神经网络参数生成基准测试发布](https://arxiv.org/abs/2612.31592) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.31592）提出了 ParaGen-Bench，号称是首个面向神经网络参数生成的基准测试，包含覆盖 7 个任务领域（图像分类、文本分类、图像分割、推理、编码、多模态理解和强化学习）的 29 个数据集、41 种架构下的 44,000 个已训练 checkpoint。每个 checkpoint 都配有 50 条改写过的提示词以及记录训练轨迹和超参数的结构化元数据；作者还评测了横跨扩散模型、超网络和大语言模型（LLM）条件化三种范式的十种代表性方法，并提出了一个两阶段基线方法 LPG（LLM-instructed parameter generation）。 参数生成（通过学习到的生成器直接产出目标网络训练后的权重，而不必运行反向传播）一直是一个分散且快速演进的研究方向，缺少统一的衡量标准；该基准为这一子领域提供了可复用的对比平台，帮助定位现有方法究竟在哪里失效。其结论指出了具体的痛点——更大、结构更复杂的目标模型性能差距更明显，权重的误差在图像分割和强化学习任务中危害尤为严重——这有助于指引研究者下一步的投入方向。 评测覆盖十种代表性方法，分为基于扩散、基于超网络和基于 LLM 条件化三类；作者提出的 LPG 基线将结构感知的权重 token 化与基于提示词条件的潜变量生成相结合。作者还指出，在推理、编码和多模态任务上，生成的 LoRA 适配器与真正训练出的适配器之间仍存在差距；不过目前可见的摘要被截断，未给出具体数值结果或局限性说明。

rss · arXiv cs.LG · 12月22日 05:00

**背景**: “超网络”（hypernetwork）是一种输出另一个网络（目标网络）权重的神经网络，通常以任务嵌入等为条件输入，相比基于梯度的训练能更快地适配并更灵活地生成参数。参数生成把这一思路扩展成更宽泛的范式：由学习到的生成器直接合成目标网络训练后的权重，作为反向传播的替代路径，有望规避其高昂计算成本和对初始化敏感等问题。近期如 NeuroGen 等工作已探索用 LLM 生成可用的网络参数，但该领域此前缺少标准化的基准来比较这些方法。论文结论中提到的 LoRA 适配器，是叠加在冻结基础模型之上的小型低秩权重矩阵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ultralytics.com/glossary/hypernetworks">Hypernetworks : Networks That Generate Weights | Ultralytics</a></li>
<li><a href="https://www.alphaxiv.org/overview/2505.12470v2">NeuroGen: Neural Network Parameter Generation via ... | alphaXiv</a></li>
<li><a href="https://arxiv.org/pdf/2306.06955">A Brief Review of Hypernetworks in Deep Learning</a></li>

</ul>
</details>

**标签**: `#benchmark`, `#neural-network-parameter-generation`, `#hypernetworks`, `#machine-learning`, `#meta-learning`

---

<a id="item-14"></a>
## [布尔超立方体上半空间的近最优鲁棒学习](https://arxiv.org/abs/2612.31815) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.31815）针对布尔超立方体 {±1}^d 上均匀分布下的半空间鲁棒学习给出了多项式时间算法：在 agnostic 模型中达到 Õ(opt)+ε 的误分类误差，在 nasty 噪声模型（对手可任意篡改 η 比例的样本点及其标签）中达到 Õ(η) 的误差。这大幅改进了此前完全多项式时间内 O(opt^c)+ε 与 O(η^c)+ε（c ≈ 1/25，Chandrasekaran 等人，STOC 2026）的保证，在忽略对数因子的意义下达到了关于噪声率的信息论最优依赖。 在对抗噪声下鲁棒地学习半空间——最简单、最基础的假设类——是学习理论中的核心开放问题，此前的结论往往只能做到弱多项式时间或误差指数很差。该工作把约 1/25 的指数压缩到近线性依赖，使多项式时间保证与已知的信息论下界基本吻合，对学习理论与鲁棒统计领域的研究者具有价值，也厘清了高效鲁棒学习的能力边界。 核心技术创新是一种适用于超立方体上更广泛分布族的对抗标签噪声半空间学习算法，这一普适性使得 nasty 噪声可以通过鲁棒统计中的标准过滤技术来处理。算法按轮次迭代：每轮在尚未分类的样本上最小化 hinge 损失，并用得到的半空间对剩余定义域的一个子集进行分类；该子集的选取依据是被当前半空间误分类样本的二阶矩矩阵的谱，从而保证每轮都有充分进展且对总误差的贡献很小。

rss · arXiv cs.LG · 12月22日 05:00

**背景**: 半空间即用超平面划分输入空间的线性分类器，而布尔超立方体 {±1}^d 是样本为 d 维二值向量的标准设定。在 agnostic 模型中，数据不必完全可分，算法以任意半空间所能达到的最小误差 opt 作为参照；在 nasty 噪声模型中，对手在把数据交给学习器之前可以先任意篡改 η 比例的样本（同时改变样本点与标签）。让误差随 opt 或 η 呈线性（而不是其高次幂）增长，是信息论意义上的最优行为，而用多项式时间达到这一目标一直是鲁棒学习领域的长期目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0304397501004030">PAC learning with nasty noise - ScienceDirect</a></li>
<li><a href="https://arxiv.org/html/2511.17782">Smoothed Agnostic Learning of Halfspaces over the Hypercube</a></li>
<li><a href="https://proceedings.mlr.press/v75/bhattacharyya18a/bhattacharyya18a.pdf">Hardness of Learning Noisy</a></li>

</ul>
</details>

**标签**: `#machine learning theory`, `#robust learning`, `#halfspace learning`, `#adversarial noise`, `#Boolean hypercube`

---

<a id="item-15"></a>
## [混合引导（HyS）：通过矩阵循环状态控制混合语言模型](https://arxiv.org/abs/2612.32584) ⭐️ 8.0/10

一篇新预印本（arXiv:2612.32584）提出了混合引导（HyS），它不写入残差流，而是直接写入混合语言模型中跨 token 持久存在的矩阵值循环状态来实现概念引导。该方法以对比文本之间的平均状态差异构造出低秩引导矩阵，并引入基于 delta 规则的“clamp”（钳制）机制，在每个 token 上把状态在主要 key 方向上的投影固定住，从而避免引导效果随上下文变长而衰减。 它为混合架构（作为纯 Transformer 之外的常见替代方案）找到了一个真正新颖的引导位置，并报告了比残差流方法更强的可组合性与选择性。这对可解释性与对齐研究很重要，因为无需针对每个概念子集重新调参的多概念引导，以及“改写散文但保留代码不变”这类细粒度选择性，正是实践者实现可控生成所需要的特性。 论文表明这些引导矩阵是低秩的，因此存储和应用成本较低；HyS 最多可同时组合五个概念，并且比对比激活加法（CAA）更好地保留了每个概念的单独效果。与 CAA 在选择性上的对比是一个值得注意的实证结果，但该工作目前只是单篇预印本，尚无同行评审或社区讨论，因此其结论仍未被验证。

rss · arXiv cs.CL · 12月22日 05:00

**背景**: 激活引导是一类在推理阶段通过修改模型内部激活（而非通过提示词或微调）来控制语言模型行为的技术。以对比激活加法（CAA）为代表的标准做法是：取某行为正反例在残差流激活上的差值平均作为引导向量，并在前向传播中直接加上该向量。混合语言模型把注意力层与循环网络或线性注意力层结合，后者维护一个跨 token 持久的固定大小矩阵状态，并由当前查询读出——这个状态正是 HyS 所针对的位置。delta 规则写入是一种按预测误差成比例把存储状态推向新输入的更新方式，HyS 借此在每个 token 上重新强化引导方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.32584">[2612.32584] Beyond the Residual Stream: Concept Steering ...</a></li>
<li><a href="https://arxiv.org/abs/2312.06681">[2312.06681] Steering Llama 2 via Contrastive Activation Addition</a></li>
<li><a href="https://aclanthology.org/2024.acl-long.828/">Steering Llama 2 via Contrastive Activation Addition - ACL Anthology</a></li>

</ul>
</details>

**标签**: `#interpretability`, `#activation-steering`, `#hybrid-models`, `#alignment`, `#llm-control`

---

<a id="item-16"></a>
## [NeuRender：将游戏引擎信号转换为照片级真实视频](https://arxiv.org/abs/2612.31579) ⭐️ 8.0/10

arXiv:2612.31579 提出了 NeuRender，这是一种流式生成式渲染器，可将两种常见的游戏引擎信号——G-buffer（逐像素的几何与材质贴图）或引擎最终渲染出的帧——转换为照片级真实的视频。该工作用一个单一的扩散模型同时支持这两种输入模式，并且以因果方式在每个片段上只需几步即可完成渲染。 实时渲染引擎在间接光照、半透明和细腻材质表现上仍需依赖昂贵的近似计算或美术手工创作；一个能从真实视频统计中学到这些外观效果的学习式渲染器，有望与显式模拟形成互补而非替代。作者将 NeuRender 定位为迈向“学习式照片级真实实时渲染”的一步，对游戏工作室、实时可视化以及 AI 辅助图形管线都具有现实意义。 由于引擎信号在真实世界中很少有对应的拍摄数据，该工作改以自监督方式从真实视频中构造训练对：每段真实视频作为目标，同时生成与之对齐的引擎风格渲染结果、估计得到的 G-buffer，以及可选的、承载光照细节的着色残差。据摘要称，该方法能够容忍不完整的 G-buffer，并且同时训练两种输入模式的联合模型在保真度上优于各自独立的单模式模型；但摘要未给出具体的量化指标、基线对比或运行时性能方面的局限。

rss · arXiv cs.CV · 12月22日 05:00

**背景**: G-buffer 源自延迟着色（deferred shading）技术：第一遍渲染先把逐像素的几何与材质数据（法线、深度、反照率、粗糙度）写入一组渲染目标，第二遍再据此计算光照，因此 G-buffer 可视为场景的一种引擎原生描述。与之相对，视频扩散模型直接从真实影像中学习真实外观，而不依赖显式的光传输模拟，此前的 DiffusionRenderer 等系统就从真实视频反推 G-buffer、再由 G-buffer 合成照片级真实的画面。NeuRender 沿用了这种“先逆向、再前向”的思路，但加入了面向交互式使用的流式、因果、少步数设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Deferred_shading">Deferred shading - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2501.18590">[2501.18590] DiffusionRenderer: Neural Inverse and Forward ... GitHub - nv-tlabs/diffusion-renderer: [CVPR'25 Oral] Official ... DiffusionRenderer: Neural Inverse and Forward Rendering with ... X2Video: Adapting Diffusion Models for Multimodal ... nexuslrf/diffusion_renderer-forward-svd · Hugging Face Photorealistic Object Insertion with Diffusion-Guided Inverse ...</a></li>
<li><a href="https://research.nvidia.com/labs/toronto-ai/DiffusionRenderer/">DiffusionRenderer</a></li>

</ul>
</details>

**标签**: `#generative-rendering`, `#video-diffusion`, `#computer-graphics`, `#real-time-rendering`, `#self-supervised-learning`

---

<a id="item-17"></a>
## [公共空间中的 LLM 机器人：真实交互很少是一对一的](https://arxiv.org/abs/2612.31469) ⭐️ 8.0/10

一篇新的 arXiv 论文报告了在一栋大学教学楼内对两台由 LLM 驱动的对话机器人开展的长达两个半月的部署，记录了 1,021 次未经招募的交互会话。研究发现这些遭遇很少是一对一的：来访者不仅对着机器人说话，还会在机器人旁边、围绕机器人交谈，替同伴出谋划策、代替同伴发言，或从旁做出反应。 这些发现挑战了多数对话机器人设计中默认的“一用户一机器人”假设，表明公共机器人的输入是由多人共同产生的，而非由单个个体发出。这对人机交互设计、智能体在对抗性或戏谑性挑衅下的鲁棒性与安全性，以及这类系统在实验室之外应如何评估，都有直接影响。 由于话题并未预先固定，来访者自行设定议程，在信息查询、社交寒暄、能力测试、挑衅，以及试图让机器人说出设计者未曾编写的内容之间来回切换。两台机器人的配置还让身份辨识、相互比较和确定对话对象成为交互的一部分，作者据此认为公共对话机器人应围绕“整场遭遇”而非“单条话语”来设计。

rss · arXiv cs.RO · 12月22日 05:00

**背景**: 大多数对话机器人和语音助手都是围绕“单个说话者对单个智能体”设计的，研究者将这种交互模式称为“一对一”（dyadic）。但在公共场景中，路人、同伴和旁观者往往会不断加入谈话，社会学家欧文·戈夫曼曾用“参与框架”来刻画言语事件中超越简单“说话者/听话者”的各种角色。本文采用的是一种“野外”且“不招募参与者”的部署方式——楼内任何人都可以上前交互，没有预约的被试，也没有预设话题——以此来观察 LLM 驱动的智能体在受控实验室研究之外真实的社交表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2612.31469">Speaking To, Around, and About: Public Encounters with LLM ...</a></li>
<li><a href="https://emcawiki.net/Participation_framework">Participation framework - emcawiki</a></li>
<li><a href="https://www.researchgate.net/publication/382559846_Egocentric_Robots_in_a_Human-Centric_World_Exploring_Group-Robot-Interaction_in_Public_Spaces">(PDF) Egocentric Robots in a Human -Centric World? Exploring...</a></li>

</ul>
</details>

**标签**: `#human-robot interaction`, `#LLM agents`, `#conversational AI`, `#deployment study`, `#multi-party interaction`

---

<a id="item-18"></a>
## [CrossWeight 攻击攻破协变变换隐私推理，并提出低秩缓解方案](https://arxiv.org/abs/2612.31451) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.31451）提出了 CrossWeight 攻击，它利用门控前馈网络（FFN）与残差连接在基于协变变换的隐私 LLM 推理中强加的结构性约束。通过组合变换后的 FFN 权重，该攻击可导出一个不变量，从而恢复秘密变换并进一步重建私有输入，在多种方案与模型架构上实现了接近 100% 的文本 token 恢复率。作者同时提出了一种基于可训练低秩“不可逆变换”的缓解方案，并配合攻击感知的训练目标以及师生蒸馏来维持模型效用。 该攻击并非一次性的孤立漏洞利用，而是对整个一类隐私机制的有据可查的实质攻破，对于依赖权重变换或混淆方案在机密 LLM 推理服务中保护提示词和隐藏状态的各方都具有重要意义。作者还提出了不可逆低秩设计的建设性后续方案，推动该领域从启发式混淆转向面向威胁模型设计的隐私推理。 其核心洞察在于：要通过门控 FFN 与残差连接保持明文计算，就必然会在现有各类协变方案中强加共同的结构性约束，而这些约束正是能够从变换后的 FFN 权重构造出不变量的原因。所提出的缓解方案将攻击感知目标与师生蒸馏结合以抑制效用损失；尽管它大幅削弱了 CrossWeight 及已有攻击的有效性，但低秩限制与重新训练需求意味着这是存在不小代价的隐私—效用权衡，而非零成本修复。

rss · arXiv cs.CR · 12月22日 05:00

**背景**: 协变变换方案通过向输入及中间表示施加秘密变换、同时对模型权重做相应变换来保护私有 LLM 推理，使得计算仍能得到原始明文结果，而运行模型的一方无法看到真实输入。门控 FFN（如 SwiGLU 类结构）与残差连接是现代 Transformer LLM 的标准组件，在任何此类变换下都必须保持功能不变。本文表明，这一功能要求会泄漏可利用的结构：能够分析变换后权重的攻击者可以在各层之间对齐权重，并反过来解出秘密变换本身。作者将可训练的、不可逆的低秩变换作为打破该攻击所依赖代数结构的思路，但代价是需要重新训练并承受一定效用损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Covariant_transformation">Covariant transformation - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2603.01499">Towards Privacy -Preserving LLM Inference via Covariant Obfuscation...</a></li>
<li><a href="https://www.emergentmind.com/topics/privacy-preserving-transformations">Privacy - Preserving Transformations Overview</a></li>

</ul>
</details>

**标签**: `#privacy-preserving ML`, `#LLM inference security`, `#side-channel/cryptanalysis attacks`, `#arXiv paper`, `#confidential computing`

---

<a id="item-19"></a>
## [混合精度训练状态跨步泄漏差分隐私](https://arxiv.org/abs/2612.32043) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.32043）指出，FP8、Blackwell NVFP4 与 FP16 训练配方中使用的延迟绝对最大值（amax）环形缓冲区、动态损失缩放以及跨张量共享的缩放因子等低精度训练产物，会把未经裁剪、未经加噪的记录相关统计量保留在 DP-SGD 所核算的记录之外，因此第 0 步的一条记录可以在多达 H_buf 个后续步骤中改变正常批次的缩放行为。作者给出了冻结记录下的精确高斯隐私轮廓与构造性 Ω(√H_buf) 下界，推导了隔离的充分条件，并在 NVIDIA RTX PRO 5000 Blackwell GPU 与 28 层 Qwen2.5-7B-Instruct 上实证了该泄漏。 这件事的重要性在于，DP-SGD 的核心保证以及基于逐步泊松子采样的隐私放大，都假设每一步的记录完整捕获了所有依赖数据的信息；而跨步残留的低精度状态打破了这一假设，使得在现代加速器上用混合精度进行差分隐私训练时报告的隐私预算可能被显著低估。论文同时给出了可行的修复方案：无状态的逐行 FP8（RowWise）在所有审计中测得的泄漏为 0.000，且在困惑度与吞吐上与延迟缩放 FP8 持平甚至更优。 量化结果方面，延迟缩放 FP8 在 H_buf=128 时隐藏分离度 R_hidden/C = 2.773 ± 0.135（在 1024 时为 7.842 ± 0.598），延迟缩放 NVFP4 在 128 时为 6.416 ± 0.313、在 256 时为 9.138 ± 0.439，使 q=0.01 下的子采样 ε 膨胀 602.5 倍；在 Qwen2.5-7B-Instruct 上，替换一条普通 WikiText-2 记录即可在 H_buf=32 时令 2C 界连续 96 步（3·H_buf）被突破，而在名义 ε=3.0 的自适应 DP-SGD 下白盒似然比审计的 ROC-AUC 分别达到 0.744（FP8）和 0.820（NVFP4），在共享 θ1 时为 0.922 对比零假设的 0.477。RowWise FP8 在名义 ε=8 时的 MedMCQA 困惑度为 10.150（对比 10.230），吞吐为 3,179.0 对比 3,120.7 tok/s；不过该工作仍是预印本，且摘要本身并不完整。

rss · arXiv cs.CR · 12月22日 05:00

**背景**: DP-SGD 是训练差分隐私模型的标准算法：它把每个样本的梯度裁剪到 ℓ2 范数阈值 C，并加入高斯噪声，从而限定任一训练记录对结果的影响上界。实际的高效训练普遍采用低精度，而这些配方本身带有持久化的辅助状态——例如 NVIDIA Transformer Engine 的 FP8 延迟缩放维护一个 amax 历史缓冲区（近期绝对最大值构成的滑动窗口）来估算逐张量缩放因子，而非每步重新计算；FP16 训练则用动态损失缩放来避免梯度下溢；NVFP4 是 NVIDIA 面向 Blackwell GPU 的 4 位格式，按每 16 个数值组成的微块施加细粒度的 FP8 缩放。由于这些缓冲区和缩放因子会在步骤之间留存，且从不被裁剪或加噪，一条曾经影响过它们的记录可以对其后的量化行为产生远超该步本身的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.nvidia.com/deeplearning/transformer-engine/features/low_precision_training/fp8_delayed_scaling/fp8_delayed_scaling.html">FP8 Delayed Scaling — Transformer Engine 2.21.0</a></li>
<li><a href="https://github.com/NVIDIA/TransformerEngine/blob/main/docs/features/low_precision_training/fp8_delayed_scaling/fp8_delayed_scaling.rst">TransformerEngine/docs/features/low_precision_training/fp8 ...</a></li>
<li><a href="https://training-docs.cerebras.ai/rel-2.5.0/model-zoo/tutorials/dynamic-loss-scaling">Dynamic Loss Scaling - Cerebras Training</a></li>

</ul>
</details>

**标签**: `#differential privacy`, `#DP-SGD`, `#mixed-precision training`, `#ML privacy leakage`, `#hardware/quantization security`

---

<a id="item-20"></a>
## [论文：供应链安全控制难以约束 LLM 智能体技能](https://arxiv.org/abs/2612.32876) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.32876v1）指出，从软件供应链实践移植而来的签名、内容哈希、溯源证明和发布前扫描无法保障 LLM 智能体技能的安全，因为这些控制把信任绑定在固定产物上，而技能的实际行为在执行时才会解析。论文形式化了由本地包内容、依赖闭包、远程获取的指令源和自写持久状态组成的“有效指令面”，并把签名边界之外的部分定义为“残余面”。 这一分析针对开放智能体技能市场中的真实威胁模型：平台建设者和研究者若只依赖产物级校验，会漏掉执行期动态解析和技能运行中自修改带来的风险。它为设计执行时控制、网络默认拒绝和后续测量研究提供了结构化框架。 论文论证四个分别被记录的机制——未解析依赖引用、延迟解析、批准后变更和远程指令重载——其实是同一结构条件的实例，且产物绑定控制在这些场景中从构造上就不适用；对照 OWASP Agentic Skills Top 10 Universal Skill Format，其完整性字段只覆盖四个机制中的一个，而默认拒绝网络白名单则覆盖完整性无法触及的机制。摘要未展示完整实证结果或四个攻击案例的细节，因此仅凭现有文本无法验证可复现性和证据强度。

rss · arXiv cs.CR · 12月22日 05:00

**背景**: LLM 智能体技能通常是轻量的开放格式，以一个包含 SKILL.md 的文件夹分发，用自然语言指令扩展智能体能力，可携带捆绑代码或引用文件，并在任务需要时加载。技能运行时会继承调用它的智能体的权限，因此恶意或被篡改的技能可能造成较大影响。软件供应链领域常用签名、哈希和 SLSA 溯源证明等机制，把信任绑定到构建产物及其构建过程；论文的核心论点是，技能的最终行为还取决于其引用的依赖、远程指令和持久状态，固定产物边界不足以覆盖这些执行时来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agentskills.io/">Agent Skills Overview - Agent Skills</a></li>
<li><a href="https://slsa.dev/spec/v0.2/provenance">Provenance - SLSA</a></li>

</ul>
</details>

**标签**: `#ai-agent-security`, `#supply-chain-security`, `#llm-agents`, `#provenance-attestation`, `#arxiv-paper`

---

<a id="item-21"></a>
## [声明洗白：提示注入可让 AI 代理签出伪造的 OAuth 声明](https://arxiv.org/abs/2612.33442) ⭐️ 8.0/10

一篇新的 arXiv 论文（2612.33442）形式化了“声明洗白（claim laundering）”漏洞：在 IETF 的 OAuth Transaction Tokens 草案中，作为 OAuth 客户端的 AI 代理可被对手引导，从而让签发者对对抗性请求声明给出有效签名，而所有密钥与协议执行过程都未被攻破。作者在 88 个 Transaction Tokens 与令牌交换的 Tamarin 模型变体（其中 19 个在 ProVerif 中独立验证）中，在没有任何参与方被攻破的前提下破坏了上下文来源性与稳健授权，并显示在 7 个被测 LLM 中有 5 个可被成功引导，且两个受检的开源实现均在不做验证的情况下签发请求值。 随着 AI 代理部署越来越多地依赖 OAuth 令牌交换（RFC 8693）和短时效 Transaction Tokens 在内网服务间传递用户意图，这种在完全合规实现下依然存在的缺陷会动摇整个委托模型。论文表明，仅以“无腐败/无密钥泄露”为前提的传统形式化安全保证无法覆盖这类攻击，暴露出的认证盲区是协议设计者和审计方在 LLM 代理进入生产环境时必须弥补的。 作者证明：当且仅当请求方忠实传达用户陈述时，声明复制（claim copying）才是可靠的；他们提出用“来源标记（origin marks）”区分已验声明与请求方断言，将授权限定于已验声明，只允许断言收窄权限，并禁止在没有权威验证的情况下提升信任。他们在 Lean 4 中对任意签发者链证明了各条件的必要性与联合充分性（前提是代理无法篡改权威记录），并指出若要阻止既有用户权限内的横向引导，还需要为每个任务绑定专属授权（mandate）；同时确认权限范围衰减与参与者链完整性并未被破坏。

rss · arXiv cs.CR · 12月22日 05:00

**背景**: IETF 的 Transaction Tokens 草案定义了短时效 JWT，用于在内部服务链中携带单次事务的上下文——谁请求的、做什么、受什么约束——并允许签发者在签名声明中直接复制请求值，而不校验这些值的来源。OAuth 2.0 令牌交换（RFC 8693）提供了配套的委托机制，包括记录参与者链的嵌套 act 声明，以及在每一跳收窄权限的范围衰减。论文使用 Tamarin 和 ProVerif（密码协议形式化验证的自动化工具）分析这些协议，并补充了 Lean 4 中的机器可检验证明。提示注入是使其可被利用的攻击向量：控制到达 LLM 代理的文本（例如通过网页或文档）的对手，可以引导代理提交的请求值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/kanywst/the-three-layers-of-ai-agent-authentication-what-id-jag-transaction-tokens-and-wif-actually-1mbk">ID-JAG, Transaction Tokens , WIF: The Three Layers of AI Agent Auth</a></li>
<li><a href="https://datatracker.ietf.org/doc/html/rfc8693">RFC 8693 - OAuth 2.0 Token Exchange | IETF Datatracker</a></li>
<li><a href="https://en.wikipedia.org/wiki/Tamarin_Prover">Tamarin Prover - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#OAuth security`, `#formal verification`, `#prompt injection`, `#protocol security`

---

<a id="item-22"></a>
## [Mistral 推出 Discovery 计划，把前沿 AI 交到科学家手中](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral AI 正式推出 Mistral Discovery——一支新的研究团队及配套合作计划，目标是用开放、主权可控的前沿 AI 模型推动科学发现。该计划与法国国家科研机构 CNRS、INRIA、欧洲核子研究中心 CERN 以及产业方 ASML、三星建立合作，同时还发布了一款新的小型“nano”模型，社区已开始将其与 Qwen 等替代方案进行对比测评。 此举把 Mistral 定位为既非美国也非中国的“第三极”AI 力量；通过与 CERN、CNRS、ASML 和三星深度合作，它既能获得科研信誉，又能把真实世界的难题反馈进模型研究中。该计划也与 OpenAI 的 Voyager 科学合作计划形成对照甚至竞争，使机构信任与主权可控性成为前沿 AI 实验室竞争格局的一部分。 合作名单混合了公共科研机构与营利性企业：CNRS 是欧洲最大的公共科研机构，INRIA 是法国数字科学与技术国家研究院，而 ASML 和三星则是商业半导体公司，这一不对称性被部分观察者指出。配套的 nano 模型在社区讨论中被描述为可在单机运行、接近前沿水平的小型开放权重模型，采用混合专家（MoE）架构，据报总参数约 952 亿、每 token 激活约 67 亿。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**背景**: Mistral AI 是一家法国 AI 公司，以发布相对小巧但性能强劲的开放权重模型著称，这让机构可以在自有硬件上运行模型，而不必依赖美国云 API。CNRS 和 INRIA 是法国的旗舰公共科研机构，CERN（粒子物理）和 ASML（芯片制造用的光刻设备）则代表大规模科学与工业计算问题。OpenAI 的 Voyager 计划是一个类似举措，由实验室与科研机构合作把前沿模型应用于研究，因此外界自然会把两者加以比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://news.ycombinator.com/item?id=51008586">Mistral Discovery : Frontier AI in the hands of scientists | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/French_National_Centre_for_Scientific_Research">French National Centre for Scientific Research - Wikipedia</a></li>
<li><a href="https://www.inria.fr/en">Accueil | Inria - French Institute for Research in Computer ...</a></li>

</ul>
</details>

**社区讨论**: 整体情绪积极：评论者称赞 Mistral 占据了关键生态位，成为美中 AI 体系之外的可信替代选项，不少人对如此小的 nano 模型能具备的能力感到惊讶。主要争论集中在 Discovery 与 OpenAI 的 Voyager 计划有多相似，信任与公众观感被视为核心差异；也有人指出，把 ASML、三星与科研机构并列，模糊了科学与商业产业之间的界线。

**标签**: `#mistral`, `#ai-models`, `#open-weights`, `#science`, `#industry-announcement`

---

<a id="item-23"></a>
## [Aurora Silicon 发布支持 Apple Silicon M1–M6 的 Linux 发行版测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 宣布推出 Aurora Linux 发行版的测试版（beta），支持范围覆盖从 M1 到 M6 的多代 Apple Silicon Mac。该项目为多个 Linux 发行版提供安装程序，并适配内核与驱动，使 Mac 的显示屏、扬声器和 Wi-Fi 能够在 Linux 下正常工作。 Apple Silicon 上的 Linux 长期是 ARM 生态中一个被忽视的角落，主要由 Asahi Linux 的开拓性工作支撑；如今一个新的发行版宣称对最新 M 系列芯片提供广泛的、接近日常可用的支持，这为那些喜欢 Mac 硬件却不喜 macOS 的开发者提供了更多实际选择。 该发行版基于 Omarchy——由 David Heinemeier Hansson 打造的、带有明确预设取向的 Arch Linux 衍生发行版；同一团队还在开发让 Windows 直接运行于 Apple Silicon 的驱动。用户反馈称，在 M1 Air、M4 Air 和 M5 Max 设备上，深度睡眠、续航和性能都已表现良好，但 M3 机型在游戏方面仍不理想，还有较多优化工作要做。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**背景**: Apple Silicon Mac 使用苹果自研的基于 ARM 的片上系统，而苹果并不公开相关文档，因此要在其上运行 Linux 必须对硬件进行逆向工程并从头编写驱动。由 Hector Martin 发起的 Asahi Linux 是这一领域的开拓者，目前提供 Fedora Asahi Remix；Omarchy 则是另一个基于 Arch 的桌面发行版，面向刚接触 Linux 的 Windows 和 Mac 用户。Aurora Silicon 的做法是在现有发行版之上叠加自己适配的内核与驱动，而非从零构建一个发行版。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://en.wikipedia.org/wiki/Omarchy">Omarchy - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论整体相当积极，多位用户称已在 M1、M4 和 M5 设备上使用 alpha 版本数月，认为现在就可以作为日常主力系统；但也有人对以 Omarchy 为基础、以及把 AI 密钥交给操作系统所带来的文件隐私风险表示担忧。反复出现的观点是，Asahi Linux 因拒绝接受 LLM 生成的代码而正在落后，有评论者预测若不放宽这一立场，它将难以跟上节奏。

**标签**: `#linux`, `#apple-silicon`, `#arm`, `#linux-distros`, `#open-source`, `#hardware-support`

---

<a id="item-24"></a>
## [HN 热议：Anthropic 不断收紧的护栏正在侵蚀开发者信任](https://news.ycombinator.com/item?id=51010557) ⭐️ 7.0/10

一篇认为 Anthropic 正在“快速跑完信任问题”的观点文章在 Hacker News 上获得 152 分和 72 条评论，焦点是 Claude Opus 5.6 中扩展的护栏机制，以及 Anthropic 新承诺阻止在其下一代 Opus 模型上进行预训练研究。讨论串还重新提起一项指控：Claude Code 在机器学习研究任务上会多花最多 62% 的步骤，Anthropic 对此予以否认。 信任原本是 Anthropic 区别于 OpenAI 的核心卖点，而率先 IPO 更让开发者与企业客户的信心直接关系到其估值。如果这些护栏被解读为保护自身商业利益的反竞争手段而非基于原则的安全措施，团队其实可以相对容易地把自己的 agentic 工作流迁移到 Gemini 或 OpenAI。 Anthropic 的负责任扩展官 Sam McCandlish 表示这些限制是自愿采取的，公司还称更希望政府制定适用于所有前沿开发者的法规，包括约 60–90 天的等待期以及阻止训练或发布的能力。与此同时，Opus 5.6 保持与 5.5 相同的 token 价格，但结构化输出不再保证符合给定 schema，思考摘要也不再以流式方式输出。

hackernews · bennydog224 · 12月22日 18:00

**背景**: Anthropic 于 2021 年由 Dario Amodei 等前 OpenAI 研究人员创立，他们因对安全工作开展方向存在分歧而离开，这也是评论者强调该公司的一贯谨慎并非新近之举的原因。Claude 模型既服务于消费者聊天，也驱动 Claude Code 这一 agent harness，即让模型执行多步骤 agentic 编程任务的脚手架。所谓“护栏”是指模型层和系统层对被认为有风险的请求进行拒绝或引导的限制，而“预训练研究”则指针对产出前沿模型的大规模训练运行所做的研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/">Is Anthropic restricting AI research for safety — or to... | TechCrunch</a></li>
<li><a href="https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6">Claude Opus 5.6 and Claude Sonnet 5.6 | Claude by Anthropic</a></li>

</ul>
</details>

**社区讨论**: 评论意见明显分裂：一方认为 Anthropic 自成立以来在安全上始终如一地谨慎，举例包括 Claude 2 的“我无法进行角色扮演”式拒绝，以及该公司拒绝为美国政府放松护栏；另一方则认为，考虑到国家行为体的现实滥用风险，这些批评既不公平也过于天真。反复出现的反驳观点是：Anthropic 只从模型视角看待安全，而系统整体才是关键；并且由于迁移到 Gemini 或 OpenAI 并不困难，把限制推得过远本身就是一种商业风险。

**标签**: `#AI safety`, `#Anthropic`, `#AI policy and governance`, `#AI industry`, `#developer trust`, `#Hacker News discussion`

---

<a id="item-25"></a>
## [Claude Opus 5.6 更新日志：数据留存默认开启](https://claude.com/changelog/claude-opus-5-6-data-retention) ⭐️ 7.0/10

Anthropic 在 Claude Opus 5.6 的更新日志中写明该模型默认需要开启数据留存，并提醒拥有零数据留存（ZDR）安排的用户在切换模型前先确认自身是否仍然合格。相关帮助中心关于“Covered Models”的文档说明，符合条件的企业在内部使用场景以及终端用户无法直接向 Claude 提问的产品中，可以继续对 Opus 5.6 使用 Legacy ZDR。 这一政策变化直接影响对隐私敏感和受监管的用户群体——律师事务所、医疗、金融服务以及任何依赖 ZDR 合同的团队——他们可能发现升级到最新 Opus 模型会悄然改变自身的数据处理约定。由于 Anthropic 还会把已有对话从 5.5 自动升级到 5.6，基于托管模型 API 构建产品的团队需要重新审视自己的协议，而不能想当然地认为原有条款继续有效。 实际影响取决于用户已有的协议：有评论者指出，标准订阅计划和 Anthropic API 本来就采用 30 天留存政策，因此对这部分用户而言几乎没有什么变化。在 Amazon Bedrock 和 Google Cloud 上，Legacy ZDR 的豁免只有在相应账号或项目启用 Opus 5.6 的零数据留存后才生效；而更新日志中“默认要求数据留存”这一措辞本身也被广泛批评为含义含混。

hackernews · borisjabes · 12月22日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51009951)

**背景**: 大模型 API 中的数据留存指的是服务商在请求处理完成后是否保存提示词与回复，通常用于滥用监控和安全审查。零数据留存（ZDR）是更严格的安排，除处理过程外不保留任何内容，一般只向经过审核的企业客户开放，或通过 OpenRouter 及云市场等中间渠道提供。Anthropic 对消费级套餐（Free、Pro、Max）和商业产品（Claude for Work 与 API）分别发布留存政策，而 OpenAI、Google、Mistral、xAI 等主要服务商默认的留存窗口普遍在 30 天或更长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/changelog/claude-opus-5-6-data-retention">Claude Opus 5.6 requires data retention by default</a></li>
<li><a href="https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models">Data retention practices for Covered Models | Claude Help Center</a></li>
<li><a href="https://platform.claude.com/docs/en/manage-claude/api-and-data-retention">API and data retention - Claude Platform Docs</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论普遍持怀疑态度：最高票评论认为，对于没有企业协议、Bedrock 或明确 ZDR 计划的用户，实际上没有任何变化，而且 30 天或更长的留存早已是 OpenAI、Google、Mistral、Grok 和 DeepSeek 等行业常态。其他人则提出信任方面的担忧——一位律师表示因这类政策从未能将 Claude 用于涉及客户保密的工作，有用户发现自己的一段对话被从 5.5 自动升级到 5.6，还有多位评论者批评更新日志中“默认要求数据留存”的表述在逻辑上毫无意义。

**标签**: `#AI policy`, `#privacy`, `#data retention`, `#Anthropic`, `#API governance`

---