---
name: portfolio-strategy
description: 事業全体(Workspace)とアプリのグループの戦略の下書きを作り、レビューに出す。全アプリの目標・優先順位・月次の売上目標・時間と広告の予算の配分を決めたいとき、確定版を見直すときに使う。確定は利用者が Web で行う。
---

# 目的

事業全体(`scope_kind: "workspace"`)とアプリのグループ(`scope_kind: "group"`)の戦略を、下書き → レビュー待ちまで進める。作業版は `portfolio/` に置き、本製品には確定に出す版と要約を登録する(詳細設計「企画・戦略」§1・§2)。

Kit の版: **0.4.1**

# 守ること

- 下書きまで。確定・差し戻し・破棄は利用者が Web で行う。エージェントは確定できない
- 戦略に書く数字(売上・予算)は、利用者が言ったものか、出典のあるものだけ。推測で埋めない。分からなければ「未定」と書いて利用者に聞く
- 本文に秘密の値・個人情報を書かない。販売実績の全量を `portfolio/` や git に置かない(要約した数字だけ)
- 作業中の版(下書きかレビュー待ち)は対象ごとに1つ。レビュー待ちのあいだは書き換えない
- グループの作成・所属の変更は Web の利用者だけ。必要なら利用者に頼む
- MCP がエラーを返したら、`next_step` をそのまま利用者に伝え、黙って先に進まない

# 手順

1. **前提の確認**
   - `app-business.yaml` の `connection_id` を読む。無ければ `/app-business-marketing:marketing-bootstrap` を先に行うよう伝えて止める
2. **いまの状態を読む**
   - `list_apps`、`list_app_groups` でアプリとグループを見る
   - `get_strategy`(`scope_kind: "workspace"`、`doc_kind: "strategy"`)で確定版(`approved`)・作業中の版(`open`)・過去版を見る。グループの戦略なら `scope_kind: "group"`、`scope_id` にグループの ID
   - `search_knowledge` で、優先順位や予算の判断に使える確定した知見を探す
3. **対象と進め方を利用者に確かめる**
   - 全体か、どのグループか。作業中の版があれば、作り直さずそれを仕上げる。レビュー待ちなら、差し戻しを Web で頼むか、そのまま待つかを聞く
   - 期間(例: 半年)、全体の目標、月次の売上目標、使える時間と広告の予算を聞く。分からない項目は「未定」で進めてよい
4. **作業版を書く**(`portfolio/strategy-draft.md`、予算は `portfolio/budget-draft.md`、グループは `portfolio/groups/<グループ名>.md`)
   - 全体: 目標、月次の売上目標、アプリの優先順位とその理由、時間・広告の予算の配分、やらないこと、見直す時期
   - グループ: 共通のブランド、相互の送客、グループに入るアプリの役割
   - 根拠(確定版・知見・利用者の発言・出典)を項目ごとに書く。出典は `research/sources/` に残す
   - 既存のファイルは上書きせず、差分を見せて承認を得てから書く
5. **下書きを登録する**
   - 中身(題名・要約・本文)を見せて承認を得る
   - `save_strategy_draft`: `connection_id`、`scope_kind`、`scope_id`(グループのとき)、`doc_kind: "strategy"`、`title`(200文字まで)、`summary`(確定の判断に使う要約、2000文字まで)、`body`(Markdown)、`source_ref`(例: `portfolio/strategy-draft.md@<commit>`。未コミットならパスだけ)、`idempotency_key`。既存の下書きを書き換えるときは、`get_strategy` で見た `revision` を `expected_revision` に付ける
6. **レビューに出す**(利用者が望んだときだけ)
   - `submit_strategy_for_review`: `version_id`、`expected_revision`
7. **次の一手を伝える**
   - Web の「戦略・企画」で確定・差し戻しを行うこと
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| `REVISION_CONFLICT` | ほかで書き換えられた。`get_strategy` で読み直し、差分を見せてからやり直す |
| レビュー待ちで書き換えられない | Web で差し戻してもらうか、確定を待つ |
| グループが無い・所属が違う | Web の「グループ」で利用者が直す |
| 数字の根拠が無い | 「未定」として残し、利用者に聞く項目を一覧にする |
