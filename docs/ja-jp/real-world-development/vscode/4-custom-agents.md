---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや領域に合わせた AI assistant を作成できます。リポジトリの `.github/agents` にある Markdown file でエージェントを定義し、専用の指示、ベスト プラクティス、コード パターン、ドメイン知識を与えます。チームは専門知識を再利用可能なエージェントとして定義できます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディング プラクティスに従うセキュリティ エージェント、一貫した test pattern を保つテスト エージェントなどです。

カスタム エージェントはプロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、指示を定義する Markdown prompt が含まれます。

### カスタム エージェントと agent skill の比較

カスタム エージェントと [agent skill][agent-skills-concept] は、Markdown file で AI の作業方法を定義する点で重なります。簡潔に区別すると、**カスタム エージェントは作業者、skill は tool** です。

カスタム エージェントには独自の context window があり、作業の一部として skill やほかのエージェントを調整できます。この演習では、アクセシビリティ カスタム エージェントがガイドラインに沿ってサイトをレビューし、更新します。その過程で、PR のワークフロー用 skill や、test を実行・管理する skill を呼び出す場合があります。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。AI を使うほかの場面と同様、環境とシナリオに合うようテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近の利用者から、テキストと背景のコントラストが不足していて現在のダーク テーマが読みにくいという意見が寄せられました。デザイン チームは、ユーザーが切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なので、できるだけ早く実装します。カスタム エージェントに機能の生成を依頼しましょう。

この演習では、次のことを行います。

- 既存のアクセシビリティ カスタム エージェントを確認する。
- Copilot Chat でアクセシビリティ エージェントを使い、高コントラスト モードを実装する。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントは既に作成されています。まず Codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しいブランチを作成します（演習 3 のフィルタリング PR とは分けて作業します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` を含む frontmatter が必要です。

3. 続くセクションに目を通します。アクセシブルな Web サイトのコードを生成する際の中核的な責務、アクセシビリティのベスト プラクティス、HTML・CSS・JavaScript のコード例、よくある落とし穴が記載されています。

## Copilot Chat でカスタム エージェントを使う

VS Code では、`.github/agents` に定義されたカスタム エージェントが Copilot Chat ビュー下部の agent dropdown に表示されます。選択すると、そのエージェントの指示と tool の範囲で chat session を開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な手順で説明します。

1. Chat ビューの agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker のスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agent dropdown（現在の agent が表示されます。通常は **default**）を選択します。
3. 使用可能な agent から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ エージェントに送ります。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案してプロジェクト ファイルを編集します。編集内容は、ファイルのパスと diff とともに chat 内に表示されます。
6. 変更されたファイルを示す **Files changed** の表示が更新されることを確認します。

> [!NOTE]
> 処理には数分かかる場合があります。Copilot は Astro component、CSS、関連 test などのファイルを実際に変更します。

次の演習では、この進行中の作業を確認して方向付けます。

## まとめと次のステップ

GitHub Copilot の[カスタム エージェント][custom-agents]を確認しました。カスタム エージェントは、特定のタスクや領域に対応する専用の AI assistant です。チームの専門知識と標準を再利用可能なエージェントにまとめ、特定の作業を効果的に進められます。

- カスタム エージェントの定義方法を確認した。
- Copilot Chat の agent mode でカスタム エージェントを使った。

次は、[エージェントの作業を監視して方向付けます][next-lesson]。変更を確認しながら、同じ session にライト モードの切り替えも追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの設定][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP server で機能をテストする][previous-lesson] | [次のレッスン: エージェントを監視して管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
