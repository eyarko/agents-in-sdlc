---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按照特定方式完成，或 Copilot 需要了解背景信息，就应确保它能获取相关上下文。[说明文件][instruction-files]可以提供这些指导，让 Copilot 不仅了解你希望它做什么，还了解你希望它如何完成。

本练习将学习如何：

- 了解项目上下文、编码准则和文档标准如何通过存储库自定义说明及按路径应用的说明文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作环境不同，本练习不会使用“修改前/修改后”提示进行演示。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并列比较效果。稍后审查云智能体创建的拉取请求时，可以看到说明文件的影响。

## 说明文件

### 场景

Tailspin Toys 制定了一套开发实践准则和要求：

- 数据层必须始终有单元测试。
- UI 应使用暗色模式，并具有现代感。
- 代码中应添加 TSDoc 文档注释。
- 每个文件开头都应添加一段注释，说明文件的用途。

通过说明文件，可以确保 Copilot 获得正确的信息，并按照这些实践要求完成工作。

### 自定义说明

自定义说明为 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和要求。你可以指定编码约定、库，甚至喜欢的注释形式，以便引导 Copilot 提供更符合需求的建议和代码片段。既可以为整个存储库创建说明，也可以针对特定文件类型创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：针对存储库中的每个请求发送的单一说明文件。内容应包含项目级信息，也就是与大多数 Copilot 聊天或 CLI 请求相关的上下文，例如所用技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型创建的说明文件。可以为 TypeScript 或 Astro 等语言提供指南，也可以为创建 UI 组件或单元测试等任务提供指导。

> [!NOTE]
> 在 IDE 中，自定义说明文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

本研讨会无法全面介绍如何创建说明文件，但示例项目展示了有代表性的做法：

- 将 `copilot-instructions.md` 的内容限定为项目级指导，例如项目用途、结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro 组件、数据层）或特定任务提供说明。
- 使用自然语言并保持指导清晰，同时提供代码应如何编写或不应如何编写的示例。

说明文件没有唯一正确的编写方式，AI 的使用方式也是如此。通过实践可以找到最适合项目的方案。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的说明文件集合。浏览此项目时，你会看到许多不同用途的说明文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面提供的方式有所不同，例如 VS Code 中的 **配置 Chat → 生成智能体说明**，或 Copilot CLI 中的 `/init`。对应界面的课程会在适用时介绍这些功能。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览项目中的自定义说明文件

花些时间阅读存储库附带的说明文件：包括一个核心文件 `copilot-instructions.md`，以及针对不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，查看项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还有 **GitHub Actions Workflows** 说明。这些内容适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。你会看到 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 模式指定说明适用的文件。例如，符合 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 查看专门用于在此项目中创建单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。查看指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型说明拆分成较小的可复用文件，并为 Copilot 提供代码示例。链接路径相对于说明文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求代码包含文档注释。接下来的步骤会添加 TSDoc 文档注释和文件注释头的规则。

## 添加存储库级标准

现在只需进行一项编辑：添加全局规则，要求代码中包含 TSDoc 文档注释和文件级注释头。稍后在本工作环境中分配议题时，云智能体会读取这些规则。

编辑前，先创建分支（云智能体会读取议题目标分支中的说明，但仍应单独提交你的更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加编码标准有助于改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。这里列出了项目编码标准，但尚无代码文档要求，因此生成的帮助函数没有文档注释。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所示，可以在存储库级文件（`.github/copilot-instructions.md`）中添加全局指导，也可以针对特定语言、文件类型或任务使用 `*.instructions.md` 文件。你刚添加的文档注释规则属于项目级标准，适合放在存储库级文件中。

## 提交、推送并合并说明更新

云智能体会读取议题目标分支中的说明。下一练习中，将从 `main` 分支派生并分配议题给 Copilot，因此必须先将说明更改合并到 `main`，云智能体才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。这样，云智能体在下一练习中处理分配给它的议题时就会读取这些说明。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。此处创建分支是为了让研讨会更贴近真实项目的处理方式。

## 总结和后续步骤

你了解了 Copilot 如何通过此项目中的说明文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。在本工作环境的后续练习中，可以看到云智能体生成的拉取请求如何遵循该标准。

接下来，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
