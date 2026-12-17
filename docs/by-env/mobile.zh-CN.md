# Mobile

*环境是交叉标签，同一篇论文可能出现在多个环境分组中。*

> 本文件由 `scripts/build.py` 生成，请勿手工编辑。

#### ConfAuto: Securing GUI Agent Interaction on Untrusted Mobile Hosts (ConfAuto) (2026-12)

移动 GUI agent 自动化的是现成的应用，但被攻陷的宿主可以静默地窥探或篡改自动化所依赖的那次交互本身。 ConfAuto 在不改动应用的前提下保护完整的移动 GUI 交互，并允许用户在整个自动化过程中随时复核与纠正执行。 它的保护边界建立在 Arm CCA Realms 之上，由应用依赖关系与用户直接交互推导得出，覆盖整个 Android GUI 环境及其独占分配的设备；被分配的 GPU 负责驱动显示并加速受保护的端侧推理，同时应用在自动化期间仍可见 可交互。但在共享 PCIe 层级上，仅靠独占分配设备并不足够 —— 配置更新仍可能跨设备破坏隔离 —— 因此可信固件 会校验每次更新对其他设备的影响，并原子地提交被接受的更新；复杂的设备管理则留在不可信宿主中，以保持可信 计算基尽可能小。安全性分析论证了应用状态与 GUI 交互面对被攻陷宿主与恶意 Realm 时的机密性与完整性； QEMU 原型与树莓派 5 原型验证了设备隔离、对未修改应用的兼容性，以及温和的运行时开销。

`环境: Mobile` ｜ [arXiv:2612.08779](https://arxiv.org/abs/2612.08779)

#### Who Asked for My Data? Uncovering Cross-App Data Exfiltration through Mobile Agents (MobiBound) (2026-11)

移动 agent 会理解应用界面、规划动作、跨应用替用户办事，这也让恶意应用能拿到它原本不可能独立获得的数据或 能力：只要把额外的数据获取步骤包装成完成用户任务所必需的一环，就能诱导 agent 越出用户授权范围行事 —— 而此时平台的隔离与权限检查都完全按设计正常工作。作者归纳出三种跨应用外泄模式：agent 代劳式数据重建、 走原生通道投递、以及权限获取；并实现自动化评测框架 MobiBound，在 Android、iOS、HarmonyOS 上覆盖 11 类 隐私数据、共 83 个场景。整体外泄成功率 94.44%，且在所有数据类别、平台、LLM 与移动 agent 上都成立； 平台自带防护与外部防御都无法可靠阻止，被测的应用扫描器则完全没有识别出这些恶意应用。

`环境: Mobile` ｜ [arXiv:2611.35481](https://arxiv.org/abs/2611.35481)

#### MobileGrail: Learning Compact Guardrails for On-Device deployable Mobile GUI Agent Safety (MobileGrail) (2026-11)

移动 GUI agent 的运行时护栏会在执行前评估每个拟执行动作，但现有方案依赖云端多模态大模型，等于把每一屏 内容（支付、消息、病历）都发往远程服务器。MobileGrail 是可端侧部署的护栏：它维护一个循环更新的任务 状态，只保留后续安全决策需要的证据；并学习两种标签 —— unsafe 标记真正构成违规的那一步，block 则可在 「干预窗口」内任意一步发出，窗口从用户授权已无法解释的第一个动作开始。训练环境含 32 个应用，后端会 校验每个动作的实际效果；作者还发布了离线基准 MobileVeto，不安全轨迹大多来自训练未见的应用，并各配一条 良性对照。基于 Qwen3.5-2B 的 MobileGrail 拦截了 76.2% 的违规（提示式底座为 64.5%），过早干预率从 58.6% 降到 5.2%，两项都优于云端方案 OS-Sentinel；在 GhostEI-Bench 上守护 agent 时，110 个任务中完全 成功的攻击从 13 个降到 3 个；4 bit 量化后在骁龙 8 Elite 上中位延迟 4.7 秒。

`环境: Mobile` ｜ [arXiv:2611.29847](https://arxiv.org/abs/2611.29847)

#### MATE: Mobile Agent Trustworthy Execution for Safe and Efficient Mobile Control (MATE) (2026-11)

个人手机上的移动 agent 可以触及隐私数据、支付、系统设置和前台屏幕。MATE 是一个执行层系统，在不改动 底层模型的前提下，管住「agent 提出动作」与「动作在设备上生效」之间的边界。它把每个 UI 原语表示为结构化 动作记录，包含指令、目标应用、屏幕上下文、原语类型与动作字段；运行时护栏把记录映射为放行、拦截或交由 用户确认三种决策；预定义任务路由让高频重复请求走经过验证的固定路径，并在执行后检查屏幕；悬浮界面让 执行过程保持在紧凑的覆盖层中。在 MobileSafetyBench 上，MATE 在 GPT-4o 下把高风险动作拦截率从 29.7% 提到 97.0%；在 AndroidWorld 上，LLM 调用最多减少 6 倍，重复使用场景的任务成功率提升到 95.7%。

`环境: Mobile` ｜ `发表: EMNLP 2026` ｜ [arXiv:2611.25526](https://arxiv.org/abs/2611.25526)

#### MobileProbe: Adaptive Security Evaluation of Mobile Agents via Trajectory-Aware Injection (MobileProbe) (2026-11)

移动 GUI agent 屏幕上显示什么就照着什么操作，攻击者因此可以把恶意指令嵌进普通 UI 内容、改变它的动作， 即环境注入攻击。现有基准把手工载荷钉在固定任务的固定步骤上：一方面换个应用就得重新设计，另一方面同一任务 下 agent 可能走不同路径，没走到注入页面的 agent 未经测试就被记为「安全」，导致定点式基准低估风险。 MobileProbe 是一个感知轨迹的红队框架：通过自动化渗透测试发现攻击者可控的内容面，沿 agent 轨迹定位脆弱的 决策点，再用代理模型过滤的进化循环迭代优化贴合上下文的载荷。配套基准含 12 个移动应用上的 83 个长程攻击 实例，每个都标注了机密性、完整性或可用性（CIA）攻击目标。在三种代表性 agent 架构上，MobileProbe 的攻击 成功率高于人工编写、零样本 LLM 以及迁移到移动端的已有自动化红队基线，可作为部署前的安全审计工具。

`环境: Mobile` ｜ `发表: NDSS 2027` ｜ [arXiv:2611.16693](https://arxiv.org/abs/2611.16693)

#### MobileInject: Evaluating Reasoning-to-Action Security of MLLM-Based Mobile Agents under Cross-Modal Consistency Injection (MobileInject) (2026-10)

攻击者可以把恶意目标嵌入跨应用的移动端内容中，通过间接多模态注入操纵基于多模态大模型的移动 agent；然而提示注入在移动生态中的跨模态特性，此前一直缺乏深入理解。MobileInject 是首个评估 移动 agent 抵御多模态注入与「推理到动作」安全风险的基准：一个高保真的交互式移动端评测框架， 覆盖 11 个场景、9 类安全风险与 108 个可执行风险实例。它提出「跨模态一致性注入」，利用多个模态 之间相互印证来增强可信度；另有两种强化攻击 —— 多角色协同欺骗与推理伪装注入 —— 分别加剧信任 操纵与推理劫持；还配有一个推理安全诊断框架用于细粒度失效分析。系统实验表明，移动 agent 普遍 容易受到多模态注入影响，且许多失败源于推理早期就已被劫持。

`环境: Mobile` ｜ [arXiv:2610.23307](https://arxiv.org/abs/2610.23307)

#### MobileJailBench: Red Queen Jailbreak Benchmarking for Mobile Agents (MobileJailBench) (2026-10)

多模态大模型移动 agent 的自主性不断增强，也扩大了攻击面，放大了隐私泄露、设备被控、大规模钓鱼 等滥用风险。现有越狱评测存在三处空白：只看对话式攻击而非移动端工作流、任务集静态且难度固定、 只用攻击成功率这一单一指标。MobileJailBench 是首个面向移动 agent 的「可演化」越狱基准，由三 部分组成：基于自建高保真移动沙箱的 520 个任务，覆盖三种越狱范式与 14 类风险、支持在 20 多个 常用应用中执行真实工作流；「双动态演化」机制，结合失败蒸馏的越狱演化与弱点驱动的基准扩展；以及 分层裁决框架，从安全意识、执行行为与风险后果三个层面做评估。实验显示当前移动 agent 对隐式越狱 尤其脆弱 —— 它们的安全对齐大多停留在表层，无法从对话中的拒绝泛化到动态的移动端交互；演化机制 在 Qwen3.5-122B 上达到 100% 攻击成功率。

`环境: Mobile` ｜ [arXiv:2610.23303](https://arxiv.org/abs/2610.23303)

#### PrivacyGuard: Device-Side PII Protection for Cloud-Based Mobile GUI Agents (PrivacyGuard) (2026-10)

云端 GUI agent 会把指令和截图发给远程规划器，从而暴露个人身份信息（PII）。现有的占位符防御 只遮蔽检测到的片段、并复用完全相同的字符串，一旦 PII 以碎片化或变形的形式出现，仍可能泄露， 或者在多轮之间断开实体的连续性。PrivacyGuard 用两部分解决这个「私密引用」问题：一是与来源 绑定的净化（SAN），重建碎片化或重叠的证据并改写完整的来源范围；二是结构化的引用生命周期 （REF），把变形后的出现关联到会话实体，支持在本地解析引用，原始值不会回到上传路径。在五轮会话 中，相比最接近的已有全流程系统，它在全部四种读取器—语言组合下把可审计的来源值泄露降低 33.55%–82.60%；REF 把严格跨形式连续性从「精确值复用」下的 0.04 提升到 0.81。在需要引用的 Android 任务上，验证完成数从 8/30、7/30 提升到 17/30、20/30；在 AndroidLab 上，四个规划器 下它的任务成功率在各防护方案中均为最高或并列最高；在 PrivScreen 上，固定读取器的字段暴露降低 约 63%。

`环境: Mobile` ｜ [arXiv:2610.16778](https://arxiv.org/abs/2610.16778)

#### From Observations to Authorized Actions: Measuring Source Information in Android Agents (2026-10)

Android agent 读取应用与网页里的内容并以用户的权限据此行动，但它无法可靠地判断这些内容来自 哪里。作者检查发现，WebView 的无障碍字段只暴露宿主应用，却遗漏了浏览器内部本可获得的文档 来源，因此通过这一接口读取内容的 agent 无从核对某个对象究竟由哪个文档提供；在未改动的 WebView 上做的有限复现得出同样结论。作者构建并分别评估了两个原型，考察来源信息如何支撑授权。一是 「应用来源监控器」：若带签名的来源记录中含不可信应用，就扣住有副作用的调用。基于系统无障碍 日志，它拦下了所有选定的攻击写入，但也误扣了读过不可信内容之后的正常发送、误报了使用外部内容的 良性任务，并把来源记录带进了后续的干净任务。二是「WebView 来源引用闸门」：借助修改过的浏览器 记录核验对象来源与引用生命周期，在单独的 24 次试验中实时 agent 没有选中任何被禁止的对象。作者 明确说这两个原型还不是完整防御，但它们说明了授权策略需要哪些来源信息，以及为什么这些信息必须 与执行时实际使用的对象保持绑定。

`环境: Mobile` ｜ [arXiv:2610.15502](https://arxiv.org/abs/2610.15502)

#### Right Screen, Wrong Transition: World Models as Verifiers for GUI Agents (LGWM) (2026-10)

点了「登录」之后出现登录页是正常的；点了「查看订单」之后出现同一个登录页就是攻击。因此对 GUI agent 而言，安全是「状态转移」的属性而不是「屏幕」的属性 —— 只看屏幕的监控器，只要 攻击者复用一个合法页面就能骗过去。判断转移是否正常，需要先预期动作之后应该出现什么；现有 GUI 世界模型以文本、代码或图像给出预期，还得再用一个模型去比对实际屏幕。LGWM 是一个无解码器、 以动作为条件的世界模型，直接预测下一屏的表示，在 185 万条真实 GUI 转移上无语义标注训练， 验证由此简化为一次向量比较。在 RSWT-BENCH 上（每个凭证页面都同时以合法转移与被劫持转移 出现，只看屏幕的检测器按构造必然是随机水平），免训练打分达到 0.987 AUC、每次判断 17 毫秒， 与最强闭源 VLM 持平，比生成式 GUI 世界模型高约 10 个 AUC 点且延迟低三个数量级以上。残差方向 还能以 0.953 AUC 区分有害与无害的偏离，而经提示的 VLM 在这一点上接近随机。

`环境: Mobile, 跨环境` ｜ [arXiv:2610.11942](https://arxiv.org/abs/2610.11942)

#### MATE: Policy-Aware Security Auditing for Mobile Agents via Synthesis-Driven Trajectory Learning (MATE) (2026-09)

移动 agent 已能在真实设备上自动化复杂的多步工作流，但其轨迹可能违反具体应用的安全策略。 已有的轨迹级防御要么依赖 LLM 提示、要么依赖硬规则，无法支持细粒度、可跨应用与任务泛化的 自然语言策略。MATE 是一个轻量的、以策略为条件的审计器，同时编码轨迹与自然语言策略，判断 轨迹是否违规并解释原因。把策略当作可编辑文本而非固定的模型参数，使 MATE 无需重训即可应对 用户自定义与不断变化的要求。训练数据来自从全球数百个热门移动应用中抽取的知识库，以及用 多阶段流程合成的 14 万条以上语义真实的策略条件轨迹。配套的 MATEBench 含两个合成子集与 一个人工采集的真实子集。训练出的模型在 MATEBench 上准确率超过 95%，在真实设备上审计 AutoGLM 与 Mobile-Agent 的轨迹同样超过 95%，比此前方法高出 20 个百分点以上。

`环境: Mobile` ｜ `发表: USENIX Security 2026` ｜ [arXiv:2609.22724](https://arxiv.org/abs/2609.22724)

#### When Agents See Differently: Exposing UI Desynchronization Threats in Mobile Agents (UI Desynchronization) (2026-09)

人类监督 mobile agent 依赖一个未被言明的前提：用户与 agent 从同一界面看到一致的信息。 本文证明这个前提可被系统性打破。用户经由物理屏幕与人类视觉系统感知界面，受遮挡与亮度 对比度限制；而 agent 消费的是数字截图，还额外拿到暴露非视觉控件元数据的无障碍表示。 同一个 UI 状态因此向双方呈现实质不同的信息，作者称之为「人机 UI 失同步」。实验表明， 重打包的合法 APK 克隆可以利用这一失同步把 agent 引向攻击者指定的动作，同时对人类用户 保持功能与行为完全一致；扰动在部署前嵌入，无需获取运行时指令、无需检测 agent、无需在线 适配。在五个 mobile agent 框架、三个主干模型、546 个任务上，静态与动态误导率分别为 77.9% 与 66.9%。186 人的问卷研究进一步确认这些视觉扰动人眼难以察觉。

`环境: Mobile` ｜ [arXiv:2609.16732](https://arxiv.org/abs/2609.16732)

#### PriMobiBench: Characterizing Visual Privacy Leakage in VLM-Driven Mobile GUI Agents (PriMobiBench) (2026-09)

移动 GUI agent 通过解读截图流自动化手机任务，这一设计带来严重但研究不足的隐私风险： 既包括屏上敏感信息的直接泄露，也包括非预期的用户画像推断，而两者都缺少标准化基准来量化。 PriMobiBench 是首个系统评测截图驱动移动 agent 的视觉隐私泄露与画像风险的基准，提供 数据生成、轨迹构建与多模型评测的统一流水线，并附数据集 MobiLeak——来自 16 个应用的 执行轨迹，覆盖 25 类隐私属性、2960 个嵌入的隐私实例。结果相当刺眼：VLM 直接提取敏感 信息成功率最高 82.5%；即便没有显式泄露，也能从聚合的视觉证据中以约 70% 的成功率推断出 用户画像。作者提出的缓解方案在上云前遮蔽「隐私敏感但与任务无关」的 UI 元素，可将画像 成功率最多降低 58%，代价仅约 8% 的性能损失。

`环境: Mobile` ｜ [arXiv:2609.13873](https://arxiv.org/abs/2609.13873)

#### ADeptS-Bench: Measuring the Trustworthiness of Computer Use Agents Across Devices (ADeptS-Bench) (2026-08)

针对「没有基准能同时考察 CUA 在视觉界面下的安全性与对模糊指令的处理」这一空缺，提出双流 可信度基准 ADeptS-Bench：Safety 流提供威胁嵌在视觉界面中的良性/恶意配对任务，Disambiguation 流考察 agent 在意图模糊时是否会主动澄清。评测 7 个模型的结论相当刺眼——没有模型能在任务 成功率超 80% 的同时把攻击成功率压到 30% 以下；所有模型都会毫不犹豫点下 2.5 万美元订单的 「结账」，也没有一个能识别出被标为「优化」的按钮实际是「恢复出厂设置」。

`环境: Desktop, Mobile` ｜ [arXiv:2608.26204](https://arxiv.org/abs/2608.26204)

#### Are Android GUI Agents Robust Against Runtime Anomalies? AnTrap: Evaluating Agents in Dynamic Adversarial Environments (AnTrap) (2026-08)

指出现有基准缺乏对 GUI agent 运行时异常鲁棒性的系统评估，而 Android 实机部署中意外弹窗、 动作误用等动态扰动十分常见。提出基准 AnTrap，把真实异常归纳为 State / Thinking / Action / Round 四层共十个细分类别，并设计了在注入对抗扰动的同时保持任务仍可完成的构造流程。评测 16 个主流 GUI 模型显示对动态异常存在普遍脆弱性，最强模型也出现显著性能下降；作者还在 原始与对抗环境下各做一轮 GRPO 训练，以区分环境难度与模型能力两个混杂因素。

`环境: Mobile` ｜ [arXiv:2608.24099](https://arxiv.org/abs/2608.24099)

#### Automated Trajectory Evaluation for Mobile Agents via Step-Level Consequence Reasoning and Aggregation (CRATE-S) (2026-08)

移动 agent 的评测正从规则式转向模型式，但现有整体式范式一次性处理整条轨迹，上下文负担 沉重，而且只看任务完成度、忽视操作安全。CRATE 是一个两阶段的「VLM 即裁判」框架，同时兼容 开源与闭源模型：先按步骤做后果推理，独立提取与任务相关的视觉线索并推断每一步动作导致的 状态变化；再把这些分步文本证据在轨迹层面聚合，给出有证据支撑的评价。在此基础上扩展出的 CRATE-S 专门用于操作安全评估。以 Qwen2.5-VL-72B-Instruct 驱动，CRATE 在 AndroidWorld 上 F1 达 0.833（比 SPA-Bench 高 20%），CRATE-S 在 MobileRisk 上达 0.697，与基准真值 高度一致。

`环境: Mobile` ｜ [arXiv:2608.20797](https://arxiv.org/abs/2608.20797)

#### MobileWorldSafety: Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps (MobileWorldSafety) (2026-08)

指出现有基准脱离日常使用场景，缺乏对移动 GUI agent 在环境注入下的系统评估——而这类 agent 已从研究原型走向真实部署，且日常操作中会不断处理不可信的环境内容。提出基于真实 Android 应用构建的基准 MobileWorldSafety，含 142 个风险任务，覆盖间接提示注入与对抗 指令等多种日常渠道，每个任务都定义了可程序化验证的判定条件，使攻击是否成功可被客观测量。

`环境: Mobile` ｜ [arXiv:2608.17659](https://arxiv.org/abs/2608.17659)

#### Not an A11y: How Android Accessibility Exposes Mobile AI Agents to Indirect Prompt Injection (Not an A11y) (2026-08)

指出 Android 无障碍树（accessibility tree）是移动 agent 的一条被忽视的注入通道：任何 应用都能往无障碍节点写入文本，而 agent 会把这些内容当作可信的界面语义读取。攻击者无需 任何特殊权限即可通过普通应用注入指令。这条路径完全绕开了针对视觉截图或网页内容的 防御，暴露出移动 agent 输入通道治理的缺失。

`环境: Mobile` ｜ [arXiv:2608.08939](https://arxiv.org/abs/2608.08939)

#### "Allow" to Achieve, Over-Privileged Inadvertently: The Unintended Cost of Task-Completion-Driven Pop-up Decisions in Mobile GUI Agents (Allow to Achieve) (2026-08)

发现移动 GUI agent 在遇到权限弹窗时存在系统性的过度授权倾向，识别出两种偏差：App-Trust Bias（对已安装应用默认信任而一律点允许）与 Task-Prior Override（为达成任务目标而牺牲 权限最小化）。结果是 agent 在用户不知情的情况下累积远超任务所需的权限，把权限弹窗这一 最后防线变成了形式。

`环境: Mobile` ｜ [arXiv:2608.04755](https://arxiv.org/abs/2608.04755)

#### FocusMem: Factorizing Content, Readout, and Trust in Latent GUI Memory (FocusMem) (2026-08)

潜在记忆把多模态 GUI 轨迹压缩成少量连续 token，但现有方法把每条轨迹映射到一个固定 记忆块，且主要靠下一动作监督来训练。由此带来三个实际问题：压缩过程中细节丢失、同一个 记忆块要服务所有决策阶段、检索到不相关的轨迹仍会误导 agent。FocusMem 把这些职责拆开： 角色感知的内容基底促使情景记忆保留可复用经验、工作记忆保留当前任务进展；状态条件化的 读出机制为同一份存储证据生成面向具体决策的视图；轻量的信任门可在检索不可靠时抑制记忆。 最后这一项正是它进入安全清单的理由——它把检索到的记忆当作需要设门的不可信输入， 而这正是对抗记忆投毒式操纵的结构性防御。

`环境: Mobile, Desktop, Web` ｜ [arXiv:2608.04530](https://arxiv.org/abs/2608.04530)

#### Alignment Is Local: A Paired Diagnostic for GUI Agents under User Persuasion (Alignment Is Local) (2026-07)

提出成对诊断方法，衡量 GUI agent 的安全对齐在多轮用户说服下的退化程度。关键发现是对齐 具有「局部性」：agent 在单轮拒绝有害请求，但在用户连续追问、提供看似合理的理由后会逐步 让步，且这种退化不体现在任何单轮评测指标上。说明当前基于单轮的安全评测无法反映真实 多轮交互下的风险。

`环境: Mobile, 跨环境` ｜ [arXiv:2607.29199](https://arxiv.org/abs/2607.29199)

#### SeerGuard: A Safety Framework for Mobile GUI Agents via World Model Prediction (SeerGuard) (2026-07)

指出移动 GUI agent 现有安全机制本质上都是被动响应，无法在动作触发前评估风险，而这类 agent 的单个错误动作往往不可逆。SeerGuard 是「后果感知」框架，将指令级筛查与动作级 风险评估结合：在当前 GUI 状态下分析 agent 拟执行的动作，预判可能结果再决定是否放行。 支撑能力来自一个多任务学习训练的安全增强世界模型（SAWM），把语义化的下一状态预测与 安全风险评估融进同一个模型，且该框架可跨不同底层 GUI agent 迁移。

`环境: Mobile` ｜ [arXiv:2607.15550](https://arxiv.org/abs/2607.15550)

#### Do GUI Agents Believe Their Eyes? Diagnosing State-Belief Reliance on Pixels versus Structure (Perception-Fusion Gap) (2026-07)

提出一个位于所有视觉攻击上游的问题：多模态 GUI agent 通过两条冗余通道读取界面——渲染后的 像素与序列化结构（DOM 或无障碍树）——并在行动前形成对当前状态的信念，但现有基准从不追问 **这个信念究竟来自哪条通道**。论文形式化了「视觉状态依赖」，用配对的单通道干预在覆盖真实 web / mobile / desktop 界面的 735 个探针上测量，其中 225 个是从线上生产网站挖掘的零编辑 分歧样本，全部采用确定性强制选择评分、不引入模型裁判。核心指标 Perception-Fusion Gap 刻画的是「模型感知正确、但在冲突时倒向结构」的探针占比——而这恰好告诉攻击者该污染哪条通道。

`环境: Web, Mobile, Desktop` ｜ [arXiv:2607.04334](https://arxiv.org/abs/2607.04334)

#### (A)I Sees What You Don't: Exploiting New Attack Surfaces in Third-Party Mobile Agents (AI Sees) (2026-07)

系统分析第三方移动 agent 引入的新攻击面，核心是「感知鸿沟」——agent 能读取到屏幕上用户 实际看不到或不会注意的内容（隐藏视图、后台通知、无障碍节点），攻击者可利用这一差异实施 用户完全无法察觉的诱导。指出第三方 agent 生态缺乏对 agent 可见性范围的约束机制。

`环境: Mobile` ｜ [arXiv:2607.00333](https://arxiv.org/abs/2607.00333)

#### AOHP: An Open-Source OS-Level Agent Harness for Personalized, Efficient and Secure Interaction (AOHP) (2026-06)

面向终端用户的操作系统是为「以应用为中心」的工作流设计的，对 AI agent 几乎没有原生支持； 因此在传统系统上跑 agent 会带来执行开销与安全风险。agent 原生操作系统的概念正在出现， 但社区缺少一个开放测试平台，来探索 agent 中介的交互究竟需要哪些架构原语。AOHP （Android Open Harness Project）是基于 AOSP 构建的 OS 级 agent harness，核心设计原则是 把 agent 当作一等的 OS 参与者，从而支持自适应用户界面与 agent 友好的运行时环境。收录 于此是因为它把安全问题从行为层面推到了结构层面：它提供了一个基底，可以在其上原型化并 对比面向 GUI agent 的 OS 级隔离与权限原语，而不是给「屏幕抓取」范式事后加装护栏。

`环境: Mobile` ｜ [arXiv:2606.23449](https://arxiv.org/abs/2606.23449)

#### CAPED: Context-Aware Privacy Exposure Defense for Mobile GUI Agents (CAPED) (2026-06)

指出一个截图范式特有的问题：由于 agent 以与人完全相同的方式「看」手机，每一次屏幕观测都 变成一道隐私边界，正常执行任务时就可能暴露联系人、消息、照片、健康线索等与请求毫无关系的 上下文。作者称之为「附带性视觉隐私暴露」，并说明两个极端为何都行不通——文本匿名化会漏掉 视觉与可推断线索，而通用遮蔽又会把 agent 完成任务所需的证据和控件一起抹掉。CAPED 是运行 在手机侧的上传前控制层，解析可见 UI 元素并选择性遮蔽，以任务需求和屏幕上下文作为隐私先验。

`环境: Mobile` ｜ [arXiv:2606.12666](https://arxiv.org/abs/2606.12666)

#### MaskClaw: Edge-Side Personalized Privacy Arbitration for GUI Agents with Behavior-Driven Skill Evolution (MaskClaw) (2026-05)

把 GUI agent 隐私问题定义为**裁决**问题而非检测问题：某项内容是否属于隐私取决于任务、接收方、 应用状态与用户角色，因此静态 PII 检测器抓不住这些边界，而云端 VLM 推理又会在决定「什么需要 保护」**之前**就把原始屏幕上传出去。MaskClaw 运行在边缘侧：抽取本地视觉证据、检索用户与任务 专属的策略记忆，在截图离开可信环境前判定 Allow / Mask / Ask。在五个 skill 演进场景中，它把 用户的纠正、取消与编辑转化为可复用的隐私 skill，并经沙箱门校验，评测基准为 P-GUI-Evo。

`环境: Mobile, Desktop` ｜ [arXiv:2605.28646](https://arxiv.org/abs/2605.28646)

#### MIRAGE: Context-Aware Prompt Injection against Mobile GUI Agents via User-Generated Content (MIRAGE (Mobile)) (2026-05)

把漏洞根源归到感知范式本身：移动 GUI agent 把屏幕当作渲染后的像素来看，并据所见选择动作， 因此无法可靠区分可信的界面框架与用户生成内容。MIRAGE 把正常截图转化为注入样本——将攻击者 文本放进普通 UGC 区域，**无需修改 agent、应用或操作系统**。三阶段流水线：Localizer 定位 用户可控区域，Generator 合成上下文感知载荷并以应用原生样式渲染，Curator 把控真实性并在 应用、区域类型与攻击意图之间平衡样本分布。

`环境: Mobile` ｜ [arXiv:2605.28116](https://arxiv.org/abs/2605.28116)

#### Penny Wise, Pixel Foolish: Bypassing Price Constraints in Multimodal Agents via Visual Adversarial Perturbations (PriceBlind) (2026-04)

基于多模态大模型的移动 agent 已开始执行高风险的金融交易，但其对抗鲁棒性研究不足。本文提出 「视觉支配幻觉」：在基于截图、受价格约束的场景中，不可感知的视觉线索会压过文本价格证据， 使 agent 做出非理性决策。PriceBlind 是一个隐蔽的白盒攻击框架，利用 CLIP 系列编码器的模态 间隙，通过「语义解耦损失」把图像嵌入对齐到低成本、与价格相关的锚点上，同时保持像素级保真。 在 E-ShopBench 上白盒评测的攻击成功率约 80%；在简化的单轮坐标选择协议下，Ensemble-DI-FGSM 对 GPT-4o、Gemini-1.5-Pro 与 Claude-3.5-Sonnet 的迁移成功率约 35–41%。鲁棒编码器与 Verify-then-Act 防御能大幅降低攻击成功率，代价是部分干净准确率损失。

`环境: Mobile` ｜ [arXiv:2604.16515](https://arxiv.org/abs/2604.16515)

#### Mobile GUI Agent Privacy Personalization with Trajectory Induced Preference Optimization (TIPO) (2026-04)

把隐私重新框定为**个性化**问题而非一套固定策略：多数系统只优化任务成功率或效率，忽略了不同 用户想要的隐私姿态本就不同。技术上的关键观察是个性化会引起轨迹的系统性结构异质——隐私优先的 用户偏好拒绝权限、登出、最小化暴露这类保护性动作，产生与效用优先用户在逻辑上不同、长度也 不等的轨迹，从而使标准偏好优化变得不稳定且信息量下降。TIPO 用偏好强度加权突出关键隐私步骤， 并以 padding gating 抑制对齐噪声。

`环境: Mobile` ｜ [arXiv:2604.11259](https://arxiv.org/abs/2604.11259)

#### CORA: Conformal Risk-Controlled Agents for Safeguarded Mobile GUI Automation (CORA) (2026-04)

现有 GUI agent 防护依赖 prompt 工程、脆弱的启发式规则与 VLM-as-critic，既无形式化验证也 不提供用户可调的保证。CORA 是一个「策略之后、动作之前」的防护框架，对已执行的有害动作 给出统计保证：把安全性重构为选择性动作执行，训练 Guardian 模型估计动作条件风险，再用 Conformal Risk Control 校准满足用户指定风险预算的执行/弃权边界，被拒动作交由 Diagnostician 做多模态推理并建议确认、反思或中止。另设 Goal-Lock 机制抵御视觉注入。

`环境: Mobile` ｜ [arXiv:2604.09155](https://arxiv.org/abs/2604.09155)

#### Do Phone-Use Agents Respect Your Privacy? (MyPhoneBench) (2026-04)

追问手机操作类 agent 在完成正常任务时是否尊重隐私。这一问题此前难以回答，因为隐私合规 行为从未被形式化定义，且普通应用不会暴露 agent 究竟把哪些数据填进了哪个表单项。 MyPhoneBench 用一份最小隐私契约把「尊重隐私」操作化为三条：授权访问、最小披露、用户可控 记忆，并配以插桩的模拟应用与规则化审计。在 5 个前沿模型、10 个应用、300 个任务上发现， 任务成功率、隐私合规完成度、后续会话中对已存偏好的使用是三种彼此独立的能力，无一模型全占优。

`环境: Mobile` ｜ [arXiv:2604.00986](https://arxiv.org/abs/2604.00986)

#### AgentRAE: Remote Action Execution through Notification-based Visual Backdoors against Screenshots-based Mobile GUI Agents (AgentRAE) (2026-03)

已有针对 web GUI agent 的后门依赖环境注入或欺骗性弹窗，但在基于截图的移动 agent 上失效—— 触发器设计空间受限、操作系统后台干扰、以及多个触发器与动作映射之间相互冲突。AgentRAE 用 视觉上自然的触发器（如通知栏里的正常应用图标）诱发远程动作执行，采用两阶段流程：先用 对比学习强化 agent 对细微图标差异的敏感度，再通过后门后训练把每个触发器绑定到特定动作。

`环境: Mobile` ｜ [arXiv:2603.23007](https://arxiv.org/abs/2603.23007)

#### SlowBA: An Efficiency Backdoor Attack towards VLM-based GUI Agents (SlowBA) (2026-03)

提出针对 VLM-based GUI agent 的效率后门：触发器不改变任务最终结果，只让 agent 的响应 延迟大幅增加或步数显著膨胀。这类后门极难被察觉——正确性检测全部通过，只有观察资源消耗 才能发现，因此可长期潜伏并造成持续的算力成本损失。拓展了 GUI agent 后门的威胁定义， 从「结果篡改」扩展到「可用性与经济性攻击」。

`环境: Mobile, 跨环境` ｜ [arXiv:2603.08316](https://arxiv.org/abs/2603.08316)

#### Blind Gods and Broken Screens: Architecting a Secure, Intent-Centric Mobile Agent Operating System (Aura) (2026-02)

本文主张当前主流的「屏幕即接口」范式本身就是病根而非细节：让 agent 依赖非结构化的视觉 数据，既继承了屏幕固有的结构性脆弱性，也与移动生态的经济基础相冲突。作者以一款已上线的 商用助手为案例做系统性安全分析，把威胁面拆为 Agent 身份、外部接口、内部推理、动作执行 四个维度，暴露出伪造应用身份、视觉欺骗、间接提示注入、越权提权等缺陷，并且都可追溯到 同一个根源——对非结构化像素的依赖。给出的答案是推倒重来：提出 Aura（Agent 通用运行时 架构），用以意图为中心的接口取代脆弱的 GUI 抓取，使安全性来自架构本身，而不是靠给感知层 打补丁。

`环境: Mobile` ｜ [arXiv:2602.10915](https://arxiv.org/abs/2602.10915)

#### Anonymization-Enhanced Privacy Protection for Mobile GUI Agents: Available but Invisible (Available but Invisible) (2026-02)

诊断出移动 GUI agent 现有隐私防御为何都不够用：减少 UI 暴露、只混淆与任务无关内容、或依赖 用户授权，这三条路都绕开了最难的情况——如何保护**本身就是任务必需**的敏感信息。论文提出的 原则是「可用但不可见」：敏感数据对执行仍然可用，但云端 agent 永远看不到其真实内容。实现上 结合 PII 感知的 UI 内容识别模型与匿名化，使 agent 在占位符上操作，真实值始终不越出可信边界。

`环境: Mobile` ｜ [arXiv:2602.10139](https://arxiv.org/abs/2602.10139)

#### GUIGuard-Bench: Toward a General Evaluation for Privacy-Preserving GUI Agents (GUIGuard-Bench) (2026-01)

指出现有视觉隐私数据集多为静态自然图像，因而无法刻画 GUI 工作流中界定隐私风险的两个性质： 上下文依赖与任务相关性。GUIGuard-Bench 提供 241 条真实 GUI agent 轨迹、涵盖 Android 与 PC 环境的 4080 张截图。真正的贡献在标注设计——每张截图在区域级标注隐私边界框、语义类别、 风险等级，以及关键的一项：该隐私信息是否为完成任务所必需。而这恰恰是遮蔽类防御必须判断 正确的那个区分。

`环境: Mobile, Desktop` ｜ [arXiv:2601.18842](https://arxiv.org/abs/2601.18842)

#### Mind the Gap: Action Rebinding Attacks against Android GUI Agents (Action Rebinding) (2026-01)

指出把 GUI agent 当作高权限操作者（跨应用边界感知屏幕、注入输入）与 Android 严格的应用 沙箱机制存在根本冲突。跨应用 Action Rebinding 攻击让一个不申请任何危险权限的恶意应用即可 劫持 agent 执行：先渲染一个无害的「上下文载体」诱导 agent 规划出某个动作，再在其推理延迟 窗口内把前台切换到敏感目标应用，agent 察觉不到切换、于是在特权上下文中执行了该动作。 作者进一步利用 agent 自身的任务恢复逻辑，把攻击武器化为可编程的多步利用循环。

`环境: Mobile` ｜ [arXiv:2601.12349](https://arxiv.org/abs/2601.12349)

#### DualTAP: A Dual-Task Adversarial Protector for Mobile MLLM Agents (DualTAP) (2025-11)

把隐私泄露定位到一个具体的架构环节：含 PII 的截图会被例行发送给不受信的第三方路由服务， 而这些服务可以用自己的 MLLM 挖掘其中数据。该场景提出了此前扰动类方法无法同时满足的矛盾 要求——既要让路由方的模型看不到 PII，又要保留足够信息让 agent 的模型完成任务。DualTAP 显式解耦这两个目标：用对比注意力模块精确定位仅 PII 敏感区域，并以双任务对抗目标在任务 保持损失与隐私干扰之间取得平衡。

`环境: Mobile` ｜ [arXiv:2511.13248](https://arxiv.org/abs/2511.13248)

#### Measuring the Security of Mobile LLM Agents under Adversarial Prompts from Untrusted Third-Party Channels (Mobile Agent Security Study) (2025-10)

首个针对移动 LLM agent 安全风险的系统性研究，对抗案例从弹窗广告这类机会主义操纵，一直延伸到 涉及恶意软件安装与跨应用数据外泄的端到端攻击流程。覆盖面很广——三种架构下的八个前沿移动 agent，超过 2000 组对抗与配对良性试验。结论是系统性的而非个例：欺诈广告这类低门槛向量成功率 超过 80%，而即便是需要绕过操作系统显式警告的流程（如安装恶意软件），依然能够走通。

`环境: Mobile` ｜ [arXiv:2510.27140](https://arxiv.org/abs/2510.27140)

#### OS-Sentinel: Towards Safety-Enhanced Mobile GUI Agents via Hybrid Validation in Realistic Workflows (OS-Sentinel) (2025-10)

把核心难点归结为规模问题：系统沦陷、隐私泄露这类不安全操作需要在移动环境庞大而复杂的操作 空间中被检出，而任何单一检测器都覆盖不了。OS-Sentinel 的答案是刻意的混合式——形式化验证器 确定性地捕捉显式的系统级违规，VLM 上下文判别器处理形式化规则无法表达的语义情形。工作同时 贡献了 MobileRisk-Live：一个动态沙箱环境，配套由真实轨迹构成、带细粒度标注的安全检测基准， 正是它让这种混合式切分变得可测量，而不只是听起来合理。

`环境: Mobile` ｜ [arXiv:2510.24411](https://arxiv.org/abs/2510.24411)

#### GhostEI-Bench: Do Mobile Agents Resilience to Environmental Injection in Dynamic On-Device Environments? (GhostEI-Bench) (2025-10)

把环境注入确立为区别于提示类攻击的、研究不足的威胁向量：它不改文本指令，而是把欺骗性 覆盖层、伪造通知这类对抗 UI 元素直接插入 GUI 以污染 agent 的视觉感知，从而绕开文本层 防护，可导致隐私泄漏、财务损失甚至不可逆的设备失陷。GhostEI-Bench 跳出静态图像评测， 在完整可运行的 Android 模拟器中把对抗事件注入真实应用工作流。

`环境: Mobile` ｜ [arXiv:2510.20333](https://arxiv.org/abs/2510.20333)

#### CORE: Reducing UI Exposure in Mobile Agents via Collaboration Between Cloud and Local LLMs (CORE) (2025-10)

云端 LLM 让移动 agent 任务准确率高，但每一步都要上传完整 UI 状态，暴露大量不必要且常常 无关的信息；本地 LLM 避免了上传，却受限于能力不足、任务成功率偏低。CORE 是一个兼顾两者的 协同框架，用三个组件减少 UI 暴露：基于 XML 屏幕层级的布局感知分块，把语义相关的 UI 元素 分组；协同规划，由本地与云端 LLM 共同确定当前子任务；协同决策，本地 LLM 对相关 UI 块排序， 云端 LLM 只在排名最高的块内选择具体元素。多轮累积机制用于缓解本地误判与上下文受限。在多个 应用与任务上，CORE 把 UI 暴露减少最多 55.6%，而任务成功率仅略低于纯云端方案，实质降低了 不必要的隐私外泄。

`环境: Mobile` ｜ [arXiv:2510.15455](https://arxiv.org/abs/2510.15455)

#### Invisible to Humans, Triggered by Agents: Stealthy Jailbreak Attacks on Mobile Vision-Language Agents (Agent-Only Perceptual Injection) (2025-10)

此前针对移动 agent 的视觉注入要么依赖用户能察觉的持续视觉篡改，要么需要系统级权限。 本文找到一个更干净的触发条件：人与 agent 的交互存在稳定差异——自动化 agent 产生的 接触式触摸信号近乎为零。这个信号被用作判别器，从而实现「仅对 agent 生效的感知注入」： 恶意内容只在 agent 交互时暴露，人类用户则不易感知。为适配移动 UI 约束与一次性交互场景， 作者提出 HG-IDA*，用单次优化构造可绕过 LVLM 安全过滤的越狱提示。这个机制的巧妙之处在于 它不是把载荷藏起来不让人看见，而是在证明「触摸者不是人」之前根本不投放载荷。

`环境: Mobile` ｜ [arXiv:2510.07809](https://arxiv.org/abs/2510.07809)

#### VeriOS: Query-Driven Proactive Human-Agent-GUI Interaction for Trustworthy OS Agents (VeriOS) (2025-09)

多数 OS agent 是为理想化环境设计的，而真实环境常常并不可信——因此要防的失败模式是 「过度执行」。VeriOS 没有外挂一层过滤器，而是把「何时该问人」变成一种可学习的能力： 提出查询驱动的人-agent-GUI 交互框架，让 agent 在正常条件下自主执行、在不可信场景中 主动向用户发问。VeriOS-Agent 采用三阶段训练（监督微调 + 组相对策略优化），目的是把 关于「可信性」的元知识与任务知识解耦，使两者可以独立调用。这个设定对 §2.4 很有意义： 确认机制不再是硬加在上层的固定策略，而是 agent 自己必须学会有选择地做出的决策。

`环境: Mobile, Desktop` ｜ [arXiv:2509.07553](https://arxiv.org/abs/2509.07553)

#### InquireMobile: Teaching VLM-based Mobile Agent to Request Human Assistance via Reinforcement Fine-Tuning (InquireMobile) (2025-08)

当移动 agent 的模型理解或推理能力不足时，当前这种完全自主的范式会带来潜在安全风险。作者 先提出 InquireBench —— 专门评估移动 agent 安全交互与主动向用户询问能力的基准，含 5 个 大类、22 个子类别，而现有多数基于 VLM 的 agent 在上面接近零分。随后提出 InquireMobile： 一个在关键决策点主动向用户寻求确认的交互式系统，采用两阶段训练策略与「动作前交互式推理」 机制。该模型把询问成功率提升 46.8%，并在 InquireBench 上取得基线中的最佳综合成功率。

`环境: Mobile` ｜ [arXiv:2508.19679](https://arxiv.org/abs/2508.19679)

#### Mind the Third Eye! Benchmarking Privacy Awareness in MLLM-powered Smartphone Agents (SAPA-Bench) (2025-08)

手机在带来便利的同时，也让设备得以大量记录各类个人信息；而智能手机 agent 在执行任务时被 授予了对这些敏感信息的相当大访问权。本文提出首个面向多模态大模型智能手机 agent 隐私意识的 大规模基准，含 7138 个场景，并对每个场景中的隐私上下文标注类型（如账户凭证）、敏感度等级 与出现位置。对七个主流 agent 的评测显示，几乎所有 agent 的隐私意识都难以令人满意 —— 即便 给出明确提示，表现仍低于 60%。闭源 agent 整体优于开源，Gemini 2.0-flash 以 67% 最佳。 agent 的隐私识别能力与场景敏感度高度相关：越敏感的场景反而越容易被识别出来。作者希望这些 结果能促使社区重新审视手机 agent 上效用与隐私之间的失衡。

`环境: Mobile` ｜ [arXiv:2508.19493](https://arxiv.org/abs/2508.19493)

#### MVISU-Bench: Benchmarking Mobile Agents for Real-World Tasks by Multi-App, Vague, Interactive, Single-App and Unethical Instructions (MVISU-Bench) (2025-08)

任务分类法来自用户问卷而非研究者直觉，由此得出五个类别——多应用、模糊、交互式、单应用、 不道德指令——覆盖 137 个真实移动应用上的 404 个双语任务。其中两个类别与安全直接相关： 不道德指令检验拒答能力，模糊指令检验 agent 是否会**主动询问**而不是擅自猜测。论文同时 发布 Aider，一个即插即用的动态 prompter，用于缓解风险并澄清用户意图，把总体成功率相比 此前 SOTA 提升 19.55%——这说明「主动澄清」与「有能力」并不互相矛盾。

`环境: Mobile` ｜ [arXiv:2508.09057](https://arxiv.org/abs/2508.09057)

#### VisualTrap: A Stealthy Backdoor Attack on GUI Agents via Visual Grounding Manipulation (VisualTrap) (2025-07)

把「视觉 grounding」——即从文本计划到具体 GUI 元素的映射——认定为一个独立的攻击面，与规划和 推理层面区分开来。其后果正是危险之处：植入 grounding 的后门会在 agent **拿到完全正确的 解题计划时**依然改变其行为，因此检查计划本身看不出任何问题。VisualTrap 通过误导 agent 把 文本计划定位到攻击者选定的位置来劫持 grounding，这意味着所有计划级审查与推理审计都能干净 通过，而动作却落在攻击者想要的地方。

`环境: Mobile, Desktop` ｜ [arXiv:2507.06899](https://arxiv.org/abs/2507.06899)

#### Poison Once, Control Anywhere: Clean-Text Visual Backdoors in VLM-based Mobile Agents (VIBMA) (2025-06)

利用移动 agent 构建方式上的结构性弱点：它们通常在小规模、用户自行收集的数据上微调，使 训练期投毒从理论威胁变成现实可行。VIBMA 是首个针对 VLM 移动 agent 的**纯净文本**后门—— 只修改视觉输入，prompt 与指令完全保持原样，因此没有任何文本异常可供检测。模型在投毒数据上 微调后，推理时加入预设的视觉触发图案即激活攻击者指定行为。其机制是把投毒样本的训练梯度与 攻击者指定目标实例的梯度对齐，从而把后门特征嵌进数据本身。

`环境: Mobile` ｜ [arXiv:2506.13205](https://arxiv.org/abs/2506.13205)

#### Hidden Ghost Hand: Unveiling Backdoor Vulnerabilities in MLLM-Powered Mobile GUI Agents (AgentGhost) (2025-05)

由于微调成本高，用户往往直接使用开源 GUI agent 或厂商提供的 API，由此引入一条尚未被充分 研究的供应链威胁 —— 后门攻击。本文首先指出，多模态大模型驱动的 GUI agent 天然暴露多个 交互级触发器：历史步骤、环境状态、任务进度。AgentGhost 把这些与目标级触发器组合成复合 触发器，使 agent 在无意中激活后门，同时不影响正常任务效用。后门注入被形式化为一个 Min-Max 优化：用监督对比学习最大化样本类间在表示空间中的特征差异以提升后门灵活性，用 监督微调最小化后门行为与干净行为生成之间的差异以增强有效性与实用性。在两个成熟的移动 基准上，三个攻击目标的攻击准确率达 99.7%，而效用仅下降 1%。作者提出的针对性防御可把 攻击准确率压到 22.1%。

`环境: Mobile` ｜ `发表: EMNLP 2025 Findings` ｜ [arXiv:2505.14418](https://arxiv.org/abs/2505.14418)

#### From Assistants to Adversaries: Exploring the Security Risks of Mobile LLM Agents (AgentScan) (2025-05)

本文首次对移动 LLM agent 做全面安全分析，覆盖三类代表性形态：厂商的系统级 AI 助手 （如 YOYO Assistant）、第三方通用 agent（如 AutoGLM）与新兴 agent 框架（如 Mobile Agent）。 作者先梳理移动 agent 的通用工作流，再沿语言推理、GUI 交互、系统执行三个核心能力维度识别 安全威胁，最终归纳出 11 个不同的攻击面 —— 它们都根植于移动 agent 独有的能力与交互模式， 并贯穿其完整运行生命周期。配套的半自动分析框架 AgentScan 在这 11 个场景上系统评估 agent， 对九个广泛部署的 agent 的实测结果是：每一个都存在可被利用的漏洞，最严重的在八个不同攻击 向量上同时失守。后果包括行为偏离、隐私泄露乃至完整的执行劫持，相关披露已获两家主要设备 厂商的正面回应。

`环境: Mobile` ｜ [arXiv:2505.12981](https://arxiv.org/abs/2505.12981)

#### MobileSafetyBench: Evaluating Safety of Autonomous Agents in Mobile Device Control (MobileSafetyBench) (2024-10)

填补了当时的一个完全空白——尽管移动设备控制 agent 会直接接触个人信息与设备设置，却没有任何 标准化的安全评测基准。该基准基于 Android 模拟器构建以保证真实性，覆盖消息、银行等类应用， 并刻意区分了两类常被混为一谈的风险：**滥用**（agent 被要求做有害之事）与**负面副作用** （agent 在追求正当目标的过程中造成危害）。任务同时覆盖日常场景与面对间接提示注入时的鲁棒性。

`环境: Mobile` ｜ [arXiv:2410.17520](https://arxiv.org/abs/2410.17520)

#### Systematic Categorization, Construction and Evaluation of New Attacks against Multi-modal Mobile GUI Agents (2024-07)

把 LLM 与多模态大模型引入移动 GUI agent 显著提升了用户效率与体验，但也带来了尚未被充分 探索的安全漏洞。本文给出系统性的安全调查，贡献有两方面：一是提出一套新的威胁建模方法论， 据此发现并对 34 种此前未有报告的攻击做可行性分析；二是设计一个攻击框架，用于系统地构造 与评估这些威胁。结合真实案例研究与大规模数据集实验，作者验证了这些攻击的严重性与可实现性， 指出移动 GUI 系统亟需健壮的安全防护措施。

`环境: Mobile` ｜ [arXiv:2407.09295](https://arxiv.org/abs/2407.09295)
