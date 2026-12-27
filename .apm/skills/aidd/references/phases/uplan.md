---
type: Guide
title: "Uplan Phase Guide"
status: draft
---

# Uplan Phase Guide
本書は`uplan`における`<intent-id>/units.md`の起草・修正および完了確認の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/units.md`](../schemas/units.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`
- `<intent-id>/intent.md`
- `<intent-id>/spec.md`
- `<intent-id>/architecture.md`
- `<intent-id>/questions/`
- 既存ソースコード・自動テスト

### 1.2 変更可能対象
- `<intent-id>/units.md`
- `<intent-id>/questions/Q-<NNNN>-uplan-<kebab-slug>.md`
- `<intent-id>/knowledge-inbox.md`

## 2 開始条件
- `<intent-id>/intent.md`の`status`が`accepted`かつ`intent_status`が`in_progress`であること。

## 3 起草・修正固有ルール
- 単一Unitで完結する変更であっても`<intent-id>/units.md`を作成する。
- 各Unitは単独で実装と実物動作検証まで完結できる粒度へ分割し、機能追加に先行または同梱すべき整理および旧API削除の範囲を各Unitへ割り当てる。
- 新規追加する各Unitの`impl_status`は`pending`とし、`<intent-id>/units.md`の`status`は`draft`とする。

## 4 AI完了確認の固有観点
- 確定済みの仕様およびアーキテクチャの要件がいずれかのUnitへ漏れなく割り当てられていること。
- 各Unitが単独で実装と実物動作検証まで完結でき、直列実行順に循環や依存逆転がないこと。
- 先行または同梱すべき整理および旧API削除の範囲が明記されていること。
- [`governance.md`](../governance.md) 1.3.2の`uplan`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- `<intent-id>/units.md`の`status`を更新対象とする。
