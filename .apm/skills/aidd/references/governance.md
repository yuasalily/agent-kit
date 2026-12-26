---
type: Rule
title: "AI-DD Governance Policy"
status: draft
---

# AI-DD Governance Policy

AI-DDにおけるドキュメントガバナンスおよびワークフローガバナンスの全体共通ルールを定める。

## 1 ワークフローガバナンス

### 1.1 作業単位

- Intent
  - 1つの変更目的を達成する開始から完了までの管理単位。
- Unit
  - Intent内の詳細設計および実装・テストを分割して直列実行する作業単位。

### 1.2 全フェーズ共通ルール

- 二段階承認ゲート
  - 実行対象となるすべてのフェーズはAIによる完了確認と人間による最終承認の二段階の承認ゲートを持つ。

### 1.3 フェーズ定義

AI-DDのフェーズを「Intent管理フェーズ」と「開発フェーズ」に分けて定義する。Intentの開始から完了までの標準的な進行順序は以下の通りとする。

```mermaid
flowchart TD
  init([init]) --> vision
  subgraph dev [開発フェーズ]
    direction TD
    vision[vision] --> spec[spec] --> arch[arch] --> uplan[uplan] --> design[design] --> impl[impl]
    impl -- "次Unitがある場合" --> design
  end
  impl --> close([close])
```

#### 1.3.1 Intent管理フェーズ

| 識別子 | フェーズ名 | 定義 |
|---|---|
| `init` | Intent初期化 | 依頼内容からIntentの背景・目的、対象範囲、および実行する開発フェーズを定め、開始を確定する。 |
| `close` | Intent完了 | 成果物および意思決定記録の整合性検証、`knowledge-inbox.md`の精査・クリアを含むシステム横断の知識の`knowledge.md`への反映、および完了の確定を行う。 |
| `abort` | Intent中断 | 進行中のIntentを凍結して退避先へ移動し、中断を確定する。 |

#### 1.3.2 開発フェーズ

| 識別子 | フェーズ名 | 定義 |
|---|---|
| `vision` | 製品ビジョン | `product-vision.md`を新規策定または改定する。 |
| `spec` | 仕様策定 | `spec.md`を策定する。 |
| `arch` | アーキテクチャ設計 | `architecture.md`を策定する。 |
| `uplan` | Unit計画 | `units.md`を策定する。 |
| `design` | 詳細設計 | 個別Unitの`design.md`を策定する。 |
| `impl` | 実装・テスト | 個別Unitのソースコードおよび自動テストを実装・検証する。 |


## 2 ドキュメントガバナンス

### 2.1 基本原則

- Single Source of Truth
  - 各事項の定義は責務を持つ正本にのみ置き、同じ定義を他文書へ複製せず正本を参照する。

- Open Knowledge Format準拠
  - 特定ツールに依存しないオープンなテキスト形式であるMarkdownおよびMermaidを標準とし、人間とAIの双方が直接解釈・検証できる構造とする。

- ホワイトリスト原則
  - すべての作成、記述、実装、変更は明示的に定義・指示されたもののみを許可する。未定義の構造の作成や定義された責務・契約の範囲外の内容の記述・変更は行わない。

### 2.2 文書の配置先と責務

文書とディレクトリごとの責務を次のように定める。下表にない配置先を新設する場合は、本書への配置先と責務の定義を必須とする。区分の定義は以下の通り。

- 常設正本
  - リポジトリ全体で常時有効な正本。
- Intent内文書
  - 進行中の当該Intent内でのみ有効な根拠。完了または中断後は変更履歴として扱い、システム全体の正本としては扱わない。
- 一時メモ
  - 未整理事項の一時退避先。正本としては扱わない。

| 配置先 | 区分 | 責務 |
| - | - | - |
| コメントを含むソースコード・自動テスト | `常設正本` | 実装済みシステムの構造・挙動・個別仕様、および特定個所に紐づく非機能制約・知見。 |
| `.agents/skills/aidd` | `常設正本` | AI-DDフロー定義、ガバナンス規約、および各文書のスキーマ定義群。 |
| `aidd-docs/product-vision.md` | `常設正本` | 製品の存在意義、対象ユーザー、解決する課題、提供価値、および目指す成果。 |
| `aidd-docs/knowledge.md` | `常設正本` | コードやテストから直接読み取れない、システム横断の知識・制約。 |
| `aidd-docs/knowledge-inbox.md` | `一時メモ` | 各フェーズで生じたシステム横断の知識・制約候補のうち、他成果物に記録されなかった事項を一時保持する未整理メモ。 |
| `aidd-docs/intents/<intent-id>/intent.md` | `Intent内文書` | 当該Intentの背景・目的、対象範囲、実行計画、進行状態、および各ステップの承認状態を一元管理するファイル。 |
| `aidd-docs/intents/<intent-id>/questions/` | `Intent内文書` | 当該Intentの質問・意思決定履歴を保持するディレクトリ。 |
| `aidd-docs/intents/<intent-id>/spec.md` | `Intent内文書` | 当該Intentで追加・変更する機能の外部から観測可能な目的、振る舞い、非機能要件、および受入基準。 |
| `aidd-docs/intents/<intent-id>/architecture.md` | `Intent内文書` | 当該Intentにおけるシステム全体構造、モジュール境界、技術選定、および横断方針の設計書。 |
| `aidd-docs/intents/<intent-id>/units.md` | `Intent内文書` | Unitの分割構成、各Unitの責務境界、および実行順序を定める計画書。 |
| `aidd-docs/intents/<intent-id>/units/<MMMM>-<unit-slug>/design.md` | `Intent内文書` | 個別Unitの内部データ構造、インターフェース、エラー処理、および検証計画を定める詳細設計書。 |
| `aidd-docs/intents/aborted/<intent-id>/` | `Intent内文書` | 中断・凍結されたIntent一式の退避先ディレクトリ。 |

### 2.3 メタデータ仕様

すべての`.md`ドキュメントは、各スキーマ定義で別段の定めがある場合を除き、先頭に少なくとも以下のYAML Frontmatter項目を記述する。

```yaml
---
type: <ドキュメントの性質>
title: <ドキュメントの正式名称>
status: <状態>
---
```

#### 2.3.1 `type`の定義

新たな性質のドキュメントが必要になった場合、下表への追記を必須とする。

| `type` | 定義 |
|---|---|
| `Rule` | 順守すべき規約・ポリシー・スキーマ定義・判断基準。 |
| `Guide` | 作業手順・フェーズの進行定義。 |
| `Vision` | 製品の存在意義・対象ユーザー・解決する課題・提供価値・目指す成果。 |
| `Knowledge` | コードやテストから直接読み取れないシステム横断の知識。 |
| `Intent` | Intentの目的・対象範囲・実行計画・進行および承認状態。 |
| `Question` | 論点・選択肢比較・トレードオフ・意思決定記録。 |
| `Specification` | 外部観測可能な機能仕様・非機能要件・受入基準。 |
| `Design` | システム構造・境界方針または内部詳細設計。 |
| `Plan` | Unitの分割構成・実行順序計画。 |

#### 2.3.2 `status`の定義

原則、下表の3値を使用する。各スキーマ定義で固有の状態項目または許容値が定義されている場合はその定義に従う。

| `status` | 定義 | 
|---|---|
| `draft` | 作成・レビュー中 | 
| `accepted` | 承認・採択され確定した状態 | 
| `deprecated` | 廃止済み | 

### 2.4 ファイル命名・参照規則

#### 2.4.1 命名規則

| 対象 | 形式・規則 |
|---|---|
| `<intent-slug>`, `<unit-slug>`, `<kebab-slug>` | 半角英小文字・数字・ハイフンのみを使用したケバブケース |
| `<NNNN>` | 当該Intent内で0001から開始する一意のゼロ埋め4桁の数字による質問通し番号 |
| `<MMMM>` | 当該Intent内で0001から開始する一意のゼロ埋め4桁の数字によるUnit実行順通し番号 |
| `<phase>` | 1.3の識別子 |
| `<intent-id>` | `<YYYYMMDD>-<intent-slug>` |
| `<Unitディレクトリ名>` | `<MMMM>-<unit-slug>` |
| `design`、`impl`フェーズ以外の質問ファイル | `Q-<NNNN>-<phase>-<kebab-slug>.md` |
| `design`、`impl`フェーズの質問ファイル | `Q-<NNNN>-u<MMMM>-<phase>-<kebab-slug>.md` |

#### 2.4.2 参照規則

退避などによるファイル移動で参照切れが生じないよう、参照先に応じて以下の表記を使用する。

| 参照対象 | 表記規則 | 記述例 |
|---|---|---|
| `.agents/skills/aidd/`配下の文書間 | 相対パスによるMarkdownリンク | `` [`governance.md`](../governance.md) `` |
| `aidd-docs/`直下の文書 | リポジトリルート基準のパス | `aidd-docs/product-vision.md`、`aidd-docs/knowledge.md`、`aidd-docs/knowledge-inbox.md` |
| `aidd-docs/intents/`配下の文書 | `<intent-id>/<Intent内相対パス>` | `<intent-id>/spec.md`、`<intent-id>/units/<MMMM>-<unit-slug>/design.md` |
