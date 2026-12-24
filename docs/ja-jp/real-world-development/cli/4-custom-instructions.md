---
title: "レッスン 4 - カスタム instruction で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリング機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合は、その指針を Copilot が参照できるようにします。[instruction file][instruction-files] には、必要なコードだけでなく、その構成方法も記述できます。フィルタリング機能を作成したので、Copilot が使った instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file が、エージェントにどのように伝わるかを確認する。
- コーディング標準に沿うよう instruction file を更新する。
- instruction file がコードに与える影響を確認する。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` にある export された関数には、`db` 引数がある場合はその説明も含め、目的、パラメーター、戻り値を TSDoc/JSDoc で記述する。
- 再利用可能な Astro component には `Props` の契約を記述し、関連コードの変更時にはコメントも最新に保つ。
- 既存のフォーマットと lint の指針を維持する。

instruction file を使い、Copilot がこうしたプラクティスに沿ってタスクを実行できるようにします。

## Instruction file

カスタム instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を伝えられます。これにより、より適切な提案やコード スニペットを得やすくなります。コーディング規約、利用するライブラリ、コメントの要件などを指定できます。instruction はリポジトリ全体にも、特定のファイル種別にも適用できます。

instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送られる単一の instruction file です。使用する技術スタック、プロジェクトの概要、ベスト プラクティスなど、ほとんどのリクエストに関係する情報を記述します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを記述します。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成に使われます。コード補完や next-edit suggestion には使われません。環境によっては、[ほかの形式の instruction file][custom-instructions-support] もサポートされます。

## このプロジェクトのカスタム instruction file を確認する

スターター プロジェクトには、すでに複数の instruction file があります。変更による影響を見る前に、内容を確認しましょう。

1. Codespace に戻ります。
2. Codespaces のエディター（ターミナルではありません）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。この instruction は、このリポジトリで Copilot を使うすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro、Drizzle のデータ レイヤー、テストなどの instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、instruction を適用するファイルを決める glob パターンです。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や既存のプロジェクト ファイルへのリンクを確認します。大きな instruction を再利用しやすい小さな単位に分け、コード生成時に参考にする例を示せます。

## チームの指針に合わせて instruction file を更新する

既存の `copilot-instructions.md` に、生成する TypeScript のドキュメントを TSDoc コメントで記述するルールを追加します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを見つけます（35 行目付近です）。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新した指針を適用する

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。instruction の更新後、フィルタリングの会話を終了して再開し、機能のコンテキストを保ったまま新しい指針を読み込ませます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して終了します。会話は自動的に保存されます。
2. `game-filters-cli` ブランチでリポジトリのルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   メッセージが表示されたら、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新した指針を適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、内容を正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを得る仕組みを確認し、新しい標準を機能に適用しました。

- リポジトリの instruction とパス単位の instruction file がエージェントに伝わる方法を確認した。
- instruction file を更新し、コーディング標準に沿うようにした。
- instruction file がコードに与える影響を確認した。

次は、再利用可能な `quality-checks` skill を[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI のカスタム instruction を追加する][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム instruction を書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
