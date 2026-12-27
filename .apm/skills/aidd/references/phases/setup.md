---
type: Guide
title: "Setup Workflow Guide"
status: draft
---

# Setup Workflow Guide
AI-DDの初期構成を作成し、外部ツールおよび運用・開発上の前提を`aidd-docs/knowledge.md`へ記録する。
- 変更可能対象
  - `aidd-docs/knowledge.md`
  - `aidd-docs/knowledge-inbox.md`
  - `aidd-docs/intents/`

## 1 初期セットアップフロー
1. リポジトリ内の既存構成および設定を確認し、利用可能なバージョン管理ツール、ホスティング・CIツール、ビルド・テスト・静的解析コマンドを調査する。
2. 調査結果を人間へ提示し、以下の運用方針と前提を確認する。
   - 使用するバージョン管理ツールと、差分確認、ベースライン記録、ロールバックに用いる操作方針
   - 使用するホスティング・CIツールの有無と利用方針
   - ビルド、自動テスト、静的解析、実物動作確認に用いるコマンド
   - その他、ソースコードから直接読み取れないドメイン知識やシステム横断の制約
3. 未作成の項目があれば、`aidd-docs/intents/`ディレクトリ、`aidd-docs/knowledge.md`、および`aidd-docs/knowledge-inbox.md`を作成する。作成時の両ファイルの`status`は`draft`とする。
4. 人間との確認結果を`aidd-docs/knowledge.md`へ反映する。確認したツール構成、操作方針、および検証コマンドは`aidd-docs/knowledge.md`の`3 運用・開発上の前提`へ記録する。記載事項のないセクションは`該当なし`と記入する。
5. 品質見直し・修正フローを実行する。
6. 作成・更新した内容を人間へ提示して確認を得る。確認が完了したら`aidd-docs/knowledge.md`の`status`を`accepted`へ更新し、修正指示がある場合は4へ戻る。
