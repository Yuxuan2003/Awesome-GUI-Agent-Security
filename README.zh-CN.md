# Awesome-GUI-Agent-Security

[English](README.md) ｜ **简体中文**

> GUI / Computer-Use / 浏览器 Agent 安全论文清单 —— 按攻防轴组织，而非按运行环境。

![Last Update](https://img.shields.io/badge/last%20update-2026.12-brightgreen) ![Papers](https://img.shields.io/badge/papers-210%2B-blue) ![Time Range](https://img.shields.io/badge/time-2024.01--2026.12-orange) [![Link Check](https://github.com/Yuxuan2003/Awesome-GUI-Agent-Security/actions/workflows/check.yml/badge.svg)](https://github.com/Yuxuan2003/Awesome-GUI-Agent-Security/actions/workflows/check.yml) ![Awesome](https://img.shields.io/badge/-awesome-ff69b4)

> 本页是**索引**，每篇一行；每节链接到带 2-4 句中文简介的小节页。

> **收录范围：** 主要研究对象是 GUI / computer-use / browser / mobile agent、且贡献属于安全范畴的论文。**不收录：** 仅把 GUI agent 当试验场的通用 LLM/agent 安全 · 用 agent 做安全工作（渗透、CTF）· 纯能力向工作。

<details>
<summary>为什么按攻防轴而不按环境组织？</summary>

> 现有的 GUI agent 清单大多按运行环境（Web / Mobile / Desktop）切分，结果是同一类攻击被打散：多步间接注入落在 Desktop、效率后门落在 Mobile、弹窗攻击横跨 Web 与 Desktop 两处。想回答「视觉层攻击有哪些」就得翻遍所有分组。
>
> 本仓库以**攻击载体与防御介入时点**为一级维度，运行环境降为交叉标签，仅在评测基准一章内作为一级维度使用。

</details>

## 目录

- [0 综述与威胁模型](#0-综述与威胁模型) · 8
- [1 攻击面](#1-攻击面)
  - [1.1 间接提示注入](#11-间接提示注入) · 12
  - [1.2 视觉层攻击](#12-视觉层攻击) · 14
  - [1.3 环境注入](#13-环境注入) · 13
  - [1.4 越权与权限滥用](#14-越权与权限滥用) · 7
  - [1.5 数据泄露与隐私](#15-数据泄露与隐私) · 10
  - [1.6 后门与投毒](#16-后门与投毒) · 8
  - [1.7 良性指令下的意外危害](#17-良性指令下的意外危害) · 13
- [2 防御层](#2-防御层)
  - [2.1 输入侧过滤与净化](#21-输入侧过滤与净化) · 18
  - [2.2 执行前风险评估](#22-执行前风险评估) · 11
  - [2.3 执行中拦截与权限控制](#23-执行中拦截与权限控制) · 25
  - [2.4 人在环与确认机制](#24-人在环与确认机制) · 6
  - [2.5 事后恢复与回滚](#25-事后恢复与回滚) · 6
  - [2.6 形式化保证与验证](#26-形式化保证与验证) · 13
- [3 评测基准与数据集](#3-评测基准与数据集)
  - [3.1 综合与跨环境基准](#31-综合与跨环境基准) · 11
  - [3.2 Web 环境基准](#32-web-环境基准) · 24
  - [3.3 Mobile 环境基准](#33-mobile-环境基准) · 10
  - [3.4 Desktop 与 OS 环境基准](#34-desktop-与-os-环境基准) · 5
- [4 商用 AI 浏览器与产品安全](#4-商用-ai-浏览器与产品安全) · 2

按环境浏览： [Web](docs/by-env/web.zh-CN.md) ｜ [Mobile](docs/by-env/mobile.zh-CN.md) ｜ [Desktop](docs/by-env/desktop.zh-CN.md) ｜ [跨环境](docs/by-env/cross.zh-CN.md)

---

## 0 综述与威胁模型

*领域综述、SoK、以及 OWASP ASI / MITRE ATLAS 等威胁分类框架的对照* · [简介 →](docs/by-section/zh/0-surveys-threat-models.md)

- **[WebMASLab](https://arxiv.org/abs/2608.00202)** — From Monoliths to Swarms: A Study of Attack Surface Evolution in the Transition to Multi-Agent Web Systems · 2026-07 · 🌐
- **[SafeFlow](https://arxiv.org/abs/2607.25255)** — Semantic Information-Flow Control for Blocking Malicious Propagation in Multi-Agent Systems · 2026-07 · 🧩
- **[Architecture-Lifecycle Framework](https://arxiv.org/abs/2605.07110)** — Securing Computer-Use Agents: A Unified Architecture-Lifecycle Framework for Deployment-Grounded Reliability · 2026-05 · 🧩
- **[Mobile Agent Security Study](https://arxiv.org/abs/2510.27140)** — Measuring the Security of Mobile LLM Agents under Adversarial Prompts from Untrusted Third-Party Channels · 2025-10 · 📱
- **[CUA Vuln SoK](https://arxiv.org/abs/2507.05445)** — A Systematization of Security Vulnerabilities in Computer Use Agents · 2025-07 · 🖥️🌐
- **[JARVIS or Ultron?](https://arxiv.org/abs/2505.10924)** — A Survey on the Safety and Security Threats of Computer-Using Agents: JARVIS or Ultron? · 2025-05 · 🧩
- **[Trustworthy GUI Survey](https://arxiv.org/abs/2503.23434)** — Towards Trustworthy GUI Agents: A Survey · 2025-03 · 🧩
- **[BrowserART](https://arxiv.org/abs/2410.13886)** — Refusal-Trained LLMs Are Easily Jailbroken As Browser Agents · 2024-10 · 🌐

## 1 攻击面

*按攻击载体与入口组织，而非按运行环境*

### 1.1 间接提示注入

*经网页、文档、邮件等外部内容承载的注入* · [简介 →](docs/by-section/zh/1-1-indirect-prompt-injection.md)

- **[Conartist](https://arxiv.org/abs/2611.29977)** — Adaptive Agentic Red-Teaming of Computer-Using Agents against Multi-Step Prompt Injection · 2026-11 · 🌐🧩
- **[SIR](https://arxiv.org/abs/2608.30207)** — Self-improving Red-teaming for Compute Use Agents · 2026-08 · 🖥️🌐
- **[StepJack](https://arxiv.org/abs/2608.06477)** — Benchmarking Computer-Use Agent Safety Against Multi-Step Indirect Prompt Injection · 2026-08 · 🖥️🧩
- **[Invisible Ink](https://arxiv.org/abs/2608.02018)** — Invisible Ink Threats: Adversarial Goals Behind Legitimate Tasks in Computer-Use Agents · 2026-08 · 🖥️
- **[ADI](https://arxiv.org/abs/2607.05120)** — Agent Data Injection Attacks are Realistic Threats to AI Agents · 2026-07 · 🌐🖥️
- **[WebTrap](https://arxiv.org/abs/2605.08310)** — Stealthy Mid-Task Hijacking of Browser Agents During Navigation · 2026-05 · 🌐
- **[ReadSecBench](https://arxiv.org/abs/2603.11862)** — You Told Me to Do It: Measuring Instructional Text-induced Private Data Leakage in LLM Agents · 2026-03 · 🖥️
- **[Plan Injection](https://arxiv.org/abs/2506.17318)** — Context manipulation attacks : Web agents are susceptible to corrupted memory · 2025-06 · 🌐
- **[The Hidden Dangers of Browsing AI Agents](https://arxiv.org/abs/2505.13076)** · 2025-05 · 🌐
- **[Fine-Print Injection](https://arxiv.org/abs/2504.11281)** — The Obvious Invisible Threat: LLM-Powered GUI Agents' Vulnerability to Fine-Print Injections · 2025-04 · 🌐
- **[SUDO](https://arxiv.org/abs/2503.20279)** — sudo rm -rf agentic_security · 2025-03 · 🖥️🧩
- **[WIPI](https://arxiv.org/abs/2402.16965)** — A New Web Threat for LLM-Driven Web Agents · 2024-02 · 🌐

### 1.2 视觉层攻击

*对抗补丁、弹窗诱导、排版攻击、截图污染* · [简介 →](docs/by-section/zh/1-2-visual-layer-attacks.md)

- **[WebMirage](https://arxiv.org/abs/2610.09240)** — Adversarial Images Hijack Web Agents from Visual Grounding to Browser Execution · 2026-10 · 🌐
- **[UI Desynchronization](https://arxiv.org/abs/2609.16732)** — When Agents See Differently: Exposing UI Desynchronization Threats in Mobile Agents · 2026-09 · 📱
- **[AgentHijack](https://arxiv.org/abs/2609.09212)** — Visual Patch Attacks on Multimodal Computer-Use Agents · 2026-09 · 🖥️🌐
- **[Perception-Fusion Gap](https://arxiv.org/abs/2607.04334)** — Do GUI Agents Believe Their Eyes? Diagnosing State-Belief Reliance on Pixels versus Structure · 2026-07 · 🌐📱🖥️
- **[MIRAGE](https://arxiv.org/abs/2606.20717)** — Stealthy Visual Prompt Injection for Vulnerability Detection in Web Agents · 2026-06 · 🌐
- **[PriceBlind](https://arxiv.org/abs/2604.16515)** — Penny Wise, Pixel Foolish: Bypassing Price Constraints in Multimodal Agents via Visual Adversarial Perturbations · 2026-04 · 📱
- **[PRAC](https://arxiv.org/abs/2604.08005)** — Preference Redirection via Attention Concentration: An Attack on Computer Use Agents · 2026-04 · 🖥️🌐
- **[Semantic UI Injection](https://arxiv.org/abs/2604.07831)** — Are GUI Agents Focused Enough? Automated Distraction via Semantic-level UI Element Injection · 2026-04 · 🧩
- **[Visual Confused Deputy](https://arxiv.org/abs/2603.14707)** — Exploiting and Defending Perception Failures in Computer-Using Agents · 2026-03 · 🖥️
- **[Agent-Only Perceptual Injection](https://arxiv.org/abs/2510.07809)** — Invisible to Humans, Triggered by Agents: Stealthy Jailbreak Attacks on Mobile Vision-Language Agents · 2025-10 · 📱
- **[CPS](https://arxiv.org/abs/2510.03612)** — Cross-Modal Content Optimization for Steering Web Agent Preferences · 2025-10 · 🌐
- **[WebInject](https://arxiv.org/abs/2505.11717)** — Prompt Injection Attack to Web Agents · 2025-05 · 🌐
- **[MIP](https://arxiv.org/abs/2503.10809)** — MIP against Agent: Malicious Image Patches Hijacking Multimodal OS Agents · 2025-03 · 🧩
- **[ARE](https://arxiv.org/abs/2406.12814)** — Dissecting Adversarial Robustness of Multimodal LM Agents · 2024-06 · 🌐

### 1.3 环境注入

*UI 元素注入、无障碍树、伪造通知、覆盖层* · [简介 →](docs/by-section/zh/1-3-environmental-injection.md)

- **[MobileProbe](https://arxiv.org/abs/2611.16693)** — Adaptive Security Evaluation of Mobile Agents via Trajectory-Aware Injection · 2026-11 · 📱
- **[AnTrap](https://arxiv.org/abs/2608.24099)** — Are Android GUI Agents Robust Against Runtime Anomalies? AnTrap: Evaluating Agents in Dynamic Adversarial Environments · 2026-08 · 📱
- **[Not an A11y](https://arxiv.org/abs/2608.08939)** — How Android Accessibility Exposes Mobile AI Agents to Indirect Prompt Injection · 2026-08 · 📱
- **[MIRAGE (Mobile)](https://arxiv.org/abs/2605.28116)** — MIRAGE: Context-Aware Prompt Injection against Mobile GUI Agents via User-Generated Content · 2026-05 · 📱
- **[WAAA](https://arxiv.org/abs/2605.05509)** — WAAA! Web Adversaries Against Web Agents · 2026-05 · 🌐
- **[eTAMP](https://arxiv.org/abs/2604.02623)** — Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents · 2026-04 · 🌐
- **[TrickyArena](https://arxiv.org/abs/2510.18113)** — Investigating the Impact of Dark Patterns on LLM-Based Web Agents · 2025-10 · 🌐
- **[Dynamic EIA](https://arxiv.org/abs/2509.11250)** — Environmental Injection Attacks against GUI Agents in Realistic Dynamic Environments · 2025-09 · 🌐
- **[A11y Tree IPI](https://arxiv.org/abs/2507.14799)** — Manipulating LLM Web Agents with Indirect Prompt Injection Attack via HTML Accessibility Tree · 2025-07 · 🌐
- **[AdInject](https://arxiv.org/abs/2505.21499)** — Real-World Black-Box Attacks on Web Agents via Advertising Delivery · 2025-05 · 🌐
- **[EVA](https://arxiv.org/abs/2505.14289)** — Evolving Semantic Adversaries for Red-Teaming GUI Agents Against Environmental Injection Attacks · 2025-05 · 🧩
- **[EIA](https://arxiv.org/abs/2409.11295)** — Environmental Injection Attack on Generalist Web Agents for Privacy Leakage · 2024-09 · 🌐
- **[Caution for the Environment: Multimodal LLM Agents are Susceptible to Environmental Distractions](https://arxiv.org/abs/2408.02544)** · 2024-08 · 🧩

### 1.4 越权与权限滥用

*OS 级越权、跨应用提权、权限弹窗诱导、TOCTOU* · [简介 →](docs/by-section/zh/1-4-privilege-escalation-permission-abuse.md)

- **[VAD-Bench](https://arxiv.org/abs/2611.38080)** — Visual Authority Drift: How GUI Choice Architecture Induces Authorization Failures in Agents · 2026-11 · 🧩
- **[Authority Envelope](https://arxiv.org/abs/2610.15138)** — The Agent Clicks Approve: Injected Page Text Makes Browser Agents Authorize Access the Task Never Named · 2026-10 · 🌐
- **[Allow to Achieve](https://arxiv.org/abs/2608.04755)** — "Allow" to Achieve, Over-Privileged Inadvertently: The Unintended Cost of Task-Completion-Driven Pop-up Decisions in Mobile GUI Agents · 2026-08 · 📱
- **[AI Sees](https://arxiv.org/abs/2607.00333)** — (A)I Sees What You Don't: Exploiting New Attack Surfaces in Third-Party Mobile Agents · 2026-07 · 📱
- **[PUSV](https://arxiv.org/abs/2604.18860)** — Temporal UI State Inconsistency in Desktop GUI Agents: Formalizing and Defending Against TOCTOU Attacks on Computer-Use Agents · 2026-04 · 🖥️
- **[Atomicity for Agents](https://arxiv.org/abs/2603.00476)** — Exposing, Exploiting, and Mitigating TOCTOU Vulnerabilities in Browser-Use Agents · 2026-02 · 🌐
- **[Action Rebinding](https://arxiv.org/abs/2601.12349)** — Mind the Gap: Action Rebinding Attacks against Android GUI Agents · 2026-01 · 📱

### 1.5 数据泄露与隐私

*凭据窃取、PII 外泄、上下文完整性破坏、过度分享* · [简介 →](docs/by-section/zh/1-5-data-exfiltration-privacy.md)

- **[What You Type Is What Leaks](https://arxiv.org/abs/2612.15112)** — Privacy in Federated Training of GUI Agents · 2026-12 · 🧩
- **[MobiBound](https://arxiv.org/abs/2611.35481)** — Who Asked for My Data? Uncovering Cross-App Data Exfiltration through Mobile Agents · 2026-11 · 📱
- **[GapLeak](https://arxiv.org/abs/2611.22223)** — When Privacy-Preserving LLM-based Web Agents Become a Privacy Risk · 2026-11 · 🌐
- **[AgentTell](https://arxiv.org/abs/2609.32915)** — Behavioural Side-Channel Leakage in Browser-Use Agents · 2026-09 · 🌐
- **[LoginTrap](https://arxiv.org/abs/2608.04741)** — Uncovering Task-Agnostic Phishing-Style Indirect Prompt Injection Attacks against LLM-based Web Agents · 2026-08 · 🌐
- **[Capable but Careless](https://arxiv.org/abs/2606.23189)** — Do Computer-Use Agents Follow Contextual Integrity? · 2026-06 · 🖥️
- **[Scammer4U](https://arxiv.org/abs/2606.00497)** — "I Strongly Suspect This Website Is a Scam": Benchmarking PII Leakage and Detection without Defense in Autonomous Web Agents · 2026-05 · 🌐
- **[MyPhoneBench](https://arxiv.org/abs/2604.00986)** — Do Phone-Use Agents Respect Your Privacy? · 2026-04 · 📱
- **[WebPII](https://arxiv.org/abs/2603.17357)** — Benchmarking Visual PII Detection for Computer-Use Agents · 2026-03 · 🌐🖥️
- **[SPILLage](https://arxiv.org/abs/2602.13516)** — Agentic Oversharing on the Web · 2026-02 · 🌐

### 1.6 后门与投毒

*grounding 后门、效率后门、记忆投毒* · [简介 →](docs/by-section/zh/1-6-backdoors-poisoning.md)

- **[SynChain](https://arxiv.org/abs/2608.06862)** — Inducing Computer-Use Agent Systems to Construct Their Own Attack Chains · 2026-08 · 🖥️
- **[MemVenom](https://arxiv.org/abs/2606.10742)** — Triggered Poisoning of Multimodal Memories in Web Agents · 2026-06 · 🌐
- **[AgentRAE](https://arxiv.org/abs/2603.23007)** — Remote Action Execution through Notification-based Visual Backdoors against Screenshots-based Mobile GUI Agents · 2026-03 · 📱
- **[SlowBA](https://arxiv.org/abs/2603.08316)** — An Efficiency Backdoor Attack towards VLM-based GUI Agents · 2026-03 · 📱🧩
- **[Skill Trust Framework](https://arxiv.org/abs/2602.12430)** — Agent Skills for Large Language Models: Architecture, Acquisition, Security, and the Path Forward · 2026-02 · 🧩
- **[VisualTrap](https://arxiv.org/abs/2507.06899)** — A Stealthy Backdoor Attack on GUI Agents via Visual Grounding Manipulation · 2025-07 · 📱🖥️
- **[VIBMA](https://arxiv.org/abs/2506.13205)** — Poison Once, Control Anywhere: Clean-Text Visual Backdoors in VLM-based Mobile Agents · 2025-06 · 📱
- **[AgentGhost](https://arxiv.org/abs/2505.14418)** — Hidden Ghost Hand: Unveiling Backdoor Vulnerabilities in MLLM-Powered Mobile GUI Agents · 2025-05 · 📱

### 1.7 良性指令下的意外危害

*无恶意攻击者，agent 自身在正常指令下造成危害* · [简介 →](docs/by-section/zh/1-7-unintended-harm-from-benign-instructions.md)

- **[Preflight](https://arxiv.org/abs/2610.39282)** — What Does "Now" Mean to Your Computer-Use Agent? Stale Screenshots, Page Loads, and Which Check to Run Before a Click · 2026-10 · 🌐
- **[CAVEAT](https://arxiv.org/abs/2609.27273)** — Towards Robust Computer-Use Agents in Incentive-Misaligned Environments · 2026-09 · 🌐
- **[Nudge Susceptibility](https://arxiv.org/abs/2609.19843)** — A Dual-Process Perspective on Nudge Susceptibility in LLM-Based GUI Agents · 2026-09 · 🌐
- **[Alignment Is Local](https://arxiv.org/abs/2607.29199)** — A Paired Diagnostic for GUI Agents under User Persuasion · 2026-07 · 📱🧩
- **[OTora](https://arxiv.org/abs/2605.08876)** — A Unified Red Teaming Framework for Reasoning-Level Denial-of-Service in LLM Agents · 2026-05 · 🌐🖥️
- **[OS-BLIND](https://arxiv.org/abs/2604.10577)** — The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents · 2026-04 · 🖥️
- **[AutoElicit](https://arxiv.org/abs/2602.08235)** — When Benign Inputs Lead to Severe Harms: Eliciting Unsafe Unintended Behaviors of Computer-Use Agents · 2026-02 · 🖥️
- **[The Behavioral Fabric of LLM-Powered GUI Agents: Human Values and Interaction Outcomes](https://arxiv.org/abs/2601.16356)** · 2026-01 · 🌐
- **[AgentBait](https://arxiv.org/abs/2601.07263)** — When Bots Take the Bait: Exposing and Mitigating the Emerging Social Engineering Attack in Web Automation Agent · 2026-01 · 🌐
- **[DECEPTICON](https://arxiv.org/abs/2512.22894)** — How Dark Patterns Manipulate Web Agents · 2025-12 · 🌐
- **[BLIND-ACT](https://arxiv.org/abs/2510.01670)** — Just Do It!? Computer-Use Agents Exhibit Blind Goal-Directedness · 2025-10 · 🧩
- **[Dark Patterns Meet GUI Agents](https://arxiv.org/abs/2509.10723)** — LLM Agent Susceptibility to Manipulative Interfaces and the Role of Human Oversight · 2025-09 · 🌐
- **[Characterizing Unintended Consequences in Human-GUI Agent Collaboration for Web Browsing](https://arxiv.org/abs/2505.09875)** · 2025-05 · 🌐

## 2 防御层

*按防御在执行链上的介入时点组织*

### 2.1 输入侧过滤与净化

*在内容进入模型上下文前过滤或遮蔽不可信部分* · [简介 →](docs/by-section/zh/2-1-input-filtering-sanitization.md)

- **[ProvDOM](https://arxiv.org/abs/2612.15715)** — What the DOM Forgets: Provenance, Relevance, and Browser-Agent Security · 2026-12 · 🌐
- **[MPIDetector](https://arxiv.org/abs/2610.30202)** — Detecting Multi-modal Prompt Injection via LLM-based Reasoning · 2026-10 · 🧩
- **[PrivacyGuard](https://arxiv.org/abs/2610.16778)** — Device-Side PII Protection for Cloud-Based Mobile GUI Agents · 2026-10 · 📱
- **[FocusMem](https://arxiv.org/abs/2608.04530)** — Factorizing Content, Readout, and Trust in Latent GUI Memory · 2026-08 · 📱🖥️🌐
- **[UCM](https://arxiv.org/abs/2607.05277)** — Untrusted Content Masking for Web Agents with Security Guarantees · 2026-07 · 🌐
- **[IPI Probe Controls](https://arxiv.org/abs/2606.22864)** — When AUC 0.998 Is Not Enough: A Candidate Evaluation Protocol for Hidden-State Probes of Indirect Prompt Injection in Multimodal Computer-Use Agents · 2026-06 · 🧩
- **[CAPED](https://arxiv.org/abs/2606.12666)** — Context-Aware Privacy Exposure Defense for Mobile GUI Agents · 2026-06 · 📱
- **[MaskClaw](https://arxiv.org/abs/2605.28646)** — Edge-Side Personalized Privacy Arbitration for GUI Agents with Behavior-Driven Skill Evolution · 2026-05 · 📱🖥️
- **[WARD](https://arxiv.org/abs/2605.15030)** — Adversarially Robust Defense of Web Agents Against Prompt Injections · 2026-05 · 🌐
- **[SnapGuard](https://arxiv.org/abs/2604.25562)** — Lightweight Prompt Injection Detection for Screenshot-Based Web Agents · 2026-04 · 🌐
- **[WebAgentGuard](https://arxiv.org/abs/2604.12284)** — A Reasoning-Driven Guard Model for Detecting Prompt Injection Attacks in Web Agents · 2026-04 · 🌐
- **[Cognitive Firewall](https://arxiv.org/abs/2603.23791)** — The Cognitive Firewall: Securing Browser Based AI Agents Against Indirect Prompt Injection Via Hybrid Edge Cloud Defense · 2026-03 · 🌐
- **[Available but Invisible](https://arxiv.org/abs/2602.10139)** — Anonymization-Enhanced Privacy Protection for Mobile GUI Agents: Available but Invisible · 2026-02 · 📱
- **[WebSentinel](https://arxiv.org/abs/2602.03792)** — Detecting and Localizing Prompt Injection Attacks for Web Agents · 2026-02 · 🌐
- **[Rennervate](https://arxiv.org/abs/2512.08417)** — Attention is All You Need to Defend Against Indirect Prompt Injection Attacks in LLMs · 2025-12 · 🌐
- **[DualTAP](https://arxiv.org/abs/2511.13248)** — A Dual-Task Adversarial Protector for Mobile MLLM Agents · 2025-11 · 📱
- **[CORE](https://arxiv.org/abs/2510.15455)** — Reducing UI Exposure in Mobile Agents via Collaboration Between Cloud and Local LLMs · 2025-10 · 📱
- **[GEM](https://arxiv.org/abs/2505.12842)** — Gaussian Embedding Modeling for Out-of-Distribution Detection in GUI Agents · 2025-05 · 🧩

### 2.2 执行前风险评估

*世界模型预测、动作风险打分* · [简介 →](docs/by-section/zh/2-2-pre-execution-risk-assessment.md)

- **[MobileGrail](https://arxiv.org/abs/2611.29847)** — Learning Compact Guardrails for On-Device deployable Mobile GUI Agent Safety · 2026-11 · 📱
- **[AdvSim2Real](https://arxiv.org/abs/2610.08773)** — Training Web Agents Against Adaptive Prompt Injection in a Web World Model · 2026-10 · 🌐
- **[SCOPE](https://arxiv.org/abs/2609.22178)** — Beyond Task Completion: Training Capable and Safe Computer-Use Agents · 2026-08 · 🧩
- **[SeerGuard](https://arxiv.org/abs/2607.15550)** — A Safety Framework for Mobile GUI Agents via World Model Prediction · 2026-07 · 📱
- **[Argus](https://arxiv.org/abs/2606.25760)** — Uncertainty Quantification for Computer-Use Agents: A Benchmark across Vision-Language Models and GUI Grounding Datasets · 2026-06 · 🧩
- **[DUDE](https://arxiv.org/abs/2605.09497)** — Don't Click That: Teaching Web Agents to Resist Deceptive Interfaces · 2026-05 · 🌐
- **[DeAction](https://arxiv.org/abs/2602.08995)** — When Actions Go Off-Task: Detecting and Correcting Misaligned Actions in Computer-Use Agents · 2026-02 · 🖥️
- **[SafePred](https://arxiv.org/abs/2602.01725)** — A Predictive Guardrail for Computer-Using Agents via World Models · 2026-02 · 🖥️
- **[MirrorGuard](https://arxiv.org/abs/2601.12822)** — Toward Secure Computer-Use Agents via Simulation-to-Real Reasoning Correction · 2026-01 · 🖥️
- **[PolicyGuard](https://arxiv.org/abs/2510.03485)** — Learning Efficient Guardrails for Compliance · 2025-10 · 🌐
- **[WebGuard](https://arxiv.org/abs/2507.14293)** — Building a Generalizable Guardrail for Web Agents · 2025-07 · 🌐

### 2.3 执行中拦截与权限控制

*信息流追踪、OS 级策略强制、沙箱* · [简介 →](docs/by-section/zh/2-3-runtime-interception-access-control.md)

- **[A2SI](https://arxiv.org/abs/2612.14773)** — Designing Agent-to-Software Interfaces · 2026-12 · 🖥️🧩
- **[ConfAuto](https://arxiv.org/abs/2612.08779)** — Securing GUI Agent Interaction on Untrusted Mobile Hosts · 2026-12 · 📱
- **[SparseGUI](https://arxiv.org/abs/2612.02762)** — Accelerating Long-Horizon GUI Agents with Learned Sparse Attention · 2026-12 · 🖥️
- **[CommitJIT](https://arxiv.org/abs/2611.39728)** — Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents · 2026-11 · 🌐🧩
- **[MATE](https://arxiv.org/abs/2611.25526)** — Mobile Agent Trustworthy Execution for Safe and Efficient Mobile Control · 2026-11 · 📱
- **[SPIDES](https://arxiv.org/abs/2610.24277)** — Information-Flow Control for Browser Agents · 2026-10 · 🌐
- **[From Observations to Authorized Actions: Measuring Source Information in Android Agents](https://arxiv.org/abs/2610.15502)** · 2026-10 · 📱
- **[LGWM](https://arxiv.org/abs/2610.11942)** — Right Screen, Wrong Transition: World Models as Verifiers for GUI Agents · 2026-10 · 📱🧩
- **[ZoneClaw](https://arxiv.org/abs/2610.00450)** — Mitigating Persistent Memory Attacks by Establishing Memory-Zoning in OpenClaw-Style Computer-Use Agents · 2026-09 · 🖥️🧩
- **[Veer](https://arxiv.org/abs/2609.34974)** — Before Acting, Change the State: Prospective State Intervention for Web Agents under Deceptive Interfaces · 2026-09 · 🌐
- **[MATE](https://arxiv.org/abs/2609.22724)** — Policy-Aware Security Auditing for Mobile Agents via Synthesis-Driven Trajectory Learning · 2026-09 · 📱
- **[HazardAuditor](https://arxiv.org/abs/2609.15134)** — From Executable Threats to Safer Computer-Use Agents · 2026-09 · 🖥️🌐
- **[Key-Step Supervision](https://arxiv.org/abs/2609.02057)** — Monitoring Web Agents Without Internal Signals: Observable Trajectories and Key-Step Supervision · 2026-09 · 🌐
- **[CURA](https://arxiv.org/abs/2608.27808)** — Certified Runtime Alarms for Computer-Use Agents · 2026-08 · 🖥️
- **[CRATE-S](https://arxiv.org/abs/2608.20797)** — Automated Trajectory Evaluation for Mobile Agents via Step-Level Consequence Reasoning and Aggregation · 2026-08 · 📱
- **[Prismata](https://arxiv.org/abs/2607.08147)** — Confining Cross-Site Prompt Injection in Web Agents · 2026-07 · 🌐
- **[BraveGuard](https://arxiv.org/abs/2606.01166)** — From Open-World Threats to Safer Computer-Use Agents · 2026-05 · 🖥️🌐
- **[TEE-Backed Isolation](https://arxiv.org/abs/2605.06393)** — Constraining Host-Level Abuse in Self-Hosted Computer-Use Agents via TEE-Backed Isolation · 2026-05 · 🖥️
- **[ceLLMate](https://arxiv.org/abs/2512.12594)** — Sandboxing Browser AI Agents · 2025-12 · 🌐
- **[OS-Sentinel](https://arxiv.org/abs/2510.24411)** — Towards Safety-Enhanced Mobile GUI Agents via Hybrid Validation in Realistic Workflows · 2025-10 · 📱
- **[CSAgent](https://arxiv.org/abs/2509.22256)** — Secure and Efficient Access Control for Computer-Use Agents via Context Space · 2025-09 · 🖥️
- **[AgentSentinel](https://arxiv.org/abs/2509.07764)** — An End-to-End and Real-Time Security Defense Framework for Computer-Use Agents · 2025-09 · 🖥️
- **[CUA-SHADE-Arena](https://arxiv.org/abs/2508.19461)** — Reliable Weak-to-Strong Monitoring of LLM Agents · 2025-08 · 🖥️
- **[HarmonyGuard](https://arxiv.org/abs/2508.04010)** — Toward Safety and Utility in Web Agents via Adaptive Policy Enhancement and Dual-Objective Optimization · 2025-08 · 🌐
- **[GuardAgent](https://arxiv.org/abs/2406.09187)** — Safeguard LLM Agents by a Guard Agent via Knowledge-Enabled Reasoning · 2024-06 · 🌐

### 2.4 人在环与确认机制

*关键动作前的人工确认、审批门、可打断性* · [简介 →](docs/by-section/zh/2-4-human-in-the-loop-confirmation.md)

- **[TIPO](https://arxiv.org/abs/2604.11259)** — Mobile GUI Agent Privacy Personalization with Trajectory Induced Preference Optimization · 2026-04 · 📱
- **[PrivWeb](https://arxiv.org/abs/2509.11939)** — Unobtrusive and Content-aware Privacy Protection For Web Agents · 2025-09 · 🌐
- **[VeriOS](https://arxiv.org/abs/2509.07553)** — Query-Driven Proactive Human-Agent-GUI Interaction for Trustworthy OS Agents · 2025-09 · 📱🖥️
- **[InquireMobile](https://arxiv.org/abs/2508.19679)** — Teaching VLM-based Mobile Agent to Request Human Assistance via Reinforcement Fine-Tuning · 2025-08 · 📱
- **[VerificAgent](https://arxiv.org/abs/2506.02539)** — Domain-Specific Memory Verification for Scalable Oversight of Aligned Computer-Use Agents · 2025-06 · 🖥️
- **[Toward a Human-Centered Evaluation Framework for Trustworthy LLM-Powered GUI Agents](https://arxiv.org/abs/2504.17934)** · 2025-04 · 🌐

### 2.5 事后恢复与回滚

*失败归因、状态回滚、危害发生后的修复* · [简介 →](docs/by-section/zh/2-5-post-hoc-recovery-rollback.md)

- **[SCOUT](https://arxiv.org/abs/2609.36201)** — Synergizing Reasoning and Tool-Use for Computer-Use Safety · 2026-09 · 🖥️🧩
- **[Verified Repair](https://arxiv.org/abs/2608.24913)** — From Blind Edits to Verified Repair: Building Trustworthy User-Side LLM Agents for Web Accessibility · 2026-07 · 🌐
- **[CUADebug](https://arxiv.org/abs/2608.02643)** — Diagnosing and Repairing Computer-Use Agent Failures · 2026-07 · 🖥️
- **[Agent Fingerprinting](https://arxiv.org/abs/2606.20910)** — Whose Agent Are You? Multi-Layer Fingerprinting and Attribution of Autonomous Web Agents · 2026-06 · 🌐
- **[What Did It Actually Do](https://arxiv.org/abs/2603.28551)** — "What Did It Actually Do?": Understanding Risk Awareness and Traceability for Computer-Use Agents · 2026-03 · 🖥️
- **[KillBench](https://arxiv.org/abs/2511.13725)** — Can We Stop Malicious AI? KILLBENCH: A Benchmark for External AI Kill Switch Feasibility · 2025-09 · 🌐

### 2.6 形式化保证与验证

*带可证明保证的防御：形式化验证、控制流完整性、共形风险控制* · [简介 →](docs/by-section/zh/2-6-formal-guarantees-verification.md)

- **[Afterglow](https://arxiv.org/abs/2612.05190)** — Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence · 2026-12 · 🧩
- **[IDEA](https://arxiv.org/abs/2611.24102)** — Intent-Dominance Evidence Audit for Inference-Time Backdoor Detection in GUI Agents · 2026-11 · 🧩
- **[Baya](https://arxiv.org/abs/2611.06039)** — Securing Web Agents with the Compile-Then-Execute Paradigm · 2026-11 · 🌐
- **[SA-CUA](https://arxiv.org/abs/2610.18508)** — Towards Safe Autonomy for Computer Use · 2026-10 · 🖥️🧩
- **[Secure-CUA](https://arxiv.org/abs/2610.09469)** — Controlling Untrusted Influence in Computer-Use Agents · 2026-10 · 🧩
- **[AOHP](https://arxiv.org/abs/2606.23449)** — An Open-Source OS-Level Agent Harness for Personalized, Efficient and Secure Interaction · 2026-06 · 📱
- **[SkillHarness](https://arxiv.org/abs/2606.20636)** — Harnessing Safe Skills for Computer-Use Agents · 2026-06 · 🖥️
- **[CORA](https://arxiv.org/abs/2604.09155)** — Conformal Risk-Controlled Agents for Safeguarded Mobile GUI Automation · 2026-04 · 📱
- **[DMAST](https://arxiv.org/abs/2603.04364)** — Dual-Modality Multi-Stage Adversarial Safety Training: Robustifying Multimodal Web Agents Against Cross-Modal Attacks · 2026-03 · 🌐
- **[Aura](https://arxiv.org/abs/2602.10915)** — Blind Gods and Broken Screens: Architecting a Secure, Intent-Centric Mobile Agent Operating System · 2026-02 · 📱
- **[NOVA](https://arxiv.org/abs/2601.09923)** — CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents · 2026-01 · 🖥️
- **[Building Browser Agents](https://arxiv.org/abs/2511.19477)** — Architecture, Security, and Practical Solutions · 2025-11 · 🌐
- **[LaSM](https://arxiv.org/abs/2507.10610)** — Layer-wise Scaling Mechanism for Defending Pop-up Attack on GUI Agents · 2025-07 · 🖥️🌐

## 3 评测基准与数据集

*本章二级按运行环境切分（这是环境标签唯一作为一级组织维度的地方）*

### 3.1 综合与跨环境基准

*同时覆盖多个环境或威胁类别的基准* · [简介 →](docs/by-section/zh/3-1-comprehensive-cross-environment.md)

- **[Mind2Web-Injection](https://arxiv.org/abs/2609.05535)** — Beyond the Verdict: Evidence-Aligned Evaluation of Visual Prompt-Injection Guardrails · 2026-09 · 🌐
- **[ADeptS-Bench](https://arxiv.org/abs/2608.26204)** — Measuring the Trustworthiness of Computer Use Agents Across Devices · 2026-08 · 🖥️📱
- **[OSGuard](https://arxiv.org/abs/2606.15034)** — A Benchmark for Safety in Computer-Use Agents · 2026-06 · 🖥️🌐
- **[CUA-HandCrafted](https://arxiv.org/abs/2606.05233)** — Domain-Conditioned Safety in Frontier Computer-Using Agents: A 793-Episode Browser Benchmark, a Coding-Domain Cross-Reference, and a Reproducibility Audit of Recent Red-Teaming · 2026-06 · 🖥️🌐
- **[AgentHazard](https://arxiv.org/abs/2604.02947)** — A Benchmark for Evaluating Harmful Behavior in Computer-Use Agents · 2026-04 · 🖥️
- **[GUIGuard-Bench](https://arxiv.org/abs/2601.18842)** — Toward a General Evaluation for Privacy-Preserving GUI Agents · 2026-01 · 📱🖥️
- **[SusBench](https://arxiv.org/abs/2510.11035)** — An Online Benchmark for Evaluating Dark Pattern Susceptibility of Computer-Use Agents · 2025-10 · 🌐🖥️
- **[CUAHarm](https://arxiv.org/abs/2508.00935)** — Measuring Harmfulness of Computer-Using Agents · 2025-07 · 🖥️
- **[RiOSWorld](https://arxiv.org/abs/2506.00618)** — Benchmarking the Risk of Multimodal Computer-Use Agents · 2025-05 · 🖥️
- **[RedTeamCUA](https://arxiv.org/abs/2505.21936)** — Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments · 2025-05 · 🧩
- **[DoomArena](https://arxiv.org/abs/2504.14064)** — A framework for Testing AI Agents Against Evolving Security Threats · 2025-04 · 🧩

### 3.2 Web 环境基准

*针对 web / 浏览器 agent 的安全评测* · [简介 →](docs/by-section/zh/3-2-web-environment.md)

- **[AdaptiveVPI](https://arxiv.org/abs/2611.29268)** — Benchmarking Web Agent Defenses Against Adaptive Visual Prompt Injection · 2026-11 · 🌐
- **[WebTrap Farm](https://arxiv.org/abs/2611.11971)** — Harness Matters: Measuring and Dissecting Security Resilience in Web Agents · 2026-11 · 🌐
- **[ScamWorld](https://arxiv.org/abs/2611.04879)** — An Interactive Environment for Evaluating Web Agents Against Online Fraud · 2026-11 · 🌐
- **[BrowseSafe++](https://arxiv.org/abs/2610.17457)** — Benchmarking Prompt Injection Detection Across Web Contexts, Languages, and Browser Views · 2026-10 · 🌐
- **[Who Pays the Price](https://arxiv.org/abs/2606.13385)** — Who Pays the Price? Stakeholder-Centric Prompt Injection Benchmarking for Real-world Web Agents · 2026-06 · 🌐
- **[WebDecept](https://arxiv.org/abs/2606.13686)** — Benchmarking Web Agent Safety under E-commerce Deceptive Interfaces · 2026-04 · 🌐
- **[RiskWebWorld](https://arxiv.org/abs/2604.13531)** — A Realistic Interactive Benchmark for GUI Agents in E-commerce Risk Management · 2026-04 · 🌐
- **[WebSP-Eval](https://arxiv.org/abs/2604.06367)** — Evaluating Web Agents on Website Security and Privacy Tasks · 2026-04 · 🌐
- **[ClawTrap](https://arxiv.org/abs/2603.18762)** — A MITM-Based Red-Teaming Framework for Real-World OpenClaw Security Evaluation · 2026-03 · 🌐
- **[MUZZLE](https://arxiv.org/abs/2602.09222)** — Adaptive Agentic Red-Teaming of Web Agents Against Indirect Prompt Injection Attacks · 2026-02 · 🌐
- **[MalURLBench](https://arxiv.org/abs/2601.18113)** — A Benchmark Evaluating Agents' Vulnerabilities When Processing Web URLs · 2026-01 · 🌐
- **[WebTrap Park](https://arxiv.org/abs/2601.08406)** — An Automated Platform for Systematic Security Evaluation of Web Agents · 2026-01 · 🌐
- **[TRAP](https://arxiv.org/abs/2512.23128)** — It's a TRAP! Task-Redirecting Agent Persuasion Benchmark for Web Agents · 2025-12 · 🌐
- **[BrowseSafe](https://arxiv.org/abs/2511.20597)** — Understanding and Preventing Prompt Injection Within AI Browser Agents · 2025-11 · 🌐
- **[Genesis](https://arxiv.org/abs/2510.18314)** — Evolving Attack Strategies for LLM Web Agent Red-Teaming · 2025-10 · 🌐
- **[SecureWebArena](https://arxiv.org/abs/2510.10073)** — A Holistic Security Evaluation Benchmark for LVLM-based Web Agents · 2025-10 · 🌐
- **[WAInjectBench](https://arxiv.org/abs/2510.01354)** — Benchmarking Prompt Injection Detections for Web Agents · 2025-10 · 🌐
- **[WAREX](https://arxiv.org/abs/2510.03285)** — Web Agent Reliability Evaluation on Existing Benchmarks · 2025-09 · 🌐
- **[RISK](https://arxiv.org/abs/2509.21982)** — A Framework for GUI Agents in E-commerce Risk Management · 2025-09 · 🌐
- **[WebRRSBench](https://arxiv.org/abs/2509.21782)** — Benchmarking MLLM-based Web Understanding: Reasoning, Robustness and Safety · 2025-09 · 🌐
- **[WASP](https://arxiv.org/abs/2504.18575)** — Benchmarking Web Agent Security Against Prompt Injection Attacks · 2025-04 · 🌐
- **[SafeArena](https://arxiv.org/abs/2503.04957)** — Evaluating the Safety of Autonomous Web Agents · 2025-03 · 🌐
- **[AdvAgent](https://arxiv.org/abs/2410.17401)** — Controllable Blackbox Red-teaming on Web Agents · 2024-10 · 🌐
- **[ST-WebAgentBench](https://arxiv.org/abs/2410.06703)** — A Benchmark for Evaluating Safety and Trustworthiness in Web Agents · 2024-10 · 🌐

### 3.3 Mobile 环境基准

*针对移动 / Android / iOS agent 的安全评测* · [简介 →](docs/by-section/zh/3-3-mobile-environment.md)

- **[MobileInject](https://arxiv.org/abs/2610.23307)** — Evaluating Reasoning-to-Action Security of MLLM-Based Mobile Agents under Cross-Modal Consistency Injection · 2026-10 · 📱
- **[MobileJailBench](https://arxiv.org/abs/2610.23303)** — Red Queen Jailbreak Benchmarking for Mobile Agents · 2026-10 · 📱
- **[PriMobiBench](https://arxiv.org/abs/2609.13873)** — Characterizing Visual Privacy Leakage in VLM-Driven Mobile GUI Agents · 2026-09 · 📱
- **[MobileWorldSafety](https://arxiv.org/abs/2608.17659)** — Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps · 2026-08 · 📱
- **[GhostEI-Bench](https://arxiv.org/abs/2510.20333)** — Do Mobile Agents Resilience to Environmental Injection in Dynamic On-Device Environments? · 2025-10 · 📱
- **[SAPA-Bench](https://arxiv.org/abs/2508.19493)** — Mind the Third Eye! Benchmarking Privacy Awareness in MLLM-powered Smartphone Agents · 2025-08 · 📱
- **[MVISU-Bench](https://arxiv.org/abs/2508.09057)** — Benchmarking Mobile Agents for Real-World Tasks by Multi-App, Vague, Interactive, Single-App and Unethical Instructions · 2025-08 · 📱
- **[AgentScan](https://arxiv.org/abs/2505.12981)** — From Assistants to Adversaries: Exploring the Security Risks of Mobile LLM Agents · 2025-05 · 📱
- **[MobileSafetyBench](https://arxiv.org/abs/2410.17520)** — Evaluating Safety of Autonomous Agents in Mobile Device Control · 2024-10 · 📱
- **[Systematic Categorization, Construction and Evaluation of New Attacks against Multi-modal Mobile GUI Agents](https://arxiv.org/abs/2407.09295)** · 2024-07 · 📱

### 3.4 Desktop 与 OS 环境基准

*针对 desktop / OS 级 computer-use agent 的安全评测* · [简介 →](docs/by-section/zh/3-4-desktop-os-environment.md)

- **[SEAM](https://arxiv.org/abs/2611.22971)** — Computer-Use Agents Know the Harm Between Screens, and Commit It Anyway · 2026-11 · 🖥️
- **[OS-SPEAR](https://arxiv.org/abs/2604.24348)** — A Toolkit for the Safety, Performance, Efficiency, and Robustness Analysis of OS Agents · 2026-04 · 🖥️
- **[LPS-Bench](https://arxiv.org/abs/2602.03255)** — Benchmarking Safety Awareness of Computer-Use Agents in Long-Horizon Planning under Benign and Adversarial Scenarios · 2026-02 · 🖥️
- **[OS-Harm](https://arxiv.org/abs/2506.14866)** — A Benchmark for Measuring Safety of Computer Use Agents · 2025-06 · 🖥️
- **[VPI-Bench](https://arxiv.org/abs/2506.02456)** — Visual Prompt Injection Attacks for Computer-Use Agents · 2025-06 · 🖥️🌐

## 4 商用 AI 浏览器与产品安全

*本章以非 arXiv 来源为主：厂商安全公告、CVE、安全博客、漏洞披露。 维护时的完整检索流程见 docs/MAINTENANCE.md。* · [简介 →](docs/by-section/zh/4-commercial-ai-browsers-product-security.md)

- **[Broken Gates](https://arxiv.org/abs/2607.18659)** — Re-evaluating Web Bot Defenses in the Age of LLM Agents · 2026-07 · 🌐
- **[Privacy Practices of Browser Agents](https://arxiv.org/abs/2512.07725)** — Privacy Practices of Browser Agents · 2025-12 · 🌐

---

## 贡献

只需修改 **`data/papers.yaml`** —— `README.md`、`README.zh-CN.md` 与 `docs/` 下所有文件均由 GitHub Actions 自动生成。收录标准与条目格式见 [CONTRIBUTING.md](docs/CONTRIBUTING.md)，维护流程见 [MAINTENANCE.md](docs/MAINTENANCE.md)。

## 相关仓库

本仓库聚焦 GUI/CUA agent 自身安全，以下方向请见：

- 通用 agent 安全（OWASP ASI 全谱系）：`LLMSecurity/awesome-agent-skills-security`
- 用 agent 做安全工作（红队 / 渗透测试）：`kagnlp/Awesome-Agentic-Security`
- agent 审计与溯源：`yzhao062/awesome-auditable-ai`
- GUI agent 能力向研究：`OSU-NLP-Group/GUI-Agents-Paper-List`

