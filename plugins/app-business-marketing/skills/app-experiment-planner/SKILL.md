---
name: app-experiment-planner
description: 施策の効果を確かめる評価計画(主要指標・基準期間と評価期間・判定基準・ガードレール・同時施策)の下書きを作り、App Business OS に登録する。評価期間が始まる前に、利用者が Web で事前登録する。施策を始める前に使う。
---

# 目的

施策や変更の前後比較の評価計画を、事前に決めて下書きにする(`create_experiment`)。事前登録・登録のあとの変更・結論は利用者が Web で行う。評価の計算はサーバーが行い、エージェントは計算しない。

Kit の版: **0.4.1**

# 守ること

- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける。無ければ `/app-business-marketing:marketing-bootstrap` で接続するよう伝えて止める
- 評価計画はエージェントが下書きまで。**事前登録は利用者が Web で、評価期間が始まる前に行う。** 始まってから登録・変更した計画の結果は判断保留になる
- 登録済みの計画は変えない(`update_experiment_draft` は下書きだけ)。変えるなら、利用者が Web で理由を付けて版を上げる
- P0 の比較は前後比較だけ。対照群・無作為割付・信頼区間・検定を約束しない
- 指標は `list_metric_definitions` の code から選ぶ。取得元の違う指標・通貨の違う値を合算する計画にしない
- 「効果があった」と言える計画だと説明しない。結果は観測上の変化で、因果ではない
- 送る前に、送る中身をそのまま見せて承認を得る
- MCP がエラーを返したら、`message` と `next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **材料を集める**(読むだけ)
   - 施策に結び付けるなら `get_campaign` で目的・仮説・対象アプリ・期間・KPI を読む(対象アプリは施策の対象の中から選ぶ)
   - `list_metric_definitions` で指標の辞書を読む。主要指標の取得元に合うプラットフォームのアプリがあるか(App Store の指標なら iOS)を `get_app` で確かめる
   - `list_experiments` で同じアプリ・同じ時期の計画を確かめる
   - `list_campaigns` と `get_campaign` で、同じ時期に同じアプリで予定・実施される別の施策を拾う(同時施策の候補)
   - 対象アプリごとに `get_knowledge_candidates`、テーマで `search_knowledge` を引き、仮説と判定基準の参考にする(横展開は新しい仮説として書く)
2. **計画を見せて詰める**
   - 次を表にして利用者と決める
     - 題名・仮説(2000文字まで)・期待する効果(1000文字まで)
     - 対象アプリ(1〜20)・主要指標の code
     - 新しい版の公開の前後を比べるなら、対象の版(`list_releases` の ID を `release_id` に)。`list_market_events` で公開を確かめた日(`stage` が `live`)を読み、基準期間はその幅より前、評価期間はその後にする。**審査に申請した日を公開した日としない**。まだ公開していなければ予定で置き、公開がずれたら利用者が Web で期間を直す
     - 基準期間と評価期間: 基準期間の開始 ≦ 終わり < 評価期間の開始 ≦ 終わり、それぞれ180日まで。**曜日の偏りを避けるため、7日の倍数でそろえる**ことを勧める。評価期間の開始は、利用者が登録できる日より後にする
     - 判定基準: 良い向き(`increase`・`decrease`)、基準の変化率(0.1 = 10%)、各期間でそろった日の最小、充足度の最小(既定 0.9)、基準期間の合計の最小(少ないデータで判定しないため。任意)
     - ガードレール: 悪化を許さない指標(5件まで)と、許す悪化の割合
     - 同時施策・外部要因: 手順 1 で拾った別の施策、季節・セール・ストアの特集・OS の更新など(20件まで)
   - データが少ないアプリでは、判定できない(判断保留・評価不能になる)見込みを先に伝える
3. **下書きを登録する**
   - `create_experiment` を呼ぶ: `title`、`hypothesis`、`primary_metric_code`、`app_ids`、`campaign_id`、`release_id`(任意)、`baseline_from`・`baseline_to`・`evaluation_from`・`evaluation_to`(YYYY-MM-DD)、`expected_effect`、`criteria`(`direction`・`min_relative_change`・`min_observed_days`・`min_coverage`・`min_baseline_total`)、`guardrails`(`metric_code`・`worse_when`・`tolerance`)、`concurrent_factors`、`idempotency_key`
   - 直すときは `get_experiment` で `revision` を見て、`update_experiment_draft` に `expected_revision` を付ける
4. **作業のファイルを書く**(承認を得てから。施策があるときだけ)
   - `campaigns/<campaign_id>/hypothesis.md` に、評価計画の ID・仮説・主要指標・期間・判定基準を足す。既存の記述は消さず、違う中身なら `<名前>.app-business-new` を置く
5. **次の一手を伝える**
   - **評価期間の開始日より前に、Web の評価計画の画面で登録すること**(登録しないと評価できない。遅れると判断保留)
   - 評価期間が終わったら `/app-business-marketing:app-experiment-review` で評価と解釈をすること
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること | 書いたもの |
|---|---|---|
| `connection_id` が無い | `marketing-bootstrap` で接続すること | 何も書かない |
| 期間・判定基準の検証で断られた | どの項目がなぜ断られたか(`message`) | 何も書かない |
| 主要指標のストアのアプリが対象に無い | 指標か対象アプリを選び直すこと | 何も書かない |
| 登録済みの計画を直そうとした | Web で理由を付けて変えること。評価期間中の変更は判断保留になること | 何も書かない |
