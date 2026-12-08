# Agent Studio V2

以 **skill 组合**组织 Agent 工作，参考了 grill-me 与 pstack。用户掌握方向、关键取舍和独立窗口之间的交接；Agent 在委托范围内调查、设计、实现、派发子 Agent 和验证结果。

当前为初版，适合从小任务开始试用。

## 安装

以 Codex 的项目级安装为例：

1. 将本工作流 `skills/` 下的内容复制到目标项目的 `.agents/skills/`，保留分类目录和技能配套文件。
2. 更新旧版时，核对已迁移的技能，避免旧目录与新目录同时保留同名技能；保留项目自己的其他技能与任务资料。
3. 在目标项目中打开 Agent，确认技能列表能找到 `handle`、`design`、`role` 等入口。新技能未出现时可重启客户端。

Codex 的项目技能目录及发现方式见[官方说明](https://learn.chatgpt.com/docs/build-skills#where-to-save-skills)。其他宿主按其技能安装约定接入，并检查技能发现、子 Agent 和消息工具的支持情况。

`_tasks/` 用于整理角色型技能，`_workflow-maintain/` 用于整理工作流维护技能。调用时使用技能名，例如 `design`，不带分类目录名。

## 组合使用

一次委托可以组合三类能力：

| 组成 | 作用 |
| --- | --- |
| `manual-mode` | 与用户讨论、逐步决策，按已确认方向推进。 |
| `role` | 加载项目公共资料与任务工作区的环境约定。 |
| `handle`、`design`、`implement` 等 | 指定当前承担的工作职责。 |

本文用 `/技能名` 表示调用相应技能；实际使用宿主支持的技能入口。Codex CLI、IDE 可通过 `$技能名` 引用，或用 `/skills` 选择技能，见[调用说明](https://learn.chatgpt.com/docs/build-skills#how-codex-uses-skills)。

| 使用场景 | 示例 |
| --- | --- |
| 接手一个任务，共同讨论并推进 | `/manual-mode /role /handle 帮我完成文件导出功能。` |
| 专门讨论设计 | `/manual-mode /role /design 设计文件导出模块，先确定接口和验收标准。` |
| 根据已确认规划实现 | `/manual-mode /role /implement 根据这份规划完成实现。` |
| 在旁边咨询、比较想法 | `/discuss 这里使用事件还是直接调用更合适？` |

`manual-mode` 和 `role` 均按需使用。无需逐步讨论时可省略 `manual-mode`；临时小任务不需要项目环境约定时可省略 `role`。具体工作始终以当前委托的范围为准。

`manual-mode` 持续到用户要求退出。开启它仍可在授权范围内自动调查、创建子 Agent 和检查结果，需要用户决定的问题由当前会话带回来。

## 技能用途

| 技能 | 用途 |
| --- | --- |
| `handle` | 负责一个独立任务的接手、拆分、推进和收尾；可以自行调用专业技能，也可以委派。 |
| `design` | 系统、模块和接口设计，制定实施计划；仅做设计与规划。 |
| `implement` | 按规划实现，完成测试、集成、验证和审查修复。 |
| `discuss` | 围绕当前问题讨论、解释、比较与检验观点。 |
| `interrogate` | 质询方案、计划或变更，查找反例、前提漏洞和不必要的复杂度。 |
| `code-review` | 从工程规范和规格符合度两个维度审查代码。 |
| `how` / `why` | 分别调查系统如何运作、既有设计为何形成。 |
| `grill-me` / `grilling` | 前者是深入访谈入口，后者提供按决策依赖推进访谈的方法。 |
| `spawn-agent` | 创建子 Agent，传入技能名与任务；持续参与项目者按需先加载 `role`。 |
| `handoff` | 为明确接手者生成一对一交接文档，并按授权尝试通知。 |
| `report` | 将已有讨论、调查或阶段成果整理为参考报告。 |
| `teach` | 围绕学习目标组织课程、练习和学习记录。 |
| `writing-for-agents` | 编写、维护技能及其他供 Agent 阅读的文档。 |

角色型技能可用于窗口，也可用于子 Agent；具体创建哪些角色，由当前委托与调用方的职责决定。

## 工作区

**`skills/` 的上层目录就是工作流根目录。** 以安装在 `.agents/skills/` 为例：

```text
项目/
  .agents/                         # 工作流根目录
    skills/
      _tasks/
      _workflow-maintain/
      role/
      ...
    project-knowledge/
      project-overview.md
      ...
    tasks/
      <顶层任务>/
        task-files/
        handoff-files/
        <子任务>/
          task-files/
          handoff-files/
```

- `project-knowledge/` 保存项目公共资料。`project-overview.md` 简述目标、技术栈、主要入口和模块职责，并索引其他资料；其余内容按需读取。尚无概览时，Agent 按任务查阅已有项目资料。
- `tasks/` 直接存放顶层 handle 的工作区。每个子 handle 在父工作区下有独立子目录；design、implement 等普通协作者共享所属任务工作区。
- `task-files/` 保存任务内共享的设计稿、阶段成果、总结和收集资料。
- `handoff-files/` 保存面向明确接手者的一对一交接材料，例如专供实现方接手的设计说明。

文件按内容命名，已有材料优先引用。新任务由 handle 建立工作区；接续任务时给出已有工作区和相关材料位置。

## 一条常见流程

1. 用 `/manual-mode /role /handle` 接手任务，讨论目标、边界和完成条件。
2. handle 自行调用 `design`，或派设计子 Agent。需要深入与你讨论时，也可以由你另开设计窗口。design 按需调用 `how`、`why`，复杂、有争议或影响较大的设计会安排独立质询。
3. 你确认方案后，交给 `implement`。同一 handle 可以继续承担实现，也可以委派子 Agent；实现过程按需要组织测试和代码审查，核对发现后修复并验证。
4. 实现遇到影响设计的缺口时，带着依据反馈给设计方或负责人，再处理受影响的部分。

需要换到独立窗口时，由你创建窗口，并主动要求或授权 `handoff`：说明接手窗口、交接事项及所属任务。通知能力可用时发送阅读提醒；不可用时，你把生成的提醒转发给接手窗口。新窗口可这样开始：

```text
/manual-mode /role /implement 读取这份交接文档：<交接文件路径>，按其中的规划接手实现。
```

`handoff` 不创建窗口或子 Agent。只想留存结论供参考时，使用 `report`；报告本身不代表派工或交接已经完成。

