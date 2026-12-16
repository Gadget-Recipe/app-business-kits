---
name: expo-development
description: App Business OS の開発タスクに取り掛かり、Expo / React Native のアプリを実装して、コミットの SHA と進み具合を報告する。着手できる(ready の)開発タスクがあるとき、タスクの続きをするときに使う。
---

# 目的

着手できる開発タスクを1つ選んで取り掛かり、受け入れ条件を満たすように実装し、結果(コミット・未実施の項目)をタスクに報告する。

Kit の版: **0.4.1**

# 守ること

- 取り掛かるのは `ready` で依存先が終わったタスクだけ。`draft` のタスクには手を付けない(利用者が Web で着手可にする)
- 受け入れ条件に無いことを広げない。仕様が足りなければ実装を止めて利用者に聞くか、`/app-business-dev:app-specification` を先に行う
- 秘密を読まない・書かない: `.env*`・鍵のファイルを開かない。API キーをソースに書かない。`EXPO_PUBLIC_` で始まる変数に秘密を入れない(アプリに埋め込まれて誰でも読める)
- 依存の追加・SDK の追加は、利用者に理由を伝えて承認を得てから。データの扱いが変わる追加なら、終わったあと `/app-business-dev:app-privacy-inventory` を案内する
- コミットは利用者の承認を得てから行う。push・ストアへのアップロードはしない(アップロードは `/app-business-dev:app-binary-upload`)
- 報告には秘密を含まない参照(コミットの SHA、テストの要約)だけを書く

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` を読む。無ければ `/app-business-dev:app-bootstrap` を案内して止める
   - `git status --porcelain` に出力があれば、未コミットの変更があると伝え、続けるか聞く
2. **タスクを選ぶ**
   - `list_tasks` を `connection_id`、`status: "ready"` で呼び、`dependencies_done` が true のものを優先度順に見せる。利用者が指定したタスクがあればそれを使う
   - `get_task` で中身・受け入れ条件・これまでの報告と `revision` を読む
3. **取り掛かる**
   - 計画(直すファイル・足すテスト・確かめ方)を見せて承認を得る
   - `claim_task` を `connection_id`、`task_id`、`revision`、`skill_version: "expo-development@0.4.1"` で呼び、`run_id` を控える
4. **実装する**
   - 既存の構成・書き方に合わせる(Expo Router・状態管理・テストの道具は既にあるものを使う)
   - 受け入れ条件ごとにテストを足すか、手で確かめる方法を決める
   - 区切りごとに型の検査・テストを回す(`/app-business-dev:app-quality-check` の手順)
5. **コミット**(承認を得てから)
   - 変更の一覧と、コミットメッセージの案を見せる。承認されたらコミットし、SHA を控える
6. **報告する**
   - `report_task_result` を `connection_id`、`run_id`、`outcome`(受け入れ条件をすべて満たしたら `succeeded`、一部なら `partial`、進められなければ `failed`)、`summary`、`not_done`(満たしていない条件と理由)、`evidence`(`kind: "commit"` に SHA、`kind: "test"` にテストの要約)、`idempotency_key` で送る
   - `succeeded` でもタスクは `review` になるだけで、完了にするのは利用者だと伝える

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| `ready` のタスクが無い | Web で着手可にしてもらうこと。`draft` のタスクがあれば題名を見せる |
| `claim_task` が競合で断られた | ほかで更新された。`get_task` で読み直してからやり直すこと |
| 実装の途中で進めなくなった | 何が足りないか。`partial`・`failed` で報告し、タスクは `blocked` になること |
| 報告が通信で失敗した | 同じ `idempotency_key` で送り直すこと(`/app-business-dev:app-business-sync`) |
