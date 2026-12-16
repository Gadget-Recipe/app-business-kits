# 書くファイルと、上書きしない規則

## 書くもの

| ファイル | 中身 |
|---|---|
| `app-business.yaml`(`project_root` に置く) | 下の例。トークンを含めない |
| `.claude/settings.json`(リポジトリの根) | `enabledPlugins`(project scope の `/plugin install` が書く)、`extraKnownMarketplaces`(無ければ `"extraKnownMarketplaces": { "app-business-kits": { "source": { "source": "github", "repo": "Gadget-Recipe/app-business-kits" } } }` を足す。別の環境でもマーケットプレイスが分かるように)、`permissions.deny`(手順 2 で足したもの) |
| `CLAUDE.md`(リポジトリの根) | 印で囲んだ短い節を末尾に足す(下の例) |
| `.gitignore` | `.app-business/` を足す(それ以外の行は足さない。秘密のファイルの行も足さない) |
| `docs/feature-catalog.yaml`・`docs/data-inventory.yaml` | 手順 9 の下書き |

## 規則

| 状態 | 動き |
|---|---|
| 無い | 作る |
| 同じ中身がある | 何もしない |
| 違う中身がある | 元のファイルに触らず、`<名前>.app-business-new` を置いて一覧に出す |
| `CLAUDE.md` | `<!-- app-business-os:begin -->` 〜 `<!-- app-business-os:end -->` の中だけを書く。無ければ末尾に足す |
| `.claude/settings.json` | JSON として読み、足りないキーだけを足す。配列(`permissions.deny`)は足りない要素だけを足す。同じキーに違う値があれば足さずに衝突として出す |
| `.gitignore` | 足りない行だけを末尾に足す |

- ソース、`package.json`、`app.json`、`eas.json`、ビルドの設定には書かない
- コミット・push をしない。書いたファイルの一覧を出す
- モノレポでは `app-business.yaml` をアプリのディレクトリに、`.claude/` をリポジトリの根に置く

## `app-business.yaml` の例

```yaml
schema_version: 1
workspace_id: <register_project の workspace_id>
app_id: <register_project の app_id>
connection_id: <register_project の connection_id>
project_kind: app-development
framework: expo
platforms: [ios, android]
repository_url: https://github.com/example/app-a
kit_version: 0.4.1
store:
  ios:
    bundle_id: com.example.appa
  android:
    package_name: com.example.appa
upload:
  method: eas-submit
paths:
  feature_catalog: docs/feature-catalog.yaml
  privacy_inventory: docs/data-inventory.yaml
```

## `CLAUDE.md` に足す節

```markdown
<!-- app-business-os:begin -->
## App Business OS

- このプロジェクトは App Business OS に接続している(`app-business.yaml`)。業務の操作は Developer Kit の Skills(`/app-business-dev:<Skill>`)と MCP サーバー `app-business-os` で行う
- MCP の呼び出しには `app-business.yaml` の `connection_id` を付ける
- ストアの資格情報・署名の鍵をこのリポジトリと会話に置かない。ストアの接続は Web で行う
- 審査への申請・公開はこのプロジェクトから行わない(Web で承認して行う)
<!-- app-business-os:end -->
```
