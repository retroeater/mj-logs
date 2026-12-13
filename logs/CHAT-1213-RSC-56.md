# CHAT-1213-RSC-56

- 着手日時: 2026-12-13
- 対象issue: #388
- ブランチ: work/1213-rsc（調べのコードと実行。origin/cloudflare 9602b825d5 から新しく作った。マージしない）・work/1213-rsc-log（ログと決定）・work/1213-rsc-old（ローカルだけ、062abb6b47）
- 着手時HEAD: 9602b825d5（work/1213-rsc-log を origin/cloudflare へ早送りしたもの）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1213-RSC-55 の続き。ローカルの古い work/1213-rsc を work/1213-rsc-old に名前を変えて残し、work/1213-rsc を新しく作って、在籍の連盟プロ全員の書籍を楽天ブックスで引く Chat-Ref: CHAT-1213-RSC-56 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示〉（このログ・CHAT-1213-RSC-55 のログの直しだけを work/1213-rsc-log から入れる。work/1213-rsc・work/1213-rsc-old のコードはマージしない） 作業ブランチ: クラウドセッションで実行する。CHAT-1213-RSC-55 と同じセッションで続ける。まずローカルの work/1213-rsc（062abb6b47、RSC-54 の種別 O のコード）を `git branch -m work/1213-rsc work/1213-rsc-old` で名前を変えて残す（push しない・消さない）。そのうえで work/1213-rsc を origin/cloudflare から新しく作る（`checkout -B` は使わない）。ローカルの work/1213-rsc が 062abb6b47 でなければ止まる。新しいセッションで貼られて古いブランチが無ければ、名前の変更は飛ばして作る。ログは work/1213-rsc-log を使う（マージ済みなら origin/cloudflare へ早送り） 作業ブランチの片付け: work/1213-rsc-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1213-rsc はマージせず、削除もしない（終わったら平野さんが画面で消す）。work/1213-rsc-old はローカルだけに残す 貼る時機: いつでも（CHAT-1213-RSC-55 と同じセッションに貼る） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-rsc と work/1213-rsc-log の作成と push、ローカルの work/1213-rsc の work/1213-rsc-old への名前の変更を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-RSC-55 は、ローカルに古い work/1213-rsc が残っていたため作業ブランチを用意できずに止まった（チャット側の指示文の見落とし）。その判断待ちへの回答として、古いブランチの名前を変えて残し、RSC-55 の手順1・2（楽天の書籍検索での全員の調べ）をそのまま行う。RSC-55 の「決定」「前提」「手順」「止まる条件」はそのまま生きる（CHAT-1213-RSC-55 のログの `## 指示`）。違うのは作業ブランチの用意と手順3だけ。
決定（2026-12-13、平野さん）

* RSC-55 の判断待ち1への回答: (a) ローカルの古い work/1213-rsc を work/1213-rsc-old に名前を変えて残し、work/1213-rsc を origin/cloudflare から新しく作る（10:10 ごろ）

手順

1. CHAT-1213-RSC-55 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1213-RSC-56` を足し、「判断が必要なこと」を「なし（回答: (a)。CHAT-1213-RSC-56 で記録した）」に直す（手順3で入れる）
2. 冒頭の「作業ブランチ」のとおりにブランチを用意し、RSC-55 の手順1・2を行う。結果（回ごとの run・件数・表A・表B）はこのログの `## 経過` に書く
3. work/1213-rsc-log でこのログと RSC-55 のログの直しを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-13（CHAT-1213-RSC-56、…、#388）」の節で書き、cloudflare へマージする。#388 にはコメントしない

止まる条件

* RSC-55 の止まる条件のどれか
* ローカルの work/1213-rsc が 062abb6b47 でない
* work/1213-rsc-log の差分が、このログ・CHAT-1213-RSC-55 のログ・docs/decisions/pros.md の外に出る

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（work/1213-rsc-log だけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-RSC-56.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9602b825）: https://github.com/retroeater/mj-logs/tree/main/guide/9602b825

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9602b825/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9602b825/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9602b825/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9602b825/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9602b825/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9602b825/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
