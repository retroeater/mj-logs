# CHAT-1222-OPS-09

- 着手日時: 2026-12-22
- 対象issue: #426（コメントだけ）
- ブランチ: work/1222-ops-dojo
- 着手時HEAD: 1baacdda31

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1222-OPS-08 の判断待ちへの回答で、道場部ゲストの同期が前回の状態の無いときに自動で書き換えないようにする

Chat-Ref: CHAT-1222-OPS-09

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-dojo を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-dojo の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-ops-dojo を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1222-OPS-08（docs/logs/CHAT-1222-OPS-08.md、判断待ち）の続き。道場部ゲストのカレンダーの同期（scripts/sync_dojo_calendar.py）が、前回の状態（Actions のキャッシュの dojo-state.json）にその画像の記録が無いとき、画像が変わったものとして扱い、書き込み済みの月を自動で書き換える。これを、通知だけにして書き換えないように直す（手で直した予定を黙って書き戻さないため）。あわせて、平野さんが手で作り直す 12/28 の予定が、手で入れた予定として見えているかを確かめる。#426（open）にコメントを足す（本文・状態・ラベルは変えない）。

### 決定（2026-12-22、平野さん）
- OPS-08 の判断待ち (1) への回答: 案1。12/28 が「白鳥翔」に戻るのを防ぐために、平野さんがカレンダーで 12/28 の予定を消し、「桜川姫子（道場部）」の終日の予定を新しく作り直す（何もしない案2・手で直した名前を守るようにコードを直す案3 は採らない）
- OPS-08 の判断待ち (2) への回答: 案1。コードを直し、前回の状態が無いときは通知だけにして、自動では書き換えない（動きを変えずに文書を実物に合わせる案2 は採らない）
- この指示は、次の条件をすべて満たせば差分を見ずにマージしてよい: テストがすべて通り、足した検査が直す前のコードで落ちる／作業ブランチで `apply` なしの手動実行が成功する／自己レビューで要修正が残らない／差分が scripts/sync_dojo_calendar.py・そのテスト・docs/notes/dojo-guest-calendar.md と docs/logs・docs/decisions に収まる

### 前提（チャット側。平野さんの決定ではない）
- 実物で確かめたこと（origin/cloudflare の a7bc2415fc で scripts/sync_dojo_calendar.py を読んだ）:
  - `_sync_image()` は `saved = state["images"].get(image.url) or {}` の後、`result["changed"] = saved.get("last_modified") != last_modified` とする。状態にその画像の記録が無いと `saved` は空で、`changed` は真になる
  - 同じ関数の `elif args.auto_update and result["written"] and result["changed"] and result["pending"]:` の枝が、変更が `AUTO_UPDATE_LIMIT` 件未満なら `write = True` にする。そのため、状態が消えた後の定期実行は、画像が同じでも書き込み済みの月を書き換える
  - `plan_changes()` は、手で入れた予定（`_is_ours()` が偽）のある日は足さず・書き換えず、画像と違えば `conflicts` に挙げる
- 文書 docs/notes/dojo-guest-calendar.md には「画像は変わっていないが読み取り結果が無い（キャッシュが消えた…）ときは、読み直して保存する。通知は出さない」とあり、実物（書き換える）と食い違う
- チャット側の判断: 直し方は、「画像が変わった」と「前回の状態にその画像の記録が無い」を分け、後者では自動の書き換えをしない、とする。後者のときの通知は、今の「保留」の扱い（#426 に差分を知らせ、反映は `apply` を付けた手動実行）にそろえるのが自然と考えるが、今のコードの形に合う最小の直しを選んでよい（選んだ形と理由を報告に書く）。新しい月の初回・手動実行の動きは変えない
- 平野さんには 2026-12-22 に 12/28 の作り直しの手順を渡した。済んだかは未確認（この指示を貼る時点で済んでいないことがある）

## 手順
1. docs/logs/CHAT-1222-OPS-08.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1222-OPS-09` を足し、「判断が必要なこと」に回答（(1) 案1・(2) 案1、2026-12-22）を書き足す。#426 に着手中のコメントを残す（他セッションの着手中コメントがあれば止まる）。
2. scripts/sync_dojo_calendar.py を、前回の状態にその画像の記録が無いときは自動で書き換えず通知だけにするよう直す。検査を足し（状態が無い・画像は同じ・書き込み済みの月・変更が `AUTO_UPDATE_LIMIT` 未満、の組で書き込まないこと。直す前のコードで落ちることを確かめる）、画像が実際に差し替わったときの自動の書き換えと、手動実行の動きが変わらないことを既存の検査で確かめる。docs/notes/dojo-guest-calendar.md の該当の記述を、直した後の動きに置き換える。
3. 確かめとマージ:
   - テストと自己レビュー（docs/notes/self-review.md）を行い、作業ブランチで sync-dojo-calendar.yml を `apply` なしで手動実行して成功を確かめる（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。セッションのトークンで起動できなければ、平野さんの画面の操作として「判断が必要なこと」に書いて止まる）
   - 同じ手動実行の結果（同期と同じ読み方）で、12/28 の予定が、手で入れた予定（同期の目印が無い）1件だけで、同期が作った予定が残っていないかを確かめ、`## 報告` に書く。まだ作り直されていない（同期が作った予定が残っている）ときは、止まらずに「未確認の項目」に「12/28 は未作業」と書く。名前は書いてよい（公開のカレンダーの予定の題）
   - 条件をすべて満たしたらマージし、check-run とマージで起動されたワークフローの結果、生成物の変更の有無をログに書く
   - #426 に、直した動き（前回の状態が無いときは通知だけ）と、12/28 の確かめの結果をコメントで足す

## 止まる条件
- 前提の「実物で確かめたこと」が実物と食い違い、直し方が変わる（行のずれ・語の違いだけなら止まらず、ログに書く）
- テストが通らない、自己レビューで要修正が残る（生成物・画面・データを変えない要修正は直して、上限〈self-review.md「収束」〉の内で再レビュー。上限を超えたら止まる）
- `apply` なしの手動実行が失敗した
- 差分が scripts/sync_dojo_calendar.py・scripts/tests/ の道場部ゲストの同期のテスト・docs/notes/dojo-guest-calendar.md・docs/logs・docs/decisions のほかに及ぶ（ワークフロー・scripts/lib/dojo_guest.py を変える必要が出たら、マージせずに止まる）
- 直すと、画像が実際に差し替わったときの自動の書き換え・新しい月の初回・手動実行の動きが変わってしまう（変えずに止まり、案を「判断が必要なこと」に書く）
- 未マージの work/ ブランチが上のファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- カレンダーには書き込まない（`apply` を付けた実行はしない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した動き・選んだ形と理由・12/28 の確かめの結果を `## 報告` に書く）
- マージは冒頭の「マージ:」の行のとおり（止まる条件に当たったらマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1baacdda）: https://github.com/retroeater/mj-logs/tree/main/guide/1baacdda

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1baacdda/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
