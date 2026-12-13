# CHAT-1213-SRV-52

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（マージ済みのものを origin/cloudflare まで進めて使う）
- 着手時HEAD: 878ef43e2c（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css の「確か」に効いていない宣言 99 と、どこにも当たらない規則 15 を消し、cloudflare へマージする
Chat-Ref: CHAT-1213-SRV-52
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1213-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-51 の洗い出しのうち「確か」のものを一度に消し、読む人の誤解の元（上書きされて効いていない宣言・どのページにも当たらない規則）を減らす。見た目は変えない。

### 決定（2026-12-13、平野さん）

- SRV-51 の判断1: 案A。「確か」だけを一度に消す。表A の「確か」の 99 宣言（43 規則）と、表B の「確か」の 15 規則。SRV-50 で見つかった2つ（`.mj-race.mj-houou-race` の `--mj-race-warm` と、`.mj-houou-players` に残る6つの変数）と、それを指すコメントも含む。「怪しい」（表A 276・表B 264）はこの指示では触らない（後で系統ごとに伺う）
- SRV-51 の判断2: 案A。表B の Bootstrap から移した 11 規則を消すときに、style.css の先頭のコメント（「ページが当たる規則だけを写した」）を実物に合わせて直す。消した後も食い違いが残るなら、残る分を書き足す
- 撮り比べで、既知のノイズのほかに違いが出たらマージせずに止まる

### 前提（チャット側。平野さんの決定ではない）

- 消す対象の正は SRV-51 のログ（docs/logs/CHAT-1213-SRV-51.md）の表A・表B の「確か」の行。行番号は SRV-51 の後の変更で動いていることがあるので、セレクタと宣言で探す
- 宣言を消して規則が空になるなら、規則ごと消してよい。消した宣言・規則を指すコメント（SRV-51 のログでは 3844〜3846 行・4874 行など）は、実物に合わせて直すか消す
- 撮り比べるページ: SRV-51 の見本で「確か」の規則が当たったページ（43 ページ前後）と、CHAT-1211-SRV-27 の代表 13 ページ。明暗×390/1280。画素と計算済みスタイルを比べる。既知のノイズは SRV-27 のログのものと、houou/players/ の検索欄のカーソル（SRV-49 のログ）、SVG の乱数の id（SRV-50 のログ）
- style.css を変えたら style.min.css も作り直す。生成物（HTML）は変わらない見込み。マージの後の自動再生成でシート側の変更が反映されることはあるので、差分が出たら理由を書く
- #528 は SRV-50 の残りがこの指示で片付くので、残りが無ければ閉じてよい。#734 は閉じない

## 手順

1. 作業ブランチを用意する。docs/logs/CHAT-1213-SRV-51.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1213-SRV-52` を足す（`## 指示` の欄は変えない）。表A・表B の「確か」の行が実物にあるかを確かめる。未マージの work/ ブランチのうち、消す規則・宣言と同じ規則を変えているものを確かめる。
2. 決定のとおりに消し、コメントを直し、style.min.css を作り直す。前提のページを消す前と後で撮り比べる。`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回す。消したものの一覧（規則・宣言・数）をログに全件で書く。docs/decisions の分野のファイル（SRV-51 の決定を書いたファイル）に、この指示の決定を `## 2026-12-13（CHAT-1213-SRV-52）` の節で書く。
3. 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか〈「確か」だけを消したか、「怪しい」に触れていないか〉・消した宣言が本当に効いていなかったか・コメントが実物に合うか・受け持ちの外の変更）。要修正が出たら、直さずに止まる。出なければ、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番の style.min.css が作業ブランチのものと一致することを確かめる。#734・#528 にコメントする（#528 は残りが無ければ閉じる）。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
- 表A・表B の「確か」の行が実物に無い、または数が SRV-51 のログと食い違う（見込み: 表A 99 宣言・表B 15 規則。±0）
- 撮り比べで、既知のノイズのほかに画素か計算済みスタイルの違いが出た（マージせずに止まる）
- 未マージの work/ ブランチが、この指示で消す同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- テストが落ちた。レビューで要修正が出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（消したものの一覧、撮り比べの結果、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾はこの指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。#734・#528 は open。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている。マージは「承認済み（チャットで）」（条件なし）
- 作業ブランチ: work/1213-srv はマージ済みで origin/cloudflare の祖先だったため `git merge --ff-only origin/cloudflare` で進めて使った（878ef43e2c）
- ログを先に push（6b90b95717）。着手中コメント: #734（issuecomment-7667665005）・#528（issuecomment-7667665113）
- SRV-51 のログの「## 報告」の状態に「 / 続き: CHAT-1213-SRV-52」を足した（267d237773）

### 1. 行の確かめと未マージのブランチ

- style.css は SRV-51 の調べた時点から変わっていない（行番号はそのまま使える）。SRV-51 の解析の規則の一覧（rules.json）を今の style.css から作り直し、表A の「確か」99 宣言（43 規則）・表B の「確か」15 規則が、セレクタと宣言（性質・値）で実物にあることを確かめた（±0）
- 未マージの work/ ブランチのうち style.css を変えるのは origin/work/1204-prp-nenpyo（5506 行あたりに規則を足す）と origin/work/1213-sug（3055 行あたりのセレクタの変更、6112 行あたりに規則を足す）。どちらもこの指示で消す規則・宣言とは重ならない（止まる条件に当たらない）。work/1213-sug が後で要素を足すと、今「当たらない」とした規則が当たるようになる可能性は、この指示の外

### 2. 消したもの

表A の 99 宣言のうち、規則に宣言が残る 87 宣言は宣言の行だけを消した。8 規則は宣言がすべて「確か」で、規則ごと消した（12 宣言）。表B の 15 規則は規則ごと消した。規則ごと消すときは、前の空行を一緒に消した（`@media (hover: hover)` の先頭の規則は後ろの空行）。`.mj-table td.mj-left` は、その規則だけを説くすぐ上のコメント（3行）も消した。合計 219 行。

#### 表A: 宣言を消した（規則は残る）35 規則・87 宣言

| 行（消す前） | セレクタ | 宣言 |
|---|---|---|
| 43 | `body` | `font-family: var(--bs-body-font-family);` |
| 276 | `table` | `border-collapse: collapse;` |
| 677 | `.mj-table tbody tr` | `contain-intrinsic-size: auto 56px;` |
| 878 | `.mj-lead` | `max-width: 720px;` |
| 1229 | `.mj-video-card-link` | `color: var(--mj-v-fg);` |
| 1586 | `.mj-video-prevnext-link` | `color: var(--mj-v-fg);` |
| 2056 | `.mj-saikyo-n-search` | `gap: 8px;` |
| 2057 | `.mj-saikyo-n-search` | `padding: 0 16px;` |
| 2058 | `.mj-saikyo-n-search` | `border-radius: 12px;` |
| 2059 | `.mj-saikyo-n-search` | `background: var(--mj-n-surface);` |
| 2065 | `.mj-saikyo-n-search:focus-within` | `outline-offset: 2px;` |
| 2070 | `.mj-saikyo-n-search svg` | `width: 18px;` |
| 2071 | `.mj-saikyo-n-search svg` | `height: 18px;` |
| 3188 | `.mj-live-subheading` | `margin: 16px 0 8px;` |
| 3284 | `.mj-race` | `--mj-race-ink: #0e1116;` |
| 3285 | `.mj-race` | `--mj-race-panel: #ffffff;` |
| 3286 | `.mj-race` | `--mj-race-bg: #ffffff;` |
| 3287 | `.mj-race` | `--mj-race-line: rgba(14, 17, 22, 0.1);` |
| 3288 | `.mj-race` | `--mj-race-soft: rgba(14, 17, 22, 0.06);` |
| 3289 | `.mj-race` | `--mj-race-warm: #e8590c;` |
| 3290 | `.mj-race` | `--mj-race-cool: #1c6fc4;` |
| 3291 | `.mj-race` | `--mj-race-row: 34px;` |
| 3292 | `.mj-race` | `--mj-race-ctl: 46px;` |
| 3293 | `.mj-race` | `--mj-race-l: 26px;` |
| 3294 | `.mj-race` | `--mj-race-m: 17px;` |
| 3295 | `.mj-race` | `--mj-race-s: 13px;` |
| 3299 | `.mj-race` | `padding: 10px 8px 28px;` |
| 3314 | `.mj-race button:focus-visible, .mj-race a:focus-visible` | `outline-offset: 2px;` |
| 3319 | `.mj-race-title` | `display: grid;` |
| 3320 | `.mj-race-title` | `place-items: center;` |
| 3325 | `.mj-race-title` | `background: var(--mj-race-panel);` |
| 3326 | `.mj-race-title` | `font-size: clamp(20px, 6.6vw, var(--mj-race-l));` |
| 3327 | `.mj-race-title` | `font-weight: 800;` |
| 3328 | `.mj-race-title` | `letter-spacing: 0.04em;` |
| 3335 | `.mj-race-stepper` | `grid-template-columns: var(--mj-race-ctl) 1fr var(--mj-race-ctl);` |
| 3338 | `.mj-race-stepper` | `background: var(--mj-race-soft);` |
| 3339 | `.mj-race-stepper` | `border-radius: 8px;` |
| 3352 | `.mj-race-stepper output b` | `font-size: var(--mj-race-l);` |
| 3353 | `.mj-race-stepper output b` | `font-weight: 800;` |
| 3360 | `.mj-race-round` | `width: 42px;` |
| 3361 | `.mj-race-round` | `height: 42px;` |
| 3363 | `.mj-race-round` | `border-radius: 6px;` |
| 3364 | `.mj-race-round` | `background: var(--mj-race-panel);` |
| 3365 | `.mj-race-round` | `transition: transform 0.12s;` |
| 3452 | `.mj-race-table` | `border: 1px solid var(--mj-race-line);` |
| 3453 | `.mj-race-table` | `border-radius: 8px;` |
| 3654 | `:is(.mj-houou, .mj-houou-race) .mj-race-title` | `min-height: var(--mj-race-ctl);` |
| 3655 | `:is(.mj-houou, .mj-houou-race) .mj-race-title` | `font-size: clamp(1.25rem, 6.6vw, var(--mj-race-l));` |
| 3669 | `body:has(.mj-houou) .mj-lead, body:has(.mj-houou-race) .mj-lead` | `padding-right: 8px;` |
| 3670 | `body:has(.mj-houou) .mj-lead, body:has(.mj-houou-race) .mj-lead` | `padding-left: 8px;` |
| 3750 | `.mj-houou-search` | `padding: 0 4px 0 10px;` |
| 3751 | `.mj-houou-search` | `border: 1px solid var(--mj-race-line);` |
| 3752 | `.mj-houou-search` | `border-radius: 8px;` |
| 3753 | `.mj-houou-search` | `background: var(--mj-race-panel);` |
| 3786 | `.mj-houou-search:focus-within` | `outline: 2px solid var(--mj-race-ink);` |
| 3791 | `.mj-houou-clear` | `width: 32px;` |
| 3792 | `.mj-houou-clear` | `height: 32px;` |
| 3795 | `.mj-houou-clear` | `background: var(--mj-race-soft);` |
| 3848 | `.mj-houou-players` | `--mj-houou-text: #212529;` |
| 3849 | `.mj-houou-players` | `--mj-houou-border: rgba(33, 37, 41, 0.18);` |
| 3850 | `.mj-houou-players` | `--mj-houou-card-bg: #ffffff;` |
| 3851 | `.mj-houou-players` | `--mj-houou-shadow: 0 1px 2px rgba(15, 23, 42, 0.08), 0 6px 16px rgba(15, 23, 42, 0.10);` |
| 3852 | `.mj-houou-players` | `--mj-houou-shadow-pressed: 0 1px 2px rgba(15, 23, 42, 0.10);` |
| 3853 | `.mj-houou-players` | `--mj-houou-radius: 16px;` |
| 4452 | `.mj-houou-chipnav` | `display: flex;` |
| 4454 | `.mj-houou-chipnav` | `gap: 6px;` |
| 4455 | `.mj-houou-chipnav` | `margin: 4px 0 2px;` |
| 4461 | `.mj-houou-chiplink` | `min-height: 2.25rem;` |
| 4462 | `.mj-houou-chiplink` | `padding: 0 12px;` |
| 4464 | `.mj-houou-chiplink` | `border-radius: 999px;` |
| 4467 | `.mj-houou-chiplink` | `font-size: var(--mj-race-s);` |
| 4486 | `.mj-houou-asof` | `font-size: var(--mj-race-s);` |
| 4494 | `.mj-houou-rank` | `border: 1px solid var(--mj-race-line);` |
| 4495 | `.mj-houou-rank` | `border-radius: 8px;` |
| 4499 | `.mj-houou-rank` | `font-size: var(--mj-race-s);` |
| 4507 | `.mj-houou-rank td` | `height: var(--mj-race-row);` |
| 4508 | `.mj-houou-rank td` | `padding: 0 6px;` |
| 4533 | `.mj-houou-rank-player` | `display: flex;` |
| 4541 | `.mj-houou-rank-name` | `font-size: var(--mj-race-m);` |
| 4546 | `.mj-houou-rank-value` | `width: 1%;` |
| 4547 | `.mj-houou-rank-value` | `font-size: var(--mj-race-m);` |
| 4548 | `.mj-houou-rank-value` | `font-weight: 700;` |
| 5197 | `.mj-pro-icons` | `margin: 2px 0 0 -11px;` |
| 7560 | `.mj-log-geo` | `color: var(--mj-n-accent);` |
| 7833 | `.mj-houou-forecast table` | `border-collapse: collapse;` |
| 7834 | `.mj-houou-forecast table` | `background: var(--mj-n-surface);` |
| 7850 | `.mj-houou-forecast td` | `border-bottom: 1px solid var(--mj-n-line);` |

#### 表A: 宣言がすべて消えて規則ごと消した 8 規則・12 宣言

| 行（消す前） | セレクタ | 宣言 |
|---|---|---|
| 287 | `th` | `text-align: inherit` |
| 288 | `th` | `text-align: -webkit-match-parent` |
| 446 | `summary` | `display: list-item` |
| 447 | `summary` | `cursor: pointer` |
| 3369 | `.mj-race-round:active` | `transform: scale(0.92)` |
| 4523 | `.mj-houou-rank tbody tr:hover td` | `background: #d6e9f8` |
| 4527 | `.mj-houou-rank-no` | `width: 2.4em` |
| 4528 | `.mj-houou-rank-no` | `color: var(--mj-race-muted)` |
| 4529 | `.mj-houou-rank-no` | `text-align: right` |
| 4877 | `.mj-race.mj-houou-race` | `--mj-race-warm: #c2410c` |
| 4948 | `.mj-houou-race .mj-race-round:not(:disabled):hover` | `background: #d6e9f8` |
| 6531 | `.mj-houou-chiplink:focus-visible` | `outline-offset: -2px` |

#### 表B: どのページにも当たらない 15 規則（規則ごと）

| 行（消す前） | セレクタ | 宣言の数 |
|---|---|---|
| 54 | `hr` | 5 |
| 128 | `abbr[title]` | 5 |
| 170 | `blockquote` | 1 |
| 201 | `sup` | 1 |
| 228 | `pre` | 5 |
| 236 | `pre code` | 3 |
| 252 | `kbd` | 5 |
| 260 | `kbd kbd` | 2 |
| 365 | `textarea` | 1 |
| 369 | `fieldset` | 4 |
| 450 | `progress` | 1 |
| 658 | `.mj-table td.mj-left` | 1 |
| 2149 | `.mj-saikyo-n-hit-toggle` | 12 |
| 2164 | `.mj-saikyo-n-hit-toggle .mj-saikyo-n-name` | 1 |
| 2177 | `.mj-saikyo-n-hit-toggle[aria-expanded="true"] .mj-saikyo-n-toggle` | 1 |

#### 直したコメント（style.css）

| 場所 | 直す前 | 直した後 | 理由 |
|---|---|---|---|
| 先頭（Bootstrap から移した規則） | 「ページが当たる規則だけをここへ写した(2026-12-10)」のみ | 2026-12-13 に「確か」を消したこと、「怪しい」は残してあり当たらないものが混じりうることを足した | 判断2 の案A |
| :root の変数の上 | 「下の規則と style.css が読むもの」 | `--bs-font-sans-serif`・`--bs-body-font-family`・`--bs-border-width` は読む宣言（`body` の font-family、`hr` の border-top）を消したため今は読まれない、と足した | 消した後に残る食い違い |
| `.mj-table tbody tr` の上 | 「contain-intrinsic-size で…値は旧jpml_pros.html(行高56px)を基準にした既定値。…上書きすること」 | 未描画時の高さ（contain-intrinsic-size）は行高がページごとに違うので IDセレクタ側で指定する | 既定値の宣言を消した |
| `.mj-saikyo-n-results` の上 | 「選手ごとの見出しの行(写真・名前 太字・卓の数・▾)と、その下の対局の面」 | 「検索の結果の面と、開閉の印(▾)」 | 見出しの行（`.mj-saikyo-n-hit-toggle`）の規則を消した |
| `.mj-houou-players` の上 | 「既定は候補 P1…比較ページ(players/compare.html)は…差し替える…字とラベルの色は…」 | 「--mj-houou-* の値と字・ラベルの色は .mj-race.mj-houou-players が --mj-n-* で決める(ラベルは明 #555555・暗 #aeaeb2)」 | 6つの変数を消した。比較ページは d595fe90b3 などで既に無い |
| `.mj-race.mj-houou-race` があった所（順位変動の houou/race/ 版の節の頭） | 「点検の指摘(R-01 の色〈--mj-race-warm〉、R-07…)」 | 「点検の指摘(R-07…、R-11 の hover)。R-01 の色(--mj-race-warm)は .mj-race:is(.mj-houou, .mj-houou-race) が決める」 | `--mj-race-warm: #c2410c` の規則を消した |

- 消したセレクタ・値をほかのコメントが指していないかを grep で確かめた（`#d6e9f8` のホバーの記述は残る規則〈`.mj-table`・候補の行〉を指すので変えていない）
- docs: docs/notes/perf-baseline.md の「静的に未使用と判定した規則」の `.mj-table td.mj-left` と `.mj-saikyo-n-hit-toggle` の3本に消した印、docs/notes/static-generation.md の `.mj-left` の記述を消した形に直した（成果物と別のコミット 10d2116b03）。docs/notes/houou-top.md の R-01 の表（#e8590c → #c2410c）は経緯の記録なので変えていない
- style.min.css は `python3 scripts/build_style_min.py` で作り直した。成果物のコミット 23a7a50ebb（style.css −234 行・+15 行〈コメント〉）

### 3. テスト

- `python3 -m unittest discover -s scripts/tests`: 初回は test_doc_selectors が1件落ちた（perf-baseline.md の `.mj-left` に付けた「消した」の印を字下げした別の項目に書いたため、同じまとまりと読まれなかった）。印を同じ行に移して再実行し OK（3281 件、skip 1）。修正前のコード（印を付ける前）では `.mj-left` がコードにあったので通っていた
- `node --test scripts/tests/js/*.test.js`: 174 件すべて pass

### 4. 撮り比べ

- ページ: SRV-51 の検証で開いた 42 ページ（SRV-51 のログの「43 ページ」は根〈/〉を数えた数え方と見られる。根は下の代表 13 に入る）と CHAT-1211-SRV-27 の代表 13 ページの和で 46 ページ。明暗×390/1280 の 4 条件で 184 画面。消す前は `git archive HEAD`（878ef43e2c）の写し、消した後は作業ツリーを、それぞれ `python3 -m http.server` で配信し、Playwright（Chromium、UA に mj-internal、外部への要求は止める、reducedMotion）で開いた。画面ごとに、見える範囲と全体の画像、全要素（::before・::after を含む）の全性質（変数を含む）の計算済みスタイルを取った（SVG の乱数の id は置き換えて比べる）
- 1回目: 消す前を2本（B1・B2）、消した後を1本（A）、3本を並列で撮った
  - 計算済みスタイル: B1↔B2・B1↔A とも差 0（184 画面）
  - 画素: B1↔B2 の差は 30 画面で、すべて既知のノイズ（houou/・ouka/・jwrc/ の players/・leagues/ の検索欄のカーソル、live/ の一覧の領域、pro/ の個人ページの全体画像の縦の帯〈0.001%〉）と、トップ（暗390）・houou/ranking/round-high/ の数画素
  - B1↔A で B1↔B2 に無い差: title/（暗390）の13画素（虫眼鏡の縁と見出しの字の縁、差は最大 19/255）、pro/（明390）の9画素（虫眼鏡の縁）、exam/-PoeE0Bm2sE.html（明1280）の1画素（差 1/255）。どれも A だけが B1・B2 と違った
- 原因を絞った:
  - 2ページを新しい文脈で単独に開き、消す前・後を交互に2回ずつ撮った: 4枚の md5 は前後で同じ（title/ 82d74f1b、pro/ 854587fb）
  - title/ を撮影と同じ順（同じ文脈で、ページ一覧の頭から title/ まで順に開く）で、前・後を交互に2回ずつ撮った: 4枚とも e9528ae4 で同じ
  - 2回目の並列（A2・B3）では、A だけが違う画面は title/（暗390）の同じ13画素と、houou/players/・houou/leagues/ の既知のカーソルの位置だけで、pro/・exam の差は出なかった
  - 並列をやめて、消した後（A3）→消す前（B4）の順に1本ずつ撮った: 計算済みスタイルの差 0。画素の差は 20 画面で、すべて既知のノイズ（検索欄のカーソル 16 画面、live/ の一覧 2 画面、pro/ の個人ページの全体画像の縦の帯 2 画面〈B1↔B2 にも同じ型が出ている〉）。title/・pro/・exam の差は出なかった
- 判断: 並列で撮ったときだけ出る字・アイコンの縁のアンチエイリアスの差で、消したことによる違いではない（計算済みスタイルは全画面で同じ、単独・同じ順・並列なしでは画素も同じ）。止まる条件（既知のノイズのほかの違い）には当たらないと判断して進めた

### 5. マージ前の確認と自己レビュー

- check-assets.yml を work/1213-srv で手動実行: run 49081790775、head 03fa987527、success
- 自己レビュー（新しい文脈の general-purpose のサブエージェント。docs/notes/self-review.md。渡したもの: 目的・決定、`git diff origin/cloudflare...HEAD` の style.css・style.min.css・docs/notes、観点〈決定のとおりか・本当に効いていなかったか・コメントが実物に合うか・受け持ちの外・コード規約〉）。結論は**要修正あり**。指示の手順3のとおり、直さずに止まった（マージしていない）
  - 確かめられたこと: SRV-51 の表を読んで差分と突き合わせ、消えたのは表A の「確か」99 行・表B の「確か」15 規則と、空になった 8 規則の頭・括弧・空行、直したコメントだけ（「怪しい」で消えたもの 0）。抜き取りで、上書きする規則が @media の外にあり、後にあるか詳細度が上であることと、表B の要素・クラスが HTML・JS・生成スクリプトに無いことを確かめた。style.min.css は style.css から作り直したものと一致（`cmp`。test_style_min 12 件 OK）
  - 指摘のうち 735・5731・6507 行は、自分でも実物の文を読んで、消した宣言を前提にしていることを確かめた

| 指摘 | 扱い |
|---|---|
| 要修正: style.css:735（#rh_results_table の節の頭）「.mj-table既定の56pxは画像80pxの行を基準にした値のため…」。56px の既定（`.mj-table tbody tr` の contain-intrinsic-size）は消した | 止まった（直していない。判断が必要なことへ） |
| 要修正: style.css:3478（houou/ の節の頭）「ホバーは .mj-table と同じ #d6e9f8」。houou/ の #d6e9f8 のホバー（旧 4523・4948 行）は消した。自分の確かめでは候補の行（`.mj-houou-suggest-item:hover`）に #d6e9f8 が残ると見て変えなかったが、節の頭の「ホバー」は表の行のホバーを指すと読める | 止まった（同上） |
| 要修正: style.css:3184（`.mj-race-title` の上）「中央寄せで…文字は期の数字と同じ大きさ(幅が狭ければ縮める)」。中央寄せ（display:grid・place-items）と font-size の clamp は消した | 止まった（同上） |
| 要修正: style.css:5731 `place-items: normal; /* 上の節の中央寄せを外す… */`。外す相手の `.mj-race-title { place-items: center }` は消した。コメントだけ直すか、宣言も消すか（今は初期値と同じ。消すのは「確か」の範囲の外） | 止まった（同上） |
| 要修正: style.css:6507「名前の欄は表の欄のまま(上の節の flex は中の .mj-houou-rank-who へ)」。上の節の `.mj-houou-rank-player { display: flex }` は消した | 止まった（同上） |
| 提案: style.css:3193「期: 大きな数字」・3223「字は期の数字と同じ大きさ」。土台の `.mj-race-stepper output b` の font-size は消え、大きさは houou-race 版が決める | 止まった（要修正と一緒に扱うのがよい） |
| 提案: style.css:3677 の `.mj-houou-players` の注記「--mj-houou-* の値…は .mj-race.mj-houou-players が --mj-n-* で決める」。`--mj-houou-l/m/s` は `.mj-houou` が決め、`--mj-houou-radius: 12px`・shadow の none も --mj-n-* ではない | 止まった（同上） |
| 提案: style.css:2024・2029 のセレクタの並びに `.mj-saikyo-n-hit-toggle:active`・`:focus-visible` が残る（同じ規則に生きているセレクタがあるので表B に入らない） | 意図どおり（「確か」の範囲の外。次の洗い出しに回す） |
| 提案: docs/decisions/site-review.md がコミットされていない | 意図どおり（レビューの途中は未コミットだった。03fa987527 でコミット済み） |
| 提案: コミット 10d2116b03 に本文が無い | 意図どおり（push 済み。以後は本文を付ける） |

- 撮影で立てた `python3 -m http.server`（8801・8802）は止めた

## 報告

- 状態: 判断待ち / 続き: CHAT-1213-SRV-53
- ブランチ: work/1213-srv
- ログ: https://github.com/retroeater/mj/blob/work/1213-srv/docs/logs/CHAT-1213-SRV-52.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-srv
- 確認用URL: プレビューあり（URL は最終報告に書かない。この指示ではプレビューで見ていない）。見た目は変わらない変更なので、版を見分ける印は style.min.css が 97 行の差で短くなっていること
- マージ: 未（自己レビューで要修正が出たため止まった。消したもの〈style.css: 表A 99 宣言・表B 15 規則・空になった 8 規則〉と style.min.css は work/1213-srv のコミット 23a7a50ebb にある）
- issue: #734・#528（どちらも閉じていない）
- 判断が必要なこと:
  - 自己レビューの要修正: 消した宣言を前提にしたままのコメントが5か所残る（style.css:735 の「.mj-table既定の56px」、3478 の「ホバーは .mj-table と同じ #d6e9f8」、3184 の `.mj-race-title` の「中央寄せ…同じ大きさ」、5731 の `place-items: normal` の「上の節の中央寄せを外す」、6507 の「上の節の flex」）。案A（推奨）: 5か所と提案の2つ（3193・3223 の「期の数字と同じ大きさ」、3677 の `--mj-houou-*` の注記）のコメントを実物に合わせて直し、差分だけ再レビューしてマージする。5731 の `place-items: normal` の宣言は、外す相手が無くなり初期値と同じだが、「確か」の範囲の外なのでコメントだけ直して残す。案B: 5731 の宣言も消す（撮り比べをやり直す）
  - #528 を閉じるか: SRV-50 の残り（`--mj-race-warm` と `.mj-houou-players` の6つの変数）はこの指示で片付くが、本文の「未決」の行（ナビ・色・見出し・部品）と、#270 から寄せた「旧い系統の直書きの色と角丸を集約するか」が残る。指示の「残りが無ければ閉じてよい」に当たらないと判断して閉じていない（マージ後も閉じない案を推奨）
  - 消した後に読まれなくなった :root の変数（`--bs-font-sans-serif`・`--bs-body-font-family`・`--bs-border-width`）は決定の外なので残し、コメントに書いた。消すかは「怪しい」と一緒に伺う
  - 撮り比べ: 3本を並列で撮ったときに限り、title/（暗390）などの数画素（字・アイコンの縁、最大 19/255）が消した後だけに出た。単独・同じ順・並列なしの撮り直しでは出ず、計算済みスタイルは全画面で同じなので、既知のノイズの外の違いには当たらないと判断した（経過の4）。この判断でよいか
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa457614）: https://github.com/retroeater/mj-logs/tree/main/guide/fa457614

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa457614/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
