---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体处理了三个独立任务，以改善用户体验并添加功能。虽然云智能体可以异步自主工作，但监控这些任务仍然很重要。

GitHub.com 提供了多种管理分配给云智能体的任务的工具，包括[智能体页面][agents-page]。在这个任务控制中心，可以查看所有已创建开放拉取请求（PR）的智能体任务、了解其执行的操作，还可以引导正在进行的会话。

本课将学习如何：

- 浏览智能体页面，监控云智能体任务。
- 引导正在运行的会话，要求它添加更多功能。

## 场景

将高对比度模式任务分配给智能体后，团队发现也可以同时添加浅色模式。既然已经在更新网站样式并添加切换功能，不妨一并实现。你将引导智能体的工作，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。你应能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 检出存储库代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 具体步骤会根据 Copilot 的工作状态和执行方案而有所不同。

4. 还可以查看右侧的拉取请求（PR）面板，监控 PR 和已更改的文件。

## 引导云智能体

现在你已查看正在进行的任务，可以要求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择负责添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。此时会显示类似下方的消息。
3. 在 **Copilot 工作期间引导活动会话** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，其中突出显示了工作期间引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 等待 Copilot 完成工作

与之前一样，Copilot 会继续处理更新后的任务！发送消息时，它可能正在执行某个步骤；完成该步骤后，就会将新要求整合进工作流程。

此过程同样需要几分钟，正好可以暂停一下，回顾到目前为止学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心枢纽。在这个任务控制中心，你可以跟踪所有正在进行和已完成的任务、审查处理过程，并重新引导正在运行的任务，以调整范围或补充指导。

你了解了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重新引导正在运行的会话，要求它添加更多功能。

Copilot 正在完成无障碍功能。接下来，请[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
