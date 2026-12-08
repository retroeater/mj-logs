# デザインの既決の値（DESIGN.md）

現行サイトの見た目について、**決まっている値**を1か所に集めた文書。ページや部品を作る・直す前に開く。
決まっていないこと・系統の間の食い違いはこの文書に書かず、#528（デザインの不足・不整合） で扱う（本文の「未決」を参照）。
出典の行番号は 2026-10-08 時点の `origin/cloudflare`（cd4e3d2c）の `style.css` で確かめた。行は動くため、直すときは節の見出し（コメントの文言）で探す。
**`houou/`（#518）の CSS は、新サイトの基本の形の値（適用範囲「houou/ のみ」の行、2026-10-13）だけを載せる。**

作成の経緯: 横断レビュー（`docs/logs/CHAT-1006-SWP-01.md` の「DESIGN.md の材料」(a)）を、今の `origin/cloudflare` で確かめ直して書いた。決定は `docs/decisions/site-review.md`（2026-10-06 に作ると決定、2026-10-09 に置き場所を `docs/notes/design.md` と決定）。

## 1. トーンと方針

| 項目 | 決まっていること | 出典 |
|---|---|---|
| トーン | 静か。白基調・余白多め・装飾を削ぐ。濃色・高コントラスト・動き多めは採らない | `docs/new-site-design.md` §2「トーン」 |
| ダークモード | 新サイトは最初から両モードで色を決める。現行は動画系（濃色固定）以外は明色のみ | 同 §2 |
| 選手一覧 | 表形式（カードグリッドにしない）。写真は小さなアバターで主役にしない | 同 §2「選手一覧は表形式を維持する」 |
| 画面設計の原則 | ヒューマンインターフェース ガイドラインから採用した項目の一覧 | 同 §2「画面設計の原則」 |
| 動き | `transition` を付けない。`prefers-reduced-motion` を尊重する。自動再生なし。濃色の例外は配色だけで、動きには及ばない | `style.css` の `.mj-video-btn:hover` の前のコメント、同 §2・§12「第3段」 |
| 外部依存 | 外部ドメイン・CDN・Web フォントを増やさない（CSP #9 の予定） | `docs/handover.md`「4. 押さえておくべき方針」 |
| 作り込み | 現行サイトに作り込みすぎない（新サイト #296 で作り直す） | 同「現行サイトに作り込みすぎない」 |
| `theme-color` | 入れない（全ページ共通値を置けない。別の機会に検討、#271） | `docs/new-site-design.md` §12（2026-09-12 判断） |
| `data-bs-theme` | 採用しない。独自トークンと `@media (prefers-color-scheme)` で完結させる | 同 §12 |
| 新サイトの基本の形 | 面・強調色・選ぶ部品・文字の大きさ・共通ナビ → `docs/decisions/design-renewal.md`（2026-10-12 決定）。2026-10-13 に houou/ だけへ当てはめた（未マージ）。値は下の各表の適用範囲「houou/ のみ」の行 | #107 |

### 濃色固定の例外（2系統）

**例外は動画の系統に限る。表・選手データベース側へ広げない。** 配色だけの例外で、動きには及ばない。

| 系統 | 濃色にする範囲 | 出典 |
|---|---|---|
| 「帰り道」（`video_wayhome.html`・`wayhome/`） | 常に濃色（OS の設定に関わらない）。トークン7個（下の「色」） | `docs/new-site-design.md` §2・§12（2026-09-12 決定）、`style.css` の `html:has(.mj-video-page)`・`body:has(.mj-video-page)` |
| 放送対局（`live/`） | 常に濃色。濃色用の1組だけを持つ（「メンバー限定」ラベルも濃色用の `#8fd19e`／`#1d3524`） | `docs/notes/live-page-design.md`「ラベルの色」（LV-27）、`docs/decisions/site-review.md`（2026-10-09 に例外として記録） |

共通ナビ（`navbar.js`）は新しい形（細い帯・≡・AI 検索のアイコン。対象と仕様は下の「部品」の「共通ナビ（新しい形）」）が基本で、番組の濃色のページも同じ帯。古い形（`navbar-dark bg-dark`、`#212529`）が残るのは books/（開発凍結、#692 のリニューアルで本文ごと作り直す）だけ。サイトのトップ `/`（`index.html`）は `navbar.js` を読まず、自前のナビを持つ（2026-12-08、CHAT-1208-AIC-88 の洗い出し）。

## 2. 色

| 項目 | 値 | 適用範囲 | 出典 |
|---|---|---|---|
| 本文色 | `#212529`（Bootstrap 既定） | 明色ページ | `style.css` に定義なし。`docs/notes/site-findings.md`「リンクの配色」の表で前提 |
| リンク色 | 通常 `#14459b`／ホバー `#0d2f6e`。`--bs-link-color(-rgb)`・`--bs-link-hover-color(-rgb)` を `:root` で上書き | 明色ページ | `style.css` の `:root`、`docs/notes/site-findings.md`（#26・#108、2026-09-12） |
| リンクの下線 | `text-underline-offset: 0.2em`、`text-decoration-thickness: 1px`。`img` が直下にあるリンクは下線なし（`a:has(> img)`） | 全ページ | `style.css` の `a`・`a:has(> img)` |
| 表の文字 | WCAG AAA（7:1）。縞・見出し背景 `#f2f2f2` でリンク 7.97:1、本文 13.78:1 | `.mj-table` | `style.css` の `.mj-table tbody tr:nth-child(even) > td` の前のコメント、`docs/notes/site-findings.md`「表の背景色の方針」 |
| 縞・見出し背景 | 偶数行と見出し `#f2f2f2`、奇数行 `#ffffff`。上限は `#e4e4e4`（リンク 7.02:1） | 型A・A' の表 | `style.css` の `.mj-table thead th`・`.mj-table tbody tr:nth-child(odd) > td`・`.mj-table tbody tr:nth-child(even) > td`、#344・#345（2026-09-16） |
| 表のホバー行 | `#d6e9f8`（`!important`。縞より後に書く） | 型A・A' | `style.css` の `.mj-table tbody tr:hover > td` |
| 説明文 `.mj-lead` | 色 `#555555`（7.46:1）、上枠 `0.5px #e5e5e5` | 全ページ | `style.css` の `.mj-lead`、#158、`docs/notes/mj-lead.md` |
| 濃色トークン（7個） | bg `#121212`／surface `#1e1e1e`／fg `#f5f5f5`／fg-muted `#a8adb3`／border `#3a3a3a`／accent `#7fb3d5`／accent-fg `#0d1b24` | 濃色固定の系統（`body:has(.mj-video-page)`） | `style.css` の `body:has(.mj-video-page)`、`docs/new-site-design.md` §12「カラートークン」 |
| 濃色のコントラスト | 本文 4.5:1・大きい文字 3:1 を事前計算して選定。境界色は装飾なので対象外 | 濃色の系統 | `docs/new-site-design.md` §12「固定化で顕在化したコントラスト不足」 |
| 濃色ページの `color-scheme` | `dark`（`html:has(.mj-video-page)`） | 濃色の系統 | `style.css` の `html:has(.mj-video-page)` |
| トークンの命名 | 機能名で付ける（色名・見た目で付けない）。接頭辞 `--mj-v-` は暫定 | 新サイト | `docs/new-site-design.md` §12「持ち越せる部分／捨てる部分」 |
| 順位の金 | `#f2c230`＋文字 `#2b2100`（9.49:1）。優勝（タイトル戦の期カード）は淡い金 `#fff3cd`＋`#8a5a00`（5.35:1） | `saikyo/`・`title/` | `style.css` の `.mj-saikyo-n-pill`・`.mj-title-result-badge.is-winner`、#412・#406 |
| 新サイトの色（明るい配色） | ページの地 `#f2f2f7`／面 `#ffffff`／字 `#1d1d1f`／灰色の字 `#555555`（面 7.46:1・ページの地 6.68:1）／行の区切り `#e5e5e5`／溝 `#e9e9ee`／選んだ1つ `#ffffff`／残留のピル `#e9e9ee`／押したとき `#ececf0`／紺 `#14459b`（面 8.92:1）＋その上の字 `#ffffff`／写真の無い丸 `#d1d1d6`／シートの背景 `rgba(0,0,0,.32)`。変数は `--mj-n-*`。**定義は1か所**（`style.css` の `:is(:root:has(.mj-houou, .mj-houou-race, .mj-404), body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page))`。`:is()` は読めないセレクタだけを捨てるので、`:has()` の無いブラウザでも最強戦・live/・title/ の側は効く。2026-11-30 の決定 T13。前は最強戦・live/・title/ の分を `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page)` に同じ値で持っていた）。選んだ1つ・残留のピル・昇級・降級・グラフの色は houou/ 系だけが読むので `:root:has(.mj-houou, .mj-houou-race, .mj-404)` に置く | houou/ 系・pro/・top/・404・最強戦の新しいページ・live/ のトップ・title/ | `style.css` の「新サイトのデザインの基本の形…を houou/ に当てはめる」の節、#107 |
| 新サイトの色（暗い配色） | ページの地 `#000000`／面 `#1c1c1e`／字 `#f5f5f7`／灰色の字 `#aeaeb2`（面 7.69:1・ページの地 9.50:1）／行の区切り `#38383a`／溝 `#1c1c1e`／選んだ1つ・残留のピル `#3a3a3c`／押したとき `#2c2c2e`／紺の役 `#8ab4f8`（面 8.07:1、選んだ1つの上 5.39:1）＋その上の字 `#0b1f44`／写真の無い丸 `#48484a`。`@media (prefers-color-scheme: dark)`、`color-scheme: light dark`。定義の場所は明るい配色と同じ1か所 | 同上 | 同上 |
| 新サイトの昇級・降級 | ピル・帯は昇級 `#c2410c`・降級 `#1c6fc4`（白字）。リーグの段と印の色は今の houou/ の色（`--lg-t0`〜`t13`、HOU-18・HOU-23） | houou/ のみ | 同上、`docs/decisions/design-renewal.md`（2026-10-13） |
| 「メンバー限定」ラベル | 文字 `#8fd19e`、地 `#1d3524`（7.42:1）、角丸 4px、0.75rem・600 | `live/` | `style.css` の `.mj-members`、`docs/notes/live-page-design.md`（LV-27） |

## 3. 文字・寸法

| 項目 | 値 | 適用範囲 | 出典 |
|---|---|---|---|
| フォント | `"Hiragino Sans","Yu Gothic Medium","Meiryo",sans-serif`、`font-feature-settings:"palt"`、`font-variant-numeric:tabular-nums`。Web フォントなし | `index.html` 以外の全ページ | `style.css` の `body, table` |
| 表の文字 | 13px、`line-height:1.25`、セル `padding:4px`、見出しは中央揃え・太字 | `.mj-table` | `style.css` の `.mj-table`・`.mj-table thead th, .mj-table td`・`.mj-table thead th` |
| 説明文 `.mj-lead` | 13px、`line-height:1.7`、`padding:12px 4px 18px`、既定 `max-width:720px`。表・グラフのページでは表／SVG の幅に揃える | 全ページ | `style.css` の `.mj-lead`・`body:has(.mj-bar-chart-desktop) .mj-lead`・`body:has(.mj-bar-chart-mobile) .mj-lead`、#158・#312 |
| 行の高さ | 56px。`contain-intrinsic-size:auto 56px`（旧 `jpml_pros` の行の高さ） | 型A | `.mj-table tbody tr` |
| 画像の寸法 | 選手アイコン 48px、サムネイル 160×90、`img.thumbnails` 120px、`img.avatar` 80px | 型A | `style.css` の `img.links`・`img.thumbnails`・`img.avatar`・`img.twitter` |
| グラフの幅 | デスクトップ 1200px、モバイル 360px | 型C・D | `style.css` の `body:has(.mj-bar-chart-desktop)` |
| 本文の列 | 最大幅 960px・左右 16px。新サイトの形のページ（houou/ を基本にしたページ）は幅 400px の中央寄せで、`scripts/tests/test_new_site_column.py` が確かめる（例外の一覧もそこ、#669） | 最強戦・放送対局の卓のページ（`.mj-saikyo` の既定。`saikyo/`・`live/` の一覧と `title/` は 2026-11-05 に 400px の中央寄せへ移した〈title/ は CHAT-1105-TTL-12〉。動画を見せる濃色のページ〈番組・放送対局と最強戦の卓のページ〉と r/ は意図した例外） | `style.css` の `:root`（`--mj-saikyo-max-w`）・`body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page)` |
| タップ領域 | 最小 44×44px（`min-height:44px`）。ナビのロゴ「R」・ハンバーガー・虫眼鏡も44px。ロゴとハンバーガーは広げた分を負のマージン（上下 -2px、ロゴは左 -12px・右 -2px）で打ち消し、ナビの行（56px）・Rの位置・隣の項目の位置を変えない | ナビ項目・ロゴ・ハンバーガー・虫眼鏡・絞り込み欄・ページ送り・動画ボタン・共有ボタン | `style.css` の「共通ナビのタップ領域確保」と「ロゴ「R」とハンバーガーも44px以上」、#524（2026-10-11）。他は従来の値 `style.css` の `.mj-video-hero-player`・`.mj-video-player-link:focus-visible`・`.mj-video-hero-meta` |
| ブレークポイント | 480px（グラフ切替・2列化）、991.98px（Bootstrap lg、ナビの折りたたみ）、599.98px（`books/`） | 各系統 | `style.css` の `@media (max-width: 480px)`（5か所、480）、`style.css` の `@media (max-width: 599.98px)`（599.98） |
| スキップリンク | フォーカス時に `position:relative; z-index:1040`（固定ナビより手前）。濃色のページ（`body:has(.mj-video-page)`）は文字色を `--mj-v-accent`（`#7fb3d5`）にする（`#121212` の上で 8.31:1。紺 `#14459b` だと 2.10:1） | 固定ナビのページ・濃色ページ | `style.css` の「本文へスキップリンク」、#182・#524（2026-10-11） |
| ナビのフォーカス枠 | 白 `#ffffff` 2px、offset 2px（ナビ `#212529` の上で 15.43:1。濃色の領域の既決の枠と同じ）。項目と虫眼鏡に付ける。ロゴ・ハンバーガー・ドロップダウン項目はブラウザ既定の枠のまま | 共通ナビ | `style.css` の「ナビの項目と虫眼鏡のフォーカス枠」、#524（2026-10-11） |
| ナビの虫眼鏡 | 992px 未満はハンバーガーの左に同じ行（右寄せ）。ナビは56px、虫眼鏡は44×44px。`.container-fluid` を `display:contents` にして `order` で並べる。検索欄を持たないページ（`data-search="off"`）は虫眼鏡が無く、並べ方も変えない。992px 以上は従来どおり右端 | 共通ナビ | `style.css` の「折りたたみ時…虫眼鏡」、#524（2026-10-11、案A） |
| 開いた固定ナビのメニューの高さ | 992px 未満で `max-height: calc(100dvh - 60px)`（`100vh` を先に書く）・`overflow-y:auto`。上の行 56px＋余裕 4px。navbar の実測の高さ（`--mj-*-nav-h`）は使わない（開いたナビの高さが入って縮む循環になる） | 固定ナビの型A・A'（`body:has(.mj-table)`）・`saikyo/` の年度ページ（`title/` は 2026-11-04 に固定をやめた、CHAT-1104-TTL-04） | `style.css` の「固定ナビを開いたとき」と `saikyo/` の節、#524・#525（2026-10-11）。動画系は 80vh（WH-17） |
| `.mj-margin-text` の余白 | 左右 32px、上 24px。見える h1（`.mj-page-heading`）も同じ左右 32px・上 24px（下 0.5rem） | `404`・`resource_efficiency` | `style.css` の `.mj-margin-text`・`.mj-page-heading`、#524・#525（2026-10-11） |
| 新サイトの文字の4段 | 大 28px 太字（題名・要約の数字）／本文 16px（名前・行の数字）／小 13px 灰色（説明・注記）／極小 12px 太字（ピル・リーグの印）。強弱は大きさと灰色かどうかだけ | houou/ のみ | `style.css` の「新サイトのデザインの基本の形…を houou/ に当てはめる」の節、grill Q9 |
| 新サイトの面 | 角丸 12px・影なし・枠なし。行は 1px の区切り線、押せる行は高さ 44px 以上・左右 16px。題名は枠なし・左寄せ・下に 16px。ページの左右 16px | houou/ のみ | 同上、grill Q1・Q10-4・Q10-5 |
| 新サイトのグラフ | リーグ・通算とも 380×540 の SVG（375px の幅で B1・B2 の段に名前が入る高さ）。段の名前 12・灰色。触れたときの情報（13px・3行）はグラフの下の決まった場所 | houou/ のみ | 同上、`assets/league.js` の `LG`・`TREND` |
| 最小の画面幅 | 360px（Android の利用者の端末で 375px に合わせた部品が折り返していたため、2026-10-18 に 375px から下げた。#594。前は iPhone 12/13 mini・SE の 375px、2026-10-12）。1行に収める部品は 360px・標準の文字の大きさで収まることを確かめる。`rh_results_detail` の 390・360px の計測（「表の数字の列」の行）は変えない | 全ページ | HOU-13〜26 の振り返り（2026-10-12）、`docs/decisions/site-review.md`、平野さんの決定（2026-10-18）。見直しは #550 |
| 字体の見込み | 第1候補の `Hiragino Sans`（「フォント」の行）より、headless Chromium の既定の字体は幅が狭い。幅の確かめは、幅の広い字体（IPA P ゴシック・WenQuanYi Zen Hei。`font-family` を一時的に当てる）でも収まることを合格の条件にし、最終は実機（平野さんの iPhone）で見る | 1行に収める部品 | HOU-13〜26 の振り返り（2026-10-12）、`docs/decisions/site-review.md` |
| 文字の拡大 | ルートの文字の大きさ 150%・200% で部品が「次の行に回る」のは崩れとみなさない。切れ・重なり・はみ出しは崩れ | 全ページ | HOU-13〜26 の振り返り（2026-10-12）、`docs/decisions/site-review.md` |
| 余白の下限 | 1行に収めたとき、幅の広い字体で右に 2px 以上残す（右の余白を何 px 足すと2行になるかで測る） | 1行に収める部品 | HOU-13〜26 の振り返り（2026-10-12）、`docs/decisions/site-review.md` |
| 部品の状態ごとの高さ | 開閉・選択・触れたときの情報の有無・再生の前後の各状態で部品の高さを測り、出していない状態でも場所が空いていること（切れ・つぶれ・ずれが無いこと）を確かめる。1つの状態だけを撮る確かめでは、出していない状態でつぶれても気づかない。一覧の行で状態（リンク・› の有り無し、写真の有り無し）が混ざるときは、状態ごとに右端などの位置も測って比べる（全ページを測る） | 状態で中身が変わる部品・状態の混ざる一覧の行 | `style.css` の `:is(.mj-houou-trend-tip, .mj-houou-lg-tip)[hidden]` の `display: grid !important`（2026-10-14 の振り返りの決定） |

## 4. 部品

| 部品 | 決まっていること | 適用範囲 | 出典 |
|---|---|---|---|
| 共有ボタン | 丸（44×44px、`border-radius:50%`、透明地）が live/ の絞り込み欄の右（帰り道・最強戦からは #530、title/ からは #277 で外した）。トーストは `rgba(20,20,20,.92)`・角丸 6px・2秒程度。部品（`scripts/lib/share.py`・`assets/share.js`・`style.css`）は使うページが無くなり 2026-12-05 に消した（#530。books/ は凍結中の旧実装 `.mj-book-share`） |  | `docs/new-site-design.md` §12「共有ボタン」、#409・#191 |
| ボタン（動画系） | 角丸 6px、`min-height:44px`、文字 0.9rem・600。主ボタンは白地 `#1a1a1a`、副ボタンは `rgba(0,0,0,.3)` 地＋`rgba(255,255,255,.7)` 枠 |  | `style.css` の `.mj-video-btn`・`.mj-video-btn-primary`・`.mj-video-btn:hover`・`.mj-video-btn-primary:hover`・`.mj-video-btn:focus-visible` |
| 最強戦の見た目 | Material Design 3 寄り。影 elev-1/2/3、角丸 12px／8px、8px グリッド。本文 `#212529`・リンク `#14459b` は共通のまま。**トップ（と写真カードを共有する卓のページ・live/）の値** |  | `style.css` の `.mj-saikyo`、`docs/notes/saikyo-page-design.md`（SK-09） |
| 最強戦の新しい年度・対局のページ | 新サイトの基本の形の「面の中の表の行」。対局は1つの面（角丸 12px・影なし・枠なし・間隔 16px）、対局名の行は名前 16px 太字と、その下の2行目に日付 13px 灰色（年度ページは対局のページへのリンクで右に灰色の ›、44px 以上）、選手は高さ 56px の行（写真 40px の丸・名前 16px、行の区切り 1px）。対局のページは卓ごとに見出しの行（13px 灰色の太字、卓のページへ）と、順位（すべて灰色の数字）・右端に結果のピル（12px 太字。通過・優勝は金、敗退は灰色の地に灰色の字〈#549 の公開で入れる、SKD-20〉）。年度ページは順位の数字を出さず、右端に「A卓 1位」（13px 灰色）、優勝は金のピル（対局名の下の「通過」の見出しは無い）。色は「新サイトの色」の明るい配色・暗い配色の値（変数 `--mj-n-*` は「新サイトの色」の1か所の定義を読む。`body.mj-saikyo-n-page` は地と字の色だけを持つ）。選手の行は行全体が最強戦の個人成績へのリンクで右端に灰色の ›（2026-12-06 の問6）。共通ナビは白地の新しい形（「最強戦」に印）で、絞り込みの固定バーは無い。年度ページの題名は「麻雀最強戦2025 ▾」（28px 太字、▾ は紺）のボタンで、押すと houou/ の順位変動と同じ下からのシートで年度を選ぶ。対局のページの題名は対局名 28px 太字と2行目の日付 13px 灰色（年度の切り替えなし、面の中の対局名の行なし）。範囲は `saikyo/<年度>/index.html`・`saikyo/<年度>/<対局>.html`（未公開、#425・#549）で、卓のページは含まない（卓のページは濃色の例外のまま、パンくずだけ同じ部品でヒーローの上の左上） |  | `style.css` の「#425 の新しい年度・対局のページ…面の中の表の行」の節、#566（CHAT-1014-SKD-05） |
| タイトル戦（title/）の新しい形 | 色・部品は最強戦の新しいページと同じ（変数 `--mj-n-*` は「新サイトの色」の1か所の定義を読む）。本文の列は houou/ と同じ幅 400px の中央寄せ（根は `.mj-saikyo`、説明文は左右 20px、パンくずの行 20px・下 4px。入口の写真カードは PC でも2列、CHAT-1105-TTL-12）。入口の検索欄は live/ のトップと同じ溝の色・角丸 10px。navbar は固定しない。入口は題名「タイトル戦」（28px 太字）→ 検索欄と右の絞り込みのアイコン（pro/ のトップと同じ部品。条件は ★お気に入り・年・タイトル戦、#720）→ 写真カード（検索している間は代わりに検索結果の行）。大会ページ・期ページはパンくず（13px 灰色）→ 題名（28px 太字。期ページは2行目に対局日 13px 灰色、大会ページは2行目なし）→（検索欄なし） 面の中の行（写真 40px の丸・名前 16px・押せる行は ›。大会ページは左に灰色の期〈13px、最小幅 3.5rem〉、期ページは右端に順位〈優勝は金のピル、ほかは灰色の「2位」〉）。節の見出しは 13px 灰色（上の余白 8px）、節の間隔 16px。検索結果は面の中の行（saikyo/vs/ の候補の行と同じ部品。写真 40px の丸・名前と「（東京・30期）」・右端に「決勝N回」〈当たった期の数〉・開閉の印 ▾、#709）で、行を押すとその下の同じ面の中に期のカード（角丸 12px・影なし・地はページの地の色）を開く。期のカードの順位のバッジは灰色の地に灰色の字（優勝は淡い金のまま）。暗い配色のメンバー限定の印は地 `#3a3a3c`・字 `#f5f5f7`（10.42:1） |  | `style.css` の「タイトル戦(title/、#222)」節、`docs/notes/title-pages.md`、2026-11-04 の決定（CHAT-1104-TTL-04） |
| 写真カード（名前・帯） | 名前はカード幅の 13%（13〜22px）、下端から透明になるグラデーションに白文字と濃い影。大会名の帯は `rgba(0,0,0,.75)`＋白字 |  | `style.css` の `.mj-saikyo-name`・`.mj-title`、`docs/notes/title-pages.md`（TP-14〜TP-16） |
| 写真カードの文字（文字が大きいとき） | 上の帯と名前の高さの合計が写真の高さの7割を超えるカードが1枚でもあれば、その並び全体で文字を写真の外に出す（帯は写真の上、名前は写真の下で地は `rgba(0,0,0,.75)`）。ふだんの文字の大きさでは写真に重ねる今の形 |  | `title/` の写真カード（`.mj-title-holders`）・`live/` の写真カード（`.mj-live-players`）。`assets/title.js`・`assets/live.js` の `fitCardLabels()` が `.is-text-large` を付ける。#525 G2-11（2026-10-11、案C） |
| ヒーロー（動画系・`live/`） | 高さは `min-height: clamp(420px, 72vh, 640px)`（中身が収まらなければ伸びる）。戻るボタンのあるヒーローは中身の上に `calc(clamp(12px, 3vw, 24px) + 44px + 8px)` の余白 |  | `style.css` の「ヒーロー」、#525 G2-06（2026-10-11） |
| 表の数字の列（全般） | `font-variant-numeric: tabular-nums` で数字を等幅にし、列の最小幅は `ch`（「0」の幅）で決める。等幅にしない列は `em` で決め、幅の広い数字（「4」など）でも折り返さないことを確かめる（等幅でない数字を `ch` で決めると、`rh_results_detail` の着順のように折り返す）（表・グラフの数字） |  | 2026-10-11 の横断レビューの振り返り（`docs/decisions/site-review.md`）。`tabular-nums` は `style.css` に既に 9 箇所ある |
| 表の数字の列（`rh_results_detail`） | 日付は「-」でだけ折り返す。得点は折り返さない。着順は `min-width: calc(3.2em + 8px)`（数字を等幅〈`tabular-nums`〉にしていないため `ch` でなく `em` で決めている。字の幅が字ごとに違っても5桁が収まる）で、6桁以上だけ折り返す。その分ほかの文字の列が細くなり、ページが現行から 390px で +22%（27,448→33,548px）、360px で +40%（33,450→46,675px）長くなるのは受け入れた（2026-10-11） |  | `style.css` の `#rh_results_detail_table`、#525 G2-07（2026-10-11） |
| 固定バー（絞り込み） | 動画の一覧（`wayhome/`・`mtsuku/`・`study/`・`exam/`）の navbar 直下に固定（`position:sticky`）。背景は半透明 `rgba(20,20,24,.6)`＋`backdrop-filter:blur(10px)`、下枠 `1px rgba(255,255,255,.14)`、`padding:8px clamp(16px,5vw,48px)`、`gap:10px`。最強戦・`title/` のページには置かない（最強戦の年度は題名から選ぶ、SKD-12） |  | `style.css` の `body:has(.mj-video-list) .mj-filterbar`、`docs/notes/saikyo-page-design.md`（SK-18） |
| パンくずの区切り | 「/」（`title/`〈新しい形のパンくず〉と `live/` で同じ）。13px（`0.8125rem`）・灰色（`--mj-n-muted`）・太さの指定なし。リンクは押せる 44px（`min-height:44px`）だが、`live/`・`title/`・最強戦の新しい形のページ（`.mj-*-n-page`）では上下 -12px の余白で行を 20px にする |  | `style.css` の `.mj-saikyo-n-crumb li + li::before`、`docs/notes/live-page-design.md`（LP-11） |
| 見出し（`resource_efficiency`） | `h1.mj-page-heading`（16px・500）は画面に見える。余白は本文の `.mj-margin-text` にそろえる（左右 32px・上 24px） |  | `style.css` の `.mj-page-heading`（#152・#525。経緯は `docs/notes/handover-archive-2026.md`） |
| 選ぶ部品（新しい形） | 溝（地 `--mj-n-groove`・角丸 10px・内側 2px）の中で、選んだ1つが白く浮く（角丸 8px・太字の紺）。高さ 44px、字は 16px。字数に関係なく同じ幅（`grid-auto-columns:1fr` と `min-width:max-content`）。1行に入らないもの（ランキングの9部門）は格子で全部を並べる（下の「格子の選ぶ部品」。2026-10-14 までは同じ幅の横スクロール） | houou/ のみ | `style.css` の「新サイトのデザインの基本の形…を houou/ に当てはめる」の節 |
| 共通ナビ（新しい形） | 細い帯（48px、面の色の地＋下の 1px の線）の左にロゴ「R」、右に AI 検索のアイコン（虫眼鏡に小さな光の印の SVG、読み上げ「AI に質問」）と「≡」（どちらも 44px 以上）。≡ を押すと下から「メニュー」のシート（`.mj-houou-sheet` と同じ部品）が開き、項目をまとまり（選手・大会〈先頭はタイトル戦〉・動画・リソース・良栄）ごとの面に行で並べる（今いる項目は太字の紺、`aria-current`。`navbar.js` に足した項目でまとまりに無いものは、その項目の名前のまとまりとして末尾に出る）。背景を押す・Esc・右上の ✕（読み上げと説明は「閉じる」。pro/ のシートと同じ絵、2026-12-04）で閉じ、押したボタンへフォーカスを戻す。アイコンを押すと帯のすぐ下（ページの上部）に横断の質問欄（`assets/top_ask.js`、`contest: "all"`。houou/・ouka/・jwrc/・wrcr/・saikyo/ では `context` にその大会、入力欄の例もその大会のもの）が開き、答えもその下に出る（欄の幅は本文の面〈`.mj-race` の 400px〉と同じで、入力欄の左右の端が本文の面にそろう）。入力中は欄の下に連盟プロの選手名の候補（「選手を探す」の候補と同じ部品。選べば pro/ の個別ページ、選ばずに送れば AI に聞く。`docs/notes/ask-worker.md`「入力中の選手名の候補」、#707）。もう一度押すか Esc で閉じ、開くと入力欄、閉じるとアイコンへフォーカス。ページの中の質問欄は全ページでやめた（2026-11-04。pro/ のトップは pro/ の作業で外した）。PC 幅でも同じ帯で、背景は画面いっぱいのまま、中身（ロゴと右のボタン）の左右の端を本文の列の端にそろえる（2026-12-05 の決定、TOP-30。列の幅は `<body>` から継ぐ `--mj-page-w`: 本文が `.mj-race` のページは `navbar.js` が `<body>` に付ける `mj-nav-race` から `--mj-race-w`〈400px〉、最強戦・放送対局・タイトル戦の新しいページは `--mj-saikyo-max-w`〈400px〉、r/ は `assets/ryoei/world.css` の `--ryoei-col-w`〈560px、2026-12-06〉。持たないページ〈番組の絵が画面いっぱいのページ〉と、列が画面いっぱいになる幅では今までどおり左 16px・右 4px）。≡ のメニューとページの中の絞り込みのシート（どちらも `.mj-houou-sheet`）も同じ列の幅で中央に出し、シートの内側の余白（16px）がロゴの左の端にそろう（2026-12-06 の決定、TOP-32・33。`.mj-houou-sheet` の `max-width: min(560px, var(--mj-page-w, 100%))`。列を持たないページは最大 560px、列が 560px より広いページも 560px まで）。`navbar.js` が新しい形にするページ（`newNavCurrent` が入るページ: `/log/`・`/houou/`・`/ouka/`・`/r/`・`/top/`・`/jwrc/`・`/wrcr/`・`/pro/` のパスと `/resource_dictionary.html`（辞書、「リソース」に印、#672）、帯だけ新しい形にする `/resource_efficiency.html`（牌効率、「リソース」に印）・`/rh_results.html`・`/rh_results_detail.html`（良栄の成績・成績詳細、「良栄」に印）〈本文は今の形のまま。`navbar.js` が `<body>` に `mj-nav-only-page` を付け、`style.css` が色の変数をほかの新しい形のページと同じ明暗の値で置く。暗い配色では本文も変数で置き換える〈地・字・リンク〈#8ab4f8〉・`color-scheme: dark`・表の縞と見出し・ホバー・説明文・X のアイコン〈白〉・牌効率の棒〈`fill` 属性を CSS で紺の役に上書き〉と文字。明るい配色は今の形のまま。`style.css` の「帯だけ新しい形のページの暗い配色」の節、2026-12-07〉。`mj-nav-race` は付けず、帯の中身は左 16px・右 4px。成績・成績詳細は帯を画面の上に固定したまま、表の見出しが帯の下で固定される。2026-12-07、#719〉、`<body>` の `mj-saikyo-n-page`・`mj-live-n-page`・`mj-title-n-page`（title/ の全ページ、「タイトル戦」に印）、番組の `/wayhome/`・`/exam/`・`/mtsuku/`・`/study/`・`/live/` の下のパス、`<body>` の `mj-404`〈404 のページ。どの URL でも返るのでパスの分岐より先に見分け、印は付けない。2026-12-08〉）だけで、項目は `navbar.js` の `document.write` の1か所から読む（`mjNavBand()`、シートと質問欄は `assets/nav.js`）。番組の濃色のページ（`.mj-video-page`）は帯・シート・質問欄の色をページの濃色（`--mj-v-*`）で置く | log/・辞書（resource_dictionary.html）・牌効率・良栄の成績・成績詳細（帯だけ、#719）・houou/・ouka/・jwrc/・wrcr/・pro/・r/・top/、最強戦の新しい年度・対局のページ、live/ の全ページ、帰り道・プロテスト・Mつく・女流勉強会の一覧と各話、title/ の全ページ（2026-11-04、CHAT-1104-TTL-05）、404 のページ（2026-12-08） | `navbar.js`、`assets/nav.js`、`style.css` の「新しいナビ（#101、2026-11-04 の決定・案 A…）」の節、`docs/decisions/top.md`「2026-11-04」 |
| 共通ナビの 404 とドロップダウンの配色 | 404 のページ（`body.mj-404`）にも新サイトの色の変数を置き、新しい形の帯（2026-12-08 からどの URL の 404 も新しい形）が明るい配色で面の地と下の 1px の線を出す（本文の地は明るい配色では白のまま）。黒いナビのドロップダウンは、濃色固定のページ（`body:has(.mj-video-page)`）では明暗とも濃色トークンの surface（`#1e1e1e`・字 `#f5f5f5`、15.29:1）にする（地が明暗とも暗いため。2026-10-31）。404 の暗い配色の黒いナビのドロップダウンの規則（`body.mj-404 .navbar-dark .dropdown-menu`、新しい形にする前の `#1c1c1e`・字 `#f5f5f7`）は、404 に黒いナビが無くなったので当たらない（残すかは CHAT-1208-AIC-89 の判断待ち）。従来の明るいページは Bootstrap の既定の白地のまま | 404・濃色固定のページ | `style.css` の「新サイトのデザインの基本の形…」の節と暗い配色の `@media`（404）、`body:has(.mj-video-page) nav.navbar` の次の規則（濃色固定）、2026-10-31（PRO-06 の続き） |
| 再生のボタン（新しい形） | 題の行（順位変動）・名前の面（個人成績のリーグのタブ、2026-10-15）の右端。押せる 44px、見た目は紺の 34px の丸（中の印は白）。データの上に重ねない | houou/ のみ | 同上、grill Q10-1 |
| 選手の部品（写真・名前の面・行・カード） | 押した先は 連盟プロの個別ページ → 個別ページの無い人はその大会の個人成績 → X（新しいタブ）→ リンクなし（案1）。人が主語の部品だけに当て、年度・期・対戦・タイトル保持者の行とカードは今の行き先のまま。写真は 32px（「選手を探す」の候補）・40px（行。サイトのトップ〈top/〉のお気に入りの予定・道場部ゲスト・今日は何の日？の紹介の行と、誕生日の顔の並びも、2026-12-08 の決定）・72px（名前の面）の丸と、四角いカード。行全体がリンクの行は右端に ›。写真が無い・読めないときは、丸は名前の頭の1字の灰色の丸（`--mj-n-avatar`）、四角いカードは人型（`img/avatar.svg`）。**意図して残す違い**: ランキングの行は行全体で大会の個人成績へ・› なし（#238 はこの形で満たす）／pro/ のトップの表は名前 13px・› なし／候補の一覧は 32px・› なし／pro/compare/ の2人は名前を写真の下に太字・› なし／最強戦の卓のページの出場者のカードは最強戦の個人成績へ／帰り道・Mつくの上の絵の見出しに添える写真は見出しの字と同じ 1em（360px で約 28px、1280px で約 48px。2026-12-06 の問12 の決め直し）／AI 検索のカード（`workers/ask/` が押した先を、`assets/top_ask.js` が描画を受け持つ）は、答えた大会の個人成績へ（予定の答えと5大会に記録の無い在籍者は pro/ の個別ページ）・選手×大会で1枚・名前の上に大会のチップ（12px）・3枚まで、4枚目から「ほか N件」・個人成績のページの無い人はカードにしない（答えの文には名前が出る）。写真は行の 40px（2026-12-06 の決定、#654）。大会の個人成績の名前の面の名前の字は 16px（2026-12-06 の問9） | 選手の写真を出す全ページ（AI 検索のカード・サイトのトップを含む） | `scripts/tests/test_player_parts.py`（AI 検索のカードは `test_ask_cards`、トップは `test_top_rows_use_the_row_photo`・`test_top_favorites`）、`docs/decisions/pros.md` の 2026-12-06（CHAT-1206-PRP-106・108・110、CHAT-1206-AIC-71）、#696 |
| パンくず（新しい形） | 題名の上に 13px 灰色の1行「鳳凰戦 / 個人成績」。上の階層は紺のリンク（押せる高さ 44px・幅 44px 以上）、区切りは「/」、今のページは `aria-current="page"`。サイトのトップは入れない | houou/ のみ | `style.css` の「新サイトのデザインの基本の形…を houou/ に当てはめる」の節、2026-10-13 の Q23 |
| 表の行（新しい形） | 行の高さ 56px・アイコン 40px（旧 `jpml_pros.html` の行と同じ高さ）。列名の行は 13px 灰色。行を押せるときは右端に灰色の ›（8×14px、右から 16px） | houou/ のみ（ランキング） | 同上、2026-10-13 の Q20・Q26 |
| 格子の選ぶ部品 | 選ぶものが1行に入らないときは、横スクロールにせず格子で全部を並べる（ランキングの9部門は3段×3列）。形は選ぶ部品と同じ（溝の中で選んだ1つが白く浮く、押せる高さ 44px、字 15px） | houou/ のみ（ランキングの部門） | `style.css` の当てはめの節の `.mj-houou-chipnav`、2026-10-14 の DSN-10 |
| 選ぶボタンを兼ねる題名 | 題名（28px 太字）そのものを「第43期前期 B1 ▾」の選ぶボタンにし、▾ だけ紺。ページ名はパンくずに任せ、h1 は読み上げにだけ残す。押すと下からシート | houou/ のみ（順位変動） | 同上の `.mj-houou-race .mj-houou-picker`、2026-10-14 の DSN-10 |
| 他ページの h1 | 画面には出さず `visually-hidden`（#53 の意図的な判断） |  | `docs/notes/a11y-manual-check.md`「E. 横断確認」 |
| 検索欄の消すボタン | 自前の「×」（`.mj-houou-clear`: 44×44px・地なし・字は `--mj-n-muted`、`aria-label="入力を消す"`）を欄の右端に置き、文字のある間だけ出す。押すと欄を空にして検索前の表示に戻し、欄へフォーカスを戻す。ブラウザが `type="search"` に付ける「×」は全端末で消す（iPhone の Safari では出ないため）。枠を入れ物が持つ欄（`.mj-houou-search`・`.mj-saikyo-n-search`）は枠の中に並べ（右の余白 4px）、枠を入力欄が持つ欄（帰り道など・対戦成績）は入力欄の右端に重ねる | houou/ ほかの選手ページ・pro/・log/・title/・live/・wayhome/・mtsuku/・study/・exam/・saikyo/vs/（books/ は除く。ブラウザの「×」のまま） | `style.css` の `.mj-houou-clear` と `::-webkit-search-cancel-button` の規則、#706 |
| `hidden` で消す要素 | Bootstrap Reboot の `[hidden]` は `display: none !important`。**出していない間も場所を空ける要素には `hidden` を使わず**、クラスか `aria-hidden`＋`visibility` で切り替える。やむを得ず `hidden` を使うときは `[hidden]` を付けたセレクタで `display` を書く（場所を空けるなら `!important` で上書きする） | 全ページ | `style.css` の `.mj-pager[hidden]`・`.mj-video-card[hidden]`（クラスの `display` に負けずに消す）、`:is(.mj-houou-trend-tip, .mj-houou-lg-tip)[hidden]`（`display: grid !important` で場所を空ける）（2026-10-14 の振り返りの決定） |

## 5. 未決・食い違い

決まっていない値と、系統の間で値が食い違う箇所は、この文書に書かず #528（デザインの不足・不整合） にまとめた。実測の一覧（系統A〜F の値・出典の行・決まっているか）は `docs/logs/CHAT-1006-SWP-01.md`「(b) 値が決まっていない箇所と、系統の間で値が食い違う箇所」にある。

## 6. 更新のしかた

- 値を決めたら、該当の表に値・適用範囲・出典（`style.css` の節か決定の記録）を足す。未決から決定済みへ移すときは、`docs/decisions/` に決定を書いてから足す
- 行番号を書き換えるのは `style.css` の節が動いたときだけ。出典はコメントの文言か issue 番号を主にする

## 7. チャット側の決め方

チャット側が見た目を決める指示を書くとき（2026-10-14 に `docs/notes/chat-side-operations.md`「見た目の決め方」から移した、#492）。

- **見た目は文章で往復せず実物で見比べる。** 案が2つ以上なら両方を実装し、ページ内のラジオボタン（URL パラメータではない。平野さんの指定）で切り替える比較ページにする。
  比較ページは noindex・どこからもリンクしない・sitemap に載せない。
  **採用後は使わない案のコードとラジオボタン、比較ページを消す**（作り方は `docs/notes/title-pages.md`）
- **見た目の分かれ目（置き場所・形・色など）は Claude Code の「自然な方」に委ねず、分かれ目ごとに案を並べる。** 印（ピル・帯など）がどの要素のものかが問われる形では、
  上下・左右の要素との空き（px）を測らせて表に書かせる（SKR-10 でピルの中・外を委ねて外になり、iPhone で上下どちらのカードの結果か迷った。SKR-13 で5案を並べ、空きを測って決め直した）
- **見た目を変える指示では、マージの可否を平野さんに聞く前に、プレビューを 360px 相当（できなければ PC の幅）の明・暗で見て、気になる所を先に挙げる**（2026-10-14。`docs/notes/chat-side-operations.md`「確認用 URL」から移した）
- **平野さんに実機確認（スクショ）を頼むときは、ページごとに、画面に入れる要素・スクロールの位置・文字の大きさの段階を書く**（「〇〇のスクショ」だけでは別の部分が写り、撮り直しになる）
- 試作 → 画面イメージ → 平野さんの判断 → 本実装 → マージ の順に指示を分けると手戻りが少ない
- **規則から決めた値も、実装の前にその値を含めた見本を見せる。** 規則を満たすことと見た目として受け入れられることは別
- 見た目から断定しない
- **コントラスト比などの数値は手計算せず、計算式（WCAG 2.x の相対輝度など）を明示して Claude Code にも計算させ、突き合わせる**。色を直す指示は、先に今の比を測らせ、基準を満たしていれば変えない形で書く（見た目の印象と比は食い違うことがある）
