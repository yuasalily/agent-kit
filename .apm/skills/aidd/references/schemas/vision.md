---
type: Rule
title: "Vision Document Schema"
status: draft
---

# Vision Document Schema
本書は`aidd-docs/product-vision.md`について定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Vision`のドキュメントでは、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Vision` | 固定値。 |
| `title` | `<製品名> Product Vision` | 製品ビジョンの名称。 |
| `status` | `draft` \| `reviewed` \| `accepted` | 承認状態。 |

## 2 テンプレート
本文は以下のテンプレートを基準とし、必要に応じて項目を追加・削除してよい。

```markdown
---
type: Vision
title: <製品名> Product Vision
status: draft
---

# <製品名> Product Vision
## 1 存在意義と対象ユーザー
- 存在意義
  - <製品が存在する理由>
- 対象ユーザー
  - <主な利用者像と利用文脈>

## 2 解決する課題と提供価値
- 解決する課題
  - <対象ユーザーが抱える本質的な課題>
- 提供価値
  - <既存の代替手段との違いを含め、製品がもたらす価値>

## 3 目指す成果と非対象
- 目指す成果
  - <長期的に実現したい状態・成功指標>
- 非対象
  - <製品として扱わない領域や方針。ない場合は「該当なし」>
```
