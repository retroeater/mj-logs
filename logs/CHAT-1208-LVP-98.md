# CHAT-1208-LVP-98

- 着手日時: 2026-12-08
- 対象issue: #727（#728）
- ブランチ: work/1208-lvp（CHAT-1208-LVP-97 の続き）
- 着手時HEAD: b38785212c

## 指示

【Claude作成】Claude Code 向け指示：`/calendar/` のシートの見出しを行の名前だけにし、条件がすべて通れば未公開のままマージする（#727 を閉じる） Chat-Ref: CHAT-1208-LVP-98 マージ: 承認済み（チャットで。下の「止まる条件」に1つも当たらず、「マージの条件」をすべて満たしたときだけ。2026-12-08 に平野さんがこの条件でのマージを単独の問いで認めた。変わる範囲: `calendar/`・`assets/calendar.*`・`scripts/`〈`generate_calendar_page.py`・`regenerate.py`・`lib/icons.py`・`scripts/tests/`〉・`navbar.js` の `/calendar/` の分岐1つ・`_redirects` の `/calendar` の2行・`.github/workflows/check-assets.yml` の許可リスト・`docs/notes/`・`docs/handover.md`・`docs/decisions`・`docs/logs`） 貼る時機: CHAT-1208-LVP-97 の完了または判断待ちの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-lvp を続けて使う（CHAT-1208-LVP-97 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが CHAT-1208-LVP-97 のプレビューを見て決めた最後の直し（シートの見出し）を入れ、`/calendar/` を未公開のまま本番に入れる（docs/new-page-checklist.md「段1」）。公開（メニューと `/resource_calendar.html` の転送の切り替え）は #728 の別の指示で行う。
決定（2026-12-08、平野さん）

* シートの見出しは、行の名前だけにする（例「【連盟】道場部ゲスト」。今の「「<行の名前>」をカレンダーに追加（自動更新）」を置き換える）
* この直しを入れた版は、下の「マージの条件」がすべて通ればマージしてよい（もう一度プレビューで止めない）
* CHAT-1208-LVP-97 の版（7行の名前と並び・説明なし・アイコンだけ・月表示を一番上・説明を一番下・月表示に mj_書籍）は、平野さんがプレビューを見たうえで、見出しのほかに直しを挙げなかった

前提（チャット側。平野さんの決定ではない）

* CHAT-1208-LVP-97 のログの `## 報告` にこう書いてある: 状態は判断待ち。確かめの表はどれも通った。シートの見出しは7行とも4つの幅で2行。mj_書籍の色は `#8E24AA`。mj_書籍の予定は今 0件。文書のずれ（docs/notes/redirects.md「常設」の表、docs/notes/static-generation.md「ページの一覧」の前置きの文）は直していない
* チャット側が 2026-12-08 13:25 JST にプレビュー（work/1208-lvp の先端 b38785212c）を PC の Chrome で見た: 題の下に月表示のリンク、7行、右端はアイコンだけ、説明は `<main>` の最後の `mj-lead`、meta description は同じ文、robots は noindex、横のはみ出し 0。3行目を押すとシートが出て、見出しは2行だった
* mj_書籍の色（`#8E24AA`）と、月表示の行の説明を外したことに、平野さんは直しを挙げていない（そのままでよい）
* 見出しを名前だけにすると「自動更新」の言葉がシートから消える（ページの一番下の説明には残る。平野さんはそれを承知で選んだ）。シートの読み上げの名前（`aria-labelledby` が指す見出し）は行の名前になる。行のボタンの読み上げの名前（「<行の名前>をカレンダーに追加」）は変えない
* マージの後の自動処理の見込み: `cloudflare` への push で Workers Builds が本番に反映する。push 検知の再生成（regenerate-page.yml）が動いても、`calendar/` はシートを読まない固定のページなので差分は出ない見込み（要確認。Code が `regenerate.py` の `--changed` の判定を読んで、動くページをログに書く）
* 未マージの work/1205-top（新トップの公開）が `navbar.js`・`_redirects`・`check-assets.yml`・`regenerate.py`・`docs/notes/static-generation.md` の top/ の行を変えている（2026-12-08 にチャット側が読んだ。今も未マージかは Code が確かめる）。先にマージされていれば、取り込みで上の「取り込みの衝突」の行に従う

手順

1. CHAT-1208-LVP-97 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-LVP-98` を足す。シートの見出しを行の名前だけに直して再生成し、見出しの文言を見ている検査を直す。
2. マージの前の確かめ（結果をログに表で書く。カレンダーの ID は書かない）。次が「マージの条件」:
   * `python3 -m unittest discover -s scripts/tests` が成功し、作業ブランチの check-assets と Workers Builds の check-run が success
   * headless Chrome で 360px・375px・PC 幅・1920×1080: 7行とも、シートの見出しがその行の名前と同じ文字で、1行に収まる。横のはみ出しが 0
   * 7行とも、シートが開く・✕／外側／Esc で閉じる・フォーカスが押した行に戻る・「URL をコピー」でその行の URL が写る
   * `origin/cloudflare` を取り込んだ後に、上の2つ目・3つ目をやり直して同じ結果になる
   * `git diff --stat origin/cloudflare...HEAD` が、冒頭の「マージ:」の行の範囲に収まる
3. 条件がすべて通ったら、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりマージする。マージの後:
   * 本番の `https://ryoei.pro/calendar/` が 200 で、robots の noindex があり、7行と月表示のリンクがある。本番の `navbar.js` のメニューの「カレンダー」が `/resource_calendar.html` のまま、`/resource_calendar.html` が今までどおり Google の月表示へ 301 する。15分待っても本番が古いままなら、判断待ちにせず「未確認の項目」に回して完了にする
   * docs/notes/static-generation.md「ページの一覧」の calendar/ の行（「noindex・メニュー未掲載、公開は #728」）が今の形（7行）と合っているかを確かめ、違えば直す。前置きの文（未公開のサブディレクトリの列挙）に calendar/ を足すのは、work/1205-top と同じ行なら足さずに報告に書く
   * #727 に、マージの SHA・本番の確かめの結果・残り（公開は #728、mj_書籍の予定が同期の後に出るかの確かめ、文書のずれ2点）をコメントし、「状況:」のラベルを外して閉じる。#728 の本文に、行が7つになったこと（mj_書籍を足す項目は済み）と、残りの確かめ（mj_書籍の予定が iCal と月表示に出るか）を書く
   * CHAT-1208-LVP-95・96・97 のログの状態は、続きの列のままでよい（この指示が完了すれば寿命の片付けが消す）
   * この指示の決定を docs/decisions に足す（マージより前のコミットに入れる）

止まる条件（当たればマージしない）

* 「マージの条件」を1つでも満たさない（直せる誤りは直してやり直してよい。直すのに決定に無い形が要るなら止まる）
* 決定に無い形を選ぶ必要が出た（仮置きの形を本番に入れない）
* 見出しを直すために `assets/pro.js`・`scripts/generate_pro_pages.py`・共有の CSS のクラスの中身を変える必要が出た（calendar 用のファイルの中で直す。ほかのページの生成物が変わるなら止まる）
* `navbar.js` のメニューのリンク・`_redirects` の `/resource_calendar.html` の行・`_headers` の CSP・`sitemap*.xml`・`llms.txt` を変える必要が出た
* 取り込みで両立しない衝突が出た、未マージの work/ ブランチが同じ行・節を変えている
* check-run の失敗: この指示の変更による失敗なら止まる。無関係な失敗（ほかのページ・外の通信・ほかのセッションの変更）は、原因を報告に書いたうえで残りの手順を進めてよい
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの条件の表、マージの SHA、本番の確かめ、#727・#728 に書いたこと、再生成で動いたページを含める）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-LVP-98.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a544d4ee）: https://github.com/retroeater/mj-logs/tree/main/guide/a544d4ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a544d4ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a544d4ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a544d4ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a544d4ee/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a544d4ee/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a544d4ee/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
