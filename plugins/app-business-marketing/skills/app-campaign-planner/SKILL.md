---
name: app-campaign-planner
description: 1つ以上のアプリに対する施策(横断・個別のキャンペーン)を設計し、目的・仮説・KPI・期間・予算・対象アプリを決めて、施策の下書きと作業のタスクの下書きを App Business OS に登録する。施策を考えるとき、承認された施策の実施を記録するときに使う。
---

# 目的

戦略と知見を踏まえて施策を設計し、App Business OS に施策の下書き(`create_campaign`)として登録する。承認・開始・中断・完了は利用者が Web で行う。承認されたあとは、施策の中で行った変更を実施の記録として積む(`register_marketing_action`)。効果を数値で確かめるなら `app-experiment-planner` に渡す。

Kit の版: **0.4.1**

# 守ること

- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける。無ければ `/app-business-marketing:marketing-bootstrap` で接続するよう伝えて止める
- 施策はエージェントが下書きまで。承認・開始・中断・評価へ・完了・中止は Web の利用者だけ(MCP に道具は無い)
- 中身(題名・目的・仮説・対象アプリ・KPI・関連する戦略)を直せるのは下書きのときだけ。承認後に直すなら、利用者に Web で下書きへ戻してもらう
- 他のアプリの知見は、そのまま効く前提にしない。**横展開は新しい仮説**として書き、検証の対象にする
- 販売実績の全量・個人情報・資格情報をファイルにも MCP にも書かない
- 予算は金額と通貨(ISO 4217 の3文字)をそろえて書く。片方だけにしない
- 送る前に、送る中身をそのまま見せて承認を得る
- MCP がエラーを返したら、`message` と `next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **材料を集める**(読むだけ)
   - `list_apps`・`list_app_groups` で対象になりうるアプリとグループを確かめる
   - `get_strategy` で全体の戦略(`scope_kind: "workspace"`、`doc_kind: "strategy"`)と、対象アプリの企画・戦略(`scope_kind: "app"`)の確定版を読む。確定版が無ければ、その旨を伝える(止めない)
   - `list_campaigns` で、同じアプリの実施中・承認済みの施策を確かめる。期間が重なるなら利用者に伝える(効果検証で同時施策になる)
   - 対象アプリごとに `get_knowledge_candidates`、テーマで `search_knowledge` を引き、使えそうな確定済みの知見を挙げる
2. **設計を見せる**
   - 次を表にして利用者と詰める: 題名、目的、仮説(何をすると、なぜ、何が変わるか)、対象アプリ(グループで選ぶならグループ)、KPI(名前と目標。数値の指標との結び付けは効果検証の評価計画で行う)、期間(開始日・終了日)、予算と通貨、関連する確定した戦略の版、使う知見(仮説の中に参照として書く)
   - 予定する作業(掲載文・キーワード・画像・価格・SNS の投稿・LP の更新・広告・セール など)と、その担当(マーケティング・開発・利用者)を並べる
3. **施策の下書きを登録する**
   - `create_campaign` を呼ぶ: `title`、`objective`、`hypothesis`、`kpis`(`{ label, target }`)、`app_ids` か `group_id`、`start_on`・`end_on`(YYYY-MM-DD)、`budget`・`currency`、`strategy_version_id`、`idempotency_key`
   - 直すときは `get_campaign` で `revision` を見て、`update_campaign_draft` に `expected_revision` を付ける。版の競合で断られたら読み直して、差分を利用者に見せる
4. **作業のタスクの下書きを作る**(必要なときだけ)
   - `create_task` を作業ごとに呼ぶ: `kind`(マーケティングの作業は `marketing`、開発に頼む作業は `development`)、`owner_role`、開発の担当なら `app_id`、`description`、`acceptance_criteria`、`campaign_id`、`idempotency_key`
   - タスクは下書きで作られる。利用者が Web で取り掛かれる状態(ready)にするまで、誰も着手しない
5. **作業のファイルを書く**(承認を得てから)
   - `campaigns/<campaign_id>/brief.md`: 目的・対象アプリ・KPI・期間・予算・予定する作業・使った知見(ID)
   - `campaigns/<campaign_id>/hypothesis.md`: 仮説と、確かめ方の案
   - 既存のファイルは上書きしない(違う中身なら `<名前>.app-business-new` を置く)
6. **承認のあと: 実施の記録を積む**(施策が承認・実施中・中断・評価中のときだけ)
   - 作業を予定したら `register_marketing_action`(`status: "planned"`、`planned_at`)、実施したら `status: "done"` と実際に行った `executed_at`(未来は不可)を付ける。`action_type` は `listing_text`・`aso_keywords`・`screenshots`・`price`・`sns_post`・`lp_update`・`ad`・`promotion`・`other` から選ぶ
   - 変える前・変えた後の値(`before_value`・`after_value`)と、確かめた記録(`evidence`)、使った成果物(`artifact_id`)を付ける
   - 予定を直す・実施済みにする・取りやめるのは `update_marketing_action`(`expected_revision` を付ける)。実施済みの記録は書き換えず、間違いは取りやめにして登録し直す
   - 審査の申請日時を実施日時にしない。ストアへの反映の時刻はリリースの記録を見る
7. **次の一手を伝える**
   - 承認・開始は Web で利用者が行うこと
   - 数値で確かめるなら `/app-business-marketing:app-experiment-planner` で評価計画の下書きを作ること(評価期間が始まる前に、利用者が Web で登録する)
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること | 書いたもの |
|---|---|---|
| `connection_id` が無い | `marketing-bootstrap` で接続すること | 何も書かない |
| 下書きでない施策の中身を直そうとして断られた | Web で下書きに戻すか、新しい施策にするか | 何も書かない |
| 実施の記録が断られた(下書き・完了・中止の施策) | 施策の状態と、Web での承認・開始が要ること | 何も書かない |
| 版の競合(`REVISION_CONFLICT`) | 読み直した中身と差分 | 何も書かない |
