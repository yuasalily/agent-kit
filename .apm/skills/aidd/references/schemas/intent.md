---
type: Rule
title: "Intent Document Schema"
status: draft
---

# Intent Document Schema

本書は`aidd-docs/intents/<intent-id>/intent.md`について定める。

- 参照対象
  - [`governance.md`](../governance.md)
  - [`question.md`](question.md)

## 1 メタデータ仕様

`type: Intent`のドキュメントでは、共通の`status`に代えて`intent_status`を使用し、以下のFrontmatter項目を記述する。

| 項目名 | 許容値 | 定義 |
|---|---|---|
| `type` | `Intent` | 固定値。 |
| `id` | `<intent-id>` | 当該Intentの識別子。 |
| `title` | `<Intentの名称>` | Intentの名称。 |
| `intent_status` | `in_progress` \| `completed` \| `aborted` | Intent全体のライフサイクル定義。 |
| `current_phase` | `<phase>` \| `-` | 進行中のフェーズ。ない場合は`-`。 |
| `current_unit` | `<Unitディレクトリ名>` \| `-` | 進行中のUnit。ない場合は`-`。 |
| `step_status` | `draft` \| `review` \| `-` | 進行中の作業状態。ない場合は`-`。 |
| `origin_intent` | `<intent-id>` \| `-` | 引き継ぎ元の`aborted` Intent識別子。引き継ぎがない場合は`-`。 |

## 2 本文構成

### 2.1 必須セクション
本文は以下の2セクションで構成する。
- 1 背景と目的
  - 変更が必要となった背景、本Intent完了時の目的・到達点、本Intentでは扱わない対象外、および引き継ぎ事項を記載する。
- 2 実行計画と承認状態
  - 各フェーズの実行要否および二段階承認ゲートの状態を記載する。
  - ここに記載する表を実行計画表と呼ぶ。
  - 実行計画表の各行を実行ステップと呼ぶ。

### 2.2 実行計画表の列と状態値の定義

実行計画表は`phase`、`unit`、`実行要否`、`ai_approval`、`human_approval`の5列で構成する。

- `phase`・`unit`
  - 実行ステップの対象フェーズおよび対象Unitを表す。
- `実行要否`
  - 当該実行ステップの実行要否を表す。以下の状態値をとる。

| 状態値 | 意味 | 適用条件 |
|---|---|---|
| `required` | 当該Intentで実行する実行ステップ。 | 下記`skip`の条件を満たす実行ステップ以外は単一Unit構成の場合を含め指定する。 |
| `skip` | 当該Intentで実行を省略する実行ステップ。 | `vision`・`spec`・`arch`のうち、[`governance.md`](../governance.md) 1.3に定める当該フェーズのスコープに該当する作成・変更を伴わず、かつ後続の`required`実行ステップが前提とする成果物が存在する場合に限り指定できる。 |

- `ai_approval`・`human_approval`
  - [`governance.md`](../governance.md) 1.2に定める二段階承認ゲートに対応するAI完了確認および人間承認の状態を表す。それぞれ以下の状態値をとる。

| 状態値 | 意味 |
|---|---|
| `-` | `実行要否`が`skip`の実行ステップ |
| `pending` | 未通過 |
| `approved` | 通過済み |

### 2.3 実行ステップの構成規則

以下の実行計画表の行構成のみ有効とする。

- `uplan`の`human_approval`が`pending`の時
  - `unit`を`-`として、`init`、`vision`、`spec`、`arch`、`uplan`、`close`をこの順で記載する。
- `uplan`の`human_approval`が`approved`の時
  - `units.md`に定義されたUnitごとに、`<Unitディレクトリ名>:design` -> `<Unitディレクトリ名>:impl`の2行ペアを`uplan`行の直後に実行順で挿入した構成とする。
- `current_phase`が`abort`または`intent_status`が`aborted`の時
  - 中断開始時点の行構成を保持し、`close`行の直後に`abort`行を記載する。

`units.md`で`0001-unit-example-1`と`0002-unit-example-2`の2Unitが定義され、`uplan`の人間承認を通過した直後の例を以下に示す。

| `phase` | `unit` | `実行要否` | `ai_approval` | `human_approval` |
|---|---|---|---|---|
| `init` | `-` | `required` | `approved` | `approved` |
| `vision` | `-` | `skip` | `-` | `-` |
| `spec` | `-` | `required` | `approved` | `approved` |
| `arch` | `-` | `skip` | `-` | `-` |
| `uplan` | `-` | `required` | `approved` | `approved` |
| `design` | `0001-unit-example-1` | `required` | `pending` | `pending` |
| `impl` | `0001-unit-example-1` | `required` | `pending` | `pending` |
| `design` | `0002-unit-example-2` | `required` | `pending` | `pending` |
| `impl` | `0002-unit-example-2` | `required` | `pending` | `pending` |
| `close` | `-` | `required` | `pending` | `pending` |

## 3 有効状態と状態遷移規則

### 3.1 Intentの有効状態の組み合わせ

Intentは常に下表のいずれかの状態区分を満たさなければならない。`current_phase`と`current_unit`の組に一致する実行ステップを現在実行ステップと呼ぶ。

| 状態区分 | `intent_status` | `current_phase` | `current_unit` | `step_status` | `未回答`質問の有無 | 実行計画表の承認状態 | Intent配下の変更可否 |
|---|---|---|---|---|---|---|---|
| `未作成` | 該当なし(Intentディレクトリ・`<intent-id>/intent.md`未作成) | 該当なし | 該当なし | 該当なし | 該当なし | 該当なし | 該当なし |
| `起草・修正中` | `in_progress` | `<phase>` | `<Unitディレクトリ名>` \| `-` | `draft` | なし(`abort`時は任意) | 現在実行ステップ行が`pending` / `pending` | 変更可 |
| `質問回答待ち` | `in_progress` | `<phase>`(`abort`以外) | `<Unitディレクトリ名>` \| `-` | `draft` | あり | 現在実行ステップ行が`pending` / `pending` | 変更可 |
| `AI完了確認待ち` | `in_progress` | `<phase>` | `<Unitディレクトリ名>` \| `-` | `review` | なし(`abort`時は任意) | 現在実行ステップ行が`pending` / `pending` | 変更可 |
| `人間承認待ち` | `in_progress` | `<phase>` | `<Unitディレクトリ名>` \| `-` | `review` | なし(`abort`時は任意) | 現在実行ステップ行が`approved` / `pending` | 変更可 |
| `完了済み` | `completed` | `-` | `-` | `-` | なし | 全`required`行が`approved` / `approved` | 変更不可 |
| `中断済み` | `aborted` | `-` | `-` | `-` | 任意 | `abort`行が`approved` / `approved` | 変更不可 |

直前の実行ステップを`approved` / `approved`とし、その実行ステップが`uplan`の場合は2.3のUnitステップ行展開を適用した上で、後続の`required`となった先頭実行ステップを新たな現在実行ステップとした`起草・修正中`状態を`次実行ステップの起草・修正中`と呼ぶ。

### 3.2 現在実行ステップ以外の実行計画表の有効状態
現在実行ステップ以外の各ステップにおける`ai_approval` / `human_approval`は以下の状態を満たしていなければならない。

- `skip`となった実行ステップは常に`-` / `-`である。
- `current_phase`が`-`および`abort`以外の時、現在実行ステップより前の`required`となった実行ステップはすべて`approved` / `approved`、現在実行ステップより後の`required`となった実行ステップはすべて`pending` / `pending`である。
- `current_phase`が`abort`の時、または状態区分が`中断済み`の時、`abort`以外の各ステップは中断開始時点の承認状態を保持する。

### 3.3 同時進行の制約

- リポジトリ内で`起草・修正中`・`質問回答待ち`・`AI完了確認待ち`・`人間承認待ち`のいずれかの状態区分にあるIntentは同時に最大1つとする。

## 4 テンプレート

```markdown
---
type: Intent
id: <intent-id>
title: <Intentの名称>
intent_status: in_progress
current_phase: init
current_unit: -
step_status: draft
origin_intent: -
---

# Intent: <Intentの名称>

## 1 背景と目的

- 背景
  - <変更が必要となった課題・経緯>
- 目的・到達点
  - <本Intent完了時に実現されているべき状態>
- 対象外
  - <本Intentでは扱わない事項。ない場合は「該当なし」>
- 引き継ぎ事項
  - <origin_intent指定時は引き継ぎ元からの変更点・解消した差分。ない場合は「該当なし」>

## 2 実行計画と承認状態

| `phase` | `unit` | `実行要否` | `ai_approval` | `human_approval` |
|---|---|---|---|---|
| `init` | `-` | `required` | `pending` | `pending` |
| `vision` | `-` | `<requiredまたはskip>` | `<pendingまたは->` | `<pendingまたは->` |
| `spec` | `-` | `<requiredまたはskip>` | `<pendingまたは->` | `<pendingまたは->` |
| `arch` | `-` | `<requiredまたはskip>` | `<pendingまたは->` | `<pendingまたは->` |
| `uplan` | `-` | `required` | `pending` | `pending` |
| `close` | `-` | `required` | `pending` | `pending` |
```