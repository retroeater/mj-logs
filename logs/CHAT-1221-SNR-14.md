# CHAT-1221-SNR-14

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-fix
- 着手時HEAD: d30565add1

## 指示

【Claude作成】Claude Code 向け指示：X の数値の履歴【6】の消し方と止まり方を直し、2回目のレビューの提案5つを入れる（CHAT-1221-SNR-13 の続き。X API は呼ばず、シートにも書かない）
Chat-Ref: CHAT-1221-SNR-14
マージ: 承認済み（チャットで。条件は「止まる条件」）
貼る時機: いつでも（CHAT-1221-SNR-13 の判断待ちの後。SNR-13 と同じセッションでよい。2027-01-01 02:00 JST の月次より前にマージが済む必要がある）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-fix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr-fix を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

目的
CHAT-1221-SNR-13 で入れた【6】X数値の履歴の仕組みを、平野さんの判断どおりに直し、1/1 の最初の月次の前に安全策をそろえる。
決定（2026-12-21、平野さん。CHAT-1221-SNR-13 の判断待ちへの回答）

* 一時の取得の失敗（応答に無い・取得できない）の人は、その月に【6】の行を消さず、翌月に回す。翌月も取れなければ消す。消すのは、非公開・凍結・アカウントなし・数値 ID が前と違う（別のアカウント）と分かった人、対象から外れた人、「ランキングに載せない」の印の人
* 「ランキングに載せない」の印の人の写真は、毎日の更新（【3】）で今までどおり取る（印は X の数値の取得・保存・ランキングだけに効く）。写真も止めてほしい人は【2】の X を「-」にする
* 印の列は今のまま文字の列として読む（コードは変えない）。印は「Y」などの文字で付ける（docs の注意と dry-run の人数の確かめのまま）
* 消す人が上限（20人か【6】にいた人の1割の多い方）を超えたときの確かめを、シートに書く前（【2】のアカウント名の書き換えの前）に移し、超えたら何も書かずに止まる。上限の値と、手動で上限を外す入口は足さない（20人を超える印は小分けの sync で通す）
* SNR-13 の2回目の自己レビューの提案5つ（【6】の1行目が空なら止める・【6】を消す直前に読み直す・`delete_rows` の docstring に【6】を足す・月次でも X API を呼ぶ前に上限を確かめる・「足す」の数え方をそろえる）をすべて入れる
* この指示のマージは、次の4つをすべて満たすことを条件に承認する: (1) テストがすべて通る（一時の失敗の人を残す・翌月も取れなければ消す・上限を超えたら何も書かずに止まる・提案の5つ。確かめる対象を外すと落ちることも確かめる） (2) 作業ブランチの dry-run（X API を呼ばず、シートに書かない）が成功し、対象が 800〜900人の内、消す予定の人数が 0 (3) ページの生成物に差分が出ない (4) 2027-01-01 02:00 JST の月次より前にマージが済む

前提（チャット側。平野さんの決定ではない）

* 仕組みと名前は SNR-13 のログの経過「4.」〜「6.」とマージ ef4ee2f63e にある（`scripts/fetch_x_metrics.py` の `HISTORY_HEADER`・`sync()`・月次の書く順【2】→【5】→【6】・上限の確かめ、`scripts/lib/sheets_write.py` の `delete_rows`、`scripts/tests/test_fetch_x_metrics.py` の `HistoryTest`・`MarksAndHistoryMainTest`）。実物と食い違えば止まる
* チャット側の案（実物に合わせて変えてよい）: 「翌月も取れなければ」は、【6】にその人の前の月の取得日の行が無いこと（前の月も一時の失敗で足されなかった）で見分けられる見込み。別の状態の列を足さずに済むなら、それを選ぶ
* 毎日の更新の止まり方・【2】の右端の「ランキングに載せない」の見出しの付き方は SNR-13 のとおりで、この指示では変えない
* この指示ではシートに書く実行も X API を呼ぶ実行もしない（dry-run だけ）。1/1 の月次が直した版で動く

手順

1. SNR-13 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SNR-14` を足す。#792 の state を REST で引く。上の「前提」の名前を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/fetch_x_metrics.py`・`scripts/lib/sheets_write.py`・`docs/notes/sns-book.md` があるかを見る（CHAT-1221-SNR-12 の work/1221-snr-agg はマージしない集計なので、ログに書くだけでよい）
2. 決定の直しを入れ、テストを足す。`docs/notes/sns-book.md` の「履歴」（消す決まり・印・上限）を直した形に合わせる。自己レビューは docs/notes/self-review.md のとおり
3. 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 真で1回、mode `metrics`・sync 真・`dry_run` 真で1回実行し、X API を呼ばない・シートに書かない・対象が 800〜900人の内・消す予定が 0人を確かめる。ページの生成物の差分を確かめる。条件をすべて満たしたらマージし、#792 にログの `## 経過` を指してコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 前提の名前・形が実物と食い違う
* 未マージの work/ ブランチ（work/1221-snr-agg を除く）が `scripts/fetch_x_metrics.py`・`scripts/lib/sheets_write.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 「翌月も取れなければ消す」を、【6】の列や別のシートを足さずに作れない（足さずに止まり、案を報告する）
* マージの条件（決定の (1)〜(4)）を1つでも満たさない（マージせずに止まる）
* dry-run の実行が X API を呼ぶ道筋に入る、またはシートに書く（呼ぶ前・書く前に止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d30565ad）: https://github.com/retroeater/mj-logs/tree/main/guide/d30565ad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d30565ad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d30565ad.md
