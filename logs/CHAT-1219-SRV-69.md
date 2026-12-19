# CHAT-1219-SRV-69

- 着手日時: 2026-12-19
- 対象issue: #734・#754
- ブランチ: work/1219-srv-docs（origin/cloudflare から作った）
- 着手時HEAD: e1d02c2976（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：SRV-67・68 の判断への回答を記録し、#754 の記録の誤りと P4 のレビューの観点を直し、残る3件を調べる
Chat-Ref: CHAT-1219-SRV-69
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1219-SRV-70・71 と別のセッションに貼ってよい。作業ブランチは別）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1219-srv-docs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1219-SRV-67・68 の「判断が必要なこと」への平野さんの回答と、CHAT-1219-SNU-17 の調べで分かった #754 の前提の誤りを記録に入れる。P4 の基準をレビューの観点に足す（ガイド文の規則を足すので、差分を平野さんが見てからマージする）。あわせて、残る3件（log/ の描き直しの時間・scrollbar-gutter の要否・「地の色」の件）を調べて報告する。ページ・コードは変えない。
決定（2026-12-19、平野さん）

* #754（最強戦の卓の写真）: D。CHAT-1219-SNU-17 の案1（srcset に原寸の URL を 3x で足す。コードだけ）と案2（パソコンで足りない 26 件を、平野さんが X の今のアイコンを確かめて SNS ブック【4】に入れる）の両方を行う。作業は最強戦の系列（SNU）に伝言で頼む（チャット側が渡す）。2026-12-19 の同じ件の決定（CHAT-1219-SRV-67 で記録した案A〈SKD に調べてもらう〉）は、調べが済んだのでこの決定で置き換える
* `img/125_arr_hoso.png` をやめる直し方: SRV-67 の判断1 の案A（透明の 1×1 の GIF〈data URI〉にして枠の灰色の地を見せる）。CHAT-1219-SRV-70 で行う
* `img/avatar.svg` を代える直し方: SRV-67 の判断2 の案A（名前の頭の1字の丸 `.is-initial` にそろえる）。CHAT-1219-SRV-70 で行う
* `img/twitter.svg` を X のアイコンに代える直し方: SRV-67 の判断3 の案A（`scripts/lib/sns_icons.py` の X を使う）。CHAT-1219-SRV-70 で行う。出どころの記録は「フリー素材」から「Bootstrap Icons（MIT）」に直す
* `favicon.ico`・`apple-touch-icon.png` の見直し: SRV-67 の判断4 の A と B の両方（ICO には紺の丸の外周に明るい細い縁を足す。SVG のアイコンを足し、暗い配色では地と字の色を入れ替える）。字のフォントは今と同じ「Alfa Slab One」（Regular 400。平野さんが favicon の生成サイトで、文字 R・字の色 #FFFFFF・地の色 #001E62・地の形 Circle で作ったもの）。CHAT-1219-SRV-71 で行う
* 各話のページの代わりの絵の取りこぼし（SRV-67 の判断5）: A。9・10 の直しと一緒に CHAT-1219-SRV-70 で直す
* P4 の基準（入力欄に1字打つたびの描き直しは、CPU を6倍遅くした 390px の画面で 200ms 以下）を docs/notes/self-review.md の観点に1行足す（SRV-67 の判断6 は A。ガイド文の規則を足すので、差分を見てからマージ）
* log/ の描く量を P4 の数で見直す（SRV-67 の判断7 は A。まず測る）
* style.css 7行目の `/*!` のコメント（SRV-68 の判断1）: A。次に style.css の宣言を変える指示で一緒に直す
* scrollbar-gutter（SRV-68 の判断2）: A。今も要るかを見た目で確かめ、要らなければ消す（消すのは別の指示）
* 「地の色」→「面の色」（SRV-68 の判断3）: B。閉じずに、今の実物でもう一度調べる

前提（チャット側。平野さんの決定ではない）

* CHAT-1219-SNU-17 の調べ（mj-logs の `logs/CHAT-1219-SNU-17.md`、#754 の issuecomment-7845483405）: CHAT-1211-SRV-31 の「元が 110×110、0.22〜0.41」は、srcset の 2x で選ばれた画像の `naturalWidth` を読んだための測り違い。実寸は 400×400 が大半で、割合は 0.45〜0.81（幅 390・倍率3）、0.63〜1.15（幅 1280・倍率2）。パソコンで足りないのは X の写真 349 件中 26 件
* 直す記録: #754 の本文の表の「1. 最強戦の卓」の 110×110・0.22〜0.41、docs/decisions/site-review.md の 2026-12-11（CHAT-1211-SRV-34）の記録の「最強戦の卓の写真〈元 110px〉」、CHAT-1219-SRV-67 で記録した決定1 の同じ数。置き換えの形（→ 置き換え: の注記）は docs/decisions の書き方に従う
* 同じ測り方をした CHAT-1211-SRV-31 のほかの写真（srcset のある順位表・pro/ の一覧など）の割合も、半分に出ている見込み（SNU の Code の見込みで、測り直していない）。段4で写真の srcset を直す前に、実寸で測り直すことを #734 にコメントで残す（測り直しはこの指示ではしない）
* 「地の色」の件の調べ: CHAT-1213-SRV-55 の提案（3644 は「大きさ（使う場所ごと）と地の色は後ろの節」、既存のコメントの語は「面の色」）が、CHAT-1219-SRV-68 で「今の実物と合わない」とされた。今の style.css で、該当のコメントが何を指しているか・どの語が正しいかを調べ、直す案を出す（直すのは style.css のコメントで、配信物は変わらない見込み）
* scrollbar-gutter の調べ: `html:has(.mj-video-list, .mj-live) { scrollbar-gutter: stable }` を外した場合と外さない場合で、動画の一覧と live/ の画面（390px・1280px、明暗）を撮り比べ、横のずれ（スクロールバーが出入りするときの幅の変化）が出るかを書く
* log/ の測定: P4 の条件（CPU を6倍遅く、390px）で、log/ の検索欄に1字打ったときの描き直しの時間を、交互に測った中央値で書く（CHAT-1212-SRV-37 の判断3 の持ち越し）。200ms を超えるなら、描く量を減らす案を推奨つきで出す
* self-review.md の追記は、追記先の今の内容を読み、既存の観点に統合する。容量の上限・純増の検知があれば測って報告する

手順

1. #734・#754 に着手のコメントを書く（本文・状態・ラベルは変えない。ただし #754 の本文の表の数の直しはこの指示で行ってよい）。CHAT-1219-SRV-67・68 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1219-SRV-69` を足す。上の「決定」と、#754 の記録の直しを docs/decisions に入れる。#754 の本文の表を直し、#734 に srcset の測り直しのコメントを書く
2. docs/notes/self-review.md に P4 の1行を足す（追記先の今の内容を読んでから）
3. 上の「前提」の3件（「地の色」・scrollbar-gutter・log/ の測定）を調べ、結果と直し方の案（推奨つき）を「判断が必要なこと」に書く。self-review.md の差分の全文をログに引用して、判断待ちで止まる（記録・調べのログも入れずに、全部を止める）

止まる条件

* #734・#754 が閉じている、同じ論点の open issue・他セッションの着手中コメントがある
* 決定の記録の追記先に、矛盾する決定があり、どちらが正か判断が要る（同じ趣旨の記述があるだけなら置き換え・拡張してよい。処理を報告に書く）
* 調べで、ページ・コード・CSS の宣言を変える必要が出た（変えずに報告する）
* 未マージの work/ ブランチが docs/notes/self-review.md の同じ節を変えている

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SRV-69.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミット無し。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け無し
- #734・#754 は open。着手中のコメントは、#734 は自分のセッション（SRV-67・68、完了済み）、#754 は CHAT-1219-SNU-17（結果のコメント issuecomment-7845483405 があり完了）。同じ論点の open の issue は無い（`search/issues` で「srcset 実寸」は #754 だけ）
- 未マージの work/ で docs/notes/self-review.md を変えているものは無い
- ログを 0bee4bf121 で先に push。着手のコメント: #734 issuecomment-7846129999、#754 issuecomment-7846130680

### 1. 記録の直し（5650d9d1e9）

- docs/decisions/site-review.md に `## 2026-12-19（CHAT-1219-SRV-69）` を足した（前提の直しと決定11件）。置き換えの注記を3か所に付けた:
  - 2026-12-11（CHAT-1211-SRV-34）の「直せない粗さ（最強戦の卓の写真〈元 110px〉…）」の行末に「→ 置き換え: 2026-12-19（CHAT-1219-SRV-69）（最強戦の卓の写真の分。「元 110px」は測り違い…）」
  - 2026-12-19（CHAT-1219-SRV-67）の #754 の案A の行末に同じ形の注記
  - 同じ節の画像8点の `img/twitter.svg` の「フリー素材」の行末に「→ 置き換え: …（出どころは Bootstrap Icons〈MIT〉）」
  - 矛盾する決定は無かった（前の決定は今回の決定が明示して置き換えるもの）
- docs/decisions/saikyo.md に、#754 の D の1行と site-review.md への参照を足した（最強戦の系列が読む分野のため）
- CHAT-1219-SRV-67・68 のログの `## 報告` の状態を「完了 / 続き: CHAT-1219-SRV-69」に
- #754 の本文: 表の「1. 最強戦の卓」の行を実寸の値（大半が 400×400〈349 件中 292 件、37 件が 400 未満〉・0.45〜0.81 / 0.63〜1.15・幅 1280 で足りないのは 26 件）に直し、表の上に訂正の注記（元の値と測り違いの理由、#734 で測り直す）を足した。題・状態・ラベルは変えていない
- #734 に srcset の測り直しのコメント（issuecomment-7846159242。段4で写真の `srcset` を直す前に実寸で測り直す・理由・測り方）

### 2. self-review.md（6f8983c2da）

- 追記先の今の内容（「渡すもの」の「観点」の箇条）を読み、「共通のクラスを変えたら…全ページを撮る」の次に、同じ「変えたら測る」の形で1行を足した
- 容量の上限・純増の検知: self-review.md は4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）の外で、check-assets.yml の上限の検査の対象外。60行 → 61行

差分の全文:

```diff
--- a/docs/notes/self-review.md
+++ b/docs/notes/self-review.md
@@ -26,6 +26,7 @@ Agent ツールで新しいサブエージェント（`general-purpose` など
 - 既存の形（`scripts/lib/` の共通関数・定数・同じ型のページ）を使っているか
 - ほかのページ・ワークフローを壊さないか（共有の定数・関数なら参照元）
 - 共通のクラスを変えたら、そのクラスを使う全ページを撮る
+- 入力欄の1字ごとの描き直し（検索欄の絞り込みなど）を変えたら、CPU を6倍遅くした 390px の画面で描き直しが 200ms 以下か測り、数をログに書いたか（P4。2026-12-19 の決定、docs/decisions/site-review.md）
 - 生成物の形（JSON〈`*/search.json` など〉、HTML の文言・形）を変えたときは、…（以下は変えていない行）
```

### 3. 調べ

#### 「地の色」の件

- CHAT-1213-SRV-55 の提案の「3644」は、今の style.css 3361 行の `.mj-houou-avatar` の上のコメント（行番号は SRV-55 以降の削除で動いた）
- 経緯（git log -L）: CHAT-1214-SRV-56 の cafea79fb2 が、houou/ の節のコメントの「地の色」を既存の語「面の色」にそろえた（3361 も「大きさ〈使う場所ごと〉と面の色は後ろの節」に）。同じ指示の 9f5ed05bce が、レビューの指摘（「面の色」は `--mj-n-surface` を指す語で、アイコンの地〈`--mj-n-avatar`〉と合わない）で「地〈--mj-n-avatar〉」に直した
- 今の実物: 3361「X のアイコン(大きさ〈使う場所ごと〉と地〈--mj-n-avatar〉は後ろの節)」。後ろの節の 5945 `.mj-houou-avatar { background: var(--mj-n-avatar) }`、5949・6232 で場所ごとの 40px、5166 で写真の無い丸の地も `--mj-n-avatar`。コメントは今の実物と合う
- 語の使い分け（今の style.css）: 「面の色」「面の地」= `--mj-n-surface`（5023「面の地」、3712・3813・3965・3994・5655・6007 の縁取り）。「ページの地の色」= `--mj-n-page`（2632）。`--mj-n-avatar` は「写真の無い選手の丸」（5032）。SRV-55 の提案は SRV-56 で処理済み（#734 への持ち越しの記録が残っていただけ）
- 直す案は下の「判断が必要なこと」3

#### scrollbar-gutter

- 規則: style.css 1101 `html:has(.mj-video-list, .mj-live) { scrollbar-gutter: stable }`。当たるページ: 動画の一覧4つ（wayhome・study・exam・mtsuku の index）と `.mj-live` の対局のページ（live/ 971・saikyo/ 666）
- 元の理由（git log）: #190 の全幅化（`.mj-fullbleed`、100vw）で縦のスクロールバーの幅ぶんの横溢れを出さない保険（2026-11 の 8cf27d7b80 の前のコメント）。SRV-64 で全幅の帯とそのコメントを消した
- 測り方: ローカル（`python3 -m http.server`、リポジトリの今の HTML・style.min.css）を Playwright の Chromium で開く。1280 は古典的なスクロールバー（`--hide-scrollbars` を外す、溝 15px）、390 は iPhone 13 の模擬（重ねるスクロールバー）。外す場合は `html{scrollbar-gutter:auto !important}` を差し込む。有り→無し→有りの順、明暗
- 結果:

| ページ | 画面 | 有り | 無し |
|---|---|---|---|
| 動画の一覧（wayhome・study）、1280×800 | 一覧のまま／絞り込んで0件 | 幅 1265 のまま（0件でも文書の高さ 847 > 800 でスクロールバーが残る） | 同じ（ずれない） |
| 動画の一覧（wayhome・study）、1280×1100 | 絞り込んで0件（文書の高さ 1100 = 画面、スクロールバーが消える） | 帯・欄・一覧の右端 1265 のまま | 右端が 1265 → 1280 に広がる（中央・右寄せの物が 7.5〜15px 動く。右上のナビのボタンが 15px 右へ） |
| 動画の一覧、390 | 同上 | 390 | 390（重ねるスクロールバーで差なし） |
| live/（`live/ourai/3/f.html`）・saikyo/（`saikyo/2019/20190223-s1-a.html`）、1280×800・1100・390 | 開いたまま | 差なし | 差なし（高さの変わる操作が無く、いつも画面より長い） |

- 明暗: 動画の一覧・対局のページは暗い配色の固定（style.css 688 `html:has(.mj-video-page) { color-scheme: dark }` ほか）で、明暗の撮影は同じ画素（cmp で一致）。図は1枚にした
- 図: `docs/logs/CHAT-1219-SRV-69/gutter-wayhome-1280x1100.jpg`（wayhome、1280×1100、絞り込んで0件の右上 360×420。左が有り、右が無し。無しでは右端の溝が消え、ナビのボタンが右へ寄る）
- まとめ: 動画の一覧では、背の高い PC の画面で絞り込むとスクロールバーが出入りし、この規則がその横のずれを止めている（今も要る）。`.mj-live` のページでは、測った状態では効いていない

#### log/ の打つたびの描き直し（P4）

- 測り方（SRV-37 と同じ形）: ローカルの log/ を Playwright の Chromium、390×844（iPhone 13 の模擬）、データを読んだ後に CPU 6倍遅く（`Emulation.setCPUThrottlingRate`）、1字打って 2.5秒の間の long-animation-frame の最大。語を回ごとに順をずらして交互に、7回の中央値。WebKit・実機は測っていない
- 今の log.js:

| 打った字 | 中央値 | 7回 | 出た店・投稿 |
|---|---|---|---|
| 新 | 423ms | 344/363/378/423/456/458/463 | 20店・75件 |
| 宿（新の続き） | 257ms | 168/228/244/257/302/308/384 | 20店・62件 |
| ら | 379ms | 350/350/377/379/400/402/429 | 20店・83件 |
| た | 363ms | 323/326/344/363/385/386/434 | 20店・57件 |
| 2 | 289ms | 245/265/266/289/289/296/343 | 20店・23件 |

- どれも 200ms を超える（SRV-37 の直した後の 194〜455ms と同じ程度）
- 内訳（log.js と style.min.css をブラウザの中だけで差し替えて測った。リポジトリは変えていない。5回ずつ交互）:
  - 1字の中の区分（遅くした時間）: 探す `search()` 約 15〜30ms、カードを作る約 20〜55ms、差し込みと再計算・配置 約 245〜370ms
  - カードを描かない: 67〜84ms（描く量の外の下限）
  - 写真を読まない（透明の画像）: 347〜473ms（変わらない。写真は lazy・async で、時間の元ではない）
  - `:has()` の規則45個を除いた style.min.css: 418〜437ms（変わらない）
  - 店を10件に: 283〜352ms。店ごとの投稿を3件までに: 284〜343ms。店を5件に: 229〜254ms
  - 店10件＋投稿3件まで: 198〜246ms（2回の測りで 198/211、208/246）
  - `.mj-log-shop { content-visibility: auto; contain-intrinsic-size: auto 320px }` だけ: 296〜301ms
  - 店10件＋投稿3件まで＋content-visibility: 140〜160ms
- 直し方の案は下の「判断が必要なこと」1
- 使ったスクリプトは scratchpad（消える）。測り直すときは上の条件で同じ形に書ける

## 報告

- 状態: 判断待ち / 続き: CHAT-1219-SRV-72
- ブランチ: work/1219-srv-docs
- ログ: https://github.com/retroeater/mj/blob/work/1219-srv-docs/docs/logs/CHAT-1219-SRV-69.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-srv-docs
- 確認用URL: なし（docs のみ）
- マージ: していない（「マージ: 判断待ちで止まる」。決定の記録・self-review.md・ログは作業ブランチだけ）
- issue: #734（着手 issuecomment-7846129999、srcset の測り直し issuecomment-7846159242）、#754（着手 issuecomment-7846130680、本文の表の「1. 最強戦の卓」の行と訂正の注記を直した。題・状態・ラベルは変えていない）
- 判断が必要なこと（推奨は先頭）:
  1. self-review.md の P4 の1行（差分の全文は `## 経過` の「2. self-review.md」）をこのまま cloudflare へ入れてよいか。よければ、決定の記録・ログと一緒にマージする（docs のみ）
  2. log/ の打つたびの描き直し（今は 1字で中央値 257〜423ms、P4 の 200ms を超える。`## 経過` の表）の直し方
     - A（推奨）: 最初に出す店を20件→10件、店ごとの投稿を3件までにし（残りは店ごとに開く）、店のカードに `content-visibility: auto` を足す。ブラウザの中だけの差し替えで 140〜160ms。悪い点: 見た目が変わる（店ごとの投稿の残りを開く部品が要る）。log/ の JS と style.css の宣言を変える
     - B: 店10件＋投稿3件までだけ（CSS を変えない）。198〜246ms で 200ms の境の前後
     - C: `content-visibility: auto` だけ（見た目は変わらない）。296〜301ms で超えたまま
     - D: 今のまま（P4 を超えたままと記録する）
     - log/ は LGN の系列の受け持ち。A・B・C は伝言で頼むか SRV で直すかもチャット側の判断
  3. scrollbar-gutter（`html:has(.mj-video-list, .mj-live)`）
     - A（推奨）: 残す。動画の一覧では、背の高い PC の画面（1280×1100）で絞り込んで0件にすると、無しでは右端が 15px 広がり、ナビのボタン・帯が動く（図 `docs/logs/CHAT-1219-SRV-69/gutter-wayhome-1280x1100.jpg`）。理由のコメント（「絞り込みでスクロールバーが出入りしても横にずれないように」）を、style.css 7行目の `/*!` の直しと同じ「次に style.css の宣言を変える指示」で足す
     - B: A に加えて、セレクタから `.mj-live` を外す（測った状態では対局のページに効いていない。宣言の変更）
     - C: 消す（動画の一覧で横のずれが出る）
  4. 「地の色」→「面の色」（SRV-55 の 3644 の提案）
     - A（推奨）: 直さずに閉じる。CHAT-1214-SRV-56 で処理済み（「地の色」→「面の色」にそろえた後、アバターは `--mj-n-avatar` なので「地〈--mj-n-avatar〉」に直した）。今のコメントは後の節の規則と合う。#734 の持ち越しの記録だけが残っていた
     - B: 「地〈--mj-n-avatar〉」を「写真の無い選手の丸の色〈--mj-n-avatar〉」のように、変数の注記（5032）の言い方にそろえる（コメントだけ）
- 未確認の項目:
  - log/ の時間は Chromium で CPU を6倍遅くした模擬だけ（WebKit・実機は測っていない）。A〜C の数はブラウザの中だけの差し替えで、実装した形では測っていない
  - scrollbar-gutter は Chromium の古典的なスクロールバー（Windows・Linux の形）で見た。macOS の既定（重ねるスクロールバー）では差が出ない見込みで、実機では見ていない。対局のページは開いたままの状態だけで、検索の候補を開くなどの操作の間は見ていない
  - mj-logs への写し: 82973421c1 の push から15分、mj-logs の `logs/CHAT-1219-SRV-69.md` は着手時の版のままだった（同期の起動は push の後の予定の回に依る。この追記の push で改めて確かめる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4455781a）: https://github.com/retroeater/mj-logs/tree/main/guide/4455781a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4455781a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4455781a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4455781a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4455781a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4455781a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4455781a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md
