# CHAT-1204-AIC-63

- 着手日時: 2026-12-04
- 対象issue: #654
- ブランチ: work/1204-aic
- 着手時HEAD: 42671ec31

## 指示

【Claude作成】Claude Code 向け指示：特定の選手の答えの文を数で持つテストを、データが進まない選手・期（と作りのデータ tiny）に置き換える（CHAT-1204-AIC-62 の続き） Chat-Ref: CHAT-1204-AIC-63 マージ: 承認済み（チャットで、2026-12-04、平野さん。テストだけの変更で、`node --test 'workers/ask/test/*.test.mjs'` の全件が通ることが条件）。`workers/ask/src/` と `workers/ask/data*.json` は変えない 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜62 で使用。AIC-17・24・31 は欠番）。

目的
CHAT-1204-AIC-62 で、特定の選手の答えの文（出場の数・直近の期・期の並び）を数で持つテストが残った（AIC-62 のログ `## 経過` の「直していない」の表）。鳳凰戦の第43期後期や WRC-R の第8期の成績が入ると落ちて、ほかのチャットのマージを止めうる。事実を照らし合わせる力は残したまま、データの進みで落ちない形にする。
決定（2026-12-04、平野さん）

* 期待値をデータの進みに合わせて毎回直す形と、期待値をデータから計算して作る形（プログラムの計算をなぞるので誤りを見つけられない）は採らない
* データが進まない選手・期に置き換える。期で絞った問い（例「第40期の成績は？」）か、成績が今後増えない選手を使う。合う選手・期が無い形は、テストの中で作ったデータ（tiny）で確かめる
* テストだけを変える。マージは冒頭の「マージ:」の行の条件で承認

前提（チャット側。平野さんの決定ではない）

* 対象は AIC-62 のログの表の player・redo・count・retry・all・context・values・saikyo・week3・wrcr の各行（要確認。手順1で洗い直す）
* 「成績が今後増えない選手」は、どの大会でも最新の期・年度に出ていない選手のうち、名簿で在籍していない選手を目安にする（要確認。選び方と理由をログに書く）。在籍者は、期で絞った問いを使う
* 最初の文の「直近の期」は、期で絞らない問いでしか出ない見込み（要確認）。その形は、成績が今後増えない選手か tiny で確かめる
* テストが確かめている中身（答えの形・事実の照合・言い直しの検査）は弱めない。置き換えの前後で、同じ検査の数を表にする

手順

1. 洗う: AIC-62 のログの表の行と、`workers/ask/test/` で実データの選手名と数（出場の数・期・年度・順位）を一緒に持つ所を `git grep` で洗い、ファイル・行・選手・確かめている中身・データが進むと変わる値を表にする
2. 置き換える: 表の各行を、決定のとおり、期で絞った問い・成績が今後増えない選手・tiny のどれかに置き換える（どれにしたかを表に書く）。置き換えた後、データを1期進めた写し（AIC-62 の week3 の `advanced()` と同じ考え方で、在籍者のどれかに最新+1 の行を足したもの）でも通ることを確かめる。`node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` を通す。自己レビュー（docs/notes/self-review.md）を受ける
3. マージと記録: cloudflare へマージする。AIC-62 のログの状態の末尾に `/ 続き: CHAT-1204-AIC-63` を足す。docs/notes/ask-worker.md の AIC-62 で足した1行（テストは最新の期をデータから読む）の隣に「選手の答えの文を確かめるテストは、期で絞った問い・成績が今後増えない選手・tiny を使う」を足し、docs/decisions/operations.md に「2026-12-04（CHAT-1204-AIC-63）」として上の決定を書く（追記先の今の内容を読んでから）。#654 に結果をコメントする（本文・状態・ラベルは変えない）

止まる条件

* 手順1で、データの進みでない理由で落ちるテストがある（直さずに、表に書いて報告する）
* 置き換えると、確かめている中身が弱まる行がある（その行は置き換えずに、理由を「判断が必要なこと」に書く。ほかの行は進めてよい）
* 直すために `workers/ask/src/` か `workers/ask/data*.json` を変える必要がある
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧。PRP の work/1101-prp-pub を含む）が同じテストのファイルを変えている、または取り込みで衝突する（別のファイルの変更では止まらず、ログに書く）
* 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* 2回目のレビューの後に直した（マージせず判断待ち、docs/notes/self-review.md「収束」）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-AIC-63.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 42671ec3）: https://github.com/retroeater/mj-logs/tree/main/guide/42671ec3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md
