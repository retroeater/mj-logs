# CHAT-1211-WKP-49

- 着手日時: 2026-12-11
- 対象issue: #564（#298 は経緯の参照）
- ブランチ: work/1211-wkp-test
- 着手時HEAD: 22cfe5d0d4

## 指示

【Claude作成】Claude Code 向け指示：check-assets のテストを速くする（node の実時間の待ちを mock.timers に、test_search_match の node 起動を1回に、Python のテストを2プロセスで並行に）してマージする（#564・#298） Chat-Ref: CHAT-1211-WKP-49 マージ: 承認済み（チャットで）。条件: (1) テスト（`python3 -m unittest discover -s scripts/tests`）と node のテストが通る。案4 で2つに分けて回したテストの件数の合計が、分ける前の件数（約3,020件）と一致する (2) 作業ブランチで `scripts/` を変えた push を起こし、check-assets が success。所要を変更の前と後で比べてログに書く (3) 案4 は、作業ブランチの実測で Python のテストの段が10秒以上縮んだときだけ入れる。縮まなければ案4 を外し、案1・2 だけでマージする (4) cloudflare との差分（`git diff --name-only origin/cloudflare...HEAD`）が、テストのファイル（live_status・ime_enter・calendar の各 test.js と test_search_match）・`.github/workflows/check-assets.yml`・案4 の分け方のスクリプト（とそのテスト）・docs/notes/github-actions.md の該当の項・CHAT-1211-WKP-48 と このログ・docs/decisions だけ (5) 自己レビューで直していない要修正が残らない。60秒を切れたかはマージの条件にしない。1つでも満たさなければマージせずに止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-wkp-test の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1211-wkp-test を使う（work/1211-wkp-ci は CHAT-1211-WKP-48 でマージ済みのため、名前を分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
check-assets でテストを回す回（約8割、CI で約93〜97秒・課金2分）を縮め、できれば60秒未満（課金1分）にする。CHAT-1211-WKP-48 の遅いテストの洗い出しの案1・2・4 を入れる。
決定（2026-12-11、平野さん）

* WKP-48 の案1・2・4 を入れる。案3（node と Python を同じ段の中で並行に走らせる）は入れない（案1 で node が数秒になれば効きがほぼ無いため）
   * 案1: live_status.test.js と ime_enter.test.js の実時間の待ち（200ms ずつ）を node:test の組み込みの `mock.timers` に替える。WKP-48 で間欠的に1回落ちた calendar.test.js:112（5ms の `tick()` で待つ形）も同じ形に替える
   * 案2: test_search_match の `test_each_index_same_players_same_order` で、5つの索引ごとに node を起動している形を1回の起動にまとめる
   * 案4: Python のテストを標準ライブラリだけで2つのプロセスに分けて並行に回す（新しいパッケージは入れない）
* 上の「マージ:」の行の条件 (1)〜(5) をすべて満たしたら Code が cloudflare へマージしてよい（ほかの問いと分けて聞いた）。60秒を切れたかはマージの条件にしない

前提（チャット側。平野さんの決定ではない）

* WKP-48 の測定: Python は手元で約35秒（CI で50〜55秒）、上位10ファイルで76%、test_search_match の1件（6.4秒）で約2割。node は手元で13.6秒（CI で約20秒）で、live_status.test.js の実時間の待ち（13.5秒）でほぼ決まる。CI でテストを回す run は約93〜97秒（チェックアウト12秒・依存4秒を含む）
* private のリポジトリの GitHub ホストのランナーのコア数は、公式の記述と実物（`nproc`）で確かめてログに書く。2コアなら案4 の効きは限られる見込み
* 案4 の分け方は、discover の結果を件数か所要で二分する形など Code が選ぶ。片方のプロセスが落ちたらジョブが落ちること、2つの出力が読めることを確かめる。分けたせいで漏れたテストが無いことを、件数の一致（条件 (1)）で確かめる
* WKP-48 のマージ後の確かめ（ログ・決定だけの作業ブランチが cloudflare を取り込んだ push で、check-assets がテストを回さず課金1分）は、このセッションの push で起これば run の ID をログに書く。起こらなければ触れなくてよい（チャット側が朝の報告で確かめる）

手順

1. CHAT-1211-WKP-48 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1211-WKP-49` を足し、「判断が必要なこと」に回答（案1・2・4 を採り案3 は採らない、calendar.test.js は案1 と同じ形に替える）を書く。決定を docs/decisions/automation.md に足す
2. 案1・2 を入れる。案1 は変更の前に、実時間の待ちを mock.timers に替えてもテストが同じことを確かめているか（待ちの後の状態を見ているか）を確かめる。手元で node と Python のテストを回し、所要を測る
3. 案4 を入れ、作業ブランチで `scripts/` を変えた push を起こして check-assets の所要を測る（変更の前の run と比べる）。Python のテストの段が10秒以上縮まなければ案4 を外す（外した版で、もう一度 push して確かめる必要は無い。案1・2 の分の所要は手順2の手元の測定と、案4 を入れた run の node の段で見る）
4. 自己レビュー（docs/notes/self-review.md）。往復は2回まで。origin/cloudflare を取り込んで「マージ:」の行の条件を確かめ（確かめた一覧をログに書く）、`git push origin work/1211-wkp-test:cloudflare` でマージする。#564 にコメントする（本文・状態・ラベルは変えない）

止まる条件

* 「マージ:」の行の条件のどれかを満たさない（満たさなかった条件と中身を書く）
* 案1 で、実時間の待ちを替えるとテストが確かめていることが変わってしまう（変わる点を書いて、そのテストは替えずに残し、止まらず続ける。全部が当たるなら止まる）
* 案4 に新しいパッケージが要る（入れずに案4 を外して続ける）
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が同じテストのファイルか check-assets.yml の同じ箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions・docs/logs の末尾の追記どうし以外の衝突が出た（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。check-assets のテストを回す回の所要（前・後）、60秒を切れたか、案4 を入れたか外したか、月あたりの見込みの減りを報告に書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-WKP-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e1cdd020）: https://github.com/retroeater/mj-logs/tree/main/guide/e1cdd020

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e1cdd020/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md
