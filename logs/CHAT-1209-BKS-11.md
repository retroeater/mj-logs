# CHAT-1209-BKS-11

- 着手日時: 2026-12-09
- 対象issue: #692
- ブランチ: work/1209-bks
- 着手時HEAD: dedb584958（origin/cloudflare。work/1209-bks を fast-forward）

## 指示

【Claude作成】Claude Code 向け指示：（CHAT-1209-BKS-10 の続き）books/ の廃止の後片付け。/img/ogp.png は promo_video が使うので残し、文書とコメントだけ直す Chat-Ref: CHAT-1209-BKS-11 マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たさなければマージせず止まる 貼る時機: CHAT-1209-BKS-10 の完了または判断待ちの後（BKS-10 と同じセッションでよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-bks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。BKS-10 のログが cloudflare に入ってマージ済みなら origin/cloudflare から作り直す） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1209-BKS-10 の「判断が必要なこと」に答え、books/ の廃止の後片付けのうち、文書とコメントの直しを行う。
決定（2026-12-09、平野さん。BKS-10 の決定のまま）

* ③ `/img/ogp.png` は「ほかが参照していなければ消す」と決めていた。promo_video が使っているので消さない（BKS-10 の判断1）。promo_video の締めの画面を替えることもしない
* 下の「止まる条件」に当たらなければ、プレビューの確認なしでマージしてよい

前提（チャット側。平野さんの決定ではない）

* 判断2: work/1205-top（TOP-38 の元のブランチ）は、TOP-38 の内容が cloudflare に入っているので、static-generation.md の books/ の行は重なっていても直してよい（work/1205-top の片付けは TOP の系列の領分で、この指示では触らない。ログに書いておく）
* 判断3: docs/notes/cloudflare.md の行は BKS-08 で印を足し済みなので直さない。docs/decisions/cloudflare.md の books/ の行は決定の記録なので直さない（Code の見込みのとおり）
* 判断4: 古いコメントは `scripts/generate_saikyo_pages.py`・`scripts/generate_video_wayhome.py` の2か所に加え、`scripts/lib/wayhome.py` の2か所（BKS-10 の時点で 43・427）も同じ形で直す。直し方は「books/ の og:image だった」旨を消し、今の用途（promo_video の締めの画面など、docs/notes/ogp.md のとおり）に合わせる
* 行番号は BKS-10 の時点のもの。取り込み後の実物で探し直す

手順

1. CHAT-1209-BKS-10 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1209-BKS-11` を足す。#692 に着手中のコメントを書く。直す箇所（static-generation.md の books/ の行・コメント4か所）を取り込み後の実物で表にしてログに書く。
2. 表のとおりに直す。コメントを直したスクリプトで作るページを作り直して差分が0であること、`scripts/tests/` の全件を確かめてログに書く（スプレッドシートを読み書きする実行〈ほかのセッションの分を含む〉が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。
3. 「止まる条件」に当たらなければ cloudflare へマージし、#692 に結果（直したもの・`/img/ogp.png` は promo_video のため残したこと・マージの SHA）をコメントする。

止まる条件

* コメントを直したスクリプトで作り直したページの差分が0にならない
* `scripts/tests/` のテストが1件でも失敗する
* 作業ブランチの差分に、手順1の表と `docs/logs/` 以外のファイルの変更が入る（取り込みで入るものを除く）
* work/1205-top 以外の未マージの work/ ブランチが同じ箇所を変えている、または取り込みで両立しない衝突になる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-BKS-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1209-bks
- ログ: https://github.com/retroeater/mj/blob/work/1209-bks/docs/logs/CHAT-1209-BKS-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-bks
- 確認用URL: なし
- マージ: 未
- issue: #692
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8f1e748e）: https://github.com/retroeater/mj-logs/tree/main/guide/8f1e748e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8f1e748e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8f1e748e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8f1e748e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8f1e748e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8f1e748e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8f1e748e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0272c5f1.md
