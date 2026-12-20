# CHAT-1220-WKP-74

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: 0b9b905316

## 指示

【Claude作成】Claude Code 向け指示：check-assets の1回を60秒以下にそろえる（調べてから直す。1月の Actions を月 $30 に収めるための案3）
Chat-Ref: CHAT-1220-WKP-74
マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1219-WKP-71 の案3。check-assets（マージ前の手動実行）は1日 約38回あり、ジョブの所要が60秒を超えると課金が2分になる。1回の所要を調べ、60秒以下にそろえて課金を1分にする。確かめの範囲（テストの件数・見る対象）は減らさない。
決定（2026-12-20、平野さん）

* 案3 を入れる（WKP-71 の見込み: 約11〜17分/日・約 $2〜3/月）。調べてから直す
* この指示は下の「マージの条件」をすべて満たせばマージしてよい（テストの件数が減っていないことを条件に加える）
* CHAT-1220-WKP-73 の「判断が必要なこと」への回答: 並行の調べものが費用の上限の近くで手前で止まる場合（順に調べれば止まらない回でも、合計＋1要求の見込みが上限を超えると止まる）も、このままでよい（上限は必ず守る。docs に書いた境目のとおり）

前提（チャット側。平野さんの決定ではない）

* 2026-12-19 にチャット側が REST で数えた値（数え直すこと）: 12/12〜18 の check-assets は 277回（workflow_dispatch 265・push 12）、ジョブごとに1分へ切り上げて計 455分。1回あたり平均 約1.6分
* 12/11 の短縮（CHAT-1211-WKP-47〜51: 最初の push を飛ばす・関係のある変更のときだけテスト・浅いチェックアウト・mock.timers・Python の2プロセス並行・test_search_match の使い回し）は入っている。同じ手を重ねて書かない。所要のばらつき（約15秒差）が大きいことも 12/11 に分かっている
* WKP-72 で docs/notes/branch-operations.md に「差分が検査の要らないパスだけのときは check-assets を手動実行しない」を書いた（案2）。案2 の後の回数の変化はこの指示では見ない

手順

1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に .github/workflows/check-assets.yml・それが呼ぶスクリプト・scripts/tests/ のうち直す候補のファイルがあるかを見る。`.claude/rules/workflows.md` を読む。
2. REST で 12/12〜19 の check-assets のジョブを、所要（秒）の分布と、段ごとの所要（チェックアウト・セットアップ・Python のテスト・JS のテスト・workers のテストなど）で集計し、60秒を超えた回の割合と、超えた分を何が占めるかを出す。所要の大きい段から、確かめの範囲を減らさずに縮める案を挙げる（例: 依存のキャッシュ、遅いテストの並行、要らない段の条件）。各案の縮む秒数の見込みをログに書く。
3. 縮める案のうち、確かめの範囲を減らさず、新しい依存も足さないものを直す。直す前と後のテストの件数（Python・JS・workers）が同じことを確かめる。新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。作業ブランチで check-assets を3回手動実行し、所要（秒）をログに書く。マージの条件をすべて満たせばマージし、#564 に、直したこと・3回の所要・60秒以下にそろったか・減る分の見込みをコメントする。60秒以下にそろわなければ、そろわない理由と残りの案を「判断が必要なこと」に書く（直した分はマージしてよい）。

マージの条件（すべて満たすときだけマージする。1つでも満たさなければマージせずに判断待ちで止まる）

1. `python3 -m unittest discover -s scripts/tests` が通る
2. 作業ブランチで check-assets を手動実行して success（3回とも）
3. テストの件数（Python・JS・workers のそれぞれ）が、直す前と同じか多い
4. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
5. 差分が check-assets.yml・それが呼ぶスクリプト・テストの実行のしかた・それに伴う文書・docs/logs/・docs/decisions/ の範囲だけ
6. `origin/cloudflare` の取り込みで衝突しない（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は両方を残して解いてよい。解いた後の該当箇所をログに引用する）

止まる条件

* #564 に他セッションの着手中コメントがある
* 縮めるには確かめの範囲を減らす（テストを外す・対象を狭める）しかない（直さずに、案と減る範囲を「判断が必要なこと」に書いて止まる）
* 新しい依存（パッケージ・外部のアクション・CDN）が要る（足さずに止まる）
* 未マージの work/ ブランチが同じファイルの同じ行・段を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜6の結果を1行ずつ、直す前の所要の分布、直した後の3回の所要と run の URL、#564 のコメントの URL を書く
* 決定は docs/decisions/automation.md に足す（上の「決定」の全部）
* マージは冒頭の「マージ:」の行とマージの条件のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-74.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0b9b9053）: https://github.com/retroeater/mj-logs/tree/main/guide/0b9b9053

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0b9b9053/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e198a000.md
