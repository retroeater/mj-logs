# CHAT-1223-JBK-17

- 着手日時: 2026-12-23
- 対象issue: #576
- ブランチ: work/1223-jbk
- 着手時HEAD: d05af98a63

## 指示

【Claude作成】Claude Code 向け指示：女流勉強会 /study/ を公開する（#576。noindex を外し、メニュー「番組」・サイトマップ・llms.txt に載せ、プレビューで止まる）
Chat-Ref: CHAT-1223-JBK-17
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-jbk の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-jbk を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
未公開の女流勉強会（一覧 study/index.html・各話 study/）を、docs/new-page-checklist.md の「段2 公開する」の手順で公開できる形にし、プレビューで止める（#576）。マージは、チャット側がプレビューを見て平野さんに別に聞いた後の指示で行う。
決定（2026-12-23、平野さん）

* 一覧の冒頭の紹介文（`scripts/generate_study.py` の `HERO_DESC` の「最新話から講師の名前で振り返れます。」）も「講師の名前等で」に直す
* 女流勉強会の公開は、`navbar.js` を変える未マージの work/1221-top（「はじめての方へ」）・work/1223-abt（「このサイトについて」）より先に行ってよい（後から入るほうが衝突を解く）

決定（以前の日付、平野さん。docs/decisions に記録済み。ここでは写すだけで、記録し直さない）

* 公開の日は 2026-12-23。生徒の名前がそろうのを待たず、名前は入った回から順に出す／メニュー「番組」での位置は「Mつく」の下（docs/decisions/study.md「2026-12-09（CHAT-1209-JBK-14）」）
* 一覧の説明文と検索欄の読み上げを「講師の名前で検索できます」から「講師の名前等で検索できます」にする（この公開の指示で変える）／メニュー「番組」に足すのはこの指示で行い、トップの「番組」の面（`scripts/generate_top_page.py`・`index.html`・`top/`）は変えない（公開のマージの後に TOP の系列が足す）（docs/decisions/study.md「2026-12-09（CHAT-1209-JBK-15）」）
* 一覧の meta description（og:description も）の「講師の名前で検索できます」も、この公開の指示で「講師の名前等で」に変える（docs/decisions/study.md「2026-12-17（CHAT-1217-VDS-01）」）

前提（チャット側。平野さんの決定ではない）

* 変えるファイルの一覧は、#576 のコメント（CHAT-1209-JBK-15 が写したもの）にある。それを読んで出発点にし、行番号・今の文言は実物で確かめる（12/9 以降に CHAT-1217-VDS-01・CHAT-1218-VDS-02・CHAT-1223-WKP-81 などが study の周りを変えている。食い違いは止まらずに経過に書き、実物に従う）
* 12/23 の朝の時点で、未マージの work/ のうち study の周りのファイルに触れるものとして、work/1221-top・work/1223-abt（`navbar.js`・`llms.txt`・`sitemap-pages.xml`・`docs/notes/static-generation.md`・`scripts/tests/test_navbar.py`）、work/1223-gmf（`docs/notes/video-study.md`）、work/1223-mbf（`docs/notes/redirects.md`）、work/1221-eks（`sitemap-wayhome.xml`）をチャット側が REST で見た（要確認。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直す）。上の決定のとおり、navbar.js などの同じファイルの別の箇所の重なりでは止まらない
* 生徒の名前は、ログ・issue・指示文に書かない（件数だけ）。docs/notes/video-study.md のとおり
* チャット側の判断: 効果の見方（段2の「着手前」の2つ目）は、ほかの番組（帰り道・Mつく・プロテスト）の今の扱いに合わせる（計測の名前を足しているか、Search Console の数字を残しているか）。合わせ方を仮置きで決め、「未確認の項目」に書く
* チャット側の判断: 最上位のフォルダ `study` が、`navbar.js` の分岐と AI 検索の系統の一覧（docs/new-page-checklist.md「作る段の確かめ」の最上位のフォルダの行）に入っているかを確かめる（要確認）。入っていなければ足すのは止めずに、差分の形を経過に書き、判断が必要なことに挙げる（受け持ちは TOP・AIC）

手順

1. #576 の本文とコメント、#580・#564 の状態（Open/Closed）を読み、経過に書く。#576 に着手中のコメントを書く（本文・状態・ラベルは変えない）。段2の「着手前」の `regenerate-page.yml` の手動実行（作業ブランチの ref・入力 `check`・`target_page` は一覧と各話）を行い、生成が止まらないことと、生徒の名前の入った回の件数（全回の数との比）を経過に書く。
2. 段2の「変更」の項目を、1つの作業ブランチで行う。上の「決定」の文言の変更（説明文・検索欄の読み上げ・meta description・og:description・紹介文）を含める。メニュー「番組」に女流勉強会を「Mつく」の下へ足す。ワークフロー（`regenerate-page.yml`・`regenerate-sitemap.yml` など）を変えたら、マージの前に作業ブランチで手動実行して確かめる（CLAUDE.md「ブランチ運用」）。テストを回し、自己レビュー（docs/notes/self-review.md）を受ける。
3. プレビューで、一覧・各話（生徒の名前の入った回と入っていない回の両方、メンバー限定の回があればそれも）と、どのページでもメニュー「番組」に女流勉強会が出ることを確かめ、確認用 URL を最終報告に書いて止まる。段2の「公開後の確かめ」はマージの後の指示で行うので、ここでは行わない。#576 に結果をコメントする（本文・状態は変えない）。

止まる条件

* #576 が閉じている、他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ行・同じ関数・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`navbar.js` のメニュー「番組」の並びの行そのものが重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 手順1の手動実行で生成が止まった（直さずに止まり、止まった理由を書く）
* 決定に無い文言・位置を選ぶ必要が出た、トップの「番組」の面（`scripts/generate_top_page.py`・`index.html`・`top/`）を変える必要が出た
* 差分が、段2の「変更」の項目と上の決定から予定できる範囲の外に出た
* 公開される生成物の全部の文字（HTML・JSON・サイトマップ・llms.txt）とログに、生徒の名前が出る形になった（生成物のページの生徒の節は除く）
* マージはしない（「マージ:」の行のとおり）。cloudflare への push が要る場面が出たら、別の手段を試さずに止まる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-JBK-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致することを確かめた。Chat-Ref の重複なし（コミット・ログとも）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている。`XXX`（JBK）は既存の系列の続き
- 作業ブランチ: work/1223-jbk はローカル・リモートとも無かったので `git checkout -b work/1223-jbk origin/cloudflare` で作った
- 手順1:
  - #576: Open（ラベル「分野: UI/UX」）。他のセッションの着手中のコメントは無い（直近は 2026-12-16 の CHAT-1217-VDS-01 の結果）。本文の「段2のチェックリスト」は docs/new-page-checklist.md の今の段2より古い形（効果の見方・共有ボタン・canonical の基準の行が無い）。進め方は今の new-page-checklist.md に従う。着手中のコメントを書いた
  - #580（新しい回の知らせ）: Closed。#564（Actions の整理）: Open
  - 公開で変えるファイルの出発点は #576 の 2026-12-09 のコメント（CHAT-1209-JBK-15 が写したもの）
  - 未マージの work/ で study の周りのファイルに触れるもの（`git branch -r --no-merged origin/cloudflare` で確かめ直した）:
    - work/1221-top: `assets/nav.js`・`docs/notes/static-generation.md`・`llms.txt`・`navbar.js`・`scripts/tests/test_navbar.py`・`sitemap-pages.xml`
    - work/1223-abt: 上と同じに加えて `_redirects`・`scripts/regenerate.py`
    - work/1223-gmf: `docs/notes/video-study.md`（と自分のログのフォルダの画像）
    - work/1221-eks: `sitemap-mtsuku.xml`・`sitemap-wayhome.xml`（`sitemap-study.xml` は無い）
    - work/1223-mbf: 今は `docs/notes/redirects.md` を変えていない（前提の「要確認」と食い違い。止まる条件には当たらない）
    - navbar.js: work/1221-top・work/1223-abt の差分は、NAV_ITEMS の末尾（「良栄」の後）に1行足すことと、コメントの1行・分岐のコメントの書き換え。「番組」の並びの行には触れていない（止まらない）
  - 最上位のフォルダ `study`: `navbar.js` の分岐（`/^\/(wayhome|exam|mtsuku|study|live)\//`）、`assets/nav.js` の `ASK_SECTION_DIRS`、`workers/ask/src/ask.mjs` の `SECTIONS`、`docs/notes/ask-worker.md` の表に入っている。足すものは無い
  - `regenerate-page.yml` の手動実行: run 51212038540（ref は work/1223-jbk、`check: true`、`target_page: study study_episodes`）が success。`check: 止まるページなし`。study・study_episodes とも「検査: 通りました（40回）」、警告は各3件（「別名」の行で変換後がシートに無い3件。生成は止まらない。名前はログに写さない）
  - 生徒の名前の入った回: 0/40（ジョブのログ「生徒の写真: 生徒の名前を入れた回はありません」）。名前は入った回から順に出す決定（2026-12-09）のとおり、0回でも進める
- 手順2（段2の「変更」、1つの作業ブランチ）:
  - 効果の見方（仮置き）: ほかの番組（帰り道・Mつく・プロテスト）は、自ドメインの計測（docs/notes/hit-worker.md）に専用の名前を足していない。`workers/hit/src/hit.mjs` の `SECTIONS` に前から `study` があり、一覧・各話とも `assets/hit.js` を読む（`grep -c hit.js` が study・mtsuku・exam・wayhome の一覧で各1）ので、`visit` の件数で見る形にそろえた。Search Console の公開前の数字は残していない（noindex で表示は無いはずという見込み。確かめていない）
  - noindex: `scripts/lib/study.py` の `NOINDEX_TAG` を消し、`generate_study.py`・`generate_study_episodes.py` の `extra_head` から外した。「未公開」の docstring 3か所を公開の記述にした
  - 文言（決定）: 一覧の説明文（`META.description`。meta description・og:description・本文の `.mj-lead` に出る）を「最新話から講師の名前等で検索できます。」、`HERO_DESC` を「…講師の名前等で振り返れます。」、検索欄の読み上げ（`build_filterbar_html` の aria-label）を「講師の名前等で絞り込み」にした。今の読み上げの文言は「講師の名前で絞り込み」で、決定の「講師の名前で検索できます」とは違った（JBK-15 のコメントで書いた事実）。「名前で」を「名前等で」にする決定の趣旨どおり、ほかの語は変えていない
  - canonical: 一覧に自分自身の canonical（`canonical=study.LIST_URL`）を付けた。段2の項目「canonical は docs/notes/cloudflare.md の基準（#560）で決める」による。一覧はクエリを読まない（video-study.md「`?name=` は読まない」）ので基準では付ける側。#576 本文の「一覧なし（Mつくと同じ）」は 2026-10-31 の基準より前の記述で、今の Mつく・プロテストの一覧は自分自身を付けている。cloudflare.md の「付けないページ」から study/ の一覧を外し、「付けているページ」に足した（2026-11-01 の件数〈study/ 40〉は日付の付いた数なので変えていない）
  - navbar: `navbar.js` の NAV_ITEMS の「番組」の「Mつく」の次に `{ label: '女流勉強会', href: '/study/' }` を足した。分岐（`/^\/(wayhome|exam|mtsuku|study|live)\//`）は前からある
  - サイトマップ: `generate_study_episodes.py` に `build_sitemap()`（プロテストの関数と、コメントの語のほかは同じ）・`SITEMAP_PATH`・`main()` での書き出し・`--check` での組み立てを足した。`sitemap.xml` に `sitemap-study.xml` を足し、`update_sitemap_lastmod.py`（定数・`sitemap_for`・`sync_from_git`）、`.github/workflows/regenerate-page.yml`・`regenerate-sitemap.yml` の XML の確かめの一覧（とコメント）、`docs/notes/sitemap-lastmod.md`・`static-generation.md` の一覧に足した
  - `llms.txt`: 「## 番組」の Mつく の次に入口の行、Optional のサイトマップの説明に `sitemap-study.xml`、各話の URL の形の行を足した。トップページの行の「番組（帰り道・プロテスト・Mつく）の新着」はトップの面の説明なので変えていない（トップの面は TOP の系列が足す決定）
  - 転送: `_redirects` の `/study  /study/  301` と docs/notes/redirects.md の末尾スラッシュの行の `/study` は前から入っていた（変えていない）。置き換える旧ページは無い
  - 文書: video-study.md（冒頭・サイトマップ・読み上げの文言・canonical の行）、static-generation.md（ページの一覧の2か所とサイトマップの段落）、handover.md の表の1行、cloudflare.md の canonical の2行、sitemap-lastmod.md
  - テスト（変えた件と理由）:
    - `test_study.py`: 一覧・各話の noindex がある検査を、無い検査にした（公開）。一覧の canonical が無い検査を、自分自身がある検査にした（上の基準）。説明文の期待値を「講師の名前等で」にし、`.mj-lead`・紹介文・読み上げの検査と「講師の名前で」が残らない検査を足した（決定）。`build_sitemap()` のテストを足した（プロテストのテストと同じ形）
    - `test_navbar.py`: href の数 17 を 18 にした（navbar に1件足した）
    - `test_top_page.py`: ≡ のメニューの「動画」のまとまりの並びに「女流勉強会」を足した（メニューのシートの検査。トップの「番組」の面とは別）
    - `test_update_sitemap_lastmod.py`: patch する定数の一覧に `SITEMAP_STUDY` を足した
  - 修正前のコードで落ちるか: origin/cloudflare の worktree に新しいテストを写して回し、`test_study` の3件が FAIL・`test_sitemap` が ERROR、`test_navbar`・`test_top_page` の各1件が FAIL、`test_update_sitemap_lastmod` の5件が ERROR（`SITEMAP_STUDY` が無い）になることを確かめた
  - コミット: db93f85aec（変更）。push の後、`regenerate-page.yml` を本実行（run 51213727658、ref work/1223-jbk、`study study_episodes`、success）し、bot のコミット d4cd92d4bf（study/ の41ファイルと `sitemap-study.xml` の新規、42ファイル）が入った
  - 生成物の確かめ: `grep -rl noindex study/` が0件、`study/index.html` の「講師の名前等で」が5か所・「講師の名前で」が0か所、canonical は `https://ryoei.pro/study/`、`sitemap-study.xml` は ElementTree で parse でき41件
  - テスト: 生成物のコミットの後に `python3 -m unittest discover -s scripts/tests` で 4092件 OK（skipped 1）。生成の前は `test_inspect_gsc_urls` の1件が ERROR だった（`sitemap.xml` が指す `sitemap-study.xml` がまだ無いため。手元で仮に置くと通ることを確かめ、消した）
  - ワークフローの手動実行: `regenerate-page.yml` は上の run 51213727658（変えた XML の確かめの段を通ってコミットまで動いた）。`regenerate-sitemap.yml` は run 51214117774（ref work/1223-jbk）が success、「変更なし」
  - 生徒の名前: 生徒の名前を入れた回が0回なので、生成物・サイトマップ・llms.txt・ログのどこにも出ていない。サイトマップ・llms.txt は URL と固定の文言だけ
  - ガイド文書の大きさ（作業ブランチ）: handover.md 23281・CLAUDE.md 23092・chat-side-operations.md 22767・instruction-template.md 9377 bytes。どれも警告域の下
  - 未マージのブランチとの重なり（同じファイルの別の箇所のほかに、同じ行が2つある）:
    - `scripts/tests/test_navbar.py` の `self.assertEqual(len(hrefs), 17)`: work/1221-top・work/1223-abt もそれぞれ 18 に変えている。どちらかの後に入ると 19 にする必要がある
    - `docs/notes/static-generation.md` の「ページの一覧」の長い1行（254行目。全ページを1段落に並べた行）: work/1221-top・work/1223-abt は「はじめての方へ」「このサイトについて」の部分を、こちらは女流勉強会の部分を変えた。行としては重なる
    - どちらも navbar に1件足すことに伴う変更で、平野さんの決定「後から入るほうが衝突を解く」の範囲と読んで止まらずに進めた。`navbar.js` の「番組」の並びの行には、どのブランチも触れていない
  - 自己レビュー（新しい文脈のサブエージェント、1回）: 「要修正なし」。指摘と扱い:

    | 指摘 | 扱い |
    |---|---|
    | 確認: cloudflare.md の「付けているページ（2026-11-01 の生成の後で 2,763件 … study/ 40）」は公開後に 41 になる | 意図どおり（日付の付いた時点の件数なので変えない） |
    | 確認: 一覧のカードの `data-info` には、名前を入れた回の生徒の名前が入る（公開で検索エンジンにも見える） | 意図どおり（前からの仕様で、生成物のページの生徒の節と同じ扱い。今は0回） |
    | 提案: regenerate-page.yml の377行目のコメントの行が長い | 見送り（コメントの行だけ。直すと差分が増える） |
    | 提案: video-study.md の「未公開だったので旧 URL の転送は作っていない」に時点を明示 | 見送り（経緯として正しい） |

- 手順3（プレビュー）:
  - Workers Builds のプレビュー（作業ブランチの先頭 d4cd92d4bf の check-run「Workers Builds: mj」が success。URL はログに書かない）を curl（UA に mj-internal）で: `/study/`・各話 `/study/tahEI_Q93n4.html`・`/navbar.js`・`/sitemap-study.xml` が 200、`/study` は `/study/` へ 301。一覧の HTML に noindex は0件。プレビューの `navbar.js` に `'/study/'` が1件、`sitemap.xml` に `sitemap-study` が2件（コメントと loc）、`llms.txt` に `ryoei.pro/study/` が2件。応答ヘッダの `x-robots-tag: noindex` は `_headers` のプレビューのホストだけのルール（#114）で、プレビューの /mtsuku/ にも付く。本番の https://ryoei.pro/mtsuku/ には付かないことを確かめた
  - Playwright（390×844・1280×900）: トップ・`/study/`・各話（part61）・`/mtsuku/`・`/houou/`・`/pro/`・`/live/`・`/title/` の8ページで、`window.mjNavItems` の「女流勉強会」の前が「Mつく」、≡ を開くと `/study/` の行が見える（`/study/` だけ `aria-current="true"`）。横のはみ出しなし、JS のエラー（pageerror）なし。一覧・各話・メニューのスクリーンショットを見て、崩れは無かった（一覧の紹介文は「…講師の名前等で振り返れます。」）
  - 生徒の名前の入った回・メンバー限定の回は、今は0回なので確かめられなかった（`grep -l メンバー限定 study/*.html` の各話が0件）
  - 段2の「公開後の確かめ」はマージの後の指示で行うので、行っていない
  - #576 に結果をコメントした（本文・状態は変えない）
- 決定: この指示の「決定（2026-12-23、平野さん）」の2件を docs/decisions/study.md「2026-12-23（CHAT-1223-JBK-17）」に足した

## 報告

- 状態: 判断待ち / 続き: CHAT-1223-JBK-18
- ブランチ: work/1223-jbk
- ログ: https://github.com/retroeater/mj/blob/work/1223-jbk/docs/logs/CHAT-1223-JBK-17.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-jbk
- 確認用URL: ターミナルへの最終報告に書く（プレビューの URL はログに書かない）
- マージ: 未（「マージ: 判断待ちで止まる」のとおり）
- issue: #576（着手中のコメント、プレビューまでの結果のコメント）
- 判断が必要なこと:
  - cloudflare へのマージの可否（プレビューを見たうえで）
  - 一覧に自分自身の canonical を付けた（段2の項目「canonical は #560 の基準で決める」による。#576 本文の「一覧なし」とは違う）。このままでよいか
  - 未マージの work/1221-top・work/1223-abt と同じ行が2つある（`scripts/tests/test_navbar.py` の href の数の行、`docs/notes/static-generation.md` のページの一覧の長い1行）。決定「後から入るほうが衝突を解く」の範囲として進めた。後から入るブランチは href の数を 19 にする必要がある
  - 答え（CHAT-1223-JBK-18）: 平野さんの決定は「シート『女流勉強会』に part74・part75 の2行を入れて作り直したうえで、cloudflare へマージ（公開）してよい」。チャット側の判断では、一覧の自分自身の canonical はそのまま（cloudflare.md の基準のとおり）で、test_navbar.py・static-generation.md の2か所は後から入るほうが解く。JBK-18 で 0516eb0e88 としてマージした
- 未確認の項目:
  - 効果の見方は仮置き（専用の名前は足さず、系統 `study` の `visit` の件数で見る。Search Console の公開前の数字は残していない）
  - 生徒の名前の入った回・メンバー限定の回のプレビューでの見え方（今は0回）
  - 平野さんの実機での見え方
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0516eb0e）: https://github.com/retroeater/mj-logs/tree/main/guide/0516eb0e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md
