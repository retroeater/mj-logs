# CHAT-1212-TOP-73

- 着手日時: 2026-12-12
- 対象issue: #756
- ブランチ: work/1212-top-3
- 着手時HEAD: 297adec736

## 指示

【Claude作成】Claude Code 向け指示：TOP-72 の続き（top.js の写真の処理を fake_dom.js で検査し、条件を満たせばマージする） Chat-Ref: CHAT-1212-TOP-73 マージ: 承認済み（チャットで） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-top-3 の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1212-top-3 を続けて使う（CHAT-1212-TOP-72 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1212-TOP-72 の判断待ち（レビューの要修正）への回答を入れ、work/1212-top-3 をマージする。
決定（2026-12-12、平野さん）

* 2026-12-11 の「top.js の DOM の動きは検査で固めない（jsdom の依存を足さない。案A）」を見直す。置き換え: 依存なしの `scripts/tests/js/fake_dom.js` があるので、top.js の DOM の動きも fake_dom.js で検査してよい（その決定の理由だった「新しい依存」が要らないため。23:46、案A）
* 今回は、TOP-72 で足した top.js の写真の処理を fake_dom.js で検査する（TOP-72 の報告の直し方 (B)）。ⓘ と道場部ゲストの「もっと見る」の検査は #756 に足して後で行う
* マージ: TOP-72 の承認（2026-12-12 23:10、条件つき）のまま。下の「止まる条件」をすべて満たせば cloudflare へマージしてよい

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: TOP-72 のレビューの提案 (2)（top.js の写しの値の検査を test_x_images.py の `LeagueJsSrcsetTest` に移す）と (3)（古い docstring 2つを直す）もこの指示で直す。(1) は上の決定で入る
* この指示で足す差分は `scripts/tests/` の下と、コメント・docstring の行だけの見込み（要確認）。それを超えて本体のコードを変える必要が出たら止まる

手順

1. 前の指示のログ（docs/logs/CHAT-1212-TOP-72.md）の `## 報告` の状態の末尾に `/ 続き: CHAT-1212-TOP-73` を足す。`git branch -r --no-merged origin/cloudflare` で、TOP-72 で変えたファイルと `scripts/tests/js/` の同じ関数・行を変えている未マージの work/ が無いか確かめる。origin/cloudflare を取り込む
2. 上の決定と前提のとおり直す: `scripts/tests/js/` に top.js の写真の処理の検査を足す（1x・2x が先に失敗した、後から来た 2x の失敗、2x と 1x の両方の失敗。順位表の `photo_srcset.test.js` と同じ形）。足した検査は、確かめる対象（error の listener を先に付けること等）を外すと落ちることを確かめる。`test_photos_use_srcset_and_retry` の誤ったコメントと文字列の検査を、この検査に置き換える。提案 (2)・(3) を直す。#756 に「ⓘ と道場部ゲストの『もっと見る』を fake_dom.js で検査する」を足す（本文の箇条かコメント）
3. 確かめてマージする: (a) `python3 -m unittest discover -s scripts/tests` と `workers/` 以外の JS の検査（`scripts/tests/js/` の回し方は docs/notes/github-actions.md「共通の部品」など、実物に従う）がすべて通る (b) `top_page` を作業ブランチで再生成し、origin/cloudflare の `index.html` との差分が srcset の追加と、その日の毎朝の再生成で入る分だけ (c) この指示の差分を新しい文脈のサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら直さずに止まる。すべて満たしたら CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりマージし、本番の `index.html` の写真に srcset があることを確かめる

止まる条件

* 未マージの work/ ブランチが〈上の手順1のファイル〉の同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* この指示の差分が `scripts/tests/` の下とコメント・docstring の行の外に出る（本体のコードを変える必要が出た）
* 3 の (a)〜(c) のどれかを満たさない（マージしない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-TOP-73.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fe0d53a）: https://github.com/retroeater/mj-logs/tree/main/guide/2fe0d53a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fe0d53a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fe0d53a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fe0d53a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fe0d53a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fe0d53a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fe0d53a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dd31f346.md
