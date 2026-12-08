# CHAT-1208-EXV-02

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-exv
- 着手時HEAD: 8835cac052

## 指示

【Claude作成】Claude Code 向け指示：llms.txt のプロテストの行から本数を外し、CHAT-1208-EXV-01 の判断待ちへの回答を記録する
Chat-Ref: CHAT-1208-EXV-02
マージ: 承認済み（チャットで。2026-12-08 16:50、平野さん。条件つき: サイトのファイルの差分が llms.txt のプロテストの1行だけであること。外れたらマージせずに止まる）
作業ブランチ: クラウドセッションで実行する。work/1208-exv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-exv の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-EXV-01 の「判断が必要なこと」2件に平野さんが答えた。llms.txt のプロテストの行を、動画を足しても古くならない形に直し、2件の回答を記録する。

### 決定（2026-12-08、平野さん）
- シート「プロテスト」の -PoeE0Bm2sE の出演者の並びを「部谷幸則、本田朋広」に変えたのは意図したもの。このままでよい（16:47）
- llms.txt のプロテストの行は、本数を書かない形（例「動画の一覧」）に直す（16:49）
- サイトのファイルの差分が llms.txt のその1行だけなら、確認なしで cloudflare へマージしてよい（16:50）

### 前提（チャット側。平野さんの決定ではない）
- llms.txt は手書き（CLAUDE.md の「`llms.txt`…は手書き」）。今のプロテストの行に「動画12本の一覧」とある（CHAT-1208-EXV-01 の報告から。要確認）
- 直した後の文面はチャット側の案（「…動画の一覧」）。ほかの番組の行の書き方にそろえてよい
- ほかの番組の行に本数が書かれていても、この指示では直さない（数えて報告だけする）

## 手順
1. llms.txt のプロテストの行を読み、本数（「12本」）を外した形に直す。ほかの行で動画・ページの本数を書いている行があれば、行と本数を表でログに書く（直さない）
2. CHAT-1208-EXV-01 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1208-EXV-02` を足す。上の「決定」を docs/decisions/exam.md に足す
3. 差分を確かめて、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする

## 止まる条件
- llms.txt にプロテストの行が無い、または「12本」の書き方が報告と違う（今の行を引用して止まる）
- サイトのファイル（docs/ の外）の差分が llms.txt のプロテストの1行以外にもある（マージせずに止まる）
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが llms.txt の同じ行を変えている（確かめは `git branch -r --no-merged origin/cloudflare`。同じファイルの別の行なら止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-EXV-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-exv
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8835cac0）: https://github.com/retroeater/mj-logs/tree/main/guide/8835cac0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
