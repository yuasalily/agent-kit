---
type: Guide
title: "Setup Workflow Guide"
status: draft
---

# Setup Workflow Guide
AI-DDの初期構成を作成し、外部ツールおよび運用・開発上の前提を`aidd-docs/knowledge.md`へ記録する。
- 変更可能対象
  - `aidd-docs/knowledge.md`
  - `aidd-docs/intents/`

## 1 初期セットアップフロー
1. リポジトリ内の既存構成および設定を確認し、利用可能なバージョン管理ツール、ホスティング・CIツール、ビルド・テスト・静的解析コマンドを調査する。
2. 調査結果を人間へ提示し、`aidd-docs/knowledge.md`へ記録する各項目の方針と前提を確認する。
3. 2の方針で`close`前に主ブランチへ変更が入る運用になるかを確認し、該当する場合はロールバックや並行運用の扱いについて人間と調整する。
4. 未作成の項目があれば、`aidd-docs/intents/`ディレクトリおよび`aidd-docs/knowledge.md`を作成する。作成時の`aidd-docs/knowledge.md`の`status`は`draft`とする。
5. 人間との確認結果を`aidd-docs/knowledge.md`へ反映する。記載事項のない項目は`該当なし`と記入する。
6. `品質見直し・修正フロー`を実行する。
7. 作成・更新した内容を人間へ提示して確認を得る。確認が完了したら`aidd-docs/knowledge.md`の`status`を`accepted`へ更新し、修正指示がある場合は5へ戻る。
8. `変更確定フロー`を実行する。
