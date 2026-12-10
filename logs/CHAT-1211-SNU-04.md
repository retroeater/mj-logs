# CHAT-1211-SNU-04

- 着手日時: 2026-12-11
- 対象issue: なし
- ブランチ: work/1211-snu
- 着手時HEAD: 0a7e2d9

## 指示

【Claude作成】Claude Code 向け指示：最終報告の「前の形で終えてもよい」の項（期限つきの暫定）を docs/logs/_template.md から消す
Chat-Ref: CHAT-1211-SNU-04
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1211-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-11-27 に最終報告を2行の形に変えたとき、前の形の完了条件を持つ指示のために置いた暫定の項を、外す条件（2026-12-11 以降・該当する未完了の指示が無い）がそろったので消す。変更は docs のみ（docs/logs/_template.md の1項目と docs/decisions・docs/logs）。

### 決定（2026-12-11、平野さん）
- この指示は、完了報告のうえ cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 消す条件がそろったと見た。暫定の項と外す条件は docs/decisions/operations.md の「2026-11-27（CHAT-1127-SNU-02）」の節の指示でチャット側の案として入れたもの（_template.md の項そのものに条件が書いてある）
- 消す項（チャット側が mj-logs のガイド ed83a89b で見た。50行目）: 「この形より前に貼られた指示文の完了条件にある前の形（「ログ（公開）:」と「Chat-Ref:」の行）で終えてもよい（2026-12-11 以降、前の形を完了条件に持つ未完了の指示が無くなったらこの項を消す）」
- チャット側が 2026-12-11 06:00 JST に mj-logs の logs/（506件）で見た結果: `## 指示` 欄に前の形の完了条件（「最後の行に Chat-Ref」「Chat-Ref の行の直前に」）を持つログは13件。状態は完了7件（CHAT-1115-NWS-07・CHAT-1115-RSC-31・CHAT-1116-LVP-21・22・27・CHAT-1123-AIC-54・CHAT-1123-RSC-35）、判断待ち6件（CHAT-1028-LGN-01・CHAT-1103-RYO-05・CHAT-1104-PRP-14・18・19・20）。`## 報告` の無いログは無し。判断待ちの6件は最終報告を出し終えていて、続きは新しい番号の指示になるので、これから前の形で最終報告を出す指示は無いと見た
- mj-logs に写っていない（mj の作業ブランチだけにある）ログは、チャット側からは見えない（要確認）
- 前の形に触れる記述は、ガイドの中ではこの1項だけと見た（docs/decisions の過去の行を除く。要確認）

## 手順
1. mj の全ブランチの docs/logs/ で、`## 指示` 欄に前の形の完了条件を持ち、`## 報告` が無い・状態が着手中のログが無いことを確かめる（一覧をログに書く）。あれば、消さずに止まる
2. docs/logs/_template.md「ターミナルへ返す最終報告」の上の1項を消す。`git grep -n` でリポジトリ全体（docs/decisions の過去の行・docs/logs・docs/notes/handover-archive-2026.md を除く）から、この項を指す記述が残っていないことを確かめ、あれば合わせて直す。docs/decisions/operations.md に今回の決定と「暫定の項を消した」ことを足す
3. 消した後の「ターミナルへ返す最終報告」の節をログにそのまま引用する

## 止まる条件
- 手順1で、前の形の完了条件を持つ実行中の指示が見つかった（Chat-Ref の一覧を書いて止まる）
- 消す項が見当たらない、または文面が上と違って外す条件が変わっている
- 他セッションの着手中コメントがある、未マージの work/ ブランチが docs/logs/_template.md の同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 変わるファイルが docs/logs/_template.md・docs/decisions・docs/logs のほかに出た（手順2で直す記述が見つかったときは、そのファイル名と行を書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SNU-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed83a89b）: https://github.com/retroeater/mj-logs/tree/main/guide/ed83a89b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed83a89b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0015a112.md
