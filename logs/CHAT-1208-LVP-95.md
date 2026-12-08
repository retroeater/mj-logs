# CHAT-1208-LVP-95

- 着手日時: 2026-12-08
- 対象issue: #727（起票した）
- ブランチ: work/1208-lvp
- 着手時HEAD: 3b157cd17e

## 指示

【Claude作成】Claude Code 向け指示：カレンダーを選んで自分のカレンダーに登録できるページ `/calendar/` を、未公開で作る（起票を含む。プレビューで止まる）
Chat-Ref: CHAT-1208-LVP-95
マージ: 判断待ちで止まる（平野さんがプレビューを見て決める。変わる範囲: 新しい `calendar/` 配下・その CSS と JS・`.github/workflows/check-assets.yml` の許可リスト・`docs/notes/`・`docs/handover.md`・`docs/decisions`・`docs/logs`。`navbar.js`・`_redirects`・`sitemap*.xml`・`llms.txt` は変えない）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-lvp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
メニューの「カレンダー」は今、Google カレンダーの埋め込み（全部を重ねた月表示）へ転送するだけ。これを、カレンダーを1つずつ選んで自分のカレンダーに登録できるページにする（TOP の系列のチャットから LVP へ渡された平野さんの要望）。この指示は「作る」段（docs/new-page-checklist.md の「作る」と「段1 未公開で入れる」）まで。公開（メニュー・転送の切り替え）は別の issue・別の指示で行う。

### 決定（2026-12-08、平野さん）
- 進め方: 先に grill で1つずつ決めてから、起票と実装の指示を出す
- 載せるカレンダーの範囲: 今の埋め込みの6つ（祝日を除く）＋ mj_書籍 の7つ。ただし mj_書籍は今は載せず、6つで先に作る。mj_書籍は、書籍の系列（BKS）が同期を戻してから1行足す
- mj_書籍の予定は、スプレッドシート「R_その他」の「書籍」シートから自動で作るようにする。この作業は書籍の系列（BKS）に頼んだ（2026-12-08 に伝言を渡した）
- 今の重ねた月表示: ページは一覧だけにし、今の Google の月表示へのリンクを1つ置く（新しいタブ）。ページの中に埋め込まない
- 一覧の行の形: 1行に「追加」が1つ。押すと pro/ の個別ページのカレンダーのシートと同じシートが下から出て、手段を選ぶ
- ページの URL: `/calendar/`。`/resource_calendar.html` は、公開の時に `/calendar/` への 301 に替える（この指示では替えない）
- 行の名前・説明・並び（チャット側が出した表の案に、平野さんが「連盟の予定表→連盟予定表」とだけ直しを答えた。ほかの行はそのまま）:

  | 順 | 表示する名前 | 説明の1行 | 元のカレンダーの名前 |
  |---|---|---|---|
  | 1 | 放送対局 | 放送の開始時刻・対局者・実況・解説つき | mj_放送対局 |
  | 2 | 連盟予定表 | 連盟の対局の予定（終日。放送の無い対局も含む） | 【一般公開】予定表 |
  | 3 | 道場部ゲスト | 道場のゲストの予定 | mj_道場部ゲスト |
  | 4 | 誕生日 | 連盟の選手の誕生日 | mj_誕生日 |
  | 5 | Mリーグ | Mリーグの試合の日程 | mj_Mリーグ |
  | 6 | 最強戦 | 麻雀最強戦の日程 | mj_竹書房 |
  | （後で） | 書籍 | 麻雀の本の発売日 | mj_書籍 |

### 前提（チャット側。平野さんの決定ではない）
- 目的と手本: 来るのは、連盟の対局や放送の予定を自分のカレンダーで見たい人。手本は pro/ の個別ページのカレンダーのシート（`scripts/generate_pro_pages.py` の `ics_sheet()`・`ICS_APP`・`ICS_GOOGLE`・`ICS_COPY`・`close_button()`、`assets/pro.js` の `setupIcs()`・`sheetToggle()`・`copyText()`・`icsCopyStatus()`、決定は docs/decisions/pros.md の 2026-12-03〜04 の節）。チャット側が cloudflare 3a50530f5 で読んだ
- 今の形（同じく cloudflare 3a50530f5）: `navbar.js` の「リソース」の「カレンダー」は `/resource_calendar.html`（新しいタブ）。`_redirects` の `/resource_calendar.html` の行が Google カレンダーの埋め込みの URL へ 301。その URL の `src`（base64）は7つで、復号した順に 1 祝日・2 【一般公開】予定表・3 mj_Mリーグ・4 mj_竹書房・5 mj_道場部ゲスト・6 mj_誕生日・7 mj_放送対局（名前は、チャット側が Google カレンダーのコネクタで ID ごとに読んだ。2 は `scripts/lib/yotei.py` の `CALENDAR_ID`、5 は `scripts/generate_pro_pages.py` の `DOJO_CALENDAR_ID`、7 は `scripts/lib/live_calendar.py` の `CALENDAR_ID` と先頭が同じ）。カレンダーの ID はログ・issue に書かず、この順番か定数名で指す
- サイト直下に `calendar/` は無く、`_redirects` に `/calendar` の行は無い
- 平野さんが見た見本（会話の中の図。色・寸法は決めていない。行の組み立てだけ）:
  - 一覧は1つの面の中の行。行の左に名前（太字）とその下に説明の1行（灰色の小さい字）、右端にカレンダーのアイコンつきの「追加」
  - シートは、見出し「「放送対局」をカレンダーに追加（自動更新）」（行の名前が入る）と右上の ✕、行は「カレンダーのアプリ」（スマホの絵）・「Google カレンダー（PCのみ）」（ノートPC の絵）・「URL をコピー」（コピーの絵）の3つ
- リンクの作り方（要確認。チャット側のサンドボックスからは calendar.google.com に届かず、開いて確かめていない）:
  - カレンダーのアプリ: `webcal://calendar.google.com/calendar/ical/<ID を URL 符号化>/public/basic.ics`
  - Google カレンダー: `https://calendar.google.com/calendar/render?cid=<ID を URL 符号化>`（pro/ は cid に webcal の URL を入れているが、こちらは Google のカレンダーなので ID をそのまま入れる案）
  - URL をコピー: 上の iCal の URL の https 版
  - 月表示: 今の `_redirects` の `/resource_calendar.html` の行き先と同じ URL（値は1か所に持つ。公開の指示で `_redirects` の行が替わっても月表示のリンクが残るように、ページの側に持つ）
- 作りの案（実物に合わせて変えてよい。変えたら理由を報告に書く）:
  - データは固定の6行なので、手書きの静的ページ（`calendar/index.html`）か、既存の生成の仕組みに小さく乗せるかは、既存の同じ型のページに合わせて Code が選ぶ
  - `assets/pro.js` は変えない（未マージの work/1204-prp-nenpyo が変えている。2026-12-08 にチャット側が compare で見た）。シートの開閉とコピーは、pro/ と同じ動き（開く・✕・外側・Esc で閉じる・フォーカスの戻し・コピーできないときの入力欄・読み上げ）を calendar 用の小さな JS に同じ形で持つ。見た目は既存の CSS のクラス（`mj-houou-sheet`・`mj-houou-menu`・`mj-pro-ics-*` など）を使い、新しい色・寸法を作らない（docs/notes/design.md）
  - ページの題は「カレンダー」。一覧の上に説明の1行（例「登録すると、予定が自分のカレンダーに自動で入ります」）。文言は docs/new-page-checklist.md「UI 文言の規約」に合わせる
  - 外部のスクリプト・iframe・フォントは足さない（リンクだけ。`_headers` の CSP は変えない見込み）
- 未マージの work/1205-top（新トップの公開、判断待ち）が `.github/workflows/check-assets.yml`・`docs/notes/static-generation.md`・`navbar.js`・`_redirects`・`scripts/regenerate.py` を変えている。work/1208-gdv-rules も `check-assets.yml` を変えている（どちらもチャット側が 2026-12-08 に compare の files で見た。どの行かは見ていない）

## 手順
1. 起票の前の確かめ: 同じ目的の issue（open・closed。検索語は「カレンダー」「resource_calendar」「calendar」）と未マージの work/ ブランチを CLAUDE.md「issueの着手ルール」のとおり確かめ、見つかれば止まる。上の「前提」の今の形（`navbar.js`・`_redirects` の行・`src` の7つの順と定数の対応）を実物で確かめ、食い違えば止まる。合えば「作る」issue を起票する（題の案「カレンダーを選んで登録できるページ /calendar/ を作る」。本文に目的・決定の表・「公開は別の issue」を書く。ラベルは `分野: UI/UX`。`対象:` のラベルは合うものが無ければ付けずに報告に書く）。
2. `/calendar/` を未公開で作る（docs/new-page-checklist.md「作る段の確かめ」「段1」）。6行の一覧・行ごとの「追加」とシート・月表示へのリンク。noindex を付け、navbar・サイトマップ・`llms.txt`・既存のページからはリンクしない。確かめること:
   - 6つのカレンダーの iCal の https の URL に、セッションから HEAD か GET を1回ずつ送り、状態コードを行ごとの表でログに書く（届かなければ「未確認の項目」に回す。カレンダーの ID は表に書かず、行の名前で書く）
   - headless Chrome で 360px・375px・PC 幅・1920×1080 を開き、行のはみ出し（横スクロール）が 0 件、いちばん長い行（2「連盟予定表」の説明、3「道場部ゲスト」の名前）が崩れていないこと、シートが開く・✕／外側／Esc で閉じる・フォーカスが「追加」に戻ること、「URL をコピー」でその行の URL が写ることを確かめ、結果をログに書く
   - シートの開閉・コピーの分岐に検査を1本残す（CLAUDE.md「コード規約」）
3. 文書と公開の issue: docs/notes/static-generation.md「ページの一覧」に「noindex・メニュー未掲載、公開は #NNN」を書く。docs/notes/ に新しい文書を作るなら docs/handover.md の関連文書の表に1行足す。公開の issue を起票する（本文は docs/new-page-checklist.md「段2」を写し、次を書く: メニューの位置は「リソース」の「カレンダー」をそのまま `/calendar/` に替える・`target="_blank"` を外す／`/resource_calendar.html` は `/calendar/` への 301 に替え、docs/notes/redirects.md と docs/notes/yotei-sheet.md の導線の記述を直す／公開の時期は平野さんが決める／「作る issue を待つ」／mj_書籍の行は BKS の同期が戻ってから足す）。作る issue に公開の issue の番号をコメントする。この指示の決定を docs/decisions に記録する（分野のファイルは docs/decisions/README.md に従って選ぶ）。

## 止まる条件
- 前提が食い違う（`_redirects` の `src` が7つでない・順や定数との対応が違う、`calendar/` が既にある、手本の関数が無い、など）
- 同じ目的の issue がある、他セッションの着手中コメントがある
- 決定に無い形を選ぶ必要が出た（行の形・シートの手段・名前や説明の文を変えないと作れない、など）。仮置きで進めず、案を「判断が必要なこと」に書いて止まる。ただし、前提の「リンクの作り方」が実物で開けないと分かったときは、開ける作り方に替えて進め、替えた理由を報告に書く
- `_headers` の CSP・`navbar.js`・`_redirects`・`sitemap*.xml`・`llms.txt`・`assets/pro.js`・`scripts/generate_pro_pages.py` を変える必要が出た（変えずに止まる）
- 新しい依存（パッケージ・CDN・外部 API・新しいワークフロー）が要る
- 未マージの work/ ブランチが、変えるファイルの同じ行・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。`check-assets.yml` の許可リストと static-generation.md「ページの一覧」は work/1205-top・work/1208-gdv-rules と別の行なら進める）
- この指示ではマージしない（冒頭の「マージ:」の行のとおり、プレビューで判断待ち）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（起票した2つの issue の番号、選んだ作り〈手書きか生成か〉と理由、iCal の URL の確かめの表、画面の確かめの結果、平野さんに実機で見てほしい点を含める）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-LVP-95.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0: 「指示」欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順・作業ブランチの行がそろう（欠けなし）
- 同じ Chat-Ref のコミット: なし。LVP は既存の系列（最初の指示ではない）。issue の指定なし
- 差分の範囲: 冒頭の「マージ:」の行の「変わる範囲」に `scripts/`（生成スクリプト・`regenerate.py`・`scripts/tests/`）が無い。前提の「作りの案」は既存の生成の仕組みに乗せることを Code の選択として認めているので止まらず、生成を選んだときは範囲の外の変更として報告に書く
- ブランチ: `work/1208-lvp` を `origin/cloudflare`（3b157cd17e）から作った

### 手順1: 起票の前の確かめ
- 同じ目的の issue（open・closed、「カレンダー」「resource_calendar」「calendar」）: なし。近いもの: #231「開催中・直近の大会日程を表示する」（目的が違う）。ラベル「対象: resource_calendar」の issue（#379・#390〜#393・#407・#426・#503）は、どれもカレンダーの中身（予定の取り込み・同期）で、ページの形ではない
- 他セッションの着手中コメント: 対象の issue がまだ無いので該当なし
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）: 同じ目的のもの無し。変えるファイルの重なり:
  - work/1205-top: `scripts/regenerate.py` の `OUTPUT_OVERRIDES` の `top_page` の行、`check-assets.yml` の `top)` の前のコメント、`docs/notes/static-generation.md`「ページの一覧」の前置きの段落・`pro/` の行・トップの行、`docs/handover.md` の最終更新・2章・関連文書の表の `top-page.md` の行
  - work/1208-gdv-rules: `check-assets.yml` の文書の容量の検査の節、`docs/handover.md` の97行目付近
  - → 新しい行はこれらと別の行に置く
- 前提の今の形（`origin/cloudflare` 3b157cd17e で確かめた）:
  - `navbar.js` 47行目: 「カレンダー」は `/resource_calendar.html`・`target="_blank"`（一致）
  - `_redirects` 1242行目: `/resource_calendar.html` → Google カレンダーの埋め込みへ 301（一致）
  - `src` は7つ。1 は祝日、2 は `yotei.CALENDAR_ID`、5 は `DOJO_CALENDAR_ID`、7 は `live_calendar.CALENDAR_ID` と一致（全体が一致）。3・4・6 はリポジトリに定数が無く、iCal の `X-WR-CALNAME` がそれぞれ mj_Mリーグ・mj_竹書房・mj_誕生日（前提と一致）
  - サイト直下に `calendar/` は無く、`_redirects` に `/calendar` の行は無い（一致）
  - 手本の関数（`ics_sheet()`・`ICS_APP`・`ICS_GOOGLE`・`ICS_COPY`・`close_button()`、`setupIcs()`・`sheetToggle()`・`copyText()`・`icsCopyStatus()`）はすべてある
- 6つの iCal の https の URL（`.../public/basic.ics`）に GET を1回ずつ（UA に mj-internal）:

  | 行 | 状態 | Content-Type | 予定の数（VEVENT） |
  |---|---|---|---|
  | 1 放送対局 | 200 | text/calendar | 2,649 |
  | 2 連盟予定表 | 200 | text/calendar | 1,145 |
  | 3 道場部ゲスト | 200 | text/calendar | 1,512 |
  | 4 誕生日 | 200 | text/calendar | 1,071 |
  | 5 Mリーグ | 200 | text/calendar | 933 |
  | 6 最強戦 | 200 | text/calendar | 123 |

- ラベル: 「分野: UI/UX」と、合うものとして「対象: resource_calendar」（説明「カレンダー（リソース、Googleカレンダーへのリダイレクト）」。このページが置き換える導線）を付ける
- 「作る」issue を起票した: #727（ラベル「分野: UI/UX」「対象: resource_calendar」「状況: 対応中」）。着手中のコメントを書いた

### 手順2: ページを作る（途中で止めた）
- 作りは生成を選んだ: `scripts/generate_calendar_page.py` が `calendar/index.html` を書く。理由: 新サイトのサブディレクトリのページ（`pro/`・`log/`・`top/`・`r/` など）はすべて生成で、手書きのページは今のトップ（`index.html`）と `404.html` だけ。シートの文言・✕・行の部品・アイコン（`generate_pro_pages` の `ICS_APP`・`ICS_GOOGLE`・`ICS_GOOGLE_URL`・`ICS_COPY`・`close_button()`・`row_link()`、`lib/icons.line_icon()`）と、カレンダーの ID の定数（`live_calendar.CALENDAR_ID`・`yotei.CALENDAR_ID`・`DOJO_CALENDAR_ID`）を写さずに使える。定数の無い3つ（Mリーグ・最強戦・誕生日）と月表示の URL は生成スクリプトの定数に置いた（値は今の `_redirects` の行と同じ）
- 範囲の外の変更: `scripts/generate_calendar_page.py`・`scripts/regenerate.py`（`OUTPUT_OVERRIDES` に `calendar_page`、`SHARED_GENERATORS` に `pro_pages`。どちらも work/1205-top の変えた `top_page` の行と別の行）・`scripts/tests/js/calendar.test.js`
- `assets/calendar.js`: `assets/pro.js` の `sheetToggle()`・`setupIcs()`・`copyText()`・`icsCopyStatus()` と同じ動きを、行ごと（id は `cal_<key>_…`）に持つ。`assets/pro.js` は変えていない
- `assets/calendar.css`: 行全体を「追加」のボタンにするための戻し（幅・字・揃え）と、右端の「追加」の並び。色・寸法は既存の変数と既存の値（0.875rem）だけ
- `.github/workflows/check-assets.yml`: 許可リストに `calendar) return 0 ;;` を `log)` の下に足した（work/1205-top の `top)` の前のコメント、work/1208-gdv-rules の容量の検査の節と別の行）
- 一覧の行の形: 行全体を「追加」のボタンにした（見た目は見本どおり、名前と説明が左、右端にカレンダーのアイコンつきの「追加」）。ほかの面の行（`.mj-houou-card`）が行全体で押せるのにそろえ、押せる広さを取るため。シートを閉じるとフォーカスはこの行のボタンに戻る
- 検査: `node --test scripts/tests/js/calendar.test.js` 6件すべて通る（✕・幕・Esc で閉じてフォーカスが戻る、閉じているときの Esc、コピーの成功・失敗・安全でない文脈）。修正前の形でも通らないかを、`assets/calendar.js` をわざと壊して確かめた（フォーカスを戻さない → 1件落ちる、コピーの成否の分岐を逆にする → 3件落ちる、Esc を見ない → 1件落ちる）。JS の検査は全体で 58件通る
- **止めた理由: `navbar.js` を変える必要が出た（止まる条件）**
  - `python3 -m unittest discover -s scripts/tests` で `test_top_page.NavTest.test_pages_with_a_sheet_have_the_column` が `calendar` で落ちる（2,794件中1件）。この検査は「シートのあるページは列の幅（`--mj-page-w`）を持つ」ことを見ており、印は `navbar.js` がパスで付ける `mj-nav-race`（`NAV_RACE_PAGES`）か、最強戦・放送対局・タイトル戦の `<body>` の class のどちらか
  - `navbar.js` はパス（`/log/`・`/top/`・`/pro/` など）で新しい形のナビを出し分けており、`/calendar/` には分岐が無い。headless Chrome（375px、ローカルの静的配信）で開くと、ナビは今の形の黒い帯（`navbar-dark bg-dark`）で、`<body>` に `mj-nav-race` が付かない。同じ条件で `/log/` は白地のナビ（`mj-nav-new mj-nav-band`）と `mj-nav-race` が付く
  - 本文（題・説明の1行・6行の一覧・月表示のリンク）は新しい形の面で出て、横のはみ出しは 0
  - 未公開のページにも分岐を足した前例がある（`/log/`〈公開は #640〉・`/top/`〈#101〉・`/r/`〈#656〉の分岐は未公開の間に入っている）。足すなら `/log/` と同じ1行（`newNavCurrent = 'リソース'`）で、メニューのリンクは変えない
  - 最強戦などの `<body>` の class を借りると、地の色・ナビの項目の印がそのページの物になるので使わない。検査に例外を足すのは検査を弱めるので、しない
- ここまでを作業ブランチに push した（6f2a4d89ef）。check-assets は「Python のテスト」の段だけが上の1件で失敗（2,794件中1件）。「公開対象の最上位を確認」の段は `calendar` を許可して成功。Workers Builds は成功
- **止めた理由の2つ目: `_redirects` も変える必要がある**。プレビュー（ブランチの別名）で `/calendar/` は 404、`/calendar/index.html` は 200。配信は `html_handling: none` なので、ほかのサブディレクトリのページと同じく `_redirects` に `/calendar  /calendar/  301` と `/calendar/  /calendar/index.html  200` の2行が要る（`/log/`・`/top/` の行と同じ形。`/log/` は同じ別名で 200）。指示では `_redirects` を変えないので、足さずに止めた。プレビューは `/calendar/index.html` で見られる
- 手順2の残り（4つの幅の画面の確かめ・シートの開閉とコピーの画面での確かめ）と手順3（`docs/notes/static-generation.md`・公開の issue・作る issue へのコメント）は、判断を待って止めた
- 決定を `docs/decisions/page-release.md` に足した（分野の一覧の「新しいページ・メニューの公開」）

### レビュー（新しい文脈のサブエージェント、1往復）
- 対象: 6f2a4d89ef の差分（生成スクリプト・`calendar/index.html`・`assets/calendar.{js,css}`・JS の検査・`regenerate.py`・`check-assets.yml`）。観点: URL の符号化・id・エスケープ、月表示の URL が `_redirects` と同じか、pro.js との動きの違い、読み上げ、検査が分岐を通るか、コード規約
- 結果と扱い:
  - 重要「`_redirects` に `/calendar/` の行が無く 404」→ 上の止めた理由の2つ目と同じ。止まる条件のため足さない
  - 重要「`docs/notes/static-generation.md`「ページの一覧」が未更新」→ 手順3。判断の後の指示で、公開の issue の番号とともに書く
  - nit「JS が読めないと『追加』が死んだボタン」「pro.js の写しが追随しない」→ `簡略化:` のコメントを残した（71635b5c1b）
  - nit「URL の組み立てに Python の検査が無い」→ `scripts/tests/test_calendar_page.py` を足した（3件。符号化を外すと落ちることを確かめた）
  - nit「Tab の循環・状態の文を一度空にする処理・複数行の id の取り違えは JS の検査が通らない」→ id の組は Python の検査で6行とも見る。Tab と空にする処理は pro.js と同じ写しなので足していない
  - 問題なし: 月表示の URL は `_redirects` の行き先と完全に一致、6つの ID が src と一致、id は行ごとに一意、noindex あり、リンク元なし、`assets/pro.js`・`scripts/generate_pro_pages.py` は不変
- 検証の証跡: `node --test scripts/tests/js/*.test.js` 58件 pass、`python3 -m unittest discover -s scripts/tests` は既知の1件（`test_pages_with_a_sheet_have_the_column`）だけ失敗、`python3 scripts/generate_calendar_page.py` は「変わりません」

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-LVP-96
- ブランチ: work/1208-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1208-lvp/docs/logs/CHAT-1208-LVP-95.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-lvp
- 確認用URL: プレビューあり（URL は最終報告）。見るのは `/calendar/index.html`（`/calendar/` は `_redirects` の行が無いので 404）。この版の印: 題「カレンダー」の下に「登録すると、予定が自分のカレンダーに自動で入ります」、6行の右端に「追加」。ナビは今の形の黒い帯
- マージ: 未（平野さんの判断待ち）
- issue: #727（起票。「作る」issue。判断待ちのコメントを書いた）。公開の issue は未起票（判断の後）
- 判断が必要なこと:
  - **止まる条件に当たった: `navbar.js` と `_redirects` を変える必要がある。** 変えずに止めた
    - `navbar.js`: `/calendar/` の分岐が無いので、ナビが今の形の黒い帯になり、列の幅の印（`mj-nav-race`）も付かない。既存の検査 `test_pages_with_a_sheet_have_the_column` がこのページで落ちる（check-assets が失敗）。案: `/log/` と同じ1行の分岐（`newNavCurrent = 'リソース'`）を足す。メニューのリンクは変えない（未公開の `/log/`・`/r/` にも同じ分岐がある）
    - `_redirects`: 配信が `html_handling: none` なので、`/calendar  /calendar/  301` と `/calendar/  /calendar/index.html  200` の2行が無いと `/calendar/` が 404（`/log/` と同じ形の2行）。`/resource_calendar.html` の行は変えない
    - 進めてよければ、続きの指示でこの2つを足し、残り（4つの幅の画面の確かめ・シートの開閉とコピーの画面での確かめ・`static-generation.md` の行・公開の issue・#727 へのコメント）を行う
  - 作りは生成を選んだ（`scripts/generate_calendar_page.py`。新サイトのサブディレクトリのページがすべて生成で、pro/ のシートの部品とカレンダーの ID の定数を写さずに使えるため）。冒頭の「マージ:」の行の「変わる範囲」に無い `scripts/`（生成スクリプト・`regenerate.py`・`scripts/tests/`）を変えた
  - 一覧の行は行全体を「追加」のボタンにした（見た目は見本どおり。ほかの面の行が行全体で押せるのにそろえた）
  - ラベル「対象:」は合うものとして「対象: resource_calendar」を付けた
  - 平野さんに実機で見てほしい点（続きの指示の後に）: 「Google カレンダー（PCのみ）」で「カレンダーを追加」の確かめが開くか（`render?cid=` に ID を入れる形。セッションからはログインできず確かめていない）、「カレンダーのアプリ」で iPhone・Android の購読の画面が開くか、行の名前の太さ（見本は太字、新しい形の行の題は通常の太さ 400 のまま）、375px で 1「放送対局」の説明が2行目に1字（「き」）だけ回ること
- 未確認の項目:
  - 4つの幅（360px・375px・PC 幅・1920×1080）の画面の確かめと、シートの開閉・フォーカスの戻り・コピーの画面での確かめ（止めたため未実施。375px のローカルの静的配信で、横のはみ出し 0 と本文の形だけを見た）。続きの指示で Claude Code が行う
  - Google カレンダーのリンクと webcal のリンクが実機で開くか（上の「実機で見てほしい点」）
- エラー: なし（check-assets の「Python のテスト」の失敗は、上の navbar.js の件で予期したもの）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9aecb13c）: https://github.com/retroeater/mj-logs/tree/main/guide/9aecb13c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md
