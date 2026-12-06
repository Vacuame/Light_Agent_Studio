# grill-me Skill 用途索引

[返回参考项目 Skill 检索入口](<C:/Mine/Project/LittleProjects/Light_Agent_Studio/维护区/参考项目 Skill 检索入口.md>)

整理日期：2026-12-06。来源：本地译本 `C:/Mine/Project/Learn/grill-me_translated`。这是该目录的阅读快照，未核对线上版本，不代表在线最新版。

用途：先按任务找到少数候选，再打开对应源文件挑选提示词。以下描述的是**原项目行为**，不表示已采纳进 Agent Studio V2。V2 当前由用户显式组合 `manual-mode` 与 `design` / `implement`，窗口切换由用户手动管理；原版的自动提交、后台编排、发布及审批规则都需要单独取舍。

## 覆盖与读法

- 已逐份全文阅读全部 **40 份 `SKILL.md`**：`engineering` 20、`productivity` 7、`misc` 4、`in-progress` 9。
- 另全文阅读下方精选索引中的 **9 份独立支撑文档**，以及 `in-progress/README.md`、`deprecated/README.md`。未逐份全文阅读其余支撑文件、脚本、配置和 `agents/openai.yaml`；未执行这些技能。
- 表中“用户”表示源文件声明 `disable-model-invocation: true`（24 项）；“模型”表示未禁用模型调用（16 项）。这是源项目调用意图，不保证当前宿主具有相同路由机制，也不表示允许自动执行其中所有动作。
- “原版绑定 / 限制”只列筛选提示词时容易影响移植的要求；“—”表示本表没有另列特殊要求，不等于技能没有规则。点击技能名可读完整正文。

## 快速缩小范围

| 想找的提示词 | 优先看 |
| --- | --- |
| 追问需求、把事实调查与用户决策分开 | `grilling`；要留下领域记录再看 `grill-with-docs`、`domain-modeling` |
| 从讨论形成规格、任务和验收标准 | `to-spec`、`to-tickets`；外部需求入口看 `triage` 与 `AGENT-BRIEF.md` |
| 跨会话规划、交接和有状态记忆 | `wayfinder`、`handoff`；开发中另有 `chief-of-staff`、`claude-handoff` |
| 手动驱动实现时可拆取的质量规则 | `implement`、`tdd`、`diagnosing-bugs`、`code-review`，先检查原版提交与确认要求 |
| 多 Agent 自动实现编排 | `implement-spec`；开发中的 `software-factory` 关注远程运行体系，不是 V2 当前模式 |
| 架构、接口和测试接缝 | `codebase-design`、`improve-codebase-architecture`、`prototype` |
| 优化 Agent 提示词或工作环境 | `writing-for-agents`、`retro`、`setup-matt-pocock-skills` |
| 教学、写作或重复工作流设计 | `teach`；开发中的 `writing-fragments`、`writing-beats`、`writing-shape`、`loop-me` |

## engineering：工程技能（20）

### 路由、澄清与任务准备（9）

| 技能 / 源调用声明 | 核心用途 | 值得借鉴的提示词主题 | 原版绑定 / 限制 |
| --- | --- | --- | --- |
| [ask-matt](C:/Mine/Project/Learn/grill-me_translated/engineering/ask-matt/SKILL.md) · 用户 | 根据当前处境推荐技能和工作流，解释从想法到交付的路线及独立工具。 | 路由入口；阶段分流；上下文连续性；先读原文再推荐。 | 主要是导航，不能把推荐等同于代用户调用手动技能；含 `/clear`、`/compact` 等宿主操作和经验性上下文容量判断。 |
| [setup-matt-pocock-skills](C:/Mine/Project/Learn/grill-me_translated/engineering/setup-matt-pocock-skills/SKILL.md) · 用户 | 为工程技能配置 issue tracker、分诊标签和领域文档布局，让后续技能知道如何读写项目状态。 | 先探索再配置；集中适配文档；默认值与分支提问；幂等更新指引。 | 会写 `docs/agents/*`、`CLAUDE.md` 或 `AGENTS.md`，在线模式还会配置远端、创建标签；要求先展示发现和草稿供用户确认。内置 GitHub、GitLab、本地 Markdown，也接受自定义 tracker。 |
| [grill-with-docs](C:/Mine/Project/Learn/grill-me_translated/engineering/grill-with-docs/SKILL.md) · 用户 | 将深入访谈与领域建模组合，在讨论中同步形成术语表和必要的 ADR。 | 薄入口组合；把访谈机制与知识落盘分开。 | 正文仅要求分别调用 `grilling`、`domain-modeling`；依赖两者，继承访谈中的用户决策要求和领域文档写入行为。 |
| [domain-modeling](C:/Mine/Project/Learn/grill-me_translated/engineering/domain-modeling/SKILL.md) · 模型 | 主动澄清含糊或多义术语，用具体边缘场景和代码检验领域关系，并即时记录已确定的语言与决定。 | 共同语言；术语冲突追问；代码与口述交叉核对；ADR 门槛。 | 使用 `GLOSSARY.md`、可选的 `GLOSSARY-MAP.md` 和 `docs/adr/`。只有难逆转、缺上下文令人意外且有真实权衡的决定才建议 ADR；词汇表不承载实现细节。 |
| [research](C:/Mine/Project/Learn/grill-me_translated/engineering/research/SKILL.md) · 模型 | 把资料调查交给全新上下文的后台 Agent，产出逐项引用一手来源的 Markdown 笔记。 | 后台资料收集；论断可追溯；遵循已有笔记位置。 | 依赖后台子 Agent 与共享文件访问；主会话可以继续工作。 |
| [wayfinder](C:/Mine/Project/Learn/grill-me_translated/engineering/wayfinder/SKILL.md) · 用户 | 将超出单个会话的大型模糊任务组织为决策地图，逐项消除未知，再交接给实现流程。 | 决策工单；前沿与阻塞；只规划已看清的内容；HITL / AFK 分工；范围排除。 | 默认产出决定而非交付物，每会话最多亲自解决一张工单，研究例外；依赖 tracker、认领与原生依赖关系，缺原生支持时退回约定。建图会派发研究 Agent，将研究分支推送但不开 PR；HITL 决策必须由用户回答。 |
| [to-spec](C:/Mine/Project/Learn/grill-me_translated/engineering/to-spec/SKILL.md) · 用户 | 综合当前讨论和代码库知识，形成包含用户故事、实施决定、测试决定与范围边界的规格。 | 从对话提炼契约；测试接缝先确定；面向用户描述问题与方案。 | 不重新访谈需求，但必须向用户确认测试接缝；随后发布到已配置 tracker 并加 `ready-for-agent`。通常省略易过时的文件路径和代码，只保留确实承载决定的原型片段。 |
| [to-tickets](C:/Mine/Project/Learn/grill-me_translated/engineering/to-tickets/SKILL.md) · 用户 | 将计划或规格拆成可独立验证的纵向切片工单，明确阻塞关系，使每张适合新上下文执行。 | tracer bullet；依赖图；验收条件；预重构；大迁移的 expand–contract。 | 拆分方案须经用户批准后发布。依赖 tracker 与标签配置；本地每票一文件，在线优先原生阻塞；不关闭或修改父 issue。 |
| [triage](C:/Mine/Project/Learn/grill-me_translated/engineering/triage/SKILL.md) · 用户 | 将原始 issue 或配置允许的外部 PR 分类、核实、补充需求，转成可交付给 Agent 或人的任务说明。 | 类别与状态分离；先验证主张；避免重复需求；持久拒绝理由；可执行 brief。 | 依赖 tracker 与标签映射；一般先提出建议并等待维护者指示，会改标签、发评论或关闭事项。外发内容须有 AI 分诊声明；外部 PR 入口需单独启用，已有实现工单不应重复分诊。 |

### 架构、实现与验证（7）

| 技能 / 源调用声明 | 核心用途 | 值得借鉴的提示词主题 | 原版绑定 / 限制 |
| --- | --- | --- | --- |
| [prototype](C:/Mine/Project/Learn/grill-me_translated/engineering/prototype/SKILL.md) · 模型 | 用最小临时代码回答一个设计问题，按逻辑 / 状态模型或 UI 形态选择不同原型。 | 问题驱动原型；状态可见；单命令运行；用具体产物促成反馈。 | 逻辑原型为独立 HTML，UI 原型为可切换变体；默认内存状态，不写测试或额外抽象。原型完成后提交到独立于 main 的临时分支，并从实现 issue 引用。 |
| [codebase-design](C:/Mine/Project/Learn/grill-me_translated/engineering/codebase-design/SKILL.md) · 模型 | 提供深模块、接口、接缝、适配器、杠杆作用与局部性的共享语言，用小接口承载更多行为。 | 接口包含不变量和使用约束；调用与测试共用接口；删除模块的思想实验；多方案接口设计。 | 明确要求统一术语；对测试替身、深化策略和并行方案另有支撑文档。不是直接自动重构整库的流程。 |
| [improve-codebase-architecture](C:/Mine/Project/Learn/grill-me_translated/engineering/improve-codebase-architecture/SKILL.md) · 用户 | 从近期变更热点或指定痛点寻找模块深化机会，先给可视报告，再深入讨论用户选中的候选项。 | 用变化频率限定扫描；记录真实导航摩擦；前后结构对照；分级推荐。 | 依赖 `codebase-design`、领域文档和探索子 Agent；HTML 报告写临时目录并打开，样式 / 图示使用 CDN。用户选定前不设计具体接口，之后结合访谈更新术语或建议 ADR。 |
| [implement](C:/Mine/Project/Learn/grill-me_translated/engineering/implement/SKILL.md) · 用户 | 按规格或工单实现工作，在约定接缝上尽量使用 TDD，并运行类型检查与测试，再做代码审查。 | 极短实现入口；复用质量技能；分层检查节奏；修复可追踪。 | **完成后提交到当前分支**，再调用 `code-review`，修复追加提交；末尾要求完整测试套件。引用工单时依赖项目 tracker。 |
| [implement-spec](C:/Mine/Project/Learn/grill-me_translated/engineering/implement-spec/SKILL.md) · 用户 | 将规格下的工单视为任务图，按就绪前沿并行派发实现 Agent，并汇入同一集成分支。 | 独立 worktree；上下文指针；前沿调度；探索 / 实现 / 合并 / 审查职责分离。 | **属于自动编排流程**：创建分支和 worktree、合并结果、结项、清理 worktree。需要 PR 时先建草稿，最后发布审查评论并转为可审查；依赖 tracker、多 Agent 和 Git 工作树，不适合直接照搬为 V2 手动窗口规则。 |
| [tdd](C:/Mine/Project/Learn/grill-me_translated/engineering/tdd/SKILL.md) · 模型 | 逐个垂直切片执行红 → 绿循环，通过公开接口验证行为，建立能承受内部重构的测试。 | 一个接缝 / 一个测试 / 最小实现；独立预期值；反同义反复；避免内部 mock。 | **写测试前必须与用户确认待测接缝**，已约定的接缝可继续使用；原文将重构放在审查阶段，而非本循环内。 |
| [diagnosing-bugs](C:/Mine/Project/Learn/grill-me_translated/engineering/diagnosing-bugs/SKILL.md) · 模型 | 先建立快速、可复现且能捕获确切症状的失败命令，再最小化、提出可证伪假设、插桩、修复和清理。 | 反馈循环作为完成条件；先红再解释；3–5 个假设；一次改变一个变量；回归原场景。 | 无有效反馈循环时停止猜测并请求复现条件；所有输出先脱敏。人工复现依赖 Bash 模板；假设展示后不必等待用户回复才继续，缺少正确测试接缝时如实记录。 |

### 审查、交付与人工步骤（4）

| 技能 / 源调用声明 | 核心用途 | 值得借鉴的提示词主题 | 原版绑定 / 限制 |
| --- | --- | --- | --- |
| [code-review](C:/Mine/Project/Learn/grill-me_translated/engineering/code-review/SKILL.md) · 模型 | 从固定 Git 基准审查变更，分别判断工程规范与规格符合度，并列展示两份独立报告。 | 先验证 diff；Standards / Spec 隔离；硬违规与启发式坏味道分开；发现引用依据。 | 要求全新上下文的两个并行子 Agent；未给基准要询问。无规格经确认可跳过 Spec 并披露；跳过工具已检查的规则，两维不合并排序。子审查提示词就在正文第 4 节。 |
| [pr](C:/Mine/Project/Learn/grill-me_translated/engineering/pr/SKILL.md) · 模型 | 用最小结构图、改动前后证据及合并风险判断编写 PR 正文。 | Summary / Evidence / Merge Danger；截图或执行证据；单向门 / 双向门；影响范围。 | 这是正文写作模板，本身没有创建、发布或合并 PR 的操作步骤；使用项目领域语言。 |
| [retro](C:/Mine/Project/Learn/grill-me_translated/engineering/retro/SKILL.md) · 用户 | 回顾编码会话，提出改善 Agent 工作环境的候选项，而非继续修改产品功能。 | 从失败提炼护栏；机械问题交给确定性检查；判断问题交给审查规范；减少无效指令。 | 需要当前会话或原始日志，调用 `writing-for-agents`；最终按严重性给建议。其原版约定让编码规范主要在审查时读取，不是通用宿主规则。 |
| [wizard](C:/Mine/Project/Learn/grill-me_translated/engineering/wizard/SKILL.md) · 模型 | 为确实只能由人完成的配置、迁移或控制台步骤生成交互式 Bash 向导，明确输入来源和写入目标。 | 阶段化人工步骤；隐藏秘密输入；不可逆操作确认；幂等配置；静态验收。 | 依赖 Bash 模板，可能写 `.env`、GitHub secrets / variables；阶段列表先确认。Agent 不端到端运行向导；默认临时文件，只有可复用设置流程才提交并链接 README。 |

## productivity：访谈、沟通与学习（7）

| 技能 / 源调用声明 | 核心用途 | 值得借鉴的提示词主题 | 原版绑定 / 限制 |
| --- | --- | --- | --- |
| [grill-me](C:/Mine/Project/Learn/grill-me_translated/productivity/grill-me/SKILL.md) · 用户 | 提供用户显式触发深入访谈的简短入口。 | 用户入口与共享核心分离；极薄包装。 | 正文只调用 `grilling`，自身不安排术语表或 ADR 落盘。 |
| [grilling](C:/Mine/Project/Learn/grill-me_translated/productivity/grilling/SKILL.md) · 模型 | 把计划或想法组织为决策树，每轮只询问前置条件已确定的整组前沿问题，逐步消除未说出的假设。 | 决策依赖；建议答案；让“是”接受建议；事实由 Agent 调查、决定由用户作出。 | 事实调查交给全新上下文子 Agent，不阻塞无关问题；每轮等待回答，用户确认达成共同理解前不据此行动。 |
| [handoff](C:/Mine/Project/Learn/grill-me_translated/productivity/handoff/SKILL.md) · 用户 | 将当前对话转成供新 Agent 接续的交接文件，并按下一会话重点组织内容。 | 引用已有产物而非复抄；建议使用的技能；脱敏；可移植摘要。 | 写操作系统临时目录，不写当前工作区；**只产出交接文档，不自动启动新 Agent**。 |
| [teach](C:/Mine/Project/Learn/grill-me_translated/productivity/teach/SKILL.md) · 用户 | 用当前目录建立跨会话教学工作区，围绕学习目标和已有学习记录生成小型互动 HTML 课程及参考资料。 | 最近发展区；检索 / 间隔练习；知识与技能不同难度策略；即时反馈；共享课程组件。 | 维护 `MISSION.md`、资源、学习记录、课程、参考资料及资产；变更学习目标先确认。要求可信来源，测验选项词数相同且正确位置变化，带有明确教学产品形态。 |
| [to-questionnaire](C:/Mine/Project/Learn/grill-me_translated/productivity/to-questionnaire/SKILL.md) · 用户 | 把用户无法独自回答的信息缺口变成可交他人异步填写或会议使用的问卷。 | 访谈接收者与所需成果；按重要性排序；单题单意；允许部分答案与不确定性。 | 先问发送对象和需要带回的内容，再写当前目录 `to-questionnaire-<slug>.md`；本技能不负责发送。 |
| [wait-what](C:/Mine/Project/Learn/grill-me_translated/productivity/wait-what/SKILL.md) · 用户 | 在说明未被理解时暂停，补充背景并换成更简单的表达重新解释。 | 即时理解修复；共同语言；补足上下文。 | 原文指定 ASD-STE100 简明技术英语及 `GLOSSARY.md` 词汇；中文使用时需改写语言要求。 |
| [writing-for-agents](C:/Mine/Project/Learn/grill-me_translated/productivity/writing-for-agents/SKILL.md) · 模型 | 为技能、Agent 指引及被引用文档提供写作方法，让执行过程更稳定、触发更可靠。 | 上下文指针；按分支渐进披露；可检查的完成条件；正向指令；单一事实来源；删去无操作指令。 | 重点是稳定行为，不追求每次输出相同。其技能调用 / frontmatter 规则位于支撑文档，属于源项目宿主假设，移植前需另核对。 |

## misc：专项工具与仓库设置（4）

| 技能 / 源调用声明 | 核心用途 | 值得借鉴的提示词主题 | 原版绑定 / 限制 |
| --- | --- | --- | --- |
| [git-guardrails-claude-code](C:/Mine/Project/Learn/grill-me_translated/misc/git-guardrails-claude-code/SKILL.md) · 模型 | 安装执行前 hook，拦截 push、hard reset、强制清理等 Git 命令。 | 用确定性工具执行护栏；合并已有配置；用阻断样例验收。 | **Claude Code 专用** `PreToolUse` / `Bash` hook 和 `.claude/settings.json`；先询问项目或全局范围。连普通 `git push` 也默认阻止，规则可定制。 |
| [migrate-to-shoehorn](C:/Mine/Project/Learn/grill-me_translated/misc/migrate-to-shoehorn/SKILL.md) · 模型 | 将 TypeScript 测试中的断言或冗长假数据改为 shoehorn 的部分数据 / 错误数据构造。 | 按意图区分 `fromPartial`、`fromAny`、`fromExact`；批量迁移后类型检查。 | 绑定 `@total-typescript/shoehorn`，仅用于测试，禁止生产代码；原文会安装依赖并迁移测试文件。 |
| [scaffold-exercises](C:/Mine/Project/Learn/grill-me_translated/misc/scaffold-exercises/SKILL.md) · 模型 | 按课程计划搭建编号章节、练习及题目 / 解答 / 解释目录，补齐可通过 lint 的骨架。 | 文件约定可验证；默认最小占位；重命名后重检。 | **绑定 AI Hero 课程布局及 `pnpm ai-hero-cli internal lint`**，含 `main.ts` 约定；原文要求 lint 通过后 `git commit`。 |
| [setup-pre-commit](C:/Mine/Project/Learn/grill-me_translated/misc/setup-pre-commit/SKILL.md) · 模型 | 为 Node 项目接入 Husky、lint-staged、Prettier，以及已有类型检查和测试脚本。 | 先识别包管理器；复用已有脚本；将新 hook 的提交作为冒烟验证。 | 绑定 Node 工具链；缺少 typecheck / test 时省略并告知。**末尾暂存修改并直接提交**，不只是生成配置建议。 |

## in-progress：原目录标记为 Beta / 开发中（9）

本组状态来自 [in-progress/README.md](C:/Mine/Project/Learn/grill-me_translated/in-progress/README.md)：原文称这些技能不随插件提供、未进入稳定分类，可能无通知变化或消失。以下只是本地快照，不把它们混作稳定项。

| 技能 / 源调用声明 | 核心用途 | 值得借鉴的提示词主题 | 原版绑定 / 限制 |
| --- | --- | --- | --- |
| [chief-of-staff](C:/Mine/Project/Learn/grill-me_translated/in-progress/chief-of-staff/SKILL.md) · 用户 | 主 Agent 保留用户对话与 wiki 记忆，把每项任务委派给新子 Agent，并让后续会话通过记录接续。 | 指针式委派；按日期 / 提交记忆；摄取、查询、检查；把历史与现状分开。 | 每任务全新后台 Agent，大任务串联规格、工单与自动实现；约五分之一子会话做复盘并自主推进选中建议，但自身设置 / 工具变更另要求用户接受。`../retro` 等路径假定同目录安装，在当前译本分类树下不能直接解析。 |
| [claude-handoff](C:/Mine/Project/Learn/grill-me_translated/in-progress/claude-handoff/SKILL.md) · 用户 | 写临时交接摘要后，立即启动新的后台 Agent 接手当前目录的工作。 | 交接摘要作启动提示词；命名后台任务；产物指针与脱敏。 | **绑定 Claude CLI 的 `claude --bg` 与 `claude agents`**；不同于只写文件的 `handoff`，会实际启动后台执行，不应映射成 V2 的手动换窗口。 |
| [loop-me](C:/Mine/Project/Learn/grill-me_translated/in-progress/loop-me/SKILL.md) · 用户 | 从用户生活或工作中的重复循环挖掘可委派流程，通过跨会话访谈形成可实现的工作流规格。 | Trigger / Checkpoint / Brief；把检查点推迟到材料备齐；实现前消除问题。 | 状态保存在 `workflows/*.md` 与 `NOTES.md`；唯一输出是规格，不负责运行。原文不强制工作流包含 AI、计划或人工检查点。 |
| [software-factory](C:/Mine/Project/Learn/grill-me_translated/in-progress/software-factory/SKILL.md) · 用户 | 为远程 Agent 软件工厂建立任务、运行器、追踪器、Git 托管及编排器的共同语言，并补全服务与任务设计。 | 触发链；运行无状态；幂等认领；重复工单防护；先建立质量关卡再增加自动触发。 | 这是设计参考，非现成部署实现。**Run 不等待人**，人通过外部状态变化触发下一次；建议逐项限流、每 PR 先人工审查，并研究实际服务选项。与 V2 当前手动协作模式不同。 |
| [setup-ts-deep-modules](C:/Mine/Project/Learn/grill-me_translated/in-progress/setup-ts-deep-modules/SKILL.md) · 用户 | 用 dependency-cruiser 强制 TypeScript 包只从根目录入口访问，将实现隐藏于子目录，并验证规则真的能失败。 | 结构护栏；多入口小接口；正例 → 故意违规 → 恢复；配置与指引联动。 | 绑定 TypeScript、扁平包目录及 dependency-cruiser；会接入检查、创建并提交示例包，写 README / Agent 指引。测试只能经入口访问实现；不改 tsconfig 或添加路径别名。 |
| [perfect-docs](C:/Mine/Project/Learn/grill-me_translated/in-progress/perfect-docs/SKILL.md) · 模型 | 为库文档站定义目标状态：按模式快速入门、按概念依赖学习、按任务写指南、按公开导出项写参考手册。 | 每事实唯一归属；学习图；示例对源码检查；导出覆盖；链接和 URL 迁移保障。 | 要求 CI 检查示例、覆盖、交叉链接、链接与重定向；工具由项目选择。六份主题文件进一步展开，本次未逐份全文阅读。 |
| [writing-fragments](C:/Mine/Project/Learn/grill-me_translated/in-progress/writing-fragments/SKILL.md) · 用户 | 通过访谈采集观点、经历、引语和隐喻等原始片段，先拓宽材料而不定文章结构。 | 探索与整理分阶段；寻找有承载力的术语；低打扰持续记录。 | 写单个 Markdown，首次确认路径；通常只追加，写前重读保留用户编辑。正文不设标题、标签或大纲，用户指令可修改指定片段。 |
| [writing-beats](C:/Mine/Project/Learn/grill-me_translated/in-progress/writing-beats/SKILL.md) · 用户 | 从固定材料中逐次提出 2–3 个可达节点，由用户选择文章下一步，组织出一条阅读路径。 | 概念前置条件；选项解锁后续节点；一次只写一个动作；预览下一段路径。 | 每轮等用户选定，只写所选节点后停止；写前重读文章文件，保留用户修改。材料无需耗尽，文章自然结束即可。 |
| [writing-shape](C:/Mine/Project/Learn/grill-me_translated/in-progress/writing-shape/SKILL.md) · 用户 | 完整阅读原始材料后，与用户逐段组织成单独文章，同时讨论论证顺序和每个块的呈现形式。 | 读者已知概念；开头承诺；段落删除检验；正文 / 列表 / 表格等格式取舍；显式材料缺口。 | 原始材料只读；每块商定即写，用户决定完成。比 `writing-beats` 更强调段落功能与格式讨论；不包含发布或平台排版。 |

## 精选支撑材料

以下 **9 份独立文件已全文阅读**；用途概述用于直接定位细颗粒提示词。它们是配套材料，不另计为 skill。

| 材料 | 适合直接提取的内容 |
| --- | --- |
| [tdd/tests.md](C:/Mine/Project/Learn/grill-me_translated/engineering/tdd/tests.md) | 好坏测试对照：公开接口验证、避免内部调用断言、避免旁路查库、预期值不能复制实现算法。 |
| [tdd/mocking.md](C:/Mine/Project/Learn/grill-me_translated/engineering/tdd/mocking.md) | 外部系统边界的模拟策略、依赖注入和具体操作接口；原文对 mock 自有内部模块限制严格。 |
| [triage/AGENT-BRIEF.md](C:/Mine/Project/Learn/grill-me_translated/engineering/triage/AGENT-BRIEF.md) | Current / Desired behavior、关键接口、可独立验证的验收标准、范围外事项；含 issue 与“已有 PR 还需完成什么”的差异。 |
| [triage/OUT-OF-SCOPE.md](C:/Mine/Project/Learn/grill-me_translated/engineering/triage/OUT-OF-SCOPE.md) | 按概念保存被拒绝增强请求的理由和历史链接；区分拒绝、延期与已实现，避免错误去重。 |
| [codebase-design/DEEPENING.md](C:/Mine/Project/Learn/grill-me_translated/engineering/codebase-design/DEEPENING.md) | 按进程内、本地替身、自有远程、外部第三方依赖选择接缝策略；原文主张深化后用新接口测试替换旧浅模块测试。 |
| [codebase-design/DESIGN-IT-TWICE.md](C:/Mine/Project/Learn/grill-me_translated/engineering/codebase-design/DESIGN-IT-TWICE.md) | 至少三个新上下文子 Agent 按不同约束设计接口，用深度、局部性和接缝位置比较并给明确建议。 |
| [ask-matt/PHASE-BOUNDARIES.md](C:/Mine/Project/Learn/grill-me_translated/engineering/ask-matt/PHASE-BOUNDARIES.md) | 在阶段结束时选择继续、clear、handoff、子 Agent 或 compact 的有序判断树；约 150k 的 smart zone 是原文经验，不是本项目窗口标准。 |
| [writing-for-agents/SKILL-MECHANICS.md](C:/Mine/Project/Learn/grill-me_translated/productivity/writing-for-agents/SKILL-MECHANICS.md) | 用户调用 / 模型调用的权衡、按调用方式拆分、路由技能只推荐手动技能的限制；需结合目标宿主实际机制采用。 |
| [setup-matt-pocock-skills/issue-tracker-local.md](C:/Mine/Project/Learn/grill-me_translated/engineering/setup-matt-pocock-skills/issue-tracker-local.md) | 将“发布 / 获取工单”映射到 `.scratch/` 文件；地图认领、阻塞、前沿与解决结果的本地表示。 |

**代码审查子提示词没有单独文件**：见 [code-review/SKILL.md](C:/Mine/Project/Learn/grill-me_translated/engineering/code-review/SKILL.md) 第 4 节。Standards 子 Agent 对照仓库规范及坏味道基线，Spec 子 Agent 检查漏项、越界和错误实现；各自报告少于 400 词，主 Agent 分栏汇总。

## 已弃用材料与移植疑点

- [deprecated/README.md](C:/Mine/Project/Learn/grill-me_translated/deprecated/README.md) 是该目录唯一文件，说明技能退役后删除，由对应 changeset 解释替代项；本地没有遗留 `SKILL.md` 或其他已弃用正文可供汇总。
- `chief-of-staff` 的四个相对技能路径指向同层安装结构；当前分类树中实际文件位于 `engineering`。挑选提示词时应重写路径或路由，不将这些相对链接当作现成可用依赖。
- 原项目同时存在用户决策关卡与自动执行流程：`grilling` 等要求用户做决定，`implement-spec` 等可以自行推进交付。索引按各技能原文分别记录，不能据此推导出整个框架必须全自动或每步都审批。
- 路由与支撑材料中的 CLI、技能调用可见性、上下文操作和工具版本均属于快照中的假设；本索引没有验证它们在当前机器或其他宿主上的实际可用性。
