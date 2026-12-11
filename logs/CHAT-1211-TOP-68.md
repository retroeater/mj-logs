# CHAT-1211-TOP-68

- 着手日時: 2026-12-11
- 対象issue: #750
- ブランチ: work/1211-top-4
- 着手時HEAD: 022aa0654a

## 指示

【Claude作成】Claude Code 向け指示：トップの「記事」の面の続き（プレビューへの回答を入れ、お気に入り・道場部ゲスト・件数・記事の警告を直す。プレビューで止まる）
Chat-Ref: CHAT-1211-TOP-68
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-top-4 の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1211-top-4 を続けて使う（CHAT-1211-TOP-67 の「記事」の面の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1211-TOP-67 のプレビューを見た平野さんの回答を入れる。トップ（`scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`）のお気に入りの予定・道場部ゲスト・書籍・番組・記事の面を直し、「記事」シートの行の警告を足す。issue は #750。

### 決定（2026-12-11、平野さん）
- お気に入りの予定（お気に入りが0人のとき）: 見出し「お気に入りの予定」と ⓘ だけを出す。ⓘ を押すと「連盟プロのページの☆ で「お気に入り」登録すると放送対局等の予定が表示されます」を出す。**置き換え**: docs/decisions/top.md の 2026-11-04 前後の TOP-19 の決定のうち「0人の文言」と、今の `FAV_GUIDE` の文
- 道場部ゲストにも「もっと見る」を付ける
- 書籍・番組・記事の「もっと見る」は、押すごとに3件ずつ増やす
- 「もっと見る」の文言は今のまま（言い換えない）
- 「記事」シートの登録名「-」の行は、pro/ に出さない記事（連盟の告知など）の印。トップには出す。pro/ には出さず、名前が当たらない警告も出さない。平野さんは、pro/ に出す記事の行の「表示」を N から Y に直した
- 次の行は、生成で警告を出す: 公開日が今日より後の行（起きないはずの行なので）、同じ URL の行が2つ以上あるとき、URL が http:// の行
- http:// の行は、トップには出さない（警告を出す。案A）
- 記事の行の2段目（「公開日 · 名前」の形）は今のままでよい。ただし「著者」ではない（インタビューの聞き手・受け手、監修などがある）ので、コード・コメント・文書の「著者」という呼び方を直す

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断（仮置き。プレビューで平野さんが直せる値にする）:
  - お気に入りの ⓘ は、houou/ のランキングの表の見出しの ⓘ と同じ形にする（押すと見出しのすぐ下に1行が開き、もう一度押すと閉じる。`aria-expanded`・`aria-controls`。docs/notes/houou-top.md の規定打席の節）。部品があれば使い、新しく作らない
  - お気に入りが1人以上のときの「予定も誕生日も無い」の表示（`FAV_EMPTY` と名前のチップ）は変えない
  - 道場部ゲストの「もっと見る」: 今の「今日」と「次回」の表示は変えない。押すと、次回より後のゲストのいる日を3日分ずつ出す（焼いた行〈`dojo_rows()`〉の範囲で。今日も次回もいない日は面ごと隠す今の形のまま）。小見出しは今の「次回 · 1月5日（月）」と同じ形。次回より後に日が無ければボタンを出さない
  - 件数: 書籍・記事は `BOOKS_STEP`・`ARTICLES_STEP` を3に。番組は今「最初3件、押すと12件まで」（`NEW_EPISODES_FIRST, NEW_EPISODES_MAX`）なので、上限12件はそのままで、押すごとに3件ずつにする
  - 呼び方は「関係する選手」（コード上の名前は `related` などで足りる。画面の文字は変えない）
  - 警告の出し先は、今の pro/ の記事の行の警告と同じ所（要確認。TOP-67 のログでは、トップの `load_articles()` は「行の警告は pro/ の生成が出すので黙る」）。3つの警告は、TOP-67 で切り出した1行の検査（`article_item()`）か pro/ の記事の読み込みに足し、警告が1回だけ出るようにする。同じ URL の行は警告を出したうえで、表示は今の形（1件にまとめる）のまま
  - 公開日が今日より後の行は、トップに出さない。pro/ の表示は変えない（警告だけ増える）。http の行も pro/ の表示は変えない
  - 登録名「-」の行: pro/ の名前の当て方（`matched_names()` など）で「-」を名前として扱わず、警告の対象から外す（要確認。pro/ の出力〈ページ〉は変えない）
  - TOP-67 のレビューの提案2〜4（#750 に移したもの: `Data` の `defaults`、シートが読めないときの検査が `load()` を通っていない・「（新しいタブで開く）」の assert、`setupList()` のコメントと docs/notes/top-page.md の CSS の行）も、同じ作業ブランチなのでこの指示で直す
- 平野さんがシートを直したので、「表示」が Y の行は TOP-67 の25件から増えている見込み（件数は要確認。氏名と結びつくので名前の一覧は書かない）
- 未マージの work/ との重なり: チャット側が見た時点で、`scripts/generate_pro_pages.py`・`scripts/tests/test_pro_pages.py` を変えている未マージの work/1204-prp-nenpyo がある（年表の関数。記事の関数とは別の見込み、要確認）

## 手順
1. 前の指示のログ（docs/logs/CHAT-1211-TOP-67.md）の `## 報告` の状態の末尾に ` / 続き: CHAT-1211-TOP-68` を足す。上の「前提」の関数・形・警告の出し先を実物で確かめ、食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、`scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/generate_pro_pages.py`・`scripts/other_book.py`（記事の判定がある所）・`docs/notes/top-page.md`・`docs/notes/pro-pages.md` の同じ関数・行を変えている未マージの work/ が無いか確かめる
2. 上の決定と前提のとおりに直す。検査を `scripts/tests/` に足す（お気に入り0人の ⓘ と文・道場部ゲストの「もっと見る」・3件ずつ〈書籍・番組・記事〉・登録名「-」の行がトップに出て pro/ に出ず警告も出ない・3つの警告・未来の日付と http の行がトップに出ない・pro/ の表示が変わらない）。足した検査は、確かめる対象を外すと落ちることを確かめる。docs/notes/top-page.md・docs/notes/pro-pages.md の記事の節を直す（「著者」の呼び方を含む）
3. 確かめる: (a) `python3 -m unittest discover -s scripts/tests` がすべて通る (b) `top_page` を作業ブランチで再生成し、`index.html` の差分が上の直しと、その日の毎朝の再生成で入る分だけ。pro/ を再生成するなら、差分が無い（警告だけ）ことを確かめる (c) 390px・1280px、明暗で、お気に入り0人の面（ⓘ を開く前と後）・道場部ゲスト（押す前と後）・書籍・番組・記事（押す前・1回・2回）を撮り、ログに書く。ⓘ と「もっと見る」は指（touch）でも開閉できることを確かめる。iPhone の実機で平野さんに見てもらう操作を報告に書く (d) 差分（生成物を除く）を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: pro/ の出力が変わらないこと、警告が1回だけ出ること、登録名「-」の扱い、検査が対象を外すと落ちること）。要修正が出たら直さずに止まる。すべて満たしたら、プレビュー（Workers Builds の別名 URL）を最終報告に書いて判断待ちで止まる

## 止まる条件
- 「前提」の関数・形・警告の出し先が実物と食い違い、作り方を決め直す必要がある
- 未マージの work/ ブランチが〈上の手順1のファイル〉の同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- pro/ のページの見た目・中身を変える必要が出た（警告と、登録名「-」を名前として扱わないことのほかは変えない）
- CSP（`_headers`）を変える必要が出た
- 3 の (a)〜(d) のどれかを満たさない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（仮置きの値の一覧と、今の「表示」Y の行の件数〈うち登録名「-」の件数、警告の件数と種類〉を書く。名前は書かない）
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。マージは別の指示で行う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-TOP-68.md?v=<SHA> だけ。プレビューの URL は例外としてターミナルにだけ書く）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj afa93340）: https://github.com/retroeater/mj-logs/tree/main/guide/afa93340

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/afa93340/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md
