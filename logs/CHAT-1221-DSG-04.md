# CHAT-1221-DSG-04

- 着手日時: 2026-12-21
- 対象issue: なし
- ブランチ: work/1221-dsg-run
- 着手時HEAD: 438c42f88f

## 指示

【Claude作成】Claude Code 向け指示：queued のまま残っている「候補の調べもの」の run を取り消す（変わるのはログだけ）
Chat-Ref: CHAT-1221-DSG-04
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-dsg-run を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
research-candidates.yml（候補の調べもの）の run 47899610594 が 2026-12-07 から queued のまま残っている。後から動き出して意図しない調べもの（Claude API の費用と「候補」シートへの追記）が走らないよう、この run を取り消す。コード・ワークフロー・docs/notes は変えない（変わるのはログと決定だけ）。
決定（2026-12-21、平野さん）

* queued のまま残っている「候補の調べもの」の run（47899610594）に着手する

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 対処は「取り消す」。やり直しの実行はしない（同じワークフローはその後も success で動いている）
* 2026-12-21 10:55 JST ごろにチャット側が REST で確かめたこと:
   * run 47899610594: research-candidates.yml、event は workflow_dispatch、head_branch は cloudflare、created_at・updated_at とも 2026-12-07T19:13:05Z（2026-12-08 04:13 JST）、status は queued、ジョブは0件、run_attempt 1、actor は retroeater
   * 同じワークフローの 2026-12-07T15:00Z〜2026-12-09 の run はこの1本だけ。2026-12-16 以降の workflow_dispatch の run（直近8本）はすべて success
   * research-candidates.yml の concurrency は `group: research-candidates`・`cancel-in-progress: false`。この run が残っていても後の run は動いている
* queued のままになった原因は未確認（起動の時刻が GitHub の Actions の障害の時間帯に近い。要確認。原因を突き止められなくてもよい）
* 起動したときの入力（kind など）は REST からは読めない見込み（要確認）。読めなければ「不明」と書く
* 取り消しの案: `gh api -X POST repos/retroeater/mj/actions/runs/47899610594/cancel`。status が変わらなければ `…/force-cancel`（要確認。権限で拒否されたら別の手段を試さずに止まる）

手順

1. run 47899610594 の今の status・conclusion・ジョブの数を REST で読み、上の「前提」と食い違えば止まる（すでに completed なら取り消さず、その結論を報告して完了にする）
2. run を取り消し、status が completed・conclusion が cancelled になったことを確かめる。queued・in_progress・waiting・pending の run がほかに残っていないかを一覧し、報告に書く（残っていても取り消さない）
3. 2026-12-08 04:13 JST ごろにこの run を起動した指示を、ログ（`git log --all --grep` と docs/logs）・docs/decisions で探し、やり残しが無いかを報告に書く（見つからなければ「不明」）

止まる条件

* 「前提」が実物と食い違う（run がすでに completed のときは除く）、他セッションの着手中コメントがある
* 取り消しが権限判定で拒否された、または force-cancel でも status が変わらない（別の手段を試さずに止まる）
* run が in_progress に変わっていた（動き出している。取り消さずに、ジョブの状態を報告して止まる）
* docs/logs・docs/decisions のほかを変える必要が出た

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（取り消しの前後の status・conclusion、ほかに残る run の一覧、起動した指示とやり残しの有無を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-DSG-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97b7eca0）: https://github.com/retroeater/mj-logs/tree/main/guide/97b7eca0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/619e9013.md
