---
name: app-quality-check
description: プロジェクトにある型の検査・Lint・テストを実行し、対象のコミットと結果(失敗の理由・未実施の理由)を記録する。実装を終えたとき、提出パッケージの品質のチェックを付けるときに使う。
---

# 目的

対象のコミットで、プロジェクトが持つ品質の確かめ(型・Lint・テスト)を回し、結果を残す。提出パッケージがあれば、その品質のチェック(`quality`)に合格・不合格を付ける。

Kit の版: **0.4.1**

# 守ること

- 実行するのは **プロジェクトに既にあるコマンドだけ**(`package.json` の `scripts`、`tsc`、プロジェクトのテストの道具)。新しい道具を入れない・設定を書き換えない。初めて実行するコマンドは、見せて承認を得る
- 失敗・未実施を合格にしない。飛ばしたテスト(skip)は数と理由を書く
- 作業ツリーに未コミットの変更があれば、結果が対象のコミットのものにならないことを伝える。合格を付けるのは、変更の無い状態で回した結果だけ
- 結果の要約・記録に秘密の値を書かない(テストのログに環境変数が出ていれば、その行を除く)
- チェックで付けられるのは品質(`quality`)だけ。ほかのチェック・準備完了は利用者が Web で付ける

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` を読む
   - `git rev-parse HEAD` で対象のコミット、`git status --porcelain` で変更の有無を見る
2. **何を回すか決める**
   - `package.json` の `scripts` から、型の検査(`typecheck`・`tsc --noEmit`)・Lint(`lint`)・テスト(`test`)を選んで見せる。無いものは「無い」と記録する(未実施の理由: プロジェクトに無い)
3. **実行する**
   - 1つずつ実行し、合否・件数(合格・失敗・飛ばし)・かかった時間を控える
   - 失敗したら、失敗したテストの名前と原因の見立てをまとめる。直すかは利用者に聞く(直すなら `/app-business-dev:expo-development` の流れで)
4. **記録を残す**
   - 結果を `release/evidence/quality-<コミットの短い SHA>.md` に書く(コミット・日時・コマンド・件数・失敗の要約・未実施と理由)。承認を得てから書く
   - 利用者が望めば、その文書を成果物として上げる: `prepare_artifact_upload`(`type: "test_report"`、`mime: "text/markdown"`、`name: "quality/<版>/<短い SHA>.md"`、`commit_sha`、`size`・`sha256` は `shasum -a 256` で計る)→ 返った `upload.url` に `upload.headers` を付けて `curl -X PUT --data-binary @<ファイル>` → `register_artifact`
5. **品質のチェックに付ける**(提出パッケージがあるとき)
   - `list_releases`・`get_release_status` で対象のリリースと有効なパッケージ(`package_id`)を確かめる。パッケージのビルドのコミットと、回したコミットが同じか照らす。違えば付けない
   - `report_test_result` を `connection_id`、`package_id`、`outcome`(`passed` / `failed`)、`evidence`(回したコマンドと件数の要約、記録の場所)で送る
6. **タスクの報告**(タスクから来たとき)
   - `report_task_result` の `evidence` に `kind: "test"` で要約を入れる

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| テストの道具が入っていない(`node_modules` が無いなど) | 依存のインストールが要ること。実行は利用者の承認を得てから |
| コミットとパッケージのビルドが合わない | 品質のチェックを付けなかったこと。ビルドのコミットで回し直すこと |
| `report_test_result` で `passed` に証跡が無いと断られた | `evidence` を足して送り直すこと |
