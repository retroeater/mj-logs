# CHAT-1224-AIV-06

- 着手日時: 2026-12-24
- 対象issue: #230
- ブランチ: work/1224-aiv
- 着手時HEAD: 8b65b25d05

## 指示

【Claude作成】Claude Code 向け指示：AI の印の件数が全件で取れる期間の境が動くかを確かめ、動くなら毎週集めて月の表に足し合わせる
Chat-Ref: CHAT-1224-AIV-06
マージ: 条件つき承認
貼る時機: 2026-12-24 09:00 JST の後（前に貼ると、日が替わったかを確かめられない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-aiv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-aiv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1224-aiv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、次の2つを確かめ、満たさなければ作業せず報告する。
   * このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致している
   * 今の時刻が 2026-12-24 09:00 JST（UTC の日付の変わり目）を過ぎている

目的
#230 の月次コメントの「AI の印（`utm_source`）」の件数が、月の前半だけ粗い数にならないようにする。
決定（2026-12-23、平野さん）

* 全件で取れる期間の境を 2026-12-24 以降に確かめ、日とともに動くなら、毎週集計して月末に足し合わせる形に直す

前提（チャット側。平野さんの決定ではない）

* CHAT-1223-AIV-05 の実測（2026-12-23 09:04・09:09 JST）: 2026-12-04 09:00 JST より前は、30分に区切っても約10件に1件の抜き取り。それ以後は全件。境が動くか固定かは分かっていない
* 境が動かない（12-04 のまま）なら、コードは変えず、docs と #230 に結果を書いて終える
* 境が動くなら、直し方の案: 既存の週次の運行（run-weekly）の中で、全件で取れる日の分だけを1日ごとに数えてリポジトリの CSV にためる。同じ日を取り直しても二重に数えない。月次の集計は、ためた日があればそれを使い、無い日だけをその場で取る。コメントには、抜き取りの日が残っていればその日を書く
* GitHub Actions の利用分は含まれる分を大きく超えているので、新しいワークフローは作らず、足す時間を最小にする。増える時間の見込みをログに書く
* #230 の CHAT-1223-AIV-05 のコメントにある「今回は入れなかった小さな案」4件は、コードを直すときだけ一緒に入れてよい

手順

1. CHAT-1223-AIV-05 と同じやり方で、日ごとの抜き取りの間隔を見て境を求め、前日の値と並べてログに書く。途中の判断は、動いていれば手順2へ、動いていなければ手順3へ
2. 毎週ためて月次で足し合わせる形にする。2026-12 分は、いま全件で取れる日と、CHAT-1223-AIV-05 のログにある日ごとの件数を使い、欠けを最小にする（CSV の列に要る情報が無い日は、推測で埋めず、その旨をログに書く）。マージ前に作業ブランチで手動実行（dry run）し、出る予定のコメントの全文をログに書く
3. docs/notes/github-actions.md「AI からの流入の集計（#230）」と docs/decisions/aio.md を直し、#230 に結果を1件コメントする

止まる条件

* 新しいワークフロー・Secret・依存・有料の契約が要ると分かった
* #230 に他セッションの着手中コメントがある
* リファラの表の数、転送の集計（#568）・フィードの集計（#304）・週次のほかの job の動きが、直す前と変わる
* 差分が次のほかに出る: `scripts/fetch_ai_referrals.py` とその検査、週次と月次の運行のうち AI の集計に関わる段（と、要る権限の渡し方）、`docs/ai-referrals/`、docs
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じスクリプト・同じ job を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（トークン・アカウントとゾーンの ID は書かない）
* マージは冒頭の「マージ:」の行のとおり。境が動く場合は、次の週次の運行と 2027-01-01 02:00 JST の月次の運行に間に合うかを「## 報告」に書く
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-AIV-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8b65b25d）: https://github.com/retroeater/mj-logs/tree/main/guide/8b65b25d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0de6246b.md
