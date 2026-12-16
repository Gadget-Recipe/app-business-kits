---
name: app-store-listing
description: リリースのストア掲載文(名前・サブタイトル・説明・キーワード・プロモーション・リリースノート・URL)を言語ごとに書き、上限と事実を確かめて、利用者の承認を得て本製品に下書きとして登録する。新しい版の掲載文やローカライズを作るときに使う。
---

# 目的

リリースの掲載情報を言語(locale)ごとに下書きし、項目と上限(詳細設計「提出準備」§2)に合わせた登録用の manifest を `products/<app_id>/aso/listings/<locale>/` に作る。ストアには直接反映しない。

Kit の版: **0.4.1**

# 守ること

- 実装されていない機能を書かない。機能は、確定した企画・戦略、アプリのプロジェクトの機能カタログ(利用者が示したもの)、リリースの内容だけを根拠にする。根拠の無い機能の記述は「要確認」として残す
- 項目と上限を守る。知らない項目を足さない

  | 項目 | iOS | 上限 | Android | 上限 |
  |---|---|---|---|---|
  | `name` | 必須 | 30 | 必須 | 30 |
  | `subtitle` | 任意 | 30 | — | — |
  | `short_description` | — | — | 必須 | 80 |
  | `description` | 必須 | 4000 | 必須 | 4000 |
  | `keywords` | 必須 | 100 バイト | — | — |
  | `promotional_text` | 任意 | 170 | — | — |
  | `release_notes` | 任意 | 4000 | 任意 | 500 |
  | `support_url` | 必須 | 500 | 任意 | 500 |
  | `marketing_url` | 任意 | 500 | — | — |
  | `privacy_policy_url` | 必須 | 500 | 必須 | 500 |

  上限は文字数(`keywords` だけ UTF-8 のバイト数)。URL は `https://` だけ。言語は BCP 47(`ja`、`en-US` など)
- 他社の商標・アプリ名を入れない。誇大な表現(「No.1」など根拠の要るもの)は根拠が無ければ使わない
- ストアへの直接の更新・申請はしない。掲載の反映は承認を経て本製品が行う
- 本製品への登録は `save_listing_draft`。**送った項目だけが変わり**、送らない項目は前の版のまま、空文字はその項目を消す。リリースノートは開発の側(アプリの接続)も入れるので、ほかの人の項目を空文字で消さない
- 登録は下書き。ストアへの反映は、提出パッケージを経て利用者の承認のあと本製品が行う
- MCP がエラーを返したら、`next_step` をそのまま利用者に伝える

# 手順

1. **前提の確認**
   - `app-business.yaml` の `connection_id` を読む。無ければ `/app-business-marketing:marketing-bootstrap` を先に行うよう伝えて止める
2. **対象を決める**
   - `list_apps` でアプリ、`list_releases`(`app_id`)でリリース(OS と版)を選ぶ。`get_release_status`(`release_id`)で、準備の状態と OS、登録済みの掲載情報(`listing_drafts`: 言語ごとの版・項目・足りない必須項目)を見る。リリースが無ければ、Web でリリースを作ってもらって止める
   - 言語の一覧を利用者に確かめる
3. **材料を読む**
   - `get_strategy`(`scope_kind: "app"`)の確定版、`products/<app_id>/positioning.md`、`products/<app_id>/aso/`(キーワードの候補・方向)
   - リリースの内容(リリースノートの元)を利用者に確かめる。開発の側がリリースノートを登録済みなら(`listing_drafts` の `release_notes`)、それを元にする
   - サポート・プライバシーポリシーの URL は、公開済みのもの(`list_external_publications`)か利用者の指定だけを使う。まだ無ければ空にして「要確認」に挙げる
4. **書く**(`products/<app_id>/aso/listings/<locale>/`)
   - `copy.md`: 説明文の作業版と、各記述の根拠
   - `metadata.yaml`: 登録用の manifest。`release_id`、`platform`、`locale`、`fields`(上の表の項目名のまま、その OS の項目だけ)、`unverified`(根拠を確かめていない記述の一覧)
   - 項目ごとに文字数(`keywords` はバイト数)を数えて表で見せ、上限を超えたら直す。必須の欠けも表に出す
   - 中身を見せて承認を得てから書く。既存のファイルは上書きしない
5. **本製品に登録する**(言語ごとに、承認を得てから)
   - 登録済みの版と比べ、変える項目だけを表で見せる(項目 / いまの値 / 新しい値)
   - `save_listing_draft` を `connection_id`、`release_id`、`locale`、`fields`(変える項目だけ)、`expected_revision`(`listing_drafts` のその言語の `revision`。まだ無ければ 0)、`idempotency_key`(`listing-<release_id>-<locale>-<revision>`)で呼ぶ
   - 返った `missing`(足りない必須項目)と新しい版を伝える
6. **伝える**
   - 登録した言語と版、残った `missing`・`unverified`
   - 書いたファイルの一覧と、コミットは利用者が行うこと
   - 提出パッケージは利用者が Web で作ること

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 上限を超える・必須が欠ける | 表で示し、直した案を出す |
| 根拠の無い機能の記述 | `unverified` に入れ、利用者に確かめてもらう |
| リリースが無い | Web でリリースを作ってからやり直す |
| 版の競合(`REVISION_CONFLICT`) | ほかの人(開発の側のリリースノートなど)が先に保存した。`get_release_status` で読み直し、変える項目だけをもう一度見せて登録し直す |
