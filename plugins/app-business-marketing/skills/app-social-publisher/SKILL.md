---
name: app-social-publisher
description: 作った投稿の素材を、利用者の確認のあと、利用者自身の SNS か外部の Publisher(最初の候補は Postiz)に引き渡し、予約・公開された投稿の ID・URL・状態を App Business OS に登録する。投稿を予約・公開するとき、あとから状態を確かめて登録し直すときに使う。
---

# 目的

`campaigns/<campaign_id>/posts/` の素材を、利用者が確かめたうえで外部へ引き渡し、外部の投稿の参照(ID・URL・状態)を施策に結び付ける(`link_external_publication`)。投稿の正本は外部で、本製品のサーバーは外部へ何もしない。Publisher の API との連携(実績の同期)はこの版では行わない。

Kit の版: **0.4.1**

# 守ること

- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける。無ければ `/app-business-marketing:marketing-bootstrap` で接続するよう伝えて止める
- **SNS・Publisher の資格情報(API キー・トークン・パスワード)をリポジトリ・会話・ファイルに置かない。** 会話に貼られたら、どこにも書かず、失効させるよう伝える
- **引き渡しの前に、1投稿ずつ確認を取る:** 本文、媒体、アカウント、日時(タイムゾーン付き)、画像・動画、リンク。確認の無い投稿は引き渡さない
- 利用者が自分の Publisher の MCP(Postiz なら書き込みの権限 `mcp:write`)をこのエージェントに繋いでいれば、確認した中身のとおりに予約・投稿してよい(要件 LR-01、Concierge #21)。**1投稿ずつ承認を得る。** まとめての承認・承認の無い投稿はしない。Publisher の MCP が無ければ、利用者が手で行う
- **投稿の成功を推測しない。** `published` で登録するのは、公開 URL を確かめたか、Publisher の応答で公開済みと確かめたときだけ。予約しただけなら `scheduled`
- 確かめた時刻(`observed_at`)は実際に見た時刻にする。古い観測で新しい状態を上書きしない
- MCP がエラーを返したら、`message` と `next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **素材を確かめる**(読むだけ)
   - `get_campaign` で施策の状態を読む。施策が承認・実施中でなければ、Web で承認・開始が要ることを伝える(登録は止めない。実施の記録は承認後だけ足せる)
   - `campaigns/<campaign_id>/posts/` の素材を一覧にし、引き渡すものを選んでもらう
   - `list_external_publications`(`campaign_id`)で、もう登録済みの投稿を確かめる(重ねて引き渡さない)
2. **引き渡しの確認**
   - 1投稿ずつ、本文・媒体・アカウントの表示名・日時・画像や動画・リンクをそのまま見せて承認を得る
3. **引き渡す**(承認のあと)
   - **利用者が手で行う場合**: 利用者が SNS か Publisher で予約・投稿し、投稿の ID・URL・予約日時(わかれば Publisher の状態)を貼ってもらう
   - **利用者の Publisher の MCP がある場合**(Postiz など。利用者が自分で OAuth で繋いだもの): 確認した中身のとおりに予約し、返った投稿の ID・状態・公開 URL を記録する。LINE など Publisher が扱わない媒体は手で行う
4. **App Business OS に登録する**
   - 投稿ごとに `link_external_publication` を呼ぶ: `kind: "sns_post"`、`provider`(Publisher を通したなら `postiz`、直接なら `x`・`youtube`・`instagram`・`tiktok`・`threads`・`other`)、`channel`(アカウントの表示名)、`external_id`(投稿の ID)、`url`(公開済みなら必須)、`title`、`status`(`scheduled`・`published`・`unknown`)、`scheduled_at`・`published_at`、`campaign_id`、`app_id`、使った素材の `artifact_id`、`observed_at`、`idempotency_key`
   - 同じ `provider` × `external_id` を登録し直すと、状態と確かめた時刻が更新される
5. **公開されたら記録する**
   - 予約した投稿は、公開の時刻のあとに、公開 URL を開くか Publisher の MCP で状態を読んで確かめ、`status: "published"`・`url`・`published_at`・`observed_at` で登録し直す。確かめられなければ `scheduled` か `unknown` のまま
   - 施策が承認・実施中・中断・評価中なら、公開を確かめた投稿について `register_marketing_action`(`action_type: "sns_post"`、`status: "done"`、実際の公開時刻の `executed_at`、`evidence` に URL、`artifact_id`)を足す
   - 取り下げた投稿は `status: "removed"` で登録し直す
6. **次の一手を伝える**
   - 施策の画面に投稿の参照が並ぶこと
   - 投稿の素材の `status` を作業のファイルにも書き足すか、利用者に聞く(承認を得てから書く)

# 失敗したとき

| 起きたこと | 伝えること | 書いたもの |
|---|---|---|
| 確認の前に投稿を頼まれた | 確認の項目を見せ、承認を取ってから行うこと | 何もしない |
| 公開を確かめられない | 予約の状態のままにすること。あとで確かめ直すこと | `published` で登録しない |
| Publisher の MCP が使えない・失敗した | 手で予約してもらい、ID・URL を貼ってもらうこと | 何も登録しない |
| 会話に資格情報が貼られた | すぐに失効させて作り直すよう伝える | どこにも書かない |
