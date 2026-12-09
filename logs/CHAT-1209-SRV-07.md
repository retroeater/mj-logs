# CHAT-1209-SRV-07

- 着手日時: 2026-12-09
- 対象issue: #527・#252・#250・#248・#247・#251・#274・#241・#253・#283・#270・#641・#236・#276・#646・#654・#588・#284・#430
- ブランチ: work/1209-srv
- 着手時HEAD: b2d9dafa97

## 指示

【Claude作成】Claude Code 向け指示：棚卸しの「閉じる候補」19 件を実物で確かめ、閉じる・残す・書き直すの案を出す（調査だけ。issue は閉じない） Chat-Ref: CHAT-1209-SRV-07 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1209-SRV-06 のマージの後（cloudflare に 1b32eb1f28 が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor 1b32eb1f28 origin/cloudflare` が偽なら、何もせず止まる。

目的
包括レビューの issue の棚卸し（2026-12-09）で「不要になった可能性が高い」とした issue を、実物（コード・本番の HTML・issue のコメント全部）で確かめ、1件ずつ「閉じる・残す・書き直す」の案と根拠を出す。閉じるかどうかは、結果を見て平野さんが決める。あわせて、過去の指示文の写しの文書が今も要るかを確かめる。
決定（2026-12-09、平野さん）

* 「閉じる候補」は、Code に実物で確かめさせてから決める（この指示では閉じない）
* `docs/review-followup-instructions.md` の #4 の項の文（「『現行サイトに作り込みすぎない』方針との整合を再確認したい」）は、そのまま残す。この文書が文書ごと今も要るかは、この調査で確かめる

前提（チャット側。平野さんの決定ではない）

* 対象は 19 件。括弧の中は、棚卸しのときのチャット側の見立て（題・本文の冒頭・最新コメントとコードからの見立てで、途中のコメントは読んでいない。要確認）
   * #527（title/ に `<select>` がもう無い）
   * #252（検索欄はすべて `type="search"`）
   * #250（新しい形のナビは `aria-current` を持つ。古いナビが残っていた books/ は廃止された）
   * #248・#247・#251・#274・#241（型A〈`table.js`〉を使うのは `rh_results.html`・`rh_results_detail.html` の2枚だけ。対象だったページは退役済み）
   * #253（`index.html` は #101 の公開で置き換わった）
   * #283（新しい形は h1 を画面に出す。残る論点は title の組み立ての規則）
   * #270（色は `--mj-n-*` の1か所の定義になった。残りは #528 に寄せられるか）
   * #641（pro/ は 2026-12-05 に公開済み。公開後の直しの入れ物になっている）
   * #236（`assets/pro.js` に `mj:recent-players:pro` がある）
   * #276（`pro/compare/` がある〈noindex〉）
   * #646（書籍のページ books/ は廃止された。pro/ の書籍の面の扱いが決まっているか）
   * #654（ナビの AI 検索に統合済み。log/ は #726 に切り出し済み）
   * #588（title/ のナビは固定をやめた）
   * #284（対象の画像ファイルは消えた。アイコンの共通化は別の形で起票し直す案）
   * #430（#601 の四半期の棚卸しへ回すと既決のはず。docs/decisions/security.md で確かめる）
* 棚卸しでは 22 件だったが、次の3件は今日の決定で行き先が決まったので、対象から外す: #271・#417（全体の直し #734 の子）、#28（保留のまま独立の issue に戻した。CHAT-1209-SRV-06）
* state が closed になっている issue は、確かめずに「閉じ済み」と表に書く
* 1件ごとに確かめること
   * 本文とコメントの全部を読み、「残す理由」「残っている作業」「ほかの issue への依存・子」が無いか
   * 見立ての根拠を実物で確かめる（コードの該当箇所。本番の見え方が要るものは、確かめられる手段で確かめ、できないものは「未確認」と書く）
   * 案: 「閉じる（completed／not planned）」「残す」「書き直す（残る論点を書く）」「ほかの issue に寄せる（番号）」のどれか。閉じる案には、閉じるときのコメントの文面の案を付ける
* 各 issue へのコメント: 着手中のコメントを書き（CLAUDE.md「issueの着手ルール」）、確かめた結果と案を同じコメントを編集して足す（1 issue に1コメント。末尾に `Chat-Ref:` の行）。本文・状態・ラベル・親子は変えない
* `docs/review-followup-instructions.md` の確かめ: 文書の全体を読み、どこから参照されているか（CLAUDE.md・docs/・`.claude/`・スクリプト・ワークフロー・issue の本文やコメント）を洗い出す。項ごとに「済んだ指示の写しか、今も使う手順か」を分け、案（そのまま残す／退役の注記を置く／削除する）と根拠を出す。文書は変えない

手順

1. 19 件の state・ラベル・着手中コメントを REST で確かめる。他セッションの着手中コメントがある issue は外す（外したものを報告に書く）。残りに着手中のコメントを書く。
2. 1件ずつ「前提」のとおりに確かめ、コメントを編集して結果と案を足す。`## 経過` に全件の表（番号・題・state・根拠〈ファイルと箇所〉・残っている作業・案・コメントの URL）を書く。
3. `docs/review-followup-instructions.md` を確かめ、`## 経過` に項ごとの表と参照元の一覧、案を書く。`## 報告` の「判断が必要なこと」に、issue の案の一覧（番号と案を1行ずつ）と文書の案を書く。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 1b32eb1f28 が入っていない
* 19 件のうち、他セッションの着手中コメントがある（その issue だけ外して進める。全部に当たるときだけ止まる）
* 変更が issue のコメントと docs/logs/・docs/decisions/ の外に及ぶ必要が出た（コード・生成物・ガイド文書・`docs/review-followup-instructions.md`・issue の本文や状態は、この指示では変えない。見つけた食い違いは報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は全件を書く（略さない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`## 指示` 欄の末尾は一致。`git merge-base --is-ancestor 1b32eb1f28 origin/cloudflare` は真。冒頭の雛形の行の欠けなし。`work/1209-srv` は `origin/cloudflare`（b2d9dafa97）へ早送りした
- 手順1（REST、2026-12-09）: 19 件はどれも open。他セッションの着手中コメントは無い（#641 の最新は CHAT-1209-PRP-135 の「着手中→判断待ち」〈2026-12-09T04:43〉で、進行中ではないので対象に含めた。#654・#236 の着手中はどれも後に完了・判断待ち・マージのコメントがある）。#641（144件）・#654（118件）はコメントをページ送りで全部取った
- 着手中のコメント（結果と案はこのコメントを編集して足す）: #527 https://github.com/retroeater/mj/issues/527#issuecomment-7540702326、#252 https://github.com/retroeater/mj/issues/252#issuecomment-7540702649、#250 https://github.com/retroeater/mj/issues/250#issuecomment-7540702909、#248 https://github.com/retroeater/mj/issues/248#issuecomment-7540703179、#247 https://github.com/retroeater/mj/issues/247#issuecomment-7540703496、#251 https://github.com/retroeater/mj/issues/251#issuecomment-7540703720、#274 https://github.com/retroeater/mj/issues/274#issuecomment-7540704039、#241 https://github.com/retroeater/mj/issues/241#issuecomment-7540704402、#253 https://github.com/retroeater/mj/issues/253#issuecomment-7540704760、#283 https://github.com/retroeater/mj/issues/283#issuecomment-7540705005、#270 https://github.com/retroeater/mj/issues/270#issuecomment-7540705184、#641 https://github.com/retroeater/mj/issues/641#issuecomment-7540705380、#236 https://github.com/retroeater/mj/issues/236#issuecomment-7540705702、#276 https://github.com/retroeater/mj/issues/276#issuecomment-7540706016、#646 https://github.com/retroeater/mj/issues/646#issuecomment-7540706228、#654 https://github.com/retroeater/mj/issues/654#issuecomment-7540706420、#588 https://github.com/retroeater/mj/issues/588#issuecomment-7540706630、#284 https://github.com/retroeater/mj/issues/284#issuecomment-7540706826、#430 https://github.com/retroeater/mj/issues/430#issuecomment-7540707122
- 手順2の調べは4つに分けてサブエージェントで並行に読ませ（読むだけ。#527・#252・#250・#253・#588・#284／#248・#247・#251・#274・#241・#270・#283／#641・#236・#276・#646／#654・#430 と docs/review-followup-instructions.md）、結果をこのセッションで確かめてから表にする

- 手順2: 4つの調べの結果を、主な箇所をこのセッションで抜き取りで確かめた（`assets/pro.js:52`、`scripts/generate_pro_pages.py:119・123`、`docs/notes/pro-pages.md:73`、pro/ の `mj-pro-book` 35件、`<select` 0件、`mobile-nav-toggle` は docs/logs だけ、`navbar.js:136-141`、title/ に `mj-filterbar` 0件、table.js を読むのは rh_results の2枚、`mj-table-2col` 0件、非表示の h1 は18枚、`pro/index.html:69`、`docs/notes/ask-worker.md:362-363`、`docs/decisions/security.md:248`）。19 件の着手中のコメントを、結果と案に編集した（1 issue に1コメント）。本番は curl（UA に mj-internal）で HTML と配信ファイルの中身だけを確かめ、ブラウザでの見え方は未確認

| 番号 | 題 | state | 根拠（ファイルと箇所） | 残っている作業 | 案 | コメントの URL |
|---|---|---|---|---|---|---|
| #527 | title/ の大会の選択欄が、キーボードの ↓ で即座に移動する | open | サイト全体（docs・vendor・workers を除く HTML/JS/PY）に `<select` は0件。title/ の入口は年・大会の絞り込みがシートのボタン（`title/index.html:45`、aria-pressed）に替わった（dbbefedfe7）。`scripts/tests/test_title_years.py:187` が `title_select` の無いことを検査。本番の /title/ も `<select` 0件（curl） | なし | 閉じる（completed） | https://github.com/retroeater/mj/issues/527#issuecomment-7540702326 |
| #252 | 検索 input を type="search" にする | open | 検索・絞り込みの欄はすべて `type="search"`（`title/index.html:37` の `#title_filter`、houou 系・pro・saikyo の `houou_search`、動画系の `info_filter`、`live_filter`、`log_search`、`cal_players_q`、比較欄）。`type="text"` は読み取り専用の ics の URL 欄と AI の質問欄（`assets/nav.js:294-295`）だけ。本文の `_render_search_boxes`・`generate_jpml_pros.py` は無い | なし | 閉じる（completed） | https://github.com/retroeater/mj/issues/252#issuecomment-7540702649 |
| #250 | navbar に現在地表示（aria-current）を付ける | open | `navbar.js:71-119` で今いる項目の判定が1か所にまとまり、`:136-141` で一致した項目に `aria-current="true"`、≡ のシートでは `assets/nav.js:251-252`（見た目は `style.css:6914-6917`、紺の太字）。navbar.js を読む全 3,791 ページが新しい形のナビで、古い黒地のナビは0件（books/ は削除済み）。シートを開いたときの見え方は未確認（ブラウザで見ていない） | `assets/nav.js:68-69` の `簡略化:` のとおり、ドロップダウンの子の階層（live/ の個別ページ、wayhome/ の各話など）では印が出ない。直すなら別の issue | 閉じる（completed） | https://github.com/retroeater/mj/issues/250#issuecomment-7540702909 |
| #248 | 型Aの検索欄を常時表示にするか見直す | open | `id="searchBoxes"` を持つ HTML は0件、navbar.js を読む全ページが `data-search="off"`（虫眼鏡は描かれない、`navbar.js:11-19`）。対象だった jpml_pros・jpml_titles・houou_leagues・houou_ranking は退役。新しい形のページは検索欄を常に出す | なし（`navbar.js:1-19`・`style.css:504` 以下・`table.js:29-60` に残る `#searchBoxes` の死んだコードの片付けは別件） | 閉じる（completed） | https://github.com/retroeater/mj/issues/248#issuecomment-7540703179 |
| #247 | 絞り込み結果が0件のときにメッセージを表示する | open | 今のページは0件のときに画面に文を出す（`pro/index.html:69` の `#pro_none`、`assets/live.js:431`、`assets/title.js:645`、`assets/saikyo.js:546`、`video_wayhome.js:64`、`assets/log.js:516`、`league.js:361`。#412 の形）。全体へ戻る手段は #420（closed）。table.js のページ（rh_results 2枚）は検索を持たない | なし（文言が「選手はいません」と「選手がいません」〈league.js:361・saikyo.js:963〉の2通りあるのは範囲外の小さなゆれ） | 閉じる（completed） | https://github.com/retroeater/mj/issues/247#issuecomment-7540703496 |
| #251 | 「トップへ戻る」ボタンを左上に追加する | open | 「トップへ戻る」の部品はコードに0件。例に挙げたページ（jpml_pros・resource_logs）は退役（301）。ただし長いページは今もある: pro/ のトップは既定で全員（`assets/pro.js:6`、`<tr>` 1,099 行）で、帯も検索の段も固定されない（`style.css:5345`）。rh_results_detail は 322 行。本番での見え方は未確認 | pro/ のトップと rh_results_detail に先頭へ戻る手段が要るかを決めること（本文の実装の細目〈table.js・jpml_pros.js への共通化、#270 の変数〉は古い） | 書き直す（残る論点: pro/ のトップ〈既定で全員〉と rh_results_detail に先頭へ戻る手段が要るか。置くなら新しい形の部品としてどこに置くか。要らないなら not planned で閉じる） | https://github.com/retroeater/mj/issues/251#issuecomment-7540703720 |
| #274 | 型A 2列ページのモバイル表示をカード状に組み替える | open | `mj-table-2col`・`mj-table-3col` は CSS・JS・PY・HTML（docs を除く）で0件。型A の2列・3列のページは0ページ（docs/notes/static-generation.md「ページの一覧」）。型A' の rh_results_detail の折り返し（G2-07）は #525（closed）で `style.css:476-491` に直した | なし（#186 に足したカード表示の確認項目は対象が無くなった。#186 のコメントは読んでいない） | 閉じる（not planned。対象のページが無くなったため） | https://github.com/retroeater/mj/issues/274#issuecomment-7540704039 |
| #241 | 絞り込み状態を replaceState でURLに反映する | open | 今の検索のあるページは replaceState で URL に書いている（`assets/pro.js:569・780・1066`、`assets/live.js:384`、`assets/log.js:351`、`assets/title.js:874`、`assets/saikyo.js:994`、`assets/league.js:135`）。ページ送りはどのページにも無い。pro/・live/ のトップは canonical 付き。動画の一覧は `?name=` を読むだけで書き戻さない（`video_wayhome.js:69-74`） | なし（動画の一覧で書き戻さないのが意図かの記録は見つけていない） | 閉じる（completed） | https://github.com/retroeater/mj/issues/241#issuecomment-7540704402 |
| #253 | index.html のモバイルナビボタンの aria-label を日本語にする | open | リポジトリ（docs/logs を除く）に `mobile-nav-toggle`・`aria-label="Menu"` は0件。`index.html` は新しいトップ（#101、2026-12-09 公開、4bb93d40fb）で、ナビのボタンは `navbar.js:166-170` の `aria-label="メニュー"`。本番の / も0件（curl）。#101 は残作業のため open | なし | 閉じる（completed） | https://github.com/retroeater/mj/issues/253#issuecomment-7540704760 |
| #283 | 非表示の h1 と title の文言を全ページで統一する | open | h1 は全 3,791 ページにあり、非表示（`<h1 class="visually-hidden"`）は18ページ（rh_results.html・rh_results_detail.html と saikyo/2011〜2026/index.html の16枚）。title の組み立ては系統ごとに2〜4段でまちまち（例: `<選手名> \| 連盟プロ \| 日本プロ麻雀連盟 \| ryoei.pro`、`<個別> \| 放送対局 \| ryoei.pro`、`ログ \| ryoei.pro`）。h1 と title の対応もまちまち（pro/ は title「連盟プロ一覧」・h1「連盟プロ」）。caption・og:title の全数の突き合わせは未確認 | title（og:title）の段の規則と h1 との対応を決めてそろえること。非表示の h1 が残る18ページを画面に出すか | 書き直す（残る論点: 1. title・og:title の段の規則〈大分類に「日本プロ麻雀連盟」を入れるか、2〜4段の使い分け〉と h1 との対応 2. 非表示の h1 が残る18ページを出すか） | https://github.com/retroeater/mj/issues/283#issuecomment-7540705005 |
| #270 | style.css にデザイントークン（CSS変数）を集約する | open | 新しい形のページの色は `style.css:5507-5520` に `--mj-n-*` として1か所（暗い配色は 5535-5548、2026-11-30 の決定 T13）、動画系の `--mj-v-*` も1か所（`style.css:577-584`）。本文の `--mj-color-*`・`--mj-space-*`・`--mj-radius`・`--mj-img-*` は0件。`--mj-img-*` の使い手（#274・#278）は無くなった | 旧い系統（動画系・rh_results・resource）の直書きの色と角丸を集約するか。#528 の「色・トークン」の行と同じ論点 | ほかの issue に寄せる（#528） | https://github.com/retroeater/mj/issues/270#issuecomment-7540705184 |
| #641 | 連盟プロの新ページ pro/ と選手の個別ページ pro/<slug>/ を公開する | open | 公開は済み（cloudflare 295f0b6c5、2026-12-05）、告知も済み（2026-12-08）。同じ告知のコメントに「閉じずに残す。E8（2026-12-26 の予約）が残る。閉じる時期は E8 の後に決める」。最新は CHAT-1209-PRP-135 の判断待ち（未マージの `work/1209-prp`、楽天の在庫切れ品の取得）。未マージの `work/1204-prp-nenpyo`（年表、#712 で追う）。L17・E7（月次の URL 検査の枠の配分）は docs/decisions/pros.md に決めた記録が見つからない | PRP-135 の判断とマージ、E8（2026-12-26 ごろ）、L17・E7、年表（#712）、本文のチェックリストを今に合わせること。PRP-53 の所見の残り F-33（AIC へ伝言済み、直ったかは未確認）・F-38（`scripts/lib/broken_images.py` は未修正、区分は #257） | 書き直す（残る論点: PRP-135・E8・L17・E7、関係する issue〈#712・#697・#703・#729・#693〉への参照。E8 の後に閉じる〈告知のコメントの方針どおり〉） | https://github.com/retroeater/mj/issues/641#issuecomment-7540705380 |
| #236 | 「最近見た選手」を localStorage で表示する | open | `assets/pro.js:52` の `RECENT_KEY = 'mj:recent-players:pro'`（`:1024` で記録、`:1203` で比較ページの候補にも使う）。houou・ouka・jwrc・wrcr（`scripts/generate_houou_pages.py:83・96・113・127`）、saikyo（`scripts/generate_saikyo_pages.py:189`）、title（`scripts/generate_title_pages.py:126`）にもある。live/ には入れない決定（docs/decisions/live.md、2026-12-03）。本番の /pro/・/title/・/houou/players/ で確かめた。ブラウザでの動きは未確認 | なし（サーバ同期への置き換えは #29 が実装されたときの話） | 閉じる（completed） | https://github.com/retroeater/mj/issues/236#issuecomment-7540705702 |
| #276 | 選手比較ビュー compare.html（2名を横並び）を作る | open | `pro/compare/index.html` がある（`scripts/generate_pro_pages.py:119・123`、noindex、`:1556` で pro/ トップの VS の入口）。本番の /pro/compare/ は 200・noindex、sitemap-pro.xml に compare は0件。`docs/notes/pro-pages.md:73` に「#276 本文の下段のリーグ推移の折れ線も入れていない」。折れ線と最高リーグを作らない決定は docs/decisions/pros.md に見つからない | 本文の下段のリーグ推移の折れ線と最高リーグは作っておらず、作らない決定も無い | 閉じる（completed）。ただし「折れ線・最高リーグは作らない〈要るなら新しい issue〉」を平野さんに確かめるのが前提。確かめられなければ、折れ線の論点だけに書き直す | https://github.com/retroeater/mj/issues/276#issuecomment-7540706016 |
| #646 | 連盟プロの個別ページ pro/<slug>/ に書籍の面を出すかを 2026-12-15 までに決める | open | 2026-12-03 に「出す」と決定。`scripts/generate_pro_pages.py:183・1281-1291`（書籍の面）・`:193-194`（楽天のデータの期限）、`.github/workflows/regenerate-page.yml:175-188`（週次の取り直し）、`data/rakuten_books.json` の `fetched_on` は 2026-12-08。生成物の pro/ の35ページに `mj-pro-book`。本番の個別ページに書籍の面があり、/books/ は 404（books/ は廃止、CHAT-1209-BKS-07） | なし（楽天の在庫切れ品の取得の改善は #641 の PRP-135 で判断待ち） | 閉じる（completed） | https://github.com/retroeater/mj/issues/646#issuecomment-7540706228 |
| #654 | 質問欄を1つにまとめる（5大会のデータ・コンシェルジュの統合） | open | 統合は済み: `assets/nav.js:5`（ページの中の質問欄は 2026-11-04 に廃止、ナビの AI 検索1つに）、`docs/notes/ask-worker.md:246`（大会別の要求は 2026-11-17 に外した）、`assets/houou_ask.js` は無い。残した違い3つは「そのまま」で決着（`docs/decisions/houou.md:1603`）。log/ は #726 に切り出し済み。ただし #654 は運用の受け皿として指されている: `docs/notes/ask-worker.md:362・363・423`（持ち越しから外した項目・TOP 系列への伝言は #654 にコメント）、#731 本文（2026-12-14 の週次の確認〈#654 の予定〉） | 本文の主題（統合）は無し。運用（週次の確認〈次は 2026-12-14〉・持ち越しの記録・TOP 系列への伝言）がこの issue で続いている。#614（内部の名前、open）は未着手 | 書き直す（題と本文を「AI 検索〈mj-ask〉の運用: 週次の確認・持ち越しの記録・TOP 系列への伝言」に替え、統合は済みとして要約する。閉じるなら、先に docs/notes/ask-worker.md の3か所と #731 の行き先を別の issue に替える必要がある） | https://github.com/retroeater/mj/issues/654#issuecomment-7540706420 |
| #588 | title/ の入口の上余白のフォールバックを、バーが2行になる幅に合わせる | open | title/ の全ページの body は `mj-title-n-page`（`scripts/generate_title_pages.py:106・1211`）で、`mj-filterbar` も `mj-table-page` も付かない。`style.css:271-278` でナビを fixed にするのは `body.mj-table-page` だけ。固定の黒いバーは 3d0d3c72da（CHAT-1104-TTL-02）でやめた。本番の /title/ も同じ（curl）。CLS の再計測はしていない（未確認） | なし（固定バーと上余白のフォールバックが無いので、計測する対象が無い） | 閉じる（not planned。前提が無くなったため） | https://github.com/retroeater/mj/issues/588#issuecomment-7540706630 |
| #284 | アイコンを SVG スプライト img/icons.svg にまとめる | open | 本文の5ファイル（img/x.png・note.svg・youtube.svg・download.svg・box-arrow-up-right.svg）は b7a7b1e3ab（CHAT-1205-PRP-87）で消え、参照も0件。`img/` に残るアイコンは `twitter.svg` だけ。SNS のアイコンは `scripts/lib/sns_icons.py:7` のインライン SVG。理由に挙げた #249・#224 は not planned、#251 は open。chevron はインラインの SVG が assets/ の JS に数か所重複 | 本文の対象は無くなった。インライン SVG の共通化は今の形を前提にした別の論点 | 閉じる（not planned） | https://github.com/retroeater/mj/issues/284#issuecomment-7540706826 |
| #430 | GitHub Actions の鍵を ID 連携（Workload Identity Federation）に置き換えるか検討する | open | `docs/decisions/security.md:248`（2026-11-30、CHAT-1130-SCG-01）の E は「Google への認証を JSON の鍵から Workload Identity Federation に替えるのは今は行わず、#601 の棚卸しへ回す」で、範囲は Google の鍵だけ。#601 のコメント（2026-11-29）は「判断はこちらの棚卸しで行い、結果を #430 に移す」と #430 を受け皿に指定。#601 は open（四半期に1回、日は未決）。鍵は今も使われている（.github/workflows で `GCP_SA_KEY` 10・`GSC_SERVICE_ACCOUNT_JSON` 3・`ANTHROPIC_API_KEY` 4 か所など）。本文の「月の利用上限 $2」は今は $5（docs/notes/github-actions.md:147） | 検討そのものは未了（判断は #601 の次の棚卸し）。`ANTHROPIC_API_KEY` が棚卸しの対象に入るかは決定の文面（Google だけ）と #601 のコメントで曖昧 | 残す（#601 の棚卸しの結果の受け皿。閉じて #601 に寄せるなら、先に「結果を #430 に移す」をやめることと、Actions の `ANTHROPIC_API_KEY` も棚卸しの対象に含めることを決める） | https://github.com/retroeater/mj/issues/430#issuecomment-7540707122 |

- 閉じる案の閉じるときのコメントの文面の案は、各 issue のコメントに書いた（上の URL）
- 範囲外で見つけたこと（この指示では直さない）: `navbar.js:1-19`・`style.css:504` 以下・`table.js:29-60` の `#searchBoxes` は、どのページでも動かない死んだコード。0件の文言が「選手はいません」と「選手がいません」（league.js:361・saikyo.js:963）の2通り。#430 の本文の「月の利用上限 $2」は今は $5

- 手順3: `docs/review-followup-instructions.md`（全 333 行、8d37d7c857〈2026-09-11〉の1コミットだけ。冒頭1〜5行に「完了済み（2026-09-12対応）… 以下は作業時に受け取った指示文そのもの」）。`.assetsignore` の `docs` で公開されず、mj-logs への写し（`scripts/sync_guides.py`）の対象でもない

| 項 | 内容の要約 | 参照する issue と state | 区分 |
|---|---|---|---|
| 冒頭・進め方 | cloudflare へ直接コミット、`gh issue` で操作 | #131 closed | 済んだ写し（今の規則と逆で、手順としては使えない） |
| 1 | docs/ の公開確認と .assetsignore への追加 | #133 closed | 済んだ写し |
| 2-1 | purecounter・typed.js の sourceMappingURL を削除 | #134・#99・#98 closed | 済んだ写し |
| 2-2 | abs.twimg の既定アイコンを avatar.svg へ | #135 closed | 済んだ写し |
| 2-3 | CLAUDE.md の更新ルール | #136 closed | 済んだ写し |
| 2-4 | new-site-design.md §1 を直す | #137 closed | 済んだ写し |
| 2-5 | sitemap の lastmod | #138・#121 closed | 済んだ写し |
| 2-6 | check_image_links の対象 | #139 closed | 済んだ写し |
| 2-7 | issues-snapshot の自動更新 | #140・#210 closed | 済んだ写し（issues-snapshot.md と生成スクリプトはもう無い） |
| 2-8 | ランキング3ページ | #141・#7 closed | 済んだ写し |
| 2-9 | title 整備の効果測定 | #142・#5 closed | 済んだ写し |
| 2-10 | open だけの snapshot | #143 closed | 済んだ写し |
| 3 | 既存 issue へのコメント | #76・#110・#130・#112・#125・#103・#9・#111・#7・#129・#96・#97・#121・#99 closed、#4 closed（not planned、2026-12-09） | 済んだ写し（#4 の項の文〈211 行目〉は平野さんの決定で残す） |
| 4 | handover・lighthouse・sitemap の更新、本ファイルの扱い | なし（4-4 で「docs/ に置き完了済みと書いて残す」） | 済んだ写し |
| 5 | 会話の記憶とのずれ | #20 closed、#25 open、#4 closed | 記録（今の手順ではない） |
| 6 | 平野さんの手作業 | #76・#110・#130・#129・#131・#103・#106・#142 closed | 済んだ写し |
| 7 | 完了チェックリストと対応表 | #133〜#143 closed | 済んだ記録 |

  今も使う手順は無い
- 参照元: `scripts/tests/test_sync_guides.py:24`（写さないパスの例として名前を使うだけ）、`docs/notes/handover-archive-2026.md:406`（handover 7章の表から外した記録。「ファイルは残している」）、`docs/decisions/operations.md:293`（CHAT-1009-REV-02 の記録）、文書自身の 260 行目。CLAUDE.md・docs/handover.md・`.claude/`・`.github/workflows/` には無い。docs/logs に8件（CHAT-1208-GDV-07、CHAT-1209-SRV-04・05・07、CHAT-1209-TOP-53・54、CHAT-1205-PRP-84、CHAT-1206-PRP-98。どれも記録として触れるだけ）。issue（REST の search、in:comments を含む）は #645・#531・#492・#84・#210 の5件で、どれも過去の記録として触れるだけ（#210 は「意図的に変更せず残した。完了済みアーカイブ」）
- 案: そのまま残す。根拠: 冒頭で「完了済み・指示文そのもの」と退役を明記しており、注記を足すと重複になる。文書自身の 4-4・#210・handover-archive-2026.md:406 で残す扱いが決まっている。規則として参照する場所が無く、公開も写しもされない。削除すると、平野さんが残すと決めた #4 の項の文が消える
- マージ: `origin/cloudflare` を取り込み（衝突なし）、`git merge-base --is-ancestor` を確かめて `git push origin work/1209-srv:cloudflare` で入れた（baf2a59e88..bc1f5d2be9）。差は docs/decisions/site-review.md とこのログだけ

## 報告

- 状態: 判断待ち（19 件の案と文書の案を平野さんが決める） / 続き: CHAT-1209-SRV-08
- ブランチ: work/1209-srv
- ログ: docs/logs/CHAT-1209-SRV-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし（調査のみ）
- マージ: 済み（bc1f5d2be9、`work/1209-srv` → `cloudflare`。docs/decisions と docs/logs のみ）
- issue: 19 件にコメント（結果と案）を書いた。本文・状態・ラベル・親子は変えていない
- 判断が必要なこと:
  - issue の案（閉じる 12 件・書き直す 4 件・寄せる 1 件・残す 1 件・前提つきで閉じる 1 件）:
  - #527: 閉じる（completed）
  - #252: 閉じる（completed）
  - #250: 閉じる（completed）
  - #248: 閉じる（completed）
  - #247: 閉じる（completed）
  - #251: 書き直す（残る論点: pro/ のトップ〈既定で全員〉と rh_results_detail に先頭へ戻る手段が要るか。置くなら新しい形の部品としてどこに置くか。要らないなら not planned で閉じる）
  - #274: 閉じる（not planned。対象のページが無くなったため）
  - #241: 閉じる（completed）
  - #253: 閉じる（completed）
  - #283: 書き直す（残る論点: 1. title・og:title の段の規則〈大分類に「日本プロ麻雀連盟」を入れるか、2〜4段の使い分け〉と h1 との対応 2. 非表示の h1 が残る18ページを出すか）
  - #270: ほかの issue に寄せる（#528）
  - #641: 書き直す（残る論点: PRP-135・E8・L17・E7、関係する issue〈#712・#697・#703・#729・#693〉への参照。E8 の後に閉じる〈告知のコメントの方針どおり〉）
  - #236: 閉じる（completed）
  - #276: 閉じる（completed）。ただし「折れ線・最高リーグは作らない〈要るなら新しい issue〉」を平野さんに確かめるのが前提。確かめられなければ、折れ線の論点だけに書き直す
  - #646: 閉じる（completed）
  - #654: 書き直す（題と本文を「AI 検索〈mj-ask〉の運用: 週次の確認・持ち越しの記録・TOP 系列への伝言」に替え、統合は済みとして要約する。閉じるなら、先に docs/notes/ask-worker.md の3か所と #731 の行き先を別の issue に替える必要がある）
  - #588: 閉じる（not planned。前提が無くなったため）
  - #284: 閉じる（not planned）
  - #430: 残す（#601 の棚卸しの結果の受け皿。閉じて #601 に寄せるなら、先に「結果を #430 に移す」をやめることと、Actions の `ANTHROPIC_API_KEY` も棚卸しの対象に含めることを決める）
  - 文書: `docs/review-followup-instructions.md` はそのまま残す案（冒頭で完了済みと明記、規則として参照する場所なし、#4 の項の文を残す決定と合う）
  - #641 は CHAT-1209-PRP-135 が判断待ちのまま（未マージの work/1209-prp）。#641 の書き直しは PRP の系列の作業と重なるので、PRP の系列に回すかを決める
  - 範囲外: `navbar.js:1-19`・`style.css:504` 以下・`table.js:29-60` の `#searchBoxes` の死んだコードの片付け、0件の文言のゆれ（「は」「が」）を issue にするか
- 未確認の項目: ブラウザでの見え方（#250 の ≡ のシートの印、#251 の pro/ の長さ、#236 の動き）、#588 の CLS の再計測、#283 の caption・og:title の全数、#274 の #186 側の確認項目、#641 の F-33 が直ったか
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bec3ff7e）: https://github.com/retroeater/mj-logs/tree/main/guide/bec3ff7e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bec3ff7e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bec3ff7e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bec3ff7e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bec3ff7e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bec3ff7e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bec3ff7e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
