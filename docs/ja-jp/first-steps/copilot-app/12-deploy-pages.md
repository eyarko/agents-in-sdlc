---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app で Pages workflow を設定し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages にデプロイして、Space Quiz を公開しましょう。Copilot は workflow を準備し、デプロイを案内できますが、変更をレビューし、サイトが公開されたことを確認するのは開発者の役割です。

このレッスンでは、次のことを行います。

- Copilot に GitHub Pages のデプロイ設定を依頼する。
- マージ前に workflow とプルリクエストをレビューする。
- デプロイを確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz は GitHub リポジトリにありますが、簡単に試せる方法はありません。単一ファイルのサイトを GitHub Pages で公開すれば、server や runtime dependency を追加せずに、公開 URL で利用できるようになります。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> プルリクエストを作成すると、コードの commit と push が行われる場合があります。prompt を送る前に承認設定と対象リポジトリを確認してください。**Approve all** が有効な場合、別途承認を求める画面は表示されません。

`space-quiz` の Copilot app session で次の prompt を送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## workflow とプルリクエストをレビューする

1. README は、リポジトリにまだ存在しない場合に限り追加されていることを確認します。
2. workflow の build と deployment、trigger、permissions など、プルリクエストの変更をレビューします。
3. workflow が未マージのプルリクエストからではなく、既定のブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された diff をレビューします。マージを許可する前に、必須のプルリクエスト check が成功するまで待ちます。

## マージとデプロイを許可する

> [!WARNING]
> 次の prompt は、レビュー済みプルリクエストのマージ、リポジトリの Pages 設定変更、サイトの公開を agent に許可します。レビューを終え、対象のリポジトリと PR を確認してから送信してください。承認設定によっては、追加確認なしで実行されます。

`<PR_NUMBER>` をレビューしたプルリクエスト番号に置き換えて、別の prompt として送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Space Quiz の PR をマージする段階、Build website・Upload artifact・Deploy to Pages の step が成功した GitHub Actions の実行、yourname.github.io/space-quiz/ で公開された Space Quiz を示す 3 段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで追跡します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

agent が Pages を有効にしたり PR をマージしたりできない場合は、提示された具体的な手順に従います。デプロイが成功して公開サイトを読み込めるようになるまで、作業が完了したと判断しないでください。

## まとめと次のステップ

Space Quiz が公開され、agent の報告を信頼するだけでなく、実際にデプロイを確認できました。[レッスン 13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
