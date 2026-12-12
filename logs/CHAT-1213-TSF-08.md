# CHAT-1213-TSF-08

- 着手日時: 2026-12-13
- 対象issue: #734
- ブランチ: work/1213-tsf
- 着手時HEAD: 36601334fd

## 指示

【Claude作成】Claude Code 向け指示：title/ の検索で、タイトル戦名に当たったときの「〜の歴代優勝者」を、放送対局 live/ のタイトル戦の候補の行と同じ形にする（プレビューで止まる） Chat-Ref: CHAT-1213-TSF-08 マージ: 判断待ちで止まる 作業ブランチ: クラウドセッションで実行する。work/1213-tsf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1213-tsf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-tsf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
title/ の入口で「W」などと打つと、検索結果の上に「WRCリーグの歴代優勝者」のような下線付きのリンクが並ぶ。これを、live/ の検索欄でタイトル戦名に当たったときに出る行（「タイトル戦　桜蕾戦　82件」の形、#751）と同じ形にする。
決定（2026-12-13、平野さん）

* タイトル戦名に当たったときの表示は、放送対局（live/）の行と同じ形にする（00:35）
* title/ では右端を「件」でなく「N期」にし、押すとその大会のページ（歴代優勝者）へ移る（00:37）
* live/ の行の部品を title.js に写さず、同じ CSS のクラスと関数を使う。共通にするのが難しければ、title/ のこの行を、候補の部品を1つにまとめる #752（系列 SUG）の対象に足してもらう（00:37）
* マージはプレビューを見てから決める（00:41）

前提（チャット側。平野さんの決定ではない）

* live/ のタイトル戦の候補の行は #751（CHAT-1211-LVP-108〜）で入った（cloudflare に入っているかは（要確認））。平野さんが live/ で「桜蕾」と打ったときの行を見ている
* #752（SUG）が候補の部品をまとめる作業をしている。CHAT-1212-SUG-02 は判断待ちで、未マージの作業ブランチがある見込み（（要確認））
* 「N期」は、その大会の決勝の期の数（title/ の大会ページに並ぶ期の数）の見込み（（要確認）。違う数え方しか無ければ報告に書く）
* 選手の行・上限50人・「もっと見る」・絞り込みとの組み合わせ（TSF-01〜07 で入れた動き）は変えない。大会の行にも、今のリンクと同じ絞り込みの扱い（タイトル戦で絞っていればその大会だけ）を保つ
* 「共通にするのが難しい」とは、live/ の部品を使うために live/ の見た目・動きを変える必要があるとき、または SUG の未マージの作業ブランチと同じ関数・規則を変えることになるときとする（チャット側の案）

手順

1. 今の作りを確かめる。title.js の「〜の歴代優勝者」を出す箇所と、live/ のタイトル戦の候補の行（live.js と CSS のクラス）を読み、#751 の行が cloudflare に入っているかを確かめる（入っていなければ止まる）。`git branch -r --no-merged origin/cloudflare` で、title.js・live.js・候補の行の CSS（SUG の作業ブランチを含む）の同じ関数・規則を変えている未マージの work/ ブランチがないかを見る。「N期」に使える数が search.json などにあるかを確かめる。
2. 作る。live/ の行と同じクラス・関数を使って、title/ の大会の行（左に「タイトル戦」、中に大会名、右に「N期」、押すと大会ページ）を出す。live/ と共通にできないと分かったら、title/ には手を入れずに止まり、その理由と、#752 に足すときに伝える内容を「判断が必要なこと」に書く。テストを足し（大会の行の数・N期・リンク先・絞り込みとの組み合わせ）、確かめる対象を外すと落ちることを確かめる。docs/decisions/title.md に今日の決定を、docs/notes/title-pages.md に仕様を書く。
3. 確かめる。プレビューで次を確かめ、撮った幅とページを報告に書く：「W」「リ」「鳳凰」「おう」と打ったときの大会の行（数・N期・押した先）と、直す前のリンクとの数の一致の表／タイトル戦で絞ったときの大会の行／live/ の「桜蕾」「おう」の行が直す前と同じに見えること（スクリーンショットで並べる）／360px で行が折り返さないこと。iPhone で平野さんに見てもらうページ（プレビュー）と操作を「判断が必要なこと」に書く。#734 に着手中と判断待ちのコメントを書く（本文・状態・ラベルは変えない）。

止まる条件

* 手順1の前提が食い違う（#751 の行が cloudflare に無い、など）
* 未マージの work/ ブランチ（SUG の作業ブランチを含む）が、title.js・live.js・候補の行の CSS の同じ関数・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* live/ と共通にするために、live/ の見た目・動きを変える必要が出た
* 差分が title/ の入口の動き（title.js・その CSS）・live/ と共通の部品（関数・CSS のクラスを共有するために要る最小の変更）・テスト・docs（docs/decisions/ を含む）の外に出る必要がある
* 選手の行・上限・「もっと見る」・絞り込みの動きが TSF-07 の版と1件でも違う
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TSF-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミット・ログなし。TSF は既存の系列。#734 は open。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はある
- 作業ブランチ: `git fetch --prune origin`。work/1213-tsf はローカル・リモートとも無かったので `git checkout -b work/1213-tsf origin/cloudflare`（36601334fd）
- #734 に着手中のコメント（https://github.com/retroeater/mj/issues/734#issuecomment-7654811280）

### 手順1: 今の作り
- title.js の「〜の歴代優勝者」: `applyFilter` の中で、大会名（`data.taikai` の key）に全部の語が含まれ、タイトル戦で絞っていればその大会だけのとき、`ul.mj-title-results-taikai` に `li > a`（文「<大会名>の歴代優勝者」、href は大会ページ）を足す。CSS は style.css の `.mj-title-results-taikai`・`.mj-title-results-taikai a`（下線のリンク）
- live/ のタイトル戦の候補の行（#751）: cloudflare に入っている（assets/live.js 先頭の注釈「人名の候補の上にタイトル戦の候補を出し…（#751、2026-12-11 の決定）」、`suggestTaikai`・`suggestCounts`・`suggestAll`）。行は `bindSuggest()` の中の `show()` が組み立てる: `ul#live_suggest.mj-houou-suggest.mj-live-suggest`（listbox）に `li.mj-houou-suggest-item`（`role="option"`・`id="live_option_<i>"`・`aria-selected`・mousedown で欄のフォーカスを保つ・click で `choose()`）、中は `span.mj-log-suggest-kind`（「タイトル戦」）・`span.mj-houou-suggest-name`（大会名）・`span.mj-log-suggest-count`（「82件」）。span は `show()` の外から呼べない閉包の中の `span()` で作り、行を組む関数は無い（`show()` の forEach の中に直に書いてある）。種類の幅は `.mj-live-suggest .mj-log-suggest-kind { width: 5.5em }`（live/ だけの規則。共通の `.mj-log-suggest-kind` は 4.5em で、13px の「タイトル戦」5字は入らない）
- 「N期」: title/search.json の `m`（期）の4つ目が `t`（大会）の番号なので、大会ごとの期の数を数えられる。21大会すべてで、大会ページ（title/<大会>/index.html）の期へのリンクの数と一致した（鳳凰戦42・十段戦43・王位戦51・麻雀マスターズ34・麻雀グランプリMAX16 など）→ 前提どおり
- 未マージの work/ ブランチ:
  - work/1212-sug（CHAT-1212-SUG-02、判断待ち）: assets/suggest.js（候補の共通部品 `mjSuggest.bind`）を新しく作り、league.js・saikyo.js を移している。live.js・title.js・style.css は変えていない。ただし同じブランチの docs/decisions/site-review.md（2026-12-12、SUG-02）の判断9で「段3（live/・title/）」を移すと決めてあり、判断1・7と docs/notes/static-generation.md「候補の部品(assets/suggest.js)」で「行の中身（draw）はページが決める（CSS は `.mj-houou-suggest*` のまま）」としている。scripts/tests/test_suggest_component.py は live.js・title.js を「未移行」の許可リストに入れている
  - work/1212-srv（CHAT-1212-SRV-44、判断待ち）: assets/title.js の別の箇所（入口の閉包の末尾に、bfcache で戻ったときに欄へ語を入れ直す pageshow を足す）と assets/log.js。大会の行を出す `applyFilter` は変えていない → 止まる条件には当たらない（同じファイルの別の箇所）
  - work/1204-prp-nenpyo: style.css の年表の節だけ（候補の行の規則ではない）

### 手順2: 共通にできるかの判断 → できないと判断して止めた（title/ には手を入れていない）
決定は「live/ の行の部品を title.js に写さず、同じ CSS のクラスと関数を使う。共通にするのが難しければ、title/ のこの行を #752 の対象に足してもらう」。
- CSS のクラスは共通にできる: title/ の大会の行に `.mj-houou-suggest`（面）・`.mj-houou-suggest-item`（行）・`.mj-log-suggest-kind`・`.mj-houou-suggest-name`・`.mj-log-suggest-count` を付ければ同じ形になる（行をリンクにするための下線・色の打ち消しと、種類の幅 5.5em を title/ にも効かせる規則は足す必要がある。live/ の見た目は変わらない）
- 関数は共通にできない: live/ には行を組む関数が無く、`bindSuggest()` の `show()` の中に直に書いてある。共通にするには、その `show()` から行を組む部分を外へ出し、live/ と title/ の両方が読む新しい JS に置き、live/ の生成（generate_live_pages.py）で読み込みを足し、live/ を作り直す必要がある。これは
  1. SUG が段3で live/ と title/ を `assets/suggest.js` へ移すときに書き換える `bindSuggest()` を、先に別の形で変える（SUG の判断9。同じ関数を変えることになる）
  2. SUG の設計（行の中身はページの `draw` が描く・CSS は `.mj-houou-suggest*` のまま）と別に、候補の行を組む共通の部品をもう1つ作る（#752 の「候補の部品を1つにまとめる」と重なる）
  
  ので、チャット側の案の「SUG の…同じ関数・規則を変えることになるとき」に当たると見た（今の work/1212-sug は live.js を変えていないが、段3の対象）。また title/ の大会の行はページを移るリンクの並びで、候補（combobox の option）ではないので、SUG の `mjSuggest.bind` の対象の形そのものではない
- 行を組む数行を title.js に書けば同じ見た目にはなるが、決定の「title.js に写さず」に反するので行わない
- #734 に判断待ちのコメント（https://github.com/retroeater/mj/issues/734#issuecomment-7654862390）。差がログと決定だけなので、この最後のログと決定を cloudflare へも入れる（docs/notes/branch-operations.md「マージしない指示のログ」）

## 報告

- 状態: 判断待ち / 続き: CHAT-1213-TSF-09
- ブランチ: work/1213-tsf
- ログ: https://github.com/retroeater/mj/blob/work/1213-tsf/docs/logs/CHAT-1213-TSF-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-tsf
- 確認用URL: なし（コードを変えていない）
- マージ: 未（成果物なし。ログと決定だけを cloudflare へ入れた）
- issue: #734
- 判断が必要なこと:
  - live/ の行と「同じ関数」を使う形にできないと判断して止めた（理由は `## 経過` の手順2）。決定どおり、title/ の大会の行を #752（SUG）の対象に足してもらうか
  - #752 に足すときに伝える内容（案）: ① title/ の入口の検索で、大会名に当たったときに検索結果の上に出す行（今は `ul.mj-title-results-taikai > li > a`「<大会名>の歴代優勝者」）を、live/ のタイトル戦の候補の行（`li.mj-houou-suggest-item` に `.mj-log-suggest-kind`「タイトル戦」・`.mj-houou-suggest-name`・`.mj-log-suggest-count`）と同じ形・同じ関数で描く（2026-12-13 の決定） ② 右端は「件」でなく「N期」（その大会の期の数。title/search.json の `m` の4つ目〈大会の番号〉で数えられ、21大会すべてで大会ページの期の数と一致する）、押すと大会ページへ移る（リンク） ③ タイトル戦で絞っていればその大会の行だけ（今の動き） ④ この行は候補（combobox の option）ではなくページを移るリンクの並びで、選手の行・上限50人・「もっと見る」とは別。live/ の行を組む部分は今 `bindSuggest()` の `show()` の中に直にあり、関数になっていない ⑤ 種類の幅 5.5em は今 `.mj-live-suggest` にだけ効く
  - 段3（live/・title/ を部品に移す段）の中で行うか、その前に「行を組む関数」だけを先に切り出すか（後者なら、TSF 側で live.js の `show()` から切り出してよいかの判断が要る）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4dca7c9e）: https://github.com/retroeater/mj-logs/tree/main/guide/4dca7c9e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4dca7c9e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md
