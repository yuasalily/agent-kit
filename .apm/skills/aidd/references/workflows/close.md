---
type: Guide
title: "Close Phase Guide"
status: draft
---

# Close Phase Guide
`close`におけるIntent全体の整合性検証、`aidd-docs/knowledge.md`への知識反映、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/intent.md`の`intent_status`
  - `aidd-docs/knowledge.md`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-close-<kebab-slug>.md`

## 1 実施・修正フロー
Intent全体の整合性を検証し、`aidd-docs/knowledge.md`へ必要な知識を反映する。
1. 全体整合性を検証する。
   - 常設正本および作成済みのIntent内文書を通じ、Intent全体の目的および受入基準に対する抜け漏れや矛盾、ならびに統合時のコンフリクト有無を検証する。
   - 変更可能対象外に不整合やコンフリクトが見つかった場合は修正せず、人間へ報告して終了する。
2. `aidd-docs/intents/<intent-id>/knowledge-inbox.md`、当該Intent内で得られた知見、当該Intent内の`accepted`の質問、および指摘や修正指示を精査し、システム横断の知識や制約の候補を洗い出す。
3. 洗い出した各候補について、上位から順にどの段階で対処すべきか判定する。
   - アーキテクチャや構造で違反できない形に排除する。
   - 型、lint、またはCIチェックで機械的に強制する。
   - 自動テストで振る舞いを検証する。
   - 上記で強制や検証ができないシステム横断の知識、制約、または運用前提として文書へ記録する。
4. `設計・品質原則`に従い、判定結果を反映する。
   - アーキテクチャや構造、型・lint・CI、または自動テストで対処すべき候補は`aidd-docs/knowledge.md`へ書かず、後続Intentの候補として人間へ報告する。
   - 文書へ記録すべき候補のみ`aidd-docs/knowledge.md`へ反映し、追記の有無にかかわらず`aidd-docs/knowledge.md`の`status`を`draft`とする。
   - 未決定論点がある場合は`質問起票フロー`を実行する。
5. `設計・品質原則`に基づき見直す。
   - 変更可能対象の範囲内で修正できる問題がある場合は、確認待ちにせず4へ戻る。
   - 未決定論点がある場合は`質問起票フロー`を実行する。

## 2 AI完了確認フロー
`close`の完了条件を検証する。`aidd-docs/knowledge.md`本体は直接修正しない。
1. 当該フェーズの変更差分を確認する。
2. 以下の完了条件をすべて検証する。
   - `close`の`open`の質問が存在しない。
   - Intent全体で、目的、受入基準、および常設正本との間に未解消の不整合や統合を妨げるコンフリクトがない。
   - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`およびIntent内の知見の精査結果に漏れや矛盾がなく、`aidd-docs/knowledge.md`に未記入項目やプレースホルダーが残っていない。
   - `aidd-docs/knowledge.md`へ追記された事項が、アーキテクチャ、型・lint・CI、または自動テストで対処すべき内容ではなく、文書で保持すべきシステム横断の知識や制約に絞られている。
   - [`governance.md`](../governance.md)1.3.1の`close`のスコープ外へ踏み込んでいない。
   - 変更可能対象の範囲外が変更されていない。
3. すべて合格した場合は`aidd-docs/knowledge.md`の`status`を`reviewed`へ更新する。1つでも不合格の場合は`draft`を維持し、未決定論点がある場合は`質問起票フロー`を実行した上で指摘内容を報告する。

## 3 人間承認フロー
Intent完了について人間の承認を確認し状態を更新する。
1. Intent全体の整合性検証の結果および`aidd-docs/knowledge.md`の更新内容について人間の判断を確認する。
2. 承認された場合は統合を妨げるコンフリクトがないことを確認し、`aidd-docs/knowledge.md`の`status`を`accepted`へ、`aidd-docs/intents/<intent-id>/intent.md`の`intent_status`を`completed`へ更新して`Intent完了後に実施すること`を実行する。コンフリクトや実行失敗により統合できない場合は無理に解消せず、`aidd-docs/knowledge.md`の`status`を`reviewed`へ、`aidd-docs/intents/<intent-id>/intent.md`の`intent_status`を`in_progress`へ戻して人間へ報告し終了する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について`質問起票フロー`を実行し、`aidd-docs/knowledge.md`の`status`を`draft`へ戻す。
