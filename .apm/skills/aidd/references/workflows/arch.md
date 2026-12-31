---
type: Guide
title: "Arch Phase Guide"
status: draft
---

# Arch Phase Guide
`arch`における`aidd-docs/intents/<intent-id>/architecture.md`の起草・修正、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/architecture.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-arch-<kebab-slug>.md`
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 1 起草・修正フロー
`aidd-docs/intents/<intent-id>/architecture.md`を作成または更新する。
1. 事前確認を行う。
   - 常設正本、作成済みのIntent内文書、変更履歴、および指摘や修正指示を確認する。
   - 影響を受ける既存構造、境界、および現行構造の経緯を把握する。
2. `設計・品質原則`に従い、確定済みの範囲で`aidd-docs/intents/<intent-id>/architecture.md`を作成または更新し、`status`を`draft`とする。
   - 構成要素の責務境界、データモデル、依存方向、および要素間のインターフェース方針を設計する。
   - 前例のない構造判断や重要な設計選択では2〜3案を比較し、各状態の所有者が単一で、1つの目的に対する手段が1つに絞られ、呼び出し元が知るべき事項が最小になる構造を選ぶ。
   - 既存構造や共通実装を変更する場合は、呼び出し元、データ形式、設定、外部境界、および下流処理を含む差分外への影響範囲を確認し、移行・整理および旧構造の廃止方針を定める。
   - 構造選択や技術方針に未決定論点がある場合は`質問起票フロー`を実行する。
3. `設計・品質原則`に基づき見直す。
   - 変更可能対象の範囲内で修正できる問題がある場合は、確認待ちにせず2へ戻る。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
4. `知見候補追記フロー`を実行する。

## 2 AI完了確認フロー
`aidd-docs/intents/<intent-id>/architecture.md`の完了条件を検証する。成果物本体は直接修正しない。
1. 当該フェーズの変更差分を確認する。
2. 以下の完了条件をすべて検証する。
   - `arch`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - 常設正本および先行する`accepted`のIntent内文書と整合している。
   - 構成要素の責務境界、状態の所有関係、データモデル、依存方向、および要素間のインターフェース方針が明確である。
   - 既存構造や共通実装を変更する場合に、呼び出し元や外部境界を含む差分外への影響範囲と移行・廃止方針が漏れていない。
   - 未記入項目やプレースホルダーが残っていない。
   - 曖昧または冗長な表現がなく、設計方針を一意に解釈できる。
   - [`governance.md`](../governance.md)1.3.2の`arch`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
3. すべて合格した場合は`aidd-docs/intents/<intent-id>/architecture.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。
4. `知見候補追記フロー`を実行する。

## 3 人間承認フロー
`aidd-docs/intents/<intent-id>/architecture.md`について人間の承認を確認し状態を更新する。
1. `aidd-docs/intents/<intent-id>/architecture.md`の内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/architecture.md`の`status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/intents/<intent-id>/architecture.md`の`status`を`draft`へ戻す。
