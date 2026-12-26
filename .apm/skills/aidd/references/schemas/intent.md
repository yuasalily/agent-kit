---
type: Rule
title: "Intent Document Schema"
status: draft
---

# Intent Document Schema
本書は`aidd-docs/intents/<intent-id>/intent.md`について定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Intent`のドキュメントでは、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Intent` | 固定値。 |
| `id` | `<intent-id>` | 当該Intentの識別子。 |
| `title` | `<Intentの名称>` | Intentの名称。 |
| `status` | `draft` \| `reviewed` \| `accepted` | `init`成果物としての承認状態。 |
| `intent_status` | `in_progress` \| `close_reviewed` \| `completed` \| `abort_reviewed` \| `aborted` | Intent全体のライフサイクル状態。 |
| `origin_intent` | `<intent-id>` \| `-` | 引き継ぎ元の`aborted`のIntent識別子。引き継ぎがない場合は`-`。 |

## 2 状態と変更可否
`intent_status`と`status`は常に下表の組み合わせのいずれかを満たさなければならない。`intent_status`が`completed`および`aborted`以外のIntentを進行中のIntentと呼ぶ。

| `intent_status` | 許容する`status` | Intent配下の変更可否 | 定義 |
|---|---|---|---|
| `in_progress` | `draft` \| `reviewed` \| `accepted` | 変更可 | 進行中のIntent。 |
| `close_reviewed` | `accepted` | 変更可 | `close`のAI完了確認を通過し、人間承認待ちの状態。 |
| `completed` | `accepted` | 変更不可 | `close`の人間承認を通過し、完了が確定した状態。 |
| `abort_reviewed` | `draft` \| `reviewed` \| `accepted` | 変更可 | `abort`のAI完了確認を通過し、人間承認待ちの状態。 |
| `aborted` | `draft` \| `reviewed` \| `accepted` | 変更不可 | `abort`の人間承認を通過し、中断・凍結された状態。 |

## 3 テンプレート
本文は以下のテンプレートに従う。

```markdown
---
type: Intent
id: <intent-id>
title: <Intentの名称>
status: draft
intent_status: in_progress
origin_intent: -
---

# Intent: <Intentの名称>
## 1 背景と目的
- 背景
  - <変更が必要となった課題・経緯>
- 目的・到達点
  - <本Intent完了時に実現されているべき状態>
- 対象外
  - <スコープ内または隣接する事項のうち本Intentでは扱わない事項。ない場合は「該当なし」>
- 引き継ぎ事項
  - <origin_intent指定時は引き継ぎ元からの変更点・解消した差分。ない場合は「該当なし」>
```
