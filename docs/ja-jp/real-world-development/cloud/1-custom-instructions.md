---
title: "演習 1 - カスタム instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、[instruction file][instruction-files] で指針を渡します。Copilot に何をしてほしいかだけでなく、どのように行うかも理解させられます。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位の instruction file を使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認する。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは prompt の更新前後を比較しません。Copilot cloud agent は GitHub issue に対して非同期に作業するため、リアルタイムの比較が難しいからです。このハーネスの後半で cloud agent のプルリクエストをレビューするとき、instruction file の影響を確認できます。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、現代的な印象にします。
- コード内のドキュメントは TSDoc の doc comment として記述します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

instruction file を使って、Copilot がこれらのプラクティスに沿って作業できるようにします。

### カスタム instruction

カスタム instruction を使うと、Copilot にコンテキストや設定を渡し、コーディング スタイルや要件を伝えられます。コーディング規約、使用するライブラリ、コメントの要件などを指定し、より適切な提案やコード スニペットを得られます。リポジトリ全体にも、特定のファイル種別にも適用できます。

instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送られます。技術スタック、プロジェクトの概要、ベスト プラクティスなど、ほとんどの chat や CLI リクエストに関係する情報を記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けの指針を記述します。TypeScript や Astro などの言語や、UI component・unit test の作成といったタスクに使えます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使われます。コード補完や next-edit suggestion には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は、生成時にリポジトリ レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。AGENTS.md や CLAUDE.md など、[ほかの規格の instruction file][custom-instructions-support]もサポートされます。

### instruction file の管理に関するベスト プラクティス

instruction file の作成について詳しく扱うことは、この演習の範囲外です。サンプル プロジェクトには代表的な方法が含まれています。

- `copilot-instructions.md` には、作成中のもの、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルの指針を記述します。
- `*.instructions.md` は、unit test、Astro component、データ レイヤーなどのファイル種別、または特定のタスク向けに使います。
- 自然な言葉で明確に記述し、望ましいコードと望ましくないコードの例を示します。

instruction file の作成にも AI の使い方にも、唯一の正解はありません。試行錯誤しながらプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file を用意しましょう。プロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの file があります。
>
> Copilot に instruction file の生成を依頼することもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、surface によって方法が異なります。該当するレッスンで必要な場合に説明します。
>
> テンプレートを探す場合は、instruction file、カスタム エージェント、そのほかのリソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` が含まれています。エディターまたは GitHub Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスにも注目してください。Copilot とのやり取り全般に適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle のデータ レイヤー、テストなどの instruction file を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、リポジトリ ルートからの glob パターンで適用対象を指定します。たとえば `**/*.test.ts` に一致する TypeScript test file が対象になります。
5. unit test 作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの instruction file やプロジェクト内の file へのリンクがあります。大きな指示を小さく再利用可能な単位に分割し、コード生成時に参考例を示せます。（パスはリポジトリ ルートではなく instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内のドキュメント化はまだ必須ではありません。次の手順で TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## リポジトリ標準を追加する

この演習では、TSDoc doc comment とファイル レベルのコメント ヘッダーをコードに含める、プロジェクト全体のルールを追加します。後の演習で issue を割り当てたとき、cloud agent はこのルールに従います。

編集する前にブランチを作成します。cloud agent は issue の対象ブランチから instruction を読み取りますが、変更を整理して commit します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コーディング標準を記載して、コード提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを見つけます（27 行目付近です）。コーディング標準はありますが、コード内ドキュメントのルールはありません。
3. 既存の標準のすぐ下に、次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file はグローバルな指針を記述するリポジトリ レベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。今回追加した doc comment ルールのように、プロジェクト全体に適用する標準はリポジトリ レベルの file に記述します。

## instruction の変更を commit、push、マージする

cloud agent は、issue の対象ブランチから instruction file を読み込みます。次の演習で issue を割り当てると、Copilot は `main` から branch を作成します。そのため cloud agent が更新した指示を使えるように、変更を `main` にマージする必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で issue を割り当てると、cloud agent はこの instruction を読み込みます。

> [!TIP]
> このワークショップでは `main` に直接作業することもできます。その場合はブランチ作成を省略し、`main` に commit します。ブランチを使う手順は、実際のプロジェクトに近い進め方を体験するためのものです。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを得る方法を確認し、`.github/copilot-instructions.md` に新しい標準を追加しました。以降のハーネスで cloud agent が作成する PR をレビューするときに、標準の影響を確認できます。

次は[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム instruction を書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
