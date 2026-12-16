---
name: app-website-builder
description: アプリの LP・サポートページ・FAQ を静的な HTML で作る(products/<app_id>/websites/public/)。アプリの実際の機能・企画・掲載文に合わせ、公開の確認に使う版の印を埋める。サイトを作る・直すときに使う。公開は app-website-deploy、規約とプライバシーポリシーは app-legal-page-draft が担当する。
---

# 目的

アプリごとの公開サイト(`/`・`/support/`・必要なら FAQ)の中身を、マーケティングのプロジェクトの `products/<app_id>/websites/public/` に作る。公開は利用者の承認のあと `app-website-deploy` で行う。規約(`/terms/`)とプライバシーポリシー(`/privacy/`)の本文は `app-legal-page-draft` の下書きを使い、このSkill では書かない。

Kit の版: **0.4.1**

# 守ること

- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける。無ければ `/app-business-marketing:marketing-bootstrap` で接続するよう伝えて止める
- 書くのは手で読める静的なファイル(HTML・CSS・画像)だけ。JavaScript・外部のスクリプト(解析のタグを含む)・フォームの送信先を置かない。ビルドの道具・パッケージの導入・手元のサーバーの起動を前提にしない(手元で動かすのは利用者の LLM エージェントだけ。Concierge #23)
- サイトに書く機能・価格・対応端末・言語は、App Business OS の情報(アプリ・企画・掲載文)と合うものだけ。分からないことを書かない・盛らない
- サポートの連絡先は、利用者が確かめたものだけを書く。推測で作らない
- 秘密の値・個人情報・資格情報・解析の鍵をページに埋めない
- 既存のファイルを上書きしない(違う中身なら `<名前>.app-business-new` を置く)。書く前に一覧を見せて承認を得る
- MCP がエラーを返したら、`message` と `next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **材料を集める**(読むだけ)
   - `list_apps` でアプリを選んでもらい、`get_app` で名前・状態・プラットフォーム・識別子を読む
   - `get_strategy`(`scope_kind: "app"`、`scope_id` はアプリ)で企画・戦略の確定版を読む
   - `products/<app_id>/positioning.md`・`products/<app_id>/aso/listings/<locale>/` の掲載文の作業版、`brand/` の口調・素材の規則があれば読む
   - 使う画像は `list_artifacts`(`app_id`、`type: "screenshot"`・`"store_image"`)から選び、必要なら `get_artifact`(`download: true`)で取り出す
   - `list_external_publications`(`app_id`)で、公開済みの LP・サポート・規約・プライバシーポリシーの URL を確かめる(既存のサイトがあれば、その構成を保つ)
2. **構成と文面を見せる**
   - ページごとに、見出し・本文・画像・リンク・言語を表にして承認を得る
   - サポートのページには、問い合わせ先・よくある質問・対応環境・データの削除の頼み方(アプリにあれば)を入れる
   - 規約・プライバシーポリシーへのリンクを全ページの足元に置く(本文が未作成なら、その旨を伝える)
3. **ファイルを書く**(承認を得てから)
   - `products/<app_id>/websites/public/index.html`、`products/<app_id>/websites/public/support/index.html`、必要なら FAQ のページ、共通の CSS・画像
   - すべてのページの `<head>` に `<meta name="viewport" content="width=device-width, initial-scale=1">` と、版の印 `<meta name="app-business-version" content="<版>">` を入れる。版は `app-website-deploy` が公開の直前に git の SHA で入れ直すので、ここでは `draft` にする
   - リンクは相対パスにし、すべてのリンク先のファイルがあるかを確かめる
4. **自分で点検する**(ファイルを読んで確かめる)
   - リンク切れ、画像の代替テキスト、viewport の指定、版の印、連絡先、規約・プライバシーポリシーへのリンク
   - 機能・価格・対応環境の記述が手順 1 の情報と合っているか
   - 見た目は、利用者にブラウザでファイルを開いて確かめてもらう(手元にサーバーを立てない)
5. **次の一手を伝える**
   - 規約・プライバシーポリシーが無ければ `/app-business-marketing:app-legal-page-draft` で下書きを作ること
   - 中身を確かめてコミットしたら、`/app-business-marketing:app-website-deploy` で公開すること
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること | 書いたもの |
|---|---|---|
| `connection_id` が無い | `marketing-bootstrap` で接続すること | 何も書かない |
| 企画の確定版が無い | 書ける範囲と、書けない項目 | 承認を得た範囲だけ |
| 連絡先が決まっていない | 利用者に決めてもらうこと(サポートのページは未完成のまま) | 連絡先の欄を空けて書く |
