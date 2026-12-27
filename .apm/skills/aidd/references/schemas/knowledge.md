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
| `status` | `draft` \| `accepted` | 承認状態。`aidd-docs/knowledge.md`は確定時に`accepted`とし、`aidd-docs/intents/<intent-id>/knowledge-inbox.md`は常に`draft`とする。 |

## 2 記載基準
- `aidd-docs/knowledge.md`には、ソースコードや自動テストから直接読み取れないシステム横断の知識、制約、運用前提のみを記載する。
- 特定箇所の実装詳細や一時的な作業メモは記載しない。
- `aidd-docs/intents/<intent-id>/knowledge-inbox.md`は当該Intentの各フェーズで生じた候補を保持し、`close`で精査して必要な事項を`aidd-docs/knowledge.md`へ反映する。完了または中断後も精査履歴として保持する。

## 3 テンプレート
### 3.1 `aidd-docs/knowledge.md`
```markdown
---
type: Knowledge
title: System Knowledge
status: accepted
---

# System Knowledge
## 1 ドメイン知識・用語
- <コードから直接読み取れないドメイン前提や業務ルール>

## 2 システム横断の制約・非機能前提
- <全体に関わる性能・セキュリティ・互換性・外部依存の制約>

## 3 運用・開発上の前提
- <環境構成、運用手順、既知の注意点>
```

### 3.2 `aidd-docs/intents/<intent-id>/knowledge-inbox.md`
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
