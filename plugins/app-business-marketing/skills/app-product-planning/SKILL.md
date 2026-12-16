---
name: app-product-planning
description: 新しいアプリや大きな改訂の企画(対象の顧客・競合・価格・作るもの)の下書きを作ってレビューに出し、確定した企画から開発タスクの下書きを作る。企画を立てるとき、価格やターゲットを見直すときに使う。
---

# 目的

アプリの企画(`scope_kind: "app"`、`doc_kind: "plan"`)を下書き → レビュー待ちまで進める。利用者が Web で確定したら、開発のプロジェクトが取り掛かれるよう、タスクの下書きを作る(詳細設計「企画・戦略」§1、「タスク」)。

Kit の版: **0.4.1**

# 守ること

- 下書きまで。企画の確定、タスクを `ready` にするのは利用者が Web で行う
- 企画はアプリの単位。まだアプリが台帳に無ければ、利用者に Web でアプリを登録してもらう(このプロジェクトからは作らない)
- 価格・数字は、利用者の判断か出典のあるものだけ。推測は「推測」と書く
- 確定していない企画から開発タスクを作らない
- 本文に秘密の値・個人情報を書かない
- MCP がエラーを返したら、`next_step` をそのまま利用者に伝える

# 手順

1. **前提の確認**
   - `app-business.yaml` の `connection_id` を読む。無ければ `/app-business-marketing:marketing-bootstrap` を先に行うよう伝えて止める
   - `list_apps` で対象のアプリを選ぶ。無ければ、Web でアプリを登録してもらって止める
2. **材料を読む**
   - `get_strategy`(`scope_kind: "app"`、`scope_id`、`doc_kind: "plan"`)で企画の確定版・作業中の版を見る。全体の戦略(`scope_kind: "workspace"`)も読み、優先順位と合っているか確かめる
   - `research/` の調査、`search_knowledge` と `get_knowledge_candidates`(`app_id`)の知見
3. **作業版を書く**(`products/<app_id>/positioning.md` と企画の本文)
   - 対象の顧客と困りごと、使う場面、競合と違い、価格(有料アプリの価格・アプリ内課金・定期購入のどれか、その理由)、最初の版で作るもの・作らないもの、成功の目安(指標と期間)、確かめていない前提
   - 根拠ごとに出典か知見の ID を付ける
4. **下書きを登録する**
   - 中身を見せて承認を得る
   - `save_strategy_draft`: `scope_kind: "app"`、`scope_id: <app_id>`、`doc_kind: "plan"`、`title`、`summary`、`body`、`source_ref`、`idempotency_key`(書き換えなら `expected_revision`)
   - 利用者が望めば `submit_strategy_for_review`(`version_id`、`expected_revision`)
5. **確定した企画から開発タスクの下書きを作る**(利用者が頼んだときだけ)
   - `get_strategy` で確定版(`approved`)があることを確かめる。無ければ作らない
   - 作るタスクの一覧(題・受け入れ条件・優先度・依存)を見せて承認を得る
   - `create_task`: `kind: "development"`、`owner_role: "developer"`、`app_id`、`title`、`description`(企画の版を書く)、`acceptance_criteria`、`priority`、`depends_on`、`idempotency_key`。下書きで作られ、利用者が Web で `ready` にする
6. **次の一手を伝える**
   - Web で企画を確定・差し戻すこと、タスクを `ready` にすること
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| アプリが台帳に無い | Web でアプリを登録してから、もう一度実行する |
| 企画が確定していない | タスクは作らず、Web での確定を待つ |
| `REVISION_CONFLICT` | `get_strategy` で読み直し、差分を見せてからやり直す |
