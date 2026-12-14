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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj db5848b7）: https://github.com/retroeater/mj-logs/tree/main/guide/db5848b7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/db5848b7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/db5848b7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/db5848b7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/db5848b7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/db5848b7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/db5848b7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a06857d1.md
