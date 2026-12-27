---
type: Guide
title: "Impl Phase Guide"
status: draft
---

# Impl Phase Guide
`impl`におけるソースコード・自動テストの実装・修正、AI完了確認、および人間承認のフローを定める。
- 変更可能対象
  - ソースコード・自動テスト
  - `aidd-docs/intents/<intent-id>/units.md`の対象Unit行の`impl_status`
  - `aidd-docs/intents/<intent-id>/questions/Q-<NNNN>-u<MMMM>-impl-<kebab-slug>.md`
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`

## 1 実装・修正フロー
対象Unitのソースコードおよび自動テストを作成または修正する。
1. `aidd-docs/knowledge.md`の`Unit開始前に実施すること`を実行する。
2. 影響範囲の既存コード、`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`、当該Intent内の`accepted`の質問、および未解消の指摘や修正指示を確認する。既存構造の変更や整理を含む場合は、現行の振る舞いを自動テストまたは動作結果の記録で固定する。
3. `aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の検証計画に従い、変更後の振る舞いを検証する最小の自動テストを作成し、意図した理由で失敗することを確認する。自動テストの作成が過剰なモックや大掛かりな準備を要する場合は無理に作成せず、最も近い実行可能な再現または検証コマンドを用意する。
4. 不要なコード、不要なラッパー、および削除対象の旧定義を整理する。
5. `aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`、当該Intent内の`accepted`の質問、および指摘や修正指示に沿ってソースコードおよび自動テストを作成または修正し、`aidd-docs/intents/<intent-id>/units.md`の対象Unit行の`impl_status`を`pending`とする。特定箇所に紐づく非機能制約やコードから直接読み取れない理由・知見は該当箇所のコメントへ記載する。共通実装や既存APIを変更した場合は全呼び出し元を移行し、文字列や設定を含む参照漏れも実ファイルで確認して旧定義を削除する。作業中に未決定論点や確定済み設計との不整合が生じた場合は無断変更を続けず、質問起票フローを実行するか対象フェーズへの手戻りを人間へ報告し、変更確定フローを実行して終了する。
6. 自動テストおよび`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の実物動作確認を該当する実行環境で実行し、期待通りの動作および既存挙動の維持を実測で確認する。判断不能や別環境での代替確認は合格としない。
7. 確認が失敗した場合は、意図通りに機能しなかった試行の変更についてロールバックフローを実行する。同一前提での修正が連続で失敗した場合は無断変更を続けず、質問起票フローを実行するか対象フェーズへの手戻りを人間へ報告し、変更確定フローを実行して終了する。それ以外の場合は原因を特定して5へ戻る。
8. 品質見直し・修正フローを実行する。
9. `aidd-docs/intents/<intent-id>/knowledge-inbox.md`追記フローを実行する。
10. 変更確定フローを実行する。

## 2 AI完了確認フロー
対象Unitの実装および自動テストの完了条件を検証する。ソースコードおよび自動テストは直接修正しない。
1. 自動テストおよび`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`の実物動作確認を該当する実行環境で実行する。
2. 以下の完了条件をすべて検証する。
   - 対象Unitの`impl`の`open`の質問が存在しない。
   - 当該Intent内の関連する`accepted`の質問の内容が漏れなく反映され、矛盾がない。
   - 実装および自動テストが`aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md`と整合し、未着手Unitの先行実装や確定済み設計からの無断逸脱がない。
   - 特定箇所に紐づく非機能制約やコードから直接読み取れない理由・知見が該当箇所のコメントへ記載されている。
   - 自動テストおよび実物動作の実行結果が、`aidd-docs/intents/<intent-id>/units.md`の対象Unitの単独動作確認の到達点を満たしている。
   - 変更した共通実装および旧APIの呼び出し元が文字列や設定を含めすべて移行され、旧実装、根拠のない防御コード、自明なコメント、一時的な作業メモ、およびデバッグコードが残存していない。
   - 変更可能対象の範囲外が変更されていない。
3. すべて合格した場合は`aidd-docs/intents/<intent-id>/units.md`の対象Unit行の`impl_status`を`reviewed`へ更新する。1つでも不合格の場合は`pending`を維持し、必要に応じて質問起票フローを実行した上で指摘内容を報告する。
4. `aidd-docs/intents/<intent-id>/knowledge-inbox.md`追記フローを実行する。
5. 変更確定フローを実行する。

## 3 人間承認フロー
対象Unitの実装について人間の承認を確認し状態を更新する。
1. 対象Unitの実装および検証結果について人間の判断を確認する。
2. 承認された場合は`aidd-docs/intents/<intent-id>/units.md`の対象Unit行の`impl_status`を`accepted`へ更新する。
3. 修正指示がある場合は、新たに確定した方針や未決定論点について質問起票フローを実行し、`aidd-docs/intents/<intent-id>/units.md`の対象Unit行の`impl_status`を`pending`へ戻す。
4. 変更確定フローを実行する。
5. 承認された場合は、`aidd-docs/knowledge.md`の`Unit完了後に実施すること`を実行する。
