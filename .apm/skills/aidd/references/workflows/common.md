---
type: Guide
title: "Common Workflow Guide"
status: draft
---

# Common Workflow Guide
本書は個別フェーズに依存せず呼び出せる共通フローを定める。

## 1 質問起票フロー
未決定論点または確定した新方針を質問ファイルとして起票する。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/questions/`配下の呼び出し元フェーズの質問ファイル。`design`および`impl`の場合は対象Unitの質問ファイルに限る。
1. 起票対象となる判断事項または確定した方針を、互いに独立して採否を決められる単位へ分割する。分割すると整合性が崩れる判断同士は分けず、選択肢の組み合わせとして1つの論点へまとめる。
2. 各論点について、以下のいずれかに当てはまるものは起票対象から除外し、残る論点がなければ終了する。
   - 既存の常設正本、`accepted`の先行成果物、および当該Intent内の`accepted`の質問から自明に導出できる。
   - 当該Intent内の`accepted`以外の質問、同時に起票する他の質問、または`accepted`ではない成果物を前提としている。
3. 残った論点ごとに`aidd-docs/intents/<intent-id>/questions/`配下に質問ファイルを作成する。未決定論点の場合は`status`を`open`とし、人間の修正指示で方針が確定済みの場合は採択結果と決定理由を記入して`status`を`accepted`とする。
4. 確定した方針が同一フェーズの既存の`accepted`の質問の判断を覆す場合、該当する旧質問ファイルの`status`を`obsolete`へ更新する。`design`および`impl`の場合は同一Unitの質問に限る。先行フェーズまたは完了済みUnitの確定済み判断を覆す場合は更新せず、人間へ報告する。

## 2 質問対応フロー
`aidd-docs/intents/<intent-id>/questions/`配下の`open`の質問へ人間の回答を反映する。
- 変更可能対象
  - 対象となる`aidd-docs/intents/<intent-id>/questions/`配下の`open`の質問ファイル
  - 回答により判断が覆される同一フェーズの`accepted`の質問ファイルの`status`。`design`および`impl`の場合は同一Unitの質問に限る。
1. `aidd-docs/intents/<intent-id>/questions/`配下の`open`の質問ファイルを確認し、未回答の論点と選択肢を人間へ提示する。すでに回答が提示されている場合は回答内容と対象質問を突き合わせる。
2. 回答に基づき対象質問ファイルの決定内容を記入し、`status`を`accepted`または`rejected`へ更新する。
3. 採択内容が同一フェーズの既存の`accepted`の質問の判断を覆す場合、該当する旧質問ファイルの`status`を`obsolete`へ更新する。`design`および`impl`の場合は同一Unitの質問に限る。先行フェーズまたは完了済みUnitの確定済み判断を覆す場合は更新せず、人間へ報告する。

## 3 知見候補追記フロー
システム横断の知見候補を確認し、`aidd-docs/intents/<intent-id>/knowledge-inbox.md`へ記録する。
- 変更可能対象
  - `aidd-docs/intents/<intent-id>/knowledge-inbox.md`
1. 当該作業中に得られた知見、制約、運用前提のうち、ソースコード、自動テスト、および当該フェーズの成果物へ記録されないシステム横断の候補があるか確認する。
2. 候補がない場合は変更せず終了する。
3. 候補がある場合は`aidd-docs/intents/<intent-id>/knowledge-inbox.md`の未整理候補へ追記する。ファイルが存在しない場合は新規作成して追記する。

## 4 ロールバックフロー
指定された対象範囲の変更を基準点の状態へ巻き戻す。
1. 巻き戻す対象範囲および復元基準点を確認する。対象範囲外の未コミット変更を巻き込む恐れがある場合は、実行前に人間へ確認する。
2. 対象範囲の変更を復元基準点の状態へ戻す。
3. 変更差分を確認し、対象範囲が基準点の状態へ戻っていることを確認して終了する。

## 5 手戻りフロー
先行フェーズまたは完了済みUnitの確定済み判断・成果物を見直す必要が生じた場合に、人間と確認の上で手戻り先以降の状態を戻す。
- 変更可能対象
  - 手戻り先以降に当該Intentで作成・更新した成果物の`status`
  - 手戻り先以降のUnitに対応する`aidd-docs/intents/<intent-id>/units.md`の`impl_status`
  - 手戻りにより覆すまたは前提が崩れる`accepted`の質問ファイルの`status`
1. 手戻りが必要になった原因、手戻り先のフェーズまたはUnit、戻す対象となる手戻り先以降の成果物とUnit、手戻りにより覆るまたは前提が崩れる`accepted`の質問、および作業中変更の扱いを整理し、人間へ報告して確認を得る。
2. 作業中の変更を破棄する必要がある場合は、`ロールバックフロー`を実行する。
3. 手戻り先以降に当該Intentで作成・更新したすべての成果物の`status`を`draft`へ、手戻り先以降のすべてのUnitの`aidd-docs/intents/<intent-id>/units.md`の`impl_status`を`pending`へ戻し、確認した`accepted`の質問ファイルの`status`を`obsolete`へ更新して終了する。
