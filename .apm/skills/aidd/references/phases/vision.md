---
type: Guide
title: "Vision Phase Guide"
status: draft
---

# Vision Phase Guide
本書は`vision`における`aidd-docs/product-vision.md`の起草・修正および完了確認の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/vision.md`](../schemas/vision.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/intents/<intent-id>/intent.md`
- `aidd-docs/intents/<intent-id>/questions/`
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`

### 1.2 変更可能対象
- `aidd-docs/product-vision.md`
- `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-vision-<kebab-slug>.md`
- `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 2 開始条件
- `aidd-docs/intents/<intent-id>/intent.md`の`status`が`accepted`かつ`intent_status`が`in_progress`であること。

## 3 起草・修正固有ルール
- `aidd-docs/product-vision.md`が存在しない場合は新規作成し、存在する場合は改定する。
- 作成・更新後の`aidd-docs/product-vision.md`の`status`は`draft`とする。

## 4 AI完了確認の固有観点
- `aidd-docs/intents/<intent-id>/intent.md`の目的と整合していること。
- [`governance.md`](../governance.md) 1.3.2の`vision`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- `aidd-docs/product-vision.md`の`status`を更新対象とする。
