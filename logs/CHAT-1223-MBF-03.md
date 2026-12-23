# CHAT-1223-MBF-03

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-eks
- 着手時HEAD: 7c643b117f

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1223-EKS-22 の判断待ちへの回答（規則2 は案A）と、規則3つのマージ

Chat-Ref: CHAT-1223-MBF-03

マージ: 承認済み（チャットで）。範囲は docs だけ（docs/notes・docs/decisions・docs/logs）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-eks への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-eks を続けて使う（CHAT-1223-EKS-22 が足した規則を一緒にマージするため。EKS の系列は MBF が引き継いだので、Chat-Ref の識別子とブランチ名が違うのは意図どおり）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1223-EKS-22 が判断待ちで止めた2つの問いに答え、EKS の振り返りから出た規則3つを cloudflare に入れる。

### 決定（2026-12-23、平野さん）
- 規則2（未マージの work/ との重なり）は、CHAT-1223-EKS-22 の報告の案A にする: 2026-12-18（docs/decisions/operations.md の CHAT-1218-RDR-16）の決定「チャット側では重なりを見ず、Code の確かめだけにする」は変えず、「見ていない」ことの書き方だけを足す
- CHAT-1223-EKS-22 が足した規則1（実機で確かめるページの選び方）・規則3（数値の止まる条件）と一緒に、cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 案A の文面（CHAT-1223-EKS-22 の報告の案。置き場所と細かい語は Code が決めてよい）: 「未マージの work/ の数・有無・重なりは、チャット側では見ないので前提に書かない（チャット側の clone は cloudflare しか取らず、0件に見える）」。あわせて、docs/notes/chat-routines.md「どの指示でも」の「最初の指示」の項に残っている「未マージの work/ ブランチ」の語を外す
- 知見 → 選んだ層 → 理由（足すのは規則2 の分だけ。規則1・3 の表は CHAT-1223-EKS-22 の指示にある）

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| チャット側が、確かめていない未マージの work/ を「0件」と前提に書いた（CHAT-1221-EKS-15。実物は10本）。「最初の指示」の項には、12/18 の決定と食い違う「未マージの work/ ブランチを見る」の語が残っている | ガイド文: 古い語を外し、「前提に書かない」の1行を足す | 前提はチャット側が書く自由文で、テストや hook では当否を確かめられない。重なりそのものは Code の着手前の確かめが既に見ている |

## 手順
1. 案A を入れ、12/18 の決定と食い違う語がほかのガイド文に残っていないかを検索して、残っていれば同じ形に直す
2. 記録を直す: docs/decisions/operations-reviews.md と operations.md の CHAT-1223-EKS-22 の節の「平野さんの判断待ち」を、上の決定に合わせて直す。前のログ（docs/logs/CHAT-1223-EKS-22.md）の `## 報告` の状態の末尾に「 / 続き: CHAT-1223-MBF-03」を足す
3. cloudflare を取り込み、検査をやり直して、マージする

## 止まる条件
- 差分が docs/notes・docs/decisions・docs/logs の外に出る
- 規則1・3 の文面が、CHAT-1223-EKS-22 の報告の「足した文面」と違っている
- 案A の1行と、外す語・食い違う語の直しのほかに、規則の意味が変わる直しが要る（直さずに報告する）
- 未マージの work/ ブランチが、docs/notes/chat-routines.md の同じ項を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。足した・外した文面を引用する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-MBF-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/78274806.md
