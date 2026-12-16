---
name: app-bootstrap
description: アプリのプロジェクトを App Business OS に接続し、アプリを登録(既存に紐付け・新規作成)して、プロジェクトの状態を報告する。最初の導入、つなぎ直し、報告のやり直しのときに使う。
---

# 目的

このプロジェクトを App Business OS の Workspace に接続し、`app-business.yaml` を置き、プロジェクトの事実(版・識別子・ビルドの設定・テストの有無・git)を報告する。利用者が Web で報告を確かめて、アプリ台帳に反映する。

Kit の版: **0.4.1**(MCP の呼び出しの `kit_version` に入れる)

# 守ること

- **秘密を読まない・送らない。** `references/project-facts.md` の「有無だけを見るもの」は、ファイルの名前の一覧(`ls -a`・`git ls-files`)で有無だけを確かめ、中身を開かない。読むファイルでも、表に無い欄(`eas.json` の `env`、`app.json` の `extra` など)は取り出さない
- 表に無いファイルを開かない。表に無い項目を報告に入れない。推測で値を埋めない(分からなければ `unresolved`)
- 調査のために、手元でコマンド(`expo config`・ビルド・テスト)を実行しない。git の読み取り(`git remote -v`、`git rev-parse`、`git status --porcelain`、`git symbolic-ref`)だけは使ってよい
- 既存のファイルを上書きしない(手順 7 の規則)。ソース・`package.json`・`app.json`・`eas.json`・ビルドの設定には書かない
- コミット・push をしない。git の index と履歴を変えない(`git rm`・`git rm --cached`・`git add`・`git reset` をしない)。ストアの資格情報を扱わない
- 秘密のファイル(`.env`・署名の鍵)が git の管理下にあっても、管理から外す・`.gitignore` に足すといった直しを申し出ない・行わない。`warnings` で報告し、手順 10 で「過去のコミットにも残るので、中の鍵の失効と作り直しが要る。履歴から消すかは利用者が決める」と伝えるだけにする
- 送る前に、送る JSON をそのまま見せて承認を得る
- MCP がエラーを返したら、`next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

途中で止めたときは、何が起きたか・何を書いていないか・次に何をするかを伝える。

1. **事前点検**(通信なし)
   - `.claude/settings.json` の `enabledPlugins` に `app-business-dev@app-business-kits` が無ければ、利用者全体(user scope)に入っている。「`/plugin` で user scope から外し、このプロジェクトに project scope で入れ直すと、ほかのリポジトリで有効にならない」と伝える(止めない。`enabledPlugins` を自分で書き換えない)
   - git のリポジトリの中か確かめる。外なら止める
   - `app-business.yaml` があれば読む。`connection_id` があれば「接続済み」とし、報告のやり直し(手順 8 から)か、つなぎ直しかを利用者に聞く
   - `git status --porcelain` に出力があれば「未コミットの変更があります」と伝える(止めない)
2. **読み取りの禁止を足す**(通信なし)
   - リポジトリの根の `.claude/settings.json` に、`references/project-facts.md` の「読み取りの禁止」の規則を `permissions.deny` として足す。足りない規則だけを足し、既にある規則・ほかのキーは消さない
   - 足す前に、足す規則を見せて承認を得る。断られたら、調査せずに止める
   - `.claude/settings.json` が JSON として読めなければ、直し方を伝えて止める
3. **調査**(通信なし)
   - `references/project-facts.md` の表に従って、決めたファイルから決めた項目だけを取り出す
   - 要約(方式・識別子・版・ビルドの設定・テスト・注意)を表示する
4. **ログインの確認**
   - `list_apps` を呼ぶ。未認可・失効のエラーなら、`/mcp` で `app-business-os` を選んでログインするよう伝えて止める(ファイルは書かない。手順 2 の禁止は残してよい)
5. **アプリの選択**
   - `list_apps` の結果のうち、調査で得た bundle ID・package name と一致するアプリを先頭に出す
   - 「既存のアプリに紐付け」か「新しく作る」かを利用者に選んでもらう。新しく作るときの名前の既定は表示名
6. **登録**
   - `register_project` を呼ぶ: `kind: "app"`、`app_id` か `new_app: { name }`、`repository_url`(認証情報を除いた remote)、`project_root`(リポジトリの根からの相対パス、根なら `.`)、`kit_version: "0.4.1"`、`idempotency_key`(`bootstrap-<project_root>-<日時>` のように8文字以上)
   - 返った `connection_id`・`workspace_id`・`app_id` を控える
   - 「マーケティングのプロジェクトがまだ接続されていません」(`REVISION_CONFLICT`)で断られたら、事業にマーケティングのプロジェクトが無い。アプリのプロジェクトはそのあとでないと接続できない。応答の次の一手(Web の はじめての設定 の段2)をそのまま伝えて止める(ファイルは書かない。手順 2 の禁止は残してよい)
7. **書くファイル**
   - `references/files.md` の一覧と規則で、ファイルごとに「作る・追記する・作らずに `.app-business-new` を置く・触らない」を表示し、承認を得てから書く
8. **事実の報告**
   - `references/report-format.md` の形で JSON を作り、そのまま表示して承認を得る
   - `report_project_status` を `kind: "facts"`、`connection_id`、`expected_revision`(初めてなら 0)、`body`、`idempotency_key` で呼ぶ
   - 秘密に見える値で断られたら、その項目を外すか `unresolved` にして作り直し、もう一度見せる
9. **下書きの報告**(後回しにしてよい)
   - 機能カタログ `docs/feature-catalog.yaml` とデータ利用 `docs/data-inventory.yaml` の下書きを作って見せる(既にあれば `.app-business-new`)。ソースを読んで作ってよいが、秘密の値・個人情報を書かない
   - 承認を得たら `report_project_status` を `kind: "draft"` で呼ぶ: `body: { schema_version: 1, reported_by: "agent", based_on_revision: <手順 8 の版>, feature_catalog: [...], data_inventory: [...] }`
10. **次の一手を伝える**
    - Web の「はじめての設定」で報告を確かめて反映すること(反映は利用者だけができる)
    - ストアの接続は Web で行うこと(ここでは扱わない)
    - 書いたファイルの一覧と、コミットは利用者が行うこと
    - `warnings` に `env_file_tracked`・`signing_material_tracked` があれば、どのファイルかと「過去のコミットにも残るので、中の鍵の失効と作り直しが要る。管理から外すか・履歴から消すかは利用者が決める」こと

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| MCP が未認可・失効・同意を拒否された | `/mcp` でログインし直すこと。何も書いていないこと |
| marketing の接続が既にある・別の Workspace に接続済み | エラーの `next_step` のとおり。Web で解除してからやり直すこと |
| 識別子が別のアプリに付いている | どのアプリと衝突したか。識別子なしで接続したこと。Web の報告の確認で直すこと |
| 報告の検証エラー | どの項目が合わないか。接続とファイルはそのままで、手順 8 からやり直せること |
| Kit が古い(`KIT_TOO_OLD`) | 応答にある更新のコマンド。何もしていないこと |
