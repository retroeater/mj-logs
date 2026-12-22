# CHAT-1222-OPS-04

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-ops-audit
- 着手時HEAD: 5a59c42d7b

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1222-OPS-03 で止めた work/1222-ops-audit を cloudflare へマージする
Chat-Ref: CHAT-1222-OPS-04
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-audit を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-audit の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1222-ops-audit を続けて使う（CHAT-1222-OPS-03 の成果物をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1222-OPS-03 が判断待ちで止めた差分（prompt-audit の #1・#3・#4・#5 の直し）を、新しい変更を足さずに cloudflare へマージする。
決定（2026-12-22、平野さん）

* CHAT-1222-OPS-03 の差分を、このまま cloudflare へマージしてよい（案 A。CLAUDE.md「ブランチ運用」の行で `.claude/rules/workflows.md` を2回指している重複を直してからマージする案 B は採らない）

前提（チャット側。平野さんの決定ではない）

* チャット側が work/1222-ops-audit の差分を読み、変わる文面（CLAUDE.md の2行、`.claude/skills/domain-modeling/SKILL.md` の1段落、`.claude/skills/grilling/SKILL.md` の1行、docs/notes/skills.md の3か所）を平野さんにチャットで示した。その時点の差分は8ファイル（上の4つと docs/decisions/automation.md・docs/decisions/operations.md・docs/logs/CHAT-1222-OPS-01.md・docs/logs/CHAT-1222-OPS-03.md）、CLAUDE.md は 22,315 バイト
* マージで動く自動処理の見込み: 変わるのは docs/・CLAUDE.md・`.claude/skills/` だけで、生成スクリプト・生成物・ワークフローは変わらないので、regenerate-page.yml による生成物の変更は無い見込み（要確認。起動されたかと結果を手順3で確かめる）。mj-logs への同期でガイドの版が進む

手順

1. origin/cloudflare を取り込み、差分（`git diff origin/cloudflare...HEAD --stat`）が前提の8ファイルとこの指示のログ・決定だけであることを確かめる。取り込みの後に、4文書の上限の検査（check-assets.yml の該当の手順と同じ計算）と `python3 -m unittest discover -s scripts/tests` を作業ブランチで通す（docs だけの変更で落ちるテストを先に見つけるため）。
2. docs/logs/CHAT-1222-OPS-03.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1222-OPS-04` を足し、「判断が必要なこと」のマージの可否に回答（マージしてよい、2026-12-22）を書き足す。新しい変更は足さない。
3. CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおりに cloudflare へマージする。マージの後、Workers Builds の check-run と、マージで起動されたワークフロー（regenerate-page.yml など）の結果を確かめ、生成物の変更の有無をログに書く。

止まる条件

* 手順1の差分が前提の8ファイルとこの指示のログ・決定のほかに及ぶ（マージせずに止まる）
* 4文書の上限の検査かテストが通らない（マージせずに止まる。上限は上げない）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）。CLAUDE.md の OPS-03 が変えた2行そのものが衝突したときは、解かずに止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* マージの後の check-run が失敗した（状態を報告に書いて止まる。戻す操作は行わない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b30219c9）: https://github.com/retroeater/mj-logs/tree/main/guide/b30219c9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b30219c9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
