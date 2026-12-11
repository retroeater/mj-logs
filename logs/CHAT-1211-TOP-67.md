# CHAT-1211-TOP-67

- 着手日時: 2026-12-11
- 対象issue: #750
- ブランチ: work/1211-top-4
- 着手時HEAD: 98b33f4f96

## 指示

【Claude作成】Claude Code 向け指示：サイトのトップに「記事」の面（連盟公式 note などの記事の新着）を足す（プレビューで止まる） Chat-Ref: CHAT-1211-TOP-67 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-top-4 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-top-4 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
サイトのトップ（`index.html`、`scripts/generate_top_page.py`）に、「記事」シートの記事を公開日の新しい順に出す「記事」の面を足す。リピーター向けの新着として、2026-12-08 に保留にした「連盟ニュース」の面の代わりにする。
決定（2026-12-11、平野さん）

* トップに「記事」の面を足す（2026-12-11 の棚卸しで、issue の整理の次に進めると決めた）
* 出す記事: 「記事」シート（スプレッドシート「R_辞書・書籍・CD・記事・所属」）の「表示」が Y の行すべて。登録名の無い記事（連盟の告知など）も出す（登録名のある選手の記事だけにする案・シートに「トップ」の列を足す案は採らない）
* 置き場所: 「番組」の面の下、「今日は何の日？」の上

前提（チャット側。平野さんの決定ではない）

* 「記事」の面の元は pro/ の個別ページの記事の面と同じ（`scripts/generate_pro_pages.py` の `load_articles()`・`article_table()`・見出し画像 `data/note_thumbs.json`。docs/notes/pro-pages.md の記事の節）。トップは書籍の面と同じく pro/ の関数を使う（`book_list()` が `generate_pro_pages` の書籍の関数を使っているのと同じ形）。ただし pro/ は登録名が在籍者に当たる記事だけを選手ごとに出すので、トップは登録名に当たらない行も落とさない形にする（要確認）
* 「表示」が Y の行の見出し画像は、登録名の有無にかかわらず取られている（要確認。取られていなければ画像の無い行は書籍と同じ空の枠で出し、ログに書く。取り方は変えない）
* チャット側の判断（仮置き。プレビューを見て平野さんが直せる値にする）:
   * 行の形: pro/ の記事の面の行と同じ（左に見出し画像の横長の枠、右に題と2段目）。2段目は「公開日 · 著者」（著者は登録名が在籍者に当たったときだけ、書籍の面の著者と同じ当て方。当たらなければ公開日だけ）。有料の記事は pro/ と同じく題の後ろに鍵。行き先は記事の URL（新しいタブ）
   * 件数: 書籍の面と同じく、すべての Y の行を焼き、最初は3件（`ARTICLES_FIRST`）、「もっと見る」で10件ずつ（`ARTICLES_STEP`）。「もっと見る」は既存の `setupList()`（`data-top-list`）を使う
   * 見出しは「記事」。行が0件なら面を出さない。シートが読めないときは警告して面を出さない（誕生日の毎朝の更新を止めない。書籍・番組と同じ扱い）
   * 未来の公開日の行の扱いは pro/ の記事の面と同じにする
* 未マージの work/ との重なりは手順1で確かめる（チャット側は見ていない）
* この指示でトップの見た目が変わるので、マージの前にチャット側がプレビューを見る（docs/notes/chat-side-operations.md「確認用 URL」）

手順

1. 上の「前提」の関数と形を実物で確かめ、食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、`scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/generate_pro_pages.py`・`docs/notes/top-page.md` の同じ箇所を変えている未マージの work/ が無いか確かめる。同じ目的の issue をクローズ済みも含めて検索し、無ければ「サイトのトップに『記事』の面を置く」を起票して着手中のコメントを書く（有れば止まって報告）
2. 「記事」の面を作る（上の決定と前提のとおり）。検査を `scripts/tests/test_top_page.py` に足す（Y の行だけ・登録名の無い行も出る・新しい順・3件と「もっと見る」・著者の当て方・有料の鍵・行き先の URL の検査〈https とルート相対だけ〉・シートが読めないときに面を出さない・置き場所が番組と今日は何の日？の間）。足した検査は、確かめる対象を外すと落ちることを確かめる。docs/notes/top-page.md の「面」の並びと、新しい「記事」の節を足す
3. 確かめる: (a) `python3 -m unittest discover -s scripts/tests` がすべて通る (b) `top_page` を再生成し、`index.html` の差分が「記事」の面の追加（と、その日の毎朝の再生成で入る分）だけ (c) 390px・1280px、明暗で面を撮り、行の形・画像・「もっと見る」が書籍・番組の面と同じ見え方になっているかをログに書く (d) 差分（生成物を除く）を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: pro/ の記事の面と食い違わないこと、登録名の無い行の扱い、検査が対象を外すと落ちること）。要修正が出たら直さずに止まる。すべて満たしたら、プレビュー（Workers Builds の別名 URL）を最終報告に書いて判断待ちで止まる

止まる条件

* 「前提」の関数・形が実物と食い違い、作り方を決め直す必要がある
* 未マージの work/ ブランチが、対象のファイルの同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 同じ目的の issue がある
* pro/ の記事の面の見た目・動きを変える必要が出た（pro/ は変えない）
* CSP（`_headers`）を変える必要が出た
* 3 の (a)〜(d) のどれかを満たさない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（仮置きの値の一覧を書く）
* マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。マージは別の指示で行う）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-TOP-67.md?v=<SHA> だけ。プレビューの URL は例外としてターミナルにだけ書く）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の空行を除いた最後の行は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 同じ Chat-Ref のコミットは0件。TOP は最初の指示ではないので `XXX` の重複は見ない
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有る（指示文は改行が詰まった形で届いたので、届いた形のまま「指示」欄に写した）
- 0章ゲート: 実装を含む指示。ガイド4文書に規則を足す指示ではない
- 作業ブランチ: `work/1211-top-4` はリモート・ローカルとも無し → origin/cloudflare（98b33f4f96）から作った。ログ先行のコミットは f8f0e4e5b7

### 手順1: 前提の確かめ・重なり・起票

- 前提の関数は実物と一致: `generate_pro_pages.load_articles(warn, stop=None)`（見出しが欠けると警告して []、隠れた行は止める）・`article_table()`・`load_note_thumbs()`・`note_thumb()`・`paid_title()`・`row_link()`・`panel()`・`matched_names()`、`Article = (title url date paid thumb)`、並びは公開日の降順・同じ日はタイトルの順。「表示」の判定は `other_book.article_shown()`
- `article_table()` は在籍者に当たらない登録名の行を落とす（前提の「要確認」のとおり）。トップは1行の検査だけを使いたいので、`article_table()` の中の1行の検査（タイトル・URL・公開日・種別の警告・見出し画像）を `article_item()` に切り出して共有した（pro/ の出力は変えない。`test_pro*.py` は切り出しの前後とも通る）
- 見出し画像: `data/note_thumbs.json` は requested 25・found 25。`fetch_note_thumbs.py` は「表示」が Y の行を登録名に関係なく照会している（前提のとおり）
- URL: pro/ の `lib/url.safe_url()` は http も通す。指示の「https とルート相対だけ」に合わせ、トップでは https の行だけを出す（pro/ は変えない）。シートの URL は外部の記事なので、ルート相対の行は `safe_url()` が通さず出ない
- 未マージの work/ との重なり（同じ関数・行を変えているものは無いので止まらない）:
  - work/1204-prp-nenpyo: `generate_pro_pages.py` の BOOK_MAX の後の定数と年表の関数、`style.css`
  - work/1210-fcs: `style.css`
  - work/1211-srv: `index.html` の `<head>` の theme-color（再生成の index.html と行が違う）
  - work/1211-prp-3（作業中に出た）: `generate_pro_pages.py` の OGP の関数（`ogp_*`・`draw_ogp` など）。記事の関数とは別
  - `generate_top_page.py`・`assets/top.js`・`assets/top.css`・`docs/notes/top-page.md` を変えている未マージの work/ は無し
- 同じ目的の issue: 無し（REST の `search/issues`、クローズ済みを含む）。近いもの: #741（note の新着記事の運用）・#703（pro/ の記事の面、closed）・#685
- 起票: #750「サイトのトップに『記事』の面を置く」（状況: 対応中・分野: UI/UX・対象: index）。着手中のコメントを書いた

### 手順2: 実装・検査・文書

- `generate_top_page.py`（0559f607e2）: `ARTICLES_TITLE`・`ARTICLES_FIRST, ARTICLES_STEP = 3, 10`、`TopArticle`、`article_list()`（Y の行だけ → `article_item()` → https だけ → 著者は `matched_names()` の当たり → 同じ URL は最初の行で1件・著者はまとめる → 公開日の降順・同じ日はタイトルの順）、`load_articles()`（シート・見出し画像。行の警告は pro/ の生成が出すので黙る）、`article_row()`（pro/ の記事の行と同じ `row_link()`＋`note_thumb()`、新しいタブ、`data-top-row`）、`articles_panel()`（`panel()`＋`data-top-list`、末尾に「もっと見る」、0件なら空）。`load()` は書籍と同じ `guarded()` で読む（読めなければ警告して面を出さない）。`render()` の並びで番組と今日は何の日？の間に置いた。書籍と記事の2段目は同じ書き方なので `day_and_authors()` にまとめた（書籍の行の出力は変わらない）
- `test_top_page.py`: `ArticlesTest` 8本（Y の行だけと並び・登録名の無い行も出る・同じ URL・https だけ・有料と見出し画像・3件と「もっと見る」と行の形と href・シートが読めないとき・置き場所）、`RenderTest` の並びと空のときに `top_articles` を足した
- 変異の確かめ（scratchpad の mutate.py。対象を1つずつ外して `test_top_page.py` を回す）: 15件すべて落ちた（表示の検査を外す・在籍者の無い行を落とす・古い順・同じ日を題で並べない・https の絞りを外す・著者をまとめない・最初の件数・著者を出さない・鍵を出さない・新しいタブにしない・見出し画像を出さない・0件でも面を出す・「もっと見る」を外す・置き場所を番組の前・今日は何の日？の後）
- docs/notes/top-page.md（a43f5dfbe0）: 面の並びに「記事」、「記事」の節、データ・JS・「もっと見る」の行に記事を足した

### 手順3: 確かめ

- (a) `python3 -m unittest discover -s scripts/tests`: 3034件 OK
- (b) regenerate-page.yml を `target_page=top_page` で work/1211-top-4 に起動（run 48705710776、success）。生成物のコミット 0fc359c089 は `index.html` の29行の追加だけ（`top_articles` の見出し・`<nav>`・行25件・「もっと見る」・`</nav>`）。同じ日なので毎朝の分の差は無し。行は25件で見出し画像は25件とも有り、今の Y の行は25件とも登録名が在籍者に当たり、2段目に著者が付いた（登録名の無い行は今のシートに無いので、その形は検査だけで確かめた）
- CSP: 見出し画像は `assets.st-note.com`（pro/ と同じ）。`_headers` の `/*` の `img-src` は `https:` を許しているので変えていない
- (c) 作業ツリーを http.server で配り、Playwright（390px・1280px × 明暗）で書籍・番組・記事の面を撮った。`assets.st-note.com` はこのセッションから届かないので、見出し画像はサイトの OGP 画像で代えて撮った（枠と切り抜きを見るため。実物の画像の見え方はプレビューで見てもらう）
  - 行の形: 書籍・番組と同じ `.mj-houou-card` の白（暗では濃い灰）の囲み・区切り線・右の ›。文字色は書籍の行と同じ（明 rgb(29,29,31)・暗 rgb(245,245,247)）、行の余白 10px 16px・16px
  - 画像: 左の枠は 96×50（pro/ の `.mj-pro-article-thumb` と同じ）。pro/ の個別ページ（同じ記事の行）と並べて撮り、枠・題・鍵の見え方が同じこと、違いは2段目に著者が付くことだけを確かめた
  - 「もっと見る」: 最初3件、押すと13件、もう一度で23件（ボタンは残る）。書籍・番組と同じ形のボタン（左に「もっと見る」、右に ⌄）
  - 1280px では本文の幅（368px の列）に収まり、長い題は2行に折り返す（番組の面と同じ）
  - ページのエラーは、届かない外部（cloudflareinsights）の読み込みの失敗だけ
- プレビュー（Workers Builds の別名 URL。URL はターミナルの最終報告にだけ書く）: HEAD 0fc359c089 の check-runs「Workers Builds: mj」success。プレビューの index.html に `top_articles` があり、行25件、見出しの並びは favorites・dojo・birthdays・books・episodes・articles・onthisday
- (d) 新しい文脈のサブエージェントのレビュー（f8f0e4e5b7..0fc359c089 の scripts/・docs/notes/top-page.md・index.html。観点: pro/ の出力が変わらないこと、登録名の無い行・同じ URL の行の扱い、検査が対象を外すと落ちること、index.html の差分、コード規約）: 要修正0件、提案4件
  - pro/: 切り出しの前と後の `article_table()` を、乱数で作った記録で3000回突き合わせ、戻り値・警告の並び・標準出力がすべて一致した。生成した index.html の記事25件の URL の集合は、pro/ の個別ページの記事の面の URL の集合と一致した
  - 検査: レビュー側でもコードを1か所ずつ壊して確かめ、記事の面の中身（表示・https・重複・並び・件数・鍵・画像・新しいタブ・置き場所・著者）はすべて落ちた。素通りしたのは提案3の所
  - 提案の扱い（直していない。レビューの後に変えるとレビューを受けていない差分になるため。docs/notes/self-review.md）:

| 提案 | 扱い |
|---|---|
| 1. http の URL の行は、「表示」が Y でもトップに出ず、警告も出ない（pro/ は http のまま出す）。今のシートに http の行は無い | 仕様の判断なので `## 報告` の「判断が必要なこと」に書いた |
| 2. `Data` の `defaults=((),)` は不要で、articles を渡し忘れても空の面になって気づかない | #750 に移した |
| 3. シートが読めないときの検査が `load()` を通っていない（`guarded()` を外しても通る）。行の「（新しいタブで開く）」を確かめる assert が無い | #750 に移した |
| 4. assets/top.js の `setupList()` のコメントと docs/notes/top-page.md の CSS の行に記事が入っていない（文言だけ） | #750 に移した |

## 報告

- 状態: 判断待ち（プレビューを見て仮置きの値を決めてもらう。マージは別の指示で行う） / 続き: CHAT-1211-TOP-68
- ブランチ: work/1211-top-4
- ログ: docs/logs/CHAT-1211-TOP-67.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-top-4
- 確認用URL: Workers Builds の別名 URL（非公開なのでターミナルの最終報告にだけ書いた）。トップの「番組」の下に「記事」の面
- マージ: していない（指示の「マージ: 判断待ちで止まる」のとおり）
- issue: #750 を起票した（状況: 対応中のまま。判断待ちのコメントを書いた）
- 判断が必要なこと:
  - 仮置きの値（チャット側の判断。プレビューを見て直す）:

| 項目 | 仮置きの値 | 場所 |
|---|---|---|
| 見出し | 「記事」 | `ARTICLES_TITLE` |
| 件数 | 最初3件、「もっと見る」で10件ずつ（今は25件） | `ARTICLES_FIRST`・`ARTICLES_STEP` |
| 行の形 | pro/ の記事の行と同じ（左に見出し画像 96×50、題〈有料は鍵〉、2段目「公開日 · 著者」） | `article_row()` |
| 著者 | 登録名が在籍者に当たった人だけ（書籍と同じ当て方）。当たらなければ公開日だけ | `article_list()` |
| 行き先 | 記事の URL を新しいタブで | `article_row()` |
| 同じ URL の行 | 1件にまとめ、題・公開日・画像はシートの最初の行、著者は行をまたいでまとめる | `article_list()` |
| 0件・読めないとき | 面を出さない（読めないときは警告） | `articles_panel()`・`load()` |
| 未来の公開日 | 除かない（pro/ と同じ） | `article_list()` |

  - http の URL の行の扱い: 指示の「https とルート相対だけ」に合わせ、トップでは http の行を出さない。pro/ は http の行も出すので、トップと pro/ で食い違う。今のシートに http の行は無い。http の行が入ったときに、黙って出さない（今の形）・警告を出す・pro/ も https だけにする、のどれにするか
- 未確認の項目:
  - 見出し画像の実物の見え方: `assets.st-note.com` にこのセッションから届かないので、撮影では画像をサイトの OGP 画像で代えた。枠の大きさ（96×50）と並びは確かめた。実物の画像はプレビューで見てもらう
  - 本番には入れていない（マージしていない）
- エラー:
  - ログの経過を足すとき、`## 指示` 欄の中の文字列「## 報告」の位置に差し込んでしまった（ログにはまだ `## 報告` が無かった）。push する前に気づき、コミット済みの版から足し直した。`## 指示` 欄が変わっていないことを確かめた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed395887）: https://github.com/retroeater/mj-logs/tree/main/guide/ed395887

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md
