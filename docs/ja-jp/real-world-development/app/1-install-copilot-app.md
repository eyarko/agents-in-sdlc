---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェントを活用した開発のためのデスクトップ アプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI pipeline をすぐに利用できます。複数のエージェントをそれぞれ独立した workspace で並行して指示し、繰り返し作業を自動化する用途を想定しています。Node.js をインストールし、プロジェクトのコピーも準備できたので、app をインストールしてリポジトリを接続しましょう。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインする。
- GitHub リポジトリからプロジェクトを app に追加する。
- テンプレートで用意されたバックログを含め、workspace を確認する。
- クイックチャットを試し、app 自体について質問する。

## シナリオ

チームは、増え続けるバックログに対応するために AI agent を採用しています。Copilot app では、issue の選択、agent の実行、変更のレビュー、プルリクエストのマージを一か所から指示できます。このレッスンでは、app をインストールして接続し、プロジェクトについて会話を始めます。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、またはいずれかの有料プラン (Pro、Pro+、Business、Enterprise) を利用してください。Copilot Business または Enterprise では、管理者が **GitHub Copilot app** policy を有効にしておく必要があります。

## GitHub Copilot app をインストールして設定する

GitHub Copilot app を利用するには、まず app をインストールします。Windows、macOS、Linux 向けの version があります。app をインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用する platform 用の app をダウンロードし、ページの手順に従ってインストールします。
3. インストール後、app を開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com account でサインインします。data residency 対応の GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` の host name を入力します。

   GitHub Enterprise Server を使う場合は、まず cloud account でオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に記載された手順に従い、ブラウザーで app を認証します。

5. オンボーディング中にリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選びます。リポジトリの選択を省略し、オンボーディング後に追加することもできます。
6. prompt が表示されたらテーマを選び、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリがあるか確認します。すでに一覧にあれば、追加する必要はありません。
8. まだ接続されていない場合は、**Sessions** の横にある **+** を選んで新しい session を作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた owner とリポジトリ名を使います。
9. リポジトリがサイドバーに表示されることを確認します。このレイアウトでは、`tailspin-toys` のようなリポジトリ folder が **Sessions** の下にまとまり、各リポジトリの下に個々の session が表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、workspace の構成を確認します。サイドバーにはいくつかの領域があります。

- **New** - Copilot との新しい chat session を開始します。
- **Pull requests** - app にネイティブ統合された GitHub のプルリクエストを表示します。app を離れずに一覧の参照・絞り込み、CI status の確認、PR のレビューができます。
- **Issues** - GitHub issue を表示します。一覧の参照・絞り込みや issue からの session 開始ができます。
- **Automations** - schedule またはオンデマンドで実行する、保存済み agent task です。todo list、定期的な保守、その他の面倒な作業を任せられます。振り返りで次のステップとして紹介する機能であり、別の演習にはしません。
- **Customize** - MCP server、plugin、skill などを使い、Copilot app に機能を追加します。Playwright MCP の設定で使います。
- **Chats** - branch や専用 workspace を必要としない、質問やブレインストーミング向けの軽い会話です。最初の chat を開始すると表示されます。見つからない場合は、**Sessions** の横にある **+** を選択して開始します。
- **Sessions** - リポジトリ folder と agent session をまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリ view が開き、その下の session を選ぶと会話に戻ります。それぞれ独立した workspace を使うため、変更を競合させずに複数の session を同時に実行できます。星評価を追加するときに最初の session を開始します。

ワークショップを進めながら、workspace の機能を確認します。

> [!TIP]
> 迷ったときは Copilot に質問してください。操作方法が分からない場合や、何かが可能か知りたい場合に案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどありません。Tailspin Toys も同様です。テンプレートからリポジトリを作成した際に用意されたバックログを見てみましょう。

1. サイドバーの **Sessions** で、個々の session ではなく Tailspin Toys のリポジトリ folder を選びます。次に、リポジトリ上部のナビゲーションで **Issues** を選択します。
2. issue 番号ではなく、次のタイトルで issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して内容を読みます。各 issue から agent session を開始できます。最初の小さな変更を終えた後、フィルタリング issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。別のリポジトリの作業を確認するには、そのリポジトリも app に追加してください。

## クイックチャットを試す

app に慣れるため、app 自体について質問してみましょう。**quick chat** を使うと、branch や worktree を作らずに質問やブレインストーミングができます。専用の session が不要な短い質問に適しています。

1. サイドバーの **Chats** の横にある **+** を選び、新しい chat を開きます。**Chats** がまだ表示されない場合は、**Sessions** の横にある **+** を選んで最初の chat を開始します。以後 **Chats** が表示されます。
2. session の仕組みを app に尋ねます。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話 view で回答を読みます。それぞれの session が独立した git worktree で実行されるため、変更を競合させずに複数の agent を並行して実行できます。会話は続けても、新しい chat を開始してもかまいません。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、workspace を確認しました。

- app をインストールして GitHub にサインインした。
- GitHub リポジトリからプロジェクトを追加した。
- workspace を確認し、**Issues** で用意されたバックログを見つけた。
- quick chat で短い質問をした。

次は、[最初の agent session を開始し][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app のスタート ガイド][getting-started]
- [GitHub Copilot app で agent session を使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
