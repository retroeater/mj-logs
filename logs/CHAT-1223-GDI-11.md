# CHAT-1223-GDI-11

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi-growth
- 着手時HEAD: 6924a61a

## 指示

【Claude作成】Claude Code 向け指示：上限の無い文書の増え方を月次で #304 に報告し、棚卸しの残りの案の決定を記録する（#492 の案12）
Chat-Ref: CHAT-1223-GDI-11
マージ: 条件つき承認
貼る時機: 2026-12-31 まで（2027-01-01 02:00 JST の月次の定期実行に間に合わせる。過ぎていても、次の月からの分として進めてよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-growth を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-growth の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-gdi-growth を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ガイド文書の棚卸しの改善案（#492）の案12。大きさの上限が無い文書は、増えても誰も気づかない（docs/decisions/operations.md は 2026-11-23 ごろから30日で2倍以上になっていた）。月に1回、どの文書がどれだけ増えたかを常設 issue #304 に出す。あわせて、残りの3案を見送る決定を記録する。
決定（2026-12-23、平野さん）

* 残りの4案のうち案12だけを作り、案13（朝の報告の skill の分割）・案14（今有効な決定の一覧）・案19（完了済みの記録の移動）は見送って、棚卸しを終える（4つとも作る案は採らない）

前提（チャット側。平野さんの決定ではない）

* 実物は 2026-12-23 18:50 ごろの origin/cloudflare（37d04428e0）で読んだ。案ごとに分けた作業で、CHAT-1223-GDI-10（案11、完了）の続きではない。同じ論点の往復は起きていない
* 見送りの理由（チャット側の説明）: 案13は、毎朝の判定に使う部分がほとんどで減る量が1割ほど。案14は、決定のたびに一覧も直すことになり、古い決定には既に「→ 置き換え」の印がある。案19は、退役の注記があってふだん読まれず、移すと参照の確認が多い
* 新しいワークフロー・新しい job・新しい権限・Secret は足さない。run-monthly から動く既存の job のうち、もう #304 にコメントする権限を持つもの（`fetch-hit-counts.yml`・`security-check.yml` の #304 に書く job など）に足す。どれに足すかは実物を見て Code が決める
* 増える費用は、既にある job の数秒だけの見込み。既定の承認の「止めるもの」には当たらないと見ているが、実物で違えば止まる
* 数字を出すだけにする。上限・しきい値・「増えたら何をする」の規則は作らない（ガイド文の規則は変えない）

手順

1. 増え方を出すスクリプトを scripts/ に置く（標準ライブラリと git だけ）。検査を scripts/tests/ に足す。
   * 対象は docs/ の .md と `.claude/rules/`。docs/logs/ と、check-assets が大きさの上限を見ている文書は除く
   * 出すもの: 合計の大きさと前の月からの差、増えた量の多い順の上位10件（前の大きさ・今の大きさ・増えた量）。新しくできた文書・無くなった文書も分かるようにする
   * 前の月の値は、git の履歴（約1か月前の cloudflare）か、#304 の前の回のコメントから取る。2027-01-01 の最初の回から差が出る形を選ぶ。履歴を使うなら、足した job の時間がどれだけ延びるかを測ってログに書く
2. 前提のとおり既存の job に足し、定期実行のときだけ #304 に1つのコメントを書く。手動実行では書かずに、内容を実行サマリに出す。この処理が失敗しても、元の job の仕事（計測・検査の結果とコメント）を失敗させない。 `.claude/rules/workflows.md` のとおり、マージ前に作業ブランチで手動実行して、元の job の結果が変わらないことと、出る内容を確かめ、出た内容をログに写す。手動実行で外部の有料 API を呼ばない起動の仕方を選ぶ。
3. docs/notes/github-actions.md の該当の説明と、scripts/ の説明の一覧を直す（決まりに従う）。docs/decisions/operations.md に決定を記録し、CHAT-1223-GDI-01 の節の案12に「→ 済」（この指示）、案13・14・19に「→ 見送り: 2026-12-23（CHAT-1223-GDI-11）」の注記を付ける。 マージの後、#492 に、案12の結果と、20案がすべて片付いたことをコメントする（閉じない。ほかの系列の作業が残っているかは、#492 の本文とコメントを読んで報告に書く）。

止まる条件

* 前提が食い違う、#492 に作業中の着手中コメントがある（CHAT-1223-GDI-01〜10 のものを除く）
* 新しいワークフロー・job・権限・Secret・依存が無いと作れない
* マージ前の手動実行ができない、または元の job の結果が変わる
* origin/cloudflare との差分が次の範囲を出る: scripts/（新しいスクリプト）、scripts/tests/、`.github/workflows/`（足す先の1ファイルと、要れば run-monthly.yml のコメント）、docs/notes/github-actions.md、足す先のワークフローを説明する docs/notes/ の節、docs/notes/static-generation.md（スクリプトの説明）、docs/decisions/operations.md、docs/logs/。範囲の外の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
* 未マージの work/ ブランチが、足す先のワークフローの同じ job を変えている（別の job に足せるなら替えて進め、理由を報告に書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
