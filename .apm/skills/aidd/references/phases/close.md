---
type: Guide
title: "Close Phase Guide"
status: draft
---

# Close Phase Guide
本書は`close`における整合性検証、`aidd-docs/knowledge.md`への知識反映、およびIntent完了確定の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/intent.md`](../schemas/intent.md)
- [`schemas/knowledge.md`](../schemas/knowledge.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`
- `aidd-docs/knowledge-inbox.md`
- `<intent-id>/`配下の全ファイル
- ソースコード・自動テスト

### 1.2 変更可能対象
- `<intent-id>/intent.md`の`intent_status`
- `aidd-docs/knowledge.md`
- `aidd-docs/knowledge-inbox.md`
- `<intent-id>/questions/Q-<NNNN>-close-<kebab-slug>.md`

## 2 開始条件
- `<intent-id>/intent.md`の`intent_status`が`in_progress`であること。
- 当該Intent内の作成済み成果物および`aidd-docs/product-vision.md`がすべて`accepted`であること。
- `<intent-id>/units.md`が存在し、すべてのUnitの`impl_status`が`accepted`であること。
- 当該Intent内に`open`の質問が存在しないこと。

## 3 実施固有ルール
- Intent内の全成果物、`accepted`の質問、およびソースコード・自動テストの整合性を検証する。不整合が見つかった場合は修正せず、対象フェーズへの手戻りを報告する。
- `aidd-docs/knowledge-inbox.md`およびIntent内で得られた知見を精査し、コードやテストから直接読み取れないシステム横断の知識・制約のみを`aidd-docs/knowledge.md`へ反映する。
- 精査完了後、`aidd-docs/knowledge-inbox.md`の未整理候補をクリアする。

## 4 AI完了確認の固有観点
- 2の開始条件をすべて満たし、Intent内の成果物、意思決定記録、および実装の間に未解消の不整合がないこと。
- `aidd-docs/knowledge.md`が[`schemas/knowledge.md`](../schemas/knowledge.md)に準拠し、`aidd-docs/knowledge-inbox.md`の未整理候補がクリアされていること。
- [`governance.md`](../governance.md) 1.3.1の`close`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- AI完了確認合格で`<intent-id>/intent.md`の`intent_status`を`close_reviewed`にする。
- 人間承認通過で`<intent-id>/intent.md`の`intent_status`を`completed`にする。差し戻し時は`in_progress`へ戻す。
