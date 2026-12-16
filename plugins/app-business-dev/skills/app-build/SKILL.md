---
name: app-build
description: リリースの計画どおりの版・ビルド番号・コミットで、EAS(既定)かプロジェクトの既存の方法でストア向けのビルドを作り、結果(版・ビルド番号・コミット・ビルドの ID)を記録する。検証を終えてストア向けのビルドを作るときに使う。アップロードはしない。
---

# 目的

提出に使うビルドを、決めた版・ビルド番号・コミットで作り、何を作ったかを残す。ストアへのアップロードは `/app-business-dev:app-binary-upload` で、利用者の指示があるときだけ行う。

Kit の版: **0.4.1**

# 守ること

- **ストアに送らない。** `eas build` に `--auto-submit` を付けない。`eas.json` の `build` に `autoSubmit` 相当の設定があれば止めて伝える
- 作る前に、作業ツリーに未コミットの変更が無いことを確かめる。あれば、作るビルドがコミットと一致しないと伝えて止める(利用者が続けると言ったら、記録に `dirty` と書く)
- 資格情報(署名の鍵・証明書・API キー)は EAS か利用者の手元のものを使い、読まない・表示しない・送らない。`eas credentials` の対話で秘密を表示させない
- EAS のビルドは回数の枠と費用がかかる。実行の前に、プロファイル・OS・クラウドかローカル(`--local`)かを見せて承認を得る
- EAS 以外のプロジェクト(`upload.method: external`)では、ビルドは利用者の既存の手段で行う。ここでは結果の記録だけを手伝う

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id`・`upload.method` を読む
   - `release/build-manifest.yaml` があれば、計画した版・ビルド番号・コミットを読む。無ければ `/app-business-dev:app-release-prepare` を先に案内する
   - `git status --porcelain` と `git rev-parse HEAD` で、計画のコミットと一致するか確かめる
2. **版とビルド番号を照らす**
   - `app.json`(または `app.config.*`)の版・`ios.buildNumber`・`android.versionCode` と、`eas.json` の `cli.appVersionSource`(`remote` なら EAS が番号を持つ)を見せ、計画と合うか確かめる
   - `list_releases` で、そのリリースに既に同じビルド番号が無いか見る(ストアは同じ番号を上げ直せない)
3. **ビルドする**(承認を得てから)
   - EAS: `eas build --platform <ios|android> --profile <プロファイル> --non-interactive`(ローカルなら `--local`)。プロファイルは `eas.json` の `build` にあるもの
   - 終わったら、ビルドの ID・成果物(IPA・AAB)の場所・版・ビルド番号を控える。手元の成果物なら `shasum -a 256` で SHA-256 を計る
4. **記録する**
   - `release/build-manifest.yaml` に、OS・版・ビルド番号・コミット・プロファイル・EAS のビルドの ID・成果物の SHA-256・作った時刻・`dirty` を追記する(承認を得てから)
   - タスクから来たときは `report_task_result` の `evidence` に `kind: "build"` で EAS のビルドの ID と版・ビルド番号、`kind: "commit"` でコミットを入れる
5. **次の一手**
   - 署名の確かめは `/app-business-dev:app-signing`
   - アップロードは、利用者が Web のリリースの画面で「アップロードの指示」を出し、その指示 ID で `/app-business-dev:app-binary-upload` を行うこと

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| ビルドが失敗した | 失敗の要約(ログの該当箇所。秘密は除く)。直すなら `/app-business-dev:expo-development` |
| 同じビルド番号が既にある | 番号を上げる必要があること(上げるかは利用者が決める) |
| EAS の枠が尽きた | 枠が戻るのを待つか、`--local` に切り替えるか。手元の Xcode が EAS の指定と違うと失敗しうること |
