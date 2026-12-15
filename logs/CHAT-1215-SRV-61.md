# CHAT-1215-SRV-61

- 着手日時: 2026-12-15
- 対象issue: #734・#528
- ブランチ: work/1215-srv（origin/cloudflare に早送りしてから使った）
- 着手時HEAD: 3fb3008562（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css の残りの系統（まとめて）で、判定の「怪しい」宣言・規則を1件ずつ確かめ、効いていないものを消して cloudflare へマージする（系統ごとの最後の回）
Chat-Ref: CHAT-1215-SRV-61
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1215-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1215-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-51 で「怪しい」とした宣言・規則（表A 276・表B 264）を、系統ごとに1件ずつ確かめて、効いていないものを消す。最後の回は、残りの系統をまとめて扱う: 共通の土台（Bootstrap から移した）・共通・旧サイト（表のページ）・番組（帰り道ほか）・タイトル戦 title/・放送対局 live/・pro/・新サイトの基本の形（houou/ 系）・log/・houou/forecast/（SRV-51 の表で、表A 怪しい 計 30・表B 怪しい 計 135 の見込み）と、CHAT-1215-SRV-60 までに #734 に移した持ち越しの分。見た目は変えない。

### 決定（2026-12-13〜15、平野さん）

- SRV-54 の後の判断: 案A。「怪しい」540 件を系統ごとに1本ずつ確かめて消す。順は怪しいものの数の多い系統から（houou/ → race/ の土台 → saikyo/ → 共通ナビ → 残りはまとめる）。場所のはっきりしている残り（SRV-53 の別件、:root の `--bs-*` の変数3つ、`place-items: normal`、最強戦の残ったセレクタ）は、それぞれの系統の回に入れる
- 前提の訂正: 「古い系統のページは新サイトに移すときに書き直す」は誤り（#296 は 2026-12-09 に閉じ、今のサイトを新サイトにする方針。docs/decisions/site-review.md）。後で書き直すきっかけは無いので、今確かめて消す
- 系統ごとの指示のマージ: 案A。承認済みで出す。JS の状態ごとに撮り比べ、違いが出たらマージせずに止まる
- 撮り比べのノイズ（2026-12-14、SRV-55 の判断。#734 issuecomment-7676640967）: 案A。既知のノイズに「描画の揺れ」を足す。条件は「全要素の計算済みスタイルが同じで、同じ CSS 同士の撮り直しでも出る画素の違い」。条件に当てはまらない画素の違いが出たら、これまでどおり止まる。この決まりは SRV-56 で文書に足し済み
- 描画に効かない宣言（2026-12-14、SRV-56 の判断）: 案A。カスケードでは勝つが描画には効かない宣言（どこからも読まれない変数、flex・grid でない要素の `gap`・`flex`・`align-items`・`min-width`、アニメーションの無い要素の `animation-delay` など）も消す。撮り比べの止まる条件は「消した宣言の性質だけ計算値が変わり、ほかの性質の計算値は同じで、画素の違いが描画の揺れの範囲内なら止まらない」とする。この決まりは SRV-56・57 で文書に足し済み
- 描画の揺れの文言（2026-12-15、SRV-59 の判断2）: 案A。「同じ CSS 同士の撮り直しでも、同じ種類の描画（同じ線・同じ図）に出る画素の違い」に広げた（SRV-60 で文書に反映済み）
- design.md の言い回し（2026-12-15、SRV-57 の判断。レビューの提案3）: 案A。SRV-59 で直し済み。以下は経緯: docs/notes/design.md の「flex・grid でない要素の min-width」は誤読されやすい（`min-width` はふつうの要素にも効く）ので、実際に意味している条件（例: flex・grid の子でない要素の `min-width: 0` のように、その要素では何もしない指定）に言い換える。規則の変更なので、#492 の表（知見 → 選んだ層 → 理由）を報告に付ける

### 前提（チャット側。平野さんの決定ではない）

- 対象の正は SRV-51 のログの表A・表B の、系統が目的に挙げた10系統で確かさが「怪しい」の行。SRV-52〜60 の削除で行番号が動き、空になった規則もあるので、セレクタと宣言で探す
- あわせて、持ち越しの分を入れる（中身の正は #734 の SRV-55〜60 のコメントと各ログ）: SRV-60 が回した効いていない `transition: none`・`transform: none`（reduce の `.mj-houou-term`、無条件の `.mj-houou-race .mj-race-round`・`.mj-houou-term`・`.mj-houou-race .mj-race-seg button`）、design.md の `gap` の例（段組み）、saikyo-page-design.md の変数を消した記録の重複、capture.mjs の注記の括弧に `#saikyo_results` を足す件。SRV-52 で読まれなくなった :root の `--bs-font-sans-serif`・`--bs-body-font-family`・`--bs-border-width`、外す相手の無い `place-items: normal`、既定値と同じ `display: table-cell`（新サイトの基本の形の系統）
- 数が多いので、系統ごとに表を分けてログに書く。撮り比べのページは系統ごとに1ページ以上を含める
- 「怪しい」の理由（SRV-51 のログの「限界」）を1件ずつ潰す。少なくとも次を見る
  - JS の状態: 系統ごとに、その系統のページで JS が付けるクラス・作る要素・開閉の状態を assets/ の JS を読んで洗い出す（title/ の年の切り替え・絞り込み、live/ の絞り込み、pro/ の検索・★・最近見た選手、log/ の地図・絞り込み、forecast/ の切り替え、番組のカードの開閉 など）。持ち越しの race/・houou/ の分は、SRV-55〜60 と同じページと状態で確かめる
  - 幅: 390・800・1280 に加えて、SRV-51 で踏んでいない 481〜575 の区間（例: 520）
  - `@media (hover: none)` で効く宣言（指で触る端末）と、Chromium 以外のブラウザだけが読む宣言（`-webkit-backdrop-filter` など）。確かめられないものは消さずに残す
  - 見本の外のページ: 同じ型の別のページ（pro/ の個別ページ、title/ の大会ページ、番組の回ごとのページ など）にだけある要素。表B は JS が作る要素・見本の外のページにだけある要素を特に確かめる
- 確かめた結果は3つに分ける: 消す（どの状態でも効いていない）・残す（ある状態で効く。その状態を書く）・確かめられない（理由を書いて残す）
- 撮り比べ: 消す前と後で、当たるページを明暗 × 4つの幅 × 洗い出した JS の状態で、並列なしで撮る。画素と計算済みスタイルを比べる。既知のノイズは SRV-52 の指示の前提のもの（SRV-27 のログ、houou/players/ の検索欄のカーソル、SVG の乱数の id）と、決定の「描画の揺れ」
- 消した宣言・規則を指すコメントは、実物に合わせて直すか消す。レビューで出た要修正がコメントの食い違いだけなら、直して docs/notes/self-review.md「収束」の上限の内で再レビューしてよい。上限に達した時点で残る指摘がコメントの食い違いだけなら、直さずに #734 に移してマージしてよい（未レビューの直しは入れない）。宣言・規則の変更が要る指摘が出たら、直さずに止まる（SRV-54 と同じ）
- style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み

## 手順

1. 作業ブランチを用意する。対象の行が実物にあるかを確かめ、件数をログに書く。未マージの work/ ブランチのうち、対象の規則を変えているものを確かめる。#734・#528 に着手中のコメントを書く。
2. 1件ずつ確かめ、表（行番号・セレクタ・宣言・結果〈消す・残す・確かめられない〉・理由〈残すときは効く状態〉）をログに全件で書く。「消す」を消し、コメントを直し、style.min.css を作り直す。撮り比べる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/decisions の分野のファイル（SRV-52〜60 の決定を書いたファイル）に、この指示の決定を `## 2026-12-15（CHAT-1215-SRV-61）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 「消す」が本当にどの状態でも効いていないか・「残す」の理由が実物に合うか・コメントが実物に合うか・受け持ちの外の変更）。前提のとおりに扱う。マージできるときは、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージし、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする。`## 報告` に、SRV-51 の「怪しい」540 件の行き先の総まとめ（系統ごとの消した・残した・確かめられない数。SRV-55〜61 の合計）と、まだ残る持ち越しがあればその一覧を書く。残りが無ければ #528 は閉じてよい（#734 は閉じない）。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
- 対象の件数が SRV-51 のログと大きく食い違う（見込み: 表A 怪しい 30・表B 怪しい 135。SRV-52〜60 で消えた・動いたもの以外のずれが ±5 を超える）
- 撮り比べで、既知のノイズ（描画の揺れを含む）のほかに画素か計算済みスタイルの違いが出た。ただし決定の「描画に効かない宣言」を消したときの、その性質だけの計算値の違いは除く（マージせずに止まる）
- 未マージの work/ ブランチが、この指示で消す同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 4つのガイド文書のどれかを変える必要が出た
- テストが落ちた。レビューで、宣言・規則の変更が要る要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確かめた表の全件、#734 から入れた分の結果、消した数・残した数・確かめられない数、撮り比べの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-SRV-61.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示文の最後の行がログの `## 指示` の末尾と一致した。同じ Chat-Ref のコミットは無い。#734・#528 は open
- 雛形の行（Chat-Ref・マージ・作業ブランチ・作業ブランチの片付け・貼る時機・共通手順）は揃っている
- work/1215-srv は SRV-60 でマージ済みで、origin/cloudflare（3fb3008562）へ早送りした（衝突なし）
- 着手中のコメント: #734 issuecomment-7737299942、#528 issuecomment-7737300224
- 未マージで style.css を変えるブランチ: work/1204-prp-nenpyo（47 行を足すだけ）・work/1215-prp（`.mj-pro-ics-prompt` などを 25 行足すだけ）。どちらも対象の規則は変えない（足したマークアップが消す規則に当たらないかは、結果の後に確かめる）

### 件数

- SRV-51 の系統ごとの数で、この回の 10 系統は表A 怪しい 30・表B 怪しい 135（見込みと同じ）
- 今の style.css（3fb3008562）で、表A 30 は全件見つかった。表B は 127 規則が見つかり、8 規則が無い
  - 無い 8 規則は houou/forecast/ の `.mj-houou-forecast tr.is-selected .mj-race-name`・`tr.is-now`・`.mj-fc-detail-title`・`.mj-fc-detail-final`・`.mj-fc-places-title`・`.mj-fc-places-list`・`.mj-fc-place`・`.mj-fc-close`。CHAT-1215-FCS-28（d74eaa2df8、予想の詳細の面をやめた直し）で消えていた（SRV-52〜60 の外）
  - 止まる条件の「±5 を超えるずれ」に字面で当たるので、平野さんに聞いた。回答: 続ける（8 規則は FCS-28 で消えたものとして書き、残りで進める）
  - 表B の 3 規則（SRV-51 の 342・3009・3059 行）は、ログの表でセレクタが「…」で切られていたため最初は見つからず、前の方の一致で見つけた。3059 行の `.mj-live-suggest .mj-log-suggest-kind` は、その後に `.mj-title-results-taikai .mj-log-suggest-kind` と同じ規則にまとめられていたので、セレクタの並びからそれだけを外して確かめる
  - 宣言の数: 表B 127 規則の宣言は SRV-51 で 359、今は 357。`.mj-houou-play-slot .mj-race-play.hide` が 3 → 1（SRV-57 の dfd66c3e5b で 2 つ消した）
- 同じセレクタの規則が 2 つあるもの（`h4`・`legend`・`.mj-pro-fav[aria-pressed="true"]`・`.mj-houou-lg-tipline`・`.mj-houou-race .mj-houou-race-retry`・`.mj-log-more`）は、宣言の数と SRV-51 の行の順で当てた
- 持ち越し（#734）: reduce の `.mj-houou-term` の `transform: none`、無条件の `.mj-houou-race .mj-race-round`・`.mj-houou-term`・`.mj-houou-race .mj-race-seg button` の `transition: none`、:root の `--bs-font-sans-serif`・`--bs-body-font-family`・`--bs-border-width`、`place-items: normal`、`display: table-cell` の 9 宣言と、文書・コメントの 3 件（design.md の `gap`、saikyo-page-design.md の重複、capture.mjs の注記）
- 確かめる宣言は計 396（表A 30・表B 357・持ち越し 9）

- 訂正: 上の 3 規則（SRV-51 の 342・3009・3059 行）は、見つけた後に試験の対象の一覧へ入れ損ねていた。分類の数を SRV-51 の系統ごとの規則の数と合わせたときに気づき、後から確かめた（下の「後から確かめた 3 規則」）。確かめた宣言は計 399（表A 30・表B 360〈127 規則〉・持ち越し 9）

### 確かめ方

- 試験: 今の木を git archive した複製をローカルで配り、Chromium で 69 ページ × 11 条件（明暗 × 390・520・800・1280、触る端末 390、動きを減らす 1280、印刷 1280）。宣言を1つずつ CSSOM で外し、当たる要素とその子孫の計算済みスタイル（style.css の全宣言の性質 188）・位置・文字の位置を外す前と比べた
- JS の状態: 読み込みの直後に加え、19 ページでページ内の押せる物（ボタン・summary・aria-expanded・aria-pressed・チェック・「もっと見る」・結果の開閉）を1つずつ押した状態、検索欄に字を入れた・候補を選んだ・0件の状態、対象のセレクタの :hover・:active・:focus-visible を起こした状態。pro/ とトップは帯のメニューの状態も
- 分け方（SRV-57・59 と同じ）: ほかの性質が変わる → 残す。その宣言の性質だけ変わる → 見た目の性質（地・字の色・太さ・角・枠・下線・透明度・回転）、折り返し・縮み方（white-space・flex-shrink・flex-wrap・min-width）、重なり順、押せる範囲は残す。それ以外の配置の性質は消す。どの状態でも何も変わらない → 消す
- どの状態でも一致しなかった規則（67）は、HTML・JS・生成スクリプト・未マージの work/ ブランチで要素の作り手を探した。作り手があれば残す（状態を書く）、無ければ消す
- 「何も変わらない」の 61 規則は、当たる要素が一度でも見えていたかを 3 条件で確かめ直した。隠れたままだった `.mj-pro-filter` の `display: flex`・`.mj-pro-values` の `display: grid` は、出したときにほかの規則が無く効くので残すに直した（[hidden] の規則は全体の `[hidden]{display:none!important}` と同じなので消す）
- title/ の大会の行（`.mj-title-results-taikai a`）は「鳳凰」「王位」を入れて出し、2 条件・16 状態で確かめた（何も変わらない → 消す）
- `.mj-houou-term-hit:focus-visible` の `outline-color` は、29 件とも .mj-houou の中で、共通の `:is(.mj-houou, .mj-houou-race) a/button:focus-visible`（詳細度 0,2,1）が勝つ（実ページで確かめた）
- 全幅化の `margin-inline: calc(50% - 50cqi)`（番組）は、並びの親が 1280・1600・2400 の幅でも <body> と同じ幅で、効かない

### 消したあとに戻したもの

- `span.mj-pro-book-cover.is-square`: generate_pro_pages.py が CD の面のジャケットの無い盤に付ける（今のデータには無い）。scripts/tests/test_pro_cds.py が高さを確かめる。最初は「作り手なし」と誤って消し、生成スクリプトを探して戻した
- `.mj-members-overlay`: scripts/lib/study.py が女流勉強会のメンバー限定の回のカードに付ける（今のデータには無い）。同じく戻した
- `.mj-houou-scrim[hidden], .mj-houou-sheet[hidden]`: 効いていない（全体の [hidden] と同じ）が、scripts/tests/test_css_override_scope.py の ALLOWED に載っていて、消すと test_allowed_still_needed が落ちた。テストを変えずに、この指示では消さない（外した。#734 へ持ち越し）

### 後から確かめた 3 規則

- 342 行 `[list]:not(...)::-webkit-calendar-picker-indicator`: list 属性の入力欄はどのページ・JS・生成スクリプトにも無い → 消す（aa146da875）
- 3009 行 `.mj-title-video:hover .mj-title-video-tag, ...:focus-visible ...`: title/gpmax/12.html で 2 条件、指を置いた状態で帯の字の下線が変わる → 残す
- 3059 行 `.mj-live-suggest .mj-log-suggest-kind`（`.mj-title-results-taikai .mj-log-suggest-kind` と同じ規則。そのセレクタだけを外した）: live/ で「田」を入れた候補で幅と位置が変わる → 残す

### 未マージのブランチ

- 消す規則の要素を足すブランチを、差分の足した行で探した。work/1204-prp-nenpyo・work/1215-prp・work/1215-qiz-build・work/1215-anl が visually-hidden・.mj-houou-sheet・.is-initial・.mj-lead を足すが、中に要素を持つ visually-hidden は無く、ほかは消した規則のセレクタに当たらない（.is-initial は .mj-saikyo-n-avatar、caption は Python の引数名）。同じ規則を変えるブランチは無い

### 結果（全件）

行は消す前の style.css（3fb3008562）の行。399 件: 消す 121・残す 274・確かめられない 3・外した 1

#### 共通の土台（Bootstrap から移した）（44 件: 消す 44・残す 0・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 23 | `:root` | `--bs-link-color-rgb: 13,110,253` | 消す | 436 行の :root が無条件に上書きする |
| 24 | `:root` | `--bs-link-hover-color-rgb: 10,88,202` | 消す | 436 行の :root が無条件に上書きする |
| 100 | `h4` | `font-size: calc(1.275rem + .3vw)` | 消す | 55 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 105 | `@media (min-width: 1200px) h4` | `font-size: 1.5rem` | 消す | 55 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 110 | `h5` | `font-size: 1.25rem` | 消す | h5 はどのページ・JS にも無い |
| 114 | `h6` | `font-size: 1rem` | 消す | h6 はどのページ・JS にも無い |
| 123 | `address` | `margin-bottom: 1rem` | 消す | address はどのページ・JS にも無い |
| 124 | `address` | `font-style: normal` | 消す | address はどのページ・JS にも無い |
| 125 | `address` | `line-height: inherit` | 消す | address はどのページ・JS にも無い |
| 144 | `ol ol, ol ul, ul ol, ul ul` | `margin-bottom: 0` | 消す | 1040 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 166 | `mark` | `padding: .1875em` | 消す | mark はどのページ・JS にも無い |
| 167 | `mark` | `color: var(--bs-highlight-color)` | 消す | mark はどのページ・JS にも無い |
| 168 | `mark` | `background-color: var(--bs-highlight-bg)` | 消す | mark はどのページ・JS にも無い |
| 173 | `sub, sup` | `position: relative` | 消す | sub・sup はどのページ・JS にも無い |
| 174 | `sub, sup` | `font-size: .75em` | 消す | sub・sup はどのページ・JS にも無い |
| 175 | `sub, sup` | `line-height: 0` | 消す | sub・sup はどのページ・JS にも無い |
| 176 | `sub, sup` | `vertical-align: baseline` | 消す | sub・sup はどのページ・JS にも無い |
| 180 | `sub` | `bottom: -.25em` | 消す | sub はどのページ・JS にも無い |
| 194 | `a:not([href]):not([class]), a:not([href]):not([class]):hover` | `color: inherit` | 消す | href も class も無い a はどのページにも無く、JS が作る a はどれもクラスか href を持つ |
| 195 | `a:not([href]):not([class]), a:not([href]):not([class]):hover` | `text-decoration: none` | 消す | href も class も無い a はどのページにも無く、JS が作る a はどれもクラスか href を持つ |
| 202 | `code, kbd, pre, samp` | `font-family: var(--bs-font-monospace)` | 消す | code・kbd・pre・samp はどのページ・JS にも無い |
| 203 | `code, kbd, pre, samp` | `font-size: 1em` | 消す | code・kbd・pre・samp はどのページ・JS にも無い |
| 207 | `code` | `font-size: .875em` | 消す | code はどのページ・JS にも無い |
| 208 | `code` | `color: var(--bs-code-color)` | 消す | code はどのページ・JS にも無い |
| 209 | `code` | `word-wrap: break-word` | 消す | code はどのページ・JS にも無い |
| 213 | `a>code` | `color: inherit` | 消す | code はどのページ・JS にも無い |
| 217 | `figure` | `margin: 0 0 1rem` | 消す | 820 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 230 | `caption` | `padding-top: .5rem` | 消す | 1424 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 231 | `caption` | `padding-bottom: .5rem` | 消す | 1424 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 248 | `label` | `display: inline-block` | 消す | label はどのページ・JS にも無い |
| 276 | `[role=button]` | `cursor: pointer` | 消す | role=button はどのページ・JS にも無い |
| 280 | `select` | `word-wrap: normal` | 消す | select はどのページ・JS にも無い |
| 284 | `select:disabled` | `opacity: 1` | 消す | select はどのページ・JS にも無い |
| 288 | `[list]:not([type=date]):not([type=datetime-local]):not([type=month]):not([type=week]):no…` | `display: none!important` | 消す | list 属性の入力欄はどのページ・JS・生成スクリプトにも無い（最初の試験の対象から漏れ、後で静的に確かめた） |
| 311 | `legend` | `float: left` | 消す | legend はどのページ・JS にも無い |
| 312 | `legend` | `width: 100%` | 消す | legend はどのページ・JS にも無い |
| 313 | `legend` | `padding: 0` | 消す | legend はどのページ・JS にも無い |
| 314 | `legend` | `margin-bottom: .5rem` | 消す | legend はどのページ・JS にも無い |
| 315 | `legend` | `line-height: inherit` | 消す | legend はどのページ・JS にも無い |
| 316 | `legend` | `font-size: calc(1.275rem + .3vw)` | 消す | legend はどのページ・JS にも無い |
| 321 | `@media (min-width: 1200px) legend` | `font-size: 1.5rem` | 消す | legend はどのページ・JS にも無い |
| 326 | `legend+*` | `clear: left` | 消す | legend はどのページ・JS にも無い |
| 376 | `iframe` | `border: 0` | 消す | iframe は r/ の world.js が作るものだけで、world.css の .ryoei-viewer iframe{border:0} が同じ値を当てる |
| 403 | `.visually-hidden *, .visually-hidden-focusable:not(:focus):not(:focus-within) *` | `overflow: hidden` | 消す | visually-hidden の要素はどれも文字だけで、中に要素を持たない（HTML・JS とも） |

#### 共通（13 件: 消す 12・残す 1・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 476 | `img.links` | `width: 16px` | 消す | img.links はどのページ・JS にも無い |
| 477 | `img.links` | `height: 16px` | 消す | img.links はどのページ・JS にも無い |
| 478 | `img.links` | `vertical-align: middle` | 消す | img.links はどのページ・JS にも無い |
| 482 | `img.thumbnails` | `width: 120px` | 消す | img.thumbnails はどのページ・JS にも無い |
| 483 | `img.thumbnails` | `height: 120px` | 消す | img.thumbnails はどのページ・JS にも無い |
| 484 | `img.thumbnails` | `object-fit: cover` | 消す | img.thumbnails はどのページ・JS にも無い |
| 488 | `img.avatar` | `width: 80px` | 消す | class="avatar" の img はどのページ・JS にも無い |
| 489 | `img.avatar` | `height: 80px` | 消す | class="avatar" の img はどのページ・JS にも無い |
| 490 | `img.avatar` | `object-fit: cover` | 消す | class="avatar" の img はどのページ・JS にも無い |
| 494 | `img.twitter` | `fill: #00acee` | 消す | img.twitter はどのページ・JS にも無い |
| 552 | `.mj-filter-input` | `width: 100px` | 消す | 1144 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 553 | `.mj-filter-input` | `max-width: 100%` | 消す | 11 条件で自分の値だけが変わり、位置・大きさは変わらない（使う 4 ページとも .mj-filterbar の中で幅は flex が決める） |
| 554 | `.mj-filter-input` | `min-height: 44px` | 残す | dark-1280 mtsuku/（load-early） で input.mj-filter-input の height・min-height・rect が変わる |

#### 旧サイト（表のページ）（1 件: 消す 0・残す 1・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 650 | `.visually-hidden-focusable:focus` | `position: relative` | 残す | dark-1280 saikyo/vs/（vs-tab） で a.visually-hidden-focusable の bottom・left・position が変わる |

#### 番組（帰り道ほか）（77 件: 消す 6・残す 69・確かめられない 2）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 876 | `body:has(.mj-video-page) .mj-filter-input` | `background-color: var(--mj-v-bg)` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（background-color）が変わる |
| 877 | `body:has(.mj-video-page) .mj-filter-input` | `color: var(--mj-v-fg)` | 残す | dark-1280 mtsuku/（load-early） で input.mj-filter-input の color・outline-color・text-decoration-color が変わる |
| 878 | `body:has(.mj-video-page) .mj-filter-input` | `border-color: var(--mj-v-border)` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（border-bottom-color・border-left-color）が変わる |
| 900 | `body:has(.mj-video-list) .mj-lead` | `max-width: none` | 消す | 1144 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 901 | `body:has(.mj-video-list) .mj-lead` | `margin-inline: calc(50% - 50cqi)` | 消す | 1144 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 902 | `body:has(.mj-video-list) .mj-lead` | `padding: 12px clamp(12px, 3vw, 48px) 18px` | 残す | dark-1280 mtsuku/（load-early） で p.mj-lead の padding-inline-end・padding-inline-start・padding-left が変わる |
| 1016 | `.mj-video-hero-badge` | `display: inline-block` | 残す | dark-1280 mtsuku/（load-early） で span.mj-video-hero-badge の display・height・rect が変わる |
| 1017 | `.mj-video-hero-badge` | `margin-right: 4px` | 残す | dark-1280 mtsuku/（load-early） で span.mj-video-hero-badge の margin-inline-end・margin-right が変わる |
| 1018 | `.mj-video-hero-badge` | `background-color: #ffffff` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（background-color）が変わる |
| 1019 | `.mj-video-hero-badge` | `color: #1a1a1a` | 残す | dark-1280 mtsuku/（load-early） で span.mj-video-hero-badge の border-bottom-color・border-left-color・border-right-color が変わる |
| 1020 | `.mj-video-hero-badge` | `font-size: 0.75rem` | 残す | dark-1280 mtsuku/（load-early） で span.mj-video-hero-badge の font-size・height・line-height が変わる |
| 1021 | `.mj-video-hero-badge` | `font-weight: 700` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（font-weight）が変わる |
| 1022 | `.mj-video-hero-badge` | `padding: 2px 8px` | 残す | dark-1280 mtsuku/（load-early） で span.mj-video-hero-badge の height・padding-block-end・padding-block-start が変わる |
| 1023 | `.mj-video-hero-badge` | `border-radius: 999px` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 1138 | `.mj-video-card[hidden]` | `display: none` | 消す | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる |
| 1226 | `body:has(.mj-video-list) .mj-video-hero` | `isolation: isolate` | 残す | ほかの要素と重なるとき（重なり順。dark-1280 mtsuku/（load-early）） |
| 1227 | `body:has(.mj-video-list) .mj-video-hero` | `z-index: 0` | 残す | ほかの要素と重なるとき（重なり順。dark-1280 mtsuku/（load-early）） |
| 1255 | `html:has(.mj-video-list)` | `scroll-padding-top: calc(var(--mj-nav-h, 48px) + var(--mj-filter-h, …` | 残す | ページ内へ移ったとき・フォーカスで送られたときの止まる位置（固定の絞り込み欄の下） |
| 1271 | `body:has(.mj-video-list) .mj-filterbar` | `position: sticky` | 残す | dark-1280 mtsuku/（kbd-tab20） で div.mj-filterbar の position・rect が変わる |
| 1272 | `body:has(.mj-video-list) .mj-filterbar` | `top: var(--mj-nav-h, 48px)` | 残す | dark-1280 mtsuku/（kbd-tab20） で div.mj-filterbar の rect・top が変わる |
| 1273 | `body:has(.mj-video-list) .mj-filterbar` | `z-index: 1019` | 残す | ほかの要素と重なるとき（重なり順。dark-1280 mtsuku/（load-early）） |
| 1274 | `body:has(.mj-video-list) .mj-filterbar` | `display: flex` | 残す | dark-1280 mtsuku/（load-early） で div.mj-filterbar の display・min-height が変わる |
| 1275 | `body:has(.mj-video-list) .mj-filterbar` | `flex-wrap: wrap` | 残す | dark-390 mtsuku/（type-0-ゞゞゞ） で div.mj-filterbar の flex-wrap・height・rect が変わる |
| 1276 | `body:has(.mj-video-list) .mj-filterbar` | `align-items: center` | 残す | dark-1280 mtsuku/（type-0-ゞゞゞ） で div.mj-filterbar の align-items・height・rect が変わる |
| 1277 | `body:has(.mj-video-list) .mj-filterbar` | `gap: 10px` | 残す | dark-1280 mtsuku/（type-0-ゞゞゞ） で div.mj-filterbar の column-gap・rect・row-gap が変わる |
| 1278 | `body:has(.mj-video-list) .mj-filterbar` | `padding: 8px clamp(16px, 5vw, 48px)` | 残す | dark-1280 mtsuku/（load-early） で div.mj-filterbar の height・padding-block-end・padding-block-start が変わる |
| 1279 | `body:has(.mj-video-list) .mj-filterbar` | `background: rgba(20, 20, 24, .6)` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（background-color）が変わる |
| 1280 | `body:has(.mj-video-list) .mj-filterbar` | `backdrop-filter: blur(10px)` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（backdrop-filter）が変わる |
| 1281 | `body:has(.mj-video-list) .mj-filterbar` | `border-bottom: 1px solid rgba(255, 255, 255, .14)` | 残す | dark-1280 mtsuku/（load-early） で div.mj-filterbar の border-bottom-color・border-bottom-style・border-bottom-width が変わる |
| 1286 | `.mj-video-filter-search` | `position: relative` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-filter-search の bottom・left・position が変わる |
| 1287 | `.mj-video-filter-search` | `display: flex` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-filter-search の display・height・min-height が変わる |
| 1288 | `.mj-video-filter-search` | `flex: 1 1 240px` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-filter-search の flex-basis・flex-grow・rect が変わる |
| 1289 | `.mj-video-filter-search` | `align-items: center` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-filter-search の align-items・height・rect が変わる |
| 1290 | `.mj-video-filter-search` | `gap: 10px` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-filter-search の column-gap・rect・row-gap が変わる |
| 1291 | `.mj-video-filter-search` | `min-width: 0` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 mtsuku/（load-early） で min-width が変わる） |
| 1296 | `.mj-video-filter-search .mj-houou-clear` | `position: absolute` | 残す | dark-1280 mtsuku/（type-0-田） で button.mj-houou-clear の bottom・left・min-height が変わる |
| 1297 | `.mj-video-filter-search .mj-houou-clear` | `top: 50%` | 残す | dark-1280 mtsuku/（type-0-田） で button.mj-houou-clear の bottom・rect・top が変わる |
| 1298 | `.mj-video-filter-search .mj-houou-clear` | `right: 0` | 残す | dark-1280 mtsuku/（type-0-田） で button.mj-houou-clear の left・rect・right が変わる |
| 1299 | `.mj-video-filter-search .mj-houou-clear` | `transform: translateY(-50%)` | 残す | dark-1280 mtsuku/（type-0-田） で button.mj-houou-clear の rect・transform が変わる |
| 1303 | `.mj-video-filter-search .mj-filter-input:not(:placeholder-shown)` | `padding-right: 44px` | 残す | dark-1280 mtsuku/（type-0-田） で input.mj-filter-input の padding-inline-end・padding-right が変わる |
| 1307 | `.mj-filterbar-icon` | `flex: 0 0 auto` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 mtsuku/（load-early） で flex-shrink が変わる） |
| 1308 | `.mj-filterbar-icon` | `display: flex` | 残す | dark-1280 mtsuku/（load-early） で span.mj-filterbar-icon の display・height・min-height が変わる |
| 1309 | `.mj-filterbar-icon` | `color: var(--mj-v-fg)` | 消す | 1144 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 1310 | `.mj-filterbar-icon` | `opacity: .8` | 残す | dark-1280 mtsuku/（load-early） で見た目の値（opacity）が変わる |
| 1314 | `.mj-filterbar .mj-filter-input` | `flex: 1 1 240px` | 残す | dark-1280 mtsuku/（load-early） で input.mj-filter-input の flex-basis・flex-grow・rect が変わる |
| 1315 | `.mj-filterbar .mj-filter-input` | `min-width: 0` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 mtsuku/（load-early） で min-width が変わる） |
| 1316 | `.mj-filterbar .mj-filter-input` | `width: auto` | 消す | 1144 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 1317 | `.mj-filterbar .mj-filter-input` | `font-size: 16px` | 確かめられない | iOS で入力欄に触れたときの拡大を止める 16px（端末でしか確かめられない） |
| 1322 | `.mj-filterbar .mj-filter-input::placeholder` | `color: var(--mj-v-fg-muted)` | 残す | dark-1280 mtsuku/（load-early） で input.mj-filter-input::placeholder の border-bottom-color・border-left-color・border-right-color が変わる |
| 1323 | `.mj-filterbar .mj-filter-input::placeholder` | `opacity: 1` | 確かめられない | Firefox の placeholder の既定の淡さを打ち消す（Chromium では確かめられない） |
| 1327 | `.mj-filterbar-count` | `flex: 0 0 auto` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 mtsuku/（load-early） で flex-shrink が変わる） |
| 1328 | `.mj-filterbar-count` | `margin: 0` | 残す | dark-1280 mtsuku/（type-0-ゞゞゞ） で p.mj-filterbar-count の margin-bottom・rect が変わる |
| 1329 | `.mj-filterbar-count` | `font-size: 0.8rem` | 残す | dark-1280 mtsuku/（load-early） で p.mj-filterbar-count の font-size・line-height が変わる |
| 1330 | `.mj-filterbar-count` | `color: var(--mj-v-fg-muted)` | 残す | dark-1280 mtsuku/（load-early） で p.mj-filterbar-count の border-bottom-color・border-left-color・border-right-color が変わる |
| 1331 | `.mj-filterbar-count` | `white-space: nowrap` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 mtsuku/（load-early） で text-wrap-mode が変わる） |
| 1336 | `body:has(.mj-video-list) .mj-filterbar-count:empty` | `display: none` | 残す | dark-1280 mtsuku/（load-early） で p.mj-filterbar-count の display・height・min-height が変わる |
| 1349 | `body:has(.mj-video-list)` | `container-type: inline-size` | 残す | dark-1280 mtsuku/（load-early） で body の container-type・height・rect が変わる |
| 1353 | `body:has(.mj-video-list) .mj-fullbleed` | `max-width: none` | 残す | dark-1280 mtsuku/（load-early） で section.mj-video-episodes.mj-fullbleed の height・max-width・rect が変わる |
| 1354 | `body:has(.mj-video-list) .mj-fullbleed` | `margin-inline: calc(50% - 50cqi)` | 消す | 1144 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 1355 | `body:has(.mj-video-list) .mj-fullbleed` | `padding-inline: clamp(12px, 3vw, 48px)` | 残す | dark-1280 mtsuku/（load-early） で section.mj-video-episodes.mj-fullbleed の height・padding-inline-end・padding-inline-start が変わる |
| 1361 | `body:has(.mj-video-list) .mj-video-episodes-summary` | `display: flex` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-episodes-summary の display・height・min-height が変わる |
| 1362 | `body:has(.mj-video-list) .mj-video-episodes-summary` | `flex-wrap: wrap` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 mtsuku/（load-early） で flex-wrap が変わる） |
| 1363 | `body:has(.mj-video-list) .mj-video-episodes-summary` | `align-items: baseline` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-episodes-summary の align-items・height・rect が変わる |
| 1364 | `body:has(.mj-video-list) .mj-video-episodes-summary` | `column-gap: 12px` | 残す | dark-1280 mtsuku/（load-early） で div.mj-video-episodes-summary の column-gap・rect が変わる |
| 1365 | `body:has(.mj-video-list) .mj-video-episodes-summary` | `margin-bottom: 12px` | 残す | dark-1280 mtsuku/（kbd-tab20） で div.mj-video-episodes-summary の margin-bottom・rect が変わる |
| 1369 | `.mj-video-episodes-total` | `margin: 0` | 残す | dark-1280 mtsuku/（kbd-tab20） で p.mj-video-episodes-total の margin-bottom・rect が変わる |
| 1370 | `.mj-video-episodes-total` | `font-size: 0.8rem` | 残す | dark-1280 mtsuku/（load-early） で p.mj-video-episodes-total の font-size・height・line-height が変わる |
| 1371 | `.mj-video-episodes-total` | `color: var(--mj-v-fg-muted)` | 残す | dark-1280 mtsuku/（load-early） で p.mj-video-episodes-total の border-bottom-color・border-left-color・border-right-color が変わる |
| 1392 | `.mj-study-en, .mj-exam-en` | `margin-left: 0.5em` | 残す | dark-1280 study/（load-early） で span.mj-study-en の margin-inline-start・margin-left・rect が変わる |
| 1393 | `.mj-study-en, .mj-exam-en` | `font-weight: 400` | 残す | dark-1280 study/（load-early） で span.mj-study-en の font-weight・rect が変わる |
| 1397 | `body:has(.mj-video-list) .mj-video-grid` | `display: grid` | 残す | dark-1280 mtsuku/（load-early） で ul.mj-video-grid の display・grid-template-columns・height が変わる |
| 1398 | `body:has(.mj-video-list) .mj-video-grid` | `grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))` | 残す | dark-1280 mtsuku/（load-early） で ul.mj-video-grid の grid-template-columns・height・rect が変わる |
| 1399 | `body:has(.mj-video-list) .mj-video-grid` | `gap: 20px` | 残す | dark-1280 mtsuku/（load-early） で ul.mj-video-grid の column-gap・grid-template-columns・height が変わる |
| 1400 | `body:has(.mj-video-list) .mj-video-grid` | `list-style: none` | 残す | dark-1280 mtsuku/（load-early） で ul.mj-video-grid の list-style-type が変わる |
| 1401 | `body:has(.mj-video-list) .mj-video-grid` | `margin: 0` | 残す | dark-1280 mtsuku/（search-empty） で ul.mj-video-grid の margin-bottom・rect が変わる |
| 1402 | `body:has(.mj-video-list) .mj-video-grid` | `padding: 4px 0 16px` | 残す | dark-1280 mtsuku/（load-early） で ul.mj-video-grid の grid-template-columns・height・padding-block-end が変わる |
| 1406 | `.mj-video-grid > .mj-video-card` | `width: auto` | 残す | dark-1280 mtsuku/（load-early） で li.mj-video-card の height・rect・transform-origin が変わる |

#### タイトル戦 title/（59 件: 消す 11・残す 48・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 2613 | `.mj-title-holders[hidden]` | `display: none` | 消す | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる |
| 2634 | `.mj-title-holder-card` | `color: #fff` | 消す | 440 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 2761 | `.mj-title-results-taikai a` | `display: inline-flex` | 消す | title/ で大会名（鳳凰・王位）を入れて大会の行を出し、2 条件・16 状態で外しても何も変わらない（.mj-houou-suggest-link の値が勝つ） |
| 2762 | `.mj-title-results-taikai a` | `align-items: center` | 消す | title/ で大会名（鳳凰・王位）を入れて大会の行を出し、2 条件・16 状態で外しても何も変わらない（.mj-houou-suggest-link の値が勝つ） |
| 2763 | `.mj-title-results-taikai a` | `min-height: 44px` | 消す | title/ で大会名（鳳凰・王位）を入れて大会の行を出し、2 条件・16 状態で外しても何も変わらない（.mj-houou-suggest-link の値が勝つ） |
| 2764 | `.mj-title-results-taikai a` | `font-weight: 700` | 消す | title/ で大会名（鳳凰・王位）を入れて大会の行を出し、2 条件・16 状態で外しても何も変わらない（.mj-houou-suggest-link の値が勝つ） |
| 2770 | `.mj-title-result-toggle` | `width: 100%` | 残す | dark-1280 title/（type-0-田） で button.mj-saikyo-n-row.mj-title-result-t の rect・transform-origin・width が変わる |
| 2771 | `.mj-title-result-toggle` | `padding: 8px 16px` | 残す | dark-1280 title/（type-0-田） で button.mj-saikyo-n-row.mj-title-result-t の padding-block-end・padding-block-start・padding-bottom が変わる |
| 2772 | `.mj-title-result-toggle` | `border: 0` | 残す | dark-1280 title/（type-0-田） で button.mj-saikyo-n-row.mj-title-result-t の border-bottom-color・border-bottom-style・border-bottom-width が変わる |
| 2773 | `.mj-title-result-toggle` | `background: none` | 残す | dark-1280 title/（type-0-田） で見た目の値（background-color）が変わる |
| 2774 | `.mj-title-result-toggle` | `color: var(--mj-n-text)` | 残す | dark-1280 title/（type-0-田） で button.mj-saikyo-n-row.mj-title-result-t の border-bottom-color・border-left-color・border-right-color が変わる |
| 2775 | `.mj-title-result-toggle` | `font: inherit` | 残す | dark-1280 title/（type-0-田） で button.mj-saikyo-n-row.mj-title-result-t の font-feature-settings・font-variant-numeric が変わる |
| 2776 | `.mj-title-result-toggle` | `text-align: left` | 残す | dark-1280 title/（type-0-田） で button.mj-saikyo-n-row.mj-title-result-t の rect・text-align が変わる |
| 2780 | `.mj-title-result-toggle:active` | `background: var(--mj-n-pressed)` | 残す | dark-1280 title/（type-0-act-_mj_title_result_toggle） で見た目の値（background-color）が変わる |
| 2784 | `.mj-title-result-toggle:focus-visible` | `outline: 2px solid var(--mj-n-navy)` | 残す | dark-1280 title/（type-0-田-down） で見た目の値（outline-color・outline-style）が変わる |
| 2785 | `.mj-title-result-toggle:focus-visible` | `outline-offset: -2px` | 残す | dark-1280 title/（type-0-田-down） で見た目の値（outline-offset）が変わる |
| 2790 | `.mj-title-result-toggle[aria-expanded="true"] .mj-saikyo-n-toggle` | `transform: rotate(180deg)` | 残す | dark-1280 title/（type-0-田-enter） で見た目の値（transform）が変わる |
| 2794 | `.mj-title-result-periods` | `display: grid` | 残す | dark-1280 title/（type-0-田-enter） で ol.mj-title-result-periods の display・grid-template-columns・height が変わる |
| 2795 | `.mj-title-result-periods` | `gap: 8px` | 残す | dark-1280 title/（type-0-田-enter） で ol.mj-title-result-periods の column-gap・height・rect が変わる |
| 2796 | `.mj-title-result-periods` | `padding: 0 16px 12px` | 残す | dark-1280 title/（type-0-田） で ol.mj-title-result-periods の padding-block-end・padding-bottom・padding-inline-end が変わる |
| 2801 | `.mj-title-result-period` | `display: flex` | 残す | dark-1280 title/（type-0-田） で a.mj-title-result-period の display が変わる |
| 2802 | `.mj-title-result-period` | `flex-wrap: wrap` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 title/（type-0-田） で flex-wrap が変わる） |
| 2803 | `.mj-title-result-period` | `align-items: center` | 残す | dark-1280 title/（type-0-田-enter） で a.mj-title-result-period の align-items・height・rect が変わる |
| 2804 | `.mj-title-result-period` | `gap: 4px 8px` | 残す | dark-1280 title/（type-0-田-enter） で a.mj-title-result-period の column-gap・rect・row-gap が変わる |
| 2805 | `.mj-title-result-period` | `min-height: 44px` | 残す | dark-1280 title/（type-0-田-enter） で a.mj-title-result-period の height・min-height・rect が変わる |
| 2806 | `.mj-title-result-period` | `padding: 8px 12px` | 残す | dark-1280 title/（type-0-田） で a.mj-title-result-period の padding-block-end・padding-block-start・padding-bottom が変わる |
| 2807 | `.mj-title-result-period` | `border-radius: 12px` | 残す | dark-1280 title/（type-0-田） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 2808 | `.mj-title-result-period` | `background-color: var(--mj-n-page)` | 残す | dark-1280 title/（type-0-田） で見た目の値（background-color）が変わる |
| 2809 | `.mj-title-result-period` | `color: var(--mj-n-text)` | 消す | 220 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 2810 | `.mj-title-result-period` | `text-decoration: none` | 残す | dark-1280 title/（type-0-田） で見た目の値（text-decoration-line・text-decoration-thickness）が変わる |
| 2814 | `body.mj-title-n-page main a.mj-title-result-period` | `color: var(--mj-n-text)` | 残す | dark-1280 title/（type-0-田） で a.mj-title-result-period の border-bottom-color・border-left-color・border-right-color が変わる |
| 2818 | `body.mj-title-n-page main a.mj-title-result-period:active` | `background-color: var(--mj-n-pressed)` | 残す | dark-1280 title/（enter-0-act-body_mj_title_n_page_main_a_mj_title_res） で見た目の値（background-color）が変わる |
| 2822 | `.mj-title-result-period:focus-visible` | `outline: 2px solid var(--mj-n-navy)` | 残す | dark-1280 title/?q=%E5%A4%9A%E4%BA%95（kbd-tab8） で見た目の値（outline-color・outline-style）が変わる |
| 2823 | `.mj-title-result-period:focus-visible` | `outline-offset: 2px` | 残す | dark-1280 title/?q=%E5%A4%9A%E4%BA%95（kbd-tab8） で見た目の値（outline-offset）が変わる |
| 2827 | `.mj-title-result-year` | `font-variant-numeric: tabular-nums` | 消す | 220 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 2828 | `.mj-title-result-year` | `font-weight: 700` | 残す | dark-1280 title/（type-0-田） で見た目の値（font-weight）が変わる |
| 2833 | `.mj-title-result-year:empty, .mj-title-result-badge:empty` | `display: none` | 残す | 順位か年が空の期（title.js の rankLabel が空を返す分岐がある。今のデータには無い） |
| 2837 | `.mj-title-result-badge` | `padding: 0 6px` | 残す | dark-1280 title/（type-0-田） で span.mj-title-result-badge の padding-inline-end・padding-inline-start・padding-left が変わる |
| 2838 | `.mj-title-result-badge` | `border-radius: 4px` | 残す | dark-1280 title/（type-0-田） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 2839 | `.mj-title-result-badge` | `background-color: var(--mj-n-line)` | 残す | dark-1280 title/（type-0-田） で見た目の値（background-color）が変わる |
| 2840 | `.mj-title-result-badge` | `color: var(--mj-n-muted)` | 残す | dark-1280 title/（type-0-田） で span.mj-title-result-badge の border-bottom-color・border-left-color・border-right-color が変わる |
| 2841 | `.mj-title-result-badge` | `font-size: 0.85rem` | 残す | dark-1280 title/（type-0-田） で span.mj-title-result-badge の font-size・line-height が変わる |
| 2842 | `.mj-title-result-badge` | `font-weight: 700` | 残す | dark-1280 title/（type-0-田） で見た目の値（font-weight）が変わる |
| 2847 | `.mj-title-result-badge.is-winner` | `background-color: #fff3cd` | 残す | dark-1280 title/（type-0-田） で見た目の値（background-color）が変わる |
| 2848 | `.mj-title-result-badge.is-winner` | `color: #8a5a00` | 残す | dark-1280 title/（type-0-田） で span.mj-title-result-badge.is-winner の border-bottom-color・border-left-color・border-right-color が変わる |
| 2852 | `.mj-title-result-title` | `flex: 1 1 200px` | 残す | dark-1280 title/（type-0-田-enter） で span.mj-title-result-title の flex-basis・flex-grow・rect が変わる |
| 2853 | `.mj-title-result-title` | `color: var(--mj-n-muted)` | 残す | dark-1280 title/（type-0-田） で span.mj-title-result-title の border-bottom-color・border-left-color・border-right-color が変わる |
| 2868 | `.mj-title-video` | `color: inherit` | 消す | 176 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 2890 | `.mj-title-video-tag` | `position: absolute` | 残す | dark-1280 title/gpmax/12.html（load-early） で span.mj-title-video-tag の bottom・display・height が変わる |
| 2891 | `.mj-title-video-tag` | `top: 0` | 残す | dark-1280 title/gpmax/12.html（load-early） で span.mj-title-video-tag の bottom・rect・top が変わる |
| 2892 | `.mj-title-video-tag` | `left: 0` | 消す | 176 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 2893 | `.mj-title-video-tag` | `padding: 2px 10px` | 残す | dark-1280 title/gpmax/12.html（load-early） で span.mj-title-video-tag の bottom・height・padding-block-end が変わる |
| 2894 | `.mj-title-video-tag` | `border-radius: 0 0 8px 0` | 残す | dark-1280 title/gpmax/12.html（load-early） で見た目の値（border-bottom-right-radius）が変わる |
| 2895 | `.mj-title-video-tag` | `background-color: var(--mj-title-band-bg)` | 残す | dark-1280 title/gpmax/12.html（load-early） で見た目の値（background-color）が変わる |
| 2896 | `.mj-title-video-tag` | `color: var(--mj-title-band-fg)` | 残す | dark-1280 title/gpmax/12.html（load-early） で span.mj-title-video-tag の border-bottom-color・border-left-color・border-right-color が変わる |
| 2897 | `.mj-title-video-tag` | `font-size: 0.875rem` | 残す | dark-1280 title/gpmax/12.html（load-early） で span.mj-title-video-tag の bottom・font-size・height が変わる |
| 2898 | `.mj-title-video-tag` | `font-weight: 700` | 残す | dark-1280 title/gpmax/12.html（load-early） で見た目の値（font-weight）が変わる |
| 2899 | `.mj-title-video-tag` | `line-height: 1.5` | 消す | 176 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 2904 | `.mj-title-video:hover .mj-title-video-tag, .mj-title-video:focus-visible .mj-title-video…` | `text-decoration: underline` | 残す | title/gpmax/12.html で動画のカードに指を置く・キーボードでフォーカスしたとき、帯の字に下線（最初の試験の対象から漏れ、後で 2 条件で確かめた） |

#### 放送対局 live/（5 件: 消す 0・残す 5・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 2955 | `.mj-live-suggest .mj-log-suggest-kind（.mj-title-results-taikai .mj-log-suggest-kind と同じ規則）` | `width: 5.5em` | 残す | live/ で「田」を入れた候補の行で、種類の名前の幅と行の位置が変わる（最初の試験の対象から漏れ、後で 2 条件で確かめた） |
| 3055 | `.mj-members-overlay` | `position: absolute` | 残す | 女流勉強会のメンバー限定の回のカード（scripts/lib/study.py が .mj-members-overlay を付ける。今のデータには無い） |
| 3056 | `.mj-members-overlay` | `top: 6px` | 残す | 女流勉強会のメンバー限定の回のカード（scripts/lib/study.py が .mj-members-overlay を付ける。今のデータには無い） |
| 3057 | `.mj-members-overlay` | `left: 6px` | 残す | 女流勉強会のメンバー限定の回のカード（scripts/lib/study.py が .mj-members-overlay を付ける。今のデータには無い） |
| 3058 | `.mj-members-overlay` | `margin-left: 0` | 残す | 女流勉強会のメンバー限定の回のカード（scripts/lib/study.py が .mj-members-overlay を付ける。今のデータには無い） |

#### pro/（78 件: 消す 12・残す 65・確かめられない 1）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 4444 | `.mj-pro-post` | `color: var(--mj-n-text)` | 残す | dark-1280 pro/aki.nikaido.15/（load-early） で p.mj-pro-sub.mj-pro-post の border-bottom-color・border-left-color・border-right-color が変わる |
| 4504 | `.mj-pro-fav[aria-pressed="true"]` | `color: var(--mj-n-accent)` | 残す | light-1280 pro/ayumu.shikata.39/（click-1） で button.mj-pro-fav の border-bottom-color・border-left-color・border-right-color が変わる |
| 4509 | `@media (prefers-color-scheme: dark) .mj-pro-fav[aria-pressed="true"]` | `color: #ffffff` | 残す | dark-1280 pro/ayumu.shikata.39/（click-1） で button.mj-pro-fav の border-bottom-color・border-left-color・border-right-color が変わる |
| 4548 | `.mj-pro-recent-item` | `display: flex` | 残す | dark-1280 pro/（load-early） で li.mj-pro-recent-item の display・height・min-width が変わる |
| 4549 | `.mj-pro-recent-item` | `flex: 0 0 auto` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 pro/（load-early） で flex-shrink が変わる） |
| 4550 | `.mj-pro-recent-item` | `align-items: center` | 残す | 文字だけを拡大したとき（行の中の縦の位置。SRV-59 と同じ扱い） |
| 4551 | `.mj-pro-recent-item` | `border-radius: 22px` | 残す | dark-1280 pro/（load-early） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 4552 | `.mj-pro-recent-item` | `background: var(--mj-n-chip)` | 残す | dark-1280 pro/（load-early） で見た目の値（background-color）が変わる |
| 4556 | `.mj-pro-recent-link` | `display: flex` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の display・min-height・min-width が変わる |
| 4557 | `.mj-pro-recent-link` | `align-items: center` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の align-items・rect が変わる |
| 4558 | `.mj-pro-recent-link` | `gap: 6px` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の column-gap・rect・row-gap が変わる |
| 4559 | `.mj-pro-recent-link` | `min-height: 44px` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の height・min-height・rect が変わる |
| 4560 | `.mj-pro-recent-link` | `padding: 0 0 0 8px` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の padding-inline-start・padding-left・rect が変わる |
| 4561 | `.mj-pro-recent-link` | `color: var(--mj-n-text)` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の border-bottom-color・border-left-color・border-right-color が変わる |
| 4562 | `.mj-pro-recent-link` | `font-size: 0.8125rem` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の font-size・line-height・rect が変わる |
| 4563 | `.mj-pro-recent-link` | `text-decoration: none` | 残す | dark-1280 pro/（load-early） で見た目の値（text-decoration-line・text-decoration-thickness）が変わる |
| 4564 | `.mj-pro-recent-link` | `white-space: nowrap` | 残す | dark-1280 pro/（load-early） で a.mj-pro-recent-link の text-wrap-mode が変わる |
| 4568 | `.mj-pro-recent-link .mj-houou-suggest-photo` | `flex: 0 0 28px` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 pro/（load-early） で flex-basis が変わる） |
| 4569 | `.mj-pro-recent-link .mj-houou-suggest-photo` | `width: 28px` | 消す | 531 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 4570 | `.mj-pro-recent-link .mj-houou-suggest-photo` | `height: 28px` | 残す | dark-1280 pro/（load-early） で span.mj-houou-suggest-photo.is-initial の height・rect・transform-origin が変わる |
| 4571 | `.mj-pro-recent-link .mj-houou-suggest-photo` | `border-radius: 50%` | 消す | 531 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 4572 | `.mj-pro-recent-link .mj-houou-suggest-photo` | `object-fit: cover` | 消す | 531 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 4576 | `.mj-pro .mj-pro-recent-remove` | `width: 40px` | 残す | dark-1280 pro/（load-early） で button.mj-pro-recent-remove の rect・transform-origin・width が変わる |
| 4577 | `.mj-pro .mj-pro-recent-remove` | `min-height: 44px` | 残す | dark-1280 pro/（load-early） で button.mj-pro-recent-remove の height・min-height・rect が変わる |
| 4578 | `.mj-pro .mj-pro-recent-remove` | `padding: 0` | 残す | dark-1280 pro/（load-early） で button.mj-pro-recent-remove の padding-block-end・padding-block-start・padding-bottom が変わる |
| 4579 | `.mj-pro .mj-pro-recent-remove` | `border: 0` | 残す | dark-1280 pro/（load-early） で見た目の値（border-bottom-color・border-bottom-style）が変わる |
| 4580 | `.mj-pro .mj-pro-recent-remove` | `background: none` | 残す | dark-1280 pro/（load-early） で見た目の値（background-color）が変わる |
| 4581 | `.mj-pro .mj-pro-recent-remove` | `color: var(--mj-n-muted)` | 残す | dark-1280 pro/（load-early） で button.mj-pro-recent-remove の border-bottom-color・border-left-color・border-right-color が変わる |
| 4582 | `.mj-pro .mj-pro-recent-remove` | `font-size: 0.75rem` | 残す | dark-1280 pro/（load-early） で button.mj-pro-recent-remove の font-size・line-height・rect が変わる |
| 4692 | `span.mj-pro-book-cover.is-square` | `height: 40px` | 残す | CD の面でジャケットの無い盤（generate_pro_pages.py が .is-square を付ける。今の CD の盤はどれもジャケットがあり、ページには出ていない。test_pro_cds.py が高さを確かめる） |
| 4824 | `.mj-pro-role` | `font-size: 0.75rem` | 残す | dark-1280 pro/chifumi.yamawaki.29/（load-early） で span.mj-pro-role の font-size・height・line-height が変わる |
| 4862 | `:is(.mj-pro, .mj-title, .mj-live-n-filter) .mj-pro-filter-btn.is-on` | `background: color-mix(in srgb, var(--mj-n-accent) 16%, trans…` | 残す | 絞り込みを掛けている間（pro.js・title.js・live.js が .is-on を付ける） |
| 4863 | `:is(.mj-pro, .mj-title, .mj-live-n-filter) .mj-pro-filter-btn.is-on` | `color: var(--mj-n-accent)` | 残す | 絞り込みを掛けている間（pro.js・title.js・live.js が .is-on を付ける） |
| 4883 | `.mj-pro-filter-badge[hidden]` | `display: none` | 消す | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる |
| 4887 | `.mj-pro-filter` | `display: flex` | 残す | 絞り込み中の行を出したとき（試験の状態では隠れたままだった。ほかに display を当てる規則が無く、外すと横並びが崩れる） |
| 4896 | `.mj-pro-filter[hidden]` | `display: none` | 消す | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる |
| 4953 | `.mj-pro-cats[hidden], :is(.mj-pro, .mj-title, .mj-live-n-filter) .mj-pro-cat[hidden]` | `display: none` | 消す | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる |
| 4958 | `.mj-pro-values` | `display: grid` | 残す | 値のチップの段を出したとき（試験の状態では隠れたままだった。ほかに display を当てる規則が無く、外すと格子が崩れる） |
| 4965 | `.mj-pro-values[hidden]` | `display: none` | 消す | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる |
| 5030 | `.mj-pro-table` | `overflow: hidden` | 確かめられない | overflow: clip の無い古いブラウザで角を丸めるための予備（2026-12-01 の決定）。今のブラウザでは同じ規則の clip が勝つ |
| 5131 | `.mj-pro .mj-pro-vs` | `margin: 12px 0 0` | 消す | 11 条件で自分の値だけが変わり、位置は変わらない |
| 5136 | `.mj-pro .mj-saikyo-n-vs-change` | `color: var(--mj-n-navy)` | 残す | dark-1280 pro/compare/（pc-a-picked） で button.mj-saikyo-n-vs-change の border-bottom-color・border-left-color・border-right-color が変わる |
| 5137 | `.mj-pro .mj-saikyo-n-vs-change` | `font-size: 0.8125rem` | 残す | dark-1280 pro/compare/（pc-a-picked） で button.mj-saikyo-n-vs-change の font-size・line-height・rect が変わる |
| 5141 | `.mj-pro .mj-saikyo-n-vs-change:focus-visible` | `outline: 2px solid var(--mj-n-navy)` | 残す | キーボードでフォーカスしたとき（pro/compare/ の「変更」。詳細度 0,3,0 で共通の枠〈0,2,1〉に勝ち、色と位置が違う） |
| 5142 | `.mj-pro .mj-saikyo-n-vs-change:focus-visible` | `outline-offset: -4px` | 残す | キーボードでフォーカスしたとき（pro/compare/ の「変更」。詳細度 0,3,0 で共通の枠〈0,2,1〉に勝ち、色と位置が違う） |
| 5146 | `.mj-pro-vs-link` | `display: flex` | 残す | dark-1280 pro/compare/（pc-a-picked） で a.mj-pro-vs-link の display・height・min-height が変わる |
| 5147 | `.mj-pro-vs-link` | `flex-direction: column` | 残す | dark-1280 pro/compare/（pc-a-picked） で a.mj-pro-vs-link の flex-direction・height・rect が変わる |
| 5148 | `.mj-pro-vs-link` | `align-items: center` | 残す | dark-1280 pro/compare/（pc-a-picked） で a.mj-pro-vs-link の align-items・rect が変わる |
| 5149 | `.mj-pro-vs-link` | `gap: 6px` | 残す | dark-1280 pro/compare/（pc-a-picked） で a.mj-pro-vs-link の column-gap・height・rect が変わる |
| 5150 | `.mj-pro-vs-link` | `max-width: 100%` | 消す | 11 条件で自分の値だけが変わり、位置・大きさは変わらない（ブロックの flex で幅は親いっぱい） |
| 5151 | `.mj-pro-vs-link` | `color: var(--mj-n-text)` | 残す | dark-1280 pro/compare/（pc-a-picked） で a.mj-pro-vs-link の border-bottom-color・border-left-color・border-right-color が変わる |
| 5152 | `.mj-pro-vs-link` | `text-decoration: none` | 残す | dark-1280 pro/compare/（pc-a-picked） で見た目の値（text-decoration-line・text-decoration-thickness）が変わる |
| 5156 | `.mj-pro .mj-pro-pick-note` | `margin: 10px 0 0` | 残す | dark-1280 pro/compare/（pc-a-picked） で p.mj-pro-recent-title.mj-pro-pick-note の margin-bottom・margin-top・rect が変わる |
| 5160 | `.mj-pro-compare-table` | `width: 100%` | 残す | dark-1280 pro/compare/（pc-both） で table.mj-pro-compare-table の rect・transform-origin・width が変わる |
| 5161 | `.mj-pro-compare-table` | `margin: 12px 0 0` | 残す | dark-1280 pro/compare/（pc-both） で table.mj-pro-compare-table の margin-top・rect が変わる |
| 5162 | `.mj-pro-compare-table` | `border-collapse: separate` | 消す | 594 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 5163 | `.mj-pro-compare-table` | `border-spacing: 0` | 残す | dark-1280 pro/compare/（load-early） で table.mj-pro-compare-table の -webkit-border-horizontal-spacing・-webkit-border-vertical-spacing が変わる |
| 5164 | `.mj-pro-compare-table` | `border-radius: 12px` | 残す | dark-1280 pro/compare/（load-early） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 5165 | `.mj-pro-compare-table` | `background: var(--mj-n-surface)` | 残す | dark-1280 pro/compare/（load-early） で見た目の値（background-color）が変わる |
| 5166 | `.mj-pro-compare-table` | `font-size: 0.8125rem` | 残す | dark-1280 pro/compare/（load-early） で table.mj-pro-compare-table の font-size・line-height が変わる |
| 5167 | `.mj-pro-compare-table` | `table-layout: fixed` | 残す | dark-1280 pro/compare/（pc-both） で table.mj-pro-compare-table の left・rect・right が変わる |
| 5168 | `.mj-pro-compare-table` | `overflow: hidden` | 残す | 角を丸めた表の中のセルの地を角で切る（pro/compare/。外すと角から地がはみ出す） |
| 5172 | `.mj-pro-compare-table :is(th, td)` | `padding: 8px 6px` | 残す | dark-1280 pro/compare/（load-early） で th の padding-block-end・padding-block-start・padding-bottom が変わる |
| 5173 | `.mj-pro-compare-table :is(th, td)` | `border-top: 1px solid var(--mj-n-line)` | 残す | dark-1280 pro/compare/（pc-both） で td.mj-pro-compare-value の border-top-color・border-top-width・height が変わる |
| 5174 | `.mj-pro-compare-table :is(th, td)` | `font-weight: 400` | 残す | dark-1280 pro/compare/（pc-both） で見た目の値（font-weight）が変わる |
| 5175 | `.mj-pro-compare-table :is(th, td)` | `text-align: center` | 残す | dark-1280 pro/compare/（pc-both） で td.mj-pro-compare-value の rect・text-align が変わる |
| 5176 | `.mj-pro-compare-table :is(th, td)` | `vertical-align: middle` | 消す | 594 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 5177 | `.mj-pro-compare-table :is(th, td)` | `overflow-wrap: anywhere` | 残す | dark-1280 pro/compare/（load-early） で th の overflow-wrap が変わる |
| 5181 | `.mj-pro-compare-table thead th` | `border-top: 0` | 残す | dark-1280 pro/compare/（pc-both） で th の border-top-color・border-top-style・border-top-width が変わる |
| 5182 | `.mj-pro-compare-table thead th` | `font-weight: 700` | 残す | dark-1280 pro/compare/（load-early） で th の font-weight が変わる |
| 5187 | `.mj-pro-compare-table th[scope="row"], .mj-pro-compare-table thead th:nth-child(2)` | `width: 34%` | 残す | dark-1280 pro/compare/（pc-both） で th の rect・transform-origin・width が変わる |
| 5188 | `.mj-pro-compare-table th[scope="row"], .mj-pro-compare-table thead th:nth-child(2)` | `color: var(--mj-n-muted)` | 残す | dark-1280 pro/compare/（load-early） で th の border-bottom-color・border-left-color・border-right-color が変わる |
| 5189 | `.mj-pro-compare-table th[scope="row"], .mj-pro-compare-table thead th:nth-child(2)` | `font-size: 0.75rem` | 残す | dark-1280 pro/compare/（load-early） で th の font-size・line-height が変わる |
| 5194 | `.mj-pro-compare-table .mj-pro-compare-link-value` | `color: inherit` | 残す | dark-1280 pro/compare/（pc-both） で a.mj-pro-compare-link-value の border-bottom-color・border-left-color・border-right-color が変わる |
| 5195 | `.mj-pro-compare-table .mj-pro-compare-link-value` | `text-decoration: none` | 残す | dark-1280 pro/compare/（pc-both） で見た目の値（text-decoration-line・text-decoration-thickness）が変わる |
| 5199 | `.mj-pro-compare-table .mj-houou-lgchip` | `min-width: 2.5em` | 残す | dark-1280 pro/compare/（pc-both） で span.mj-houou-lgchip.t12 の min-width・rect・transform-origin が変わる |
| 5200 | `.mj-pro-compare-table .mj-houou-lgchip` | `text-align: center` | 消す | 110 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 5201 | `.mj-pro-compare-table .mj-houou-lgchip` | `font-size: 0.75rem` | 残す | dark-1280 pro/compare/（pc-both） で span.mj-houou-lgchip.t12 の font-size・height・line-height が変わる |

#### 新サイトの基本の形（houou/ 系）（34 件: 消す 13・残す 20・確かめられない 0・外した 1）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 5368 | `:is(.mj-houou-avatar, .mj-houou-suggest-photo, .mj-houou-player-photo).is-initial` | `font-size: 0.875rem` | 消す | 3242 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 5473 | `.mj-houou-suggest-item` | `align-items: center` | 残す | dark-1280 live/（type-0-田） で li.mj-houou-suggest-item の align-items・height・rect が変わる |
| 5478 | `.mj-houou-suggest-item + .mj-houou-suggest-item` | `border-top: 1px solid var(--mj-n-line)` | 残す | dark-1280 live/（type-0-田） で li.mj-houou-suggest-item の border-top-color・border-top-style・border-top-width が変わる |
| 5575 | `.mj-houou-seg, .mj-houou-section-bar.is-tabs .mj-houou-seg` | `grid-auto-columns: 1fr` | 消す | 1293 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 5588 | `.mj-houou-seg-btn, .mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `min-width: max-content` | 消す | 1293 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 5590 | `.mj-houou-seg-btn, .mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `padding: 0 12px` | 消す | 1293 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 5647 | `.mj-houou-term-hit:focus-visible` | `outline-color: var(--mj-n-accent)` | 消す | .mj-houou-term-hit は 29 件とも .mj-houou の中で、共通の :is(.mj-houou, .mj-houou-race) a/button:focus-visible（詳細度 0,2,1）が同じ色を当てて勝つ |
| 5759 | `.mj-houou-chip.is-pass` | `background: #f2c230` | 残す | dark-1280 jwrc/players/?name=<選手>（search-picked） で見た目の値（background-color）が変わる |
| 5760 | `.mj-houou-chip.is-pass` | `color: #2b2100` | 残す | dark-1280 jwrc/players/?name=<選手>（search-picked） で span.mj-houou-chip.is-pass の border-bottom-color・border-left-color・border-right-color が変わる |
| 5764 | `.mj-houou-chip.is-out` | `background: var(--mj-n-line)` | 残す | dark-1280 jwrc/players/?name=<選手>（search-picked） で見た目の値（background-color）が変わる |
| 5765 | `.mj-houou-chip.is-out` | `color: var(--mj-n-muted)` | 残す | dark-1280 jwrc/players/?name=<選手>（search-picked） で span.mj-houou-chip.is-out の border-bottom-color・border-left-color・border-right-color が変わる |
| 5826 | `.mj-houou-trend-tip, .mj-houou-lg-tip` | `display: grid` | 残す | dark-1280 houou/players/?name=<選手>&view=total（hover-0-0.15） で div.mj-houou-trend-tip の display・grid-template-columns・min-height が変わる |
| 5849 | `:is(.mj-houou-trend-tip-line, .mj-houou-lg-tipline):first-child` | `color: var(--mj-n-muted)` | 残す | dark-1280 houou/players/?name=<選手>&view=total（hover-0-0.15） で span.mj-houou-trend-tip-line の border-bottom-color・border-left-color・border-right-color が変わる |
| 5853 | `.mj-houou-lg-tipline` | `white-space: normal` | 残す | dark-1280 houou/leagues/?name=<選手>（hover-0-0.15） で span.mj-houou-lg-tipline の text-wrap-mode が変わる |
| 5875 | `.mj-houou-lg-replay` | `color: var(--mj-n-on-accent)` | 消す | 468 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6046 | `.mj-houou-rank tbody tr.is-me td, .mj-houou-rank tbody tr.is-me::after` | `background-color: color-mix(in srgb, var(--mj-n-accent) 12%, var(-…` | 残す | 部門別から ?name= で来た選手の行（league.js が .is-me を付ける） |
| 6184 | `.mj-houou-lg-drop` | `position: absolute` | 残す | dark-1280 houou/leagues/?name=<選手>（replay-150） で span.mj-houou-player-photo.is-initial.mj の bottom・display・position が変わる |
| 6185 | `.mj-houou-lg-drop` | `top: 0` | 残す | dark-1280 houou/leagues/?name=<選手>（replay-150） で span.mj-houou-player-photo.is-initial.mj の bottom・rect・top が変わる |
| 6186 | `.mj-houou-lg-drop` | `left: 0` | 消す | 19 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6187 | `.mj-houou-lg-drop` | `z-index: 1030` | 残す | ほかの要素と重なるとき（重なり順。dark-1280 houou/leagues/?name=<選手>（replay-150）） |
| 6188 | `.mj-houou-lg-drop` | `margin: 0` | 消す | 19 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6189 | `.mj-houou-lg-drop` | `pointer-events: none` | 残す | 下の要素を押せるようにする（dark-1280 houou/leagues/?name=<選手>（replay-150）） |
| 6190 | `.mj-houou-lg-drop` | `transform-origin: 50% 50%` | 消す | 19 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6201 | `.is-saikyo a.mj-houou-player-span` | `display: inline-flex` | 消す | .mj-houou-player-span は JS がどれも p で作り、a にならない |
| 6202 | `.is-saikyo a.mj-houou-player-span` | `align-items: center` | 消す | .mj-houou-player-span は JS がどれも p で作り、a にならない |
| 6203 | `.is-saikyo a.mj-houou-player-span` | `min-height: 44px` | 消す | .mj-houou-player-span は JS がどれも p で作り、a にならない |
| 6224 | `.mj-houou-title-row .mj-race-title` | `margin: 0` | 消す | 2354 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6251 | `.mj-houou-play-slot .mj-race-play.hide` | `visibility: hidden` | 残す | dark-1280 ouka/race/（replay-120） で button.mj-race-play.hide の visibility が変わる |
| 6304 | `.mj-houou-scrim[hidden], .mj-houou-sheet[hidden]` | `display: none` | 外した | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる。ただし scripts/tests/test_css_override_scope.py の ALLOWED に載っていて、消すとテストが落ちるので、この指示では消さない（持ち越し） |
| 6408 | `.mj-houou-race .mj-race-chip.has-img` | `color: transparent` | 残す | 画像のある選手の札（league_race.js が .has-img を付ける） |
| 6417 | `.mj-houou-race .mj-houou-race-retry` | `border: 0` | 残す | dark-1280 ouka/race/#fail（fetch-fail） で button.mj-houou-race-retry の border-bottom-color・border-bottom-style・border-bottom-width が変わる |
| 6418 | `.mj-houou-race .mj-houou-race-retry` | `border-radius: 10px` | 残す | dark-1280 ouka/race/#fail（fetch-fail） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 6419 | `.mj-houou-race .mj-houou-race-retry` | `background: var(--mj-n-accent)` | 残す | dark-1280 ouka/race/#fail（fetch-fail） で見た目の値（background-color）が変わる |
| 6420 | `.mj-houou-race .mj-houou-race-retry` | `color: var(--mj-n-on-accent)` | 残す | dark-1280 ouka/race/#fail（fetch-fail） で button.mj-houou-race-retry の border-bottom-color・border-left-color・border-right-color が変わる |

#### log/（71 件: 消す 11・残す 60・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 6830 | `.mj-log-suggest li + li` | `border-top: 1px solid var(--mj-n-line)` | 残す | dark-1280 log/（type-0-東京） で li の border-top-color・border-top-style・border-top-width が変わる |
| 6834 | `.mj-log-suggest-item` | `display: flex` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-suggest-item の display・height・min-height が変わる |
| 6835 | `.mj-log-suggest-item` | `align-items: baseline` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-suggest-item の align-items・height・rect が変わる |
| 6836 | `.mj-log-suggest-item` | `gap: 8px` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-suggest-item の column-gap・margin-inline-start・margin-left が変わる |
| 6837 | `.mj-log-suggest-item` | `width: 100%` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-suggest-item の margin-inline-start・margin-left・rect が変わる |
| 6838 | `.mj-log-suggest-item` | `min-height: 44px` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-suggest-item の height・min-height・rect が変わる |
| 6839 | `.mj-log-suggest-item` | `padding: 6px 16px` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-suggest-item の padding-block-end・padding-block-start・padding-bottom が変わる |
| 6840 | `.mj-log-suggest-item` | `border: 0` | 残す | dark-1280 log/（type-0-東京） で見た目の値（border-bottom-color・border-bottom-style）が変わる |
| 6841 | `.mj-log-suggest-item` | `background: none` | 残す | dark-1280 log/（type-0-東京） で見た目の値（background-color）が変わる |
| 6842 | `.mj-log-suggest-item` | `color: var(--mj-n-text)` | 消す | 165 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6843 | `.mj-log-suggest-item` | `font-size: 1rem` | 消す | 165 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6844 | `.mj-log-suggest-item` | `text-align: left` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-suggest-item の text-align が変わる |
| 6848 | `.mj-log-suggest-item:active` | `background: var(--mj-n-pressed)` | 残す | dark-1280 log/（type-0-act-_mj_log_suggest_item） で見た目の値（background-color）が変わる |
| 6853 | `.mj-log-suggest-kind` | `flex: none` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 live/（type-0-田） で flex-shrink が変わる） |
| 6854 | `.mj-log-suggest-kind` | `width: 4.5em` | 残す | dark-1280 log/（type-0-東京） で span.mj-log-suggest-kind の rect・transform-origin・width が変わる |
| 6855 | `.mj-log-suggest-kind` | `color: var(--mj-n-muted)` | 残す | dark-1280 live/（type-0-田） で span.mj-log-suggest-kind の border-bottom-color・border-left-color・border-right-color が変わる |
| 6856 | `.mj-log-suggest-kind` | `font-size: 0.8125rem` | 残す | dark-1280 live/（type-0-田） で span.mj-log-suggest-kind の font-size・height・line-height が変わる |
| 6857 | `.mj-log-suggest-kind` | `text-align: left` | 消す | left と start は横書きで同じ（11 条件で文字の位置は変わらない） |
| 6861 | `.mj-log-suggest-count` | `margin-left: auto` | 残す | dark-1280 log/（type-0-東京） で span.mj-log-suggest-count の margin-inline-start・margin-left・rect が変わる |
| 6862 | `.mj-log-suggest-count` | `color: var(--mj-n-muted)` | 残す | dark-1280 live/（type-0-田） で span.mj-log-suggest-count の border-bottom-color・border-left-color・border-right-color が変わる |
| 6863 | `.mj-log-suggest-count` | `white-space: nowrap` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 live/（type-0-田） で text-wrap-mode が変わる） |
| 6868 | `.mj-log-tags` | `display: flex` | 残す | dark-1280 log/（type-0-東京-enter） で div.mj-log-tags の display・min-width が変わる |
| 6875 | `.mj-log-tag` | `display: inline-flex` | 残す | dark-1280 log/（type-0-東京-enter） で button.mj-log-tag の display・height・min-height が変わる |
| 6876 | `.mj-log-tag` | `align-items: center` | 残す | dark-1280 log/（type-0-東京-enter） で button.mj-log-tag の align-items・height・rect が変わる |
| 6877 | `.mj-log-tag` | `gap: 4px` | 残す | dark-1280 log/（type-0-東京-enter） で button.mj-log-tag の column-gap・rect・row-gap が変わる |
| 6878 | `.mj-log-tag` | `min-height: 36px` | 残す | dark-1280 log/（type-0-東京-enter） で button.mj-log-tag の height・min-height・rect が変わる |
| 6879 | `.mj-log-tag` | `padding: 0 12px` | 残す | dark-1280 log/（type-0-東京-enter） で button.mj-log-tag の padding-block-end・padding-block-start・padding-bottom が変わる |
| 6880 | `.mj-log-tag` | `border: 0` | 残す | dark-1280 log/（type-0-東京-enter） で button.mj-log-tag の border-bottom-color・border-bottom-style・border-bottom-width が変わる |
| 6881 | `.mj-log-tag` | `border-radius: 999px` | 残す | dark-1280 log/（type-0-東京-enter） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 6882 | `.mj-log-tag` | `background: var(--mj-n-accent)` | 残す | dark-1280 log/（type-0-東京-enter） で見た目の値（background-color）が変わる |
| 6883 | `.mj-log-tag` | `color: var(--mj-n-on-accent)` | 消す | 11 条件・タグを出した状態で外しても変わらない（.mj-race button の color: inherit〈詳細度 0,1,1〉が勝つ） |
| 6884 | `.mj-log-tag` | `font-size: 0.9375rem` | 消す | 11 条件・タグを出した状態で外しても変わらない（.mj-race button の font: inherit〈詳細度 0,1,1〉が勝つ） |
| 6888 | `.mj-log-tag-x` | `font-size: 1rem` | 消す | 11 条件・タグを出した状態で外しても変わらない（親のボタンの字の大きさと同じ値） |
| 6889 | `.mj-log-tag-x` | `line-height: 1` | 残す | dark-1280 log/（type-0-東京-enter） で span.mj-log-tag-x の height・line-height・rect が変わる |
| 6893 | `.mj-log-more` | `min-height: 44px` | 残す | dark-1280 log/（type-0-東京） で button.mj-log-more の height・min-height・rect が変わる |
| 6894 | `.mj-log-more` | `border: 0` | 残す | dark-1280 log/（type-0-東京） で見た目の値（border-bottom-color・border-bottom-style）が変わる |
| 6895 | `.mj-log-more` | `background: none` | 消す | 231 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6896 | `.mj-log-more` | `color: var(--mj-n-accent)` | 消す | 231 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6897 | `.mj-log-more` | `font-size: 1rem` | 消す | 231 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 6923 | `.mj-log-geo:disabled` | `color: var(--mj-n-muted)` | 残す | 駅の点のある店が無い間の「現在地から探す（準備中）」（generate_log_pages.py が disabled を付ける） |
| 7006 | `.mj-log-result` | `display: grid` | 残す | dark-1280 log/（type-0-東京） で section.mj-log-result の display・grid-template-columns・height が変わる |
| 7012 | `.mj-log-shop` | `padding: 12px 16px` | 残す | dark-1280 log/（type-0-東京） で article.mj-log-shop の height・padding-block-end・padding-block-start が変わる |
| 7013 | `.mj-log-shop` | `border-radius: 12px` | 残す | dark-1280 log/（type-0-東京） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 7014 | `.mj-log-shop` | `background: var(--mj-n-surface)` | 残す | dark-1280 log/（type-0-東京） で見た目の値（background-color）が変わる |
| 7018 | `.mj-log-shop-name` | `margin: 0` | 残す | dark-1280 log/（type-0-東京） で h2.mj-log-shop-name の margin-bottom・rect が変わる |
| 7019 | `.mj-log-shop-name` | `font-size: 1.0625rem` | 残す | dark-1280 log/（type-0-東京） で h2.mj-log-shop-name の font-size・height・line-height が変わる |
| 7020 | `.mj-log-shop-name` | `font-weight: 700` | 残す | dark-1280 log/（type-0-東京） で h2.mj-log-shop-name の font-weight が変わる |
| 7021 | `.mj-log-shop-name` | `line-height: 1.35` | 残す | dark-1280 log/（type-0-東京） で h2.mj-log-shop-name の height・line-height・rect が変わる |
| 7025 | `.mj-log .mj-log-shop-name a` | `color: var(--mj-n-accent)` | 消す | 264 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 7030 | `.mj-log-gmap` | `margin-left: 4px` | 残す | dark-1280 log/（type-0-東京） で svg の margin-inline-start・margin-left・rect が変わる |
| 7031 | `.mj-log-gmap` | `vertical-align: -1px` | 残す | dark-1280 log/（type-0-東京） で svg の rect・vertical-align が変わる |
| 7036 | `.mj-log-source` | `margin: 4px 0 0` | 消す | 484 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 7041 | `.mj-log-shop-sub` | `margin: 2px 0 8px` | 残す | dark-1280 log/（type-0-東京） で p.mj-log-shop-sub の margin-bottom・margin-top・rect が変わる |
| 7045 | `.mj-log-posts` | `display: grid` | 残す | dark-1280 log/（type-0-東京） で ul.mj-log-posts の display・grid-template-columns・height が変わる |
| 7046 | `.mj-log-posts` | `gap: 10px` | 残す | dark-1280 log/（type-0-東京） で ul.mj-log-posts の column-gap・height・rect が変わる |
| 7047 | `.mj-log-posts` | `margin: 0` | 残す | dark-1280 log/（type-0-東京） で ul.mj-log-posts の margin-bottom・rect が変わる |
| 7048 | `.mj-log-posts` | `padding: 0` | 残す | dark-1280 log/（type-0-東京） で ul.mj-log-posts の grid-template-columns・height・padding-inline-start が変わる |
| 7049 | `.mj-log-posts` | `list-style: none` | 残す | dark-1280 log/（type-0-東京） で ul.mj-log-posts の list-style-type が変わる |
| 7053 | `.mj-log-post` | `display: flex` | 残す | dark-1280 log/（type-0-東京） で li.mj-log-post の display・height・min-height が変わる |
| 7054 | `.mj-log-post` | `gap: 10px` | 残す | dark-1280 log/（type-0-東京） で li.mj-log-post の column-gap・grid-template-columns・rect が変わる |
| 7055 | `.mj-log-post` | `align-items: flex-start` | 残す | dark-1280 log/（type-0-東京） で li.mj-log-post の align-items・height・rect が変わる |
| 7060 | `.mj-log-post-photo` | `flex: 0 0 auto` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 log/（type-0-東京） で flex-shrink が変わる） |
| 7064 | `.mj-log-post-photo img` | `width: 120px` | 残す | dark-1280 log/（type-0-東京） で img の rect・transform-origin・width が変わる |
| 7065 | `.mj-log-post-photo img` | `height: 68px` | 残す | dark-1280 log/（type-0-東京） で img の height・rect・transform-origin が変わる |
| 7069 | `.mj-log-post-body` | `display: grid` | 残す | dark-1280 log/（type-0-東京） で div.mj-log-post-body の display・grid-template-columns・height が変わる |
| 7070 | `.mj-log-post-body` | `gap: 2px` | 残す | dark-1280 log/（type-0-東京） で div.mj-log-post-body の column-gap・height・rect が変わる |
| 7071 | `.mj-log-post-body` | `min-width: 0` | 残す | 中身が幅より長いとき（折り返し・縮み方。dark-1280 log/（type-0-東京） で min-width が変わる） |
| 7072 | `.mj-log-post-body` | `overflow-wrap: anywhere` | 残す | dark-1280 log/（type-0-東京） で div.mj-log-post-body の overflow-wrap が変わる |
| 7076 | `.mj-log-post-menu` | `font-size: 0.9375rem` | 残す | dark-1280 log/（type-0-東京） で span.mj-log-post-menu の font-size・height・line-height が変わる |
| 7080 | `.mj-log-more` | `border-radius: 10px` | 残す | dark-1280 log/（type-0-東京） で見た目の値（border-bottom-left-radius・border-bottom-right-radius）が変わる |
| 7081 | `.mj-log-more` | `background: var(--mj-n-surface)` | 残す | dark-1280 log/（type-0-東京） で見た目の値（background-color）が変わる |

#### houou/forecast/（8 件: 消す 3・残す 5・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 7172 | `.mj-houou-forecast .mj-fc-live[hidden]` | `display: none` | 消す | 全体の [hidden]{display:none!important}（379 行）が同じ値を強く当てる |
| 7232 | `.mj-houou-forecast .mj-fc-rank` | `box-sizing: border-box` | 消す | 1221 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 7349 | `.mj-houou-forecast .mj-fc-table.is-final .mj-fc-prob` | `display: none` | 残す | dark-1280 houou/forecast/?term=28-2&league=D2（click-2） で th.mj-fc-prob の display・height・rect が変わる |
| 7354 | `.mj-houou-forecast tr.mj-fc-out-head td` | `padding-top: 8px` | 残す | dark-1280 houou/forecast/?term=28-2&league=D2（click-2） で td の padding-block-start・padding-top・rect が変わる |
| 7355 | `.mj-houou-forecast tr.mj-fc-out-head td` | `color: var(--mj-n-muted)` | 残す | dark-1280 houou/forecast/?term=28-2&league=D2（click-2） で td の border-left-color・border-right-color・border-top-color が変わる |
| 7356 | `.mj-houou-forecast tr.mj-fc-out-head td` | `font-size: var(--mj-race-s)` | 消す | 110 状態で一致し、外しても何も変わらない（ほかの規則が勝つか、既定と同じ） |
| 7360 | `.mj-houou-forecast tr.is-out` | `color: var(--mj-n-muted)` | 残す | dark-1280 houou/forecast/?term=28-2&league=D2（click-2） で tr.is-out の border-bottom-color・border-left-color・border-right-color が変わる |
| 7365 | `.mj-houou-forecast tr.is-out .mj-race-name small` | `display: inline` | 残す | dark-1280 houou/forecast/?term=28-2&league=D2（click-2） で small の display・rect・transform-origin が変わる |

#### 持ち越し（9 件: 消す 9・残す 0・確かめられない 0）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 13 | `:root` | `--bs-font-sans-serif: system-ui,-apple-system,"Segoe UI",Roboto,"Helve…` | 消す | 読むのは --bs-body-font-family だけで、それも読まれない |
| 15 | `:root` | `--bs-body-font-family: var(--bs-font-sans-serif)` | 消す | CSS・JS のどこにも読み手が無い |
| 28 | `:root` | `--bs-border-width: 1px` | 消す | CSS・JS のどこにも読み手が無い |
| 3935 | `@media (prefers-reduced-motion: reduce) .mj-houou-term, .mj-houou-term:has(.mj-houou-term-hit:active)` | `transform: none` | 消す | .mj-houou-term に transform を当てる規則がほかに無い（reduce 条件・押した状態とも変わらない） |
| 5330 | `:is(.mj-houou, .mj-houou-race) .mj-race-title` | `place-items: normal` | 消す | 初期値と同じで、ほかに place-items を当てる規則が無い（11 条件で変わらない） |
| 5626 | `.mj-houou-term` | `transition: none` | 消す | 外しても transition-duration は 0s のままで、移り変わりは起きない（11 条件・押した状態とも） |
| 6113 | `.mj-houou-rank td.mj-houou-rank-player` | `display: table-cell` | 消す | td の既定と同じで、4 つの幅とも display を変える規則が無い（11 条件で変わらない） |
| 6348 | `.mj-houou-race .mj-race-round` | `transition: none` | 消す | 外しても transition-duration は 0s のままで、移り変わりは起きない（11 条件・押した状態とも） |
| 6364 | `.mj-houou-race .mj-race-seg button` | `transition: none` | 消す | 外しても transition-duration は 0s のままで、移り変わりは起きない（11 条件・押した状態とも） |

### コミット

- 813478f12f style.css・style.min.css（120 宣言を消し、コメントを直した）
- ab561495f4 docs/notes/design.md（画像の寸法の出典）・docs/notes/perf-baseline.md（静的に未使用の一覧）
- aa146da875 342 行の規則を消した
- テスト: `python3 -m unittest discover -s scripts/tests` OK（3353、skipped 1）、`node --test scripts/tests/js/*.test.js` pass 228・fail 0

### 撮り比べ（途中で止めた）

- 方法: swapcmp59.js（ページごとに `<style>` を 消す前 A → 消した後 B → A2 と差し替え、各回で全要素の計算済みスタイル・位置と画面を取る）。消す前は 3fb3008562 の style.min.css、消した後は aa146da875 の style.min.css。26 ページ（10 系統すべてと houou/・race/・ouka/race/ の持ち越し分）× 洗い出した JS の状態（共通ナビの質問欄・検索欄の各状態、開閉・押した状態・再生中など）。文脈は light/dark × 390・520・800・1280 と touch-390・reduce-1280 の 10 個を `xargs -P1` で1つずつ（並列なし）
- 1 文脈に約 40 分かかり、レビューで止まる条件に当たった時点で 4 文脈目（dark-520）の途中だった。dark-520 は止めたので数えない。済んだのは 3 文脈

| 文脈 | 状態の数 | 差（計算値か画素） | うち画素 | A と A2 の差（ノイズ） | エラー |
|---|---|---|---|---|---|
| light-390 | 848 | 206 | 13 | 161 | 0 |
| dark-390 | 848 | 206 | 16 | 158 | 0 |
| light-520 | 848 | 211 | 19 | 182 | 0 |

- 計算値の差は 3 種類だけで、どれも消した宣言の性質だけ（決定の「描画に効かない宣言」）。位置（rect）の差は 0
  - `--bs-*`・`--mj-n-*`・`--lg-*`・`--mj-race-*` など、消した読まれない変数（ほかの性質の差は 0 件）
  - `.mj-houou-race .mj-race-round`・`.mj-race-seg button`・`.mj-houou-term` の `transition-property: none → all`（transition-duration は両方 0s のまま）
  - `.mj-pro .mj-pro-vs` の `margin-top: 12px → 0px`（前の h1 の margin-bottom と相殺され、位置は同じ）
- 画素の差 48 件は、どれも角丸・円の縁のアンチエイリアス（数〜68 画素、色の差の最大 59）: 質問欄の送るボタンの枠・考え中の印、検索の候補の枠、title/gpmax/12.html の回戦のラベルの角、pro/compare/ と houou/ranking/round-high/ のカードの角（1 画素・差 1）、houou/leagues/ の再生中のアバターの円の縁
  - 同じ CSS の撮り直し（A と A2）でも、同じ種類の描画に差が出ている: pro/ の質問欄の枠（32,243 付近）、title/gpmax/12.html の回戦のラベルの角（light-520 の load、x=86 の同じ並び）、houou/leagues/ のアバターの円の縁（load などで 41〜48,165〜169）、pro/ の load のカードの角。決定の「描画の揺れ」に当たる
- 済んだ 3 文脈では止まる条件に当たる差は無かった。残りの 7 文脈（dark-520・800・1280 の明暗・touch-390・reduce-1280）と、ダミーの撮り直しは撮っていない

### レビュー（1回目）

新しい文脈のサブエージェント（general-purpose）に、`git diff 3fb3008562..HEAD`（style.css・style.min.css・docs/notes・scripts/promo_video）と目的・決定・コード規約を渡した。
サブエージェントが確かめたこと:
- style.min.css を作り直して一致した
- unittest は 3353 件 OK だった
- 誤って消したもの（ある状態で効くもの）は無かった
- 消した規則ごとに、JS・生成スクリプト・HTML を静的に確かめた

| 指摘 | 扱い |
|---|---|
| 要修正（宣言）: `:root` の `--bs-font-monospace`・`--bs-code-color`・`--bs-highlight-color`・`--bs-highlight-bg`（style.css 12・20〜22 行）は、今回消した `code, kbd, pre, samp`・`code`・`mark` の規則だけが読んでいたので、どこからも読まれなくなった。10 行目のコメント「下の規則と style.css が読むもの」とも食い違う | 確かめた（`git grep "var(--<名前>"` は 4 つとも 0 件、消す前の 3fb3008562 では 167・168・202・208 行だけが読んでいた）。宣言の変更が要る指摘なので、指示のとおり直さずに止まった（判断待ち） |
| 要修正（コメント）: style.css 1078〜1079 行の scrollbar-gutter のコメントが、消えた「下記」の説明（全幅化の 100vw と横溢れ）を指す | 止まったので直していない（続きで扱う） |
| 要修正（コメント）: style.css 6〜7 行「確かめきれなかったもの(同じ表の「怪しい」)は残してあり」が、土台の系統の確認が済んだ今の経緯と合わない | 同上 |
| 要修正（文書）: docs/notes/design.md 153 行が、消した `.mj-video-card[hidden]` を出典に挙げる。同じ行の「`[hidden]` を付けたセレクタで `display` を書く」の指針も、今回の扱いと食い違う（指針を直すかは判断が要る） | 同上 |
| 要修正（文書）: docs/notes/mj-lead.md 34 行「帰り道: 一覧は `body:has(.mj-video-list)` で `none`」の宣言は今回消えた | 同上 |
| 提案: style.css 4909〜4910 行の「2人の選び方は…」は、規則が消えてコメントだけ残った | 同上 |
| 提案: style.css 1172〜1177 行の `container-type` を残す理由（対象の外）を style.css にも書く | 同上（#734 の持ち越しに挙げる） |
| 提案（今回より前から）: mj-lead.md 24 行・design.md 105 行の「既定 `max-width: 720px`」は SRV-52 で消えた。そのため `body.mj-table-page .mj-lead { max-width: none }`（style.css 645〜652 行）も外す相手が無いかもしれない | 対象の外。#734 に持ち越しの候補として挙げる |
| 提案: scripts/promo_video/saikyo_renewal/capture.mjs 276 行の「対戦成績を見る」の a の注記が実物と合わない | 既知の持ち越し。#734 に挙げる |
| 提案（対象の外）: `.mj-houou-term-chev { transition: none }`（style.css 5477〜5479 行）は SRV-55 以後、上書きする相手が無い | #734 に持ち越しの候補として挙げる |

- 止まったので、撮り比べを止め、http.server（8841）も止めた。マージ・check-assets の手動実行はしていない
- 後片付けとして node のテストを回した。`node --test scripts/tests/js/*.test.js` は pass 228・fail 0 だった（style の変更後）

## 報告

- 状態: 判断待ち / 続き: CHAT-1216-SRV-64
- ブランチ: work/1215-srv
- ログ: https://github.com/retroeater/mj/blob/work/1215-srv/docs/logs/CHAT-1215-SRV-61.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-srv
- 確認用URL: なし（マージ前に止まったため、プレビューは見ていない）
- マージ: 未（平野さんの判断待ち）
- issue: #734（着手中。止まった旨と持ち越しをコメント）、#528（状況をコメント。閉じていない）
- 判断が必要なこと:
  - レビューで宣言の変更が要る指摘が出た。今回 `code, kbd, pre, samp`・`code`・`mark` の規則を消したので、`:root` の `--bs-font-monospace`・`--bs-code-color`・`--bs-highlight-color`・`--bs-highlight-bg` がどこからも読まれなくなった（決定の「どこからも読まれない変数」に当たる）。案A: 続きの指示でこの4変数を消し、コメントの食い違い（上の表の要修正4件）も直して、再レビュー（2回目）と撮り比べ（残りの7文脈とダミー。済んだ3文脈も撮り直すかは指示で）の後にマージする。案B: 4変数は残し（コメントを直すだけ）、今の消した分でマージする
  - docs/notes/design.md 153 行の「`[hidden]` を付けたセレクタで `display` を書く」の指針を、今回 `[hidden]` の規則を「全体の `!important` と同じ」として消した扱いに合わせて直すか
- 未確認の項目: 撮り比べの残りの7文脈（dark-520、light/dark-800、light/dark-1280、touch-390、reduce-1280）とダミーの撮り直し。続きの指示のマージ前に撮る
- エラー: なし

確かめた数（399 件）: 消す 121・残す 274・確かめられない 3・外した 1。
- 表A 30 件: 消す 21・残す 7・確かめられない 1・外した 1
- 表B 127 規則・360 宣言: 消す 91・残す 267・確かめられない 2。ほかに 8 規則は CHAT-1215-FCS-28 で消えていた
- 持ち越し C 9 件: すべて消す

系統ごと（消す／残す／確かめられない）は次のとおり。全件の表は `## 経過` の「結果（全件）」にある。

| 系統 | 表A | 表B（宣言） |
|---|---|---|
| 共通の土台 | 6／0／0 | 38／0／0 |
| 共通 | — | 12／1／0 |
| 旧サイト | 0／1／0 | — |
| 番組 | — | 6／69／2 |
| title/ | 3／0／0 | 8／48／0 |
| live/ | — | 0／5／0 |
| pro/ | 3／2／1 | 9／63／0 |
| 新サイトの基本の形 | 7／2／0（ほかに外した 1） | 6／18／0 |
| log/ | 1／2／0 | 10／58／0 |
| houou/forecast/ | 1／0／0 | 2／5／0 |

SRV-51 の「怪しい」540 件（表A 276・表B 264 規則）の SRV-55〜61 の総括は次のとおり。表B は規則の数で、宣言の内訳が分かる回は括弧に書いた。

| 回 | 系統 | 表A（消す／残す／確かめられない） | 表B |
|---|---|---|---|
| SRV-55 | houou/ | 186（183／3／0） | 36 規則: 残す 36 |
| SRV-56 | race/ | 52（51／1／0） | 6 規則: 残す 6 |
| SRV-57 | saikyo/ | 8（4／3／1） | 51 規則（169 宣言: 消す 4・残す 162・確かめられない 3） |
| SRV-59 | 共通ナビ | — | 36 規則（119 宣言: 消す 6・残す 111・確かめられない 2） |
| SRV-61 | 残りの 10 系統 | 30（21／7／1、外した 1） | 135 規則。うち 8 規則は FCS-28 で消えていた。127 規則（360 宣言: 消す 91・残す 267・確かめられない 2） |
| 計 | | 276（259／14／2、外した 1） | 264 規則 |

SRV-61 の消した分は、まだ未マージ（判断待ち）。

残る持ち越し（#734 に書いた）:
- `.mj-houou-scrim[hidden], .mj-houou-sheet[hidden]`（効いていないが、test_css_override_scope の ALLOWED に載る）
- `body:has(.mj-video-list)` の `container-type`（読む規則が無くなった）
- scripts/promo_video/saikyo_renewal/capture.mjs 276 行の古い注記
- 確かめられない 3 件
  - A737_7 `.mj-pro-table` の `overflow: hidden`（古いブラウザ向けの代わり）
  - B172_3 iOS の 16px
  - B173_1 placeholder の opacity
- レビューの提案のうち対象の外の 2 件
  - `body.mj-table-page .mj-lead { max-width: none }`
  - `.mj-houou-term-chev { transition: none }`

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4b000ae4）: https://github.com/retroeater/mj-logs/tree/main/guide/4b000ae4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4b000ae4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4b000ae4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4b000ae4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4b000ae4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4b000ae4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4b000ae4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f238d325.md
