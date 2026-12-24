---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー エクスペリエンスの改善と機能追加に関する 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の [agents page][agents-page]などから管理できます。この mission control では、オープンなプルリクエスト (PR) を持つすべての agent task を確認できます。実行内容を調べたり、進行中の session に指示を与えたりできます。

このレッスンでは、次のことを行います。

- agents page で cloud agent のタスクを監視する。
- 進行中の session に追加機能を依頼する。

## シナリオ

チームは高コントラスト モードに加えてライト モードも追加したいと考えました。サイトのスタイルと toggle の実装を進めているため、自然な追加機能です。エージェントにライト モードも実装するよう依頼します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認します。

1. [Copilot agents page](https://github.com/copilot/agents) に移動します。
2. メイン ペインと左ペインにあるタスクの一覧を確認します。割り当て済みのタスクとして、コードのドキュメント更新、ゲーム変更用 API の生成、Web サイトへの高コントラスト モード追加などが表示されます。
3. 実行中のタスクを選択して、Copilot の操作を確認します。リポジトリのチェックアウト、作業環境の作成、MCP server のセットアップ、タスク完了に向けた手順などが表示されます。

> [!NOTE]
> 表示される手順は、作業状況や Copilot の進め方によって異なります。

4. 右側に表示される PR ペインで、PR と変更ファイルを確認します。

## cloud agent に追加指示を出す

実行中のタスクに、ライト モードの toggle も追加するよう依頼します。

1. 高コントラスト モード追加に関する session を選びます。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission control のアクセシビリティ session](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot の作業中に session を方向付けるダイアログが強調表示された agents page](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を受け取り、作業に組み込むことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクの作業を開始します。メッセージを送信した時点で実行中の手順が完了した後、新しい依頼を作業に組み込みます。

これにも数分かかる場合があります。ここまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

Copilot agents page を確認しました。このページは、GitHub Copilot cloud agent のタスクを監視して指示するための中心的な場所です。進行中と完了済みのタスクを追跡し、作業をレビューし、進行中の範囲や指示を調整できます。

- mission control と agents page で cloud agent のタスクを監視した。
- 進行中の session に追加機能を依頼した。

Copilot がアクセシビリティ機能を実装したら、次は [Copilot が作成した PR を反復して改善します][next-lesson]。

## リソース

- [Copilot agents page][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
