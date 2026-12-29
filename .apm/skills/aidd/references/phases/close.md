---
type: Guide
title: "Close Phase Guide"
status: draft
---

# Close Phase Guide
`close`における整合性検証、`aidd-docs/knowledge.md`への知識反映、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/intent.md`の`intent_status`
  - `aidd-docs/knowledge.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-close-<kebab-slug>.md`

## 1 実施・修正フロー
Intent全体の整合性を検証し、`aidd-docs/knowledge.md`へ必要な知識を反映する。
1. 当該Intent内の作成済み成果物、`aidd-docs/intents/<intent-id>/units.md`の全Unitの`impl_status`、`aidd-docs/product-vision.md`、当該Intent内の質問、およびソースコード・自動テストの整合性を検証する。未完了の成果物・Unit、`open`の質問、または不整合が見つかった場合は修正せず、対象フェーズへの手戻りを人間へ報告して終了する。
2. `aidd-docs/intents/<intent-id>/knowledge-inbox.md`、当該Intent内で得られた知見、当該Intent内の`accepted`の質問、および指摘や修正指示を精査し、システム横断の知識や制約の候補を洗い出す。
3. 洗い出した各候補について、上位から順にどの段階で対処すべきか判定する。
   - アーキテクチャや構造で違反できない形に排除する。
   - 型、lint、またはCIチェックで機械的に強制する。
   - 自動テストで振る舞いを検証する。
   - 上記で強制や検証ができないシステム横断の知識、制約、または運用前提として文書へ記録する。
4. アーキテクチャ、型・lint・CI、または自動テストで対処すべき候補は`aidd-docs/knowledge.md`へ書かず、後続Intentの候補として人間へ報告する。文書へ記録すべき候補のみ`aidd-docs/knowledge.md`へ反映し、更新した場合は`status`を`draft`とする。未決定論点がある場合は`質問起票フロー`を実行する。
5. `品質見直し・修正フロー`を実行する。
6. `変更確定フロー`を実行する。

## 2 AI完了確認フロー
`close`の完了条件を検証する。`aidd-docs/knowledge.md`本体は直接修正しない。
1. 以下の完了条件をすべて検証する。
   - 当該Intent内の作成済み成果物、`aidd-docs/intents/<intent-id>/units.md`の全Unitの`impl_status`、および存在する`aidd-docs/product-vision.md`がすべて`accepted`である。
   - 当該Intent内に`open`の質問が存在しない。
   - Intent内の成果物、意思決定記録、およびソースコード・自動テストの間に未解消の不整合がない。
   - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`およびIntent内の知見の精査結果に漏れや矛盾がなく、`aidd-docs/knowledge.md`に未記入項目やプレースホルダーが残っていない。
   - `aidd-docs/knowledge.md`へ追記された事項が、アーキテクチャ、型・lint・CI、または自動テストで対処すべき内容ではなく、文書で保持すべきシステム横断の知識や制約に絞られている。
   - 変更可能対象の範囲外が変更されていない。
2. すべて合格した場合は`aidd-docs/intents/<intent-id>/intent.md`の`intent_status`を`close_reviewed`へ更新する。1つでも不合格の場合は`in_progress`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。
3. `変更確定フロー`を実行する。

## 3 人間承認フロー
Intent完了について人間の承認を確認し状態を更新する。
1. 整合性検証の結果および`aidd-docs/knowledge.md`の更新内容について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/intent.md`の`intent_status`を`completed`へ更新し、`aidd-docs/knowledge.md`の`status`が`draft`であれば`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/intents/<intent-id>/intent.md`の`intent_status`を`in_progress`へ戻す。
4. `変更確定フロー`を実行する。
5. 承認された場合は、`aidd-docs/knowledge.md`の`Intent完了後に実施すること`を実行する。
