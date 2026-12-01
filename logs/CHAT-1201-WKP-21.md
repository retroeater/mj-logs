# CHAT-1201-WKP-21

- 着手日時: 2026-12-01
- 対象issue: #564
- ブランチ: work/1201-wkp
- 着手時HEAD: 450712ad8

## 指示

【Claude作成】Claude Code 向け指示：朝の報告で、日をまたいで終わった実行も見るようにし、上限内の実行中の run-monthly を載せない（#564）
Chat-Ref: CHAT-1201-WKP-21
マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる）
貼る時機: いつでも（CHAT-1201-WKP-20 の完了の後）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1201-WKP-20 が #564 に残した穴を塞ぐ。朝の報告（scripts/morning_report.py）は開始が直近26時間（`WINDOW`）の実行だけを見るので、毎月1日 02:00 に始まり 05:30 ごろに終わる run-monthly の最終結果（失敗・所要の上限超え）は、1日の朝の書き出しでは実行中、2日の朝の書き出しでは窓の外になり、どちらにも載らない。

### 決定（平野さん、2026-12-01）
- 窓を「開始か終了のどちらかが直近26時間」に広げる（案A。run-monthly だけ窓を広げる案・Worker の朝の確かめで追う案は採らない）
- 実行中の run-monthly（予約の回）は、開始から上限（WKP-20 の `FIXED_SLOW_SECONDS`、270分）未満なら載せず、上限を超えていれば載せる。最終結果は翌日（2日）の朝の報告に載る
- この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する

### 前提（チャット側。平野さんの決定ではない）
- 窓を広げる対象は、1節（失敗など）と3節（所要時間の異常）。ほかの節（2節の未実行・4節の初回成功など）も同じ窓を使っているなら、広げるのが筋か、変えないのが筋かを実物で決め、理由をログに書く
- 同じ実行が2日続けて載ることは無い見込み（終了も26時間を過ぎれば外れる）。実物で確かめる
- 実行中を載せない例外は run-monthly の予約の回だけ。ほかのワークフローの実行中の扱いは変えない
- morning.md の冒頭の「見た範囲」の行と、各節の見出しの文（基準の説明）が新しい窓と例外に合うよう直す
- 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗（mj-logs の actions/morning.md の1節）

## 手順
1. 前提を確かめる。(a) scripts/morning_report.py の `WINDOW` を使う箇所（節ごと）と、実行中の扱い、取得の範囲（API で取る実行の数・期間で、終了が窓に入る古い開始の実行が取れるか）を読む (b) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#564 の他のセッションの着手中コメントを探す。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない） (c) 未マージの work/ ブランチが morning_report.py とそのテストを変えていないか確かめる
2. 窓の判定と、実行中の run-monthly の例外を直す。見出し・「見た範囲」の行を直す。テストを足す（1日 02:00 開始・05:30 終了の run-monthly が、2日 04:30 の書き出しで1節・3節の対象になる／1日 04:30 の書き出しで実行中・開始から150分なら載らない／開始から280分の実行中なら載る／開始も終了も26時間より前の実行は載らない／同じ実行が2日続けて載らない）。修正前のコードで新しいテストが落ちることも確かめる。修正前と後で、開始が直近26時間の実行だけの入力では、run-monthly の実行中のほかの出方が変わらないことを確かめる（WKP-20 と同じ乱数での比べでよい）。docs/notes/github-actions.md の朝の報告の説明と docs/decisions/automation.md の今日の節を直す・足す
3. テストを通し、マージの前に origin/cloudflare をマージしてテストをもう一度通してから、cloudflare へマージする。マージの後、#564 に結果のコメントを書く（窓の変え方、実行中の例外、ほかの節の扱い。#564 は閉じない）

## 止まる条件
- 手順1の (a)〜(c) のどれかが前提と食い違う（例: 取得の範囲が狭く、終了が窓に入る実行を取れない。取れるようにするのに API の呼び方を大きく変える必要がある）、または同じ論点の issue・他のセッションの着手中コメントがある
- 開始が直近26時間の実行だけの入力で、run-monthly の実行中の例外のほかに、出方が変わる
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
- 差分が、scripts/morning_report.py とそのテスト、docs/notes/github-actions.md の朝の報告の説明、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ（mj-logs 側・ワークフロー・Worker は変えない）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-21.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 450712ad）: https://github.com/retroeater/mj-logs/tree/main/guide/450712ad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/450712ad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
