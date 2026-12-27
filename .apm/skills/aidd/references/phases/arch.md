---
type: Guide
title: "Arch Phase Guide"
status: draft
---

# Arch Phase Guide
本書は`arch`における`<intent-id>/architecture.md`の起草・修正および完了確認の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/architecture.md`](../schemas/architecture.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`
- `<intent-id>/intent.md`
- `<intent-id>/spec.md`
- `<intent-id>/questions/`
- 既存ソースコード・自動テスト

### 1.2 変更可能対象
- `<intent-id>/architecture.md`
- `<intent-id>/questions/Q-<NNNN>-arch-<kebab-slug>.md`
- `<intent-id>/knowledge-inbox.md`

## 2 開始条件
- `<intent-id>/intent.md`の`status`が`accepted`かつ`intent_status`が`in_progress`であること。

## 3 起草・修正固有ルール
- `<intent-id>/spec.md`が存在しない場合は既存ソースコード・自動テストおよび`<intent-id>/intent.md`を仕様の前提とする。
- 処理ロジックの詳細より先に構成要素の責務境界、データモデル、および要素間のインターフェース方針を固める。
- 既存構造や共通実装へ変更を加える場合は差分外への影響範囲を確認し、移行・整理方針を明記する。
- 作成・更新後の`<intent-id>/architecture.md`の`status`は`draft`とする。

## 4 AI完了確認の固有観点
- 確定済みの仕様または既存システムの要件と矛盾せず、構成要素の責務境界と依存方向が明確であること。
- 既存構造や共通実装を変更する場合に、差分外への影響範囲と対処方針が漏れていないこと。
- [`governance.md`](../governance.md) 1.3.2の`arch`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- `<intent-id>/architecture.md`の`status`を更新対象とする。
