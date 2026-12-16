---
name: app-aso-strategy
description: アプリのストア検索と掲載の改善(キーワード・掲載文の方向・競合との比較)の施策案を作る。掲載文を書く前、検索での見つかりやすさや転換を改善したいときに使う。掲載文そのものは app-store-listing で書く。
---

# 目的

キーワードの候補と、掲載(名前・サブタイトル・説明・スクリーンショットの訴求)の改善の方向を、根拠付きでまとめる。結果は `products/<app_id>/aso/` に置き、掲載文(`app-store-listing`)と施策(`app-campaign-planner`)の材料にする。

Kit の版: **0.4.1**

# 守ること

- 実装されていない機能を訴求しない。機能はアプリの企画・戦略の確定版と、利用者が示した機能の一覧だけを根拠にする
- 他社の商標・アプリ名をキーワードや訴求に使う案は出さない(ストアの規約に反するおそれ)
- 検索ボリュームなどの数字は、出典(使ったサービスと取得日)を書く。出典が無ければ「推定」と書く
- 調査の出典は `research/sources/` に残す
- ストアへの直接の更新はしない
- MCP がエラーを返したら、`next_step` をそのまま利用者に伝える

# 手順

1. **前提の確認**
   - `app-business.yaml` の `connection_id` を読む。無ければ `/app-business-marketing:marketing-bootstrap` を先に行うよう伝えて止める
   - `list_apps` で対象のアプリを選び、`get_app` で OS と識別子を見る
2. **材料を読む**
   - `get_strategy`(`scope_kind: "app"`、`doc_kind: "strategy"` と `"plan"`)の確定版で、ポジショニングと対象の顧客を読む
   - `products/<app_id>/positioning.md`、`research/` の競合の調査
   - `search_knowledge`(タグや語で ASO・掲載に関するもの)と `get_knowledge_candidates`(`app_id`)
3. **候補を作る**
   - `products/<app_id>/aso/keywords.csv`: 列は `locale,keyword,intent,relevance,competition,source,note`。`relevance`・`competition` は高・中・低。`source` は根拠(出典か知見の ID)
   - 競合の掲載との比較(名前・サブタイトル・最初の3枚のスクリーンショットの訴求)を `products/<app_id>/aso/competitors.md` に
   - 改善の方向(何を変え、なぜ、どの指標で確かめるか)を `products/<app_id>/aso/strategy.md` に
   - iOS のキーワード欄は100バイトまで、名前・サブタイトルは30文字まで(詳細設計「提出準備」§2)。案はこの上限を守る
   - 中身を見せて承認を得てから書く。既存のファイルは上書きしない
4. **施策にするか決めてもらう**
   - 掲載を変えるなら `app-store-listing` で掲載文の下書きを作ること、効果を確かめるなら施策と評価計画にすること(Kit にある Skill だけを案内する)
   - 書いたファイルの一覧と、コミットは利用者が行うこと

# 失敗したとき

| 起きたこと | 伝えること |
|---|---|
| 確定した戦略・企画が無い | 方向は仮置きとし、`portfolio-strategy` や `app-product-planning` で戦略を先に決めるよう提案する |
| 検索の数字の出典が無い | 「推定」と書き、確かめ方を書く |
