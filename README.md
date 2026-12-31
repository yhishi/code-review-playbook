# code-review-playbook

自分のコードレビューのやり方を貯めて、育てるためのリポジトリ。

本や記事のメモ置き場ではない。日々のレビューで得た気づきと、試して効いたやり方を、**著者として / レビュアーとして / チームの仕組みとして / AI生成コードに対して**という自分の立場ごとに整理する。

## 育て方

1. レビューで気づいたことを、その場で `inbox.md` に1行書く（整理しなくてよい）
2. たまに inbox を見直して、使えそうなものを `principles.md` `playbook/` `checklists/` `harness/` に移す
3. やり方を変えるときは `experiments/` で小さく試し、結果を残す
4. 決めたことと理由は `decisions.md` に書く
5. 本や記事は `references.md` に出典として残すだけ。得た考えは自分の言葉で playbook 側に書く

## 構成

| 場所 | 役割 |
|---|---|
| `principles.md` | 自分のレビュー原則。全体を貫く考え方 |
| `inbox.md` | 気づきの捕獲場所。未整理でよい |
| `playbook/as-author.md` | PRを出す側のやり方（分割、説明、セルフレビュー、コメントの受け取り方） |
| `playbook/as-reviewer.md` | レビューする側のやり方（見る順番、観点、approve基準、コメント） |
| `playbook/team-system.md` | チームの仕組み（レビュアー選出、ガイドライン運用、指標） |
| `playbook/ai-generated-code.md` | AIが書いたコードの扱い（著者責任、AIレビューの線引き） |
| `playbook/android-kotlin.md` | Android / Kotlinのスタイル基準と、レビューでの扱い |
| `checklists/` | PRを出す前・レビューするときに実際に開くもの |
| `templates/` | PR説明、レビューコメント、実験計画の型 |
| `harness/` | CLAUDE.md / AGENTS.md の断片、AIレビュー用プロンプト、自動化候補 |
| `experiments/` | やり方を変える実験の記録 |
| `references.md` | 本・記事などの出典 |
| `decisions.md` | 判断ログ |

## ルール

- 公開リポジトリ前提。会社名、チーム名、人名、社内ツール名、具体的なコードやPRの内容は書かない。場面は抽象化してから書く（inbox も同じ）。
- 出典のある考えは、自分の言葉で書き直して出典を添える。
- `principles.md` と `playbook/` には、自分が実際にやることだけ書く。「やるべきらしいこと」は inbox に置く。
