---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスとの連携、Copilot が利用できる自動化の追加が必要です。ここで役立つのが MCP server です。MCP server を使うと、CLI に組み込まれた機能を超えるツールやサービスを Copilot に提供できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と Copilot CLI での使い方を理解する。
- Playwright MCP server がまだない場合は追加する。
- エージェントにブラウザーを操作させ、フィルタリング機能を調べる。

## シナリオ

単体テストやエンドツーエンド テストは重要ですが、UI の変更を検証するには実際に UI を操作する必要があります。Copilot がユーザーと同じように開発中の Web サイトを使えるようにすると、変更が期待どおりに動くかを自動的に確認しやすくなります。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、AI エージェントは外部ツールやサービスとリアルタイムに通信し、最新情報にアクセスしたり、操作を実行したりできます。

これらのツールやリソースには、AI エージェントと外部サービスをつなぐ MCP server 経由でアクセスします。各 MCP server は、エージェントが利用できるツールとリソースのセットを提供します。

広く使われている MCP server の例を紹介します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、プルリクエストを管理する API を利用できます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を利用できます。

ほかにも多くの MCP server があります。GitHub はエコシステムの発見性とコントリビューションを高めるため、[MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> MCP server は、ほかのプロジェクト依存関係と同じように扱ってください。利用する前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は追加します。Copilot がユーザーと同じように Web サイトを操作できるようになります。

> [!NOTE]
> Copilot CLI で Playwright MCP がすでに設定されている場合は、セットアップ手順を省略して次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP server の追加画面を開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. server の種類が **STDIO** であることを確認し、<kbd>Enter</kbd>、次に <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次のコマンドを貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使って Copilot に機能を調べてもらう

先ほどは機能が期待どおりに動作することを手動で確認しました。次は Copilot で利用できる Playwright MCP server を使います。

1. 次のプロンプトを使い、Playwright MCP server で機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常、Copilot は MCP server を自分で判断して使うため、明示的に指定する必要はありません。ただし、使うべきものが分かっている場合は指定すると、結果がより一貫し、トークンの節約にもなります。

2. Copilot がブラウザーで機能を確認する手順を実行する様子を見ます。
3. 結果を読み、すべて期待どおりに動作していることを確認します。

Copilot は server を起動し、Playwright で Web サイトを操作し、server を停止して結果を報告します。

## まとめと次のステップ

Playwright MCP server を使い、Copilot CLI から実際のブラウザーで機能を確認しました。

- Model Context Protocol (MCP) と Copilot CLI での使い方を学んだ。
- 必要に応じて Playwright MCP server を追加した。
- エージェントにブラウザーを操作させ、フィルタリング機能を調べた。

次は、skill とブラウザー ツールを組み合わせる [QA カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
