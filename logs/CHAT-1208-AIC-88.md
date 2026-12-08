# CHAT-1208-AIC-88

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-aic-nav
- 着手時HEAD: 1ec67248d9

## 指示

【Claude作成】Claude Code 向け指示：共通ナビが古い形（濃色の帯）のまま残っているページを洗い出す（調べだけ） Chat-Ref: CHAT-1208-AIC-88 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示。変えてよいのは docs/logs と docs/decisions だけ〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-nav を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-nav の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-nav を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
サイトの公開しているページのうち、共通ナビが新しい形（細い帯・≡ のメニュー・AI 検索のアイコン）になっていないページを洗い出し、統一するか・どこまでやるかを平野さんが数を見て決める材料を作る。コードは変えない。
決定（2026-12-08、平野さん）

* 共通ナビが古い形のまま残っているページを、調べだけの指示1本で洗い出す（チャット側の案 A。今は直さない）

前提（チャット側。平野さんの決定ではない）

* 新しい形にするページは `navbar.js` が決める（`newNavCurrent` が入るパス・ファイル名と、`<body>` の `mj-saikyo-n-page`・`mj-live-n-page`・`mj-title-n-page`。帯だけ新しい形にするページは `mj-nav-only-page`）。一覧と仕様は docs/notes/design.md「1」の冒頭と「共通ナビ（新しい形）」の行（guide dececea5 の写しでチャット側が読んだ）。それ以外のページは `navbar-dark bg-dark` の古い形（同じ節）。実物と食い違えば実物を正にしてログに書く
* log/ は新しい形で、AI 検索のアイコンも出ている（CHAT-1208-AIC-87 のログ `## 経過`「(d) 画面」）
* 牌効率・良栄の成績・成績詳細は帯だけ新しい形にした（#719、2026-12-07 に閉じた。docs/decisions/design-renewal.md）
* 共通ナビ（`navbar.js`・`assets/nav.js`）は TOP 系列の受け持ち。未マージの `work/1205-top` が `navbar.js` を変えている（CHAT-1208-AIC-87 のログ `## 経過`「(e)」の時点。要確認）

手順

1. 公開しているページ（`.html` と、`_redirects` で `index.html` を返すディレクトリ。`.assetsignore` で配信しないもの、転送だけのもの、docs・workers・テスト用のものは除く。除いた種類と数も書く）をすべて挙げ、各ページを次の4つに分ける: (a) 新しい形 (b) 帯だけ新しい形 (c) 古い形（濃色の帯） (d) 共通ナビを読み込まない。分け方は `navbar.js` の判定（関数名と行番号を添える）とページの `<body>` の class・`navbar.js` の読み込みで決める
2. ログの `## 経過` に、4つの区分ごとの数と、(c)・(d) のページの一覧を表で書く（列: パス・ページの名前〈`<title>`〉・生成するスクリプト〈手で置いたページは「手書き」〉・本文が新サイトの基本の形か古い形か）。同じ生成スクリプトのページが多いときは、スクリプトごとにまとめた数と代表のパス3つでよい（ただし (c)・(d) の合計の数は全件で数える）。(c) のうち、本番で開いて古い形を確かめたもの3ページ（`https://ryoei.pro/<パス>?v=<任意の値>`、UA は `mj-internal`）も書く
3. (c)・(d) を、統一するときの手間でまとめた案（例: 帯だけ替える〈#719 の形〉で済むもの・本文も作り直しが要るもの・ほかの系列が作り直し中のもの・載せたままでよいもの〈転送先が無い古いページなど〉）に分け、まとまりごとに得・損と変わるファイル・受け持ちの系列・指示の本数の見込みをログの「判断が必要なこと」に書く。チャット側の推奨は書かない。あわせて、未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で `navbar.js`・`assets/nav.js`・`style.css` の「新しいナビ」の節を変えているものを書く。上の「決定」を docs/decisions の分野のファイル（docs/decisions/README.md で決める）に記録する

止まる条件

* 前提の事実が実物と食い違い、どちらが正かでこの調べの範囲が変わる（範囲が変わらないものは止まらず、ログに書いて進める）
* 差分が docs/logs と docs/decisions の外に出る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-88.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: `## 指示` 欄の末尾は指示文の最後の行と一致した
- 同じ Chat-Ref のコミット: なし（`git log --all --grep`）。`AIC` は既存の系列の続き
- 0章ゲート: 調べだけの指示なので対象外。issue の state: 指示文が対象にする issue は無い（#719 は経緯の参照だけ）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある。前の指示と同じく、冒頭の行が1行につながった形で貼られたので受け取ったまま写した
- 指示文の「決定」の欄の1行は平野さんの判断と読める
- 作業ブランチ: `work/1208-aic-nav` はローカル・リモートとも無かったので `git checkout -b work/1208-aic-nav origin/cloudflare`（1ec67248d9）。ログだけのコミットを先に push した

### 手順1: 公開しているページと4つの区分

数え方（手元の python。`git ls-files '*.html'` の全件を、下の除外の後に分けた。スクリプトは作業ファイルで、リポジトリには入れていない）:

- 対象: リポジトリの `.html` 3,992件のうち、配信しないディレクトリの下を除いた 3,981件（下の除外は `scripts/` の11件だけで、`data/`・`docs/`・`workers/`・`.github/`・`.claude/` の下に `.html` は無い）。ディレクトリの URL は `_redirects` の `200` の行（48行）で `index.html` を返すので、`<dir>/index.html` を `/<dir>/` として数えた
- 除いたもの:
  - `.assetsignore` で配信しないもの: `scripts/` の下の `.html` 11件（テスト・道具の HTML）。`data`・`docs`・`workers` は `.html` 0件
  - 転送だけのもの: `_redirects` の `301` の行は 1,207行あるが、転送元に `.html` のファイルが残っているものは0件（旧ページは生成をやめてファイルを消してある）。`<meta http-equiv="refresh">` の HTML も0件
  - docs・workers・テスト用: 上のとおり 0件（`scripts/` の11件はテスト用を含む）
- 公開しているページ: 3,992 − 11 = 3,981件（noindex の未公開・凍結のページを含む。下の表の「noindex」）

分け方（`navbar.js` の判定。関数ではなく読み込み時に上から動く文。行番号は 1ec67248d9 の時点）:

| 区分 | 判定 |
|---|---|
| (a) 新しい形 | `navbar.js` 72〜114行の if の連鎖で `newNavCurrent` が入り、`navOnlyPage` が偽。パス: `/log/`（72行）・`/resource_dictionary.html`（74行）・`/houou/`・`/ouka/`・`/r/`・`/top/`・`/jwrc/`・`/wrcr/`・`/pro/`（85〜100行）、`<body>` の class: `mj-saikyo-n-page`（101行）・`mj-live-n-page`（103行）・`mj-saikyo-t-page`（106行）・`mj-title-n-page`（112行）、パスの正規表現 `/(wayhome|exam|mtsuku|study|live)/`（109行）。帯は `if (newNavCurrent)` の `mjNavBand()`（141行・145行） |
| (b) 帯だけ新しい形 | 同じ連鎖で `navOnlyPage = true`（76〜84行: `/resource_efficiency.html`・`/rh_results.html`・`/rh_results_detail.html`）。122〜124行で `<body>` に `mj-nav-only-page` を付ける |
| (c) 古い形（濃色の帯） | `navbar.js` を読み込むが `newNavCurrent` が空。帯は document.write の `navbar-dark bg-dark` のまま（126行の付け替えが動かない） |
| (d) 共通ナビを読み込まない | `<script src=…navbar.js>` が無い |

区分ごとの数:

| 区分 | 数 | 内訳 |
|---|---|---|
| (a) 新しい形 | 3,785 | live/ 1,169・pro/ 1,100・saikyo/ 912・title/ 388・mtsuku/ 62・wayhome/ 47・study/ 41・exam/ 13・houou/ 13・jwrc/ 12・ouka/ 12・wrcr/ 12・log/ 1・r/ 1・top/ 1・resource_dictionary.html 1。うち本文が濃色のまま帯だけ新しいもの: 最強戦の卓（`mj-saikyo-t-page`）663 と番組の濃色のページ（wayhome/・exam/・mtsuku/・study/ と live/ の個別ページ。`/(wayhome|…)/` の分岐）。noindex: study/ 41・houou/ 1・ouka/ 1・pro/ 1・r/ 1・top/ 1 |
| (b) 帯だけ新しい形 | 3 | resource_efficiency.html・rh_results.html・rh_results_detail.html（#719） |
| (c) 古い形 | 192 | books/ 191（index と書籍の個別 190）・404.html 1 |
| (d) 読み込まない | 1 | `/`（index.html） |
| 計 | 3,981 | |


### 手順2: (c)・(d) の一覧

| パス | ページの名前（`<title>`） | 生成するスクリプト | 本文 | noindex |
|---|---|---|---|---|
| `/books/`（index） と `/books/<ISBN13>.html` 190件（計191。代表: `/books/`・`/books/9784801937062.html`・`/books/9784046013460.html`） | 書籍 \| ryoei.pro／「<書名> \| 書籍 \| ryoei.pro」 | `scripts/generate_books_pages.py`（開発凍結、`regenerate.py` の `FROZEN_FROM_ALL`） | 古い形 | すべて noindex（2026-09-22 の凍結の決定、docs/notes/books-freeze.md）。`sitemap-books.xml` には載っている |
| `/404.html` | ページが見つかりません | 手書き（最後の変更 600f150cd2、2026-10-31） | 新サイトの色に寄せた単独の形（`<body class="mj-404">`。style.css 5678行付近の `:root:has(.mj-404)`）。帯は古い形 | noindex |
| `/`（`index.html`） | 平野良栄 \| 麻雀プロ（日本プロ麻雀連盟） \| ryoei.pro | 手書き（テンプレート由来。`index.js` と assets/vendor の部品） | 古い形（`<nav id="navbar" class="nav-menu navbar">` の自前のナビ） | なし |

(c)・(d) の合計: 193件（(c) 192・(d) 1）。

本番で開いて確かめたもの（Playwright、UA に `mj-internal`、`?v=aic88`）:

| URL | HTTP | `nav.navbar` の class | AI 検索のアイコン | 帯の地 |
|---|---|---|---|---|
| `https://ryoei.pro/books/?v=aic88` | 200 | `navbar navbar-expand-lg navbar-dark bg-dark` | なし | rgb(33, 37, 41)（`#212529`） |
| `https://ryoei.pro/books/9784801937062.html?v=aic88` | 200 | 同上 | なし | 同上 |
| `https://ryoei.pro/404.html?v=aic88` | 200 | 同上 | なし | 同上 |
| `https://ryoei.pro/?v=aic88`（(d)） | 200 | `nav-menu navbar` | なし | 透明（テンプレートのナビ） |

### 前提との突き合わせ

- 新しい形を決める class: 前提の3つ（`mj-saikyo-n-page`・`mj-live-n-page`・`mj-title-n-page`）のほかに、`mj-saikyo-t-page`（106行）とパスの正規表現（109行）も新しい帯にする。範囲は変わらないので止まらずに進めた
- docs/notes/design.md 34行「共通ナビ（`navbar.js`）は全ページで `navbar-dark bg-dark`」は、新しい形のページでは `navbar.js` 126行が外すので、書き出しが実物と合わない（同じ行の後ろで新しい形の例外を書いている）。直すかは「判断が必要なこと」
- log/ は新しい形（(a)）。#719 の3ページは (b)。前提のとおり
- `work/1205-top` は今も未マージで `navbar.js` と `index.html` を変えている（下の表）

### 未マージの work/ ブランチ（`navbar.js`・`assets/nav.js`・`style.css`）

`git fetch --prune` の後の `git branch -r --no-merged origin/cloudflare` の各ブランチで、三点の差分を見た。

| ブランチ | 変えているファイル | 中身 |
|---|---|---|
| `work/1205-top` | `navbar.js`・`index.html` | CHAT-1206-TOP-38（判断待ち、2026-12-06）。新トップを `index.html` にし（`navbar.js` を読み込む）、`navbar.js` の `/top/` の分岐を `/`・`/index.html` に替える。マージされれば (d) の `/` は (a) になる |
| `work/1204-prp-nenpyo` | `style.css`（47行の追加） | PRP-72（判断待ち）。足した行に共通ナビ（nav）の規則は無い |
| ほか | なし | `assets/nav.js` を変えているブランチは無い |

### 手順3

- まとまりと選択肢は `## 報告` の「判断が必要なこと」に書いた（推奨は書かない）
- 決定を `docs/decisions/design-renewal.md` に「2026-12-08（CHAT-1208-AIC-88）」として足した（共通ナビの新しい形の決定がこのファイルにあるため）
- docs/logs・docs/decisions だけの差分なので、冒頭の「マージ:」の行のとおり cloudflare へ入れる

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-AIC-89
- ブランチ: work/1208-aic-nav
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-AIC-88.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-aic-nav
- 確認用URL: なし
- マージ: ログと決定のみ（c00903b0e8）
- issue: なし
- 判断が必要なこと:
  - 古い形が残るのは3まとまり・193件だけ（公開しているページ 3,981件のうち (a) 3,785・(b) 3,(c) 192・(d) 1）。まとまりごとに、統一するか・どうするか:
  - G1 トップ `/`（(d) 1件）: 未マージの `work/1205-top`（CHAT-1206-TOP-38、判断待ち）が新トップに切り替え、`navbar.js` の分岐も替える。得: その判断（マージ）だけで (a) になり、新しい指示は要らない。損: TOP-38 の判断待ちに縛られる。変わるファイル: `index.html`・`navbar.js`（既にブランチにある）。受け持ち: TOP。本数: 0本（TOP-38 のマージ）
  - G2 404.html（(c) 1件）: 帯だけ新しい形にする（#719 の形、`navbar.js` の分岐に `/404.html` か `<body>` の `mj-404` を足す）か、本文が新サイトの色に寄っているので新しい形（(a)）にする。得: 小さい（`navbar.js` 1か所＋見た目の確かめ）。どのページからも迷い込む先なのでナビの入口（≡・AI 検索）がそろう。損: 404 は noindex で見られる数が少ない。本文の色の規則（style.css の `.mj-404`）と帯の色の合わせの確かめが要る。変わるファイル: `navbar.js`（＋ `style.css` の確かめ）。受け持ち: TOP。本数: 1本（G3 と同じ指示にまとめられる）
  - G3 books/（(c) 191件、開発凍結・すべて noindex）: (i) 載せたまま（凍結のまま）。得: 手間0。損: 直接来た人には古い帯。#692「書籍のリニューアル」（open）の作り直しで変わる見込み。(ii) 帯だけ新しい形（#719 の形、`navbar.js` に `/books/` の分岐と `navOnlyPage`）。得: `navbar.js` の数行で191件そろう。損: 凍結中のページに触る（凍結の決定〈docs/notes/books-freeze.md〉と #692 の扱いの判断が要る）。本文の色との合わせ（暗い配色）の確かめ。受け持ち: TOP（`navbar.js`）。本数: 1本。(iii) #692 のリニューアルで本文ごと新しい形にする。得: 本文もそろう。損: リニューアルの系列・時期に従う。本数: #692 の指示に含める
  - docs/notes/design.md 34行の書き出し「共通ナビ（`navbar.js`）は全ページで `navbar-dark bg-dark`」は新しい形のページと合わない。docs だけの直しとして別の指示で直すか（この指示は docs/logs・docs/decisions の外を変えないので直していない）
- 未確認の項目: なし（数は一度 3,970・3,971 と書き誤り、`git ls-files` の全件〈3,992〉で数え直して直した）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3b157cd1）: https://github.com/retroeater/mj-logs/tree/main/guide/3b157cd1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3b157cd1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md
