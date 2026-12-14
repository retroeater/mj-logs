# CHAT-1214-SRV-57

- 着手日時: 2026-12-14
- 対象issue: #734・#528
- ブランチ: work/1214-srv（マージ済みのローカルを origin/cloudflare へ fast-forward した）
- 着手時HEAD: db5848b700（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css の最強戦 saikyo/ の系統で、判定の「怪しい」宣言・規則を1件ずつ確かめ、効いていないものを消して cloudflare へマージする（系統ごとの3本目）
Chat-Ref: CHAT-1214-SRV-57
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1214-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1214-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-51 で「怪しい」とした宣言・規則（表A 276・表B 264）を、系統ごとに1件ずつ確かめて、効いていないものを消す。3本目は「最強戦 saikyo/」の系統（表A 怪しい 8・表B 怪しい 51）と、CHAT-1214-SRV-56 から #734 に移した次の回の分。見た目は変えない。

### 決定（2026-12-13〜14、平野さん）

- SRV-54 の後の判断: 案A。「怪しい」540 件を系統ごとに1本ずつ確かめて消す。順は怪しいものの数の多い系統から（houou/ → race/ の土台 → saikyo/ → 共通ナビ → 残りはまとめる）。場所のはっきりしている残り（SRV-53 の別件、:root の `--bs-*` の変数3つ、`place-items: normal`、最強戦の残ったセレクタ）は、それぞれの系統の回に入れる
- 前提の訂正: 「古い系統のページは新サイトに移すときに書き直す」は誤り（#296 は 2026-12-09 に閉じ、今のサイトを新サイトにする方針。docs/decisions/site-review.md）。後で書き直すきっかけは無いので、今確かめて消す
- 系統ごとの指示のマージ: 案A。承認済みで出す。JS の状態ごとに撮り比べ、違いが出たらマージせずに止まる
- 撮り比べのノイズ（2026-12-14、SRV-55 の判断。#734 issuecomment-7676640967）: 案A。既知のノイズに「描画の揺れ」を足す。条件は「全要素の計算済みスタイルが同じで、同じ CSS 同士の撮り直しでも出る画素の違い」。条件に当てはまらない画素の違いが出たら、これまでどおり止まる。この決まりは SRV-56 で文書に足し済み
- 描画に効かない宣言（2026-12-14、SRV-56 の判断）: 案A。カスケードでは勝つが描画には効かない宣言（どこからも読まれない変数、flex・grid でない要素の `gap`・`flex`・`align-items`・`min-width`、アニメーションの無い要素の `animation-delay` など）も消す。撮り比べの止まる条件は「消した宣言の性質だけ計算値が変わり、ほかの性質の計算値は同じで、画素の違いが描画の揺れの範囲内なら止まらない」とする。この決まりも、描画の揺れと同じ文書に足す

### 前提（チャット側。平野さんの決定ではない）

- 対象の正は SRV-51 のログの表A・表B の、系統が「最強戦 saikyo/」で確かさが「怪しい」の行。SRV-52〜56 の削除で行番号が動き、空になった規則もあるので、セレクタと宣言で探す
- あわせて、SRV-56 が #734 に移した次の回の分を入れる: 判断待ちだった 12 件（使わない変数 `--mj-houou-l/m/s`・`--mj-houou-shadow-pressed`、`.mj-houou-menu` の `gap`、タブのボタンの `flex`、期の行の区画の `flex`・`align-items`・`min-width`、トップのカードの `animation-delay` 3。決定のとおり消す）、判定の誤りで残した `.mj-race-chip.has-img` の color、`.mj-race-play.hide` の 3 宣言、SRV-56 の削除で相手を失った宣言・変数、`.mj-race-name small` のコメント。中身の正は #734 の SRV-56 のコメントと SRV-56 のログ
- 最強戦の残ったセレクタ（`.mj-saikyo-n-hit-toggle:active`・`:focus-visible` が、生きているセレクタと同じ規則に並んでいる。SRV-52 のログ）も確かめ、効いていないセレクタは並びから外す
- 「怪しい」の理由（SRV-51 のログの「限界」）を1件ずつ潰す。少なくとも次を見る
  - JS の状態: saikyo/ のページ（トップ・個人成績・ランキング・対戦成績 vs/・対局と卓の個別ページ ほか）で、検索に打つ（候補が出る状態）・絞り込みを開く・トグルを押す・並べ替える・AI コンシェルジュを開く など、assets/ の JS を読んで状態を洗い出す。#734 から入れた race/・houou/ 系の分は、SRV-55・56 と同じページと状態で確かめる
  - 幅: 390・800・1280 に加えて、SRV-51 で踏んでいない 481〜575 の区間（例: 520）
  - `@media (hover: none)` で効く宣言（指で触る端末）と、Chromium 以外のブラウザだけが読む宣言（`-webkit-backdrop-filter` など）。確かめられないものは消さずに残す
  - 見本の外のページ: saikyo/ の同じ型の別のページ（年・回・卓ごとのページ）にだけある要素。表B は当たらない規則が多い（51）ので、JS が作る要素・見本の外のページにだけある要素を特に確かめる
- 確かめた結果は3つに分ける: 消す（どの状態でも効いていない）・残す（ある状態で効く。その状態を書く）・確かめられない（理由を書いて残す）
- 撮り比べ: 消す前と後で、当たるページを明暗 × 4つの幅 × 洗い出した JS の状態で、並列なしで撮る。画素と計算済みスタイルを比べる。既知のノイズは SRV-52 の指示の前提のもの（SRV-27 のログ、houou/players/ の検索欄のカーソル、SVG の乱数の id）と、決定の「描画の揺れ」
- 消した宣言・規則を指すコメントは、実物に合わせて直すか消す。レビューで出た要修正がコメントの食い違いだけなら、直して docs/notes/self-review.md「収束」の上限の内で再レビューしてよい。上限に達した時点で残る指摘がコメントの食い違いだけなら、直さずに #734 に移してマージしてよい（未レビューの直しは入れない）。宣言・規則の変更が要る指摘が出たら、直さずに止まる（SRV-54 と同じ）
- style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み

## 手順

1. 作業ブランチを用意する。対象の行が実物にあるかを確かめ、件数をログに書く。未マージの work/ ブランチのうち、対象の規則を変えているものを確かめる。#734・#528 に着手中のコメントを書く。
2. 1件ずつ確かめ、表（行番号・セレクタ・宣言・結果〈消す・残す・確かめられない〉・理由〈残すときは効く状態〉）をログに全件で書く。「消す」を消し、コメントを直し、style.min.css を作り直す。撮り比べる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/decisions の分野のファイル（SRV-52〜56 の決定を書いたファイル）に、この指示の決定を `## 2026-12-14（CHAT-1214-SRV-57）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 「消す」が本当にどの状態でも効いていないか・「残す」の理由が実物に合うか・コメントが実物に合うか・受け持ちの外の変更）。前提のとおりに扱う。マージできるときは、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージし、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（どちらも閉じない）。`## 報告` に、次の回（共通ナビ）に回したものを書く。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
- 対象の件数が SRV-51 のログと大きく食い違う（見込み: 表A 怪しい 8・表B 怪しい 51。SRV-52〜56 で消えた・動いたもの以外のずれが ±5 を超える）
- 撮り比べで、既知のノイズ（描画の揺れを含む）のほかに画素か計算済みスタイルの違いが出た。ただし決定の「描画に効かない宣言」を消したときの、その性質だけの計算値の違いは除く（マージせずに止まる）
- 未マージの work/ ブランチが、この指示で消す同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- テストが落ちた。レビューで、宣言・規則の変更が要る要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確かめた表の全件、#734 から入れた分の結果、消した数・残した数・確かめられない数、撮り比べの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SRV-57.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示文の最後の行がログの `## 指示` の末尾と一致した
- 同じ Chat-Ref のコミットは無い（`git log --all --grep=CHAT-1214-SRV-57` は 0 件）。`SRV` は既存の系統の続き
- #734・#528 は open
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 着手中のコメント: #734 issuecomment-7689927256、#528 issuecomment-7689927483
- ブランチ: ローカルの work/1214-srv も origin/work/1214-srv も cloudflare にマージ済みで、ローカルは origin/cloudflare の祖先だった。`git merge --ff-only origin/cloudflare` で db5848b700 へ進めた
- 未マージで style.css を変えるブランチ（対象の規則は変えていないので止まらない）
  - work/1204-prp-nenpyo: `.mj-pro-timeline` などを足す
  - work/1214-sug（CHAT-1214-SUG-08、iPhone での確かめ待ち）: `.mj-saikyo-n-suggest-item` の 4 規則を足し、saikyo/vs/ の候補を assets/suggest.js に移す
  - 足すだけで今回の対象の規則は変えないが、saikyo/vs/ の JS を変える。消すと決めたものを、このブランチの JS が使わないかを後で確かめる

### 件数

- SRV-51 のログの「最強戦 saikyo/」で「怪しい」の行は、表A 8・表B 51（見込みのとおり）
- 今の style.css で全件の場所が見つかった。表B の宣言の数も SRV-51 と同じ（ずれ 0）
- SRV-51 の表でセレクタが途中で切れていた 5 件は、前方一致と宣言の数で決めた

### 規則の追記（描画に効かない宣言）

- docs/notes/design.md「6. 更新のしかた」の描画の揺れの項の次に、描画に効かない宣言も消すことと、撮り比べで止まらない場合を足した（39c0487754）。`test_doc_selectors` は通った

### work/1214-sug の作り

- style.css は `.mj-saikyo-n-suggest-item` まわりの 4 規則を足すだけ。assets/saikyo.js では saikyo/vs/ の候補の行が `a.mj-saikyo-n-row.mj-saikyo-n-row-link` から、`li.mj-saikyo-n-suggest-item` の中の `div.mj-saikyo-n-row` に変わる
- 消したあとに、このブランチの木でも saikyo/vs/ を消す前と後で撮り比べる

### 調べ方

- SRV-56 の解析（宣言ごとに、カスケードで勝つ要素が 1 つでもあるか）を、最強戦・title/・pro/compare/・live/ などと SRV-56 の houou/ 系の 100 ページに広げた（analyze57.js）。条件は 11（明暗 × 390・520・800・1280、hover:none の 390、reduce の 1280、印刷の 1280）、外部の画像は 1px の画像で返す
- JS の状態: 年度・絞り込みのシートの開閉と Tab、「もっと見る」、Tab 8・20 回、saikyo/vs/ の左右の入力・↓・Enter・2 人を選んだ状態・選び直し・Escape、`?name=` の 1 人・2 人（勝ち負け・引き分けのある組）、title/ の `?q=`、pro/compare/ の入力、houou/ 系の SRV-56 の状態（開閉・グラフのホバー・タブ・再生・シート・検索）
- `:hover`・`:active`・`:focus-visible` などの動的な疑似クラスは「当たりうる」として数える（勝つ宣言を多めに見る側）
- 結果: 表A・表B の全宣言の場所が見つかり、表B の 51 規則は全宣言がどこかの状態でカスケードで勝つ（SRV-51 で「怪しい」だったのは、見本の外のページ・状態だったため）。表A は 4 件が負ける（JS を待たず常に）
- 描画に効かない宣言の確かめ（ablate57.js）: 同じ 100 ページ × 11 条件 × JS の状態で、対象の宣言を CSSOM から 1 つずつ外し（組で効くものは組で外す）、当たる要素とその子孫の全性質の計算値・矩形・直下の文字の矩形を、外す前と比べた。外して起きた CSS の変化（transition）は終わらせてから読む。どこかの状態で消した性質のほかが変わったものは「残す」
- 消した性質だけが変わるものは、描く性質（地の色・枠・影・太さ・不透明度など）なら「残す」、折り返し・縮み（overflow-wrap・white-space・flex-shrink）は狭い幅・長い名前で効くので「残す」、それ以外（配置の性質）は撮り比べを通ったら「消す」とした
- `-webkit-mask`・placeholder の `opacity: 1`・入力欄の `font-size: 16px`（iOS の拡大よけ）は、Chromium では計算値が同じでも、ほかのブラウザ向けなので「確かめられない」として残した
- 範囲外で同じ性質のもの（手を付けず次の回へ）: `.mj-houou-race .mj-race-round:active`・`.mj-houou .mj-houou-card:active`・`.mj-houou-lg-replay:active`・`.mj-houou-term:has(.mj-houou-term-hit:active)` の `transform: none`（打ち消す相手の transform が無い）、reduce の一覧の `.mj-race-round`（transition を付ける規則が無い）

### 分けた結果（全件）

件数: 表A 8（消す 4・残す 3・確かめられない 1）、表B 169 宣言（消す 4・残す 162・確かめられない 3）、表C 23 行（消す 21・残す 1・コメントを直す 1）。撮り比べのあと 5 つを消すから残すへ移した（経過「撮り比べ」）。行番号は着手時（db5848b700）の style.css

#### 表A（SRV-51 の最強戦 saikyo/ の怪しい A、8 件）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 1560 | `body:has(.mj-saikyo) .mj-lead` | `padding-right: var(--mj-saikyo-gutter)` | 消す | `body:is(.mj-saikyo-n-page, …) .mj-lead`（1617 行、padding 20px）が常に勝つ。.mj-saikyo を持つ 831 ページはすべて HTML の body にそのクラスがある（JS を待たない） |
| 1561 | `body:has(.mj-saikyo) .mj-lead` | `padding-left: var(--mj-saikyo-gutter)` | 消す | `body:is(.mj-saikyo-n-page, …) .mj-lead`（1617 行、padding 20px）が常に勝つ。.mj-saikyo を持つ 831 ページはすべて HTML の body にそのクラスがある（JS を待たない） |
| 1570 | `.mj-saikyo` | `padding: 12px var(--mj-saikyo-gutter)` | 消す | `body:is(.mj-saikyo-n-page, …) .mj-saikyo`（1611 行、padding 16px 16px 28px）が常に勝つ。body のクラスは A0 と同じ |
| 1571 | `.mj-saikyo` | `font-size: 14px` | 消す | `body:is(.mj-saikyo-n-page, …) .mj-saikyo`（1591 行、font-size 1rem）が常に勝つ。body のクラスは A0 と同じ |
| 1848 | `.mj-saikyo-n-chev` | `-webkit-mask: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000…` | 確かめられない | Chromium では同じ規則の `mask` が同じ性質を上書きするので効かない。`-webkit-mask` だけを読む古い Safari（15.3 以前）などを確かめられないので残す |
| 2090 | `.mj-saikyo-n-year-title a:focus-visible` | `outline: 2px solid var(--mj-n-navy)` | 残す | Tab で年度の題のリンクに移ったときの枠（saikyo/vs/?name=<選手>,<選手> の Tab 8 回、light-390） |
| 2091 | `.mj-saikyo-n-year-title a:focus-visible` | `outline-offset: 2px` | 残す | 外すと outline-offset が変わる（描く。saikyo/vs/?name=<選手>,<選手> の kbd-tab8（light-390）） |
| 2124 | `body:is(.mj-saikyo-n-page, .mj-title-n-page) .mj-saikyo-n-more` | `display: block` | 残す | 外すと、効きが同じ CSS 同士の撮り直し（3 回）では出ない画素の違い（角丸のふち・1〜32 画素）が出たページで、この性質の計算値が変わる。違いは出たり出なかったりして、同じページで計算値が変わる 5 つの宣言のどれによるかは切り分けられないので、5 つとも戻した（撮り比べで消してから戻した。経過「撮り比べ」） |

#### 表B（SRV-51 の最強戦 saikyo/ の怪しい B、51 規則。宣言ごとに 169 件）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 1698 | `.mj-saikyo-n-head` | `margin-bottom: 16px` | 残す | 外すと div.mj-saikyo-n-head のmargin-block-endが変わる（saikyo/2011/ の load-early（light-520）） |
| 1702 | `.mj-saikyo-n-picker` | `display: inline-flex` | 残す | 外すと button.mj-saikyo-n-picker の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1703 | `.mj-saikyo-n-picker` | `align-items: center` | 残す | 外すと button.mj-saikyo-n-picker のalign-itemsが変わる（saikyo/2011/ の load-early（light-520）） |
| 1704 | `.mj-saikyo-n-picker` | `gap: 8px` | 残す | 外すと button.mj-saikyo-n-picker の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1705 | `.mj-saikyo-n-picker` | `min-height: 44px` | 残す | 外すと button.mj-saikyo-n-picker の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1706 | `.mj-saikyo-n-picker` | `margin: 0` | 消す | `button, input, …`（259 行）の margin: 0 と同じ値。全ての状態で計算値が変わらない |
| 1707 | `.mj-saikyo-n-picker` | `padding: 0` | 残す | 外すと button.mj-saikyo-n-picker の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1708 | `.mj-saikyo-n-picker` | `border: 0` | 残す | 外すと button.mj-saikyo-n-picker の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1709 | `.mj-saikyo-n-picker` | `background: none` | 残す | 外すと background-color が変わる（描く。saikyo/2011/ の load-early（light-520）） |
| 1710 | `.mj-saikyo-n-picker` | `color: var(--mj-n-text)` | 残す | 外すと button.mj-saikyo-n-picker のborder-block-end-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1711 | `.mj-saikyo-n-picker` | `font-size: 1.75rem` | 残す | 外すと button.mj-saikyo-n-picker の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1712 | `.mj-saikyo-n-picker` | `font-weight: 700` | 残す | 外すと button.mj-saikyo-n-picker の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1713 | `.mj-saikyo-n-picker` | `line-height: 1.25` | 残す | 外すと button.mj-saikyo-n-picker のline-heightが変わる（saikyo/2011/ の load-early（light-520）） |
| 1714 | `.mj-saikyo-n-picker` | `text-align: left` | 残す | 外すと button.mj-saikyo-n-picker のtext-alignが変わる（saikyo/2011/ の load-early（light-520）） |
| 1718 | `.mj-saikyo-n-picker svg` | `flex: 0 0 auto` | 残す | 幅が足りないとき（字の拡大・狭い幅）に縮ませない（見本の幅では縮まない） |
| 1719 | `.mj-saikyo-n-picker svg` | `width: 18px` | 残す | 外すと svg の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1720 | `.mj-saikyo-n-picker svg` | `height: 10px` | 残す | 外すと svg の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1721 | `.mj-saikyo-n-picker svg` | `color: var(--mj-n-accent)` | 残す | 外すと svg のborder-block-end-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1727 | `.mj-saikyo-n-picker:focus-visible, .mj-saikyo-n-sheet-done:focus-visible, .mj-saikyo-n-sheet-item:focus-visible` | `outline: 2px solid var(--mj-n-accent)` | 残す | 外すと outline-color・outline-style・outline-width が変わる（描く。saikyo/2011/ の sheet-tab（light-520）） |
| 1728 | `.mj-saikyo-n-picker:focus-visible, .mj-saikyo-n-sheet-done:focus-visible, .mj-saikyo-n-sheet-item:focus-visible` | `outline-offset: 2px` | 残す | 外すと outline-offset が変わる（描く。saikyo/2011/ の sheet-tab（light-520）） |
| 1732 | `.mj-saikyo-n-sheet-done` | `min-width: 44px` | 残す | 外すと button.mj-saikyo-n-sheet-done のmin-inline-sizeが変わる（saikyo/2011/ の load-early（light-520）） |
| 1733 | `.mj-saikyo-n-sheet-done` | `min-height: 44px` | 残す | 外すと button.mj-saikyo-n-sheet-done のmin-block-sizeが変わる（saikyo/2011/ の load-early（light-520）） |
| 1734 | `.mj-saikyo-n-sheet-done` | `padding: 0 4px` | 残す | 外すと button.mj-saikyo-n-sheet-done のpadding-block-endが変わる（saikyo/2011/ の load-early（light-520）） |
| 1735 | `.mj-saikyo-n-sheet-done` | `border: 0` | 残す | 外すと button.mj-saikyo-n-sheet-done のborder-block-end-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1736 | `.mj-saikyo-n-sheet-done` | `background: none` | 残す | 外すと background-color が変わる（描く。saikyo/2011/ の load-early（light-520）） |
| 1737 | `.mj-saikyo-n-sheet-done` | `color: var(--mj-n-accent)` | 残す | 外すと button.mj-saikyo-n-sheet-done のborder-block-end-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1738 | `.mj-saikyo-n-sheet-done` | `font-size: 1rem` | 消す | `button, input, …`（259 行）の font-size: inherit で親の 1rem を受けるので同じ値。全ての状態で計算値が変わらない |
| 1739 | `.mj-saikyo-n-sheet-done` | `font-weight: 700` | 残す | 外すと font-weight が変わる（描く。saikyo/2011/ の load-early（light-520）） |
| 1744 | `.mj-saikyo-n-sheet-list` | `margin: 0` | 残す | 外すと ul.mj-saikyo-n-sheet-list のmargin-block-endが変わる（saikyo/2011/ の load-early（light-520）） |
| 1745 | `.mj-saikyo-n-sheet-list` | `padding: 0` | 残す | 外すと ul.mj-saikyo-n-sheet-list のpadding-inline-startが変わる（saikyo/2011/ の load-early（light-520）） |
| 1746 | `.mj-saikyo-n-sheet-list` | `overflow: hidden` | 残す | 外すと ul.mj-saikyo-n-sheet-list のoverflow-blockが変わる（saikyo/2011/ の load-early（light-520）） |
| 1747 | `.mj-saikyo-n-sheet-list` | `border-radius: 12px` | 残す | 外すと ul.mj-saikyo-n-sheet-list のborder-bottom-left-radiusが変わる（saikyo/2011/ の load-early（light-520）） |
| 1748 | `.mj-saikyo-n-sheet-list` | `background: var(--mj-n-surface)` | 残す | 外すと background-color が変わる（描く。saikyo/2011/ の load-early（light-520）） |
| 1749 | `.mj-saikyo-n-sheet-list` | `list-style: none` | 残す | 外すと ul.mj-saikyo-n-sheet-list のlist-style-typeが変わる（saikyo/2011/ の load-early（light-520）） |
| 1753 | `.mj-saikyo-n-sheet-list > li + li` | `border-top: 1px solid var(--mj-n-line)` | 残す | 外すと li のborder-block-start-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1757 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item` | `display: flex` | 残す | 外すと a.mj-saikyo-n-sheet-item の位置・大きさが変わる（saikyo/2011/ の sheet-open（light-520）） |
| 1758 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item` | `align-items: center` | 残す | 外すと a.mj-saikyo-n-sheet-item の位置・大きさが変わる（saikyo/2011/ の sheet-open（light-520）） |
| 1759 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item` | `min-height: 44px` | 残す | 外すと a.mj-saikyo-n-sheet-item のmin-block-sizeが変わる（saikyo/2011/ の load-early（light-520）） |
| 1760 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item` | `padding: 0 16px` | 残す | 外すと a.mj-saikyo-n-sheet-item のpadding-inline-endが変わる（saikyo/2011/ の load-early（light-520）） |
| 1761 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item` | `color: var(--mj-n-text)` | 残す | 外すと a.mj-saikyo-n-sheet-item のborder-block-end-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1762 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item` | `text-decoration: none` | 残す | 外すと a.mj-saikyo-n-sheet-item のtext-decorationが変わる（saikyo/2011/ の load-early（light-520）） |
| 1766 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item[aria-current="page"]` | `color: var(--mj-n-accent)` | 残す | 外すと a.mj-saikyo-n-sheet-item のborder-block-end-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1767 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item[aria-current="page"]` | `font-weight: 700` | 残す | 外すと a.mj-saikyo-n-sheet-item の位置・大きさが変わる（saikyo/2011/ の sheet-open（light-520）） |
| 1771 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-item:active` | `background: var(--mj-n-pressed)` | 残す | 押したときの地（:active。年度のシートの行を押している間） |
| 1810 | `.mj-saikyo-n-title` | `margin: 0` | 残す | 外すと h2.mj-saikyo-n-title のmargin-block-endが変わる（saikyo/2011/ の load-early（light-520）） |
| 1811 | `.mj-saikyo-n-title` | `font-size: 1rem` | 残す | 外すと h2.mj-saikyo-n-title の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1812 | `.mj-saikyo-n-title` | `font-weight: 700` | 残す | 外すと h2.mj-saikyo-n-title のfont-weightが変わる（saikyo/2011/ の load-early（light-520）） |
| 1816 | `.mj-saikyo-n-title-link` | `display: flex` | 残す | 外すと a.mj-saikyo-n-title-link の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1817 | `.mj-saikyo-n-title-link` | `align-items: center` | 残す | 外すと、効きが同じ CSS 同士の撮り直し（3 回）では出ない画素の違い（角丸のふち・1〜32 画素）が出たページで、この性質の計算値が変わる。違いは出たり出なかったりして、同じページで計算値が変わる 5 つの宣言のどれによるかは切り分けられないので、5 つとも戻した（撮り比べで消してから戻した。経過「撮り比べ」） |
| 1818 | `.mj-saikyo-n-title-link` | `gap: 0 8px` | 残す | 外すと a.mj-saikyo-n-title-link のcolumn-gapが変わる（saikyo/2011/ の load-early（light-520）） |
| 1819 | `.mj-saikyo-n-title-link` | `min-height: 44px` | 残す | 外すと a.mj-saikyo-n-title-link のmin-block-sizeが変わる（saikyo/2011/ の load-early（light-520）） |
| 1820 | `.mj-saikyo-n-title-link` | `padding: 12px 16px` | 残す | 外すと a.mj-saikyo-n-title-link の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1821 | `.mj-saikyo-n-title-link` | `text-decoration: none` | 残す | 外すと a.mj-saikyo-n-title-link のtext-decorationが変わる（saikyo/2011/ の load-early（light-520）） |
| 1825 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-title-link` | `color: var(--mj-n-text)` | 残す | 外すと a.mj-saikyo-n-title-link のborder-block-end-colorが変わる（saikyo/2011/ の load-early（light-520）） |
| 1829 | `.mj-saikyo-n-title-body` | `flex: 1 1 auto` | 残す | 外すと span.mj-saikyo-n-title-body の位置・大きさが変わる（saikyo/2011/ の load-early（light-520）） |
| 1830 | `.mj-saikyo-n-title-body` | `min-width: 0` | 残す | 外すと span.mj-saikyo-n-title-body のmin-inline-sizeが変わる（saikyo/2011/ の load-early（light-520）） |
| 1831 | `.mj-saikyo-n-title-body` | `overflow-wrap: anywhere` | 残す | 外すと span.mj-saikyo-n-title-body のoverflow-wrapが変わる（saikyo/2011/ の load-early（light-520）） |
| 2052 | `.mj-saikyo-n-results` | `margin-top: 16px` | 残す | 外すと div.mj-saikyo-n-results のmargin-block-startが変わる（saikyo/vs/ の load-early（light-390）） |
| 2056 | `.mj-saikyo-n-toggle` | `flex: 0 0 auto` | 残す | 幅が足りないとき（字の拡大・狭い幅）に縮ませない（見本の幅では縮まない） |
| 2057 | `.mj-saikyo-n-toggle` | `width: 14px` | 残す | 外すと span.mj-saikyo-n-toggle の位置・大きさが変わる（title/?q=<選手> の load-early（light-390）） |
| 2058 | `.mj-saikyo-n-toggle` | `height: 8px` | 残す | 外すと span.mj-saikyo-n-toggle の位置・大きさが変わる（title/?q=<選手> の load-early（light-390）） |
| 2059 | `.mj-saikyo-n-toggle` | `background: var(--mj-n-muted)` | 残す | 外すと background-color が変わる（描く。title/?q=<選手> の load-early（light-390）） |
| 2060 | `.mj-saikyo-n-toggle` | `-webkit-mask: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000…` | 確かめられない | A4 と同じ（Chromium では同じ規則の `mask` が上書きする） |
| 2061 | `.mj-saikyo-n-toggle` | `mask: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000…` | 残す | 外すと span.mj-saikyo-n-toggle のmask-imageが変わる（title/?q=<選手> の load-early（light-390）） |
| 2098 | `.mj-saikyo-n-suggest` | `margin-top: 8px` | 残す | 外すと ol.mj-saikyo-n-match.mj-saikyo-n-rows.mj-saikyo-n-champions.mj-saikyo-n-suggest のmargin-block-startが変わる（saikyo/vs/ の load-early（light-390）） |
| 2099 | `.mj-saikyo-n-suggest` | `border: 1px solid var(--mj-n-accent)` | 残す | 外すと ol.mj-saikyo-n-match.mj-saikyo-n-rows.mj-saikyo-n-champions.mj-saikyo-n-suggest のborder-block-end-colorが変わる（saikyo/vs/ の load-early（light-390）） |
| 2100 | `.mj-saikyo-n-suggest` | `box-shadow: 0 6px 16px rgba(0, 0, 0, 0.16)` | 残す | 外すと box-shadow が変わる（描く。saikyo/vs/ の load-early（light-390）） |
| 2105 | `.mj-saikyo-n-vs .mj-saikyo-n-row` | `padding-top: 8px` | 残す | 外すと a.mj-saikyo-n-row.mj-saikyo-n-row-link のpadding-block-startが変わる（saikyo/vs/ の load-early（light-390）） |
| 2106 | `.mj-saikyo-n-vs .mj-saikyo-n-row` | `padding-bottom: 8px` | 残す | 外すと a.mj-saikyo-n-row.mj-saikyo-n-row-link のpadding-block-endが変わる（saikyo/vs/ の load-early（light-390）） |
| 2111 | `.mj-saikyo-n-unit` | `display: inline-block` | 残す | 外すと span.mj-saikyo-n-unit の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2112 | `.mj-saikyo-n-unit` | `max-width: 100%` | 残す | 外すと span.mj-saikyo-n-unit のmax-inline-sizeが変わる（saikyo/vs/ の load-early（light-390）） |
| 2117 | `.mj-saikyo-n-pair` | `display: flex` | 残す | 外すと span.mj-saikyo-n-pair の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2118 | `.mj-saikyo-n-pair` | `flex: 0 0 auto` | 残す | 幅が足りないとき（字の拡大・狭い幅）に縮ませない（見本の幅では縮まない） |
| 2119 | `.mj-saikyo-n-pair` | `gap: 4px` | 残す | 外すと span.mj-saikyo-n-pair の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2141 | `.mj-saikyo-n-vs-cards` | `display: grid` | 残す | 外すと div.mj-saikyo-n-vs-cards の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2142 | `.mj-saikyo-n-vs-cards` | `grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr)` | 残す | 外すと div.mj-saikyo-n-vs-cards の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2143 | `.mj-saikyo-n-vs-cards` | `align-items: stretch` | 残す | 外すと、効きが同じ CSS 同士の撮り直し（3 回）では出ない画素の違い（角丸のふち・1〜32 画素）が出たページで、この性質の計算値が変わる。違いは出たり出なかったりして、同じページで計算値が変わる 5 つの宣言のどれによるかは切り分けられないので、5 つとも戻した（撮り比べで消してから戻した。経過「撮り比べ」） |
| 2144 | `.mj-saikyo-n-vs-cards` | `gap: 8px` | 残す | 外すと div.mj-saikyo-n-vs-cards のcolumn-gapが変わる（saikyo/vs/ の load-early（light-390）） |
| 2148 | `.mj-saikyo-n-vs-card` | `position: relative` | 残す | 外すと div.mj-saikyo-n-vs-card のbottomが変わる（saikyo/vs/ の load-early（light-390）） |
| 2149 | `.mj-saikyo-n-vs-card` | `display: flex` | 残す | 外すと div.mj-saikyo-n-vs-card のdisplayが変わる（saikyo/vs/ の load-early（light-390）） |
| 2150 | `.mj-saikyo-n-vs-card` | `align-items: center` | 残す | 外すと div.mj-saikyo-n-vs-card のalign-itemsが変わる（saikyo/vs/ の load-early（light-390）） |
| 2151 | `.mj-saikyo-n-vs-card` | `justify-content: center` | 残す | 外すと div.mj-saikyo-n-vs-card.is-picked のjustify-contentが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2152 | `.mj-saikyo-n-vs-card` | `min-width: 0` | 残す | 外すと div.mj-saikyo-n-vs-card のmin-inline-sizeが変わる（saikyo/vs/ の load-early（light-390）） |
| 2153 | `.mj-saikyo-n-vs-card` | `min-height: 128px` | 残す | 外すと div.mj-saikyo-n-vs-card の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2154 | `.mj-saikyo-n-vs-card` | `padding: 12px 8px` | 残す | 外すと div.mj-saikyo-n-vs-card のpadding-block-endが変わる（saikyo/vs/ の load-early（light-390）） |
| 2155 | `.mj-saikyo-n-vs-card` | `border-radius: 12px` | 残す | 外すと div.mj-saikyo-n-vs-card のborder-bottom-left-radiusが変わる（saikyo/vs/ の load-early（light-390）） |
| 2156 | `.mj-saikyo-n-vs-card` | `background: var(--mj-n-surface)` | 残す | 外すと background-color が変わる（描く。saikyo/vs/ の load-early（light-390）） |
| 2160 | `.mj-saikyo-n-vs-input` | `width: 100%` | 残す | 外すと input.mj-saikyo-n-vs-input の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2161 | `.mj-saikyo-n-vs-input` | `min-width: 0` | 残す | 外すと input.mj-saikyo-n-vs-input のmin-inline-sizeが変わる（saikyo/vs/ の load-early（light-390）） |
| 2162 | `.mj-saikyo-n-vs-input` | `min-height: 44px` | 残す | 外すと input.mj-saikyo-n-vs-input の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2163 | `.mj-saikyo-n-vs-input` | `padding: 0 12px 0 36px` | 残す | 外すと input.mj-saikyo-n-vs-input のpadding-block-endが変わる（saikyo/vs/ の load-early（light-390）） |
| 2164 | `.mj-saikyo-n-vs-input` | `border: 0` | 残す | 外すと input.mj-saikyo-n-vs-input のborder-block-end-colorが変わる（saikyo/vs/ の load-early（light-390）） |
| 2165 | `.mj-saikyo-n-vs-input` | `border-radius: 10px` | 残す | 外すと input.mj-saikyo-n-vs-input のborder-bottom-left-radiusが変わる（saikyo/vs/ の load-early（light-390）） |
| 2169 | `.mj-saikyo-n-vs-input` | `background: var(--mj-n-groove) url("data:image/svg+xml,%3csvg xmlns='htt…` | 残す | 外すと input.mj-saikyo-n-vs-input のbackground-colorが変わる（saikyo/vs/ の load-early（light-390）） |
| 2170 | `.mj-saikyo-n-vs-input` | `color: var(--mj-n-text)` | 残す | 外すと input.mj-saikyo-n-vs-input のborder-block-end-colorが変わる（saikyo/vs/ の load-early（light-390）） |
| 2171 | `.mj-saikyo-n-vs-input` | `font-size: 16px` | 確かめられない | 16px は「iOS で入力時に拡大されないように」の固定値。Chromium では親から 16px を受けて計算値が同じだが、iOS の拡大は Chromium で確かめられないので残す |
| 2178 | `.mj-saikyo-n-vs-input` | `background-color: #2c2c2e` | 残す | 外すと background-color が変わる（描く。saikyo/vs/ の load-early（dark-520）） |
| 2179 | `.mj-saikyo-n-vs-input` | `background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000…` | 残す | 外すと background-image が変わる（描く。saikyo/vs/ の load-early（dark-520）） |
| 2184 | `.mj-saikyo-n-vs-input::placeholder` | `color: var(--mj-n-muted)` | 残す | 外すと input.mj-saikyo-n-vs-input::placeholder のborder-block-end-colorが変わる（saikyo/vs/ の load-early（light-390）） |
| 2185 | `.mj-saikyo-n-vs-input::placeholder` | `opacity: 1` | 確かめられない | Chromium の placeholder は opacity 1 のままで計算値が同じ。placeholder を薄くする Firefox などを確かめられないので残す |
| 2189 | `.mj-saikyo-n-vs-input:focus-visible` | `outline: 2px solid var(--mj-n-navy)` | 残す | 外すと outline-color・outline-style・outline-width が変わる（描く。saikyo/vs/ の search-focus（light-390）） |
| 2190 | `.mj-saikyo-n-vs-input:focus-visible` | `outline-offset: 1px` | 残す | 外すと outline-offset が変わる（描く。saikyo/vs/ の search-focus（light-390）） |
| 2196 | `.mj-saikyo-n-vs-card .mj-houou-clear` | `position: absolute` | 残す | 外すと button.mj-houou-clear の位置・大きさが変わる（saikyo/vs/ の search-typed（light-390）） |
| 2197 | `.mj-saikyo-n-vs-card .mj-houou-clear` | `top: 50%` | 残す | 外すと button.mj-houou-clear のinset-block-startが変わる（saikyo/vs/ の load-early（light-390）） |
| 2198 | `.mj-saikyo-n-vs-card .mj-houou-clear` | `right: 8px` | 残す | 外すと button.mj-houou-clear のinset-inline-endが変わる（saikyo/vs/ の load-early（light-390）） |
| 2199 | `.mj-saikyo-n-vs-card .mj-houou-clear` | `transform: translateY(-50%)` | 残す | 外すと button.mj-houou-clear の位置・大きさが変わる（saikyo/vs/ の search-typed（light-390）） |
| 2203 | `.mj-saikyo-n-vs-input:not(:placeholder-shown)` | `padding-right: 44px` | 残す | 外すと input.mj-saikyo-n-vs-input のpadding-inline-endが変わる（saikyo/vs/ の search-typed（light-390）） |
| 2208 | `.mj-saikyo-n-vs-input:disabled` | `opacity: 0.5` | 残す | 外すと opacity が変わる（描く。saikyo/vs/ の load-early（light-390）） |
| 2212 | `.mj-saikyo-n-vs-mark` | `display: flex` | 残す | 外すと span.mj-saikyo-n-vs-mark のdisplayが変わる（saikyo/vs/ の load-early（light-390）） |
| 2213 | `.mj-saikyo-n-vs-mark` | `align-self: center` | 残す | 外すと span.mj-saikyo-n-vs-mark の位置・大きさが変わる（saikyo/vs/ の load-early（light-390）） |
| 2214 | `.mj-saikyo-n-vs-mark` | `color: var(--mj-n-text)` | 消す | カードの字の色と同じ値を親から受ける。全ての状態で計算値が変わらない（コメントは規則の上に移した） |
| 2219 | `.mj-saikyo-n-vs-picked` | `display: flex` | 残す | 外すと div.mj-saikyo-n-vs-picked の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2220 | `.mj-saikyo-n-vs-picked` | `flex-direction: column` | 残す | 外すと div.mj-saikyo-n-vs-picked の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2221 | `.mj-saikyo-n-vs-picked` | `align-items: center` | 残す | 外すと div.mj-saikyo-n-vs-picked のalign-itemsが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2222 | `.mj-saikyo-n-vs-picked` | `gap: 6px` | 残す | 外すと div.mj-saikyo-n-vs-picked の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2223 | `.mj-saikyo-n-vs-picked` | `min-width: 0` | 残す | 外すと div.mj-saikyo-n-vs-picked のmin-inline-sizeが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2224 | `.mj-saikyo-n-vs-picked` | `text-align: center` | 残す | 外すと div.mj-saikyo-n-vs-picked のtext-alignが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2228 | `.mj-saikyo-n-vs-name` | `font-weight: 700` | 残す | 外すと font-weight が変わる（描く。saikyo/vs/ の search-picked（light-390）） |
| 2229 | `.mj-saikyo-n-vs-name` | `overflow-wrap: anywhere` | 残す | 長い名前・狭い幅で折り返しを決める（見本の名前では折り返さない） |
| 2233 | `.mj-saikyo-n-vs-change` | `min-height: 44px` | 残す | 外すと button.mj-saikyo-n-vs-change の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2234 | `.mj-saikyo-n-vs-change` | `margin: -8px 0 -12px` | 残す | 外すと button.mj-saikyo-n-vs-change の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2235 | `.mj-saikyo-n-vs-change` | `padding: 0 12px` | 残す | 外すと button.mj-saikyo-n-vs-change の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2236 | `.mj-saikyo-n-vs-change` | `border: 0` | 残す | 外すと button.mj-saikyo-n-vs-change の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2237 | `.mj-saikyo-n-vs-change` | `background: none` | 残す | 外すと background-color が変わる（描く。saikyo/vs/ の search-picked（light-390）） |
| 2238 | `.mj-saikyo-n-vs-change` | `color: var(--mj-n-navy)` | 残す | 外すと button.mj-saikyo-n-vs-change のborder-block-end-colorが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2239 | `.mj-saikyo-n-vs-change` | `font-size: 0.8125rem` | 残す | 外すと button.mj-saikyo-n-vs-change の位置・大きさが変わる（saikyo/vs/ の search-picked（light-390）） |
| 2243 | `.mj-saikyo-n-vs-change:focus-visible` | `outline: 2px solid var(--mj-n-navy)` | 残す | 外すと outline-color・outline-style・outline-width が変わる（描く。saikyo/vs/ の vs-change-esc（light-390）） |
| 2244 | `.mj-saikyo-n-vs-change:focus-visible` | `outline-offset: -4px` | 残す | 外すと outline-offset が変わる（描く。saikyo/vs/ の vs-change-esc（light-390）） |
| 2250 | `.mj-saikyo-n-vs` | `--mj-vs-right: #c62828` | 残す | 外すと div.mj-saikyo.mj-saikyo-n-vs の--mj-vs-rightが変わる（saikyo/vs/ の load-early（light-390）） |
| 2255 | `.mj-saikyo-n-vs` | `--mj-vs-right: #ff8a80` | 残す | 外すと div.mj-saikyo.mj-saikyo-n-vs の--mj-vs-rightが変わる（saikyo/vs/ の load-early（dark-520）） |
| 2260 | `.mj-saikyo-n-vs-box` | `padding: 16px` | 残す | 外すと div.mj-saikyo-n-match.mj-saikyo-n-vs-box の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2265 | `.mj-saikyo-n-vs-names` | `display: grid` | 残す | 外すと div.mj-saikyo-n-vs-names のdisplayが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2266 | `.mj-saikyo-n-vs-names` | `grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr)` | 残す | 外すと div.mj-saikyo-n-vs-names の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2267 | `.mj-saikyo-n-vs-names` | `align-items: baseline` | 残す | 外すと div.mj-saikyo-n-vs-names のalign-itemsが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2268 | `.mj-saikyo-n-vs-names` | `gap: 8px` | 残す | 外すと div.mj-saikyo-n-vs-names のcolumn-gapが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2269 | `.mj-saikyo-n-vs-names` | `font-weight: 700` | 残す | 外すと div.mj-saikyo-n-vs-names のfont-weightが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2273 | `.mj-saikyo-n-vs-tabled` | `color: var(--mj-n-muted)` | 残す | 外すと span.mj-saikyo-n-vs-tabled のborder-block-end-colorが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2274 | `.mj-saikyo-n-vs-tabled` | `font-size: 0.8125rem` | 残す | 外すと span.mj-saikyo-n-vs-tabled の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2275 | `.mj-saikyo-n-vs-tabled` | `font-weight: 400` | 残す | 外すと font-weight が変わる（描く。saikyo/vs/ の vs-both（light-390）） |
| 2276 | `.mj-saikyo-n-vs-tabled` | `white-space: nowrap` | 残す | 長い名前・狭い幅で折り返しを決める（見本の名前では折り返さない） |
| 2280 | `.mj-saikyo-n-vs-who` | `min-width: 0` | 残す | 外すと span.mj-saikyo-n-vs-who.is-win のmin-inline-sizeが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2281 | `.mj-saikyo-n-vs-who` | `overflow-wrap: anywhere` | 残す | 長い名前・狭い幅で折り返しを決める（見本の名前では折り返さない） |
| 2285 | `.mj-saikyo-n-vs-who.is-loss` | `text-align: right` | 残す | 外すと span.mj-saikyo-n-vs-who.is-loss の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2289 | `.mj-saikyo-n-vs-who::before` | `content: ""` | 残す | 外すと span.mj-saikyo-n-vs-who.is-win の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2290 | `.mj-saikyo-n-vs-who::before` | `display: inline-block` | 残す | 外すと span.mj-saikyo-n-vs-who.is-win の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2291 | `.mj-saikyo-n-vs-who::before` | `width: 10px` | 残す | 外すと span.mj-saikyo-n-vs-who.is-win の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2292 | `.mj-saikyo-n-vs-who::before` | `height: 10px` | 残す | 外すと span.mj-saikyo-n-vs-who.is-win::before のblock-sizeが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2293 | `.mj-saikyo-n-vs-who::before` | `margin-right: 6px` | 残す | 外すと span.mj-saikyo-n-vs-who.is-win の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2294 | `.mj-saikyo-n-vs-who::before` | `border-radius: 50%` | 残す | 外すと span.mj-saikyo-n-vs-who.is-win::before のborder-bottom-left-radiusが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2295 | `.mj-saikyo-n-vs-who::before` | `background: var(--mj-n-navy)` | 残す | 外すと background-color が変わる（描く。saikyo/vs/ の vs-both（light-390）） |
| 2299 | `.mj-saikyo-n-vs-who.is-loss::before` | `background: var(--mj-vs-right)` | 残す | 外すと background-color が変わる（描く。saikyo/vs/ の vs-both（light-390）） |
| 2303 | `.mj-saikyo-n-vs-bar` | `display: flex` | 残す | 外すと div.mj-saikyo-n-vs-bar のdisplayが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2304 | `.mj-saikyo-n-vs-bar` | `gap: 2px` | 残す | 外すと div.mj-saikyo-n-vs-bar のcolumn-gapが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2305 | `.mj-saikyo-n-vs-bar` | `height: 12px` | 残す | 外すと div.mj-saikyo-n-vs-bar の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2306 | `.mj-saikyo-n-vs-bar` | `margin: 12px 0 8px` | 残す | 外すと div.mj-saikyo-n-vs-bar の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2307 | `.mj-saikyo-n-vs-bar` | `overflow: hidden` | 残す | 外すと div.mj-saikyo-n-vs-bar のoverflow-blockが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2308 | `.mj-saikyo-n-vs-bar` | `border-radius: 6px` | 残す | 外すと div.mj-saikyo-n-vs-bar のborder-bottom-left-radiusが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2313 | `.mj-saikyo-n-vs-seg` | `flex: 0 1 0` | 残す | 外すと、効きが同じ CSS 同士の撮り直し（3 回）では出ない画素の違い（角丸のふち・1〜32 画素）が出たページで、この性質の計算値が変わる。違いは出たり出なかったりして、同じページで計算値が変わる 5 つの宣言のどれによるかは切り分けられないので、5 つとも戻した（撮り比べで消してから戻した。経過「撮り比べ」） |
| 2314 | `.mj-saikyo-n-vs-seg` | `min-width: 4px` | 残す | 外すと span.mj-saikyo-n-vs-seg.is-win のmin-inline-sizeが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2318 | `.mj-saikyo-n-vs-seg.is-win` | `background: var(--mj-n-navy)` | 残す | 外すと background-color が変わる（描く。saikyo/vs/ の vs-both（light-390）） |
| 2322 | `.mj-saikyo-n-vs-seg.is-draw` | `background: var(--mj-n-avatar)` | 残す | 外すと background-color が変わる（描く。saikyo/vs/ の vs-both（light-390）） |
| 2326 | `.mj-saikyo-n-vs-seg.is-loss` | `background: var(--mj-vs-right)` | 残す | 外すと background-color が変わる（描く。saikyo/vs/?name=<選手>,<選手> の load-early（light-390）） |
| 2330 | `.mj-saikyo-n-vs-counts` | `display: grid` | 残す | 外すと div.mj-saikyo-n-vs-counts のdisplayが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2331 | `.mj-saikyo-n-vs-counts` | `grid-template-columns: 1fr auto 1fr` | 残す | 外すと div.mj-saikyo-n-vs-counts の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2332 | `.mj-saikyo-n-vs-counts` | `gap: 8px` | 残す | 外すと div.mj-saikyo-n-vs-counts のcolumn-gapが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2333 | `.mj-saikyo-n-vs-counts` | `font-size: 0.8125rem` | 残す | 外すと div.mj-saikyo-n-vs-counts の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2334 | `.mj-saikyo-n-vs-counts` | `font-variant-numeric: tabular-nums` | 消す | `body, table`（412 行、tabular-nums）から同じ値を受ける。全ての状態で計算値が変わらない |
| 2338 | `.mj-saikyo-n-vs-counts > :nth-child(2)` | `color: var(--mj-n-muted)` | 残す | 外すと span のborder-block-end-colorが変わる（saikyo/vs/ の vs-both（light-390）） |
| 2342 | `.mj-saikyo-n-vs-counts > :last-child` | `text-align: right` | 残す | 外すと span の位置・大きさが変わる（saikyo/vs/ の vs-both（light-390）） |

#### 表C（#734 から入れた持ち越し）

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 3420〜3422 | `.mj-houou` | `--mj-houou-l / -m / -s` | 消す | 読まれない変数（`var()` で読む所が CSS・JS・HTML に無い）。外すと変数そのものの計算値だけが変わる。見出しのコメントの「（--mj-houou-l/m/s）」も消した |
| 3430 | `.mj-race:is(.mj-houou, .mj-houou-race)` | `--mj-race-l: 1.625rem` | 消す | 読まれない変数（`var()` で読む所が CSS・JS・HTML に無い）。外すと変数そのものの計算値だけが変わる。コメントの「字の3段」を「字の大きさ(--mj-race-m/s)」に直した |
| 5335 | `.mj-race:is(.mj-houou, .mj-houou-race)` | `--mj-race-soft: var(--mj-n-groove)` | 消す | 読まれない変数（`var()` で読む所が CSS・JS・HTML に無い）。外すと変数そのものの計算値だけが変わる |
| 5347 | `.mj-race.mj-houou-players` | `--mj-houou-shadow-pressed: none` | 消す | 読まれない変数（`var()` で読む所が CSS・JS・HTML に無い）。外すと変数そのものの計算値だけが変わる |
| 3461 | `.mj-houou-menu` | `gap: 10px` | 消す | 後の `.mj-houou-menu`（5417 行）が display: block にするので効かない（外すと gap の計算値だけ変わる）。上の見出し「トップのメニュー」も消した |
| 3470〜3472 | `.mj-houou .mj-houou-card:nth-child(2〜4)` | `animation-delay: 0.06s / 0.12s / 0.18s` | 消す | animation が無い（外すと animation-delay の計算値だけ変わる）。カードのコメントの「下の animation-delay はその名残…」も消した |
| 3631 | `.mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `flex: 1 1 0` | 残す | 外すと、効きが同じ CSS 同士の撮り直し（3 回）では出ない画素の違い（角丸のふち・1〜32 画素）が出たページで、この性質の計算値が変わる。違いは出たり出なかったりして、同じページで計算値が変わる 5 つの宣言のどれによるかは切り分けられないので、5 つとも戻した（撮り比べで消してから戻した。経過「撮り比べ」） |
| 3745〜3747 | `.mj-houou-term-left, .mj-houou-term-after` | `flex: 1 1 0 / align-items: center / min-width: max-content` | 消す | 後の規則（5714 行）が display: contents にして箱を作らない（外すとこの 3 つの計算値だけ変わる）。white-space: nowrap は子へ継ぐので残す |
| 3324 | `.mj-race-chip.has-img` | `color: transparent` | 消す | 後の `.mj-houou-race .mj-race-chip.has-img`（6476 行）が同じ値で勝つ。全ての状態で計算値が変わらない |
| 3395〜3397 | `.mj-race-play.hide` | `opacity: 0 / transform: scale(1.25) / pointer-events: none` | 消す | 再生ボタンは 4 つの race/ のページとも `.mj-houou-play-slot` の中にあり、`visibility: hidden`（6310 行）で見えず押せない。6311・6312 行の打ち消しと組で消し、外すと pointer-events（子へ継ぐ）の計算値だけ変わる |
| 6311〜6312 | `.mj-houou-play-slot .mj-race-play.hide` | `opacity: 1 / transform: none` | 消す | 上の 3395〜3396 行を打ち消すだけの宣言で、組で消すと計算値は変わらない。コメントの「動きは上の節と JS のまま」も消した |
| 3436 | `body の下の :is(.mj-houou, .mj-houou-race) .mj-race-title` | `height: auto` | 消す | height を決める宣言がほかに無い（SRV-56 で消した）。全ての状態で計算値が変わらない |
| 3440 | `:is(.mj-houou, .mj-houou-race) .mj-race-seg button` | `height: auto` | 消す | 同上 |
| 4329 | `.mj-houou-race .mj-race-nd` | `height: auto` | 消す | 同上 |
| 4349・4351 | `.mj-houou-race .mj-race-name` | `overflow: visible / text-overflow: clip` | 消す | overflow・text-overflow を決める宣言がほかに無い（既定値と同じ）。全ての状態で計算値が変わらない |
| 6433 | `.mj-houou-race .mj-race-seg button:active` | `transform: none` | 消す | 押したときに transform を付ける規則が無い（打ち消す相手が無い） |
| 6296 | `.mj-houou-race .mj-houou-play-slot .mj-race-play:active` | `transform: none` | 消す | 同上 |
| 6284・3384〜3386 | ``.mj-houou-race .mj-houou-play-slot .mj-race-play` と `.mj-race .mj-race-play`` | `position: static / left: 50% / top: 50% / z-index: 6` | 消す | position を absolute にする宣言がほかに無い（SRV-56 で消した）ので static のままで、left・top は効かない。z-index は flex の子なので効くが、題の行に重なる要素が無い（自己レビューの指摘で理由を直した）。外すと left・top・z-index の計算値だけ変わる |
| 3391・6290・6291 | ``.mj-race .mj-race-play` と `.mj-houou-race .mj-houou-play-slot .mj-race-play`` | `-webkit-backdrop-filter: blur(3px) / -webkit-backdrop-filter: none / backdrop-filter: none` | 消す | 3391 行のぼかしは 6290・6291 行が全てのブラウザで none に戻す。3 つとも消すと既定の none で、全ての状態で計算値が変わらない |
| 6292 | `.mj-houou-race .mj-houou-play-slot .mj-race-play` | `transition: none` | 消す | transition を付ける規則が無い（外すと transition-property が既定の all に戻るが時間は 0） |
| 3405・3407 | `@media (prefers-reduced-motion: reduce) の一覧` | `.mj-race .mj-race-seg button`・`.mj-race .mj-race-play`（transition: none） | 消す | この 2 つに transition を付ける規則が無い（一覧からセレクタを外した） |
| 3328 のコメント | `.mj-race-name small` | （コメント） | 直す | 「出場なし」は出さない（assets/league_race.js が出すのは「第n節まで」だけ）ので「「第n節まで」は、順位から外れた時に出す」にした |
| 2026・2031 | `.mj-saikyo-n-hit-toggle:active・:focus-visible` | （セレクタ） | 消す | HTML・JS・生成スクリプトに無いクラス。生きているセレクタとの一覧から外した |

### 撮り比べ

- 消したあと（dfd66c3e5b）と消す前の style.min.css を、同じページの `<style>` に A→B→A と入れ替えて比べた（swapcmp57.js。100 ページ × 10 条件〈明暗 × 4 幅・hover:none の 390・reduce の 1280〉× JS の状態、順に回した）。7,700 状態、エラー 0
- 計算値の違い（見本の 80 セレクタの要素）は、消した宣言の性質だけ: `.mj-houou-term-left`・`.mj-houou-term-after` の `min-width`（各 2,100 状態）、再生ボタン `.mj-race-play` の `left`・`transition-property`（870 状態）。ほかの性質・矩形の違いは 0
- 画素だけ違ったのは 202 状態。ページの全要素の計算値を比べると、違う性質は消した宣言の性質（`align-items`・`display`・`flex-basis`・`flex-grow`）と消した変数だけで、矩形の違いは 0
- 描画の揺れの確かめ: 効きが同じで文字列の違う CSS（消す前に効かない規則を 1 つ足したもの）と、変数を 1 つ足したもので、同じページを 3 回撮り比べた
  - 152 状態は同じ場所・同じ大きさで出た（描画の揺れ）
  - 50 状態（saikyo/vs/ の 2 人を選んだ状態・`?name=` の 2 人の組のカードの角丸のふち、wrcr/・jwrc/ の players/ のタブの 1〜2 画素、saikyo/2011/・2021/ の Tab 8 回の 1 画素）は、消したあとの CSS で撮り直すと出たり出なかったりし、効きが同じ CSS では 3 回とも出なかった。描画の揺れの条件（同じ CSS 同士の撮り直しでも出る）に当てはまらない
  - この 50 状態で計算値が変わっていた宣言は 5 つ（`.mj-saikyo-n-more` の `display: block`・`.mj-saikyo-n-title-link` の `align-items: center`・`.mj-saikyo-n-vs-cards` の `align-items: stretch`・`.mj-saikyo-n-vs-seg` の `flex: 0 1 0`・`.mj-houou-section-bar.is-tabs .mj-houou-seg-btn` の `flex: 1 1 0`）。違いが出たり出なかったりするので 1 つずつには切り分けず、5 つとも戻して「残す」にした（401d9c6265。全件の表も直した）
- 戻したあと: 画素の違いの出た 18 ページを 10 条件で撮り比べ直し（1,320 状態）、50 状態を出した 8 ページはもう 1 回（640 状態）。計算値の違いは 0、画素だけ違った状態はどれもページの全要素の計算値が同じで、効きが同じ CSS の撮り直しと同じ場所・同じ大きさ（saikyo/vs/ の Tab 20 回・入力の 1 画素など）だった（描画の揺れ）
- 戻したことで変わるのはこの 5 つの宣言だけで、ほかのページではこの 5 つの性質の計算値の違いは出ていなかったので、100 ページ全体は回し直していない

### テスト

- `python3 -m unittest discover -s scripts/tests`: 3,339 件 OK（skipped 1）。途中で `test_doc_selectors` が docs/notes/perf-baseline.md の `.mj-saikyo-n-hit-toggle` で落ち、「（消した）」を付けて直した（dfd66c3e5b）
- `node --test scripts/tests/js/*.test.js`: 195 件 pass

### origin/cloudflare の取り込み

- work/1214-sug（CHAT-1214-SUG-08 ほか）が cloudflare にマージされていた（style.css に `.mj-saikyo-n-suggest-item` まわりの 20 行、assets/saikyo.js の候補を assets/suggest.js へ）。`git merge --no-edit origin/cloudflare` は衝突なし（7656075523）。作り直した style.min.css は取り込んだものと同じ
- 取り込んだあとの木で、origin/cloudflare の style.min.css と取り込んだあとの style.min.css を撮り比べる（saikyo/vs/ の候補・画素の違いの出たページ・houou/・ouka/・wrcr/・jwrc/・title/ の 37 ページ × 10 条件）
- 結果: 3340 状態、違い 1455、エラー 0。
  - スタイルの違いが出たのは 1290 状態で、中身は消した宣言の計算値だけ（`.mj-houou-term-left`・`.mj-houou-term-after` の min-width 各 2100 件、`.mj-race-play` の left と transition-property 870 件）。取り込む前の撮り比べと同じ
  - 画素だけの違い 165 のうち 164 は全要素の計算値・位置が同じ（fullSame）。残る 1 件（light-520 の houou/leagues/ search-recent）は位置の違い 0、計算値の違いは消した変数 `--mj-race-l` だけ。search-recent は別の条件（dark-390、light-1280）で描画の揺れとしても出ている
  - 消した宣言のほかに見た目の変わるものは無かった

### 自己レビュー（1 回目）

新しい文脈のサブエージェントに、指示文・`git diff origin/cloudflare...HEAD`（ログを除く）・コード規約を渡した。要修正 0、提案 4。

| 指摘 | 扱い |
|---|---|
| 消した各宣言・コメント・docs の直し・style.min.css の一致（minify の出力と完全一致）・コード規約 | 問題なし（宣言ごとに HTML 831 件の body のクラス、JS のクラスの付け外し・setProperty、後の規則を確かめた） |
| 提案1: 再生ボタンの `z-index` は flex の子なので効く（重なる相手が無いので見た目は同じ）。表の理由が不正確 | 直した（ログの全件の表の理由のみ） |
| 提案2: padding を消したので `:root` の `--mj-saikyo-gutter`（style.css 1553 行）を読む所が無くなった。1546 行のコメント・docs/notes/saikyo-page-design.md 427 行も実物と合わない | 見送り（宣言は変えず、次の回へ。#734 にコメント） |
| 提案3: docs/notes/design.md の「flex・grid でない要素の `min-width`」は誤読されやすい | 見送り（決定の文言どおり。言い換えは次の回の候補として #734 にコメント） |
| 提案4: `.mj-houou .mj-houou-card` の `transition: none; animation: none`（5397〜5398 行）・5798 行の `animation: none` も打ち消す相手が無い。scripts/promo_video/saikyo/capture.mjs:123 が SRV-52 で消した `.mj-saikyo-n-hit-toggle` を探す | 見送り（範囲外。次の回の一覧に足して #734 にコメント） |

### マージ

- cloudflare が FCS-23・FCS-24（houou の文言、docs）で進んでいたので `git merge --no-edit origin/cloudflare` で取り込んだ（7ceab8cabf、衝突なし。style.css に変更なし、作り直した style.min.css は同じ）。unittest 3339 OK（skipped 1）、node --test 195 pass
- check-assets（run 49345158163、7ceab8cabf）が success。再 fetch して祖先を確かめ、`git push origin work/1214-srv:cloudflare`（06ffe78000..7ceab8cabf、2026-12-15 02:15 JST）
- 本番の style.min.css（`?r=` 付き、UA に mj-internal）の sha256 が作業ブランチのもの（e2a1ab85…）と一致した（02:16 JST）
- コメント: #734 issuecomment-7707540705、#528 issuecomment-7707541062（どちらも閉じない）
- 撮り比べ用に起こした http.server（8832・8833）は止めた

## 報告

- 状態: 完了（cloudflare へマージ済み、本番の style.min.css の一致を確認）
- ブランチ: work/1214-srv
- ログ: docs/logs/CHAT-1214-SRV-57.md
- 比較URL: https://github.com/retroeater/mj/compare/db5848b700...7ceab8cabf
- 確認用URL: https://ryoei.pro/saikyo/vs/ ・ https://ryoei.pro/houou/
- マージ: 2026-12-15 02:15 JST に cloudflare へ（7ceab8cabf）。本番の style.min.css の sha256 一致を 02:16 JST に確かめた
- issue: #734・#528 に結果をコメント（どちらも open のまま）
- 判断が必要なこと: docs/notes/design.md の「flex・grid でない要素の min-width」は誤読されやすい（レビューの提案3）。言い換えるなら、ガイド文の規則の変更として #492 の表（知見 → 選んだ層 → 理由）付きの指示が要る
- 未確認の項目: Chromium 以外のブラウザだけが読む宣言（`-webkit-mask`、placeholder の opacity、入力欄の font-size 16px など 4 件）は確かめられないので残した
- エラー: なし

結果の数は次のとおり。表A 8 件は消す 4・残す 3・確かめられない 1。表B 169 宣言は消す 4・残す 162・確かめられない 3。#734 から入れた分を含む表C 23 行は消す 21・残す 1・コメントを直す 1。消した宣言は計 29。全件の表は経過「分けた結果（全件）」。撮り比べで画素が変わった 5 宣言は消さずに残した（経過「撮り比べ」）。

撮り比べは、消した後の 100 ページ × 10 条件（7700 状態）と、取り込んだ後の木の 37 ページ × 10 条件（3340 状態）で、どちらもエラー 0。スタイルの違いは消した宣言の計算値（min-width・left・transition-property）だけで、画素だけの違いはすべて全要素の計算値・位置が同じか描画の揺れだった。

次の回に回すもの: 共通ナビの系統。範囲外で同じ性質の `:active` の `transform: none` 4 件と reduced-motion の並びの `.mj-race-round`、`.mj-houou .mj-houou-card` の `transition: none`・`animation: none` と同じ系統の `animation: none`。読まれなくなった `--mj-saikyo-gutter` とそれを指すコメント・docs/notes/saikyo-page-design.md。scripts/promo_video/saikyo/capture.mjs が消した `.mj-saikyo-n-hit-toggle` を指していること。いずれも #734 のコメントに書いた。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7ceab8ca）: https://github.com/retroeater/mj-logs/tree/main/guide/7ceab8ca

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ceab8ca/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ceab8ca/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ceab8ca/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ceab8ca/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ceab8ca/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ceab8ca/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/784153b4.md
