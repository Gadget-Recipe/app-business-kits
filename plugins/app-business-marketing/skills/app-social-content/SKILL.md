---
name: app-social-content
description: 施策のための X・YouTube・Instagram などの投稿の原稿・動画の台本・画像や動画の使い方を作る(campaigns/<campaign_id>/posts/)。アプリの実際の機能と施策の目的に合わせる。投稿の素材を作るときに使う。投稿・予約は app-social-publisher が利用者の承認のあとに行う。
---

# 目的

施策の目的と対象アプリに合った投稿の素材(本文・台本・使う画像や動画・リンク)を、媒体ごとに作業のファイルにする。投稿・予約はしない。完成した素材は `app-social-publisher` で引き渡す。

Kit の版: **0.4.1**

# 守ること

- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける。無ければ `/app-business-marketing:marketing-bootstrap` で接続するよう伝えて止める
- **投稿・予約をしない。** SNS や Publisher の資格情報を扱わない
- 書く機能・価格・セールの条件・期間は、App Business OS の情報(アプリ・施策・企画)と合うものだけ。分からないこと・確かでないことを書かない
- 他人の著作物・人物・商標を、許諾の確かめられないまま使わない。使う素材の出所を書く
- 個人情報・秘密の値を原稿にも画像にも入れない
- 媒体の文字数・画像の寸法・動画の長さの上限は、利用者に確かめるか、確かめたものだけを使う。推測で決めない
- 既存のファイルを上書きしない(違う中身なら `<名前>.app-business-new` を置く)。書く前に見せて承認を得る
- MCP がエラーを返したら、`message` と `next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **材料を集める**(読むだけ)
   - `list_campaigns` で施策を選んでもらい、`get_campaign` で目的・仮説・対象アプリ・期間・KPI・実施の記録・既存の外部公開を読む
   - 対象アプリごとに `get_app`、`get_strategy`(`scope_kind: "app"`)の確定版を読む
   - `brand/` の口調・素材の規則、`campaigns/<campaign_id>/brief.md`・`tracking.yaml` があれば読む
   - 使える画像・動画を `list_artifacts`(`app_id`、`type: "screenshot"`・`"store_image"`)から挙げる
   - 公開済みの LP の URL を `list_external_publications`(`app_id`、`kind: "landing_page"`)で確かめる
2. **案を見せる**
   - 媒体ごと(X・YouTube・Instagram など、利用者が使うもの)に、投稿の数・狙い・載せる日の案・本文の要点・使う素材・リンク先を表にして承認を得る
   - リンクに計測の印(UTM など)を付けるなら、`tracking.yaml` の規則に合わせる。規則が無ければ案を見せて決めてもらう
3. **素材を書く**(承認を得てから)
   - `campaigns/<campaign_id>/posts/<媒体>/<連番>-<短い名前>.md` に、1投稿ずつ: 媒体・アカウントの表示名(資格情報は書かない)・載せたい日時の案・本文・ハッシュタグ・リンク・使う画像や動画(成果物の ID かファイル)・代替テキスト・素材の出所
   - YouTube などの動画は、台本(場面・映す画面・話す内容・長さ)を同じ形で書く
   - 本文の事実を、手順 1 の情報と照らし合わせた結果を一覧にして見せる
4. **新しく作った画像・動画を登録する**(必要なときだけ。承認を得てから)
   - 作業の原本は `.app-business/` に置く(git に入れない)
   - `prepare_artifact_upload` を呼ぶ: `name`(例: `campaigns/<campaign_id>/x/01.png`)、`type`(`store_image` か `other`)、`mime`、`size`、`sha256`(小文字の16進)、`app_id`、`source_note`(出所)、`idempotency_key`。大きさと SHA-256 は利用者の承認を得て OS の標準の道具(`shasum -a 256` など)で出す
   - 返った `upload.url` に `upload.headers` を付けて中身を PUT し(15分で切れる。承認を得て `curl` で送る)、`register_artifact` で登録する。断られたらやり直す
5. **次の一手を伝える**
   - 素材を確かめたら、`/app-business-marketing:app-social-publisher` で投稿・予約の引き渡しをすること
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること | 書いたもの |
|---|---|---|
| `connection_id` が無い | `marketing-bootstrap` で接続すること | 何も書かない |
| 施策の事実が足りない(期間・価格・条件が未定) | 何が決まっていないか | 承認を得た範囲だけ、未定の箇所を空けて書く |
| 成果物の登録が断られた(大きさ・SHA-256 の不一致) | `prepare_artifact_upload` からやり直すこと | 作業のファイルだけ |
