# CHAT-1208-AIC-96

- 着手日時: 2026-12-08
- 対象issue: #726
- ブランチ: work/1208-aic-month
- 着手時HEAD: 1822913de2

## 指示

【Claude作成】Claude Code 向け指示：log/ の AI 検索で、年を言わない月の問い（「3月の投稿は？」）を直近に過ぎたその月として答える（#726） Chat-Ref: CHAT-1208-AIC-96 マージ: 承認済み（チャットで、条件つき。2026-12-08、平野さん）。条件は「止まる条件」のマージの項目。1つでも外れたらマージせずに止まる。マージの後の本番の確かめで外れたら、戻す指示を待たずにこの指示のマージを revert して止まる（docs/notes/branch-operations.md「マージを戻すとき」） 貼る時機: CHAT-1208-AIC-94 のマージの後（同じ `workers/ask/` を変えるため）。手順0 で、CHAT-1208-AIC-94 のログの `## 報告` にマージ済み（または取り下げ・revert 済みで作業ブランチに未マージのコードが無い）の記録があるかを確かめ、無ければ何もせずに止まる 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-month を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-month の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-month を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて「貼る時機」を確かめる。

目的
CHAT-1208-AIC-93 で入れた log/ の答えでは、年を言わない月の問い（「3月の投稿は？」）が「答えられません」になる。直近に過ぎたその月として答え、どう読んだかを冒頭に出す。あわせて、AIC-93 の仮置き2つを平野さんが認めたことを記録する。
決定（2026-12-08、平野さん）

* 年を言わない月の問いは、直近に過ぎたその月（今月を含む）として答える。例: 12月に「3月」なら今年の3月、1月に「12月」なら前の年の12月。答えの冒頭に「「3月」を2026年3月として答えます」の形の読み方を出す（「今年のその月」とする案と、答えないままにする案は採らない）
* CHAT-1208-AIC-93 の仮置き1（店名が2店以上に当たるときの答え方: 「「X」に当たる店はN軒あります。」と店ごとの「店名（駅） N件（最新 日付）」を投稿の多い順に10軒まで、出典は店名がみな同じなら `?store=`、違う名前にも当たれば `?tag=` と注）は、このままでよい
* CHAT-1208-AIC-93 の仮置き2（月の問いの出典: 件数と店は月で数え、出典は年のログ `?year=YYYY` と注「リンク先のログはYYYY年のすべての投稿です（月では絞れません）。」）は、このままでよい（出典を付けない案と、log/ に月の絞り込みを足す案は採らない）
* マージは条件つきで承認（条件は止まる条件のマージの項目）。本番で外れたら revert して止まる

前提（チャット側。平野さんの決定ではない）

* log/ の答えは `workers/ask/src/log.mjs`（1回目の指示 `logPlanSystem()` は投稿者2人と今日の日付を入れる、schema `LOG_PLAN_SCHEMA` の引数 year・month、答え `logAnswer()`）。CHAT-1208-AIC-93 のログ `## 経過` の該当の行（要確認）
* 年の補い方は、1回目の Claude に年を推させず、プログラムが決める形が「事実はプログラムが書く」（docs/notes/ask-worker.md「運用の学び」）に合う見込み。1回目が month だけを入れ year を入れないときに、`logAnswer()` 側で直近に過ぎたその月の年を補う形。今日の日付は JST で決める（要確認: 今の `logPlanSystem()` の日付の取り方）。実物で別の形がよければ、選んだ形と理由をログに書く
* 読み方の文は、今の名前・期の読み方の文（`nameLead()` など）と同じく答えの冒頭の lead に出す形（要確認）
* 年のある月の問い・年だけの問い・ほかの型・5大会の答えは変えない
* 本番の確かめの問いは1日の上限（全体200・IP ごと10）に数える。この指示に割り当てるのは7問まで: 固定の5問（ask-worker.md「変更の指示を作るときの前提: 本番で送る固定の問い」）と、`context: "log"` を付けた年の無い月の問い2問（例: 今月より前の月・今月）。その日の枠が足りなければ、判断待ちにせず「未確認の項目」に書いて完了にする（チャット側が翌日に確かめる）

手順

1. `log.mjs` の今の年・月の扱いと今日の日付の取り方を読み、年の無い月の問いに直近に過ぎたその月の年を補う処理と、冒頭の読み方の文を足す
2. テストに、年の無い月（今月・今月より前の月・今月より後の月〈前の年になる〉・年の境目〈1月に「12月」〉）、読み方の文、年のある月・年だけの問いが変わらないこと、5大会の答えが変わらないこと（AIC-93 の「context が log でない問いの流れ」の検査が通り続けること）を入れる。日付は固定の値で差し替えて確かめる。テストを流し、サブエージェント（新しい文脈）に差分をレビューさせる
3. docs/notes/ask-worker.md の log/ の節に決まりを足し、決定を docs/decisions の分野のファイル（AIC-93 の決定を記録したファイル）に書き、止まる条件のマージの項目をすべて満たせばマージする。マージの後、mj-ask の check-run（`Workers Builds: mj-ask`）の成功を確かめ、本番に前提の7問を送って答えをログに書く

止まる条件

* 「貼る時機」の CHAT-1208-AIC-94 の記録が無い
* 前提の事実が実物と食い違い、どちらが正かで変える範囲が変わる
* 未マージの work/ ブランチが同じ関数・同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（1つでも外れたらマージせずに止まる）:
   * (1) `node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` が通る
   * (2) 手順2 の検査がすべてあり、通る（年の境目の例を含む）
   * (3) 差分が `workers/ask/`（src・test）・docs/notes/ask-worker.md・docs/logs・docs/decisions の範囲に収まる
   * (4) サブエージェントのレビューで直すべき指摘が残っていない（2回目のレビューの後の直しはマージしない。docs/notes/self-review.md「収束」）
* マージの後: 固定の5問の答えが ask-worker.md の期待から変わった、または年の無い月の問いの年・件数がデータと食い違う → revert して止まる（言い回しの揺れだけなら止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの後の追いの push を含む）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-96.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 59e92999）: https://github.com/retroeater/mj-logs/tree/main/guide/59e92999

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/59e92999/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
