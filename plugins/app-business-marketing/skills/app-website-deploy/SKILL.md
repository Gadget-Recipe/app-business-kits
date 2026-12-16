---
name: app-website-deploy
description: 承認済みのアプリのサイト(LP・サポート・規約・プライバシーポリシー)を、利用者自身のホスト(最初の候補は Cloudflare)に、利用者がログイン済みのホストの CLI で、承認を得て公開し、公開を確かめて URL を App Business OS に登録する。サイトを公開・更新するときに使う。
---

# 目的

`products/<app_id>/websites/public/` のサイトを、プレビュー → 利用者の承認 → 本番の順で公開し、公開 URL と版の印を確かめてから、外部公開の参照として登録する(`link_external_publication`)。本製品のサーバーはホストの権限を持たず、公開の操作は利用者の手元で、利用者がログイン済みの CLI で行う。

Kit の版: **0.4.1**

# 守ること

- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける。無ければ `/app-business-marketing:marketing-bootstrap` で接続するよう伝えて止める
- **ホストの資格情報(API トークン・アカウントの鍵)をリポジトリ・会話・ファイルに置かない。** 設定のファイル(`wrangler.toml` など)にも秘密を書かない
- **デプロイのコマンドは、毎回承認を得てから実行する。** 実行の前に、デプロイ先(アカウントの表示名・サイト名)、対象の版(git の SHA)、プレビューか本番か、コマンドそのものを見せる(要件 LR-01、Concierge #21)
- ホストの CLI(`wrangler` など)は、利用者が入れてログイン済みのものだけを使う。このSkill が入れる・ログインさせる・トークンを環境変数やファイルに置くことはしない。ログインされていなければ、利用者に自分でログインしてもらう
- 公開は利用者の承認のあとだけ。プレビューの版の URL は既定で誰でも開けるので、公開前の中身を載せてよいかを先に確かめる
- **公開の成功を推測しない。** `published` で登録するのは、公開 URL を開いて中身と版の印を確かめたときだけ
- 規約・プライバシーポリシーは、利用者が中身を確かめたものだけを公開する(法的な適合は保証しない)
- 既存のファイルを上書きしない(違う中身なら `<名前>.app-business-new` を置く)
- MCP がエラーを返したら、`message` と `next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **事前点検**(通信なし)
   - `products/<app_id>/websites/public/` があるか。無ければ `/app-business-marketing:app-website-builder` で作るよう伝えて止める
   - git の未コミットの変更があれば、公開する中身を確かめてコミットしてもらう(版の印に SHA を使うため。コミットは利用者が行う)
   - 全ページの版の印 `<meta name="app-business-version">` の値を、公開する git の SHA(`git rev-parse --short HEAD`)に入れ直す。直したファイルを見せて承認を得る(直したあとのコミットも利用者が行う)
   - リンク切れ・連絡先・規約とプライバシーポリシーへのリンクを読み直す
2. **ホストの設定を確かめる**
   - 利用者がもう使っている設定(`products/<app_id>/websites/wrangler.toml` など)があれば、それに従う
   - 無ければ、静的なファイルを置くだけの設定の例(サイト名・公開するディレクトリ `public`・互換の日付。秘密は書かない)を見せ、承認を得て置く。アカウント・独自ドメインの設定は利用者が行う
3. **プレビュー**
   - プレビュー(本番に出さない版)のコマンドを示し、版の URL が誰でも開けることを伝えて承認を得てから実行する
   - 出力の版の URL を開き、各ページの表示・リンク・版の印を確かめて結果を見せる。開けなければ利用者に確かめてもらう
4. **本番の公開**(利用者の承認のあと)
   - 本番の公開のコマンドを示し、承認を得てから実行する。出力からデプロイの ID と公開 URL を控える(出力に秘密が出ていれば伏せる)
   - 公開 URL の各ページ(`/`・`/support/`・`/privacy/`・`/terms/`)を開き、中身と版の印が公開した SHA と合うかを確かめる
5. **App Business OS に登録する**(確かめたページだけ)
   - `list_external_publications`(`app_id`、`kind`)で、同じページの登録があるかを見る
   - ページごとに `link_external_publication` を呼ぶ: `kind`(`landing_page`・`support_page`・`terms`・`privacy_policy`)、`provider`(`cloudflare`、ほかのホストなら `website`)、`url`、`title`、`status: "published"`、`published_at`、`observed_at`(確かめた時刻)、`app_id`、`version_marker`(ページで確かめた版の印の値)、`commit_sha`(公開した git の SHA)、`deployment_id`(ホストの出力にあれば)、施策の一部なら `campaign_id`、`idempotency_key`(`site-<app_id>-<kind>-<SHA>`)。既に登録があれば `publication_id` を付けて更新する
   - 確かめられなかったページは `published` にしない(`unknown` で登録するか、登録しない)
   - 施策の一部なら、`register_marketing_action`(`action_type: "lp_update"`、`status: "done"`、実際に公開した `executed_at`、`evidence` に URL と SHA)も足す
6. **次の一手を伝える**
   - App Business OS のアプリの画面に、公開済みの URL・版の印・SHA・デプロイの ID が出ること(公開の記録の正本は App Business OS。手元に別の記録のファイルは作らない)
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること | 書いたもの |
|---|---|---|
| ホストのコマンドが失敗した | 出力の要点(秘密が出ていれば伏せる)と、ホストの設定・ログインを利用者が確かめること | 何も書かない |
| 公開 URL が開けない・版の印が違う | どのページが何と違うか。反映を待つか公開し直すこと | `published` で登録しない |
| 会話に資格情報が貼られた | すぐに失効させて作り直すよう伝える。どこにも書かない | 何も書かない |
