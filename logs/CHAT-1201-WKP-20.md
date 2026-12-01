# CHAT-1201-WKP-20

- 着手日時: 2026-12-01
- 対象issue: #564
- ブランチ: work/1201-wkp
- 着手時HEAD: f1bc2892b

## 指示

【Claude作成】Claude Code 向け指示：朝の報告の「所要時間の異常」で、run-monthly だけ固定の上限で判定する（#564） Chat-Ref: CHAT-1201-WKP-20 マージ: 承認済み（チャットで。2026-12-01、平野さん。条件は「止まる条件」のとおり。1つでも満たさなければマージせず止まる） 貼る時機: いつでも（CHAT-1201-WKP-19 の完了の後） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1201-WKP-19 で run-monthly に URL 検査を組み込み、所要が約7分から約3.5時間に延びる（2027-01-01 から）。朝の報告の3節「所要時間の異常」（scripts/morning_report.py。直近20回の中央値と比べる）は、月1回の run-monthly では延びた所要が基準になるまで約1年かかり、その間は毎月誤って知らせる。run-monthly だけ、中央値でなく固定の上限で判定するように直す（WKP-19 が #564 に残した論点）。
決定（平野さん、2026-12-01）

* 朝の報告の3節の判定を直す。run-monthly（予約の起動の回）は、直近20回の中央値と比べず、固定の上限で判定する（案「組み込んだ日より前の回を基準から外す」「run-monthly を判定から外す」は採らない）
* この指示の cloudflare へのマージは、「止まる条件」を1つも満たさなければ承認する

前提（チャット側。平野さんの決定ではない）

* 上限の値の案: 270分（4時間30分）。12/1 の手動の URL 検査は 198分、WKP-19 で URL 検査の手順は 330分で打ち切る形にした。ふだんの約3.5時間では出ず、打ち切りに近い回（遅い・詰まった回）では出る値にする。実物（12/1 の run 46559361625 の所要、run-monthly のほかのジョブの所要）を見て、理由を書いたうえで変えてよい
* 上限は定数として morning_report.py の既存の定数（`MEDIAN_RUNS`・`SLOW_SECONDS` など）のそばに置き、ワークフロー名で対象を決める。ほかのワークフローの判定（中央値の3倍以上かつ中央値＋5分以上、または10分以上）は変えない
* 手動の実行（workflow_dispatch のうち予約でないもの）の run-monthly は今の判定のままでよいか、実物の「同じ種類」の分け方を見て決め、ログに書く
* mj-logs の actions/morning.md の3節の見出しの文（基準の説明）は morning_report.py が書く。run-monthly の例外が読み手に分かるよう、見出しか注記を直す
* 既知の無関係な失敗（止まる理由にしない）: 2026-12-01 04:00 の run-daily の job「live / update」（#699）、作業ブランチの check-assets.yml の失敗（mj-logs の actions/morning.md の1節）

手順

1. 前提を確かめる。(a) scripts/morning_report.py の3節の判定（基準の回の選び方・定数・見出し）とそのテストを読む (b) 同じ論点の open issue（クローズ済みを含めて確かめる）と、#564 の他のセッションの着手中コメントを探す。#564 に着手中のコメントを書く（本文・状態・ラベルは変えない） (c) 未マージの work/ ブランチが morning_report.py とそのテストを変えていないか確かめる
2. run-monthly の固定の上限を足し、見出しか注記を直す。テストを足す（run-monthly が上限未満では出ない・以上で出る、ほかのワークフローの判定が変わらない）。修正前のコードで新しいテストが落ちることも確かめる。docs/notes/ の朝の報告の説明（3節の基準を書いた箇所があれば）と docs/decisions/automation.md の今日の節を直す・足す
3. テストを通し、マージの前に origin/cloudflare をマージしてテストをもう一度通してから、cloudflare へマージする。マージの後、#564 に結果のコメントを書く（上限の値と理由、効くのは 2027-01-02 の朝の報告から。#564 は閉じない）

止まる条件

* 手順1の (a)〜(c) のどれかが前提と食い違う、または同じ論点の issue・他のセッションの着手中コメントがある
* run-monthly のほかのワークフローの3節の判定結果が変わる（今の morning.md と同じ入力で、run-monthly 以外の行の出方が変わる）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。取り込みで生成物でない文書が衝突したとき、両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* テスト（作業ブランチ、および origin/cloudflare をマージした後）が1件でも失敗する
* 差分が、scripts/morning_report.py とそのテスト、docs/notes/ の朝の報告の説明、docs/decisions/automation.md の今日の節、docs/logs/ のこのログのほかに及ぶ（mj-logs 側・ワークフロー・Worker は変えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WKP-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f1bc2892）: https://github.com/retroeater/mj-logs/tree/main/guide/f1bc2892

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
