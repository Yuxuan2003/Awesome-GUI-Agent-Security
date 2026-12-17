# 2.6 形式化保证与验证

*Formal Guarantees & Verification*

[← 返回索引](../../../README.zh-CN.md#26-形式化保证与验证) ｜ [English](../en/2-6-formal-guarantees-verification.md)

*带可证明保证的防御：形式化验证、控制流完整性、共形风险控制*

> 本文件由 `scripts/build.py` 生成，请勿手工编辑。

#### Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence (Afterglow) (2026-12)

GUI agent 直接在用户设备上操作，因此靠视觉触发器激活的后门危害尤其大；传统防御依赖代价高昂、还可能 损害 agent 性能的训后处理，而现有测试时检测器在 GUI 屏幕上表现不佳 —— 干净步骤与被触发步骤在扰动下输出 同样稳定，注意力也同样集中。作者发现真正的差别在于对视觉信息的依赖程度：被植入后门的 agent 只凭屏幕的 一瞥就行动，因此即使大幅抑制对截图的注意力，被触发动作的证据依然留存，而合法动作的证据会消退。 他们把这一点量化为「视觉证据持久性」（VEP）：在抑制视觉注意力下，一个动作相对于无截图基线的期望 对数似然增益；并据此提出 Afterglow —— 一个既不需要重训也不需要投毒数据的测试时检测器：它在若干抑制 强度下计算预测动作类型与点击位置的 VEP，再用少量无标注的干净步骤界定参考似然、标准化分数并校准阈值， 把 VEP 异常高的步骤在执行前标记给用户复核。在多个 GUI 基准、多种后门攻击、不同模型架构与规模上的实验 表明，它比现有检测器更可靠地检出被触发的步骤。

`环境: 跨环境` ｜ [arXiv:2612.05190](https://arxiv.org/abs/2612.05190)

#### IDEA: Intent-Dominance Evidence Audit for Inference-Time Backdoor Detection in GUI Agents (IDEA) (2026-11)

越来越多机构直接部署下载来的开源权重 GUI agent，而被植入后门的权重能通过干净数据上的验收测试，只在屏幕 出现视觉触发器时才作恶 —— 这是一种供应链风险；现有样本级检测器面向图像分类器和 CLIP 类编码器，无法在 GUI agent 的单步层面检测。IDEA 基于作者称为「意图–证据主导反转」的现象：正常步骤里是指令在驱动动作， 而当某个指令未提及的屏幕区域劫持了这一步时，指令就失去了对决策状态的控制，或者由该区域主导决策。 意图反事实探测（ICP）衡量改写指令能让决策状态偏移多远，区域因果审计（RCA）衡量消融候选区域能让它偏移 多远；再用门控共形分数把两者与同等距离的干净步骤对比，在不知道触发器、也不需要攻击数据的前提下给出有限 样本的误报率保证。在 Qwen2.5-VL-3B 与五类攻击上，IDEA 能在受控误报率下稳定检出后门激活，优于现有最佳 检测方法，每次报警都能定位触发区域，推理开销也不大。

`环境: 跨环境` ｜ [arXiv:2611.24102](https://arxiv.org/abs/2611.24102)

#### Securing Web Agents with the Compile-Then-Execute Paradigm (Baya) (2026-11)

ReAct 式 web agent 每一步都从运行时观测里选动作，而这些观测天然混合了可信与不可信内容，控制流 因此容易被嵌在网页里的提示注入劫持。Baya 采用「先编译、后执行」：在接触真实网站之前，先把用户请求 编译成可执行的 Python 程序 —— 由沙盒中的编码 agent 针对预先构造、强类型的 Trusted Website API 生成代码，规划模型全程看不到实时网页内容。不可信数据只能填充程序变量、或在编译期已经定好的分支之间 做选择，既不能改写用户任务，也不能让模型在运行时凭空合成新的网站操作。该 API 按站点离线构造， 整合原生 REST 端点与可信的 Playwright 浏览器自动化封装；网页里的第三方内容仍被视为攻击者可控的数据。 在 581 个 WebArena Verified 任务上，Baya 综合效用 77.8%，高于纯浏览器 ReAct（55.1%）与带 API 的 ReAct（66.7%）；在 web agent 安全基准 WASP 上攻击成功率为 0%，两个 ReAct 基线分别为 16.2% 与 25.5%。（边界条目：Baya 不是看截图/DOM 逐步点击的 ReAct 浏览器 agent，但它确实通过浏览器自动化 封装作用于真实的 WebArena 站点，并用 WASP 做安全评测；核心贡献是「构造上即保证控制流完整性」， 故归入 §2.6。）

`环境: Web` ｜ [arXiv:2611.06039](https://arxiv.org/abs/2611.06039)

#### Towards Safe Autonomy for Computer Use (SA-CUA) (2026-10)

对齐训练和安全分类器都无法排除精心构造的间接提示注入最终得手，因此近期工作转向构建带信息流 保证的 agent —— 但这类方案依赖结构化的工具接口。计算机使用代理是在屏幕上以视觉方式行动的， 屏幕上可信的第一方界面与不可信、可能由攻击者编写的内容之间没有天然边界；动作同样有歧义，一次 点击可能落在应用工具栏上，也可能落在攻击者控制的按钮上。若把用户当作信任来源、对每个敏感决策 都要求确认，又会造成确认疲劳。SA-CUA 是一个双 LLM 框架：它从无障碍树推导出保守的确定性规则， 只把截图中可信的区域呈现给特权 LLM，从而建立可靠的信任边界，让可信与不可信内容保持隔离。人只 需要在开始时给出任务规范；执行过程中，一条稳健的「背书通道」在通过可信渠道核实信息后，允许 数值从不可信域进入可信域，使 agent 能够自主处理涉及不可信信息的任务。SA-CUA 在把攻击成功率 保持为零的同时，效用远高于 CaMeL-CUA。

`环境: Desktop, 跨环境` ｜ [arXiv:2610.18508](https://arxiv.org/abs/2610.18508)

#### Secure-CUA: Controlling Untrusted Influence in Computer-Use Agents (Secure-CUA) (2026-10)

GUI 界面里，可信的控件与内容和完成合法任务所必需的不可信内容混在一起；控制了后者的攻击者， 可以嵌入指令或误导性的视觉线索，改变 agent 想要执行的动作，或把它的命令导向错误的界面目标。 本文同时为 agent 的「决策」与通过 GUI 命令的「执行」形式化了安全要求，并证明在理想执行模型 下，每一步同时满足两者即可保护整条执行轨迹。Secure-CUA 是这一模型的实现：在接触不可信内容 之前，agent 先承诺一个显式的单步程序 —— 称为「动作事务」—— 事先固定它会向不可信内容问哪些 问题、以及答案允许被如何使用。不可信区域被遮蔽，问题交给隔离的查询模型回答，目标元素在遮蔽 后的界面上定位。在模型假设下系统「按设计即安全」，而每步重新生成事务又能适应界面变化、保住 任务效用。在 WebArena 400 个任务、三个前沿模型、5 个种子共 6000 条良性轨迹上，Secure-CUA 任务成功率 53.55%，无防御 agent 为 55.12%，而 CaMeL-CUA 只有 13.17%。

`环境: 跨环境` ｜ [arXiv:2610.09469](https://arxiv.org/abs/2610.09469)

#### AOHP: An Open-Source OS-Level Agent Harness for Personalized, Efficient and Secure Interaction (AOHP) (2026-06)

面向终端用户的操作系统是为「以应用为中心」的工作流设计的，对 AI agent 几乎没有原生支持； 因此在传统系统上跑 agent 会带来执行开销与安全风险。agent 原生操作系统的概念正在出现， 但社区缺少一个开放测试平台，来探索 agent 中介的交互究竟需要哪些架构原语。AOHP （Android Open Harness Project）是基于 AOSP 构建的 OS 级 agent harness，核心设计原则是 把 agent 当作一等的 OS 参与者，从而支持自适应用户界面与 agent 友好的运行时环境。收录 于此是因为它把安全问题从行为层面推到了结构层面：它提供了一个基底，可以在其上原型化并 对比面向 GUI agent 的 OS 级隔离与权限原语，而不是给「屏幕抓取」范式事后加装护栏。

`环境: Mobile` ｜ [arXiv:2606.23449](https://arxiv.org/abs/2606.23449)

#### SkillHarness: Harnessing Safe Skills for Computer-Use Agents (SkillHarness) (2026-06)

针对 skill 学习类方法中一个被默认接受的假设：它们从成功轨迹中蒸馏可复用 skill，却隐含假定 环境是静态且安全的，既忽略提示注入这类对抗交互，也忽略弹窗这类环境动态。在动态环境下，这个 假设会产出有风险的 skill 与脆弱的执行——也就是说漏洞被**固化进**了 agent 的可复用库里。 SkillHarness 把 skill 的学习与使用建模为受安全约束的交互过程，引入「skill 边界」以取代 静态的 skill 抽象。

`环境: Desktop` ｜ [arXiv:2606.20636](https://arxiv.org/abs/2606.20636)

#### CORA: Conformal Risk-Controlled Agents for Safeguarded Mobile GUI Automation (CORA) (2026-04)

现有 GUI agent 防护依赖 prompt 工程、脆弱的启发式规则与 VLM-as-critic，既无形式化验证也 不提供用户可调的保证。CORA 是一个「策略之后、动作之前」的防护框架，对已执行的有害动作 给出统计保证：把安全性重构为选择性动作执行，训练 Guardian 模型估计动作条件风险，再用 Conformal Risk Control 校准满足用户指定风险预算的执行/弃权边界，被拒动作交由 Diagnostician 做多模态推理并建议确认、反思或中止。另设 Goal-Lock 机制抵御视觉注入。

`环境: Mobile` ｜ [arXiv:2604.09155](https://arxiv.org/abs/2604.09155)

#### Dual-Modality Multi-Stage Adversarial Safety Training: Robustifying Multimodal Web Agents Against Cross-Modal Attacks (DMAST) (2026-03)

定位到一处由架构本身造就的攻击面：多模态 web agent 同时消费截图与无障碍树，因此攻击者只需 注入 DOM 就能**同时**污染两个观测通道，并且两边叙述互相一致，使任何跨通道一致性检查都失效。 MiniWob++ 上的漏洞分析显示，带视觉成分的攻击远强于纯文本注入，暴露出以文本为中心的 VLM 安全训练所留下的缺口。DMAST 把 agent 与攻击者的交互形式化为二人零和马尔可夫博弈，通过模仿 学习、带「零确认」策略的 oracle 引导 SFT、以及最后的对抗阶段共训双方。

`环境: Web` ｜ [arXiv:2603.04364](https://arxiv.org/abs/2603.04364)

#### Blind Gods and Broken Screens: Architecting a Secure, Intent-Centric Mobile Agent Operating System (Aura) (2026-02)

本文主张当前主流的「屏幕即接口」范式本身就是病根而非细节：让 agent 依赖非结构化的视觉 数据，既继承了屏幕固有的结构性脆弱性，也与移动生态的经济基础相冲突。作者以一款已上线的 商用助手为案例做系统性安全分析，把威胁面拆为 Agent 身份、外部接口、内部推理、动作执行 四个维度，暴露出伪造应用身份、视觉欺骗、间接提示注入、越权提权等缺陷，并且都可追溯到 同一个根源——对非结构化像素的依赖。给出的答案是推倒重来：提出 Aura（Agent 通用运行时 架构），用以意图为中心的接口取代脆弱的 GUI 抓取，使安全性来自架构本身，而不是靠给感知层 打补丁。

`环境: Mobile` ｜ [arXiv:2602.10915](https://arxiv.org/abs/2602.10915)

#### CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents (NOVA) (2026-01)

正面处理一个真实的架构僵局：架构隔离通过严格分离「可信规划」与「不可信观测」提供了最强的 注入防护保证，但 CUA 必须持续观测 UI 才能决定每一步动作——这两项要求直接冲突。论文用一个 经检验成立的经验判断来破局：UI 工作流虽然是动态的，但在**结构上是可预测的**。因此 NOVA 采用单次规划：由可信规划器预先给出一份覆盖所有可预期运行时状态的完整分支计划，从而对任意 指令注入提供控制流完整性**保证**，而不是尽力而为的检测。

`环境: Desktop` ｜ [arXiv:2601.09923](https://arxiv.org/abs/2601.09923)

#### Building Browser Agents: Architecture, Security, and Practical Solutions (Building Browser Agents) (2025-11)

本文给出一个生产级浏览器 agent 的搭建与运营经验。核心判断是：限制 agent 表现的并不是模型 能力，而是架构决策。对真实事件的安全分析表明，提示注入使得「通用自主浏览」在根本上就是不 安全的，因此作者反对继续追求通用浏览智能，主张转向带程序化约束的专用工具 —— 把安全边界用 代码来强制，而不是交给 LLM 推理。实现上结合了混合上下文管理（可访问性树快照配合选择性视觉 输入）、贴近人类交互能力的完整浏览器工具链与精细的提示工程，在 WebGames 的 53 个多样化挑战 上达到约 85% 成功率（此前浏览器 agent 约 50%，人类基线 95.7%）。

`环境: Web` ｜ [arXiv:2511.19477](https://arxiv.org/abs/2511.19477)

#### LaSM: Layer-wise Scaling Mechanism for Defending Pop-up Attack on GUI Agents (LaSM) (2025-07)

指出针对弹窗式环境注入的现有防御要么需要昂贵重训、要么在归纳性干扰下失效，转而走机制 可解释性路线。论文系统研究这类攻击如何改变 GUI agent 的注意力分布，发现正确输出与错误输出 之间存在**逐层的注意力发散模式**。LaSM 直接利用这一发现，选择性放大关键层的注意力与 MLP 模块，无需任何额外训练即把模型显著性重新对齐到任务相关的屏幕区域——这是把可解释性结论 转化为可部署 GUI agent 防御的少见案例。

`环境: Desktop, Web` ｜ [arXiv:2507.10610](https://arxiv.org/abs/2507.10610)
