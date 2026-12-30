---
type: Rule
title: "Question Document Schema"
status: draft
---

# Question Document Schema
本書は`aidd-docs/intents/<intent-id>/questions/`直下に配置する質問・意思決定履歴ファイルについて定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Question`のドキュメントでは、`status`に以下の4値を使用し、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Question` | 固定値。 |
| `id` | `Q-<NNNN>` | 当該Intentの質問識別子。 |
| `title` | `<論点の名称>` | 解決する論点・判断事項を表す名称。 |
| `phase` | `<phase>` | 質問の対象フェーズ。 |
| `unit` | `<Unitディレクトリ名>` \| `-` | 質問の対象Unit。ない場合は`-`。 |
| `status` | `open` \| `accepted` \| `obsolete` \| `rejected` | 質問・意思決定の状態。 |

## 2 状態と変更可否
質問ファイルは`aidd-docs/intents/<intent-id>/questions/`直下に配置され、常に下表のいずれかの状態を満たさなければならない。

| `status` | 定義 | 変更可否 |
|---|---|---|
| `open` | 選択肢の採否が未確定の状態。 | 変更可 |
| `accepted` | 選択肢が採択され、当該Intent内で現在有効な決定である状態。 | `status`のみ変更可 |
| `obsolete` | 過去に採択された後、別の決定や手戻りにより無効となった状態。 | 変更不可 |
| `rejected` | 前提誤りや検討不要により論点自体が取り下げられた状態。 | 変更不可 |

## 3 テンプレート
本文は以下のテンプレートを基準とし、必要に応じて項目を追加・削除してよい。人間の指示等で最初から`accepted`として起票し、選択肢の比較が不要な場合は`## 3 選択肢と比較`を省略してよい。

```markdown
---
type: Question
id: Q-<NNNN>
title: <論点の名称>
phase: <phase>
unit: <Unitディレクトリ名または->
status: <openまたはaccepted>
---

# Q-<NNNN>: <論点の名称>
## 1 論点と背景
- 論点
  - <決定が必要な単一の判断事項>
- 背景・前提
  - <論点が生じた経緯、関連する既存資産や先行決定>

## 2 決定内容
- 採択結果
  - <`open`時は「未決定」。確定時は採択した選択肢・方針、または`rejected`の内容>
- 決定理由・補足
  - <`open`時は「未決定」。確定時は選択理由や条件>

## 3 選択肢と比較
| 選択肢 | 概要 | 利点 | 欠点・リスク |
|---|---|---|---|
| A | <案Aの概要> | <利点> | <欠点・リスク> |
| B | <案Bの概要> | <利点> | <欠点・リスク> |

- 推奨案
  - <AIの推奨選択肢とその根拠>
```
