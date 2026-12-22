# CHAT-1222-RDR-17

- 着手日時: 2026-12-22
- 対象issue: #568
- ブランチ: work/1222-rdr
- 着手時HEAD: fd0c618fe0

## 指示

【Claude作成】Claude Code 向け指示：月次の転送の集計で、404 と 301 の件数から HEAD の要求を除く

Chat-Ref: CHAT-1222-RDR-17

マージ: 承認済み（チャットで。下の「決定」の条件をすべて満たしたときだけ）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-rdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-rdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
404 のページの「もしかして」（`404.js`、CHAT-1222-SRV-84・85 でマージ済み）は、候補が実在するかをブラウザから同じオリジンへ HEAD で確かめる。この HEAD が、月次の転送の集計（`scripts/fetch_redirect_counts.py`）に、ボット以外の 404 や転送元への 301 として入らないようにする。2026-12 分（2027-01-01 02:00 JST の run-monthly）から HEAD を除いた数にする。

### 決定（2026-12-22、平野さん）
- 404 のページの側は変えず、数える側で HEAD を除く（`clientRequestHTTPMethodName` が `HEAD` のものを外す）（docs/decisions/site-review.md「2026-12-22（CHAT-1222-SRV-85、404 のページのマージ）」）
- HEAD を除くのは、404 のパスの件数（`not_found_query`）と、転送の件数（`counts_query`、棚卸しの「ボット以外の転送」の元）の両方とする（チャットで案A を選んだ。`404.js` が `<パス>.html` を HEAD で確かめて `_redirects` の転送元に当たると、ブラウザの UA の 301 として数えられ、棚卸しの削除の判定を誤らせるため）
- マージは、次の条件をすべて満たしたときだけ行う: (1) `python3 -m unittest discover -s scripts/tests` がすべて通り、足したテストは HEAD の条件を外すと落ちることを確かめた (2) 作業ブランチで fetch-redirect-counts.yml を dry_run: true で手動実行して success し、Cloudflare が `clientRequestHTTPMethodName` の条件を受け付けた（GraphQL のエラーが無い） (3) `git diff --stat origin/cloudflare HEAD` が、`scripts/fetch_redirect_counts.py`・`scripts/tests/` の下・docs/notes/redirects.md・docs/logs/・docs/decisions/ から出ない (4) 新しい文脈のサブエージェントの自己レビューで、集計の出力（CSV の形・コメントの文面）を変える要修正が出ない

### 前提（チャット側。平野さんの決定ではない）
- 404 を数えているのは RDR の月次の集計だけ。ANL の計測（mj-hit・`scripts/fetch_hit_counts.py`）は 404 を数えず、ANL は fetch-redirect-counts を変えない取り決め（ANL のチャットの伝言、2026-12-22）
- 404 の問い合わせは `not_found_query`（`scripts/fetch_redirect_counts.py` の 338 行目付近）、転送の件数は `counts_query`（202 行目付近）。どちらも `filter` に `datetime`・パスまたは状態コード・`bot_filter_clause` を並べており、HTTP の方法の条件は無い（2026-12-22 に cloudflare の d0c8ed8 で読んだ。行番号は Code が確かめる）
- 条件は、ボットの絞り込みの有無にかかわらず（全体の件数とボット以外の件数の両方に）入れる見込み。`404.js` の HEAD はブラウザの UA なので、どちらの件数にも入るため。実物に合わせて変えてよい
- `clientRequestHTTPMethodName` が `httpRequestsAdaptiveGroups` の filter で使えるかは要確認。スクリプトは既に `availableFields` を読み、`has_field` で `userAgent` の有無を見ている（772 行目付近）。同じ形で確かめるかは Code が決める
- ics・RSS の取得回数（`feed_query`）は今回の範囲の外（`404.js` は plans.ics・feed.xml を HEAD で確かめない見込み）。変えない
- docs/notes/redirects.md「404 のページ（CHAT-1222-SRV-84）」の「HEAD の空振りは 404 として数えられる」の行は「数える側の RDR・ANL へはチャット側から伝える」となっている。HEAD を除いた後の形（404 と 301 の両方で除いている）に置き換え、「404 のパスごとの件数」の節にも HEAD を除くことを1行足す

## 手順
1. `scripts/fetch_redirect_counts.py` の `not_found_query` と `counts_query` に、HEAD を除く条件を足す。足す前に、上の「前提」の問い合わせの形を実物で確かめ、食い違えば止まる。問い合わせの文字列を検査するテスト（`scripts/tests/test_fetch_redirect_counts.py`）に、両方の問い合わせに HEAD を除く条件が入っていることを確かめる検査を足し、条件を外すと落ちることを確かめる
2. 作業ブランチで fetch-redirect-counts.yml を dry_run: true で手動実行し（docs/notes/github-actions.md「ワークフローを手動実行するとき」）、success と GraphQL のエラーが無いことを確かめる。実行サマリの 2026-12（実行の日まで）の 404 の上位と、転送の件数の表を、`## 経過` に全件引用する。docs/notes/redirects.md を上の「前提」のとおり直す
3. 自己レビュー（docs/notes/self-review.md。往復は2回まで）の後、「決定」の条件をすべて満たせば、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおり `git push origin work/1222-rdr:cloudflare` でマージする。#568 に、2026-12 分から 404 と 301 の件数で HEAD を除くこととその理由（`404.js` の HEAD）を、この指示のログの `## 報告` から引いてコメントする

## 止まる条件
- 「決定」のマージの条件のどれか1つでも満たさない（マージしない）
- Cloudflare が `clientRequestHTTPMethodName` の条件を受け付けない、または `availableFields` に無い（別の項目名を試して直さず、試した内容とエラーをログに書いて止まる）
- 外のサイト・API に触れる手動実行で、一時的な接続の失敗が出た: 失敗したジョブだけを1回再実行し、success なら止まらない
- 自己レビューで、集計の出力・ワークフローの動きを変える要修正が出た、または2回で収束しない
- 未マージの work/ ブランチが `scripts/fetch_redirect_counts.py`・`scripts/tests/test_fetch_redirect_counts.py`・docs/notes/redirects.md の同じ関数・同じ行・同じ節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（決定の条件を満たしたときだけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-RDR-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-22）

- 同じ Chat-Ref のコミット: 無し（`git log --all --grep`）
- `RDR` の重複: 続きの系列（RDR-16 の次の番号）。作業ブランチ work/1222-rdr はローカル・リモートとも無く、`origin/cloudflare`（fd0c618fe0）から切った
- 0章ゲート: 指示文に「前提」「止まる条件」「完了条件」がある
- issue の state: #568 は open。他セッションの着手中コメントは無い（最後は CHAT-1218-RDR-15 の完了のコメント）
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行がある
- 未マージの `work/` ブランチ: `git branch -r --no-merged origin/cloudflare` の各ブランチで、`scripts/fetch_redirect_counts.py`・`scripts/tests/test_fetch_redirect_counts.py`・`docs/notes/redirects.md` を変えているものは無い
- 「マージ: 承認済み（チャットで。下の「決定」の条件をすべて満たしたときだけ）」の範囲: 完了条件 (1)〜(4)
- 着手中のコメント: https://github.com/retroeater/mj/issues/568#issuecomment-7931377988

### 1. 問い合わせに HEAD を除く条件を足す

前提の形を実物で確かめた（食い違い無し）:

- `counts_query(with_bot_filter)`（202 行目）: `filter: {datetime_geq, datetime_lt, clientRequestPath_in: $paths` ＋ `bot_filter_clause`
- `not_found_query(limit, with_bot_filter)`（338 行目）: `filter: {datetime_geq, datetime_lt, edgeResponseStatus: 404` ＋ `bot_filter_clause`
- `has_field(available_fields, name)`（675 行目）、`main()` の `has_field(fields, "userAgent")`（772 行目）
- `feed_query(condition, limit)`（574 行目）は変えない

変更（a3ec05977e）:

- 定数 `METHOD_FIELD = "clientRequestHTTPMethodName"`、`EXCLUDED_METHOD_FILTER = 'clientRequestHTTPMethodName_neq: "HEAD"'` を足し、`counts_query` と `not_found_query` の filter に、ボットの除外の有無にかかわらず入れる（全体・ボット以外の両方の列から HEAD が抜ける）
- `main()` で、availableFields に `clientRequestHTTPMethodName` があるかを1行出す（実行ログで確かめるため。コメントや CSV の形は変えない）
- 検査 `test_head_excluded_from_redirect_and_not_found_counts`: 4つの問い合わせ（`counts_query(True/False)`・`not_found_query(10, True/False)`）に条件があり、`feed_query` には無いこと

壊して確かめた（`python3 -B`、変更後に元へ戻したことを `cmp` で確認）:

| 壊し方 | 結果 |
|---|---|
| `counts_query` から条件を外す | 足した検査が FAIL |
| `not_found_query` から条件を外す | 足した検査が FAIL |
| ボットの除外のときだけ条件を入れる（`bot_filter_clause` に移す） | 足した検査が FAIL |
| `feed_query` にも条件を入れる | 足した検査が FAIL |

全体: `python3 -m unittest discover -s scripts/tests` → `OK (skipped=1)`

### 2. 作業ブランチでの dry-run（run 50933586358、a3ec05977e、`dry_run: true`・`month: 2026-12`）

- 結果: success（fetch・comment の2ジョブとも）
- `availableFields の clientRequestHTTPMethodName: あり`。GraphQL のエラーは無く、404 の節も「取れなかった」にならない（`404: パスの種類 2074、件数 40410、上限に届いた窓 False`）
- 集計の範囲: UTC 2026-11-30T15:00:00Z 〜 2026-12-31T15:00:00Z（実行の日までの分）

コメント（dry-run で #568 に出すはずだったもの）の全文:

````markdown
## 転送の件数 2026-12（JST）

集計の範囲: UTC 2026-11-30T15:00:00Z 〜 2026-12-31T15:00:00Z（`httpRequestsAdaptiveGroups`、状態コード 301）

| 転送元 | 301 の件数 | ボットらしい UA を除く | 直近3か月の合計 | 同（ボットらしい UA を除く） | 判定できる日 |
|---|---|---|---|---|---|
| `/resource_books.html` | 40 | 30 | 100 | 60 | 2026-12-06 |
| `/resource_calendar.html` | 50 | 30 | 50 | 30 | 2026-12-06 |
| `/saikyo_results.html` | 20 | 0 | 392 | 30 | 2026-12-20 |
| `/jpml_titles.html` | 280 | 20 | 2143 | 841 | 2026-12-29 |
| `/video_wayhome.html` | 40 | 10 | 160 | 30 | 2027-01-11 |
| `/video_mtsuku.html` | 10 | 10 | 60 | 30 | 2027-01-13 |
| `/video_live.html` | 3250 | 260 | 9790 | 2380 | 2027-02-02 |
| `/jpml_test.html` | 40 | 20 | 70 | 50 | 2027-01-17 |
| `/tanilog.html` | 10 | 10 | 90 | 90 | 2026-12-06 |
| `/resource_logs.html` | 30 | 20 | 80 | 40 | 2027-02-02 |
| `/jpml_logs.html` | 0 | 0 | 0 | 0 | 2027-03-18 |
| `/houou/ranking/` | 0 | 0 | 13 | 13 | 2027-01-12 |
| `/ouka/ranking/` | 0 | 0 | 0 | 0 | 2027-01-16 |
| `/jwrc/ranking/` | 0 | 0 | 10 | 10 | 2027-01-16 |
| `/wrcr/ranking/` | 0 | 0 | 0 | 0 | 2027-01-17 |
| `/jpml/ranking/` | 0 | 0 | 0 | 0 | 2027-03-18 |
| `/saikyo/ranking/` | 0 | 0 | 0 | 0 | 2027-01-21 |
| `/saikyo/ranking/qualifier-win/` | 0 | 0 | 20 | 20 | 2027-01-25 |
| `/saikyo/ranking/qualifier-final/` | 0 | 0 | 0 | 0 | 2027-01-25 |
| `/saikyo/ranking/qualifier-pass/` | 0 | 0 | 10 | 0 | 2027-01-25 |
| `/houou_ranking.html` | 60 | 20 | 281 | 91 | 2027-01-14 |
| `/houou_leagues.html` | 660 | 210 | 2927 | 1350 | 2027-01-14 |
| `/houou_race.html` | 40 | 10 | 142 | 92 | 2027-01-14 |
| `/houou_results.html` | 860 | 400 | 3642 | 1876 | 2027-01-14 |
| `/ouka_ranking.html` | 20 | 0 | 64 | 0 | 2027-01-17 |
| `/ouka_leagues.html` | 1580 | 50 | 5035 | 420 | 2027-01-17 |
| `/ouka_results.html` | 2300 | 10 | 7888 | 350 | 2027-01-17 |
| `/wrc_ranking.html` | 0 | 0 | 20 | 0 | 2027-01-17 |
| `/wrc_results.html` | 30 | 0 | 62 | 0 | 2027-01-17 |
| `/saikyo/2011.html` | 10 | 0 | 30 | 0 | 2027-01-14 |
| `/saikyo/2012.html` | 20 | 0 | 50 | 0 | 2027-01-14 |
| `/saikyo/2013.html` | 10 | 0 | 50 | 10 | 2027-01-14 |
| `/saikyo/2014.html` | 30 | 0 | 61 | 0 | 2027-01-14 |
| `/saikyo/2015.html` | 30 | 0 | 40 | 0 | 2027-01-14 |
| `/saikyo/2016.html` | 10 | 0 | 60 | 0 | 2027-01-14 |
| `/saikyo/2017.html` | 20 | 0 | 60 | 0 | 2027-01-14 |
| `/saikyo/2018.html` | 10 | 0 | 20 | 0 | 2027-01-14 |
| `/saikyo/2019.html` | 10 | 0 | 60 | 0 | 2027-01-14 |
| `/saikyo/2020.html` | 30 | 0 | 101 | 0 | 2027-01-14 |
| `/saikyo/2021.html` | 0 | 0 | 21 | 0 | 2027-01-14 |
| `/saikyo/2022.html` | 40 | 0 | 112 | 0 | 2027-01-14 |
| `/saikyo/2023.html` | 20 | 0 | 40 | 10 | 2027-01-14 |
| `/saikyo/2024.html` | 20 | 0 | 71 | 20 | 2027-01-14 |
| `/saikyo/2025.html` | 30 | 0 | 61 | 10 | 2027-01-14 |
| `/saikyo/2026.html` | 40 | 0 | 181 | 40 | 2027-01-14 |
| `/jpml_pros.html` | 1220 | 420 | 1220 | 420 | 2027-03-05 |
| `/top/` | 0 | 0 | 0 | 0 | 2027-03-09 |
| `/top` | 0 | 0 | 0 | 0 | 2027-03-09 |

- 判定できる日: 「入れた日」（`docs/notes/redirects.md`）の90日後。この日より前の棚卸しでは判定せず、次へ回す
- 削除の基準と棚卸しの手順: `docs/notes/redirects.md`「棚卸しの手順」
- 状態コードごとの全件は `docs/redirect-counts/2026-12.csv`
- 件数は Cloudflare の抜き取り（adaptive sampling）から推した推定値。数十件以下は誤差が大きい（この月の抜き取りの間隔の平均: 約 10.0 件に1件）

### 404 のパス

404 の件数: 全体 40410 / ボットらしい UA を除く 25300（パスの種類 2074）

直せる見込みのある区分の行（ボットらしい UA を除く件数の多い順、上位 30 行）:

| パス | 区分 | 404 の件数 | ボットらしい UA を除く |
|---|---|---|---|
| `/houou/players` | `_redirects` の転送元 | 1030 | 330 |
| `/jwrc/players` | `_redirects` の転送元 | 740 | 270 |
| `/wrcr/players` | `_redirects` の転送元 | 510 | 120 |
| `/ouka/players` | `_redirects` の転送元 | 410 | 80 |
| `/jpml_logs.html` | `_redirects` の転送元 | 60 | 50 |
| `/houou_ampai_43h1.html` | 過去にあったページ | 30 | 30 |
| `/pro/hironori.fujima.36/` | 過去にあったページ | 40 | 20 |
| `/live/pro-queen` | `_redirects` の転送元 | 20 | 20 |
| `/saikyo/2026/20261213-s1-b.html` | 過去にあったページ | 20 | 20 |
| `/live/wakajishi` | `_redirects` の転送元 | 30 | 10 |
| `/books/` | 過去にあったページ | 20 | 10 |
| `/live/masters` | `_redirects` の転送元 | 20 | 10 |
| `/houou/ranking/round-plus-rate` | `_redirects` の転送元 | 10 | 10 |
| `/houou/ranking/round-plus-streak` | `_redirects` の転送元 | 10 | 10 |
| `/jwrc/ranking/round-plus-rate` | `_redirects` の転送元 | 10 | 10 |
| `/live/gpmax` | `_redirects` の転送元 | 10 | 10 |
| `/saikyo/ranking/games` | `_redirects` の転送元 | 30 | 0 |
| `/tokusho_ranking.html` | 過去にあったページ | 30 | 0 |
| `/houou/ranking/term-high` | `_redirects` の転送元 | 20 | 0 |
| `/houou/ranking/term-plus-rate` | `_redirects` の転送元 | 20 | 0 |
| `/houou/ranking/total-per-term` | `_redirects` の転送元 | 20 | 0 |
| `/jwrc/ranking/term-high` | `_redirects` の転送元 | 20 | 0 |
| `/live/housho` | `_redirects` の転送元 | 20 | 0 |
| `/live/jwrc` | `_redirects` の転送元 | 20 | 0 |
| `/resource_rules.html` | 過去にあったページ | 20 | 0 |
| `/rh_results_detail` | 今あるページ（`.html` なし） | 20 | 0 |
| `/saikyo/2026/20261213-s1-c.html` | 過去にあったページ | 20 | 0 |
| `/wayhome/0OPca1Bl5xk` | 今あるページ（`.html` なし） | 20 | 0 |
| `/books/9784801937987.html` | 過去にあったページ | 10 | 0 |
| `/books/9784801948860.html` | 過去にあったページ | 10 | 0 |

区分ごとの合計:

| 区分 | パスの種類 | 404 の件数 | ボットらしい UA を除く |
|---|---|---|---|
| `_redirects` の転送元 | 43 | 3250 | 930 |
| 今あるページ | 1 | 10 | 0 |
| 今あるページ（末尾の `/` なし） | 0 | 0 | 0 |
| 今あるページ（`.html` なし） | 5 | 70 | 0 |
| 過去にあったページ | 16 | 270 | 80 |
| Worker の経路 | 19 | 290 | 280 |
| 端末が自分で取りに来るもの | 26 | 1830 | 1800 |
| どれでもない | 1964 | 34690 | 22210 |

- 直せる見込みのある区分の残り 35 行は CSV で見る
- 区分: Worker の経路は `/api/*`・`/hit`・`/jpml_pros.html*`（`workers/*/wrangler.jsonc`）、端末が自分で取りに来るものは `/apple-touch-icon*`・`/.well-known/*`・`/favicon*`、今あるページ（`.html` なし）は `<パス>.html` があるもの、過去にあったページは git の履歴で消えた HTML。区分は集計の月当時でなく、実行時のリポジトリで付ける（月の途中で直したものも転送元・今あるページに入る）
- 全パスは `docs/redirect-counts/2026-12-404.csv`
- 件数は抜き取りから推した推定値（この月の 404 の抜き取りの間隔の平均: 約 12.9 件に1件）
````

比べのため、cloudflare（0cf7501cf5、HEAD を除かない）でも同じ入力で dry-run した（run 50934272528、success。作業ブランチの実行の約5分後に開始）。違いが出たのは次だけ（転送の表のほかの行と抜き取りの間隔の平均は同じ）:

| 項目 | cloudflare（HEAD を含む） | 作業ブランチ（HEAD を除く） |
|---|---|---|
| `/jpml_pros.html` の 301（全体／ボット以外） | 1260／430 | 1220／420 |
| 404 の件数（全体／ボット以外、パスの種類） | 40830／25580（2096） | 40410／25300（2074） |

- 読み方: 比べの実行のほうが後に始まったので、差には HEAD の分と、その間に増えた分の両方が入る（どちらが何件かは分けられない）。`404.js` のマージは 2026-12-22 なので、2026-12 の HEAD はまだ少ないと見られる

### 3. 自己レビュー（新しい文脈のサブエージェント、1往復）

対象: `git diff origin/cloudflare...work/1222-rdr -- scripts/ docs/notes/redirects.md`（a3ec05977e・f958a7143c）。観点: 条件が両方の問い合わせ・ボットの除外の有無の両方に入るか、filter の書き方、feed_query への影響、検査が条件を外すと落ちるか、出力（CSV・コメント）が変わらないか、redirects.md と実装の食い違い、規約。

| # | 区分 | 指摘 | 対応 |
|---|---|---|---|
| 1 | 情報 | 条件は両方の問い合わせの filter の直下に、ボットの除外の有無にかかわらず入る。feed_query・FEED_TARGETS は変わらない | なし |
| 2 | 推奨 | feed_query の検査が手書きの条件だけで、FEED_TARGETS の条件の側に HEAD の除外を足しても落ちない | 直した（45a8f4d79a。FEED_TARGETS の各条件で確かめる。ics の条件に HEAD の除外を足すと落ちることを `python3 -B` で確かめ、元に戻した） |
| 3 | 情報 | 部分文字列の検査なので filter の直下か AND の中かは区別しないが、意味は同じ。M1〜M5（counts から外す・not_found から外す・ボットの除外のときだけ・feed にも入れる・HEAD を GET に）はいずれもこの検査だけが落ちた | なし |
| 4 | 推奨（docs） | redirects.md の「データセット」の行から HEAD の除外が見えない | 直した（e79d0b8a56。「（HEAD は除く。下の「404 のパスごとの件数」）」を足した） |
| 5 | 情報 | 足した print は実行ログのほか実行サマリ（`$GITHUB_STEP_SUMMARY`）にも出る。comment.md・CSV には出ない | なし（出力の CSV・コメントは変わらない） |
| 6 | 情報 | `clientRequestHTTPMethodName` が将来消えると counts_query がエラーになり月次のジョブが失敗する（今は「あり」） | なし |
| 7 | 情報 | 直近3か月の合計は、2026-12 から HEAD を除き、10・11 月は含んだまま。10・11 月に 404.js の HEAD は無く、混ざるのはほかの道具の HEAD だけ | なし |
| 8 | 情報 | 除くのは 404.js の分だけでなく HEAD のすべて | なし（決定のとおり） |
| 9 | 情報 | 変更は最小、無関係な変更なし、定数化は妥当 | なし |
| 10 | 情報 | レビュー中に docs/decisions/cloudflare.md が未コミットで変わっていた | 親（このセッション）が書いていた決定の節。レビューの対象外 |

- 必須の修正: なし（出力・ワークフローを変える指摘もなし）。2回目の往復は要らないと判断した（直したのは検査1行と docs の参照だけで、出力・問い合わせは変えていない）
- レビュー側の実行: `python3 -B -m unittest discover -s scripts/tests` → 3772 件 OK（skipped=1）。条件を外す確かめはスクラッチパッドの複製で行い、リポジトリは触っていない

### 4. マージの前の確かめ

- `origin/cloudflare` を取り込んだ（3041212d9c、衝突なし）。取り込み後に `python3 -B -m unittest discover -s scripts/tests` → `OK (skipped=1)`
- `git diff --stat origin/cloudflare HEAD`: `docs/decisions/cloudflare.md`・`docs/logs/CHAT-1222-RDR-17.md`・`docs/notes/redirects.md`・`scripts/fetch_redirect_counts.py`・`scripts/tests/test_fetch_redirect_counts.py` の5つ（条件 (3) の範囲）

- 作業ブランチでの check-assets の手動実行: run 50935272230（3041212d9c）success
- 「決定」のマージの条件: (1) テストはすべて通り、足した検査は条件を外すと落ちる (2) dry-run は success で GraphQL のエラーなし (3) 差分の範囲は上のとおり (4) 出力を変える要修正なし。4つとも満たしたのでマージする
- 指示文の 0.（ログの「指示」欄の末尾と指示文の末尾）: 一致（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）

### 5. マージ

- push の直前に `git fetch origin cloudflare` ＋ `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめた（成り立つ）
- `git push origin work/1222-rdr:cloudflare` → `11b1633c06..9ff3acc861`
- #568 に、HEAD を除いたことと理由を、この `## 報告` から引いてコメントした（https://github.com/retroeater/mj/issues/568#issuecomment-7931784857）
- 続けて、この最終ログを docs/logs のみの追いの push で cloudflare に入れる

## 報告

- 状態: 完了
- ブランチ: work/1222-rdr（cloudflare にマージ済み）
- ログ: https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-RDR-17.md
- 比較URL: https://github.com/retroeater/mj/compare/11b1633c06...9ff3acc861
- 確認用URL: なし（ページは変えていない。集計のスクリプトだけ）
- マージ: 済み（`11b1633c06..9ff3acc861`。「決定」の条件 (1)〜(4) をすべて満たした）
- issue: #568（HEAD を除いたことをコメントした。open のまま）
- 判断が必要なこと: なし
- 未確認の項目: 2027-01-01 02:00 JST の run-monthly の本実行で、HEAD を除いた数が #568 に出ること（dry-run では確かめた）
- エラー: なし

変えたこと:

- `scripts/fetch_redirect_counts.py` の `counts_query`（転送の件数）と `not_found_query`（404 のパスの件数）に `clientRequestHTTPMethodName_neq: "HEAD"` を足した。全体・ボット以外の両方の列から HEAD が抜ける。ics・RSS の取得回数（`feed_query`）は変えていない。CSV の形・#568 のコメントの文面も変わらない
- 理由: 404 のページの「もしかして」（`404.js`）が候補の実在を同じオリジンへの HEAD で確かめるので、その空振りがブラウザの UA の 404 に、`<パス>.html` が `_redirects` の転送元に当たった分がブラウザの UA の 301 に数えられ、棚卸しの削除の判定を誤らせる
- 2026-12 分（2027-01-01 02:00 JST の run-monthly）から HEAD を除いた数になる。2026-10・11 の CSV は HEAD を含んだまま（10・11 月に `404.js` の HEAD は無い）
- 作業ブランチの dry-run（2026-12、実行の日まで）で Cloudflare は条件を受け付けた（availableFields に `clientRequestHTTPMethodName` あり、GraphQL のエラーなし）。HEAD を含む cloudflare の実行と比べ、404 は 40830 → 40410 件、`/jpml_pros.html` の 301 は 1260 → 1220 件（後から始めた比べの実行には、その間に増えた分も入る）
- docs/notes/redirects.md の「404 のページ」の HEAD の行、「404 のパスごとの件数」、「データセット」の行を、HEAD を除く形に直した

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1546f8d2）: https://github.com/retroeater/mj-logs/tree/main/guide/1546f8d2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1546f8d2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fd0c618f.md
