# CHAT-1208-LVP-96

- 着手日時: 2026-12-08
- 対象issue: #727
- ブランチ: work/1208-lvp（CHAT-1208-LVP-95 の続き）
- 着手時HEAD: 3e01afbf9a

## 指示

【Claude作成】Claude Code 向け指示：`/calendar/` の続き（ナビの分岐と `_redirects` の2行を足し、画面の確かめ・文書・公開の issue まで。プレビューで止まる） Chat-Ref: CHAT-1208-LVP-96 マージ: 判断待ちで止まる（平野さんがプレビューを見て決める。変わる範囲: `calendar/`・`assets/calendar.*`・`scripts/`〈`generate_calendar_page.py`・`regenerate.py`・`scripts/tests/`〉・`navbar.js` の分岐1つ・`_redirects` の `/calendar` の2行・`.github/workflows/check-assets.yml` の許可リスト・`docs/notes/`・`docs/handover.md`・`docs/decisions`・`docs/logs`。`navbar.js` のメニューのリンク・`_redirects` の `/resource_calendar.html` の行・`sitemap*.xml`・`llms.txt` は変えない） 貼る時機: CHAT-1208-LVP-95 の完了または判断待ちの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-lvp を続けて使う（CHAT-1208-LVP-95 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-LVP-95 は、チャット側が書いた止まる条件（`navbar.js`・`_redirects` を変えない）に当たって止まった。未公開のページを `/calendar/` で開くための配線（ナビの分岐1つと `_redirects` の2行）は公開に当たらないので、止まる条件から外し、LVP-95 の残りを最後まで行う。#727（作る issue）の続き。
決定（2026-12-08、平野さん）

* 新しい決定はなし。CHAT-1208-LVP-95 の「決定」（範囲・月表示のリンク・行の形・URL `/calendar/`・名前と説明と並びの表）のまま

前提（チャット側。平野さんの決定ではない）

* LVP-95 のログの `## 報告` にこう書いてある: 作りは生成（`scripts/generate_calendar_page.py`）。`navbar.js` に `/calendar/` の分岐が無く、ナビが今の形の黒い帯になり、`scripts/tests/test_top_page.py` の `test_pages_with_a_sheet_have_the_column` が落ちる。`_redirects` に2行が無く `/calendar/` が 404。一覧の行は行全体を「追加」のボタンにした。行の名前は通常の太さ（400）。375px で1行目の説明が2行目に1字だけ回る
* チャット側の判断（平野さんの決定ではない）: LVP-95 の止まる条件のうち「`navbar.js`・`_redirects` を変える必要が出た」は、メニューのリンクと `/resource_calendar.html` の転送（＝公開）を変えさせないために書いた。未公開の log/・r/ と同じ形の配線は公開に当たらないので、この指示では次の2つを足してよい
   * `navbar.js`: `/calendar/` の分岐を1つ（`newNavCurrent = 'リソース'`。log/ の分岐と同じ形。チャット側が cloudflare 9aecb13cae で読んだ: 70〜73行目に `newNavCurrent` の宣言と「ログ」の分岐がある）
   * `_redirects`: `/calendar /calendar/ 301` と `/calendar/ /calendar/index.html 200` の2行（log/ の2行と同じ形。同じく 1197〜1198行目に `/log` の2行がある）。置く場所は `/log` の2行の近くにし、`/top` の行（1226〜1228行目付近）の隣にしない
* 未マージの work/1205-top（新トップの公開、判断待ち）は、`navbar.js` の top/ の分岐（`location.pathname.indexOf('/top/')` の行）・`_redirects` の `/top` の行とその上のコメント・`check-assets.yml` の top/ のコメントの行・`regenerate.py` の `"top_page"` の行を変えている（チャット側が 2026-12-08 に `git diff origin/cloudflare...origin/work/1205-top` で読んだ）。この指示で足す行は、どれもその行と隣り合わない場所に置く（後のマージで衝突しないため）
* 行全体を「追加」のボタンにした形・行の名前の太さ（400）・375px で1字だけ回る説明は、この指示では変えない（平野さんがプレビューで見て決める）

手順

1. CHAT-1208-LVP-95 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-LVP-96` を足す。上の「前提」の `navbar.js`・`_redirects` の今の形と、work/1205-top が変えている行を実物で確かめ、食い違えば止まる。合えば `navbar.js` の分岐1つと `_redirects` の2行を足し、`python3 -m unittest discover -s scripts/tests` と check-assets が通ることを確かめる。
2. 画面の確かめ（LVP-95 の手順2の残り）: headless Chrome で `/calendar/` を 360px・375px・PC 幅・1920×1080 で開き、次をログに書く。
   * ナビが新しい形（白地の細い帯）で「リソース」に印が付いている
   * 横のはみ出しが 0 件。いちばん長い行（2「連盟予定表」の説明、3「道場部ゲスト」の名前）が崩れていない
   * 6行それぞれで、シートが開く・見出しにその行の名前が入る・✕／外側／Esc で閉じる・フォーカスが押した行に戻る・「URL をコピー」でその行の URL が写る（行ごとの結果を表で。カレンダーの ID は書かない）
   * 6つの iCal の https の URL の状態コード（LVP-95 で確かめていれば、その表を指すだけでよい）
3. 文書と公開の issue（LVP-95 の手順3）: docs/notes/static-generation.md「ページの一覧」に「noindex・メニュー未掲載、公開は #NNN」を書く。docs/notes/redirects.md に `/calendar` の2行の扱いを、log/ の2行と同じ書き方で足す（一覧に載せる決まりなら）。公開の issue を起票し（本文は LVP-95 の手順3のとおり）、#727 に公開の issue の番号と、この指示の結果をコメントする。決定の記録は LVP-95 で足した分のままでよい（新しい決定は無い。作業中に平野さんの回答があれば足す）。

止まる条件

* 前提が食い違う（`navbar.js` に log/ と同じ形の分岐が無い、`_redirects` の `/log` の2行の形が違う、など）
* 足す行が、未マージの work/ ブランチが変えている行と同じ行・隣り合う行になる、または取り込みで両立しない衝突が出る（同じファイルの別の箇所の変更では止まらず、ログに書く）
* `navbar.js` のメニューのリンク・`_redirects` の `/resource_calendar.html` の行・`_headers` の CSP・`sitemap*.xml`・`llms.txt`・`assets/pro.js`・`scripts/generate_pro_pages.py` を変える必要が出た（変えずに止まる）
* 決定に無い形を選ぶ必要が出た（仮置きで進めず、案を「判断が必要なこと」に書いて止まる）
* 画面の確かめで、シートの開閉・コピーが期待どおりに動かない行がある（直せる誤りは直してよい。直すのに決定に無い形が要るなら止まる）
* この指示ではマージしない（冒頭の「マージ:」の行のとおり、プレビューで判断待ち）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（公開の issue の番号、画面の確かめの表、平野さんに実機で見てほしい点、プレビューで見るパス〈`/calendar/`〉とこの版の印を含める）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-LVP-96.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9aecb13c）: https://github.com/retroeater/mj-logs/tree/main/guide/9aecb13c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9aecb13c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md
