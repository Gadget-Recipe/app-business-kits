---
name: app-binary-upload
description: 利用者が Web で出したアップロードの指示(指示 ID)を確かめ、指示どおりのビルドだけを EAS Submit で TestFlight・Google Play のテストのトラックに上げ、結果を報告する。アップロードの指示 ID を受け取ったときだけ使う。審査への申請・公開・製品版への送信はしない。
---

# 目的

リリースの担当(利用者)が対象・時期を決めたビルドだけを、利用者の手元の資格情報で上げる。指示と違うもの・指示の無いものは上げない(要件 AT-30)。上げることは審査の申請・公開を意味しない。

Kit の版: **0.4.1**

# 守ること

- **指示 ID が無ければ始めない。** 利用者に Web のリリースの画面で「アップロードの指示」を出してもらう。エージェントは指示を作れない
- 次のどれかなら **上げない**: `get_upload_instruction` の `usable` が false(開始前・期限切れ・使用済み・取り消し・結果不明)/ 成果物から読んだ版・ビルド番号が指示と違う / 指示にコミットがあり、成果物のコミットと違う / `app-business.yaml` の `upload.method` が `external`
- **製品版に送らない。** iOS は TestFlight だけ。Android は指示の上げ先(内部・クローズド・オープン)だけで、`eas.json` の submit のプロファイルの `track` が `production` なら止める。`releaseStatus` が `completed` で製品版に出る設定も止める
- **再実行しない。** 結果が分からない(通信の切断・タイムアウト)なら `uncertain` で報告して止める。ストアで確かめるのは利用者
- 資格情報(App Store Connect の API キー・Google のサービス アカウントの鍵)は利用者の手元・EAS のものを使い、読まない・表示しない・報告に書かない
- `eas submit` の実行の前に、対象(OS・版・ビルド番号・上げ先・成果物)を見せて承認を得る

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id`・`upload.method` を読む。`external` なら「この方式では Kit は上げない。上げたら Web か `register_build` で登録する」と伝えて止める
2. **指示を取る**
   - 利用者から指示 ID を受け取り、`get_upload_instruction` を `connection_id`、`instruction_id` で呼ぶ
   - `usable` が false なら、`reasons` をそのまま伝えて止める
   - 指示の内容(リリース・OS・版・ビルド番号・コミット・上げ先・期限)を見せる
3. **成果物を照らす**
   - 上げる成果物(IPA・AAB)を決める。EAS のクラウドのビルドなら、EAS のビルドの ID と、そのビルドの版・ビルド番号(`eas build:view <ID> --json` の `appVersion`・`appBuildVersion`)を読む
   - 手元の成果物なら、中から版とビルド番号を読む: IPA は `unzip -p <IPA> 'Payload/*.app/Info.plist' | plutil -p -` の `CFBundleShortVersionString`・`CFBundleVersion`。AAB は `bundletool dump manifest --bundle <AAB>` の `versionName`・`versionCode`(`bundletool` が無ければ、EAS のビルドの情報で照らす)
   - 成果物の SHA-256 を `shasum -a 256` で計る(手元の成果物のとき)
   - 版・ビルド番号・コミット(`release/build-manifest.yaml` か EAS のビルドの `gitCommitHash`)が指示と一致するか表にする。1つでも違えば上げずに止める
4. **上げ先を照らす**
   - `eas.json` の `submit.<プロファイル>` を読む(`ios`・`android` の `track`・`releaseStatus` の欄だけ。資格情報のパスの欄は値を表示しない)
   - Android: 指示の上げ先と `track` が一致し、`production` でないこと。一致するプロファイルが無ければ止め、プロファイルを足すのは利用者だと伝える
5. **上げる**(承認を得てから)
   - `eas submit --platform <ios|android> --profile <プロファイル> --id <EAS のビルドの ID>`(手元の成果物なら `--path <ファイル>`)、`--non-interactive`
   - 出力から、成功・失敗・外部の ID(分かれば)を控える
6. **報告する**
   - `report_upload_result` を `connection_id`、`instruction_id`、`outcome`(`succeeded` / `failed` / `uncertain`)、`version`・`build_number`(成果物から読んだ値)、`external_build_id`(分かれば)、`artifact_sha256`、`commit_sha`、`upload_method: "eas-submit"`、`detail`(秘密を含まない要約)、`idempotency_key` で送る
   - 報告が通信で失敗したら、**同じ `idempotency_key`** で送り直す(上げ直さない)
   - `succeeded` でも、ストアの処理が終わったと観測されるまで提出候補にならないと伝える。次は実機での確認(`/app-business-dev:ios-device-test`・`/app-business-dev:android-development-test`)

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| `usable` が false | 理由。Web で指示を出し直すこと(結果不明の指示は、ストアで確かめてから取り消す) |
| 版・ビルド番号・コミットが指示と違う | 上げていないこと。指示か成果物のどちらを直すかは利用者が決める |
| `eas submit` が失敗した | `failed` で報告したこと。指示は期限内なら使えるので、直して同じ指示で上げ直せること |
| 結果が分からない | `uncertain` で報告し、再実行していないこと。ストア(App Store Connect・Play Console)で確かめ、無ければ Web で指示を取り消して出し直すこと |
| 報告が指示と違うと断られた | 記録は残ったこと。上げたものと指示のどちらが正しいか、利用者に確かめること |
