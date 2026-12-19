# CHAT-1219-LGS-01

- 着手日時: 2026-12-18
- 対象issue: #734
- ブランチ: work/1219-lgs
- 着手時HEAD: bac48687

## 指示

【Claude作成】Claude Code 向け指示：log/ の検索欄で1字打つたびの描き直しを 200ms 以下にする（案A: 店10件・投稿3件まで・content-visibility）

Chat-Ref: CHAT-1219-LGS-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-lgs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
log/ の検索欄で1字打つたびの描き直しが、P4 の基準（CPU を6倍遅くした 390px の画面で 200ms 以下）を超えている（CHAT-1219-SRV-69 の測定で中央値 257〜423ms）。案A で直し、実装した形で測る。

### 決定（2026-12-19、平野さん）
- P4 の基準: 入力欄に1字打つたびの描き直しは、CPU を6倍遅くした 390px の画面で 200ms 以下にする（CHAT-1219-SRV-69 で記録。docs/decisions/site-review.md の 2026-12-19〈CHAT-1219-SRV-67〉の節。この記録は work/1219-srv-docs にあり、未マージのことがある）
- log/ の直し方は案A（CHAT-1219-SRV-69 の判断2）:
  - 最初に出す店を 20 件から 10 件にする
  - 店ごとの投稿を3件までにする。残りは店ごとに開く
  - 店のカード（`.mj-log-shop`）に `content-visibility: auto` を足す
- 採らなかった案: B（店10件と投稿3件だけ）、C（`content-visibility` だけ）、D（今のまま）

### 前提（チャット側。平野さんの決定ではない）
- 今の実物（チャット側が origin/cloudflare で読んだ。食い違えば止まる）: `assets/log.js` の `PAGE_SIZE = 20`（341行付近）と `INPUT_DELAY = 200`、`render()` の `hits.slice(0, state.shown)` と「もっと見る」のボタン（`.mj-log-more`、文言はほかのページと同じ「もっと見る」）、`shopCard()` が `hit.posts` を全件 `li.mj-log-post` にしている。style.css の `.mj-log-shop`（6829行付近）・`.mj-log-more`（6713・6892行付近の2か所）
- 測り方は CHAT-1219-SRV-69 の `## 経過`「log/ の打つたびの描き直し（P4）」と同じ形にする: ローカルの log/ を Playwright の Chromium、390×844、データを読んだ後に CPU 6倍遅く（`Emulation.setCPUThrottlingRate`）、1字打って 2.5秒の間の long-animation-frame の最大。語（「新」「宿」〈新の続き〉「ら」「た」「2」）を回ごとに順をずらして交互に、7回の中央値。直す前と直した後を同じ回の中で交互に測る
- 模擬（ブラウザの中だけの差し替え）では案A で 140〜160ms だった。実装した形では測っていない
- 店ごとに残りの投稿を開く部品は、新しく作らずにサイトの既存の「その場で開く行」（文字は本文の色、右端に ⌄ の印）にそろえられる見込み（SRV のチャットの見立て。どの部品かはチャット側で特定できていない（要確認））。候補として style.css の `.mj-houou-ask-more`・`.mj-houou-ask-more-chev`（「ほか N名」と top/ の「もっと見る」、ただし字は紺）、houou/ の期のカードの「⌄」（docs/decisions/houou.md の O1・P3）がある。合うものが無ければ、作らずに止まって候補を報告する
- 開いたかどうかは URL・localStorage に入れない（今の `?tag=` などの仕組みは変えない）。開く部品は `<button>` で `aria-expanded` を持ち、押す範囲は高さ 44px 以上（docs/notes/design.md）
- `scripts/tests/js/log.test.js` に、店の数と店ごとの投稿の数（3件まで・残りの件数）の検査を足す。画面に触れない部分は `core` に置く（docs/notes/log-page.md の作り）
- 見た目が変わるので、マージはプレビューを平野さんが見てから（LOG の系列の決まり）
- 範囲は `assets/log.js`・`style.css`・`style.min.css`・`scripts/tests/js/log.test.js`・`docs/notes/log-page.md`（「結果」の項の「20店ずつ」と、店ごとの投稿の出し方）・`docs/decisions/`・`docs/logs/`。log/index.html などの生成物は変えない見込み（要確認）

## 手順
1. 前提の「今の実物」を origin/cloudflare で確かめ、食い違えば止まる。#734 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、`assets/log.js`・style.css の `.mj-log-` の節を変えている未マージのブランチを確かめる
2. 案A を実装する。開く部品は既存の部品にそろえる（どの部品にしたかと理由をログに書く）。style.css に宣言を足したら `style.min.css` も作り直す（今の作り方のとおり）。テストを足し、直す前のコードで落ちることを確かめてから通す。docs/notes/log-page.md を直し、docs/decisions/operations.md の log/ の節に今日の決定（上の「決定」の2つ目）を、site-review.md の P4 を指して足す（同じ趣旨の記述が既にあれば置き換え・拡張でよい）
3. 前提の測り方で、直す前と直した後を測る。表（語ごとの7回の値と中央値、出た店・投稿の数）を `## 経過` に書き、200ms 以下になったかを書く。確かめ方には、ひらがな・変換中・指（touch）・タグとの組み合わせ・「もっと見る」と店ごとに開く操作の後の1字も入れる。平野さんが iPhone で見るページと操作を報告に書く。#734 に結果のコメントを書く（`## 経過` の表を引用する。本文・状態・ラベルは変えない）

## 止まる条件
- 前提の「今の実物」が食い違う
- 合う既存の開く部品が見つからない（候補を報告する）
- 実装した形で、どれかの語の中央値が 200ms を超えた（直し方を足さず、表と内訳を報告して止まる）
- 範囲の外のファイルを変える必要が出た。生成物（log/index.html・log/search.json など）に差分が出た
- テストが通らない
- 未マージの work/ ブランチが `assets/log.js` か style.css の `.mj-log-` の規則の同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-LGS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0. 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref・`LGS` の重複: 全ブランチのコミット・`docs/logs/CHAT-*-LGS-*.md` の履歴ともに0件（`git fetch --unshallow` の後）
- #734: open。最後の着手中は CHAT-1219-SRV-69（docs のみ、ログの状態は判断待ち〈work/1219-srv-docs〉）で、この指示はその判断2への回答。触るファイルは重ならない
- 作業ブランチ: `origin/work/1219-lgs` もローカルも無し → `git checkout -b work/1219-lgs origin/cloudflare`（着手時 HEAD bac48687）
- 前提の「今の実物」（origin/cloudflare）: `assets/log.js` 341 `PAGE_SIZE = 20`・342 `INPUT_DELAY = 200`・551 `hits.slice(0, state.shown)`・560「もっと見る」（`.mj-log-more`）・449 `for (const post of hit.posts)` で全件 `li.mj-log-post`。style.css 6829 `.mj-log-shop`、6713・6892 `.mj-log-more`。食い違いなし
- 未マージのブランチ: `assets/log.js`・style.css・style.min.css・log.test.js・log-page.md・operations.md を変えているのは origin/work/1204-prp-nenpyo（style.css +47）・origin/work/1215-prp（style.css +25・min）・origin/work/1218-eks（style.css +14・min）。3本とも `.mj-log-` を含む行の変更は0件（別の節）。止まる条件に当たらない
- 0章ゲート: #734 は包括の issue で、範囲の食い違いなし。CLAUDE.md・handover.md はこの指示で触らない
- #734 に着手中: https://github.com/retroeater/mj/issues/734#issuecomment-7856463732

### 開く部品の選び方

候補（指示文の挙げたもの＋ `aria-expanded` を持つ部品を assets/*.js で探した）:

| 部品 | 字の色 | 印 | `aria-expanded` | 高さ | 合うか |
|---|---|---|---|---|---|
| top/ の「もっと見る」・AI の答えの「ほか N名」（`.mj-houou-card.mj-houou-ask-more`・`.mj-houou-ask-more-chev`） | 紺（`--mj-n-accent`） | 右端に ⌄（14×8） | 無し（押すと消え、残りに置き換わる） | 44px | 字の色と `aria-expanded` が合わない |
| houou/ の期のカード（`.mj-houou-term-hit`・`.mj-houou-term-chev`） | 本文 | 右端に ⌄（22px） | あり | カード | カード全体に透明のボタンを重ねる形で、1行の「開く行」ではない |
| title/ の検索結果の行（`.mj-saikyo-n-row.mj-title-result-toggle`・`.mj-saikyo-n-toggle`、assets/title.js `buildPlayer()`） | 本文（`--mj-n-text`） | 右端に ⌄（14×8、灰色。開くと上を向く） | あり（`aria-controls`） | 56px | 合う |
| ⓘ の開閉（houou/ ランキング・top/ のお気に入り） | — | ⓘ | あり | — | 見出しの中の印で、行ではない |

- 選んだもの: title/ の検索結果の行。指示文の「その場で開く行（文字は本文の色、右端に ⌄ の印）」と `aria-expanded`・44px 以上をすべて満たす既存の部品はこれだけだった。クラス（`.mj-saikyo-n-row`・`.mj-title-result-toggle`・`.mj-saikyo-n-name`・`.mj-saikyo-n-toggle`）をそのまま付け、見た目・押したときの地・フォーカスの枠・開いたときの ⌄ の向きは既存の規則が持つ
- 足した CSS は置き方だけ（`.mj-log-shop .mj-title-result-toggle`: 面の左右の端まで広げる・上の区切り線・面の下端に付ける・下の角丸）
- 文言は「ほか N件」（assets/top_ask.js の `moreLabel()` と同じ形）。開いた後も同じ文言で ⌄ が上を向く（title/ と同じ）。残りの投稿は先頭3件の下（同じ `ul`）に足し、閉じると外す。残りは初めて開くときに作る（打つたびの描き直しでは作らない）

### 実装（06627f4a17）

- `assets/log.js`: `PAGE_SIZE` を 20 → 10 にして core へ移し、`POSTS_PER_SHOP = 3` と `visibleShops(hits, shown)`（[{hit, posts, rest}]）を core に足した。画面側は `postItem()` を切り出し、`restToggle()` を足し、`shopCard()` は先頭3件と、残りがあれば開く行
- `style.css`: `.mj-log-shop` に `content-visibility: auto; contain-intrinsic-size: auto 320px`（SRV-69 の模擬と同じ値）、開く行の置き方。`python3 scripts/build_style_min.py` で `style.min.css` を作り直した
- `scripts/tests/js/log.test.js`: 12店（投稿 1〜5件）で、先頭10店・店ごとの [出す件数, 残りの件数]・並びを変えないこと・「もっと見る」で残りの2店を確かめる1本。直す前の log.js（origin/cloudflare）に require 先を差し替えると、この1本だけが落ちる（24 pass / 1 fail）。直した後は `node --test scripts/tests/js/*.test.js` 320 pass / 0 fail、`python3 -m unittest discover -s scripts/tests` 3554 件 OK（skipped 1）
- `docs/notes/log-page.md`「結果」: 「20店ずつ」→「10店ずつ」、店の中の投稿の出し方と content-visibility と理由
- 生成物（log/index.html・log/search.json）は変えていない（`git diff --stat origin/cloudflare` に出ない）

### 見た目と動きの確かめで見つけて直したもの（ee01efbe0c）

ローカル（`python3 -m http.server`、直した後の log.js・style.min.css）を Playwright の Chromium で開いた。

- 開く行: 面の左右の端（16〜374px）まで広がり、面の下端に付く（差 0）。高さ 56px、字は本文の色（明 rgb(29,29,31)・暗 rgb(245,245,247)）、上の線は `--mj-n-line`。押すと 3件 → 32件、`aria-expanded="true"`、⌄ が上向き（`matrix(-1,0,0,-1,0,0)`）。もう一度押すと 3件に戻る。明暗とも同じ
- フォーカスの枠: log/ では `:is(.mj-houou, .mj-houou-race) button:focus-visible`（外側 2px）が title/ の `-2px` に勝ち、content-visibility の描画の切り取りで枠の下と左右が消えていた → `.mj-log-shop .mj-title-result-toggle:focus-visible { outline-offset: -2px }` を足した（撮り直して4辺が見えることを確かめた）
- 「もっと見る」: 押すと全部の店を作り直していたため、上の店が content-visibility の見込みの高さ（320px）に戻り、フォーカスを移した11店目が画面の外へずれた（「ら」で押した後 2.5秒で、11店目の上端が画面の上 -762px。直す前の版は 675px のまま動かない）→ 足す店だけを作ってボタンの前に置く形にした（`focusFrom` は要らなくなり消した）。直した後は 675 → 496px で画面の中に残る。「2」（28店）で2回押して 20店 → 28店、ボタンが消え、フォーカスは足した最初の店、`log_posts_*` の id は重複なし
- `?shop=`（カテゴリのカード）: 1店のときも先頭3件と「ほか N件」になる（決定の「店ごとに3件まで」のとおり）

### 自己レビュー（1回目、新しい文脈のサブエージェント、ee01efbe0c）

| 指摘 | 扱い |
|---|---|
| 要修正: `contain-intrinsic-size: auto 320px` は幅にもかかり、384px 未満の画面で店の面が 352px になって横にはみ出す（320px で scrollWidth 368、375px で面が結果の幅より 9px 広い。390px は正常） | 直した（be245cec9a。`contain-intrinsic-height: auto 320px`。320・360・375・390・768・1280px で scrollWidth が画面の幅と同じ、面の幅 288・328・343・358・368・368px） |
| 要修正: docs/notes/log-page.md の「仮置きの一覧」の「結果は20店ずつ」が古い | 直した（be245cec9a。「結果」の項を指す形） |
| 提案: 開いた投稿はボタンの上（同じ `ul` の末尾）に足される。title/ は開いた中身がボタンの下。開いた後に Tab・読み上げで先へ進むと次の店へ行く | 意図どおり（開閉の行を面の下端に置き、押した指の位置にボタンを残すため）。ただし読み上げの順の差なので「判断が必要なこと」に書いた |
| 提案: `?shop=` の1店の画面にも3件までがかかる。告知動画の `scripts/promo_video/log/capture.mjs` は撮り直すと「ほか N件」の行が映る（今のデータの先頭3件で確かめは通る） | 決定のとおり（店ごとに3件まで）。`?shop=` だけ全件にするかは「判断が必要なこと」に書いた。動画のスクリプトは範囲の外なので触らない |
| 提案: フォーカスの枠のコメントに、log/ では houou の規則に負けるので上書きが要るという理由を書く | 直した（be245cec9a） |

1回目の確かめて問題が無かったもの（レビューの返答の要約）: 打つたびに作るノードが減る形・開く部品が title/ の `buildPlayer()` と同じクラスと aria・高さ 56px・開閉の繰り返し・「もっと見る」を最後まで（22回・222店、id の重複なし、語を変えると 10店に戻る）・足した規則が `.mj-log-shop` の中に限られること・`test_style_min.py` 12件 OK・log.test.js 25件 OK・ページ内検索と Tab の移動の対象から外れないこと（`auto`）

### 自己レビュー（2回目、be245cec9a の差分だけ）

| 指摘 | 扱い |
|---|---|
| 要修正: Chromium は `content-visibility: auto` の要素の `contain-intrinsic-width` を `auto none` として扱い、一度描いた店は画面の外の間、最後に描いた幅を見込みに使う。結果の並び（列の幅を指定しない grid）が押し広げられ、幅を狭めると面がはみ出す（1280→320 で scrollWidth 384、844→390 で面が右の余白に 10px 食い込む。iPhone を横から縦に回したときの形）。コメントの「幅は見込まない」も不正確 | 直した（1879fc49cd。`.mj-log-shop { min-width: 0 }` とコメント）。レビューの再現のスクリプトを直した後の版で回し、1280→320・844→390・414→375・390→320 のどれも scrollWidth が画面の幅と同じ、面の幅は 288・358・343・288px。最初の読み込みも 320〜1280px で同じく収まる。**この直しはレビューの往復（2回）の後なので、レビューを受けていない**（docs/notes/self-review.md「収束」。「判断が必要なこと」に書いた） |
| 確かめの要約: 最初の読み込みのはみ出しは be245cec9a で直った（直す前は 360px 以下で scrollWidth 368）。`.mj-log-shop` を使うのは assets/log.js だけ（live/ は `.mj-log-card`）。log-page.md の参照は正しい。フォーカスの枠のコメントは正しい（枠の色は title/ の紺でなく `.mj-houou` のアクセント色） | — |
| WebKit: 手元に WebKit の実行ファイルが無く確かめていない。レビューの知識では、Safari 18 で `content-visibility`、17 で `contain-intrinsic-*` が入り、効かない版では描画を後に回さないだけで崩れない（確かめていない） | 未確認の項目に書いた |

### 測定（P4、最終のコード 1879fc49cd）

- 測り方: 前提のとおり。ローカルに2つ配った（直す前 = origin/cloudflare の `git archive` の log/・assets/・navbar.js・style.min.css・favicon.ico、直した後 = 作業ブランチの同じファイル。違うのは `assets/log.js` と `style.min.css` だけ〈md5 で確かめた〉。log/search.json は同じ）。Playwright の Chromium、`devices['iPhone 13']`（倍率3・指）の画面を 390×844 にし、データを読んだ後に `Emulation.setCPUThrottlingRate`、`keyboard.insertText` で1字打って 2.5秒の間の long-animation-frame（50ms 以上の枠だけが記録される。無ければ 0）の最大。語は「新・宿（新の続き）」「ら」「た」「2」の4組を回ごとに1組ずつずらし、語の間は欄を空にして 2秒待つ。1回ごとに直す前・直した後の順を入れ替えて同じ回の中で交互に、7回
- この機械では、6倍でも直す前が SRV-69 の値（257〜423ms）の 4割ほどに出る（CPU の遅くし方は機械の速さに対する倍率のため）。そこで、指示の 6倍に加えて、直す前が SRV-69 と同じくらいになる 15倍でも測った（補助。基準の判定は 6倍）
- 測定のスクリプトは scratchpad（消える）。最初に倍率1・画面 390×844 で測った回（直す前 98〜161ms、直した後 65〜75ms）と、途中の版（06627f4a17・ee01efbe0c）で測った回は、倍率・版が違うので表に入れていない

#### 指示の測り方（CPU 6倍）

| 打った字 | 直す前 中央値 | 直す前 7回（小さい順） | 直した後 中央値 | 直した後 7回（小さい順） | 出た店・投稿（前 → 後） |
|---|---|---|---|---|---|
| 新 | 152ms | 120/133/145/152/177/240/269 | 70ms | 0/55/64/70/84/105/129 | 20店・75件 → 10店・21件 |
| 宿（新の続き） | 124ms | 112/115/119/124/135/138/142 | 69ms | 55/55/66/69/73/81/82 | 20店・62件 → 10店・19件 |
| ら | 149ms | 140/147/148/149/150/240/256 | 64ms | 0/56/57/64/64/106/107 | 20店・83件 → 10店・16件 |
| た | 140ms | 123/123/124/140/145/218/219 | 74ms | 55/59/62/74/77/110/122 | 20店・57件 → 10店・19件 |
| 2 | 94ms | 82/84/93/94/104/105/165 | 65ms | 52/62/63/65/66/72/83 | 20店・23件 → 10店・11件 |

- 直した後はどの語も中央値 64〜74ms で 200ms 以下。直す前の店・投稿の数は SRV-69 の表と同じ（20店・75件ほか）
- この機械では直す前も 200ms 以下に出たので、6倍の表だけでは「超えていたものが下回った」ことは示せない（下の 15倍で補う）

#### 補助: CPU 15倍（直す前が SRV-69 と同じくらいになる倍率）

| 打った字 | 直す前 中央値 | 直す前 7回（小さい順） | 直した後 中央値 | 直した後 7回（小さい順） | 出た店・投稿（前 → 後） |
|---|---|---|---|---|---|
| 新 | 399ms | 283/352/399/399/480/655/693 | **202ms** | 132/162/167/202/203/251/299 | 20店・75件 → 10店・21件 |
| 宿（新の続き） | 381ms | 297/347/350/381/436/487/516 | 179ms | 159/168/173/179/193/200/204 | 20店・62件 → 10店・19件 |
| ら | 405ms | 368/372/381/405/406/659/667 | 178ms | 128/143/145/178/179/289/302 | 20店・83件 → 10店・16件 |
| た | 372ms | 315/347/362/372/375/590/606 | 188ms | 158/164/181/188/199/318/336 | 20店・57件 → 10店・19件 |
| 2 | 256ms | 219/240/255/256/267/299/448 | 184ms | 133/152/170/184/187/189/237 | 20店・23件 → 10店・11件 |

- 「新」の中央値が 202ms で 2ms 超えた。内訳: どの版でも、ページを開いて最初の1字が高い（直した後 237〜336ms、直す前 448〜693ms。各回の最初の1字は 新・ら・た・2・新・ら・た）。最初の1字を除くと、直した後の中央値は 新 167・宿 179・ら 145・た 181・2 170ms（5〜7回）。7回のうち「新」が最初だった2回（251・299ms）が中央値を押し上げた
- 途中の版（ee01efbe0c、min-width と高さだけの見込みの前）で同じ 15倍で測った回は、直した後 165〜188ms（新 175ms）で、どれも 200ms 以下だった。2回の差は回ごとの揺れの範囲と見ている（確かめていない）
- 6倍での最初の1字: 直した後 83〜129ms、直す前 165〜269ms

#### 追加の確かめ（直した後だけ、指の端末の模擬、5回）

| 操作 | 6倍 中央値 | 6倍 5回（小さい順） | 15倍 中央値 | 15倍 5回（小さい順） | 出た店・投稿・タグ |
|---|---|---|---|---|---|
| ひらがな ら（ページを開いて最初の1字） | 108ms | 106/106/108/112/113 | 316ms | 283/286/316/317/342 | 10店・16件 |
| ひらがな らー | 53ms | 0/0/53/55/74 | 137ms | 133/137/137/138/146 | 10店・14件 |
| ひらがな らーめ | 50ms | 0/0/50/53/53 | 123ms | 109/118/123/130/152 | 10店・14件 |
| ひらがな らーめん | 0ms | 0/0/0/51/52 | 115ms | 111/113/115/121/124 | 10店・14件 |
| 変換中 し（未確定、CDP の `Input.imeSetComposition`） | 63ms | 61/61/63/66/72 | 158ms | 148/150/158/166/166 | 10店・18件 |
| 変換中 しん（未確定） | 63ms | 58/62/63/68/68 | 171ms | 143/171/171/175/177 | 6店・6件 |
| 変換中 新（確定） | 51ms | 0/50/51/55/56 | 128ms | 118/120/128/130/133 | 10店・21件 |
| タグ: 「新宿」の候補の駅を指で選ぶ | 64ms | 61/63/64/67/74 | 158ms | 154/157/158/170/178 | 10店・17件・×新宿 |
| タグ＋1字 ら | 50ms | 0/0/50/51/53 | 115ms | 100/111/115/129/133 | 10店・13件・×新宿 |
| 「もっと見る」を指で押す（「ら」） | 54ms | 0/53/54/55/67 | 117ms | 105/114/117/119/126 | 20店・37件 |
| もっと見るの後の1字 ー | 0ms | 0/0/0/0/0 | 120ms | 103/117/120/121/124 | 10店・14件 |
| 店ごとに開く（「新」の最初の店、29件を作る） | 69ms | 59/65/69/71/90 | 186ms | 158/170/186/219/239 | 10店・50件 |
| 開いた後の1字 宿 | 61ms | 0/60/61/63/71 | 176ms | 159/175/176/179/190 | 10店・19件 |

- 6倍ではどれも 108ms 以下。15倍で 200ms を超えたのは、ページを開いて最初の1字（316ms）だけ（上の内訳と同じ形）
- 未確定の間も打つたびに探す（今の log.js のまま。変えていない）
- 「もっと見る」は ee01efbe0c の前（全部を作り直す形）では 6倍 92ms・15倍 206ms だった。足すだけにして 54・117ms

### 前の指示のたどり

この指示は CHAT-1219-SRV-69 の判断2への回答。SRV-69 は SRV-67・68 の判断への回答。SRV-67 の指示が挙げる SRV-66 は #775（誕生日のケーキと放送対局の輪）の別の論点なので数えない。この論点では3本目まで（4本目以降の知らせは要らない）

### #734 の結果のコメント

https://github.com/retroeater/mj/issues/734#issuecomment-7858123061 （6倍・15倍の表を引用。本文・状態・ラベルは変えていない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1219-LGS-02
- ブランチ: work/1219-lgs
- ログ: https://github.com/retroeater/mj/blob/work/1219-lgs/docs/logs/CHAT-1219-LGS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-lgs
- 確認用URL: プレビューあり（URL は最終報告。1879fc49cd のビルドは success で、log.js・style.min.css・log/index.html・log/search.json の sha256 が作業ブランチと一致）。見るページは log/。印: 検索欄に「新」と打つと、最初の店「一条流がんこ総本家分家」の面の下端に「ほか 29件 ⌄」の行が出る（直す前は 32件がすべて並ぶ）
- マージ: 未（「マージ: 判断待ちで止まる」。見た目が変わるので平野さんがプレビューを見てから）
- issue: #734（着手 issuecomment-7856463732、結果 issuecomment-7858123061。本文・状態・ラベルは変えていない）
- 判断が必要なこと（推奨は先頭）:
  1. マージしてよいか。iPhone で見てほしいこと（プレビューの log/）: (a) 検索欄に1字ずつ打ったときの引っかかり（「新」「宿」「ら」など。ひらがなの変換中も） (b) 店の面の下端の「ほか N件 ⌄」を押すと残りの投稿がその場で開き ⌄ が上を向く、もう一度押すと閉じる (c) 「もっと見る」で10店ずつ足され、押した位置のまま次の店が見える (d) 横向きから縦向きに回したときに面が横にはみ出さない (e) カテゴリのカード（`?shop=`）から開いた店も3件と「ほか N件」になること（下の4）
  2. 補助の 15倍の測定で「新」の中央値が 202ms（2ms 超え）。指示の測り方の 6倍では全部の語が 64〜74ms で、止まる条件（6倍の中央値が 200ms を超える）には当たらないと読んだ。15倍の超えは、ページを開いて最初の1字（直した後 237〜336ms）が7回のうち2回入ったため（除くと 145〜181ms）。A（推奨）: このままとし、P4 の判定は 6倍の表で行う。B: 最初の1字の内訳を調べる指示を別に出す（直し方は足していない）
  3. 自己レビュー2回目の要修正（画面を狭めたとき、画面の外の店が覚えた幅で面が横にはみ出す）を `.mj-log-shop { min-width: 0 }` で直した（1879fc49cd）。往復2回の後の直しなのでレビューを受けていない（docs/notes/self-review.md「収束」）。A（推奨）: 続きの指示で差分（1879fc49cd の style.css・style.min.css 6行）だけのレビューを受けてからマージする。B: Code の確かめ（4通りの幅の変化と 320〜1280px の最初の読み込みで、scrollWidth が画面の幅と一致）で足りるとしてマージする
  4. `?shop=`（カテゴリのカードから1店だけを開く画面）にも「店ごとに3件まで」がかかる（決定のとおりにした）。A（推奨）: このまま。B: `?shop=` だけ全件を出す（1店なので描き直しの重さは小さい）。なお告知動画の `scripts/promo_video/log/capture.mjs` は、撮り直すと「ほか N件」の行が映る（確かめの条件は今のデータの先頭3件で通る。範囲の外なので触っていない）
  5. 開いた残りの投稿はボタンの上（先頭3件の続き）に足し、ボタンは面の下端に残る。title/ は開いた中身がボタンの下。読み上げ・Tab では、開いた後に先へ進むと次の店へ行き、開いた投稿は戻って読む形になる。A（推奨）: このまま（押した指の位置にボタンが残り、閉じやすい）。B: title/ と同じくボタンの下に開く
- 未確認の項目:
  - 実機・WebKit では測っていない（手元に WebKit の実行ファイルが無い）。`content-visibility` は Safari 18、`contain-intrinsic-height` は Safari 17 から（レビューの知識で、確かめていない）。効かない版では描画を後に回さないだけで、店10件・投稿3件の分は効く。平野さんが iPhone のプレビューで上の1の (a)〜(e) を見れば済む
  - 6倍の値は機械の速さで変わる（この機械では直す前も 94〜152ms に出た）。SRV-69 の機械との比べは 15倍の補助で行った
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0595dcc）: https://github.com/retroeater/mj-logs/tree/main/guide/a0595dcc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0595dcc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md
