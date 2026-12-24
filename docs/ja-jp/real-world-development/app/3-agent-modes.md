---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "エージェント モードを確認します。Plan で方針に合意し、Autopilot で issue に基づくフィルタリング機能を作成して、Interactive で結果をレビュー・検証します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

最初に小さな機能を追加しました。より大きな変更には、さらにしっかりしたプロセスが必要です。GitHub Copilot app は、組織で既に使われているフローに沿って、適切なものを適切な方法で作れるよう支援します。このレッスンは、issue から新機能を作成し、コードと動作を検証し、最後にプロジェクトへマージする、一般的なエージェント主導の開発プロセスを扱う一連のレッスンの最初です。

> [!NOTE]
> 機能開発の間は同じ session を使います。通常はファイルの種類ごとに session や PR を分けますが、ここでは中心的な概念に集中できるよう手順を簡略化しています。

このレッスンでは、次のことを行います。

- GitHub issue から新しい agent session を開始する。
- **Plan** モードで要件を定義する。
- **Autopilot** モードで新機能を実装する。
- コードをレビューする。
- ブラウザー Canvas で機能を手動検証する。

この機能の作業を続けながら、リポジトリの instruction を更新し、既存の `quality-checks` skill をカスタマイズし、MCP 検証を追加し、QA agent を作成して、機能の PR を開きます。

## シナリオ

Tailspin Toys のカタログが増え、訪問者がカテゴリと発行元でゲームを絞り込む必要があります。バックログの issue には機能が記載されていますが、複数カテゴリの組み合わせなど、コーディング前に合意すべき詳細があります。Plan モードで判断事項を決めてから、Autopilot に範囲を限定した実装を許可します。

## 背景

AI コーディング agent を開発フローに導入しても基本は変わりません。むしろ重要性が増します。多くの開発者は、次のような手順で作業します。

1. 必要な作業の詳細を記した登録済み issue を開く。
2. 作成する内容の計画を立てる。
3. コードを作成してレビューする。
4. テストを実行してコードを検証する。
5. 新機能を手動で検証する。
6. プルリクエスト (PR) を作成する。
7. コードレビューと継続的インテグレーションの両方が成功したら、コードをマージする。

> [!NOTE]
> 詳細はチームや organization によって異なりますが、ほとんどの進め方は上記の流れに沿っています。

標準的な方法で進めると、AI が生成したコードが要件を満たし、手書きコードと同じ審査を受けるようにできます。

## session mode

**session mode** は、agent にどれだけ自律的に作業させるかを制御します。prompt field の下にある dropdown から選び、いつでも変更できます。

- **Interactive**: agent と共同で作業します。agent は変更を提案し、続行前に入力を待ちます。
- **Plan**: agent がまず計画を作成します。実行前に計画をレビューして承認します。
- **Autopilot**: agent は入力を待たずにコードを書き、テストを実行して、完了するまで自律的に反復します。

Plan mode で開始して計画をレビューし、その後 Autopilot で実装します。

## issue から session を開始する

開始前に、星評価の PR がマージされ、ローカルの `main` が最新であることを確認します。

1. サイドバーの **Sessions** で Tailspin Toys リポジトリ folder を選択し、リポジトリ上部の navigation から **Issues** を選びます。既存の **Allow users to filter games by category and publisher** issue を開きます。用意された issue なので、新たに作成する必要はありません。
2. **New session** を選び、更新済みの `main` に基づく **new working tree** を選択します。

   ![GitHub Copilot app の Issue ビューで、New session ボタンを矢印で示した画面](../../../_images/app-new-session-from-issue.png)

3. issue が session に添付されていることを確認し、mode selector から **Plan** を選びます。

> [!NOTE]
> Node.js または npm が見つからない場合は、agent に `node --version` と `npm --version` を実行させます。通常の terminal では成功し、session 内では失敗する場合は、app の PATH または version manager の設定を確認してから app を完全に終了し、再起動します。失敗した操作と check を再試行してください。agent が npm を見つけられないことだけを理由に npm を再インストールしないでください。

## フィルタリング機能を計画する

計画を立てると、Copilot がコードを書く前にアプローチを確認できます。issue から始めたため、Copilot は機能要求をコンテキストとして把握しています。次を送信します。

```plaintext
Build this feature.
```

Copilot の質問に答え、計画を issue の受け入れ条件と照らし合わせます。カテゴリと発行元によるフィルタリング、アクセシブルな control、データアクセスの変更、テストが含まれていることを確認します。複数カテゴリをどう組み合わせるか、該当するゲームがない場合の動作など、不明確な点を話し合います。

計画には、プロジェクトで使っている既存 tool による lint、unit test、E2E test、type check を含めます。フィルタリング機能の実装とテストに範囲を絞り、品質ワークフローを終えた後に PR を作成します。承認前に計画の変更を依頼し、後の検証に使う issue URL と合意した説明を控えておきます。

## Autopilot を明示的に承認する

計画に問題がなければ **Approve and implement this plan**、または使用中の version で同等の選択肢を選びます。承認によって mode が切り替わると思い込まず、現在の mode を確認します。mode indicator が **Autopilot** になっていることを確認してください。

Copilot が実装を始めます。合意した計画に従ってコードを生成し、テストを実行しながら反復します。

> [!NOTE]
> 承認すると実装がすぐに始まる場合があるため、先に計画を確認してください。依存関係の不足やポート競合が報告された場合は、check が完了したと見なす前にセットアップの問題を解決します。自分が起動した server だけを停止してください。

## 実装をレビューして検証する

生成されたコードは、ほかのコードと同様、マージ前にレビューが必要です。コードを確認し、サイトを起動して動作を検証しましょう。

1. **Changes** を開き、フィルタリングの実装と test を確認します。
2. 複数カテゴリや発行元の組み合わせも含め、結果を issue と承認済みの追加条件に照らし合わせます。リポジトリの既存 instruction に従っていることも確認してください。
3. lint、unit test、E2E test、type check の結果を調べます。スキップされた check は成功ではありません。
4. 実装を承認する前に失敗を解消し、該当する check を再実行します。Playwright の E2E 設定は preview を build して配信し、ローカル server を再利用できます。テスト対象の server が前のレッスンではなく、この worktree のものか確認します。

## 新機能を試す

コードは良さそうですが、実際に動くでしょうか。前と同じようにアプリを起動し、ブラウザー Canvas でサイトを開きます。

1. 次の prompt でアプリを起動し、ブラウザー Canvas で開くよう Copilot に依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. カテゴリを選択し、結果がそのカテゴリと一致することを確認します。filter を解除して、発行元を選択し、結果がその発行元と一致することを確認します。
4. カテゴリと発行元を組み合わせ、結果を issue と承認した計画に照らし合わせます。複数カテゴリがサポートされている場合は、合意した組み合わせ方法も確認します。
5. ゲームが一致しない組み合わせも試して、空の状態を確認します。filter を解除または reset し、一覧全体が戻ることを確認します。
6. 終了したら、次の prompt で、この session 用に起動した開発 server を停止するよう Copilot に依頼します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 次のレッスンに備えてこの session を保持する

フィルタリングの PR はまだ作成もマージもしないでください。レッスン 4 から 8 まで、この session、worktree、branch を使います。次はカスタム instruction をフィルタリングのコードに適用し、その後 skill と QA を改善して、レッスン 8 でまとめた PR を作成してマージします。開発 server を停止した後、session を開いたままにし、次のレッスンで同じ session に戻ります。

## まとめと次のステップ

異なる agent mode を使い、機能を作成してレビューしました。

- GitHub issue から新しい agent session を開始した。
- **Plan** mode で要件を定義した。
- **Autopilot** mode で新機能を実装した。
- コードをレビューした。
- ブラウザー Canvas で機能を手動検証した。

次は、[カスタム instruction を使って][next-lesson]、コード生成が文書化されたプラクティスに従うようにします。

## リソース

- [GitHub Copilot app で agent session を使う][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
