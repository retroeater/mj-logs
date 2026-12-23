# CHAT-1223-SEO-48

- 着手日時: 2026-12-23
- 対象issue: なし（指示文に issue の指定なし）
- ブランチ: work/1223-seo-links
- 着手時HEAD: 47ba236c8f

## 指示

【Claude作成】Claude Code 向け指示：一覧ページの相対の内部リンクを `/` から始まる形に直す

Chat-Ref: CHAT-1223-SEO-48

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-seo-links を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-seo-links の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-seo-links を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Bing が、一覧ページの相対リンクを根の直下の URL として読んでいるとみられる（Site Explorer に `/2013`・`/players?name=…`・`/ranking` などの 404 が並ぶ）。一覧ページの `<a>` の内部リンクを `/` から始まる形にして、どの URL を基準に読まれても同じ行き先になるようにする。画面の見た目と行き先は変えない。

### 決定（2026-12-23、平野さん）
- 一覧ページの相対の内部リンクを `/` から始まる形に直す（「Bing Webmaster Tools の改善案」のチャットでの決定）

### 前提（チャット側。平野さんの決定ではない）
- 404 の並びは「Bing Webmaster Tools の改善案」のチャットが 2026-12-23 に画面で読んだもの。原因が「末尾の `/` を落とした URL を基準につないでいる」ことかは未確認の見立て。末尾 `/` なしの URL から `/` 付きへの 301 は `_redirects` に既にあり、サイトの設定の誤りではない
- 対象と件数（チャット側が 2026-12-23 に mj の cloudflare の HTML で数えた。`<script>` の中を除く `<a href>` のうち、`https:`・`/`・`#`・`?`・`webcal:` などで始まらないもの）: `pro/index.html` 1,098・`live/index.html` 1,011・`mtsuku/index.html` 61・`wayhome/index.html` 48・`study/index.html` 40・`exam/index.html` 13・`houou/index.html` 4・`saikyo/index.html` 4・`ouka/index.html` 3・`jwrc/index.html` 3・`wrcr/index.html` 3。`title/`・`log/`・`calendar/` の index.html は0件。件数は毎日のデータの追加で少し動く
- チャット側の判断: 対象は上の11ページと、同じコードで作る JPMLリーグのトップ（`jpml/index.html`。リンクが無ければ変わらない）。`study/` は未公開だが、公開のときに同じ直しが残らないように含める。個別ページ・下位のページの相対リンク（`./`・`../` など）と、JS が作るリンクは対象にしない
- **live/ の検索が壊れないようにする**: `assets/live.js` の `loadTexts()` は、行のリンクの `href` の値（今は `nihon-series/2026/f.html` の形）で `live/search.json` のキーを引いている。`matchesEntry()` も `entry.href !== filter.from` で、個別ページの「すべて見る」の `?from=`（相対の形）と比べている。リンクの形だけを変えると、全文検索が当たらなくなり、「すべて見る」で開いた元のページが除かれなくなる。チャット側の案: `search.json` のキーと `?from=` は今の形のままにし、`live.js` で `href` を読むときに先頭の `/live/` を外してそろえる（実物に合わせて選んでよい）。前の版の JS と新しい HTML が短い時間だけ混ざるときの動きも確かめ、ログに書く
- リンクを作っている場所（同日に読んだ）: scripts/generate_pro_pages.py（選手の行・`COMPARE_DIR` のリンク・トップの項目）、scripts/generate_live_pages.py（一覧の行。`rel()` は個別ページも使うので、`rel()` 自体は変えない）、scripts/generate_video_wayhome.py（`episode_href()` と、タイトル戦の期ページへの `../title/…` のリンク）、scripts/generate_mtsuku.py・generate_exam.py・generate_study.py の一覧のカード、scripts/generate_houou_pages.py（`menu_items()`）、最強戦のトップの項目。`menu()` などの行き先を別の用途（説明の差し替えのキーなど）にも使っていないかを確かめてから直す
- `assets/` のほかの JS が一覧のリンクの `href` の文字列に頼っていないかも洗い出す（`assets/marks.js` は `new URL()` で解決しているので形に頼らない。ほかは要確認）
- Bing の再クロールまで 404 の行は残るので、効き目はこの指示では測らない

## 手順
1. 一覧のリンクの `href` に頼っている JS・テスト・生成の処理を洗い出してログに書き、生成スクリプトと `live.js` を直す。対象のページの `<a>` に相対の内部リンクが無いことを確かめるテストと、`live.js` の検索・`?from=` の除外が新しい形で動くテストを足す（どちらも直す前のコードで落ちることを確かめる）
2. 対象のページを再生成し、直す前と後で、各ページの `<a>` の行き先（絶対 URL に解決したもの）の並びが同じことを機械的に比べる。live/ は、全文検索と、個別ページの「すべて見る」から開いた一覧を headless Chrome で確かめ、直す前と後の件数を書く
3. 決定を docs/decisions/seo-bing.md に足し、docs/new-page-checklist.md「作る段の確かめ」の「href はルート相対〈#162〉」が手書きの HTML だけを指しているので、「生成する一覧ページの `<a>` の内部リンクも `/` から始める」ことをテストが確かめると分かる形に直す

知見 → 選んだ層 → 理由（手順3のチェックリスト）:

| 知見（起きたこと） | 選んだ層 | 理由 |
|---|---|---|
| 生成する一覧ページの相対リンクを、Bing が根の直下の URL として読んだとみられる 404 が並んだ | テスト（scripts/tests/）。文書は参照だけ | リンクの形は生成物から機械的に確かめられる。新しい一覧を足したときに対象へ入れ忘れないよう、チェックリストにはテストへの参照を置く |

## 止まる条件
- 直す前と後で、解決した行き先・並び・件数が1件でも違う（シートの変更で増減した行は、その行を名指しして除いてよい）
- 対象のページの差分に、`<a>` の `href`・アセットの版・sitemap の lastmod・シートの変更で説明できる行のほかの変化がある。対象でないページに、シートの変更で説明できない差分がある
- live/ の全文検索の件数か、「すべて見る」で開いた一覧の件数が、直す前と違う
- 未マージの work/ ブランチが、上の生成スクリプトの同じ関数か `assets/live.js` の `loadTexts()`・`matchesEntry()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり。マージしたら、本番の `/pro/`・`/live/`・`/wayhome/` の一覧のリンクが `/` から始まることと、`/live/` の検索が動くことを確かめてログに書く（確かめられなければ「未確認の項目」に書く）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SEO-48.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97f19706）: https://github.com/retroeater/mj-logs/tree/main/guide/97f19706

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/97f19706.md
