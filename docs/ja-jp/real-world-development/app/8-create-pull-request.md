---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "filter、instruction、skill の更新、QA profile、test をまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

filter の実装、instruction の更新、skill の更新、品質保証 (QA) profile、test がすべて1つの branch に保存されています。まとめてレビューして pull request を作成しましょう。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA agent をいくつかの PR に分けます。ワークショップを簡潔にするため、filter と品質 workflow 全体を1つの session と branch で進め、この PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学ぶ。
- 機能の PR 全体と検証の証拠を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

## シナリオ

filter の workflow 全体を通じて、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys は、マージの許可を開発者の管理下に置きながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、GitHub Copilot app で pull request をマージするまでに必要な残りの作業を自動化します。有効にすると、app の session が PR を読み取り、失敗した continuous integration (CI) check の修正、review comment への対応、必要に応じた rebase など、マージを妨げている問題に対処し、GitHub が許可次第マージします。バックグラウンドで動作し、app の再起動後も継続し、PR がマージされると自動的に無効になります。

これまでは、自分で **Merge pull request** を選択していました。Agent Merge にその役割を任せることはできますが、コードの編集やマージには明示的な許可が必要です。マージを許可する前に、Agent Merge に認める操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが完了したので、Agent Merge に PR の処理を任せましょう。

1. agent picker で **Default agent** を選びます。
2. **Create PR** の横にある dropdown を選びます。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。dropdown の項目を選んだだけでは開始されません。

Agent Merge が開始されると、次の処理を行います。

- title と description を含む PR を作成する。
- issue から session を開始した場合、description の本文で関連 issue を参照する。
- target branch に対して rebase するか、マージ競合に対処する。
- CI を監視し、すべての check が成功するようにする。
- 他の開発者や Copilot code review からの feedback を監視し、comment を解決するために変更する。
- すべての check が成功した後、必要に応じて PR を自動的にマージする。

すべての check が成功したら Agent Merge が PR をマージできるようにします。

5. マージの許可を与える前に、PR の diff と検証の証拠をレビューします。
6. **Agent Merge** の横にある dropdown を選びます。
7. **Merge pull request** にチェックが付いていることを確認します。
8. agent に明示的にマージを依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 進行状況を確認し、報告された阻害要因を解消します。続行する前に、PR の status が **Merged** であることを確認します。マージ許可が有効になっていることや agent が実行中であることだけでは、マージ完了の確認になりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護ルールや権限不足を回避しません。続行する前に、それらの阻害要因を解消してください。

## まとめと次のステップ

コードの生成、テストと検証、PR の処理など、開発プロセスの複数の部分を自動化しました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学んだ。
- 機能の PR 全体と検証の証拠を確認した。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認した。

次は、[既存の canvas を使って triage canvas を作成し][next-lesson]、agent と一緒に作業を確認、計画、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
