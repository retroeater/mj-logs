# CHAT-1201-WKP-18

- 着手日時: 2026-12-01
- 対象issue: #564
- ブランチ: work/1201-wkp
- 着手時HEAD: 9b6cbd724

## 指示

【Claude作成】Claude Code 向け指示：働かない `github.event_name == 'schedule'` の分岐と、docs/gsc/README.md の古い時刻を片付ける（#564 段④の後始末） Chat-Ref: CHAT-1201-WKP-18 マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる） 貼る時機: CHAT-1201-WKP-17 のマージ（cloudflare の 11ddb5826）の後。0章で `git merge-base --is-ancestor 11ddb5826 origin/cloudflare` が真であることを確かめ、偽なら何もせず止まる 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
GitHub の `schedule` を持つワークフローは 2026-12-01 に無くなった（CHAT-1201-WKP-17）。CHAT-1201-WKP-17 が範囲外として #564 に移した残り2点を片付け、コードと文書を今の事実にそろえる。(1) `github.event_name == 'schedule'` の分岐が、どの契機でも真にならないまま残っている（.github/actions/resolve-mode/action.yml、sync-yotei.yml・sync-dojo-calendar.yml・update-live-channel.yml・check-image-links.yml・regenerate-page.yml ほか）。それを説明する文書も残っている (2) docs/gsc/README.md に「fetch-gsc.yml が毎月1日 06:00 JST に実行」が残っている。
決定（平野さん）

* CHAT-1201-WKP-17 が #564 に移した残り（上の2点）を片付ける（2026-12-01）
* この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する（2026-12-01）

前提（チャット側。平野さんの決定ではない）

* 対象の一覧は、CHAT-1201-WKP-17 のログ（docs/logs/CHAT-1201-WKP-17.md）の「洗い出し」の表で「#564 に移した」とした行と、#564 の結果のコメント。今の位置と件数は `git grep` で取り直す（行番号は古いことがある）
* 分岐を外すときは、`schedule` の契機でだけ意味を持つ部分だけを外す。`workflow_dispatch`・`workflow_call`・`push` など、今もある契機の動き（入力の既定値・モード・COMMIT などの値）は変えない。外すと動きが変わる分岐を見つけたら、外さずにログに書く
* 文書のうち、2026-11-01 や 2026-12-01 に外したことを書いた記録の節・決定の過去の節・作業ログ（docs/logs/）は、その時点の記録なので直さない（CHAT-1201-WKP-17 と同じ扱い）。直すのは、今の仕組みとして読まれる記述（docs/notes/birthday-calendar.md・yotei-sheet.md・saikyo-page-design.md などの該当箇所）
* 変えるワークフローの中には、スプレッドシートを読み書きするもの（regenerate-page・update-live-channel・sync-yotei など）がある。この指示では手動で起動しない。cloudflare へのマージの push で自動で起動するワークフローがあれば（`on: push` の paths）、その見込みをログに書く
* 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗、work/1201-mck-wa の run-weekly の job「probe」の失敗（mj-logs の actions/morning.md の1節）

手順

1. 前提を確かめる。(a) `.github/workflows/` に `on:` の `schedule` を持つワークフローが無いことを確かめる（あれば止まる） (b) `git grep -n "event_name == 'schedule'"` と `git grep -n -E "schedule"`（.github/・scripts/・docs/notes/・docs/gsc/README.md）で対象を全部挙げる (c) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#564 の他のセッションの着手中コメントを探す。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 分岐を外し、対応するテストを直す。docs/gsc/README.md の時刻を今の事実に直す（run-monthly から呼ばれ、毎月1日 02:00 JST に Worker から起動する。実物の workers/scheduler/schedule.json と run-monthly.yml で確かめる）。今の仕組みとして読まれる文書の記述を直し、docs/decisions/automation.md に今日の節を足す（CHAT-1201-WKP-17 の節があれば、その後ろに足す）。洗い出した箇所は、直したもの・直さなかったもの（と理由）を全件、表でログに書く
3. テストを通す（scripts/tests のほか、変えたワークフローの構文の確かめが既存のテストや仕組みにあればそれも）。マージの前に origin/cloudflare をマージしてテストをもう一度通し、cloudflare へマージする。マージの後、#564 に結果のコメントを書く（外した分岐の一覧、直した文書、残りの有無。#564 は閉じない）

止まる条件

* 手順1の (a)・(c) が前提と食い違う、または同じ論点の issue・他のセッションの着手中コメントがある
* 分岐を外すと、今もある契機（workflow_dispatch・workflow_call・push など）での動きが変わる箇所が、半分以上ある（その箇所は外さず、外せる分だけ進める。半分以上なら全部止める）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
* 差分が、.github/workflows/・.github/actions/ の分岐と説明、そのテスト、docs/gsc/README.md、docs/notes/ の該当箇所、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ
* workers/scheduler/ を変える必要が出た（この指示では変えない）
* 既知の無関係な失敗（前提の最後の項目）のほかに、cloudflare の run-daily・run-weekly・run-monthly の最新の実行が失敗している
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9b6cbd72）: https://github.com/retroeater/mj-logs/tree/main/guide/9b6cbd72

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b6cbd72/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b6cbd72/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b6cbd72/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b6cbd72/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b6cbd72/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9b6cbd72/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
