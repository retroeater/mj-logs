# CHAT-1208-SNB-09

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: b176ae782a（3805b33e84 に origin/cloudflare ca790802bb を取り込んだマージ。取り込んだのは docs/logs の1ファイルだけ）

## 指示

【Claude作成】Claude Code 向け指示：SNB-08 の dry-run をやり直し、条件がそろえばマージする Chat-Ref: CHAT-1208-SNB-09 マージ: 承認済み（チャットで。この指示文を貼ることが承認。CHAT-1208-SNB-08 で止めた作業ブランチのマージだけで新しい変更を含まない。下の「止まる条件」のマージの4条件をすべて満たすときだけ） 貼る時機: いつでも（CHAT-1208-SNB-08 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1208-snb を続けて使う（CHAT-1208-SNB-08 の実装〈98401ac566〉のマージのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 未マージの作業ブランチを続けるときの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1208-SNB-08（#724）の判断待ちへの回答。Sheets API の読み取りのタイムアウトで失敗した作業ブランチの dry-run 2本をやり直し、マージの条件3・4を確かめてマージする。2026-12-09 04:10 JST の SNS ブックの更新より前にマージできるのが望ましい。
決定（2026-12-08、平野さん）

* SNB-08 の内容（Mつくの出演者も X の表示の対象・帰り道の検知と例外の一覧）とマージの4条件は SNB-08 のまま。この指示を貼ることがマージの承認

前提（チャット側。平野さんの決定ではない）

* 作業ブランチの HEAD は 98401ac566 で、レビューは2回とも要修正なし（SNB-08 の `## 報告`）。マージの条件1・2は満たしている。この指示ではコードを変えない（変える必要が出たら止まる）
* 失敗した run は `update-sns-book.yml` run 48037311919 と `check-wayhome.yml` run 48037316014（ともに attempt 2 まで、`sheets.googleapis.com` の read timeout=60）。2026-12-08 19:54 JST の時点で、ほかに Sheets API を読むジョブが成功したかはチャット側では確かめていない（要確認）
* 帰り道の検知を「別名」で直して見る形にした件（SNB-08 の「判断が必要なこと」3）は、チャット側として了承した（ほかの生成と同じ読み方で、改名した人を取りこぼさないため）。docs への記録はこの形のままでよい
* 2026-12-09 04:10 JST の前にマージできなかった場合の扱いは SNB-08 の前提のまま（入った「-」の人数と名前を #724 に書き、【2】は直さない）

手順

1. CHAT-1208-SNB-08 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-SNB-09` を足す。#724 に着手中のコメントを書く。Sheets API が読めるかを、作業ブランチで `update-sns-book.yml`（mode check）の手動実行で確かめる
2. 読めたら、SNB-08 と同じ dry-run 2本（`update-sns-book.yml` の update の dry-run・`check-wayhome.yml`）を手動実行し、件数を確かめる。マージの4条件がそろえばマージする
3. 読めなければ、15分おいて1回だけ手順1の確かめをやり直す。それでも読めなければ止まる（チャット側が続きを予約する）

止まる条件

* マージの4条件（SNB-08 と同じ。1つでも外れたらマージせずに止まり、外れた条件を報告に書く）:
   1. `python3 -m unittest discover -s scripts/tests` がすべて通る（取り込みで cloudflare が進んでいたら、取り込んだ後に回し直す）
   2. 2回目までのレビューで要修正の指摘が残らない（SNB-08 で満たした。取り込みでコードの衝突が出たら止まる）
   3. dry-run の「-」にする件数（X・note・YouTube ごと）が、別に数えた件数と一致し、SNB-07 の dry-run（X 368）から、Mつくにだけ出ている人の数だけ減っている（両方の数と差をログに書く）
   4. 帰り道の検知が、今の回で0件（例外の o28svvuVI0M を除いて）
* 手順3のやり直しでも Sheets API が読めない
* コードを変える必要が出た
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には SNB-08 の完了条件と同じ数（区分ごとの人数・空欄→「-」の数・入力済みの X で対象に当たる人の数・帰り道の検知の数と例外の数・マージの4条件の結果・マージが 2026-12-09 04:10 JST の前か後か）を書く（名前・アカウントはログに書かない）。止まったときは、Sheets API を確かめた時刻と結果を書く
* CHAT-1208-SNB-08 のログの状態は、この指示がマージまで済んだら「完了」に、「判断が必要なこと」を「なし（回答: CHAT-1208-SNB-09）」に直す
* 決定を docs/decisions/ の分野のファイルに足す
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-09.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし
- マージ: 未
- issue: #724
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 59e92999）: https://github.com/retroeater/mj-logs/tree/main/guide/59e92999

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
