---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキストの管理、モデルの選択、セッションの共有、任意のクラウド委任に使うスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には、多数のスラッシュ コマンドがあります。高度な機能、内部の状態、追加の設定オプションを利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使い、Copilot が会話のコンテキストを管理する方法を確認する。
- `/model` で利用可能なモデルを確認する。
- `/share` を使ってセッションを出力または共有する方法を学ぶ。
- 並列作業、worktree、cloud agent への委任に使う任意のコマンドを確認する。

## シナリオ

CLI の中心的なワークフローを終えたので、コンテキストの管理、モデルの切り替え、セッションの共有、[Copilot cloud agent][about-cloud-agent] への任意の作業委任など、追加機能を確認しましょう。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクに取り組むと、モデルのコンテキスト ウィンドウの上限に近づくことがあります。必要に応じて Copilot CLI は会話を自動的に compact します。スラッシュ コマンドを使えば、自分で状態を確認したり compact したりできます。

1. Codespace に戻ります。Copilot CLI がまだ開いていなければ、リポジトリのルートから起動します。
2. 次のコマンドを実行します。

   ```plaintext
   /context
   ```

3. モデル、現在の token 使用量、システム instruction、tool、メッセージ、空き領域の内訳を確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行し、結果を比較します。会話がすでに短ければ、大きな変化がない場合もあります。

> [!NOTE]
> コンテキスト ウィンドウがいっぱいになると、Copilot CLI は自動的に compact します。実行するタイミングを選びたい場合は `/compact` を使います。無関係なタスクに切り替えて新しい会話を始める場合は、`/clear` または `/new` を使います。

## モデルを選択する

モデルごとに強みがあり、開発者の好みも異なります。Copilot CLI では、使えるモデルを確認して選択できます。

1. 次のコマンドを実行します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを使うか、別のモデルを選ぶか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力して学びを共有すると、AI ツールをより効果的に使えるようになります。`/share` を使うと、セッションを Markdown または HTML ファイルに出力したり、共有リンクを作成したり、GitHub gist として公開したりできます。

1. `/help` を実行し、インストール済みバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、ローカルに Markdown を出力する `/share file` など、適切な方法を選びます。
3. 出力された内容を送信または公開する前に確認します。セッションの出力にはプロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容は公開しないでください。

## 任意: 作業を拡張または委任する

ワークショップの中心的な手順は完了しました。Copilot CLI には、より大きなタスクに使えるコマンドもあります。

- `/fleet` は、独立したサブタスクを複数の subagent に割り当て、並列実行できます。
- `/worktree` は、別タスク用に独立した Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に送信します。エージェントは非同期で作業し、プルリクエストを作成する場合があります。

これらのコマンドは、追加の worktree やリモート作業を作成する場合があるため、任意です。試す前に範囲を明確にした新しいタスクを開始し、通常のワークフローで結果をレビューしてください。非同期エージェントについて詳しく学ぶ場合は、[cloud agent のワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

Copilot CLI のスラッシュ コマンドを使うと、設定の変更、セッションの共有、内部状態の確認ができます。

- `/context` と `/compact` でコンテキスト管理を確認した。
- `/model` で利用できるモデルを調べた。
- `/share` でセッションを出力または共有する方法を学んだ。
- 並列作業、worktree、cloud agent への委任に使う任意のコマンドを確認した。

ほかにも使えるスラッシュ コマンドがあります。最後に、[学んだ内容を振り返り][next-lesson]、次の学習方法を確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
