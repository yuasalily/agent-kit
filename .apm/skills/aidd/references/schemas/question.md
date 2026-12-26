---
type: Rule
title: "Question Document Schema"
status: draft
---

# Question Document Schema

本ドキュメントは`aidd-docs/intents/<intent-id>/questions/`直下に配置する質問・意思決定履歴ファイルについて定める。

## 1 メタデータ仕様

`type: Question`のドキュメントでは、`status`に以下の4値を使用し、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Question` | 固定値。 |
| `id` | `Q-<NNNN>` | 当該Intentの質問識別子。 |
| `title` | `<論点の名称>` | 解決する論点・判断事項を表す名称。 |
| `phase` | `abort`を除く`<phase>` | 質問の対象フェーズ。 |
| `unit` | `<Unitディレクトリ名>` \| `-` | 質問の対象Unit内フェーズ。ない場合は`-`。 |
| `status` | `open` \| `accepted` \| `superseded` \| `rejected` | 質問・意思決定の状態 |

## 2 有効状態と整合性規則

質問ファイルは`aidd-docs/intents/<intent-id>/questions/`直下に配置され、常に下表のいずれかの状態区分を満たさなければならない。

| 状態区分 | `status` | 定義 | 変更可否 |
|---|---|---|---|
| `未回答` | `open` | 選択肢の採否が未確定の状態。 | 変更可 |
| `採択済み` | `accepted` | 選択肢が採択され、当該Intent内で現在有効な決定である状態。 | `status`のみ変更可 |
| `上書き済み` | `superseded` | 過去に採択された後、当該Intent内の別の`採択済み`質問により置き換えられ無効となった状態。 | 変更不可 |
| `却下` | `rejected` | 論点自体が見送りまたは不要と判断された状態。 | 変更不可 |

### 3 フェーズ別テンプレート

すべての質問ファイルの本文は対象`phase`のテンプレートに従う。

### 3.1 `init`テンプレート
後で作る
### 3.2 `vision`テンプレート
後で作る
### 3.3 `spec`テンプレート
後で作る
### 3.4 `arch`テンプレート
後で作る
### 3.5 `uplan`テンプレート
後で作る
### 3.6 `design`テンプレート
後で作る
### 3.7 `impl`テンプレート
後で作る
### 3.8 `close`テンプレート
後で作る