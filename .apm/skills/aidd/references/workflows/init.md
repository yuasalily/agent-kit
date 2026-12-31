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
1. 事前確認と準備を行う。
   - 変更目的や依頼内容が未提示の場合は人間へ確認する。
   - 新規作成時は、`Intent開始前に実施すること`を実行する。
   - 常設正本、作成済みのIntent内文書、および指摘や修正指示を確認する。
2. `設計・品質原則`に従い、確定済みの範囲で`aidd-docs/intents/<intent-id>/intent.md`を作成または更新する。`status`は`draft`、`intent_status`は`in_progress`とする。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
3. `設計・品質原則`に基づき見直す。
   - 変更可能対象の範囲内で修正できる問題がある場合は、確認待ちにせず2へ戻る。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
4. `知見候補追記フロー`を実行する。

## 2 AI完了確認フロー
`aidd-docs/intents/<intent-id>/intent.md`の完了条件を検証する。成果物本体は直接修正しない。
1. 当該フェーズの変更差分を確認する。
2. 以下の完了条件をすべて検証する。
   - `init`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - 未記入項目やプレースホルダーが残っていない。
   - 曖昧または冗長な表現がなく、意図を一意に解釈できる。
   - [`governance.md`](../governance.md)1.3.1の`init`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
3. すべて合格した場合は`aidd-docs/intents/<intent-id>/intent.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。
4. `知見候補追記フロー`を実行する。

## 3 人間承認フロー
`aidd-docs/intents/<intent-id>/intent.md`について人間の承認を確認し状態を更新する。
1. `aidd-docs/intents/<intent-id>/intent.md`の内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/intent.md`の`status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/intents/<intent-id>/intent.md`の`status`を`draft`へ戻す。
