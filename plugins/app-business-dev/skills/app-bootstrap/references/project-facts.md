# 調べるファイルと項目

ここに無いファイルは開かない。ここに無い項目は取り出さない。パスはすべて `project_root` からの相対にする(絶対パス・利用者名を書かない)。

## 読み取りの禁止(`.claude/settings.json` の `permissions.deny`)

調査の前に、次の規則を足す。

```json
[
  "Read(**/.env*)",
  "Read(**/*.jks)",
  "Read(**/*.keystore)",
  "Read(**/*.p8)",
  "Read(**/*.p12)",
  "Read(**/*.mobileprovision)",
  "Read(**/google-services.json)",
  "Read(**/GoogleService-Info.plist)"
]
```

## 有無だけを見るもの(中身を開かない)

名前の一覧(`ls -a`、`git ls-files`)で見る。`cat`・`head`・`grep` などで中身を表示しない。

| 対象 | 報告 |
|---|---|
| `.env`、`.env.*` | `presence.env_files`(true/false)。git の管理下にあるか(`git ls-files` で名前だけを見る)を `presence.env_files_tracked` に。管理下なら `warnings` に `env_file_tracked` |
| `google-services.json`、`GoogleService-Info.plist` | `presence.firebase_config`(`android`・`ios`) |
| `*.jks`、`*.keystore`、`*.p8`、`*.p12`、`*.mobileprovision` | git の管理下にあるか(`git ls-files` で名前だけを見る)を `presence.signing_material_tracked` に。管理下なら `warnings` に `signing_material_tracked` |

## 方式の判定と、版・識別子の読み取り元

| 方式(`framework`) | 判定 | 版・ビルド番号 | 識別子 |
|---|---|---|---|
| `expo` | `app.json` / `app.config.*` と、`package.json` の依存の `expo` | `expo.version`、`expo.ios.buildNumber`、`expo.android.versionCode` | `expo.ios.bundleIdentifier`、`expo.android.package` |
| `react-native` | `package.json` の依存の `react-native` と `ios/`・`android/` | 下のネイティブと同じ | 同左 |
| `capacitor` | `capacitor.config.*` | ネイティブと同じ | `appId`、ネイティブ |
| `flutter` | `pubspec.yaml` | `version: x.y.z+n`(`+` の前が版、後がビルド番号) | ネイティブと同じ |
| `unity` | `ProjectSettings/ProjectSettings.asset` | `bundleVersion`、`buildNumber`、`AndroidBundleVersionCode` | `applicationIdentifier` |
| `native-ios` | `*.xcodeproj/project.pbxproj` | `MARKETING_VERSION`、`CURRENT_PROJECT_VERSION` | アプリのターゲットの `PRODUCT_BUNDLE_IDENTIFIER` |
| `native-android` | `build.gradle` / `build.gradle.kts`(アプリのモジュール) | `versionName`、`versionCode` | `applicationId` |
| `unknown` | どれでもない | 不明 | 不明(Web で手入力) |

- `package.json` から読むのは依存の名前と版(`expo`・`react-native` など)と `scripts` の名前だけ
- `app.json` から読むのは上の表の欄だけ。`extra`・`hooks`・`updates` などは読まない
- `app.config.js` / `app.config.ts` のように、コードを実行しないと決まらない値は取り出さず、`unresolved` に `reason: "dynamic"` で書く(手元でコマンドを実行しない)
- 変数で書かれた Gradle の値、複数のターゲット・flavor は、見つかった候補を `unresolved` に `reason: "ambiguous"` と `candidates` で並べる。1つに決めない
- 複数の方式に当てはまるとき(Capacitor の中の Xcode など)は外側を `framework` にし、内側は `warnings` に `nested_framework` で残す
- 版・識別子をどのファイルから読んだかを `source` に書く(`app.json`、`ios/App.xcodeproj` のような相対パス)

## ビルド・アップロードの設定

| 見るもの | 取り出すもの |
|---|---|
| `eas.json` | `build` のプロファイル名、`submit` のプロファイル名、`submit.<名前>.android` の `track` と `releaseStatus`。**`env` やその他の欄は読まない** |
| `fastlane/Fastfile` | `lane :名前` の名前だけ |
| `.github/workflows/*.yml`、`codemagic.yaml`、`bitrise.yml` | ファイル名だけ(`ci`) |

- `upload_method`: `eas.json` に `submit` があれば `eas-submit`、無ければ `external`
- submit が製品版へ直接送る設定(`track: production`、または `releaseStatus: completed`)なら `warnings` に `submit_to_production`。設定は変えない

## テスト

- `package.json` の `scripts` の名前(`test`・`e2e` など)、jest・vitest の設定ファイル、`.maestro/`、Detox の設定、XCTest・Android のテストのディレクトリの**有無**を `tests.frameworks`・`tests.scripts` に
- 直近の結果は、標準の場所に JUnit 形式の結果ファイルがあるときだけ件数と日時を `tests.last_result` に。無ければ `null`
- **テストを実行しない**

## git

| 項目 | 取り方 |
|---|---|
| `git.remote` | `git remote get-url origin`。`user:pass@` やトークンを取り除き、クエリを付けない。無ければ `null` |
| `git.default_branch` | `git symbolic-ref --short refs/remotes/origin/HEAD` の `origin/` の後。分からなければ今のブランチ |
| `git.head` | `git rev-parse --short HEAD` |
| `git.dirty` | `git status --porcelain` に出力があるか |
| `project.project_root` | リポジトリの根からの相対パス(`git rev-parse --show-prefix`、根なら `.`) |
