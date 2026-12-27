---
type: Guide
title: "Impl Phase Guide"
status: draft
---

# Impl Phase Guide
本書は`impl`におけるソースコード・自動テストの作成・変更および完了確認の固有ルールを定める。共通手順は[`common.md`](common.md)に従う。

## 1 契約
### 1.1 参照対象
- [`governance.md`](../governance.md)
- [`common.md`](common.md)
- [`schemas/units.md`](../schemas/units.md)
- [`schemas/design.md`](../schemas/design.md)
- [`schemas/question.md`](../schemas/question.md)
- `aidd-docs/knowledge.md`
- `<intent-id>/intent.md`
- `<intent-id>/spec.md`
- `<intent-id>/architecture.md`
- `<intent-id>/units.md`
- `<intent-id>/units/<MMMM>-<unit-slug>/design.md`
- `<intent-id>/questions/`
- 既存ソースコード・自動テスト

### 1.2 変更可能対象
- ソースコード・自動テスト
- `<intent-id>/units.md`の対象Unit行の`impl_status`
- `<intent-id>/questions/Q-<NNNN>-u<MMMM>-impl-<kebab-slug>.md`
- `<intent-id>/knowledge-inbox.md`

## 2 開始条件
- 対象Unitの`<intent-id>/units/<MMMM>-<unit-slug>/design.md`が存在し`status`が`accepted`であること。

## 3 実装・修正固有ルール
- 対象Unitの`<intent-id>/units/<MMMM>-<unit-slug>/design.md`の検証計画に従い、失敗する自動テストを先行して作成・確認した上で実装を行う。
- ビルド通過や自己申告で完了とせず、自動テスト実行および実物動作の検証を行い、客観的な動作証拠を取得する。
- 同一の前提・仮説に基づく修正が連続で失敗した場合は作業を止め、原因と選択肢を整理して`open`の質問を起票する。
- 確定済み設計との不整合や逸脱が必要になった場合は無断変更せず、`open`の質問を起票するか対象フェーズへ手戻りする。
- ソースコードから直接読み取れる自明なコメント、一時的な作業メモ、およびデバッグコードを残さない。
- 実装・修正中は`<intent-id>/units.md`の対象Unit行の`impl_status`を`pending`とする。

## 4 AI完了確認の固有観点
- 実装および自動テストが対象Unitの`<intent-id>/units/<MMMM>-<unit-slug>/design.md`と整合し、未着手Unitの先行実装や確定済み設計からの無断逸脱がないこと。
- 自動テストおよび実物動作の検証結果が実測の証拠として確認でき、`<intent-id>/units.md`の単独動作確認の到達点を満たしていること。
- 変更した共通実装および旧APIの呼び出し元がすべて移行され、旧実装、自明なコメント、および作業メモが残存していないこと。
- [`governance.md`](../governance.md) 1.3.2の`impl`のスコープ外へ踏み込んでいないこと。

## 5 承認状態の更新対象
- `<intent-id>/units.md`の対象Unit行の`impl_status`を更新対象とする。
