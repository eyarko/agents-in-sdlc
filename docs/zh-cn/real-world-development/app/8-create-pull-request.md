---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置和测试都保存在同一分支上。现在一起检查这些内容并创建拉取请求。之前你手动合并了星级评分拉取请求（PR）；这次将使用 **Agent Merge** 管理流程。

> [!NOTE]
> 通常，功能、说明更新、技能更新和 QA 智能体会拆分到几个 PR 中。为了简化研讨会，我们将完整的筛选功能和质量工作流保留在同一会话和分支中，并通过一个 PR 提交。

本课将学习如何：

- 了解 Agent Merge 及其如何自动处理合并流程。
- 检查完整的功能 PR 和验证证据。
- 仅在完成检查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，你已使用 Copilot 规划、实现并验证功能。现在 Tailspin Toys 希望自动处理剩余的 PR 工作，同时由开发者掌控合并授权。

## 认识 Agent Merge

**Agent Merge** 可在 GitHub Copilot app 中自动完成合并拉取请求所需的剩余工作。启用后，应用会话会读取 PR 并处理阻塞项，包括修复失败的持续集成（CI）检查、回复审查意见，以及在必要时变基，然后在 GitHub 允许时进行合并。该功能在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

此前，你都是自己选择 **Merge pull request**。Agent Merge 可以接手这项工作，但它编辑代码和合并的能力仍需要你明确授权。授予合并权限前，请检查允许它执行的操作和工作内容。

## 使用 Agent Merge 管理 PR

所有代码创建并检查完成后，让 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会更改为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅选择下拉菜单选项并不会启动流程。

Agent Merge 流程随即开始，执行以下工作：

- 创建包含标题和说明的拉取请求。
- 如果会话从议题启动，则在说明正文中引用相关议题。
- 对目标分支执行变基或处理潜在合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控 PR 中其他开发者或 Copilot 代码审查提供的反馈，并进行更新以解决这些意见。
- 可选择在所有检查成功后自动合并 PR。

让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，检查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟踪进度并解决报告的任何阻塞项。继续下一步前，确认 PR 状态为 **Merged**；启用了合并权限或智能体仍在运行都不代表已经完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护机制或权限限制。继续前请先解决这些阻塞项。

## 总结和后续步骤

你已自动处理开发流程的多个环节，包括生成代码、测试和验证代码，以及处理拉取请求。本课中，你：

- 了解了 Agent Merge 及其如何自动处理合并流程。
- 检查了完整的功能 PR 和验证证据。
- 仅在完成检查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将[使用现有画布并创建待办事项分类画布][next-lesson]，体验与智能体协作检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
