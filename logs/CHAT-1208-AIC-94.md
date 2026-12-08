# CHAT-1208-AIC-94

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-aic-seat
- 着手時HEAD: fef8e25241

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の選手の答えの最初の文で、鳳凰位・桜花として迎えた期を先に言う（「直近の第41期は…」が古く見える件） Chat-Ref: CHAT-1208-AIC-94 マージ: 承認済み（チャットで、条件つき。2026-12-08、平野さん）。条件は「止まる条件」のマージの項目。1つでも外れたらマージせずに止まる。マージの後の本番の確かめで外れたら、戻す指示を待たずにこの指示のマージを revert して止まる（docs/notes/branch-operations.md「マージを戻すとき」） 貼る時機: CHAT-1208-AIC-93 のマージの後（同じ `workers/ask/src/ask.mjs` を変えるため）。手順0 で、CHAT-1208-AIC-93 のログの `## 報告` にマージ済みの記録があるかと、origin/cloudflare にそのマージが入っているかを確かめ、無ければ何もせずに止まる 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-seat を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-seat の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-seat を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて「貼る時機」を確かめる。

目的
AI 検索で今の鳳凰位などを聞くと、選手の答えの最初の文が「直近の第41期はA1リーグで1位、結果は決定戦です」となり、鳳凰位として迎えた期（第42期・第43期。リーグには出ていない）が飛ばされて古く見える。今の立場が最初に分かるように、迎えた期を先に言う形にする。
決定（2026-12-08、平野さん）

* 直し方は A: 鳳凰位（女流桜花は桜花）として迎えた期を先に言い、その後にリーグに出た最後の期を言う。文の例（チャット側の案。文面は実装で整えてよい）:「第42期・第43期は鳳凰位として迎え、リーグには出ていません。リーグに出た最後の第41期はA1リーグで1位、結果は決定戦です。」
* 告知（pro/、2026-12-08 18:00 に投稿済み）の後に直す（2026-12-08 01:48 の決定「告知後に修正する」。PRP のチャットからの依頼）
* マージは条件つきで承認（条件は止まる条件のマージの項目）。本番で外れたら revert して止まる

前提（チャット側。平野さんの決定ではない）

* 見つかった問い: 「白鳥翔について知りたい」（CHAT-1207-PRP-124 の告知動画の撮影、2026-12-07 夜。PRP のチャットからの知らせ）。白鳥翔は第41期・第42期の鳳凰位で、第42期・第43期の行が「鳳凰位」（迎えた期）
* 最初の文はプログラムが書く（`playerLead()`。docs/notes/ask-worker.md の5大会の応答ルールの表「処理」の行、「答えの事実を誰が書くか」の表）。迎えた期の行（league が鳳凰位・桜花）は2回目に渡さず、その期だけを聞かれたら `seatAnswer()` が答える。タイトルの期の文は `withTitle()` が最後に付ける（ask-worker.md）。関数名は実物で確かめる（要確認）
* 変える対象は、リーグに出た最後の期より後に迎えた期の行がある人（今その立場にある人）だけの見込み。過去に迎えた期があっても、その後にリーグに出ている人は変えない。どちらに当たるかの判定は Code が実データで確かめ、当たる人の数を名前とともにログに書く（タイトルの保持者は公の事実なので名前を書いてよい）
* 期で絞った問い（その期だけ）・`seatAnswer()`・`withTitle()`・決勝だけの答えは変えない
* `playerTextProblems()` は、Claude の続ける文が最初の文を言い直したら落とす（「直近」の語、直近の期と結果の語が同じ文にあるもの。ask-worker.md「運用の学び」の 2026-12-02・12-03）。最初の文の言い方を変えるので、この判定が新しい言い方（「リーグに出た最後の」・迎えた期の文）でも同じように働くかを確かめ、要れば合わせて直す
* WRC リーグ・WRC-R・最強戦には迎えた期の行が無い（ask-worker.md の表の「○（迎えた期の行は無い）」）。この3大会の答えは変わらない見込み
* 本番の確かめの問いは1日の上限（全体200・IP ごと10）に数える。この指示に割り当てるのは6問まで: 「白鳥翔について知りたい」と固定の5問（ask-worker.md「変更の指示を作るときの前提: 本番で送る固定の問い」）

手順

1. `playerLead()` の今の文の組み立てと、迎えた期の行の持ち方を読み、変える対象の人を実データ（鳳凰戦・女流桜花）で数えて名前とともにログに書く
2. 対象の人だけ最初の文を決定の形にし、`playerTextProblems()` を合わせて直す。テストに、対象の人（鳳凰戦・女流桜花それぞれ）の新しい最初の文、対象でない人の最初の文が変わらないこと、期で絞った問い・`seatAnswer()`・`withTitle()` が変わらないこと、続ける文の言い直しの判定を入れる（テストのデータは ask-worker.md の決まり〈tiny・frozen など〉に従う）。テストを流し、サブエージェント（新しい文脈）に差分をレビューさせる
3. docs/notes/ask-worker.md の該当の行を直し、決定を docs/decisions の分野のファイルに書き、止まる条件のマージの項目をすべて満たせばマージする。マージの後、mj-ask の check-run（`Workers Builds: mj-ask`）の成功を確かめ、本番に「白鳥翔について知りたい」と固定の5問を送って答えをログに書く（答えの全文のうち、氏名と結びつく属性〈在籍・記録の有無など〉は伏せる）。15分たっても本番が古いままなら、判断待ちにせず「未確認の項目」に書いて完了にする

止まる条件

* 「貼る時機」の CHAT-1208-AIC-93 のマージが無い
* 前提の事実が実物と食い違い、どちらが正かで変える範囲が変わる
* 未マージの work/ ブランチが同じ関数・同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（1つでも外れたらマージせずに止まる）:
   * (1) `node --test 'workers/ask/test/*.test.mjs'` と `python3 -m unittest discover -s scripts/tests` が通る
   * (2) 対象の人だけ最初の文が変わり、対象でない人・期で絞った問い・`seatAnswer()`・`withTitle()`・WRC リーグ・WRC-R・最強戦の答えが変わらないことを、テストで示している
   * (3) 差分が `workers/ask/`（src・test）・docs/notes/ask-worker.md・docs/logs・docs/decisions の範囲に収まる
   * (4) サブエージェントのレビューで直すべき指摘が残っていない（2回目のレビューの後の直しはマージしない。docs/notes/self-review.md「収束」）
* マージの後: 「白鳥翔について知りたい」の最初の文が決定の形でない、または固定の5問の答えが ask-worker.md の期待から変わった → revert して止まる（Claude の続ける文の言い回しの揺れだけなら止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの後の追いの push を含む）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-94.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cf1d5618）: https://github.com/retroeater/mj-logs/tree/main/guide/cf1d5618

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cf1d5618/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cf1d5618/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cf1d5618/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cf1d5618/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cf1d5618/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cf1d5618/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
