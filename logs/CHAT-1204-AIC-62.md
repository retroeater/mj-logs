# CHAT-1204-AIC-62

- 着手日時: 2026-12-04
- 対象issue: #654
- ブランチ: work/1204-aic
- 着手時HEAD: fa2dd83ed

## 指示

【Claude作成】Claude Code 向け指示：AI 検索のテストで決め打ちした最新の期（week3.test.mjs:111 の WRC-R の 7 など）を、データから読む形にそろえる Chat-Ref: CHAT-1204-AIC-62 マージ: 承認済み（チャットで、2026-12-04、平野さん。テストだけの変更で、`node --test 'workers/ask/test/*.test.mjs'` の全件が通ることが条件）。`workers/ask/src/` と `workers/ask/data*.json` は変えない 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜61 で使用。AIC-17・24・31 は欠番）。

目的
`workers/ask/test/week3.test.mjs:111` が、cloudflare の今の形で落ちている。テストが WRC-R の最新の期を 7 と決め打ちしていて、データが 8 に進んだため（2026-12-03 の作り直し e7410ae9d の後から）。データが進むたびにテストが落ちてほかのチャットのマージを止めないよう、最新の期をデータから読む形にする。
決定（2026-12-04、平野さん）

* 決め打ちの値を直すのでなく、最新の期（・年度）をデータから読む形にする。同じ決め打ちがほかのテストにもあれば、同じ形にそろえる
* テストだけを変える。マージは冒頭の「マージ:」の行の条件で承認

前提（チャット側。平野さんの決定ではない）

* 見つけたのは CHAT-1204-PRP-58 のテストの実行（PRP のチャットからの伝言）。PRP は AIC が直すまで、マージの条件に「このテスト1件の失敗は除く」と書いている
* データの進みで落ちうるのは、最新の期・年度・出場の数・順位・人数などの、データから決まる値をテストが数で持っている所（要確認）。手で作ったデータ（テストの中で組み立てたもの）を使うテストは対象外
* 直す範囲は、データの進みで落ちる決め打ちに限る。テストが確かめている中身（答えの形・事実の照合）は変えない

手順

1. 洗う: `node --test 'workers/ask/test/*.test.mjs'` を cloudflare の今の形で流し、落ちるテストを全件書く。`workers/ask/test/` で、生成物の `workers/ask/data*.json` を読んで最新の期・年度などの値を数で持っている所を `git grep` で洗い、ファイル・行・値・データの今の値を表にする
2. 直す: 表の所を、データから最新の期・年度を読んで期待値を作る形にする（読み方の小さな関数を1つにまとめてよい）。week3.test.mjs:111 が通り、ほかが落ちないことを確かめる。データを1期進めた写し（テストの中で最新の期を1つ足したもの）でも通ることを1本で確かめる。`node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` を通す。自己レビュー（docs/notes/self-review.md）を受ける
3. マージと記録: cloudflare へマージする。docs/notes/ask-worker.md の該当の節（無ければ「運用の学び」）に「テストは最新の期・年度をデータから読む。数で持たない」を1行足し、docs/decisions/operations.md に「2026-12-04（CHAT-1204-AIC-62）」として上の決定を書く（追記先の今の内容を読んでから）。#654 に結果をコメントする（本文・状態・ラベルは変えない）

止まる条件

* 手順1で、データの進みでない理由で落ちるテストがある（直さずに、表に書いて報告する）
* 直すために `workers/ask/src/` か `workers/ask/data*.json` を変える必要がある
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧。PRP の work/1101-prp-pub を含む）が同じテストのファイルを変えている、または取り込みで衝突する（別のファイルの変更では止まらず、ログに書く）
* 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* 2回目のレビューの後に直した（マージせず判断待ち、docs/notes/self-review.md「収束」）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-AIC-62.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fa2dd83e）: https://github.com/retroeater/mj-logs/tree/main/guide/fa2dd83e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fa2dd83e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md
