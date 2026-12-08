# CHAT-1208-LVP-95

- 着手日時: 2026-12-08
- 対象issue: （起票する）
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

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3b157cd1）: https://github.com/retroeater/mj-logs/tree/main/guide/3b157cd1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md
