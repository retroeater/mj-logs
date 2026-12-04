# CHAT-1204-AIC-65

- 着手日時: 2026-12-04
- 対象issue: #654
- ブランチ: work/1204-aic
- 着手時HEAD: 095539136

## 指示

【Claude作成】Claude Code 向け指示：佐々木寿人の「記録のある大会の並び」を実データで持つテスト（context・all）を、データが進んでも落ちない形に置き換える（CHAT-1204-AIC-64 の続き）
Chat-Ref: CHAT-1204-AIC-65
マージ: 承認済み（チャットで、2026-12-04、平野さん「すぐ直す」。AIC-62〜64 と同じく、テストだけの変更で `node --test 'workers/ask/test/*.test.mjs'` の全件が通ることが条件）。`workers/ask/src/` と `workers/ask/data*.json` は変えない
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-aic を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-aic origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜64 で使用。AIC-17・24・31 は欠番）。

## 目的
CHAT-1204-AIC-64 の「判断が必要なこと」の2つ目。context.test・all.test が、佐々木寿人の記録のある大会の並び（鳳凰戦・WRC・最強戦）を実データのまま持っていて、寿人さんが WRC-R に出ると並びが変わって落ちる。ほかのチャットのマージを止めないよう、今のうちに直す。

### 決定（2026-12-04、平野さん）
- 次の指示を待たず、すぐ直す。テストだけを変える。マージは冒頭の「マージ:」の行の条件で承認

### 前提（チャット側。平野さんの決定ではない）
- 直し方は AIC-63・64 と同じ考え方（テストの中で固めたデータ〈frozen〉か、成績が今後増えない選手・期で絞った問い）。データから期待値を計算して作る形（プログラムの計算をなぞる）は採らない（2026-12-04 の AIC-63 の決定）
- 同じ型（実データの選手の「記録のある大会の並び・数」を持つ所）がほかのテストにもあれば、同じ指示で置き換えてよい
- テストが確かめている中身（大会の並べ方・欄の出し方）は弱めない。置き換えの前後で、同じ検査の数を表にする

## 手順
1. 洗う: context.test・all.test の該当の所と、`workers/ask/test/` で実データの選手の「記録のある大会の並び・数」を持つ所を `git grep` で洗い、ファイル・行・選手・確かめている中身を表にする
2. 置き換える: 前提のとおり置き換える。置き換えた後、佐々木寿人に WRC-R の行を1つ足した写しでも通ることを確かめる。`node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` を通す。自己レビュー（docs/notes/self-review.md）を受ける
3. マージと記録: cloudflare へマージする。AIC-64 のログの状態の末尾に ` / 続き: CHAT-1204-AIC-65` を足す。docs/decisions/operations.md に「2026-12-04（CHAT-1204-AIC-65）」として上の決定を書く（今の内容を読んでから）。#654 に結果をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 置き換えると、確かめている中身が弱まる行がある（その行は置き換えずに、理由を「判断が必要なこと」に書く。ほかの行は進めてよい）
- 直すために `workers/ask/src/` か `workers/ask/data*.json` を変える必要がある
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧）が同じテストのファイルを変えている、または取り込みで衝突する（別のファイルの変更では止まらず、ログに書く）
- 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- 2回目のレビューの後に直した（マージせず判断待ち、docs/notes/self-review.md「収束」）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-AIC-65.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 09553913）: https://github.com/retroeater/mj-logs/tree/main/guide/09553913

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/09553913/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md
