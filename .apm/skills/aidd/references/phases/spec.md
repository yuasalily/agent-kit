---
type: Guide
title: "Spec Phase Guide"
status: draft
---

# Spec Phase Guide
`spec`における`aidd-docs/intents/<intent-id>/spec.md`の起草・修正、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/spec.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-spec-<kebab-slug>.md`
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 1 起草・修正フロー
`aidd-docs/intents/<intent-id>/spec.md`を作成または更新する。
1. 常設正本、作成済みのIntent内文書、変更履歴、および指摘や修正指示を確認し、既存機能の現行の振る舞いと経緯を事実と推測に分けて把握する。
2. 利用者や外部システムの視点から、変更・追加する振る舞い、維持すべき既存挙動、機能個別の非機能要件・制約、および客観的な合否判定条件と検証方法を整理する。製品方針や仕様上の未決定論点がある場合は`質問起票フロー`を実行する。
3. 確定済みの範囲で`aidd-docs/intents/<intent-id>/spec.md`を作成または更新する。`status`は`draft`とする。
4. `品質見直し・修正フロー`を実行する。
5. `知見候補追記フロー`を実行する。
6. `変更確定フロー`を実行する。

## 2 AI完了確認フロー
`aidd-docs/intents/<intent-id>/spec.md`の完了条件を検証する。成果物本体は直接修正しない。
1. 以下の完了条件をすべて検証する。
   - `spec`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - 常設正本および先行する`accepted`のIntent内文書と整合している。
   - 記載されたすべての振る舞いおよび非機能要件・制約が受入基準へ漏れなく対応し、各受入基準に客観的な合否判定条件と検証方法が対応している。
   - 未記入項目やプレースホルダーが残っていない。
   - 曖昧または冗長な表現がなく、仕様を一意に解釈できる。
   - [`governance.md`](../governance.md)1.3.2の`spec`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
2. すべて合格した場合は`aidd-docs/intents/<intent-id>/spec.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。
3. `知見候補追記フロー`を実行する。
4. `変更確定フロー`を実行する。

## 3 人間承認フロー
`aidd-docs/intents/<intent-id>/spec.md`について人間の承認を確認し状態を更新する。
1. `aidd-docs/intents/<intent-id>/spec.md`の内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/spec.md`の`status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/intents/<intent-id>/spec.md`の`status`を`draft`へ戻す。
4. `変更確定フロー`を実行する。
