---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに向けて、Tailspin Toys プロジェクト用の Node.js をインストールし、テンプレートからリポジトリの自分用コピーを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub の両方を一元的に扱うデスクトップ アプリです。Issue やプルリクエストにすばやくアクセスでき、GitHub Copilot を使った開発も行えます。このワークショップでは、ローカル環境で Astro を使った Tailspin Toys app を更新します。始める前に、ローカルに Node.js をインストールしてから Copilot app をインストールしましょう。

このレッスンでは、次のことを行います。

- プロジェクトのテストをコンピューター上で実行できるように Node.js をインストールする。
- テンプレートから Tailspin Toys プロジェクトの自分用コピーを作成する。

## Node.js をインストールする

いくつかのレッスンでは、エージェントに機能を構築させ、Tailspin Toys のテストスイートをローカルで実行します。そのためには、プロジェクトが必要とする唯一の runtime である **[Node.js][nodejs]** が必要です。現在の **LTS** release をインストールしてください。

すべてのプラットフォームで、公式インストーラーを使う方法が最も簡単です。

1. Windows Terminal、macOS のターミナルなど、普段使用しているターミナルを開きます。
2. 次のコマンドを実行し、Node.js のインストール バージョンを確認します。

   ```shell
   node --version
   npm --version
   ```

3. どちらの command も成功し、Node.js のバージョンがプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進みます。

> [!TIP]
> Node.js がインストールされていない場合、または更新が必要な場合にだけ、続く手順を実施してください。

4. [Node.js のダウンロード ページ][node-download]を開きます。
5. オペレーティング システム向けの **LTS** build をダウンロードします。
6. インストーラーを実行し、既定値を選択します。Windows では **Add to PATH** を選択したままにします。
7. インストール後、新しいターミナル ウィンドウを開きます。
8. 新しいターミナルで、次の command を実行してインストールを確認します。

   ```bash
   node --version
   npm --version
   ```

9. インストールした Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app の agent も `node --version` と `npm --version` を実行できる必要があります。通常のターミナルで成功しても、app から使えるとは限りません。Node.js のインストールまたは PATH の変更後は、app を完全に終了して再起動してください。session 内でどちらかの command が失敗する場合は、続ける前に[session 環境のトラブルシューティング手順][session-environment]に従います。

> [!IMPORTANT]
> E2E check には、各 worktree にプロジェクトの依存関係と Playwright Chromium も必要です。worktree を準備するときは Tailspin Toys リポジトリの README に従い、インストール要求を承認する前に内容を確認してください。

## 演習用リポジトリをセットアップする

Tailspin Toys プロジェクトの自分用コピーを使います。[テンプレート リポジトリ][template-repository]から今すぐ作成します。新しいリポジトリには演習に必要なファイルが含まれており、次のレッスンで app に接続します。

1. 新しいブラウザー ウィンドウで、この演習用の GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` を開きます。
2. **Use this template** を選び、続けて **Create a new repository** を選択して、リポジトリのコピーを作成します。

   ![Use this template ボタンのドロップダウンで Create a new repository が選択されている画面](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントで参加している場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる organization に新しいリポジトリを作成します。

   ![github-samples/tailspin-toys がテンプレートに設定され、リポジトリ名が入力された Create a new repository フォーム](../../../_images/app-0-create-repository.png)

4. 後で参照するため、作成したリポジトリのパス（**organization-or-user-name/repository-name**）を控えます。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログが自動的に作成されます。ワークショップではこれらの issue を使います。自分で issue を作成する必要はありません。

ワークショップ テンプレートの新しいコピーを使ってください。リポジトリの instruction、アプリケーション コード、テスト、`quality-checks` skill、既存の Canvas 拡張機能が含まれています。ワークショップ中に skill をカスタマイズし、QA エージェントを作成します。古いコピーを使う場合は、必要なファイルが含まれていることを進行役に確認してください。

## まとめと次のステップ

準備ができました。このレッスンでは、次のことを行いました。

- プロジェクトをコンピューター上でビルドしてテストできるように Node.js をインストールした。
- テンプレートから Tailspin Toys リポジトリの自分用コピーを作成した。

次は、[GitHub Copilot app をインストールし][next-lesson]、作成したリポジトリを接続して、ワークスペースを確認します。

## リソース

- [Node.js をダウンロード][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#start-a-session-from-the-issue
