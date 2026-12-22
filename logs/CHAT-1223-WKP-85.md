# CHAT-1223-WKP-85

- 着手日時: 2026-12-23
- 対象issue: #503・#742・#456
- ブランチ: work/1223-wkp-sync
- 着手時HEAD: bbbc2f2317

## 指示

【Claude作成】Claude Code 向け指示：道場部の同期の再試行と知らせの直し（#503）、カレンダーの同期の件数を mj-logs の status.md に出す（#742）、#456 を閉じる

Chat-Ref: CHAT-1223-WKP-85

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp-sync を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp-sync の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-wkp-sync を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
道場部の同期が連盟サイトの数分の不調で止まるのを減らし、止まったときの知らせを正しくする（#503）。カレンダーの同期が何件書いたかを、チャット側が mj-logs で読めるようにする（#742）。やらないと決めた #456 を閉じる。

### 決定（平野さん）
- 2026-12-22: 道場部の同期の再試行の間隔を直す案（#503）と、同期の件数を status.md に出す案（#742）を採る（docs/decisions/automation.md の CHAT-1223-WKP-81 の節「改善案20個への回答」の16・14）
- 2026-10-05: #503 のやること3（書き込みなしの手動実行で前回の状態を壊さない）を #503 で扱う（docs/decisions/operations.md）
- 2026-12-23: #456（再生成の差分をコード由来とデータ由来に分ける。統合済みの #290 の論点を含む）を閉じる

### 前提（チャット側。平野さんの決定ではない）
- 今の作り（2026-12-23 に cloudflare で読んだ）:
  - 連盟サイトの読み取りは `scripts/lib/dojo_guest.py` の `fetch_page()`・`last_modified()` で、`net_retry.call()` の既定（5秒・15秒後に2回）、1回の時間切れは `TIMEOUT_SECONDS` = 30秒。`net_retry.call()` は `retries`・`waits` を引数で受ける
  - ジョブ `sync` の上限は10分（CHAT-1223-WKP-83）。ふだんの所要は約70秒
  - 失敗の知らせは `sync-dojo-calendar.yml` のジョブ `notice` が、同期の成否と「apply か予約の起動か」だけで文面を決める。予約の起動なら、ページの取得で止まっても「カレンダーに途中まで書き込んだ可能性があります」になる
  - `sync_dojo_calendar.py` の `main()` は、書き込みなしの手動実行でも `_save_state()` で画像の Last-Modified を保存する
  - `scripts/actions_status.py` は mj-logs の同期から1日20回以上動く。ジョブのログを引く関数 `get_log()` と、実行のジョブを一度だけ引く `fetch_jobs` がある
- 道場部の同期の失敗は、2026-10-22 の後は起きていない（REST で見た）。10-05 は時間切れ3回、10-22 は 403。403 は今までどおり再試行しない
- チャット側の案（実物に合わせて変えてよい）:
  - 再試行: 道場部のページの取得だけ、待ちを 60秒・180秒にする（最悪で約5分半。上限の10分に収まる）。`last_modified()` は今のまま。ほかの取り込みには広げない
  - 知らせ: スクリプトが「カレンダーへの書き込みを始めたか」を結果として残し、始める前に止まったら「カレンダーには書き込んでいません」、始めた後なら今の文面にする。結果が残らないほど早く止まった（依存・テスト・認証の段）ときも「書き込んでいません」にする
  - 状態: 書き込みなしの手動実行では、書き込み済みの月の Last-Modified を進めない。ただし「書き込みは、前回読み取って保存した結果を使う（確かめた一覧がそのまま入る）」の作りは壊さない（書き込みなしで読んだ新しい月の読み取り結果は、次の apply で使えるまま残す）
  - 件数: 4つの同期（books・birthday・dojo・yotei）のスクリプトが、書いた件数を決まった形の1行（印と、追加・更新・削除・警告の数だけ）でログに出す。`actions_status.py` が、直近の予約の起動の run-daily のジョブのログからその行を読み、status.md の先頭近くに表1つで出す（同期の名前・開始時刻・成否・4つの件数）。書いていない（差分なし・飛ばした・失敗した）ときは、そう分かる言葉にする
  - status.md は毎回作り直すので、同じ run のログは引き直さない（控えを mj-logs に置く・前の status.md から読むなど）。1回の同期で増える API の呼び出しは、新しい run があるときだけ数回にする
- mj-logs は public なので、出すのは件数だけ（書名・選手名・予定の題・ID は出さない、#742）
- issue を閉じるのは次のとおり: #456 は上の決定のとおり。#503 と #742 は、やることが全部入ったら閉じる（チャット側の判断。平野さんに伝えた）。残りがあれば閉じずに書く。常設の #426 は閉じない
- check-assets・再生成のチェックアウトは CHAT-1223-GHF-01・CHAT-1223-WKP-84 が扱うので、触らない

## 手順
1. 道場部（#503）: 本文のやること1〜4と今の作りを突き合わせ、残っている1・2・3を直す。検査を足す: 時間切れが続いた後に取れる／最後まで取れない／書き込みの前と途中で止まったときの文面／書き込みなしの手動実行の後の予約の起動で、差し替えに気づいて直す／書き込みなしで読んだ結果が次の apply で使われる。足した検査が、直す前のコードで落ちることを確かめる
2. 件数（#742）: 4つのスクリプトと `actions_status.py` を直し、検査を足す（4つの件数が読める・行が無い・ログを引けない・失敗した・同じ run を引き直さない）。ログの読み取りに失敗しても status.md・morning.md の書き出しが止まらないことを確かめる。今朝か直近の run-daily を相手に手元で status.md を作り、出た表をログに引用する（新しい行がまだ出ていないので、作り物のログで代えてよい）
3. 作業ブランチで、books・birthday・yotei を書き込みなしの入力で1回ずつ手動実行し、件数の行が出ることを見る。道場部は書き込みなしでも issue にコメントしうるので動かさない。docs/notes の当たる記述（`git grep` で出た所）を直し、マージの後に #456 に「見送り。コードの変更による違いは、再生成の dry_run の compare_ref で確かめられる」とコメントして閉じ、#503・#742 も上のとおり扱う（「状況:」ラベルがあれば外す）

## 止まる条件
- #564・#503・#742・#456 に他セッションの着手中コメントがある（#564 の CHAT-1223-GHF-01・CHAT-1223-WKP-84 は除く）
- 未マージの work/ ブランチが、変える関数・段と同じ所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 件数のほかに、氏名・書名などの中身を mj-logs に出さないと実現できない
- mj-logs の同期のワークフローを変えないと実現できない（件数の分だけ外して進め、案を報告に書く）
- カレンダーに書く内容（予定の中身・書く件数の決め方）が変わる
- 差分が、`scripts/sync_books_calendar.py`・`sync_birthday_calendar.py`・`sync_dojo_calendar.py`・`sync_live_calendar.py`・`actions_status.py`・`scripts/lib/`（道場部と、件数の行の共通の関数だけ）・`.github/workflows/sync-dojo-calendar.yml`・`scripts/tests/`・docs/notes・docs/decisions・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- 外のサイト・API への一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。status.md の表の見本と、道場部の失敗の知らせの文面2つ（書き込みの前・途中）を引用する。`scripts/lib/` を変えたときは、マージの後の全ページの再生成の結果も書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-85.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md
