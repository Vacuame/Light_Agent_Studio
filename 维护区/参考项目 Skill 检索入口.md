# 参考项目 Skill 检索入口

整理日期：2026-12-06。用途是为 Agent Studio V2 编写、拆分或改进提示词时，先筛选可能有用的材料，再读取对应原文。

本目录依据用户提供的两个本地译本，描述它们当前文件中的行为，不代表在线最新版。索引中的“可借鉴内容”是选材建议，是否纳入 V2 仍按当前设计决定。

## 完整目录

| 项目 | 完整索引 | 本次范围 | 译本根目录 |
| --- | --- | --- | --- |
| grill-me 技能库 | [grill-me Skill 用途索引](<C:/Mine/Project/LittleProjects/Light_Agent_Studio/维护区/grill-me Skill 用途索引.md>) | 全部 40 个 `SKILL.md`，含 `in-progress`；另列精选配套材料 | `C:/Mine/Project/Learn/grill-me_translated` |
| pstack | [pstack Skill 用途索引](<C:/Mine/Project/LittleProjects/Light_Agent_Studio/维护区/pstack Skill 用途索引.md>) | 全部 60 个 `SKILL.md`，另列 `poteto-mode` 的 22 个 playbook | `C:/Mine/Project/Learn/pstack_translated` |

每份完整索引列出技能用途、可提取的提示词主题和源文件链接。以下表格只列优先候选；未出现的技能仍可在完整目录中查找。

## 按要写的提示词找候选

名称对应完整索引中的条目；`playbooks/…` 是 `poteto-mode` 的流程文件，不是独立 skill。

| 要补充的能力 | grill 优先候选 | pstack 优先候选 | 重点提取什么 |
| --- | --- | --- | --- |
| 任务接手、澄清目标与取舍 | `grilling`、`grill-with-docs`、`triage` 的 `AGENT-BRIEF.md` | `in-your-own-words`、`reframe` | 区分可查事实与用户决定；按依赖提问；明确目标、现状和验收。 |
| 复杂任务的拆分与推进 | `wayfinder`、`to-tickets`、`implement-spec` | `figure-it-out`、`swarm`、`playbooks/multi-phase-plan.md` | 真实阻塞关系、就绪任务、独立交付单元、结果回收。单独评估各自的自动调度部分。 |
| 整理规划与交给实现方的说明 | `to-spec`、`to-tickets`、`triage` 的 `AGENT-BRIEF.md` | `architect`、`principle-sequence-verifiable-units` | 固化已有决定、范围、接口和验收，提供下一位 Agent 所需的上下文。 |
| 设计模块、类、接口与领域模型 | `codebase-design`、`domain-modeling`、`improve-codebase-architecture` | `architect`、`principle-model-the-domain`、`principle-type-system-discipline` | 模块深度、领域术语、状态归属、类型约束、接口和可验证性。 |
| 比较设计方案、用实验消除分歧 | `codebase-design` 的 `DESIGN-IT-TWICE.md`、`prototype` | `arena`、`principle-exhaust-the-design-space`、`playbooks/prototype.md` | 形成真正不同的候选，以同一目标比较；用原型回答具体问题。 |
| 根据规划实现功能 | `implement`、`tdd`、`implement-spec` | `playbooks/feature.md`、`principle-sequence-verifiable-units`、`principle-boundary-discipline` | 小步实现、验证入口、依赖顺序、错误传播和集成。 |
| 编写有效测试、证明实际可用 | `tdd` 及 `tests.md`、`mocking.md` | `tdd`、`principle-test-behavior-not-implementation`、`principle-prove-it-works`、`create-verification-skill` | 行为断言、有效失败信号、替身边界、真实入口与可重复验证。 |
| 排查缺陷与性能问题 | `diagnosing-bugs` | `principle-fix-root-causes`、`principle-attack-the-premise`、`benchmark-checklist`、`playbooks/bug-fix.md`、`playbooks/perf-issue.md` | 精确复现、可证伪假设、根因修复、原场景回归、有效测量。 |
| 审查设计或实现 | `code-review`、`codebase-design` | `interrogate`、`blast-radius`、`principle-minimize-reader-load` | 规格与工程质量分开核对；确认影响范围；对功能缺陷提供复现证据。 |
| 重构、迁移与简化代码 | `improve-codebase-architecture`、`codebase-design`、`to-tickets` 的迁移分支 | `playbooks/refactoring.md`、`principle-laziness-protocol`、`principle-subtract-before-you-add`、`principle-migrate-callers-then-delete-legacy-apis` | 清晰职责、减少间接层、保留行为、迁移调用方。兼容策略需按 V2 当前任务选择。 |
| 派发子 Agent、组织并行工作 | `implement-spec`、`research` | `swarm`、`principle-guard-the-context-window`、`principle-separate-before-serializing-shared-state` | 自包含委托、文件指针、独立修改范围、共享状态隔离、结果核实。 |
| 跨窗口交接、恢复上下文 | `handoff`；研究 Claude 后台自动接手时再看草稿 `claude-handoff` | `recall`、`playbooks/session-pickup.md`、`playbooks/pause-safely.md` | 当前状态、下一步、已有产物指针、未决问题和恢复入口。宿主路径与 V2 交流区分别处理。 |
| 调查事实、解释现有代码与理由 | `research`、`wait-what` | `how`、`why`、`teach` | 一手来源、机制与设计理由分开取证、标明推断、按读者需要解释。 |
| 教学与持续学习 | `teach`、`scaffold-exercises` | `teach`、`reframe` | 学习动机、课程与练习、学习记录、逐步讲解和专业术语；两边的教学范围不同。 |
| 编写 skill、规则和 Agent 文档 | `writing-for-agents` 及 `SKILL-MECHANICS.md`、`retro` | `playbooks/authoring-a-skill.md`、`reflect`、`principle-encode-lessons-in-structure` | 调用入口、触发条件、按需披露、完成条件、减少重复、将机械规则变成检查。 |
| 项目接入、配置与人工设置步骤 | `setup-matt-pocock-skills`、`setup-pre-commit`、`wizard` | `setup-pstack`、`poteto-help`、`poteto-mode` | 配置如何被其他技能发现、设置流程怎样验证、哪些步骤需要人操作。具体客户端配置另行适配。 |
| 会话复盘、积累可复用经验 | `retro` | `reflect`、`automate-me`、`principle-encode-lessons-in-structure` | 从实际失败找改进点，区分提示词、导航、自动检查与一次性细节。 |

## 容易选错的入口

- **`grill-me` 与 `grilling`**：前者是主动调用的简短入口，后者承载访谈方法。提取提问规则应读后者。
- **`implement` 与 `implement-spec`**：前者串联实现、TDD 和审查；后者承担整份规格的任务图、并行执行与集成编排。不要把整套编排都归到简单实现入口。
- **`codebase-design` 与 `domain-modeling`**：前者关注软件模块和接口结构，后者关注领域语言、概念与决定的沉淀。设计技能可分别取材。
- **两个项目的 `teach`**：grill 建立跨会话的教学工作区，保存学习目标、HTML 课程和学习记录；pstack 组合 `how` 与 `why`，按用户节奏解释一项工作或子系统。按需要的教学方式选择。
- **`interrogate` 与 `grilling`**：pstack 的前者让审查者寻找可运行证明的反例，grill 的后者与用户澄清决定。它们的对象和产出不同。
- **`poteto-mode` 与 playbook**：`poteto-mode` 是原则与流程的总入口；功能开发、缺陷修复、接续会话等具体步骤在 `playbooks/`。实际目录拼写是 `poteto-mode`。

上述区别的源文件均可从两个完整索引直接打开。原项目的顺序、审批、自动提交、平台工具和模型选择也会影响执行，挑选时查看条目中的适用说明。

## 后续使用与更新

1. 先按当前要补的能力，从上表挑少量候选；再到完整索引筛选用途和适用条件。
2. 打开候选的 `SKILL.md`，继续读取它指向的相关附件。摘要用于导航，具体取材以原文为准。
3. 将方法、流程编排、工具依赖和用户决策约定分别判断。V2 的工作技能与 `manual-mode` 由用户显式组合，这一共识见 [overview](C:/Mine/Project/LittleProjects/Light_Agent_Studio/维护区/overview.md)。
4. 译本更新后重新枚举 `SKILL.md` 和 playbook，核对新增、删除及正文变化，再更新条目与整理日期。目录条目表示已收录的参考材料，不表示 V2 已安装或采纳该技能。
