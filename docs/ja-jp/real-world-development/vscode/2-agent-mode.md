---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの簡単な変更でも、通常は複数のファイルを更新し、テストなどを実行する必要があります。開発者は必要なファイルを探して変更し、テストを実行して問題を修正し、変更が漏れたファイルを見つけて再度更新します。作業は続きます。

ここで役立つのが Copilot Agent Mode です。

Agent Mode は IDE 内でより自律的に動作します。開発者と同様に、既存のプロジェクト構造を調べ、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けです。agent mode は IDE 内で動作し、すばやくフィードバックを得ながら作業できます。cloud agent はチームの同僚のように非同期で作業し、issue とプルリクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、連携した変更を行う方法。
- UI とデータ レイヤーにまたがる機能を Agent Mode で実装する方法。
- Copilot が生成した変更とテストを、コードベースにマージする前にレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリと発行元で絞り込めるようにします。前の演習で publishers helper を追加しました。今回は Copilot Agent Mode を使って、データ レイヤー、UI、テストの残りの作業を完了します。

## Tailspin Toys Web サイトを起動する

変更を加える前に、Tailspin Toys Web サイトの現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームを一覧表示し、詳細を表示できます。単一の Astro app であり、ビルド時にページを静的 HTML としてレンダリングします。ページは frontmatter 内で Drizzle ORM を通じてローカル SQLite データベースに直接問い合わせます。別のバックエンド API やクライアント側 UI framework はありません。再利用可能なデータアクセス helper は `src/lib/` にあり、インタラクティブな機能には標準 DOM API を使う小さな Astro `<script>` を使います。

### Web サイトを起動する

1. 前の演習の後、`main` に戻っていることを確認して Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内で新しいターミナルを開きます。
3. フィルタリング用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server が準備できると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザーを開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは Web server をホストする Codespace へのプライベート tunnel です。

### Web サイトを確認する

サイトを起動したら、機能を確認できます。

- **ホーム ページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な手順で説明します。

サイトは動作しますが、新しい機能を追加したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトを作成したときに issue のバックログも作成されています。GitHub Copilot に表示を依頼します。

1. Chat ビューの agent dropdown で **Agent** を選択します。Agent は複数ファイルにわたって自律的に計画と実装を行い、ターミナル command や tool を使います。

   ![Chat ビューの agent picker のスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップ作成時に Claude Sonnet 4.5 を使ったため、手順に含めています。結果をある程度そろえて学習しやすくするためですが、LLM は確率的に動作するため、提案内容が異なる場合があります。これは想定どおりです。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP command を使う場合がありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信し、issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示する command を実行します。
5. Copilot が生成した issue の一覧を確認します。

Copilot は、ユーザーにとって有用と考える順に issue を整理します。

## Instruction file を確認する

コード生成を始める前に、Copilot にコンテキストを渡す instruction file を確認します。Web サイトへの機能追加の方法が記載された [user interface (UI) instruction][ui-instructions] を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の全体的なガイダンスを確認します。
   - アーキテクチャの概要。
   - component の設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、各ファイル種別向けの instruction file へのリンク。

> [!TIP]
> instruction file から、ほかの instruction file やプロジェクト内のファイルを参照できます。パスは instruction file からの相対パスです。これにより指示を再利用し、複雑な内容を小さく分割し、参考にできる例やテンプレートを提供できます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 点を更新する必要があります。

- データ レイヤー (`src/lib/`) のフィルタリング ロジックを追加または調整する。
- フィルタリングの動作を対象とするテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースに変更をマージする前に、テストを実行して成功を確認します。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して instruction file を追加します。

   ![UI instruction file を選択する例のスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent dropdown で **Agent** が選択されていることを確認します。
4. モデルが引き続き **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 issue に基づき、次のプロンプトで機能を実装するよう依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、データ レイヤー helper、UI、テストなど関連ファイルを探して変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更してテストを実行するため、数分かかる場合があります。作業中にコード エディターに **Keep** と **Undo** が表示される場合があります。作業中に選択する必要はなく、完了するとすべての変更に対して **Keep** または **Undo** が表示されます。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat でテスト実行の確認を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。Copilot はコード生成とテストを繰り返し、問題が見つからなくなるまで対応します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. すべて動作し、コードのレビューも完了したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys Web サイトに機能を追加する方法を確認しました。

- UI とデータ レイヤーにわたって新機能を実装する。
- プロジェクトを調査し、関連ファイルを特定して、連携した変更を行う。
- 生成された変更とテストを、コードベースにマージする前にレビューする。

次は、[Playwright MCP server で機能をテストし][next-lesson]、プルリクエストを作成します。

### 追加演習 - ページネーションを実装する

ゲーム一覧が増えると、ページネーションが必要になります。この演習で学んだスキルを使い、Copilot にページネーションを追加するよう依頼します。次の点を検討してください。

- 既存の instruction file を使うなど、ベスト プラクティスに従う。
- ページ サイズをユーザーが選べるようにするか、固定するかを決める。
- 希望する実装に必要な指針をプロンプトで伝える。
- Copilot と反復し、変更を依頼してコンテキストを補足する。これは Copilot を使う通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: 役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
