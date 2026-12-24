---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加のリソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連の作業を進めました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを調べ、用意されていたフィルタリング issue を見つけた。
- 星評価を追加し、転送ブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージした。
- フィルタリング issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューした。
- カスタム instruction でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行した。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを確認した。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、テスト範囲、skill の結果、ブラウザーでの根拠を評価した。
- フィルタリングの変更全体をレビューし、Agent Merge による PR のマージを承認した。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュ コマンドを確認した。

## 完了した作業

このワークショップでは、それぞれ `main` を更新してから作成したブランチで、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と、評価がない場合の表示をゲーム カードに追加する。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを追加する。

手順を簡略化するため、フィルタリングの計画から PR の作成まで、同じ会話とブランチを使いました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を使った Copilot のブラウザー確認など、複数の方法でコードを検証しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で結果を報告しました。QA は、要件とテスト範囲のレビューにそれらの結果を加え、PR 作成前の確認を支援しました。

追加のテストは、実際に不足している範囲を補う必要があります。QA の実行で新しいテストが不要と判断される場合もあります。マージを許可する前にコードと根拠を確認し、変更後は関連する検証を再実行してください。

## ベスト プラクティス

Copilot に渡すコンテキストと tool は、作業結果に影響します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP server を設定しました。会話をまたいでカスタマイズを再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、skill は繰り返し実行できる作業をまとめ、カスタム エージェントは専門的な役割を定義し、MCP server は外部ツールに接続します。エージェントの要約だけでなく、変更内容と tool の結果を確認してください。

タスクに合った**モードとモデル**を選びます。実装前に方針を検討するには **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、十分に範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業にはより高性能なモデルを選びます。

基盤と同じくらい、コンテキストも重要です。何を作りたいのか、なぜ必要なのか、どのように進めたいのかを明確に伝えることで、結果は大きく変わります。

## さらに試す

中心的なワークフローを終えました。ほかにも、次の CLI 機能を試せます。

- `/review` でコード レビュー エージェントに変更を分析してもらう。
- `/rubber-duck` で問題を話し合い、別の視点を得る。
- `/fleet` で独立したサブタスクを並列に調整する。
- `/worktree` で別タスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送る。

## 次のステップ

ツールの使い方を上達させるには、実際に使い続けるのが一番です。本番のコードでも、個人のコードでも、長年作りたいと思っていた小さなアプリでも活用してください。学びをチームで共有し、チームからも学びましょう。ドキュメントの確認も忘れないでください。

ターミナルから Tailspin Toys を拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比べるには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
