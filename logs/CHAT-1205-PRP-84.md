# CHAT-1205-PRP-84

- 着手日時: 2026-12-05
- 対象issue: #645（ほかに #596・#547・#237・#135 に着手のコメント）
- ブランチ: work/1205-prp-retire
- 着手時HEAD: 65eac8235

## 指示

【Claude作成】Claude Code 向け指示：旧 jpml_pros.html を退役させる（要らなくなるページ・生成・CSS・JS・テスト・ワークフローと文書の片付け。#645）
Chat-Ref: CHAT-1205-PRP-84
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1205-PRP-83 と並行してよい。作業ブランチを分けてあるので、別のセッションに貼る）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-retire の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-retire を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-retire origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ の公開（#641）と転送の Worker `mj-pros-redirect`（P1）が本番に入ったので、旧「連盟プロ」`jpml_pros.html` を退役させる。jpml_pros だけのために残っているページ・生成・CSS・JS・テスト・ワークフローの段と、それを今の状態として書いた文書を片付ける（#645）。この指示ではマージせず、差分を作って判断待ちで止まる。issue は閉じない（閉じるのはマージの指示）。

### 決定（2026-12-05、平野さん）
- 旧ページはもう退役してよい（#645 に今着手する）

### 前提（チャット側。平野さんの決定ではない）
- docs/decisions/pros.md の 2026-12-03（CHAT-1203-PRP-47）に「旧 jpml_pros.html の退役（#645）は公開 → P1 の直後に間を置かずに行う。告知動画はその後」と「#596・#547・#237・#135 は退役（#645）の日に閉じる（#135 は閉じる前に `abs.twimg.com` の件数を数え、0件なら CSP から外せるかを確かめ、外すかは平野さんに聞く）」がある（mj-logs guide/cff709f4 の写しで確かめた）
- 退役のきっかけ（#645 の本文「`jpml_pros.html` の 301 が本番に入ったこと」）は満たされている: P1 は CHAT-1205-PRP-78 で本番の 301 を確かめた（同ログの `## 報告`。要確認）
- #645 の本文に、範囲（CHAT-1101-PRP-01 の表8と「入るリンク」の一覧、2026-11-01 時点）と「あわせて見るもの」（`jpml_pros.js`・`jpml_pros.html` 自体・`scripts/lib/pro_stats.py`・`scripts/check_ampai.py`・`scripts/fetch_youtube_channels.py` とそれを呼ぶワークフロー・`img/ogp/pros/` の参照）がある。一覧は古いので、今の origin/cloudflare で数え直す
- チャット側が 2026-12-05 の origin/cloudflare（924085f99）で見た事実（要確認）:
  - `git grep -l jpml_pros`（docs/decisions・docs/logs・handover-archive・docs/gsc を除く）は約70ファイル。コードでは `scripts/regenerate.py`・`scripts/generate_jpml_pros.py`・`scripts/lib/pro_stats.py`・`scripts/check_ampai.py`・`scripts/fetch_youtube_channels.py`・`scripts/update_sns_book.py`・`scripts/lib/meibo.py`・`scripts/lib/page.py`・`scripts/lib/url.py`・ほかの大会の生成（houou・title・wayhome・dictionary）・`style.css`・`table.js`・`assets/pro.js`・テスト十数本・`.github/workflows/check-meibo.yml`・`fetch-youtube.yml`・`workers/pros-redirect/`
  - `scripts/fetch_youtube_channels.py`（`data/youtube_channels.json`）は `generate_jpml_pros.py` と `update_sns_book.py` から参照される。pro/ の YouTube のアイコンが使うかは見ていない
  - `table.js` は `rh_results.html`・`rh_results_detail.html`・`saikyo_mens.html` も読む（消さない。jpml_pros を名指しするコメントだけの扱い）
  - `workers/pros-redirect/` のルートは `ryoei.pro/jpml_pros.html*`。この Worker と、生成が書く名前 → slug の表（`workers/pros-redirect/data.json`）は退役の後も要る（消さない）
  - `_headers` の CSP の img-src は `'self' data: https:` で、`abs.twimg.com` を名指ししていない。`pro/` の HTML に `abs.twimg.com/sticky` は0件
- 消すか残すかの基準（チャット側の案）: jpml_pros.html を作る・読む・確かめるためだけにあるもの（ページ・その JS・生成・その生成だけが使う lib の関数や定数・それを試すテスト・それだけを動かすワークフローの段・CSS）は消す。ほかのページ・pro/・Worker・ほかのワークフローも使うものは残し、jpml_pros を名指しするコメント・説明だけを今の状態に直す。部品の一部だけを jpml_pros が使うなら、jpml_pros の分だけを消す
- `jpml_pros.html` の本体も消す案（転送は Worker がルートで返すので、ファイルが無くても 301 は変わらない見込み）。`docs/notes/pros-redirect-worker.md` に「ファイルを残す」趣旨の記述があれば消さずに止まる
- 文書: `docs/` 全体・CLAUDE.md・docs/handover.md・`llms.txt` で、jpml_pros を今あるもの・今動くものとして書いた記述を直す（消すか、pro/ と Worker の記述に置き換える）。過去の計測・経緯の記録（`docs/lighthouse-baseline.md` の計測値、`docs/decisions/`・`docs/logs/`・`docs/gsc/`・handover-archive の過去の行）は残す。CLAUDE.md「構成」の例「`jpml_pros.html`」は今あるページの例に替える
- `scripts/regenerate.py` からページ `jpml_pros` を外すと、`regenerate-page.yml` の入力（`target_page` の選択肢など）・all の段の並び・`docs/notes/static-generation.md`「ページの一覧」の件数が変わる見込み（要確認）

## 手順
1. 洗い出し: 今の origin/cloudflare で、`git grep -n -e 'jpml_pros' -e 'generate_jpml_pros' -e 'pro_stats' -e 'check_ampai' -e 'youtube_channels' -e 'img/ogp/pros'`（リポジトリ全体。docs/decisions・docs/logs・docs/gsc・handover-archive の過去の行は除く）と、`generate_jpml_pros.py`・`lib/pro_stats.py`・`check_ampai.py`・`fetch_youtube_channels.py` の関数・定数の呼び出し元（ほかのページの生成・pro/・Worker・ワークフロー）を調べる。ログの `## 経過` に表（場所 → 何に使われているか・ほかの使い手〈名前〉→ 処理〈消す・コメント／説明だけ直す・残す〉→ 理由）を全件で書く。前提の事実と食い違うものも表に書く。`git branch -r --no-merged origin/cloudflare` の各ブランチが同じファイルの同じ関数・節を変えていないかも見る
2. 片付け: 表のとおりに消す・直す。lib の部品を消す前に、ほかの使い手が無いことを `git grep` で確かめる。消した後、`python3 -m unittest discover -s scripts/tests` と `workers/pros-redirect/test/` と `python3 scripts/regenerate.py --list` が通ることを確かめる。`.github/workflows/` を変えたら、CLAUDE.md「ブランチ運用」のとおり docs/notes/github-actions.md「ワークフローを変更したとき」を読み、作業ブランチで変えたワークフローを手動実行して確かめる（regenerate-page.yml なら作業ブランチの ref・入力 `check`〈と dry_run があればそれ〉。本番に書き込まない形）。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。成果物とログは別のコミット
3. 文書と #135: 前提の「文書」のとおり直す（docs/notes/static-generation.md「ページの一覧」の件数、github-actions.md の一覧、handover.md の該当行を含む）。`git grep -n 'abs.twimg.com/sticky'` の件数と出た場所（ページ・スクリプト）を表に書き、`_headers` の CSP から外すものがあるか（img-src が `https:` で名指しが無いことを含む）を報告に書く。#596・#547・#237・#135・#645 には着手中のコメントだけを書き、本文・状態・ラベルは変えない。マージの後に閉じる issue の一覧と、閉じるときに付けるコメントの案（各1〜2行）を `## 報告` の「判断が必要なこと」に書く

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 前提の事実が実物と食い違い、消すか残すかが変わる（例: `table.js` を jpml_pros しか読んでいない、Worker が `jpml_pros.html` のファイルを要る、pro/ が `fetch_youtube_channels.py` の出力を使う）。表に書いて、その項目は消さずに進め、報告の「判断が必要なこと」に書く。消す・残すの基準そのものが当てはまらない項目が出たときも同じ
- `docs/notes/pros-redirect-worker.md`・`docs/notes/redirects.md` に、`jpml_pros.html` のファイルを残すことを前提にした記述がある（ファイルは消さずに進め、報告に書く）
- jpml_pros 以外のページの生成物（HTML・JSON）が、再生成で変わる（`regenerate.py` で触った lib の分だけ全ページを作り直して比べ、変わったページと差分を報告に書いて止まる。sitemap の lastmod の揺れは除く）
- テスト・ワークフローの手動実行が、この変更で落ちる（直せるものは直してよい。直せなければ止まる）。変更と無関係な失敗は、原因を報告に書いて止まらない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- issue #645 に他セッションの着手中コメントがある

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。判断が必要なことには、上の閉じる issue の一覧とコメントの案、残した項目と理由、CSP の扱いを書く
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示（このセッションに貼られた。指示文は別のセッションに貼る想定だったが、PRP-83 は完了済みで並行は無い）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。対象の issue #645・#596・#547・#237・#135 はすべて open。#645 に他セッションの着手中コメントは無い（コメントは 2026-11-16 の論点の移し1件だけ）
- 作業ブランチ: origin/work/1205-prp-retire は無い。`git checkout -b work/1205-prp-retire origin/cloudflare`（65eac8235）
- 0章ゲート・未マージの work/ との重なり（`git branch -r --no-merged origin/cloudflare` の各ブランチの差分の行・節と比べた）:
  - work/1205-top（公開日待ち）: `docs/notes/static-generation.md`「ページの一覧」（`jpml_pros.html` の行を含む）・`docs/notes/cloudflare.md` 557行・`docs/notes/design.md` 4章・`docs/new-site-design.md` 11章・`scripts/tests/test_top_page.py` を変える。これらは触らず残した（#277）。文書のコミットの後に `git merge-tree --write-tree origin/work/1205-top HEAD` で衝突なしを確かめた
  - work/1115-rsc-autowrite（`check_unused_names.py` の68行あたりに足す）・work/1204-prp-nenpyo（`assets/pro.js` 896行）・work/1203-prp-yt（`fetch-youtube.yml` の試しのブランチ）: こちらの変更（check_unused_names.py 74・117行のコメント、pro.js 653行のコメント。fetch-youtube.yml は変えない）と行が重ならない
- 着手中のコメント: #645・#596・#547・#237・#135 に書いた
- 洗い出し（origin/cloudflare 65eac8235 で `git grep` jpml_pros・generate_jpml_pros・pro_stats・check_ampai・youtube_channels・img/ogp/pros と、消す関数の呼び手）:

| 場所 | 使い道・ほかの使い手 | 処理 | 理由 |
|---|---|---|---|
| `jpml_pros.html`・`jpml_pros.js` | 旧ページ本体。本番は Worker `mj-pros-redirect` が pro/ へ 301 しており、静的ファイルは届かない | 消した | #645 の本題 |
| `scripts/generate_jpml_pros.py`・`scripts/tests/test_jpml_pros.py` | 生成とその検査。`regenerate.py` はファイル名から対象を拾うので、消すと対象から外れる（`--list` 32→31） | 消した | 同上 |
| `generate_jpml_pros.youtube_icons()`（`update_sns_book.py` が import） | SNS ブックの YouTube の画像 | `update_sns_book.py` に `load_youtube_icons()` として移し、検査 `LoadYoutubeIconsTest` を足した | ほかの使い手がある |
| `data/youtube_channels.json`・`scripts/fetch_youtube_channels.py`・`fetch-youtube.yml` | SNS ブックの YouTube の画像（上）と帰り道の動画の情報 | 残した（docstring だけ直した） | ほかの使い手がある |
| `lib/pro_stats.py` の Stats・build・highest・in_half・contest_stats・count_lives・_latest・ampai_urls・MISSING_KEY・NOT_FOUND・SHOW_YES・houou/ouka_long_label | 成績の8列（jpml_pros だけ） | 消した。検査（BuildTest・HighestTest・ampai_urls ほか）も消した | 使い手が無くなった |
| `lib/pro_stats.py` の Sources・fetch_sources・league_maps・latest_period・periods・missing_ampai_periods・contest_names・houou_groups | `check_ampai.py`・`lib/houou_leagues.py` | 残した。docstring を直した | ほかの使い手がある。ただし `fetch_sources()` は今は使われない「最強戦」・旧「対局」・「鳳凰」の組も読む（判断へ） |
| `scripts/check_ampai.py`・`check-meibo.yml` | houou/・ouka/ の進行中の期の Ampai のリンクの欠けを知らせる | 残した。docstring・サマリの文を直した。ワークフローのコメント（check-meibo.yml 12行）は変えない | ほかの使い手がある。ワークフローを変えると手動実行（issue を書く）が要る（判断へ） |
| `generate_houou_pages.current_league_table()` | jpml_pros の「鳳凰」の列だけ | 消した。コメント2か所を直した | 使い手が無くなった |
| `lib/pro_sheet.py` の `HOMETOWN` | jpml_pros だけ | 消した。`RETIRED` は `test_pro_sheet` が使うので残した | 同上 |
| `style.css` の `img.pros`・`#pros_table` の一式（`--mj-pros-table-width`・`button.mj-sort` を含む）・`body:has(#pros_table) .mj-lead` | jpml_pros だけ（`git grep` で他の HTML・JS・生成に無いことを確かめた） | 消した。共通クラスの説明の「jpml_pros」は「旧」に直した | 同上 |
| `table.js` のコメント2行・`assets/pro.js` 653行のコメント | jpml_pros への言及 | 直した | 実体が無くなった |
| `check_unused_names.py`・`meibo.py`・`url.py`・`houou_leagues.py`・`page.py`・`wayhome.py`（警告の文と `test_wayhome_check`）・`generate_resource_dictionary.py`・`generate_title_pages.py`・`generate_video_wayhome.py`・`generate_wayhome_episodes.py`・`regenerate.py`（例）・`update_sitemap_lastmod.py`（例）・`test_title_check`（JpmlProsCheckTest）・`test_regenerate`（例のページ）・`test_og_image`・`test_x_images` | 現状として jpml_pros を書くコメント・例・検査 | 直した（検査は対象ごと消した・例を差し替えた） | 実体が無くなった |
| `workers/pros-redirect/*`・`_redirects`・`scripts/tests/test_redirects_inventory.py`・`generate_pro_pages.py` の 301 の表のコメント・`regenerate.py` 94行・`sitemap-pages.xml` の除外のコメント | 旧 URL の 301 | 残した | `docs/notes/pros-redirect-worker.md`・`redirects.md` のとおり旧 URL は Worker が受ける（ファイルが残ることは求めていない） |
| `scripts/tests/test_top_page.py` 523行 | 旧 URL の一覧 | 残した | work/1205-top と重なる |
| `img/note.svg`・`img/x.png`・`img/youtube.svg` | `lib/sns_icons` とその検査 | 残した | ほかの使い手がある |
| `img/ogp/pros/` | 2026-11-01 に `img/ogp/pro/` へ移済み。参照は決定・ログ（記録）だけ | なし | 既に無い |
| `abs.twimg.com/sticky` | 配信するページでの出現: 0件（旧 jpml_pros.html に11件あった）。残りは `DEFAULT_AVATAR_PREFIX`（`generate_books_pages.py`・`lib/x_images.py`）・検査・文書 | なし | CSP（`_headers` の img-src は `'self' data: https:`）は host を名指ししておらず、外す行が無い（判断へ） |
| `llms.txt` | jpml_pros の行は無い | なし | — |
| ワークフロー | `check-meibo.yml` 12行・`fetch-youtube.yml` 6行のコメントに jpml_pros が残る | 変えない | 変えると手動実行が要り、どちらも issue・コミットを書く（判断へ） |

- 文書（現状を書くものだけ直した。経緯の記録は残した）: CLAUDE.md（ページ本体とロジックの例を `resource_dictionary`）・handover.md（名簿の読み手・YouTube アイコンの行・`対象:` の例）・static-generation.md（ページの一覧の外: 共通部品の節・jpml 固有の5項目を1項目の退役の注記と現状の3項目に・在籍者の生成物・ページ側の JS・check_image_links・型Aの表の方針）・ogp.md・mj-lead.md・sns-book.md・title-pages.md・video-wayhome.md・houou-top.md・session-network.md・search-for-agents.md・pro-pages.md・design.md（2章の表）・a11y-manual-check.md（退役の注記）・new-site-design.md（8・9章）。残した記録: lighthouse-baseline・astro-migration-study・decisions-2026-09-13-review・review-followup-instructions・site-findings・handover-archive-2026・gsc/・cloudflare.md の計測・saikyo-page-design.md・pros-redirect-worker.md・redirects.md
- 確かめ（コード 0b2305a4b）: `python3 -m unittest discover -s scripts/tests` 2655 件 OK（前は 2690。jpml の検査を消した分）。node: pros-redirect 7・ask 257・scheduler 47・scripts/tests/js 29 すべて pass。`regenerate.py --list` 31ページ（jpml_pros なし）。消した名前の参照の残りを `git grep` と AST（未使用の import）で確かめた
- 文書のコミット（docs のみ）を push。全ページの dry run（`regenerate-page.yml`、target_page=all・dry_run・compare_ref=cloudflare、run 47498375794）を 08:18 UTC に起動した
- 前提の確かめ: 本番の `/jpml_pros.html` は 301 で `/pro/`、`?name=白鳥翔` は `/pro/sho.shiratori.23/` へ（08:3x UTC、UA mj-internal）。退役のきっかけは満たされている。`docs/notes/pros-redirect-worker.md`・`redirects.md` にファイルを残す前提の記述は無い（転送は Worker のルートで返す）。前提の `table.js` は rh_results・rh_results_detail・saikyo_mens も読む（コメント2行だけ消した）、pro/ は `fetch_youtube_channels.py` の出力を直接は読まない（SNS ブック経由）で、前提と合っていた
- 全ページの dry run（比べ）: 1回目（run 47498375794）は `compare_ref=cloudflare` と書いたため比べの段で `fatal: invalid reference: cloudflare`（ランナーにあるのは `origin/cloudflare`。github-actions.md に書いてある書き方を外した私の誤り。こちらのコードでの生成は通っていた）。2回目（run 47498866331、`compare_ref=origin/cloudflare`）は success、注釈「compare: 差分なし」。jpml_pros 以外の生成物は cloudflare のコードと同じ。警告「「プロ」シートに該当する選手がいないため、Xの写真を出しません: タマシュ・エルドス」は帰り道の既存のデータの警告（文言だけこの変更で「プロ」シートに直した）
- サブエージェントのレビュー（1回）: 指摘6件。
  - (1) static-generation.md「型Aの表の方針」の「列ヘッダのソートを持つページは無い」は pro/ の `.mj-pro-sort` と食い違う → 範囲を型A（`.mj-table`）に限って直した
  - (2) 「ページの一覧」（ルート直下の件数・型A・15列の行）が古い → work/1205-top と重なるので触らない（判断へ）。同じ文書の466行「title 系の3本（title_pages・jpml_pros・jpml_test）」は重ならないので直した
  - (3) `generate_title_pages.final_counts()` の呼び手が無くなった → `check_unused_names.py` 69行（work/1115-rsc-autowrite の変更の範囲）が名指ししているので残した（判断へ）
  - (4) `pro_stats.fetch_sources()` が使わないタブを読む → 判断へ（既に挙げていた）
  - (5) ワークフローのコメント2か所 → 判断へ（既に挙げていた）
  - (6) design.md の `style.css` の行番号が古い → 変更前からのずれで、この変更が起こしたものではない。直さない
  - 問題なしと確かめた点: 消した名前の参照0件、`load_youtube_icons()` は旧関数と実データで一致（77件）、削除は4ファイルだけ、`_redirects` の1行目は無変更、CSS の削除はほかのセレクタを巻き込んでいない。テスト: Python 2656 OK、pros-redirect 7 pass
  - 直したのは文書だけ（コードは変えていない）ため、2回目のレビューはしない

## 報告
- 状態: 判断待ち / 続き: CHAT-1205-PRP-85
- ブランチ: work/1205-prp-retire
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp-retire/docs/logs/CHAT-1205-PRP-84.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-prp-retire
- 確認用URL: なし（配信するページの見た目は変えていない。jpml_pros.html は本番では Worker が 301 し、ファイルは届いていない）
- マージ: 未（指示どおり判断待ち）
- issue: #645（ほかに #596・#547・#237・#135 に着手中のコメント）
- 判断が必要なこと:
  1. マージしてよいか。jpml_pros.html・jpml_pros.js・generate_jpml_pros.py とその検査を消し、jpml_pros だけの関数・定数・CSS を外した。生成物の差は無い（全ページの dry run の比べで「差分なし」）
  2. マージの後に閉じる issue とコメントの案:
     - #645: 「jpml_pros.html・jpml_pros.js・generate_jpml_pros.py と、それだけが使っていた関数・CSS・検査を消した。旧 URL は Worker mj-pros-redirect が pro/ へ 301 し続ける。」
     - #596: 「jpml_pros.html の退役（#645）でページが無くなったため、この issue の対象も無くなった。続きは pro/ で扱う。」
     - #547: 同上の文
     - #237: 同上の文
     - #135: 「配信するページの abs.twimg.com/sticky は0件になった（旧 jpml_pros.html の11件が最後）。CSP の img-src は 'self' data: https: で host を名指ししておらず、外す行は無い。」（閉じるか、残す目的があるかは平野さん）
  3. CSP: `_headers` の img-src は `'self' data: https:`。`abs.twimg.com` の名指しは無く、外すものは無い。`https:` を絞るかは別の話で、今回は触っていない。`abs.twimg.com/sticky` は `DEFAULT_AVATAR_PREFIX`（generate_books_pages.py・lib/x_images.py、既定のアバターを見分ける定数）と検査・文書にだけ残る
  4. work/1205-top と重なるため触らなかったもの（#277）: docs/notes/static-generation.md「ページの一覧」（ルート直下の件数「8ページ」・「ビルド時生成（型A・15列）| 1 | jpml_pros.html」の行）、docs/notes/cloudflare.md 557行、docs/notes/design.md 4章、docs/new-site-design.md 11章、scripts/tests/test_top_page.py。1205-top のマージの後にまとめて直す必要がある
  5. 残した項目:
     - `generate_title_pages.final_counts()`: 呼び手が無くなったが、`check_unused_names.py` 69行（work/1115-rsc-autowrite と重なる）が名指ししているので残した。消すかは 1115-rsc-autowrite の後
     - `lib/pro_stats.fetch_sources()` が、今は使わない「最強戦」タブ・旧「対局」・「鳳凰」の組も読む（毎朝の check_ampai で読む。旧「対局」を消すと Ampai の検知も落ちる）。読む範囲を絞るか
     - `.github/workflows/check-meibo.yml` 12行・`fetch-youtube.yml` 6行のコメントに jpml_pros が残る。直すと手動実行（issue・コミットを書く）が要るので変えていない
     - `fetch_youtube_channels.py`・`data/youtube_channels.json`: 今は SNS ブックの YouTube の画像と帰り道の動画の情報のため。残す前提で、退役させるかは別の判断
- 未確認の項目: なし
- エラー: 1回目の dry run を `compare_ref=cloudflare` で起動し、比べの段が参照の誤りで失敗した（`origin/cloudflare` で起動し直して success）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ad0daefc）: https://github.com/retroeater/mj-logs/tree/main/guide/ad0daefc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ad0daefc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ad0daefc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ad0daefc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ad0daefc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ad0daefc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ad0daefc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md
