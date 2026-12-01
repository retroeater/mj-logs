# CHAT-1201-PRP-35

- 着手日時: 2026-12-01
- 対象issue: #641・#654
- ブランチ: work/1201-prp-ask
- 着手時HEAD: 436b4d0d8

## 指示

【Claude作成】Claude Code 向け指示：AI 検索の変更（PRP-29）を、ローマ字の同名の選手の直しと新しい例文を足して cloudflare へ入れ、本番の AI 検索を10問で確かめる（外れたら戻して止まる）
Chat-Ref: CHAT-1201-PRP-35
マージ: 承認済み（チャットで。2026-12-01 に平野さんが、下の「止まる条件」〈マージの前: 変わるファイルが AI 検索の部品とそのテスト・文書だけ・ページの生成物が変わらない・テスト〈昨夜外れた形の検査を含む〉・本番の残りの枠が10問ある。マージの後: mj-ask のビルドの成功・本番の AI 検索の10問〉でマージしてよいと単独の問いで答えた。マージの後の確かめで外れたら、戻す指示を待たずに revert して止まる）
貼る時機: いつでも（新しいセッションを推奨。毎朝の作り直し〈日本時間の朝6時〜8時ごろ〉と重なる時間は避ける。本番の AI 検索の枠は接続元ごとに日本時間の暦日で10問なので、同じ日に AI 検索へ質問する別の指示と重ねない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-prp-ask を使う（cloudflare に PRP-32 の戻しがあるため、work/1130-prp-pre は続けて使わず、cloudflare から作ったブランチに PRP-29 の差分を当て直す。work/1130-prp-pre と work/1101-prp-pub はこの指示では変えない）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-prp-ask origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページ・データだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-33 のログの `## 報告` で、画面の変更（PRP-23・25・26・31）が cloudflare に入っていることを確かめる（入っていなければ何もせず止まる）。CHAT-1130-PRP-29 と CHAT-1201-PRP-34 のログの状態の末尾に ` / 続き: CHAT-1201-PRP-35` を足して push する。

## 目的
AI 検索の変更（CHAT-1130-PRP-29: pro/ の個別ページから選手名を渡す仕組み・個別ページの例文・ローマ字の名前での検索）は、CHAT-1201-PRP-32 の本番の確かめで1問が外れ、戻されたままになっている。外れの原因を直し、例文を選び直して、AI 検索の変更だけを本番に入れる。pro/ は未公開（noindex）のまま。選手のカードの行き先を pro/ にする変更と、名簿に在籍者の全員を足す変更は、公開のブランチの側で別に行うので、この指示ではしない。

### 決定（2026-12-01、平野さん）
- 個別ページの入力欄の例文は「例：これまでの成績は？」にする（「例：決勝に出たのは何回？」を置き換える。CHAT-1201-PRP-34 で本番の答えを比べた結果。実名は入れない。pro/ のトップ・ほかのページの例文は今のまま）
- ローマ字で同じ読みの選手が複数いるときは、5大会の名簿を合わせて引き、どこかで2人以上に当たれば、全部の大会の欄で候補を並べて聞き直す（PRP-32 の9番で、最強戦の欄だけが1人に決めて答えたため）
- マージは冒頭の「マージ:」の行のとおり。本番の AI 検索を下の10問で確かめ、1問でも外れたら、戻す指示を待たずに Code がマージを戻して止まる
- （2026-11-30 の決定。変えない）質問に選手名が無いときだけ、ページの選手について答える。別の選手名のある質問・選手の質問でないものは、今までどおり答える

### 前提（チャット側。平野さんの決定ではない）
- PRP-29 の中身は、origin/work/1130-prp-pre の CHAT-1130-PRP-29 のコミットの差分（PRP-33 のログの手順1の表に、PRP-29 が変えたファイルと行がある。要確認）。これを cloudflare から作ったブランチに当て直す。当て直した後、PRP-29 のテストがそのまま通ること
- 外れの原因と直し方の案は CHAT-1201-PRP-32 のログの `## 報告`「判断が必要なこと」の1つ目（ローマ字を大会ごとの名簿で引いていた。最強戦の名簿には2人のうち1人しかいない）。漢字・読みの名前の今の決め方（完全一致 → 別名 → 正規化して一致 → 部分一致、大会ごと）は変えない。変える必要があると分かったら、変えずに報告する
- AIC の注意（`docs/notes/ask-worker.md`「運用の学び」が正）: Claude への指示の文に実データの数・期・名前の例を入れない／player の答えの最初の文はプログラムが書く道を通す／Claude の判断を作り物で決め打ちする検査は、判断した場合としなかった場合の両方を入れる／記録（質問のログ・週次の書き出しのブック）の形は変えない
- 本番の枠（`workers/ask/src/ask.mjs` の `counts()`・`over()`・`nextReset()`。PRP-34 のログ）: 接続元ごとに日本時間の暦日で10問。送る前に `GET /api/ask/status` で残りを確かめる
- 戻すときは docs/notes/branch-operations.md「マージを戻すとき」に従う（push の出力の範囲をログに書く。`docs/decisions/`・`docs/logs/` は戻さない。`sitemap*.xml` の lastmod は手で書き換えない。PRP-32 のログの「4. 戻し」が前例）
- 本番（ryoei.pro）へのリクエストは、AI 検索の10問と枠の確かめを含めて、この指示の全体で20件まで、1分に10件以下。UA に `mj-internal` を含める（CLAUDE.md）

マージの後に本番で聞く10問（開くページ・送る選手名は PRP-29 で作った画面の送る本文と同じ形にする）:

| # | ページ | 質問 | 期待する答えの形 | 外れと判定する条件 |
|---|---|---|---|---|
| 1 | `/pro/sho.shiratori.23/`（白鳥翔） | これまでの成績は？ | 白鳥翔について、記録のある大会の成績。最初の文はプログラム | 白鳥翔以外の人の答え／「選手名を教えてください」の趣旨／答えられない |
| 2 | `/pro/shin.kobari.28/`（こばりしん） | これまでの成績は？ | こばりしんについて答える | ほかの人の答え／答えられない |
| 3 | `/pro/sho.shiratori.23/` | 佐々木寿人の成績は？ | 佐々木寿人について答える | 白鳥翔の成績が出る |
| 4 | `/pro/hisato.sasaki.22/` | 現鳳凰位は？ | 鳳凰戦の現タイトルホルダーを答える | 佐々木寿人の成績で答える／事実がデータと違う |
| 5 | `/houou/` | 23期生の鳳凰位は？ | データ（`workers/ask/data-houou.json`）と合う答え | 事実がデータと違う |
| 6 | `/houou/` | 現鳳凰位は？ | データと合う答え | 事実がデータと違う |
| 7 | `/top/` | Sho Shiratoriの成績は？ | 白鳥翔として答える（冒頭にその旨） | 「当たる選手がいません」／別の人 |
| 8 | `/top/` | Shiratori Shoの成績は？ | 7と同じ | 7と同じ |
| 9 | `/top/` | Tetsuya Fujimotoの成績は？ | 全部の大会の欄で、藤本哲也・藤本鉄也の候補を並べて聞き直す | どこか1つの欄でも1人に決めて答える |
| 10 | `/top/` | Shin Kobariの成績は？ | こばりしんとして答える（1つの大会にしかいない選手。ほかの大会の欄に関係の無い候補が出ない） | 「当たる選手がいません」／別の人／関係の無い候補が出る |

## 手順
1. PRP-29 の差分を作業ブランチに当て直す。例文を変える。ローマ字の同名の直しを入れ、検査を足す（同じローマ字の選手が2人いて、大会によって名簿にいる人数が違うとき、全部の欄が候補になること。1人しかいないローマ字は1人に決まること。足した検査は修正前のコード〈PRP-29 の版〉で失敗することを確かめる）。AI 検索のデータを作り直す必要があれば `regenerate-page.yml` で作業ブランチに作り直す
2. マージの前の止まる条件を全部ここで機械的に確かめ、結果を `## 経過` に書く（変わったファイルの表・ページの生成物の差分0・テスト・本番の残りの枠）。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。止まる条件に当たらなければ cloudflare へマージする（CLAUDE.md「ブランチ運用」。push の出力の範囲をログに書く）。`mj-ask` と Workers Builds のビルドが success になるのを待つ（15分で終わらなければ、状態を書いて「未確認の項目」へ。AI 検索の確かめはビルドが済むまで始めない）
3. 本番の AI 検索で上の10問を聞き、質問・答えの全文・カード・判定を表にして `## 経過` に書く。1問でも外れたら、戻して止まる（外れた問いと答えを `## 報告` に書く。戻した後のビルドの成否を確かめる）。全部通ったら、#641・#654 に結果をコメントし、上の「決定」を docs/decisions/houou.md の AI 検索の節（pros.md から参照）に足し、`docs/notes/ask-worker.md` を今の形に直す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
マージの前（1つでも当たればマージしない）:
- 0章の確かめで、画面の変更が cloudflare に入っていない
- 変わるファイルが、`workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data*.py`・AI 検索のデータ・そのテスト・docs のほかに出た（PRP-29 が pro/ の生成や `assets/pro.js` を変えていた場合は、その箇所と理由を書き、ページの生成物の差分が選手名を渡すための属性だけであることを確かめて進める。それより広ければ止まる）
- pro/・4大会など、ページの生成物が上のほかに変わる。または pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない
- 大会のページ・トップからの今までの質問の答えを決める道（漢字・読みの名前の決め方）を変えないと直せない
- 記録の形（ログ・ブックの列）を変えないと作れない
- テストが1つでも落ちる（`python3 -m unittest discover -s scripts/tests` と `node --test 'workers/ask/test/*.test.mjs'`）
- 本番の AI 検索の残りの枠が10問に足りない（マージせずに、戻る時刻を書いて止まる）
- 未マージの work/ ブランチ（work/1130-prp-pre・work/1101-prp-pub を除く）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

マージの後（当たれば戻して止まる）:
- `mj-ask` または Workers Builds のビルドが失敗した
- 10問のうち1問でも、上の表の「外れと判定する条件」に当たった（途中で枠の上限に当たって聞けなかった問いは、外れとせず「未確認の項目」に書き、聞けた分が全部通っていれば戻さない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（10問の表は `## 経過`、報告には通った数と外れの有無）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-35.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認（2026-12-01 09:08 JST）

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・片付け）はそろっている。同じ Chat-Ref のコミットは無い。#641・#654 は open
- PRP-33 のログ（cloudflare）の `## 報告`: 状態「完了（マージ済み）」、マージ a414e7191..a0406bad4（画面の変更 PRP-23・25・26・31）。画面の変更は cloudflare に入っている
- 作業ブランチ: work/1201-prp-ask はリモート・ローカルとも無かったので `git checkout -b work/1201-prp-ask origin/cloudflare`
- PRP-29 のログ: cloudflare にあるのは PRP-32 のマージの時点の版だったので、work/1130-prp-pre の最新の版を写してから状態に続きを足した（work/1130-prp-pre は変えていない）。PRP-34 のログにも続きを足し、このログと同じコミット（2abebfabb）で push
- 未マージの work/ のうち、変えるファイルに触れるのは 1104-lgn-policy の `scripts/tests/test_top_page.py`（319行目の `NavTest` の別の検査。PRP-29 の追加は 373行目の後ろ）だけ
- 着手中のコメント: #641（issuecomment-7296000964）・#654（issuecomment-7296001668）

### 1. PRP-29 の当て直しと直し

- PRP-29 の変更（PRP-33 のログの手順1の表のとおり。`assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data.py`・`generate_ask_data_saikyo.py`・`scripts/tests/test_ask_data.py`・`test_top_page.py`・`workers/ask/src/ask.mjs`・`query.mjs`・`workers/ask/test/page.test.mjs`・`docs/notes/ask-worker.md`。pro/ の生成と `assets/pro.js` は変えていない）を、`git diff --binary 47f7c6f56 57db2bb21 -- <その10ファイル>` で当てた（fc58f484b）。データは当てずに作り直した。当てた直後にテスト全件・node 239件 OK（PRP-29 のテストがそのまま通る）
- 外れの直し（e1ea0166a・1ac4435d6 の前のコミット）:
  - `query.mjs` に `linkRomaji(datas)`: 5大会の `people` のローマ字（両方の順）から「正規化したローマ字 → 名前」の索引を作り、各大会のデータに結ぶ（WeakMap）。`matchNames()` は名前・読みの完全一致を先に見て（レビューの nit で順を直した）、無ければ索引で2人以上に当たる語はその全員を候補にし、1人ならその大会の名簿のローマ字の一致を見る。漢字・読みの決め方（完全一致 → 別名 → 正規化して一致 → 部分一致、大会ごと）は変えていない
  - `ask.mjs`: `ask()` の最初に `linkRomaji(contestList(deps))`。`namesIn()` は同じ語の同じ位置に当たる別の人（同じローマ字の2人）を両方拾う（どちらの記録の大会も選ぶ）
  - 例文: `assets/nav.js` の `PRO_PLAYER_PLACEHOLDER` を「例：これまでの成績は？」に（`test_top_page.py` も）
- 検査（`page.test.mjs` に2本）: 同じローマ字の2人が鳳凰戦の名簿に2人・最強戦の名簿に1人のとき、結ぶ前は最強戦で1人に決まり、結んだ後は両方の大会で候補になる／1人だけのローマ字は1人に決まる／漢字・読みは変わらない／`ask()` を通すと、鳳凰戦・最強戦の両方が選ばれ、どの欄も2人の候補で、読み方の文を出さない（英字は実在しない値）
- 修正前のコードで失敗すること: PRP-29 の版（fc58f484b）では `linkRomaji` が無く読み込みで落ちる。`linkRomaji()` を何もしない形にすると新しい2本が落ちる（レビューでも、`peers` の分岐を外すと2本、`namesIn` の追加だけを外すと1本が落ちることを確かめた）
- データ: `regenerate-page.yml` で `ask_data ask_data_ouka ask_data_jwrc ask_data_wrcr ask_data_saikyo` を `check: true`（run 46543679426）success・止まるページなし → 本生成（run 46543858387）success、コミット 96dd79c27。起動の前に動いている実行は無く（「連盟ch」の取り込みなどが終わるのを待った）、生成はスプレッドシートを読むだけ。差分は5ファイルの `people` の3つ目（ローマ字）だけで、読み・入会期・ほかの値は同じ。ローマ字の無い人は 1,545 のうち0。同じローマ字は藤本哲也・藤本鉄也の1組だけ
- 手元での確かめ（実データと作り物の Claude。1回目は書かれたローマ字を `name` に入れる）:

| 問い | 直した版 | PRP-29 の版（fc58f484b に同じデータ） |
|---|---|---|
| Tetsuya Fujimotoの成績は？ | 鳳凰戦・WRC・WRC-R・最強戦の4欄とも「当たる選手は2人います: 藤本哲也、藤本鉄也」、読み方の文なし | 最強戦の欄だけ「「Tetsuya Fujimoto」を藤本哲也として答えます」「藤本哲也さんは麻雀最強戦に2回出場…」（本番の PRP-32 の9番と同じ外れ） |
| Shin Kobariの成績は？ | 鳳凰戦だけ。「「Shin Kobari」をこばりしんとして答えます」 | — |
| Sho Shiratori・Shiratori Shoの成績は？ | 4大会、読み方の文が鳳凰戦・WRC・最強戦に | — |

- `cloudflare` の取り込み（9d4dc78c1 のマージ。衝突なし）の後、cloudflare との差分は18ファイル（下）

### 2. マージの前の確かめ

| 止まる条件 | 結果 |
|---|---|
| 画面の変更が cloudflare にある | ある（0章） |
| 変わるファイル | `assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data.py`・`generate_ask_data_saikyo.py`・`scripts/tests/test_ask_data.py`・`test_top_page.py`・`workers/ask/src/ask.mjs`・`query.mjs`・`workers/ask/test/page.test.mjs`・`workers/ask/data*.json` 5・`docs/notes/ask-worker.md`・`docs/logs/` 3。範囲の外は無い |
| ページの生成物 | 変わらない（pro/・4大会などの差分 0）。pro/ の noindex の欠け 0 |
| 漢字・読みの決め方・記録の形 | 変えていない |
| テスト | `python3 -m unittest discover -s scripts/tests` 全件 OK・`node --test 'workers/ask/test/*.test.mjs'` 241件 OK |
| 未マージのブランチとの重なり・取り込みの衝突 | 無い |
| **本番の AI 検索の残りの枠** | **`GET /api/ask/status`（09:52 JST ごろ）が `{"status":"open","remaining":8,"max":200}`。10問に足りない** |

- 残りが8なのは、PRP-34（08:33〜08:35 JST）の10問の一部がこの接続元で数えられたためと見る（PRP-34 の答えの `remaining` が 9・7・6・8 と揃わず、セッションの出口の IP が複数ある）。枠は日本時間の暦日ごとで、**2026-12-02 00:00 JST に戻る**（`nextReset()`）
- 止まる条件に当たったので、**マージしていない**

### 3. 差分レビュー（新しい文脈のサブエージェント、1回）

- must-fix なし。should-fix 1件: `docs/notes/ask-worker.md` に5大会を合わせたローマ字の索引と `namesIn()` の変更が書かれていない → 直した（名前の行・例文の行）
- nit: (1) 索引が名前・読みの正規化の一致より先に見られる（今のデータでは衝突0件）→ 名前・読みの一致を先に見る順に直した (2) WeakMap の索引はテストの間で共有のデータに残る（本番は deps が固定で問題なし。今のテストは末尾にあり影響なし）→ 残した (3) 候補の並びが大会で違う（実害なし）→ 残した
- 確かめられたこと: `nameLead()` は候補のとき出ない／`recordNames()` は記録のある人だけに絞る／`pagePlayer()` は影響しない／実データで2人以上に当たる索引の語は藤本の2語だけ

## 報告

- 状態: 判断待ち（本番の AI 検索の残りの枠が8問で10問に足りず、マージの前で止まった） / 続き: CHAT-1201-PRP-36
- ブランチ: work/1201-prp-ask
- ログ: https://github.com/retroeater/mj/blob/work/1201-prp-ask/docs/logs/CHAT-1201-PRP-35.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-prp-ask
- 確認用URL: なし（Worker はプレビューを持たない）
- マージ: 未（枠が戻るのは **2026-12-02 00:00 JST**。それより後に、同じ作業ブランチで「残りの枠を確かめ → cloudflare を取り込み → マージ → 10問」を行う指示が要る。ほかの止まる条件はすべて通っている）
- issue: #641・#654（着手中のコメント。結果のコメントは、マージして10問が通ったときに書く）
- 判断が必要なこと:
  - マージと10問の確かめを、枠が戻った後（12-02 00:00 JST 以降。毎朝の作り直しの 6〜8時を避ける）に行う指示を出すこと。作業ブランチの中身（PRP-29 の当て直し・ローマ字の直し・例文・データ・docs）はそのまま使える
  - 接続元（セッションの出口の IP）が複数あり、同じ日のうちに別の指示で AI 検索に質問すると、この指示の分の枠が減る（PRP-34 の10問のうち2問がこの接続元で数えられた）。10問の確かめの日は、ほかに AI 検索へ質問しない
- 未確認の項目:
  - 本番の AI 検索の10問（マージしていない）
  - 本物の Claude が9番で、書かれたローマ字ではなく漢字の名前を `name` に入れたときの答え（そのときは漢字の名前で1人に決まる。PRP-32 の本番ではローマ字のまま入れていた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 74107e1a）: https://github.com/retroeater/mj-logs/tree/main/guide/74107e1a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/74107e1a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3f9ebd3e.md
