# CHAT-1208-AIC-93

- 着手日時: 2026-12-08
- 対象issue: #726
- ブランチ: work/1208-aic-log
- 着手時HEAD: dde145e9a8

## 指示

【Claude作成】Claude Code 向け指示：log/ の問いに AI 検索（mj-ask）で答える段階A を実装する（Worker とデータ。#726） Chat-Ref: CHAT-1208-AIC-93 マージ: 承認済み（チャットで、条件つき。2026-12-08、平野さん）。条件は「止まる条件」のマージの項目。1つでも外れたらマージせずに止まる。マージの後の本番の確かめで log/ の問いの答えが外れた、または5大会の固定の5問が前と変わったら、戻す指示を待たずにこの指示のマージを revert して止まる（docs/notes/branch-operations.md「マージを戻すとき」） 貼る時機: いつでも（pro/ の告知の期間は、2026-12-08 18:00 の平野さんの X への投稿で終わった） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-log を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-log を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。 （CHAT-1208-AIC-87 の判断待ちへの回答の続き。手順の最初に、CHAT-1208-AIC-87 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1208-AIC-93` を足す）

目的
log/（飲食店のログ）の問いに、AI 検索（Worker `mj-ask`）が log/ の自前のデータだけで答えられるようにする（#726 の段階A）。この指示は Worker とデータまで。log/ の画面から `context: "log"` を送る変更（`assets/nav.js`）は TOP 系列の後の指示で行うので、この指示のマージの時点では来訪者の問いは log/ の答えに流れない。
決定（2026-12-08、平野さん）

* 入口は E1: log/ のページの AI 検索だけが log/ の問いとして答える（`context: "log"`）。ほかのページの問いで log/ を見分けて答える形（E2）は今はしない
* 問いの範囲は Q2: 駅・投稿者・店名・メニュー・投稿日（年・月）と、それぞれの件数（組み合わせ・「最近」「よく行く店」は今は足さない）
* 問いの読み方は R2: 1回目の Claude が問いを読み（log/ の型と引数）、答えの事実（店・件数・日付）はプログラムが書く
* データの持ち方は D1: `scripts/generate_log_pages.py` が log/ と同じ実行で `workers/ask/data-log.json`（答えに要る列だけ）を書く
* 実装は2本に分け、先に Worker とデータ（この指示）、後で画面（TOP 系列）
* マージは条件つきで承認（条件は止まる条件のマージの項目）。本番で外れたら revert して止まる
* Google マップは呼ばない（段階A。段階B は実装の後）。Google から保存するのは place_id だけ、の決まりは変えない

前提（チャット側。平野さんの決定ではない）

* CHAT-1208-AIC-91 は送る前に差し替えたため欠番（「貼る時機」を、docs の投稿の記録を待つ形から、平野さんの投稿の知らせを前提にする形に替えた）
* pro/ の告知の X への投稿は 2026-12-08 18:00 に済んだ（https://x.com/retroeater/status/2130225893192749445 。平野さんと PRP のチャットからの知らせ）。docs への記録は PRP の後片付けで入る。告知の期間の承認はこの指示には要らない
* 作りの材料は CHAT-1208-AIC-87 のログ `## 経過`「手順2」の (a)〜(c)。行番号は 15451b7f の時点なので、着手時に実物で確かめ直す
* 近い先例は横断の予定の型（`schedule.mjs` の `scheduleAnswer()`、`ask.mjs` の `scheduleReply()`）と、pro/ の生成が書く `workers/ask/data-profile.json`。log/ は大会（`deps.contests`）に入れず別のデータとして持つ案が (a) にある
* チャット側の見立て（要確認）: `context: "log"` の問いだけを log/ 用の1回目の指示（型と引数の schema）で読めば、5大会の1回目の指示（`planSchema()`）は変えずに済む。できなければ、5大会の指示を変えずに済む別の形を選び、選んだ形と理由をログに書く。5大会の指示を変えるしかないときは止まる
* 今は `context` に知らない値が来ると 400（AIC-87 の (a) の `contestData()` の行。要確認）。この指示で `"log"` を受けるようにする
* 投稿者は2人で、2人とも5大会のデータの選手名と同じ名前（AIC-87 の (c)）。E1 なので、context が log の問いだけ log/ で答え、名前での大会への流し（`crossContests()`）は context が log でないときの今の流れのまま
* 同じ店名の別の店が47組ある（AIC-87 の (b)）。店名の問いで2店以上に当たったときの答え方（候補を並べる・駅を添える など）と、月で聞かれたときの出典（log/ の URL に月は無い。年の URL にする・付けない）は Code が案を選んで実装し、選んだ形をログの「判断が必要なこと」に書く（チャット側が平野さんに確かめる。仮置きの形で入れてよい）
* 答えの文に、X の投稿の本文や place_id 以外の Google の値を出さない（Google の値は持っていない）。メニュー・店名・駅・投稿者・日付・log/ の URL だけを使う
* 記録の型は `all:log:<型>` の形にすれば週次の書き出しは変えずに済む見込み（AIC-87 の (a)、要確認）
* `generate_log_pages.py` を変えるので、cloudflare への push で `log_pages` の再生成が走る（docs/notes/log-page.md「生成」の作り直す時機）。log/ のページと `log/search.json` は変わらない見込み（変わるのは `workers/ask/data-log.json` の追加だけ）
* 本番の確かめの問いは1日の上限（全体200・IP ごと10）に数える。この指示に割り当てるのは8問まで: 固定の5問（docs/notes/ask-worker.md「変更の指示を作るときの前提: 本番で送る固定の問い」）と log/ の問い3問（`context: "log"` を付けた POST。例: 駅の店・投稿者の件数・メニューの語）
* 決定の記録先は docs/decisions の分野のファイル（AIC-87 の決定を記録したファイル）。仕様は docs/notes/ask-worker.md に log/ の節を足し、docs/notes/log-page.md の生成の項に `data-log.json` を1行足す

手順

1. CHAT-1208-AIC-87 のログの状態に `/ 続き: CHAT-1208-AIC-93` を足す。未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が `workers/ask/`・`scripts/generate_log_pages.py`・`scripts/regenerate.py` の同じ関数を変えていないかを見る。`generate_log_pages.py` に `workers/ask/data-log.json` を書く処理（と `regenerate.py` の出力の扱い）を足し、生成のテスト（`scripts/tests/test_log_pages.py` など）に形の検査を足す
2. Worker に log/ の答えを足す: `context: "log"` を受け、log/ 用の1回目の指示で型と引数を読み、別のモジュール（例 `workers/ask/src/log.mjs`）が答え・件数・時点・出典（log/ の URL）を書く。テスト（`workers/ask/test/` の新しい検査）に、Q2 の型ごとの答え、同じ店名の別の店、月の問い、該当なし、context が log でない問いが今までの流れのまま（5大会の答えが変わらない）であることを入れる。Claude の1回目の判断を作り物で決め打ちする検査は、log/ の型を選んだ場合と選ばなかった場合の両方を入れる（ask-worker.md「運用の学び」）。テストを流し、サブエージェント（新しい文脈）に差分をレビューさせる
3. docs（ask-worker.md の log/ の節・log-page.md の1行・決定）を書き、止まる条件のマージの項目をすべて満たせばマージする。マージの後、mj-ask の check-run（`Workers Builds: mj-ask`）の成功を確かめ、本番に固定の5問と log/ の問い3問を送って、答えをログに書く（答えの全文のうち、氏名と結びつく属性〈在籍・記録の有無など〉は伏せる）。15分たっても本番が古いままなら、判断待ちにせず「未確認の項目」に書いて完了にする

止まる条件

* 5大会の1回目の指示を変えないと log/ の問いを読めない
* 前提の事実が実物と食い違い、どちらが正かで変える範囲が変わる
* 未マージの work/ ブランチが同じ関数・同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（1つでも外れたらマージせずに止まる）:
   * (1) `python3 -m unittest discover -s scripts/tests`・`node --test 'workers/ask/test/*.test.mjs'`・`node --test scripts/tests/js/*.test.js` がすべて通る
   * (2) context が log でない問いの流れを変えていないことを、テストで示している（変更前のコードでも通る検査と、log/ の分岐を通らないことの検査）
   * (3) 差分が `workers/ask/`（src・test・`data-log.json`）・`scripts/generate_log_pages.py`・`scripts/regenerate.py`（出力の扱いだけ）・`scripts/tests/`・docs/notes/ask-worker.md・docs/notes/log-page.md・docs/logs・docs/decisions の範囲に収まる（`assets/`・`log/` のページ・ワークフローを変えない）
   * (4) サブエージェントのレビューで直すべき指摘が残っていない（2回目のレビューの後の直しはマージしない。docs/notes/self-review.md「収束」）
   * (5) check-assets の `check` が成功している（docs/notes/branch-operations.md「マージするとき」）
* マージの後: 固定の5問の答えが ask-worker.md の期待から変わった、または log/ の問いの答えの事実がデータと食い違う → revert して止まる（Claude の言い回しの揺れだけなら止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの後の追いの push を含む）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-93.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dde145e9）: https://github.com/retroeater/mj-logs/tree/main/guide/dde145e9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dde145e9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dde145e9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dde145e9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dde145e9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dde145e9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dde145e9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
