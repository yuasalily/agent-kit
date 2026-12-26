---
name: aidd
description: AI-DDに基づきIntent単位での設計・実装・レビュー・承認、初期セットアップ、および現在地からの次アクション提案を行う。
---

# AI-DD Skill
本スキルはAI-DDの規約および各フェーズ定義に基づき、開発作業と進行判断を支援する。全体規約は[`governance.md`](references/governance.md)、共通手順は[`common.md`](references/phases/common.md)に従う。

## 1 初期セットアップ
- `aidd-docs/knowledge.md`または`aidd-docs/knowledge-inbox.md`が存在しない場合は、初期セットアップが未済と判断する。
- 引数・指示なしの呼び出し時はセットアップ手順を案内するのみとし、明示的なセットアップ指示を受けた場合に[`schemas/knowledge.md`](references/schemas/knowledge.md)に従って両ファイルおよび`aidd-docs/intents/`ディレクトリを作成する。

## 2 引数・指示なしの呼び出し
- ファイル変更は行わず、以下の状態を確認して現在地と次に取れるアクション候補を提案する。
  - `aidd-docs/intents/`配下の進行中のIntentの有無および`intent_status`と`status`
  - `aidd-docs/product-vision.md`および進行中Intent配下の各成果物の存在と`status`
  - `<intent-id>/units.md`の各Unitの`impl_status`
  - `<intent-id>/questions/`配下の`open`の質問一覧
- 進行中のIntentが存在しない場合は、新規Intentの`init`起草または`aidd-docs/intents/aborted/`配下からの引き継ぎ開始を提案する。
- 進行中のIntentが存在する場合は、`open`の質問への回答、`draft`または`pending`の成果物に対するAI完了確認、`reviewed`の成果物に対する人間承認、次フェーズの起草、および任意フェーズである`vision`/`spec`/`arch`のスキップ候補を現時点の成果物から提示する。

## 3 明示的指示つきの呼び出し
ユーザーの指示内容から操作種別と対象フェーズを特定し、[`common.md`](references/phases/common.md)と下表の該当フェーズ文書を読み込んで実行する。質問対応のみまたは人間承認のみの指示であっても、対象フェーズの契約と承認状態の更新対象を確認する。

| `<phase>` | 参照先 |
|---|---|
| `init` | [`phases/init.md`](references/phases/init.md) |
| `vision` | [`phases/vision.md`](references/phases/vision.md) |
| `spec` | [`phases/spec.md`](references/phases/spec.md) |
| `arch` | [`phases/arch.md`](references/phases/arch.md) |
| `uplan` | [`phases/uplan.md`](references/phases/uplan.md) |
| `design` | [`phases/design.md`](references/phases/design.md) |
| `impl` | [`phases/impl.md`](references/phases/impl.md) |
| `close` | [`phases/close.md`](references/phases/close.md) |
| `abort` | [`phases/abort.md`](references/phases/abort.md) |
