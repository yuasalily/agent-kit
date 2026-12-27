---
type: Guide
title: "Design Phase Guide"
status: draft
---

# Design Phase Guide
本書は`design`における`<intent-id>/units/<MMMM>-<unit-slug>/design.md`の起草・修正および完了確認の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/design.md`](../schemas/design.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`
- `<intent-id>/intent.md`
- `<intent-id>/spec.md`
- `<intent-id>/architecture.md`
- `<intent-id>/units.md`
- 先行Unitの`<intent-id>/units/<MMMM>-<unit-slug>/design.md`
- `<intent-id>/questions/`
- 既存ソースコード・自動テスト

### 1.2 変更可能対象
- `<intent-id>/units/<MMMM>-<unit-slug>/design.md`
- `<intent-id>/questions/Q-<NNNN>-u<MMMM>-design-<kebab-slug>.md`
- `<intent-id>/knowledge-inbox.md`

## 2 開始条件
- `<intent-id>/units.md`が存在し`status`が`accepted`であること。
- 対象Unitより前の実行順にあるすべてのUnitの`impl_status`が`accepted`であること。

## 3 起草・修正固有ルール
- 未着手Unitを見越した先回り設計は行わず、対象Unitの責務、既存実装、および確定済み設計のみに整合させる。
- 処理ロジックより先にデータ構造、型、および外部・内部のインターフェース境界を定義する。
- 共通実装や既存APIを変更する場合は差分外への影響範囲を既存コードから確認し、全呼び出し元の移行手順と旧API削除範囲を明記する。
- 作成・更新後の`<intent-id>/units/<MMMM>-<unit-slug>/design.md`の`status`は`draft`とする。

## 4 AI完了確認の固有観点
- `<intent-id>/units.md`の対象Unitの責務・境界および確定済みの仕様・アーキテクチャと整合していること。
- 未着手Unitの先回り設計を含まず、データ構造、型、境界、エラー処理、検証計画が実装可能な粒度まで具体化されていること。
- 共通実装変更時の差分外影響および旧API削除が漏れていないこと。
- [`governance.md`](../governance.md) 1.3.2の`design`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- `<intent-id>/units/<MMMM>-<unit-slug>/design.md`の`status`を更新対象とする。
