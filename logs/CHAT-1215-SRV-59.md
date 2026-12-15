# CHAT-1215-SRV-59

- 着手日時: 2026-12-15
- 対象issue: #734・#528
- ブランチ: work/1215-srv（origin/cloudflare から作った）
- 着手時HEAD: 473cd5f71f（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css の共通ナビの系統で、判定の「怪しい」宣言・規則を1件ずつ確かめ、効いていないものを消して cloudflare へマージする（系統ごとの4本目）
Chat-Ref: CHAT-1215-SRV-59
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1215-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1215-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-51 で「怪しい」とした宣言・規則（表A 276・表B 264）を、系統ごとに1件ずつ確かめて、効いていないものを消す。4本目は「共通ナビ」の系統（表A 怪しい 0・表B 怪しい 36）と、CHAT-1214-SRV-57 から #734 に移した次の回の分。あわせて、SRV-56 の決定で docs に足した一文の言い回しを直す。見た目は変えない。

### 決定（2026-12-13〜15、平野さん）

- SRV-54 の後の判断: 案A。「怪しい」540 件を系統ごとに1本ずつ確かめて消す。順は怪しいものの数の多い系統から（houou/ → race/ の土台 → saikyo/ → 共通ナビ → 残りはまとめる）。場所のはっきりしている残り（SRV-53 の別件、:root の `--bs-*` の変数3つ、`place-items: normal`、最強戦の残ったセレクタ）は、それぞれの系統の回に入れる
- 前提の訂正: 「古い系統のページは新サイトに移すときに書き直す」は誤り（#296 は 2026-12-09 に閉じ、今のサイトを新サイトにする方針。docs/decisions/site-review.md）。後で書き直すきっかけは無いので、今確かめて消す
- 系統ごとの指示のマージ: 案A。承認済みで出す。JS の状態ごとに撮り比べ、違いが出たらマージせずに止まる
- 撮り比べのノイズ（2026-12-14、SRV-55 の判断。#734 issuecomment-7676640967）: 案A。既知のノイズに「描画の揺れ」を足す。条件は「全要素の計算済みスタイルが同じで、同じ CSS 同士の撮り直しでも出る画素の違い」。条件に当てはまらない画素の違いが出たら、これまでどおり止まる。この決まりは SRV-56 で文書に足し済み
- 描画に効かない宣言（2026-12-14、SRV-56 の判断）: 案A。カスケードでは勝つが描画には効かない宣言（どこからも読まれない変数、flex・grid でない要素の `gap`・`flex`・`align-items`・`min-width`、アニメーションの無い要素の `animation-delay` など）も消す。撮り比べの止まる条件は「消した宣言の性質だけ計算値が変わり、ほかの性質の計算値は同じで、画素の違いが描画の揺れの範囲内なら止まらない」とする。この決まりは SRV-56・57 で文書に足し済み
- design.md の言い回し（2026-12-15、SRV-57 の判断。レビューの提案3）: 案A。docs/notes/design.md の「flex・grid でない要素の min-width」は誤読されやすい（`min-width` はふつうの要素にも効く）ので、実際に意味している条件（例: flex・grid の子でない要素の `min-width: 0` のように、その要素では何もしない指定）に言い換える。規則の変更なので、#492 の表（知見 → 選んだ層 → 理由）を報告に付ける

### 前提（チャット側。平野さんの決定ではない）

- 対象の正は SRV-51 のログの表A・表B の、系統が「共通ナビ」で確かさが「怪しい」の行。SRV-52〜57 の削除で行番号が動き、空になった規則もあるので、セレクタと宣言で探す
- あわせて、SRV-57 が #734 に移した次の回の分を入れる: 範囲外で同じ性質の `:active` の `transform: none` 4 件、reduced-motion の並びの `.mj-race-round`、`.mj-houou .mj-houou-card` の `transition: none`・`animation: none` と同じ系統の `animation: none`、読まれなくなった `--mj-saikyo-gutter` とそれを指すコメント・docs/notes/saikyo-page-design.md の記述、scripts/promo_video/saikyo/capture.mjs が消した `.mj-saikyo-n-hit-toggle` を指していること（今ある要素に向け直す。向け直し先が決まらなければ直さずに報告）。中身の正は #734 の SRV-57 のコメントと SRV-57 のログ
- design.md の言い回しは、SRV-56 で足した一文（撮り比べの止まる条件）の書き方だけを直す。条件の中身（消した性質だけ計算値が変わるときは止まらない）は変えない。docs/notes/design.md は4つのガイド文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）ではないので、承認済みのマージに含めてよい（要確認。4つのどれかを変える必要が出たら止まる）
- 「怪しい」の理由（SRV-51 のログの「限界」）を1件ずつ潰す。少なくとも次を見る
  - JS の状態: 共通ナビを載せた代表のページで、メニュー（ハンバーガー）を開く・閉じる、下位のメニューを開く、検索を開く、スクロールで帯が変わる、など。assets/nav.js・navbar.js を読んで状態を洗い出す。#734 から入れた race/・houou/・saikyo/ の分は、SRV-55〜57 と同じページと状態で確かめる
  - 幅: 390・800・1280 に加えて、SRV-51 で踏んでいない 481〜575 の区間（例: 520）
  - `@media (hover: none)` で効く宣言（指で触る端末）と、Chromium 以外のブラウザだけが読む宣言（`-webkit-backdrop-filter` など）。確かめられないものは消さずに残す
  - 見本の外のページ: 共通ナビの形はページの系統（番組の濃色・新サイト・旧サイト・r/ など）で違うので、系統ごとに1ページ以上を見る。表B（当たらない規則 36）は JS が作る要素・特定の系統にだけある要素を特に確かめる
- 確かめた結果は3つに分ける: 消す（どの状態でも効いていない）・残す（ある状態で効く。その状態を書く）・確かめられない（理由を書いて残す）
- 撮り比べ: 消す前と後で、当たるページを明暗 × 4つの幅 × 洗い出した JS の状態で、並列なしで撮る。画素と計算済みスタイルを比べる。既知のノイズは SRV-52 の指示の前提のもの（SRV-27 のログ、houou/players/ の検索欄のカーソル、SVG の乱数の id）と、決定の「描画の揺れ」
- 消した宣言・規則を指すコメントは、実物に合わせて直すか消す。レビューで出た要修正がコメントの食い違いだけなら、直して docs/notes/self-review.md「収束」の上限の内で再レビューしてよい。上限に達した時点で残る指摘がコメントの食い違いだけなら、直さずに #734 に移してマージしてよい（未レビューの直しは入れない）。宣言・規則の変更が要る指摘が出たら、直さずに止まる（SRV-54 と同じ）
- style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み

## 手順

1. 作業ブランチを用意する。対象の行が実物にあるかを確かめ、件数をログに書く。未マージの work/ ブランチのうち、対象の規則を変えているものを確かめる。#734・#528 に着手中のコメントを書く。
2. 1件ずつ確かめ、表（行番号・セレクタ・宣言・結果〈消す・残す・確かめられない〉・理由〈残すときは効く状態〉）をログに全件で書く。「消す」を消し、コメントを直し、style.min.css を作り直す。撮り比べる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。docs/decisions の分野のファイル（SRV-52〜57 の決定を書いたファイル）に、この指示の決定を `## 2026-12-15（CHAT-1215-SRV-59）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 「消す」が本当にどの状態でも効いていないか・「残す」の理由が実物に合うか・コメントが実物に合うか・受け持ちの外の変更）。前提のとおりに扱う。マージできるときは、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージし、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（どちらも閉じない）。`## 報告` に、次の回（残りの系統をまとめた回）に回したものと、design.md の言い回しの #492 の表を書く。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
- 対象の件数が SRV-51 のログと大きく食い違う（見込み: 表A 怪しい 0・表B 怪しい 36。SRV-52〜57 で消えた・動いたもの以外のずれが ±5 を超える）
- 撮り比べで、既知のノイズ（描画の揺れを含む）のほかに画素か計算済みスタイルの違いが出た。ただし決定の「描画に効かない宣言」を消したときの、その性質だけの計算値の違いは除く（マージせずに止まる）
- 未マージの work/ ブランチが、この指示で消す同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 4つのガイド文書のどれかを変える必要が出た
- テストが落ちた。レビューで、宣言・規則の変更が要る要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確かめた表の全件、#734 から入れた分の結果、消した数・残した数・確かめられない数、撮り比べの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-SRV-59.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示文の最後の行がログの `## 指示` の末尾と一致した
- 同じ Chat-Ref のコミットは無い（`git log --all --grep=CHAT-1215-SRV-59` は 0 件）。`SRV` は既存の系統の続き
- #734・#528 は open。どちらにも他のセッションの着手中のコメントは無い
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 着手中のコメント: #734 issuecomment-7715716156、#528 issuecomment-7715716423
- ブランチ: work/1215-srv はローカルにもリモートにも無かったので、`git checkout -b work/1215-srv origin/cloudflare` で作った（473cd5f71f）
- 未マージで style.css を変えるブランチは work/1204-prp-nenpyo だけ（`.mj-pro-timeline` などを 47 行足すだけで、今回の対象の規則は変えない）。nav.js・navbar.js・top_ask.js・capture.mjs・design.md・saikyo-page-design.md を変える未マージのブランチは無い

### 件数

- SRV-51 のログの「共通ナビ」で「怪しい」の行は表B 36（表A 0）。見込みのとおり
- 今の style.css で 36 規則とも見つかり、宣言の数も同じ（計 119 宣言、ずれ 0）。`.mj-houou-ask-message.is-closed` は 2 行（明と暗の @media）あり、SRV-51 の行番号の順で当てた
- #734 から入れた分: `:active` の `transform: none` 4、reduce の並びの `.mj-race-round`、`.mj-houou .mj-houou-card` の `transition: none`・`animation: none`、`.mj-houou-trend-plot` の `animation: none`、`--mj-saikyo-gutter`、capture.mjs

### 調べ方

- 前の回（SRV-57）の解析（宣言ごとにカスケードで勝つ要素があるか）と、宣言を CSSOM から外して当たる要素と子孫の全性質の計算値・矩形・直下の文字の矩形を比べる確かめを、共通ナビの状態に広げた
- ページ: ナビの形の系統ごとに 1 ページ以上（トップ・houou/・ouka/・jwrc/・wrcr/・pro/ と個別・log/・calendar/・about/・辞書・牌効率・良栄の成績 2・r/・saikyo/ の新旧と卓・vs/・title/ と回・live/ と回・wayhome/・exam/ と動画の回・mtsuku/・study/・404）と、#734 の分の houou/・ouka/・jwrc/・wrcr/ 系 15 ページの計 44 ページ。条件は 11（明暗 × 390・520・800・1280、hover:none の 390、reduce の 1280、print の 1280）
- ナビの状態（assets/nav.js・navbar.js・top_ask.js を読んで洗い出した）: ≡ のシートを開く・Tab で中を回る・✕ にフォーカス・Esc で閉じる、AI 検索の欄を開く（top_ask.js を読む前と後）・打つ（候補）・注意書きを開く・送る（考え中）・答え（前置き・注・データの日付・出典のリンク・選手のカード 7 枚と「ほか N件」・押して開く・リンクとカードにフォーカス）・カード 2 枚の答え・答えられない・地域・長すぎ・使えない・上限（受付を止める）・閉じる、下までスクロールしてから開く
- `/api/ask` は Worker の道なので、Playwright で答えを作って返した（選手のカードの名前は写真のある 2 人と仮の名前 5 つ）
- メニューの行の出どころ（`.mj-nav-row-sub`）は、まとまりに子を持つ出どころが 2 つ以上あるときだけ作られ、今の NAV_ITEMS では作られない。about/ と live/ で項目の一覧をページの中で書き換えて（最強戦に子を 1 つ足す）作った
- `:active` の 4 件は、対象の要素の上でマウスを押したまま撮り、外へ動かしてから離した。reduce の並びの `.mj-race-round` は、規則のセレクタの並びからそれだけを外して比べた
- 再生のボタン（`.mj-houou-lg-replay`）は houou/leagues/ に `?name=` を付けたときだけ出るので、houou/leagues/・ouka/leagues/ の `?name=` 付きの 2 ページを足して同じ 11 条件で確かめた
- 実行: 11 条件 × 44 ページ（と追加の 2 ページ）で、誤り 0。撮った状態の名前は条件ごとに 48（読み込み・ナビ・押した状態・race の操作）

### 結果

宣言ごとの結果（表B 119 宣言と #734 の持ち越し 9 件）。行番号はこの指示の前の style.css。「変わる」は外したときに計算値・矩形が変わった性質で、その後ろは初めて変わった条件・ページ・状態。
描く性質（背景・outline・opacity・font-weight など）と、折り返し・縮みの性質は、消した性質だけが変わっても残した（SRV-57 と同じ）。

| 行 | セレクタ | 宣言 | 結果 | 理由（残すときは効く状態） |
|---|---|---|---|---|
| 6529 | `.mj-nav-band .mj-nav-band-ask[aria-expanded="true"]` | `border-radius: 50%` | 残す | 変わる（border-end-end-radius, border-end-start-radius, border-start-end-radius）: dark-1280 / nav-ask-open-early |
| 6530 | `.mj-nav-band .mj-nav-band-ask[aria-expanded="true"]` | `background: var(--mj-n-pressed)` | 残す | 描く性質（background-color）: dark-1280 / nav-ask-open-early |
| 6540 | `.mj-nav-sheet .mj-houou-sheet-done` | `min-width: 44px` | 残す | 変わる（rect, inline-size, min-inline-size）: dark-1280 / nav-menu |
| 6541 | `.mj-nav-sheet .mj-houou-sheet-done` | `min-height: 44px` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-menu |
| 6542 | `.mj-nav-sheet .mj-houou-sheet-done` | `padding: 0 4px` | 消す | 後の `.mj-nav-sheet .mj-nav-sheet-close`（同じ詳細度）の `padding: 0` に負ける |
| 6543 | `.mj-nav-sheet .mj-houou-sheet-done` | `border: 0` | 残す | 変わる（border-block-end-color, border-block-end-style, border-block-end-width）: dark-1280 / nav-menu |
| 6544 | `.mj-nav-sheet .mj-houou-sheet-done` | `background: none` | 残す | 描く性質（background-color）: dark-1280 / nav-menu |
| 6545 | `.mj-nav-sheet .mj-houou-sheet-done` | `color: var(--mj-n-accent)` | 消す | 後の `.mj-nav-sheet .mj-nav-sheet-close` の `color` に負ける |
| 6546 | `.mj-nav-sheet .mj-houou-sheet-done` | `font-size: 1rem` | 消す | 外しても計算値が同じ（親から 1rem を受け継ぐ） |
| 6547 | `.mj-nav-sheet .mj-houou-sheet-done` | `font-weight: 700` | 残す | 変わる（font-weight）: dark-1280 / nav-menu |
| 6552 | `.mj-nav-sheet .mj-nav-sheet-close` | `display: inline-flex` | 残す | 変わる（rect, display, min-block-size）: dark-1280 / nav-menu |
| 6553 | `.mj-nav-sheet .mj-nav-sheet-close` | `align-items: center` | 残す | 変わる（rect）: dark-1280 / nav-menu |
| 6554 | `.mj-nav-sheet .mj-nav-sheet-close` | `justify-content: center` | 残す | 変わる（rect）: dark-1280 / nav-menu |
| 6555 | `.mj-nav-sheet .mj-nav-sheet-close` | `padding: 0` | 残す | 変わる（padding-inline-end, padding-inline-start）: dark-1280 / nav-menu |
| 6556 | `.mj-nav-sheet .mj-nav-sheet-close` | `color: var(--mj-n-muted)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-menu |
| 6592 | `.mj-nav-row[aria-current="true"]` | `color: var(--mj-n-accent)` | 残す | 変わる（border-block-end-color, border-bottom-color, border-inline-end-color）: dark-1280 /jwrc/ nav-menu |
| 6593 | `.mj-nav-row[aria-current="true"]` | `font-weight: 700` | 残す | 変わる（font-weight）: dark-1280 /jwrc/ nav-menu |
| 6597 | `.mj-nav-row-body` | `display: flex` | 残す | 変わる（rect, block-size, display）: dark-1280 / nav-menu |
| 6598 | `.mj-nav-row-body` | `flex: 1 1 auto` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-menu |
| 6599 | `.mj-nav-row-body` | `flex-direction: column` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-menu |
| 6600 | `.mj-nav-row-body` | `min-width: 0` | 残す | 変わる（min-inline-size）: dark-1280 / nav-menu |
| 6604 | `.mj-nav-row-sub` | `color: var(--mj-n-muted)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 /about/ nav-menu |
| 6605 | `.mj-nav-row-sub` | `font-size: 0.8125rem` | 残す | 変わる（rect, block-size, height）: dark-1280 /about/ nav-menu |
| 6606 | `.mj-nav-row-sub` | `font-weight: 400` | 残す | 下の段の行（今の項目では作られない。子を足して再現した状態で効く） |
| 6613 | `.mj-houou-ask-form` | `display: flex` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6614 | `.mj-houou-ask-form` | `align-items: center` | 残す | 字だけを拡大したとき（Firefox の文字だけのズームなど。約 185% から）入力欄が 44px を超え、送るボタンを上下の真ん中に置く。Chromium の既定では差が出ない（自己レビューの指摘で消した後に戻した） |
| 6615 | `.mj-houou-ask-form` | `gap: 8px` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-ask-open-early |
| 6616 | `.mj-houou-ask-form` | `padding: 4px 4px 4px 16px` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6617 | `.mj-houou-ask-form` | `border-radius: 12px` | 残す | 変わる（border-end-end-radius, border-end-start-radius, border-start-end-radius）: dark-1280 / nav-ask-open-early |
| 6618 | `.mj-houou-ask-form` | `background: var(--mj-n-surface)` | 残す | 今は後の `.mj-nav-ask-panel .mj-houou-ask-form` に負けるが、そちらを消し、これが同じ値で勝つ |
| 6622 | `.mj-houou-ask-form:focus-within` | `outline: 2px solid var(--mj-n-accent)` | 残す | 描く性質（outline-color, outline-style, outline-width）: dark-1280 / nav-ask-open-early |
| 6623 | `.mj-houou-ask-form:focus-within` | `outline-offset: 2px` | 残す | 描く性質（outline-offset）: dark-1280 / nav-ask-open-early |
| 6627 | `.mj-houou-ask-input` | `flex: 1 1 auto` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-ask-open-early |
| 6628 | `.mj-houou-ask-input` | `min-width: 0` | 残す | 変わる（min-inline-size）: dark-1280 / nav-ask-open-early |
| 6629 | `.mj-houou-ask-input` | `min-height: 44px` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6630 | `.mj-houou-ask-input` | `padding: 0` | 残す | 変わる（padding-block-end, padding-block-start, padding-inline-end）: dark-1280 / nav-ask-open-early |
| 6631 | `.mj-houou-ask-input` | `border: 0` | 残す | 変わる（border-block-end-color, border-block-end-style, border-block-end-width）: dark-1280 / nav-ask-open-early |
| 6632 | `.mj-houou-ask-input` | `background: none` | 残す | 描く性質（background-color）: dark-1280 / nav-ask-open-early |
| 6633 | `.mj-houou-ask-input` | `color: var(--mj-n-text)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-open-early |
| 6634 | `.mj-houou-ask-input` | `font-size: 16px` | 確かめられない | iOS の入力時の拡大を止める値。Chromium では確かめられない |
| 6638 | `.mj-houou-ask-input:focus` | `outline: none` | 残す | 描く性質（outline-color, outline-style, outline-width）: dark-1280 / nav-ask-open-early |
| 6642 | `.mj-houou-ask-input::placeholder` | `color: var(--mj-n-muted)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-open-early |
| 6643 | `.mj-houou-ask-input::placeholder` | `opacity: 1` | 確かめられない | Firefox の placeholder の既定の薄さを打ち消す値。Chromium では確かめられない |
| 6647 | `.mj-houou-ask-submit:disabled` | `opacity: 0.5` | 残す | 描く性質（opacity）: dark-1280 / nav-ask-answered-thinking |
| 6652 | `.mj-houou-ask-details` | `margin: 4px 0 0 4px` | 残す | 変わる（rect, inline-size, margin-block-start）: dark-1280 / nav-ask-open-early |
| 6656 | `.mj-houou-ask-summary` | `display: flex` | 残す | 変わる（rect, display, min-block-size）: dark-1280 / nav-ask-open-early |
| 6657 | `.mj-houou-ask-summary` | `align-items: center` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6658 | `.mj-houou-ask-summary` | `gap: 4px` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-ask-open-early |
| 6659 | `.mj-houou-ask-summary` | `min-height: 44px` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6660 | `.mj-houou-ask-summary` | `list-style: none` | 残す | 変わる（list-style-position, list-style-type）: dark-1280 / nav-ask-open-early |
| 6661 | `.mj-houou-ask-summary` | `cursor: pointer` | 残す | 変わる（cursor）: dark-1280 / nav-ask-open-early |
| 6669 | `.mj-houou-ask-first` | `flex: 1 1 auto` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-ask-open-early |
| 6670 | `.mj-houou-ask-first` | `min-width: 0` | 残す | 変わる（min-inline-size）: dark-1280 / nav-ask-open-early |
| 6671 | `.mj-houou-ask-first` | `overflow: hidden` | 残す | 変わる（overflow-block, overflow-inline）: dark-1280 / nav-ask-open-early |
| 6672 | `.mj-houou-ask-first` | `color: var(--mj-n-muted)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-open-early |
| 6673 | `.mj-houou-ask-first` | `font-size: 0.8125rem` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6674 | `.mj-houou-ask-first` | `white-space: nowrap` | 残す | 注意書きが欄の幅を超えるとき1行に収める（折り返しの性質） |
| 6675 | `.mj-houou-ask-first` | `text-overflow: ellipsis` | 残す | 注意書きが欄の幅を超えるとき … で切る（折り返しの性質） |
| 6679 | `.mj-houou-ask-info` | `display: inline-flex` | 残す | 変わる（rect）: dark-1280 / nav-ask-open-early |
| 6680 | `.mj-houou-ask-info` | `flex: 0 0 auto` | 残す | 狭い幅で ⓘ が縮まない（縮みの性質） |
| 6681 | `.mj-houou-ask-info` | `align-items: center` | 残す | AI 検索の欄に打った状態（候補を開く）で、外すと ⓘ の行と候補の枠の角の画素が変わる（撮り比べで見つけて戻した。計算値・矩形は同じ） |
| 6682 | `.mj-houou-ask-info` | `justify-content: center` | 残す | 変わる（rect）: dark-1280 / nav-ask-open-early |
| 6683 | `.mj-houou-ask-info` | `width: 20px` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-ask-open-early |
| 6684 | `.mj-houou-ask-info` | `color: var(--mj-n-accent)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-open-early |
| 6685 | `.mj-houou-ask-info` | `font-size: 1rem` | 消す | 外しても計算値が同じ（親から 1rem を受け継ぐ） |
| 6689 | `.mj-houou-ask-notices` | `margin: 0 4px 8px` | 残す | 変わる（rect, inline-size, margin-block-end）: dark-1280 / nav-ask-open-early |
| 6690 | `.mj-houou-ask-notices` | `padding-left: 1.2em` | 残す | 変わる（padding-inline-start, rect, inline-size）: dark-1280 / nav-ask-open-early |
| 6691 | `.mj-houou-ask-notices` | `color: var(--mj-n-muted)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-open-early |
| 6692 | `.mj-houou-ask-notices` | `font-size: 0.8125rem` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6696 | `.mj-houou-ask-result` | `margin-top: 8px` | 残す | 変わる（margin-block-start）: dark-1280 / nav-ask-open-early |
| 6697 | `.mj-houou-ask-result` | `padding: 12px 16px` | 残す | 変わる（padding-block-end, padding-block-start, padding-inline-end）: dark-1280 / nav-ask-open-early |
| 6698 | `.mj-houou-ask-result` | `border-radius: 12px` | 残す | 変わる（border-end-end-radius, border-end-start-radius, border-start-end-radius）: dark-1280 / nav-ask-open-early |
| 6699 | `.mj-houou-ask-result` | `background: var(--mj-n-surface)` | 残す | 描く性質（background-color）: dark-1280 / nav-ask-open-early |
| 6703 | `.mj-houou-ask-result p` | `margin: 0 0 6px` | 残す | 変わる（margin-block-end）: dark-1280 / nav-ask-answered-thinking |
| 6707 | `.mj-houou-ask-answer` | `white-space: pre-line` | 残す | 変わる（rect）: dark-1280 / nav-ask-answered |
| 6713 | `.mj-houou-ask-lead, .mj-houou-ask-meta, .mj-houou-ask-notes` | `color: var(--mj-n-muted)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-answered |
| 6714 | `.mj-houou-ask-lead, .mj-houou-ask-meta, .mj-houou-ask-notes` | `font-size: 0.8125rem` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-answered |
| 6718 | `.mj-houou-ask-notes` | `margin: 0 0 6px` | 残す | 変わる（margin-block-end）: dark-1280 / nav-ask-answered |
| 6719 | `.mj-houou-ask-notes` | `padding-left: 1.2em` | 残す | 変わる（padding-inline-start, rect, inline-size）: dark-1280 / nav-ask-answered |
| 6723 | `.mj-houou-ask-message.is-closed` | `color: #842029` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: light-1280 / nav-ask-limit |
| 6728 | `.mj-houou-menu.mj-houou-ask-players` | `margin-top: 8px` | 残す | 変わる（margin-block-start）: dark-1280 / nav-ask-open-early |
| 6732 | `.mj-houou-ask-player .mj-houou-card-title` | `overflow-wrap: anywhere` | 残す | 長い選手名を折り返す（折り返しの性質） |
| 6751 | `.mj-houou-ask-message.is-closed` | `color: #f1aeb5` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-limit |
| 6758 | `.mj-nav-ask-panel` | `max-width: 400px` | 残す | 変わる（rect, inline-size, margin-inline-end）: dark-1280 / nav-ask-open-early |
| 6759 | `.mj-nav-ask-panel` | `margin: 0 auto` | 残す | 変わる（rect, margin-inline-end, margin-inline-start）: dark-1280 / nav-ask-open-early |
| 6760 | `.mj-nav-ask-panel` | `padding: 12px 16px 4px` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-open-early |
| 6761 | `.mj-nav-ask-panel` | `color: var(--mj-n-text)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: light-1280 /resource_efficiency.html nav-ask-open-early |
| 6763 | `.mj-nav-ask-panel` | `--mj-race-muted: var(--mj-n-muted)` | 残す | 変わる（--mj-race-muted）: dark-1280 / nav-ask-open-early |
| 6764 | `.mj-nav-ask-panel` | `--mj-race-s: 0.8125rem` | 残す | 変わる（--mj-race-s）: dark-1280 / nav-ask-open-early |
| 6768 | `.mj-nav-ask-panel[hidden]` | `display: none` | 消す | 基本の `[hidden]{display:none!important}` が同じことをする |
| 6772 | `.mj-nav-ask-panel .mj-houou-ask-form` | `background: var(--mj-n-surface)` | 消す | `.mj-houou-ask-form` の同じ値と重なる（フォームは共通ナビの欄の中だけ） |
| 6776 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `display: inline-flex` | 残す | 変わる（rect, display, min-block-size）: dark-1280 / nav-ask-open-early |
| 6777 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `flex: 0 0 auto` | 残す | 狭い幅で送るボタンが縮まない（縮みの性質） |
| 6778 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `align-items: center` | 残す | 変わる（rect, bottom, inset-block-end）: dark-1280 / nav-ask-open-early |
| 6779 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `justify-content: center` | 残す | 変わる（rect, inset-inline-end, inset-inline-start）: dark-1280 / nav-ask-open-early |
| 6780 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `width: 44px` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-ask-open-early |
| 6781 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `height: 44px` | 残す | 変わる（rect, block-size, perspective-origin）: dark-1280 / nav-ask-open-early |
| 6782 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `padding: 0` | 残す | 変わる（padding-block-end, padding-block-start, padding-inline-end）: dark-1280 / nav-ask-open-early |
| 6783 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `border: 0` | 残す | 変わる（border-block-end-color, border-block-end-style, border-block-end-width）: dark-1280 / nav-ask-open-early |
| 6784 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `border-radius: 50%` | 残す | 変わる（border-end-end-radius, border-end-start-radius, border-start-end-radius）: dark-1280 / nav-ask-open-early |
| 6785 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `background: var(--mj-n-accent)` | 残す | 描く性質（background-color）: dark-1280 / nav-ask-open-early |
| 6786 | `.mj-nav-ask-panel .mj-houou-ask-submit` | `color: var(--mj-n-on-accent)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-open-early |
| 6790 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | `display: flex` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-answered |
| 6791 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | `align-items: center` | 残す | 変わる（rect）: dark-1280 / nav-ask-answered |
| 6792 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | `gap: 12px` | 残す | 変わる（rect, grid-template-columns, inline-size）: dark-1280 / nav-ask-answered |
| 6793 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | `min-height: 44px` | 残す | 変わる（min-block-size）: dark-1280 / nav-ask-answered |
| 6794 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | `padding: 10px 16px` | 残す | 変わる（rect, block-size, height）: dark-1280 / nav-ask-answered |
| 6795 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | `color: var(--mj-n-text)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 / nav-ask-answered |
| 6796 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | `text-decoration: none` | 残す | 変わる（text-decoration, -webkit-text-decorations-in-effect）: dark-1280 / nav-ask-answered |
| 6801 | `.mj-nav-ask-panel .mj-houou-ask-meta a` | `color: var(--mj-n-accent)` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: dark-1280 /r/ nav-ask-answered |
| 6806 | `.mj-nav-ask-panel .mj-houou-ask-player .mj-pro-plan-meta` | `margin-bottom: 2px` | 残す | 変わる（margin-block-end, rect）: dark-1280 / nav-ask-answered |
| 6810 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card + .mj-houou-card` | `border-top: 1px solid var(--mj-n-line)` | 残す | 変わる（rect, block-size, border-block-start-color）: dark-1280 / nav-ask-answered |
| 6814 | `.mj-nav-ask-panel .mj-houou-card.mj-houou-ask-more` | `width: 100%` | 残す | 変わる（rect, inline-size, perspective-origin）: dark-1280 / nav-ask-answered |
| 6815 | `.mj-nav-ask-panel .mj-houou-card.mj-houou-ask-more` | `border: 0` | 残す | 変わる（rect, block-size, border-block-end-color）: dark-1280 / nav-ask-answered |
| 6816 | `.mj-nav-ask-panel .mj-houou-card.mj-houou-ask-more` | `background: none` | 残す | 描く性質（background-color）: dark-1280 / nav-ask-answered |
| 6817 | `.mj-nav-ask-panel .mj-houou-card.mj-houou-ask-more` | `color: var(--mj-n-accent)` | 残す | 変わる（border-block-end-color, border-bottom-color, border-inline-end-color）: dark-1280 / nav-ask-answered |
| 6818 | `.mj-nav-ask-panel .mj-houou-card.mj-houou-ask-more` | `font: inherit` | 残す | 変わる（font-variant, font-feature-settings, font-variant-numeric）: dark-1280 / nav-ask-answered |
| 6819 | `.mj-nav-ask-panel .mj-houou-card.mj-houou-ask-more` | `text-align: left` | 残す | 変わる（text-align）: dark-1280 / nav-ask-answered |
| 6841 | `body:not(.mj-saikyo-n-page, .mj-live-n-page):has(.mj-video-page) .mj-nav-ask-panel .mj-houou-ask-message.is-closed, body:has(.ryoei) .mj-nav-ask-panel .mj-houou-ask-message.is-closed` | `color: #f1aeb5` | 残す | 変わる（border-block-end-color, border-block-start-color, border-bottom-color）: light-1280 /r/ nav-ask-limit |
| 5412 | `.mj-houou .mj-houou-card:active` | `transform: none` | 消す | ほかに transform が無い（押した状態で変わらない） |
| 5640 | `.mj-houou-term:has(.mj-houou-term-hit:active)` | `transform: none` | 消す | ほかに transform が無い（押した状態で変わらない） |
| 5889 | `.mj-houou-lg-replay:active` | `transform: none` | 消す | ほかに transform が無い（押した状態で変わらない） |
| 6366 | `.mj-houou-race .mj-race-round:active` | `transform: none` | 消す | ほかに transform が無い（押した状態で変わらない） |
| 5397 | `.mj-houou .mj-houou-card` | `transition: none` | 消す | ほかに transition が無い（外すと transition-property が初期値 all になるだけで時間は 0s） |
| 5398 | `.mj-houou .mj-houou-card` | `animation: none` | 消す | ほかに animation が無い |
| 5798 | `.mj-houou-trend-plot` | `animation: none` | 消す | ほかに animation が無い |
| 3937 | `.mj-houou-term, .mj-houou-term:has(.mj-houou-term-hit:active)` | `transform: none` | 対象外 | 効いていない（ほかに transform が無い）。次の回へ |
| 3398 | `.mj-race-row, .mj-race-rk, .mj-race-band, .mj-race-table, .mj-race-round` | セレクタ `.mj-race-round` を外す（transition: none）` | 消す | `.mj-race-round` に transition が無い（動きを減らす条件で変わらない） |

件数: 消す 14（表B 6・持ち越し 8）、残す 111、確かめられない 2、対象外 1（reduce の `.mj-houou-term` の `transform: none`。この回の対象の外で、効いていないので次の回へ回す）。

- 表B の `.mj-houou-ask-form` の `background` は、今は後の `.mj-nav-ask-panel .mj-houou-ask-form`（同じ値）に負けて一度も勝たない。重なる 2 つのうち後ろの規則（パネルの中の言い直し）を消し、部品の規則を残した
- `.mj-nav-row-sub` の `font-weight: 400` は、子を足して作った行で効く（太字の行の中の下の段）。今の項目では作られないが、nav.js が作る形なので残した
- capture.mjs の `.mj-saikyo-n-hit-toggle` は直さなかった。最強戦の新しいページ（ec32f78769・10e3fa4f3e）で `.mj-saikyo-n-hit-toggle` も `#saikyo_player_filter` も無くなり、場面 2 の筋書き全体が今のページに当たらない。指し直す先を決められない（筋書きの作り直しが要る）

### 自己レビュー

1 回目（新しい文脈のサブエージェント。`git diff origin/cloudflare...HEAD` の style.css・design.md・saikyo-page-design.md と結果の表を渡した）:

| 指摘 | 扱い |
|---|---|
| `.mj-houou-ask-form` の `align-items: center`: 入力欄は `min-height` で、字だけの拡大（約 185% から）で 44px を超え、送るボタンの上下の位置が変わる（要修正） | 直した（f167d2e358。宣言を戻し、表を「残す」に直した） |
| 無条件の `.mj-houou-race .mj-race-round`・`.mj-houou-term`・`.mj-houou-race .mj-race-seg button` の `transition: none` と reduce の `.mj-houou-term` の `transform: none` も効いていない（提案） | 見送り（次の回の項目として #734 へ） |
| saikyo-page-design.md 487 行の 960px の記録に変数名が残る（提案） | 直した（f167d2e358。消したことを添えた） |
| design.md の `gap` は段組みのコンテナにも効く（提案。style.css に段組みは無い） | 見送り（#734 へ） |

2 回目（f167d2e358 の差分だけ）: 要修正なし。戻した宣言は origin/cloudflare と同じ位置・値、`test_style_min*` 12 件 OK、`build_style_min.py` の後も差分なし。

| 指摘 | 扱い |
|---|---|
| saikyo-page-design.md の変数を消した記録が 427 行と 487 行の 2 か所（487 行は参照にとどめる方が規則に沿う。提案） | 見送り（#734 へ。2 回目の後の直しはレビューを受けないため） |

テスト（f167d2e358 の前、af6f3f22ed〜8714ef1fef の時点）: `python3 -m unittest discover -s scripts/tests` 3339 件 OK（skipped 1）、`node --test scripts/tests/js/*.test.js` pass 195 / fail 0。
直しの後（f167d2e358）にも同じ 2 つを流し、3339 件 OK（skipped 1）・pass 195 / fail 0。

### 撮り比べ

- A は origin/cloudflare（473cd5f71f）の style.min.css、B は 8714ef1fef の style.min.css（`--mj-saikyo-gutter` と 16 件を消した後。`align-items` を戻す前）。同じページ・同じ JS の状態のまま `<style>` を A → B → A と差し替え、消した規則が当たる要素とその子孫の計算値・矩形と画面の画素を比べた（swapcmp。答えの遅れは 6 秒）
- 46 ページ（調べ方の 44 と `?name=` 付きの leagues 2）× 10 条件（明暗 × 4 幅、touch 390、reduce 1280）。状態 14108、誤り 0
- 計算値の違い: `.mj-houou-card`（a・button.mj-pro-cat・button.mj-cal-row・button.mj-pro-ics-copy）の `transition-property` が none → all（初期値）だけ。消した宣言の性質だけで、ほかの性質・矩形は同じ
- 画素だけの違い 157 状態: ページの全要素の計算値を比べると、矩形の違いは 0。性質の違いは `align-items`（form と ⓘ の span。消した宣言の性質）と、カスタムプロパティの並びのずれ（`--mj-saikyo-gutter` が無くなった分、位置で比べると後ろがずれる。値は同じ）だけ
- 違う画素の範囲: saikyo/2026/20261213.html の 2 か所（写真の列・帯の右上）は、効きが同じ CSS（A に使わない規則を 1 つ足したもの）の撮り直しでも同じ範囲に出たので、描画の揺れ。AI 検索の欄に打った状態（候補の一覧を開く）の 6×3 画素（候補の枠の左下の角丸のふち）と ⓘ の行は、撮り直しでは出なかった
- 切り分け（jwrc/・404・houou/ の 3 ページ × 4 条件）: 最終の CSS（form の `align-items` を戻したもの）では出て、さらに `.mj-houou-ask-info` の `align-items` を戻すと出ない。効きが同じ CSS では出ない。→ ⓘ の `align-items` は画素に効くので戻した（93d9311374。表は「残す」に直した）
- 戻した後の style.min.css（93d9311374）で、画素の違いが出た 32 ページを 10 条件で撮り直した（状態 10010、誤り 0）。計算値の違いは `.mj-houou-card` の `transition-property` だけ。画素の違いは、効きが同じ CSS の撮り直し（同じ 32 ページ × 10 条件）で同じ範囲に出るものを除くと 5 状態で、どれも ouka/players/?name=…&view=total の成績のグラフの線（SVG の曲線）のふち（3〜7 × 2〜7 画素）。ページの全要素の計算値と矩形は同じで、効きが同じ CSS の撮り直しでも同じページのグラフの線の別の点に同じ種類の違いが出るので、描画の揺れとした

### 次の回の項目（残りの系統をまとめた回）

- 効いていない `transition: none`・`transform: none`（自己レビューの指摘。この回の対象の外）: reduce の `.mj-houou-term, .mj-houou-term:has(.mj-houou-term-hit:active){transform:none}`、無条件の `.mj-houou-race .mj-race-round`・`.mj-houou-term`・`.mj-houou-race .mj-race-seg button` の `transition: none`
- docs/notes/design.md の `gap` の例は、厳密には段組み（multicol）のコンテナにも効く（style.css に段組みは無い）
- docs/notes/saikyo-page-design.md の `--mj-saikyo-gutter` を消した記録が 427 行と 487 行の 2 か所（487 行は参照にとどめる）
- capture.mjs（最強戦の宣伝動画の撮影）の場面 2 の筋書きの作り直し（`.mj-saikyo-n-hit-toggle`・`#saikyo_player_filter` が無い）

### design.md の書き方を直した件（#492 の表）

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| `min-width` は箱を作るふつうの要素（flex・grid の子でなくても）に効く。描画に効かない例として「flex・grid でない要素の `min-width`」と書くと、効く宣言を消す読み方になる | 文書（docs/notes/design.md「更新のしかた」の描画に効かない宣言の例） | 例の書き方の誤りで、決定（案A）の中身は変わらない。撮り比べで止まる条件が別にあり、テスト・hook で確かめる性質のものではない。4 つのガイド文書は変えない |

### 状態

- 2 回目の自己レビューの後に、撮り比べで見つけた画素の違い（止まる条件の「既知のノイズのほかに画素の違いが出た」に当たる）を直すため、ⓘ の `align-items` を戻した（93d9311374。origin/cloudflare と同じ宣言に戻す 1 行）。docs/notes/self-review.md「収束」のとおり、この直しはレビューを受けていないので、マージせずに判断待ちで止まる
- http.server（8840）は止めた

## 報告

- 状態: 判断待ち / 続き: CHAT-1215-SRV-60
- ブランチ: work/1215-srv
- ログ: https://github.com/retroeater/mj/blob/work/1215-srv/docs/logs/CHAT-1215-SRV-59.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-srv
- 確認用URL: プレビューあり（URL は最終報告。Workers Builds は f9d37ff7a8 で success）。見た目は変えない作業なので、この版で見える印は無い（共通ナビの ≡ と AI 検索の欄が今と同じに見える）
- マージ: 未（平野さんの判断待ち）
- issue: #734・#528（どちらも閉じない。状態をコメントに書いた）
- 判断が必要なこと:
  - ⓘ（`.mj-houou-ask-info`）の `align-items: center` を戻した直し（93d9311374、origin/cloudflare と同じ宣言に戻す 1 行）が、2 回目の自己レビューの後でレビューを受けていない。撮り比べでは、戻した後の画素の違いは描画の揺れだけになった。マージしてよいか（続きの指示で差分だけのレビューを受けてからマージする）
  - ouka/players/?name=…&view=total の成績のグラフの線のふち（3〜7 × 2〜7 画素、5 状態）を描画の揺れとした。効きが同じ CSS の撮り直しでは同じ状態・同じ点には出ず、同じページのグラフの線の別の点に出た。決まり（同じ CSS 同士の撮り直しでも出る画素の違い）の読み方として、これでよいか
  - capture.mjs の `.mj-saikyo-n-hit-toggle` は直していない（最強戦の新しいページで場面 2 の筋書き全体が当たらず、指し直す先を決められない）。筋書きを作り直すか
- 未確認の項目: なし
- エラー: なし

結果: 確かめた 128 件（表B 119 宣言・#734 の持ち越し 9 件）のうち、消す 14（表B 6・持ち越し 8）、残す 111、確かめられない 2（iOS の入力欄の `font-size: 16px`、placeholder の `opacity: 1`）、対象外 1（reduce の `.mj-houou-term` の `transform: none`、次の回へ）。ほかに `--mj-saikyo-gutter` を消した（読む所が無い）。表の全件は `## 経過`「結果」。
#734 の持ち越し: `:active` の `transform: none` 4 件・reduce の並びの `.mj-race-round`・`.mj-houou .mj-houou-card` の `transition: none`・`animation: none`・`.mj-houou-trend-plot` の `animation: none` はすべて効いておらず消した。`--mj-saikyo-gutter` は消して saikyo-page-design.md を直した。capture.mjs は直していない（上）。
撮り比べ: 46 ページ × 10 条件（状態 14108）と、戻した後の 32 ページ × 10 条件（状態 10010）。計算値の違いは消した `transition` の性質だけ。画素の違いは描画の揺れのほか、ⓘ の `align-items` を消した分だけで、戻した（`## 経過`「撮り比べ」）。テストは 3339 件 OK（skipped 1）、JS は pass 195。
マージした日時: マージしていない。次の回の項目と #492 の表は `## 経過` に書いた。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0dc2026c）: https://github.com/retroeater/mj-logs/tree/main/guide/0dc2026c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dc2bd9f7.md
