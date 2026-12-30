---
type: Rule
title: "Knowledge Document Schema"
status: draft
---

# Knowledge Document Schema
本書は`aidd-docs/knowledge.md`および`aidd-docs/intents/<intent-id>/knowledge-inbox.md`について定める。
- 参照対象
  - [`governance.md`](../governance.md)

## 1 メタデータ仕様
`type: Knowledge`のドキュメントでは、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Knowledge` | 固定値。 |
| `title` | `System Knowledge` \| `Knowledge Inbox` | 文書の正式名称。 |
| `status` | `draft` \| `reviewed` \| `accepted` | 承認状態。`aidd-docs/intents/<intent-id>/knowledge-inbox.md`は常に`draft`とする。 |

## 2 テンプレート
本文は以下のテンプレートを基準とし、ワークフローが直接参照する`運用・開発上の前提`の項目および`未整理候補`を維持する範囲で項目を追加・削除してよい。

### 2.1 `aidd-docs/knowledge.md`
```markdown
---
type: Knowledge
title: System Knowledge
status: draft
---

# System Knowledge
## 1 ドメイン知識・用語
- <コードから直接読み取れないドメイン前提や業務ルール。ない場合は「該当なし」>

## 2 システム横断の制約・非機能前提
- <全体に関わる性能・セキュリティ・互換性・外部依存の制約。ない場合は「該当なし」>

## 3 運用・開発上の前提
- バージョン管理ツール
  - <利用するバージョン管理ツールと運用前提。利用しない場合は「該当なし」>
- Intent開始前に実施すること
  - <Intent開始前に実施するコマンドや手順。ブランチやworktreeの作成、最新状態の取得など。ない場合は「該当なし」>
- Intent完了後に実施すること
  - <Intent完了後に実施するコマンドや手順。PR作成、マージ、worktree削除など。ない場合は「該当なし」>
- Intent破棄時に実施すること
  - <Intentを破棄する際のコマンドや手順。ブランチやworktreeの削除、未統合変更の破棄など>
- ビルド・検証時に実施すること
  - <ビルド、自動テスト、静的解析、実物動作確認に用いるコマンドや手順>
```

### 2.2 `aidd-docs/intents/<intent-id>/knowledge-inbox.md`
```markdown
---
type: Knowledge
title: Knowledge Inbox
status: draft
---

# Knowledge Inbox
## 未整理候補
- <システム横断の知識・制約の候補>
```
