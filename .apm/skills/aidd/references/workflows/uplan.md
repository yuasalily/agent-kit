---
type: Guide
title: "Uplan Phase Guide"
status: draft
---

# Uplan Phase Guide
`uplan`における`aidd-docs/intents/<intent-id>/units.md`の起草・修正、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/units.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-uplan-<kebab-slug>.md`
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 1 起草・修正フロー
`aidd-docs/intents/<intent-id>/units.md`を作成または更新する。
1. 事前確認を行う。
   - 常設正本、作成済みのIntent内文書、および指摘や修正指示を確認する。
   - 実現すべき要件と既存構造への影響範囲を整理する。
2. `設計・品質原則`に従い、確定済みの範囲で`aidd-docs/intents/<intent-id>/units.md`を作成または更新する。新規追加する各Unitの`impl_status`は`pending`とし、`status`は`draft`とする。
   - 変更を単独で実装と実物動作確認まで完結できるUnitへ分割し、依存関係に沿った直列実行順、各Unitの対象範囲と対象外、および自動テストと実物動作で合否を判定できる具体的な到達点を定める。
   - 不要要素の削除や既存構造の整理を前段または該当Unitへ割り当て、使い捨ての互換層を増やす分割を避けて移行と旧API削除を各Unitへ割り当てる。
   - 単一Unitで完結する変更は無理に細分化せず1つのUnitとして定義する。
   - 分割方針や実行順に未決定論点がある場合は`質問起票フロー`を実行する。
3. `設計・品質原則`に基づき見直す。
   - 変更可能対象の範囲内で修正できる問題がある場合は、確認待ちにせず2へ戻る。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
4. `知見候補追記フロー`を実行する。

## 2 AI完了確認フロー
`aidd-docs/intents/<intent-id>/units.md`の完了条件を検証する。成果物本体は直接修正しない。
1. 当該フェーズの変更差分を確認する。
2. 以下の完了条件をすべて検証する。
   - `uplan`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - 常設正本および先行する`accepted`のIntent内文書と整合し、確定済みの要件がいずれかのUnitへ漏れなく割り当てられている。
   - 各Unitが単独で実装と実物動作確認まで完結できる粒度と具体的な検証到達点を持ち、直列実行順に循環や依存逆転がない。
   - 先行または同梱すべき整理および旧API削除の範囲が明記され、不要な一時的互換層を生む分割になっていない。
   - 未記入項目やプレースホルダーが残っていない。
   - 曖昧または冗長な表現がなく、各Unitの境界と順序を一意に解釈できる。
   - [`governance.md`](../governance.md)1.3.2の`uplan`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
3. すべて合格した場合は`aidd-docs/intents/<intent-id>/units.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。
4. `知見候補追記フロー`を実行する。

## 3 人間承認フロー
`aidd-docs/intents/<intent-id>/units.md`について人間の承認を確認し状態を更新する。
1. `aidd-docs/intents/<intent-id>/units.md`の内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/units.md`の`status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/intents/<intent-id>/units.md`の`status`を`draft`へ戻す。
