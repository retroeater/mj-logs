# CHAT-1222-SNR-16

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1222-snr-check
- 着手時HEAD: 152d5b5984

## 指示

【Claude作成】Claude Code 向け指示：【6】の見出しが違うときに値を出さないようにし、sync の取得日の形と日付の範囲を確かめる（CHAT-1222-SNR-15 の続き。X API は呼ばず、シートにも書かない）

Chat-Ref: CHAT-1222-SNR-16

マージ: 承認済み（チャットで。条件は「止まる条件」）

貼る時機: いつでも（CHAT-1222-SNR-15 の判断待ちの後。SNR-15 と同じセッションでよい。2027-02-01 02:00 JST の月次より前にマージが済む必要がある）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-check の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-snr-check を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
【6】X数値の履歴の止まる確かめで、X の数値・名前・ID が実行のログや公開のログに出ないようにし、崩れた日付で月を誤って比べないようにする。

### 決定（2026-12-22、平野さん。CHAT-1222-SNR-15 の判断待ちへの回答）
- 【6】の見出しが違うときに止める文は、1行目の値をそのまま出さず、取得日と同じく形だけを出す（理由: 見出しの行に人の行が来ると、名前・数値 ID・数が実行のログと公開の mj-logs に出る。X の規約〈Restricted uses「Redistribution of X content」〉が取った値を公開のリポジトリに出さないよう求めている）
- sync の run_date（【5】の取得日の最大）も `YYYY-MM-DD` の形かを確かめる。【6】と【5】の取得日は、形に加えて実在する日付か（`2026-13-45` などでないか）も確かめ、崩れていれば X API・シートに書く前に止まる
- 取得日の形の出し方（数字だけの値の字数・全角の数字の日付の見え方）は今のままにする
- この指示のマージは、次の4つをすべて満たすことを条件に承認する: (1) テストがすべて通る（見出しの行に人の行が来た場面で値が出ないこと・`2026-13-45` などの日付で止まること・sync の run_date の形が崩れた場面。確かめる対象を外すと落ちることも確かめる） (2) 作業ブランチの dry-run（X API を呼ばず、シートに書かない）が成功し、対象が 800〜900人の内、消す予定が 0人 (3) この差分による生成物の差が 0（SNR-14 の経過「7.」と同じ読み方） (4) 2027-02-01 02:00 JST の月次より前にマージが済む

### 前提（チャット側。平野さんの決定ではない）
- 今の形は SNR-15 のログの経過（`check_history`・取得日の形の出し方〈区切りと空白はそのまま・20字まで〉）と、報告の「判断が必要なこと」にある。マージは b78439ccef。実物と食い違えば止まる
- SNR-15 の経過「自己レビュー」の4: 【5】の取得日を手で `2026/12/21` にすると、同じ月の行が前の回に入る
- 止まる文で値を出さない決まりは、ほかの止まる文（【5】の見出しなど）にも同じおそれがあれば、同じ形にそろえてよい（そろえたものはログに書く）

## 手順
1. SNR-15 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1222-SNR-16` を足す。#792 の state を REST で引く。上の「前提」の形を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/fetch_x_metrics.py` があるかを見る（CHAT-1221-SNR-12 の work/1221-snr-agg はマージしない集計なので、ログに書くだけでよい）
2. 決定の直しを入れ、テストを足す。`docs/notes/sns-book.md` の記述が変わるなら直す。自己レビューは docs/notes/self-review.md のとおり
3. 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 真で1回、mode `metrics`・sync 真・`dry_run` 真で1回実行し、X API を呼ばない・シートに書かない・対象が 800〜900人の内・消す予定が 0人を確かめる。生成物の差を確かめる。条件をすべて満たしたらマージし、#792 にログの `## 経過` を指してコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- 前提の形が実物と食い違う
- 未マージの work/ ブランチ（work/1221-snr-agg を除く）が `scripts/fetch_x_metrics.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 【5】【6】の今の取得日に、形の崩れた値か実在しない日付がある（直さずに止まり、行の数と値の形だけ報告する）
- マージの条件（決定の (1)〜(4)）を1つでも満たさない（マージせずに止まる）
- dry-run の実行が X API を呼ぶ道筋に入る、またはシートに書く（呼ぶ前・書く前に止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b78439cc）: https://github.com/retroeater/mj-logs/tree/main/guide/b78439cc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b78439cc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b78439cc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b78439cc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b78439cc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b78439cc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b78439cc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6d4bd28d.md
