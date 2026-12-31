# AIへの指示の断片

CLAUDE.md / AGENTS.md に入れる指示を、出典付きで貯める。
各断片には「どの指摘・失敗を防ぐためか」を添える。効かなかったものは消す。

## 断片

### Android / Kotlin スタイル

- 防ぐ指摘：スタイルのばらつき、ワイルドカードimport、命名ケースの誤り
- 出典：[Android での Kotlin のスタイルガイド](https://developer.android.com/kotlin/style-guide?hl=ja)、`../playbook/android-kotlin.md`

```text
AndroidのKotlinコードは、Google公式のKotlinスタイルガイドに従うこと。
特に、ワイルドカードimportを使わない、1行100文字まで、インデント4スペース、
型名はPascalCase、関数名はcamelCase、Unitを返す@Composable関数はPascalCase、
定数はUPPER_SNAKE_CASE（スカラーはconst）、非定数はcamelCase、
バッキングプロパティはアンダースコア接頭辞、頭字語は通常の単語として扱う
（XmlHttpRequest、newCustomerId）。
```
