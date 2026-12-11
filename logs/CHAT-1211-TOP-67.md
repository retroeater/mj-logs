# CHAT-1211-TOP-67

- 着手日時: 2026-12-11
- 対象issue: （手順1で起票する）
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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 98b33f4f）: https://github.com/retroeater/mj-logs/tree/main/guide/98b33f4f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/98b33f4f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/98b33f4f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/98b33f4f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/98b33f4f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/98b33f4f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/98b33f4f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md
