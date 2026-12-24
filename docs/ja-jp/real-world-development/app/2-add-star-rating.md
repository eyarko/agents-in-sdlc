---
title: "レッスン 2 - 星評価を追加する: 手軽な改善"
description: "GitHub Copilot app で最初の agent session を開始し、ゲーム カードを小さく変更して、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認して quick chat を試したので、**agent session** を開始してプロジェクトに最初の変更を加えます。小さな変更から始めます。ゲームのデータには星評価がありますが、ホーム ページのゲーム カードには表示されていません。agent に評価を表示させ、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- agent session を開始し、session の構成を学ぶ。
- agent に小さく範囲を絞った変更を依頼する。
- workspace の diff view で変更をレビューする。
- アプリをローカルで実行し、ブラウザーで変更を確認する。
- 最初のプルリクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。一方、ホーム ページのゲーム カードにはタイトル、カテゴリ、発行元、説明しか表示されません。最初の session で各カードに既存の評価を表示する、小さく独立した変更を agent に依頼します。

## session のしくみ

**session** は、独立した workspace で実行される agent との会話です。すべての session に専用の git worktree と branch が割り当てられるため、機能の追加とバグの修正など、複数の作業を互いに変更を競合させずに並行できます。session はリポジトリごとにグループ化されてサイドバーに表示され、選択すると切り替えられます。

session には、agent との**会話**、ファイルを調査・編集するときの agent の**tool 操作**、diff を含む**変更ファイル一覧**が表示されます。

## session を開始して変更を依頼する

新しい session でプロジェクトを調査し、機能の実装を始めましょう。[app のセットアップ][prior-lesson]で GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用に session を作成し、変更を依頼します。

1. GitHub Copilot app を開きます。すでに開いている場合は、そのまま戻ります。
2. サイドバーの上部にある **+** を選択して session を開始します。
3. リポジトリに `tailspin-toys` を選択します。
4. プロンプト ボックスの下で **new working tree** と **Interactive** モードを選び、次の prompt を送信します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. <kbd>Enter</kbd> を押して prompt を送信します。

Copilot app は最初に独立したプロジェクトのコピーである新しい worktree を作成し、機能追加に必要なファイルを調査してコードを作成します。これで Copilot app を使った新機能の追加は完了です。

## diff をレビューする

小さな変更でも、AI が生成した内容はすべてマージ前にレビューしてください。Copilot app 内で変更を確認します。

1. アプリ右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選ぶと、変更ファイルと diff が表示されます。

   ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使われる主要ファイル `GameCard.astro` にコードが追加されていることを確認します。評価があるときは表示し、`starRating` が `null` のときは `No rating yet` にする、次のような小さな block が追加されます。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot はほかの生成 AI tool と同様に確率的に動作するため、コードは上記と異なる場合があります。ただし、おおむね似た内容になるはずです。

## 変更を確認する

ブラウザーを開く前に、agent が自動チェックを実行した結果をレビューします。テストが数値の `starRating` と `null` の場合の表示を対象にしていることを確認してください。前提条件の不足やスキップされたチェックは成功ではありません。インストール要求を承認する前に内容を確認します。

コードを読むだけで動作すると判断せず、Copilot に Web サイトを起動してもらい、更新された UI を確認します。Web サイトを起動し、ブラウザー キャンバスで開いてもらいます。

> [!TIP]
> Canvas は Copilot app 内で使えるインタラクティブな widget です。後のレッスンではカスタム Canvas を確認して作成しますが、ここでは組み込みのブラウザー Canvas を使います。

1. 次の prompt を送り、アプリを起動してブラウザー Canvas で開くよう依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. 評価のあるゲーム カードに 5 点満点の値が表示されることを確認します。
4. 確認後、次の prompt でこの session 用に起動した開発 server を停止するよう依頼します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。新しいコードを既存のコードベースに取り込むプルリクエスト (PR) を作成します。

1. 右上隅にある **Create PR** を選択します。
2. 認証を求められた場合は、**Sign in with your browser** を選び、画面の指示に従います。
3. リポジトリの policy で PR 作成前に関連 issue が必要と Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR の作成を始めます。
5. chat のすぐ上にある **PR** bubble を選択し、review pane で PR を開きます。必要に応じてここでレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しい dialog で **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って最初の変更をリリースしました。

- agent session を開始し、session の構成を学んだ。
- agent にゲーム カードの小さな変更を依頼した。
- workspace の diff view で変更をレビューした。
- アプリをローカルで実行し、ブラウザーで星評価を確認した。
- PR 1 を作成して check をレビューし、明示的にマージした。

次は、[フィルタリング issue から始めて Plan モードと Autopilot モードを使い][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot app で agent session を使う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして設定する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
