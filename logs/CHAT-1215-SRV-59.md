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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a076c240）: https://github.com/retroeater/mj-logs/tree/main/guide/a076c240

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a076c240/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md
