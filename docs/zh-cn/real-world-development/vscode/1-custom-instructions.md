---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按照特定方式完成，或 Copilot 需要了解背景信息，就应确保它能获取相关上下文。可以通过多种方式向 Copilot 提供特定上下文，其中重要的一种方式是使用[说明文件][instruction-files]指导代码生成。

本练习将学习如何：

- 了解项目上下文、编码准则和文档标准如何通过存储库自定义说明及按路径应用的说明文件传递给 Copilot。
- 在现有说明下生成用于筛选的第一部分数据层代码（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 重新运行相同提示，观察生成的代码如何遵循新标准。
- 提交说明更新和筛选功能基础代码到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不完全符合某些既定标准。Copilot 的行为并非确定性。此练习的目的是观察更新说明后行为的总体变化趋势，而不是要求输出的每个字符都完全一致。

## 说明文件

### 场景

Tailspin Toys 为开发实践制定了一套准则和要求：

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

## 为更改创建分支

遵循最佳实践，为更改创建分支。

1. 从上一练习返回 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **新建聊天**，开始全新对话。不同练习使用的模式和模型可能不同；相关步骤会在需要时注明。

要观察自定义说明的效果，先在使用当前说明文件的情况下发送提示。稍后更新说明后，再发送相同提示并比较结果。

1. 关闭之前练习中打开的编辑器选项卡，确保 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应该放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，让 Copilot 修改文件。

   ![Chat 视图中的智能体选择器截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数文件和测试。
6. 注意生成的辅助函数是类型化函数，首个参数为 `db` 客户端，并返回类型化的发行商数组。这是 `.github/instructions/drizzle.instructions.md` 中数据层约定的作用，该文件适用于 `src/lib/*.ts`。
7. 注意生成的代码**没有** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 的行为并非确定性，因此即使没有相关要求，它也可能添加文档注释。如果发生这种情况也没关系；本练习的重点仍然是观察更新说明后行为的一致性变化。

## 添加存储库级标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加编码标准，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。这里列出了项目编码标准，但尚无代码文档要求，因此生成的辅助函数没有文档注释。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所示，可以在存储库级文件（`.github/copilot-instructions.md`）中添加全局指导，也可以针对特定语言、文件类型或任务使用 `*.instructions.md` 文件。你刚添加的文档注释规则属于项目级标准，适合放在存储库级文件中。

## 重新运行提示并观察变化

1. 返回 Copilot Chat，选择 **新建聊天** 清除缓冲区。
2. 再次选择 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意现在生成的文件开头会出现类似以下的注释块：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发行商数据访问辅助函数。
    * 提供从数据库检索发行商信息的函数。
    */
   ```

5. 注意生成的函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * 返回所有发行商的 ID 和名称列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 解析为发行商对象数组的 Promise。
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用到后续练习会用到的实际代码中。

## 提交说明并推送分支

说明文件和存储库中的其他文件一样，都由源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认说明更新和辅助函数更改已就绪：

   ```bash
   git status
   ```

3. 在终端中暂存并提交说明更新以及 Copilot 为辅助函数基础代码修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更改（例如测试），也请添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送完成后，创建拉取请求并将其关联到待办事项中的文档标准议题。也可以手动完成，但这里会让 Copilot 使用已连接到项目的 GitHub 工具查找议题、创建 PR 并关闭议题，然后合并该 PR。

> [!NOTE]
> 这是第一次让 Copilot 代表你操作 GitHub。项目模板已将 GitHub 工具连接到工作区，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按照提示完成授权。后续练习会介绍此连接如何通过 Model Context Protocol 工作。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保在智能体选择器中选中 **Agent**。
3. 让 Copilot 查找与更新说明文件相关的议题，并从当前分支创建 PR，说明其中包含说明更新和新的发行商辅助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 系统提示 **允许** Copilot 代表你执行 GitHub 操作时，检查命令并酌情选择 **允许**。
6. PR 创建后，让 Copilot 合并 PR 并返回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 系统提示 **允许** Copilot 代表你执行 GitHub 操作和 shell 命令时，检查命令并酌情选择 **允许**。

你已在 GitHub Copilot 的帮助下创建并合并拉取请求！

## 总结和后续步骤

你了解了 Copilot 如何通过此项目中的说明文件获取上下文，并使用 VS Code 中的 Copilot Chat：

- 发送代码生成提示，观察 Copilot 在**现有**说明下生成的内容。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 重新发送相同提示，观察生成的代码如何遵循新标准。
- 将说明更新和辅助函数基础代码提交到 `main`，供下一练习使用。

接下来，Copilot 将在[智能体模式][next-lesson]下跨代码库添加新功能，让这些说明发挥作用。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个性化自定义说明][personal-instructions]
- [Awesome Copilot — 说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
