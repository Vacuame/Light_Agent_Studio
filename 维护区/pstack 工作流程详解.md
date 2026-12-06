# pstack 工作流程详解

本报告写给负责设计和修改 Light Agent Studio 的窗口。调研对象为 Lauren Tan 的 pstack **0.15.51**，本地仓库提交 `eae858f`。前八节描述源码规定的行为，第九节给出文件导读，第十节起讨论 Studio 的设计取舍与试验。JSON 导出案例用来演示机制。此次以本地文件为依据，未运行 Cursor 云任务或真实 PR 流程。[插件清单](C:/Mine/Project/Learn/pstack/plugins/pstack/plugin.json)

**设计窗口先读什么**　如果你正在设计“每个 Developer 新开窗口”，先看第三节的新任务与接续，再看第十节的委派与回报。如果你正在决定要多少自动化，先看第五节的授权终点、第八节的宿主依赖和第十一节的试验。Studio 已有角色树、交接协议、独立审查和质量门。pstack 最能补充的部分是：上游何时值得拆分、下游将如何证明结果、证据在哪次代码变更后需要重取。这三项都可以先在现有窗口里试。[Studio 协作协议](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/collaboration-rules.md) · [Studio 质量门](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/quality-gates.md)

pstack 把一项开发工作交给**接到请求的主 Agent**。用户给目标、验收方式和交付终点；主 Agent 选流程、定设计、派工作、看证据，直到达到约定的终点。因此，“给我一份计划”“开好 PR 给我看”和“把这批改动合入主分支”是三种不同的委托。它们可以从相似的需求开始，却让 Agent 承担不同的责任。[主入口与路由规则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/SKILL.md) · [路由指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/02-poteto-mode.md)

## 一、从一句请求到一份工作清单

常用入口是 `/poteto-mode`。主 Agent 在第一条回复中复述目标和能满足目标的最小改动，判断这是什么任务，再打开对应的 **playbook**。这里的 playbook 是一份写给 Agent 执行的 Markdown 流程，里面列着步骤、触发条件和交付要求。主 Agent 把步骤复制到宿主的待办清单，执行到某一步才调用相应的 skill。目录里有 22 种预设流程，下面几种最能看出同一个入口如何分流。[主入口与路由规则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/SKILL.md) · [路由指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/02-poteto-mode.md)

| 用户意图 | 主 Agent 的选择 | 这次交付到哪里 |
| --- | --- | --- |
| “先查清楚它现在怎样工作” | Investigation，追踪实现；问及动机时还会查历史 | 给出有出处的解释或建议，只读调查在此结束 |
| “现有行为不符合预期，修好它” | Bug fix，先复现，逐步排除原因，再实施修复 | 在原来的使用入口验证修复，附证据开 PR |
| “增加一种新行为” | Feature，追踪影响、确定接口、分派实现并验证 | 提交可审阅的改动及其验证结果 |
| “跨好几个模块，先给我计划” | Multi-phase plan，写清依赖、每个 PR 的改动、可见结果和检查方法 | 交付计划并停下，待用户明确同意再实施 |
| “做完这项大迁移，我稍后看证据” | 大型或跨领域工作进入 `figure-it-out`，先为该任务设计阶段、完成条件和取证方法 | 按专门设计的流程执行，留下可复查的决定和结果 |

选择哪条路线会直接影响工作权限。例如，调查中发现了很容易修复的问题，调查流程仍要求把结论交回用户。需要实施时，再按缺陷或功能流程接手。另一方面，用户一开始就明确委托“修好并验证”，主 Agent 可以在该范围内继续推进。[只读调查流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/investigation.md) · [缺陷修复流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/bug-fix.md) · [Feature 流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/feature.md) · [多阶段计划流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) · [figure-it-out 指令](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/figure-it-out/SKILL.md)

## 二、一次功能开发，从派活到交付

假设用户给出这条任务。提示中的三句话分别解决了范围、验收和停止位置。

> 给现有导出命令增加 `--json`。默认文本输出要逐字节保持一致；用同一个样例项目证明两种模式都能工作，JSON 里的记录和源数据一致。开好 PR 后交给我审。

**第一步，主 Agent 先弄清现状。** 它会沿着“命令行参数 → 生成记录 → 格式化 → 写到终端”的实际调用路径阅读代码。这个案例需要先保留一份旧版本的文本输出作为基线。否则即使新程序能正常打印，最后也很难证明兼容性。基线是这里根据用户验收要求推导出的做法。[Feature 流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/feature.md) · [验证与交付指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/06-verify-and-ship.md)

**第二步，确定接口和数据归谁负责。** `architect` 要求先勾勒两种可行结构，比较调用方需要知道多少细节、每份状态由谁维护。例如，一种做法让文本与 JSON 共用同一组记录，只替换末端格式化；另一种让两条输出路径各自查询数据。两种做法都可能打印正确的样例，但以后加入过滤条件时，后者有两处需要同步修改。主 Agent 据现有代码和约束选择，在派活前把关键接口说清楚。[architect 指令](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/architect/SKILL.md)

**第三步，判断值得派给几个人。** Feature 流程要求回答四件事：哪些前置检查要先做；哪些工作可以独立交付；哪里会同时修改同一份状态；最小的安全拆分是什么。相互耦合的功能归一个负责人，确定共同接口后再考虑内部分工。给实现者的任务说明目标、文件范围、数据形态和成功条件。通常由主 Agent 委派写代码；若实现仍有多种合理形态，这一版 Feature 明确要求用 `arena` 比较候选。在本例中，假设公共记录结构已经选定、只剩唯一明确的接线工作，一个实现者再加独立检查就符合这种分工。若错误处理或核心结构仍有实质选择，原流程的成本就比这更高。[Feature 流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/feature.md) · [执行者指令](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/worker.md)

**第四步，主 Agent 收回实际结果。** 执行者提交改动并报告验证情况，主 Agent 仍要阅读差异、核验产物并对结论负责。在本例中，复核至少要区分三种证据。

| 要证明什么 | 能回答它的证据 | 哪种结果还不够 |
| --- | --- | --- |
| 默认行为兼容 | 相同样例上，新旧文本输出的逐字节比较结果 | 两份输出“看起来一样” |
| 新格式可消费 | 从真实命令取得输出，并用 JSON 解析器成功读取 | 只测试内部格式化函数 |
| 记录完整且含义正确 | 对照已知样例核查记录数、标识和关键字段 | JSON 合法，却恰好漏了一条记录 |

如果调查显示运行环境缺少样例，第三项就要标明证据缺口。证据能支持多大的结论，是 pstack 决定能否前进的依据。[主入口与路由规则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/SKILL.md) · [验证与交付指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/06-verify-and-ship.md)

**第五步，按授权交付。** 主 Agent 把改动整理成便于验证和审查的小提交；设计存在争议时，进入独立质询。标准 Feature 流程随后进入 Opening a PR，提供目的、范围、取舍、影响和验证证据。这个例子在 PR 可供用户审阅时完成。持续跟踪 CI、处理审查意见和最终合并，分别有后续流程和权限要求。[Feature 流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/feature.md) · [创建 PR](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/opening-a-pr.md)

## 三、一个窗口做不下，谁去哪里工作

pstack 把**工作量太大**和**主会话需要更换**当成两个问题处理。日常开发中，即使开出多个后台执行者，用户也可以只对接最初的主窗口。真正更换主窗口时，下一位协调者需要从持久记录恢复整项任务。[主入口与路由规则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/SKILL.md) · [无人值守与长期项目指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/07-overnight.md)

| 情况 | 谁继续工作 | 上下文怎样传递 |
| --- | --- | --- |
| 一项功能需要独立实现或复查 | 当前主 Agent 保留总目标，启动后台子 Agent | 交付目标、范围、文件指针、验收要求；执行者带回改动和证据 |
| 日志很多、调查范围很大 | 子 Agent 阅读原始材料，主窗口留结论 | 需要深挖时再沿文件、提交或运行记录回查 |
| 新一轮修复需要换执行者 | 通常新建子 Agent，给它原任务、后续要求、上轮报告和分支 | 旧执行者还持有难以转交的进程、未提交改动或 checkout 时，可以恢复旧执行者 |
| 用户暂停，之后从新聊天接手 | 原会话写恢复记录；新会话成为协调者 | 恢复说明、分支、提交、待办和上轮轨迹共同组成交接材料 |
| 一个项目要持续协调许多项工作 | Cursor Project 可以提供持久的协调线程，按任务分派云端执行者 | 协调线程掌握项目进度，各执行者在自己的环境和分支上交付 |

仓库通过 `worker.md` 传递执行纪律。主 Agent 启动执行者时，任务开头要明确让它先读这份文件；直接承担流程步骤的 `poteto-agent` 还会读取主技能。这样一个新上下文也知道什么算做完、出现什么情况要停、该把哪些证据交回来。模型选择和推理预算可以按实现、评判、验证等职责配置。[poteto-agent 定义](C:/Mine/Project/Learn/pstack/plugins/pstack/agents/poteto-agent.md) · [执行者指令](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/worker.md) · [环境与模型配置](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/01-setup.md)

**子 Agent、聊天和 worktree 是三个概念。** 子 Agent 是接受委派的执行者；聊天承载一段对话上下文；Git worktree 是一份独立工作目录，解决多路修改同一套文件的问题。一个后台子 Agent 可以同时有自己的上下文和 worktree，主任务仍由原聊天负责。[路由指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/02-poteto-mode.md) · [Claude Code 适配说明](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/harness/claude-code.md)

## 四、多个 Agent 如何配合

pstack 用三种技能回答不同的问题。看它们最终交回什么，比只数启动了几个 Agent 更容易理解其区别。

| 技能 | 分给执行者的工作 | 主 Agent 最终拿到什么 |
| --- | --- | --- |
| `arena` | 多个候选者独立完成同一题，在各自的位置产生候选成果 | 按事先确定的标准比较，条件允许时加入跨供应商评判，选一个基础方案，吸收其他方案有价值的部分，然后验证最终成果 |
| `swarm` | 切分互不重叠的范围，或者让多组人竞跑同一任务；也允许混合 | 按预先约定的规则收敛成一份结果表，列出通过、问题、阻塞和覆盖缺口 |
| `interrogate` | 对同一设计或改动独立寻找会让它失效的反例 | 一份可以重跑的发现清单。主 Agent 重跑证据，只保留确实违反预期的发现；该技能交付审查结果，修复另行执行 |

在导出案例中，若有几种同样合理的接口结构，可以用 `arena` 比较；要覆盖三类样例项目，可以用 `swarm` 分片；要检验“所有合法字符都能正确导出”的强断言，则适合让 `interrogate` 找具体失败输入。若某个验证者掉线，其他验证结果仍然有价值，但缺失的那类样例仍是缺口。[arena](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/arena/SKILL.md) · [swarm](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/swarm/SKILL.md) · [interrogate](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/interrogate/SKILL.md)

## 五、验证和合并之间，还有几种交付终点

pstack 将“程序能够构建”“行为确实符合要求”“当前提交的 CI 已通过”“改动已经合入主分支”分别对待。这一点在多人或多 Agent 并发时很重要：昨天有人验证过一版代码，今天分支可能已经多了一个会改变行为的提交。[验证与交付指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/06-verify-and-ship.md) · [按顺序合并](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/shipping.md)

| 用户委托 | 流程会做到哪里 |
| --- | --- |
| 给我一个可审的 PR | **Opening a PR** 整理提交、创建可审阅的 PR。开 PR 这个动作本身到此结束。 |
| 帮我看状态，或盯到可以合并 | **Babysit** 可只检查一次、只处理讨论，或持续跟到可合并。普通跟进遇到需要变基的冲突时会报告，等待负责人处理；待审批时等待审批。 |
| 这批改动你做好，我来合并 | **Autopilot-stack** 推进到各 PR 当前版本已经验证、CI 通过，再交还用户。确有前置关系的改动才叠在一起。 |
| 这批独立改动交给你做到合并 | **Autopilot-full** 为授权队列中的每个 PR 分配负责人，从实现跟到合并；主协调者安排独立于作者的验证者。合并要求适用于当前补丁的验证结论和当前版本的绿色 CI，平台强制审批仍然有效。 |
| 把已有的一叠 PR 按顺序合入 | **Shipping** 从最底层开始，只合并连续验证通过的部分。某一层缺证据，就在它之前收住；上层即使单独有通过记录也要等依赖。 |

因此，开发者说“做好了”、CI 显示绿色，以及用户要求“盯到可以合并”，各自回答的是不同问题。到了合并阶段，流程还会检查验证结论对应的补丁是否仍然相同。实际合并后要回读平台状态，以区分已经落地主分支和仅仅进入合并队列。[创建 PR](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) · [跟进 PR](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/babysit.md) · [Autopilot-stack](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) · [Autopilot-full](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/autopilot-full.md) · [按顺序合并](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/shipping.md)

## 六、无人值守的运行循环

无人值守先需要一条能判真假的**完成条件**。例如“旧解析器的调用数为零，原有样例全部通过，旧接口已经移除”。这个条件既决定 Agent 怎么验证，也决定它什么时候可以停。大型迁移或现成流程覆盖不了的工作，由 `figure-it-out` 先安排阶段、优先验证风险最大的未知项、保存改动前的基线，再进入迭代。耗时数小时的任务会先呈现范围和取舍，给用户一次检查机会。[figure-it-out 指令](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/figure-it-out/SKILL.md) · [自主迭代流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/autonomous-run.md)

每次迭代有一个简短的因果链：

1. 读取当前结果，选一个有证据支持、能验证的小改动。
2. 在真实产物上检查它是否推进完成条件。有效则保留并提交；假设落空则撤回相关改动，改变调查方向。
3. 用 `show-me-your-work` 追加一行日志，记录时间、阶段、决定、理由、证据位置和结果。错误判断用新行纠正，原记录仍可追溯。
4. 继续下一项，或等待外部事件。CI 完成、分支变化等事件可以通过监听唤醒 Agent，并用定时检查兜底；没有合适事件时按间隔检查。
5. 条件满足就交付。遇到真正死局时说明阻塞；需要用户决定的产品取舍或不可逆操作时，把问题带回给用户。

结束时，决策日志会和运行记录对照检查；日志技能还要求由另一供应商的模型复核薄弱证据、遗漏决策和风险。这样，用户回来后可以直接读“哪一步改变了方向、证据在哪里”，再决定要不要翻整段对话。宿主是否能提供相应模型和运行能力，是这一审计方式的实际前提。[自主迭代流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/autonomous-run.md) · [决策日志格式与审计](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/show-me-your-work/SKILL.md) · [无人值守与长期项目指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/07-overnight.md)

**执行者失联时怎么办。** Autopilot-full 针对云端机器可能中途消失，要求负责人尽早把工作推到自己的分支，并在主协调者能读取的位置留下决策轨迹。派活者记录子任务标识、状态，以及依据同类任务耗时判断停滞的时限。协调者定时检查有没有新提交、新记录或实际产物，区分任务正在等审批、任务只是没报进度、执行者已经失效。前者等审批，缺记录则由 owner 补齐，真正失效才换人。接替者若看到他人意外推进同一分支会停下报告，避免覆盖对方。用户叫停后，命令要传给每个 owner，各自回报位置并停止写入。这个机制用到了持久存储、分支隔离、定时唤醒和可见的执行者状态，仅复制 Markdown 无法演示完整效果。[Autopilot-full 的负责人和巡检规则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

还有一种不同的自动化：让外部事件**发起**任务。仓库附带的 Benny 是需要另行配置的 Cursor 自动化包。它可以接收 Slack 问题报告，先分流，再由后续自动化复现确认的缺陷，合适时准备小型草稿修复。它说明了三个动作各有条件：收到报告、确认缺陷、着手修改。默认插件目录里的模板本身不会监听任何频道。[Benny 自动化包说明](C:/Mine/Project/Learn/pstack/plugins/pstack/automations/benny/README.md)

## 七、暂停之后，新窗口怎样继续

用户要求暂停时，**Pause safely** 会在一个可说明的边界停下：完成或撤回当前小步，停止嵌套子任务，把尚未提交的工作记为进行中的提交，并在对话之外写一份恢复说明。说明应包含目标、已完成和已验证的内容、当前分支状态、关键文件、注意事项和恢复后的第一步；已有决策日志时可以直接引用。[暂停流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/pause-safely.md)

新窗口通过 **Session pickup** 找到这次工作的轨迹。它先读最近的消息和关键决定，再对照分支、提交、差异及待办，区分已经做了什么和仍缺什么。这样既能利用上一轮的探索，又能把影响最终交付的关键结论放回真实产物上核验。最后，它将剩余工作交给合适的流程，继续开发、交付结论或复盘失败原因。[接续流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/session-pickup.md)

这也解释了长任务最后会留下哪些东西：**待办**告诉当前协调者下一步做什么；**分支和提交**告诉接手者代码实际到了哪里；**验证产物**回答行为是否成立；**决策日志**解释为什么这样走；**恢复说明**把新会话引到正确起点。不同流程按需要产生这些材料。[主入口与路由规则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/SKILL.md) · [决策日志格式与审计](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/show-me-your-work/SKILL.md) · [暂停流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/pause-safely.md) · [接续流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/session-pickup.md)

## 八、哪些能力由插件提供，哪些来自宿主

| 能力来源 | 本地仓库能核实的内容 | 对实际运行意味着什么 |
| --- | --- | --- |
| pstack 的 Markdown 规则 | 路由、设计和委派方式、证据要求、停止条件、角色配置 | 主 Agent 读取并执行。仅拥有这些文件，不会自动产生后台进程。 |
| 插件内的可执行脚本 | 例如 GitHub PR watcher 有读取状态和判断检查结果的代码，决策日志也有写入辅助脚本 | 部分判断可以重复执行；仍需真正可访问的仓库、工具和相应权限。 |
| 项目自己的运行环境 | `create-verification-skill` 可以为项目生成启动、驱动、取证和清理步骤，并试跑一遍 | Agent 要能启动真实程序、拿到样例、观察输出，才能交出相应的行为证据。 |
| Cursor 及配套服务 | 子 Agent、云端机器、持续唤醒用的 `/loop`、事件自动化；部分 UI/CLI 控制步骤还引用配套插件 | 普通对话、可定时唤醒的任务、关掉本地机器仍继续的云任务，各自需要不同的运行条件。 |
| 其他宿主的适配 | 本地附有 Claude Code 映射，例如用本地 worktree 替代云端隔离、用命令行工具创建 PR，对 Cursor 专属自动化标出跳过 | 同一份流程文档可以复用，后台持续性、云环境和部分验证手段要按宿主核实。 |

来源见[环境与模型配置](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/01-setup.md) · [GitHub PR 状态判断脚本](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/scripts/watch-pr/policy.ts) · [验证与交付指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/06-verify-and-ship.md) · [无人值守与长期项目指南](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/guide/07-overnight.md) · [Claude Code 适配说明](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/harness/claude-code.md)。

pstack 自动化程度最高的情形，是用户能描述一个**Agent 有能力亲自检查的终点**。回到导出例子，当 Agent 能运行旧版和新版、取得相同样例、逐字节比较文本并核对 JSON 记录时，它就能自己判断继续修还是交付。相反，如果唯一的验收条件是“新格式看着顺眼”，再多子 Agent 也无法替用户决定偏好。愿意把哪部分工作交出去，最后取决于目标、取证手段和授权终点这三件事能否对上。

## 九、拆开插件读，哪些文件真的参与执行

| 设计窗口想弄清的问题 | 原项目从哪里读起 | 这层负责什么 |
| --- | --- | --- |
| 谁决定接下来做什么？ | [poteto-mode](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/SKILL.md) | 接请求的聊天持有目标与待办。遇到分支时查入口的触发条件，例如需实测的分歧进 Prototype，争议设计进 Interrogate，长程任务记录决策。 |
| 一个任务从哪里开始、在哪里停？ | [只读调查](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/investigation.md) · [多阶段计划](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) | 每份 playbook 定义一类委托的步骤和交付物。计划流程可以为解决技术未知做原型，到交出计划为止。批准计划和委托正式实现仍是两个动作。 |
| 哪些方法能被多个步骤复用？ | [architect](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/architect/SKILL.md) · [show-me-your-work](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/show-me-your-work/SKILL.md) | 方法的细节集中在各自的 skill。设计流程和故障流程都可以调用 architect。长程流程共用同一份日志格式，避免各自解释“决策”“证据”和“结果”。 |
| 什么会随委派离开主窗口？ | [子 Agent 定义](C:/Mine/Project/Learn/pstack/plugins/pstack/agents/poteto-agent.md) · [worker.md](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/worker.md) | 启动消息指定当前任务和文件路径。通用执行要求由 worker.md 提供，poteto-agent 另读主技能。由 arena、swarm 等派发的执行者按各自技能规定的类型和交付格式工作。 |
| 哪些判断适合交给程序？ | [PR 状态判定](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/scripts/watch-pr/policy.ts) · [决策日志助手](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/show-me-your-work/scripts/log.sh) | 脚本可以反复判断 CI 正在等什么、给日志补时间戳和规范字段。是否达到用户目标，以及证据能支持哪项结论，仍需执行者判断。 |

这几层也解释了为什么仓库里有很多 skill，却只要一个常用入口。文件拆分解决的是复用与按需阅读，启动几个 Agent 由具体步骤决定。Claude Code 适配甚至明确让调用者直接读取多数工作流的 `SKILL.md`。如果 Studio 只借用一个“按真实入口验证”的方法，把它接进现有测试流程就能试出价值，可以以后再决定要不要打包成宿主能发现的 skill。[Claude Code 适配](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/harness/claude-code.md) · [验证原则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/principle-prove-it-works/SKILL.md)

## 十、放进 Studio 后，具体有哪些可借鉴点

以下是对 Studio 的**设计候选**。每项先指出本地已有的能力，再说明从 pstack 补哪一步，以及引入后会增加什么成本。

### 1. 让交付终点随任务一起进窗口

Studio 已要求 Developer 在动手前提交实现计划并等待用户确认，状态文件写入与架构边界也有各自的确认规则。pstack 的额外启发是把“做到哪里停”写得足够具体。同一句“处理导出问题”，可能只委托定位原因，也可能包括修改已确认的模块并跑指定样例。启动新的 Developer 时，owner 可以把目标写成“实现并交回测试入口”，Tester 接“验证这些行为并给出关闭建议”。这样用户能看出哪个环节有权结束本窗口，谁还要接手。[Developer 职责](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/agents/developer.md) · [Tester 职责](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/agents/tester.md) · [计划流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md)

**适用边界。** 可以在现有 handoff 的“接手什么”里写一句终点，不必为每项任务增设一个流程。pstack 在主技能中对可逆工作及部分外部动作授予了较宽的自主权，worker.md 也要求执行者自行解决可逆分歧。Studio 的实现计划确认、通信文件写入确认和边界变更确认有各自的权威来源。把一句委托的终点写清，可以减少误解；放宽哪项权限仍需单独设计和决定。[pstack 自主权限](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/SKILL.md) · [Studio 协作规则](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/collaboration-rules.md)

### 2. 分窗前先找共享写入，给耦合改动一个负责人

Studio 的状态树已能让多个 Developer 分别拥有自己的 handoff 和 report。但报告分开不等于代码分开。设想两个 Developer 各拿一张单，分别做“增加导出选项”和“调整输出格式”，都得改同一个输出模型。即使使用两个 worktree，最后合在一起仍要决定哪个模型才算接口。pstack 在 Feature 派工前专门问“谁共享可变状态”，要求先尝试拆开写入目标。实在有共享约束时，由一个 owner 先把接口定住，再发可以独立验证的工作。[Feature 拆分检查](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/feature.md) · [处理共享写入的原则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md)

**可试的做法。** 让当前拆任务的 owner 在已有任务摘要中说清“谁先定接口、哪个产物可单独验、哪个文件或数据需要同一个负责人”。若参数、格式化和兼容性都由一个 Developer 做最省事，写清原因就够了。新增窗口的开销包括重复熟悉代码、合并差异和处理晚到的变更。用户或当前 owner 仍决定是否拆分，角色树负责承载决定。[Studio 任务拆分与上下级](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/collaboration-rules.md)

### 3. 给 Tester 可复跑的入口，让独立性体现在证据上

Studio 开发门已经要求 Developer 交付测试入口，测试门已检查每项验收标准。pstack 提供了把“入口”写到能冷启动的具体方法。先从仓库确定真实用户如何启动和操作产品，再列出样例、预期结果和证据位置。若反复使用，可将这些步骤做成项目内的验证说明。作者要求首次生成时亲自从启动走到清理，确认清理后仍然找得到证据；后续维护借此发现启动参数、数据或选择器已经过期。[Studio 开发门](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/gates/development-gate.md) · [Studio 测试门](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/gates/test-gate.md) · [生成验证技能](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/create-verification-skill/SKILL.md)

**可试的做法。** Developer 交出版本或可辨认的工作树状态、样例输入、用户实际使用的入口、预期现象、证据位置。Tester 独立运行，回报观察值和未覆盖项。项目固定的启动命令可在项目配置中统一维护，任务 handoff 只写本次样例和差异；一次性改动用几行说明即可。例如 JSON 能被解析只能证明格式合法，“没有漏记录”还须对照样例数据。缺少真实环境时，列出代理环境能证明的部分和剩余缺口。[Studio 项目配置模板](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/skills/templates/project-config-template.md) · [行为验证原则](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/principle-test-behavior-not-implementation/SKILL.md)

### 4. 分清设计质询、结论复核和行为测试

pstack 的 interrogate 给每个质询者同一意图，要求提供失败命令、实际与预期输出。主 Agent 重跑能证明的发现，合并同源问题，然后交付发现。Studio 已有两类只读子 Agent：Challenger 检查前提、既有机制和最小性，Reviewer 针对给定结论寻找反证。Tester 才负责行为验收。若要借鉴，可在“已经出现可运行的失败样例”时请 Reviewer 核查证据与结论的关系，由 Tester 在真实入口复现。尚无实现的设计可先由 Challenger 检查代码和约束；运行能力不足的情况下可以明确写“依据不足”。[pstack interrogate](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/interrogate/SKILL.md) · [Studio 设计质询](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/skills/challenge-design.md) · [Studio Reviewer](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/agents/reviewer.md)

**取舍。** pstack 的质询者会在独立 worktree 里构造复现，Studio 的只读质询角色不能承担写探针的动作。如果一个设计问题值得原型验证，设计窗口可以把原型明确交给具有相应权限的执行者，把结果作为质询输入。照搬每次多模型竞赛会增加开窗、等待和综合候选的成本。在两种形态真实可行、接口选择代价较高时，可以先用一次同题双方案比较验证收益。[pstack 原型流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/prototype.md) · [Studio 质询请求](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/skills/request-challenge.md)

### 5. 接续时区分“历史上做过什么”和“当前版本仍成立什么”

Session pickup 对既有轨迹赋予很高权重，要求接手者从原分支、提交和待办恢复进度，避免从头重复调查，同时在真实产物上验证影响原目标的继承结论。Studio 对 handoff 的信任粒度更细：事实待核实，方案是建议，边界约束继续有效。两者可以并用。上一轮已经选择方案 A 是历史事实；当时用样例 B 证明通过，只能直接佐证当时检查的版本。新的 Developer 可以沿用选择记录，核对当前代码、样例和运行条件，集中复跑受变化影响的验收项。[pstack 接续](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/session-pickup.md) · [Studio 交接信任规则](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/collaboration-rules.md)

**取舍。** 长任务可在已有结论旁记录证据指针、适用版本、未验证项和恢复第一步。省去再次探索决策历史的时间，同时给接手者留出核实关键事实的依据。pstack 的暂停流程默认做 WIP 提交，长程流程还可能提交、推送决策日志；Studio 的自动护栏倾向由用户手动提交，状态写入另有确认机制。会话续接可以先只读现有证据，在获准的 handoff/report 中加指针，或在对话中交回摘要。报告的 `PASS` 仍只涵盖本工作区和对应检查对象。[pstack 暂停流程](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/poteto-mode/playbooks/pause-safely.md) · [Studio 自动护栏](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/automation-guards.md)

### 6. 长任务的记录只写改变了决定的证据

在 pstack 的 show-me-your-work 中，一行决策记录回答“此刻做了什么选择、为什么、哪份证据支持、结果怎样”。发现误判就追加纠正，并保留原决定以便解释转向。日志默认是本地工作材料；值得让审阅者一同核查的大任务才提交。swarm 则会剔除缺指定版本或测量方法的回报，重派一次仍然缺失就列为覆盖缺口。这两处都体现了同一习惯：把没有证据的那一段显式交出来。[决策日志](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/show-me-your-work/SKILL.md) · [swarm 汇总](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/swarm/SKILL.md)

**可试的做法。** 只有跨窗口且确实出现方向变化时，才在已获准的 report 中加“原假设、推翻它的证据、现方案”三行。普通修改继续使用原报告。跨任务共享一张自动追加的表会引入写权限、并发、保留期限和检索成本。先观察上游是否能凭三行解释这次返工，再决定独立日志是否值得维护。[Studio 回报协议](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/collaboration-rules.md)

## 十一、供设计窗口选择的三个试验

这些试验可以逐个选用。这里的成功条件是设计建议，尚未在 Studio 中实测。为了判断改动是否值得，适合先取一个近期同类交接作对照，记录原本要追问什么、重做哪一步。业务数据、测试命令和平台适配都归具体项目维护。

| 候选试验 | 最小改动与参与者 | 在哪种情况下算有帮助 | 成本或停止条件 |
| --- | --- | --- | --- |
| A．单 Developer 交给独立 Tester | 沿用已批准的模块与现有交接。在测试入口旁加本次版本、样例、预期和证据位置。Tester 在新窗口从文档进入，并从同一入口核对输出。 | Tester 无需口头补充即可复跑；故意少一条记录的样例能被发现；缺运行环境时能说清哪项未证实。 | 若大量重复项目启动步骤，先改用项目配置的指针。简单任务无需新增文件。 |
| B．两条可能重叠的实现任务 | owner 在拆分前点名共同接口或写入目标，再比较“一个 Developer 完成”与“接口确定后分给两个窗口”。比较时只选择一个方案实际执行。 | 每个独立窗口有可单独验收的产物，共享接口有确定负责人。复盘实际返工、等上游次数与额外交接量。 | 两个窗口都得改同一数据模型，且难以独立验收时，可以直接合为一项。并行数本身不衡量收益。 |
| C．中途换 Developer，保留可用证据 | 拿一项已有中间结果的任务，对话或经许可的 handoff 提供原目标、工作树状态、证据、风险和下一步。新窗口比对基线，对受影响项重新验证。 | 接手者能说明哪项已验、哪项随版本过期、接下来要做什么。原设计的边界仍然可追溯。 | 若分支或样例已经找不到，明确列出缺口，只重建必要证据。若只适用于少数长任务，就保留为接续时的可选写法。 |

**优先顺序建议。** A 可以直接检查现有开发门到测试门之间有没有信息断点。B 适合主要成本在重复开窗和共享接口返工的团队。C 适合优先解决中断、换窗、旧结论难复核的问题。自动跟 PR、合并、启动云端执行者及跨供应商评审会改变运行环境或授权范围，宜各自作为独立议题评估。以上任一试验均可先用手动开窗完成。[Studio 开发门](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/gates/development-gate.md) · [Studio 测试门](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/gates/test-gate.md) · [pstack 宿主适配](C:/Mine/Project/Learn/pstack/plugins/pstack/docs/harness/claude-code.md)

## 十二、修改工作流自身时，怎样判断一条新规则值得留下

pstack 还把用户反复纠正 Agent 的经历当作维护材料。三个 skill 分别处理三种不同的问题。

| 原项目的方法 | 设计窗口怎样借用 |
| --- | --- |
| `reflect` 从一次会话找出以后还会遇到的问题，定位到实际使用的 skill，先查它是否已经写清，再把候选修改给用户看。[原始步骤](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/reflect/SKILL.md) | 遇到一次失败，先回读原交接和下游产物，指出究竟哪一步会因拟议改动而改变。若现有规则已写清，调查当时有没有读到它。 |
| `correct` 把反复发生的错误归类，优先尝试改变结构、类型或自动检查，并拿曾经出错的实例证明新检查能抓住它。[原始步骤](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/correct/SKILL.md) | 假设两个角色反复引用不同版本的同一份验收标准，先找出两份副本为何同时成为依据。让两端引用同一正式产物，可能比在两个角色说明里各加一段提醒更有效。 |
| `no-prose` 在适当的任务上对照长短指令，用独立的新会话执行相同样例，隐藏条件后按产物打分，并核对执行者到底读了哪些文档。[对照试验](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/no-prose/SKILL.md) | 针对有争议的新增交接字段，可以把同一任务各交给一个新 Developer，只改变有无该字段，让 Tester 比较哪份产物能复跑。一次比较可以暴露问题；决定推广时再用不同任务复验。 |

Studio 已把框架变更的影响分析、确认和质量门交给 Administrator。设计窗口可以把“观察到的失败、改动应产生的差异、用哪个旧样例验证”作为提案交过去。这些是选择改动的依据，不会自动触发修改。[Studio 系统维护流程](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/skills/update-agent-system.md)

## 两份报告的同一案例 · 证明“原上级窗口确实处理了报告”

维护区的目标是用户说一次“可以汇报了”后可以离开，下级写报告，原上级窗口读完并留下回应或待裁决的问题。grill-me 的方法可以帮助用户定下授权范围与失败后的选择。接下来借 pstack 的方法，把一句验收标准拆成能够逐项检查的事实。以下为候选试验，维护区记录的端到端过程仍待验证。[目标与验证现状](C:/Mine/Project/LittleProjects/Light_Agent_Studio/维护区/overview.md:7) · [接读 grill-me 报告](<C:/Mine/Project/LittleProjects/Light_Agent_Studio/维护区/grill-me 机制与流程解析.md>)

| 设计窗口要验证什么 | 一次授权试验可以观察什么 | 失败时如何解释 |
| --- | --- | --- |
| 是指定上级在处理 | 记录目标线程，核对实际回应来自同一个既有线程 | 临时子 Agent 即使准确复述了报告，也只能证明它能读文件 |
| 上级看到了这次报告，并采取了预期动作 | 在报告里放一个具体待裁决问题，观察上级是否引用对应事实、给出决定，或说明还需用户判断什么 | 通知已发送、文件已存在、收到“知道了”，都只能证明其中某一步 |
| 中断后允许安全继续 | 模拟“上级已经处理，发送方还没收到结果”时恢复，检查同一版本的报告是否被重复处理或触发两次派活 | 若连上级是否处理过都查不到，恢复结果应标为待核实；是否再次通知取决于已约定的规则 |
| 本次完成条件由谁判断 | 对照发起授权、目标线程、报告版本与上级回应。下级可以给出这一轮交付的证据，任务 owner 再判断对整个任务有何影响 | 下级完成回报与顶层任务关闭各自需要不同的事实 |

pstack 的运行证据和幂等原则支撑这里的试验设计。**能否唤醒指定的既有线程**仍需在选定宿主上单独验证。最小试验只需一对已授权的测试窗口、一份报告和一次中断重试。若这条链走不通，结果应指明断在定位、送达、读取还是处理，方便设计窗口决定先改哪一层。[真实产物验证](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/principle-prove-it-works/SKILL.md) · [重试与幂等](C:/Mine/Project/Learn/pstack/plugins/pstack/skills/principle-make-operations-idempotent/SKILL.md) · [Studio 的回报规则](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/collaboration-rules.md:114)
