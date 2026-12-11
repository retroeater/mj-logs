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

## 経過

### 着手前の確認

- 0: 「指示」欄の空行を除いた最後の行は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 同じ Chat-Ref のコミットは0件。TOP は最初の指示ではないので `XXX` の重複は見ない
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有る
- 0章ゲート: 実装を含む指示。ガイド4文書に規則を足す指示ではない
- 作業ブランチ: work/1211-top-4 はリモートにある（022aa0654a。ローカルと同じ）。`git merge-base --is-ancestor origin/cloudflare HEAD` は偽だったので、ログ先行の push（f71165957e）の後に origin/cloudflare（afa933401d）を merge で取り込んだ（bff58c8011。衝突なし。取り込んだ後もテストは全件通り、index.html の記事の面も残った）
- #750: state は open。ほかの系列の着手中のコメントは無し（TOP-67 の着手中は判断待ちのコメントで解除済み）。着手中のコメントを書いた

### 手順1: 前提の確かめ・重なり

- TOP-67 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1211-TOP-68` を足した
- 前提は実物と一致（止まらない）:
  - お気に入り: 0人の案内は `assets/top.js` の `FAV_GUIDE`（と連盟プロへのリンク）、1人以上で予定が無いときは `FAV_EMPTY` と名前のチップ。生成は見出しと面の枠だけ（`favorites_panel()`）
  - houou/ の ⓘ: `generate_houou_pages.FLOOR_HEAD` の `<button class="mj-houou-floor-toggle" aria-expanded aria-controls>`（ⓘ は `.mj-houou-floor-info`、名前は `.mj-houou-floor-name`）と、`assets/league.js` の開閉（`aria-expanded` を反転し、`aria-controls` の行の `hidden` を切り替える）。CSS は `style.css` の `.mj-houou .mj-houou-floor-toggle`（`.mj-houou` の中に限る）
  - 道場部ゲスト: `dojo_rows()` は焼く日の初日から予定の最後までの行、`dojo_panel()` は日ごとに「今日 · 」「次回 · 」の小見出しを焼き、`assets/top.js` の `setupDays()`（`data-days="next"` で `nextDayKeys()`）が今日と次回を出す
  - 件数: `BOOKS_STEP`=10、`ARTICLES_STEP`=10、番組は `data-step` に `NEW_EPISODES_MAX`（12）を入れて1回で上限まで
  - 警告の出し先: 記事の行の警告は pro/ の生成の `generate_pro_pages.article_table()`（`article_item()` の使えない行・種別、当たらない登録名）。トップの `load_articles()` は `article_item()` に何もしない warn を渡して黙る（前提のとおり）。名前の当て方は `matched_names()`（書籍・CD と共用）で、「-」は当たらない名前として警告されていた
- 未マージの work/ との重なり（同じ関数・行を変えているものは無いので止まらない）:
  - work/1204-prp-nenpyo: `scripts/generate_pro_pages.py`（`BOOK_MAX` の後の定数と年表の関数）・`scripts/tests/test_pro_pages.py`・`style.css`。記事の関数（`article_item()`・`article_table()`・`matched_names()`）と `.mj-houou-floor-toggle` の規則には触れていない
  - work/1211-srv: `index.html` の `<head>` の theme-color（生成で変わる行とは別）
  - `assets/top.js`・`assets/top.css`・`scripts/generate_top_page.py`・`scripts/lib/other_book.py`・`docs/notes/top-page.md`・`docs/notes/pro-pages.md` を変えている未マージの work/ は無し。指示文の `scripts/other_book.py` は実物では `scripts/lib/other_book.py`（今回は変えていない）
  - 取り込みの前に未マージだった work/1210-fcs・work/1211-prp-3 は cloudflare に入っていた

### 手順2: 実装・検査・文書

- 実装（c125351055）:
  - pro/（`generate_pro_pages.py`）: `ARTICLE_NO_PRO = "-"` と `article_names()`（欄が「-」だけなら名前として当てず、当たらない値にも数えない。前後の空白は除く。「甲、-」の「-」は今までどおり当たらない名前）。`article_table()` に `today` を足し、公開日が今日より後の行・URL が http の行を行ごとに、同じ URL の行が2つ以上（「表示」が Y の使える行を数える）を URL ごとに1回警告する。面の中身は変えない。読み取りの1行に「登録名「-」の行」の数を足した（ae793fe16d）
  - トップ（`generate_top_page.py`）: `article_list()` は `article_names()` で当て、公開日が今日より後の行を出さない（http は前から出さない）。`TopArticle` の `authors` を `related`（関係する選手）に、2段目の関数を `day_and_names()` にした。`BOOKS_STEP`・`ARTICLES_STEP` を3、`NEW_EPISODES_STEP = 3` を足して番組の `data-step` に。道場部ゲストの面に `data-step="3"`（`DOJO_STEP`）と「もっと見る」。お気に入りの見出しを ⓘ のボタン（houou/ と同じクラス）にし、すぐ下に `FAVORITES_INFO` の1行（`hidden`）を焼く。`Data` の `defaults` を外した
  - `assets/top.js`: `laterDayKeys()`（今日より後の日を近い順に、重なりは1つ）を切り出し、`nextDayKeys(today, keys, count)` は今日と先頭 count 日。`setupDays()` は押すごとに `data-step` 日を足し、足す日が無くなればボタンを消す（読み上げは `shownStatus()`、ボタンが消えたら足した最初の行へフォーカス）。お気に入り: 0人なら `setupFavoritesInfo()`（見出しだけを出し、ⓘ で1行を開閉。面は出さない）、1人以上なら `plainFavoritesHeading()`（ⓘ と1行を外し、見出しの字だけ）。`FAV_GUIDE` と0人の連盟プロへのリンクを消した
  - CSS: `style.css` の `.mj-houou .mj-houou-floor-toggle` の規則に `.mj-pro-heading .mj-houou-floor-toggle` を足し（部品を共用）、`style.min.css` を作り直した。開く1行は `assets/top.css` の `.mj-top-fav-info`（houou/ の開く1行と同じ 13px・灰色）
- 検査: `test_pro_articles.py` に「-」の行・3つの警告（今日の行は警告しない、N の行は数えない）、`test_top_page.py` に「-」の行がトップに出る・未来の行が出ない・3件ずつ（書籍・番組・記事）・道場部ゲストの「もっと見る」と `laterDayKeys()`/`nextDayKeys()`（並び・重なり・年またぎ）・お気に入りの ⓘ と1行・`load()` を通る読めないときの検査・行の「（新しいタブで開く）」。`test_note_thumbs.py` の `article_table()` の呼び出しに今日を足した
- 変異の確かめ（scratchpad の mutate68.py。対象を1つずつ変えて `test_top_page.py`・`test_pro_articles.py` を回す）: 24件すべて落ちた（トップで「-」の行を落とす・未来の行を出す・http の行を出す・記事/書籍/番組の件数を戻す・道場部の「もっと見る」と data-step を外す・ⓘ と1行を外す・`load()` で guarded を外す・`load()` が記事を Data に入れない・新しいタブの読み上げを外す・関係する選手を出さない・pro で「-」を当てる・未来/http/同じ URL の警告を外す・N の行も同じ URL に数える・後の日を並べない・count を無視・step を足さない・0人で ⓘ を出さない・ⓘ で開かない）
- 文書（526d7275d2）: docs/notes/top-page.md（お気に入り0人・道場部ゲストの「もっと見る」・件数・記事の「-」/未来/http/警告の出し先・「関係する選手」・CSS の行・JS の行）、docs/notes/pro-pages.md（記事の「-」と警告、トップに出すこと）。docs/decisions/top.md に TOP-68 の節を足し、置き換えた4つの決定の行末に「→ 置き換え」を付けた（c38dc95998）

### 手順3: 確かめ

- (a) `python3 -m unittest discover -s scripts/tests`: 全件 OK（skipped 1 は取り込んだ pro/ の OGP の検査〈字体の無い環境では飛ばす〉で、取り込みの直後から同じ）
- (b) regenerate-page.yml を `target_page=top_page` で起動（run 48785243504、success）。生成物のコミット 25e38e6412 は `index.html` だけ（+25 −7）: お気に入りの見出しの ⓘ と1行、道場部ゲストの `data-step` と「もっと見る」、書籍・番組・記事の `data-step="3"`、記事の行の増加（シートの直しで25件 → 41件。並びの中で前の行の位置が動いた分の削除と追加）。誕生日・今日は何の日？などその日の毎朝の分の差は無し（同じ日の生成）。トップの生成のログに記事の警告は無い（1回だけの形）
  - 記事の面: 41行（https 41、重複0、見出し画像41、有料20）。2段目に関係する選手のある行29、公開日だけの行12
  - pro/: `target_page=pro_pages` の dry_run（run 48785982729、success）で「再生成で変わったファイル 0 件」。pro/ のページは変わらない。読み取りの1行は「41行（「表示」が Y でない行 0、登録名「-」の行 12）、記事のある在籍者 27名」で、記事の行の警告（使えない行・種別・当たらない登録名・今日より後・http・同じ URL）は0件
  - 先に回した dry_run（run 48785259220）は、比べの段に `compare_ref=cloudflare` を渡したが、ジョブの中で `cloudflare` という参照を解決できずに失敗した（`fatal: invalid reference: cloudflare`）。その前の段の「再生成で変わったファイル 0 件」は出ている。比べは差0件なので要らず、二回目は compare_ref なしで回した
- (c) 作業ツリーを http.server で配り、Playwright（390px・1280px × 明暗、`hasTouch`、操作は `tap()`）で撮った。`assets.st-note.com` はこのセッションから届かないので、見出し画像はサイトの OGP 画像で代えた（TOP-67 と同じ）。4つの組み合わせで結果は同じ:
  - お気に入り0人: 見出し「ⓘ お気に入りの予定」だけが出て、面（nav）は出ない。ⓘ を指で押すと見出しのすぐ下に1行が開き（`aria-expanded="true"`）、もう一度押すと閉じる。押せる所は ⓘ と見出しの字の全体（幅 154px・高さ 44px）
  - お気に入り1人以上（localStorage に1人入れて別に確かめた）: 見出しは字だけ（ⓘ のボタンと1行は消える）、予定が無ければ今までどおり `FAV_EMPTY` と名前のチップ
  - 道場部ゲスト: 押す前は今日（12月11日）と次回（12月14日）の2行。1回押すと次回より後の3日（12月15〜17日）が「次回 · 12月15日（火）」の形の小見出しつきで足され5行。押し続けると焼いた最後の日（12月29日）まで13行になり、ボタンが消える
  - 書籍・番組・記事: 押す前3件 → 1回で6件 → 2回で9件（書籍は全144冊、番組は上限12件、記事は41件）。行の形・ボタンは TOP-67 と同じ
  - ページのエラー（pageerror）は0件
- プレビュー（Workers Builds の別名 URL。URL はターミナルの最終報告にだけ書く）: プレビューの `index.html`・`assets/top.js`・`assets/top.css`・`style.min.css` が作業ブランチのものと一致することを、レビューの後に curl（UA に mj-internal）で確かめた
- (d) 新しい文脈のサブエージェントのレビュー（`bff58c8011..ae793fe16d`、index.html・style.min.css・docs/logs を除く。観点: pro/ の出力が変わらないこと、警告が1回だけ出ること、登録名「-」の扱い、検査が対象を外すと落ちること、top.js の動き、コード規約）: 要修正0件、提案あり
  - pro/: 修正前と後の `article_table()` を、乱数で作った行（「-」・前後の空白・全角空白・「甲、-」・全角の「－」、https/http/同じ URL、今日/今日より後）で3000回比べ、返り値がすべて一致した。消えた警告は「-」のものだけ
  - 警告: pro/ は行ごと（今日より後・http）と URL ごと（同じ URL）に1回、トップは行の警告を出さない
  - 「-」: 欄全体の前後の空白（全角を含む）を除いて「-」のときだけ印。「甲、-」と全角の「－」は印にならず、当たらない名前として警告される
  - top.js: 生成した道場部ゲストの面を時刻を固定した Chrome で動かし、年またぎ（12-28 → 01-02〜01-10）・生成が1日古い日・後の日が1日だけの日で、足し方・ボタンの消え方・フォーカス・読み上げが正しいことを確かめた
  - 提案の扱い（直していない。レビューの後に変えるとレビューを受けていない差分になるため。docs/notes/self-review.md）:

| 提案 | 扱い |
|---|---|
| 道場部ゲストの足した日の小見出しがすべて「次回 · 」になり、3日目以降は不自然に読める | 仮置きの値なので `## 報告` の「判断が必要なこと」に書いた |
| top.js の DOM の動き（ⓘ を出す・外す、道場部ゲストのフォーカス・読み上げ）を固定する検査が無い（文字列の assert だけ。node に DOM が無く、jsdom は新しい依存） | `## 報告` の「判断が必要なこと」に書いた（この作業では画面の撮影と Chrome での動かしで確かめた） |
| ⓘ にキーボードでフォーカスすると、枠の下端が開いた1行の上端に数 px かかる（マウス・指では枠が出ない） | 見た目の判断なので `## 報告` の「判断が必要なこと」に書いた |
| 同じ URL の警告の検査が3行の場合だけ・トップが行の警告を出さないことの検査が無い・`nextDayKeys()` の既定値・`before` と `shownCount`・`!next`・同じ URL の警告の文言・道場部ゲストの読み上げの書き方・`.mj-top-fav-info` を消しても通る | #750 に移した |

## 報告

- 状態: 判断待ち（プレビューを見て仮置きの値を決めてもらう。マージは別の指示で行う） / 続き: CHAT-1211-TOP-69
- ブランチ: work/1211-top-4
- ログ: docs/logs/CHAT-1211-TOP-68.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-top-4
- 確認用URL: Workers Builds の別名 URL（非公開なのでターミナルの最終報告にだけ書いた）。トップのお気に入りの予定・道場部ゲスト・書籍・番組・記事の面
- マージ: していない（指示の「マージ: 判断待ちで止まる」のとおり）
- issue: #750（状況: 対応中のまま。判断待ちのコメントと、レビューの提案を書いた）
- 判断が必要なこと:
  - 仮置きの値（チャット側の判断。プレビューを見て直す）:

| 項目 | 仮置きの値 | 場所 |
|---|---|---|
| お気に入り0人の ⓘ | houou/ のランキングの見出しの ⓘ と同じ部品と動き（ⓘ と見出しの字の全体が押せる。押すと見出しのすぐ下に1行が開き、もう一度で閉じる）。読み上げの名前は「お気に入りの予定（使い方）」 | `favorites_panel()`・`setupFavoritesInfo()` |
| お気に入り1人以上 | ⓘ を外して見出しの字だけ。予定が無いときの文と名前のチップは今のまま | `plainFavoritesHeading()` |
| 道場部ゲストの「もっと見る」 | 押すごとに次回より後のゲストのいる日を3日ずつ。焼いた日（予定の最後まで）が尽きたらボタンを消す | `DOJO_STEP` |
| 足した日の小見出し | 次回と同じ「次回 · 12月15日（火）」の形（3日目以降も「次回」と読める。日付だけにする案もある） | `dojo_panel()`・`dayLabelShown()` |
| 番組の件数 | 最初3件、押すごとに3件、上限12件 | `NEW_EPISODES_STEP` |
| 記事の2段目の呼び方 | 画面は「公開日 · 名前」のまま。コード・文書は「関係する選手」（`related`） | `TopArticle` |

  - 今の「記事」シート（2026-12-11 の生成）: 「表示」が Y の行は41行（「表示」が Y でない行は0）。うち登録名「-」の行は12行。トップの記事の面は41件（2段目に関係する選手のある行29・公開日だけの行12）。記事の行の警告は0件（使えない行・種別・当たらない登録名・今日より後・http・同じ URL のどれも無し）
  - レビューの提案のうち判断の要るもの: (1) 道場部ゲストの足した日の小見出しが「次回 · 」で読めてよいか（上の表）。(2) top.js の DOM の動き（ⓘ・道場部ゲストのフォーカスと読み上げ）を検査で固定するには DOM の環境が要り、jsdom は新しい依存になる。今のまま画面の撮影で確かめる形でよいか。(3) ⓘ にキーボードでフォーカスしたときの枠が、開いた1行の上端に数 px かかる（マウス・指では出ない）。直すか
  - iPhone の実機で見てもらう操作（プレビューで）:
    1. お気に入りが0人の状態（Safari の別のタブや、お気に入りを入れたことの無い端末）でトップを開き、「ⓘ お気に入りの予定」の見出しだけが出ること。ⓘ か見出しの字を指で押すと下に1行が開き、もう一度押すと閉じること
    2. 連盟プロの選手のページで ☆ を押してからトップに戻り、見出しが字だけ（ⓘ なし）になり、予定か「予定はまだありません」と名前が出ること
    3. 道場部ゲストの「もっと見る」を押すと、次回より後の日が3日分ずつ小見出しつきで足され、最後の日まで出るとボタンが消えること
    4. 書籍・番組・記事の「もっと見る」を押すごとに3件ずつ増えること（番組は12件まで）。記事の面に「-」の行（2段目が日付だけの行）が出ていること
- 未確認の項目:
  - 見出し画像の実物の見え方: `assets.st-note.com` にこのセッションから届かないので、撮影では画像をサイトの OGP 画像で代えた（TOP-67 と同じ）
  - iPhone の実機での見え方と指での操作（撮影は Chromium の `hasTouch` と `tap()`）
  - 本番には入れていない（マージしていない）
- エラー:
  - pro/ の dry_run の1回目（run 48785259220）で、比べの段に `compare_ref=cloudflare` を渡したところ、ジョブの中で参照を解決できず段が失敗した（`fatal: invalid reference: cloudflare`）。再生成の差（0件）はその前の段に出ていたので、2回目は compare_ref なしで回した

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 28c43702）: https://github.com/retroeater/mj-logs/tree/main/guide/28c43702

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/28c43702/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md
