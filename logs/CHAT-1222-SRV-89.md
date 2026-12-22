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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 201a56ac）: https://github.com/retroeater/mj-logs/tree/main/guide/201a56ac

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/201a56ac/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
