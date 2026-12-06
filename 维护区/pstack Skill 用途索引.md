# pstack Skill 用途索引

[返回参考项目 Skill 检索入口](<C:/Mine/Project/LittleProjects/Light_Agent_Studio/维护区/参考项目 Skill 检索入口.md>)

整理日期：2026-12-06。来源为本机 [pstack_translated](C:/Mine/Project/Learn/pstack_translated) 译本快照；本页不声称覆盖在线最新版本，也不验证这些平台或模型在当前环境可用。

本页用于先按用途筛选，再打开原文挑选提示词段落。已递归枚举并通读 **60 个 SKILL.md**（36 个工作流/工具技能、24 个 principle-* 原则技能），另通读 **22 个 poteto-mode playbook**。名称实际拼写是 **poteto**。表中“核心用途”和“绑定或限制”描述原项目，“可借鉴的提示词主题”是阅读导航，不表示 V2 已采用。

## 先按需要找

| 当前需要 | 优先翻阅 |
|---|---|
| 澄清目标、改善提示词 | in-your-own-words、sharpen、reframe |
| 理解代码、动机、历史 | how、why、teach、recall；接续具体工作看 session-pickup |
| 设计和比较方案 | architect、arena；一次性实验看 prototype |
| 拆分并行任务 | swarm、figure-it-out；状态隔离看 separate-before-serializing-shared-state |
| 审查、证明、持续验证 | blast-radius、interrogate、tdd、四个 verification-skill、statechart |
| 调试或性能 | bug-fix、perf-issue、runtime-forensics、trace-forensics、hillclimb |
| 代码与提示词减量 | correct、no-comments、no-prose、laziness-protocol、subtract-before-you-add |
| 进度、复盘和交接 | ketchup、show-me-your-work、reflect、pause-safely |
| Git 与发布编排 | opening-a-pr、babysit、shipping、autopilot-*；先查看原项目权限和平台绑定 |

## 与 V2 的采用边界

当前 V2 的基线是用户显式组合 `manual-mode` 与 `design` / `implement`，窗口由用户手动管理。这份索引只提供可选择的参考材料，不把 pstack 的总模式、自动派工、模型分配、循环唤醒、Git 操作或发布权限带入 V2。

设计、验证、证据表达和可审查交接可按具体问题选择性吸纳。原文中的“不等待用户”、强制子 Agent、多供应商评判、非草稿 PR、自动合并等都需要单独适配；引用一条原则不等于接受整个执行模式。源码文件、工具名称、版本号和默认模型在本页均按本地正文记录，不作为当前可用性的推荐。

## 技能目录

### 入口、配置与模式（3）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [poteto-help](C:/Mine/Project/Learn/pstack_translated/poteto-help/SKILL.md) | 按用户情境分流到技能、playbook 或原则，并给出可发送的提示词；纯用法咨询不直接启动工作。 | 技能选择；提示组织；工具边界 | 面向 Cursor 生态，正文也说明 Claude Code 适配；帮助中的概述以目标文件为准。 |
| [setup-pstack](C:/Mine/Project/Learn/pstack_translated/setup-pstack/SKILL.md) | 检测可用模型，询问预算并确认角色映射，写入始终生效的模型规则；可选提供项目验证技能。 | 角色与模型解耦；预算映射；配置校验 | 写 ~/.cursor/rules/pstack-models.mdc，配置适用于新聊天；需真实可用模型与用户确认，不能照抄默认型号。 |
| [poteto-mode](C:/Mine/Project/Learn/pstack_translated/poteto-mode/SKILL.md) | 按任务加载 playbook 并组织目标复述、设计、委派、验证和交付；按需读取原则并说明它改变了什么选择。 | 任务路由；完成条件；职责与证据 | 强绑定 Cursor Task、poteto-agent、角色模型、/loop 和 cursor-team-kit；原文主动推进可逆工作，另有不可逆操作暂停规则。 |

### 理解目标、代码与历史（8）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [in-your-own-words](C:/Mine/Project/Learn/pstack_translated/in-your-own-words/SKILL.md) | 用自己的话复述用户目标与其试图解决的问题，尽早暴露理解偏差。 | 目标复述；问题与方案分离 | — |
| [sharpen](C:/Mine/Project/Learn/pstack_translated/sharpen/SKILL.md) | 从专家方法、原始材料、工具及外部证据四方面加深提示词，再重写请求而不扩大范围。 | 提示词增强；实验可判定选择；证据要求 | 产出是重写的提示词；实验不能决定的产品与偏好选择留给用户。 |
| [reframe](C:/Mine/Project/Learn/pstack_translated/reframe/SKILL.md) | 结合用户文件和描述教授专业术语，比较可能的问题类型与相邻领域，再用术语重写描述。 | 概念命名；跨领域类比；检索词 | 要求逐一打开引用链接核实；8–12 个术语不是凑数配额。 |
| [how](C:/Mine/Project/Learn/pstack_translated/how/SKILL.md) | 以只读探索解释子系统架构、职责和运行流程，帮助熟悉代码并判断代码应放在哪里。 | 机制说明；架构地图；职责分层 | 原文调用一个 readonly generalPurpose Task 子 Agent，主要展示其结果。 |
| [why](C:/Mine/Project/Learn/pstack_translated/why/SKILL.md) | 依据引入和修改目标的提交、PR 讨论及其他记录解释设计理由、回归和阈值来源。 | 设计依据；历史证据；事实与推断区分 | 必须引用记录；记录无法回答的部分明确留白。 |
| [teach](C:/Mine/Project/Learn/pstack_translated/teach/SKILL.md) | 组合 how 与 why 的调查结果，按对方动机和知识解释是什么、如何工作、为何这样设计。 | 分层讲解；少量核心认识；逐步图示 | 原文实际调用相关技能，保留 why 的确定性；默认口语化英语，交互时按用户节奏停顿。 |
| [bro](C:/Mine/Project/Learn/pstack_translated/bro/SKILL.md) | 把上一条回复改写为更简洁、连贯、通俗的语言。 | 去术语；压缩解释；口语重述 | 仅重述上一条回复。 |
| [recall](C:/Mine/Project/Learn/pstack_translated/recall/SKILL.md) | 重建近期多次聊天和相关共享记录的工作上下文，并与实时 Git、PR、工单状态核对后给出下一步。 | 上下文恢复；状态标签；失败历史 | 默认当前工作区过去 7 天；Cursor transcripts、MCP、git/gh 与子 Agent 绑定；完整现状已提供时跳过挖掘。 |

### 设计与并行工作（4）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [architect](C:/Mine/Project/Learn/pstack_translated/architect/SKILL.md) | 写代码前追踪受影响系统，勾勒两种类型、函数签名和模块结构，选择状态与职责归属清楚的方案。 | 数据结构先行；边界设计；备选结构 | 大型或有争议的设计转 arena；重复变通时重新设计。 |
| [arena](C:/Mine/Project/Learn/pstack_translated/arena/SKILL.md) | 让多个候选者独立完成同一任务，按预定标准评分，选基础方案并吸收其他方案优点，最后验证综合产物。 | 相同任务多方案；评分准则；融合理由 | 独立 worktree/输出位置、Cursor Task、角色模型及不同供应商评判者；不是简单多数投票。 |
| [swarm](C:/Mine/Project/Learn/pstack_translated/swarm/SKILL.md) | 按分片、竞赛或混合方式并行工作，要求统一证据与终态报告，再汇总覆盖、问题和缺口。 | 分片约定；竞争选择规则；汇总责任 | 默认 Cursor 云 generalPurpose Agent；访问本机资源才用 local。验证与测量要求精确 SHA 和方法。 |
| [figure-it-out](C:/Mine/Project/Learn/pstack_translated/figure-it-out/SKILL.md) | 没有合适 playbook 时先设计可审计流程，再按假设、最小改动、测量、保留或撤销的循环执行。 | 自定义工作流；严谨程度；可验证单元 | 串联 poteto 原则、architect/arena、show-me-your-work；长运行先展示规模与取舍，可逆工作继续。 |

### 审查、测试与验证方法（9）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [blast-radius](C:/Mine/Project/Learn/pstack_translated/blast-radius/SKILL.md) | 寻找差异之外的下游破坏，先抓住安全性依赖的一两个关键事实，再追踪源码并运行真实代码证明。 | 影响范围；关键安全事实；证据层级 | 报告风险及排除项；大范围可用 arena，多模型结论仍需运行证明。 |
| [interrogate](C:/Mine/Project/Learn/pstack_translated/interrogate/SKILL.md) | 让多个质询者尝试使变更或设计失败，只保留自己重跑后证实违反目标的发现。 | 反例驱动审查；可执行发现；去重与舍弃 | 沿用 arena 派发、独立 worktree 和 reviewer 模型；只报告，不直接修复；无运行证据不收录。 |
| [tdd](C:/Mine/Project/Learn/pstack_translated/tdd/SKILL.md) | 对有清晰、廉价测试入口的缺陷先写最小失败检查，再修复并证明由失败转为通过。 | 回归路径；先红后绿；测试成本判断 | 不强制搭建昂贵测试框架；测试不切实际时用最接近的可执行验证并说明缺口。 |
| [benchmark-checklist](C:/Mine/Project/Learn/pstack_translated/benchmark-checklist/SKILL.md) | 报告或采用性能数字前核查瓶颈、生产调优、理论上限、错误率、复现、端到端价值与真实工作量。 | 性能证据；公平对照；噪声与限制因素 | 普通比较要求交替多次运行；快速估算可简化，但仍查错误和工作是否发生。命令示例偏 Unix。 |
| [create-verification-skill](C:/Mine/Project/Learn/pstack_translated/create-verification-skill/SKILL.md) | 从仓库生成可启动、诊断、驱动真实应用、取证和清理的项目技能，并建立用户功能地图。 | 真实入口验证；Launch/Doctor/Drive/Evidence/Cleanup；功能地图 | 默认生成 `.cursor/skills/verify-<app>/`；须完整试跑一个功能，清理后保留证据，不能把替代环境当目标已验证。 |
| [maintain-verification-skill](C:/Mine/Project/Learn/pstack_translated/maintain-verification-skill/SKILL.md) | 将已有验证技能和功能地图与源码、实际应用逐功能对齐，区分文档偏差、工具缺口和产品回归。 | 验证维护；覆盖追踪；异常后健康检查 | 只改验证技能目录；源码可并行调查，协调者统一操作应用。changed 才交付 PR，clean/blocked 不建 PR。 |
| [create-formal-verification-skill](C:/Mine/Project/Learn/pstack_translated/create-formal-verification-skill/SKILL.md) | 选择测试难覆盖且失效代价高的性质，用合适模型检查器或验证器证明，并生成可重跑的项目技能。 | 性质选择；代码映射；反例；验证边界 | 时序问题默认考虑 TLA+；工具由问题决定。须用错误变体证明检查会失败，未经要求不改产品代码。 |
| [maintain-formal-verification-skill](C:/Mine/Project/Learn/pstack_translated/maintain-formal-verification-skill/SKILL.md) | 从同步提交追踪受覆盖代码变化，更新验证并区分模型过时与真实代码缺陷，验证后维护同步记录。 | 验证漂移；承诺变更证据；in sync/updated/bug/blocked | 只改验证内容，不能削弱性质求通过；blocked 不前移同步提交；验证更新与产品修复独立提交。 |
| [statechart](C:/Mine/Project/Learn/pstack_translated/statechart/SKILL.md) | 运行 TLA+ 检查或 Lean 4 证明审计，生成可读 Mermaid 图和最短缺陷或未证明路径。 | 状态迁移；形式化结果解释；信任边界 | 附专用脚本，TLA+ 首次安装需网络与 Java/TLC；Lean 固定 v4.34.1。支持说明中的 Windows Node 路径，图不能替代真实代码复现。 |

### 代码、文字与技能治理（8）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [typescript-best-practices](C:/Mine/Project/Learn/pstack_translated/typescript-best-practices/SKILL.md) | 用联合类型、品牌类型、schema、穷尽检查及边界解析表达约束，并规范真实测试与结构化遥测。 | TypeScript 建模；最简单完整类型；减少断言 | 针对 .ts/.tsx；优先仓库已有 schema，示例不是给其他语言直接照搬的语法。 |
| [technical-writing](C:/Mine/Project/Learn/pstack_translated/technical-writing/SKILL.md) | 按教程、操作指南、参考或解释选择文档结构，用明确主体、真实符号和低歧义句子写技术内容。 | 文档模式；读者负担；PR 简报 | 部分规则针对英语，UI 文案遵循产品指南；PR/提交不套 Diátaxis，但适用其余写作要求。 |
| [unslop](C:/Mine/Project/Learn/pstack_translated/unslop/SKILL.md) | 逐项清除泛泛归因、填充、夸张、空结尾和机械句式，保留原意与目标语气。 | 文字精简；具体机制；术语一致 | 含英语词汇与标点偏好，迁移时宜按实际语言和文风挑选。 |
| [no-comments](C:/Mine/Project/Learn/pstack_translated/no-comments/SKILL.md) | 调用独立 Comment Sicko 审查注释，处理接受的问题，并将有用约束落实为类型、运行时、测试或 lint。 | 注释根因；可执行约束；范围控制 | 绑定 comment-sicko Task；默认当前差异。约束编码需交互批准或事先授权，删除策略较激进，须阅读全文。 |
| [no-prose](C:/Mine/Project/Learn/pstack_translated/no-prose/SKILL.md) | 逐条审计 Agent 指令，先把可机械执行规则编码，再按需盲测剩余文字并依据预注册门槛删减。 | 指令减量；结构替代；消融评估 | 会编辑和删除文档、规则或技能；多条件隔离运行、对话审计和异供应商盲评成本较高。 |
| [correct](C:/Mine/Project/Learn/pstack_translated/correct/SKILL.md) | 从反复发生的真实历史错误中找类别，优先用架构、类型、lint、测试消除，再维护规则与执行机制的对应表。 | 重复错误治理；结构性防错；历史反例 | 同类至少出现两次；每类一提交，新检查必须让真实历史错误失败；不只是新增说明文字。 |
| [automate-me](C:/Mine/Project/Learn/pstack_translated/automate-me/SKILL.md) | 挖掘范围内近期对话并访谈用户，把稳定工作偏好整理或更新为个人 -mode 技能。 | 个人工作模式；偏好证据；引用而非复制 | Cursor transcripts、AskQuestion、create-skill 绑定；交付含 worktree、提交和 PR，需用户反馈；不适合单项流程技能。 |
| [reflect](C:/Mine/Project/Learn/pstack_translated/reflect/SKILL.md) | 从本次完整对话提炼长期经验，映射到用过技能的具体修改，区分接受、拒绝和应编码的待办。 | 会话复盘；触发修正；长期经验筛选 | 编辑前等待批准；不改 plugins/cache，复制至项目或用户技能目录后改副本；不建 PR、不推送。 |

### 进度与决策记录（3）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [ketchup](C:/Mine/Project/Learn/pstack_translated/ketchup/SKILL.md) | 只读核对用户上一条消息后的本聊天变化，以短文和已有视觉材料汇总，并完整列出待用户决定事项。 | 状态回顾；可直接决策的行动项；未知明确化 | 不改代码、不启动应用；可自行完成的工作不转嫁给用户。范围不同于 recall。 |
| [ketchup-video](C:/Mine/Project/Learn/pstack_translated/ketchup-video/SKILL.md) | 沿用 ketchup，把进展改成最多十张、带烧录字幕的无声幻灯片视频，并保留文字决策项。 | 进展故事板；一页一事；字幕可读性 | 只用已有真实材料；仅允许在仓库外制作视频，需逐页检查画面及实测停留时间。 |
| [show-me-your-work](C:/Mine/Project/Learn/pstack_translated/show-me-your-work/SKILL.md) | 为长任务维护只追加的 TSV 决策轨迹，记录选择、理由、证据和结果，并对照本轮对话审计。 | 过程可审计；证据指针；交接记录 | 默认本地 `decisions.tsv` 或 `.audit/<task-slug>.tsv`；需要另一供应商审查及 Attention 输出，依赖 transcripts 和日志脚本。 |

### 特定平台集成（1）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [make-bot-ui](C:/Mine/Project/Learn/pstack_translated/make-bot-ui/SKILL.md) | 构建本地按钮页面，由服务端向 webhook routine 发送 JSON 唤醒 Grok Bot，并通过 Tailscale 提供访问。 | UI 到 Agent 的事件协议；密钥分离；无害探测 | 绑定 update_state、SendToUser secret-request、Cursor webhook 与 Tailscale；含用户确认/登录与服务部署步骤，密钥不得进聊天或前端。 |

### 原则：目标、设计与简化（10）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [principle-laziness-protocol](C:/Mine/Project/Learn/pstack_translated/principle-laziness-protocol/SKILL.md) | 集中决策到权威来源，用能解决问题的最小改动，优先删除冗余而非增加样板。 | 最小差异；单一决策来源 | — |
| [principle-foundational-thinking](C:/Mine/Project/Learn/pstack_translated/principle-foundational-thinking/SKILL.md) | 写逻辑前确定核心类型与访问路径，先删除死代码、搭基础，并在共享状态前检查并发隔离。 | 数据结构先行；基础阶段；共享状态检查 | — |
| [principle-redesign-from-first-principles](C:/Mine/Project/Learn/pstack_translated/principle-redesign-from-first-principles/SKILL.md) | 把新需求视为原始假设重审整体设计，将变化传播到类型、文档、示例和所有引用，再分步交付。 | 需求整合；整体设计；引用传播 | — |
| [principle-attack-the-premise](C:/Mine/Project/Learn/pstack_translated/principle-attack-the-premise/SKILL.md) | 多次修复在同一关卡失败时，先写下共同前提，用能区分真假的观察直接验证，再继续修复。 | 停下猜测；前提实验；失败分布 | 触发为两个或更多共享前提的失败方案。 |
| [principle-subtract-before-you-add](C:/Mine/Project/Learn/pstack_translated/principle-subtract-before-you-add/SKILL.md) | 先删除无用代码、重复校验和空引用，再构建或打磨；按已观察用途设计并精简提示词。 | 先减后加；避免推测性抽象；提示减量 | — |
| [principle-minimize-reader-load](C:/Mine/Project/Learn/pstack_translated/principle-minimize-reader-load/SKILL.md) | 同时减少追踪层数与隐藏状态，内联纯转发层、缩小可变状态范围，并在边界定义不变量。 | 阅读成本；状态作用域；可追踪性 | 用新读者能否快速说清值的来源与修改者检验。 |
| [principle-outcome-oriented-execution](C:/Mine/Project/Learn/pstack_translated/principle-outcome-oriented-execution/SKILL.md) | 在计划性迁移中围绕可验证的目标架构收敛，避免为每个中间状态保留长期兼容负担。 | 迁移完成态；阶段边界；临时状态 | 仅适用明确、有界、可逆的阶段性故障；须声明范围、保留有效检查并在结束做完整验证。 |
| [principle-experience-first](C:/Mine/Project/Learn/pstack_translated/principle-experience-first/SKILL.md) | 让功能范围、交互细节和基础设计服务主要使用流程，优先更少且完整的功能，并用原型定案。 | 用户体验；核心流程；功能取舍 | 用户也包括 API 调用者与后续维护者。 |
| [principle-exhaust-the-design-space](C:/Mine/Project/Learn/pstack_translated/principle-exhaust-the-design-space/SKILL.md) | 没有先例的新交互或架构决定，先比较两到三个原型再选择。 | 多原型；实际感受；候选比较 | 也适用于必须体验才能判断的设计。 |
| [principle-build-the-lever](C:/Mine/Project/Learn/pstack_translated/principle-build-the-lever/SKILL.md) | 非简单工作先手动验证一个单元，再做最小、可重跑且幂等的脚本或工具完成和证明工作。 | 工具化改动；确定性检查；可重跑证据 | 不是仅在重复任务时才用；应用后应有真实工具文件，不能只有口头声明。 |

### 原则：领域、边界与状态（6）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [principle-model-the-domain](C:/Mine/Project/Learn/pstack_translated/principle-model-the-domain/SKILL.md) | 用状态机、类型模型、表、注册表或 reducer 表达领域，减少分散条件和非法状态。 | 领域结构；状态建模；分支收敛 | 结构清楚且局部时保留朴素代码，不强加间接层。 |
| [principle-boundary-discipline](C:/Mine/Project/Learn/pstack_translated/principle-boundary-discipline/SKILL.md) | 只在系统边界解析数据、收窄类型和处理错误，内部信任类型，业务逻辑放入纯函数。 | 边界校验；纯业务逻辑；薄适配层 | — |
| [principle-type-system-discipline](C:/Mine/Project/Learn/pstack_translated/principle-type-system-discipline/SKILL.md) | 让编译器拒绝非法状态、语义混用和遗漏变体；基本类型加品牌，外部数据先解析，类型从权威 schema 派生。 | 非法状态不可表示；类型契约；schema 单源 | 通用原则，TypeScript 语法另见对应技能。 |
| [principle-make-operations-idempotent](C:/Mine/Project/Learn/pstack_translated/principle-make-operations-idempotent/SKILL.md) | 按当前与目标状态的差异执行，使重试和任意中断后都能收敛，并可靠识别过期残留。 | 幂等操作；恢复协调；原子写入 | 检查重复执行和每个可能中断点；不能只依赖一次运行顺利结束。 |
| [principle-migrate-callers-then-delete-legacy-apis](C:/Mine/Project/Learn/pstack_translated/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | 引入新内部 API 时同轮迁移调用方、更新契约测试并删除旧接口。 | API 收敛；调用方迁移；删除兼容层 | 仅限无外部兼容用户、可协调破坏性变更的内部重构。 |
| [principle-separate-before-serializing-shared-state](C:/Mine/Project/Learn/pstack_translated/principle-separate-before-serializing-shared-state/SKILL.md) | 并行写入前先拆成独立文件、键、分支或状态，再在读取时合并；确须共享单点时才加结构性串行机制。 | 并行隔离；单写入者；共享状态最小化 | 写同一 JSON 的不同字段仍是共享修改；文字约定不能替代并发机制。 |

### 原则：验证、调试与度量（5）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [principle-prove-it-works](C:/Mine/Project/Learn/pstack_translated/principle-prove-it-works/SKILL.md) | 完成前直接运行或检查真实产物，并把证据存到可查看位置；可脚本化时优先确定性检查。 | 完成证据；直接观察；真实产物 | 编译成功、自述、缓存或修改时间不足以证明行为。 |
| [principle-fix-root-causes](C:/Mine/Project/Learn/pstack_translated/principle-fix-root-causes/SKILL.md) | 先复现并追到系统第一次错误决策处，区分合法状态与本不该存在的状态，再修复同类问题。 | 根因追踪；合法状态判断；低成本观测 | 防护、重试或吞错只有处理合法状态时才可能是修复。 |
| [principle-sequence-verifiable-units](C:/Mine/Project/Learn/pstack_translated/principle-sequence-verifiable-units/SKILL.md) | 把批量改动拆成从良好状态出发、改一项、验证后再继续的小单元，并按能证明结果的顺序提交。 | 验证闭环；提交顺序；小单元 | 原文要求当前单元通过后才进下一单元。 |
| [principle-test-behavior-not-implementation](C:/Mine/Project/Learn/pstack_translated/principle-test-behavior-not-implementation/SKILL.md) | 从需求推导期望值，经公开接口验证可观察结果；测试应抓住行为破坏并承受内部重构。 | 行为契约；反事实测试质量；外部副作用 | 避免私有调用顺序和自算期望值；错误类型可测，错误措辞通常不测。 |
| [principle-explain-the-number](C:/Mine/Project/Learn/pstack_translated/principle-explain-the-number/SKILL.md) | 测量前明确决定与噪声下限，用运行 profile 或计数器解释瓶颈，并排除测错对象和空工作。 | 指标含义；瓶颈证据；重复波动 | 性能配 benchmark-checklist；评估还需检查任务完成、跨试验稳定性和场景价值。 |

### 原则：委派与规则维护（3）

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [principle-guard-the-context-window](C:/Mine/Project/Learn/pstack_translated/principle-guard-the-context-window/SKILL.md) | 把大输出与批量调查交给子 Agent，主会话保留摘要，同时限制每阶段文件量、范围与轮次。 | 上下文预算；摘要交接；批量调查 | 原则本身依赖可用子 Agent；V2 是否开新窗口仍由用户手动决定。 |
| [principle-never-block-on-the-human](C:/Mine/Project/Learn/pstack_translated/principle-never-block-on-the-human/SKILL.md) | 对可撤销工作自行决定、执行并展示理由，减少异步监督中的无谓等待。 | 可逆工作自主推进；执行与产品决策分界 | 原文仍要求不可逆操作确认，产品方向由用户决定；不能直接当成 V2 自动调度授权。 |
| [principle-encode-lessons-in-structure](C:/Mine/Project/Learn/pstack_translated/principle-encode-lessons-in-structure/SKILL.md) | 重复纠正优先转成 lint、元数据、运行时检查或脚本；无法编码的判断才加强说明和失败例子。 | 经验结构化；规则执行机制；减少重复提示 | 结构性问题只用结构性修复，避免同时堆叠重复文字。 |

## poteto-mode Playbook 附表（22）

这些是 `poteto-mode/playbooks/*.md` 中的流程附件，**不是 22 个独立 skill，也没有各自独立斜杠命令**。通常由 poteto-mode 按任务路由。表内借鉴主题可用作 V2 阶段提示的查找入口，不代表自动串联这些流程。

| 名称与原文 | 核心用途 | 可借鉴的提示词主题 | 原项目绑定或限制 |
|---|---|---|---|
| [authoring-a-skill](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/authoring-a-skill.md) | 编写或修改技能，核验 frontmatter、文件引用和跨技能链接，再按内容性质决定测试。 | 技能最小表达；引用复用 | 调用 Cursor create-skill，结束走 Opening a PR。 |
| [autonomous-run](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/autonomous-run.md) | 定义可检查的完成条件，循环做最小实验、验证、提交或撤销，满足条件才停止。 | 长期任务完成判据；检查点；停滞换方法 | Cursor /loop 与事件监听子 Agent；可逆步骤不用 AskQuestion，支线单独 PR。 |
| [autopilot-full](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/autopilot-full.md) | 每个 PR 交给云 Agent 从实现推进至合并，独立 swarm 验证实际落地代码，根协调者复核关卡。 | 队列负责人；验证与实现分离；恢复审计 | 授权仅含队列内事项；云 Agent、gh/Origin、rebase/force-with-lease、合并和经同意的 /loop 审计，自动化程度高。 |
| [autopilot-stack](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/autopilot-stack.md) | 沿用 full 流程推进到每个当前 head 已验证且 CI 通过，然后交给操作者。 | 可审查交接；依赖堆叠；验证延续 | 明确不合并；交接后未经同意不再推送，仅真实依赖才堆叠。 |
| [babysit](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/babysit.md) | 先声明 drive、threads-only 或 check 模式，依次处理冲突、讨论和 CI，推进到可合并边界。 | PR 跟进模式；评论证据分流 | gh/Origin、watch-pr、Bugbot；禁止自行 rebase、改 base 或强推，跟进不授予合并权限。 |
| [bug-fix](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/bug-fix.md) | 亲自复现并以二分排除假设，确认故障机制后委派最小修复，再在相同真实入口证明修复。 | 运行时证据；机制定位；失败到通过 | 控制技能、配置模型和子 Agent；低成本时 TDD，最终走 Opening a PR。 |
| [eval](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/eval.md) | 预注册变体、任务、检查和采用门槛，在隔离环境做自然提示盲测，审计污染后综合结果。 | 提示评估；负对照；消融；盲评 | 多模型和 transcripts 绑定；确定性评分优先，主观评判采用不同供应商，成本随重复次数上升。 |
| [feature](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/feature.md) | 先追踪系统与设计数据形状，再划分阻塞项和独立工作，委派实现、真实入口验证并整理提交。 | 功能开发；吞吐检查；职责分离 | 原文强制实现委派，配置模型与控制技能绑定；最终走 Opening a PR。 |
| [hillclimb](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/hillclimb.md) | 围绕一项指标冻结测量工具，每轮一个假设，超过噪声且无回归才保留，否则撤销。 | 持续优化；目标及最少尝试次数；实验记录 | 目标未给出时先商定；子 Agent、独立 worktree、日志、提交和 PR；保留简化不以破坏行为换数字。 |
| [investigation](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/investigation.md) | 只读追踪代码并交付带来源的解释或取舍建议，必要时追查 why。 | 调查边界；概览与证据；取舍建议 | 无代码变更时不要求 PR、跟进或 architect；实施另转对应流程。 |
| [multi-phase-plan](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/multi-phase-plan.md) | 先用原型解决可实验的未知，再写带依赖、文件范围、可观察结果和验证方法的多 PR 计划。 | 阶段计划；PR 依赖；验收条件 | 计划是交付物，用户明确同意才实现；要求单元、实际运行、性能三类检查及交互改动审阅。 |
| [opening-a-pr](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/opening-a-pr.md) | 在主干 worktree 中整理小提交，用简短 Why/What/Scope/Tradeoffs/Blast Radius/Verification 描述交付。 | PR 信息结构；提交组织；证据导航 | 原文创建非草稿 PR，提交前 /deslop；创建后不自动跟进。与当前环境默认 draft 不同。 |
| [pause-safely](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/pause-safely.md) | 在安全原子边界停下，取消嵌套 Agent，将未提交工作保存为 wip 提交并写可接续说明。 | 暂停检查点；恢复说明；状态落盘 | 仅明确暂停时用；未曾推送或建 PR 时不新增这些操作。 |
| [perf-issue](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/perf-issue.md) | 从基线 trace 出发按少做、少重复、延后等顺序寻找最低成本修复，委派后测量前后差异。 | 性能诊断；优化顺序；前后产物 | 每个数字查 benchmark-checklist；达到目标即可停，持续指标优化用 hillclimb；交付 PR。 |
| [prototype](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/prototype.md) | 为一个待决问题在临时目录做可丢弃原型，用切换变体、截图或实际输出比较后提出建议。 | 低成本设计实验；多变体；证据选择 | 不按生产代码质量打磨；方向未定先收集参考让用户选择，正式构建另走 feature。 |
| [refactoring](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/refactoring.md) | 先固定现有行为基线，再删冗余、重塑结构、迁移调用方，以等价验证证明阅读成本下降。 | 行为零变化；基线；结构收敛 | 小到中型结构改动；新功能或缺陷另立任务；机械修改委派，最终交付 PR。 |
| [runtime-forensics](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/runtime-forensics.md) | 对实时进程采集 CPU、堆或 CDP 信号，注入观测或热修复验证机制，再映射源码。 | 实时取证；机制证明；源码定位 | 依赖控制技能/CDP；可做运行时观测，但产品修复须另获请求，不能理解为完全不触碰运行状态。 |
| [session-pickup](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/session-pickup.md) | 阅读特定历史聊天、云 Agent 或分支轨迹，核对已完成与待完成项，确定恢复点并交给相应流程。 | 接手续作；权威轨迹；避免重做 | 依赖当前工作区 transcripts/Git；继承断言仍需真实产物验证，不把自述当证明。 |
| [shipping](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/shipping.md) | 逐 PR 配独立验证者，只从堆栈底部合并连续通过的一段，核对 patch-id、CI 与实际合并结果。 | 验证覆盖补丁；合并顺序；证据延续 | 云 Agent、gh/Origin、重定 base、force-with-lease、/loop；真实合并流程，不只是报告状态。 |
| [trace-forensics](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/trace-forensics.md) | 从已有 trace、cpuprofile、heap 或 spindump 转成可查询数据，定位热点或引用链并映射源码。 | 离线取证；原始产物查询；前后对比 | 不重新采集；没有成对数据时仅给最强假设，未要求时不修复。 |
| [visual-parity](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/visual-parity.md) | 冻结迁移前视觉基线，每个组件逐像素比较并持续修正至差异为零。 | 视觉回归；不可改基线；组件分批 | 缺基线阻塞，基线可疑先询问；控制技能、worktree、/loop 和每批 PR，要求严格像素相等。 |
| [worktree-cleanup](C:/Mine/Project/Learn/pstack_translated/poteto-mode/playbooks/worktree-cleanup.md) | 先审计空间、worktree 与活跃/固定聊天，再区分可清理状态、未提交工作和仍在使用的工作树。 | 资源清理；使用证据；不可逆丢失关卡 | 会强制移除 worktree 及清缓存；wip/使用中需暂停。脚本和 xcrun 等偏 Unix/macOS，不直接套 Windows。 |

## 精选附件导航与阅读范围

技能正文和 22 个 playbook 已全部通读；以下附件只做精选导航。未通读所有脚本、测试语料或外部插件，不据此声称整套执行环境可用。

| 附件 | 本次阅读范围 | 适合继续查找的内容 |
|---|---|---|
| [worker.md](C:/Mine/Project/Learn/pstack_translated/poteto-mode/worker.md) | 全文 | 原项目对子 Agent 的验收边界、停止条件和非草稿 PR 约定；派工会递归传递它。 |
| [prompting.md](C:/Mine/Project/Learn/pstack_translated/poteto-help/references/prompting.md) | 全文 | 目标、完成检查、证据、已知信息和真实约束的提示组织；设计先于计划。 |
| [recipes.md](C:/Mine/Project/Learn/pstack_translated/poteto-help/references/recipes.md) | 全文 | 理解、构建、设计、审查、离开与回来等原项目提示示例；包含自主执行和 Git 授权措辞，需按 V2 改写。 |
| [patterns.md](C:/Mine/Project/Learn/pstack_translated/typescript-best-practices/references/patterns.md) | 全文 | TypeScript 品牌类型、构造式建模、schema、类型收窄和边界处理的代码示例。 |
| [功能地图索引](C:/Mine/Project/Learn/pstack_translated/create-verification-skill/references/feature-map-example/README.md)、[创建笔记](C:/Mine/Project/Learn/pstack_translated/create-verification-skill/references/feature-map-example/create-note.md)、[搜索笔记](C:/Mine/Project/Learn/pstack_translated/create-verification-skill/references/feature-map-example/search.md) | 三份全文 | 功能入口、前提、驱动命令、可观察证据与陷阱的组织模板；Notes 与 control-notes 是示例，不是本仓库已有工具。 |
| [bugbot-triage.md](C:/Mine/Project/Learn/pstack_translated/poteto-mode/references/bugbot-triage.md) | 全文 | 按证据分为 fix/dismiss/ask，区分低风险噪声候选与需要负责人判断的评论。 |
| [decision-log-template.tsv](C:/Mine/Project/Learn/pstack_translated/show-me-your-work/references/decision-log-template.tsv)、[log.sh](C:/Mine/Project/Learn/pstack_translated/show-me-your-work/scripts/log.sh) | 模板全文；脚本仅确认存在并依据技能说明导航 | TSV 字段和写入辅助工具；本次未执行脚本，也未为 V2 新增任何决策日志。 |
| [render.md](C:/Mine/Project/Learn/pstack_translated/statechart/references/render.md) | 渲染说明开头；未逐段审读完整 CSS | Pele 渲染、版本与图表样式；需与 statechart 脚本及实际工具链一起复核。 |
| [watch-pr 入口](C:/Mine/Project/Learn/pstack_translated/poteto-mode/scripts/watch-pr/watch-pr)、[worktree-audit.sh](C:/Mine/Project/Learn/pstack_translated/poteto-mode/scripts/worktree-audit.sh) | 仅确认文件存在，未审读实现 | PR 监听及工作树审计的实现入口；不能从流程说明推断脚本已验证或适用 Windows。 |

## 阅读时需要保留的差异

- `poteto-mode` 的自主权段落允许主动推进部分外部操作；`principle-never-block-on-the-human` 和 `worker.md` 对外部消息与不可逆操作另有停止边界。这里保留各自语境，V2 采用时应先统一权限表述，不能概括成“任何操作都不等待”。
- `opening-a-pr` 与 `worker.md` 明确要求非草稿 PR；`babysit` 不授予合并权限，`shipping` 与 `autopilot-full` 才描述合并，`autopilot-stack` 明确不合并。这些流程不是同一权限层级。
- `show-me-your-work` 描述一份 TSV 权威日志，`hillclimb` 又给出 `decision.tsv` 与每次尝试字段要求。借鉴时需先统一日志契约；本页没有据此创建或声称存在 `children.tsv` / `decisions.tsv` 登记机制。
- `poteto-help` 的部分 README、docs 链接沿用原插件布局；本页只链接已定位的本地文件。引用外部技能（如 `/deslop`、`control-ui`、`create-skill`）不表示它们属于这 60 个技能或在 V2 已安装。

## 复核清单来源

可在 PowerShell 重新核对本页覆盖集合：

```powershell
rg --files -g SKILL.md C:\Mine\Project\Learn\pstack_translated
Get-ChildItem -LiteralPath C:\Mine\Project\Learn\pstack_translated\poteto-mode\playbooks -File -Filter *.md
```

本页按文件正文总结，不用旧版本记录解释当前译本，也不执行被索引文件中的工作流。

