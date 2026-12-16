---
name: app-review-fix
description: ストアの審査で断られたときの指摘を App Business OS に登録し、担当ごとの対応のタスクを作り、開発の担当の分を直して確かめ直す。審査の指摘(リジェクト)を受けたとき、指摘の対応のタスクに取り掛かるときに使う。
---

# 目的

審査の指摘を記録し、開発・マーケティング・利用者の担当に分けて対応を進める。開発の担当の分は直して確かめ直し、新しいビルドと提出パッケージにつなげる。再申請は利用者が Web で行う。

Kit の版: **0.4.1**

# 守ること

- 指摘の本文はストアから取り込めない。利用者がストアの画面・メールで見た内容を聞いて登録する。審査用のログイン情報・パスワードなどの秘密を書かない
- 担当を勝手に決めない。分け方の案を見せて利用者に決めてもらう(掲載文章・画像はマーケティング、ストアの申告・審査用のアクセスは利用者)
- 審査への返信・再申請・申し立てはしない。利用者が公式のコンソールで行う(行ったら記録だけを `record_manual_store_action` で残せる)
- 指摘の状態(直した・閉じた)を動かすのは利用者(Web)

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` を読む
   - `list_releases` で対象のリリースを決め、`get_review_issues`(`release_id`、`connection_id`)で登録済みの指摘を見る(同じ指摘を二重に登録しない)
2. **指摘を登録する**(まだ無いとき)
   - 利用者から、指摘の内容・ガイドラインの番号・受けた日時を聞く
   - 種類を選ぶ: `crash_bug`・`metadata`・`screenshots`・`iap`・`privacy`・`legal`・`design`・`other`
   - 送る内容を見せて承認を得てから、`register_review_issue` を `connection_id`、`release_id`、`category`、`guideline`、`summary`、`received_at`(タイムゾーン付き)、`external_ref`(分かれば)、`idempotency_key` で送る
   - 準備完了のリリースは準備中に戻ると伝える
3. **対応のタスクを作る**
   - 担当ごとの対応の案(何を直すか・受け入れ条件)を見せ、利用者が決めた担当ごとに `create_review_task` を `connection_id`、`issue_id`、`owner_role`(`developer` / `marketing` / `owner`)、`title`、`acceptance_criteria`、`idempotency_key` で呼ぶ
   - タスクは下書きで、利用者が Web で着手可にすると伝える
4. **開発の担当の分を直す**(タスクが着手可になったら)
   - `/app-business-dev:expo-development` の流れで、`get_task`・`claim_task`(`skill_version: "app-review-fix@0.4.1"`)・実装・`report_task_result` を行う
   - 指摘の再現と直ったことを確かめる: `/app-business-dev:app-quality-check`、`/app-business-dev:ios-simulator-test`
5. **確かめ直して出し直す準備**
   - 版・ビルド番号を上げるかを利用者と決め、`/app-business-dev:app-build` → 利用者の指示で `/app-business-dev:app-binary-upload` → 実機での確認
   - 新しい提出パッケージは `/app-business-dev:app-release-prepare` の手順 6 で作る。再申請・指摘を閉じるのは利用者が Web で行う

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 指摘が閉じていてタスクを足せない | 同じ指摘がまた来たなら、新しく登録すること |
| 担当が決まらない | 決めるのは利用者。決まるまでタスクを作っていないこと |
| 直しても再現する | `partial`・`failed` で報告し、タスクが `blocked` になること |
