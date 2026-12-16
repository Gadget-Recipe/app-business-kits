---
name: ios-device-test
description: iPhone・iPad の実機で、提出候補と同じビルド(TestFlight)を確かめた結果を、端末・OS・項目・合否・未実施の理由付きで記録する。提出前の実機確認をするとき、TestFlight のビルドを確かめたときに使う。
---

# 目的

提出しようとしているビルドそのものを実機で確かめ、提出前のチェック(`device_test`)の根拠になる記録を残す。実機の操作は利用者が行い、エージェントは確かめる項目の用意と記録を受け持つ。

Kit の版: **0.4.1**

# 守ること

- 提出前のチェックに効くのは、**TestFlight で配った提出候補と同じビルド** を **実機** で確かめた記録だけ。手元のビルド・別のビルド・シミュレーターの結果を、提出候補の実機の合格として記録しない
- 確かめていない項目を合格にしない。できなかった項目は理由を付けて「未実施」と書く
- 証跡に秘密(審査用のログイン情報・パスワード・トークン)や個人情報を書かない
- 実機の操作は利用者が行う。エージェントが端末の設定を変えない

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` を読む
2. **対象のビルドを確かめる**
   - `list_releases`・`get_release_status` で、対象のリリースと提出候補のビルド(版・ビルド番号・外部 build ID)を見せる
   - 利用者の端末の TestFlight に入っているビルドの版とビルド番号を聞き、提出候補と照らす。違えば記録せず止める(TestFlight の更新を案内する)
3. **確かめる項目を用意する**
   - 受け入れ条件・リリースの変更点・課金の有無から、確かめる項目を表にして見せる(起動、主要な画面、今回の変更、課金があれば購入の流れ(サンドボックス)、通知・権限の求め方)
4. **確かめてもらう**
   - 利用者に項目ごとに操作してもらい、合否と気づいたことを聞く。端末の機種と iOS の版(設定 → 一般 → 情報)も聞く
5. **記録する**
   - 送る内容を見せて承認を得てから、`register_test_distribution_result` を次で送る: `connection_id`、`release_id`、`build_number`、`external_build_id`(分かれば)、`distribution: "testflight"`、`distribution_ref`(TestFlight のグループ名、分かれば)、`device_kind: "physical"`、`device`、`os_version`、`outcome`(すべて合格なら `passed`、1つでも不合格なら `failed`)、`items`(項目ごとの合否と、未実施の項目と理由)、`evidence`(記録の場所・説明)、`checked_at`(確かめた時刻、タイムゾーン付き)、`idempotency_key`
   - 手元にも `release/evidence/device-ios-<ビルド番号>.md` を残す(承認を得てから)
6. **タスクの報告**(タスクから来たとき)
   - `report_task_result` の `evidence` に `kind: "test"` で要約、`not_done` に未実施の項目と理由

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 外部 build ID が登録済みのビルドと違うと断られた | 別のビルドを確かめていること。TestFlight で提出候補のビルドに入れ替えて確かめ直すこと |
| リリースにそのビルドが無い | 先にビルドを登録すること(Kit で上げたなら `/app-business-dev:app-binary-upload` の報告、Kit の外なら Web か `register_build`) |
| TestFlight に出ていない(処理中) | ストアの処理が終わるのを待つこと。何も記録していないこと |
