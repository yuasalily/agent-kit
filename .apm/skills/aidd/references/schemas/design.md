---
type: Rule
title: "Unit Design Document Schema"
status: draft
---

# Unit Design Document Schema
本書は`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`について定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Design`のドキュメントでは、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Design` | 固定値。 |
| `title` | `<Unit詳細設計の名称>` | 当該Unitの詳細設計名称。 |
| `unit` | `<Unitディレクトリ名>` | 対象Unitのディレクトリ名。 |
| `status` | `draft` \| `reviewed` \| `accepted` | 承認状態。 |

## 2 テンプレート
本文は以下のテンプレートに従う。

```markdown
---
type: Design
title: <Unit詳細設計の名称>
unit: <Unitディレクトリ名>
status: draft
---

# Design: <Unit詳細設計の名称>
## 1 対象範囲と前提
- 対象Unit
  - `<Unitディレクトリ名>`
- 前提
  - <依拠する既存実装・確定済み設計>
- 対象外
  - <未着手Unitの事項など本設計で扱わない範囲>

## 2 データ構造・型・インターフェース
- <型定義、データ構造、公開および内部インターフェースのシグネチャと契約>

## 3 実現方式とエラー処理
- <主要な処理手順、状態遷移、異常系・境界条件の扱い>

## 4 既存箇所への影響と変更対象
- 変更・追加・削除対象
  - <対象ファイルと変更概要>
- 差分外への影響対処
  - <共通実装変更時の呼び出し元更新・旧API削除。ない場合は「該当なし」>

## 5 検証計画
- 先行する失敗テスト
  - <実装前に失敗を確認するテストケース>
- 自動テスト観点
  - <単体・結合テストで確認する正常系・異常系・境界値>
- 実物動作確認
  - <ビルド通過だけでなく実物を動かして取得する動作証拠の確認手順>
```
