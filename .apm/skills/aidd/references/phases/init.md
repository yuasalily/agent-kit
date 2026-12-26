---
type: Guide
title: "Init Phase Guide"
status: draft
---

# Init Phase Guide
本書は`init`における`<intent-id>/intent.md`の起草・修正および完了確認の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/intent.md`](../schemas/intent.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`
- 既存ソースコード・自動テスト
- 引き継ぎ元`<intent-id>/`配下のファイル

### 1.2 変更可能対象
- `<intent-id>/intent.md`
- `<intent-id>/questions/Q-<NNNN>-init-<kebab-slug>.md`
- `aidd-docs/knowledge-inbox.md`

## 2 開始条件
- 引き継ぎ開始時は引き継ぎ元Intentの`intent_status`が`aborted`であること。
- 修正・再起草時は対象`<intent-id>/intent.md`の`intent_status`が`in_progress`であること。

## 3 起草・修正固有ルール
- 呼び出し時点で変更目的・依頼内容または引き継ぎ元Intentが提示されていない場合はユーザーへ確認する。
- 引き継ぎ元Intentが指定されている場合は、`origin_intent`へ引き継ぎ元識別子を設定し、引き継ぎ元の`init`の`accepted`の質問を連番振り直しで複製する。その上で中断後に生じた1.1の参照対象との差分・矛盾を洗い出し反映する。
- 作成・更新後の`<intent-id>/intent.md`は`status: draft`および`intent_status: in_progress`とする。

## 4 AI完了確認の固有観点
- 引き継ぎ元Intentがある場合は、中断後の差分・矛盾が`accepted`の質問により解消されていること。
- [`governance.md`](../governance.md) 1.3.1の`init`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- `<intent-id>/intent.md`の`status`を更新対象とする。
