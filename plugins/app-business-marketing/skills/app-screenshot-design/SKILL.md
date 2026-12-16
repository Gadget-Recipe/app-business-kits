---
name: app-screenshot-design
description: 開発のプロジェクトが撮った加工前のスクリーンショットに、見出し・説明・装飾を付けたストア用の画像を作り、寸法と機能の整合を確かめて、成果物として本製品に上げる。ストアの画像を作り直すとき、言語を増やすときに使う。
---

# 目的

加工前のスクリーンショット(成果物の種類 `screenshot`)を元に、ストア用の画像(種類 `store_image`)を作る。寸法・枚数・訴求と機能の整合を確かめ、本製品の成果物に登録する。ストアには直接反映しない。

Kit の版: **0.4.1**

# 守ること

- 元の画面は、開発のプロジェクトが撮って上げた `screenshot` だけを使う。画面を作り変えて、実在しない機能や中身に見せない
- 見出し・説明に、実装されていない機能を書かない(根拠は確定した企画・戦略と掲載文の根拠)
- 個人情報が写っていたら使わず、撮り直しを開発側に頼む(利用者を通して)
- 寸法・枚数の要件は、作業のときにストアの公式の仕様で確かめ、確かめた URL と日付を記録する。覚えている値で決めない
- 署名の鍵・パスワード・ソース全体は上げない。取り出しの URL・上げる先の URL を記録やファイルに残さない(短い時間で切れる)
- 画像を作る道具は、利用者の手元にあるもの(利用者が指定したデザインの道具など)を使う。本製品のスクリプトは置かない
- MCP がエラーを返したら、`next_step` をそのまま利用者に伝える

# 手順

1. **前提の確認**
   - `app-business.yaml` の `connection_id` を読む。無ければ `/app-business-marketing:marketing-bootstrap` を先に行うよう伝えて止める
2. **元の画面を集める**
   - `list_apps` でアプリを選ぶ
   - `list_artifacts`(`app_id`、`type: "screenshot"`)で、確かめ済みの最新の版(`latest: true`)を見る。足りない画面・言語・端末があれば、一覧にして利用者に伝え、開発側の撮影を頼んでもらう
   - 使う画像ごとに `get_artifact`(`artifact_id`、`download: true`)で取り出しの URL を得て、`.app-business/screenshots/raw/` に取り出す(承認を得てから)
3. **構成を決める**
   - `products/<app_id>/creatives/screenshots/plan.md` に、言語 × 端末 × 何枚目ごとに、元の画面(成果物の名前と版)・見出し・説明・訴求の根拠を書く
   - 寸法・枚数の要件(公式の仕様の URL と確かめた日)を同じファイルに書く
   - 見せて承認を得る
4. **作る**
   - 利用者の道具で画像を作り、`products/<app_id>/creatives/screenshots/<locale>/<device>/NN.png` に置く
   - 寸法・形式(PNG か JPEG)・枚数を1枚ずつ確かめて表で見せる。合わなければ直す
5. **上げる**(利用者が望んだときだけ)
   - 画像ごとに大きさと SHA-256(小文字の16進)を求める
   - `prepare_artifact_upload`: `connection_id`、`app_id`、`name`(例: `store-images/ja/iphone-6.9/01.png`)、`type: "store_image"`、`mime`、`size`、`sha256`、`source_note`(元の screenshot の成果物の名前と版)、`idempotency_key`
   - 返った `upload.url` に `upload.headers` を付けて中身を PUT する(15分で切れる)
   - `register_artifact`(`artifact_id`)。断られたら `prepare_artifact_upload` からやり直す
6. **次の一手を伝える**
   - 提出前のチェックの `screenshots` は、利用者が Web で確かめること
   - 書いたファイルの一覧と、コミットは利用者が行うこと。`.app-business/` の元画像は git に入れない

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 元の画面が無い・古い | 開発側の撮影(端末・言語・画面)を頼む一覧を出す |
| 寸法・枚数が合わない | どれがどう合わないかを表にし、作り直す |
| `register_artifact` で断られた | 中身が届け出と違う。大きさと SHA-256 を求め直してやり直す |
| 取り出しの URL が切れた | `get_artifact` からやり直す |
