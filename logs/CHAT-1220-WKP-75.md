# CHAT-1220-WKP-75

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: bbddff26b0

## 指示

【Claude作成】Claude Code 向け指示：check-assets で回る Worker のテストを、確かめの範囲を減らさずに速くする（WKP-74 の残りの案(a)）
Chat-Ref: CHAT-1220-WKP-75
マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1220-WKP-74（判断待ち）の続き。check-assets のうち Worker のテストが回る回（12/12〜19 の約12%）は、すべて課金2分だった。Worker のテストを速くして、その回も60秒以下（課金1分）に近づける。確かめの範囲（テストの件数・見る対象）は減らさず、Worker 本体（src）の動きは変えない。
決定（2026-12-20、平野さん。WKP-74 の「判断が必要なこと」への回答）

* 残りの案のうち (a) Worker のテストを速くする、を入れる。(b) node・git を起動する Python のテストを軽くする、は入れない
* 案C（node のテストを Python のテストと同時に回す）は WKP-74 で遅くなったので入れていない（そのまま）
* この指示は下の「マージの条件」をすべて満たせばマージしてよい

前提（チャット側。平野さんの決定ではない）

* WKP-74 の値（数え直すこと）: 直した後の check-assets は 48・52・75秒（75秒は遅いランナー）。Worker のテストが回る回は全部2分。遅いテストの例は workers/ask/test/variants.test.mjs（16.6秒）。テストの件数は workers 446
* 遅い原因の見当（sleep・タイマー・大きな読み込み・毎回の起動など）は、実物で測ってから決める。2026-12-11 に mock.timers を入れた直し（CHAT-1211-WKP-47〜51 のどれか）があるので、同じ手を重ねて書かない
* 時間にきわどいテスト（test_inspect_gsc_urls.py の sleep の差で順を決めるもの）は WKP-74 のレビューで挙がった。この指示では触らないが、落ちたらまずそこを見る

手順

1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1220-WKP-74 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1220-WKP-75` を足して push する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に workers/*/test/・check-assets.yml・scripts/run_tests_parallel.py があるかを見る。
2. Worker のテストをファイルごと・テストごとに所要を測り、上位を表にしてログに書く。遅い理由を実物で確かめ、確かめの範囲を減らさずに縮める案（例: 実時間の待ちをモックの時計に替える、共有できる準備を一度にまとめる、ファイルを並行で回す）を、縮む秒数の見込みつきで挙げる。
3. 範囲を減らさず、新しい依存も足さない案を直す。直す前と後の件数（workers の各 Worker・合計）が同じことを確かめる。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。作業ブランチで、Worker のテストが回る形で check-assets を3回手動実行し、所要（秒）をログに書く。マージの条件をすべて満たせばマージし、#564 に、直したこと・3回の所要・減る分の見込みをコメントする。60秒以下にそろわなければ、理由と残りの案を「判断が必要なこと」に書く（直した分はマージしてよい）。

マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）

1. `python3 -m unittest discover -s scripts/tests` と、Worker のテストが通る
2. テストの件数（workers の合計・Python・JS）が、直す前と同じか多い
3. 差分が workers//test/・Worker のテストの実行のしかた（check-assets.yml・scripts/run_tests_parallel.py など）・それに伴う文書・docs/logs/・docs/decisions/ だけ（workers//src/ と wrangler の設定は変えない）
4. 作業ブランチで check-assets（Worker のテストが回る形）を手動実行して success（3回とも）
5. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
6. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

止まる条件

* #564 に他セッションの着手中コメントがある
* 縮めるには確かめの範囲を減らす（テストを外す・対象を狭める）か、Worker 本体（src）を変えるしかない（直さずに、案と影響を「判断が必要なこと」に書いて止まる）
* 新しい依存（npm のパッケージ・外部のアクション）が要る（足さずに止まる）
* 未マージの work/ ブランチが同じファイルの同じ行・テストを変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜6の結果を1行ずつ、直す前の上位の表、直した後の3回の所要と run の URL、#564 のコメントの URL を書く
* 決定は docs/decisions/automation.md に足す（上の「決定」の全部）
* マージは冒頭の「マージ:」の行とマージの条件のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-75.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbddff26）: https://github.com/retroeater/mj-logs/tree/main/guide/bbddff26

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fda591de.md
