# CHAT-1222-SRV-89

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-bootstrap
- 着手時HEAD: 201a56acc8

## 指示

【Claude作成】Claude Code 向け指示：Bootstrap への依存を完全に無くすための調べ（Bootstrap Icons を含む残りの全件と、書き直し・描き替えの案。コードは変えない）
Chat-Ref: CHAT-1222-SRV-89
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-srv-bootstrap を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Bootstrap から移した規則・変数・表示を無くす作業（#734）の前に、残りの全件と、1件ごとの扱いの案、指示の分け方を出す。この指示では何も直さない。CHAT-1222-SRV-87 は送る前に差し替えたため欠番。
決定（2026-12-22、平野さん）

* 確認用の画像の片付け（CHAT-1222-SRV-86 の「判断が必要なこと」の K5 への答え）: 今の文書のまま、続きの指示（マージ・取り下げ）で毎回消す。週次の片付けのスクリプト（cleanup_logs.py）は変えない。docs/decisions/operations.md「2026-12-22（CHAT-1222-SRV-86、#734）」の「遅くとも週次のログの片付けで消える形にする」を置き換える

記録済みの決定（この調べの前提。docs/decisions/site-review.md。重ねて書かない）:

* 「2026-12-22（CHAT-1222-SRV-86）」: Bootstrap への依存を完全に無くす作業を前倒しし、最初は調べの指示から始める
* 「2026-12-18（CHAT-1218-SRV-65。2026-12-11 の決定の記録）」: `--bs-*` を `--mj-*` に替え、Reboot から写した規則を自前の基本の規則に書き直し、クレジットの行と MIT の表示を消す
* 「2026-12-22（CHAT-1222-SRV-88）」: Bootstrap Icons の形とクレジットの行も残さない（X・YouTube は公式の素材、虫眼鏡・矢印は自前の形で見本を平野さんが決める、行は最後に消す）

前提（チャット側。平野さんの決定ではない）
チャット側が 2026-12-22 に mj の cloudflare で見たもの（`style.css` の行番号は 896e36c34c、アイコンの数は 201a56acd の時点）。食い違えば実物を正として報告に書く。

* 「TOP の古いナビの片付けの後」という条件は満たしている: `scripts/tests/test_navbar.py` の `test_style_has_no_old_nav_rules` が、`style.css` に `.navbar`・`nav-link`・`dropdown`・`#searchBoxes`・`--bs-navbar`・`data-bs-toggle` が無いことを確かめている（決定は docs/decisions/top.md の CHAT-1211-TOP-64・65）
* `style.css` の先頭（およそ 1〜274 行目）が Bootstrap v5.3.8 の表示（MIT）と写した規則: `:root` の変数7つ、Reboot、`.visually-hidden`・`.visually-hidden-focusable`
* `--bs-*` があるのは `style.css`・`style.min.css` と、テスト2本（`scripts/tests/test_navbar.py`・`scripts/tests/test_rh_results_detail.py`）。`style.css` では先頭のほか、リンクの色（298〜301 行目あたり）、`body.mj-nav-only-page` の暗い配色（521〜526 行目あたり）、`#rh_results_detail_table`（619 行目あたり）、404 などの暗い配色（5130〜5133 行目あたり）
* `body` の `text-align: var(--bs-body-text-align)` は、置く所が見つからない変数を読んでいる（要確認）
* `<!-- Bootstrap Navigation Bar -->` のコメントが `scripts/lib/page.py` のひな形2か所と `404.html` にあり、生成の HTML にも出ている。消すと全ページの再生成になる
* `scripts/generate_about_page.py` の `CREDITS` には、Bootstrap の行（「画面の基本の規則（一部）」）と Bootstrap Icons の行（「アイコンの一部」）がある
* Bootstrap Icons の形と見られるもの（数は、形の `d` の先頭の文字列で生成の HTML を数えた値）:
   * X: `scripts/lib/sns_icons.py`。882 ページ（pro/ 858・quiz/ 22・r/ 1・`rh_results_detail.html` 1）
   * YouTube: 同じファイル。85 ページ（pro/）。コメントは「旧 img/youtube.svg の形」で、Bootstrap Icons かは要確認
   * 「一覧に戻る」の矢印: `scripts/lib/wayhome.py` の `BACK_ICON_SVG`。161 ページ（exam/・mtsuku/・study/・wayhome/）
   * 虫眼鏡（`M11.742 10.344a6.5…`）: `generate_houou_pages.py`・`generate_log_pages.py`・`generate_saikyo_pages.py`・`lib/wayhome.py`・`style.css`（背景の data URI、明暗の2か所）。HTML は 16 ページ。出どころのコメントが無く、Bootstrap Icons かは要確認
* 自前の線のアイコンの部品は既にある（`scripts/lib/icons.py` の `line_icon`。24×24・線の太さ 2・`currentColor`）。虫眼鏡と矢印はここに足す形が候補
* 各社の決まりでチャット側が読めたもの（要約）: YouTube の API 向けの表示の決まり（https://developers.google.com/youtube/branding ）は、ロゴの要素を変えることを禁じ、最小の大きさを守るよう求めている。YouTube の素材のページは https://brand.youtube/ 、X の素材のページは https://about.x.com/en/who-we-are/brand-toolkit （どちらも、色・余白・大きさの中身はチャット側では読めていない）
* 未マージの work/1221-top・work/1221-eks が `style.css`・`style.min.css` を変えている（work/1221-top は `navbar.js` も）。直す指示を出す時機に関わる

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。残りの全件を、リポジトリ全体の検索（大文字・小文字を区別しない `bootstrap`・`reboot`、`--bs-`、`data-bs-`、`visually-hidden`）で洗い出し、「配信されるもの（CSS・JS・HTML・コメントとして HTML に出るもの）」「生成スクリプト・テスト」「ガイド文・docs/notes」に分けて全件の表にする（生成の HTML は、ひな形ごとにページ数だけでよい）。docs/logs・docs/decisions・handover-archive の過去の記録は除く。Bootstrap Icons の形を写した所は、上の前提の4つのほかに名前がコメントに無いものもあるかを見て（インラインの SVG・data URI・`img/`）、アイコンの名前・場所・出るページの種類と数・出どころを確かめた方法を書く。note の形の出どころも書く
2. `style.css` の先頭の規則を1件ずつ、次の列で表にする: セレクタと宣言／当たるページの種類（代表のページで確かめる）／後ろの規則がすべて上書きしているか／外したときブラウザの既定で見た目・動きが変わるか（代表のページを Chromium で、390px と 1280px・明暗。`button`・`input`・`[type=search]` など Safari で既定が違うものは、docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり WebKitGTK の 390px でも見る。無ければ入れて試し、入らなければ「WebKit は未確認」と書いて進む）／案（消す・自前の規則として書き直す・ほかの規則に合わせる）と理由。既に CHAT-1213-SRV-51〜CHAT-1216-SRV-64 で確かめた結果は使ってよい（どのログかを書く。ログが消えていれば mj の git の履歴から読む）。`--bs-*` の変数は、置き換え先の案（既にある `--mj-n-*` に寄せられるか、新しい `--mj-*` が要るか、値を直に書くか）を変数ごとに書く。明るい配色の本文の色 `#212529`・リンクの色 `#14459b` のように、寄せると見た目が変わるものは、変わるページの種類と前後の値を書く
3. アイコンの替え方の案を書く。X・YouTube は、公式の素材のページと決まりを開いて、使える色（今は字の色に合わせている）・最小の大きさ（今は 22px が多い）・余白・リンク先・配布の形式を、読んだ URL を添えて表にし、今の使い方で合わない所を挙げる（ダウンロードはしない。開けない・読めないものは「読めなかった」と書き、推測で埋めない。まとめて取るスクリプトは使わない）。虫眼鏡と矢印は、`line_icon` の形に合わせた自前の形の案を2つずつ、SVG の文字列でログに書く（写しでないこと、今の形との見た目の違い、使う所ごとの大きさ・色を添える。見本はチャット側が並べて平野さんに見せる）
4. 進め方の案を書く: 指示を何本に分けるか（全ページの再生成が要るものはまとめる）、本ごとの変わるファイル・確かめ方・止まる条件の見込み、`visually-hidden` のクラス名を残すか変えるか（変えるときに触る生成スクリプト・JS・テストの数）、work/1221-top・work/1221-eks と重なる `style.css` の節と、先に入れる順の案。平野さんが決めることは、選択肢・得失・おすすめを付けて「判断が必要なこと」に書く。最後に、上の「決定」の1件を docs/decisions/operations.md に記録する（置き換えられる行に注記を付ける。書き方は docs/decisions/README.md）

止まる条件

* #734 が閉じている、他セッションの着手中コメントがある（SRV の系列の、完了した指示のものは除く）
* 古いナビ向けの規則やコードが残っていて、TOP の片付け②が済んだと言えない（残りを列挙して報告する）
* docs/logs と docs/decisions のほかを変える必要が出た（コード・CSS・生成物・テスト・ワークフロー・ガイド文は変えない。確かめのための変更は手元だけで行い、コミットしない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（表は全件を書き、「略」にしない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-89.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし（欠番の CHAT-1222-SRV-87 も無い）。#734 は open、他セッションの着手中コメントなし（最後は SRV-88 の完了）。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている。work/1222-srv-bootstrap はリモートに無く、origin/cloudflare から切った
- 貼られた指示文は見出しが `##` の無い平の行（「目的」「決定」「前提」「手順」など）で、箇条は `* `。そのまま写した
- 手順1: #734 に着手のコメント（7935460260）

### 残りの全件（手順1）

検索: `git grep -n -i -E "bootstrap|reboot|--bs-|data-bs-|visually-hidden"`（201a56acc8。docs/logs・docs/decisions・docs/notes/handover-archive-2026.md を除く）。`reboot` は style.css の1行のコメント（21 行目）だけ、`data-bs-` は scripts/tests/test_navbar.py の2行（古い語が無いことを確かめる側）と docs だけに当たった。前提の `style.css` の行番号（298〜301・521〜526・619・5130〜5133）は実物と同じ

#### 配信されるもの

| ファイル | 場所 | 中身 | 出るページ |
|---|---|---|---|
| style.css（配信は style.min.css。ページはこちらを読む） | 1〜8 行 | Bootstrap v5.3.8 の表示（MIT、`/*!` で minify でも残る）と経緯のコメント | 全ページ（style.min.css を読む全 HTML） |
| style.css | 10〜19 行 | `:root` の変数7つ（`--bs-body-font-size`・`--bs-body-font-weight`・`--bs-body-line-height`・`--bs-body-color: #212529`・`--bs-body-bg: #fff`・`--bs-secondary-color`・`--bs-heading-color`） | 全ページ |
| style.css | 21〜249 行 | Reboot から写した規則（表は手順2） | 全ページ |
| style.css | 251〜267 行 | `.visually-hidden`・`.visually-hidden-focusable` の2規則 | 全ページ |
| style.css | 282・289〜291 行 | リンクの色の理由のコメント（Bootstrap の既定色 `#0d6efd`、変数を上書きする形にした理由） | — |
| style.css | 297〜302 行 | `:root` の `--bs-link-color: #14459b`・`--bs-link-color-rgb: 20, 69, 155`・`--bs-link-hover-color: #0d2f6e`・`--bs-link-hover-color-rgb: 13, 47, 110` | 全ページ |
| style.css | 331・360・405・434 行 | 「Bootstrap 既定の h1・16px・1.5・.table」を理由に書いたコメント | — |
| style.css | 488〜497 行 | `.visually-hidden-focusable:focus`（`position: relative; z-index: 1040`）と、濃色のページでの色 | 全ページ（スキップリンク） |
| style.css | 521〜526 行 | `body.mj-nav-only-page` の暗い配色で `--bs-body-bg`・`--bs-body-color`・`--bs-link-*` の4つを上書き | `mj-nav-only-page` の付くページ |
| style.css | 619 行 | `#rh_results_detail_table td > a > svg { color: var(--bs-body-color) }` | rh_results_detail.html |
| style.css | 681 行 | `data-bs-theme` を採らなかったコメント | — |
| style.css | 1071・1078・1121 行 | 古いナビ（ドロップダウン・`#searchBoxes`）に触れたコメント。規則は無い | — |
| style.css | 5108 行 | 404 の地が「Bootstrap の既定の白地」とするコメント | — |
| style.css | 5130〜5133 行 | 404 などの暗い配色で `--bs-link-*` の4つを上書き | 404 のページ |
| style.css | 5718 行 | `[hidden]` に負けた理由のコメント | — |
| style.css | 6671 行 | 出典のリンクの色のコメント（`--bs-link-color` に触れる） | — |
| assets/marks.css | 90 行 | 「style.css の .visually-hidden と同じ形」のコメント | 印を出すページ |
| assets/*.js と resource_dictionary.js | assets/league.js 1・assets/league_race.js 1・assets/log.js 2・assets/nav.js 4・assets/pro.js 1・assets/saikyo.js 1・assets/title.js 1・assets/top.js 3・resource_dictionary.js 2（行数） | `visually-hidden` のクラスを付ける・探す | 各ページ（nav.js は全ページ） |
| HTML のコメント `<!-- Bootstrap Navigation Bar -->` | 4,433 ファイル | scripts/lib/page.py の `PAGE_TEMPLATE`（rh_results.html・rh_results_detail.html の2）と `CONTENT_TEMPLATE`（4,430）、404.html（手書き、1） | 配信の全 HTML（scripts/promo_video/*/composition/index.html の12は scripts/ の下で配信されず、どれも含まない） |
| HTML の `class="visually-hidden-focusable"`（スキップリンク） | 4,433 ファイル（上と同じ） | page.py の `SKIP_LINK`、404.html・index.html・resource_dictionary.html などは同じ文 | 全 HTML |
| HTML の `class="visually-hidden"` | 24,794 か所（＋ `mj-race-title visually-hidden` 5 か所） | 生成スクリプト・page.py のひな形が書く | 全 HTML |
| HTML の about/ の表 | about/index.html の2行 | クレジットの「アイコンの一部｜Bootstrap Icons｜MIT License」「画面の基本の規則（一部）｜Bootstrap｜MIT License」 | /about/ |

型ごとの HTML のファイル数（コメントとスキップリンクの両方がある数。同じ）: pro/ 1,703・live/ 1,175・saikyo/ 917・title/ 389・mtsuku/ 62・wayhome/ 48・study/ 41・quiz/ 22・houou/ 14・exam/ 14・wrcr/ 12・ouka/ 12・jwrc/ 12・start/・rh_results_detail.html・rh_results.html・resource_efficiency.html・resource_dictionary.html・r/・log/・jpml/・index.html・calendar/・about/・404.html が各1。計 4,433

#### 生成スクリプト・テスト

| ファイル | 行 | 中身 |
|---|---|---|
| scripts/lib/page.py | 29・47・48・132・134・140・144・146・149・168・305 | `NEW_TAB_HINT`・`SKIP_LINK` とそのコメント「Bootstrapから移したvisually-hidden-focusable」、2つのひな形の `<!-- Bootstrap Navigation Bar -->`、`visually-hidden` の h1・状態の p・caption、docstring |
| scripts/lib/sns_icons.py | 7 | 「X は Bootstrap Icons の twitter-x」のコメント（形は 9〜11 行） |
| scripts/lib/wayhome.py | 270・293 | 「再生時間」の `visually-hidden`、「Bootstrap Iconsのarrow-left(#213)」のコメント（形は 294〜298 行）。虫眼鏡は 309 行 |
| scripts/generate_about_page.py | 100・101 | `CREDITS` の Bootstrap Icons・Bootstrap の行 |
| scripts/build_ogp_image.py | 41 | `TEXT_COLOR = "#212529"  # Bootstrapの$gray-900` |
| scripts/generate_resource_efficiency.py | 53・89 | 「Bootstrap既定のh1サイズ・16px」を理由にしたコメント |
| scripts/generate_houou_pages.py | 540・543・592・1056・1491 | `visually-hidden` |
| scripts/generate_live_pages.py | 683 | `visually-hidden` |
| scripts/generate_pro_pages.py | 1303・1330・1363・1385・1481・1498・1714・1717・1796・1797 | `visually-hidden` |
| scripts/generate_resource_dictionary.py | 226 | `visually-hidden` |
| scripts/generate_ryoei_pages.py | 304 | `visually-hidden` |
| scripts/generate_saikyo_pages.py | 499・710・786 | `visually-hidden` |
| scripts/generate_title_pages.py | 648・744・803 | `visually-hidden` |
| scripts/generate_top_page.py | 460・709 | `visually-hidden` |
| scripts/promo_video/title/capture.mjs | 74 | 「Bootstrap の scroll-behavior: smooth」に触れたコメント（配信しない動画用の道具） |
| scripts/tests/test_navbar.py | 92・210・216 | 古いナビの語（`data-bs-`・`--bs-navbar` など）が無いことを確かめる |
| scripts/tests/test_rh_results_detail.py | 106 | `color: var(--bs-body-color)` を正規表現で確かめる |
| scripts/tests/test_houou_pages.py 1・test_pro_articles.py 2・test_pro_books.py 1・test_pro_compare.py 2・test_pro_ics.py 2・test_pro_pages.py 2・test_resource_dictionary.py 1・test_saikyo_pages.py 3・test_title_years.py 3・test_top_page.py 1・test_wayhome_links.py 1（行数） | — | 生成物の `visually-hidden` を文字列で確かめる |
| scripts/tests/js/top_days_info.test.js 1・top_updates.test.js 2（行数） | — | `visually-hidden` を確かめる |

#### ガイド文・docs/notes（行番号）

| ファイル | 件数 | 行 |
|---|---|---|
| CLAUDE.md | 1 | 20 |
| docs/astro-migration-study.md | 3 | 38・51・102 |
| docs/handover.md | 1 | 195 |
| docs/lighthouse-baseline.md | 14 | 80・267・475・508・566・582・583・597・599・600・603・607・610・611 |
| docs/new-site-design.md | 17 | 297・298・480・527・616・618・619・622・626・628・630・631・632・633・635・636・777 |
| docs/notes/a11y-manual-check.md | 1 | 120 |
| docs/notes/cloudflare.md | 2 | 15・499 |
| docs/notes/design.md | 8 | 19・23・68・69・111・132・156・158 |
| docs/notes/perf-baseline.md | 178 | 1・5・20・60・61・62・63・64・70・81・82・83・84・85・86・87・88・89・90・91・92・93・94・95・96・97・98・99・100・101・102・103・104・105・106・107・124・125・159・161・186・188・189・191・215・218・222・226・253・257・258・259・260・261・262・263・264・265・266・267・268・269・270・271・272・273・274・275・276・277・278・279・280・281・282・283・284・285・286・287・288・289・290・291・292・293・294・295・296・297・298・299・300・301・302・303・304・305・306・307・308・309・310・311・312・313・314・315・316・317・318・319・320・321・323・325・327・365・366・368・390・392・394・406・706・707・740・742・743・744・746・851・852・867・868・874・875・920・921・925・926・959・962・964・976・979・980・981・1018・1020・1033・1054・1058・1076・1081・1477・1547・1555・1585・1589・1603・1658・1659・1662・1664・1666・1667・1669・1672・1673・1675・1677・1684・1688・1692・1694・1696・1697 |
| docs/notes/saikyo-page-design.md | 2 | 76・459 |
| docs/notes/site-findings.md | 9 | 125・128・303・326・328・329・330・333・336 |
| docs/notes/title-pages.md | 1 | 87 |
| docs/notes/top-page.md | 2 | 130・146 |
| docs/notes/video-wayhome.md | 2 | 252・308 |

このうち今の規則・説明として読まれるのは CLAUDE.md 20、docs/notes/design.md 19・23・68・69・111・132・156・158、docs/notes/cloudflare.md 499、docs/notes/site-findings.md 303〜336（リンクの色の理由）、docs/notes/title-pages.md 87・top-page.md 130・saikyo-page-design.md 76・459・video-wayhome.md 252・a11y-manual-check.md 120（`visually-hidden` の使い方）、docs/handover.md 195（perf-baseline.md の説明）。perf-baseline.md・lighthouse-baseline.md・new-site-design.md・astro-migration-study.md は計測・検討の記録で、Bootstrap を読んでいたころの数と文

#### Bootstrap Icons の形を写した所

確かめた方法: npm の `bootstrap-icons` 1.13.2 の配布物（registry.npmjs.org の tarball。scratchpad に展開しただけで、依存には足していない）の `icons/*.svg` 2,078 個の `d` の先頭 24 文字を、リポジトリの全ファイル（.html・.js・.py・.css・.svg・.mjs・.json・.md。docs/logs・docs/decisions を除く）の `d="…"`・data URI の `d='…'` と突き合わせた。当たったのは下の4つだけで、前提の4つのほかに名前の無いものは無かった。`img/` に SVG は無い（`git ls-files 'img/*.svg'` は0件）

| アイコン（Bootstrap Icons の名前） | 場所 | 出るページ（ファイル数） | 出どころの確かめ |
|---|---|---|---|
| X（`twitter-x`） | scripts/lib/sns_icons.py `SNS_ICONS["X"]`（viewBox 16、22px） | pro/ 858・quiz/ 22・r/ 1・rh_results_detail.html 1（このページは 300 か所） | 配布物の twitter-x.svg と形の文字列が一致。コメントにも名前。0b6c8cf643（2026-09-10）のコミットの本文「Twitterアイコンは指示によりXアイコン(bootstrap-icons側の twitter-x)に差し替え」 |
| YouTube（`youtube`） | 同じファイル `SNS_ICONS["YouTube"]`（22px） | pro/ 85 | 配布物の youtube.svg と一致。旧 img/youtube.svg は accd8123aa（件名「replaced by Bootstrap icons.」）で `class="bi bi-youtube"` 付きで足されていた。**前提の「要確認」は、Bootstrap Icons と確かめた** |
| 矢印（`arrow-left`） | scripts/lib/wayhome.py `BACK_ICON_SVG`（22px、`fill-rule="evenodd"`） | mtsuku/ 61・wayhome/ 47・study/ 40・exam/ 13（計 161） | 配布物の arrow-left.svg と一致。コメントにも名前（#213） |
| 虫眼鏡（`search`） | scripts/generate_houou_pages.py `SEARCH_ICON`・generate_log_pages.py `SEARCH_ICON`・generate_saikyo_pages.py `SEARCH_ICON_SVG`・lib/wayhome.py の `icon_svg`（どれも 20px、`fill="currentColor"`）と、style.css 2026・2036 行の `.mj-saikyo-n-vs-input` の背景の data URI（明 #555555・暗 #aeaeb2） | 検索欄のある一覧の 16 ファイル: calendar/・exam/・houou/forecast/・houou/players/・jwrc/players/・live/・log/・mtsuku/・ouka/players/・pro/・saikyo/players/・start/・study/・title/・wayhome/・wrcr/players/（各 index.html）。data URI は最強戦の対戦成績の検索欄（`.mj-saikyo-n-vs-input`） | 配布物の search.svg と一致。git の履歴で d22dad64e1（2022-04-11）・cd5046ad2f が `class="bi bi-search"` を付けて足していた。**前提の「要確認」は、Bootstrap Icons と確かめた** |

- note の形（`SNS_ICONS["note"]`、viewBox 493、pro/ 206 ファイル）: Bootstrap Icons の配布物には当たらない。旧 img/note.svg を足したのは fd8468a0fe（件名「updated note/x icons」）で、白の角丸の四角（`rx="104"`）の上の形。同じコミットの img/x.svg は X の公式のロゴと同じ寸法（1200×1227）。note の形の出どころはコミットにもコメントにも書かれておらず、確かめられなかった（note の公式の素材かは未確認）
- 古いナビ（止まる条件）: `test_style_has_no_old_nav_rules` を含む scripts/tests/test_navbar.py は OK。`git grep -E "\.navbar|nav-link|dropdown|searchBoxes|--navbar-height|data-bs-toggle|navbar-toggler|navbar-brand"`（.css・.js。テストと promo_video を除く）は style.css 1078・1121 行のコメントだけ。規則・コードは残っていないので、TOP の片付け②は済んだと言える

### style.css の先頭の規則（手順2）

測り方（手元だけ。何もコミットしていない）:
- Chromium（Playwright）: `python3 -m http.server` で作業ブランチ（201a56acc8）を出し、代表の 20 ページ（/・pro/ の個別・pro/compare/・title/houou/42.html・live/houou/42.html・saikyo/2025/・saikyo/vs/・houou/ranking/total/・houou/players/・log/・calendar/・wayhome/・wayhome/ の各話・rh_results_detail.html・resource_dictionary.html・resource_efficiency.html・about/・404.html・quiz/ の1問・exam/ の各話）× 390／1280 × 明暗で、style.min.css の先頭の規則を CSSOM の `deleteRule` で1件ずつ外し、全要素の計算済みスタイル（37 の性質）と位置・大きさ、見えている範囲の画面を、外す前と比べた。揺れ（外す前に2回撮って違うもの）は数えない。揺れたのは 1280・暗・pro/compare/ の1規則だけ
- 代表に無い要素（dt・dd・small・output・h3・caption）は、公開の HTML 全件を数えて当たるページを探し、r/・houou/race/・houou/forecast/・start/・rh_results.html でも同じように外した
- 「後ろの規則が上書きしているか」: 同じページで CSSOM を辿り、先頭より後ろの規則（style.min.css の後ろと assets/*.css、当たっているメディアクエリの中を含む）のうち、その要素に当たり同じ性質を書くものがあるかを、要素ごとに数えた（`!important` と詳細度までは見ていない。上書きの有無の目安）
- WebKit: WebKitGTK（`wk390.py`、390px、明暗）で houou/players/・saikyo/vs/・resource_dictionary.html・pro/ の個別・calendar/・wayhome/・log/ を開き、フォームの規則（24〜38）を1件ずつ外して button・input の計算済みスタイルを比べ、houou/players/・calendar/・pro/ の個別・saikyo/vs/ で 26・28・32・33・34 と全部を外した画面を撮り比べた（検索欄に字を入れて ✕ も出した）
- 過去の確かめ: CHAT-1213-SRV-51（見本 184 画面 × 8〜10 条件で「style.css の中で勝つ要素が1つでもあるか」を Chromium だけで見た。ブラウザの既定とは比べていない）・CHAT-1213-SRV-52（表B の 15 規則を消した）・CHAT-1215-SRV-61（共通の土台 44 件と `.visually-hidden *` を消し、`.visually-hidden-focusable:focus{position:relative}` は残した）・CHAT-1216-SRV-64（使っていない変数を消した）。ログは git の 5f98153e89^ から読んだ。今の先頭の規則ごとの記述はほとんど無く、表は今回の実測で埋めた
- `--bs-body-text-align` と `--bs-link-opacity` はどこにも定義が無い（`getPropertyValue` は空）。body の `text-align` は `start`（初期値）、リンクの不透明度は代わりの値の 1 になっている（前提の「要確認」の答え）

| # | 行 | セレクタと宣言 | 当たるページの種類 | 後ろの規則がすべて上書きしているか | 外したとき（Chromium 390/1280・明暗。フォームは WebKit 390 も） | 案と理由 |
|---|---|---|---|---|---|---|
| 0 | 10〜18 | `:root{--bs-body-font-size:1rem; --bs-body-font-weight:400; --bs-body-line-height:1.5; --bs-body-color:#212529; --bs-body-bg:#fff; --bs-secondary-color:rgba(33,37,41,.75); --bs-heading-color:inherit}` | 全ページ | —（変数。下の 3・4・22 が読む） | 20/20 ページで変わる（行の高さ・本文の色。下の body が読めなくなるため） | 変数ごとの案は下の表。body・見出し・caption の規則を書き直すときに一緒に消す |
| 1 | 21〜25 | `*,::after,::before{box-sizing:border-box}` | 全ページ | いいえ（後ろで書くのは 22,756 要素中 5,156） | 20/20 で寸法が変わる（content-box になり、幅に余白・線が足される） | 自前の基本の規則として書き直す（残す）。サイトの寸法がこれを前提にしている |
| 2 | 27〜31 | `@media (prefers-reduced-motion:no-preference){:root{scroll-behavior:smooth}}` | 全ページ（ページ内のリンク・スキップリンク・#で飛ぶ所） | いいえ（0/40） | 計算値が変わる（smooth→auto）。画面は、読み込み中にスクロールしていた pro/compare/・saikyo/vs/ だけ違った | 自前の規則として書き直す（残す）。動きを抑える設定のときは既定どおり。scripts/promo_video/title/capture.mjs:74 のコメントがこれに触れている |
| 3 | 33〜46 | `body{margin:0; font-size/font-weight/line-height/color:var(--bs-body-*); text-align:var(--bs-body-text-align); background-color:var(--bs-body-bg); -webkit-text-size-adjust:100%; -webkit-tap-highlight-color:transparent}` | 全ページ | いいえ。color は 17/20 で後ろ（`body.mj-nav-race` などの `--mj-n-text`）が上書き、background は wayhome/・各話の動画ページだけ上書き、ほかの性質は上書きなし | 20/20 で変わる: 余白 8px が付く・行の高さが normal・字の大きさ調整とタップの色が既定に戻る。本文の色が `#212529` なのは rh_results.html・rh_results_detail.html・resource_efficiency.html・404.html（明るい配色） | 自前の body の規則に書き直す。値は直に書く（`margin:0; line-height:1.5; font-size:1rem` など）。`text-align` は読む変数が無いので消す（今も初期値）。色と地は `--mj-n-text`・`--mj-n-page` に寄せる案（下の変数の表） |
| 4 | 48〜56 | `h1,h2,h3,h4,h5,h6{margin-top:0; margin-bottom:.5rem; font-weight:500; line-height:1.2; color:var(--bs-heading-color)}` | 全ページ（h1 は全ページ、h2 は 11/20、h3 は resource_dictionary.html・start/、h4〜h6 は公開の HTML に無い） | いいえ。margin・font-weight はほぼ上書き（162/168）、line-height は 32/168、color は 16/168 | 15/20 で変わる（見出しの上の余白・行の高さ 1.2→既定・太さ 500→bold）。houou/race/ のシートの見出しの行の高さも | 自前の規則に書き直す（h1〜h3 に絞り、h4〜h6 は外す）。`color:inherit` は既定（h の色は継承）と同じなので消す |
| 5 | 58〜60 | `h1{font-size:calc(1.375rem + 1.5vw)}` | 全ページ | 上書きされないのは saikyo/2025/・rh_results_detail.html・404.html の h1 と、`visually-hidden` の h1 | 変わるのは 404.html（見える h1）と、隠した h1（見えない） | 404・rh_results_detail・saikyo/2025 の h1 の大きさを、その節に直に書いてから消す |
| 6 | 62〜66 | `@media (min-width:1200px){h1{font-size:2.5rem}}` | 1200px 以上の全ページ | 5 と同じ | 5 と同じ（404.html だけ見た目が変わる） | 5 と一緒に扱う |
| 7 | 68〜70 | `h2{font-size:calc(1.325rem + .9vw)}` | h2 のある 11/20 | はい（122/122） | 変わらない | 消す |
| 8 | 72〜76 | `@media (min-width:1200px){h2{font-size:2rem}}` | 同上 | はい（61/61） | 変わらない | 消す |
| 9 | 78〜80 | `h3{font-size:calc(1.3rem + .6vw)}` | resource_dictionary.html・start/ | はい（6/6） | 変わらない | 消す |
| 10 | 82〜86 | `@media (min-width:1200px){h3{font-size:1.75rem}}` | 同上 | はい（3/3） | 変わらない | 消す |
| 11 | 88〜91 | `p{margin-top:0; margin-bottom:1rem}` | 全ページ | いいえ（142/184）。上書きされないのは about/（12）・404.html（4）・pro/ の個別（3）・rh_results_detail.html・resource_efficiency.html・トップ（1〜2） | 変わるのは 404.html・about/（段落の上に 16px の余白が付く）。トップ・pro/・rh_results_detail・resource_efficiency は計算値だけ変わり画面は同じ | 自前の規則に書き直すか、about/・404 の節に余白を書いてから消す。おすすめは前者（段落の既定として持つ） |
| 12 | 93〜97 | `ol,ul{padding-left:2rem}` | ol は live/・pro/・saikyo/・title/ など 3,707 ページ、ul は 14/20 | ほぼ（98/102。上書きされないのは 404.html の ul 2つ） | 変わるのは 404.html（字下げ 32→40px） | 404 の節に書いてから消す |
| 13 | 99〜104 | `dl,ol,ul{margin-top:0; margin-bottom:1rem}` | 12 と同じ＋dl は r/ | ほぼ（98/102） | 404.html の ul の上に 16px（画面の範囲の外で、撮った範囲では同じ） | 12 と一緒に扱う |
| 14 | 106〜108 | `dt{font-weight:700}` | r/ だけ | はい（r/ で外しても計算値は変わらない） | 変わらない | 消す |
| 15 | 110〜113 | `dd{margin-bottom:.5rem; margin-left:0}` | r/ だけ | はい | 変わらない | 消す |
| 16 | 115〜118 | `b,strong{font-weight:bolder}` | strong は about/、b は houou/race/・houou/forecast/・jwrc/・ouka/・wrcr/ の race・start/ | 上書きは無いが、既定も bolder | 変わらない | 消す（既定と同じ） |
| 17 | 120〜122 | `small{font-size:.875em}` | r/ だけ | はい | 変わらない | 消す |
| 18 | 124〜127 | `a{color:rgba(var(--bs-link-color-rgb),var(--bs-link-opacity,1)); text-decoration:underline}` | 全ページ | いいえ（color は 1,272/2,276、下線は 1,576/2,276） | 20/20 で色が変わる（#14459b→既定の #0000ee）。画面は 404.html・about/・quiz/ で変わる | 自前の規則 `a{color:var(--mj-n-accent)}` などに書き直す（下の変数の表）。`text-decoration:underline` は既定と同じなので消す |
| 19 | 129〜131 | `a:hover{--bs-link-color-rgb:var(--bs-link-hover-color-rgb)}` | 全ページ（ホバー） | — | 外した状態でホバーは測っていない（ホバー無しの計算値は同じ） | 18 と一緒に、ホバーの色を直に書く規則に替える |
| 20 | 133〜136 | `img,svg{vertical-align:middle}` | 全ページ | いいえ（60/2,472） | 20/20 で計算値が変わる。画面は resource_efficiency.html・rh_results_detail.html で変わる（svg が下へずれる）。ほかはアイコンが flex の中にあり同じ | 自前の基本の規則として書き直す（残す） |
| 21 | 138〜140 | `table{caption-side:bottom}` | 表のあるページ（houou/ranking・log/・rh_results・rh_results_detail・houou/forecast・r/・pro/compare/ など） | いいえ（0/8） | 変わる（隠した caption が表の上に回り、表が 1px ずれる。caption は `position:absolute` にしていないため） | 自前の規則として残すか、caption を消す側の節（`.visually-hidden` の書き直し）でまとめて決める。おすすめは残す |
| 22 | 142〜145 | `caption{color:var(--bs-secondary-color); text-align:left}` | caption のある 45 ページ（houou/・jwrc/・ouka/・wrcr/・saikyo/・pro/ の2・rh_results の2）。どれも `visually-hidden` | 上書きなし | 見た目は変わらない（隠した caption だけ。色と左寄せの計算値だけ変わる） | 消す（`--bs-secondary-color` も一緒に消せる） |
| 23 | 147〜156 | `tbody,td,tfoot,th,thead,tr{border-color:inherit; border-style:solid; border-width:0}` | 表のあるページ | いいえ（上側の線だけ一部） | 計算値（border-style）は変わるが、幅 0 のままなので画面は変わらない | 消す。消す指示で表の線を撮り比べる |
| 24 | 158〜160 | `button{border-radius:0}` | 全ページ（帯のボタンほか） | いいえ（76/188）。WebKit でも計算値は変わらない | 変わらない（どのボタンも背景・枠の無い形か、角丸を自前で書いている） | 消す |
| 25 | 162〜164 | `button:focus:not(:focus-visible){outline:0}` | 全ページ（クリックした直後のボタン） | 上書きなし | 撮った状態（フォーカス無し）では変わらない。今のブラウザは `:focus-visible` で輪を出すので、外してもクリックで輪は出ない見込み（未確認） | 消す。消す指示で、クリック後の輪を Chromium・WebKit で確かめる |
| 26 | 166〜175 | `button,input,optgroup,select,textarea{margin:0; font-family:inherit; font-size:inherit; line-height:inherit}` | 全ページのボタン、検索欄（quiz/ 22・houou/・pro/・saikyo/・calendar/ など 40 ページ）、pro/ の text の欄（1,097） | いいえ（margin はほぼ上書きなし。font-family は 176/224） | Chromium: 9/20 で字体と行の高さが変わり、pro/compare/・saikyo/vs/ の画面が変わる。WebKit: 検索欄の字体が「Sans」に、行の高さが normal になり、houou/players/・calendar/・saikyo/vs/ の検索欄の字が変わる（ボタンは変わらない） | 自前の基本の規則として書き直す（残す）。`optgroup`・`select`・`textarea` は公開の HTML に無いので外してよい |
| 27 | 177〜180 | `button,select{text-transform:none}` | 全ページのボタン | 上書きなし | 計算値は変わらない（既定も none） | 消す |
| 28 | 182〜187 | `[type=button],[type=reset],[type=submit],button{-webkit-appearance:button}` | 全ページのボタン | 上書きなし | 計算値（appearance: button→auto）は変わるが、画面は Chromium・WebKit とも変わらない | 消す。消す指示で WebKit のボタンを撮り比べる |
| 29 | 189〜194 | `[type=button]:not(:disabled),…,button:not(:disabled){cursor:pointer}` | 全ページのボタン | いいえ（4/188） | 変わる（指の形→矢印。Chromium・WebKit とも） | 自前の基本の規則として書き直す（残す） |
| 30 | 196〜199 | `::-moz-focus-inner{padding:0; border-style:none}` | Firefox のボタンだけ | — | Chromium は読まない（CSSOM に載らない）。Firefox は無く未確認 | 消す（今の Firefox ではボタンの内側の点線は出ない見込み。消す指示で、入るなら Firefox で確かめる） |
| 31 | 201〜209 | `::-webkit-datetime-edit-*{padding:0}` | 日付・時刻の欄（公開の HTML に無い） | — | 変わらない | 消す（当たる要素が無い） |
| 32 | 211〜213 | `::-webkit-inner-spin-button{height:auto}` | 数の欄（公開の HTML に無い） | — | 変わらない（log/ の画面の差は検索欄のカーソルの点滅で、計算値の差は無い） | 消す |
| 33 | 215〜218 | `[type=search]{-webkit-appearance:textfield; outline-offset:-2px}` | 検索欄のある 40 ページ | 上書きなし | 計算値は変わる（textfield→auto、輪の位置 -2px→0）。画面は Chromium・WebKit とも変わらない（フォーカス無しの状態） | 自前の規則に残す案（輪の位置はフォーカス時に見える）。消すなら、フォーカスした検索欄を Chromium・WebKit で撮り比べてから |
| 34 | 220〜223 | `[type=search]::-webkit-search-cancel-button{cursor:pointer; filter:grayscale(1)}` | 検索欄のある 40 ページ（字を入れたときの ✕） | — | WebKit で字を入れた状態でも画面は変わらない（WebKitGTK の ✕ は元から灰色）。Chromium は ✕ の色が既定の青に戻る見込み（字を入れた状態は Chromium では撮っていない） | 自前の規則に残す（Chromium の ✕ の色のため）。消す指示で Chromium の字を入れた状態を撮る |
| 35 | 225〜227 | `::-webkit-search-decoration{-webkit-appearance:none}` | 検索欄 | — | WebKit で変わらない | 消す |
| 36 | 229〜231 | `::-webkit-color-swatch-wrapper{padding:0}` | 色の欄（公開の HTML に無い） | — | 変わらない | 消す |
| 37 | 233〜236 | `::-webkit-file-upload-button{font:inherit; -webkit-appearance:button}` | ファイルの欄（無い） | — | 変わらない | 消す |
| 38 | 238〜241 | `::file-selector-button{font:inherit; -webkit-appearance:button}` | ファイルの欄（無い） | — | 変わらない | 消す |
| 39 | 243〜245 | `output{display:inline-block}` | houou/race/・houou/forecast/・jwrc/・ouka/・wrcr/ の race | — | 変わらない（houou/race/・houou/forecast/ で外しても同じ） | 消す |
| 40 | 247〜249 | `[hidden]{display:none!important}` | JS で隠す所のある 11/20 ページ（トップ・pro/・calendar/・log/・quiz/ など） | いいえ（隠したものに `display:flex` などを書く規則が勝つ） | 5/20 で隠したものが出る（トップは 1,750→21,001px の高さ） | 自前の基本の規則として書き直す（残す）。CHAT-1215-SRV-61 で「`[hidden]` に負けた」コメント（5718 行）がこれを前提にしている |
| 41 | 252〜262 | `.visually-hidden,.visually-hidden-focusable:not(:focus):not(:focus-within){width:1px!important; height:1px!important; padding:0!important; margin:-1px!important; overflow:hidden!important; clip:rect(0,0,0,0)!important; white-space:nowrap!important; border:0!important}` | 全ページ（24,794＋4,433 か所） | 上書きなし | 20/20 で隠した字が出る | 自前の規則として残す（クラス名の扱いは手順4） |
| 42 | 264〜267 | `.visually-hidden-focusable:not(:focus):not(:focus-within):not(caption),.visually-hidden:not(caption){position:absolute!important}` | 全ページ | 上書きなし | 20/20 で隠した字の場所がとられ、ページが伸びる（トップは 1,750→1,881px） | 41 と同じ |

この先頭より後ろの `--bs-*` と、Bootstrap に触れた規則:

| 行 | 中身 | 案 |
|---|---|---|
| 298〜301 | `:root{--bs-link-color:#14459b; --bs-link-color-rgb:20,69,155; --bs-link-hover-color:#0d2f6e; --bs-link-hover-color-rgb:13,47,110}` | 18・19 を書き直すときに消す |
| 488〜491 | `.visually-hidden-focusable:focus{position:relative; z-index:1040}` | 残す（SRV-61 で残した理由のまま）。クラス名を変えるならここも |
| 495〜497 | `body:has(.mj-video-page) .visually-hidden-focusable:focus{color:var(--mj-v-accent)}` | 同上 |
| 521〜526 | `body.mj-nav-only-page` の暗い配色で `--bs-body-bg`・`--bs-body-color`・`--bs-link-*` を `--mj-n-*` で上書き | 変数を `--mj-n-*` に寄せれば消せる |
| 619 | `#rh_results_detail_table td > a > svg{color:var(--bs-body-color)}`（test_rh_results_detail.py:106 が確かめる） | `var(--mj-n-text)` に替えると明るい配色で #212529→#1d1d1f。テストの正規表現も一緒に直す |
| 5130〜5133 | 404 などの暗い配色で `--bs-link-*` を上書き | 変数を寄せれば消せる |
| 6671 | 出典のリンクの色のコメント（`--bs-link-color`） | 書き直すときにコメントを直す |

`--bs-*` の変数ごとの置き換え先の案:

| 変数 | 今の値 | 読む所 | 置き換え先の案 | 見た目が変わる所（前→後） |
|---|---|---|---|---|
| `--bs-body-font-size` | 1rem | body | 値を直に書く（`font-size:1rem`） | なし |
| `--bs-body-font-weight` | 400 | body | 消す（既定と同じ） | なし |
| `--bs-body-line-height` | 1.5 | body | 値を直に書く（`line-height:1.5`） | なし |
| `--bs-body-color` | #212529 | body・619 行・521 行の上書き | `--mj-n-text`（明 #1d1d1f・暗 #f5f5f7。`:root:has(.mj-houou…)` と body の4種〈mj-saikyo-n-page・mj-live-n-page・mj-title-n-page・mj-nav-only-page〉で定義。左の4ページとも定義があることを測った） | 明るい配色の rh_results.html・rh_results_detail.html・resource_efficiency.html・404.html の本文と、rh_results_detail の表のアイコン: rgb(33,37,41)→rgb(29,29,31)。暗い配色は今も #f5f5f7 で同じ。ほかの 17/20 は後ろの規則が既に `--mj-n-text` |
| `--bs-body-bg` | #fff | body・521 行 | `--mj-n-page` に寄せると明るい配色で #fff→#f2f2f7 になる（上の4ページ）。変えないなら値を直に書く（`#fff`）。おすすめは直に書く（地の色の変更は別の判断のため） | 寄せた場合: 上の4ページの地が白→薄い灰 |
| `--bs-secondary-color` | rgba(33,37,41,.75) | caption | 消す（読む caption はすべて隠してある） | なし |
| `--bs-heading-color` | inherit | h1〜h6 | 消す（既定と同じ） | なし |
| `--bs-body-text-align` | 定義なし | body | 消す（今も初期値 start） | なし |
| `--bs-link-opacity` | 定義なし（1） | a | 消す | なし |
| `--bs-link-color`／`-rgb` | #14459b／20,69,155（暗は 521・5130 行で #8ab4f8） | a・6671 行のコメント | `--mj-n-accent`（明 #14459b・暗 #8ab4f8。値が同じ） | 値の上ではなし。ただし `--mj-n-*` が定義されていないページ（:root に置かない種類。wayhome/ などの動画ページは `--mj-v-*`）では代わりの値が要る。今それらのページのリンクは別の規則（`--mj-v-accent`）で色を持っている |
| `--bs-link-hover-color`／`-rgb` | #0d2f6e／13,47,110 | a:hover | 新しい `--mj-n-accent-hover` を足すか、値を直に書く。暗い配色の値は今 #aecbfa（521・5130 行） | なし |

見つけた不具合（今回は直さない）: 最強戦・live/・title/（`body.mj-saikyo-n-page` など）の暗い配色で、「本文へスキップ」のリンクが黒地に紺（#14459b、約 2.3:1）になる（Tab でフォーカスして撮った。トップは #8ab4f8）。`--bs-link-*` の暗い配色の上書きが :root と `mj-nav-only-page`・404 にしか無いため。リンクの色を `--mj-n-accent` に寄せる書き直しで直る（body で定義されるため）。書き直しの指示で一緒に直す案

### アイコンの替え方（手順3）

#### YouTube

読んだもの: https://developers.google.com/youtube/branding （https://developers.google.com/youtube/terms/branding-guidelines と同じ中身。「Last updated 2026-12-15 UTC」）。https://brand.youtube/ は、このセッションの通信の設定で止められて読めなかった（Logo・Icon・Color の決まりの本文はそこにあると書かれている）。ダウンロードはしていない

| 項目 | 決まり（developers.google.com の上記ページ） | 今の使い方 | 合うか |
|---|---|---|---|
| どの形を使うか | 「YouTube Icon」は SNS のアイコンを並べた所（"a panel of social media icons"）で使う | pro/ の個別ページの SNS の行（X・note と並ぶ）と、pro/ のトップの絞り込みの値 | SNS の行は合う |
| 色 | ロゴ・アイコンの色を変えてはならない。単色の無地の背景の上に置く。小さい用のアイコンは黒・灰・薄い灰・赤・白があり「色を変えずにそのまま使う」 | 字の色（`--mj-n-text`。明 #1d1d1f・暗 #f5f5f7）に合わせた単色。形は Bootstrap Icons の youtube | 合わない（公式の素材ではなく、色も配布の色ではない）。#1d1d1f・#f5f5f7 は配布の「黒」「白」と同じ値かは、配布物を見ていないので未確認 |
| 最小の大きさ | 画面では 100px 以上（印刷 3.1mm）。YouTube Data API を使う実装は、ロゴ 20px・アイコン 12px まで（小さい用のアイコン 12〜22px を使う） | 22px | 標準の 100px には合わない。Data API の例外に当たるか（ryoei.pro は生成のときに Data API を使う）は判断が要る |
| 余白 | アイコンの中の三角と同じ大きさ以上の余白を周りに取る | 44×44px のリンクの中央に 22px（周りに 11px）。22px の中の三角は約 6px | 合う |
| リンク先 | ロゴはクリックでき、YouTube の内容か、アプリの YouTube の部分へリンクする | SNS の行は選手のチャンネル（youtube.com/channel/…）へ。pro/ のトップの絞り込みの値（pro/index.html）は YouTube へのリンクではない | SNS の行は合う。絞り込みの値は合わない |
| 目立たせない | ページで一番目立つ要素にしない | 行の中の小さなアイコン | 合う |
| 配布の形式 | 小さい用のアイコン: zip（PNG と SVG、全色）。「developed with YouTube」は PNG・.ai・.eps | インラインの SVG（自前の生成スクリプトに形を写す） | 公式の SVG を使うなら、zip の中の SVG の形を写すことになる（ダウンロードは次の指示で、承認の後） |

#### X

読んだもの: https://about.x.com/en/who-we-are/brand-toolkit は、このセッションの通信の設定で止められて読めなかった。代わりに https://docs.x.com/developer-guidelines.md を読んだが、表示については「Attribution: Use proper X branding. Follow Brand Guidelines（上の URL へのリンク）」とあるだけで、色・最小の大きさ・余白・形式の中身は無かった。https://developer.x.com/en/display-requirements は docs.x.com へ移り 404 だった

| 項目 | 決まり | 今の使い方 | 合うか |
|---|---|---|---|
| 色 | 読めなかった | 字の色に合わせた単色（Bootstrap Icons の twitter-x の形） | 未確認 |
| 最小の大きさ | 読めなかった | 22px（pro/・quiz/・r/）。rh_results_detail.html の表では SNS_ICONS の形を表の行に置く | 未確認 |
| 余白 | 読めなかった | pro/ は 44×44 の中央に 22px | 未確認 |
| リンク先 | 読めなかった | 選手の X（pro/）、ポスト（quiz/・rh_results_detail.html）、良栄の X（r/） | 未確認 |
| 配布の形式 | 読めなかった | インラインの SVG | 未確認。なお、旧 img/x.svg（fd8468a0fe）は X のロゴの寸法 1200×1227 で、公式の素材から写した可能性がある（確かめていない） |

今の使い方で合わない所（YouTube）: 形が公式の素材でない・色が配布の色でない（字の色に合わせて明暗で替えている）・22px が標準の最小 100px より小さい・pro/ のトップの絞り込みの値は YouTube へのリンクでない。X は決まりを読めず判定できない。about.x.com と brand.youtube を読むには、環境の通信の許可に2つのホストを足す必要がある

#### 虫眼鏡と矢印の案（`line_icon` の形: viewBox 0 0 24 24・`fill="none"`・`stroke="currentColor"`・`stroke-width="2"`・端と角は round）

どれも丸・直線・折れ線を座標で決めて描いたもので、ほかのアイコン集の写しではない（Lucide・Feather などの線のアイコンにも、丸＋斜めの線の虫眼鏡と、横線＋く字の矢印はあり、形の考え方は同じ。座標は別）。scratchpad で今の形と並べて撮って確かめた（コミットしていない）

| 案 | SVG（`ICON_PATHS` に足す中身） | 今の形との違い |
|---|---|---|
| 虫眼鏡 A | `<circle cx="10.5" cy="10.5" r="7.5"/><path d="m21 21-5.2-5.2"/>` | レンズが大きく柄が短い。今の形（塗り。輪の太さ約 1.25px、柄は太く丸い）と比べ、輪と柄が同じ太さ（20px で約 1.7px）。全体の大きさは今とほぼ同じ |
| 虫眼鏡 B | `<circle cx="9.5" cy="9.5" r="6.5"/><path d="m14.2 14.2 7.3 7.3"/>` | レンズが小さく柄が長い。今の形の比率（柄が長い）に近い |
| 矢印 A | `<path d="M21 12H3M10 5l-7 7 7 7"/>` | 今の arrow-left と同じ「横線＋く字」。線が少し太い（22px で約 1.8px、今は約 1.4px） |
| 矢印 B | `<path d="M16 3.5 7.5 12l8.5 8.5"/>` | 横線の無い「く」の字（戻るの記号）。今より簡素 |

使う所ごとの大きさ・色（今と同じにする案）:
- 虫眼鏡: 20px。houou/ 系（`.mj-houou-search-icon`、色 `--mj-race-muted`）・log/・calendar/・pro/（houou の SEARCH_ICON）、最強戦・live/・title/（`.mj-saikyo-n-search svg`、字の色）、wayhome/ 系の一覧（`.mj-filterbar-icon`、字の色の不透明度 .8）。style.css の `.mj-saikyo-n-vs-input` の背景（data URI、明 #555555・暗 #aeaeb2）は、同じ形を `stroke` の色を直に書いた data URI に替える
- 矢印: 22px。各話の左上の 44×44 の丸（`rgba(0,0,0,.6)`）の上で白（`.mj-video-hero a.mj-video-back`）。exam/・mtsuku/・study/・wayhome/ の 161 ページ

### 進め方の案（手順4）

指示の分け方（案。全ページの再生成は1本にまとめる）:

| 本 | 中身 | 変わるファイル | 確かめ方 | 止まる条件の見込み |
|---|---|---|---|---|
| 1 | style.css の先頭の書き直し（手順2の表の「消す」を消し、「書き直す」を自前の基本の規則と `--mj-*` にする）。`--bs-*` を全部無くす。スキップリンクの暗い配色の不具合も直る。Bootstrap に触れたコメントを直す | style.css・style.min.css・scripts/tests/test_rh_results_detail.py（`--bs-body-color` の正規表現）・test_navbar.py の古い語の確かめはそのまま。HTML は変えない | 代表の 20 ページ × 390/1280 × 明暗の撮り比べ（変わってよいのは本文の色を寄せた4ページと、スキップリンク）。フォームの規則は WebKitGTK の 390 でも撮る。ホバー・クリック後の輪・字を入れた検索欄の ✕ も撮る | 寄せると変わる色（#212529→#1d1d1f）を平野さんが決めていない／撮り比べで想定外の差 |
| 2 | アイコンの差し替え（虫眼鏡・矢印を `line_icon` に、X・YouTube を公式の素材に）と、`<!-- Bootstrap Navigation Bar -->` のコメントを消す。クラス名を変えるならここで一緒に。全ページの再生成は1回 | scripts/lib/icons.py・sns_icons.py・wayhome.py・page.py、generate_houou/log/saikyo_pages.py、404.html、style.css（data URI）、生成の HTML 全件（4,433）、テスト | 生成の差分が想定の文字列の置き換えだけか（件数）。アイコンの撮り比べ（Chromium・WebKit） | 公式の素材のダウンロードの承認が無い・決まりが読めない／未マージのブランチと衝突 |
| 3 | クレジットの行と MIT の表示を消し、ガイド文（docs/notes/design.md など。手順1の表）を直す | generate_about_page.py・about/index.html・style.css の先頭のコメント・docs/notes | about/ の撮り比べ | 1・2 が入っていない |

`visually-hidden` のクラス名: 
- 残す（おすすめ）: 名前は Bootstrap 由来だが、規則は自前で持つので依存ではない。広く知られた名前で読みやすい。触るファイルは無い
- 変える（例 `mj-sr-only`）: HTML 3,590 ファイル（24,794＋4,433＋5 か所）、生成スクリプト 10（generate_houou・live・pro・resource_dictionary・ryoei・saikyo・title・top_pages.py と lib/page.py・lib/wayhome.py）、JS 9（assets/league・league_race・log・nav・pro・saikyo・title・top.js と resource_dictionary.js）、CSS 2（style.css・assets/marks.css のコメント）、テスト 15（Python 13・JS 2）。全ページの再生成が要るので、変えるなら本2に入れる

未マージのブランチとの重なり（origin の今の時点）:
- work/1221-top（TOP-116 まで、41 ファイル）: style.css は 6417 行の後ろに5行（最強戦のチップ）、style.min.css に1行。先頭（1〜302 行）と `--bs-*` の行には触れていない。ほかに assets/nav.js・assets/top.js・generate_top_page.py・test_top_page.py・test_navbar.py・navbar.js・index.html・start/ を変えている。本1とは style.min.css で、本2（クラス名を変えるなら）とは nav.js・top.js・generate_top_page.py・テストで重なる
- work/1221-eks（EKS-15、57 ファイル）: style.css の 800〜834 行（動画の一覧の節）と style.min.css、generate_wayhome_episodes.py、wayhome/ の各話の HTML 47。本2の矢印（BACK_ICON_SVG）と再生成で wayhome/ の各話が重なる
- 入れる順の案: work/1221-eks と work/1221-top を先にマージし、その後に本1 → 本2 → 本3。style.min.css は生成物なので、取り込みで衝突したら作り直せば済むが、wayhome/ の HTML の衝突を避けるため本2は2つのマージの後にする

### 決定の記録

- docs/decisions/operations.md の「2026-12-22（CHAT-1222-SRV-86、#734）」の4つ目の行に置き換えの注記を付け、末尾に「2026-12-22（CHAT-1222-SRV-89、#734）」の節を足した


### マージ

- check-assets を作業ブランチで流した（204ce721d4・05f3192a2a とも success）。push の直前の取り込みで、docs/decisions/operations.md の末尾への追記どうしが CHAT-1222-OPS-02 と衝突し、両方を残して OPS-02 → SRV-89 の順に並べた。もう一度 OPS-03・04 を取り込み（衝突なし）、`--is-ancestor` が真を確かめて `git push origin work/1222-srv-bootstrap:cloudflare`（3176e44ec5）

## 報告

- 状態: 判断待ち（調べは済み。コードは変えていない） / 続き: CHAT-1222-SRV-91
- ブランチ: work/1222-srv-bootstrap
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-SRV-89.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-srv-bootstrap
- 確認用URL: なし（コード・生成物を変えていない）
- マージ: 済（ログと決定のみ。3176e44ec5）
- issue: #734（着手と結果のコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - 本文の色: 明るい配色の rh_results.html・rh_results_detail.html・resource_efficiency.html・404.html の本文 #212529 を `--mj-n-text`（#1d1d1f）に寄せるか。選択肢: 寄せる（変数が1つ減り、ほかのページと同じ色になる。4ページの字がわずかに変わる）／#212529 を直に書く（見た目は変わらない。色が2つ残る）。おすすめは寄せる
  - 地の色: 同じ4ページの白地 #fff を `--mj-n-page`（#f2f2f7）に寄せるか。選択肢: 寄せる（地が薄い灰になる。表の縞の色との対比が変わるので、リンクの色との対比を測り直す要がある）／`#fff` を直に書く（変わらない）。おすすめは直に書く（地を変えるのは別の判断）
  - `visually-hidden` のクラス名: 選択肢: 残す（規則は自前で依存ではない。触るファイルなし）／変える（HTML 3,590・生成スクリプト 10・JS 9・テスト 15 を触り、全ページの再生成）。おすすめは残す
  - X・YouTube の決まり: about.x.com と brand.youtube はこのセッションの通信の設定で読めなかった。選択肢: 環境の許可に2つのホストを足して次の指示で読む／チャット側（平野さん）が読んで要点を指示文に書く。YouTube は、22px（標準の最小 100px より小さい）を Data API の例外（12px）として扱えるか、pro/ のトップの絞り込みの値（YouTube へのリンクでない）にアイコンを置き続けるかも決める要がある。おすすめは許可を足して読む（決まりの本文を Code が引けるため）
  - 虫眼鏡・矢印の見本: 案 A・B（`## 経過`「アイコンの替え方」の SVG）からどれにするか（チャット側が並べて見せる）
  - 指示の分け方と順: 3本（先頭の書き直し → アイコンとコメント〈全ページの再生成1回〉→ クレジットとガイド文）で、work/1221-eks・work/1221-top のマージの後に入れる案でよいか
  - 最強戦・live/・title/ の暗い配色でスキップリンクが黒地に紺（約 2.3:1）になる不具合を、本1（リンクの色の書き直し）で一緒に直すか、先に単独で直すか。おすすめは本1で一緒に
- 未確認の項目:
  - `::-moz-focus-inner` を消したときの Firefox のボタン（このセッションに Firefox が無い）。消す指示で入るなら確かめる
  - クリック後のボタンの輪（25）・字を入れた検索欄の ✕ の色（34）を Chromium で、フォーカスした検索欄の輪の位置（33）を Chromium・WebKit で撮っていない。本1の撮り比べで確かめる
- エラー: なし


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 93ca0579）: https://github.com/retroeater/mj-logs/tree/main/guide/93ca0579

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/93ca0579/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
