# CHAT-1207-AIC-85

- 着手日時: 2026-12-07
- 対象issue: なし
- ブランチ: work/1207-aic
- 着手時HEAD: abd7047bdc

## 指示

【Claude作成】Claude Code 向け指示：docs/notes/glossary.md の古い参照1行を直す Chat-Ref: CHAT-1207-AIC-85 マージ: ドキュメントのみなので完了報告のうえ cloudflare へ入れてよい（変わるのは docs/notes/glossary.md・docs/logs だけ） 貼る時機: いつでも（CHAT-1207-AIC-84 の変更は cloudflare に入っている〈074bfdbfb3・79ce2e17e0〉） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-aic の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1207-aic を続けて使う（CHAT-1207-AIC-84 と同じ）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ origin/cloudflare から作り直してよい。手順は docs/notes/cloud-sessions.md「作業ブランチの用意」 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1207-AIC-84 の報告の「判断が必要なこと」で見つかった、docs/notes/glossary.md の古い参照を直す。
決定（2026-12-07、平野さん）

* glossary.md 55行目あたりの「docs/instruction-template.md の「シート・SNS ブックなどデータが変わった後」など」の参照を、今の場所に直す（AIC-84 への答え）

前提（チャット側。平野さんの決定ではない）

* 今の場所は `docs/notes/sheet-instructions.md`（AIC-84 で chat-routines.md から移した。チャット側が mj-logs の guide/8514ca78 で読んだ）。見出しの言い回しが移した先で変わっていれば、実物に合わせる
* 直すのは参照の場所だけで、glossary.md のその行のほかの文（「スプレッドシート」と「シート」の書き分け）は変えない
* glossary.md のほかの行にも、AIC-84 で移した7行の元の場所を指す参照があれば、同じように直してよい（無ければ何もしない）

手順

1. glossary.md と、docs/ 全体で、AIC-84 で移した7行の元の場所（instruction-template.md・chat-side-operations.md・chat-routines.md の該当の節）を指す参照を grep し、表（ファイル・行・今の参照・直すか）を `## 経過` に書く。docs/notes/glossary.md の外にあれば、直さずに表に書くだけにする（範囲の外）
2. glossary.md の該当の行を直し、検査のテスト全体（check-assets と同じもの）を流して通ることを確かめてから cloudflare に入れる

止まる条件

* 該当の行が無い・参照先が sheet-instructions.md に無く、どこを指すべきか判断が要る
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が glossary.md の同じ行を変えている。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で3回とも実行されない（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した行の前後と、glossary.md の外で見つかった参照があればその表を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-85.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 343685b1）: https://github.com/retroeater/mj-logs/tree/main/guide/343685b1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/343685b1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/343685b1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/343685b1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/343685b1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/343685b1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/343685b1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md
