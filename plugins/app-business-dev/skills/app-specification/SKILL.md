---
name: app-specification
description: 確定した企画や開発タスクから、このアプリの要件・設計・機能カタログ(docs/requirements.md・docs/architecture.md・docs/feature-catalog.yaml)を書き起こす・直す。実装の前、企画が変わったとき、機能カタログを最新にしたいときに使う。
---

# 目的

App Business OS で確定した企画(アプリの `plan`)と、着手する開発タスクを根拠に、リポジトリの仕様の文書を現在の形に直す。機能カタログはマーケティングが掲載文章・規約を書くときの事実になるので、実装済み・未実装を正しく分ける。

Kit の版: **0.4.1**

# 守ること

- 根拠は確定した企画(`get_strategy` の `approved`)とタスクの受け入れ条件だけ。作業中の版(`open`)は「下書き」と明記して扱い、確定版として書かない。書かれていないことを決めない。決められない点は「要確認」として一覧にし、利用者に返す
- 機能カタログには **実装済みの機能だけ** を「提供中」にする。計画中の機能は `未実装` に分け、掲載に使えないことが分かるようにする
- 秘密の値・個人情報・実在の利用者のデータを書かない。`.env*`・鍵のファイルを開かない
- 既存の文書は、利用者が書いた部分を黙って消さない。書き換える節を見せて承認を得てから書く
- コミット・push をしない(利用者が行う)

# 手順

1. **事前点検**
   - `app-business.yaml` を読み、`connection_id`・`app_id` を控える。無ければ `/app-business-dev:app-bootstrap` で接続するよう伝えて止める
2. **根拠を集める**
   - `get_strategy` を `connection_id`、`scope_kind: "app"`、`scope_id: <app_id>`、`doc_kind: "plan"` で呼ぶ。`approved` が無ければ「確定した企画がありません」と伝え、作業中の版を下書きとして使ってよいか聞く
   - タスクから始めるときは `get_task`(`task_id`、`connection_id`)で中身・受け入れ条件・依存先を読む。取り掛かるなら `claim_task`(`connection_id`、`task_id`、`revision`、`skill_version: "app-specification@0.4.1"`)で `run_id` を受け取る
   - リポジトリの `docs/`(`product-brief.md`・`requirements.md`・`architecture.md`・`feature-catalog.yaml`)と、必要なソースを読む
3. **差分を作る**
   - 企画・タスクと今の文書・実装の食い違いを表にする(項目 / 企画・タスク / 今の文書 / 今の実装)
   - 直す文書ごとに、書き換える節の案を見せる
4. **書く**(承認を得てから)
   - `docs/product-brief.md`: 確定した企画の要約と、その版(`version_id`)・確定日。SaaS が正本で、これは参照の写しだと書く
   - `docs/requirements.md`・`docs/architecture.md`: 受け入れ条件を満たすための要件と方式
   - `docs/feature-catalog.yaml`: 下の形で、機能ごとに1件
5. **機能カタログを報告する**(利用者が望んだとき)
   - `get_project_reports`(`connection_id`)で、最新の事実の報告(`facts.revision`)と下書きの報告(`draft`)を読む。事実の報告が無ければ `/app-business-dev:app-bootstrap` の報告を先に行う
   - 下書きの報告は最新の1件だけが読まれるので、前の下書きにある` `data_inventory` `も一緒に送る(`docs/data-inventory.yaml` があればその中身、無ければ前の下書きの値)
   - `expected_revision` には、読んだ報告の版のうち大きいほう(事実と下書きの版は接続ごとに通しの番号)を渡す。版の競合なら読み直してやり直す
   - `report_project_status` を `kind: "draft"` で送る。`body: { schema_version: 1, reported_by: "agent", based_on_revision: <facts.revision>, feature_catalog: [...], data_inventory: [...] }`
   - 送る JSON をそのまま見せて承認を得る
6. **タスクの報告**(手順 2 で取り掛かったとき)
   - `report_task_result` を `connection_id`、`run_id`、`outcome`、`summary`、`not_done`(決められなかった点と理由)、`evidence`(書いた文書のパスと、コミットしたなら SHA)、`idempotency_key` で送る

## `feature-catalog.yaml` の形

```yaml
schema_version: 1
features:
  - id: habit-reminder          # 英小文字とハイフン。変えない
    name: 習慣のリマインダー
    description: 決めた時刻に通知で知らせる
    status: available           # available(提供中)/ planned(未実装)/ removed(廃止)
    since_version: 1.2.0        # 提供を始めた版(未実装なら null)
    conditions: 通知の許可が要る # 利用条件(有料・地域・OS など)。無ければ null
    not_implemented: []         # 一部だけ未実装のこと
```

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 確定した企画が無い | 作業中の版を下書きとして使うか、マーケティングのプロジェクトで企画を確定してもらうか |
| `claim_task` が競合・依存先が未完了で断られた | `next_step` のとおり。何も書いていないこと |
| 下書きの報告が「元にした事実の報告がない」で断られた | 先に `/app-business-dev:app-bootstrap` で事実の報告を送ること |
| `report_task_result` が通信で失敗した | 同じ `idempotency_key` で送り直せること(`/app-business-dev:app-business-sync`) |
