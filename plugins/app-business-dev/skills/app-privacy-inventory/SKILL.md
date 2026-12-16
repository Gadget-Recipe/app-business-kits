---
name: app-privacy-inventory
description: アプリが使う SDK・権限・集めるデータ・目的・保存先・第三者への提供を調べて docs/data-inventory.yaml を最新にし、App Business OS に下書きとして報告する。SDK・権限・データの扱いを変えたとき、プライバシーの申告や規約を書く前に使う。
---

# 目的

データの利用の実態(SDK・権限・データの種類・目的・保存先・第三者への提供)をリポジトリから調べ、マーケティングが規約・プライバシーポリシーを書き、利用者がストアのプライバシーの申告をするときの根拠にする。

Kit の版: **0.4.1**

# 守ること

- 調べるのはソース・`package.json`・`app.json`(`plugins`・`ios.infoPlist`・`android.permissions` の欄)・ネイティブの設定(`Info.plist` の `UsageDescription`、`AndroidManifest.xml` の `uses-permission`)だけ。`.env*`・鍵・`google-services.json`・`GoogleService-Info.plist` の中身を開かない(有無だけ)
- 確かめられないこと(SDK が実際に何を送るか、サーバー側の保存期間)は推測で埋めず、`check: needs_confirmation` にして理由を書く。SDK の公式の説明を根拠にしたら、その URL を書く
- 申告を決めるのは利用者。ここでは事実の一覧と要確認の点を出すだけで、ストアの申告の答えを決めない
- 既存の `docs/data-inventory.yaml` を黙って上書きしない。差分を見せて承認を得る
- コミットしない

# 手順

1. **事前点検**
   - `app-business.yaml` から `connection_id`・`app_id` と `paths.privacy_inventory`(既定 `docs/data-inventory.yaml`)を読む
2. **調べる**
   - 依存(`package.json`)から、データを集める・送る SDK(分析・広告・クラッシュの報告・課金・認証・通知・位置)を挙げる
   - 権限(カメラ・写真・位置・通知・連絡先・トラッキング(ATT)など)を設定とソースから挙げる
   - ソースで、端末の外に送るデータ(API の呼び出し・保存先)と、端末の中だけに置くデータを分ける
3. **一覧を作る**(下の形)
   - 前回の一覧との差分(足した・消した・変わった)を表にして見せる
4. **書く**(承認を得てから)
   - `docs/data-inventory.yaml` に書く
5. **報告する**(承認を得てから)
   - `get_project_reports`(`connection_id`)で、最新の事実の報告(`facts.revision`)と下書きの報告(`draft`)を読む。事実の報告が無ければ `/app-business-dev:app-bootstrap` の報告を先に行う
   - 下書きの報告は最新の1件だけが読まれるので、前の下書きにある` `feature_catalog` `も一緒に送る(`docs/feature-catalog.yaml` があればその中身、無ければ前の下書きの値)
   - `expected_revision` には、読んだ報告の版のうち大きいほう(事実と下書きの版は接続ごとに通しの番号)を渡す。版の競合なら読み直してやり直す
   - `report_project_status` を `kind: "draft"` で送る。`body: { schema_version: 1, reported_by: "agent", based_on_revision: <facts.revision>, feature_catalog: [...], data_inventory: [...] }`
   - 送る JSON をそのまま見せる
6. **マーケティングに知らせる**(差分があったとき)
   - 規約・プライバシーポリシー・ストアの申告の見直しが要ることを、`create_task` で下書きのタスクにする(`connection_id`、`title`、`kind: "other"`、`owner_role: "marketing"`、`app_id`、`description` に差分の要約、`idempotency_key`)。作るかは利用者に聞く
   - ストアの申告(App Privacy・データ セーフティ)は、利用者がコンソールで行うと伝える

## `data-inventory.yaml` の形

```yaml
schema_version: 1
items:
  - id: crash-reports
    source: sdk                  # sdk / app(自前のコード) / os(権限)
    name: Sentry                 # SDK・権限の名前
    data_types: [crash_logs, device_id]
    purpose: 不具合の調査
    leaves_device: true          # 端末の外に送るか
    destination: Sentry(米国)   # 送り先・保存先
    third_party: true            # 第三者への提供か
    linked_to_user: false
    tracking: false              # 他社のデータと結び付けた追跡に使うか
    check: confirmed             # confirmed / needs_confirmation
    note: 公式の説明 https://...  # 根拠・要確認の理由
```

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 下書きの報告が「元にした事実の報告がない」で断られた | 先に `/app-business-dev:app-bootstrap` で事実の報告を送ること |
| 秘密に見える値で断られた | どの項目か。値を外して送り直すこと |
| SDK の挙動が分からない | `needs_confirmation` にした項目の一覧。公式の説明で確かめるのは利用者 |
