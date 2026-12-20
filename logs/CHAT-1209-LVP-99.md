# CHAT-1209-LVP-99

- 着手日時: 2026-12-09
- 対象issue: #728（#727）
- ブランチ: work/1209-lvp
- 着手時HEAD: f65fc55f45

## 指示

【Claude作成】Claude Code 向け指示：カレンダーのページ `/calendar/` を公開する（#728。メニューと `/resource_calendar.html` の転送を切り替え、noindex を外し、サイトマップと `llms.txt` に載せる。条件がすべて通ればマージ） Chat-Ref: CHAT-1209-LVP-99 マージ: 承認済み（チャットで。下の「止まる条件」に1つも当たらず、「マージの条件」をすべて満たしたときだけ。2026-12-08 に平野さんがこの条件でのマージを単独の問いで認めた。変わる範囲: `navbar.js` のメニューの「カレンダー」の行・`_redirects` の `/resource_calendar.html` の行・`scripts/generate_calendar_page.py` と `calendar/index.html`・`scripts/tests/`・`sitemap-pages.xml`・`llms.txt`・`docs/notes/`・`docs/handover.md`・`docs/decisions`・`docs/logs`） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-lvp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
`/calendar/`（#727 で作り、未公開のまま本番にある）を公開する。メニューの「カレンダー」と旧 URL `/resource_calendar.html` が新しいページに着くようにし、検索と AI クローラーに載せる。#728 の本文「段2 公開する」の「変更」と「公開後の確かめ」のうち、Code ができる所まで。
決定（2026-12-08、平野さん）

* 公開は、mj_書籍に予定が入ったのを確かめてから行う（今日すぐ・新トップの公開の後、の案は採らない）
* 公開の指示は、機械的な確かめ（テストと check-assets の成功、本番でメニューのリンク・転送・noindex・サイトマップが期待どおり）がすべて通ればマージしてよい（プレビューで止めない）
* メニューの位置と旧 URL の扱いは #728 の本文「このページで決めてあること」のとおり（「リソース」の「カレンダー」をそのまま `/calendar/` に替え、`target="_blank"` を外す。`/resource_calendar.html` は `/calendar/` への 301 に替える。2026-12-08 の grill の決定）

前提（チャット側。平野さんの決定ではない）

* 公開の条件が揃ったこと（チャット側が 2026-12-09 に確かめた）:
   * 2026-12-09 04:00 JST の run-daily（run 48136908545）は success。ジョブ「books / sync」は success（REST で読んだ）
   * mj_書籍に予定が108件入っている（Google カレンダーのコネクタで ID を指定して読んだ。1985-12-01〜2027-01-22。BKS の見込みの108件と同じ）
   * 本番 `https://ryoei.pro/calendar/` は7行・robots は noindex、本番の `navbar.js` のメニューは `/resource_calendar.html` のまま（2026-12-09 08:40 JST ごろ、PC の Chrome）
   * 実機の確かめ（PC の Google カレンダーへの追加、iPhone のカレンダーのアプリ）は 2026-12-08 に平野さんが「OK」と答えた（プレビューで。#727 に記録済み）
* 今の形（チャット側が cloudflare d4fc7f4345 で読んだ）:
   * `navbar.js` 47行目: `<a class="dropdown-item" href="/resource_calendar.html" target="_blank">カレンダー<span class="visually-hidden">（新しいタブで開く）</span></a>`
   * `_redirects` 1244行目: `/resource_calendar.html` を Google カレンダーの埋め込みへ 301。1200〜1201行目に `/calendar` の2行
   * `scripts/generate_calendar_page.py` 28行目 `NOINDEX_TAG`（コメント「公開の issue で外す」）、133行目で使用。`scripts/tests/test_calendar_page.py` 37行目が noindex があることを見ている
   * `sitemap-pages.xml`: 270行目に `/log/`、275行目に `/resource_dictionary.html`。先頭のコメント（11行目付近）に「tanilog.html / resource_calendar.html / resource_books.html は `_redirects` で転送しており実体がない」
   * `llms.txt`: 64行目に「ログ」、65行目に「辞書」。`/calendar/` の行は無い
   * docs/notes/redirects.md 79〜83行目（「別名」の `/resource_calendar.html` の行）、docs/notes/yotei-sheet.md 84行目（サイトからの導線の記述）、docs/notes/static-generation.md 281行目（calendar/ の行）と432行目（navbar.js の href の数の記述）
* `llms.txt` に足す行の案（チャット側の案。ページの一番下の説明の文〈2026-12-08 に平野さんが文面を決めた〉を元にした）: 「- [カレンダー](https://ryoei.pro/calendar/): 日本プロ麻雀連盟・Mリーグ・麻雀最強戦の予定（連盟の予定表・放送対局・道場部ゲスト・誕生日・書籍、Mリーグと最強戦の試合日程）を、スマホ・PC等のカレンダーに追加できるページ。追加した予定は自動で更新される。」置く場所は「ログ」「辞書」の並び
* サイトマップは `sitemap-pages.xml` に `/calendar/` を1件足す（専用のサイトマップは作らない。1ページのため）。lastmod は docs/notes/sitemap-lastmod.md の手順で導出する
* 未マージのブランチ（チャット側が 2026-12-09 に REST の compare の patch で読んだ）:
   * work/1205-top（新トップの公開、判断待ち）: `navbar.js` の top/ の分岐（今の98行目付近）、`_redirects` の `/top` の3行（1223行目付近）、docs/notes/redirects.md の70行目付近に2行の追加、docs/notes/static-generation.md の252行目付近と275〜286行目の中の pro/・top/ の行、`llms.txt` の1〜9行目。この指示が変える行（`navbar.js` 47行目・`_redirects` 1244行目・redirects.md 83行目・`llms.txt` 64〜65行目の並び）とは別の行。static-generation.md の calendar/ の行（281行目）は、work/1205-top が変える pro/ の行と top/ の行の間にあり、隣り合う
   * work/1208-prp-note: `sitemap-pages.xml` の268行目付近の lastmod を変えている（`/log/` の手前）。足す場所は `/resource_dictionary.html` の後ろにして離す
* マージの後の自動処理の見込み（要確認）: `navbar.js`・`_redirects`・`sitemap-pages.xml`・`llms.txt` と calendar の生成スクリプトの変更なので、push 検知の再生成は calendar のページだけか、動かない見込み。Code が `regenerate.py --changed` で動くページを確かめてログに書く

手順

1. 着手前の確かめ: #728 が open で他セッションの着手中コメントが無いこと、上の「前提」の今の形（行番号はずれていてよい。文字列で確かめる）と未マージのブランチの重なりを実物で確かめ、食い違えば止まる。#728 に、公開の条件が揃ったこと（上の「前提」の最初の項目。チャット側が確かめた、と書く）と着手をコメントする。
2. 変更（1つの作業ブランチで）:
   * `NOINDEX_TAG` を外して再生成する。「公開していない・未公開」と書いたコメント・docstring・生成物の説明も直す。noindex があることを見ている検査は、無いことを見る検査に直す
   * `navbar.js` のメニューの「カレンダー」を `href="/calendar/"` にし、`target="_blank"` と「（新しいタブで開く）」の読み上げ用の文字を外す（ほかのサイト内のページの行と同じ形にする）。`/calendar/` の分岐（`newNavCurrent`）で、メニューの「カレンダー」の行に今いるページの印が付くかを確かめ、log/・辞書と同じ形にそろえる
   * `_redirects` の `/resource_calendar.html` の行を `/calendar/` への 301 に替える（外部の URL への転送をやめる）。`/calendar` の2行は変えない
   * `sitemap-pages.xml` に `/calendar/` を足し（`/resource_dictionary.html` の後ろ）、先頭のコメントは実物と合うように直す（`/resource_calendar.html` は今後も実体が無い転送）。`llms.txt` に行を足す。push の前に `xml.etree.ElementTree` で `sitemap-pages.xml` を parse する
   * title・description・h1・og:title・og:description・og:image が出ているかを確かめ、結果をログに書く（canonical は既定で出さない、#113。欠けているものがあれば、ほかの新しいページと同じ形で足す）
   * 文書: docs/notes/redirects.md の `/resource_calendar.html` の行（転送先・種類・理由。79行目付近の注記も実物に合わせる）、docs/notes/yotei-sheet.md のサイトからの導線の記述（月表示は `/calendar/` の「すべての予定をカレンダー形式で見る」から開く。予定表のカレンダーの `src`・`color` を持つ場所が `_redirects` から `scripts/generate_calendar_page.py` に移ったこと）、docs/notes/static-generation.md の calendar/ の行（「noindex・メニュー未掲載、公開は #728」を外す。この行だけを変え、前後の行は触らない）と navbar.js の href の数の記述、docs/handover.md に「未公開」の記述があれば直す。`_redirects` の `/resource_calendar.html` の埋め込みに `src` を足す手順を書いた文書（books-calendar.md・dojo-guest-calendar.md・birthday-calendar.md など）があれば、足す先を今の形に直す
   * この指示の決定を docs/decisions に足す（マージより前のコミットに入れる）
3. マージの前の確かめ（結果をログに表で書く。次が「マージの条件」）:
   * `python3 -m unittest discover -s scripts/tests` が成功し、作業ブランチの check-assets と Workers Builds の check-run が success
   * プレビュー（作業ブランチの別名 URL。URL はログに書かない）で: `/calendar/` が 200 で robots の noindex が無い（応答ヘッダの `x-robots-tag` は workers.dev では付くので、HTML の meta で見る）、`/resource_calendar.html` が `/calendar/` へ 301、`navbar.js` のメニューの「カレンダー」が `/calendar/` で `target` が無い、`sitemap-pages.xml` と `llms.txt` に `https://ryoei.pro/calendar/` がある
   * headless Chrome で 360px と PC 幅: メニュー（≡）の「カレンダー」を押すと同じタブで `/calendar/` が開く。`/calendar/` の7行・月表示のリンク・シートの開閉が前と同じに動く。ほかのページ（例: `/log/`・`/live/`・旧い形のナビのページ1つ）でもメニューの「カレンダー」が `/calendar/` を指す
   * 新しい文脈のサブエージェントに差分をレビューさせる（1回。docs/notes/self-review.md）。要修正が出たら直さずに止まる
   * `origin/cloudflare` を取り込んだ後に、上の1つ目と2つ目をやり直して同じ結果になる。`git diff --stat origin/cloudflare...HEAD` が冒頭の「マージ:」の行の範囲に収まる
4. 条件がすべて通ったら、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりマージする。マージの後（#728 の「公開後の確かめ」）:
   * 本番で: `https://ryoei.pro/calendar/` が 200 で robots の noindex が無い（meta と応答ヘッダの `x-robots-tag`）、本番の `navbar.js`・`sitemap-pages.xml`・`llms.txt` に URL がある、`https://ryoei.pro/resource_calendar.html` が `/calendar/` へ 301 する。要求には UA に `mj-internal` を含める。15分待っても本番が古いままなら、判断待ちにせず「未確認の項目」に回して完了にする
   * #728 の本文の「変更」「公開後の確かめ」のうち済んだ項目にチェックを入れ、公開した日・マージの SHA・本番の確かめの結果・残り（平野さんの実機での確かめ、X と LINE のカード表示、Search Console でのサイトマップの再送信と URL 検査、1週間後の登録の結果の確かめ〈チャット側がカレンダーに予定を作る〉、文書のずれ2点〈#727 に書いたもの〉）をコメントする。#727 にも公開した日とマージの SHA をコメントする
   * 本番の確かめがすべて通ったら、#728 の「状況:」のラベルを外して閉じる（残りは人の作業と、結果を待つ確かめで、issue にしない決まり。docs/new-page-checklist.md「段2」）。1つでも通らなければ閉じずに報告する

止まる条件（当たればマージしない）

* 前提が食い違う（`navbar.js` のメニューの行・`_redirects` の行・`NOINDEX_TAG` が上の形でない、#728 が閉じている、など）
* 「マージの条件」を1つでも満たさない（この指示の変更の誤りは、レビューの前なら直してやり直してよい。レビューで要修正が出たら直さずに止まる）
* 決定に無い形を選ぶ必要が出た（メニューの位置・名前を変える、`/resource_calendar.html` を残す、ページの中身を変える、など。仮置きの形を本番に入れない）
* `_headers` の CSP・`sitemap.xml`（索引）・`assets/calendar.*`・`assets/pro.js`・`.github/workflows/` を変える必要が出た（変えずに止まる）
* 未マージの work/ ブランチが、この指示が変える行と同じ行を変えている、または取り込みで両立しない衝突が出た（同じファイルの別の行・隣り合う行の変更では止まらず、ログに書く）
* check-run の失敗: この指示の変更による失敗なら止まる。無関係な失敗（ほかのページ・外の通信・ほかのセッションの変更）は、原因を報告に書いたうえで残りの手順を進めてよい
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの条件の表、マージの SHA、本番の確かめ、再生成で動いたページ、#728 を閉じたか、平野さんに残る作業を含める）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-LVP-99.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 指示文の貼り直し
- 着手の後（変更を push した後）に、同じ Chat-Ref の指示文がもう一度貼られた。違いは「決定」の4つ目の項目が足されたことだけ（ほかの文と最後の行は同じ）。「指示」欄は最初に貼られた版のまま残し、足された行をここに写す:
  > * 公開の告知（X への投稿・告知動画）は、公開の時点では行わない。本番に入れてしばらく使ってから、改めて検討する（2026-12-09 の決定。この指示では告知の準備・素材づくりをしない）
- それまでの作業は告知に触れていないので、やり直しは無い。決定を `docs/decisions/page-release.md` に足し、#728 の残りから告知を外す

### 手順1: 着手前の確かめ
- 0: 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・作業ブランチの片付け・取り込みの衝突）はそろう
- 同じ Chat-Ref のコミット: なし。`work/1209-lvp` はローカルにもリモートにも無かったので `git checkout -b work/1209-lvp origin/cloudflare` で作った（f65fc55f45）
- #728: open（「状況: 待ち」）、コメントなし（他セッションの着手中なし）。公開の条件が揃ったこと（チャット側が確かめた、と書いた）と着手をコメントした
- 前提の今の形（文字列で確かめた）: どれも一致
  - `navbar.js` 47行目のメニューの「カレンダー」の行（`/resource_calendar.html`・`target="_blank"`・「（新しいタブで開く）」）
  - `_redirects` 1244行目の `/resource_calendar.html`（Google カレンダーの埋め込みへ 301）、1200〜1201行目の `/calendar` の2行
  - `scripts/generate_calendar_page.py` 28行目の `NOINDEX_TAG`（コメント「公開の issue で外す」）と133行目の使用、`scripts/tests/test_calendar_page.py` 37行目の noindex の検査
  - `sitemap-pages.xml` 270行目 `/log/`・275行目 `/resource_dictionary.html`・11行目の除外のコメント。`llms.txt` 64行目「ログ」・65行目「辞書」
  - docs/notes/redirects.md 79・83行目、yotei-sheet.md 84行目、static-generation.md 281行目・432行目
- 未マージのブランチの重なり: この指示が変えるファイルに触れる未マージの work/ は work/1205-top だけ（`_redirects`・`docs/handover.md`・`docs/notes/redirects.md`・`docs/notes/static-generation.md`・`llms.txt`・`navbar.js`）。どれも別の行（`_redirects` は `/top` の行、redirects.md は73行目付近の2行の追加、`llms.txt` は3・12行目、`navbar.js` は top/ の分岐、static-generation.md は 255・259・278・283行目〈calendar/ の行 281 と432行目とは別。278・283 は calendar/ の行に近い〉、handover.md は「未公開」の記述の無い行）。work/1208-prp-note は今は未マージの一覧に無い

### 手順2: 変更
- `scripts/generate_calendar_page.py`: `NOINDEX_TAG` を消し、`render()` の head の追加から外した。docstring の「未公開、公開は #728」を「公開は #728」に、月表示のコメントの「公開の issue で … 301 に替わっても残るよう」を「301 に替えた(#728)ので」に直した。再生成で `calendar/index.html` から robots の meta の1行だけが消えた
- 検査: `scripts/tests/test_calendar_page.py` の noindex の検査を「`name="robots"` が無い」に直した。直した検査を修正前のコードで回して落ちることを確かめた（`git archive` で一時ディレクトリに展開。作業ツリーは変えていない）
- `navbar.js`: メニューの「カレンダー」を `<a class="dropdown-item" href="/calendar/">カレンダー</a>`（ログ・辞書の行と同じ形）にした。`/calendar/` の分岐（`newNavCurrent = 'リソース'`、コメント「(#727、公開は #728)」）は log/ の分岐のコメント「(#639、公開は #640)」と同じ形なので変えていない。≡ のメニューの行の印は `assets/nav.js` が行の href と今のパスの一致で付ける（下の確かめで「カレンダー」に印が付いた）
- `_redirects`: `/resource_calendar.html  /calendar/  301`（`/calendar` の2行は変えていない）
- `sitemap-pages.xml`: `/resource_dictionary.html` の後ろに `/calendar/` を足した。lastmod は `scripts/update_sitemap_lastmod.py --from-git` が導出（2026-12-09。コミットの日）。先頭のコメントの「tanilog.html / resource_calendar.html / resource_books.html は `_redirects` で転送しており実体がない」は公開の後も実物どおりなので変えていない。`xml.etree.ElementTree` で parse できた
- `llms.txt`: 「リソース」の節の先頭（「ログ」の前。メニューの並び〈カレンダー・ログ・辞書・牌効率〉と同じ）に、指示文の案の行をそのまま足した
- head の確かめ（`calendar/index.html`）: title「カレンダー | ryoei.pro」・meta description・h1「カレンダー」・og:title・og:description・og:image（`img/ogp/site/index-white.png`、1200×630）がある。canonical は無い（#113 の既定どおり）。欠けは無いので足していない
- 文書:
  - docs/notes/redirects.md: `/resource_calendar.html` の行を「転送先 `/calendar/`・`_redirects` 301（2026-12-09 に Google カレンダーの埋め込みから替えた）・GitHub Pages からの移行・#728」に。79行目の注記に「navbar の href を `/calendar/` に替えたので、サイトのリンクはもう使っていない。棚卸しの対象へ移すかは決めていない」を足した（行は「別名」の節に残した。節を移すかは決定に無いため）
  - docs/notes/yotei-sheet.md: サイトからの導線を `/calendar/` に。放送対局の行で購読でき、重ねた月表示は「すべての予定をカレンダー形式で見る」から開く。`src`・`color` は `scripts/generate_calendar_page.py` の `MONTH_CALENDARS` に移した、と書いた
  - docs/notes/static-generation.md: calendar/ の行の「noindex・メニュー未掲載、公開は #728」を「（#727、公開は #728）」に（この行だけ）。432行目の「実ページ17本＋`_redirects` で転送する `resource_calendar` の1本」を「すべて実ページ」に（`navbar.js` の `href="/…"` は18本のまま）
  - docs/handover.md: カレンダーの「未公開」の記述は無かった。books-calendar.md・dojo-guest-calendar.md・birthday-calendar.md に `_redirects` の埋め込みへ `src` を足す手順は無かった（`grep` で確かめた）
- 決定を `docs/decisions/page-release.md` に足した
- コミット: da5c157f94（成果物）・80ec6c23b3（docs/notes）・cba710d228（決定）・d26fd1a7a5（告知の決定とログ）
- マージの push で再生成が選ぶページ（`regenerate.py` の `pages_for_changes()` に差分のファイルを渡した）: `calendar_page` だけ（`navbar.js` は regenerate-page.yml の `*.js` の paths で起動するが、どのページにも一致しない）。`calendar/index.html` は再生成済みなので差分は出ない見込み

### 手順3: マージの前の確かめ（1回目、cloudflare f65fc55f45 の上）
- `python3 -m unittest discover -s scripts/tests`: 2858件 OK。`node --test scripts/tests/js/*.test.js`: 70件 pass
- cba710d228 の check-run: 「check」（check-assets）success・「Workers Builds: mj」success
- プレビュー（URL は最終報告にだけ書く。UA に mj-internal）の HTTP:

  | 確かめ | 結果 |
  |---|---|
  | `/calendar/` | 200。HTML に robots の meta は無い（応答ヘッダの `x-robots-tag: noindex` は workers.dev が付けるもの） |
  | `/resource_calendar.html` | 301 で `/calendar/` へ |
  | `navbar.js` のメニューの「カレンダー」 | `<a class="dropdown-item" href="/calendar/">カレンダー`（`target` なし） |
  | `sitemap-pages.xml` | `<loc>https://ryoei.pro/calendar/</loc>` が1件 |
  | `llms.txt` | `https://ryoei.pro/calendar/` が1件 |

- headless Chrome（プレビュー）:

  | 確かめ | 360 | PC（1280） |
  |---|---|---|
  | `/log/` で ≡ を開き「カレンダー」の行（href `/calendar/`・target なし）を押す | 同じタブで `/calendar/` が開く（タブは1つのまま） | 同じ |
  | `/calendar/` の robots の meta | 無い | 無い |
  | 7行・月表示のリンク | 7行・あり | 同じ |
  | 横のはみ出し | 0 | 0 |
  | `/calendar/` で ≡ を開いたときの印（aria-current） | 「カレンダー」 | 同じ |
  | 7行のシート（開く・Esc で閉じる・フォーカスが行に戻る） | 7行とも通る | 同じ |
  | ページのエラー | 0 | 0 |

- ほかのページのメニューの「カレンダー」（PC 幅）: `/log/`・`/live/`・`/pro/`・`/title/`・`/wayhome/`・`/exam/`・`/rh_results.html`・`/resource_dictionary.html`（新しい形の ≡）はどれも `/calendar/`・target なし。旧い形のナビ（Bootstrap の dropdown）の `/books/` も `/calendar/`・target なし。トップ `/` は dropdown の「カレンダー」を持たない

### レビュー（新しい文脈のサブエージェント、1回）
- 対象: `git diff e540c76468 80ec6c23b3`（成果物と docs/notes の2コミット）。観点: 生成物とほかのページ、navbar の行の形と ≡ の印、`_redirects` の書式・重複・順、サイトマップの parse・lastmod の導出、文書と実物、テスト、規約と「未公開」の残り
- 結果: important（要修正）なし。nit 3件（直していない。レビューの後に変えないため）
  1. docs/notes/redirects.md の「別名」の節の前置き（「サイトのリンクが今も使っている転送」）が、節の唯一の行 `/resource_calendar.html` と合わなくなった（79行目の注記で補ってある）。節を移すかは報告の「判断が必要なこと」に回した
  2. static-generation.md 432行目と redirects.md の表の「2026-12-09 に…替えた」は経緯の追記で、なくても足りる
  3. `sitemap-pages.xml` の冒頭のコメントの対象の列挙に log/・calendar/ が無い（log/ の公開のときからのずれ）
- レビュー側でも確かめた: 生成物は `render()` と一致し、旧版との差は robots の1行だけ／`_redirects` の転送元に重複なし／サイトマップは54件で重複なし、`--from-git` を走らせて差なし／月表示のリンクは旧 `_redirects` の埋め込みの src・color をそのまま引き継ぎ、書籍を8件目に足した形／unittest 2858件 OK・node 70件 pass／`_headers`・`sitemap.xml`・`assets/`・`.github/` の差は0

### 取り込みの後のやり直しとマージの条件
- 再 fetch で `origin/cloudflare` は作業ブランチの祖先のまま（f65fc55f45 から進んでいない）。取り込むものが無いので、上の1回目の確かめが取り込みの後の確かめを兼ねる。最後の push の後にもう一度、unittest（OK）とプレビューの HTTP の5項目（同じ結果）を回した

| 条件 | 結果 |
|---|---|
| unittest | 2858件 OK（2回） |
| check-assets・Workers Builds の check-run | cba710d228（`docs/` の外と `docs/notes/` を含む最後の push）で両方 success。その後の push は docs/logs・docs/decisions だけ |
| プレビューの HTTP（`/calendar/` 200・meta の noindex なし／`/resource_calendar.html` → `/calendar/` 301／navbar の「カレンダー」が `/calendar/`・target なし／サイトマップと `llms.txt` に URL） | すべて通る（2回） |
| headless Chrome 360・PC（≡ から同じタブで `/calendar/`・7行・月表示・シート・ほかのページのリンク） | すべて通る |
| レビュー | 要修正なし |
| `git diff --stat origin/cloudflare...HEAD` が「マージ:」の行の範囲 | 収まる（12ファイル: `_redirects`・`calendar/index.html`・`docs/decisions/page-release.md`・`docs/logs/CHAT-1209-LVP-99.md`・`docs/notes/` の3本・`llms.txt`・`navbar.js`・`scripts/generate_calendar_page.py`・`scripts/tests/test_calendar_page.py`・`sitemap-pages.xml`） |

### マージ
- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真
- `git push origin work/1209-lvp:cloudflare`: `f65fc55f45..664e2d8baf`
- 664e2d8baf の check-run「Workers Builds: mj」: success
- 自動再生成（regenerate-page.yml、run 48196097480）: success。対象は `calendar_page` だけで「calendar/index.html は変わりません」「変更なし」（再生成のコミットは無い）

### 本番の確かめ（2026-12-09 00:27 UTC、マージから約1分で反映。UA に mj-internal）

| 確かめ | 結果 |
|---|---|
| `https://ryoei.pro/calendar/` | 200 |
| robots の noindex | HTML の meta なし・応答ヘッダの `x-robots-tag` なし |
| 本番の `navbar.js` のメニューの「カレンダー」 | `<a class="dropdown-item" href="/calendar/">カレンダー`（`target` なし） |
| 本番の `sitemap-pages.xml` | `<loc>https://ryoei.pro/calendar/</loc>` が1件 |
| 本番の `llms.txt` | `https://ryoei.pro/calendar/` が1件 |
| `https://ryoei.pro/resource_calendar.html` | 301 で `https://ryoei.pro/calendar/` へ |

### issue
- #728: 本文の「段2 公開する」のうち済んだ項目にチェックを入れた（公開の条件をコメントに書く・noindex・navbar・サイトマップ・`llms.txt`・head の確かめ〈共有ボタンは無い。log/・辞書と同じ〉・旧 URL の 301 と redirects.md・static-generation.md など・マージ〈決定により確かめが通ればマージ〉・Workers Builds・本番の HTML・作る issue へのコメント）。X の告知の項目には「公開の時点では告知しない（2026-12-09 の決定）」を添えた。公開した日・マージの SHA・本番の確かめ・チェックを入れなかった項目（公開前の Search Console の数字、準備の指示の着手時の regenerate-page.yml の手動実行〈check・calendar_page〉）・残りをコメントし、「状況: 待ち」を外して閉じた
- #727: 公開した日とマージの SHA をコメントした

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - 平野さんに残る作業: 実機での確かめ（navbar から開けて見え方と操作が崩れていないか）、X と LINE の投稿画面でのカード表示の確かめ、Search Console での `sitemap.xml` の再送信と `/calendar/` の URL 検査。チャット側: 1週間後の登録の結果を確かめる予定をカレンダー「ryoei.pro」に作る。告知は公開の時点では行わない（決定どおり）
  - docs/notes/redirects.md の `/resource_calendar.html` の行は「別名」の節に残した（節の前置き「サイトのリンクが今も使っている転送」とは合わなくなった。79行目の注記で補った）。「棚卸しの対象」へ移すか（`/resource_logs.html` は /log/ の公開のときに移した形）を決めてほしい
  - #728 のチェックを入れなかった2項目: 公開前の Search Console の数字は取っていない。準備の指示の着手時の regenerate-page.yml の手動実行（check・calendar_page）はしていない（マージの push の再生成が calendar_page を生成して変更なしだった）
  - 指示文が着手の後にもう一度貼られた（決定の4つ目〈告知は公開の時点では行わない〉が足された版）。「指示」欄は最初の版のまま、足された行を `## 経過` に写した
  - レビューの nit（直していない）: 文書の「2026-12-09 に…替えた」は経緯の追記で、なくても足りる。`sitemap-pages.xml` の冒頭のコメントの対象の列挙に log/・calendar/ が無い（log/ の公開のときからのずれ）
  - 残っている文書のずれ（#727 に書いた2点）: `docs/notes/redirects.md`「常設」の表、`docs/notes/static-generation.md`「ページの一覧」の前置きの文

## 報告

- 状態: 完了
- ブランチ: work/1209-lvp（マージ済み）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-LVP-99.md
- 比較URL: https://github.com/retroeater/mj/compare/f65fc55f45...664e2d8baf
- 確認用URL: 本番 https://ryoei.pro/calendar/（noindex なし。メニュー「リソース > カレンダー」から同じタブで開く。https://ryoei.pro/resource_calendar.html は `/calendar/` へ 301）
- マージ: 済み（`f65fc55f45..664e2d8baf`）。マージの条件の表は `## 経過`「取り込みの後のやり直しとマージの条件」（すべて通った）。本番の確かめの表は `## 経過`「本番の確かめ」（すべて通った）。自動再生成は `calendar_page` だけが対象で、変更なし
- issue: #728（済んだ項目にチェック、公開の結果と残りをコメント、「状況: 待ち」を外して閉じた）、#727（公開した日とマージの SHA をコメント）
- 判断が必要なこと: なし
- 未確認の項目:
  - 本番を実機・ブラウザで見た見え方（headless Chrome で見たのはプレビュー。本番は HTTP の確かめまで）
  - X・LINE のカード表示、Search Console の登録の結果（人の作業と、結果を待つ確かめ）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
