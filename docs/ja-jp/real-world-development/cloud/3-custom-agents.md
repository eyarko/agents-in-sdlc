---
title: "演習 3 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや領域に合わせた AI assistant を作成できます。リポジトリの `.github/agents` に Markdown file を置いてエージェントを定義し、専用の指示、ベスト プラクティス、コード パターン、ドメイン知識を Copilot に与えます。チームの専門知識を再利用可能なエージェントとしてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディング プラクティスに従うセキュリティ エージェント、一貫した test pattern を保つテスト エージェントを作成できます。

カスタム エージェントはプロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、指示を定義する Markdown prompt が必要です。

### カスタム エージェントと agent skill の比較

カスタム エージェントと [agent skill][agent-skills-concept] は、Markdown file で AI に作業方法を伝える点で重なります。簡潔に言えば、**カスタム エージェントは作業者、skill は tool** です。

カスタム エージェントには独自の context window があり、作業に必要な skill や、ほかのエージェントを調整します。この演習ではアクセシビリティ エージェントがガイドラインに沿ってサイトをレビュー、更新します。その過程でプルリクエスト用 skill や、test を実行・管理する skill を呼び出すことがあります。

> [!NOTE]
> カスタム エージェントの作り方に唯一の正解はありません。AI を使うほかの場面と同様、環境とシナリオに合うようテストと反復を行います。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタム エージェントを使い、次のことを確認します。

- カスタム エージェントの定義方法。
- カスタム エージェントへのタスクの割り当て方。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近、テキストと背景のコントラストが不足していて現在のダーク テーマが読みづらいという意見が寄せられました。デザイン チームは、ユーザーがオン / オフを切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なので、できるだけ早く実装します。カスタム エージェントを使って機能を生成しましょう。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントは既に作成されています。Codespace に戻り、内容を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` を含む frontmatter が必要です。

3. 続くセクションで、アクセシブルな Web サイトのコードを生成する際の中核的な責務、アクセシビリティのベスト プラクティス、HTML・CSS・JavaScript の例、よくある落とし穴を確認します。

## issue を作成して割り当てる

Mission control は環境内のすべてのエージェント作業を管理する場所です。cloud agent にタスクを割り当て、進捗を監視し、追加の指示を出せます。高コントラスト モードの作成を Copilot に依頼しましょう。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. 空の issue を作成するため **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. 一覧から **Accessibility agent** を選びます。

   ![アクセシビリティ エージェントが選択された cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot の[カスタム エージェント][custom-agents]を確認しました。カスタム エージェントは、特定のタスクや領域に合わせた専用の AI assistant です。チームの専門知識と標準を再利用可能なエージェントにまとめ、Copilot が特定の種類の作業を効果的に進められます。

- カスタム エージェントの定義方法を確認した。
- カスタム エージェントにタスクを割り当てた。

Copilot が高コントラスト モードを実装している間に、次は mission control から[エージェント session を監視して方向付けます][next-lesson]。

## リソース

- [カスタム エージェントについて][custom-agents]
- [organization でカスタム エージェントを使う準備][org-custom-agents]
- [enterprise でカスタム エージェントを使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントを監視して管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
