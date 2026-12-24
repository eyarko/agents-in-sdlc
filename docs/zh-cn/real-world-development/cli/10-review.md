---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义功能和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的完整工作流。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式下定义方案，在 Autopilot 模式下实现，并在 Interactive 模式下检查。
- 使用自定义说明引导智能体，自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并用它在真实浏览器中体验筛选功能。
- 创建并选择质量保证（QA）自定义智能体，用于评估需求、覆盖率、技能结果和浏览器证据。
- 检查了完整的筛选功能更改，并授权 Agent Merge 处理筛选 PR。
- 探索了用于上下文、模型、共享和可选云委派的斜杠命令。

## 交付的成果

本研讨会有两个 PR 里程碑，分别从已更新的 `main` 创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确显示尚未评分的状态。
2. **筛选和质量工作流**：实现筛选功能、更新说明并将其应用到功能中、自定义 `quality-checks` 报告、创建 QA 配置，并添加相应测试。

从规划筛选功能到创建 PR，你一直使用同一对话和分支。为简化研讨会，我们将所有工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自己在浏览器中的检查，以及 Copilot 通过 MCP 在浏览器中的体验。`quality-checks` 技能运行单元测试、lint 和类型检查，并以新格式报告结果。QA 在 PR 创建前综合检查这些结果、需求和测试覆盖率。

新增测试应弥补真实缺口；如果 QA 检查后确认无需添加测试，也可能是正确结果。授权合并前，请检查代码和证据；更改后应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置并配置了 MCP 服务器。可以在不同对话中复用这些自定义功能，并根据团队需求调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专门角色，MCP 服务器则连接外部工具。请检查实际更改和工具结果，而不只是智能体的总结。

根据任务选择**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 持续参与范围明确的更改，使用 **Autopilot** 处理范围清晰的任务。日常编辑可以选择速度较快的模型，复杂工作则使用能力更强的模型。

上下文和基础设施同样重要。清楚说明要构建的内容、原因和方式，会显著影响输出。

## 继续探索

你已完成核心工作流。还可以了解一些 CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获得不同视角。
- 使用 `/fleet` 并行协调相互独立的子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot 云智能体。

## 后续步骤

提升任何工具使用能力的最佳方式就是持续使用它！可以用它编写生产代码、兴趣项目代码，或实现那个想了很多年却一直没动手的小应用。与团队分享经验，也向团队成员学习。一如既往，继续探索文档。

如果要从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
