# CHAT-1201-LGX-01

- 着手日時: 2026-12-01
- 対象issue: #698, #664
- ブランチ: work/1201-lgx
- 着手時HEAD: 8ee10b0

## 指示

【Claude作成】Claude Code 向け指示：#698 の催事の4件を HIDDEN_POSTS に足してマージし、#664（閉業の月次の判定）を閉じる Chat-Ref: CHAT-1201-LGX-01 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。平野さんがこの条件でのマージを 2026-12-01 にほかの問いと分けて認めた） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-lgx の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-lgx を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-lgx origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-12-01 の月次の運行（run-monthly.yml）の結果を受けて、log/ の月次の確かめを片付ける。#698 の「本文の語で外した投稿」4件を外したまま固定し（来月の一覧から消す）、初回の判定を確かめ終えた #664 を閉じる。
決定（2026-12-01、平野さん）

* #664: 12/1 の初回の判定で外れた 143店をそのまま受け入れ、#664 を閉じる
* #698 の4件（2126526781465530827・2121442344033796473・2119372281105539156・2119370337225990144）は、どれも期間限定の催事（餃子フェス・大つけ麺博）なので掲載の対象外のままにする（`HIDDEN_POSTS` に足す）
* 下の「止まる条件」をすべて満たせば、cloudflare へマージしてよい

前提（チャット側。平野さんの決定ではない）

* 12/1 の run-monthly（run 46468363464）のジョブ closed / convert の出力: 「Place Details を 1734回呼んだ（対象 1734店）。外す店 143店（前回 0店から 追加 143・戻す 0）、見つからない place_id 0件（外さない）」「本文の語（催事・再掲）で外した投稿（閉業の店を除く）: 4件」（チャット側が実行ログで確かめた。143店は対象の約8.2%で、CLOSED_MAX_SHARE 0.10 の内）
* #664 は Open、#698 は Open（チャット側が 2026-12-01 09:50 頃に REST で確かめた）
* `scripts/generate_log_pages.py` の `HIDDEN_POSTS`（64行目付近）に、大つけ麺博2026 の出店の行が「"投稿ID": "大つけ麺博2026 の出店"」の形ですでに並んでいる。同じ形で4行足す。理由の文の案: 2126526781465530827 は「餃子フェスの出店」、ほかの3件は「大つけ麺博2026 の出店」（投稿の本文を読んで合わなければ直してよい）
* 4件は今も本文の語（`body_word()`）で外れているので、`HIDDEN_POSTS` に足しても log/ の生成物は変わらない見込み（要確認）
* #698 の本文には「すべての節が0件になった月にこの issue を閉じる」「毎月1日に run-monthly.yml の closed と一緒に書き直す」とある。今閉じてよいか（来月の書き直しで閉じた issue をどう扱うか）は、run-monthly.yml のジョブ closed-issue の動きを読まないと分からない（要確認）

手順

1. #664・#698 の Open/Closed・最新のコメントを読み、上の前提と食い違えば止まる。両方に着手中のコメントを書く（#698 は本文を変えない）。
2. `HIDDEN_POSTS` に4件を足し、テストを通す。log/ を足す前と足した後で生成して比べ（生成の手順は docs/notes/log-page.md・CLAUDE.md に従う）、差分が無いことを確かめる。止まる条件に当たらなければ cloudflare へマージする。マージの後、本番の log/ にその4件が出ていないことを確かめる（15分たっても本番の反映が古いままなら、判断待ちにせず「未確認の項目」に回して完了にしてよい）。
3. #698 に、4件を `HIDDEN_POSTS` に足したこと（マージのコミット）をコメントする。run-monthly.yml の closed-issue ジョブの動きを読み、今閉じても来月の書き直しが壊れない（閉じた issue を開き直す・新しく起票するなどで続く）なら閉じ、壊れるなら開けたままにする。どちらにしたかと理由をログに書く。 #664 に、12/1 の初回の結果（上の「前提」の1つ目の出力を、このログの `## 経過` に引用したうえでそこから引用する）と、平野さんが 143店を受け入れたこと（2026-12-01）をコメントして閉じる。閉じる時点で残る作業があれば別の issue に起票する。 決定は docs/decisions/operations.md の LGV・LGN の節の今の内容を読んでから足す（同じ趣旨の記述があれば置き換え・拡張してよい）。

止まる条件

* 前提（issue の状態、`HIDDEN_POSTS` の形）が実物と食い違う
* テストが通らない（自分の変更で落ちると分かっているテストは直してよい）
* log/ の生成物の差分が0件でない（差分の行をすべてログに書いて止まる。シートの変化が混ざったと判断したときも、自分で許さず止まる）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `scripts/generate_log_pages.py` の `HIDDEN_POSTS` を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更なら止まらず、ログに書く）
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから生成・起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。生成が Sheets API の上限（429）で失敗したら、もう1回だけ試し、それでも失敗したら止まる
* マージ後の check-run の失敗のうち、今回の変更による失敗（log/ の生成・generate_log_pages.py のテスト）は止まる。無関係な失敗は原因をログに書いたうえで、残りの手順（本番の確かめ・issue のコメント・クローズ）を進めてよい
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-LGX-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1201-lgx
- ログ: https://github.com/retroeater/mj/blob/work/1201-lgx/docs/logs/CHAT-1201-LGX-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-lgx
- 確認用URL: なし
- マージ: 未
- issue: #698, #664
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8ee10b05）: https://github.com/retroeater/mj-logs/tree/main/guide/8ee10b05

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8ee10b05.md
