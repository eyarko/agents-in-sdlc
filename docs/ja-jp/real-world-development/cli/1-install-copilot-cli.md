---
title: "レッスン 1 - GitHub Copilot CLI をインストールする"
description: "Codespace に Copilot CLI をインストールして認証し、基本を確認して、用意されたフィルタリング issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作する強力なエージェント型コーディング アシスタントです。コードベースを調査し、コードを生成し、コマンドを実行し、外部 tool とやり取りできます。すべてコマンド ラインから行えます。タスクを任せたり、変更を依頼したりしながら、作業に集中できます。最初の手順は、Copilot CLI のインストールです。使い慣れた tool でインストールできます。

このレッスンでは、次のことを行います。

- npm で GitHub Copilot CLI をインストールする。
- GitHub アカウントで認証する。
- ワークショップのリポジトリを信頼し、短い会話を試す。
- 組み込みの GitHub MCP server からフィルタリング issue を見つける。

## シナリオ

チームは、増え続けるバックログに取り組むために AI agent を使い始めています。Copilot CLI は多くの開発者が日常的に使うターミナルで、その機能を利用できるようにします。このレッスンでインストールと認証を済ませ、ワークショップの残りで使える状態にします。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew でインストールできます。GitHub Codespaces には Node.js があらかじめインストールされているため、このレッスンでは npm を使います。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js がインストールされ、必要なバージョンを満たしていることを確認します。

   ```bash
   node --version
   ```

   バージョン 24 以上が表示されるはずです。

3. Copilot CLI をグローバルにインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   バージョン番号が表示されます。

## GitHub で認証する

Copilot CLI を初めて起動すると、GitHub アカウントでの認証が求められます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. 認証を求められたら、device code の手順に従い、Copilot CLI を認証してアクセスを許可します。
3. Copilot CLI に次の prompt が表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 表示されたパスが Tailspin Toys リポジトリのものであることを確認し、**Yes, and remember this folder for future sessions** を選択して信頼します。

> [!NOTE]
> Codespace では GitHub session を通じて認証済みの場合があります。Copilot CLI の起動時に認証を求められなければ、そのまま進めてください。

## 基本を確認する

通常の shell prompt に入力した command は Codespace で実行されます。Copilot CLI の起動後は、自然言語の入力が agent に送られ、スラッシュ コマンドが会話を制御します。

1. `/model` を入力し、矢印キーで **Auto** を選択して <kbd>Enter</kbd> を押し、もう一度 <kbd>Enter</kbd> を押して確定します。
2. `/help` でインストール済みバージョンのコマンドを確認し、<kbd>Esc</kbd> を押してヘルプ画面を閉じます。
3. 次の短い質問をして、正しく動作することを確認します。

   ```plaintext
   What are the key files in this project?
   ```

4. 回答を読み、Copilot がリポジトリを調査してから回答することを確認します。
5. `/mcp list` を入力し、組み込みの GitHub MCP server が利用可能であることを確認します。
6. Copilot にフィルタリング issue を探してもらいます。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. URL を開いて issue を読みます。最初の小さな変更を終えた後に、この issue を使います。

> [!TIP]
> 通常の Copilot CLI session は、ターミナルで現在チェックアウトされているブランチを使います。自動的に worktree を作成するわけではありません。変更ごとに、機能ブランチを作成します。

## ワークショップ用のショートカットを使う

Copilot CLI は、設定済みのアクセス許可の範囲外で tool を使う前に、通常は確認を求めます。このワークショップでは Codespace 内で `--yolo` を付けて再起動し、承認の確認を省略します。

> [!CAUTION]
> `--yolo` は完全な自動権限（`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`）を有効にします。Codespace や VM のような分離された環境でのみ使用し、日常的な開発の既定値として alias しないでください。詳しくは [Allowing and denying tool use][allow-all-warning] を参照してください。

このワークショップでは `--enable-all-github-mcp-tools` を使い、後のレッスンで issue やプルリクエストを扱えるよう、読み書き可能な GitHub MCP tool を有効にします。Codespace はローカル コンピューターへのアクセスを制限しますが、認証済みの GitHub リソースは実際のものです。公開やマージの前に変更をレビューしてください。

1. `/exit` で Copilot CLI を終了します。
2. リポジトリのルートから再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. プロジェクトについて短い質問をして、会話が動作することを確認してから `/exit` で終了します。

Copilot は会話を自動的に保存します。後のレッスンで instruction を変更したり agent を追加したりした後は、`copilot --resume` を使い、同じ機能の会話とブランチを再開します。

## まとめと次のステップ

おめでとうございます。このレッスンでは、次のことを行いました。

- npm で GitHub Copilot CLI をインストールした。
- GitHub アカウントで認証した。
- ワークショップのリポジトリを信頼し、短い会話を試した。
- 組み込みの GitHub MCP server からフィルタリング issue を見つけた。

次は、[最初の変更][next-lesson]を始め、Copilot CLI でゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot CLI をインストールする][install-cli]
- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
