# CHAT-1216-FCS-36

- 着手日時: 2026-12-16（JST）
- 対象issue: #769
- ブランチ: work/1216-fcs-paren

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の「第k節終了時点」の括弧を全角にそろえ、#769 の小さな直し2件（言い方）をまとめて直す Chat-Ref: CHAT-1216-FCS-36 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たしたときだけ。2026-12-16 に平野さんが単独の問いで認めた） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1216-fcs-paren を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
昇降級予測 houou/forecast/ の節の表示「第k節終了時点(全N節)」「第k節終了時点(最終結果)」の括弧が半角で、ページのほかの括弧（全角）とそろっていない（CHAT-1216-RSC-73 の点検 No.12）。これを全角にそろえる。あわせて、#769 の「小さな直し」2件（CHAT-1215-FCS-32 の自己レビュー2回目の軽微な指摘。言い方だけ）を直す。
決定（2026-12-16、平野さん）

* No.12（括弧の半角）: 直す。#769 の小さな直し2件と1本の指示にまとめる
* マージ: 下の「止まる条件」をすべて満たせば、プレビューを待たずにマージしてよい（単独の問いで承認）
* （同日の FCS-35 の記録のとおり、No.3・4・5・17・20 は直さない。この指示では触れない）

前提（チャット側。平野さんの決定ではない）

* チャット側が cloudflare で読んだこと: assets/houou_forecast.js の 647 行あたりの `roundOut.textContent = '第' + state.round + '節終了時点' + (term.live ? '' : final ? '(最終結果)' : '(全' + unit.rounds + '節)');` が半角の括弧2組を含む。assets/houou_race.js・assets/ouka_race.js に同じ表記は無かった。ほかに同じ文字を組み立てる箇所（生成スクリプト・テストの期待値など）があるかは（要確認）。あれば同じく全角にそろえてよい（範囲に含める）
* 小さな直し2件（#769 の本文「小さな直し」の項）:
   1. `scripts/tests/test_table_row_link.py` の docstring と docs/notes/design.md「4. 部品」の「行全体のリンク（表）」は、「2026-12-15 に iPhone 12 mini・iOS 26.6.1 で再現」の後に pro/（CHAT-1209-PRP-145）と昇降級予測を並べていて、pro/ も 2026-12-15 に再現したと読める。pro/ は 2026-12-09（iPhone 12 mini・iPhone 12、版の記録なし）、昇降級予測は 2026-12-15（iOS 26.6.1）と分けて書く（style.css のコメントは FCS-32 で既に分けてある）
   2. 同じテストの `簡略化:` の行は「括弧の中の結合子〈見逃す〉」と書いているが、`:has(> tr)`・`td:not(.x tr)` のように主語が tr でないのに落とす誤検出もある。そのことを足す（検査の中身は変えない）
* 変えるファイルが未マージの work/ ブランチと重なるかは、`git branch -r --no-merged origin/cloudflare` で確かめる（チャット側は確かめていない）

手順

1. #769 が Open で他セッションの着手中コメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。未マージの work/ ブランチと、変えるファイル（assets/houou_forecast.js・scripts/tests/test_table_row_link.py・docs/notes/design.md）の重なりを確かめる
2. 括弧を全角（`（最終結果）`・`（全N節）`）にし、小さな直し2件を直す。同じ表記を期待するテストがあれば合わせる。docs/decisions/houou.md の「2026-12-16（CHAT-1216-FCS-35）」の節の後に、この指示の決定と直した内容を「2026-12-16（CHAT-1216-FCS-36）」として足す。origin/cloudflare を取り込み、テスト（Python・JS）と公開対象の検査（check-assets）を回し、止まる条件に当たらなければ cloudflare にマージする
3. マージ後、Workers Builds の成否を確かめ、本番の `https://ryoei.pro/houou/forecast/?v=<未使用の値>` で過去の期（例: 第43期前期のあるリーグ）の途中の節と最後の節を選び、表示が「第k節終了時点（全N節）」「第k節終了時点（最終結果）」になっていることを確かめる。#769 の本文の「小さな直し」の2つのチェックを入れる指示は出さない（本文は変えない）。結果を #769 にコメントする（No.12 と小さな直し2件を済ませた旨）

止まる条件

* #769 が Open でない、または他のセッションの着手中のコメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ行・同じ docstring・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 差分が、括弧の全角化（JS の該当の行と、同じ表記を組み立てる・期待する箇所）、test_table_row_link.py の docstring と `簡略化:` の行、docs/notes/design.md の該当の文、docs/decisions/houou.md、このログのほかに及ぶ（マージせずに止まる）
* テストが1つでも通らない、または check-assets が失敗した（マージせずに止まる。報告に check の run を必ず書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* マージの後に本番で表示が全角になっていない、または表示が崩れている（cloudflare を戻す変更はせず、直ちに報告する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、本番で確かめたことを書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-FCS-36.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 77fdde3f）: https://github.com/retroeater/mj-logs/tree/main/guide/77fdde3f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00156293.md
