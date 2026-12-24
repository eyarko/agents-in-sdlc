---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、フィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも必要な作業があります。手動でコードを検証し、instruction file を使って標準に従うようにできました。次に、テスト、lint、継続的インテグレーション (CI) のほかの項目を扱います。

こうした作業には **agent skill** が適しています。skill は、これらの操作を適切に実行する方法を Copilot に伝えます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認する。
- 結果のレポート形式をカスタマイズする。
- skill を再読み込みして実行する。

## シナリオ

Tailspin Toys は、unit test、lint、type check に `quality-checks` skill を使っています。チームは結果を読みやすくするためにレポートを改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用可能なタスクの指示、実行可能な script、補助 resource をまとめ、必要なときに agent が読み込めるようにします。基本構成は、skill 名のフォルダーと、その中にある `SKILL.md` です。Markdown には skill の目的を示す name と description の frontmatter、概要、呼び出す条件のガイダンスが含まれます。呼び出された skill が使う script や resource を、サブフォルダーに追加することもできます。

> [!NOTE]
> skill に追加のファイルやフォルダーは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存の command を使うため、`SKILL.md` だけで構成されています。

skill はプロジェクト内の `.github/skills` に置くと、チームが共有して再利用できます。また、ユーザーの skill folder `~/.copilot/skills` に置くこともできます。

## skill を確認する

Tailspin Toys チームが unit test、lint、type check の実行用に作成した `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。description によって Copilot は skill を呼び出す場面を判断します。
3. instruction を読み、テストや lint を行う手順を確認します。
4. **Results output formatting** セクションがまだないことを確認します。

## 変更前に skill を実行する

Copilot CLI では、skill を直接呼び出したり、自然言語で実行を依頼したりできます。3 種類のチェックを実行してもらいましょう。

1. フィルタリングの会話に Interactive モードで戻ります。
2. 次の prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されたレポートを確認します。

## レポートをカスタマイズする

実行したチェック、成功したかどうか、tool が報告した内容を示す、より適切なレポートにします。

1. `.github/skills/quality-checks/SKILL.md` をもう一度開きます。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更した skill は、会話を再起動せずに Copilot CLI から再読み込みできます。

1. 次の command を実行します。

   ```plaintext
   /skills reload
   ```

2. 前と**まったく同じ prompt**を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されたレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。

- unit test、lint、type check を実行する `quality-checks` skill を確認した。
- 結果のレポート形式をカスタマイズした。
- skill を再読み込みして実行した。

この変更は機能 PR に含まれます。次は、[Playwright MCP server][next-lesson]を通じて Copilot にサイトを操作してもらいます。

## ほかの skill の例

コミュニティの次の例は参考資料であり、演習で追加の作業を行う必要はありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
