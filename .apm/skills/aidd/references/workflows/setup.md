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
2. 調査結果と`aidd-docs/knowledge.md`へ記録する全項目を一覧提示し、各項目で決めるべき内容と調査結果に基づく初期案または選択肢を示して方針と前提を確認する。
3. 2の方針で差分確認、ロールバック、Intent破棄、または並行運用に制約が生じる構成になる場合は、その制約を人間へ警告し運用方針を調整する。
4. 未作成の項目があれば、`aidd-docs/intents/`ディレクトリおよび`aidd-docs/knowledge.md`を作成する。作成時の`aidd-docs/knowledge.md`の`status`は`draft`とする。
5. `設計・品質原則`に従い、人間との確認結果を`aidd-docs/knowledge.md`へ反映する。記載事項のない項目は`該当なし`と記入する。
6. `設計・品質原則`に基づき見直す。
   - 変更可能対象の範囲内で修正できる問題がある場合は、確認待ちにせず5へ戻る。
   - 人間への確認が必要な事項がある場合は2へ戻る。
7. 作成・更新した内容を人間へ提示して確認を得る。確認が完了したら`aidd-docs/knowledge.md`の`status`を`accepted`へ更新し、修正指示がある場合は5へ戻る。
