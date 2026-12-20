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

## 経過

### 着手の確かめ

- 「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- Chat-Ref の重複なし（`git log --all --grep CHAT-1208-AIC-93` が0件）。#726 は open
- CHAT-1208-AIC-87 のログの状態の末尾に `/ 続き: CHAT-1208-AIC-93` を足した（ab6a420d03）
- 未マージの work/ ブランチ: 対象のファイル（`workers/ask/`・`generate_log_pages.py`・`regenerate.py`・`test_log_pages.py`・ask-worker.md・log-page.md）を変えているのは `work/1205-top` の `scripts/regenerate.py` だけ。変えているのは `OUTPUT_OVERRIDES` の `top_page` の項目で、この指示が変える `log_pages` の項目とは別の行（止まらない）

### 手順1: data-log.json を書く（9428a3c888）

- `generate_log_pages.py` に `ask_data()`・`ASK_DATA_PATH`（`workers/ask/data-log.json`）を足し、`main()` が書く。`check_page()` にも試しを足した。`regenerate.py` の `log_pages` の出力を `log/ workers/ask/data-log.json` にした（pro_pages が `workers/ask/data-profile.json` を同じ形で返している）
- 列: 店 = [鍵, 店名, 駅（表示）, 突き合わせ用の駅, 別名, 投稿]、投稿 = [人の番号, 日付, メニュー]。`search_data()` と同じ値（X の URL・画像・座標・ジャンル・都道府県は持たない）。`asof` は最も新しい投稿の日付（生成の日付にすると毎朝 data-log.json が変わり mj-ask が作り直るため）
- 初版はシートを読まず、今の `log/search.json` から同じ列で作った（268,255 バイト、gzip 95,566 バイト。`asof` 2026-12-07）。次の log/ の再生成で生成スクリプトの出力に置き換わる（値は同じ見込み）
- テスト: `test_log_pages.py` の `AskDataTest`（列が `search_data()` と一致・`asof` が最も新しい日付・空のとき ""）。62件 OK

### 手順2: Worker（afdcbf1e7d）

- 5大会の `planSchema()` は変えずに済んだ（止まる条件に当たらない）。`ask()` で `contest: "all"` かつ `context: "log"` かつ `deps.log` があるときだけ `context = LOG` にし、回数の検査の後で `logAsk()` へ。ほかの要求は前の分岐のまま
- `workers/ask/src/log.mjs`: ログ用の1回目の指示（`logPlanSystem()`。投稿者2人と今日の日付を入れる）と schema（`LOG_PLAN_SCHEMA`。型 station・person・shop・menu・date・none、引数 station・person・shop・menu・year・month）、答え（`logAnswer()`）。正規化は query.mjs の `normalize()`（assets/log.js の normalize と同じ）
- `logAsk()`（ask.mjs）: 1回目だけ呼び（`callClaude` の label は plan）、答えを `record()` で記録（型 `all:log:<型>`、none は `all:log:`、引数 `{"log": {…}}`）。応答は `scheduleReply()` と同じ形（`contests`・`players` は空）。失敗は 503 と「失敗: 」の記録（5大会と同じ）
- index.mjs で `data-log.json` を読み `deps.log` に足した
- 暫定の形（判断が必要なこと）:
  - 店名が2店以上に当たるとき: 「「X」に当たる店はN軒あります。」と、店ごとに「店名（駅） N件（最新 日付）」を投稿の多い順に10軒まで。出典は店名がみな同じなら `?store=<店名>`（log/ で同じ名前の店がすべて出る）、名前の一部で違う名前の店に当たれば `?tag=<語>`
  - 月の問い: 件数と店は月で数え、出典は年のログ（`?year=YYYY`）。注に「リンク先のログはYYYY年のすべての投稿です（月では絞れません）。」
- ほかに選んだ形: 駅の出典 `?station=` は log/ では近くの駅（800m）の店も出すので、注に「リンク先のログには、近くの駅の店も出ます。」。メニューの出典 `?tag=` は店名・駅にも当たるので同じく注を付けた
- テスト `workers/ask/test/log.test.mjs`（15件）: 型ごとの答え・同じ店名・名前の一部で違う店・月・該当なし・none と引数の欠け・10軒の上限・context: "log" の要求（ログの1回目だけ・記録の型）・1回目が none・1回目の失敗・同梱のデータの形
- 足す前のコードでも通るかの確かめ: `git archive HEAD workers/ask`（Worker の変更の前の 9428a3c888）を scratchpad に展開し、新しいテストと log.mjs だけを置いて流した。「ログのデータがあっても、5大会の要求はログの1回目を呼ばず、記録の型も今までどおり」「context が無い横断(5大会)もログの1回目を呼ばない」「contest: "log" と、ログのデータの無い Worker の context: "log" は今までどおり 400」の3件は pass 3 / fail 0。ログの要求の検査（「context: "log" の問いは…」）は fail 1（前のコードは 400）
- テストの全件: `node --test 'workers/ask/test/*.test.mjs'` 307 pass / 0 fail、`node --test scripts/tests/js/*.test.js` 70 pass / 0 fail、`python3 -m unittest discover -s scripts/tests` 2846件 OK

### 手順3: docs（304a18e0be）

- docs/notes/ask-worker.md に「ログ（`context: "log"`、2026-12-08、#726 の段階A）」の節、docs/notes/log-page.md の「生成:」に data-log.json の1行

### 自己レビュー（サブエージェント、2回）

1回目（差分 origin/cloudflare...304a18e0be。要修正なし、提案6件）:

| 指摘 | 扱い |
|---|---|
| 範囲外の月（0・13）を null に落として年の答えを返す | 直した（759946a8ad。答えない） |
| 年を言わない月の問いは答えられない | 見送り（#726 のコメント） |
| 投稿者の前方一致・同じ日付の並びに `簡略化:` が無い | 直した（759946a8ad） |
| 名前の違う店の `?tag=` に注が無い | 直した（759946a8ad） |
| `latestOf` を比較ごとに呼ぶ・`nullable`/`NONE` の二重定義 | 見送り（#726 のコメント。循環 import を避けるため） |
| 問いの語を「ありません」の文・ラベルに写す | 意図どおり（textContent で描画、問いは200字まで。#726 のコメントに記録） |

レビュー側の確かめ: テスト 307 pass・2846 OK。ask.mjs だけを origin/cloudflare の版に戻すと log.test.mjs の log の流れの3件だけが落ち、5大会の流れ・400 の4件は通った。出典の各パラメータが assets/log.js の照合（素の値の完全一致、`?tag=` は部分一致）で絞れること、weekly.mjs が型を解析しないことを確かめた。

2回目（759946a8ad だけ。要修正なし、提案3件）:

| 指摘 | 扱い |
|---|---|
| `month: null` そのものの検査が無い | 見送り（#726 のコメント。`{ year: 2025 }` の検査が同じ経路を通る） |
| year と month で文字列の扱いがそろわない | 見送り（#726 のコメント。schema は integer） |
| 整数でない月の検査が無い | 見送り（#726 のコメント） |

2回目の後にコードは直していない。#726 のコメント: https://github.com/retroeater/mj/issues/726#issuecomment-7512747498

- 直しの後のテスト: workers/ask 307 pass / 0 fail、scripts/tests/js 70 pass / 0 fail、scripts/tests OK

### マージ（cf1d56188c）

- マージの条件: (1) テスト3種が通る（上と、origin/cloudflare の取り込みの後にもう一度: workers/ask 307 pass・js 70 pass・scripts/tests OK）(2) log.test.mjs の後半3件は足す前のコードでも通り、ログの1回目を呼ばないことを確かめる（上） (3) 差分の範囲: `docs/decisions/operations.md`・`docs/logs/`・`docs/notes/ask-worker.md`・`docs/notes/log-page.md`・`scripts/generate_log_pages.py`・`scripts/regenerate.py`・`scripts/tests/test_log_pages.py`・`workers/ask/`（data-log.json・src・test）だけ (4) 自己レビュー2回とも要修正なし。2回目の後は直していない (5) check-assets の `check`: 759946a8ad success、取り込みの後の cf1d56188c success
- origin/cloudflare（3269a9aa13、SNB-06・07 の変更）を取り込んだ。衝突なし。取り込んだ側は `workers/ask/` に触れていない
- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が成功。`git push origin work/1208-aic-log:cloudflare`（3269a9aa13..cf1d56188c）
- cf1d56188c の check-runs: `Workers Builds: mj-ask` success（09:43:32Z）、`Workers Builds: mj` success、`regenerate` success（`generate_log_pages.py` の push で log_pages が作り直ったが、差分のコミットは出なかった。生成の出力が初版の data-log.json と同じだったことになる）、`check` success

### 本番の確かめ（09:44Z ごろ、`Origin: https://ryoei.pro`、UA `mj-internal aic-93-check`、8問）

固定の5問（`contest: "all"`、`context: "houou"`）:

| 問い | 答え（要点） | 見立て |
|---|---|---|
| 現在の鳳凰位は？ | 白鳥翔、「鳳凰位になった鳳凰戦は第42期」。人数・「ほか」なし | 白鳥翔で一致。第41期を書かないのは前からの答え（CHAT-1105-AIC-37 の本番も「第42期の鳳凰戦です」） |
| 第1期から第10期の鳳凰位は？ | 6人を古い期の順に（第1・4期、第2・5・6・10期、第3期、第7期、第8期、第9期） | data.json の finals と一致 |
| 鳳凰位になった人は全部で何人？ | 23人。白鳥翔を先頭に新しい期から10人、「ほか13人」 | 一致（finals の優勝者は23人） |
| 通算得点の上位15人は？ | 10人・「ほか5人」・全15人。出典「鳳凰戦 ランキング（通算）」 | 期待どおり |
| 白鳥翔の第40期の成績は？ | 鳳凰戦は「A2リーグで1位、結果は昇級」。WRC リーグの欄も付いた（内容は伏せる） | 鳳凰戦は data.json と一致。得点（278.8）を書かないのは前からの答え（CHAT-1117-AIC-52 の本番も「A2 1位 昇級」） |

5問ともカードの行は答えに出た名前のうちの在籍者（内訳は伏せる）。この指示は5大会の流れのコードを変えていない（log.test.mjs の後半）。

ログの3問（`contest: "all"`、`context: "log"`）:

| 問い | 答え | data-log.json との照らし合わせ |
|---|---|---|
| 北浦和駅の店は？ | 「北浦和駅の店は3軒、投稿は5件です。」かねかつ 3件（最新 2026-11-17）・アカシエ 1件（最新 2026-11-17）・蘭豆 1件（最新 2026-09-12）。注「リンク先のログには、近くの駅の店も出ます。」、出典 `/log/?station=北浦和`、asof「ログ 2026-12-07 の投稿まで」 | 一致（駅が北浦和の店は3軒、投稿 3・1・1） |
| 谷岡さんの投稿は何件？ | 「（投稿者）さんの投稿は1665件（1293軒）です。」と新しい投稿5件（2026-12-07〜2026-11-26）、出典 `/log/?name=…` | 一致（人の番号 0 の投稿 1,665件・1,293軒） |
| ラーメンの投稿は？ | 「「ラーメン」を含むメニューの投稿は282件（198軒）です。」と新しい投稿5件（2026-12-06〜2026-11-21）、注と出典 `/log/?tag=ラーメン` | 一致（Worker と同じ正規化〈カタカナをひらがなに〉で 282件・198軒。最初に NFKC だけで数えて 228件になったのは、ひらがなの「らーめん」を数え漏らした照らし側の誤り）。新しい5件の日付・店も一致 |

- 3問とも1回目が想定の型（station・person・menu）を選び、Claude の呼び出しは1回（応答に2回目の文が無い）。X の本文・Google の値は出ていない
- `remaining` は 9 → 5（この指示で8問を送った）
- 外れなし。revert しない

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - 仮置き1（店名が2店以上に当たるとき）: 「「X」に当たる店はN軒あります。」と、店ごとに「店名（駅） N件（最新 日付）」を投稿の多い順に10軒まで並べる。出典は店名がみな同じなら `/log/?store=<店名>`（同じ名前の店がすべて出る）、名前の一部で違う名前の店に当たれば `/log/?tag=<語>`（注「リンク先のログには、メニュー・駅などに語を含む投稿も出ます。」）。1軒だけ当たれば `/log/?shop=<鍵>` で、その店の新しい投稿5件
  - 仮置き2（月の問いの出典）: 件数と店は月で数え、出典は年のログ `/log/?year=YYYY`（log/ に月の絞り込みは無い）。注「リンク先のログはYYYY年のすべての投稿です（月では絞れません）。」
  - 年を言わない月の問い（「3月の投稿は？」）は、1回目が year を入れなければ「答えられません」になる。「年が無ければ今年」とするかは未決（#726 のコメント）

## 報告

- 状態: 完了
- ブランチ: work/1208-aic-log
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-AIC-93.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-aic-log
- 確認用URL: なし（Worker の変更で、画面は変えていない。本番に8問を送って確かめた。`## 経過`「本番の確かめ」）
- マージ: 済（cf1d56188c）。`Workers Builds: mj-ask` success。本番の固定の5問は前と同じ事実、ログの3問はデータと一致
- issue: #726 にレビューの提案（直さなかったもの）をコメントした（https://github.com/retroeater/mj/issues/726#issuecomment-7512747498 ）。#726 は open のまま（画面〈`assets/nav.js` から `context: "log"` を送る〉は TOP の系列の後の指示）
- 判断が必要なこと: なし
- 未確認の項目: log/ の画面から送る問い（画面の変更が入るまで来訪者の問いはログの答えに流れない）。週次の書き出しでの `all:log:<型>` の行の見え方（weekly.mjs は型を解析しないことはコードとレビューで確かめた。実際の書き出しはまだ）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
