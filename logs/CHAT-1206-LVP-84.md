# CHAT-1206-LVP-84

- 着手日時: 2026-12-06
- 対象issue: #705・#714
- ブランチ: work/1206-lvp
- 着手時HEAD: e0183010e2

## 指示

【Claude作成】Claude Code 向け指示：#705 live/ の検索欄に在籍者の人名の候補を出す（選ぶと役ごとに ?player=／?staff= で絞る）。プレビューで止まる。あわせて LVP-83 のレビューで残った説明の古い書き方を直す Chat-Ref: CHAT-1206-LVP-84 マージ: 判断待ちで止まる 貼る時機: CHAT-1206-LVP-83 のマージの後（`git log origin/cloudflare --grep='CHAT-1206-LVP-83'` にコミットがあること。満たされなければ何もせず止まる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1206-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#705 の論点を平野さんが決めたので、live/ のトップの検索欄に人名の候補を足し、作業ブランチのプレビューで止める（平野さんがスマホで触ってからマージを決める）。あわせて、CHAT-1206-LVP-83 のレビューで見送った説明の古い書き方3件（#714 のコメント）を直す。
決定（2026-12-06、平野さん）

* 候補を選んだときの動きは案A: 役ごとに1行（「対局者」「実況・解説」）にし、選ぶと対局者は `?player=<名前>`、実況・解説は `?staff=<名前>` で絞る（log/ の候補と同じく種類と件数を並べる形の見本〈下の前提〉を見て選んだ）
* 候補に出す人は在籍者だけ（live/ に出る全員の案は取らなかった。在籍者でない人は今までどおり全文検索で引く）
* 読み・ローマ字でも引ける（pro/ と同じ索引・照合の規則）
* 打つと今までどおり行を全文検索で絞り、その上に候補を重ねて出す。候補を選ばずに Enter を押したときは全文検索のまま（候補が1件でも Enter だけでは選ばない）
* マージはプレビューを見てから決める（ほかの問いと分けて聞いた）

前提（チャット側。平野さんの決定ではない）

* 平野さんが見た見本（会話の中の図。検索欄に「なつめ」と打った例）: 案A は候補の枠の中に「対局者　夏目一花　10件」「実況・解説　夏目一花　3件」の2行（左に灰色の小さな種類の名前、中に名前、右端に灰色の件数。件数・役の組み合わせは例で実際の数ではない）。案B（人ごとに1行で `?q=`）・案C（pro/ の個別ページへ）は取らなかった
* 細部はチャット側の案（仮置きでよい。仮置きにしたものはログに列挙する）:
   * 件数は、その役でその人が出る行の数（選んだ先の `?player=`／`?staff=` の行の数と同じ。`?from=` は付けない）。0件の役の行は出さない。在籍者でも live/ に行が無い人は出さない
   * 旧名で打っても今の名前の候補を出す（pro/ の決定 L6〈2026-11-30〉と同じ。`mjSearch.keys()` の olds）
   * 並びは `mjSearch.rank()`（先頭一致 → 部分一致）。同じ人は「対局者」の行を先に。候補は全部で10行まで
   * 索引は在籍者の `pro/search.json`（名前・読み・ローマ字・旧名を持つ）を、検索欄に触れた・打ったときに初めて読む。読めるまで・読めないときは候補を出さず、全文検索だけが動く
   * 操作と読み上げは houou/ の検索欄と同じ形（`role="combobox"`・候補は `role="listbox"`、上下キーで選び、選んでいるときだけ Enter で決める。Escape で閉じる。docs/notes/houou-top.md）。候補の行の見た目は log/ の候補（docs/notes/log-page.md「検索の候補」）に寄せる。色・寸法は docs/notes/design.md の既決の値から選ぶ
   * 選んだ後は今の `?player=`／`?staff=` の動き（検索欄の初期値は名前、欄を書き換えると全文検索に戻る）のまま
* 読んだ実物（origin/cloudflare、チャット側が読んだ。行番号は目安）:
   * `assets/live.js`（344 行）: `readParams()`（134 行付近）が `?player=`・`?staff=`・`?q=` を読み、`matchesEntry()`（154 行付近）が `PERSON_FILTERS` の役の列（`data-players`・`data-staff`）に名前を含む行を出す。名前は `Page.people()` の今の名前
   * 照合の規則は `assets/league.js` の先頭の `mjSearch`（13 行付近。normalize・keys・hit・rank）の1か所にまとめると 2026-12-03 に決めている（docs/notes/pro-pages.md）。live/ でも写さずにこれを使う。league.js は mjSearch の後ろに houou/ 用の動き（`document` があると走る IIFE）を持つので、live/ でそのまま読んでよいか確かめる。読めないなら mjSearch を別のファイルに出して league.js・pro.js・live.js が読む形にしてよい（その場合は pro/・houou/ ほかの動きと `scripts/tests/test_search_match.py`・node のテストが変わらないことを確かめる）
   * `pro/search.json` は約177KB（2026-12-06）で、行は `[名前, 読み, ローマ字, …, slug]`（10列目は旧名、旧名のある人だけ）
* 在籍者の名前（`pro/search.json`）と live/ の行の名前（`data-players`・`data-staff`）が同じ文字か（要確認。手順1で数える）

手順

1. 着手前の確かめと数: #705 が open で、ほかのセッションの着手中のコメントが無いことを確かめ、着手中をコメントする。`git branch -r --no-merged origin/cloudflare` の各ブランチで `assets/live.js`・`assets/league.js`・`scripts/generate_live_pages.py`・style.css の検索欄の規則と重なる変更が無いかを見てログに書く。生成済みの live/index.html と `pro/search.json` から数えて、表でログに書く: 在籍者の数・live/ に対局者として出る在籍者・実況・解説として出る在籍者・両方の役がある在籍者（名前の一覧も）・live/ の行に出るが在籍者でない人の数・在籍者の名前と行の名前が食い違う例（旧名のまま・表記ゆれ。名前の一覧）
2. 候補の実装とプレビュー: 決定と前提の形で作る。照合・件数・並び・役の分け方は node のテスト（`scripts/tests/js/`）に検査を残す。live/ を再生成する必要があれば再生成してコミットし、その後で `python3 -m unittest discover -s scripts/tests` と node のテストの全件を流す。作業ブランチのプレビューを headless Chrome の 360px と 375px で開き（UA に `mj-internal`）、少なくとも次を打ったときのスクリーンショットを撮って見る: 「なつめ」「natsume」・両方の役がある在籍者の名前の一部・旧名のある在籍者の旧名・在籍者でない人の名前（候補が出ず全文検索だけ）。候補の件数と、選んだ先の行の数が一致することを、手順1の両方の役がある人を含む10人以上で機械的に確かめる。上下キー・Enter（選んだとき・選ばないとき）・Escape の動きも確かめる。最終報告の前に docs/notes/self-review.md のとおりサブエージェントにレビューさせ、判断待ちで止まる
3. 説明の古い書き方の直し（LVP-83 のレビューの見送り3件、#714 のコメント）: `scripts/generate_live_pages.py` の `date_span_label()` の docstring の使う場所に、期のページの対局の行とタイトル戦のページの期の行を足す。style.css の `.mj-date-part` のコメントも同じく直す。`scripts/tests/test_live_pages.py` の `build_row_html()` の見本の文字（「…更新」）を今の書き方に直す。#714 の該当のコメントを読んで3件を確かめ、食い違えばログに書いて直さない。この直しは候補の実装と別のコミットにする

止まる条件

* #705 が closed、またはほかのセッションの着手中のコメントがある
* 前提の実物の記述が食い違い、決定の形で作れない（例: 役の分け方が `?player=`／`?staff=` の行と合わない）。決定に無い形を選ぶ必要が出たら（細部の仮置きを除く）、作らずに止まる
* 在籍者の名前と行の名前の食い違いが多く（目安: 候補に出るはずの在籍者の1割を超える）、候補の件数と行の数が合わない人が出る
* 未マージの work/ ブランチが上のファイルの同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。docs/decisions・docs/logs の末尾の追記どうしは両方を残して解いてよい）
* 新しい依存（パッケージ・外部の読み込み）が要る
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから再生成する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順1の数の表・仮置きにした細部の一覧・手順2のスクリーンショットで見た点（文で）と機械的な確かめの表を `## 経過` に書く
* マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。プレビューの URL は最終報告にだけ書く）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-LVP-84.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1206-lvp/docs/logs/CHAT-1206-LVP-84.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-lvp
- 確認用URL: なし
- マージ: 未
- issue: #705・#714
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a356accb）: https://github.com/retroeater/mj-logs/tree/main/guide/a356accb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c0bd4281.md
