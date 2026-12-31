@AGENTS.md

<!-- 決まりの正本は AGENTS.md（どの会社の AI も読む）。この下は Claude Code だけの決まり。無ければ何も書かない -->

## Claude Code だけの決まり

- PR の作成からマージまでは `apps-workflow:pr-flow` を使う
- スキルやエージェントの定義を作る・説明文を直すときは、`skill-creator` を呼ぶ
- Claude Code の設定・プラグイン・スキルの挙動を文書に書く前に、ディスク上の現物で確かめる（会話に読み込まれた物は起動時の写し）
- 見せ方や仕組みの方向が 2 つ以上あり、好みか設計判断が要るときは、`apps-workflow:compete`（複数の AI に案を作らせて比べる）を 1 行で提案し、OK をもらってから始める
- 危なさが「高」の PR・ユーザーが「レビューして」と言ったときは、スキル `ask-other-ai` の「アプリのレビュー」のとおりに、ほかの会社の AI にもレビューさせる
- Codex は `apps-workflow` の `codex-run.sh` を通して呼び、`codex exec` を直接組み立てない
- ファイルの変更は Edit / Write で行う（シェルでの書き換えは auto モードの審査に止められることがある）
