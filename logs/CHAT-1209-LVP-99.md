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

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f65fc55f）: https://github.com/retroeater/mj-logs/tree/main/guide/f65fc55f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f65fc55f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f65fc55f.md
