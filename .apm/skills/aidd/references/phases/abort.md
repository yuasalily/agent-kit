---
type: Guide
title: "Abort Phase Guide"
status: draft
---

# Abort Phase Guide
本書は`abort`における進行中Intentの記録凍結・退避、常設正本および一時メモのロールバック、および中断確定の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/intent.md`](../schemas/intent.md)
- [`schemas/knowledge.md`](../schemas/knowledge.md)
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`
- `aidd-docs/knowledge-inbox.md`
- `<intent-id>/`配下の全ファイル
- ソースコード・自動テスト
- Git履歴

### 1.2 変更可能対象
- `<intent-id>/intent.md`の`intent_status`
- `aidd-docs/intents/aborted/<intent-id>/`へのIntentディレクトリの移動
- 当該Intentで変更した常設正本および`aidd-docs/knowledge-inbox.md`のIntent開始前状態へのロールバック

## 2 開始条件
- `<intent-id>/intent.md`の`intent_status`が`in_progress`または`close_reviewed`であること。

## 3 実施固有ルール
- 当該Intentで変更したソースコード・自動テスト、`aidd-docs/product-vision.md`、`aidd-docs/knowledge.md`、および`aidd-docs/knowledge-inbox.md`をIntent開始前の状態へ戻す。
- `<intent-id>/`配下のファイルは記録保全のため内容を変更せず、`aidd-docs/intents/aborted/<intent-id>/`へ移動する。
- `abort`では新たな質問を起票しない。既存の`open`の質問が残存していてもそのまま凍結する。

## 4 AI完了確認の固有観点
- 当該Intentで変更した常設正本および`aidd-docs/knowledge-inbox.md`がIntent開始前の状態へ戻っていること。
- `<intent-id>/`一式が欠損なく`aidd-docs/intents/aborted/<intent-id>/`へ退避されていること。
- [`governance.md`](../governance.md) 1.3.1の`abort`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- AI完了確認合格で退避先の`<intent-id>/intent.md`の`intent_status`を`abort_reviewed`にする。
- 人間承認通過で退避先の`<intent-id>/intent.md`の`intent_status`を`aborted`にする。差し戻し時は退避を戻し`in_progress`へ戻す。
