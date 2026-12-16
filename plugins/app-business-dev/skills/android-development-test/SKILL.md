---
name: android-development-test
description: Android の開発ビルドをエミュレーター・実機で動かして確かめ、提出候補をテスト配布(内部・クローズド・オープン)で確かめた結果を端末・OS・合否付きで記録する。Android の動作確認、提出前の実機確認をするときに使う。
---

# 目的

Android の開発中の確認(エミュレーター・USB でつないだ実機)と、提出候補と同じビルドをテスト配布のトラックで確かめた記録を残す。

Kit の版: **0.4.1**

# 守ること

- 提出前のチェックに効くのは、**テスト配布のトラックで配った提出候補と同じビルド**(同じ versionCode)を **実機** で確かめた記録だけ。エミュレーター・手元の開発ビルドの結果を、提出候補の実機の合格として記録しない
- 使うのはプロジェクトの既存のコマンド(`npx expo run:android`、`npx expo start --android`)と、手元の Android SDK の道具(`adb`、`emulator`)だけ。初めて実行するコマンドは見せて承認を得る
- `eas build` を使う場合は、開発・プレビューのプロファイルだけ。ストアへの送信(`--auto-submit`)を付けない
- 確かめていない項目を合格にしない。証跡に秘密・個人情報を書かない。実機のデータの消去・アプリの削除は承認を得てから

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` を読む
   - `adb devices -l` で、つながっている端末・起動中のエミュレーターを見せる
2. **開発中の確認**(提出候補でないとき)
   - プロジェクトのコマンドでアプリを入れて起動し、シナリオ(手順・期待)ごとに確かめる。エージェントが操作できない場面は利用者に操作してもらう
   - 画面を残す: `adb exec-out screencap -p > .app-business/android/<シナリオ>-<連番>.png`
   - 端末の機種と Android の版: `adb shell getprop ro.product.model`、`adb shell getprop ro.build.version.release`
   - 記録を `release/evidence/android-dev-<日付>.md` に書く(承認を得てから)。タスクから来たときは `report_task_result` の `evidence` に `kind: "test"` で要約
3. **提出候補の確認**(テスト配布のトラック)
   - `list_releases`・`get_release_status` で提出候補のビルド(版・versionCode)を見せる
   - 利用者の端末に Google Play のテスト配布から入れてもらい、入ったビルドの versionCode を照らす(`adb shell dumpsys package <package name> | grep versionCode`)。違えば記録せず止める
   - 確かめる項目(起動、主要な画面、今回の変更、課金があれば購入の流れ(テスト用のアカウント)、通知・権限)を用意し、利用者に確かめてもらう
   - 送る内容を見せて承認を得てから、`register_test_distribution_result` を次で送る: `connection_id`、`release_id`、`build_number`(versionCode)、`external_build_id`(分かれば)、`distribution`(`internal` / `closed` / `open`)、`distribution_ref`(トラックの名前)、`device_kind: "physical"`、`device`、`os_version`、`outcome`、`items`(項目ごとの合否と未実施の理由)、`evidence`、`checked_at`、`idempotency_key`
   - エミュレーターで確かめた分を残すなら `device_kind: "simulator"` で送り、実機の合格にならないと伝える

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 端末が見えない(`adb devices` が空) | USB デバッグの有効化・接続の許可が要ること |
| versionCode が提出候補と違う | 別のビルドであること。テスト配布で提出候補に更新して確かめ直すこと |
| リリースにそのビルドが無い | 先にビルドを登録すること(`/app-business-dev:app-binary-upload` の報告、または Web・`register_build`) |
