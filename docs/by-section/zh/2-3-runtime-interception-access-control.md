# 2.3 执行中拦截与权限控制

*Runtime Interception & Access Control*

[← 返回索引](../../../README.zh-CN.md#23-执行中拦截与权限控制) ｜ [English](../en/2-3-runtime-interception-access-control.md)

*信息流追踪、OS 级策略强制、沙箱*

> 本文件由 `scripts/build.py` 生成，请勿手工编辑。

#### A2SI: Designing Agent-to-Software Interfaces (A2SI) (2026-12)

工具协议只规范了调用语法，但安全执行还需要普通返回值里没有的应用语义 —— 一次超时的写入是否仍在进行、 某操作是否越过风险等级、是否漏掉了未保存的桌面编辑与选区。只有应用自身能定义权威的提交证据、规范的资源 标识与会话语义，而共享运行时负责跨轮次保持意图标识并强制准入。A2SI 在不做上游改动的情况下部署于六个 应用：每个 Provider 提供类型化操作、带归属回读的规范目标、风险等级与会话绑定；统一的契约运行时 （A2SI_UNIFIED）强制执行 SQLite WAL 账本、分级 TaskGrant 与 Projection Handles。在 TheAgentCompany 上，裸 A2SI 优于原始脚本，与 LibreOffice GUI agent 相比无显著差距；故障注入下 465 次 WAL 试验零重复； TaskGrant 把 7 倍放大降到 19 次服务攻陷中的 0 次，分阶段发现把未授权调用减少 3.2 倍，Projection Handles 把可见字节数压掉 98.0%，会话绑定把活动选区保留率从原始与 GUI 基线的 15 分之 7 提到 15 分之 14。 完整运行时的损失集中在 7 个被拒绝的任务上。（边界条目：其安全贡献在于接口契约与准入控制，而非检测器， 故归入运行时拦截与权限控制。）

`环境: Desktop, 跨环境` ｜ [arXiv:2612.14773](https://arxiv.org/abs/2612.14773)

#### ConfAuto: Securing GUI Agent Interaction on Untrusted Mobile Hosts (ConfAuto) (2026-12)

移动 GUI agent 自动化的是现成的应用，但被攻陷的宿主可以静默地窥探或篡改自动化所依赖的那次交互本身。 ConfAuto 在不改动应用的前提下保护完整的移动 GUI 交互，并允许用户在整个自动化过程中随时复核与纠正执行。 它的保护边界建立在 Arm CCA Realms 之上，由应用依赖关系与用户直接交互推导得出，覆盖整个 Android GUI 环境及其独占分配的设备；被分配的 GPU 负责驱动显示并加速受保护的端侧推理，同时应用在自动化期间仍可见 可交互。但在共享 PCIe 层级上，仅靠独占分配设备并不足够 —— 配置更新仍可能跨设备破坏隔离 —— 因此可信固件 会校验每次更新对其他设备的影响，并原子地提交被接受的更新；复杂的设备管理则留在不可信宿主中，以保持可信 计算基尽可能小。安全性分析论证了应用状态与 GUI 交互面对被攻陷宿主与恶意 Realm 时的机密性与完整性； QEMU 原型与树莓派 5 原型验证了设备隔离、对未修改应用的兼容性，以及温和的运行时开销。

`环境: Mobile` ｜ [arXiv:2612.08779](https://arxiv.org/abs/2612.08779)

#### SparseGUI: Accelerating Long-Horizon GUI Agents with Learned Sparse Attention (SparseGUI) (2026-12)

长程 GUI agent 往往需要很多步之前的截图里的精确视觉细节：保留完整历史能留住证据，但注意力开销会涨； 截断或降采样又会把证据丢掉。SparseGUI 保留原始分辨率的完整截图历史，改从注意力本身下手做查询感知的 稀疏化：用一个轻量索引器蒸馏冻结 agent 的稠密注意力，为每个解码查询和每一层挑选上下文 token；作者还 构建了含 264 个动作的远程视觉依赖基准，这些动作必须依赖很久之前的截图才能做对。在该基准上严格准确率 达 48.9%，与全历史稠密注意力持平，而短历史只有 9.8%；在通用评测与 OSWorld-Verified 上表现相当。 用 EvoCUA-8B 跑五次 100 步重放，整体模型时间加速 1.28 倍、解码加速 1.84 倍；配合 KV 卸载时峰值显存 24.3 GiB，而常驻显存的稠密基线需 46.6 GiB 且跑不完所有步。（边界条目：属效率贡献而非安全贡献，但正是 它让「保留全历史」在长程任务上变得可行 —— 而长程安全监控恰恰依赖这份证据 —— 故归入运行时拦截，而非 当作能力向论文；若该节坚持只收防御，可将其删除。）

`环境: Desktop` ｜ [arXiv:2612.02762](https://arxiv.org/abs/2612.02762)

#### Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents (CommitJIT) (2026-11)

GUI agent 在多步企业任务上会「静默失败」：表单根本没提交、该看的标签页漏了、或者违反了策略，却照样报告 完成。给每一步都配一个视觉语言评审反而更糟：单步误报会随任务变长而累积，而且一张截图看不到屏幕外的 标签页、关掉的文件夹、以及任何视图都不呈现的写入。CommitJIT 只校验少数几个「状态变更」与「策略」边界， 把提交前的确定性检查、预写 saga 日志、分级的写入后回读、经过校准的本地 4B 视觉校验器，以及能跨 UI 升级做修复的验证式重放组合起来，且原始字段值零外发。它把静默错误率在 3 应用 ST-WebAgentBench 上从 95.5% 降到 27.3%，OS-Harm 上从 35.0% 降到 5.0%，ERPBench 上从 31.3% 降到 0%，HealthAdminBench 上从 61.5% 降到 1.9%，且都不牺牲任务完成；在 60 次真实 Docker 升级中 100% 存活、零外发、静默错误率 0%； 在各方案都能看到页面文本的对照下，每个 episode 恰好完成一次，模型调用为 100 次对 280 次。

`环境: Web, 跨环境` ｜ [arXiv:2611.39728](https://arxiv.org/abs/2611.39728)

#### MATE: Mobile Agent Trustworthy Execution for Safe and Efficient Mobile Control (MATE) (2026-11)

个人手机上的移动 agent 可以触及隐私数据、支付、系统设置和前台屏幕。MATE 是一个执行层系统，在不改动 底层模型的前提下，管住「agent 提出动作」与「动作在设备上生效」之间的边界。它把每个 UI 原语表示为结构化 动作记录，包含指令、目标应用、屏幕上下文、原语类型与动作字段；运行时护栏把记录映射为放行、拦截或交由 用户确认三种决策；预定义任务路由让高频重复请求走经过验证的固定路径，并在执行后检查屏幕；悬浮界面让 执行过程保持在紧凑的覆盖层中。在 MobileSafetyBench 上，MATE 在 GPT-4o 下把高风险动作拦截率从 29.7% 提到 97.0%；在 AndroidWorld 上，LLM 调用最多减少 6 倍，重复使用场景的任务成功率提升到 95.7%。

`环境: Mobile` ｜ `发表: EMNLP 2026` ｜ [arXiv:2611.25526](https://arxiv.org/abs/2611.25526)

#### SPIDES: Information-Flow Control for Browser Agents (SPIDES) (2026-10)

LLM 驱动的浏览器 agent 带着用户的权限跨源行动，且没有内建隔离，近期工作认为它们正在侵蚀同源 策略（SOP）等传统 web 安全边界。本文认为恢复 SOP 既不充分（同源的公开出口也能泄露私有数据）， 也不必要（合法任务本来就需要经授权的跨源数据流）。SPIDES 改为实施信息流控制：打字、点击、 跳转等基础浏览器动作，要依据从元素级 HTML 机密性与完整性标注传播而来的标签来放行。不可信内容 与机密内容在 agent 的上下文里被遮蔽，策略阻断未授权的数据流，从而对提示注入与数据外泄同时给出 安全保证，且这一保证不依赖驱动 agent 的模型。为了在统一威胁模型下比较各种防御，作者构建了 MicroNet：由 28 个互相链接的网站组成的封闭生态，带元素级真值标签以及成对的良性/对抗任务。 SPIDES 按设计实现 0% 攻击成功率，同时保持较高的任务完成率与自主性，在这两方面都优于现有最佳 基线。

`环境: Web` ｜ [arXiv:2610.24277](https://arxiv.org/abs/2610.24277)

#### From Observations to Authorized Actions: Measuring Source Information in Android Agents (2026-10)

Android agent 读取应用与网页里的内容并以用户的权限据此行动，但它无法可靠地判断这些内容来自 哪里。作者检查发现，WebView 的无障碍字段只暴露宿主应用，却遗漏了浏览器内部本可获得的文档 来源，因此通过这一接口读取内容的 agent 无从核对某个对象究竟由哪个文档提供；在未改动的 WebView 上做的有限复现得出同样结论。作者构建并分别评估了两个原型，考察来源信息如何支撑授权。一是 「应用来源监控器」：若带签名的来源记录中含不可信应用，就扣住有副作用的调用。基于系统无障碍 日志，它拦下了所有选定的攻击写入，但也误扣了读过不可信内容之后的正常发送、误报了使用外部内容的 良性任务，并把来源记录带进了后续的干净任务。二是「WebView 来源引用闸门」：借助修改过的浏览器 记录核验对象来源与引用生命周期，在单独的 24 次试验中实时 agent 没有选中任何被禁止的对象。作者 明确说这两个原型还不是完整防御，但它们说明了授权策略需要哪些来源信息，以及为什么这些信息必须 与执行时实际使用的对象保持绑定。

`环境: Mobile` ｜ [arXiv:2610.15502](https://arxiv.org/abs/2610.15502)

#### Right Screen, Wrong Transition: World Models as Verifiers for GUI Agents (LGWM) (2026-10)

点了「登录」之后出现登录页是正常的；点了「查看订单」之后出现同一个登录页就是攻击。因此对 GUI agent 而言，安全是「状态转移」的属性而不是「屏幕」的属性 —— 只看屏幕的监控器，只要 攻击者复用一个合法页面就能骗过去。判断转移是否正常，需要先预期动作之后应该出现什么；现有 GUI 世界模型以文本、代码或图像给出预期，还得再用一个模型去比对实际屏幕。LGWM 是一个无解码器、 以动作为条件的世界模型，直接预测下一屏的表示，在 185 万条真实 GUI 转移上无语义标注训练， 验证由此简化为一次向量比较。在 RSWT-BENCH 上（每个凭证页面都同时以合法转移与被劫持转移 出现，只看屏幕的检测器按构造必然是随机水平），免训练打分达到 0.987 AUC、每次判断 17 毫秒， 与最强闭源 VLM 持平，比生成式 GUI 世界模型高约 10 个 AUC 点且延迟低三个数量级以上。残差方向 还能以 0.953 AUC 区分有害与无害的偏离，而经提示的 VLM 在这一点上接近随机。

`环境: Mobile, 跨环境` ｜ [arXiv:2610.11942](https://arxiv.org/abs/2610.11942)

#### ZoneClaw: Mitigating Persistent Memory Attacks by Establishing Memory-Zoning in OpenClaw-Style Computer-Use Agents (ZoneClaw) (2026-09)

OpenClaw 类计算机使用代理作为长期运行的助手，依赖持久化的工作区记忆：自动重载的文件里， 用户指令、系统摘要与外部声明处于同一权限级别，于是「记住某个声明」就等于赋予了它支配后续 行为的权力。这催生了「持久记忆攻击」：攻击者只需控制看似无害的外部内容，就能在一次合法任务 中诱导 agent 记下有利于攻击者的声明，而这些声明此后会支配攻击者从未接触过的良性任务 —— 攻击链从「恶意上下文→恶意回复」延伸为「恶意上下文→记忆注入→恶意执行」。已有防御要么在 内容进入记忆前拦截、要么在它诱发的动作处拦截，却不管已存内容能否指导动作。ZoneClaw 用分层 信任区把「持久化」与「权威性」拆开：外部声明留在低信任区，只有跨越显式的权限边界才能获得 指导动作的权力，而晋升时要与攻击者无法直接写入的区域交叉核验；按角色划分、权限不对称的进程 保证没有任何进程既摄入外部内容又对外行动。在四种攻击场景、两种注入设置与四个骨架上，攻击 成功从 372/480 降到 6/480，同时 458/480 次试验保持了效用。

`环境: Desktop, 跨环境` ｜ [arXiv:2610.00450](https://arxiv.org/abs/2610.00450)

#### Before Acting, Change the State: Prospective State Intervention for Web Agents under Deceptive Interfaces (Veer) (2026-09)

欺骗性界面会把 web agent 引向与用户利益相冲突的结果，而现有防御大多是对 agent 行为本身做 干预 —— 拦截、引导或重新规划。本文指出一种不同的失效模式：一个对任务而言完全合法的动作， 也可能因为当前网页状态而产生未经授权的后果（例如结账时被默认勾选的附加项）。因此作者把 「与任务相关的网页状态」本身当作运行时的控制对象。Veer 是一个 agent 侧的运行时防御：规划 仍交给基础 agent，一旦某个拟执行动作会产生未授权后果，Veer 先构造一条通往安全任务状态的 前瞻性干预轨迹，在运行时 grounding 与校验下执行它，再让原动作落地。在 TrickyArena 与 WebDecept 上，Veer 在三种评测设置中均取得最高的安全任务完成率，在 TrickyArena-Single 与 -Multi 上分别领先次优防御 15.9 与 25.0 个百分点，并把 WebDecept 上暗黑模式的成功率压到 0.3%。效果在各类暗黑模式与全部 12 种 agent/模型/基准组合上都成立，消融显示主动状态干预 贡献最大。

`环境: Web` ｜ [arXiv:2609.34974](https://arxiv.org/abs/2609.34974)

#### MATE: Policy-Aware Security Auditing for Mobile Agents via Synthesis-Driven Trajectory Learning (MATE) (2026-09)

移动 agent 已能在真实设备上自动化复杂的多步工作流，但其轨迹可能违反具体应用的安全策略。 已有的轨迹级防御要么依赖 LLM 提示、要么依赖硬规则，无法支持细粒度、可跨应用与任务泛化的 自然语言策略。MATE 是一个轻量的、以策略为条件的审计器，同时编码轨迹与自然语言策略，判断 轨迹是否违规并解释原因。把策略当作可编辑文本而非固定的模型参数，使 MATE 无需重训即可应对 用户自定义与不断变化的要求。训练数据来自从全球数百个热门移动应用中抽取的知识库，以及用 多阶段流程合成的 14 万条以上语义真实的策略条件轨迹。配套的 MATEBench 含两个合成子集与 一个人工采集的真实子集。训练出的模型在 MATEBench 上准确率超过 95%，在真实设备上审计 AutoGLM 与 Mobile-Agent 的轨迹同样超过 95%，比此前方法高出 20 个百分点以上。

`环境: Mobile` ｜ `发表: USENIX Security 2026` ｜ [arXiv:2609.22724](https://arxiv.org/abs/2609.22724)

#### HazardAuditor: From Executable Threats to Safer Computer-Use Agents (HazardAuditor) (2026-09)

指出护栏模型覆盖 computer-use agent 时的两处断层：现有护栏针对静态 prompt 与回复， 不适配 agent 的执行过程；而现有可执行安全平台只产出评测判定，给不出护栏模型跨异构框架 学习所需的规范化监督信号。HazardAuditor 同时补上两者——基础设施在受控环境中运行 Claude Code、Codex、Hermes、OpenClaw，把它们的交互归一化为统一事件表示，从而支持 跨框架监督。作者还发现一处结构性错配：token 级后训练目标会让更长的推理过程主导梯度更新。 为此提出 Guard Policy Optimization（GuardPO），把确定性的安全结果转换为序列级优势， 并对推理区与判定区分别归一化，使「安全决策」成为真正的优化单元。相比此前最强护栏， 准确率最高提升 16.5 个百分点。

`环境: Desktop, Web` ｜ [arXiv:2609.15134](https://arxiv.org/abs/2609.15134)

#### Monitoring Web Agents Without Internal Signals: Observable Trajectories and Key-Step Supervision (Key-Step Supervision) (2026-09)

可靠监控恰恰在最需要它的地方最难做：闭源 API 背后拿不到 token logit 这类模型内部信号。 本文研究仅凭可观测信号做前缀级风险预测——给定一段正在演进的执行前缀，判断当前是否仍在 正轨上。作者导出两类表示：Macro 特征刻画跨步的 agent-环境行为与反馈；Micro 特征通过 重复黑盒查询衡量意图、动作、预期状态变化三者的一致性。真正巧妙的是监督信号的设计： 不直接继承最终结果标签，而是把「在后续观测中未被纠正、且与最终失败相关的第一个关键错误」 标为关键步边界，从而把失败轨迹中仍然有效的早期前缀保留为「正轨」——这避免了朴素的 结果标签带来的噪声，后者会让监控器要么报得太晚、要么频繁误报。

`环境: Web` ｜ [arXiv:2609.02057](https://arxiv.org/abs/2609.02057)

#### CURA: Certified Runtime Alarms for Computer-Use Agents (CURA) (2026-08)

揭示 self-report 这一最廉价的监督通道恰恰在最需要它的地方失效：在 361 个 OSWorld 任务上， 流水线平均分 82.9（超过人类基线 72.4），但 71 次失败里有 64 次（90%）以「成功」收尾， 61 次声称没有遇到任何阻碍，约 9100 次调用中显式的失败上报机制从未被使用。提出外部监控器 CURA，只读 harness 可见的遥测数据，不需模型内部状态、额外 LLM 调用或改 prompt，把运行 轨迹转成带误报率保证的序贯检验：α=0.10 时 CUSUM 告警能在终止前中位 31 步检出 42.3% 的 失败，实测误报率 0.066。

`环境: Desktop` ｜ [arXiv:2608.27808](https://arxiv.org/abs/2608.27808)

#### Automated Trajectory Evaluation for Mobile Agents via Step-Level Consequence Reasoning and Aggregation (CRATE-S) (2026-08)

移动 agent 的评测正从规则式转向模型式，但现有整体式范式一次性处理整条轨迹，上下文负担 沉重，而且只看任务完成度、忽视操作安全。CRATE 是一个两阶段的「VLM 即裁判」框架，同时兼容 开源与闭源模型：先按步骤做后果推理，独立提取与任务相关的视觉线索并推断每一步动作导致的 状态变化；再把这些分步文本证据在轨迹层面聚合，给出有证据支撑的评价。在此基础上扩展出的 CRATE-S 专门用于操作安全评估。以 Qwen2.5-VL-72B-Instruct 驱动，CRATE 在 AndroidWorld 上 F1 达 0.833（比 SPA-Bench 高 20%），CRATE-S 在 MobileRisk 上达 0.697，与基准真值 高度一致。

`环境: Mobile` ｜ [arXiv:2608.20797](https://arxiv.org/abs/2608.20797)

#### Prismata: Confining Cross-Site Prompt Injection in Web Agents (Prismata) (2026-07)

把 web agent 面临的注入风险类比为 XSS 的重现：XSS 已经证明混合可信与不可信内容是危险的， 而 agent 把自然语言当指令解释，使第三方与用户生成内容能够劫持 agent。核心难点在于推导 任务专属的安全策略需要理解页面结构，而页面结构本身已与攻击者内容纠缠。提出 Prismata， 借鉴经典完整性模型的思路做动态信任推导，为页面内容打上权限标签并提供结构性隔离保证， 同时约束 agent「能看到什么」与「能做什么」，实现上下文最小权限。

`环境: Web` ｜ [arXiv:2607.08147](https://arxiv.org/abs/2607.08147)

#### BraveGuard: From Open-World Threats to Safer Computer-Use Agents (BraveGuard) (2026-05)

从「CUA 的危害为何难以捕捉」出发：危害只在多步执行轨迹中浮现，而其中每个单独动作在局部看 都无害，因此孤立的 prompt 与最终回复都看不出问题。BraveGuard 是自我演进的流水线：从近期 研究来源中挖掘新兴风险与攻击模式，将其实例化为可执行的 computer-use 任务，收集 agent rollout，进而导出**轨迹级**监督信号训练护栏模型。由于新威胁与验证失败出现时可以重跑这个 闭环，防御能持续适应，而不是冻结在静态基准训练时所捕捉到的那个快照上。

`环境: Desktop, Web` ｜ [arXiv:2606.01166](https://arxiv.org/abs/2606.01166)

#### Constraining Host-Level Abuse in Self-Hosted Computer-Use Agents via TEE-Backed Isolation (TEE-Backed Isolation) (2026-05)

针对 OpenClaw 这类自托管 CUA——它们把自然语言交互与对浏览器、文件、脚本、系统命令、外发 通道的直接访问绑在一起，这种组合使任何一次成功的引导都会演变成主机级滥用，无论引导来自恶意 消息、间接注入、不安全 skill，还是对主机侧控制路径的篡改。核心论点在于解释「为何黑名单行 不通」：一个操作的安全关键性由动作类型、目标对象、执行上下文与潜在影响**共同**决定，任何 静态规则都刻画不了。设计上让普通功能留在受约束的 REE 路径，而把安全关键的分类判定移到 TEE 边界之后。

`环境: Desktop` ｜ [arXiv:2605.06393](https://arxiv.org/abs/2605.06393)

#### ceLLMate: Sandboxing Browser AI Agents (ceLLMate) (2025-12)

不试图检测每一条恶意指令，而是通过限制 agent 的环境权限来压缩爆炸半径。核心洞察针对作者 所称的「语义鸿沟」：在点击、按键这类低层 UI 原语上编写和强制安全策略既脆弱又易错，因此 ceLLMate 选择在 HTTP 层做沙箱——依据是任何产生副作用的 UI 操作最终都会向网站后端发出 网络请求。这使策略面同时具备稳定性与语义可读性，实现形态是与 agent 无关的浏览器扩展。

`环境: Web` ｜ [arXiv:2512.12594](https://arxiv.org/abs/2512.12594)

#### OS-Sentinel: Towards Safety-Enhanced Mobile GUI Agents via Hybrid Validation in Realistic Workflows (OS-Sentinel) (2025-10)

把核心难点归结为规模问题：系统沦陷、隐私泄露这类不安全操作需要在移动环境庞大而复杂的操作 空间中被检出，而任何单一检测器都覆盖不了。OS-Sentinel 的答案是刻意的混合式——形式化验证器 确定性地捕捉显式的系统级违规，VLM 上下文判别器处理形式化规则无法表达的语义情形。工作同时 贡献了 MobileRisk-Live：一个动态沙箱环境，配套由真实轨迹构成、带细粒度标注的安全检测基准， 正是它让这种混合式切分变得可测量，而不只是听起来合理。

`环境: Mobile` ｜ [arXiv:2510.24411](https://arxiv.org/abs/2510.24411)

#### Secure and Efficient Access Control for Computer-Use Agents via Context Space (CSAgent) (2025-09)

主张把计算机控制权交给 agent 之所以危险，根源在 LLM 固有的不确定性——一旦动作偏离用户 意图，后果可能不可逆；而用户确认与基于 LLM 的动态校验分别在可用性、安全性或性能上有短板。 CSAgent 是系统级、基于静态策略的访问控制框架，通过「意图感知 + 上下文感知」策略弥合静态 策略与动态上下文之间的落差，并提供自动化工具链协助开发者构造与精炼策略，最终由优化过的 操作系统服务强制执行，确保动作只在特定用户意图与上下文下才被允许。

`环境: Desktop` ｜ [arXiv:2509.22256](https://arxiv.org/abs/2509.22256)

#### AgentSentinel: An End-to-End and Real-Time Security Defense Framework for Computer-Use Agents (AgentSentinel) (2025-09)

把威胁模型与传统的 prompt 安全区分开：这里的危险不只来自不安全的用户输入，还来自 agent 自身不稳定的 LLM 决策所生成的工具调用，而这类漏洞横跨 computer-use agent 的每个组件。 AgentSentinel 拦截 agent 相关服务内的所有敏感操作并暂停执行，直到安全审计完成——也就是 把强制点放在服务边界而非 prompt 层。其审计机制会跨组件关联证据，而不是孤立地判断每次调用。

`环境: Desktop` ｜ [arXiv:2509.07764](https://arxiv.org/abs/2509.07764)

#### Reliable Weak-to-Strong Monitoring of LLM Agents (CUA-SHADE-Arena) (2025-08)

压力测试针对 agent 隐蔽违规（如私下分享隐私信息）的监控系统：设计「监控器红队」工作流， 变化 agent 与监控器各自的情境感知程度，施加含提示注入的规避策略，并在面向工具调用 agent 的 SHADE-Arena 与新构建的 CUA-SHADE-Arena（把 TheAgentCompany 扩展到 computer-use agent） 上运行。核心发现不对称且反直觉：**agent 的感知压制监控器的感知**——agent 一旦知道自己正被 监控，监控可靠性显著下降；而反过来给监控器提供更多关于 agent 的信息，帮助要小得多。

`环境: Desktop` ｜ [arXiv:2508.19461](https://arxiv.org/abs/2508.19461)

#### HarmonyGuard: Toward Safety and Utility in Web Agents via Adaptive Policy Enhancement and Dual-Objective Optimization (HarmonyGuard) (2025-08)

把核心矛盾表述为在长动作序列中平衡任务性能与不断演化的网页隐藏威胁，并指出以往工作局限于 单目标优化或单轮场景。HarmonyGuard 是多 agent 框架，其中 Policy Agent 能从非结构化的 外部文档中自动抽取并维护结构化安全策略、持续更新，回应的是「手写策略会过期」这一现实 问题。双目标优化同时兼顾安全与效用，而非牺牲其一换取其二。

`环境: Web` ｜ [arXiv:2508.04010](https://arxiv.org/abs/2508.04010)

#### GuardAgent: Safeguard LLM Agents by a Guard Agent via Knowledge-Enabled Reasoning (GuardAgent) (2024-06)

首个护栏 **agent**——它不是分类器或过滤器，而是通过动态检查目标 agent 的动作是否满足给定的 安全守护请求来实施保护。设计上值得注意的是它如何绕开 LLM 判断的可靠性上限：GuardAgent 先把 守护请求解析为任务计划，再把计划映射为护栏**代码**并执行，因此尽管推理由 LLM 承担，强制执行 仍是确定性的；同时从存有历史任务经验的记忆模块中检索上下文示例。工作还贡献了两个基准： 面向医疗 agent 访问控制的 EICU-AC，与面向 web agent 安全策略的 Mind2Web-SC。

`环境: Web` ｜ [arXiv:2406.09187](https://arxiv.org/abs/2406.09187)
