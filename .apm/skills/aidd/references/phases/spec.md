---
type: Guide
title: "Spec Phase Guide"
status: draft
---

# Spec Phase Guide
本書は`spec`における`aidd-docs/intents/<intent-id>/spec.md`の起草・修正および完了確認の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/spec.md`](../schemas/spec.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/product-vision.md`
- `aidd-docs/knowledge.md`
- `aidd-docs/intents/<intent-id>/intent.md`
- `aidd-docs/intents/<intent-id>/questions/`
- 既存ソースコード・自動テスト

### 1.2 変更可能対象
- `aidd-docs/intents/<intent-id>/spec.md`
- `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-spec-<kebab-slug>.md`
- `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 2 開始条件
- `aidd-docs/intents/<intent-id>/intent.md`の`status`が`accepted`かつ`intent_status`が`in_progress`であること。

## 3 起草・修正固有ルール
- 既存実装および常設正本との整合を確認し、外部から観測可能な振る舞い、機能個別の非機能要件・制約、および客観的に判定可能な受入基準と検証方法を定める。
- 作成・更新後の`aidd-docs/intents/<intent-id>/spec.md`の`status`は`draft`とする。

## 4 AI完了確認の固有観点
- 内部構造、モジュール分割、技術選定、実装手段へ踏み込まず、外部観測可能な振る舞いと受入基準のみで構成されていること。
- すべての受入基準に客観的な合否判定条件と検証方法が対応していること。
- [`governance.md`](../governance.md) 1.3.2の`spec`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- `aidd-docs/intents/<intent-id>/spec.md`の`status`を更新対象とする。
