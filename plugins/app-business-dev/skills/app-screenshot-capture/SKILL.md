---
name: app-screenshot-capture
description: 撮影の計画(release/screenshot-plan.yaml)に沿って、言語・端末・画面ごとに加工前のスクリーンショットを撮り、撮影の一覧(manifest)と一緒に成果物として上げる。ストアの画像の素材が要るとき、版が変わって撮り直すときに使う。
---

# 目的

マーケティングが装飾する前の、実際の画面の正確なスクリーンショットを撮り、対象の版・コミット・言語・端末が分かる形で App Business OS に登録する。装飾・説明文入れはマーケティングの担当で、ここでは行わない。

Kit の版: **0.4.1**

# 守ること

- **デモ用のデータで撮る。** 個人情報・実在の利用者のデータ・通知の中身・秘密が写った画像を上げない。上げる前に画像を見せて確かめてもらう
- 画像を加工しない(切り抜き・文字入れ・装飾をしない)。ステータスバーを整えるのはシミュレーターの機能(`xcrun simctl status_bar`)だけ
- 未実装の機能・開発中の画面を撮らない(機能カタログで `available` のものだけ)
- 撮る版・コミットを決めてから撮る。未コミットの変更がある状態で撮ったら、その旨を一覧に書く
- 撮影の原本は `.app-business/screenshots/`(git に入れない)に置く。コミットしない

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` と `paths.screenshot_plan`(既定 `release/screenshot-plan.yaml`)を読む
   - 撮影の計画が無ければ、タスクの中身か利用者の指定から下の形で案を作り、承認を得てから `release/screenshot-plan.yaml` に書く
2. **撮る準備**
   - 対象の版(`app.json` の版)と `git rev-parse HEAD` を控える
   - 計画の端末・言語ごとに、シミュレーター・エミュレーターを用意する(端末の言語の切り替えは利用者の承認を得てから)
   - デモ用のデータを入れる方法(プロジェクトのデモのモード・fixtures)を確かめる。無ければ利用者に聞く
3. **撮る**
   - iOS: `xcrun simctl io <端末> screenshot .app-business/screenshots/<言語>/<端末>/<画面ID>.png`
   - Android: `adb -s <端末> exec-out screencap -p > .app-business/screenshots/<言語>/<端末>/<画面ID>.png`
   - 画面の移動など、エージェントが操作できない場面は利用者に操作してもらう
   - 解像度を控える(`sips -g pixelWidth -g pixelHeight <ファイル>`)
4. **見せて確かめる**
   - 撮った画像の一覧(画面 ID・言語・端末・解像度)を見せ、写ってはいけないものが無いか利用者に確かめてもらう
5. **上げる**(承認を得てから)
   - 画像ごとに `shasum -a 256` と大きさを計り、`prepare_artifact_upload` を `connection_id`、`name: "screenshots/<版>/<言語>/<端末>/<画面ID>.png"`、`type: "screenshot"`、`mime: "image/png"`、`size`、`sha256`、`commit_sha`、`task_id`(タスクから来たとき)、`idempotency_key` で呼ぶ
   - 返った `upload.url` に `upload.headers` を付けて `curl -X PUT --data-binary @<ファイル>` で上げ、`register_artifact` で登録する。15分で URL が切れたら用意からやり直す
   - 最後に撮影の一覧(下の形)を JSON で作り、同じ手順で `type: "data"`、`mime: "application/json"`、`name: "screenshots/<版>/manifest.json"` として上げる
6. **報告する**
   - タスクから来たときは `report_task_result` の `evidence` に上げた成果物(`kind: "other"`、`ref` に artifact の ID)と一覧の ID を入れる
   - 装飾と提出の画像にするのはマーケティングだと伝える

## 撮影の計画(`release/screenshot-plan.yaml`)の形

```yaml
schema_version: 1
version: 1.2.0
locales: [ja, en-US]
devices:
  - id: iphone-6.9      # 端末の区分。ストアの寸法に合わせる
    simulator: iPhone 16 Pro Max
  - id: android-phone
    emulator: Pixel_8_API_35
screens:
  - id: 01-home
    how: 起動してホームを開く。デモのデータで習慣を3件
```

## 撮影の一覧(manifest)の形

```json
{ "schema_version": 1, "version": "1.2.0", "commit_sha": "4c935ec", "dirty": false,
  "items": [ { "artifact_id": "<ID>", "screen_id": "01-home", "locale": "ja", "device": "iphone-6.9",
               "width": 1320, "height": 2868, "captured_at": "2026-12-12T10:00:00+09:00" } ] }
```

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| `register_artifact` で大きさ・SHA-256 が合わないと断られた | 上げ直しが要ること(用意からやり直す) |
| 写ってはいけないものがあった | その画像を上げていないこと。デモのデータで撮り直すこと |
| 撮れない画面がある | どの画面か・理由。一覧から外して上げたこと |
