---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instruction][previous-lesson] |
|:--|

多くの organization は、未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能要求など、技術的負債を抱えています。GitHub Copilot の cloud agent は、コード更新や機能追加などのタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできる draft PR を作成します。これにより、時間のかかる作業を任せ、開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次の内容を確認します。

- コード生成の環境をカスタマイズする。
- 操作を安全に実行する。
- 明確な範囲を設定した issue の重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した開発者は、ドキュメントを十分に整備しませんでした。最初の対応として、アプリケーションの export されたすべての関数に TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、利用者がほかのゲームも閲覧できるようにします。洗練された実装ではなく、UX の受け入れテストに使える機能が必要です。これは現在ブロッカーですが、ほかに優先度の高い issue があります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に非同期で対応してもらうと、その間ほかの作業に集中し、後から Copilot の結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば [GitHub issue を Copilot に割り当て][assign-issue]ます。割り当て後、Copilot は進捗を追跡する draft pull request を作成し、環境をセットアップして作業を始めます。進行中または完了後に session の内容を確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法のような機能はなく、考える作業を省略できるわけではありません。一見簡単な操作にも複雑さがあるため、[cloud agent に依頼するタスクの範囲を慎重に設定してください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業して、学び、試し、適応してください。生成 AI を使っても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instruction

前の演習では、カスタム instruction と Copilot への影響を確認しました。まだ作業していない場合も、ここで file を確認してください。Copilot cloud agent にタスクを割り当てる前に、このリポジトリに含まれる instruction file を読み取り専用で調べ、後でその影響に気づけるようにします。

リポジトリの github.com または Codespace で次の file を開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript 規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter が `**/*.test.ts` にこれらの指示を適用することを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てたら、PR に TSDoc doc comment、TypeScript 規約、コメント ヘッダーが含まれることを確認します。これらの指針は、後の演習で PR をレビューする際にもう一度取り上げます。

## Copilot cloud agent の開発環境をセットアップする

コードを作成するときは、通常、必要な環境やセットアップ script が必要です。Copilot にタスクを割り当てる場合も同じです。Copilot はソフトウェア エンジニアと同様に作業します。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業開始前に実行する特別なセットアップ workflow を `.github/workflows/copilot-setup-steps.yml` に作成し、必要な開発 tool と依存関係を使えるようにできます。演習を円滑に進められるよう、この workflow は事前に設定されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー binary、単一 Astro app 用に migration と seed を行った SQLite database が利用できます。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub workflow と同様ですが、次の点に注目してください。

- `copilot-setup-steps` という job が 1 つあります。Copilot が PR の作業を開始する前に、この job が GitHub Actions で実行されます。
- `workflow_dispatch` trigger が含まれているため、Copilot に実行を依頼せずとも、リポジトリの **Actions** タブから手動で workflow を実行してテストできます。

## ドキュメントを追加する

ドキュメントの重要性は知られていますが、多くのプロジェクトでは情報が古いか、ドキュメントが不足しています。これらは解消されないままになり、作業の効率や保守性、新しい開発者の参加を妨げる技術的負債です。Copilot はドキュメントの作成が得意です。必要なドキュメントをバックグラウンドで生成する cloud agent に、適した issue を割り当ててみましょう。後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選びます。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選びます。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側にある **Assign to Copilot** を選び、割り当てダイアログを開きます。

   ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に表示されない場合は、少し待ってブラウザーを更新します。
12. 数分後、Copilot が todo list を作成します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで数分かかる場合があります。Copilot は環境を作成し（前述の workflow を実行）、プロジェクトを分析して、最適な進め方を検討しています。

13. todo list と実行予定のタスクを確認します。
14. PR の timeline を下へスクロールし、Copilot が issue の作業を開始したことを示す更新を確認します。
15. **View session** を選択します。

   ![Copilot session の表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ブラウザーを更新する必要がある場合があります。

16. session をスクロールし、Copilot がコードを調査し、状態を理解し、考えて方針を決め、コードを作成する様子を確認します。

この作業には数分かかる場合があります。Copilot cloud agent の主な利点は非同期でタスクを進められることです。別の作業に集中するため、この機能を使い、2 つ目のタスクを割り当ててからアプリケーションの機能追加に取りかかります。

## ゲーム詳細ページに関連ゲームを追加する

Copilot cloud agent の利点の 1 つは、作業を分けて並行できることです。デザイン チーム向けの関連ゲーム機能は長時間かからない場合もありますが、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選びます。
3. **New issue** を選択します。
4. 空白のテンプレートを使うため、**Blank issue** を選びます。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、issue の最初のコメントに 👀 が表示されます。Copilot が作業を開始した合図です。

![Copilot が作業中であることを目の絵文字で示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。cloud agent はソフトウェア エンジニアと同じように動作するため、常に監視する必要はありません。完了後にレビューします。次に、カスタム エージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を確認しました。issue を Copilot に割り当て、技術的負債の解消、新機能の作成、別の framework からのコード移行などを非同期で進められます。

- コード生成用の環境をカスタマイズした。
- 操作を安全に行う方法を確認した。
- 明確な範囲を設定した issue の重要性を学んだ。
- issue を Copilot に割り当てた。

cloud agent がバックグラウンドで作業している間に、カスタム エージェントを作成して使う方法を確認します。[Copilot cloud agent は MCP server を使うこともでき][cloud-agent-mcp]、前のモジュールで確認したカスタム instruction も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
