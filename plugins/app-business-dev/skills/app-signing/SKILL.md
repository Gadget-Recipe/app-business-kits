---
name: app-signing
description: 作ったビルドの署名と署名の設定を、秘密の鍵を読まずに確かめ(誰の証明書で署名されたか・配布の種類・バンドル ID・期限)、結果を記録する。ビルドのあと・アップロードの前、署名の設定を変えたときに使う。
---

# 目的

ビルドが正しい署名で作られているか(ストアに上げられる配布用の署名か、識別子が合っているか、証明書の期限が近くないか)を確かめる。確かめるのは公開の情報(証明書の主体・指紋・期限・プロビジョニングの種類)だけで、秘密の鍵は扱わない。

Kit の版: **0.4.1**

# 守ること

- **秘密を読まない・表示しない・送らない。** リポジトリ・手元にある `.p12`・`.p8`・`.jks`・`.keystore`・`.mobileprovision` のファイル、`credentials.json`、パスワードを開かない。鍵の書き出し・`eas credentials` での秘密の表示をしない
- ビルドの中の `embedded.mobileprovision` は、手順 2 で決めた欄だけを取り出す。端末の一覧(UDID)は数えるだけで、値を表示・記録しない
- 確かめるのは作ったビルドの成果物(IPA・AAB・APK)から読める公開の情報だけ
- 署名の設定を直さない。食い違いを見つけたら伝え、直すのは利用者(EAS のコンソール・Apple Developer・Play Console)
- 証明書の指紋など公開の値は記録してよい。シリアルの全量など不要な値は書かない

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id`・`store` の bundle ID・package name を読む
   - 確かめるビルドの成果物の場所を聞く(EAS のクラウドのビルドなら、利用者にダウンロードしてもらう)
2. **iOS(IPA)**
   - 一時ディレクトリ(`.app-business/signing/`)に展開し(`unzip -q <IPA> -d .app-business/signing/ipa`)、次を見る
   - `codesign -dvv <.app のパス>`: `Authority`(配布の証明書か)・`TeamIdentifier`・`Identifier`(bundle ID)
   - `security cms -D -i <.app>/embedded.mobileprovision` から、`ExpirationDate`・`TeamIdentifier`・`ProvisionedDevices` の有無(あれば Ad Hoc・開発用で、ストアには上げられない)・`Entitlements` の `aps-environment`(通知を使うなら `production`)だけを取り出す
   - 終わったら展開したものを消す(承認を得てから)
3. **Android(AAB・APK)**
   - AAB: `keytool -printcert -jarfile <AAB>`、APK: `apksigner verify --print-certs <APK>`(Android SDK の build-tools にある場合)。証明書の主体・SHA-256 の指紋・期限だけを控える
   - Play App Signing を使っていれば、ここで見えるのはアップロード鍵の証明書だと伝える。Play Console の「アプリの署名」に出るアップロード鍵の指紋と照らすのは利用者
4. **判定**
   - 表にして見せる: OS / 識別子が `app-business.yaml` と合うか / 配布の種類 / 証明書の主体・指紋 / 期限まで何日か / 問題
   - 期限が 30 日以内なら警告にする
5. **記録する**(承認を得てから)
   - `release/evidence/signing-<OS>-<ビルド番号>.md` に結果を書く
   - 提出パッケージがあり、そのビルドが確かめたビルドと同じなら(`get_release_status` のパッケージのビルドの版・ビルド番号で照らす)、`report_signing_check` を `connection_id`、`package_id`、`outcome`(問題が無ければ `passed`、あれば `failed`)、`evidence`(識別子・配布の種類・Team ID かアップロード鍵の指紋・期限・問題の有無。秘密の値は書かない)で呼ぶ。別のビルドなら報告せず、そのことを伝える
   - タスクから来たときは `report_task_result` の `evidence` に `kind: "other"` で同じ要約を入れる

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 開発用・Ad Hoc の署名だった | ストアに上げられないこと。EAS の `distribution: store` のプロファイルで作り直すこと |
| 識別子が違う | `app.json` か署名の設定の食い違い。直すのは利用者 |
| 道具(`apksigner` など)が無い | 代わりの道具(`keytool`)で見たこと、見られなかった項目 |
