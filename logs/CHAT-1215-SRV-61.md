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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 44b11c78）: https://github.com/retroeater/mj-logs/tree/main/guide/44b11c78

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/44b11c78/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/44b11c78/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/44b11c78/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/44b11c78/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/44b11c78/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/44b11c78/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/526bfa6e.md
