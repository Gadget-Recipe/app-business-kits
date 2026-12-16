# app-business-kits

App Business OS の Developer Kit と Marketing Kit を、Claude Code のプラグインとして配るマーケットプレイスです。

| プラグイン | 入れる先 |
|---|---|
| `app-business-dev` | アプリのリポジトリ |
| `app-business-marketing` | マーケティングのリポジトリ |

入れ方は App Business OS の「はじめての設定」に出ます。コマンドは1行ずつ入れます。

```text
/plugin marketplace add Gadget-Recipe/app-business-kits#v0.4.1
/plugin install app-business-marketing@app-business-kits
```

中身は Skills とリモート MCP の接続先だけで、実行ファイル・スクリプト・フックは入っていません。
このリポジトリは書き出し先です。変更はここでは受け付けません。
