---
title: "演習 5: GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

この演習では、ユーザー エクスペリエンスの改善や機能追加のために、GitHub Copilot と複数のタスクに取り組みました。コードのドキュメントを追加し、デザイン チーム向けの関連ゲーム機能を作成し、高コントラストとライト モードの toggle を含むアクセシビリティ機能を実装するよう依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、作業を改善しましょう。

### シナリオ

これまで何度も確認したように、生成 AI を使ってもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期で、監督なしにタスクを実行します。安全性を確保するため、次の制約があります。

- Copilot はリポジトリの読み取りアクセスを持ち、書き込みはコード用に使用するブランチに限定されます。
- Cloud agent は GitHub Actions 内で、独立した一時的な環境を作成して作業します。
- GitHub Actions workflow の実行には、人間による承認が必要です。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP server へのアクセスも含まれます。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加するために GitHub Copilot cloud agent が作成した最初のプルリクエスト (PR) を確認します。GitHub.com の標準 PR interface を使います。

> [!NOTE]
> PR の確認時、GitHub Copilot が firewall によってブロックされたという警告が表示される場合があります。外部 MCP server への呼び出しなど、Copilot の外部リソースへのアクセスは既定で制限されているため、これは**想定どおり**です。必要に応じて [Copilot cloud agent の firewall をカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択し、PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR には **[WIP]** が付きます。その場合は完了するまで待ちます。数分かかる場合があるため、休憩したり、ここまでの学びを振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選び、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc doc comment などのドキュメントを確認します。変更内容は実行ごとに異なります。Exercise 2 の最初に確認したカスタム instruction file に由来する TSDoc doc comment、TypeScript 規約、コメント ヘッダーを探します。
6. 更新内容をレビューしたら **Conversation** タブに戻り、下へスクロールします。
7. workflow の実行が承認待ちであることを示す表示を確認します。
8. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションに workflow がキュー登録されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR で Copilot と作業するときは、変更を一方的に受け入れるだけではありません。チーム メンバーと同様に PR のコメントやコードの inline comment で Copilot にメンションできます。Copilot はコメントを確認し、対応する新しい session を開始します。結果は確定的ではないため、依頼文を厳密に指定できません。たとえば、次のような変更を依頼できます。

- 各コード file の先頭に、役割を説明する短いコメント ヘッダーを追加する。
- TypeScript と Astro file に TSDoc doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. **@copilot** をメンションし、生成されたドキュメントの変更を依頼するコメントを追加します。上記の例のいずれか、または希望する別の変更を依頼します。
2. **View Session** を選んで Copilot の作業を確認します。Copilot は変更用の新しい session を開始します。
3. PR に戻るには **Back to pull request** を選択します。

   ![プルリクエストに戻るボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業完了後、PR に新しい commit が追加されたことを確認します。
5. **Files changed** タブを選択し、変更をレビューします。

満足できるまで Copilot との反復を続けます。問題がなければ、PR を draft から ready に変更し、`main` にマージできます。

![PR をレビュー可能にする操作](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue のために Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選びます。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容を確認したら **Conversation** タブに戻り、下へスクロールします。
6. workflow の実行が承認待ちであることを示す表示を確認します。
7. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションに workflow がキュー登録されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。数分かかる場合があります。
9. **任意:** Codespace で branch に切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成した branch 名（例: **copilot/fix-8**）に `<branch-name>` を置き換えて、次の command を実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot は関連ゲーム機能を作成しました。必要に応じて cloud agent と反復し、表示する関連ゲームの数を変更したり、コメント ヘッダーや TSDoc doc comment を追加したりできます（この task はカスタム instruction の更新前に割り当てました）。前と同じように **Conversation** タブでコメントを追加すると、Copilot が確認して新しい session を開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントが実装した機能をレビューします。この PR には、演習 3 で依頼した高コントラスト モードと、演習 4 で mission control から依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選びます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR には **[WIP]** が付きます。その場合は完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注目します。
   - モードを切り替える UI component。
   - ユーザー設定を維持する local storage の使い方。
   - 高コントラスト モードとライト モードの CSS または style の変更。
   - アクセシビリティ属性（ARIA label、keyboard navigation など）。
   - モード切り替えを管理する JavaScript/TypeScript code。

6. 更新内容を確認したら **Conversation** タブに戻り、下へスクロールします。
7. workflow の実行が承認待ちであることを示す表示を確認します。
8. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションに workflow がキュー登録されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。数分かかる場合があります。
10. **任意:** Codespace で branch に切り替え、アクセシビリティ機能を手動でテストできます。ターミナルで Copilot が作成した branch 名を `<branch-name>` に置き換えて、次の command を実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ブラウザーで高コントラスト モードとライト モードの toggle をテストします。ページを再読み込みしても設定が維持されることを確認します。

アクセシビリティ エージェントが、アクセシビリティのベスト プラクティスに沿って機能を実装するよう Copilot を導いたことを確認できます。懸念や改善点があれば、前の PR と同様にコメントで **@copilot** をメンションして更新を依頼できます。

## 任意の演習 - さらにタスクを委任する

cloud agent は、実際のバックログ項目を割り当て、その間ほかの作業に集中できるときに役立ちます。リポジトリに issue を追加して Copilot に割り当て、使い方に慣れましょう。たとえば次の task があります。

- ゲーム詳細ページに支援者の関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。

- リポジトリに含まれるカスタム instruction file を確認し、後で cloud agent の出力に与える影響を確認できるようにした。
- issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期実行を確認した。
- アクセシビリティ用のカスタム エージェントを作成して使い、高コントラストとライト モードの toggle を追加した。
- Copilot agents page を mission control として使い、アクセシビリティ session を監視して方向付けた。
- cloud agent の PR をレビューして反復し、`@copilot` をメンションして変更を依頼し、workflow を承認した。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。さらに学習したい場合は、別のハーネスも役立ちます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat agent mode と MCP integration を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` を使い、ターミナルからレビュー済みの変更を 2 件届けます。

自分のリポジトリでは、次の案を試してください。

- リファクタリングやテスト カバレッジの issue を cloud agent に割り当てる。
- 別の領域向けにカスタム エージェントを作成する。
- 別の tech stack 用に `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall を設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
