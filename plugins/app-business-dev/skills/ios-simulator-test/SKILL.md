---
name: ios-simulator-test
description: iOS のシミュレーターでアプリを動かし、端末・OS・確かめたシナリオ付きで UI の確認の証跡を残す。画面の変更を確かめたいとき、実機の前に動作を見たいときに使う。シミュレーターの結果は実機の合格にならない。
---

# 目的

シミュレーターで決めたシナリオを確かめ、端末・OS の版・シナリオ・合否・スクリーンショットを証跡にする。

Kit の版: **0.4.1**

# 守ること

- シミュレーターの結果を **実機の確認として記録しない**。提出前のチェックの実機確認(`device_test`)はシミュレーターでは合格にならない
- 使うのは手元の Xcode の道具(`xcrun simctl`)と、プロジェクトの既存のコマンド(`npx expo run:ios`、`npx expo start --ios` など)だけ。初めて実行するコマンドは見せて承認を得る
- 画面に個人情報・実在の利用者のデータを出さない。デモ用のデータで確かめる
- シミュレーターの消去(`erase`)・アプリの削除は、利用者の承認を得てから

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` を読む
   - `xcrun simctl list devices available` で使える端末を見せ、確かめる端末(機種・iOS の版)を利用者と決める
2. **シナリオを決める**
   - タスクの受け入れ条件、または利用者の指定から、確かめる手順と期待する結果を表にする(シナリオ / 手順 / 期待)
3. **起動して確かめる**
   - 端末を起動し(`xcrun simctl boot <端末>`)、プロジェクトのコマンドでアプリを入れて起動する
   - シナリオごとに操作し、結果を記録する。エージェントが操作できない場面(タップ・入力)は、利用者に操作してもらい結果を聞く
   - 要所でスクリーンショットを撮る: `xcrun simctl io booted screenshot .app-business/simulator/<シナリオ>-<連番>.png`
4. **証跡を残す**
   - `release/evidence/simulator-<日付>.md` に、コミット(`git rev-parse HEAD`)・端末・iOS の版・シナリオごとの合否・画像のパスを書く(承認を得てから)
   - 利用者が望めば、記録と画像を成果物として上げる: `prepare_artifact_upload`(記録は `type: "test_report"`、画像は `type: "screenshot"`、`commit_sha`)→ `upload.url` に PUT → `register_artifact`
5. **報告する**
   - タスクから来たときは `report_task_result` の `evidence` に `kind: "test"` で「simulator / 端末 / iOS / 合否の要約」を入れる
   - 提出候補のビルド(TestFlight 由来でない手元のビルド)の記録をリリースに残したいと言われたら、`register_test_distribution_result` を `device_kind: "simulator"` で送れるが、実機の合格にはならないと伝える

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| Xcode・シミュレーターが無い | Xcode の導入が要ること。代わりに実機での確認(`/app-business-dev:ios-device-test`) |
| ビルドが失敗した | 失敗の要約。直すなら `/app-business-dev:expo-development` |
| シナリオが不合格 | どの手順で期待と違ったか。直しのタスクを作るか(`create_task`)を利用者に聞く |
