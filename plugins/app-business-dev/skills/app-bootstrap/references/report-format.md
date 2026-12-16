# 事実の報告の形(`report_project_status` の `kind: "facts"`)

サーバーはこの形で検証し、知らない項目・自由文・秘密に見える値(既知の鍵の接頭辞、32文字以上の区切りの無い英数字。コミットの SHA を除く)を断る。

```json
{
  "schema_version": 1,
  "reported_by": "app-bootstrap",
  "kit_version": "0.4.1",
  "project": { "kind": "app", "framework": "expo", "framework_version": "52.0.0", "project_root": "." },
  "git": { "remote": "https://github.com/example/app-a", "default_branch": "main", "head": "4c935ec", "dirty": false },
  "platforms": {
    "ios": { "bundle_id": "com.example.appa", "version": "1.4.0", "build_number": "27", "source": "app.json" },
    "android": { "package_name": "com.example.appa", "version": "1.4.0", "version_code": 27, "source": "app.json" }
  },
  "build": {
    "eas": {
      "build_profiles": ["development", "preview", "production"],
      "submit_profiles": ["production"],
      "android_submit": { "track": "internal", "release_status": "draft" }
    },
    "fastlane_lanes": [],
    "ci": [".github/workflows/eas-build.yml"],
    "upload_method": "eas-submit"
  },
  "tests": { "frameworks": ["jest"], "scripts": ["test"], "last_result": null },
  "presence": { "env_files": true, "env_files_tracked": false, "firebase_config": ["android"], "signing_material_tracked": false },
  "unresolved": [],
  "warnings": []
}
```

## 項目の決まり

| 項目 | 決まり |
|---|---|
| 文字列の値 | 英数字と `. _ - / @ : + ~` だけ、200文字まで。空白・日本語・文章を入れない |
| `project.framework` | `expo`・`react-native`・`capacitor`・`flutter`・`unity`・`native-ios`・`native-android`・`unknown` |
| `project.kind` | `app`(接続の種別と同じ) |
| `project.project_root` | 接続したときと同じ値 |
| `git.remote` | 認証情報・クエリの無い URL か `null` |
| `git.head` | 16進の4〜64文字か `null` |
| `platforms.*` | 分からない値は `null`。見つからない OS は欄ごと省く |
| `android.version_code` | 整数か `null` |
| `build.eas` | `eas.json` が無ければ `null` |
| `build.upload_method` | `eas-submit` か `external` |
| `tests.last_result` | `{ passed, failed, skipped, at }`(`at` はタイムゾーン付きの日時)か `null` |
| `unresolved[]` | `{ field, reason, candidates? }`。`reason` は `dynamic`(実行しないと決まらない)・`ambiguous`(候補が複数)・`not_found` |
| `warnings[]` | `{ code, field? }`。`code` は小文字の英数字と `_ .`(例: `submit_to_production`、`signing_material_tracked`、`nested_framework`、`truncated`) |
| 大きさ | 64 KiB まで。超えたら一覧を切り詰め、`warnings` に `truncated` |

- 送る前に、この JSON をそのまま利用者に見せる
- 2回目からは `expected_revision` に前の版を入れる。違えば `REVISION_CONFLICT` なので、版を読み直す
