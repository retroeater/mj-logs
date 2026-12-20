# CHAT-1210-SRV-21

- 着手日時: 2026-12-10
- 対象issue: #734（段3の下調べ）・#271
- ブランチ: work/1210-srv
- 着手時HEAD: 7cac5f53ef（origin/cloudflare と同じ）

## 指示

【Claude作成】Claude Code 向け指示：全体の直しの段3（Bootstrap を外す・`style.min.css`・`theme-color`）の下調べと進め方の案（調査だけ。変わるのはログだけ）
Chat-Ref: CHAT-1210-SRV-21
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1210-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

## 目的

全体の直し（#734）の段3（Bootstrap を外す・`style.min.css`・`theme-color`〈#271〉）に入る前に、実物で手間と危うい所を洗い出し、指示を何本に分けてどの順で入れるかの案を出す。ファイル（ログのほか）は変えない。

### 決定（2026-12-10、平野さん）

- 段3に進む（「次に進む」。#101 の公開と books/ の廃止は済んでいる）

### 前提（チャット側。平野さんの決定ではない）

- 既決（docs/decisions/site-review.md の CHAT-1209-SRV-02 の節）: 決定2（`style.css` のコメントは配信物から落とし、再生成のときに `style.min.css` を書いてコミットし、ページはそちらを読む）、D6（押した手応えは Bootstrap を外す段の後）、D9（`theme-color` を系統ごとに明暗2色で入れ、iPhone でプレビューを見てからマージ。Bootstrap を外す段に同梱）
- 基準の計測（docs/notes/perf-baseline.md）: 全 3,791 ページが bootstrap.min.css と bootstrap.bundle.min.js を読む。JS は実行時に使う所が無いと静的に言える（`data-bs-*` は navbar.js が document.write で書く古いナビの中だけで、直後に新しいナビ `mjNavBand()` に置き換わる）。CSS で当たる規則は Reboot・`:root` の変数・`.visually-hidden(-focusable)`・`.navbar` だけ。これを今の実物で確かめ直す（食い違えば表に書く）
- チャット側の判断: 範囲の外に残った古い記述3つ（`style.css` のコメント「transitionを付けない方針を踏襲」、帰り道の生成スクリプト2本のコメントが退役した docs/new-site-design.md を指す、docs/notes/cloudflare.md の「現在の `cloudflare` / `gh-pages` の先頭には無い」）は、段3の実装の指示に入れて直す案にする（この指示では直さない。場所だけ表に書く）
- 段3の対象のうち、ほかの系列の受け持ち（TOP の `navbar.js`・`assets/nav.js`、AIC の `workers/ask/`、各ページの系列の生成スクリプト）に触る所は、どれが誰の受け持ちかを handover.md 4章の受け持ちの表（あれば）で確かめて表に書く（要確認）

## 手順

1. 洗い出す（表にしてログに書く）:
   (a) 古いナビ（黒い帯・`data-bs-*`・`.navbar`）が、今も見た目か動きに残るページと、その原因（生成スクリプト・テンプレートの名前）
   (b) Bootstrap の CSS に頼っている所: Reboot と `:root` の変数・`.visually-hidden(-focusable)`・`.navbar` のほか、生成された HTML と `style.css`・各ページの CSS・JS で使われている Bootstrap のクラスと変数（`--bs-*`）を全件。外したときに `style.css` へ移す規則の見込み（行数・バイト数）
   (c) Bootstrap の JS: `bootstrap.` の呼び出し・`data-bs-*` の全件と、外したときに動きが変わる所の有無
   (d) Bootstrap を読む箇所（テンプレート・生成スクリプト・手書きの HTML・`_headers`・`llms.txt`・サイトマップ・テスト）の全件と、受け持ちの系列
   (e) `style.min.css`: 再生成の流れ（regenerate-page.yml・Workers Builds）のどこで書き、どのテストで `style.css` との食い違いを止めるかの案。今のテストで `style.css` を名指ししているものの一覧
   (f) `theme-color`: 系統（新サイトの基本の形・番組の濃色の系統・そのほか）ごとの帯の色の今の値（明・暗）と、`<meta name="theme-color" media=...>` を入れる場所（テンプレートごと）の案
2. 進め方の案を書く: 指示を何本に分けるか（例: ①JS を外す ②CSS を外して `style.css` へ移す ③`style.min.css` ④`theme-color` と古い記述3つ）、各本の変わるページ数・受け持ちの系列への伝言の要否・確かめ方（スクリーンショットで見比べるページの代表）・止まる条件の見込み。順は、壊れたときに戻しやすいものから。
3. `## 報告` の「判断が必要なこと」に、平野さんに伺う必要があるもの（例: 古いナビが残るページの扱い・`theme-color` の色の選び方）を1件ずつ、選択肢と推奨を添えて書く。ログを CLAUDE.md「ブランチ運用」の手順で cloudflare へ入れる（決定を docs/decisions に足す決まりがあれば、それに従ってよい）。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- ログと docs/decisions のほかのファイルを変える必要が出た（変えずに報告する）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-SRV-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1210-srv はマージ済みで origin/cloudflare の祖先だったので `git merge --ff-only origin/cloudflare` で進めた
- 1章の調べ方: 静的な検索は `git grep`、どの規則が当たるかは手元の配信（`python3 -m http.server`）と Playwright で確かめた。
  - CSS coverage: 代表30ページを、幅 390・1280 と明・暗で開いた。
  - スクリーンショットの比較: 代表18ページを幅 390 で撮った。Bootstrap の CSS を空にした場合と JS を空にした場合を、そのままの場合と比べた。
  - 外部の画像・解析は止めた。UA は `mj-internal`。

### (a) 古いナビが見た目か動きに残るページ

| 区分 | ページ数 | 原因 |
|---|---|---|
| 古いナビのまま残るページ | **0** | navbar.js の分岐（パスか `<body>` の印）を、公開の全 HTML 3,794 本に当てはめて数えた。どのページも `newNavCurrent` が入り、`mjNavBand()` が新しい帯に置き換える |
| 内訳: `<body>` の印（最強戦・放送対局・タイトル戦の新しいページ） | 1,500 | 生成スクリプトが付ける `mj-saikyo-n-page`・`mj-live-n-page`・`mj-saikyo-t-page`・`mj-title-n-page` |
| 内訳: パスの一致（トップ・pro/・houou/・ouka/・jwrc/・wrcr/・r/・about/・calendar/・辞書・牌効率・良栄の成績2本） | 1,157 | navbar.js のパスの分岐 |
| 内訳: 番組の濃色のページ（wayhome・exam・mtsuku・study・live の個別） | 1,135 | navbar.js の正規表現の分岐 |
| 内訳: log/・404 | 2 | パス・`mj-404` |

- 古いナビ（`navbar-dark bg-dark`・`data-bs-*`・ドロップダウン）は、今も navbar.js の `document.write` が書いている（14〜59行目）。ただし同じ script の中ですぐ `replaceChildren` で置き換えるので、描かれる前に消える。
- 帯になった `<nav>` には `navbar`・`navbar-expand-lg` のクラスが残る。Bootstrap の `.navbar` の規則（変数・`position: relative`・padding）が当たるが、レイアウトは `style.css` の `.navbar.mj-nav-band` が上書きしている。

### (b) Bootstrap の CSS に頼っている所

| 種類 | 中身 | 件数・場所 |
|---|---|---|
| HTML の Bootstrap のクラス | `visually-hidden`（23,346 か所）・`visually-hidden-focusable`（スキップリンク。3,794 ページ） | これ以外の Bootstrap のクラスは HTML に0件 |
| 生成スクリプト | `visually-hidden` を書く: `generate_houou_pages.py`・`generate_live_pages.py`・`generate_pro_pages.py`・`generate_resource_dictionary.py`・`generate_ryoei_pages.py`・`generate_saikyo_pages.py`・`generate_title_pages.py`・`generate_top_page.py`・`lib/page.py`・`lib/wayhome.py`。`visually-hidden-focusable` を書く: `lib/page.py` | 10本 |
| ページの JS | `visually-hidden` を付ける: `assets/league.js`・`league_race.js`・`log.js`・`nav.js`・`pro.js`・`saikyo.js`・`title.js`・`top.js`・`resource_dictionary.js`・`navbar.js`。navbar.js の古いナビは `navbar*`・`nav-*`・`dropdown*`・`collapse`・`btn`・`me-auto` など（置き換えで消える） | ほかの Bootstrap のクラス（`card`・`row`・`badge` など）を JS が付ける所は0件。語として当たったものは要素名（`figure`）と属性値（`scope = 'row'`）だった |
| `--bs-*` 変数 | 読む: `style.css` の `var(--bs-link-hover-color-rgb)` の1か所。置く: `--bs-link-color(-rgb)`・`--bs-link-hover-color(-rgb)`・`--bs-body-color`・`--bs-body-bg`・`--bs-dropdown-*`（古いナビ用）・`--bs-navbar-*`（`.mj-nav-new` 用） | `style.css` の外では0件 |
| `style.css` が Bootstrap のクラスを相手にする規則 | `.navbar`・`.navbar-brand`・`.navbar-toggler`・`.navbar-collapse`・`.navbar-dark`・`.nav-link`・`.dropdown-menu`・`.dropdown-item`・`.btn`・`.btn-link`・`.container-fluid`・`.show`・`.visually-hidden-focusable`。`.navbar:has(> a.btn[data-bs-toggle="collapse"])` の一連（311〜340行目）は、どのページにも無い `#searchBoxes` 用 | 古いナビにしか当たらない規則は、新しい帯に置き換わった後は使われない。量はおよそ 55〜95行目・300〜345行目と、`.navbar.mj-nav-new` の `--bs-navbar-*`・`.nav-link`・`.dropdown-menu` の規則（5582〜5625行目。ただし同じ規則の `background`・`border-bottom` は新しい帯の地と線として今も効く）、ほかに数か所 |
| 実際に当たる Bootstrap の規則（CSS coverage） | 30ページ×2幅×明暗で 30 範囲・8,058 bytes。`:root` の変数（3,705 bytes）・`.navbar` の変数（1,360 bytes）・Reboot（`*`・`body`・`h1`〜`h6`・`p`・`ol/ul`・`a`・`img/svg`・`button`・`input` 類・`summary`・`[hidden]`・`th`・`dt`・`b/strong`・`small`・`[type=search]`・幅 1200px 以上の見出しの大きさ）・`.visually-hidden(-focusable)` | coverage はそのときに合う要素の規則だけを数える。`:hover`・`:focus` や、代表のページに無い要素（`mark`・`figure`・`hr`・`dl` など）の規則は入らない。Reboot は丸ごと 4,624 bytes |
| 外したときに `style.css` へ移す規則の見込み | Reboot の全部（約 4.6KB）と `.visually-hidden(-focusable)`（約 0.5KB）、Reboot が読む `--bs-*` 変数の分（`:root` の 5.6KB のうち `--bs-body-*`・`--bs-font-*`・`--bs-link-*`・`--bs-border-*` などの一部。変数をやめて値を直書きすれば 1KB 前後）。合わせて **約 6KB・圧縮しないで200行前後** の見込み | `bootstrap.min.css` は 232,065 bytes。前提（docs/notes/perf-baseline.md）の「Reboot・`:root` の変数・`.visually-hidden(-focusable)`・`.navbar` だけ」と食い違いなし |
| スクリーンショット（Bootstrap の CSS を空にしたとき、幅 390） | 18ページすべてで変わる（画面の 4.7〜87.9%）。全体の字の大きさ・行間・余白・箱の大きさが変わる | Reboot が全ページに効いている。外す本では、移した後に「変わらない」ことをこの比べ方で確かめる |

### (c) Bootstrap の JS

| 確かめたこと | 結果 |
|---|---|
| `bootstrap.` の呼び出し（`bootstrap.Collapse` など）・`window.bootstrap` | 0件 |
| `data-bs-*` | navbar.js の5か所（古いナビの中だけ）と、`style.css` のセレクタの7か所。HTML の中は0件 |
| Bootstrap のイベント | `table.js` の `shown.bs.collapse`・`hidden.bs.collapse`（59〜60行目）。相手の `#searchBoxes` はどのページにも無い（`id="searchBoxes"` は0件）。`table.js` を読むのは `rh_results.html`・`rh_results_detail.html` の2ページ |
| JS を空にしたときのスクリーンショット | 18ページのうち16ページは差0。残る3ページ（トップ・最強戦の大会・r/）の差は、そのままの撮り直しでも出る所か、r/ の「入る」のボタンの光の動きの時機で、目で見て同じ |
| ページのエラー | JS を空にしても `pageerror` は0件 |

- 結論: JS を外しても、動き・見た目は変わらない見込み。前提と食い違いなし。

### (d) Bootstrap を読む箇所

| 箇所 | 中身 | 受け持ち |
|---|---|---|
| `scripts/lib/page.py` の `HEAD_TEMPLATE`（109・112行目） | CSS と JS の `<link>`・`<script>`。全生成ページ 3,793 本がここを通る | 共通（SRV） |
| `404.html`（手書き、10・13行目） | 同じ2行 | 共通（SRV）。404 の見た目は navbar.js の分岐あり（TOP） |
| `_headers` | `/assets/vendor/*` に 30 日のキャッシュ（Bootstrap を外すと three.js だけが残る） | 変えなくてよい |
| `llms.txt`・サイトマップ・テスト（`scripts/tests/`） | Bootstrap の名前は0件 | — |
| ガイド文書 | CLAUDE.md「構成」の「Bootstrap 5.3.8 をローカル配信」・handover.md 1件・docs/notes/ 8本（design.md 7件・perf-baseline.md 109件・site-findings.md 5件など） | 外す本で直す（CLAUDE.md は上限のある文書） |
| `scripts/promo_video/*/composition/index.html` | Bootstrap を読まない（公開対象の外） | — |
| 受け持ちの系列 | handover.md 4章に受け持ちの表は無い（要確認）。分かった範囲: navbar.js・`assets/nav.js`・`assets/top_ask.js` は TOP（docs/notes/ask-worker.md「系列の受け持ち」）。`workers/ask/` は AIC で、Bootstrap に触らない。各ページの生成スクリプトは `visually-hidden` のクラス名を書くだけで、CSS を移せば変えなくてよい | — |

### (e) `style.min.css`

| 確かめたこと | 結果 |
|---|---|
| `style.css` | 7,485行・217,341 bytes。全ページが `lib/page.py` の1行（110行目）と `404.html` で読む。`_headers` に専用のキャッシュの指定は無い |
| 再生成の流れ | `regenerate-page.yml` の push の契機は `scripts/generate_*.py`・`scripts/lib/**`・`*.js` だけで、`style.css` の変更では動かない。Workers Builds はビルドの工程を持たない（`wrangler.jsonc` に build なし。静的ファイルをそのまま配る） |
| テストで `style.css` を名指ししているもの | `test_new_site_column.py`（6）・`test_top_page.py`（5）・`test_player_parts.py`（2）・`test_pro_pages.py`（2）・`test_wayhome_prevnext.py`（2）・`test_houou_pages.py`・`test_pro_cds.py`・`test_pro_compare.py`・`test_search_clear.py`（各1）の9本。どれも `style.css` の規則を読む検査で、`style.min.css` に替えなくてよい（正本は `style.css` のまま） |
| 案 | `scripts/build_style_min.py`（コメントと空白を落とすだけ。新しい依存は足さない）で `style.min.css` を書いてコミットする。テストを1本足し、`style.min.css` が `style.css` から作り直したものと一致しなければ落とす（作業ブランチへの push の check-assets で止まる）。ページは `style.min.css` を読む（`lib/page.py` と `404.html`）。`regenerate-page.yml` に `style.css` を足して Actions で書かせる案は、ワークフローの変更になり手動の確かめが要るので採らない見込み（判断が必要なこと Q4） |

### (f) `theme-color`

| 系統 | 帯の地（明） | 帯の地（暗） | 出典 |
|---|---|---|---|
| 新サイトの基本の形（houou/・ouka/・jwrc/・wrcr/・pro/・トップ・log/・about/・calendar/・辞書・最強戦の新しいページ・live/ のトップと期・title/・404） | `#ffffff`（`--mj-n-surface`） | `#1c1c1e` | `style.css` の「新サイトの色」（5513〜5542行目）。帯は `.navbar.mj-nav-new` の `background: var(--mj-n-surface)` |
| 帯だけ新しい形のページ（牌効率・良栄の成績2本） | `#ffffff` | `#1c1c1e` | 同じ変数（`body.mj-nav-only-page`） |
| 番組の濃色のページ（帰り道・プロテスト・Mつく・女流勉強会・放送対局の個別・最強戦の卓） | `#1e1e1e`（固定） | `#1e1e1e` | `--mj-v-surface`（578〜579行目）を `--mj-n-surface` に置く（7154行目） |
| r/（未公開） | `#15130f`（固定） | `#15130f` | `assets/ryoei/world.css` の `--ryoei-bg` |

- 入れる場所の案:
  - `lib/page.py` の `HEAD_TEMPLATE` に `{theme_color}` を足す。`<meta name="theme-color" media="(prefers-color-scheme: light)" content="…">` と、`dark` の同じ形の2行にする。
  - 系統の値は、`render_content()`・表のページの引数（`PageMeta` か新しい引数）で受け取る。
  - 濃色の系統（帰り道・番組・最強戦の卓）と r/ は、同じ色の1行（media なし）にする。
  - `404.html` は手書きなので、明暗の2行を直接書く。
  - 値は `style.css` の変数と二重に持つことになるので、テストで一致を確かめる。

### 範囲の外に残った古い記述3つ（この指示では直さない）

| 場所 | 中身 | 直す本の案 |
|---|---|---|
| `style.css` 787〜788行目 | 「transitionを付けない方針を踏襲」（D5 と合わない） | ②（CSS を外す本。`style.css` を触るため） |
| `scripts/generate_video_wayhome.py` 5・71行目、`scripts/generate_wayhome_episodes.py` 7行目 | 退役した docs/new-site-design.md を指す | ④（`theme-color` で帰り道の生成に触るため） |
| docs/notes/cloudflare.md 392〜394行目 | 「`gh-pages` 経由で…」「現在の `cloudflare` / `gh-pages` の先頭には無い」 | ④（または文書だけの本） |

- 2章（進め方の案）: 壊れたときに戻しやすい順。どの本も、全ページの再生成（Actions、3,793 本の HTML の差分）と `404.html` の手直しを伴う。

| 本 | 中身 | 変わるページ | 伝言 | 確かめ方 | 止まる条件の見込み |
|---|---|---|---|---|---|
| ① JS を外す | `lib/page.py` と `404.html` の `<script ... bootstrap.bundle.min.js>` を消す。`assets/vendor/bootstrap/js/` を消す。`table.js` の `.bs.collapse` の2行は使われないので消す | 3,794 | navbar.js は変えないので要らない（古いナビの `data-bs-*` は動かなくても置き換えで消える） | 代表の約20ページを、外す前と後で明暗・2幅のスクリーンショットで比べる（差0か既知の揺れだけ）。`pageerror` 0件 | 差が既知の揺れのほかに出る |
| ② CSS を外して `style.css` へ移す | Reboot・`.visually-hidden(-focusable)`・使う `--bs-*` を `style.css` の先頭へ移し（約 6KB）、`lib/page.py` と `404.html` の `<link>` を消す。`assets/vendor/bootstrap/` を消す。`--bs-*` の上書き（リンク色など）を移した規則へ直す。CLAUDE.md「構成」の Bootstrap の行と docs/notes/ の記述を直す。古い記述の1つ目 | 3,794 | navbar.js の古いナビの規則を消すなら TOP へ（Q3） | ①と同じ比べ方を、代表を30ページ・明暗・2幅に広げる。`.visually-hidden-focusable` の Tab のフォーカス、ドロップダウンの無いことの確かめ | 移した後もスクリーンショットに差が残り、原因が移し漏れでない（Bootstrap の詳細度との差など） |
| ③ `style.min.css` | `scripts/build_style_min.py` と一致のテストを足し、ページは `style.min.css` を読む。`.assetsignore` で `style.css` を配らない（要確認: 配信から外すと、ほかに `style.css` を読む所が無いか） | 3,794 | 要らない | `style.min.css` と `style.css` を読んだページのスクリーンショットを比べる（差0）。テストの一致 | テストの形がワークフローの変更を要する（Q4） |
| ④ `theme-color` と古い記述 | `HEAD_TEMPLATE` に meta を足し、系統ごとの値を各生成スクリプトから渡す。`404.html`。古い記述の2つ目・3つ目 | 3,794 | 各ページの系列の生成スクリプトに触る（受け持ちが分かれていれば伝言） | iPhone のプレビュー（D9。平野さんの目視）。meta の値と `style.css` の変数の一致のテスト | iPhone のプレビューで帯と色が合わない |

- 順の理由: ①は1行消すだけで、戻すのも1行。②は見た目が全ページで変わりうる（戻すのは①より大きい）。③は②の後なら `style.css` が1本にまとまっていて、作り直しの対象がはっきりする。④は D9 で「Bootstrap を外す段に同梱」なので最後に置く（iPhone の確かめが要り、平野さんの手が入る）。
- ①と②を1本にまとめれば再生成は1回減る。分ければ、壊れたときに JS と CSS のどちらかが分かる（Q2）。

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - **Q1 `theme-color` の色の選び方**: (A) 帯の地の色に合わせる（新サイト 明 `#ffffff`／暗 `#1c1c1e`、番組 `#1e1e1e`、r/ `#15130f`） (B) ページの地の色に合わせる（新サイト 明 `#f2f2f7`／暗 `#000000`、番組 `#121212`）。推奨は A。帯がいちばん上にあり、ブラウザの上の帯とつながって見える
  - **Q2 JS と CSS を外す本を分けるか**: (A) 分ける（①→②） (B) 1本にする。推奨は A。JS を外しても見た目は変わらない見込みだが、壊れたときに原因を分けられる。再生成が1回増える
  - **Q3 古いナビの片付け（navbar.js の `document.write` の古いナビと、`style.css` の古いナビの規則〈`.navbar .nav-link`・ドロップダウン・`#searchBoxes` の開閉・`.mj-nav-new` の `--bs-navbar-*`〉）**:
    - (A) ②では Bootstrap の規則を移すことだけをし、古いナビは TOP へ伝言して別の本で片付ける
    - (B) ②で一緒に消す（navbar.js は TOP の受け持ち）
    - (C) 残す
    - 推奨は A。navbar.js は帯の項目を古いナビの HTML から読んでいる（`mjNavBand()` が `.dropdown-item` を拾う）ので、片付けは navbar.js の作りの変更になり、受け持ちの側で行うのがよい
  - **Q4 `style.min.css` を誰が書くか**:
    - (A) セッションがスクリプトで書いてコミットし、テストで `style.css` との一致を確かめる（ワークフローは変えない）
    - (B) `regenerate-page.yml` の契機に `style.css` を足し、Actions が書く
    - 推奨は A。`style.css` を変えるのは作業ブランチのセッションだけで、テストが作業ブランチの push（check-assets）で止める。B はワークフローの変更になり、作業ブランチでの手動の確かめが要る
    - 既決の決定2の「再生成のときに `style.min.css` を書いてコミット」の読み方の確かめでもある
  - **Q5 `style.css` を配信から外すか（③）**:
    - (A) `.assetsignore` で外す
    - (B) 配り続ける（どちらも置く）
    - 推奨は B。外部のブックマーク・古いキャッシュの HTML が `style.css` を読みに来ても壊れない。外すのは後で流入を見てから
  - 前提の確かめ: perf-baseline.md の「JS は実行時に使う所が無い」「CSS で当たるのは Reboot・`:root` の変数・`.visually-hidden(-focusable)`・`.navbar` だけ」は、今の実物でも同じだった。加えて分かったこと:
    - 古いナビのまま残るページは0。
    - `table.js` の `.bs.collapse` のリスナーは相手が無く、使われていない。
    - 帯の `<nav>` に `navbar`・`navbar-expand-lg` のクラスが残っている。
  - handover.md 4章に受け持ちの表は無い（前提の「あれば」）。受け持ちは docs/notes/ask-worker.md の1行（画面は TOP・Worker は AIC）から分かる範囲だけ書いた

## 報告

- 状態: 完了
- ブランチ: work/1210-srv
- ログ: docs/logs/CHAT-1210-SRV-21.md
- 比較URL: なし（ログと決定のみ）
- 確認用URL: なし
- マージ: ログと決定を cloudflare へ入れた（下の push）
- issue: なし（#734・#271 にはコメントしていない）
- 判断が必要なこと: なし
- 未確認の項目:
  - 受け持ちの表（handover.md に無い）。
  - スクリーンショットは手元の配信で撮った。外部の画像を止めたので、選手の写真は写っていない。
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
