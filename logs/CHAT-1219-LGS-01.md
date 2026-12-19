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

### 自己レビュー（2回目、be245cec9a の差分だけ）

| 指摘 | 扱い |
|---|---|
| 要修正: Chromium は `content-visibility: auto` の要素の `contain-intrinsic-width` を `auto none` として扱い、一度描いた店は画面の外の間、最後に描いた幅を見込みに使う。結果の並び（列の幅を指定しない grid）が押し広げられ、幅を狭めると面がはみ出す（1280→320 で scrollWidth 384、844→390 で面が右の余白に 10px 食い込む。iPhone を横から縦に回したときの形）。コメントの「幅は見込まない」も不正確 | 直した（1879fc49cd。`.mj-log-shop { min-width: 0 }` とコメント）。レビューの再現のスクリプトを直した後の版で回し、1280→320・844→390・414→375・390→320 のどれも scrollWidth が画面の幅と同じ、面の幅は 288・358・343・288px。最初の読み込みも 320〜1280px で同じく収まる。**この直しはレビューの往復（2回）の後なので、レビューを受けていない**（docs/notes/self-review.md「収束」。「判断が必要なこと」に書いた） |
| 確かめの要約: 最初の読み込みのはみ出しは be245cec9a で直った（直す前は 360px 以下で scrollWidth 368）。`.mj-log-shop` を使うのは assets/log.js だけ（live/ は `.mj-log-card`）。log-page.md の参照は正しい。フォーカスの枠のコメントは正しい（枠の色は title/ の紺でなく `.mj-houou` のアクセント色） | — |
| WebKit: 手元に WebKit の実行ファイルが無く確かめていない。レビューの知識では、Safari 18 で `content-visibility`、17 で `contain-intrinsic-*` が入り、効かない版では描画を後に回さないだけで崩れない（確かめていない） | 未確認の項目に書いた |

1回目の確かめて問題が無かったもの（レビューの返答の要約）: 打つたびに作るノードが減る形・開く部品が title/ の `buildPlayer()` と同じクラスと aria・高さ 56px・開閉の繰り返し・「もっと見る」を最後まで（22回・222店、id の重複なし、語を変えると 10店に戻る）・足した規則が `.mj-log-shop` の中に限られること・`test_style_min.py` 12件 OK・log.test.js 25件 OK・ページ内検索と Tab の移動の対象から外れないこと（`auto`）

## 報告

- 状態: 対応中
- ブランチ: work/1219-lgs
- ログ: https://github.com/retroeater/mj/blob/work/1219-lgs/docs/logs/CHAT-1219-LGS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-lgs
- 確認用URL:
- マージ:
- issue: #734
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2765e9c8）: https://github.com/retroeater/mj-logs/tree/main/guide/2765e9c8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2765e9c8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2765e9c8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2765e9c8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2765e9c8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2765e9c8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2765e9c8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bac48687.md
