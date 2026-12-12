# CHAT-1213-TOP-75

- 着手日時: 2026-12-13
- 対象issue: #756
- ブランチ: work/1213-top
- 着手時HEAD: 3e77613089

## 指示

【Claude作成】Claude Code 向け指示：#756 の検査を足す（ⓘ と道場部ゲストの「もっと見る」を fake_dom.js で検査・小さい検査の穴）と、本文の古い決定の直し Chat-Ref: CHAT-1213-TOP-75 マージ: 承認済み（条件つき）。差分が scripts/tests/ の下（とログ・決定）だけの指示のため（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の 2026-12-08 の例外）。下の「止まる条件」に1つでも当たればマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。work/1213-top は CHAT-1213-TOP-74 で使いマージ済み（要確認） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#756（サイトのトップの記事・道場部ゲストの検査と書き方の提案）のうち、検査だけで済む項目を片付ける。top.js の ⓘ と道場部ゲストの「もっと見る」の DOM の動きを fake_dom.js で検査し、ソースの文字列で固めている検査（項目 8）を置き換える。あわせて #756 の本文に残っている古い決定の記述を直す。
決定（2026-12-13、平野さん）

* #756 に今すぐ着手する
* 以前の決定（docs/decisions/top.md）:
   * 2026-12-12（CHAT-1212-TOP-73）の節: top.js の DOM の動きは fake_dom.js で検査してよい（2026-12-11 の「検査で固めない〈jsdom を足さない〉」を置き換えた）。ⓘ と道場部ゲストの「もっと見る」の検査は #756 に足して後で行う
   * 2026-12-11（CHAT-1211-TOP-68・69）の節と 2026-12-12（CHAT-1212-TOP-71）の節: ⓘ と道場部ゲストの「もっと見る」の決まった動き（検査で固める対象。中身は docs/notes/top-page.md「お気に入りの予定」「道場部ゲスト」「もっと見る」）

前提（チャット側。平野さんの決定ではない）

* 未マージの work/ との重なり（2026-12-13 01:15 ごろ、チャット側が REST の compare で確かめた）: `scripts/tests/js/fake_dom.js` を work/1212-srv（CHAT-1212-SRV-44、判断待ち）が変えている（`stub()` の追加、`element()` の `querySelector`、`installPage()` の引数 `stubMissing`・`getElementById`・`querySelector`、`window` の `addEventListener`・`fire`）。`assets/top.js`・`scripts/tests/test_top_page.py`・`scripts/tests/js/top_photo.test.js`・`scripts/tests/test_pro_articles.py` を変えている未マージのブランチは無かった。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直す
* チャット側の判断: 範囲は「検査だけ」の項目にした。#756 の項目 1・2・8・9 と、#756 のコメント（CHAT-1212-TOP-73 のレビューの提案）の 1。本体のコードを変える項目 3・4・5・7、CSS を検査する項目 6、コメントの 2・3 は今回は入れない（#756 に残す）
* チャット側の判断: fake_dom.js は、`replaceWith` が文字列を受けるようにする変更だけを許す（#756 の項目 9 に書かれた手当て）。work/1212-srv が変えている上の箇所には触れない。触れる必要が出たら、fake_dom.js は変えずに検査の側で差し替える
* #756 の項目 8 の本文の括弧書き「（top.js の DOM の動きを検査で固めない〈jsdom を足さない〉2026-12-11 の決定の代わり。同じファイルに前例あり）」は、2026-12-12 に置き換わった決定を指している（要確認。本文は REST で読む）
* 項目 8 の対象は、`scripts/tests/test_top_page.py` の `test_day_label_shown_for_today_next_or_later` の末尾にある、top.js のソースの文字列を `assertIn` する2行（`const kind = …` と `const nextKey = …`）の見込み（要確認）
* 検査の形は `scripts/tests/js/top_photo.test.js` にそろえる（top.js を `require` で読み込み直す・`test.mock.timers`・`installPage`）。`window.localStorage` は検査の側で置く（#756 の項目 9）

手順

1. #756 の状態（Open）・本文・コメント、着手中のコメントが無いかを REST で確かめる。`assets/top.js` の ⓘ（お気に入りの予定の見出し、`plainFavoritesHeading()` ほか）と道場部ゲスト（`setupDays()`・`nextDayKeys()`・`laterDayKeys()`・`dayLabelShown()`・`#top_status` の読み上げ）を、関数のコメントも含めて読み、docs/notes/top-page.md と docs/decisions/top.md の上の節と照らす。前提が食い違えば止まる。#756 の本文の項目 8 の括弧書きを、2026-12-12（CHAT-1212-TOP-73）に置き換えた決定（fake_dom.js で検査してよい。この指示で検査を置き換えた）に合わせて直す。ほかの項目の文面は変えない
2. fake_dom.js で top.js の DOM の動きを検査する（新しいファイルを `scripts/tests/js/` に置く。名前は Code が決める）:
   * (a) お気に入りが0人のとき: 見出しの ⓘ を押すと説明の1行が開き（`aria-expanded`・表示・文言）、もう一度押すと閉じる。1人以上のとき: ⓘ が外れて見出しの字だけになる
   * (b) 道場部ゲスト: 今日と次回の日だけを出す。今日が0人の日は次回の小見出しから始める。「もっと見る」を押すごとに、次回より後のゲストのいる日を3日ずつ足す。足した日の小見出しは日付だけで、「次回 · 」はすぐ次の1日だけ。足す日が尽きたらボタンが消える。押したあと、開いた最初の行にフォーカスが移り、`#top_status` が読み上げられる
   * (c) (a)(b) の検査が効くことを、対象の top.js の行を一時的に変える（例: 「次回 · 」を出す条件・3日ずつの数・ⓘ を外す処理）と落ちることで確かめる。変えた箇所と落ちたことをログの `## 経過` に書き、変えた top.js はコミットしない
   * (d) (b) で同じ動きを固めたあと、項目 8 のソースの文字列の `assertIn` を外す。外す前後でテストがすべて通ることを確かめる
3. 小さい検査の穴を埋める: #756 の項目 1（`scripts/tests/test_pro_articles.py` の、同じ URL の警告の検査に2行の場合を足す）・項目 2（`scripts/tests/test_top_page.py` の `load()` を通る検査に、トップが記事の行の警告を出さないことの確かめを足す）・#756 のコメントの 1（`top_photo.test.js` に、srcset が無く currentSrc が src と違うときに `retryWithoutSrcset()` が偽を返す1件を足す）。それぞれ、確かめる対象を外すと落ちることを確かめる。最後に #756 へ、済んだ項目（1・2・8・9 とコメントの 1）と残った項目（3〜7 とコメントの 2・3）をコメントする（本文の項目の文面は手順1の直しのほかは変えない。issue は閉じない）

止まる条件

* 前提が食い違う（#756 が Open でない、他セッションの着手中コメントがある、項目 8 の対象が見込みと違う 等）
* 差分が scripts/tests/ の下・コメントの行・docs/logs・docs/decisions の外に及ぶ、または本体のコード（assets/・scripts/ の生成スクリプト・生成物）を変える必要が出た: マージせずに止まる
* `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
* 足した検査が、確かめる対象を外しても通る（効いていない）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。fake_dom.js は前提のとおり work/1212-srv の箇所に触れない。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-75.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3e776130）: https://github.com/retroeater/mj-logs/tree/main/guide/3e776130

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3e776130/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3e776130/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3e776130/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3e776130/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3e776130/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3e776130/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8e08a9fa.md
