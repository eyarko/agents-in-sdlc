---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent mode でフィルタリング機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動くことを確認します。自分でアプリを操作する代わりに、**Playwright MCP server** を接続して、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP server が Copilot に tool を追加する方法を学ぶ。
- Playwright MCP server を workspace に追加する。
- ブラウザーでフィルタリング機能を手動テストするよう Copilot に依頼する。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成する。

## Model Context Protocol (MCP) とは

agent mode は、エディターの外にある tool を利用できると、さらに強力になります。Model Context Protocol (MCP) は、Copilot が外部の tool やサービスとやり取りするための標準です。

![agent mode の内部と、コンテキスト、LLM、MCP server や VS Code 拡張機能から提供される tool との連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI agent が外部ツールやサービスと通信する方法を提供します。MCP を使うと、agent は外部 tool やサービスとリアルタイムに通信し、最新情報（resources）にアクセスしたり、代わりに操作を実行したり（tools）できます。

MCP server は、AI agent と外部 tool・サービスの間をつなぎ、通信を管理します。既存 API や NPM package のようなローカル tool を利用できます。各 server は、agent が利用できる別々の tool と resource を提供します。

広く使われている MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を提供します。リポジトリの作成・更新や、issue とプルリクエストの管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。Web ページへの移動、フォームへの入力、ボタンの選択などを agent が実行できます。

ほかにも、さまざまな tool と resource を利用できる MCP server があります。GitHub はエコシステムの発見性とコントリビューションを高めるため、[MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> MCP server は、ほかのプロジェクト依存関係と同じように扱います。使用する前にソース コードを注意深く確認し、公開元を検証して、セキュリティへの影響を検討してください。信頼できる server のみを使用し、機密 resource や操作へのアクセス許可は慎重に判断してください。

## MCP の設定を確認する

`.vscode/mcp.json` は、VS Code workspace で利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクト テンプレートに含まれているため、前の演習で Copilot は issue のバックログを読み取れました。[remote GitHub MCP server][remote-github-mcp-server] を使用し、VS Code が HTTP 経由で接続します。Copilot が tool を初めて使う際に GitHub で認証するため、ローカルにインストールする必要はありません。

## Playwright MCP server を追加する

2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できるブラウザーを提供します。

1. `.vscode/mcp.json` の `github` と並ぶ位置に `playwright` エントリを追加し、ファイルを次のようにします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

remote の `github` server と異なり、`playwright` はローカル server です。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は表示ウィンドウなしでブラウザーを実行するためのフラグです。デスクトップがない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys はエンドツーエンド テストに Playwright をすでに使っているため、必要なブラウザーは通常インストール済みです。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行してから再試行します。

## server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot が server の tool を初めて使うとき、VS Code は server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** を選び、server を起動して設定を確認します。
2. VS Code から server を信頼するか確認された場合は、設定をレビューし、信頼して起動します。

手動での起動は任意です。省略した場合は、次の手順で Copilot が tool を使うときに VS Code が server を起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる実際のブラウザーを提供します。自分でアプリを操作する代わりに、agent がページを開き、移動し、filter を適用して結果を読み取り、確認した内容を要約します。会話から離れずに機能を確認できます。

Playwright MCP server はスクリーンショットではなく、ページの [accessibility tree][playwright-mcp-server] を使います。button、link、list item など、ラベルが付いた構造化要素を支援技術と同じように読み取るため、機能確認を簡単なアクセシビリティ チェックとしても活用できます。

server を接続してアプリを起動したら、次のプロンプトでフィルタリングを試します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server 経由でブラウザーを起動し、各手順を実行して結果を報告します。issue の受け入れ条件と照らし合わせて要約を確認してください。期待と異なる場合は、追加質問をするか、プルリクエストを開く前にコードを修正するよう依頼します。

> [!NOTE]
> このテストでは、アプリを `http://localhost:4321` で実行しておく必要があります。dev server を停止した場合は、プロンプトを送る前に再起動します。Playwright MCP server の初回利用時はブラウザーのダウンロードが必要な場合があります。ブラウザーが見つからないと報告されたら、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるようプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンで commit message を生成します。

   ![Copilot の変更を表示する Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してリポジトリにブランチを push します。

## プルリクエストを作成する

github.com や GitHub command-line interface (CLI) など、PR を作成する方法はいくつかあります。ここでは GitHub Copilot に作成を依頼します。関連する issue を見つけ、その issue と関連付けた PR を作成できます。

1. Copilot Chat パネルで **New Chat** を選び、新しいセッションを開始します。
2. GitHub tool を使えるよう、agent dropdown で **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を取得して操作を実行する際に、必要に応じて **Continue** を選択します。GitHub tool の初回利用時には GitHub で認証するよう求められる場合があります。画面の指示に従います。
5. Copilot が issue を検索し、適切なものを見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。**まだマージしないでください**。

## まとめと次のステップ

- Model Context Protocol (MCP) と MCP server が Copilot に tool を追加する方法を学んだ。
- Playwright MCP server を workspace に追加した。
- ブラウザーで機能を手動テストしてから出荷する方法を確認した。
- ブランチを公開し、フィルタリングの PR を作成した。

機能のテストに MCP server を使いました。Copilot を拡張する方法はほかにもあります。次は、アクセシビリティ レビューなどの作業を効率化する[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
