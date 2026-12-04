# CHAT-1204-PCR-04

- 着手日時: 2026-12-04
- 対象issue: #668
- ブランチ: work/1204-pcr
- 着手時HEAD: 09597fa05

## 指示

【Claude作成】Claude Code 向け指示：PCR-03 の続き（week3 の衝突は origin/cloudflare の版を採る・残りの決定を入れてマージする） Chat-Ref: CHAT-1204-PCR-04 マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる 貼る時機: いつでも（CHAT-1204-PCR-03 は判断待ちで止まっている） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1204-pcr を続けて使う（PCR-01〜03 の変更の上に積むため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで `workers/ask/test/week3.test.mjs` が衝突したら、origin/cloudflare の版をそのまま採る（下の決定1）。ほかの生成物でない文書の衝突は、両方の変更が両立するもの（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1204-PCR-03 の判断待ち（`week3.test.mjs` の衝突）への平野さんの回答を入れ、PCR-03 の残りの決定を実装してマージする。
決定（2026-12-04、平野さん）

* PCR-03 の判断待ちへの回答（Code の案のとおり）: `week3.test.mjs` の衝突は origin/cloudflare の版（CHAT-1204-AIC-62 の直し）をそのまま採り、このブランチの week3 の直し（PCR-02 の b53bc6959）は捨てる。PCR-02 の決定1・PCR-03 の決定4（week3 のテストを直す）は AIC-62 で満たされたものとして、この指示の対象から外す
* それ以外の PCR-03 の「決定」（決定1〜3・例外の一覧）はそのまま有効
* マージは PCR-03 の「決定」のマージの条件1〜8のとおり（条件付きで承認）。ただし条件5の差分の範囲から `workers/ask/test/week3.test.mjs` を外す（取り込んだ後、このブランチと origin/cloudflare で `week3.test.mjs` に差が無いこと）。条件1のテストは、AIC-62 の版の week3 を含めて全部通ること

前提（チャット側。平野さんの決定ではない）

* PCR-03 のログ（`## 経過`・`## 報告`）のとおり、決定1〜3の実装とその後の確かめは、まだ行っていない
* 分けた job が本番で初めて動くのは、`update-live-channel` は翌朝の run-daily、`fetch-gsc` は 1/1 の run-monthly。チャット側が確かめる

手順

1. 用意: 作業ブランチを用意し、PCR-03 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1204-PCR-04` を足す。origin/cloudflare を取り込み（week3 の衝突は上の決定のとおり）、未マージの work/ ブランチと、変えるファイルの重なりを確かめる
2. 直す: PCR-03 の決定1〜3と例外の一覧を入れる。docs（`docs/notes/github-actions.md`・`docs/decisions/security.md`）に、PCR-02 の判断待ちへの回答と、この指示の回答（week3 は AIC-62 で満たされた）を足し、後の指示に回したもの（共通の部品 `commit-push`・`upsert-issue`、`fetch-redirect-counts.yml`・`fetch-youtube.yml`、知らせの5段、`regenerate-saikyo.yml:abema`）を一覧で書く
3. 確かめてマージ: テスト、2本の手動実行、bare の4通り、zizmor の比べ、サブエージェントのレビューを行い、マージの条件をすべて満たせばマージする。#668 に、直したもの・後の指示に回したもの・マージの SHA をコメントする（本文・状態・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* PCR-03 の「止まる条件」のとおり（取り込みの衝突は上の「作業ブランチ」の行に従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手動実行の run の URL、bare の4通りの結果（push の段と分けた job ごと）、zizmor の件数（両方）、走査のテストの結果（origin/cloudflare で落ちたワークフロー・job・段の一覧と、作業ブランチの例外の一覧）、マージの条件1〜8の成否を表で書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PCR-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 42671ec3）: https://github.com/retroeater/mj-logs/tree/main/guide/42671ec3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/42671ec3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fa882bac.md
