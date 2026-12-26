---
type: Rule
title: "Specification Document Schema"
status: draft
---

# Specification Document Schema
本書は`aidd-docs/intents/<intent-id>/spec.md`について定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Specification`のドキュメントでは、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Specification` | 固定値。 |
| `title` | `<仕様の名称>` | 当該Intentの仕様名称。 |
| `status` | `draft` \| `reviewed` \| `accepted` | 承認状態。 |

## 2 記載基準
- 内部構造、モジュール分割、技術選定、実装手段には踏み込まず、利用者や外部システムから観測可能な振る舞い、外部から課される非機能要件・制約、および客観的に合否判定できる受入基準と検証方法のみを記載する。

## 3 テンプレート
本文は以下のテンプレートに従う。

```markdown
---
type: Specification
title: <仕様の名称>
status: draft
---

# Specification: <仕様の名称>
## 1 目的と対象範囲
- 目的
  - <当該Intentで実現する外部価値>
- 対象
  - <仕様変更・追加の対象となる機能や外部接点>
- 対象外
  - <スコープ内または隣接する事項のうち本仕様では扱わない事項。ない場合は「該当なし」>

## 2 外部から観測可能な振る舞い
- <利用シナリオ、入力、出力、状態変化、エラー時の振る舞い>

## 3 非機能要件と制約
- <当該機能に課される性能、セキュリティ、互換性、運用制約。ない場合は「該当なし」>

## 4 受入基準と検証方法
| ID | 受入基準 | 検証方法 |
|---|---|---|
| AC-01 | <客観的に合否判定できる条件と期待結果> | <実物動作や自動テストによる確認方法> |
```
