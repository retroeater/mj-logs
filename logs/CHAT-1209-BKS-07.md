# CHAT-1209-BKS-07

- 着手日時: 2026-12-09
- 対象issue: #692, #429
- ブランチ: work/1209-bks
- 着手時HEAD: 3f2e202fa6（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：books/（書籍の一覧と個別ページ）を廃止する（消して 404。pro/・top/ の書籍の面と mj_書籍の同期は残す） Chat-Ref: CHAT-1209-BKS-07 マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たさなければマージせず止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-bks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-09-22 から凍結していた books/（書籍の一覧と個別ページ、noindex）を廃止する。書籍は pro/ の個別ページと top/ に出ているので十分なため。books/ だけが使う生成・部品・文書の記述を外し、技術的負債を残さない。
決定（2026-12-09、平野さん）

* books/ は廃止する。書籍は連盟プロのページ（pro/ の個別ページ）とサイトのトップ（top/）に表示されれば十分なため（包括レビューのチャット〈系列 SRV〉での決定。平野さんの言葉「books/ は廃止します、書籍は連盟プロのページ（と top/ ）に表示されれば十分なので」）。対応は BKS の系列に任された
* 廃止の形: books/ のページは消して 404 にする（/pro/ などへの転送は足さない）
* 下の「止まる条件」に当たらなければ、プレビューの確認なしでマージしてよい
* （2026-12-08 の決定は変えない）mj_書籍のカレンダーの同期は残す（run-daily のジョブ books、リンク先は楽天ブックス）

前提（チャット側。平野さんの決定ではない）

* SRV のチャットが cloudflare cdf4ecd で確かめたこと（要確認）: books/ の下に 191 ファイル（全ページ noindex）。`navbar.js`・`llms.txt`・`sitemap.xml` に books の行は無い。`_redirects` に books を含む行が3行。`sitemap-books.xml` がある（`sitemap.xml` からは参照されていない）。books/ は今も古い黒いナビ（Bootstrap の navbar）を使う唯一の系統
* 消す範囲は「books/ だけが使うもの」すべて: books/ の HTML、`sitemap-books.xml`、`_redirects` の books の行（`/books` の末尾スラッシュ付けを含む）、`assets/books.js`、`style.css` の books/ 専用の節、`scripts/generate_books_pages.py`（と `scripts/regenerate.py` の `books_pages`・`FROZEN_FROM_ALL`）、books/ のための書き出し・テスト、`check-assets.yml` などの books/ の参照。範囲はファイル名で決めず「books/ を参照する箇所すべて（ワークフロー・部品・スクリプト・テスト・文書）」を `git grep` で洗い出して決める
* 残すもの: pro/・top/ の書籍の面と、mj_書籍の同期（`scripts/sync_books_calendar.py`、2026-12-08 に戻した）が使うもの。`data/rakuten_books.json`・`scripts/fetch_rakuten_books.py`・週次の楽天の取得・「書籍」シートの読み取り。今これらが `generate_books_pages.py` の定数・関数（`SHEET_NAME`・`isbn_digits()` など）を読んでいれば、`scripts/lib/` など残る場所へ移してから消す（振る舞いは変えない）
* 転送の一覧（docs/notes/redirects.md、常設 #568）に books の行があれば消す（末尾スラッシュ付けの「常設」の表の `/books` を含む）。`test_redirects_inventory.py` などのテストと一致させる
* 文書: docs/notes/books-freeze.md・books-covers.md は、books/ の廃止で役目を終える記述を消すか「廃止の記録」に縮める（楽天の規約・保存期限など pro/・top/ に効く記述は、pro/ か楽天の取得の文書へ移す）。docs/notes/books-calendar.md は同期の文書として残し、リンク先や books/ の記述を今に合わせる。ガイド文書（CLAUDE.md・docs/handover.md・docs/notes/ の各文書・docs/new-page-checklist.md の実例の表を除く）に残る books/ の記述も洗い出して直す。決定は docs/decisions/README.md に従って分野のファイルへ（BKS の系列は docs/decisions/cloudflare.md に書いてきた）
* issue: #429（書籍ページの公開）は廃止の理由と SHA を書いて not planned で閉じる。#692（書籍のリニューアル）はコメントだけで開けたまま（mj_書籍の同期の確認が 2026-12-10 まで残る。閉じるのはチャット側の次の指示）。#646（PRP の系列）・#97（閉じている）は変えない

手順

1. #692・#429 に他セッションの着手中コメントが無いことを確かめ、#692 に着手中のコメントを書く。`git grep` で books/・`books_pages`・`generate_books_pages`・`books.js`・`sitemap-books` を参照する箇所をすべて洗い出し、「消す」「移す」「残す」に分けた表（ファイル・行・理由）をログに書く。`git branch -r --no-merged origin/cloudflare` の各ブランチがその範囲を変えているかを確かめてログに書く。
2. 表のとおりに消す・移す・直す。pro/・top/ を作り直して差分が0であること、mj_書籍の同期を手動実行の dry-run（書き込まない）で動かして追加・更新・削除・警告の件数をログに書くこと、`scripts/tests/` を全部実行することで、残すものが壊れていないことを確かめる（スプレッドシートを読み書きする実行〈ほかのセッションの分を含む〉が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。
3. 「止まる条件」に当たらなければ cloudflare へマージし、本番の `https://ryoei.pro/books/` と個別ページ1枚（`?v=<未使用の値>` 付き）が 404、pro/ の個別ページ1枚と top/ の書籍の面が今までどおりであることを確かめる。#429 を閉じ、#692 に結果（消したもの・移したもの・マージの SHA）をコメントする。

止まる条件

* 残すもの（pro/・top/ の書籍の面、mj_書籍の同期、楽天の取得）を作り直した差分が0にならない、または移す前後で振る舞いが変わる
* mj_書籍の同期の dry-run が失敗する、または更新・削除・警告が1件でもある（追加は、2026-12-09 の初回の書き込みの後なので0の見込み。0でなければ件数と中身を書いて止まる）
* `scripts/tests/` のテストが1件でも失敗する
* 作業ブランチの差分に、手順1の表に無いファイルの変更が入る（取り込みで入るものを除く）
* 本番で `/books/` か個別ページが 404 にならない（キャッシュを外して3回まで確かめ直し、それでも 404 でなければ書いて止まる）
* 未マージの work/ ブランチが手順1の表の同じ箇所を変えている、または取り込みで両立しない衝突になる（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 前提が実物と食い違い、消すか残すかの判断がつかない
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-BKS-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。`BKS` は BKS-01〜06 と同じチャットの続き
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0章: 「指示」欄の末尾と指示文の最後の行が一致
- 作業ブランチ: `work/1209-bks` はローカル・リモートとも無かったので、`git checkout -b work/1209-bks origin/cloudflare`（3f2e202fa6）で作った
- #692 は open、#429 は open（状況: 保留）。どちらにも他セッションの着手中コメントは無かった。#692 に着手中のコメント（7535943540）を書いた

### 前提の確かめ（cloudflare 3f2e202fa6）

- books/ の下は 191 ファイル（`git ls-files books | wc -l`）で、全ページに noindex が入っている（noindex の無いページは0）
- `navbar.js`・`llms.txt`・`sitemap.xml` に books の行は無い（どれも0）
- `_redirects` で books を含む行は3行: `/books  /books/  301`・`/books/  /books/index.html  200`・`/resource_books.html  https://booklog.jp/users/retroeater  301`
  - 3行目は「リソース > 書籍」の旧 URL の転送（#568 の一覧で常設）で、books/ ではない。残す側に分けた（下の表）
- `sitemap-books.xml` はあり、`sitemap.xml` からは参照されていない
- 「古い黒いナビ」は確かめられなかった: books/index.html は `../navbar.js` を読んでいて、Bootstrap の `navbar-dark`・`navbar-expand` を含むページは0。#692 のコメント（AIC-88）は「191件が古い形のまま」としている。廃止の判断には影響しない

### 洗い出し（`git grep -n -E "books/|books_pages|generate_books_pages|books\.js|sitemap-books"`。docs/logs・docs/decisions・handover-archive は記録なので対象外）

| ファイル（行） | 分け | 理由 |
|---|---|---|
| `books/`（191ファイル） | 消す | 廃止（404 にする） |
| `sitemap-books.xml` | 消す | books/ だけのサイトマップ |
| `assets/books.js` | 消す | books/ の一覧の絞り込みだけが読む |
| `_redirects:1195-1196`（`/books` の 301・`/books/` の 200） | 消す | books/ の転送 |
| `_redirects:1245`（`/resource_books.html` → booklog） | 残す | 旧「リソース > 書籍」の転送。books/ ではない（#568 の常設） |
| `scripts/generate_books_pages.py` | 消す（定数・関数は移す） | books/ の生成 |
| `scripts/tests/test_books_pages.py` | 消す | books/ の生成のテスト |
| `scripts/regenerate.py:50-51,104-105,144-145`（`books_pages`・pro_pages の依存・`FROZEN_FROM_ALL`） | 消す | books/ の生成の登録 |
| `scripts/tests/test_regenerate.py:17,111-112` | 直す | `books_pages` を例に使っている |
| `scripts/generate_pro_pages.py:37,563,568,584,596,614,617,637,640,1112`（`books_pages.SHEET_NAME`・`COVERS_PATH`・`RELEASE_DATE_RE`・`isbn_digits`・`RAKUTEN_CREDIT_HTML`）とコメント 183・188・604 | 移す | pro/ の書籍の面が使う。`scripts/lib/other_book.py` へ移して参照を付け替える |
| `scripts/generate_top_page.py:553`（`pro_pages.books_pages.RAKUTEN_CREDIT_HTML`）・`scripts/tests/test_top_page.py:402` | 移す | top/ の書籍の面のクレジット |
| `scripts/fetch_rakuten_books.py:5,38,100,104,111,157,158,167`（`books.SHEET_NAME`・`books.isbn_digits`） | 移す | 週次の楽天の取得が使う |
| `scripts/sync_books_calendar.py:9,33,65,171,207,211,214,217`（`books.SHEET_NAME`・`isbn_digits`・`BAD_CHARS_RE`） | 移す | mj_書籍の同期が使う |
| `scripts/tests/test_other_book.py:18-20`（読み手の表） | 直す | `generate_books_pages.py` の行を消し、移した名前に合わせる |
| `scripts/tests/test_pro_books.py:96,114`（`pro.books_pages.COVERS_PATH` の差し替え） | 直す | 移した先を差し替える |
| `scripts/check_unused_names.py:35,55`（`PAGE_EXCLUDED_DIRS` の books・`generate_books_pages.build_authors`） | 消す | books/ が無くなる |
| `scripts/tests/test_unused_names.py:247`（`books/b.html` で除外を確かめる） | 直す | 上に合わせる |
| `scripts/research_candidates.py:507`（`SNS_PAGE_DIRS` の books） | 消す | 読むページが無くなる（無いディレクトリは os.walk が空なので、振る舞いは同じ） |
| `.github/workflows/check-assets.yml:94`（最上位の許可の books） | 消す | ディレクトリが無くなる |
| `.github/workflows/regenerate-page.yml:165,169-170`（コメント） | 直す | 取得の目的を pro/・top/ に |
| `scripts/lib/page.py:52`（コメント「旧 img/ogp.png は books/ が使う」） | 直す | 旧画像は promo_video の締めが使うので画像は残す |
| `scripts/tests/test_og_image.py:32-34,72`（books/ だけ旧画像を許す） | 消す | books/ が無くなる |
| `scripts/tests/test_search_clear.py:4,64-68`（books/index.html を読む） | 直す | ファイルが無くなる |
| `scripts/tests/test_breadcrumb_json_ld.py:25`（コメント） | 直す | books/ の除外の記述 |
| `scripts/tests/test_navbar.py:101`・`test_new_site_column.py:319`・`test_top_page.py:1017` | 残す | URL の形の否定の例で、ファイルに依らない |
| `scripts/tests/test_fetch_rakuten_books.py:55`（コメント） | 直す | books/ の範囲の記述 |
| `style.css:2941-` の書籍の節（`.mj-books`・`.mj-books-grid`・`.mj-book-*` のうち books/ だけのもの）とコメント 180・3669・5168-5169・7328 | 消す／直す | books/ 専用。pro/・top/ の `.mj-pro-books` は残す |
| `docs/notes/books-freeze.md`・`books-covers.md` | 縮める | 「廃止の記録」に。楽天の規約・保存期限は残る側（pro/・楽天の取得）の文書へ |
| `docs/notes/books-calendar.md:7-9,25,32` | 直す | 参照先を移した名前に |
| `docs/notes/redirects.md:15`（`/books`） | 消す | 転送の一覧 |
| `docs/handover.md:63,124,235,237`・`docs/notes/static-generation.md:255,282,293,379,442`・`cloudflare.md:560,563`・`design.md:69`・`ogp.md:12,17`・`live-page-design.md:147`・`search-for-agents.md:96,102`・`sns-book.md:13,16`・`pro-pages.md:54` | 直す | books/ の記述（ページの一覧の件数を含む） |
| `docs/new-page-checklist.md:12,99-111` | 残す | 実例の表（指示で除外） |
| `docs/decisions/cloudflare.md` | 足す | この指示の決定 |

### 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）

| ブランチ | 上の表のファイル | 同じ箇所か |
|---|---|---|
| `work/1208-prp-note`（PRP-132、2026-12-09 00:21Z が最新） | generate_pro_pages.py・fetch_rakuten_books.py・regenerate-page.yml・books-covers.md・pro-pages.md・style.css・test_fetch_rakuten_books.py | **同じ箇所**。移す対象の行を変えている（`load_covers` の `read_json(books_pages.COVERS_PATH, …)` を `path or books_pages.COVERS_PATH` に、fetch の `books.isbn_digits(...)` の行を書き換え）。さらに新しい CD の面で `books_pages.RAKUTEN_CREDIT_HTML` を新しく使い、books-covers.md に「CD」の節を足している |
| `work/1205-top`（TOP-38、判断待ち） | test_top_page.py:1017 ほか | 1017 は同じ行を変えている（`/jpml_pros.html` → `/pro/`）が、この行は「残す」。regenerate.py・_redirects・check-assets.yml は別の箇所 |
| `work/1115-rsc-autowrite` | check_unused_names.py・research_candidates.py | 別の箇所（`PAGE_EXCLUDED_DIRS`・`SNS_PAGE_DIRS` の行は変えていない） |
| `work/1204-prp-nenpyo` | generate_pro_pages.py・style.css・pro-pages.md | books の参照の行は変えていない |
| `work/1103-ryo5` | github-actions.md | 表に入れていない（books/ の記述なし） |
| `work/1130-prp-pre`・`work/1209-uhb` | なし | — |

### 止めた

- 止まる条件「未マージの work/ ブランチが手順1の表の同じ箇所を変えている」に当たったので、手順2（消す・移す・直す）に入らずに止めた。コード・生成物・シートは変えていない
- work/1208-prp-note は `generate_books_pages` の定数を新しく使うコード（CD の面）を足している。先にこちらで `generate_books_pages.py` を消すと、あちらは cloudflare を取り込んだときに `load_covers` の行が両立しない衝突になり、解いた後も `books_pages` が無くて動かない

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-BKS-08
- ブランチ: work/1209-bks
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-BKS-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-bks
- 確認用URL: なし
- マージ: 未（止まる条件に当たった。差はログと決定だけ）
- issue: #692, #429
- 判断が必要なこと:
  - 未マージの work/1208-prp-note（PRP-132、CD・記事の面）が、移す対象の参照と同じ行を変えている。generate_pro_pages.py の `load_covers` と fetch_rakuten_books.py の取得の行がそれに当たる。さらに `generate_books_pages` の定数（`COVERS_PATH`・`RAKUTEN_CREDIT_HTML`）を新しく使っている。次のどれにするか
    - (a) work/1208-prp-note のマージを待ってから、この指示をやり直す（推奨。表はそのまま使え、移す箇所に CD の面の参照が加わるだけ）
    - (b) 先に books/ を廃止し、work/1208-prp-note の取り込みのときに PRP の側で参照を付け替える（あちらは衝突を解いた後も、付け替えるまで動かない）
    - (c) generate_pro_pages.py・fetch_rakuten_books.py の import の行だけを `from lib import other_book as books_pages` のように付け替え、同じ行を避ける（別名が残り、「技術的負債を残さない」に反する。後で名前を直す指示が要る）
  - `_redirects` の books を含む3行のうち、`/resource_books.html` → booklog は books/ ではなく、旧メニューの転送（#568 の常設）なので残す側に分けた。廃止に含めるならその旨の指示が要る
  - 前提「books/ は今も古い黒いナビを使う唯一の系統」は確かめられなかった（books/ は `../navbar.js` を読み、`navbar-dark` を含むページは0）。廃止の判断には影響しない
- 未確認の項目: なし（手順2・3は行っていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 72e0ac08）: https://github.com/retroeater/mj-logs/tree/main/guide/72e0ac08

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/72e0ac08/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
