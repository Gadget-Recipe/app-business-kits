---
name: marketing-bootstrap
description: マーケティングのプロジェクトを App Business OS の Workspace に接続し、作業のフォルダと設定を用意する。最初の導入とつなぎ直しのときに使う。Workspace に1つだけ。
---

# 目的

このディレクトリを Workspace のマーケティングのプロジェクトとして接続し、`app-business.yaml` と作業のフォルダを置いて、対象アプリの一覧を確かめる。戦略・施策・素材・効果検証・ナレッジの Skills は、この接続の `connection_id` を付けて MCP を呼ぶ。

Kit の版: **0.4.1**(MCP の呼び出しの `kit_version` に入れる)

# 守ること

- 秘密を読まない・送らない。`.env*` などの秘密のファイルは開かない(手順 2 で読み取りを禁じる)
- 既存のファイルを上書きしない(違う中身があれば `<名前>.app-business-new` を置く)
- コミット・push をしない。SNS・ホスト・ストアの資格情報を扱わない
- マーケティングの接続は Workspace に1つ。既にあれば止めて、Web で置き換えるよう伝える
- MCP がエラーを返したら、`next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **事前点検**(通信なし)
   - `.claude/settings.json` の `enabledPlugins` に `app-business-marketing@app-business-kits` が無ければ、利用者全体(user scope)に入っている。「`/plugin` で user scope から外し、このプロジェクトに project scope で入れ直すと、ほかのリポジトリで有効にならない」と伝える(止めない。`enabledPlugins` を自分で書き換えない)
   - git のリポジトリの中か確かめる。外なら、`git init` するかを利用者に聞く(勝手にしない)
   - `app-business.yaml` があれば読む。`connection_id` があれば接続済みとし、つなぎ直すかを聞く
2. **読み取りの禁止を足す**(通信なし)
   - リポジトリの根の `.claude/settings.json` の `permissions.deny` に、`Read(**/.env*)`、`Read(**/*.p8)`、`Read(**/*.p12)`、`Read(**/*.pem)` を足す。`extraKnownMarketplaces` が無ければ `"extraKnownMarketplaces": { "app-business-kits": { "source": { "source": "github", "repo": "Gadget-Recipe/app-business-kits" } } }` も足す。足りない規則だけを足し、既にある規則・ほかのキーは消さない。足す前に見せて承認を得る
3. **ログインの確認**
   - `list_apps` を呼ぶ。未認可・失効のエラーなら、`/mcp` で `app-business-os` を選んでログインするよう伝えて止める
4. **登録**
   - `register_project` を呼ぶ: `kind: "marketing"`、`repository_url`(認証情報を除いた remote。無ければ省く)、`project_root`(リポジトリの根からの相対パス、根なら `.`。絶対パスは断られる)、`kit_version: "0.4.1"`、`idempotency_key`(8文字以上)
   - 返った `connection_id`・`workspace_id` を控える。既にマーケティングの接続があると断られたら、`next_step` を伝えて止める
5. **書くファイル**
   - 次をファイルごとに「作る・追記する・`.app-business-new` を置く・触らない」で表示し、承認を得てから書く

   | ファイル | 中身 |
   |---|---|
   | `app-business.yaml` | `schema_version: 1`、`workspace_id`、`connection_id`、`project_kind: marketing`、`repository_url`、`kit_version: 0.4.1` |
   | フォルダ | `portfolio/`、`research/sources/`、`products/`、`campaigns/`、`analytics/`、`knowledge/`、`brand/`(空なら `.gitkeep`) |
   | `CLAUDE.md` | `<!-- app-business-os:begin -->` 〜 `<!-- app-business-os:end -->` の節(下)。無ければ末尾に足す |
   | `.gitignore` | `.app-business/`、`.env*` |

   `products/<app_id>/` は、施策や素材の作業を始めるときに、その Skill が作る。

6. **確かめる**
   - `list_apps` と `list_app_groups` の結果を表にして見せる(アプリ名・状態・グループ)
   - `get_strategy`(`scope_kind: "workspace"`、`doc_kind: "strategy"`)で全体の戦略の確定版があるかを見る
7. **次の一手を伝える**
   - 案内する Skill は、いま入っている Kit にあるもの(`/app-business-marketing:` で始まる Skill の一覧)だけにする。まだ無い Skill の名前を出さない
   - 全体の戦略が無ければ、MCP の `save_strategy_draft`(`scope_kind: "workspace"`、`doc_kind: "strategy"`)で下書きを作れること。下書きがあれば、作り直さずにそれを仕上げること
   - 承認・確定は Web で利用者が行うこと
   - 書いたファイルの一覧と、コミットは利用者が行うこと

## `CLAUDE.md` に足す節

```markdown
<!-- app-business-os:begin -->
## App Business OS(マーケティング)

- このプロジェクトは App Business OS のマーケティングのプロジェクトとして接続している(`app-business.yaml`)。業務の操作は Marketing Kit の Skills(`/app-business-marketing:<Skill>`)と MCP サーバー `app-business-os` で行う
- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける
- 戦略・施策・知見の確定、評価計画の登録は Web で利用者が行う。ここでは下書きまで
- ストアへの直接の更新・申請・公開はしない。SNS・ホストの資格情報をこのリポジトリと会話に置かない
- 販売実績の全量・個人情報を git に保存しない
<!-- app-business-os:end -->
```
