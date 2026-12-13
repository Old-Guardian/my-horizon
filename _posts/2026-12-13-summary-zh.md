---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 123 条内容中筛选出 21 条重要资讯。

---

1. [OpenAI 预印本声称证明 abc 猜想并提供大规模 Lean 形式化](#item-1) ⭐️ 9.0/10
2. [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](#item-2) ⭐️ 9.0/10
3. [GPU 图像比对流水线在阿尔茨海默病论文中发现重复使用图片](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 修复 orjson 严重漏洞](#item-4) ⭐️ 8.0/10
5. [OpenAI 发布 GPT-6.3 Astra，2026 年最后一款旗舰模型](#item-5) ⭐️ 8.0/10
6. [Trail of Bits 披露 orjson 存在未修复的严重漏洞](#item-6) ⭐️ 8.0/10
7. [美团发布 LongCat-2.5：1.6 万亿参数原生多模态智能体模型](#item-7) ⭐️ 8.0/10
8. [Cloudflare 开源 security-audit-skill，让编码智能体执行多阶段安全审计](#item-8) ⭐️ 7.0/10
9. [国家网络安全通报中心发布 TeamViewer 预认证远程代码执行高危漏洞预警](#item-9) ⭐️ 7.0/10
10. [OECD 调查：全球仅 6% 成年人每天在工作中使用生成式 AI](#item-10) ⭐️ 7.0/10
11. [华为昇腾与 DeepSeek、Kimi、MiniMax 等深化协同合作](#item-11) ⭐️ 7.0/10
12. [英国 AISI 发布首份前沿 AI 安全技术指南并征求意见](#item-12) ⭐️ 7.0/10
13. [Anthropic 限制 Claude 回答密码学问题，200 余名专家联名反对](#item-13) ⭐️ 7.0/10
14. [得州电网审计：三分之二数据中心并网申请尚无客户](#item-14) ⭐️ 7.0/10
15. [OpenWrt 停止支持旧版本，建议企业自筹资金建立长期支持](#item-15) ⭐️ 7.0/10
16. [DeepMind 回顾十年：AI 糖网筛查累计完成超百万次检查](#item-16) ⭐️ 7.0/10
17. [Claude Managed Agents 登陆 Amazon Bedrock 预览版](#item-17) ⭐️ 7.0/10
18. [美团用本体建模让搜索运营 Agent 真正“看懂”业务数据](#item-18) ⭐️ 7.0/10
19. [美团 Keeta 团队披露客服模型的生产级 RSI 闭环实践](#item-19) ⭐️ 7.0/10
20. [《Agent 评测白皮书》系列 02：美团商家 AI 助手的评测与优化闭环实践](#item-20) ⭐️ 7.0/10
21. [美团详解在「不能出错」的分布式存储系统中使用 AI Coding 的边界](#item-21) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 预印本声称证明 abc 猜想并提供大规模 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 数学团队发布了 2026 年 12 月 11 日的预印本，声称证明了 abc 猜想，并附带了大规模 Lean 形式化。根据发布内容和社区讨论，这批工作还涉及 Vojta 猜想、Schanuel 猜想和扩展黎曼猜想（Extended Riemann Hypothesis）。 如果这一声明通过独立核查，将是里程碑式的结果：abc 猜想可推出数论中一长串著名定理和猜想，而可机器检查的 Lean 工件为审稿人提供的证据远超普通 PDF。据报道，这批工作还在 Levent Alpöge 公布广义黎曼猜想结果后数周内给出了第二个看似独立的黎曼猜想证明，使 AI 辅助数学如何验证与归属的问题更加突出。 评论者估计整套 Lean 开发（不含 mathlib）约 10 万行，其中 abc 部分约 2.7 万行，超越数部分约 7 万行。讨论强调，该声明仍取决于对形式化本身、尤其是其所依赖的公理和定义的独立审计——Lean 证明的可信度取决于其基础，以及形式化陈述是否忠实于目标定理。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Oesterlé 和 Masser 于 1985 年提出，讨论满足 a+b=c 的正整数：它断言 abc 的不同素因子之积通常不能比 c 小太多，许多著名结果都可从中推出。Vojta 猜想由 Paul Vojta 于 1987 年提出，是关于数域上代数簇点的高度的更一般陈述；将其截断形式应用于带有 0、1 和无穷远点的射影直线即可得到 abc 猜想。Lean 是基于依赖类型论的证明助手，其小型内核负责检查证明项，因此大型形式化原则上可以被机器验证，但仍需审计所用公理以及形式化陈述是否正确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Vojta's_conjecture">Vojta's conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: HN 评论者既兴奋又谨慎，他们把这次发布与矩阵乘法指数、整数乘法、VP≠VNP、Erdős–Rado 向日葵猜想等此前的突破串在一条“张量的欧几里得几何”主线上。不少人指出，OpenAI 的扩展黎曼猜想证明似乎独立于 Alpöge 此前的广义黎曼猜想证明，从而在三周内出现了两个 RH 证明，并追问 Alpöge 为何只预先宣布结果却不发布。总体情绪是：Lean 工件让这件事不只是炒作，但最终判断仍要等对形式化和公理的独立检查。

**标签**: `#mathematics`, `#abc-conjecture`, `#lean`, `#formal-verification`, `#ai-for-math`

---

<a id="item-2"></a>
## [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

一份发布在 oss-security 邮件列表的安全披露详细说明了联发科专有 mt_wifi 接入点驱动中的多个漏洞，包括预认证的 WPA2/WPA3 认证绕过、SAE（Dragonfly 握手）密钥恢复以及预认证拒绝服务。该驱动随 GL.iNet、ASUS、小米、TP-Link、Cudy 等厂商的路由器出厂固件一同分发。 联发科 SoC 在消费级路由器和 OpenWrt 支持的设备中占据很大份额，因此这些漏洞的影响范围覆盖家庭网络、准专业级设备以及嵌入式 Linux 部署。预认证绕过和 SAE 密钥恢复会直接破坏 WPA2/WPA3 的核心安全保证。 mt_wifi 是闭源专有驱动，修复依赖厂商固件更新而非上游补丁；披露指出该驱动出现在许多出厂固件中，但并非所有设备都同样易受攻击或可利用。SAE 密钥恢复针对 WPA3 使用的 Dragonfly 握手，该握手原本设计用于抵御离线字典攻击。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2 使用预共享密钥的四次握手，而 WPA3 用 SAE（同时对等认证，又称 Dragonfly 握手）取代它；SAE 是一种基于口令的认证和密钥协商方法，旨在抵御离线字典攻击并提供前向保密。联发科是消费级路由器和嵌入式设备 Wi-Fi SoC 的主要供应商，许多 OpenWrt 设备也采用其芯片。mt_wifi 是联发科专有的接入点驱动，包含在出厂固件中，因此开源社区无法单独修复其中的漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Simultaneous_Authentication_of_Equals">Simultaneous Authentication of Equals - Wikipedia</a></li>
<li><a href="https://pulsegeek.com/articles/sae-dragonfly-handshake-explained-for-secure-wlans/">SAE Dragonfly Handshake Explained for Secure WLANs - PulseGeek</a></li>

</ul>
</details>

**社区讨论**: 评论者指出，WPS 漏洞历史上就曾在 WPS“已禁用”时仍然可利用，并强调联发科在路由器和 OpenWrt 硬件中的普遍存在，还有人贴出了作者更详细的技术分析。另有评论提到 Broadcom 家庭路由器 Wi-Fi 堆栈中的类似缺陷——可未认证远程执行代码且没有 CVE 编号——并询问 UniFi、TP-Link Omada、Firewalla、MikroTik 等准专业设备是否受影响。

**标签**: `#security`, `#wireless-networking`, `#embedded-linux`, `#vulnerability-disclosure`, `#openwrt`

---

<a id="item-3"></a>
## [GPU 图像比对流水线在阿尔茨海默病论文中发现重复使用图片](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 搭建了一套基于 GPU 的图像相似度比对流水线，将同一位研究者论文中的每个图像区域与其他所有图像区域逐一匹配，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换，最终报告在该研究者发表的阿尔茨海默病论文中发现了重复使用的图片区域。 这项工作表明，能够容忍各种变换的自动化图像审计如今成本已低到个人就能对真实文献运行，预示着由 AI 驱动的研究诚信筛查时代的到来——这类筛查最终可能覆盖每一篇已发表论文，而不再只针对被挑出来的可疑对象。 该流水线寻找的是在两个不同论文中出现的相同像素，因此其命中结果只是提示性的，并不构成学术不端的证据；其范围仅限一位作者而非系统性综述，文章还指出被撤稿的论文往往丢失了图片文件，许多 NIH 作者手稿也从未包含图片文件，这给任何大规模审计都带来了困难。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 研究诚信领域的图像取证主要寻找重复的图片面板——即把同一张图像或其局部当作不同实验的结果来呈现，这是一种众所周知的数据伪造形式，Proofig AI 等商业工具已向出版方提供自动化的重复检测服务。阿尔茨海默病领域对此类发现格外敏感，因为围绕“淀粉样蛋白级联假说”（认为 β-淀粉样蛋白的积累驱动疾病）存在长期争论；多项靶向淀粉样蛋白的临床试验失败，催生了一种流行但有争议的叙事，即学术造假把整个领域带偏了方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ar5iv.labs.arxiv.org/html/2102.01874">Learning to identify image manipulations in scientific publications</a></li>
<li><a href="https://www.proofig.com/">Image Integrity & Image Plagiarism Checker for Research | Proofig AI</a></li>
<li><a href="https://academic.oup.com/brain/article/146/10/3969/7162122">The amyloid cascade hypothesis: an updated critical review</a></li>

</ul>
</details>

**社区讨论**: 一位被多次引用的阿尔茨海默病研究者（h-index 为 35）反驳了 Hacker News 上常见的说法——即少数造假论文把整个领域带上了注定失败的淀粉样蛋白之路，他认为淀粉样蛋白的致病作用属于医学中被重复验证最多的发现之一。其他评论者预测 AI 终将曝光所有诚信不足的研究者，建议将该方法扩展为所有论文图像之间的全量比对，并呼吁建立可长期追溯的记录以追究造假责任；也有读者遗憾地表示，Handmer 借助 AI 生成的文字让这篇本有价值的文章读起来颇为吃力。

**标签**: `#research-integrity`, `#computer-vision`, `#image-forensics`, `#scientific-publishing`, `#AI-for-science`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 修复 orjson 严重漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 2026 年 12 月 11 日发布 2026.12.2 热修复版本，用于解决 Python JSON 库 orjson 中尚未修补的严重漏洞——该漏洞可能允许远程攻击者绕过身份验证并访问系统。作为临时措施，所有仍运行 2026.12.1 的系统其 Nabu Casa 远程访问已被禁用，如有需要可临时重新启用。 由于 orjson 是远超 Home Assistant 范围的常用 Python 依赖，这一底层漏洞影响的是整个 Python 生态中相当大的一部分，而不只是某个家庭自动化平台。对于 Home Assistant 庞大的自托管用户群而言，这是一次罕见的“立即升级”级别通告，而远程访问被切断也说明上游库的风险会级联演变为产品层面的服务变更。 该漏洞由 Trail of Bits 于 2026 年 12 月 10 日披露，据称可导致代码执行与 JSON 缓存投毒；Trail of Bits 发布了一个持续维护的分支 meteorjson，并建议迁移到 pydantic_core 或 Python 内置的 json 模块。Home Assistant 的修复方式是用 meteorjson 替换 orjson，项目方还指出某些安装方式似乎尚无可用更新。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: orjson 是一个面向 Python 的快速 JSON 解析与序列化库，以速度和正确性著称，常用于处理 API 数据与持久化数据。JSON 处理处在不可信输入与应用逻辑的交界处，因此这里的缺陷往往格外危险。Home Assistant 是一个开源家庭自动化平台，通常运行在树莓派、迷你主机或容器中，并可通过 Nabu Casa Cloud 实现可选的远程访问。当关键依赖的漏洞无法在上游修复时，下游项目只能自行打补丁、内置依赖或替换该库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/">Unpatched critical orjson Python library flaws allow code execution</a></li>

</ul>
</details>

**社区讨论**: 评论者的态度总体务实：多人称赞 Home Assistant 一键备份加升级的流程是他们见过最顺畅的升级体验，也有人表示自己本来就仅通过 WireGuard 访问实例，因而大体未受影响。讨论还引出一个更宏观的争论：这个“把上百万个东西套在一件风衣里”的单体式平台是否仍然合理，还是借助 AI 自行拼装模块化自托管组件更合适。

**标签**: `#security`, `#vulnerabilities`, `#home-assistant`, `#open-source`, `#python`

---

<a id="item-5"></a>
## [OpenAI 发布 GPT-6.3 Astra，2026 年最后一款旗舰模型](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) ⭐️ 8.0/10

OpenAI 发布了 GPT-6.3 Astra，Simon Willison 认为这很可能是该公司 2026 年的最后一款旗舰模型。OpenAI 自行公布的测试结果显示，Astra 在 Terminal-Bench 4.1 上的成绩同时超过 Gemini 4 Neon 和 Claude Fable 5.2，而每任务成本仅为 Fable 的约十分之一；与此同时，ChatGPT Plus、Pro 和 Business 用户的使用额度提升至原来的 3 倍，API 标准模式和快速模式的响应速度也提升了 25%。 OpenAI 的新一代前沿模型会直接改变开发者在选型时所参照的排行榜格局，而这次的关键差异不仅是分数，更是每任务成本。订阅用户额度提升 3 倍，加上更快更便宜的 API 服务，可能促使许多团队把生产负载切换到 Astra，而不是为了 1 分的智能指数优势支付高额溢价。 Artificial Analysis 仍将 Claude Fable 5.2 Max 排在 GPT-6.3 Astra Max 之前 1 分，但指出 Fable 为这 1 分领先每任务要多消耗约 23 万个输出 token，而 Astra 相比 GPT-6.2 提升 2 分仅多花约 4 千个输出 token。Astra 还突破了仅支持图像输入的限制，支持直接音频输入、基于工具的视频理解模式（客户端执行 `video_read_call`，返回 base64 帧图像与 WAV 音频），以及可设定最长 24 小时截止时间的实验性持久推理模式。

rss · Simon Willison · 12月11日 22:30

**背景**: Terminal-Bench 是一个开源基准，用于衡量智能体在沙盒终端中完成长时间、贴近真实工作的任务的能力；4.1 版本保留了 4.0 中由社区贡献并经维护者审核的 66 个任务，并对它们的验证器进行了更新。Artificial Analysis 是一家第三方评测机构，其 Intelligence Index 将众多基准汇总为单一排名，由于厂商自报的跑分很少经过独立审计，该榜单被广泛引用。每任务成本（消耗的输出 token 数乘以单价）已经比每 token 价格更具决策参考价值，因为智能体模型在解决同一问题时的“啰嗦程度”可能相差极大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vals.ai/benchmarks/terminal-bench-4-1">Terminal - Bench 4 . 1 Leaderboard and Methodology | Vals AI</a></li>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models from OpenAI ...</a></li>
<li><a href="https://www.cloudzero.com/blog/llm-token-cost/">LLM token cost: pricing per token explained - cloudzero.com</a></li>

</ul>
</details>

**标签**: `#LLM`, `#OpenAI`, `#model-release`, `#benchmarks`, `#cost-efficiency`

---

<a id="item-6"></a>
## [Trail of Bits 披露 orjson 存在未修复的严重漏洞](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

2026 年 12 月 10 日，安全研究公司 Trail of Bits 发布公告，披露了 Python 快速 JSON 库 orjson 中的严重漏洞，并且未能促使维护者发布修复版本。该机构建议用户彻底移除 orjson，或迁移到其发布的 meteorjson——这是一个保持 orjson 3.13.0 API 兼容的替代分支。 orjson 是 PyPI 上排名第 155 位的热门包，月下载量约 2.27 亿次，并且是 vLLM、DSPy、Streamlit 和 AutoGPT 等项目的依赖，因此这些未修复漏洞在整个 AI 与开发者工具生态中造成了广泛的下游供应链风险。由于上游没有修复版本，所有使用 orjson 解析不可信 JSON 的项目都必须自行决定是否迁移。 据 Trail of Bits 说明，这些漏洞在处理不可信输入时可能导致代码执行和 JSON 缓存投毒，而这正是 orjson 最常见的用途之一。meteorjson 分支支持 CPython 3.10 至 3.15，Trail of Bits 仅承诺在 2027 年 5 月 31 日之前修复该分支中确认的安全漏洞，此后不保证继续提供支持。

rss · Simon Willison · 12月11日 08:30

**背景**: orjson 是一个由 Rust/C 实现的第三方 Python JSON 库，在基准测试中是最快的 Python JSON 实现，并原生支持 dataclass、datetime、numpy 数组和 UUID，因此被众多性能敏感的项目广泛采用。Trail of Bits 是成立于 2012 年的知名安全研究与审计公司，还开发了 Slither、Echidna 等被广泛使用的工具。在开源供应链中，漏洞通常由上游维护者修复；当维护者不响应时，常见的应对方式是社区分支（fork），但这会把打补丁的责任转移给采用该分支的一方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://github.com/trailofbits/meteorjson/">GitHub - trailofbits/meteorjson: Efficient JSON parsing ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>

</ul>
</details>

**标签**: `#security`, `#python`, `#open-source`, `#supply-chain`, `#json`

---

<a id="item-7"></a>
## [美团发布 LongCat-2.5：1.6 万亿参数原生多模态智能体模型](https://tech.meituan.com/2026/11/02/Meituan-LongCat-2.5.html) ⭐️ 8.0/10

美团正式发布 LongCat-2.5，这是一个面向长程智能体任务的原生多模态模型，总参数量达 1.6 万亿，每个 token 约激活 480 亿参数。该模型在 LongCat-2.0 基础上进一步强化了原生视觉理解与智能体编程能力，并于 2026 年 11 月 10 日以 MIT 协议正式开源，支持商用推理部署与二次训练且无需额外授权。 这是来自中国大型平台公司的一次前沿规模发布，且明确瞄准智能体工作负载而非单纯对话，说明竞争重心正转向能够端到端执行长链条多步任务的模型。MIT 协议对如此规模的模型而言相当宽松，降低了企业自行部署或微调大型多模态智能体模型的门槛。 LongCat-2.5 采用混合专家（MoE）架构，因此每个 token 仅激活 1.6 万亿参数中的约 480 亿，并据称支持一百万 token 的上下文窗口。美团强调其在复杂代码库开发、完整项目构建、Visual Coding 与专业办公场景中的能力提升，但最初的发布文本本身并未给出基准测试数字或评测方法。

rss · 美团 Blog · 12月13日 06:17

**背景**: 混合专家（MoE）是一种把模型拆分为众多专门化子网络（即“专家”）、并让每个 token 只经过其中一小部分的架构，从而将模型容量与单 token 计算成本解耦；这正是 1.6 万亿参数模型能以约 480 亿激活参数运行的原因。所谓“长程”智能体任务，是指需要连续执行几十甚至上百步动作、累计产生的 token 总量远超单个上下文窗口上限的复杂任务，因此长上下文与可靠的工具调用能力尤为关键。“原生多模态”意味着视觉能力是在训练阶段内建于模型之中，而非通过单独的适配器外挂；“智能体编程”则指模型能够跨整个代码仓库进行规划与修改代码，而不仅是补全单行代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.meituan.com/2026/11/10/Meituan-LongCat-2.5-Open-Source.html">美团 LongCat-2.5 正式开源：从看见，到抵达 | 美团 · 技术团队</a></li>
<li><a href="https://juejin.cn/post/7706152074170417195">美团 LongCat-2.5 开源：从看见，到抵达美团正式开源 LongCat-2.5，采...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1953744398488696204">MoE技术详解：稀疏激活让大模型高效 - 知乎</a></li>

</ul>
</details>

**标签**: `#multimodal LLM`, `#agents`, `#mixture-of-experts`, `#model release`, `#agentic coding`

---

<a id="item-8"></a>
## [Cloudflare 开源 security-audit-skill，让编码智能体执行多阶段安全审计](https://github.com/cloudflare/security-audit-skill) ⭐️ 7.0/10

Cloudflare 发布了开源（MIT 许可）的 cloudflare/security-audit-skill，这个 skill 能把编码智能体变成安全审计员：它可以审计整个代码库、在 CI 中针对基线审计结果评审每次改动，还能运行由多个隔离智能体组成的六阶段工作流，在沙箱中复现漏洞。该仓库正是后来演变为 Cloudflare 全舰队漏洞发现系统的单仓库起点，相关方法记录在其博客文章《Build your own vulnerability harness》中。 它把一套源自生产环境的、输出机器可读结果的安全审计流程封装成可直接安装的 skill，任何已经在用 Claude Code、OpenCode、Codex 等智能体框架的团队都能获得结构化的安全评审，而不只是随手写提示词。这也标志着 "skill" 正成为智能体安全工具的发布形态，推动 AI 辅助的漏洞发现从研究演示走向日常 CI 实践。 在 medium 强度下，完整审计一个中型仓库大约需要 1–2.5 小时、花费 17–51 美元，小型仓库则需 20–40 分钟；默认审计不执行任何代码，因此发现只是有力的线索而非确凿证据。它需要一个支持子智能体的框架（OpenCode、Claude Code、Codex 或 Pi / oh-my-pi）、Node.js 18 及以上版本和 git，并且在启动智能体、向漏洞公告数据库提交包名或拉取依赖源码之前都会征求用户同意。

rss · GitHub Trending - Daily · 12月13日 06:16

**背景**: 编码智能体的 "skill" 是一组打包好的指令和辅助脚本，Claude Code 这类框架会从 ~/.claude/skills/ 这样的固定目录加载它，从而让智能体获得新的专门能力。Cloudflare 此前介绍过一套规模大得多的内部漏洞发现系统，包含分阶段流水线、对抗式评审和自动分诊；本次开源的正是该系统演化而来的单仓库精简版本。所谓 "沙箱复现"，是指智能体在隔离环境中编写并运行概念验证代码，在提交报告前确认疑似漏洞确实可被利用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/cloudflare/security-audit-skill">GitHub - cloudflare/ security - audit - skill : A coding - agent skill for...</a></li>
<li><a href="https://www.remio.ai/post/cloudflare-security-audit-skill-turns-ai-code-review-into-an-adversarial-workflo">Cloudflare Security Audit Skill Turns AI Code Review Into an...</a></li>
<li><a href="https://techbytes.app/posts/cloudflare-vulnerability-harness-agentic-triage/">Cloudflare Details Agentic Vulnerability Harness | Tech Bytes</a></li>

</ul>
</details>

**标签**: `#security-auditing`, `#AI-agents`, `#developer-tools`, `#open-source`, `#CI/CD`

---

<a id="item-9"></a>
## [国家网络安全通报中心发布 TeamViewer 预认证远程代码执行高危漏洞预警](https://www.ithome.com/1/041/120.htm) ⭐️ 7.0/10

国家网络安全通报中心针对 CVE-2026-125690 发布高危漏洞预警，该漏洞存在于 TeamViewer 客户端，攻击者无需身份认证、无需用户交互即可远程执行任意代码，通报要求相关单位尽快修复。漏洞影响 TeamViewer Remote、Tensor 和 ONE 三条产品线，覆盖 Windows、macOS、Linux、Android 和 iOS 平台，还包括 Windows 7/8 上的 15.64、14.7、13.2 等历史分支。 TeamViewer 全球客户超过 60 万家，累计连接设备约 25 亿台，同时在线设备可达 4500 万台，如此庞大的装机量意味着这个可远程触发的预认证 RCE 影响面极广。远程接入工具通常拥有高于普通业务系统的权限，且大量部署在营业网点和生产线的无人值守主机上，一旦被攻陷，风险可能沿既有远程运维和信任关系向网络管理面、边缘节点扩散。 TeamViewer 官方表示暂未发现漏洞遭利用的迹象，为降低风险已暂缓公布技术细节，目前也没有公开的 PoC。修复版本包括桌面端完整客户端、Host、QuickSupport、便携版及 Windows ARM 客户端升级至 15.84.7 或更高，Android QuickSupport 升级至 15.84.325、Host 至 15.84.326，iOS QuickSupport 至 15.84.419，Windows 7/8 的 15.64 分支升级至 15.64.12、14.7 分支至 14.7.48883、13.2 分支按公告版本升级；无法及时升级的设备应先停用 TeamViewer 应用与服务，并限制远程访问来源、遵循最小权限原则并启用多因素认证。

rss · IT HOME · 12月13日 03:54

**背景**: 预认证远程代码执行指的是恶意网络输入在通过任何身份校验之前就已到达危险代码路径，攻击者既不需要凭据，也不需要有效会话或内网立足点，只要目标终端网络可达且存在漏洞即可。TeamViewer 是广泛使用的远程支持和远程运维工具，Tensor 和 ONE 是其面向企业的版本，提供集中的设备、用户与租户管理能力。历史分支之所以值得关注，是因为工业和零售环境常常仍在使用运行旧版 TeamViewer 的 Windows 7/8 机器，这些设备在资产清点中很容易被遗漏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/glossary/pre-auth-remote-code-execution/">What Is Pre-Auth Remote Code Execution? Definition</a></li>
<li><a href="https://www.teamviewer.com/en/legal/product-descriptions/teamviewer-tensor/">Product description: TeamViewer Tensor | TeamViewer</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability-disclosure`, `#remote-access`, `#CVE`, `#patching`

---

<a id="item-10"></a>
## [OECD 调查：全球仅 6% 成年人每天在工作中使用生成式 AI](https://www.ithome.com/1/041/115.htm) ⭐️ 7.0/10

经合组织（OECD）联合谷歌与益普索（Ipsos）发布了迄今覆盖范围最广的职场生成式 AI 使用调查，覆盖 62 个国家、逾 7 万名受访者（约占全球人口四分之三、全球经济产出 90% 以上），结果显示仅有 6% 的成年人每天在工作中使用 AI，而在使用者中只有五分之一将其用于自己认为最重要的工作任务。OECD 估算，这一普及水平只能带来每年 0.2 至 0.6 个百分点的额外生产率增长，弱于 AI 相关企业股价与投资数据所暗示的未来收益。 这些发现表明，涌入 AI 模型的巨额资本与人们实际工作方式中目前可见的有限而失衡的变化之间，正形成越来越大的落差；这对任何研究 AI 宏观经济效益、劳动力市场影响或当前 AI 估值可持续性的人来说都很重要。由于调查同时覆盖富裕与欠发达经济体，它还显示不同收入水平的普及障碍差异明显，为政策制定者提供了具体的着力点。 在 OECD 成员国中，以色列和荷兰的每日工作使用率最高，比利时、拉脱维亚和土耳其最低；非 OECD 国家整体使用率偏低，但巴西是明显的高使用率例外，而欧洲国家的采用水平与美国相近。障碍因地区而异：发达经济体主要担忧数据隐私和带偏见的输出，较贫穷国家则受制于缺乏培训和数字接入受限；此外，从未使用过 AI 的人群对其危险的担忧程度是对其益处兴奋程度的五倍，OECD 警告这种情绪可能拖慢高收入国家的普及步伐。

rss · IT HOME · 12月13日 03:33

**背景**: OECD（经济合作与发展组织）是总部位于巴黎的政府间组织，成员多为发达经济体，经常发布有关技术与劳动力市场的比较调查。所谓“生成式 AI”，指聊天机器人、图像生成器等按需生成文本、代码或图像内容的模型，正是自 2022 年底以来掀起投资热潮的技术。报告中的生产率数字以年度增长的百分点表示：0.2 至 0.6 个百分点的贡献虽然真实，但相对历史上整体经济增长率仍属有限，这正是它低于 AI 公司股市估值所隐含预期的原因。调查还区分了“工作中每天使用”与零散尝试，这一衡量标准比常见的那种总体采用率统计更为严格。

**标签**: `#AI adoption`, `#generative AI`, `#AI economics`, `#labor market`, `#AI policy`

---

<a id="item-11"></a>
## [华为昇腾与 DeepSeek、Kimi、MiniMax 等深化协同合作](https://www.ithome.com/1/041/108.htm) ⭐️ 7.0/10

12 月 12 日在北京举行的 2026 昇腾开源软件大会上，华为宣布与 DeepSeek、月之暗面 Kimi、MiniMax、中国电信、科大讯飞等围绕昇腾原生算子、推理与训练适配、超节点协同设计深化合作。大会同时发起开源软件生态共建倡议，开放原子开源基金会、中国信息通信研究院、全球计算联盟、模型厂商、高校及主流开源社区等共同参与。 多家头部模型厂商同时站台，说明中国大模型公司正把昇腾当作一等公民的目标平台，而非退而求其次的移植对象，这为一条可行的非 CUDA AI 技术栈增添了说服力。如果昇腾超节点上的软硬协同真能兑现，中国 AI 算力的竞争焦点可能从芯片原始规格转向系统级集成与软件成熟度。 MiniMax M4 将 MSA2 稀疏注意力与 MFlashKV 结合，通过芯模协同和算子深度优化把单 Token 所需 KV 容量降低 4 倍；Kimi 的 K3.1 Pro 已在昇腾超节点上完成 0Day 推理适配；中国电信 Xing4.1-Preview 千亿参数 MoE 则按深度亲和昇腾超节点进行设计。华为还称昇腾可支撑下一代 10T 级模型预训练，并全面拥抱 Triton、PyTorch、vLLM、SGLang、verl 等社区，但相关发布并未附带基准测试或独立评测。

rss · IT HOME · 12月13日 02:53

**背景**: 昇腾超节点是华为的机架级 AI 计算系统，通过高速互联把多台服务器连接成一台大算力机器，这种架构特别针对混合专家（MoE）模型的全连接通信模式。昇腾芯片需要通过华为的 CANN 软件栈来编程，其地位大致相当于英伟达 GPU 上的 CUDA，因此“昇腾原生算子”指的是为昇腾重写并调优的核心计算算子，而不是仅靠兼容层跑起来。KV 缓存是随上下文长度和批大小增长的注意力状态，是长上下文推理的主要显存瓶颈；MiniMax 的 MSA2 减少必须保留的 KV 容量，MFlashKV 则把冷 KV 下沉到本地或远端 SSD。所谓“0Day 适配”指新模型在发布当天即可在硬件上运行，而无需数周的移植工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/昇腾超节点/67679331">昇腾超节点 - 百度百科</a></li>
<li><a href="https://blog.csdn.net/2601_96207100/article/details/172056389">MiniMax M4国产新一哥 | MSA2与MFlashKV详解 - CSDN博客</a></li>
<li><a href="https://www.huawei.com/cn/news/2026/9/hc-ascend960-supernode">华为发布全球首个采用NPO的超节点——昇腾960超节点 - 华为</a></li>

</ul>
</details>

**标签**: `#Huawei Ascend`, `#AI infrastructure`, `#LLM inference`, `#open-source ecosystem`, `#hardware-software co-design`

---

<a id="item-12"></a>
## [英国 AISI 发布首份前沿 AI 安全技术指南并征求意见](https://www.ithome.com/1/041/085.htm) ⭐️ 7.0/10

英国人工智能安全研究所（AISI）发布了首份《前沿 AI 模型安全开发技术指南》草案，并面向社会公开征求意见。该草案主要涉及高风险 AI 内部应用监控、自动化 AI 研究透明度，以及重大项目关键阶段前的风险记录三大领域。 这份指南推动前沿 AI 安全从宽泛原则走向开发者可能需要遵循的具体技术实践。Anthropic、谷歌 DeepMind 和 OpenAI 对早期版本提供反馈，表明主要实验室正在参与这一进程，但 AISI 强调参与反馈并不代表它们认可文件内容。 草案要求企业提出明确且可验证的安全声明，并提供相应证据，同时接受独立专家和政府部门的审查。指南还要求建立能够发现并阻止有害行为的监控机制，即使 AI 系统试图规避监督；企业还需准确披露研发进度，并在启动大型模型训练任务前指定一名承担责任的高管。

rss · IT HOME · 12月13日 00:42

**背景**: 英国人工智能安全研究所是英国政府设立的机构，其公开使命是降低 AI 快速且意外进步给英国和人类带来的意外风险。前沿 AI 模型指能力最强的通用 AI 系统，而 AISI 已警告称，随着模型能力增强和 AI 辅助研究加速，对其进行有效监控正变得越来越困难。该文件目前是技术最佳实践草案，而非最终监管规则，因此征求意见阶段旨在定稿前收集反馈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices">Towards safer frontier AI development: our first technical ...</a></li>
<li><a href="https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6b1a8f3e7d6b797ca98761b3_Technical_Best_Practice_for_Monitoring_of_Frontier_AI_Systems.pdf">Technical Best Practice for Monitoring of Frontier AI Systems</a></li>
<li><a href="https://www.gov.uk/government/organisations/ai-safety-institute">AI Safety Institute - GOV.UK</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI governance`, `#frontier models`, `#policy`, `#responsible AI`

---

<a id="item-13"></a>
## [Anthropic 限制 Claude 回答密码学问题，200 余名专家联名反对](https://www.ithome.com/1/041/077.htm) ⭐️ 7.0/10

Anthropic 于当地时间本周三更新 Claude 的用户政策，禁止该模型回答与密码学相关的数学问题，研究人员称 OpenAI 也为 ChatGPT 增加了类似限制。对此，约 200 名密码学专家和学者联名发表公开信，认为这些限制严重削弱了他们测试和设计支撑互联网私密通信的加密系统的能力。 前沿 AI 模型如今已是少数能够支撑大规模密码分析和密码设计的实用工具之一，对所有用户一刀切地封禁密码学相关工作，等于抽走了过去由庞大研究群体承担的能力；更关键的是，这些限制甚至连 Anthropic 自家网络安全验证计划中经过审核的安全研究人员也一并覆盖。这场争议是双重用途 AI 治理的一次具体而早期的检验：谁能获得强大模型的“可信访问”权限，以及安全限制应当按用户身份分级，还是无差别地施加于所有人。 据报道，这些限制适用于 Claude 的所有用户，而非仅针对未经验证的账号；Anthropic 联合创始人萨姆·麦克坎德利斯将此次调整表述为“让 Claude 尽可能难以被滥用”，同时“将日益强大的 AI 交到防御者手中”。公开信签署者包括纽约梅隆银行的首席密码学家、微软专业云安全工程解决方案负责人，以及当前互联网密码系统背后的多位研究人员；不过相关报道为二手转述（IT 之家编译 Business Insider），并未引用政策原文措辞。

rss · IT HOME · 12月13日 00:01

**背景**: 公钥密码学及相关数学是 HTTPS/TLS 连接、端到端加密通信以及绝大多数互联网私密通信的安全基础，人们对这些系统的信心来自众多研究者多年反复寻找其弱点的过程。密码学是典型的双重用途领域：能揭示已部署密码缺陷的技术，同样可以被用来攻击真实系统，因此各家实验室会设立“可信访问”或验证计划，先审核研究者身份再开放相应能力。此次争议的大背景还包括政府对 AI 辅助密码分析的关注升温——据报道，美国国家安全局（NSA）正在权衡对 AI 驱动的密码学研究的限制，且多家实验室据称应其要求暂停了敏感研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://cyberpress.org/nsa-restrict-ai-cryptography-research/">NSA Moves to Restrict AI Cryptography Research as Google ...</a></li>
<li><a href="https://aiguru.ae/insights/glossary/dual-use">Dual Use — AI Glossary | AI Guru® Insights — UAE</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#AI safety`, `#cryptography`, `#security research`, `#dual-use governance`

---

<a id="item-14"></a>
## [得州电网审计：三分之二数据中心并网申请尚无客户](https://www.ithome.com/1/041/068.htm) ⭐️ 7.0/10

负责运营得州电网的独立机构 ERCOT 发布了“Batch Zero 资格验证报告”，发现申请接入电网的 429 个拟建数据中心项目中，有 286 个（约 67%）尚未找到客户。该机构对首批 252 份申请中的 18 份进行了重新分类，这一决定导致至少一个 400 兆瓦项目暂停建设。 投机性的“幽灵”项目会抬高公用事业单位用于规划新增发电与输电的需求预测，最终可能让居民为那些从未落地的 AI 负载所配套的基础设施买单。反过来，如果对申请队列打太多折扣，则可能造成投资不足，拖慢美国增长最快的市场之一的 AI 数据中心建设。 此次审计针对的是寻求接入 ERCOT 电网的 75 兆瓦及以上大型负载；这些“幽灵”需求来自开发商在多个候选厂址重复提交申请、多个项目争抢同一家 AI 客户，以及首次涉足此类设施的开发商（其完工概率相对更低）。ERCOT 给出的是附带验证、整改、例外与争议处理条件的临时性 Batch Zero 分类，而非正式的并网通电批准。

rss · IT HOME · 12月12日 23:25

**背景**: ERCOT 是得州的独立系统运营商，其电网在很大程度上与美国其他电网隔离，因此几乎必须完全依靠自身来规划发电与输电。数据中心这类大型用电户必须先申请并网，而这些申请会直接进入决定新增发电装机规模的需求预测之中。由于提交并网申请成本低廉且不具约束力，开发商可以一次性排入大量投机性申请，也就是分析师所称的“幽灵项目”。研究机构伍德麦肯兹估计，AI 数据中心向公用事业单位和电网运营商申请的电力中，大约有三分之二最终不会实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.utilitydive.com/news/most-data-centers-planned-texas-no-end-use-customer-under-contract-ercot/877057/">Most data centers planned in Texas ‘have no end-use... | Utility Dive</a></li>
<li><a href="https://kilowattlogic.com/news/ercot-data-center-batch-zero-interconnection-march-2026">ERCOT Batch Zero Classifications Issued Sep. 3 (2026) | KilowattLogic</a></li>
<li><a href="https://www.flowverify.co/blog/texas-data-center-ghost-demand-2026">Texas Froze Data Center Power Hookups Over Ghost Demand</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#data centers`, `#energy and power grids`, `#AI economics`, `#regulation and policy`

---

<a id="item-15"></a>
## [OpenWrt 停止支持旧版本，建议企业自筹资金建立长期支持](https://lwn.net/Articles/1112900/) ⭐️ 7.0/10

OpenWrt 项目在其 openwrt-announce 邮件列表中宣布，将不再为上一个主要版本提供支持：每个稳定版本只维护到下一个主要版本发布为止。公告建议仍依赖旧版本的企业参照 Debian 的长期支持（LTS）模式，出资建立自己的长期维护服务，而不要指望志愿者免费维护。 OpenWrt 被大量路由器、嵌入式与物联网设备采用，使用者包括爱好者、运营商和商业厂商，因此缩短支持窗口会直接改变那些可能部署多年的硬件设备的安全生命周期。这一举措也把一个被广泛使用的社区项目的志愿者疲劳与资金问题摆上台面，与 Debian LTS 所引发的可持续性讨论如出一辙。 该项目表示，维护旧版本需要大量精力，而发布管理由一小群志愿者在业余时间承担；它把这一改变描述为坦诚面对能力边界，而不是承诺无法可靠兑现的支持。实际影响是：一旦下一个主要版本发布，旧版本系列的用户就不应再期待安全修复，后续支持只能依靠商业或社区资助的项目。

rss · LWN.net · 12月11日 14:06

**背景**: OpenWrt 是一个面向嵌入式设备的开源 Linux 操作系统，主要用作路由器固件，并按版本发布稳定版本（例如接替 24.10 的 25.12 系列）。与许多由志愿者驱动的发行版一样，它过去会在新版本发布后继续为旧的稳定分支提供安全补丁，这非常消耗维护者时间。Debian 也曾面临同样的问题，于是建立了 Debian LTS：由一个独立的志愿者与赞助方团队把每个稳定版本的安全支持延长到至少五年，Freexian 等公司还在其之上提供扩展支持服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.debian.org/lts/">Debian -- Debian Long Term Support</a></li>
<li><a href="https://www.freexian.com/lts/extended/">Debian Extended LTS by Freexian</a></li>
<li><a href="https://openwrt.org/">[ OpenWrt Wiki] Welcome to the OpenWrt Project</a></li>

</ul>
</details>

**标签**: `#openwrt`, `#embedded-linux`, `#security`, `#open-source-sustainability`, `#release-management`

---

<a id="item-16"></a>
## [DeepMind 回顾十年：AI 糖网筛查累计完成超百万次检查](https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/) ⭐️ 7.0/10

Google Research/DeepMind 发布了一篇回顾文章，纪念其 2016 年发表在 JAMA 上、利用深度学习检测糖尿病视网膜病变的论文问世十周年，并指出该技术此后已发展为授权给第三方合作伙伴的 AI 模型，在印度、泰国和澳大利亚完成了超过一百万次筛查。这一里程碑统计的是真实临床筛查次数，而非研究阶段的验证数据集。 这是目前最清晰的信号之一：一项具有里程碑意义的医疗 AI 研究成果能够走完漫长路径，真正进入规模化常规临床部署，尤其是在资源受限的筛查场景中。这对仍在争论此类模型能否在试验之外产生实际价值的卫生系统、监管机构和其他医学影像 AI 开发者而言意义重大。 该模型并非由 Google 直接部署，而是授权给合作伙伴并由其适配本地诊所，因此公布的数字反映的是合作伙伴的累计部署量，而非一项受控研究。这篇博客文章属于回顾性、宣传性质的内容，给出的是筛查数量，而不是新的诊断准确率、患者结局或成本效益数据。

rss · Google Deepmind Blog · 12月11日 17:00

**背景**: 糖尿病视网膜病变是工作年龄成年人中可预防性失明的主要原因之一，通过定期眼底照相进行早期发现能够显著减少视力损害。但阅片通常需要经过培训的阅片师和眼科医生，而许多中低收入地区这类人员十分稀缺，这正是人们寄希望于自动化深度学习筛查来扩大可及性的原因。Google 与眼科医生合作于 2016 年发表在 JAMA 上的论文显示，在大规模视网膜图像集上训练的深度卷积神经网络检测“需转诊的糖尿病视网膜病变”的表现可与人类阅片师相当，该研究后来成为医学影像 AI 领域被广泛引用的概念验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/">10 years: From a landmark paper to one million AI eye screenings</a></li>
<li><a href="https://www.nature.com/articles/s41467-021-23458-5">A deep learning system for detecting diabetic retinopathy ... From Retinal Pixels to Patients: Evolution of Deep Learning ... A deep learning system for predicting time to progression of ... Using AI to predict retinal disease progression - Google DeepMind [2511.11065] From Retinal Pixels to Patients: Evolution of ... Development and Validation of a Deep Learning Algorithm for ...</a></li>
<li><a href="https://www.nature.com/articles/s41591-023-02702-z">A deep learning system for predicting time to progression of ... Using AI to predict retinal disease progression - Google DeepMind [2511.11065] From Retinal Pixels to Patients: Evolution of ... Development and Validation of a Deep Learning Algorithm for ...</a></li>

</ul>
</details>

**标签**: `#AI healthcare`, `#medical imaging`, `#DeepMind`, `#diabetic retinopathy`, `#clinical deployment`

---

<a id="item-17"></a>
## [Claude Managed Agents 登陆 Amazon Bedrock 预览版](https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/) ⭐️ 7.0/10

AWS 与 Anthropic 推出了 Amazon Bedrock 上的 Claude Managed Agents 预览版，Anthropic 的托管智能体循环作为 AWS 服务运行，模型调用在客户自己账户中的 IAM 角色下执行。工具运行在客户控制的环境中，私有系统则通过 AgentCore Gateway 访问。 这为 Bedrock 开发者提供了一种采用 Anthropic 托管智能体循环的方式，同时将工具执行、私有系统访问和身份边界保留在客户账户内的 AWS 原生控制之下。这种将智能体编排与工具执行分离的做法，是企业生产环境中部署智能体时可复用的安全与隔离模式。 该预览版将每个内置工具调用路由到客户的 tool runner，并将每个 MCP 工具调用路由到 AgentCore Gateway，因此工具执行和私有系统访问都留在客户控制的环境中。该公告是对预览版的架构概述，并未提供基准测试或评估证据。

rss · AWS Machine Learning Blog · 12月11日 16:12

**背景**: Claude Managed Agents 将智能体的组成部分虚拟化为三部分：session，即记录所发生事件的只追加日志；harness，即调用 Claude 并路由工具调用的循环；以及 sandbox。Amazon Bedrock AgentCore Gateway 是一个完全托管的 AI 网关，为智能体连接工具、其他智能体和 LLM 提供单一安全入口。IAM 角色是 AWS 中用于限定智能体或工作负载在调用模型及其他资源时所拥有权限的机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html">Claude Managed Agents for Amazon Bedrock... - Amazon Bedrock</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html">Amazon Bedrock AgentCore Gateway: A secure AI gateway for ...</a></li>
<li><a href="https://www.anthropic.com/research/managed-agents">Scaling Managed Agents with stable interfaces \ Anthropic</a></li>

</ul>
</details>

**标签**: `#agents`, `#AWS Bedrock`, `#Anthropic Claude`, `#cloud infrastructure`, `#security and IAM`

---

<a id="item-18"></a>
## [美团用本体建模让搜索运营 Agent 真正“看懂”业务数据](https://tech.meituan.com/2026/12/10/Agent-Ontology-in-meituan.html) ⭐️ 7.0/10

美团技术团队发布工程实践文章，介绍了在服务零售搜索运营 Agent 中引入本体（Ontology）的做法：通过对实体、关系与指标口径进行建模，让 Agent 能够自主完成取数、异动诊断与归因分析，而不再依赖临时的 SQL 拼接或人工逐步引导。团队同时搭建了面向长程任务的分层评测体系，并以评测结果反向驱动本体的持续优化。 它给出了一个把 LLM Agent 锚定在受治理的语义层而非原始数据表之上的具体范式，而这正是 Microsoft Fabric、Snowflake 等企业数据平台正在同步产品化的方向。对于构建 text-to-SQL 或 BI 分析类 Agent 的团队而言，这篇文章说明：当指标口径被显式建模、而非每次查询重新猜测时，取数、异动检测与归因可以由同一个 Agent 承担。 该本体对业务实体、实体间关系以及标准化指标口径进行编码，Agent 以此为“契约”来理解有哪些数据、某个数字究竟代表什么含义。评测采用分层设计并关注执行轨迹而非只看最终答案，因为长程任务中即使结论看起来正确，其路径也可能不可接受；不过文章的证据仅来自单一公司内部落地，未提供公开基准或横向对比基线。

rss · 美团 Blog · 12月13日 06:17

**背景**: 语义层位于数据仓库与数据消费方（BI 工具、看板，以及越来越多的 AI Agent）之间，把指标定义和关联关系统一定义一次后复用。本体则更进一步，还建模实体、关系与层级结构，因此系统可以回答多跳问题，而不只是查询预先定义好的指标。LLM Agent 在这类分析任务上容易出错，是因为缺少这层上下文时必须从原始列名去推断表结构与业务含义，从而导致关联和指标解读频繁出错。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/fabric/iq/ontology/overview">What Is Ontology (Preview)? - Microsoft Fabric | Microsoft Learn</a></li>
<li><a href="https://www.snowflake.com/en/blog/business-ontology-context/">Business Ontology: Governed Context for AI | Snowflake</a></li>
<li><a href="https://jedify.com/context-graph-vs-semantic-layer-for-ai-agents/">Context Graph vs Semantic Layer for AI Agents</a></li>
<li><a href="https://danishsofi.in/blog/safety-and-alignment-in-an-era-of-long-horizon-models-openai">Safety and alignment in an era of long - horizon models... | Danish Sofi</a></li>

</ul>
</details>

**标签**: `#agents`, `#ontology`, `#semantic-layer`, `#data-analysis`, `#agent-evaluation`

---

<a id="item-19"></a>
## [美团 Keeta 团队披露客服模型的生产级 RSI 闭环实践](https://tech.meituan.com/2026/11/26/Agent-RSI-practice-in-meituan.html) ⭐️ 7.0/10

美团工程团队发文介绍了其 Keeta 客服模型在生产环境中的闭环改进流程：上线服务 → 巡检找错 → 归因定责 → 构造修复 → 在线自蒸馏（OPSD）→ 评估上线，如此周而复始。团队的核心观点是，递归自我改进（RSI）的瓶颈不在“学”，而在“判”：判断到底错没错、错在谁、按哪一版规则算错。 公开的 RSI 与自我改进研究大多在玩具基准或合成任务上验证，因此一个在真实客服场景中持续从自身线上流量学习的端到端案例，对正在构建自我进化 Agent 的团队具有参考价值。它把真正的工程难点重新定位为评估与归因定责（数据标注、规则版本管理、责任归属），而不是模型训练本身，这改变了从业者应当投入精力的方向。 目前公开的摘录只是一段简短的引子：它给出了六阶段闭环和“判是瓶颈”的论点，但没有量化结果、没有失败案例分析，也没有诸如归因如何自动化、OPSD 训练数据如何筛选等实现细节。在线自蒸馏在实践中本身就以“难调”著称，已有工作（如β-OPSD、Purified OPSD）指出，携带参考答案的教师会在方向与幅度上双重主导批改信号，对长思维链模型而言最终教成的是死记硬背。

rss · 美团 Blog · 12月13日 06:17

**背景**: 递归自我改进（RSI）指 AI 系统反复改进自身、每一轮改进后的版本又带来下一轮提升；在大语言模型语境下，通常指让已部署的模型自己生成数据、从中学习并重新上线。在线自蒸馏（OPSD）就是其中一种机制：模型在生产中采样自己的在线策略轨迹，由一个更强的教师（往往能访问参考答案或特权信息）对这些轨迹打分或纠错，学生模型在纠错后的版本上训练，从而使训练与推理的分布保持一致。客服 Agent 是一个天然的试验场，因为真值往往来得晚且含混（人工客服的后续处理、退款、升级工单），这正是 Keeta 团队把“找错”和“归因定责”视为限制性环节的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.chatpaper.ai/zh/dashboard/paper/0900303a-5da7-40b2-b6b3-c6965e7d7b4b">β- OPSD ：以策略优化推导，以 自 蒸 馏 训练 - 论文详情</a></li>
<li><a href="https://segmentfault.com/a/1190000048027133">人工智能 - Purified OPSD ... - SegmentFault 思否</a></li>
<li><a href="https://ac.fzhiy.net/agent-post-training-playbook/cheatsheet-self-improving-llms.html">Self-improving LLMs / 自 我 改进</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#recursive self-improvement`, `#self-distillation`, `#online learning`, `#production ML`

---

<a id="item-20"></a>
## [《Agent 评测白皮书》系列 02：美团商家 AI 助手的评测与优化闭环实践](https://tech.meituan.com/2026/11/17/Agent-Evaluation-White-Paper-02.html) ⭐️ 7.0/10

美团技术团队发布《Agent 评测白皮书》系列第二篇，以商家 AI 助手的巡检任务为贯穿案例，介绍如何构建贴合业务的 Benchmark，并依次完成评测器校准、错误分析、回归测试与模型选型。文章强调这是一条闭环：评测体系的完善与 Agent 能力的提升被同时推动，并由图灵平台支撑持续的回归与模型选型。 通用公开榜单与真实业务目标往往对不齐，因此落地 LLM Agent 的团队越来越需要自建领域 Benchmark，并配套一套可重复的评测—优化闭环。这篇案例为工程实践者提供了可复用的模板：把线上失败转化成测试用例，并让模型升级决策建立在证据而非直觉之上。 这条闭环是双向的：评测器暴露出的错误会同时回流到 Benchmark 和 Agent 本身；而评测器校准被当作前置条件，只有分数可信之后才用它来决定版本能否发布。图灵平台则用于让回归测试持续运转，使候选模型可以针对业务 Benchmark 进行对比，而不是依赖通用榜单分数。

rss · 美团 Blog · 12月13日 06:17

**背景**: LLM Agent 指由大语言模型在真实环境中进行规划并执行多步动作的系统，它的产出是一串动作轨迹而非单一答案，因此评测难度远高于给问答模型打分。常见做法是“LLM-as-a-judge”，即用一个模型去评判另一个模型的输出；但裁判模型本身可能存在偏置或不一致，必须先用人工标注样本对它进行校准。Benchmark 是一套固定的、经过筛选的任务与期望结果集合，用于客观比较不同版本；回归测试则是在每次变更后重跑该 Benchmark，确保已经修好的问题不再复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.csdn.net/weixin_42531779/article/details/164597914">LLM as a Judge评测实战：从单模型打分到Agent轨迹评估-CSDN博客</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1890839022051509427">全景解读 LLM Agent 评测方法 - 知乎</a></li>
<li><a href="https://blog.csdn.net/m0_59235945/article/details/162176846">LLM Agent 怎么测评：IBM+Yale 评测综述与 2026 三条新范式</a></li>

</ul>
</details>

**标签**: `#Agent Evaluation`, `#LLM Agents`, `#Benchmarking`, `#Error Analysis`, `#Model Selection`

---

<a id="item-21"></a>
## [美团详解在「不能出错」的分布式存储系统中使用 AI Coding 的边界](https://tech.meituan.com/2026/10/29/AI-Coding-IN-Distributed-Storage-System.html) ⭐️ 7.0/10

美团基础技术部公开了一份生产实践总结，介绍 AI 编码助手在其分布式存储系统的三类场景中的落地情况：AI 辅助代码评审、线上问题排查以及自动化开发。文章并未笼统宣称效率提升，而是明确划出了 AI 稳定有效的环节、反复出现的失败模式，以及必须由人把关的卡点。 存储系统承载着上层所有业务，一个隐蔽的缺陷或一次看似笃定实则错误的诊断都可能造成数据丢失或长时间故障，因此这里是检验 AI Coding 极为严苛的试验场。文中总结的「AI 负责快速产出、但结论必须经得起验证」这一模式，对任何把大模型用于高风险、难测试的后端代码的团队都具备直接复用价值。 文章强调，比「多写代码」更重要的是让生成的代码以及由代码得出的结论经得起验证，并把人工介入评审视为结构性要求，而非等模型变强之前的临时补丁。其证据来自单一公司的定性工程经验，而非基准测试或新方法，因此其中具体的出错比例不宜脱离自身环境直接套用。

rss · 美团 Blog · 12月13日 06:17

**背景**: 分布式存储系统通过副本和共识协议把数据分散到多台机器上，使个别节点故障时服务仍能继续运行；这种容错能力是其可靠性的来源，但也意味着正确性依赖于许多难以在测试中复现的细微交互。由大语言模型驱动的 AI 编码助手擅长快速产出看似合理的代码和解释，却可能「自信地犯错」，而这恰恰是「不能出错」的系统最不能接受的失效方式。因此，如何验证 AI 的输出——判断一条修改建议或评审意见是否真的正确——本身已经成为研究和工程实践的重点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/computer-networks/fault-tolerance-in-distributed-system/">Fault Tolerance in Distributed System - GeeksforGeeks</a></li>
<li><a href="https://arxiv.org/abs/2607.05391">[2607.05391] LLM-as-a-Verifier: A General-Purpose ...</a></li>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>

</ul>
</details>

**标签**: `#AI coding`, `#distributed storage`, `#code review`, `#reliability engineering`, `#LLM verification`

---