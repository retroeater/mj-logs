# CHAT-1204-AIC-66

- 着手日時: 2026-12-04
- 対象issue: #654
- ブランチ: work/1204-aic
- 着手時HEAD: 1f1341bb5

## 指示

【Claude作成】Claude Code 向け指示：AIC-65 の直しのうち、選手名を含まない問いの行を実データに戻し、cross.test の `past` をそろえてマージする（CHAT-1204-AIC-65 の続き）
Chat-Ref: CHAT-1204-AIC-66
マージ: 承認済み（チャットで、2026-12-04、平野さん。テストだけの変更で、`node --test 'workers/ask/test/*.test.mjs'` の全件が通ることが条件）。`workers/ask/src/` と `workers/ask/data*.json` は変えない
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-aic を使う。このブランチには CHAT-1204-AIC-65 の未マージの直しがあり、それを続けて使う（origin/cloudflare から作り直さない）。未マージの差分が AIC-65 のログ・#654 の記録と `workers/ask/test/` だけであることを確かめ、それ以外の差分があれば止まる。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない。手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。識別子 `AIC` はこのチャットの系列（AIC-01〜65 で使用。AIC-17・24・31 は欠番）。

## 目的
CHAT-1204-AIC-65 は、all.test.mjs「大会の選び方」の選手名を含まない問いまで、固めたデータ（frozen）の写しで回す形にしてしまい、検査が弱まったため判断待ちで止まった。その行を実データに戻し、レビューの軽微な指摘も直してマージする。

### 決定（2026-12-04、平野さん）
- all.test.mjs「大会の選び方」の選手名を含まない問い（`WRCーRの優勝者は？`・`WRC Rの優勝者は？`・7問のループ。AIC-65 のログの「判断が必要なこと」）は、実データ（deps0）に戻す。選手名の行と context の行は写しのまま
- レビュー2回目の軽微2（cross.test の `past` の形がそろっていない）も直す
- マージは冒頭の「マージ:」の行の条件で承認

### 前提（チャット側。平野さんの決定ではない）
- 選手名を含まない問いは特定の選手の数を持たないので、実データに戻してもデータの進みでは落ちない見込み（要確認）。名簿に新しい名前が増えたとき、普通の語が選手名に当たる誤りを拾う役を残すために戻す
- AIC-65 のログの状態の末尾に ` / 続き: CHAT-1204-AIC-66` を足す

## 手順
1. 戻す: AIC-65 のログの「判断が必要なこと」の行を実データ（deps0）に戻し、cross.test の `past` の形をそろえる。置き換えの前後の検査の数の表（AIC-65 のログ）を、戻した後の数で更新する
2. 確かめる: 佐々木寿人に WRC-R の行を1つ足した写しでも通ることを、もう一度確かめる。`node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` を通す。自己レビュー（docs/notes/self-review.md）を受ける
3. マージと記録: cloudflare へマージする（AIC-65 の直しを含む）。docs/decisions/operations.md の AIC-65 の節に、上の決定と結果を足す（今の内容を読んでから）。#654 に結果をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 作業ブランチの未マージの差分に、AIC-65 のログ・#654 の記録と `workers/ask/test/` 以外の変更がある
- 戻した行が、実データで落ちる（直さずに表に書いて報告する）
- 直すために `workers/ask/src/` か `workers/ask/data*.json` を変える必要がある
- 取り込みで生成物でない文書が衝突した。ただし、両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- 2回目のレビューの後に直した（マージせず判断待ち、docs/notes/self-review.md「収束」）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-AIC-66.md?v=<SHA> だけ）で書く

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
