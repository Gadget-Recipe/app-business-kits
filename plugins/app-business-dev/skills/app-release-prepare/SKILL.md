---
name: app-release-prepare
description: 次のリリース(OS と版)を App Business OS に用意し、リリースノートの原案・リリースのチェックリスト・ビルドの計画を作る。版を上げてリリースの準備を始めるとき、提出パッケージの足りないものを確かめるときに使う。
---

# 目的

リリースの準備の入口。リリース(アプリ × OS × 版)を登録し、変更点からリリースノートの原案を作り、ビルドの計画(版・ビルド番号・コミット)と、提出前のチェックで足りないものを一覧にする。審査への申請・公開はここでは行わない。

Kit の版: **0.4.1**

# 守ること

- 申請・公開・製品版への送信をしない。それらは利用者が Web で承認して行う
- ストアの掲載文章(説明文・キーワード・スクリーンショットの装飾)はマーケティングの担当。ここで作るのはリリースノートの **原案** だけ
- 掲載情報の下書き(`save_listing_draft`)に開発の側から入れられるのは **`release_notes` だけ**。送った項目だけが変わり、マーケティングの書いたほかの項目は残る
- 版・ビルド番号を勝手に上げない。上げる案を見せて承認を得てから `app.json` などを直す(EAS の `appVersionSource: remote` なら手元では上げない)
- コミット・push をしない(承認を得たときだけコミットする)

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` を読む
   - `list_releases` で既存のリリースを見せる
2. **リリースを用意する**
   - 対象の OS と版を利用者と決める。無ければ `register_release` を `connection_id`、`app_id`、`platform`(`ios` / `android`)、`version`、`target_at`(予定日、分かれば)、`idempotency_key` で呼ぶ。両方の OS なら2回
3. **変更点とリリースノートの原案**
   - 前のリリースのタグ・コミットから今までの変更(`git log`)と、完了したタスク(`list_tasks` を `status: "done"` で)をまとめる
   - 利用者に見える変更だけを、言語ごとにリリースノートの原案にする(iOS は 4000 字、Android は 500 字まで)。未実装・未公開の機能を書かない
   - `release/release-notes.md` に書く(承認を得てから)
   - 利用者が望めば、言語ごとに掲載情報の下書きに入れる(承認を得てから): `get_release_status` の `listing_drafts` でその言語の `revision` を見て、`save_listing_draft` を `connection_id`、`release_id`、`locale`、`fields: { "release_notes": "<原案>" }`、`expected_revision`(まだ無ければ 0)、`idempotency_key`(`release-notes-<release_id>-<locale>-<revision>`)で呼ぶ。版の競合なら読み直してやり直す
   - 説明文などの掲載文はマーケティングの `/app-business-marketing:app-store-listing` で作ると伝える
4. **ビルドの計画**
   - 版・ビルド番号(iOS の buildNumber、Android の versionCode)・対象のコミット・EAS のプロファイルを表にして、`release/build-manifest.yaml` に書く(承認を得てから)
   - ビルドは `/app-business-dev:app-build`、アップロードは利用者が Web で指示を出してから `/app-business-dev:app-binary-upload` で行うと伝える
5. **チェックリスト**
   - `get_release_status` で、ビルド・提出パッケージ・チェックの状態を読む。パッケージがあれば `validate_release`(`connection_id`、`package_id`)で判定し直す
   - 足りないもの(提出候補のビルド・掲載情報・URL・品質・実機確認・課金商品・プライバシー・ストア固有の項目・公開方式)を担当ごとに `release/checklist.md` に書く(承認を得てから)
   - 開発の担当のもの: 品質 → `/app-business-dev:app-quality-check`、実機確認 → `/app-business-dev:ios-device-test`・`/app-business-dev:android-development-test`、プライバシーの事実 → `/app-business-dev:app-privacy-inventory`
   - 課金商品があれば、`get_release_status` の課金商品の欄を確かめ、足りなければ利用者に伝える(商品の下書きは `register_iap_draft` で作れる。価格・説明はマーケティング・利用者と決める)
6. **提出パッケージ**(利用者が望み、提出候補のビルドと掲載情報がそろっているとき)
   - `prepare_submission` を `connection_id`、`release_id`、`build_id`、`locales`、`idempotency_key` で呼ぶ。ストアには何も送らないと伝える
   - 準備完了にする・申請するのは利用者が Web で行う

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 同じ版のリリースが既にある | そのリリースを使うこと |
| 提出候補のビルドが無い | ビルドとアップロード(またはストアの観測・Web での登録)が先に要ること |
| パッケージを作り直した | 前のパッケージは置き換わり、準備完了なら準備中に戻ること |
