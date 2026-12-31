---
type: Guide
title: "Design Phase Guide"
status: draft
---

# Design Phase Guide
`design`における`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の起草・修正、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-u<MMMM>-design-<kebab-slug>.md`
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 1 起草・修正フロー
`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`を作成または更新する。
1. 事前確認を行う。
   - 常設正本、作成済みのIntent内文書、変更履歴、および指摘や修正指示を確認する。
   - 対象Unitの責務、先行Unitの実装結果、および既存実装の構造を把握する。
2. `設計・品質原則`に従い、確定済みの範囲で`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`を作成または更新し、`status`を`draft`とする。
   - 未着手Unitを見越した先回り設計は行わず、対象Unitの責務と既存実装・確定済み設計のみに整合するデータ構造、型、および外部・内部のインターフェース境界を設計する。
   - 外部入力の検証と変換を境界へ集約し、不正な状態を表現できない型・構造にする。
   - 対象Unitの要件に合わせて既存や先行Unitの共通要素を見直し、実現方式、エラー処理、および再実行時の整合方針を具体化する。
   - 共通実装や既存APIを変更する場合は、文字列や設定を含む差分外への影響範囲を実ファイルから確認し、全呼び出し元の移行手順と旧API削除範囲を定める。
   - 検証計画として、最小の失敗テスト、外部観測可能な振る舞いを検証する自動テスト観点、および該当する実行環境での実物動作確認手順を定める。
   - 設計上の未決定論点がある場合は`質問起票フロー`を実行する。
3. `設計・品質原則`に基づき見直す。
   - 変更可能対象の範囲内で修正できる問題がある場合は、確認待ちにせず2へ戻る。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
4. `知見候補追記フロー`を実行する。

## 2 AI完了確認フロー
`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の完了条件を検証する。成果物本体は直接修正しない。
1. 当該フェーズの変更差分を確認する。
2. 以下の完了条件をすべて検証する。
   - 対象Unitの`design`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - 常設正本および先行する`accepted`のIntent内文書と整合し、`aidd-docs/intents/<intent-id>/units.md`の対象Unitの責務・境界および単独動作確認の到達点を満たす設計になっている。
   - データ構造、型、境界、エラー処理、および検証計画が実装可能な粒度まで具体化されている。
   - 共通実装や既存APIを変更する場合に、呼び出し元や文字列・設定を含む差分外への影響範囲、移行手順、および旧API削除範囲が漏れていない。
   - 未記入項目やプレースホルダーが残っていない。
   - 曖昧または冗長な表現がなく、詳細設計を一意に解釈できる。
   - [`governance.md`](../governance.md)1.3.2の`design`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
3. すべて合格した場合は`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。
4. `知見候補追記フロー`を実行する。

## 3 人間承認フロー
`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`について人間の承認を確認し状態を更新する。
1. `aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の`status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の`status`を`draft`へ戻す。
