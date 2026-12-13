# CHAT-1213-SRV-51

- 着手日時: 2026-12-13
- 対象issue: #734・#528
- ブランチ: work/1213-srv（マージ済みのものを origin/cloudflare まで進めて使う）
- 着手時HEAD: 60a04723db（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：style.css 全体で、後の規則に上書きされて効いていない宣言を洗い出す（調べるだけ）
Chat-Ref: CHAT-1213-SRV-51
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1213-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1213-SRV-47・49・50 のレビューのたびに、同じ型の残り（後の規則に上書きされて、どの要素にも効いていない宣言）が少しずつ見つかった。1件ずつ直すのをやめ、style.css 全体の数と場所を一度に洗い出して、消す範囲を平野さんが決められるようにする。

### 決定（2026-12-13、平野さん）

- SRV-50 の判断1・2: 案A。まず style.css 全体で、上書きされて効いていない宣言を仕組みで洗い出す（調べるだけ。この指示ではコードを変えない）。一覧を見てから、消す範囲を決める
- SRV-50 で見つかった2つ（`.mj-race.mj-houou-race` の `--mj-race-warm: #c2410c` とそれを指すコメント、`.mj-houou-players` に残る6つの変数と上のコメントの「比較ページ(players/compare.html)」）も、この洗い出しに含める

### 前提（チャット側。平野さんの決定ではない）

- 洗い出しの方法は実物に合わせて決めてよい。例: (1) 静的に、同じ要素の集まりに当たる後の規則（同じか高い詳細度）が同じ性質・変数を定め直している宣言を探す (2) 生成済みのページをブラウザで開き、宣言ごとに「その宣言が勝つ要素が1つでもあるか」を見る。どちらの方法か、見たページの範囲、方法の限界（JS が後から付けるクラス・状態〈:hover・開いた状態など〉・@media の条件で見逃す・誤る見込み）をログに書く
- 全ページを開くのが重ければ、SRV-49 と同じく最上位のフォルダごとの見本にしてよい（範囲をログに書く）。JS で付くクラスは assets/ の JS を読んで補う
- 「効いていない」の判定が怪しいもの（状態や JS のクラスで勝つかもしれないもの）は、確かなものと分けて書く
- あわせて、セレクタがどのページのどの要素にも当たらない規則（宣言でなく規則ごと使われていないもの）も、別の表で数える。JS が作る要素に当たる規則を誤って数えないよう、同じく確かなものと怪しいものを分ける
- 新サイトに移っていない古いページの規則が多く混ざっている見込み。表に「どの系統の規則か」（新サイト・番組・旧サイト・r/ など、分かる範囲で）の列を付ける

## 手順

1. 作業ブランチを用意する。#734・#528 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. 洗い出す。結果を2つの表にして、ログに全件で書く（略さない）。
   - 表A（効いていない宣言）: 行番号・セレクタ・宣言・上書きしている規則（行番号）・系統・確かさ（確か／怪しい〈理由〉）
   - 表B（どこにも当たらない規則）: 行番号・セレクタ・宣言の数・系統・確かさ
   - それぞれの合計と、系統ごとの数
3. `## 報告` の「判断が必要なこと」に、消す範囲の案（例: 確かなものだけ・系統ごとに段を分ける）と、それぞれで見込まれる手間（撮り比べるページの数など）を書いて止まる。#734・#528 に判断待ちのコメントを書く。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。#734・#528 のどちらかが閉じている
- 洗い出しで、ログと決定のファイルのほかを変える必要が出た（変えずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（表A・表B を全件で含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SRV-51.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾: 指示文の最後の行と一致
- 同じ Chat-Ref のコミット: `git log --all --grep=CHAT-1213-SRV-51` で0件
- issue: #734・#528 とも open
- 冒頭の雛形の行: Chat-Ref・マージ・貼る時機・共通手順とも有り。欠けなし
- 「マージ: 承認済み（条件つき）」: 該当なし（ドキュメントのみ）
- 作業ブランチ: origin/work/1213-srv は origin/cloudflare に入り済み、ローカルは origin/cloudflare の祖先。docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり `git merge --ff-only origin/cloudflare`（60a04723db）
- 着手中コメント: #734（issuecomment-7666767293）・#528（issuecomment-7666767432）
- コードは変えていない（style.css を含め、作業ブランチの差はこのログと決定だけ）

### 方法（前提の (2) を土台に、(1) の静的な確かめで補った）

1. **style.css を規則と宣言に分けた**（Python。コメントを外して行番号を保ち、`@media` の条件を付け、`@keyframes` の中は除いた）。規則 1166・宣言 3718。行番号は 60a04723db の style.css
2. **ブラウザで、宣言ごとに「勝つ要素が1つでもあるか」を見た**（Playwright の Chromium、`git archive HEAD` を 127.0.0.1 で配信、外への要求は止めた。UA に `mj-internal`）
   - ページごとに、規則のセレクタ（下の 3 の手直しをしたもの）で `querySelectorAll` し、当たった要素（と ::before などの擬似要素）ごとに、性質（`margin` などの一括指定は Chromium で個別の性質に展開）ごとのカスケードを自分で計算した: `!important` → 詳細度（`:is()`・`:not()`・`:has()` は引数の最大、`:where()` は 0）→ 書いた順。`@media` は `matchMedia` で、その条件で成り立つものだけを入れた
   - その宣言が1つの性質でも勝った要素があれば「効いている」。どの条件・どのページでも勝たなければ表A。規則がどの要素にも当たらなければ表B
   - 比べるのは style.css の中どうしだけ（assets/calendar.css・assets/top.css・HTML の style 属性・JS が書く style は数に入れていない。これらに負けている宣言は「効いている」側に数えられているので、表A は少なめに出る）
3. **状態の擬似クラス**（`:hover`・`:focus`・`:focus-visible`・`:focus-within`・`:active`・`:visited`・`:target`）は、`:not()` の外では「成り立つ」とみなして外した。そのうえで、上書きする側の規則の状態の条件が、上書きされる側の条件に含まれるとき（上書きされる側が成り立つときは必ず上書きする側も成り立つとき）だけ「上書き」とした（`.x{…}` を `.x:hover{…}` が上書きしても、ふだんの `.x` は効いているので数えない）
4. **見本のページ**: 公開対象の HTML 3798 ページを「最上位のフォルダ × 2段目のフォルダ（3段以上のとき）× 深さ」の 51 組に分け、10 ページ以下の組は全部、それより大きい組は等間隔に max(2, ⌈件数/150⌉) ページ（pro/ の個人ページ 1099 件からは 8 ページ）。これに、個人成績（houou・ouka・jwrc・wrcr・saikyo の players/）で選手を出した画面 18 を足して **184 画面**。期の節の欄は2つ開いた
5. **条件**: 明・暗 × 幅 390・800・1280 の 6 つ、印刷（`emulateMedia print`、1280）、動きを減らす（`prefers-reduced-motion: reduce`、1280）の **8 条件**。184 画面 × 8 条件 = 1472 回、取り込みの失敗 0（あとで幅 520 の明暗を足して 10 条件・1840 回。下の「確かめ」）。どの `@media` も、少なくとも1つの条件で成り立った
6. **確かさの判定**（静的な索引で補った）: 公開対象の HTML 3798 ページの class・id・タグ、ページの JS（assets/ などの 20 ファイルと HTML の中の `<script>`。vendor は除いた）の文字列に出る語、生成スクリプト（scripts/ の .py、テストを除く）に出る語を集めた
   - JS の文字列に出る語は「JS が付け得るクラス」とみなした（`querySelector`・`closest`・`matches`・`classList.contains` など読むだけの呼び出しの引数は除く）。`'… ink' + t` のように + でつなぐ文字列の末尾の語と、テンプレートの `${` の前の語は接頭辞とみなした（3文字以上）
   - JS が変える属性: `setAttribute`・`toggleAttribute`・`removeAttribute` の名前、`.hidden =` などの代入、`.dataset.x =`
   - 表A の「怪しい」: (a) 上書きする側の規則が、JS が付けるクラスか JS が変える属性に左右される（その状態でないときは上書きされない見込みがある）、(b) その規則の要素を JS だけが作る（HTML に無いクラス。見本の外の状態がある）、(c) 同じ規則の後の宣言に負ける（古いブラウザ向けの代替の見込み）。どれにも当たらなければ「確か」
   - 表B の「確か」: セレクタの全部の部分について、当たるのに要るクラス・id・タグ（`:not()`・`:is()`・`:where()`・`:has()` の中は除く）のどれかが、HTML にも JS の文字列にも生成スクリプトにも出ないもの。それ以外は「怪しい」とし、理由（JS が付けるクラス・生成スクリプトに出るクラス〈データしだいで出る〉・クラスは HTML にある〈見本の外のページか状態の組み合わせ〉・状態や属性の条件・クラスの無いセレクタ）を付けた
7. **系統**: style.css の「/* ==== … ==== */」の区分の見出しから決めた（表の「系統」の列。区分の中に別の系統の規則が混ざっていることはある）

### 限界（見逃す・誤る見込み）

- 見本の外のページ（同じ組の別のページ）にだけある要素・クラスの組み合わせは見ていない。表B の「クラスは HTML にある」はこれに当たる見込みのもの
- JS が後から付けるクラス・作る要素は、読み込み直後と期の節の欄を開いた状態しか見ていない（メニューを開く・検索に打つ・並べ替える・地図を動かすなどの状態は見ていない）。その分は「怪しい」に回した
- 状態の擬似クラスは「成り立つ」とみなしたので、`:hover` などでだけ当たる規則は表B に出ない（当たったとみなす）。逆に `:checked`・`:disabled`・`[open]` などは読み込んだときの状態だけを見た
- 幅は 390・800・1280 だけ。境目は `(max-width: 480px)`・`(min-width: 576px)`・`(min-width: 1200px)` の3つで、区間は 〜480・481〜575・576〜1199・1200〜 の4つ。**481〜575 の区間は踏んでいない**ので、「〜480 では max-width の規則に、576〜 では min-width の規則に上書きされ、481〜575 でだけ効く」宣言は誤って表A に入りうる
- `@media (hover: hover)` は headless の Chromium で成り立った。指で触る端末（hover: none）でだけ効く宣言の区別はしていない
- ブラウザ専用の擬似要素（`::-webkit-search-decoration` など）は Chromium の `CSS.supports` が読めないと返したので判定の外にした（下の「判定外」）
- Safari・Firefox だけが読む宣言（`-webkit-backdrop-filter`）も判定の外。Chromium での判定なので、ほかのブラウザでだけ効く宣言を表A に入れる見込みが残る（表A の「同じ規則の後の宣言に負ける」はこの型）

### 確かめ（「確か」の表A を実物で確かめた）

- 表A の「確か」の 99 宣言の値をすべて `initial` に変えた style.css から style.min.css を作り（scripts/build_style_min.py の `minify`）、その規則が見本で当たったページ（規則ごとに最大5件を記録した分の和、43 ページ）を、元の版と並べて開いて、全要素（::before・::after を含む）の全性質（変数を含む）の計算済みスタイルを比べた。明 390・暗 390・明 800・明 1280・暗 1280 の 5 条件 × 43 ページ = 210 回
  - 差が出たのは 5 回で、どれも番組の個別ページ（mtsuku・exam・live）の 1280 幅の `.mj-video-episodes` の左右の margin（0px と 82.5px／90px の入れ替わり、向きは両方）。同じ版どうし（元の版を2回）で比べても同じ型の差が2回出たので、読み込みの間合いのノイズ。この要素の margin を除いて5ページを全要素で比べ直し、差は 0
  - 99 宣言のどれも、見本のページの見た目（計算済みスタイル）を変えていない
- SRV-50 で見つかった2つも表A の「確か」に入った: `.mj-race.mj-houou-race` の `--mj-race-warm: #c2410c`（4877 行、5901 行が上書き）、`.mj-houou-players` の6つの変数（3848〜3853 行、5913 行が上書き）。それを指すコメント（4874 行の「R-01 の色〈--mj-race-warm〉」、3844〜3846 行の「比較ページ(players/compare.html)」と「字とラベルの色は …」）は宣言でないので表に無い。宣言を消すときに一緒に直す対象
- 幅 520（481〜575 の区間）を足して回し直した（184 画面 × 明暗）。当たる規則が 4（表B から外れた）、効いている宣言が 15 増え、表A は 376 → 375、表B は 283 → 279 になった（下の表は足した後）
- 表B の「確か」15 規則は、セレクタに要るクラス・タグが HTML・JS・生成スクリプトのどこにも出ないもの（例: `.mj-saikyo-n-hit-toggle` は style.css にしか無い。`hr`・`pre`・`kbd` などは今の HTML に無い。Bootstrap から移した規則〈#734〉のうち 11 がこれ）

### 結果

#### 合計

- 表A（効いていない宣言）: 375 件（確か 99・怪しい 276）。規則の数 170
- 表B（どこにも当たらない規則）: 279 規則・宣言 822 個（確か 15・怪しい 264）
- 判定外: ブラウザ専用の擬似要素の規則 5、見本のどの条件でも @media が成り立たなかった規則 0、Chromium が読まない宣言 2（下の「判定外」）
- 母数: 規則 1166・宣言 3718

#### 系統ごとの数

| 系統 | 規則の数 | 表A 確か | 表A 怪しい | 表B 確か | 表B 怪しい |
|---|---|---|---|---|---|
| 共通の土台（Bootstrap から移した） | 80 | 6 | 6 | 11 | 22 |
| 共通 | 19 | 0 | 0 | 0 | 5 |
| 旧サイト（表のページ） | 23 | 1 | 1 | 1 | 0 |
| r/ と旧サイトの成績表 | 6 | 0 | 0 | 0 | 0 |
| 共通（ページ末尾の説明文） | 4 | 1 | 0 | 0 | 0 |
| 番組（帰り道ほか） | 83 | 2 | 0 | 0 | 22 |
| 最強戦 saikyo/ | 138 | 7 | 8 | 3 | 51 |
| タイトル戦 title/ | 48 | 0 | 3 | 0 | 17 |
| 放送対局 live/ | 32 | 1 | 0 | 0 | 2 |
| 順位変動 race/ の土台 | 40 | 33 | 52 | 0 | 6 |
| 鳳凰戦 houou/（新サイトに寄せる前の形） | 236 | 42 | 186 | 0 | 36 |
| pro/ | 115 | 1 | 6 | 0 | 22 |
| 新サイトの基本の形（houou/ 系） | 194 | 1 | 10 | 0 | 11 |
| 共通ナビ | 51 | 0 | 0 | 0 | 36 |
| log/ | 43 | 1 | 3 | 0 | 21 |
| about/ | 4 | 0 | 0 | 0 | 0 |
| 印刷 | 2 | 0 | 0 | 0 | 0 |
| houou/forecast/ | 48 | 3 | 1 | 0 | 13 |
| 合計 | 1166 | 99 | 276 | 15 | 264 |

#### 表A（効いていない宣言、全件）

| 行 | セレクタ | 宣言 | 上書きしている規則（行） | 系統 | 確かさ |
|---|---|---|---|---|---|
| 20 | `:root` | `--bs-link-color-rgb: 13,110,253` | 509・5868 | 共通の土台（Bootstrap から移した） | 怪しい（上書きする 5868 行が条件つき（JS が付けるクラス .mj-404）） |
| 21 | `:root` | `--bs-link-hover-color-rgb: 10,88,202` | 509・5868 | 共通の土台（Bootstrap から移した） | 怪しい（上書きする 5868 行が条件つき（JS が付けるクラス .mj-404）） |
| 43 | `body` | `font-family: var(--bs-body-font-family)` | 486 | 共通の土台（Bootstrap から移した） | 確か |
| 158 | `ol ol, ol ul, ul ol, ul ul` | `margin-bottom: 0` | 4252 | 共通の土台（Bootstrap から移した） | 怪しい（上書きする 4252 行が条件つき（JS が付けるクラス .mj-houou-rounds）） |
| 266 | `figure` | `margin: 0 0 1rem` | 4280 | 共通の土台（Bootstrap から移した） | 怪しい（上書きする 4280 行が条件つき（JS が付けるクラス .mj-houou-chart）） |
| 276 | `table` | `border-collapse: collapse` | 636・4492・5631・7855 | 共通の土台（Bootstrap から移した） | 確か |
| 280 | `caption` | `padding-top: .5rem` | 459 | 共通の土台（Bootstrap から移した） | 怪しい（上書きする 459 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 281 | `caption` | `padding-bottom: .5rem` | 459 | 共通の土台（Bootstrap から移した） | 怪しい（上書きする 459 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 287 | `th` | `text-align: inherit` | 576・646・5643・5652・6549・6557・6628・7753 | 共通の土台（Bootstrap から移した） | 確か |
| 288 | `th` | `text-align: -webkit-match-parent` | 576・646・5643・5652・6549・6557・6628・7753 | 共通の土台（Bootstrap から移した） | 確か |
| 446 | `summary` | `display: list-item` | 7731 | 共通の土台（Bootstrap から移した） | 確か |
| 447 | `summary` | `cursor: pointer` | 7731 | 共通の土台（Bootstrap から移した） | 確か |
| 677 | `.mj-table tbody tr` | `contain-intrinsic-size: auto 56px` | 826・869 | 旧サイト（表のページ） | 確か |
| 728 | `.visually-hidden-focusable:focus` | `position: relative` | 471 | 旧サイト（表のページ） | 怪しい（上書きする 471 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 878 | `.mj-lead` | `max-width: 720px` | 892・899・904・1645・3265・3663 | 共通（ページ末尾の説明文） | 確か |
| 1229 | `.mj-video-card-link` | `color: var(--mj-v-fg)` | 971 | 番組（帰り道ほか） | 確か |
| 1586 | `.mj-video-prevnext-link` | `color: var(--mj-v-fg)` | 971 | 番組（帰り道ほか） | 確か |
| 1647 | `body:has(.mj-saikyo) .mj-lead` | `padding-right: var(--mj-saikyo-gutter)` | 1704 | 最強戦 saikyo/ | 怪しい（上書きする 1704 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）） |
| 1648 | `body:has(.mj-saikyo) .mj-lead` | `padding-left: var(--mj-saikyo-gutter)` | 1704 | 最強戦 saikyo/ | 怪しい（上書きする 1704 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）） |
| 1657 | `.mj-saikyo` | `padding: 12px var(--mj-saikyo-gutter)` | 1698 | 最強戦 saikyo/ | 怪しい（上書きする 1698 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）） |
| 1658 | `.mj-saikyo` | `font-size: 14px` | 1678 | 最強戦 saikyo/ | 怪しい（上書きする 1678 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）） |
| 1935 | `.mj-saikyo-n-chev` | `-webkit-mask: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000…` | 1928 | 最強戦 saikyo/ | 怪しい（同じ規則の後の宣言に負ける（古いブラウザ向けの代替の見込み）） |
| 2056 | `.mj-saikyo-n-search` | `gap: 8px` | 1727 | 最強戦 saikyo/ | 確か |
| 2057 | `.mj-saikyo-n-search` | `padding: 0 16px` | 1727 | 最強戦 saikyo/ | 確か |
| 2058 | `.mj-saikyo-n-search` | `border-radius: 12px` | 1727 | 最強戦 saikyo/ | 確か |
| 2059 | `.mj-saikyo-n-search` | `background: var(--mj-n-surface)` | 1727 | 最強戦 saikyo/ | 確か |
| 2065 | `.mj-saikyo-n-search:focus-within` | `outline-offset: 2px` | 1741 | 最強戦 saikyo/ | 確か |
| 2070 | `.mj-saikyo-n-search svg` | `width: 18px` | 1735 | 最強戦 saikyo/ | 確か |
| 2071 | `.mj-saikyo-n-search svg` | `height: 18px` | 1735 | 最強戦 saikyo/ | 確か |
| 2207 | `.mj-saikyo-n-year-title a:focus-visible` | `outline: 2px solid var(--mj-n-navy)` | 5931 | 最強戦 saikyo/ | 怪しい（この規則の要素は JS だけが作る（.mj-saikyo-n-year-title。見本の外の状態がある）） |
| 2208 | `.mj-saikyo-n-year-title a:focus-visible` | `outline-offset: 2px` | 5931 | 最強戦 saikyo/ | 怪しい（この規則の要素は JS だけが作る（.mj-saikyo-n-year-title。見本の外の状態がある）） |
| 2241 | `body:is(.mj-saikyo-n-page, .mj-title-n-page) .mj-saikyo-n-more` | `display: block` | 454 | 最強戦 saikyo/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 2720 | `.mj-title-holders[hidden]` | `display: none` | 454 | タイトル戦 title/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 2741 | `.mj-title-holder-card` | `color: #fff` | 1674 | タイトル戦 title/ | 怪しい（上書きする 1674 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）） |
| 2975 | `.mj-title-video` | `color: inherit` | 1674 | タイトル戦 title/ | 怪しい（上書きする 1674 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）） |
| 3188 | `.mj-live-subheading` | `margin: 16px 0 8px` | 3252 | 放送対局 live/ | 確か |
| 3284 | `.mj-race` | `--mj-race-ink: #0e1116` | 5901 | 順位変動 race/ の土台 | 確か |
| 3285 | `.mj-race` | `--mj-race-panel: #ffffff` | 5901 | 順位変動 race/ の土台 | 確か |
| 3286 | `.mj-race` | `--mj-race-bg: #ffffff` | 5901 | 順位変動 race/ の土台 | 確か |
| 3287 | `.mj-race` | `--mj-race-line: rgba(14, 17, 22, 0.1)` | 5901 | 順位変動 race/ の土台 | 確か |
| 3288 | `.mj-race` | `--mj-race-soft: rgba(14, 17, 22, 0.06)` | 5901 | 順位変動 race/ の土台 | 確か |
| 3289 | `.mj-race` | `--mj-race-warm: #e8590c` | 5901 | 順位変動 race/ の土台 | 確か |
| 3290 | `.mj-race` | `--mj-race-cool: #1c6fc4` | 5901 | 順位変動 race/ の土台 | 確か |
| 3291 | `.mj-race` | `--mj-race-row: 34px` | 3644 | 順位変動 race/ の土台 | 確か |
| 3292 | `.mj-race` | `--mj-race-ctl: 46px` | 3644 | 順位変動 race/ の土台 | 確か |
| 3293 | `.mj-race` | `--mj-race-l: 26px` | 3644 | 順位変動 race/ の土台 | 確か |
| 3294 | `.mj-race` | `--mj-race-m: 17px` | 3644 | 順位変動 race/ の土台 | 確か |
| 3295 | `.mj-race` | `--mj-race-s: 13px` | 3644 | 順位変動 race/ の土台 | 確か |
| 3299 | `.mj-race` | `padding: 10px 8px 28px` | 5901 | 順位変動 race/ の土台 | 確か |
| 3313 | `.mj-race button:focus-visible, .mj-race a:focus-visible` | `outline: 2px solid var(--mj-race-ink)` | 5931・7940 | 順位変動 race/ の土台 | 怪しい（上書きする 7940 行が条件つき（JS が付けるクラス .mj-fc-who）） |
| 3314 | `.mj-race button:focus-visible, .mj-race a:focus-visible` | `outline-offset: 2px` | 5931 | 順位変動 race/ の土台 | 確か |
| 3319 | `.mj-race-title` | `display: grid` | 5939 | 順位変動 race/ の土台 | 確か |
| 3320 | `.mj-race-title` | `place-items: center` | 5939 | 順位変動 race/ の土台 | 確か |
| 3321 | `.mj-race-title` | `height: var(--mj-race-ctl)` | 459・3652 | 順位変動 race/ の土台 | 怪しい（上書きする 459 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 3322 | `.mj-race-title` | `margin: 0 0 4px` | 459・5939 | 順位変動 race/ の土台 | 怪しい（上書きする 459 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 3323 | `.mj-race-title` | `border: 1px solid var(--mj-race-line)` | 459・5939 | 順位変動 race/ の土台 | 怪しい（上書きする 459 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 3325 | `.mj-race-title` | `background: var(--mj-race-panel)` | 5939 | 順位変動 race/ の土台 | 確か |
| 3326 | `.mj-race-title` | `font-size: clamp(20px, 6.6vw, var(--mj-race-l))` | 5939 | 順位変動 race/ の土台 | 確か |
| 3327 | `.mj-race-title` | `font-weight: 800` | 5939 | 順位変動 race/ の土台 | 確か |
| 3328 | `.mj-race-title` | `letter-spacing: 0.04em` | 5939 | 順位変動 race/ の土台 | 確か |
| 3329 | `.mj-race-title` | `white-space: nowrap` | 459・5939 | 順位変動 race/ の土台 | 怪しい（上書きする 459 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 3335 | `.mj-race-stepper` | `grid-template-columns: var(--mj-race-ctl) 1fr var(--mj-race-ctl)` | 4885 | 順位変動 race/ の土台 | 確か |
| 3338 | `.mj-race-stepper` | `background: var(--mj-race-soft)` | 6955 | 順位変動 race/ の土台 | 確か |
| 3339 | `.mj-race-stepper` | `border-radius: 8px` | 6955 | 順位変動 race/ の土台 | 確か |
| 3352 | `.mj-race-stepper output b` | `font-size: var(--mj-race-l)` | 6960 | 順位変動 race/ の土台 | 確か |
| 3353 | `.mj-race-stepper output b` | `font-weight: 800` | 6960 | 順位変動 race/ の土台 | 確か |
| 3360 | `.mj-race-round` | `width: 42px` | 4880 | 順位変動 race/ の土台 | 確か |
| 3361 | `.mj-race-round` | `height: 42px` | 4880 | 順位変動 race/ の土台 | 確か |
| 3363 | `.mj-race-round` | `border-radius: 6px` | 6965 | 順位変動 race/ の土台 | 確か |
| 3364 | `.mj-race-round` | `background: var(--mj-race-panel)` | 6965 | 順位変動 race/ の土台 | 確か |
| 3365 | `.mj-race-round` | `transition: transform 0.12s` | 6965 | 順位変動 race/ の土台 | 確か |
| 3369 | `.mj-race-round:active` | `transform: scale(0.92)` | 6971 | 順位変動 race/ の土台 | 確か |
| 3382 | `.mj-race-seg` | `margin-top: 4px` | 6975 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6975 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3384 | `.mj-race-seg` | `background: var(--mj-race-soft)` | 6975 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6975 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3385 | `.mj-race-seg` | `border-radius: 8px` | 6975 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6975 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3389 | `.mj-race .mj-race-seg button` | `height: var(--mj-race-ctl)` | 3658 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 3658 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3391 | `.mj-race .mj-race-seg button` | `border-radius: 6px` | 6981 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6981 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3393 | `.mj-race .mj-race-seg button` | `font-size: var(--mj-race-l)` | 6981 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6981 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3394 | `.mj-race .mj-race-seg button` | `font-weight: 700` | 6981・6995 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6981 行が条件つき（JS が付けるクラス .mj-race-seg）。上書きする 6995 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-race-seg）） |
| 3395 | `.mj-race .mj-race-seg button` | `color: var(--mj-race-muted)` | 6981・6995 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6981 行が条件つき（JS が付けるクラス .mj-race-seg）。上書きする 6995 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-race-seg）） |
| 3396 | `.mj-race .mj-race-seg button` | `transition: transform 0.12s, background-color 0.15s, color 0.15s` | 6981 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6981 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3400 | `.mj-race-seg button:active` | `transform: scale(0.95)` | 6991 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6991 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3404 | `.mj-race .mj-race-seg button[aria-pressed="true"]` | `background: var(--mj-race-ink)` | 6995 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6995 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-race-seg）） |
| 3405 | `.mj-race .mj-race-seg button[aria-pressed="true"]` | `color: var(--mj-race-bg)` | 6995 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6995 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-race-seg）） |
| 3406 | `.mj-race .mj-race-seg button[aria-pressed="true"]` | `font-weight: 800` | 6995 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6995 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-race-seg）） |
| 3426 | `.mj-race .mj-race-nd` | `height: 28px` | 4889 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-nd。見本の外の状態がある）。上書きする 4889 行が条件つき（JS が付けるクラス .mj-race-nd）） |
| 3430 | `.mj-race .mj-race-nd` | `border-radius: 3px` | 7002 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-nd。見本の外の状態がある）。上書きする 7002 行が条件つき（JS が付けるクラス .mj-race-nd）） |
| 3431 | `.mj-race .mj-race-nd` | `background: var(--mj-race-line)` | 7002 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-nd。見本の外の状態がある）。上書きする 7002 行が条件つき（JS が付けるクラス .mj-race-nd）） |
| 3441 | `.mj-race-nd .fill` | `background: var(--mj-race-ink)` | 7007 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.fill・.mj-race-nd。見本の外の状態がある）。上書きする 7007 行が条件つき（JS が付けるクラス .fill・.mj-race-nd）） |
| 3442 | `.mj-race-nd .fill` | `color: var(--mj-race-bg)` | 7007 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.fill・.mj-race-nd。見本の外の状態がある）。上書きする 7007 行が条件つき（JS が付けるクラス .fill・.mj-race-nd）） |
| 3452 | `.mj-race-table` | `border: 1px solid var(--mj-race-line)` | 7013 | 順位変動 race/ の土台 | 確か |
| 3453 | `.mj-race-table` | `border-radius: 8px` | 7013 | 順位変動 race/ の土台 | 確か |
| 3462 | `.mj-race-rk` | `width: 32px` | 4901 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-rk。見本の外の状態がある）。上書きする 4901 行が条件つき（JS が付けるクラス .mj-race-rk）） |
| 3465 | `.mj-race-rk` | `line-height: var(--mj-race-row)` | 4901 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-rk。見本の外の状態がある）。上書きする 4901 行が条件つき（JS が付けるクラス .mj-race-rk）） |
| 3476 | `.mj-race-row` | `left: 32px` | 4895 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-row。見本の外の状態がある）。上書きする 4895 行が条件つき（JS が付けるクラス .mj-race-row）） |
| 3481 | `.mj-race-row` | `grid-template-columns: 28px minmax(0, 1fr) auto` | 4895 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-row。見本の外の状態がある）。上書きする 4895 行が条件つき（JS が付けるクラス .mj-race-row）） |
| 3505 | `.mj-race-chip` | `width: 28px` | 4921 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-chip。見本の外の状態がある）。上書きする 4921 行が条件つき（JS が付けるクラス .mj-race-chip）） |
| 3506 | `.mj-race-chip` | `height: 28px` | 4921 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-chip。見本の外の状態がある）。上書きする 4921 行が条件つき（JS が付けるクラス .mj-race-chip）） |
| 3509 | `.mj-race-chip` | `color: #0b1526` | 7028 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-chip。見本の外の状態がある）。上書きする 7028 行が条件つき（JS が付けるクラス .mj-race-chip）） |
| 3510 | `.mj-race-chip` | `font-size: 11px` | 7028 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-chip。見本の外の状態がある）。上書きする 7028 行が条件つき（JS が付けるクラス .mj-race-chip）） |
| 3511 | `.mj-race-chip` | `font-weight: 700` | 7028 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-chip。見本の外の状態がある）。上書きする 7028 行が条件つき（JS が付けるクラス .mj-race-chip）） |
| 3521 | `.mj-race-name` | `overflow: hidden` | 4909 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-name。見本の外の状態がある）。上書きする 4909 行が条件つき（JS が付けるクラス .mj-race-name）） |
| 3522 | `.mj-race-name` | `white-space: nowrap` | 4909 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-name。見本の外の状態がある）。上書きする 4909 行が条件つき（JS が付けるクラス .mj-race-name）） |
| 3523 | `.mj-race-name` | `text-overflow: ellipsis` | 4909 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-name。見本の外の状態がある）。上書きする 4909 行が条件つき（JS が付けるクラス .mj-race-name）） |
| 3524 | `.mj-race-name` | `font-size: var(--mj-race-m)` | 7018 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-name。見本の外の状態がある）。上書きする 7018 行が条件つき（JS が付けるクラス .mj-race-name）） |
| 3525 | `.mj-race-name` | `font-weight: 500` | 7018 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-name。見本の外の状態がある）。上書きする 7018 行が条件つき（JS が付けるクラス .mj-race-name）） |
| 3530 | `.mj-race-name small` | `display: none` | 3537 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-name。見本の外の状態がある）。上書きする 3537 行が条件つき（JS が付けるクラス .gone・.mj-race-name・.mj-race-row）） |
| 3542 | `.mj-race-pt` | `min-width: 4.6em` | 4917・7951 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-pt。見本の外の状態がある）。上書きする 4917 行が条件つき（JS が付けるクラス .mj-race-pt）。上書きする 7951 行が条件つき（JS が付けるクラス .mj-race-pt）） |
| 3544 | `.mj-race-pt` | `font-size: var(--mj-race-m)` | 7023 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-pt。見本の外の状態がある）。上書きする 7023 行が条件つき（JS が付けるクラス .mj-race-pt）） |
| 3545 | `.mj-race-pt` | `font-weight: 700` | 7023 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-pt。見本の外の状態がある）。上書きする 7023 行が条件つき（JS が付けるクラス .mj-race-pt）） |
| 3558 | `.mj-race-band` | `font-size: var(--mj-race-m)` | 7039 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-band。見本の外の状態がある）。上書きする 7039 行が条件つき（JS が付けるクラス .mj-race-band）） |
| 3559 | `.mj-race-band` | `font-weight: 800` | 7039 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-band。見本の外の状態がある）。上書きする 7039 行が条件つき（JS が付けるクラス .mj-race-band）） |
| 3590 | `.mj-race .mj-race-play` | `position: absolute` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3596 | `.mj-race .mj-race-play` | `width: 92px` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3597 | `.mj-race .mj-race-play` | `height: 92px` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3598 | `.mj-race .mj-race-play` | `margin: -46px 0 0 -46px` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3601 | `.mj-race .mj-race-play` | `background: color-mix(in srgb, var(--mj-race-ink) 58%, transparent)` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3602 | `.mj-race .mj-race-play` | `color: var(--mj-race-bg)` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3604 | `.mj-race .mj-race-play` | `backdrop-filter: blur(3px)` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3605 | `.mj-race .mj-race-play` | `transition: opacity 0.25s, transform 0.25s` | 6842 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6842 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3609 | `.mj-race-play:active` | `transform: scale(0.92)` | 6854 | 順位変動 race/ の土台 | 怪しい（この規則の要素は JS だけが作る（.mj-race-play。見本の外の状態がある）。上書きする 6854 行が条件つき（JS が付けるクラス .mj-houou-play-slot・.mj-race-play）） |
| 3654 | `:is(.mj-houou, .mj-houou-race) .mj-race-title` | `min-height: var(--mj-race-ctl)` | 5939 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3655 | `:is(.mj-houou, .mj-houou-race) .mj-race-title` | `font-size: clamp(1.25rem, 6.6vw, var(--mj-race-l))` | 5939 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3660 | `:is(.mj-houou, .mj-houou-race) .mj-race-seg button` | `min-height: var(--mj-race-ctl)` | 6981 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 6981 行が条件つき（JS が付けるクラス .mj-race-seg）） |
| 3669 | `body:has(.mj-houou) .mj-lead, body:has(.mj-houou-race) .mj-lead` | `padding-right: 8px` | 5961 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3670 | `body:has(.mj-houou) .mj-lead, body:has(.mj-houou-race) .mj-lead` | `padding-left: 8px` | 5961 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3682 | `.mj-houou-menu` | `display: grid` | 454・5989 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）。上書きする 5989 行が条件つき（JS が付けるクラス .mj-houou-menu）） |
| 3684 | `.mj-houou-menu` | `margin-top: 8px` | 5249・5361・5535・5989 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5249 行が条件つき（JS が付けるクラス .mj-houou-menu）。上書きする 5989 行が条件つき（JS が付けるクラス .mj-houou-menu）） |
| 3690 | `.mj-houou .mj-houou-card` | `gap: 14px` | 5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3691 | `.mj-houou .mj-houou-card` | `padding: 14px 16px` | 5280・5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5280 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3692 | `.mj-houou .mj-houou-card` | `border: 1px solid rgba(33, 37, 41, 0.12)` | 5275・5997・6010 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5275 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 6010 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3693 | `.mj-houou .mj-houou-card` | `border-radius: 16px` | 5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3694 | `.mj-houou .mj-houou-card` | `background: #ffffff` | 5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3695 | `.mj-houou .mj-houou-card` | `color: var(--mj-race-ink)` | 5997・7064・7346 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 7064 行が条件つき（JS が付けるクラス .mj-houou-card・.mj-houou-div-row・.mj-saikyo-n-page）。上書きする 7346 行が条件つき（JS が付けるクラス .mj-houou-ask-more・.mj-houou-card）） |
| 3697 | `.mj-houou .mj-houou-card` | `box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08), 0 6px 16px rgba(15, 23, 42…` | 5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3698 | `.mj-houou .mj-houou-card` | `transition: transform 0.12s, box-shadow 0.12s` | 5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3699 | `.mj-houou .mj-houou-card` | `animation: mj-houou-rise 0.45s ease-out backwards` | 3702・3703・3704・5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 3702 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 3703 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 3704 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3714 | `.mj-houou .mj-houou-card:hover` | `background: #f4f9fd` | 6014 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6014 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3715 | `.mj-houou .mj-houou-card:hover` | `color: var(--mj-race-ink)` | 6014・7064・7346 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6014 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 7064 行が条件つき（JS が付けるクラス .mj-houou-card・.mj-houou-div-row・.mj-saikyo-n-page）。上書きする 7346 行が条件つき（JS が付けるクラス .mj-houou-ask-more・.mj-houou-card）） |
| 3719 | `.mj-houou .mj-houou-card:active` | `transform: scale(0.98)` | 6019 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6019 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3720 | `.mj-houou .mj-houou-card:active` | `box-shadow: 0 1px 2px rgba(15, 23, 42, 0.10)` | 6019 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6019 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3725 | `.mj-houou-card-body` | `gap: 2px` | 6025 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6025 行が条件つき（JS が付けるクラス .mj-houou-card-body）） |
| 3729 | `.mj-houou-card-title` | `font-size: var(--mj-race-m)` | 6031 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6031 行が条件つき（JS が付けるクラス .mj-houou-card-title）） |
| 3730 | `.mj-houou-card-title` | `font-weight: 700` | 6031 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6031 行が条件つき（JS が付けるクラス .mj-houou-card-title）） |
| 3734 | `.mj-houou-card-text` | `color: var(--mj-race-muted)` | 6036 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6036 行が条件つき（JS が付けるクラス .mj-houou-card-text）） |
| 3735 | `.mj-houou-card-text` | `font-size: var(--mj-race-s)` | 6036 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6036 行が条件つき（JS が付けるクラス .mj-houou-card-text）） |
| 3740 | `.mj-houou .mj-houou-card` | `animation: none` | 3702・3703・3704・5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 3702 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 3703 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 3704 行が条件つき（JS が付けるクラス .mj-houou-card）。上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3741 | `.mj-houou .mj-houou-card` | `transition: none` | 5997 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5997 行が条件つき（JS が付けるクラス .mj-houou-card）） |
| 3750 | `.mj-houou-search` | `padding: 0 4px 0 10px` | 6047 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3751 | `.mj-houou-search` | `border: 1px solid var(--mj-race-line)` | 6047 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3752 | `.mj-houou-search` | `border-radius: 8px` | 6047 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3753 | `.mj-houou-search` | `background: var(--mj-race-panel)` | 6047 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3786 | `.mj-houou-search:focus-within` | `outline: 2px solid var(--mj-race-ink)` | 6063 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3791 | `.mj-houou-clear` | `width: 32px` | 6067 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3792 | `.mj-houou-clear` | `height: 32px` | 6067 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3795 | `.mj-houou-clear` | `background: var(--mj-race-soft)` | 6067 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3801 | `.mj-houou-suggest` | `margin: 4px 0 0` | 6076 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6076 行が条件つき（JS が付けるクラス .mj-houou-suggest）） |
| 3802 | `.mj-houou-suggest` | `padding: 4px 0` | 6076 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6076 行が条件つき（JS が付けるクラス .mj-houou-suggest）） |
| 3803 | `.mj-houou-suggest` | `border: 1px solid var(--mj-race-line)` | 6076 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6076 行が条件つき（JS が付けるクラス .mj-houou-suggest）） |
| 3804 | `.mj-houou-suggest` | `border-radius: 8px` | 6076 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6076 行が条件つき（JS が付けるクラス .mj-houou-suggest）） |
| 3805 | `.mj-houou-suggest` | `background: var(--mj-race-panel)` | 6076 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6076 行が条件つき（JS が付けるクラス .mj-houou-suggest）） |
| 3807 | `.mj-houou-suggest` | `box-shadow: 0 4px 12px rgba(14, 17, 22, 0.08)` | 6076 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6076 行が条件つき（JS が付けるクラス .mj-houou-suggest）） |
| 3812 | `.mj-houou-suggest-item` | `align-items: baseline` | 4845 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-suggest-item。見本の外の状態がある）。上書きする 4845 行が条件つき（JS が付けるクラス .is-recent・.mj-houou-suggest-item）） |
| 3816 | `.mj-houou-suggest-item` | `padding: 10px 12px` | 6086・6116 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-suggest-item。見本の外の状態がある）。上書きする 6086 行が条件つき（JS が付けるクラス .mj-houou-suggest-item）。上書きする 6116 行が条件つき（JS が付けるクラス .is-recent・.mj-houou-recent-badge・.mj-houou-suggest-item）） |
| 3822 | `.mj-houou-suggest-item:hover, .mj-houou-suggest-item[aria-selected="true"]` | `background: #d6e9f8` | 6097 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-suggest-item。見本の外の状態がある）。上書きする 6097 行が条件つき（JS が変える属性 [aria-selected]・JS が付けるクラス .mj-houou-suggest-item）） |
| 3826 | `.mj-houou-suggest-name` | `font-size: var(--mj-race-m)` | 6107 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-suggest-name。見本の外の状態がある）。上書きする 6107 行が条件つき（JS が付けるクラス .mj-houou-suggest-name）） |
| 3848 | `.mj-houou-players` | `--mj-houou-text: #212529` | 5913 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3849 | `.mj-houou-players` | `--mj-houou-border: rgba(33, 37, 41, 0.18)` | 5913 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3850 | `.mj-houou-players` | `--mj-houou-card-bg: #ffffff` | 5913 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3851 | `.mj-houou-players` | `--mj-houou-shadow: 0 1px 2px rgba(15, 23, 42, 0.08), 0 6px 16px rgba(15, 23, 42…` | 5913 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3852 | `.mj-houou-players` | `--mj-houou-shadow-pressed: 0 1px 2px rgba(15, 23, 42, 0.10)` | 5913 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3853 | `.mj-houou-players` | `--mj-houou-radius: 16px` | 5913 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 3865 | `.mj-houou-suggest-photo` | `background: var(--mj-race-soft)` | 5973・6111 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5973 行が条件つき（JS が付けるクラス .is-initial・.mj-houou-avatar・.mj-houou-player-photo）。上書きする 6111 行が条件つき（JS が付けるクラス .mj-houou-suggest-photo）） |
| 3876 | `.mj-houou-avatar` | `width: 28px` | 6748・7070 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6748 行が条件つき（JS が付けるクラス .mj-houou-avatar）。上書きする 7070 行が条件つき（JS が付けるクラス .is-saikyo・.mj-houou-avatar・.mj-houou-div-row）） |
| 3877 | `.mj-houou-avatar` | `height: 28px` | 6748・7070 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6748 行が条件つき（JS が付けるクラス .mj-houou-avatar）。上書きする 7070 行が条件つき（JS が付けるクラス .is-saikyo・.mj-houou-avatar・.mj-houou-div-row）） |
| 3880 | `.mj-houou-avatar` | `background: var(--mj-race-soft)` | 5973・6744 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5973 行が条件つき（JS が付けるクラス .is-initial・.mj-houou-avatar・.mj-houou-player-photo）。上書きする 6744 行が条件つき（JS が付けるクラス .mj-houou-avatar）） |
| 3889 | `.mj-houou-player` | `display: grid` | 6130 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-player。見本の外の状態がある）。上書きする 6130 行が条件つき（JS が付けるクラス .mj-houou-player）） |
| 3890 | `.mj-houou-player` | `justify-items: center` | 6130 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-player。見本の外の状態がある）。上書きする 6130 行が条件つき（JS が付けるクラス .mj-houou-player）） |
| 3891 | `.mj-houou-player` | `gap: 8px` | 6130 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-player。見本の外の状態がある）。上書きする 6130 行が条件つき（JS が付けるクラス .mj-houou-player）） |
| 3892 | `.mj-houou-player` | `margin-bottom: 10px` | 6130 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-player。見本の外の状態がある）。上書きする 6130 行が条件つき（JS が付けるクラス .mj-houou-player）） |
| 3893 | `.mj-houou-player` | `padding: 18px 12px 16px` | 6130 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-player。見本の外の状態がある）。上書きする 6130 行が条件つき（JS が付けるクラス .mj-houou-player）） |
| 3894 | `.mj-houou-player` | `border: 1px solid var(--mj-houou-border)` | 6130 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-player。見本の外の状態がある）。上書きする 6130 行が条件つき（JS が付けるクラス .mj-houou-player）） |
| 3898 | `.mj-houou-player` | `text-align: center` | 6130 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-player。見本の外の状態がある）。上書きする 6130 行が条件つき（JS が付けるクラス .mj-houou-player）） |
| 3913 | `.mj-houou-player-photo` | `width: clamp(72px, 22vw, 88px)` | 5024・6141 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6141 行が条件つき（JS が付けるクラス .mj-houou-player-photo）） |
| 3914 | `.mj-houou-player-photo` | `height: clamp(72px, 22vw, 88px)` | 5024・6141 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6141 行が条件つき（JS が付けるクラス .mj-houou-player-photo）） |
| 3915 | `.mj-houou-player-photo` | `border: 3px solid #ffffff` | 6141 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6141 行が条件つき（JS が付けるクラス .mj-houou-player-photo）） |
| 3918 | `.mj-houou-player-photo` | `background: var(--mj-race-soft)` | 5973・6141 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 5973 行が条件つき（JS が付けるクラス .is-initial・.mj-houou-avatar・.mj-houou-player-photo）。上書きする 6141 行が条件つき（JS が付けるクラス .mj-houou-player-photo）） |
| 3919 | `.mj-houou-player-photo` | `box-shadow: 0 2px 8px rgba(15, 23, 42, 0.2)` | 6141 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6141 行が条件つき（JS が付けるクラス .mj-houou-player-photo）） |
| 3924 | `.mj-houou-name` | `font-size: clamp(1.5rem, 8vw, var(--mj-houou-l))` | 6153 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-name。見本の外の状態がある）。上書きする 6153 行が条件つき（JS が付けるクラス .mj-houou-name）） |
| 3925 | `.mj-houou-name` | `font-weight: 800` | 6153 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-name。見本の外の状態がある）。上書きする 6153 行が条件つき（JS が付けるクラス .mj-houou-name）） |
| 3926 | `.mj-houou-name` | `letter-spacing: 0.04em` | 6153 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-name。見本の外の状態がある）。上書きする 6153 行が条件つき（JS が付けるクラス .mj-houou-name）） |
| 3937 | `.mj-houou-name-chip` | `font-size: 0.8125rem` | 6321 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-name-chip。見本の外の状態がある）。上書きする 6321 行が条件つき（JS が付けるクラス .mj-houou-name-chip・.mj-houou-term-league）） |
| 3939 | `.mj-houou-name-chip` | `vertical-align: 0.35em` | 6159 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-name-chip。見本の外の状態がある）。上書きする 6159 行が条件つき（JS が付けるクラス .mj-houou-name-chip）） |
| 3947 | `.mj-houou-section-bar` | `margin: 0 0 8px` | 6164 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-section-bar。見本の外の状態がある）。上書きする 6164 行が条件つき（JS が付けるクラス .mj-houou-section-bar）） |
| 3952 | `.mj-houou-section-bar.is-tabs .mj-houou-seg` | `display: flex` | 6168 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-tabs・.mj-houou-section-bar・.mj-houou-seg。見本の外の状態がある）。上書きする 6168 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg）） |
| 3953 | `.mj-houou-section-bar.is-tabs .mj-houou-seg` | `flex: 1 1 auto` | 6179 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-tabs・.mj-houou-section-bar・.mj-houou-seg。見本の外の状態がある）。上書きする 6179 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg）） |
| 3958 | `.mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `min-width: 0` | 6199 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6199 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）） |
| 3962 | `.mj-houou-seg` | `display: inline-flex` | 6168 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg。見本の外の状態がある）。上書きする 6168 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg）） |
| 3963 | `.mj-houou-seg` | `padding: 3px` | 6168 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg。見本の外の状態がある）。上書きする 6168 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg）） |
| 3964 | `.mj-houou-seg` | `border-radius: 999px` | 6168 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg。見本の外の状態がある）。上書きする 6168 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg）） |
| 3965 | `.mj-houou-seg` | `background: rgba(33, 37, 41, 0.08)` | 6168 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg。見本の外の状態がある）。上書きする 6168 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg）） |
| 3969 | `.mj-houou-seg-btn` | `min-width: 56px` | 6199 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6199 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）） |
| 3970 | `.mj-houou-seg-btn` | `min-height: 2.25rem` | 6183 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6183 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）） |
| 3971 | `.mj-houou-seg-btn` | `padding: 0 14px` | 6199 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6199 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）） |
| 3973 | `.mj-houou-seg-btn` | `border-radius: 999px` | 6183 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6183 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）） |
| 3975 | `.mj-houou-seg-btn` | `color: var(--mj-houou-label)` | 6183・6204 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6183 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）。上書きする 6204 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-houou-seg・.mj-houou-seg-btn）） |
| 3976 | `.mj-houou-seg-btn` | `font-weight: 700` | 6183・6204 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6183 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）。上書きする 6204 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-houou-seg・.mj-houou-seg-btn）） |
| 3980 | `.mj-houou-seg-btn[aria-pressed="true"]` | `background: #ffffff` | 6204 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6204 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-houou-seg・.mj-houou-seg-btn）） |
| 3981 | `.mj-houou-seg-btn[aria-pressed="true"]` | `color: var(--mj-houou-text)` | 6204 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6204 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-houou-seg・.mj-houou-seg-btn）） |
| 3982 | `.mj-houou-seg-btn[aria-pressed="true"]` | `box-shadow: 0 1px 3px rgba(15, 23, 42, 0.18)` | 6204 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6204 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-houou-seg・.mj-houou-seg-btn）） |
| 3988 | `.mj-houou-terms` | `gap: 10px` | 6212 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-terms。見本の外の状態がある）。上書きする 6212 行が条件つき（JS が付けるクラス .mj-houou-terms）） |
| 3995 | `.mj-houou-term` | `border: 1px solid var(--mj-houou-border)` | 6219・6226・6236 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term。見本の外の状態がある）。上書きする 6219 行が条件つき（JS が付けるクラス .mj-houou-term）。上書きする 6226 行が条件つき（JS が付けるクラス .mj-houou-term）。上書きする 6236 行が条件つき（JS が付けるクラス .is-open・.mj-houou-term）） |
| 3996 | `.mj-houou-term` | `border-radius: var(--mj-houou-radius)` | 6219 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term。見本の外の状態がある）。上書きする 6219 行が条件つき（JS が付けるクラス .mj-houou-term）） |
| 3998 | `.mj-houou-term` | `box-shadow: var(--mj-houou-shadow)` | 6219 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term。見本の外の状態がある）。上書きする 6219 行が条件つき（JS が付けるクラス .mj-houou-term）） |
| 4000 | `.mj-houou-term` | `transition: transform 0.12s ease, box-shadow 0.12s ease` | 6219 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term。見本の外の状態がある）。上書きする 6219 行が条件つき（JS が付けるクラス .mj-houou-term）） |
| 4004 | `.mj-houou-term:has(.mj-houou-term-hit:active)` | `transform: scale(0.98)` | 6230 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term・.mj-houou-term-hit。見本の外の状態がある）。上書きする 6230 行が条件つき（JS が付けるクラス .mj-houou-term・.mj-houou-term-hit）） |
| 4005 | `.mj-houou-term:has(.mj-houou-term-hit:active)` | `box-shadow: var(--mj-houou-shadow-pressed)` | 6230 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term・.mj-houou-term-hit。見本の外の状態がある）。上書きする 6230 行が条件つき（JS が付けるクラス .mj-houou-term・.mj-houou-term-hit）） |
| 4009 | `.mj-houou-term.is-open` | `border-color: var(--mj-houou-text)` | 6236 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-open・.mj-houou-term。見本の外の状態がある）。上書きする 6236 行が条件つき（JS が付けるクラス .is-open・.mj-houou-term）） |
| 4025 | `.mj-houou-term-hit:hover` | `background: rgba(214, 233, 248, 0.6)` | 6240 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-hit。見本の外の状態がある）。上書きする 6240 行が条件つき（JS が付けるクラス .mj-houou-term-hit）） |
| 4029 | `.mj-houou-term-hit:focus-visible` | `outline: 2px solid var(--mj-houou-text)` | 5931 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-hit。見本の外の状態がある）） |
| 4030 | `.mj-houou-term-hit:focus-visible` | `outline-offset: -3px` | 5931 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-hit。見本の外の状態がある）） |
| 4031 | `.mj-houou-term-hit:focus-visible` | `border-radius: var(--mj-houou-radius)` | 6244 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-hit。見本の外の状態がある）。上書きする 6244 行が条件つき（JS が付けるクラス .mj-houou-term-hit）） |
| 4040 | `.mj-houou-term-bar` | `min-height: 3.75rem` | 6249 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-bar。見本の外の状態がある）。上書きする 6249 行が条件つき（JS が付けるクラス .mj-houou-term-bar）） |
| 4049 | `.mj-houou-term-name` | `display: inline-flex` | 6269 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-name。見本の外の状態がある）。上書きする 6269 行が条件つき（JS が付けるクラス .mj-houou-term-after・.mj-houou-term-left・.mj-houou-term-name）） |
| 4054 | `.mj-houou-term-name` | `font-size: 1.125rem` | 6301 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-name。見本の外の状態がある）。上書きする 6301 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-name・.mj-houou-term-total）） |
| 4055 | `.mj-houou-term-name` | `font-weight: 800` | 6301 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-name。見本の外の状態がある）。上書きする 6301 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-name・.mj-houou-term-total）） |
| 4061 | `.mj-houou-term-ki` | `min-width: calc(2ch + 3em)` | 6275 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-ki。見本の外の状態がある）。上書きする 6275 行が条件つき（JS が付けるクラス .mj-houou-term-ki）） |
| 4069 | `.mj-houou-term-league` | `font-size: 0.8125rem` | 6321 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-league。見本の外の状態がある）。上書きする 6321 行が条件つき（JS が付けるクラス .mj-houou-name-chip・.mj-houou-term-league）） |
| 4070 | `.mj-houou-term-league` | `text-align: center` | 6321 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-league。見本の外の状態がある）。上書きする 6321 行が条件つき（JS が付けるクラス .mj-houou-name-chip・.mj-houou-term-league）） |
| 4077 | `.mj-houou-lgchip` | `border-radius: 4px` | 6316 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6316 行が条件つき（JS が付けるクラス .mj-houou-lgchip）） |
| 4106 | `.mj-houou-term-toggle` | `margin-left: auto` | 6290 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-toggle。見本の外の状態がある）。上書きする 6290 行が条件つき（JS が付けるクラス .mj-houou-term-toggle）） |
| 4107 | `.mj-houou-term-toggle` | `padding-left: 2px` | 6290 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-toggle。見本の外の状態がある）。上書きする 6290 行が条件つき（JS が付けるクラス .mj-houou-term-toggle）） |
| 4108 | `.mj-houou-term-toggle` | `color: var(--mj-houou-label)` | 6312 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-toggle。見本の外の状態がある）。上書きする 6312 行が条件つき（JS が付けるクラス .mj-houou-term-toggle）） |
| 4112 | `.mj-houou-term-chev` | `transition: transform 0.15s ease` | 6308 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-chev。見本の外の状態がある）。上書きする 6308 行が条件つき（JS が付けるクラス .mj-houou-term-chev）） |
| 4133 | `.mj-houou-term-left, .mj-houou-term-after` | `display: flex` | 6269 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-after・.mj-houou-term-left。見本の外の状態がある）。上書きする 6269 行が条件つき（JS が付けるクラス .mj-houou-term-after・.mj-houou-term-left・.mj-houou-term-name）） |
| 4142 | `.mj-houou-term-right.is-empty :is(.mj-houou-rk, .mj-houou-term-chip)` | `display: none` | 6296 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-empty・.mj-houou-rk・.mj-houou-term-chip。見本の外の状態がある）。上書きする 6296 行が条件つき（JS が付けるクラス .is-empty・.mj-houou-rk・.mj-houou-term-chip）） |
| 4152 | `.mj-houou-term-after .mj-houou-rk` | `margin-left: calc(0.45rem - 2px)` | 6285 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-rk・.mj-houou-term-after。見本の外の状態がある）。上書きする 6285 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-after・.mj-houou-term-chip）） |
| 4156 | `.mj-houou-term-after .mj-houou-term-chip` | `margin-left: 1rem` | 6285 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-after・.mj-houou-term-chip。見本の外の状態がある）。上書きする 6285 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-after・.mj-houou-term-chip）） |
| 4160 | `.mj-houou-term-total` | `width: 4.4em` | 6281 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-total。見本の外の状態がある）。上書きする 6281 行が条件つき（JS が付けるクラス .mj-houou-term-total）） |
| 4161 | `.mj-houou-term-total` | `font-size: 1.125rem` | 6301 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-total。見本の外の状態がある）。上書きする 6301 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-name・.mj-houou-term-total）） |
| 4162 | `.mj-houou-term-total` | `font-weight: 800` | 6301 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-total。見本の外の状態がある）。上書きする 6301 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-name・.mj-houou-term-total）） |
| 4169 | `.mj-houou-term-chip` | `font-size: 0.8125rem` | 6337 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-chip。見本の外の状態がある）。上書きする 6337 行が条件つき（JS が付けるクラス .mj-houou-chip・.mj-houou-term-chip）） |
| 4183 | `.mj-houou-rk` | `font-size: 1.0625rem` | 6301 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-rk。見本の外の状態がある）。上書きする 6301 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-name・.mj-houou-term-total）） |
| 4184 | `.mj-houou-rk` | `font-weight: 800` | 6301 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-rk。見本の外の状態がある）。上書きする 6301 行が条件つき（JS が付けるクラス .mj-houou-rk・.mj-houou-term-name・.mj-houou-term-total）） |
| 4194 | `.mj-houou-chip` | `font-size: 0.8125rem` | 6337 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-chip。見本の外の状態がある）。上書きする 6337 行が条件つき（JS が付けるクラス .mj-houou-chip・.mj-houou-term-chip）） |
| 4200 | `.mj-houou-chip.is-up` | `background: #c2410c` | 6342 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-up・.mj-houou-chip。見本の外の状態がある）。上書きする 6342 行が条件つき（JS が付けるクラス .is-up・.mj-houou-chip）） |
| 4205 | `.mj-houou-chip.is-down` | `background: #1c6fc4` | 6346 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-down・.mj-houou-chip。見本の外の状態がある）。上書きする 6346 行が条件つき（JS が付けるクラス .is-down・.mj-houou-chip）） |
| 4210 | `.mj-houou-chip.is-stay` | `background: #e9ecef` | 6350 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-stay・.mj-houou-chip。見本の外の状態がある）。上書きする 6350 行が条件つき（JS が付けるクラス .is-stay・.mj-houou-chip）） |
| 4211 | `.mj-houou-chip.is-stay` | `color: #212529` | 6350 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-stay・.mj-houou-chip。見本の外の状態がある）。上書きする 6350 行が条件つき（JS が付けるクラス .is-stay・.mj-houou-chip）） |
| 4217 | `.mj-houou-chip.is-final` | `color: #212529` | 6366 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-final・.mj-houou-chip。見本の外の状態がある）。上書きする 6366 行が条件つき（JS が付けるクラス .is-final・.mj-houou-chip）） |
| 4275 | `.mj-houou-round-value` | `font-size: 1.125rem` | 6331 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-round-value。見本の外の状態がある）。上書きする 6331 行が条件つき（JS が付けるクラス .mj-houou-round-value）） |
| 4276 | `.mj-houou-round-value` | `font-weight: 700` | 6331 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-round-value。見本の外の状態がある）。上書きする 6331 行が条件つき（JS が付けるクラス .mj-houou-round-value）） |
| 4282 | `.mj-houou-chart` | `padding: 10px 8px 6px` | 6381 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-chart。見本の外の状態がある）。上書きする 6381 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-trend）） |
| 4283 | `.mj-houou-chart` | `border: 1px solid var(--mj-houou-border)` | 6371 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-chart。見本の外の状態がある）。上書きする 6371 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-lg-card）） |
| 4284 | `.mj-houou-chart` | `border-radius: var(--mj-houou-radius)` | 6371 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-chart。見本の外の状態がある）。上書きする 6371 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-lg-card）） |
| 4285 | `.mj-houou-chart` | `background: var(--mj-houou-card-bg)` | 6371 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-chart。見本の外の状態がある）。上書きする 6371 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-lg-card）） |
| 4286 | `.mj-houou-chart` | `box-shadow: var(--mj-houou-shadow)` | 6371 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-chart。見本の外の状態がある）。上書きする 6371 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-lg-card）） |
| 4305 | `.mj-houou-candles .mj-houou-tick` | `font-size: 11px` | 6419 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-candles・.mj-houou-tick。見本の外の状態がある）。上書きする 6419 行が条件つき（JS が付けるクラス .mj-houou-candles・.mj-houou-tick）） |
| 4319 | `.mj-houou-trend-plot` | `animation: mj-houou-reveal 0.8s ease-out` | 6389 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-plot。見本の外の状態がある）。上書きする 6389 行が条件つき（JS が付けるクラス .mj-houou-trend-plot）） |
| 4334 | `.mj-houou-trend-line` | `stroke: #212529` | 6393 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-line。見本の外の状態がある）。上書きする 6393 行が条件つき（JS が付けるクラス .mj-houou-trend-line）） |
| 4341 | `.mj-houou-trend-dot` | `fill: #212529` | 4346・4350・6397 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-dot。見本の外の状態がある）。上書きする 4346 行が条件つき（JS が付けるクラス .is-up・.mj-houou-trend-dot）。上書きする 4350 行が条件つき（JS が付けるクラス .is-down・.mj-houou-trend-dot）。上書きする 6397 行が条件つき（JS が付けるクラス .mj-houou-trend-dot）） |
| 4342 | `.mj-houou-trend-dot` | `stroke: #ffffff` | 6397 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-dot。見本の外の状態がある）。上書きする 6397 行が条件つき（JS が付けるクラス .mj-houou-trend-dot）） |
| 4367 | `.mj-houou-trend-label` | `fill: #212529` | 6402・6407・6411 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-label。見本の外の状態がある）。上書きする 6402 行が条件つき（JS が付けるクラス .mj-houou-trend-label）。上書きする 6407 行が条件つき（JS が付けるクラス .is-best・.mj-houou-trend-label）。上書きする 6411 行が条件つき（JS が付けるクラス .is-worst・.mj-houou-trend-label）） |
| 4371 | `.mj-houou-trend-label` | `stroke: #ffffff` | 6402 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-label。見本の外の状態がある）。上書きする 6402 行が条件つき（JS が付けるクラス .mj-houou-trend-label）） |
| 4389 | `.mj-houou-trend-label.is-best` | `fill: #9a3412` | 6407 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-best・.mj-houou-trend-label。見本の外の状態がある）。上書きする 6407 行が条件つき（JS が付けるクラス .is-best・.mj-houou-trend-label）） |
| 4393 | `.mj-houou-trend-label.is-worst` | `fill: #1d4ed8` | 6411 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-worst・.mj-houou-trend-label。見本の外の状態がある）。上書きする 6411 行が条件つき（JS が付けるクラス .is-worst・.mj-houou-trend-label）） |
| 4397 | `.mj-houou-trend-guide` | `stroke: rgba(33, 37, 41, 0.45)` | 6415 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-guide。見本の外の状態がある）。上書きする 6415 行が条件つき（JS が付けるクラス .mj-houou-trend-guide）） |
| 4403 | `.mj-houou-trend-tip` | `position: absolute` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4405 | `.mj-houou-trend-tip` | `display: grid` | 6445 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6445 行が条件つき（JS が変える属性 [hidden]・JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4406 | `.mj-houou-trend-tip` | `gap: 2px` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4407 | `.mj-houou-trend-tip` | `padding: 6px 12px` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4408 | `.mj-houou-trend-tip` | `line-height: 1.3` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4409 | `.mj-houou-trend-tip` | `border-radius: 10px` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4410 | `.mj-houou-trend-tip` | `background: #212529` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4411 | `.mj-houou-trend-tip` | `color: #ffffff` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4412 | `.mj-houou-trend-tip` | `font-size: var(--mj-race-s)` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4413 | `.mj-houou-trend-tip` | `font-weight: 700` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4414 | `.mj-houou-trend-tip` | `white-space: nowrap` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4437 | `.mj-houou-trend-plot` | `animation: none` | 6389 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-trend-plot。見本の外の状態がある）。上書きする 6389 行が条件つき（JS が付けるクラス .mj-houou-trend-plot）） |
| 4445 | `.mj-houou-term, .mj-houou-term:has(.mj-houou-term-hit:active)` | `transition: none` | 6219 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term・.mj-houou-term-hit。見本の外の状態がある）。上書きする 6219 行が条件つき（JS が付けるクラス .mj-houou-term）） |
| 4452 | `.mj-houou-chipnav` | `display: flex` | 6495 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4454 | `.mj-houou-chipnav` | `gap: 6px` | 6495 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4455 | `.mj-houou-chipnav` | `margin: 4px 0 2px` | 6495 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4461 | `.mj-houou-chiplink` | `min-height: 2.25rem` | 6505 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4462 | `.mj-houou-chiplink` | `padding: 0 12px` | 6505 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4463 | `.mj-houou-chiplink` | `border: 1px solid var(--mj-race-line)` | 6505・6523 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）） |
| 4464 | `.mj-houou-chiplink` | `border-radius: 999px` | 6505 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4465 | `.mj-houou-chiplink` | `background: var(--mj-race-panel)` | 6505・6523 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）） |
| 4466 | `.mj-houou-chiplink` | `color: var(--mj-race-ink)` | 6505・6523・7083・7087 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）。上書きする 7083 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）。上書きする 7087 行が条件つき（JS が変える属性 [aria-current]・JS が付けるクラス .mj-saikyo-n-page）） |
| 4467 | `.mj-houou-chiplink` | `font-size: var(--mj-race-s)` | 6505 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4468 | `.mj-houou-chiplink` | `font-weight: 700` | 6505・6523 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）） |
| 4473 | `.mj-houou-chiplink:hover` | `background: #d6e9f8` | 6518・6523 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）） |
| 4474 | `.mj-houou-chiplink:hover` | `color: var(--mj-race-ink)` | 6518・6523・7083・7087 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）。上書きする 7083 行が条件つき（JS が付けるクラス .mj-saikyo-n-page）。上書きする 7087 行が条件つき（JS が変える属性 [aria-current]・JS が付けるクラス .mj-saikyo-n-page）） |
| 4478 | `.mj-houou-chiplink[aria-current="page"]` | `border-color: var(--mj-race-ink)` | 6523 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）） |
| 4479 | `.mj-houou-chiplink[aria-current="page"]` | `background: var(--mj-race-ink)` | 6523 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）） |
| 4480 | `.mj-houou-chiplink[aria-current="page"]` | `color: var(--mj-race-bg)` | 6523・7087 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 6523 行が条件つき（JS が変える属性 [aria-current]）。上書きする 7087 行が条件つき（JS が変える属性 [aria-current]・JS が付けるクラス .mj-saikyo-n-page）） |
| 4486 | `.mj-houou-asof` | `font-size: var(--mj-race-s)` | 5955 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4494 | `.mj-houou-rank` | `border: 1px solid var(--mj-race-line)` | 6535 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4495 | `.mj-houou-rank` | `border-radius: 8px` | 6535 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4499 | `.mj-houou-rank` | `font-size: var(--mj-race-s)` | 6535 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4507 | `.mj-houou-rank td` | `height: var(--mj-race-row)` | 4513・6542・6593 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4508 | `.mj-houou-rank td` | `padding: 0 6px` | 6542・6593 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4523 | `.mj-houou-rank tbody tr:hover td` | `background: #d6e9f8` | 6641 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4527 | `.mj-houou-rank-no` | `width: 2.4em` | 6714 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4528 | `.mj-houou-rank-no` | `color: var(--mj-race-muted)` | 6549・6714 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4529 | `.mj-houou-rank-no` | `text-align: right` | 6628・6714 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4533 | `.mj-houou-rank-player` | `display: flex` | 6722 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4540 | `.mj-houou-rank-name` | `color: var(--mj-race-ink)` | 6733・7064 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（上書きする 7064 行が条件つき（JS が付けるクラス .mj-houou-card・.mj-houou-div-row・.mj-saikyo-n-page）） |
| 4541 | `.mj-houou-rank-name` | `font-size: var(--mj-race-m)` | 6733 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4546 | `.mj-houou-rank-value` | `width: 1%` | 6738 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4547 | `.mj-houou-rank-value` | `font-size: var(--mj-race-m)` | 6549・6738 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4548 | `.mj-houou-rank-value` | `font-weight: 700` | 6549・6738 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4601 | `.mj-houou-lg-card` | `margin-top: 10px` | 4839 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-card。見本の外の状態がある）。上書きする 4839 行が条件つき（JS が付けるクラス .mj-houou-lg-card・.mj-houou-lg-tab）） |
| 4603 | `.mj-houou-lg-card` | `border-radius: 16px` | 6371 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-card。見本の外の状態がある）。上書きする 6371 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-lg-card）） |
| 4604 | `.mj-houou-lg-card` | `background: var(--lg-bg)` | 6371 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-card。見本の外の状態がある）。上書きする 6371 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-lg-card）） |
| 4606 | `.mj-houou-lg-card` | `box-shadow: 0 6px 20px rgba(15, 23, 42, 0.18)` | 6371 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-card。見本の外の状態がある）。上書きする 6371 行が条件つき（JS が付けるクラス .mj-houou-chart・.mj-houou-lg-card）） |
| 4619 | `.mj-houou-lg-svg` | `user-select: none` | 4613 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（同じ規則の後の宣言に負ける（古いブラウザ向けの代替の見込み）。この規則の要素は JS だけが作る（.mj-houou-lg-svg。見本の外の状態がある）） |
| 4693 | `.mj-houou-lg-label` | `fill: var(--lg-text)` | 6469 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-label。見本の外の状態がある）。上書きする 6469 行が条件つき（JS が付けるクラス .mj-houou-lg-label）） |
| 4694 | `.mj-houou-lg-label` | `font-size: 10px` | 6469 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-label。見本の外の状態がある）。上書きする 6469 行が条件つき（JS が付けるクラス .mj-houou-lg-label）） |
| 4719 | `.mj-houou-lg-gap-casing` | `stroke: #ffffff` | 6459 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-gap-casing。見本の外の状態がある）。上書きする 6459 行が条件つき（JS が付けるクラス .mj-houou-lg-casing・.mj-houou-lg-gap-casing）） |
| 4743 | `.mj-houou-lg-casing` | `stroke: #ffffff` | 6459 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-casing。見本の外の状態がある）。上書きする 6459 行が条件つき（JS が付けるクラス .mj-houou-lg-casing・.mj-houou-lg-gap-casing）） |
| 4783 | `.mj-houou-lg-dot` | `fill: var(--lg-text)` | 6464 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-dot。見本の外の状態がある）。上書きする 6464 行が条件つき（JS が付けるクラス .mj-houou-lg-dot）） |
| 4784 | `.mj-houou-lg-dot` | `stroke: var(--lg-bg)` | 6464 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-dot。見本の外の状態がある）。上書きする 6464 行が条件つき（JS が付けるクラス .mj-houou-lg-dot）） |
| 4789 | `.mj-houou-lg-tip` | `position: absolute` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4791 | `.mj-houou-lg-tip` | `display: grid` | 6445 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6445 行が条件つき（JS が変える属性 [hidden]・JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4792 | `.mj-houou-lg-tip` | `gap: 2px` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4793 | `.mj-houou-lg-tip` | `max-width: 260px` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4794 | `.mj-houou-lg-tip` | `padding: 6px 10px` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4795 | `.mj-houou-lg-tip` | `border-radius: 10px` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4796 | `.mj-houou-lg-tip` | `background: #ffffff` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4797 | `.mj-houou-lg-tip` | `color: #111827` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4798 | `.mj-houou-lg-tip` | `font-size: 0.8125rem` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4799 | `.mj-houou-lg-tip` | `font-weight: 700` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4800 | `.mj-houou-lg-tip` | `box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3)` | 6425 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip。見本の外の状態がある）。上書きする 6425 行が条件つき（JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 4821 | `.mj-houou-lg-replay` | `background: var(--lg-text)` | 6475 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-replay。見本の外の状態がある）。上書きする 6475 行が条件つき（JS が付けるクラス .mj-houou-lg-replay）） |
| 4822 | `.mj-houou-lg-replay` | `color: var(--lg-bg)` | 3304 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-replay。見本の外の状態がある）） |
| 4826 | `.mj-houou-lg-replay:active` | `transform: scale(0.92)` | 6480 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-replay。見本の外の状態がある）。上書きする 6480 行が条件つき（JS が付けるクラス .mj-houou-lg-replay）） |
| 4830 | `.mj-houou-lg-replay[hidden]` | `display: none` | 454 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-replay。見本の外の状態がある）。上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 4834 | `.mj-houou-lg-replay svg` | `width: 26px` | 6484 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-replay。見本の外の状態がある）。上書きする 6484 行が条件つき（JS が付けるクラス .mj-houou-lg-replay）） |
| 4835 | `.mj-houou-lg-replay svg` | `height: 26px` | 6484 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-replay。見本の外の状態がある）。上書きする 6484 行が条件つき（JS が付けるクラス .mj-houou-lg-replay）） |
| 4847 | `.mj-houou-suggest-item.is-recent` | `padding-right: 0` | 6116 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.is-recent・.mj-houou-suggest-item。見本の外の状態がある）。上書きする 6116 行が条件つき（JS が付けるクラス .is-recent・.mj-houou-recent-badge・.mj-houou-suggest-item）） |
| 4857 | `.mj-houou-recent-badge` | `flex: 0 0 auto` | 6123 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-recent-badge。見本の外の状態がある）。上書きする 6123 行が条件つき（JS が付けるクラス .mj-houou-recent-badge）） |
| 4859 | `.mj-houou-recent-badge` | `font-size: 0.6875rem` | 6123 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-recent-badge。見本の外の状態がある）。上書きする 6123 行が条件つき（JS が付けるクラス .mj-houou-recent-badge）） |
| 4860 | `.mj-houou-recent-badge` | `font-weight: 700` | 6123 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-recent-badge。見本の外の状態がある）。上書きする 6123 行が条件つき（JS が付けるクラス .mj-houou-recent-badge）） |
| 4877 | `.mj-race.mj-houou-race` | `--mj-race-warm: #c2410c` | 5901 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4924 | `.mj-houou-race .mj-race-chip` | `font-size: 0.6875rem` | 7028 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-race-chip。見本の外の状態がある）。上書きする 7028 行が条件つき（JS が付けるクラス .mj-race-chip）） |
| 4948 | `.mj-houou-race .mj-race-round:not(:disabled):hover` | `background: #d6e9f8` | 7052 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 確か |
| 4952 | `.mj-houou-race .mj-race-seg button:not(:disabled):not([aria-pressed="true"]):hover` | `background: rgba(14, 17, 22, 0.08)` | 7056 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 7056 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-race-seg）） |
| 4953 | `.mj-houou-race .mj-race-seg button:not(:disabled):not([aria-pressed="true"]):hover` | `color: var(--mj-race-ink)` | 7056 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（この規則の要素は JS だけが作る（.mj-race-seg。見本の外の状態がある）。上書きする 7056 行が条件つき（JS が変える属性 [aria-pressed]・JS が付けるクラス .mj-race-seg）） |
| 5197 | `.mj-pro-icons` | `margin: 2px 0 0 -11px` | 5202 | pro/ | 確か |
| 5492 | `.mj-pro-filter-badge[hidden]` | `display: none` | 454 | pro/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 5496 | `.mj-pro-filter` | `display: flex` | 454 | pro/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 5505 | `.mj-pro-filter[hidden]` | `display: none` | 454 | pro/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 5567 | `.mj-pro-values` | `display: grid` | 454 | pro/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 5574 | `.mj-pro-values[hidden]` | `display: none` | 454 | pro/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 5639 | `.mj-pro-table` | `overflow: hidden` | 5631 | pro/ | 怪しい（同じ規則の後の宣言に負ける（古いブラウザ向けの代替の見込み）） |
| 5979 | `:is(.mj-houou-avatar, .mj-houou-suggest-photo, .mj-houou-player-photo).is-initial` | `font-size: 0.875rem` | 5031・5984・6149・6753・7075 | 新サイトの基本の形（houou/ 系） | 怪しい（上書きする 5031 行が条件つき（JS が付けるクラス .is-initial）。上書きする 5984 行が条件つき（JS が付けるクラス .is-initial・.mj-houou-suggest-photo）。上書きする 6149 行が条件つき（JS が付けるクラス .is-initial・.mj-houou-player-photo）。上書きする 6753 行が条件つき（JS が付けるクラス .is-initial・.mj-houou-avatar）。上書きする 7075 行が条件つき（JS が付けるクラス .is-initial・.is-saikyo・.mj-houou-avatar）） |
| 6087 | `.mj-houou-suggest-item` | `align-items: center` | 4845 | 新サイトの基本の形（houou/ 系） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-suggest-item。見本の外の状態がある）。上書きする 4845 行が条件つき（JS が付けるクラス .is-recent・.mj-houou-suggest-item）） |
| 6172 | `.mj-houou-seg, .mj-houou-section-bar.is-tabs .mj-houou-seg` | `grid-auto-columns: 1fr` | 6195 | 新サイトの基本の形（houou/ 系） | 怪しい（この規則の要素は JS だけが作る（.is-tabs・.mj-houou-section-bar・.mj-houou-seg。見本の外の状態がある）。上書きする 6195 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg）） |
| 6185 | `.mj-houou-seg-btn, .mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `min-width: max-content` | 6199 | 新サイトの基本の形（houou/ 系） | 怪しい（この規則の要素は JS だけが作る（.is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6199 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）） |
| 6187 | `.mj-houou-seg-btn, .mj-houou-section-bar.is-tabs .mj-houou-seg-btn` | `padding: 0 12px` | 6199 | 新サイトの基本の形（houou/ 系） | 怪しい（この規則の要素は JS だけが作る（.is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn。見本の外の状態がある）。上書きする 6199 行が条件つき（JS が付けるクラス .is-tabs・.mj-houou-section-bar・.mj-houou-seg-btn）） |
| 6245 | `.mj-houou-term-hit:focus-visible` | `outline-color: var(--mj-n-accent)` | 5931 | 新サイトの基本の形（houou/ 系） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-term-hit。見本の外の状態がある）） |
| 6428 | `.mj-houou-trend-tip, .mj-houou-lg-tip` | `display: grid` | 6445 | 新サイトの基本の形（houou/ 系） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-tip・.mj-houou-trend-tip。見本の外の状態がある）。上書きする 6445 行が条件つき（JS が変える属性 [hidden]・JS が付けるクラス .mj-houou-lg-tip・.mj-houou-trend-tip）） |
| 6477 | `.mj-houou-lg-replay` | `color: var(--mj-n-on-accent)` | 3304 | 新サイトの基本の形（houou/ 系） | 怪しい（この規則の要素は JS だけが作る（.mj-houou-lg-replay。見本の外の状態がある）） |
| 6531 | `.mj-houou-chiplink:focus-visible` | `outline-offset: -2px` | 5931 | 新サイトの基本の形（houou/ 系） | 確か |
| 6834 | `.mj-houou-title-row .mj-race-title` | `margin: 0` | 459 | 新サイトの基本の形（houou/ 系） | 怪しい（上書きする 459 行が条件つき（JS が付けるクラス .visually-hidden）） |
| 6924 | `.mj-houou-scrim[hidden], .mj-houou-sheet[hidden]` | `display: none` | 454 | 新サイトの基本の形（houou/ 系） | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 7508 | `.mj-log-tags` | `display: flex` | 454 | log/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 7560 | `.mj-log-geo` | `color: var(--mj-n-accent)` | 3304 | log/ | 確か |
| 7647 | `.mj-log-result` | `display: grid` | 454 | log/ | 怪しい（上書きする 454 行が条件つき（JS が変える属性 [hidden]）） |
| 7677 | `.mj-log-source` | `margin: 4px 0 0` | 7746・7759 | log/ | 怪しい（上書きする 7746 行が条件つき（JS が付けるクラス .mj-houou-note）。上書きする 7759 行が条件つき（JS が付けるクラス .mj-houou-note）） |
| 7833 | `.mj-houou-forecast table` | `border-collapse: collapse` | 7855 | houou/forecast/ | 確か |
| 7834 | `.mj-houou-forecast table` | `background: var(--mj-n-surface)` | 7855 | houou/forecast/ | 確か |
| 7850 | `.mj-houou-forecast td` | `border-bottom: 1px solid var(--mj-n-line)` | 7864・7870 | houou/forecast/ | 確か |
| 7880 | `.mj-houou-forecast .mj-fc-rank` | `box-sizing: border-box` | 7864 | houou/forecast/ | 怪しい（この規則の要素は JS だけが作る（.mj-fc-rank。見本の外の状態がある）） |

#### 表B（どこにも当たらない規則、全件）

| 行 | セレクタ | 宣言の数 | 系統 | 確かさ |
|---|---|---|---|---|
| 54 | `hr` | 5 | 共通の土台（Bootstrap から移した） | 確か |
| 105 | `h4` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 110 | `h4` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 115 | `h5` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 119 | `h6` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 128 | `abbr[title]` | 5 | 共通の土台（Bootstrap から移した） | 確か |
| 136 | `address` | 3 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 170 | `blockquote` | 1 | 共通の土台（Bootstrap から移した） | 確か |
| 183 | `mark` | 3 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 189 | `sub, sup` | 4 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 197 | `sub` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 201 | `sup` | 1 | 共通の土台（Bootstrap から移した） | 確か |
| 214 | `a:not([href]):not([class]), a:not([href]):not([class]):hover` | 2 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ。状態・属性の条件） |
| 220 | `code, kbd, pre, samp` | 2 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 228 | `pre` | 5 | 共通の土台（Bootstrap から移した） | 確か |
| 236 | `pre code` | 3 | 共通の土台（Bootstrap から移した） | 確か |
| 242 | `code` | 3 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 248 | `a>code` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 252 | `kbd` | 5 | 共通の土台（Bootstrap から移した） | 確か |
| 260 | `kbd kbd` | 2 | 共通の土台（Bootstrap から移した） | 確か |
| 302 | `label` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 330 | `[role=button]` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ。状態・属性の条件） |
| 334 | `select` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 338 | `select:disabled` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ。状態・属性の条件） |
| 342 | `[list]:not([type=date]):not([type=datetime-local]):not([type=month]):not([type=week]):not…` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ。状態・属性の条件） |
| 365 | `textarea` | 1 | 共通の土台（Bootstrap から移した） | 確か |
| 369 | `fieldset` | 4 | 共通の土台（Bootstrap から移した） | 確か |
| 376 | `legend` | 6 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 386 | `legend` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 391 | `legend+*` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 441 | `iframe` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（クラスの無いセレクタ） |
| 450 | `progress` | 1 | 共通の土台（Bootstrap から移した） | 確か |
| 476 | `.visually-hidden *, .visually-hidden-focusable:not(:focus):not(:focus-within) *` | 1 | 共通の土台（Bootstrap から移した） | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 550 | `img.links` | 3 | 共通 | 怪しい（生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 556 | `img.thumbnails` | 3 | 共通 | 怪しい（生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 562 | `img.avatar` | 3 | 共通 | 怪しい（生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 568 | `img.twitter` | 1 | 共通 | 怪しい（生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 626 | `.mj-filter-input` | 3 | 共通 | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 658 | `.mj-table td.mj-left` | 1 | 旧サイト（表のページ） | 確か |
| 960 | `body:has(.mj-video-page) .mj-filter-input` | 3 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 984 | `body:has(.mj-video-list) .mj-lead` | 3 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1100 | `.mj-video-hero-badge` | 8 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1222 | `.mj-video-card[hidden]` | 1 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1311 | `body:has(.mj-video-list) .mj-video-hero` | 2 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1340 | `html:has(.mj-video-list)` | 1 | 番組（帰り道ほか） | 怪しい（クラスの無いセレクタ。状態・属性の条件） |
| 1356 | `body:has(.mj-video-list) .mj-filterbar` | 11 | 番組（帰り道ほか） | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1371 | `.mj-video-filter-search` | 6 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1381 | `.mj-video-filter-search .mj-houou-clear` | 4 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1388 | `.mj-video-filter-search .mj-filter-input:not(:placeholder-shown)` | 1 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1392 | `.mj-filterbar-icon` | 4 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1399 | `.mj-filterbar .mj-filter-input` | 4 | 番組（帰り道ほか） | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1406 | `.mj-filterbar .mj-filter-input::placeholder` | 2 | 番組（帰り道ほか） | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1412 | `.mj-filterbar-count` | 5 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1421 | `body:has(.mj-video-list) .mj-filterbar-count:empty` | 1 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1434 | `body:has(.mj-video-list)` | 1 | 番組（帰り道ほか） | 怪しい（クラスの無いセレクタ。状態・属性の条件） |
| 1438 | `body:has(.mj-video-list) .mj-fullbleed` | 3 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1446 | `body:has(.mj-video-list) .mj-video-episodes-summary` | 5 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1454 | `.mj-video-episodes-total` | 3 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1477 | `.mj-study-en, .mj-exam-en` | 2 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1482 | `body:has(.mj-video-list) .mj-video-grid` | 6 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1491 | `.mj-video-grid > .mj-video-card` | 1 | 番組（帰り道ほか） | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1784 | `.mj-saikyo-n-head` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1788 | `.mj-saikyo-n-picker` | 13 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1804 | `.mj-saikyo-n-picker svg` | 4 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1811 | `.mj-saikyo-n-picker:focus-visible, .mj-saikyo-n-sheet-done:focus-visible, .mj-saikyo-n-sh…` | 2 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1818 | `.mj-saikyo-n-sheet-done` | 8 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1830 | `.mj-saikyo-n-sheet-list` | 6 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1839 | `.mj-saikyo-n-sheet-list > li + li` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1843 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-it…` | 6 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1852 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-it…` | 2 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 1857 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-sheet-it…` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1896 | `.mj-saikyo-n-title` | 3 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1902 | `.mj-saikyo-n-title-link` | 6 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1911 | `body:is(.mj-saikyo-n-page, .mj-live-n-page, .mj-title-n-page) main a.mj-saikyo-n-title-li…` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 1915 | `.mj-saikyo-n-title-body` | 3 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2145 | `.mj-saikyo-n-results` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2149 | `.mj-saikyo-n-hit-toggle` | 12 | 最強戦 saikyo/ | 確か |
| 2164 | `.mj-saikyo-n-hit-toggle .mj-saikyo-n-name` | 1 | 最強戦 saikyo/ | 確か |
| 2168 | `.mj-saikyo-n-toggle` | 6 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2177 | `.mj-saikyo-n-hit-toggle[aria-expanded="true"] .mj-saikyo-n-toggle` | 1 | 最強戦 saikyo/ | 確か |
| 2214 | `.mj-saikyo-n-suggest` | 3 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2221 | `.mj-saikyo-n-vs .mj-saikyo-n-row` | 2 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2227 | `.mj-saikyo-n-unit` | 2 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2233 | `.mj-saikyo-n-pair` | 3 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2257 | `.mj-saikyo-n-vs-cards` | 4 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2264 | `.mj-saikyo-n-vs-card` | 9 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2276 | `.mj-saikyo-n-vs-input` | 9 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2294 | `.mj-saikyo-n-vs-input` | 2 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2300 | `.mj-saikyo-n-vs-input::placeholder` | 2 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2305 | `.mj-saikyo-n-vs-input:focus-visible` | 2 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2312 | `.mj-saikyo-n-vs-card .mj-houou-clear` | 4 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2319 | `.mj-saikyo-n-vs-input:not(:placeholder-shown)` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 2324 | `.mj-saikyo-n-vs-input:disabled` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 2328 | `.mj-saikyo-n-vs-mark` | 3 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2335 | `.mj-saikyo-n-vs-picked` | 6 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2344 | `.mj-saikyo-n-vs-name` | 2 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2349 | `.mj-saikyo-n-vs-change` | 7 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2359 | `.mj-saikyo-n-vs-change:focus-visible` | 2 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2366 | `.mj-saikyo-n-vs` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2371 | `.mj-saikyo-n-vs` | 1 | 最強戦 saikyo/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2376 | `.mj-saikyo-n-vs-box` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2381 | `.mj-saikyo-n-vs-names` | 5 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2389 | `.mj-saikyo-n-vs-tabled` | 4 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2396 | `.mj-saikyo-n-vs-who` | 2 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2401 | `.mj-saikyo-n-vs-who.is-loss` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2405 | `.mj-saikyo-n-vs-who::before` | 7 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2415 | `.mj-saikyo-n-vs-who.is-loss::before` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2419 | `.mj-saikyo-n-vs-bar` | 6 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2429 | `.mj-saikyo-n-vs-seg` | 2 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2434 | `.mj-saikyo-n-vs-seg.is-win` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2438 | `.mj-saikyo-n-vs-seg.is-draw` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2442 | `.mj-saikyo-n-vs-seg.is-loss` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2446 | `.mj-saikyo-n-vs-counts` | 5 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2454 | `.mj-saikyo-n-vs-counts > :nth-child(2)` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2458 | `.mj-saikyo-n-vs-counts > :last-child` | 1 | 最強戦 saikyo/ | 怪しい（JS が付けるクラス） |
| 2867 | `.mj-title-results-taikai a` | 4 | タイトル戦 title/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 2876 | `.mj-title-result-toggle` | 7 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2886 | `.mj-title-result-toggle:active` | 1 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2890 | `.mj-title-result-toggle:focus-visible` | 2 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2896 | `.mj-title-result-toggle[aria-expanded="true"] .mj-saikyo-n-toggle` | 1 | タイトル戦 title/ | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 2900 | `.mj-title-result-periods` | 3 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2907 | `.mj-title-result-period` | 10 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2920 | `body.mj-title-n-page main a.mj-title-result-period` | 1 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2924 | `body.mj-title-n-page main a.mj-title-result-period:active` | 1 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2928 | `.mj-title-result-period:focus-visible` | 2 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2933 | `.mj-title-result-year` | 2 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2938 | `.mj-title-result-year:empty, .mj-title-result-badge:empty` | 1 | タイトル戦 title/ | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 2943 | `.mj-title-result-badge` | 6 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2953 | `.mj-title-result-badge.is-winner` | 2 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2958 | `.mj-title-result-title` | 2 | タイトル戦 title/ | 怪しい（JS が付けるクラス） |
| 2996 | `.mj-title-video-tag` | 10 | タイトル戦 title/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 3009 | `.mj-title-video:hover .mj-title-video-tag, .mj-title-video:focus-visible .mj-title-video-…` | 1 | タイトル戦 title/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 3059 | `.mj-live-suggest .mj-log-suggest-kind` | 1 | 放送対局 live/ | 怪しい（JS が付けるクラス） |
| 3159 | `.mj-members-overlay` | 4 | 放送対局 live/ | 怪しい（生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 3496 | `.mj-race-row.rise` | 2 | 順位変動 race/ の土台 | 怪しい（JS が付けるクラス） |
| 3516 | `.mj-race-chip.has-img` | 1 | 順位変動 race/ の土台 | 怪しい（JS が付けるクラス） |
| 3574 | `.mj-race-table:not(.bands) .mj-race-band.up` | 1 | 順位変動 race/ の土台 | 怪しい（JS が付けるクラス。状態・属性の条件。生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 3578 | `.mj-race-table:not(.bands) .mj-race-band.down` | 1 | 順位変動 race/ の土台 | 怪しい（JS が付けるクラス。状態・属性の条件。生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 3583 | `.mj-race-table.snap, .mj-race-table.snap *` | 1 | 順位変動 race/ の土台 | 怪しい（JS が付けるクラス） |
| 3612 | `.mj-race-play.hide` | 3 | 順位変動 race/ の土台 | 怪しい（JS が付けるクラス。生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 3840 | `.mj-houou-suggest-empty` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4220 | `.mj-houou-chip.is-playoff, .mj-houou-chip.is-other` | 2 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4227 | `.mj-houou-chip.is-mark` | 4 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4235 | `.mj-houou-term-chip.has-mark` | 4 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4242 | `.mj-houou-term-chip .mj-houou-chip.is-mark` | 2 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4355 | `.mj-houou-trend-dot.is-pass` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4419 | `.mj-houou-trend-tip-line` | 3 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4425 | `.mj-houou-trend-tip .mj-houou-chip` | 2 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4430 | `.mj-houou-trend-tip .mj-houou-chip.is-mark` | 2 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4651 | `.mj-houou-lg-peak.ink0` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4652 | `.mj-houou-lg-peak.ink1` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4653 | `.mj-houou-lg-peak.ink2` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4654 | `.mj-houou-lg-peak.ink3` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4655 | `.mj-houou-lg-peak.ink4` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4656 | `.mj-houou-lg-peak.ink5` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4657 | `.mj-houou-lg-peak.ink6` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4658 | `.mj-houou-lg-peak.ink7` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4659 | `.mj-houou-lg-peak.ink8` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4660 | `.mj-houou-lg-peak.ink9` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4661 | `.mj-houou-lg-peak.ink10` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4662 | `.mj-houou-lg-peak.ink11` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4663 | `.mj-houou-lg-peak.ink12` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4664 | `.mj-houou-lg-peak.ink13` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4698 | `.mj-houou-lg-peak` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4702 | `.mj-houou-lg-tick` | 6 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4729 | `.mj-houou-lg-crown` | 4 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4736 | `.mj-houou-lg-face.is-absent` | 2 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4805 | `.mj-houou-lg-tipline` | 4 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4850 | `.mj-houou-recent-clock` | 3 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4863 | `.mj-houou-recent-remove` | 8 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4968 | `.mj-houou-race .mj-race-band.play-up` | 2 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4978 | `.mj-houou-race .mj-race-table:not(.bands) .mj-race-band.play-up` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 4982 | `.mj-houou-race .mj-race-table:not(.bands) .mj-race-band.play-down` | 1 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 4988 | `.mj-houou-race-error` | 2 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4993 | `.mj-houou-race-error p` | 3 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 4999 | `.mj-houou-race .mj-houou-race-retry` | 6 | 鳳凰戦 houou/（新サイトに寄せる前の形） | 怪しい（JS が付けるクラス） |
| 5051 | `.mj-pro-post` | 1 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 5111 | `.mj-pro-fav[aria-pressed="true"]` | 1 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 5116 | `.mj-pro-fav[aria-pressed="true"]` | 1 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 5155 | `.mj-pro-recent-item` | 5 | pro/ | 怪しい（JS が付けるクラス） |
| 5163 | `.mj-pro-recent-link` | 9 | pro/ | 怪しい（JS が付けるクラス） |
| 5175 | `.mj-pro-recent-link .mj-houou-suggest-photo` | 5 | pro/ | 怪しい（JS が付けるクラス） |
| 5183 | `.mj-pro .mj-pro-recent-remove` | 7 | pro/ | 怪しい（JS が付けるクラス） |
| 5300 | `span.mj-pro-book-cover.is-square` | 1 | pro/ | 怪しい（JS が付けるクラス。生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 5432 | `.mj-pro-role` | 1 | pro/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 5470 | `:is(.mj-pro, .mj-title, .mj-live-n-filter) .mj-pro-filter-btn.is-on` | 2 | pro/ | 怪しい（JS が付けるクラス） |
| 5560 | `.mj-pro-cats[hidden], :is(.mj-pro, .mj-title, .mj-live-n-filter) .mj-pro-cat[hidden]` | 1 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 5739 | `.mj-pro .mj-pro-vs` | 1 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 5744 | `.mj-pro .mj-saikyo-n-vs-change` | 2 | pro/ | 怪しい（JS が付けるクラス） |
| 5749 | `.mj-pro .mj-saikyo-n-vs-change:focus-visible` | 2 | pro/ | 怪しい（JS が付けるクラス） |
| 5754 | `.mj-pro-vs-link` | 7 | pro/ | 怪しい（JS が付けるクラス） |
| 5764 | `.mj-pro .mj-pro-pick-note` | 1 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 5768 | `.mj-pro-compare-table` | 9 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 5780 | `.mj-pro-compare-table :is(th, td)` | 6 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 5789 | `.mj-pro-compare-table thead th` | 2 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 5794 | `.mj-pro-compare-table th[scope="row"], .mj-pro-compare-table thead th:nth-child(2)` | 3 | pro/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 5802 | `.mj-pro-compare-table .mj-pro-compare-link-value` | 2 | pro/ | 怪しい（JS が付けるクラス） |
| 5807 | `.mj-pro-compare-table .mj-houou-lgchip` | 3 | pro/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 6091 | `.mj-houou-suggest-item + .mj-houou-suggest-item` | 1 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 6356 | `.mj-houou-chip.is-pass` | 2 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 6361 | `.mj-houou-chip.is-out` | 2 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 6450 | `:is(.mj-houou-trend-tip-line, .mj-houou-lg-tipline):first-child` | 1 | 新サイトの基本の形（houou/ 系） | 怪しい（クラスの無いセレクタ） |
| 6454 | `.mj-houou-lg-tipline` | 1 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 6654 | `.mj-houou-rank tbody tr.is-me td, .mj-houou-rank tbody tr.is-me::after` | 1 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 6793 | `.mj-houou-lg-drop` | 7 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 6810 | `.is-saikyo a.mj-houou-player-span` | 3 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 6868 | `.mj-houou-play-slot .mj-race-play.hide` | 3 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス。生成スクリプトに出るクラス（データしだいで HTML に出る）） |
| 7035 | `.mj-houou-race .mj-race-chip.has-img` | 1 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 7044 | `.mj-houou-race .mj-houou-race-retry` | 4 | 新サイトの基本の形（houou/ 系） | 怪しい（JS が付けるクラス） |
| 7138 | `.mj-nav-band .mj-nav-band-ask[aria-expanded="true"]` | 2 | 共通ナビ | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 7149 | `.mj-nav-sheet .mj-houou-sheet-done` | 8 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7161 | `.mj-nav-sheet .mj-nav-sheet-close` | 5 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7201 | `.mj-nav-row[aria-current="true"]` | 2 | 共通ナビ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 7206 | `.mj-nav-row-body` | 4 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7213 | `.mj-nav-row-sub` | 3 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7222 | `.mj-houou-ask-form` | 6 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7231 | `.mj-houou-ask-form:focus-within` | 2 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7236 | `.mj-houou-ask-input` | 8 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7247 | `.mj-houou-ask-input:focus` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7251 | `.mj-houou-ask-input::placeholder` | 2 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7256 | `.mj-houou-ask-submit:disabled` | 1 | 共通ナビ | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 7261 | `.mj-houou-ask-details` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7265 | `.mj-houou-ask-summary` | 6 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7278 | `.mj-houou-ask-first` | 7 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7288 | `.mj-houou-ask-info` | 7 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7298 | `.mj-houou-ask-notices` | 4 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7305 | `.mj-houou-ask-result` | 4 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7312 | `.mj-houou-ask-result p` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7316 | `.mj-houou-ask-answer` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7320 | `.mj-houou-ask-lead, .mj-houou-ask-meta, .mj-houou-ask-notes` | 2 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7327 | `.mj-houou-ask-notes` | 2 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7332 | `.mj-houou-ask-message.is-closed` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7337 | `.mj-houou-menu.mj-houou-ask-players` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7341 | `.mj-houou-ask-player .mj-houou-card-title` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7360 | `.mj-houou-ask-message.is-closed` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7367 | `.mj-nav-ask-panel` | 6 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7377 | `.mj-nav-ask-panel[hidden]` | 1 | 共通ナビ | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 7381 | `.mj-nav-ask-panel .mj-houou-ask-form` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7385 | `.mj-nav-ask-panel .mj-houou-ask-submit` | 11 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7399 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card` | 7 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7410 | `.mj-nav-ask-panel .mj-houou-ask-meta a` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7415 | `.mj-nav-ask-panel .mj-houou-ask-player .mj-pro-plan-meta` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7419 | `.mj-nav-ask-panel .mj-houou-ask-players .mj-houou-card + .mj-houou-card` | 1 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7423 | `.mj-nav-ask-panel .mj-houou-card.mj-houou-ask-more` | 6 | 共通ナビ | 怪しい（JS が付けるクラス） |
| 7449 | `body:not(.mj-saikyo-n-page, .mj-live-n-page):has(.mj-video-page) .mj-nav-ask-panel .mj-ho…` | 1 | 共通ナビ | 怪しい（JS が付けるクラス。状態・属性の条件） |
| 7469 | `.mj-log-suggest li + li` | 1 | log/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 7473 | `.mj-log-suggest-item` | 11 | log/ | 怪しい（JS が付けるクラス） |
| 7487 | `.mj-log-suggest-item:active` | 1 | log/ | 怪しい（JS が付けるクラス） |
| 7492 | `.mj-log-suggest-kind` | 5 | log/ | 怪しい（JS が付けるクラス） |
| 7500 | `.mj-log-suggest-count` | 3 | log/ | 怪しい（JS が付けるクラス） |
| 7514 | `.mj-log-tag` | 10 | log/ | 怪しい（JS が付けるクラス） |
| 7527 | `.mj-log-tag-x` | 2 | log/ | 怪しい（JS が付けるクラス） |
| 7532 | `.mj-log-more` | 5 | log/ | 怪しい（JS が付けるクラス） |
| 7563 | `.mj-log-geo:disabled` | 1 | log/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 7652 | `.mj-log-shop` | 3 | log/ | 怪しい（JS が付けるクラス） |
| 7658 | `.mj-log-shop-name` | 4 | log/ | 怪しい（JS が付けるクラス） |
| 7665 | `.mj-log .mj-log-shop-name a` | 1 | log/ | 怪しい（JS が付けるクラス） |
| 7670 | `.mj-log-gmap` | 2 | log/ | 怪しい（JS が付けるクラス） |
| 7681 | `.mj-log-shop-sub` | 1 | log/ | 怪しい（JS が付けるクラス） |
| 7685 | `.mj-log-posts` | 5 | log/ | 怪しい（JS が付けるクラス） |
| 7693 | `.mj-log-post` | 3 | log/ | 怪しい（JS が付けるクラス） |
| 7700 | `.mj-log-post-photo` | 1 | log/ | 怪しい（JS が付けるクラス） |
| 7704 | `.mj-log-post-photo img` | 2 | log/ | 怪しい（JS が付けるクラス） |
| 7709 | `.mj-log-post-body` | 4 | log/ | 怪しい（JS が付けるクラス） |
| 7716 | `.mj-log-post-menu` | 1 | log/ | 怪しい（JS が付けるクラス） |
| 7720 | `.mj-log-more` | 2 | log/ | 怪しい（JS が付けるクラス） |
| 7817 | `.mj-houou-forecast .mj-fc-live[hidden]` | 1 | houou/forecast/ | 怪しい（クラスは HTML にある（見本の外のページか状態の組み合わせ）。状態・属性の条件） |
| 7997 | `.mj-houou-forecast .mj-fc-table.is-final .mj-fc-prob` | 1 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8002 | `.mj-houou-forecast tr.mj-fc-out-head td` | 3 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8008 | `.mj-houou-forecast tr.is-out` | 1 | houou/forecast/ | 怪しい（JS が付けるクラス。クラスは HTML にある（見本の外のページか状態の組み合わせ）） |
| 8013 | `.mj-houou-forecast tr.is-out .mj-race-name small` | 1 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8017 | `.mj-houou-forecast tr.is-selected .mj-race-name` | 2 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8022 | `.mj-houou-forecast tr.is-now` | 1 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8030 | `.mj-houou-forecast .mj-fc-detail-title` | 6 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8039 | `.mj-houou-forecast .mj-fc-detail-final` | 3 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8049 | `.mj-houou-forecast .mj-fc-places-title` | 6 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8058 | `.mj-houou-forecast .mj-fc-places-list` | 6 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8067 | `.mj-houou-forecast .mj-fc-place` | 7 | houou/forecast/ | 怪しい（JS が付けるクラス） |
| 8077 | `.mj-houou-forecast .mj-fc-close` | 6 | houou/forecast/ | 怪しい（JS が付けるクラス） |

#### 判定外（全件）

| 行 | セレクタ | 理由 |
|---|---|---|
| 360 | `::-moz-focus-inner` | ブラウザ専用の擬似要素を含み、Chromium の CSS.supports が読めないと返した（ほかのブラウザ向け・判定の外） |
| 395 | `::-webkit-datetime-edit-day-field, ::-webkit-datetime-edit-fields-wrapper, ::-webkit-date…` | ブラウザ専用の擬似要素を含み、Chromium の CSS.supports が読めないと返した（ほかのブラウザ向け・判定の外） |
| 419 | `::-webkit-search-decoration` | ブラウザ専用の擬似要素を含み、Chromium の CSS.supports が読めないと返した（ほかのブラウザ向け・判定の外） |
| 7274 | `.mj-houou-ask-summary::-webkit-details-marker` | ブラウザ専用の擬似要素を含み、Chromium の CSS.supports が読めないと返した（ほかのブラウザ向け・判定の外） |
| 7742 | `.mj-log-terms-button::-webkit-details-marker` | ブラウザ専用の擬似要素を含み、Chromium の CSS.supports が読めないと返した（ほかのブラウザ向け・判定の外） |
| 3603 | `.mj-race .mj-race-play` の `-webkit-backdrop-filter: blur(3px)` | Chromium が読まない宣言（Safari 向けの接頭辞の見込み） |
| 6849 | `.mj-houou-race .mj-houou-play-slot .mj-race-play` の `-webkit-backdrop-filter: none` | Chromium が読まない宣言（Safari 向けの接頭辞の見込み） |

### コメント

- #734: 判断待ち（issuecomment-7667393277）
- #528: 判断待ち（issuecomment-7667393420）

## 報告

- 状態: 判断待ち / 続き: CHAT-1213-SRV-52
- ブランチ: work/1213-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1213-SRV-51.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-srv
- 確認用URL: なし（調べるだけで、ページは変えていない）
- マージ: ログと決定だけ（ドキュメントのみ）を cloudflare へ入れた（df629745bb..500b5e52f6、2026-12-13 15:24 JST。この報告の版は追いの push で入れた）
- issue: #734・#528（着手中・判断待ちのコメント。どちらも閉じていない）
- 判断が必要なこと:
  1. 消す範囲。数は経過の「合計」「系統ごとの数」、全件は表A・表B。撮り比べの手間は、見本で当たったページ（規則ごとに最大5件を記録した分の和。下限）× 明暗 × 390/1280:
     - 案A（推奨）: **「確か」だけを消す**。表A の 99 宣言（43 規則）と表B の 15 規則。表A の分は値を `initial` に変えても見本 43 ページの計算済みスタイルが変わらないことを確かめ済み。撮り比べは 43 ページ前後 × 4。SRV-50 で見つかった2つ（`--mj-race-warm` と `.mj-houou-players` の6つの変数）と、それを指すコメント（3844〜3846 行・4874 行）もここに入る
     - 案B: 案A を系統で2段に分ける。段1 は順位変動 race/ の土台・鳳凰戦 houou/・新サイトの基本の形の 76 宣言（27 規則。houou・ouka・jwrc・wrcr ほか 20 ページ前後）、段2 は残りの 23 宣言（最強戦 7・Bootstrap から移した 6・houou/forecast/ 3 ほか、16 規則。28 ページ前後）と表B の 15 規則。1回の差分が小さくなる代わりに、指示とマージが2回
     - 案C: 「怪しい」（表A 276・表B 264）も1件ずつ確かめて消す。JS の状態（メニューを開く・検索に打つ・並べ替えるなど）ごとに撮る必要があり、系統ごとに1指示ずつ（10 指示前後）の見込み。案A の後に、規則の数の多い系統（鳳凰戦 houou/ の表A 怪しい 186、最強戦 saikyo/ の表B 怪しい 51 など）から選ぶ形を勧める
  2. 表B の「確か」のうち 11 規則は、Bootstrap から移した規則（#734、2026-12-10）。移したときの「ページが当たる規則だけを写した」という style.css 先頭のコメントと食い違う（`hr`・`pre`・`kbd`・`fieldset` などは今の HTML に無い）。消すときにこのコメントも直すか
- 未確認の項目: 「怪しい」の各件が本当に効いていないか（見本の外のページ・JS の状態・Chromium 以外のブラウザ）。方法の限界は経過の「限界」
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
