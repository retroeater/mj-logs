# CHAT-1208-GDV-02

- 着手日時: 2026-12-08
- 対象issue: #492
- ブランチ: work/1208-gdv
- 着手時HEAD: c4c8667570

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1208-GDV-01 で整理したガイド文書4本を cloudflare へマージする
Chat-Ref: CHAT-1208-GDV-02
マージ: 承認済み（チャットで。この指示文を貼ることが承認）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1208-gdv を続けて使う（CHAT-1208-GDV-01 の整理をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-GDV-01（判断待ち）で整理した4文書（CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md）と、移し先（docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md）を、新しい変更を足さずに cloudflare へマージする。

### 決定（2026-12-08、平野さん）
- CHAT-1208-GDV-01 の整理後の4文書（チャット側が差分を全部読み比べた）を cloudflare へマージしてよい（この指示文を貼ることが承認）

### 前提（チャット側。平野さんの決定ではない）
- チャット側は 2026-12-08 に work/1208-gdv（先頭 c4c8667）と origin/cloudflare の差分を読んだ。差分は CLAUDE.md・docs/handover.md・docs/instruction-template.md・docs/notes/chat-side-operations.md・docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md・docs/logs/CHAT-1208-GDV-01.md の8ファイルだけ（要確認）
- 読み比べの結果: 規則・止まる条件・決定の内容の欠けは見つからなかった。外れた issue 番号は handover.md の #5・#378（閉じた issue の済んだ記述）と chat-side-operations.md の #440（「#440 より前も載る」の括弧）で、archive の節に残っている
- サイズ（GDV-01 の報告）: CLAUDE.md 22,672・handover.md 22,360・chat-side-operations.md 20,988・instruction-template.md 10,545
- GDV-01 の後、origin/cloudflare は7コミット進んでいるが、上の8ファイルは変えていない（2026-12-08 07:30 頃の時点。要確認）
- docs だけの push なので本番のビルドは走らない見込み（docs/notes/cloudflare.md の Build watch paths の表）。ガイド文書とログは mj-logs に写る
- GDV-01 が残した2点（CLAUDE.md「作業ログ」の「ログの push が済むまで…ブランチ操作を始めない」と共通手順の順の食い違い、`scripts/cleanup_logs.py`・`cleanup-logs.yml` の無い項への参照）は、この指示では直さない（別の指示にする）
- 変える範囲は docs/logs/・docs/decisions/ と、取り込みの merge だけ。4文書と移し先の中身は GDV-01 の形のまま変えない

## 手順
1. docs/logs/CHAT-1208-GDV-01.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1208-GDV-02` を足す。#492 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. origin/cloudflare を取り込み、再検証する: (a) `git diff --name-only origin/cloudflare...HEAD` が前提の8ファイルとこの指示のログ（と決定）だけ (b) `python3 -m unittest discover -s scripts/tests` が通る (c) 4文書の `wc -c` が GDV-01 の報告と同じで、check-assets.yml の check-run が success（警告なし）。
3. 2 が全部通ったら cloudflare へマージし、docs/decisions/operations.md の CHAT-1208-GDV-01 の節の「未マージ」を直して、この指示の決定を足す。#492 に完了のコメント（マージした旨と4文書の前後のサイズ。#492 は閉じない）を書く。GDV-01 のログの状態を「完了」に、「判断が必要なこと」を「なし（回答: マージを承認。残した2点は別の指示）」に直す。

## 止まる条件
- 0章の確認が一致しない、#492 にほかのセッションの着手中のコメントがある
- 手順2 の (a)〜(c) のどれかが通らない（マージせずに止まる）
- 取り込みで衝突した。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- 4文書・移し先の中身を変える必要が出た（変えずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-gdv
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv/docs/logs/CHAT-1208-GDV-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv
- 確認用URL: なし
- マージ: 未
- issue: #492
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7ee18d97）: https://github.com/retroeater/mj-logs/tree/main/guide/7ee18d97

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md
