---
title: "演習 1 - カスタム instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。特定のコンテキストを Copilot に渡す方法はいくつかあります。重要な方法の 1 つが、コード生成に関する指針を提供する [instruction file][instruction-files] です。

この演習では、次のことを行います。

- リポジトリのカスタム instruction と、パス単位の instruction file がプロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に渡す方法を確認する。
- *現在の* instruction を使い、フィルタリング用の最初のデータ スライス（publishers helper）を作成する。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用される標準を追加する。
- 同じプロンプトを再実行し、生成されたコードが新しい標準に従うことを確認する。
- instruction の更新とフィルタリングの最初の実装を `main` に commit し、次の演習で Copilot が更新後の指針を使えるようにする。

> [!CAUTION]
> 生成されたコードは、設定した標準から外れる場合があります。Copilot は確率的に動作します。この演習の目的は、出力を 1 文字ずつ一致させることではなく、instruction の更新後に動作の傾向がどう変わるか確認することです。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、現代的な印象にする必要があります。
- コード内のドキュメントは TSDoc の doc comment として記述します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

instruction file を使って、Copilot がこれらのプラクティスに沿って作業できるようにします。

### カスタム instruction

カスタム instruction を使うと、Copilot にコンテキストや設定を渡し、コーディング スタイルや要件を伝えられます。コーディング規約、利用するライブラリ、コメントの要件などを指定し、より関連性の高い提案やコード スニペットを得られます。リポジトリ全体にも、特定のファイル種別にも適用できます。

instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送られる単一の instruction file です。技術スタック、プロジェクトの概要、ベスト プラクティスなど、ほとんどの chat や CLI リクエストに関係する情報を記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けのガイドラインを記述します。TypeScript や Astro など特定の言語や、UI component の作成、unit test の追加といったタスクに使えます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成にのみ使われます。コード補完や next-edit suggestion には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。AGENTS.md や CLAUDE.md など、[ほかの規格の instruction file][custom-instructions-support]もサポートされます。

### instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく扱うことは、この演習の範囲外です。サンプル プロジェクトには代表的な方法が含まれています。

- `copilot-instructions.md` には、作成中のもの、プロジェクト構造、グローバルなコーディング標準など、プロジェクト全体に関する指針を記述します。
- `*.instructions.md` は、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに関する指針に使います。
- 自然な言葉で明確に説明し、望ましいコードと望ましくないコードの例を示します。

instruction file や AI の使い方に唯一の正解はありません。試行錯誤しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file のセットを用意しましょう。プロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの file があります。
>
> Copilot に instruction file の生成を依頼することもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、surface によって方法が異なります。該当するレッスンで必要な場合に説明します。
>
> テンプレートを探している場合は、instruction file、カスタム エージェント、その他のリソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリに含まれる instruction file を確認します。中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` があります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** に関するガイダンスにも注目してください。これらは Copilot とのやり取り全般に適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle のデータ レイヤー、テストなどの instruction file を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、リポジトリ ルートからの glob パターンで適用対象を指定します。たとえば `**/*.test.ts` に一致する TypeScript の test file が対象になります。
5. このプロジェクトの unit test 作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの instruction file や既存のプロジェクト ファイルへのリンクに注目してください。これにより大きな instruction を小さな再利用可能な単位に分け、コード生成時に参考例を示せます。（パスはリポジトリ ルートではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内のドキュメント化はまだ必須ではありません。次の手順で、TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 次のコマンドでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な手順で説明します。

最初に、現在の instruction file を使ってプロンプトを送信し、カスタム instruction の影響を確認します。その後、instruction を更新して同じプロンプトをもう一度実行します。

1. Copilot が必要なコンテキストだけを取得できるよう、前の演習のエディター タブを閉じます。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に示します。
3. Chat ビューの agent dropdown から **Agent** を選び、ファイルを変更できるようにします。

   ![Chat ビューの agent picker のスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、コードを更新します。helper と test の両方が変更される場合があります。
6. helper が型付き関数として提案され、最初の引数に `db` client を受け取り、型付き publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction の更新後に一貫性が向上することが重要です。

## リポジトリ全体の標準を追加する

`.github/copilot-instructions.md` に標準を追加し、Copilot のコード提案を改善します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを見つけます（27 行目付近です）。コーディング標準は記載されていますが、生成された helper に doc comment がなかった理由である、コード内ドキュメントのルールはありません。
3. 既存の標準のすぐ下に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> instruction file は、グローバルな指針を記述するリポジトリ レベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。今回追加した doc comment のルールのように、プロジェクト全体に適用する標準はリポジトリ レベルの file に記述します。

## 同じプロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を選択し、Copilot が対象ファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで、新しいプロジェクト標準に従うよう Copilot を導き、次の演習で使うコードに適用できました。

## instruction の変更を commit してブランチを push する

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. instruction と helper の変更があることを確認します。

   ```bash
   git status
   ```

3. instruction と helper の最初の実装を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に test など追加の変更があれば、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したので、バックログのドキュメント標準 issue に関連付けたプルリクエストを作成します。GitHub tool を Copilot に使わせて、issue を探し、issue を閉じる PR を作成してからマージを依頼します。

> [!NOTE]
> Copilot に GitHub 操作を任せる最初の演習です。プロジェクトのテンプレートには GitHub tool が既に設定されています。初回利用時に VS Code で GitHub へのサインインが求められたら、画面の指示に従ってください。後の演習では Model Context Protocol について説明します。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関係する issue を探し、現在のブランチから PR を作成するよう依頼します。instruction の変更と、フィルタリング作業に備えた publishers helper の最初の実装の両方を説明に含めます。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. GitHub 操作の **Allow** を求められたら、コマンドを確認して必要に応じて許可します。
6. PR が作成されたら、次のプロンプトでマージし、ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作や shell command の **Allow** を求められたら、内容を確認して必要に応じて許可します。

これで GitHub Copilot の支援を受けて PR を作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを得る方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存の instruction を使ってコード生成プロンプトを送信し、結果を確認した。
- `.github/copilot-instructions.md` に新しいリポジトリ標準を追加した。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うことを確認した。
- instruction の変更と helper の最初の実装を `main` に commit し、次の演習の準備をした。

次は[agent mode][next-lesson]で instruction を活用し、コードベース全体にわたる機能を Copilot に追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム instruction を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
