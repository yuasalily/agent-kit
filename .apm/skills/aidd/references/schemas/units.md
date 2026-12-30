---
type: Rule
title: "Units Plan Document Schema"
status: draft
---

# Units Plan Document Schema
本書は`aidd-docs/intents/<intent-id>/units.md`について定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Plan`のドキュメントでは、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Plan` | 固定値。 |
| `title` | `<Unit計画の名称>` | 当該IntentのUnit計画名称。 |
| `status` | `draft` \| `reviewed` \| `accepted` | `uplan`成果物としての承認状態。 |

## 2 `impl_status`の定義
Unit一覧表の`impl_status`列は、各Unitの`impl`における二段階承認状態を表す。

| `impl_status` | 定義 |
|---|---|
| `pending` | 未着手または実装・修正中 |
| `reviewed` | `impl`のAI完了確認を通過し、人間承認待ちの状態 |
| `accepted` | `impl`の人間承認を通過し確定した状態 |

## 3 テンプレート
本文は以下のテンプレートを基準とし、`impl_status`列および各Unitの責務・境界・単独動作確認の到達点を維持する範囲で項目を追加・削除してよい。

```markdown
---
type: Plan
title: <Unit計画の名称>
status: draft
---

# Units Plan: <Unit計画の名称>
## 1 分割方針
- <Unit分割の軸、直列実行順の根拠、先行・同梱整理の方針>

## 2 Unit一覧と実行順
| `unit` | 責務 | 依存 | 対応要件 | `impl_status` |
|---|---|---|---|---|
| `0001-<unit-slug>` | <当該Unitの責務> | `-` | <対応する要件や受入基準。ない場合は「該当なし」> | `pending` |

## 3 各Unitの境界と検証到達点
### `0001-<unit-slug>`
- 対象範囲
  - <当該Unitで実現する内容>
- 先行・同梱整理
  - <整理・旧API削除の範囲。ない場合は「該当なし」>
- 対象外
  - <他Unitへ委ねる内容やスコープ外事項。ない場合は「該当なし」>
- 単独動作確認の到達点
  - <このUnit単体で自動テストおよび実物動作により合否を判定できる条件>
```
