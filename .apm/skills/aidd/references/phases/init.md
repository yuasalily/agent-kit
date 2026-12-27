---
type: Guide
title: "Init Phase Guide"
status: draft
---

# Init Phase Guide
`init`における`aidd-docs/intents/<intent-id>/intent.md`の起草・修正、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/intent.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-init-<kebab-slug>.md`
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 1 起草・修正フロー
`aidd-docs/intents/<intent-id>/intent.md`を作成または更新する。
1. 変更目的や依頼内容が未提示の場合は人間へ確認する。
2. 新規作成時は、`aidd-docs/knowledge.md`の`Intent開始前に実施すること`を実行する。
3. 既存資産、当該Intent内の`accepted`の質問、および指摘や修正指示を踏まえ、`aidd-docs/intents/<intent-id>/intent.md`を作成または更新する。`status`は`draft`、`intent_status`は`in_progress`とする。
4. 未決定論点がある場合は質問起票フローを実行し、確定済みの範囲まで`aidd-docs/intents/<intent-id>/intent.md`へ反映する。
5. 品質見直し・修正フローを実行する。
6. `aidd-docs/intents/<intent-id>/knowledge-inbox.md`追記フローを実行する。
7. 変更確定フローを実行する。

## 2 AI完了確認フロー
`aidd-docs/intents/<intent-id>/intent.md`の完了条件を検証する。成果物本体は直接修正しない。
1. 以下の完了条件をすべて検証する。
   - `init`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - 未記入項目やプレースホルダーが残っていない。
   - 曖昧または冗長な表現がなく、意図を一意に解釈できる。
   - [`governance.md`](../governance.md)1.3.1の`init`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
2. すべて合格した場合は`aidd-docs/intents/<intent-id>/intent.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、必要に応じて質問起票フローを実行した上で指摘内容を報告する。
3. `aidd-docs/intents/<intent-id>/knowledge-inbox.md`追記フローを実行する。
4. 変更確定フローを実行する。

## 3 人間承認フロー
`aidd-docs/intents/<intent-id>/intent.md`について人間の承認を確認し状態を更新する。
1. `aidd-docs/intents/<intent-id>/intent.md`の内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/intent.md`の`status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について質問起票フローを実行し、`aidd-docs/intents/<intent-id>/intent.md`の`status`を`draft`へ戻す。
4. 変更確定フローを実行する。
