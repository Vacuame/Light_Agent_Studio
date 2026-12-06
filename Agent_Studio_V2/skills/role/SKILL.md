---
name: role
description: 加载工作流的公共环境约定，了解项目公共资料和任务工作区的位置与用途。可与具体工作技能组合使用。
---

# 项目工作环境

本技能所在的 `skills/` 的上层目录是工作流根目录。下文路径均相对于工作流根目录。

## 项目公共资料

`project-knowledge/` 保存供多个任务和 Agent 共用的项目信息。

先读 `project-knowledge/project-overview.md`，了解项目概况并定位当前任务需要的资料。已经读过且仍适用的内容直接沿用，其余材料按需读取。概览尚未建立时，按当前任务查阅项目已有资料。

`project-overview.md` 保持简短，兼作资料导航，包含：

- 项目目标与主要功能。
- 技术栈与主要入口。
- 主要目录、模块及其职责。
- 其他资料的位置与适用场景。

其他公共资料按需补充，例如架构约定、模块说明、开发与验证方法。项目已有文档可直接由概览引用。

## 任务工作区

`tasks/` 直接存放顶层 handle 的工作区；子 handle 的工作区嵌套在父 handle 工作区内。

```text
tasks/
  <顶层任务>/
    task-files/
    handoff-files/
    <子任务>/
      task-files/
      handoff-files/
      ...
```

- 每个 handle 对应一个独立任务工作区；design、implement 等协作者使用所属任务工作区。
- `task-files/`：本任务共享的阶段性成果、总结和收集资料。
- `handoff-files/`：handoff 技能生成的一对一交接文档。
- 子任务存在时才有对应目录，并可按相同结构继续嵌套。
