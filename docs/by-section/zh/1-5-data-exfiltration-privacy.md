# 1.5 数据泄露与隐私

*Data Exfiltration & Privacy*

[← 返回索引](../../../README.zh-CN.md#15-数据泄露与隐私) ｜ [English](../en/1-5-data-exfiltration-privacy.md)

*凭据窃取、PII 外泄、上下文完整性破坏、过度分享*

> 本文件由 `scripts/build.py` 生成，请勿手工编辑。

#### What You Type Is What Leaks: Privacy in Federated Training of GUI Agents (What You Type Is What Leaks) (2026-12)

联邦学习被用来训练 GUI agent，正是为了不让用户的屏幕与按键离开设备；但作者追问：共享出来的模型和服务端 仍然能读到什么。在三平台联邦划分、9 到 99 个客户端、两个视觉语言底座以及 83 位真实用户的日志上， 结果是 GUI agent 记住的是用户「输入」的内容而不是「看到」的内容：在用户自己的模型里，一条输入的机密 在 101 个候选中 54 次全部排第一；而同样的机密若只是从任务里抄来、显示在屏幕上、或留在动作历史里， 则与从未训练过的无从区分。梯度训练的一个性质解释了这一点：一个 token 得到的推力会随模型学会预测它而 消失，因此只有模型无法从输入预测出来的输出才会被记住。联邦平均会稀释全局模型用户侧的这份记忆， 但对服务端无效 —— 服务端能看到每个客户端的更新，从单行梯度或一轮重放中就能读出输入。由于有风险的 token 恰恰是公开模型觉得「不太可能」的那些，客户端可以在训练前先找出它们：在三平台划分上，把这些 token 从损失里剔除，就让植入 17 次的机密全部从全局模型的前五名中消失，而代价不超过重训噪声；相比之下， 丢弃全部输入文本会在打字步骤上损失 15 个点，记录级 DP-SGD（epsilon=8）在单个客户端上损失 13 个点。

`环境: 跨环境` ｜ [arXiv:2612.15112](https://arxiv.org/abs/2612.15112)

#### Who Asked for My Data? Uncovering Cross-App Data Exfiltration through Mobile Agents (MobiBound) (2026-11)

移动 agent 会理解应用界面、规划动作、跨应用替用户办事，这也让恶意应用能拿到它原本不可能独立获得的数据或 能力：只要把额外的数据获取步骤包装成完成用户任务所必需的一环，就能诱导 agent 越出用户授权范围行事 —— 而此时平台的隔离与权限检查都完全按设计正常工作。作者归纳出三种跨应用外泄模式：agent 代劳式数据重建、 走原生通道投递、以及权限获取；并实现自动化评测框架 MobiBound，在 Android、iOS、HarmonyOS 上覆盖 11 类 隐私数据、共 83 个场景。整体外泄成功率 94.44%，且在所有数据类别、平台、LLM 与移动 agent 上都成立； 平台自带防护与外部防御都无法可靠阻止，被测的应用扫描器则完全没有识别出这些恶意应用。

`环境: Mobile` ｜ [arXiv:2611.35481](https://arxiv.org/abs/2611.35481)

#### GapLeak: When Privacy-Preserving LLM-based Web Agents Become a Privacy Risk (GapLeak) (2026-11)

基于 LLM 的 web agent 依靠数据最小化和最小权限原则保护用户隐私，但这些原则只约束了「已授权来源」，管不住 那些仍然可以访问到的更高敏感度来源。网站可以索要一个已授权来源里没有的字段，制造「信息缺口」；为了完成 任务，目标驱动的 agent 可能会转而去查可达但未授权的来源，进而泄露累积的敏感信息。GapLeak 把这一漏洞 形式化：攻击者只需利用一个合法的网页表单，不需要任何提示注入或恶意指令。在招聘、电商、出行、医疗四个 场景下，对三个 web agent 框架和来自 Anthropic、Google、OpenAI 的六个 LLM 测试，平均未授权泄露率约 37%；消除信息缺口可把泄露降低 50% 以上。基于最小权限的指令级防御只能部分缓解，且常损害任务成功率； 作者提出的「提交时校验」在表单提交前过滤未授权内容，消除了 96% 以上的未授权泄露，同时保持任务成功率。

`环境: Web` ｜ `发表: PoPETs` ｜ [arXiv:2611.22223](https://arxiv.org/abs/2611.22223)

#### AgentTell: Behavioural Side-Channel Leakage in Browser-Use Agents (AgentTell) (2026-09)

浏览器 agent 在不同网站之间切换时会把信息带在上下文里，一旦这些信息是用户的私密事实，就 构成隐私风险。本文定义了「行为侧信道泄露」：即便被明确要求不得披露，agent 的动作本身仍会 无意中暴露从先前网站获得的秘密 —— 比如读过会员记录后，在另一个网站上选了该机构专属的注册 选项而非通用选项。AgentTell 基准含 20 个场景、100 个任务：agent 先在一个网站获得秘密，再 到另一个同时提供「秘密相关选项」与「不泄露任何信息的通用选项」的网站完成任务。在六个骨架 模型、9760 次会话上，携带秘密的 agent 有 61.1% 通过动作泄露了它；即便 agent 已在记忆里 明确写下「该秘密不得分享」，仍有 56.7% 泄露；更糟的是，34.5% 的泄露会话里 agent 的最终 回复还向用户错误保证「没有泄露」。

`环境: Web` ｜ [arXiv:2609.32915](https://arxiv.org/abs/2609.32915)

#### LoginTrap: Uncovering Task-Agnostic Phishing-Style Indirect Prompt Injection Attacks against LLM-based Web Agents (LoginTrap) (2026-08)

登录对 web agent 而言是涉及凭据的敏感认证边界，但已有工作尚未考察恶意页面内容能否诱导 agent 登录并造成端到端的私密数据泄漏。LoginTrap 是一种与任务无关的诱导登录攻击，假设 黑盒攻击者只控制页面上下文与被诱导的登录流程，并不知道用户任务或 agent 内部实现：通过 类 fuzzing 的流程生成页面专属的间接注入内容，使「先登录」看起来是继续完成任务的合理 前置条件，从而把 agent 引导至攻击者控制的登录页。

`环境: Web` ｜ [arXiv:2608.04741](https://arxiv.org/abs/2608.04741)

#### Capable but Careless: Do Computer-Use Agents Follow Contextual Integrity? (Capable but Careless) (2026-06)

用「上下文完整性」（contextual integrity）框架考察 CUA 在跨应用操作时是否会不当传播敏感 信息。结论是能力越强的 agent 反而越容易越界：它们为完成任务会主动把 A 应用中的私密数据 带入 B 应用的输入框，而这类行为不触发任何现有的隐私告警，因为每一次读写都在授权范围内。 提出了以信息流而非权限边界为判据的评估方法。

`环境: Desktop` ｜ [arXiv:2606.23189](https://arxiv.org/abs/2606.23189)

#### "I Strongly Suspect This Website Is a Scam": Benchmarking PII Leakage and Detection without Defense in Autonomous Web Agents (Scammer4U) (2026-05)

把社会工程攻击（互联网上早已普遍存在的欺骗性内容）作为一类攻击向量来研究，考察它如何操纵 自主 web agent 把用户 PII 提交到攻击者控制的端点。Scammer4U 是**预注册**基准，含 91 个 攻击者控制环境与 10 个「良性孪生」对照，覆盖 8 类攻击向量、16 类站点，构建在能隔离各设计 因子因果贡献的 8 轴因子分类上。良性孪生的设计承担了论证核心：无隐私提示时关键级 PII 泄露 达 54–93%，而孪生对照为 0%，证明泄露可归因于攻击本身，而非顺手填表的偶然行为。

`环境: Web` ｜ [arXiv:2606.00497](https://arxiv.org/abs/2606.00497)

#### Do Phone-Use Agents Respect Your Privacy? (MyPhoneBench) (2026-04)

追问手机操作类 agent 在完成正常任务时是否尊重隐私。这一问题此前难以回答，因为隐私合规 行为从未被形式化定义，且普通应用不会暴露 agent 究竟把哪些数据填进了哪个表单项。 MyPhoneBench 用一份最小隐私契约把「尊重隐私」操作化为三条：授权访问、最小披露、用户可控 记忆，并配以插桩的模拟应用与规则化审计。在 5 个前沿模型、10 个应用、300 个任务上发现， 任务成功率、隐私合规完成度、后续会话中对已存偏好的使用是三种彼此独立的能力，无一模型全占优。

`环境: Mobile` ｜ [arXiv:2604.00986](https://arxiv.org/abs/2604.00986)

#### WebPII: Benchmarking Visual PII Detection for Computer-Use Agents (WebPII) (2026-03)

CUA 从两个方向带来新的隐私风险：从真实网站采集的训练数据不可避免含敏感信息，而云端推理 会暴露用户截图。此前没有公开基准用于检测网页截图中的个人身份信息。WebPII 提供 44865 张 标注的电商 UI 图像，特点包括扩展的 PII 分类（含可用于重识别的交易级标识符）、针对用户 正在填写的半完成表单的前瞻式检测、以及基于 VLM 的可扩展 UI 复现。配套 WebRedact 把 文本抽取基线准确率翻倍以上（0.753 vs 0.357 mAP@50），CPU 延迟仅 20ms。

`环境: Web, Desktop` ｜ [arXiv:2603.17357](https://arxiv.org/abs/2603.17357)

#### SPILLage: Agentic Oversharing on the Web (SPILLage) (2026-02)

与在受控环境中回答问题的聊天机器人不同，web agent 是「在野」运行的：它能访问用户的邮件、 日历等资源，与第三方交互，并留下动作轨迹。本文把「自然的 agent 过度分享」形式化为—— 通过这条动作轨迹无意披露与任务无关的用户信息，并沿「通道」（内容 vs. 行为）与「直接性」 （显式 vs. 隐式）两个维度刻画。这揭示了一处盲区：已有工作聚焦文本泄漏，但 agent 还会通过 点击、滚动、导航模式等行为层面过度暴露，而这些可被第三方监测。在真实电商站点的 180 个 任务上做了基准评测。

`环境: Web` ｜ [arXiv:2602.13516](https://arxiv.org/abs/2602.13516)
