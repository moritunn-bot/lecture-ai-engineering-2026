# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（Codespaces: `/workspaces/open-quri`、`QURI_TRACE=1`、`apps/demo-api/data/traces.jsonl`、整合性 `lines=20`, `parsed=20`, `duplicates=0`）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：`gemini-3.5-flash-lite`

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | この講義の要点を教えて | ○ | `grounded` / `rejected=2 (not_visible)`。講義要点を整理 |
| 2 | 演習用のブランチを作り直したいときのコマンドは？ | ○ | `grounded` / `rejected=0`。`main` 基準・タグ起点を提示 |
| 3 | Codespaces の Secret を追加したあと、反映させるには何をする？ | ○ | `grounded` / `rejected=0`。反映手順を回答 |
| 4 | open-quri で pnpm dev 起動時に「埋め込みモデルが一致しない」と出たらどう直す？ | △ | `general_knowledge` / `rejected=0`。一般対処へフォールバック |
| 5 | 第9回の宿題提出用に lec09 ブランチを作成して push する一連の手順は？ | ○ | `grounded` / `rejected=0`。作成・push 手順を回答 |
| 6 | 第3回と第5回の演習の違いは何ですか？ | ○ | `grounded` / `rejected=0`。演習差分を整理 |
| 7 | traces.jsonl から件数・秒数・入出力トークンを合計する jq コマンドは？ | △ | `general_knowledge` / `rejected=0`。一般知識で提示 |
| 8 | Quri（quri.omnicamp.us）で評価するときと open-quri で評価するときの違いは？ | ○ | `grounded` / `rejected=0`。評価違いを説明 |
| 9 | 基礎・実装・発展の3レベルで、前後比較の対象範囲はどう違う？ | ○ | `grounded` / `rejected=0`。比較対象範囲を整理 |
| 10 | 第9回の演習（open-quri）と宿題（answer.md）で、提出対象とリポジトリはどう違う？ | △ | `grounded` / `rejected=1 (not_visible)`。最終課題（PJT01）と混同 |
| 11 | 第9回宿題の締切は原則としていつまで？ | ○ | `grounded` / `rejected=0`。講義日から1週間を回答 |
| 12 | 演習の目安時間（全体・STEP 1）はそれぞれ何分？ | ○ | `grounded` / `rejected=0`。全体約23分・STEP 1約6分を提示 |
| 13 | 実装レベルで必要な最低質問数と、変更後に再送する比較ケースは何問？ | △ | `grounded` / `rejected=0`。第4回基準（10件）とズレ |
| 14 | Gemini の無料枠で評価を回すときの送信ペースの目安は？ | ○ | `grounded` / `rejected=1 (not_visible)`。15RPM/500RPDを正確に回答 |
| 15 | 宿題が完了とみなされる条件は何ですか？ | ○ | `grounded` / `rejected=0`。完了条件を整理 |
| 16 | 実装の前後比較で「○だった1問」も再送するのはなぜ？ | ○ | `grounded` / `rejected=0`。退行確認を説明（別回例示寄り） |
| 17 | 教材に書かれていない最新仕様や外部サービスの料金を聞いたらどう答えるべき？ | ○ | `general_knowledge` / `rejected=0`。切り分けが良好 |
| 18 | git switch main が止まるとき、どの条件でどう対処する？ | △ | `grounded` / `rejected=0`。同名ブランチ対処が抜け |
| 19 | Gemini を使うとき、.env を書かないとどうなる？ | ○ | `grounded` / `rejected=0`。停止と注意点を説明 |
| 20 | エラー（429 / 503）が出た質問のトレースは traces.jsonl に残る？ | ○ | `mixed` / `rejected=0`。記録傾向と未記載を分離 |

- 原因がありそうなところ（一言）：可視性フィルタによる `not_visible` 脱落、教材外・環境固有クエリの `general_knowledge`/`mixed` 遷移、回次・課題混同と分岐条件の記載抜け。
- 失敗の分類と件数：判定内訳 `○ 15 / △ 5 / × 0`（○率 75%）。`answer_type` は `grounded` 16 / `general_knowledge` 3（#4, #7, #17）/ `mixed` 1（#20）。`rejected` は計 4 件（すべて `not_visible`：#1 2件、#10 1件、#14 1件）。

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：STEP 3 検証計画として、B-1（`not_visible` 除外後の根拠数に応じた注意書き・再検索ガード）、B-2（第9回演習・宿題と最終課題 PJT01 の区別、未記載仕様の `general_knowledge` 宣言強化）、B-3（同名ブランチ既存時など分岐条件ごとの対処コマンド必須化）を設計（未再送・計画段階）。
- 比べた質問：#1（`not_visible` 2件）、#10（回次混同＋`not_visible` 1件）、#18（同名ブランチ対処抜け）。
- 変更前の回答（要点）とトレースの `prompt=`：ベースライン（`gemini-3.5-flash-lite`、`traces.jsonl` 20件）では、回答が ○ でも宣言IDの一部が `not_visible` で却下されるケースや、分岐条件の片側抜けが発生。
- 変更後の回答（要点）とトレースの `prompt=`：A/B テスト（Control=現行ベースライン vs Treatment=B-1〜B-3 適用）を別トレース（例：`traces_ab_b.jsonl`）で同一20問再送予定。
- 違い（変わらなかった場合も、そのまま書く）：現時点ではベースライン確定まで実施しており、再送後の実測差分は未取得（退行 0 件・`rejected` 削減・`mixed` 0 件を目標）。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装（ベースライン20問評価＋A/Bテスト設計）
- 仮説（実装・発展）：B-1〜B-3 を適用することで、`△`（5件）および `not_visible`（4件）を削減しつつ、既存 `○`（15件）の退行を 0 件に抑えられる。
- 結果（発展は、秒数かトークン数の前後も）：ベースライン確定（`lines=20`, `parsed=20`, `duplicates=0`, `○ 15 / △ 5 / × 0`）。A/B 再測定は次段で実施予定。
- 気づき・疑問：`open-quri` 側のトレース検証と `lecture-ai-engineering-2026` 側の提出ブランチ（`lec09`）を分離して管理すると取り違えを防げる。`#14` のように回答が ○ でも `not_visible` が残る挙動の要因切り分けが今後の課題。
