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

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し（`git log --all --grep`）。`SEO` はこのセッションの最初の指示ではないので、識別子の重複確認は対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し。指示文に issue の指定は無い（着手コメントの対象なし）。0. 「指示」欄の末尾は指示文の最後の行と一致。続きの指示ではない。「決定」欄に平野さんの判断と読めない行は無し
- 作業ブランチ: `work/1223-seo-links` はローカル・リモートとも無く、origin/cloudflare（47ba236c8f）から作成
- 0章ゲート: CLAUDE.md・docs/handover.md は前の指示から変わっていない（23,092・23,030バイトの近く。警告域ではない）。未マージの work/ ブランチとの重なり（`git diff origin/cloudflare...<branch>`）:
  - work/1223-pfm: generate_pro_pages.py の `head()`・`render_player()`・`render_top()`。直した `top_row()`・`search_row()` とは別の関数
  - work/1223-aiv-lead: generate_pro_pages.py の `description_of()`・`results_panel()`。別の関数
  - work/1204-prp-nenpyo: generate_pro_pages.py の 1,057 行目までの関数。別の関数
  - work/1223-tds: generate_houou_pages.py の `render_race()`・`champion_name()`、generate_saikyo_pages.py の `write_menu()`（トップの title・説明文）・`ask_roster()`。直した `render_top()`・`build_new_top_body()` とは別。`write_menu()` の `prefix = ""` の行は tds の変更と隣り合うので触らず、`build_new_top_body()` の中で前置きを足した
  - work/1221-top・work/1223-gmf: docs/new-page-checklist.md の別の箇所
  - generate_live_pages.py・generate_video_wayhome.py・generate_mtsuku.py・generate_exam.py・generate_study.py・assets/live.js を変えているブランチは無し
- 1. 一覧のリンクの href に頼るものの洗い出し（`grep` で assets/*.js・video_wayhome.js・navbar.js・scripts/ の `getAttribute('href')`・`.href`・`findall(.*href`）:
  - assets/live.js の `loadTexts()`（`data[entry.href]` で search.json を引く）と `matchesEntry()`（`entry.href !== filter.from`）。両方とも、カードを読むところ（`href: link.getAttribute('href')`）の値を使う → 直した
  - assets/marks.js は `new URL(href, loc.href)` で解決するので形に頼らない。assets/title.js の `cardSlug()` は title/ の一覧（相対0件で対象外）。assets/top.js の `rowLink()` はサイトのトップ（対象外）。pro.js・league.js・saikyo.js の `link.href = …` は JS が作るリンクで対象外。帰り道・Mつく・プロテスト・女流勉強会の JS（video_wayhome.js）は href を読まない
  - 生成: houou の `menu()` の行き先は `top_texts()` のキー（説明の差し替え）にも使うので、`menu_items()` は相対のまま残し、`render_top()` で `/<大会>/` を前に付けた。live の `rel()` は個別ページも使うので変えず、トップのときだけ `/live/` を前に付ける `list_href()` を足して `build_page_row()`・`page_tile()` で使った。`search_data()` のキーは `rel()` のまま
  - テスト: 一覧の href を読む既存のテスト7件が相対の形を期待していた（test_pro_compare の VS・test_houou_forecast の昇降級予測の項目・test_live_pages の search.json と行の対応・test_saikyo_pages／test_saikyo_vs のトップの項目・test_wayhome_links の一覧のヒーローの「決勝戦を見る」・test_houou_pages の生成済みトップの値の突合）。決定（行き先を / から始める）による変更で、期待値を新しい形に直した。test_live_pages は「search.json のキーに /live/ を付けると行の href と1対1」に直し、rowKey() と同じ対応を確かめる形にした
- 直した箇所: generate_pro_pages.py（`top_row()` の選手の行・`search_row()` の VS）、generate_live_pages.py（`list_href()` を足し、トップの行・段のカード）、generate_houou_pages.py（`render_top()`。houou/・ouka/・jwrc/・wrcr/・jpml/ が同じ）、generate_saikyo_pages.py（`build_new_top_body()`）、generate_video_wayhome.py（`episode_href()` と一覧のヒーローの「決勝戦を見る」の前置きを "/" に）、generate_mtsuku.py・generate_exam.py・generate_study.py（カード）、assets/live.js（`rowKey()` を足し、カードを読むところで使う）
- テストを足した: scripts/tests/test_list_links.py（12ページの index.html の `<script>` の外の `<a href>` に相対が無い。新しい一覧は `PAGES` に足す）、scripts/tests/js/live.test.js（`rowKey()` が `/live/…` と前の相対の形の両方を相対の形にそろえ、`?from=` の除外が効く）。直す前のコードで: test_list_links は11ページで FAILED（jpml/ は0件で通る）、live.test.js の追加の1件は not ok（`live.rowKey` が無い）
- 2. 再生成: regenerate-page.yml を ref work/1223-seo-links・target_page「pro_pages live_pages mtsuku video_wayhome study exam houou_pages saikyo_pages ouka_pages jwrc_pages wrcr_pages jpml_pages」で手動実行（実行 51265041136、success、コミット 2dfc671321）。変わったファイルは対象の11ページ（jpml/ は変化なし）と sitemap-exam・mtsuku・saikyo・wayhome の lastmod（2026-12-19 → 2026-12-23）だけの15ファイル。対象でないページの差分は0
- 行き先の比べ（scratchpad の resolve.py）: 直す前（47ba236c8f）と後の各ページで、`<script>` の外の `<a href>` を `https://ryoei.pro/<dir>/` で解決した並びが12ページとも同じ（pro 1,099・live 1,012・mtsuku 64・wayhome 51・study 44・exam 15・houou 5・saikyo 5・ouka 4・jwrc 4・wrcr 4・jpml 1 件）。さらに、ファイル全体の href の値を解決した形に置き換えると、前後の全文が12ページとも一致した（href のほかの変化も、シートの変更による行の増減も無し）
- 全テスト: `python3 -m unittest discover -s scripts/tests` OK（skipped 1）。`node --test scripts/tests/js/*.test.js` pass 471・fail 0
- live/ の headless Chrome（`python3 -m http.server` で配り、scratchpad の livecheck.js。`/live/?q=<語>` の表示行の数と、個別ページ judan/43/f.html・gpmax/10/b16-a.html の「すべて見る」の先2つずつの表示行の数、元のページが含まれるか）:

| 確かめ | 直す前 | 直した後 |
|---|---|---|
| q=十段戦 | 90 | 90 |
| q=佐々木寿人 | 171 | 171 |
| q=2025年 | 167 | 167 |
| q=ベスト16 | 353 | 353 |
| q=解説・q=meijin | 0・0 | 0・0 |
| ?player=浜野太陽&from=judan/43/f.html | 37（元のページなし） | 37（元のページなし） |
| ?player=佐々木寿人&from=judan/43/f.html | 105（なし） | 105（なし） |
| ?player=灘麻太郎&from=gpmax/10/b16-a.html | 26（なし） | 26（なし） |
| ?player=ダンプ大橋&from=gpmax/10/b16-a.html | 26（なし） | 26（なし） |

- 前の版と新しい版が混ざるとき: 前の live.js と新しい HTML では、全文検索が上のどの語でも0件になり、「すべて見る」は元のページを除かず1件多い（38・106・27・27）。新しい live.js と前の HTML は、直す前と同じ件数。本番の `assets/live.js` は `cache-control: public, max-age=0, must-revalidate`（ETag 付き、2026-12-23 に curl -I で確かめた）なので、ブラウザは毎回確かめ直す。混ざるのは本番反映の途中の短い時間だけとみる
- 自己レビュー（新しい文脈の general-purpose のサブエージェント、1回。結果は「要修正なし」）:

| 指摘 | 扱い |
|---|---|
| 任意: 前の版の live.js と新しい HTML が混ざるときの動きをログに書いたか | 意図どおり（レビューが読んだのは前の版のログ。上の「前の版と新しい版が混ざるとき」に書いてある） |
| 提案: generate_video_wayhome.py の `ASSET_PREFIX` の上のコメント「期のページへは1階層上」が古い | 見送り（書き方の提案は直さない規則。移す issue が無いので、ここに残した） |
| 提案: `LIST_PATH = "/wayhome/"` を `LIST_URL` から作る | 見送り（同上） |
| 提案: generate_saikyo_pages.py の `build_new_top_body()` の docstring が長い1行になった | 見送り（同上） |
| 提案: generate_pro_pages.py の `top_row()` の先頭のコメントを変えた行の末尾へ | 見送り（同上） |
| 提案: test_list_links.py の失敗の表示に件数を出す | 見送り（同上） |

- 取り込み: origin/cloudflare を取り込んだ（衝突なし）。全テスト OK（skipped 1）。check-assets.yml を ref work/1223-seo-links で手動実行（実行 51267087559、head d2d36cda4e）: success
- 「止めるもの」: 公開ページの行き先・見た目は変わらない（上の比べで全文一致）。docs/new-page-checklist.md は「止めるもの」のガイド文の列挙に入らないと読んだ（2026-12-23 の SEO-46 と同じ読み）。マージする
- マージ: `git push origin work/1223-seo-links:cloudflare` の出力は `76a2bdf5ff..25f9fa35a7  work/1223-seo-links -> cloudflare`
- 本番の確かめ（2026-12-23T06:37Z、UA に `mj-internal`）: `https://ryoei.pro/pro/`・`/live/`・`/wayhome/` の HTML を test_list_links.py の `relative_links()` で読み、相対リンクは3ページとも0件（`<a href>` は pro 1,099・live 1,012・wayhome 51 件。例 `/pro/compare/`・`/live/nihon-series/2026/f.html`・`/wayhome/75tPZb88shs.html`）。本番の `assets/live.js` に `rowKey` がある。livecheck.js を本番に当てた live/ の全文検索と「すべて見る」の件数は、上の表の直す前と同じ（十段戦 90・佐々木寿人 171・2025年 167・ベスト16 353、すべて見る 37・105・26・26、元のページなし）

## 報告

- 状態: 完了
- ブランチ: work/1223-seo-links
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SEO-48.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-seo-links
- 確認用URL: プレビューは使っていない（本番の HTML と headless Chrome で確かめた）
- マージ: 済（25f9fa35a7）
- issue: なし（指示文に指定なし）
- 判断が必要なこと: なし
- 未確認の項目:
  - Bing の 404 が減るか（再クロールの後。この指示では測らない）
  - 自己レビューの書き方の提案5件は、移す issue が無いので経過の表に残した（仮置き。次に同じファイルを触る指示で拾う）
  - docs/new-page-checklist.md の追記を「止めるもの」のガイド文に当たらないと読んだ（仮置き。SEO-46 と同じ読み）
  - 前の版の live.js と新しい HTML が混ざる短い間は、全文検索が0件になり、「すべて見る」の元のページが除かれない（`max-age=0, must-revalidate` なので、本番反映の途中だけとみる。実際に混ざった人がいたかは見ていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
