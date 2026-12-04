# T3 Code 与 Agent Studio

2026-12-04 记录，供维护窗口讨论。

## 本机核验

- Windows 桌面进程 `T3 Code (Beta)` 正在运行，可执行文件版本和随附 CLI 均为 `0.1.13`。核对时，官方仓库的 Latest 也指向 [v0.1.13](https://github.com/pingdotgg/t3code/releases/tag/v0.1.13)。
- 当前 PowerShell 可找到 `codex` 和 `claude`。通过 `%USERPROFILE%\.t3\bin\t3.cmd` 的本机帮助确认有 `thread start/send/show`、`workflow list/start/questions/signal` 等命令。
- 只读查询 `workflow list --json` 时，CLI 报告默认数据目录对应的服务未运行。桌面进程存在，Labs 开关、provider 登录和端到端委派尚待实际验证。

## 与维护讨论相关的能力

- T3 内部的父线程可以通过 `delegate_task` 将任务交给另一个 provider 或模型，可选独立 Git worktree。T3 委派的子线程有自己的输入框。Codex、Claude 等自行启动的原生子 Agent 在 T3 界面只读，通过父线程沟通。[子 Agent 文档](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/subagents.md)
- 输入框中 `@` 引用另一线程时，对方的历史按需读取。跨 provider 移交受上下文预算约束，原始工具状态、推理记录和附件不随之转移。[消息与上下文](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/composer.md) · [跨会话移交](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/portable-handoffs.md)
- Labs Workflows 可用 TypeScript 定义 Agent 步骤、代码步骤和人工审批。已完成步骤有检查点，服务重启后可接续运行。[工作流文档](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/workflows.md)
- 当前 `维护区/overview.md` 未受 Git 跟踪。同一 checkout 的线程能看到同一份目录，新建 Git worktree 后应核实交接文件的实际路径和可见性。[线程与 worktree](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/thread-sidebar.md)

## 待讨论

可以拿一次 Architect → Challenger 质询来比较两种交接方法。观察 T3 能否只传待审设计、让独立子线程返回异议，以及哪些结论需要保存在文件中供其他工具恢复。当前为研究设想。
