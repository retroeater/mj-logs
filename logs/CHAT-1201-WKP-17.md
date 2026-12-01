# CHAT-1201-WKP-17

- 着手日時: 2026-12-01
- 対象issue: #564
- ブランチ: work/1201-wkp
- 着手時HEAD: 267606c81

## 指示

【Claude作成】Claude Code 向け指示：月次の2本（fetch-gsc・fetch-redirect-counts）のフォールバック実行の schedule を外し、ダッシュボードと文書の記述をそろえる（#564 段④の残り） Chat-Ref: CHAT-1201-WKP-17 マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる） 貼る時機: いつでも（前提は手順1で確かめる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#564 段④の残りとして、月次の2本（fetch-gsc.yml・fetch-redirect-counts.yml）に残っているフォールバック実行の `schedule` を外す。これで予約の起動はすべて Cloudflare の Worker（mj-scheduler）からになる。あわせて、ジョブのダッシュボード（scripts/actions_dashboard.py）と文書の古い記述を、外した後の事実にそろえる。
決定（平野さん）

* 月次の2本の `schedule` は、2026-12-01 の run-monthly が成功するまで残す（docs/decisions/automation.md、案 A の (3)）。外す条件がそろったので、この指示で外す（2026-12-01）
* ダッシュボードの runbook の見出し「cron 実行（毎日・週次・月次）」と、その説明文の「フォールバック実行」の文言は、フォールバック実行を外した後の事実に合わせて直す（2026-11-02。CHAT-1102-WKP-15 の判断待ちの残り）
* この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する（2026-12-01）

前提（チャット側。平野さんの決定ではない）

* 2026-12-01 02:00 JST の run-monthly（Worker の起動、run 46468363464）は success だった。docs/redirect-counts/2026-11.csv は cloudflare にある。#568 の「転送の件数 2026-11」のコメントは、この run から付いている（チャット側が GitHub の画面で確かめた）。#506 の 12-01 の書き込みでも run-monthly は success
* 月次の2本の `schedule` は、11/29・11/30 にも動いていた（mj-logs の actions/status.md）。外した後に、その日に定期実行が済んでいれば何もしない仕組み（ゲート）が不要になるかは Code が確かめる。不要なら外し、残す理由があれば残してログに書く（要確認）
* ダッシュボードの見出しと説明文は、scripts/actions_dashboard.py の 461〜462 行付近にある（2026-11-02 時点の行番号。今の位置は文字列で探す）。直した後の文面は Code が実物に合わせて決めてよい（例: 見出しから「cron」と「毎日・週次・月次」を外し、Worker からの起動と手動実行の表であることが分かるようにする）
* 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699、YouTube Data API の HTTP 500）、作業ブランチの check-assets.yml の失敗、work/1201-mck-wa の run-weekly の job「probe」の失敗（mj-logs の actions/morning.md の1節）。cloudflare で 2026-12-01 11:12 に手動で起動された fetch-gsc.yml（run 46559361625）は、別のセッションによるもの（要確認）

手順

1. 前提を確かめる。(a) `.github/workflows/` のうち `on:` に `schedule` が残るワークフローを全部挙げ、fetch-gsc.yml・fetch-redirect-counts.yml の2本だけであることを確かめる（ほかにあれば止まる） (b) workers/scheduler/schedule.json の run-monthly が毎月1日 02:00 JST で、run-monthly.yml が fetch-gsc と fetch-redirect-counts を呼んでいることを確かめる (c) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#564 の他のセッションの着手中コメントを探す。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 2本の `schedule` と、それだけのためにある分岐（フォールバック実行のゲートなど）を外す。テストとダッシュボード（scripts/actions_dashboard.py。上の見出しと説明文を含む）を合わせて直す。そのうえで、古い記述（月次の2本の `schedule`・フォールバック実行・保険の予約実行・「cron 実行」・月次の2本の時刻など）を、リポジトリ全体（CLAUDE.md・docs/handover.md・docs/notes/・docs/decisions/ の今の節・workers/scheduler/ の README など）で `git grep` で洗い出し、外した後の事実にそろえる。決定の記録の過去の節と作業ログ（docs/logs/）は、その時点の記録なので直さない。足すのは docs/decisions/automation.md の今日の節（月次の2本の `schedule` を外したこと）。洗い出した箇所は、直したもの・直さなかったもの（と理由）を全件、表でログに書く
3. 前の指示 CHAT-1102-WKP-15 のログ（docs/logs/CHAT-1102-WKP-15.md）があれば、`## 報告` の状態の末尾に `/ 続き: CHAT-1201-WKP-17` を足す。「判断が必要なこと」で、この指示が答えたもの（ダッシュボードの見出しと説明文）には回答を書く。ファイルが無ければ（自動で消えていれば）足さずに、その旨をログに書く。テストを通し、マージの前に origin/cloudflare をマージしてテストをもう一度通してから、cloudflare へマージする。マージの後、#564 に結果のコメントを書く（外した2本、ダッシュボードの直し、洗い出しの件数。#564 は閉じない）

止まる条件

* 手順1の (a)〜(c) のどれかが前提と食い違う、または同じ論点の issue・他のセッションの着手中コメントがある
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
* 差分が、`.github/workflows/` の月次の2本とそれを呼ぶ・数えるもの、scripts/actions_dashboard.py とそのテスト、workers/scheduler/ の文書、CLAUDE.md・docs/handover.md・docs/notes/・docs/decisions/（今日の節の追加と今の節の直し）、docs/logs/ のほかのファイルに及ぶ
* workers/scheduler/schedule.json か、Worker のコードを変える必要が出た（この指示では変えない）
* 既知の無関係な失敗（前提の最後の項目）のほかに、cloudflare の run-monthly・run-daily・run-weekly・fetch-gsc・fetch-redirect-counts の最新の実行が失敗している
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 267606c8）: https://github.com/retroeater/mj-logs/tree/main/guide/267606c8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
