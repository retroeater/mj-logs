# CHAT-1201-WKP-19

- 着手日時: 2026-12-01
- 対象issue: #458・#564
- ブランチ: work/1201-wkp
- 着手時HEAD: a96c35ea1

## 指示

【Claude作成】Claude Code 向け指示：月次の URL 検査（fetch-gsc の task=inspect-monthly）を run-monthly.yml に組み込む（#458・#564） Chat-Ref: CHAT-1201-WKP-19 マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる） 貼る時機: いつでも（CHAT-1201-WKP-18 の完了の後。前提は手順1で確かめる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Search Console の月次の URL 検査（#458。fetch-gsc.yml の `task=inspect-monthly`、scripts/inspect_gsc_urls.py）を run-monthly.yml に組み込む。2027-01-01 02:00 JST の run-monthly（Worker からの起動）から、毎月自動で動くようにする。SEO/AIO（SEO）の系列からの依頼で、run-monthly.yml は WKP の系列が持つ。
決定（平野さん、2026-12-01）

* 月次の URL 検査を run-monthly.yml に組み込む。1回の上限は今のまま 1,900件（1,000件に下げる案、組み込まずに SEO の系列が毎月手動で起動する案は採らない）
* 組み込みの作業は WKP の系列が行う
* 作業ブランチで URL 検査を試しに起動しない（URL 検査の1日の上限と Actions の分数のため）。本番の初回は 2027-01-01 02:00 JST の run-monthly
* この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する

前提（チャット側。平野さんの決定ではない。SEO の系列の伝言から）

* 12/1 の手動の1回目（CHAT-1201-SEO-26・42）: fetch-gsc の run 46559361625（ref cloudflare・`task=inspect-monthly`・`commit=true`）で 1,900件・198.3分（1件 6.23秒、再試行0）。結果は docs/gsc/inspect/2026-12-01.csv。リポジトリは private なので、Actions の分数が毎月約200分増える（#298 には SEO の系列がコメントする）
* 呼び方の案: 今の `gsc` ジョブ（export）の後に、別のジョブで fetch-gsc.yml を `workflow_call` の入力 `task: inspect-monthly`・`commit: true` で呼ぶ。入力の名前と既定値、`workflow_call` が task を受け付けるかは実物で確かめる（受け付けなければ、受け付けるように直すのは範囲内）
* 見てほしい点（実物に合わせて決めてよい）:
   1. export と URL 検査が同じ concurrency group なら、待ち合わせ・取り消しが起きない形にする
   2. 所要は約3.3時間。ジョブの timeout（既定 360分）の内に収まるか、`timeout-minutes` を明示するか。run-monthly の全体の終わりは 02:00 開始で 05:30 ごろになる見込み
   3. URL 検査が失敗しても、`redirects`・`closed` など他のジョブの成否に響かないこと（今の `!cancelled()` などの形に合わせる）。1日の上限（429）で止まったときに自動で再実行しない
   4. push の競合: URL 検査の CSV の push は最後に1回。同じ時間帯には run-monthly の他のジョブの push と、04:00 JST の run-daily の push がある。commit-push の `retry: rebase`（`pull --rebase`、最大3回）で通るか確かめ、足りなければ理由をログに書く
   5. URL 検査の1日の上限は 2,000件（docs/gsc/README.md「上限の数え方」）。月1回の自動の回と、手動の起動が同じ日に重ならないこと（SEO の系列は、組み込んだ後は手動で起動しない）
   6. 文書: docs/notes/github-actions.md の run-monthly と fetch-gsc の項、docs/gsc/README.md の月次の取得の説明を、組み込んだ形に直す。docs/decisions/automation.md に今日の節を足す
* run-monthly の所要が約3.5時間になるので、mj-logs の actions/morning.md の3節（所要時間の異常）と、Worker の朝の確かめ（#506、06:00 JST）に出るかもしれない。どう出る見込みかをログに書く（morning_report.py・Worker は変えない。直す必要があれば #564 に書く）
* 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗（mj-logs の actions/morning.md の1節）

手順

1. 前提を確かめる。(a) run-monthly.yml の今のジョブ（gsc・redirects・closed ほか）と依存・条件・concurrency、fetch-gsc.yml の `workflow_call` の入力と concurrency・timeout・commit の仕組みを読む (b) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#458・#564 の他のセッションの着手中コメントを探す。#564 と #458 に着手中のコメントを書く（本文・状態・ラベルは変えない） (c) 未マージの work/ ブランチ（特に SEO の系列）が run-monthly.yml・fetch-gsc.yml・scripts/inspect_gsc_urls.py を変えていないか確かめる
2. run-monthly.yml に URL 検査のジョブを足し、必要なら fetch-gsc.yml を直す（上の見てほしい点 1〜5 の扱いを、それぞれログに書く）。テスト（run-monthly・fetch-gsc を見るものがあれば）を合わせて直すか足す。ワークフローは `yaml.safe_load` で読めることを確かめる。手動の dry-run を起動しない（URL 検査を呼ぶ形になるため）。文書（見てほしい点の6）を直す
3. テストを通し、マージの前に origin/cloudflare をマージしてテストをもう一度通してから、cloudflare へマージする。マージの後、#458 と #564 に結果のコメントを書く（組み込みの形、初回が 2027-01-01 02:00 JST の run-monthly であること、手動で起動しないこと。どちらも閉じない）

止まる条件

* 手順1の (a)〜(c) のどれかが前提と食い違う（例: fetch-gsc.yml の `workflow_call` が無い、inspect-monthly の task が無い）、または同じ論点の issue・他のセッションの着手中コメントがある
* URL 検査を組み込むと、run-monthly の今のジョブ（gsc・redirects ほか）の動き（順序・条件・push）が変わる。変えずに組み込めないときは、組み込まずに理由と案を書いて止まる
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・ジョブ・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
* 差分が、run-monthly.yml・fetch-gsc.yml、それを見るテスト、docs/notes/github-actions.md・docs/gsc/README.md、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ
* workers/scheduler/ や scripts/inspect_gsc_urls.py を変える必要が出た（この指示では変えない）
* 作業ブランチで URL 検査（fetch-gsc の inspect・inspect-monthly、または run-monthly）を起動しないと確かめられないことがある（起動せずに止まり、何を確かめたいかを書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-19.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 81f00ed5）: https://github.com/retroeater/mj-logs/tree/main/guide/81f00ed5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
