# CHAT-1219-WKP-70

- 着手日時: 2026-12-19
- 対象issue: #789
- ブランチ: work/1219-wkp
- 着手時HEAD: 1ed6a6b699

## 指示

【Claude作成】Claude Code 向け指示：check-sheets-reader の確かめの対象から、読めなくなった検証用のブック「R_検証_sheets-reader」を外す

Chat-Ref: CHAT-1219-WKP-70

マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1219-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1219-WKP-69（判断待ち）の続き。WKP-69 の直し（#789 の番号15）で、check-sheets-reader は入力なしでも読めないブックがあれば失敗で終わるようになった。検証用のブック「R_検証_sheets-reader」は sheets-reader から HTTP 404 で、12月の実行でも毎回同じだったため、確かめは毎回失敗になる。このブックを確かめの対象から外す。

### 決定（2026-12-19、平野さん。WKP-69 の「判断が必要なこと」への回答）
- 「R_検証_sheets-reader」は確かめの対象から外す（作り直さない）。役目（2026-10-21 のシートの非公開化 #557 の検証）は済み、#557 も閉じている。sheets-reader が本番のブックを読めることは、ほかのブックの確かめで引き続き見られる
- この指示は下の「マージの条件」をすべて満たせばマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-19 18:2x にチャット側が origin/cloudflare で `git grep -E "R_検証|VERIFY_ONLY" -- . ':!docs/logs'` を数えた: scripts/check_sheets_reader.py 4件（コメント・定数 VERIFY_ONLY_SPREADSHEET_ID・BOOKS の行・VARIANTS_SKIPPED）、scripts/tests/test_check_sheets_reader.py 3件、docs/decisions/security.md 1件（数え直すこと）
- docs/decisions/security.md の当たりは 2026-10-21 の決定の経緯なので変えない（今回の決定は docs/decisions/automation.md か security.md に新しい節で足す）
- ブック本体（Google ドライブのファイル）は、この指示では触らない（Code からは触れない）。消すかは平野さんに任せる
- WKP-69 の報告: R_検証_sheets-reader の 404 の run は https://github.com/retroeater/mj/actions/runs/50418415534（failure）

## 手順
1. #789 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1219-WKP-69 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1219-WKP-70` を足して push する。上の grep を実物で数え直してログに書く。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に scripts/check_sheets_reader.py・scripts/tests/test_check_sheets_reader.py があるかを見る。docs/notes/（sheets-reader.md など）に、ブックの一覧・件数でこのブックを含む記述が無いかも見る（名前で当たらなくても、件数〈「n冊」など〉の記述があれば直す対象に入れる）。
2. 定数・BOOKS の行・VARIANTS_SKIPPED の名前・コメント・テストから、このブックの参照を外す。外した後に件数を数えるテストや表があれば、合わせて直す。docs/notes/ の件数の記述も直す（成果物と別のコミット）。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。
3. 作業ブランチで check-sheets-reader.yml を入力なしで手動実行し、success を確かめる（書き込みの無い確かめ）。マージの条件をすべて満たせばマージし、#789 に、外したこととマージのコミットをコメントする（#789 は閉じない。番号1・24 が残るため）。

## マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）
1. `python3 -m unittest discover -s scripts/tests` が通る
2. 作業ブランチで check-sheets-reader.yml を入力なしで手動実行して success（Google の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら満たす）。ほかのブックが読めずに失敗したときは満たさない（そのブック名をログと報告に書く）
3. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
4. 差分が scripts/check_sheets_reader.py・scripts/tests/test_check_sheets_reader.py・docs/notes/ のこのブックに関わる記述・docs/logs/・docs/decisions/ だけ
5. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

## 止まる条件
- #789 に他セッションの着手中コメントがある
- このブックを、check_sheets_reader.py のほかのスクリプト・ワークフローが使っている（外さずに止まる）
- 未マージの work/ ブランチが同じファイルの同じ行・関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜5の結果を1行ずつ、手動実行の run の URL、#789 のコメントの URL を書く
- マージは冒頭の「マージ:」の行とマージの条件のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-WKP-70.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ed6a6b6）: https://github.com/retroeater/mj-logs/tree/main/guide/1ed6a6b6

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ed6a6b6/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md
