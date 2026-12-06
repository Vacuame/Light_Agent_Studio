# Claude Code Game Studios：角色、任务与游戏交付

**阅读范围**　2026 年 12 月 5 日，基于本地模板 1.3.0，Git 提交 `abc0de7`。本文分析这一版的角色文件、编排技能、配置和协作协议。格挡示例取自仓库提供的任务类型，具体的手感取舍用于解释机制。本文未实际生成或试玩游戏，也未追溯你最初参考的历史版本。[版本与配置](C:/Mine/Project/Learn/Claude-Code-Game-Studios/project.yaml) · [项目说明](C:/Mine/Project/Learn/Claude-Code-Game-Studios/README.md)

这个项目把一家游戏工作室的分工写进了 Claude Code。它最值得研究的地方，是把“做出正确的游戏功能”拆成了几种需要不同证据的判断：设计师说明玩家应该体验到什么，程序员说明系统怎样实现，QA 说明哪些行为已被验证，制作人协调范围与进度，玩家上手回答体验究竟如何。仓库定义了 49 个岗位，但一次小改动可能只需要其中一个。**岗位种类、任务拆法、实际启动的 Agent 数量，是三件可以分别决定的事。** [岗位名册](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/agent-roster.md) · [战斗团队流程](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/team-combat/SKILL.md) · [项目说明](C:/Mine/Project/Learn/Claude-Code-Game-Studios/README.md)

## 一、从哪里开始做游戏

模板为两种处境准备了入口。一种是“我还不知道这个想法玩起来怎么样”，另一种是“游戏值得继续做，接下来要协调不同系统和工种”。同一个项目可以先走前者，等出现真实的协作成本，再进入后者。[项目说明](C:/Mine/Project/Learn/Claude-Code-Game-Studios/README.md) · [项目工作流指南](C:/Mine/Project/Learn/Claude-Code-Game-Studios/docs/WORKFLOW-GUIDE.md)

| 情境 | 典型路径 | 人在什么时候介入 |
| --- | --- | --- |
| 有点子，想尽快玩到 | `/prototype` 按游戏类型问一轮问题 → 写一页 `design/game-brief.md` → 经确认后生成浏览器原型 → 用脚本操作和截图核查 → 交给人试玩 | 人先判断简报是否表达了想法，再从试玩中决定保留、调参、修改或继续扩展 |
| 确定要做长期项目 | 将概念拆成系统 → 按系统写游戏设计文档 → 定总体架构与重要技术决策 → 拆 Epic 和 Story → 实现、评审、验收 | 人能在规则定稿、架构取舍、范围变化和 Story 关闭时表达决定，具体确认频率由配置与技能规定 |
| 已有项目，要增加一个跨工种功能 | 按规模写系统设计或快速设计 → 评估对既有系统的影响 → 用 `/team-combat`、`/team-ui` 等技能组织有关岗位 | 人可以围绕正在变化的领域作决定，例如先定格挡规则，等第一版可玩后再调整反馈节奏 |

当前版本默认选择轻量路径。一个已经长成 Web 项目的游戏，可以一次会话做一个功能；使用者要求时才引入正式 Story。浏览器脚本可以证明游戏打开了、输入有响应、在已检查的画面中未发现明显布局错误。原型交接卡还会明确记录有没有人实际玩过，因为前面这些检查无法替玩家判断“玩完第一分钟，还想不想继续”。[项目说明](C:/Mine/Project/Learn/Claude-Code-Game-Studios/README.md)

## 二、角色是怎样定义的

岗位文件同时描述职责、输入、输出、工具和越界时应找谁。下面这张表用同一个战斗系统说明各层关心的问题。它展示的是职责，实际运行会根据配置选择参与者。[岗位名册](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/agent-roster.md) · [委派与协商规则](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/coordination-rules.md)

| 层级 | 代表岗位 | 交给它判断的问题 |
| --- | --- | --- |
| 领导层 | 创意总监、技术总监、制作人 | 创意总监判断战斗方向是否符合核心体验；技术总监负责跨系统架构、接口、性能预算和技术风险；制作人协调依赖、工期和范围 |
| 部门负责人 | 游戏设计师、主程序、美术总监、音频总监、QA 负责人等 | 将总体方向变成部门可以执行和审查的标准，例如格挡的机制规则、战斗模块的接口、命中反馈的声音语言 |
| 执行专家 | 玩法程序员、AI 程序员、技术美术、音效设计师、测试员等 | 在指定范围内交付代码、资源、事件说明或测试证据，对发现的缺口和偏离作出回报 |
| 按引擎选择的专家 | Unreal、Unity、Godot 专家及其子专业 | 核对目标引擎版本下的惯用结构和 API。例如在 Unreal 项目中，能力系统、网络复制和 UI 可以各有相应专家 |

技术总监是理解这套角色思想的好例子。它会定义跨系统接口、评估中间件、分配性能预算，也要问一个决定是否正确、可维护、可逆。创意方向有分歧时要找创意总监；排期属于制作人；玩法代码交给程序侧。**一个角色的实际边界，往往在它遇到哪类问题需要请别人接手时最清楚。** [技术总监职责](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/agents/technical-director.md)

这套组织具有明确的纵向层级。复杂决策按领导、负责人、专家委派；同级可以咨询，出现跨域分歧则向共同上级升级。设计变更同时影响多个部门时，由制作人协调传播。因此，岗位图可以画成树形骨架，而某个具体功能的协作图还会有横向联系与汇合点。[委派与协商规则](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/coordination-rules.md)

## 三、跟着一次近战格挡，看角色怎样配合

仓库给 `/team-combat` 举的例子之一就是近战招架。下面按该技能的六个阶段展开完整团队的做法。为了看清权责，可以一直带着一个问题读下去：**如果按下格挡和受到攻击恰好发生在同一帧，谁应该决定结果？** [战斗团队流程](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/team-combat/SKILL.md)

| 阶段 | 实际工作 | 交给下一步的东西 |
| --- | --- | --- |
| 1. 设计机制 | 游戏设计师明确玩家体验、判定时机、边界情况、可调参数和验收条件。若现有规则没有规定同帧结果，这里就能把选择交给用户讨论 | 先形成战斗设计草案；需要正式游戏设计文档时，经相应写入确认后保存到 `design/gdd/` |
| 2. 定实现结构 | 玩法程序员梳理输入、命中与状态变化的接口，涉及敌人反应时纳入 AI 侧。按配置由引擎侧复核设计 | 架构草图、相关文件和接口说明；引擎检查跳过时标出原因 |
| 3. 分工实现 | 玩法程序员写判定逻辑；涉及敌人时由 AI 程序员处理反应；技术美术制作视觉反馈；音效设计师列音频事件和混音要求 | 各自约定的代码、资源或事件清单。独立部分可并行，需要共同接口的部分等接口定下再动 |
| 4. 集成 | 把判定结果接到敌人反应、画面和声音，暴露可调参数，核对与既有战斗系统的配合 | 一个能实际操作的格挡机制。即使各部分单测通过，仍可能出现“判定成功却播放受击反馈”的集成问题 |
| 5. 验证 | QA 从验收条件推导用例，检查已记录的边界和性能影响；工作室规模配置还要求主动寻找能让功能失效的反例 | 测试用例、已发现的问题和证据 |
| 6. 汇总 | 主会话收集各岗位结果，说明完成、仍需修改或阻塞，把遗留问题指给负责人 | 交给用户的状态报告。此阶段采用对话汇报，前面约定落盘的产物各有位置 |

同帧问题贯穿了三个岗位。**判谁赢是玩法决定；让输入、命中和动画遵循同一个结果，是工程责任；证明游戏在临界帧确实给出这个结果，是验收责任。** 如果最后玩起来不舒服，回到设计侧改规则是合理的；如果规则写得清楚、画面却表现相反，问题应该回到实现或集成侧。角色边界在这里直接缩短了返工路径。[游戏设计师职责](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/agents/game-designer.md) · [玩法程序员职责](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/agents/gameplay-programmer.md) · [战斗团队流程](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/team-combat/SKILL.md)

并行规模也有明确开关。`team.size: individual` 是默认值，该流程主要由玩法程序员承担，确有 AI 工作时才加派 AI 程序员；`small` 才展开完整团队；`studio` 在其上增加引擎子专家和对抗性 QA。流程要求在开工前说明本轮会实际启动哪些角色、其余职责通过谁处理。读到一张列有六七个岗位的流程图，并不代表每次运行都要开出相同数量的上下文。[战斗团队流程](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/team-combat/SKILL.md)

## 四、子 Agent 怎样交接，人能看到多少细节

**默认执行方式是一个主会话协调多个子 Agent。** 主会话调用 Claude Code 的 Agent 工具；工作可以串行，也可以在输入独立时并行。子 Agent 把结果交回父会话。仓库另有实验性的 Agent Teams，适合让多个独立会话围绕共享任务表长期并行，需要显式启用。它适用的典型情形是不同团队分别负责不会同时修改相同文件的子系统。[委派与协商规则](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/coordination-rules.md) · [独立会话团队](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/agent-teams.md)

战斗团队为每次委派约定了回报格式。派工时指明完整产物写到哪里；执行者回来只报路径、至多五条关键决定，以及阻塞或疑虑。对于代码和资源，执行者先报拟修改的文件集合，按该流程的写入规则获得授权。主会话还要检查承诺的产物确实在目录里；文件缺失就不能凭流畅的总结把该阶段判为完成。这样既缩短了父会话要读的内容，又保留了追查工作的入口。[战斗团队流程](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/team-combat/SKILL.md) · [宿主钩子说明](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/hooks-reference.md)

正式 Story 有另一套更适合单项开发的交接。这里的 **Story** 指一项边界明确、可验收的开发任务。`/dev-story` 按类型选择玩法、UI、AI、网络或引擎程序员；纯配置改动可以直接处理。执行简报给出 Story、验收标准、范围、有关技术决策、文件和测试要求。程序员回报后，再按引擎配置核查 API 使用。调用者从真实产物中核对执行结果。[开发一个 Story](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/dev-story/SKILL.md)

Story 验收时，谁该管细节有一条很具体的判据：**规格没写、执行者自行决定，而且玩家能察觉，或后续 Story 必须与它保持一致。** 程序员须报告这样的选择并指出位置；例如配置中新增的格挡时长、同帧事件优先级或界面提示词。关闭流程把改动和原设计逐项对照，在所有自动化档位都让用户选择保留或修改。内部代码布局和命名由开发者掌握。实现报告、用户同意关闭这条 Story、项目进入下一阶段，是三次不同的判断。`/dev-story` 和 `/story-done` 各由人显式启动；采用阶段门的项目另由 `/gate-check` 处理阶段推进。[开发一个 Story](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/dev-story/SKILL.md) · [验收时如何筛选细节](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/story-done/SKILL.md) · [阶段推进条件](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/gate-check/references/6-update-stage.md)

以格挡为例，有三种不同的介入价值。这是从机制推导出的使用判断：

- **值得在设计时决定。** 同帧格挡是否优先，会改变玩家对公平性的理解，也决定程序和 QA 各自应该实现、验证什么。
- **值得亲自试，再定数值。** 完美格挡窗口选 120 毫秒还是 180 毫秒，可以先做成可调参数，让人体验后再决定。知道默认值和改动位置，比事前猜一个数字更有用。
- **通常交给执行者。** 在既定接口内怎样命名私有函数、怎样复用现有事件，开发者可以自行处理。一旦局部选择开始改变公共接口、联网行为或存档格式，就出现了应当向上反馈的理由。

## 五、流程有多重，用户有多少控制权

这两个问题在配置中可以各自回答。简短的原型也可能需要频繁听取创作者意见；文档要求很高的项目，也可以允许 Agent 自动处理次要决定。[版本与配置](C:/Mine/Project/Learn/Claude-Code-Game-Studios/project.yaml) · [自动化与确认模式](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/automation-modes.md) · [流程档位](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/workflow-modes.md)

| 设置 | 它控制的事 |
| --- | --- |
| `modes.rigor` | 总体严谨程度，默认 `minimal`，另有 `standard` 和 `full`。它为文档要求、QA、评审、团队规模等提供一组相关默认值，也允许针对特定系统提高要求 |
| `modes.workflow` | 制作前需要哪些设计产物。轻量档可以用一页简报；标准档要求系统设计文档的核心章节；完整档进一步要求玩家体验、公式、调参等完整内容 |
| `modes.review_mode` | 哪些总监或负责人评审实际启动。轻量配置通常使用 `solo`；提高评审档位，可以在阶段转换或具体产物处引入专业评审 |
| `modes.automation` | 用户在什么节点作决定。默认 `collaborative` 按提问、选项、决定、草稿、确认推进；`guided` 让次要问题自行推进；`autonomous` 记录选择，并保留配置中必须发问的类别。具体技能另有明确的人为触发点 |

例如，只想认真审查战斗系统，可以单独提高该系统的设计文档要求。想减少日常写作中的停顿，则调整自动化模式。前者解决“交付物必须多完整”，后者解决“这次决定是否要等人”。而一个子 Agent 能否自行写入，还要看被委派的路径、文件类型和该技能具体的授权规则。[流程档位](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/workflow-modes.md) · [阶段与岗位评审](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/director-gates.md) · [自动化与确认模式](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/automation-modes.md) · [战斗团队流程](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/team-combat/SKILL.md)

## 六、一项工作结束后，什么会留下来

| 材料 | 解决下一位接手者的什么问题 |
| --- | --- |
| 游戏简报、分系统 GDD（游戏设计文档） | 玩家体验、规则与边界是怎样决定的；应当对什么行为负责 |
| 架构决策记录（ADR）与技术要求登记表 | 跨系统约束是什么；谁依赖它；改动是否需要重新讨论 |
| Epic、Story、验收记录和 QA 证据 | 哪部分已经交付，具体检查过什么，哪些偏离是人明确接受的 |
| `production/session-state/active.md` | 当前正在做什么、阻塞在哪里、下一步从哪里恢复；上下文压缩、重开或崩溃后可读回其中的检查点 |

模板还把部分约定做成了工具。例如，SubagentStop 钩子可以在承诺的产物缺失时发出警告；会话开始钩子恢复进度；部分提交检查能检查设计文档或数据文件。仓库里的 `studio-tests/` 则专门检验角色和技能本身是否符合约定，游戏代码的测试另有自己的对象。对于“文件存在”“数据格式正确”和“游戏体验达标”三类问题，工作室分别使用文件检查、脚本和实际试玩来提供证据。[上下文恢复规则](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/context-management.md) · [宿主钩子说明](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/hooks-reference.md) · [工作室自身的测试](C:/Mine/Project/Learn/Claude-Code-Game-Studios/studio-tests/README.md) · [验收并关闭 Story](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/story-done/SKILL.md)

项目自己披露的实证范围也值得保留。README 报告，三个游戏点子的盲评中，提问后生成的简报三次都获选；用两类简报做出的六个游戏，测试者都愿意拿来继续开发，因此游戏成品在这个评价上打平。另有一个项目推进了六条 Story。作者同时说明，引擎路线和深入单个系统的设计文档路线尚无同等级别的验证。这能帮助读者区分“仓库把流程写得很完整”和“这种组织方式已经在长期游戏制作中证明有效”这两项主张。[项目说明](C:/Mine/Project/Learn/Claude-Code-Game-Studios/README.md)

## 七、它和你的 Light Agent Studio 之间，哪些东西延续了

按你讲的起点，你最早是为了做游戏而参考这套工作室，后来才把角色抽象成通用软件工程岗位。你的例子很准确：**“负责战斗架构的技术总监”和“负责战斗架构的 Architect”在这次任务里代表几乎同一种节点。** 二者都承担总体结构、模块边界、依赖关系和技术风险。技术总监还带着帧预算、引擎选型等游戏知识；Architect 把职责保留下来，换一个项目也能使用。这是职责映射，具体审批权限仍由各自项目的规则决定。[技术总监职责](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/agents/technical-director.md) · [Light Agent Studio 的 Architect](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/agents/architect.md)

| 比较维度 | Claude Code Game Studios | Light Agent Studio |
| --- | --- | --- |
| 一个节点代表什么 | 某种专业职责在本次任务中的承担者，例如负责格挡实现的玩法程序员 | 同样是职责与具体任务的组合，例如负责格挡实现的 Developer |
| 组织的树形从哪来 | 有预设的领导层、部门负责人和专家层级；复杂决策据此委派和升级。同一功能又可以跨部门拉人 | 用户或当前任务负责人按这次任务安排上下级。工作区的嵌套、并列或旁支，把关系具体记录在目录中 |
| 谁开执行上下文 | 通常由主会话按技能派生子 Agent；另有可选的多独立会话协作 | 按你的使用方式，每项开发任务开一个新 Developer 窗口，用户可以直接回到那个窗口深入讨论 |
| 交接靠什么 | 团队技能的专项简报、按路径存放的产物、子 Agent 回报、Story 与会话检查点 | 给接手方的 `handoff.md`、执行方自己的 `report.md`、任务总览与经确认的项目产物 |

资料可对照[委派与协商规则](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/coordination-rules.md) · [战斗团队流程](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/skills/team-combat/SKILL.md) · [上下文恢复规则](C:/Mine/Project/Learn/Claude-Code-Game-Studios/.claude/docs/context-management.md)和[Light Agent Studio 的工作区与交接规则](C:/Mine/Project/LittleProjects/Light_Agent_Studio/Agent_Studio/rules/collaboration-rules.md)。

**两者共同的组织思想，是让一个有边界的角色对一项具体任务负责。** 你的抽象主要发生在两个地方：岗位可以跨游戏、工具和一般软件复用；每次委派形成的树，可以由人通过独立窗口和文件直接进入。前一个选择回答“这个人应该管什么”，后一个选择回答“当结果值得追问时，我从哪里继续和负责的人谈”。
