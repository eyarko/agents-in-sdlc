---
title: "演習 5 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム エージェント][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、コードベースの調査、変更の提案、ファイルの編集、command の実行を自律的に行います。VS Code の Copilot Chat では、各 tool の呼び出しやファイルの編集をリアルタイムで確認できます。diff をインラインでレビューし、個々の変更を承認または破棄し、エディターを離れずに追加の prompt で会話を方向付けできます。

この演習では、次のことを行います。

- アクセシビリティ エージェントの作業をリアルタイムで監視する。
- 提案されたファイル編集を確認して承認する。
- 進行中の session に指示を送り、高コントラスト モードに加えてライト モードを追加する。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ カスタム エージェントが、高コントラスト モードを実装しています。作業中にデザイン チームから、既定のテーマが暗すぎると感じるユーザー向けにライト モードの切り替えも追加してほしいと依頼されました。新しい会話を始めずに、既存の session を方向付けて作業を拡張します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが調査するファイル、実行する command、提案する編集が表示されます。ファイル編集は diff と **Keep** / **Undo** の操作とともに chat 内に表示されます。

1. 演習 4 で使った Copilot Chat ビューに戻ります。
2. エージェントの作業中に chat をスクロールし、tool 呼び出しを確認します。ファイルの読み取り、編集、実行を求める terminal command が表示されます。
3. 編集の diff が表示されたら、次のいずれかを選択します。
   - **Keep** を選ぶと変更を承認します。
   - **Undo** を選ぶと変更を取り消し、エージェントに再試行してもらいます。
4. chat 上部の **Files changed** を開いて、この session で変更されたファイル全体を確認することもできます。

> [!NOTE]
> terminal command の実行などに許可が必要な場合、エージェントは一時停止して **Allow** の確認を表示します。内容を確認し、許可してもよい command のみ承認してください。

5. エージェントが高コントラスト モードの実装を完了するまで待ちます。最後に変更内容の要約が表示されます。

## エージェントにライト モードを追加してもらう

高コントラスト モードができたので、同じ会話を続けてライト モードの切り替えを追加します。会話を続けると、エージェントは変更した component、style、local storage の設定方法など、前の作業のコンテキストを保持します。

1. Copilot Chat の入力欄に次の追加 prompt を送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントが既に行った変更を確認し、ライト モード向けの追加を提案します。
3. 変更ごとに diff をレビューし、**Keep** または **Undo** を選択します。
4. 望ましくない方向に進んだ場合（たとえば toggle UI を好まない方法でリファクタリングしようとする場合）は、chat 入力欄横の **Stop** で停止して、追加の説明を送ります。

> [!TIP]
> 作業中の session を方向付けると、最初からやり直すより効率的です。追加 prompt で調整（「CSS を簡潔にし、selector を重複させず CSS variable を使う」）、軌道修正（「3 つ目の toggle は追加せず、既存の設定 panel にライト モードを組み込む」）、範囲拡張（「両方の toggle に keyboard shortcut も追加する」）ができます。

## 変更内容をレビューする

commit 前に、エージェントが変更したファイル全体を確認します。

1. VS Code の **Source Control** ビューを開きます。
2. 変更ファイルの一覧をレビューします。Astro component、style、関連 test などが更新されています。
3. 変更されたファイルをいくつか開き、diff を確認します。カスタム エージェントのアクセシビリティ パターン（ARIA 属性、keyboard navigation、semantic HTML、local storage への保存）が反映されていることを確認します。
4. 問題がなければ、Source Control パネルで変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat agent mode を使い、進行中の session を監視して方向付けました。ファイル編集を確認して承認または拒否し、コンテキストを失わずに追加 prompt で作業を拡張しました。

- エージェントの作業をリアルタイムで監視した。
- 個々のファイル編集を承認または拒否した。
- 追加 prompt で進行中の session を方向付けた。

次の[レッスン][next-lesson]では、アクセシビリティの変更をプルリクエストとして公開し、この workshop でローカルのカスタム エージェントが作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode を使う][agent-mode]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
