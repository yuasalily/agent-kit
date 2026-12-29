---
type: Rule
title: "Architecture Document Schema"
status: draft
---

# Architecture Document Schema
本書は`aidd-docs/intents/<intent-id>/architecture.md`について定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Design`のドキュメントでは、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Design` | 固定値。 |
| `title` | `<アーキテクチャ設計の名称>` | 当該Intentのアーキテクチャ設計名称。 |
| `status` | `draft` \| `reviewed` \| `accepted` | 承認状態。 |

## 2 記載基準
- 処理ロジックより先に、構成要素の責務境界、データモデル、および要素間のインターフェース方針を定める。
- 既存の共通構造や基盤へ変更を加える場合は、差分外への影響範囲と対処方針を明記する。

## 3 テンプレート
本文は以下のテンプレートに従う。

```markdown
---
type: Design
title: <アーキテクチャ設計の名称>
status: draft
---

# Architecture: <アーキテクチャ設計の名称>
## 1 構成要素と責務境界
| 構成要素 | 責務 | 非責務 |
|---|---|---|
| <要素名> | <担当する責務> | <担当しない責務> |

## 2 要素間の連携とデータ境界
- <データ構造、インターフェース境界、依存方向、通信・連携方式>

## 3 技術選定と横断方針
- <採用技術、エラー処理、永続化、認証・認可、観測性などの横断方針。ない場合は「該当なし」>

## 4 既存構造への影響と移行方針
- <既存構造や共通実装への影響範囲、互換性方針、先行整理や旧構造の廃止方針。ない場合は「該当なし」>
```
