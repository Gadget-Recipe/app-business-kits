---
name: app-knowledge-curator
description: 施策・実施の記録・外部公開・効果検証の結果から、根拠と適用条件の付いた知見の草案を作って App Business OS に保存する。確定した知見をほかのアプリへ横展開する候補も出す。施策や評価が終わったとき、似た施策を考えるときに使う。確定は利用者が Web で行う。
---

# 目的

分かったことを、根拠・確からしさ・適用条件・限界の付いた知見の草案にする(`save_knowledge_draft`)。確定・確かめた日の更新・アーカイブ・破棄は利用者が Web で行う。ほかのアプリへの横展開は、新しい仮説として施策・評価計画に渡す。

Kit の版: **0.4.1**

# 守ること

- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける。無ければ `/app-business-marketing:marketing-bootstrap` で接続するよう伝えて止める
- 知見はエージェントが草案まで。確定は Web の利用者だけ
- **観測(前後比較)だけの知見の確からしさを `high` にしない。** 根拠の種類は、効果検証の前後比較なら `observation`、公開事例なら `public_case`。対照比較・ランダム化実験は、その根拠があるときだけ
- 主張は根拠から言えることだけにする。前後比較から「〜の効果がある」と書かない(「〜の後に〜が観測された」と書く)
- 根拠を1つ以上付ける。根拠は施策・実施の記録・外部公開・成果物・効果検証の結果の ID か、https の URL
- 秘密の値・個人情報・販売実績の全量を書かない
- 横展開の候補は、そのまま施策にしない。新しい仮説として検証する
- 送る前に、送る中身をそのまま見せて承認を得る
- MCP がエラーを返したら、`message` と `next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

## A. 知見の草案を作る

1. **材料を集める**(読むだけ)
   - `list_campaigns`(`status: "evaluating"`・`"completed"`)と `get_campaign` で、施策の目的・仮説・実施の記録・外部公開・結び付いたタスクを読む
   - `list_experiments` と `get_experiment_result` で、評価の結論・数値・理由・限界(`caveats`)を読む
   - 必要なら `list_external_publications`・`list_artifacts` で根拠になる参照を拾う
   - `search_knowledge` で、同じ主張の確定した知見が無いか確かめる。あれば新しく作らず、`get_knowledge` で読んで改訂の草案にする(`revise_from`)
2. **草案を見せて詰める**
   - 題名、主張、根拠の種類、確からしさ、適用条件(どんなアプリ・市場・時期に当てはまるか)、限界(評価の限界をそのまま含める)、タグ(小文字)、知見が得られたアプリ、次の検証、根拠の一覧(種類・ID か URL・メモ)を表にする
   - 評価不能・判断保留の結果からは、「分からなかったこと」と次の検証を書く。分かったことにしない
3. **保存する**
   - 新しく作る: `save_knowledge_draft` に `title`、`claim`、`evidence_kind`、`confidence`、`applicability`、`limitations`、`tags`、`app_ids`、`next_validation`、`evidence`(`kind`・`ref_id` か `url`・`note`)、`idempotency_key`
   - 確定版を改訂する: `revise_from` に確定版の ID を付ける
   - 草案を書き換える: `knowledge_id` と、`get_knowledge` で見た `expected_revision` を付ける
4. **作業のファイルを書く**(承認を得てから。任意)
   - `knowledge/<題名の短い名前>.md` に、知見の ID と草案の写しを置く。正本は App Business OS で、ここは作業の写しと明記する

## B. 横展開の候補を出す

1. 対象のアプリについて `get_knowledge_candidates` を呼ぶ(同じグループのアプリの知見から順に返る)
2. 候補ごとに、適用条件が対象のアプリに当てはまるか・当てはまらない点を並べる
3. 使う候補は、新しい仮説として `/app-business-marketing:app-campaign-planner`(施策)か `/app-business-marketing:app-experiment-planner`(評価計画)に渡す。仮説の中に知見の ID を参照として書く。自動で施策や計画を作らない

# 次の一手を伝える

- Web のナレッジの画面で、草案を確定すること(根拠が1つ以上要る)
- 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること | 書いたもの |
|---|---|---|
| 同じ系譜に草案が既にある | その草案を書き換えるか、Web で破棄するか | 何も書かない |
| 根拠の ID が見つからない | どの根拠か。ID を確かめ直すこと | 何も書かない |
| 版の競合(`REVISION_CONFLICT`) | 読み直した中身と差分 | 何も書かない |
