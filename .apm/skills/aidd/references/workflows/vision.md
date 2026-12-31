---
type: Guide
title: "Vision Phase Guide"
status: draft
---

# Vision Phase Guide
`vision`における`aidd-docs/product-vision.md`の起草・修正、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/product-vision.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-vision-<kebab-slug>.md`
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 1 起草・修正フロー
`aidd-docs/product-vision.md`を作成または更新する。
1. 常設正本、作成済みのIntent内文書、および指摘や修正指示を確認する。
2. `設計・品質原則`に従い、確定済みの範囲で`aidd-docs/product-vision.md`を作成または更新し、`status`を`draft`とする。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
3. `設計・品質原則`に基づき見直す。
   - 変更可能対象の範囲内で修正できる問題がある場合は、確認待ちにせず2へ戻る。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
4. `知見候補追記フロー`を実行する。

## 2 AI完了確認フロー
`aidd-docs/product-vision.md`の完了条件を検証する。成果物本体は直接修正しない。
1. 当該フェーズの変更差分を確認する。
2. 以下の完了条件をすべて検証する。
   - `vision`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - `aidd-docs/knowledge.md`および先行する`accepted`のIntent内文書と整合している。
   - 未記入項目やプレースホルダーが残っていない。
   - 曖昧または冗長な表現がなく、製品ビジョンを一意に解釈できる。
   - [`governance.md`](../governance.md)1.3.2の`vision`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
3. すべて合格した場合は`aidd-docs/product-vision.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。
4. `知見候補追記フロー`を実行する。

## 3 人間承認フロー
`aidd-docs/product-vision.md`について人間の承認を確認し状態を更新する。
1. `aidd-docs/product-vision.md`の内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/product-vision.md`の`status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/product-vision.md`の`status`を`draft`へ戻す。
