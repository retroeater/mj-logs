# CHAT-1201-PRP-33

- 着手日時: 2026-12-01
- 対象issue: #641・#644
- ブランチ: work/1201-prp-pg
- 着手時HEAD: a414e7191

## 指示

【Claude作成】Claude Code 向け指示：PRP-32 で戻した変更のうち、画面の変更（PRP-23・25・26・31）だけを AI 検索の変更（PRP-29）を除いて cloudflare へマージし直す
Chat-Ref: CHAT-1201-PRP-33
マージ: 承認済み（チャットで。2026-12-01 に平野さんが、下の「止まる条件」〈マージの前: PRP-32 でマージした版から AI 検索の分を除いたものと一致する・AI 検索のファイルが cloudflare と同じ・noindex が全ページに残る・pro/ を外に見せる変更とワークフローの変更が無い・テスト・個別ページの AI 検索の欄が今の本番と同じ形。マージの後: ビルドの成功・本番のページの確かめ〉でマージしてよいと単独の問いで答えた。マージの後の確かめで外れたら、戻す指示を待たずに revert して止まる）
貼る時機: いつでも（新しいセッションを推奨。毎朝の作り直し〈日本時間の朝6時〜8時ごろ〉と重なる時間は避ける）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-prp-pg を使う（戻しのある cloudflare から作り直すため、work/1130-prp-pre は続けて使わない。work/1130-prp-pre と work/1101-prp-pub はこの指示では変えない）。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-prp-pg origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページ・データだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-32 のログの `## 報告` を読み、状態が中断で、マージ（47f7c6f56..57db2bb21）と戻し（0fface350..b5f7d6572）が書かれていることを確かめる。PRP-32 のログの状態の末尾に ` / 続き: CHAT-1201-PRP-33` を足して push する。

## 目的
CHAT-1201-PRP-32 は、公開の前の変更をマージした後、本番の AI 検索の9問のうち1問（ローマ字の同名の選手）が外れたため、全部を戻した。外れたのは AI 検索（PRP-29）だけで、画面の変更は条件を全部通っていた。画面の変更だけを先に本番へ入れ直す。pro/ は未公開（noindex）のまま。

### 決定（2026-12-01、平野さん）
- 画面の変更と AI 検索の変更を分ける。画面の変更（PRP-23・25・26・31）だけを先にもう一度マージし、AI 検索（PRP-29）は、ローマ字と例文を直してから別にマージする
- マージは冒頭の「マージ:」の行のとおり。本番の AI 検索には質問しない
- 個別ページの例文「例：決勝に出たのは何回？」は、本番の答えで、決勝の回数に答えられていないと分かった（鳳凰戦の決定戦の回数を数えない・「この検索結果には決勝への進出回数は含まれておらず」）。AI 検索を直すときに選び直す（この指示ではしない）

### 前提（チャット側。平野さんの決定ではない）
- 入れる中身は「PRP-32 でマージした版（57db2bb21）から、PRP-29 の変更を除いたもの」。PRP-29 の変更は、CHAT-1130-PRP-29 のコミットが変えたファイル・行の全部（`workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data*.py`・AI 検索のデータ・そのテスト・`docs/notes/ask-worker.md` の見込み。要確認）。pro/ の生成や `assets/pro.js` に PRP-29 の変更（選手名を画面へ渡す属性など）があれば、それも除く（今の本番の Worker が知らない項目を送らないため）
- 作り方は Code が決める（例: origin/cloudflare から作ったブランチに、今の cloudflare と 57db2bb21 の差分のうち PRP-29 の分を除いたものを当て、生成物は作り直す）。戻しを打ち消す形になるので、docs/notes/branch-operations.md「マージを戻すとき」を読み、履歴を書き換えない形で行う。`docs/decisions/`・`docs/logs/` は今の cloudflare の側を保つ（PRP-32 の戻しが残したもの）。`sitemap*.xml` の lastmod は手で書き換えない
- PRP-32 の後に cloudflare へ入ったほかの作業（毎朝の作り直し・ほかのセッションのマージ）は、今の cloudflare の側を保つ
- 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）。AI 検索（`/api/ask`）には送らない

## 手順
1. PRP-29 のコミットが変えたファイルと行を表にする。上の作り方で、画面の変更だけを作業ブランチに入れる。pro/ と4大会の個人成績を `regenerate-page.yml` で作業ブランチに作り直す
2. マージの前の止まる条件を全部ここで機械的に確かめ、結果を `## 経過` に書く: 57db2bb21 と作業ブランチの差分を種類ごとに数えた表（残ってよいのは、PRP-29 の分・`docs/logs/`・`docs/decisions/`・`sitemap*.xml`・PRP-32 の後に cloudflare へ入った変更・日付で動く生成物だけ。1件ずつ理由を書く）／origin/cloudflare と作業ブランチで、AI 検索のファイルに差分が無い／noindex の数／テスト（`python3 -m unittest discover -s scripts/tests` と `node --test 'workers/ask/test/*.test.mjs'`）／プレビュー（付かなければローカル）で、個別ページの AI 検索の欄が今の本番と同じ形（例文・送る本文）で開く。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）
3. 止まる条件に当たらなければ cloudflare へマージする（CLAUDE.md「ブランチ運用」。push の出力の範囲をログに書く）。Workers Builds が success になり、`mj-ask` のビルドが動かない（動いたら理由を書く）ことを確かめる。本番で、pro/ のトップ・個別ページ2つ（白鳥翔・節の無い選手）・4大会の個人成績1つが 200 で新しい形（pro/ は noindex あり）になったことを確かめる。#641・#644 に結果をコメントし、上の「決定」を docs/decisions/pros.md に足す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
マージの前（1つでも当たればマージしない）:
- 57db2bb21 との差分に、上の「残ってよいもの」で説明できない差がある
- origin/cloudflare と作業ブランチで、AI 検索のファイル（上の PRP-29 の分）に差分がある
- PRP-29 の変更が、画面の変更（PRP-23・25・26・31）と同じ行・関数に入り組んでいて、機械的に分けられない（分けずに、入り組んだ箇所を書いて止まる）
- 生成した pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない（1件でも無い）
- `navbar.js` の「連盟プロ」の行き先・`index.html` のサイドメニュー・`llms.txt`・`_redirects`・`wrangler.jsonc`・`.github/workflows/` が origin/cloudflare から変わっている
- テストが1つでも落ちる、または `regenerate-page.yml` の `check` で止まる理由が出た（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 個別ページの AI 検索の欄が、今の本番と違う形になる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

マージの後（当たれば戻して止まる。戻し方は docs/notes/branch-operations.md「マージを戻すとき」）:
- Workers Builds のビルドが失敗した
- 本番の pro/ に noindex の無いページがある、または確かめたページが新しい形になっていない（15分で古いままなら、戻さずに「未確認の項目」へ書く。反映の遅れと区別するため）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-33.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認（2026-12-01 02:30 JST）

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順・作業ブランチ・片付け）はそろっている。同じ Chat-Ref のコミットは無い。#641・#644 は open
- PRP-32 のログ（最新は origin/work/1130-prp-pre）の状態は「中断（マージの後の確かめで外れ、戻した）」で、マージ 47f7c6f56..57db2bb21 と戻し 0fface350..b5f7d6572 が書かれている
- 作業ブランチ: work/1201-prp-pg はリモート・ローカルとも無かったので `git checkout -b work/1201-prp-pg origin/cloudflare`（a414e7191）
- PRP-32 のログ: cloudflare にあるのはマージの時点の版（状態「作業中」）だったので、work/1130-prp-pre の最新の版を写したうえで状態に「 / 続き: CHAT-1201-PRP-33」を足し、このログと同じコミット（2370ae7ef）で push（work/1130-prp-pre は変えていない）
- 着手中のコメント: #641（issuecomment-7286467650）・#644（issuecomment-7286468109）

### 1. PRP-29 の変更と分け方

47f7c6f56..57db2bb21 の中の PRP-29 のコミット（トレーラ `Chat-Ref: CHAT-1130-PRP-29`）とデータの作り直し（15ccd2d14）が変えたファイル:

| コミット | ファイル |
|---|---|
| 9439a125d feat | `assets/nav.js`・`assets/top_ask.js`・`scripts/generate_ask_data.py`・`scripts/generate_ask_data_saikyo.py`・`scripts/tests/test_top_page.py`・`workers/ask/src/ask.mjs`・`query.mjs`・`workers/ask/test/page.test.mjs` |
| 15ccd2d14 chore（データ） | `workers/ask/data.json`・`data-ouka.json`・`data-jwrc.json`・`data-wrcr.json`・`data-saikyo.json` |
| d8aa908ee・c4a2685f0 | `docs/notes/ask-worker.md`、c4a2685f0 は ask.mjs・query.mjs・page.test.mjs・`generate_ask_data_saikyo.py`・`test_ask_data.py` |
| 4831e07df | `scripts/tests/test_ask_data.py` |
| 3584a45ad | `docs/decisions/houou.md`・`pros.md` |
| fa5bfbc95・b99a7412d・2810eeaf8 | `docs/logs/`（PRP-29・PRP-26） |

- これらのファイルを、範囲の中でほかの指示（PRP-23・25・26・31）のコミットは変えていない（`test_top_page.py` には取り込みのマージ 3d80a1bd9 があるが、取り込んだ側は 47f7c6f56 にある）。pro/ の生成・`assets/pro.js` に PRP-29 の変更は無い（`#pro_name` を読むのは nav.js の側）。入り組んだ箇所は無く、ファイル単位で分けられた
- 作り方: docs/notes/branch-operations.md「マージを戻すとき」の逆向きで、`git diff --binary 47f7c6f56 57db2bb21` から、PRP-29 のファイル・`workers/`・`docs/notes/ask-worker.md`・`docs/logs/`・`docs/decisions/`・`sitemap*.xml`・生成物（pro/・houou/・ouka/・jwrc/・wrcr/）を除いて `git apply --index`（当たった。15ファイル、コミット bb2ffb981）。今の cloudflare と 57db2bb21 の差分ではなくマージの差分を当てたので、PRP-32 の後に cloudflare へ入った作業（1cebdc296・0b9b786fa・a414e7191）は保たれる
- 生成物は `regenerate-page.yml`（`pro_pages houou_pages ouka_pages jwrc_pages wrcr_pages`）で作り直した。起動の前に動いている実行は無く、生成はスプレッドシートを読むだけ。`check: true`（run 46474471883）success・「止まるページなし」（警告は前からの「別名」の行: houou 6・ouka/jwrc/wrcr 各3）→ 本生成（run 46474790372）success、コミット 026390e2e

### 2. マージの前の確かめ

57db2bb21 と作業ブランチ（026390e2e）の差分（29ファイル）:

| 種類 | 件数 | 理由 |
|---|---|---|
| pro/・houou/・ouka/・jwrc/・wrcr/ の生成物 | 0 | 作り直した生成物は 57db2bb21 と同じ |
| PRP-29 の分 | 10＋データ5 | `assets/nav.js`・`assets/top_ask.js`・`docs/notes/ask-worker.md`・`generate_ask_data.py`・`generate_ask_data_saikyo.py`・`test_ask_data.py`・`test_top_page.py`・`workers/ask/src/` 2・`workers/ask/test/` 1（47f7c6f56 と同じ中身）、`workers/ask/data*.json` 5（PRP-29 の前の形。1cebdc296 の作り直しの版） |
| `workers/ask/data-schedule.json` | 1 | PRP-32 の後の作り直し（0fface350・1cebdc296、日付） |
| `top/index.html` | 1 | 同じ（0fface350、誕生日の日付） |
| `sitemap-pages.xml` | 1 | 4大会の個人成績の一覧の lastmod が 11-30 → 12-01（戻しの後の同期 1cebdc296。cloudflare と同じ） |
| `docs/gsc/` 8・`docs/redirect-counts/2026-11.csv` 1 | 9 | PRP-32 の後に cloudflare へ入った（0b9b786fa・a414e7191） |
| `docs/logs/` | 2 | PRP-32・PRP-33 のログ |
| `docs/decisions/` | 0 | 戻しで外したので cloudflare と同じ |
| 説明のつかない差 | 0 | |

| 止まる条件（マージの前） | 結果 |
|---|---|
| 57db2bb21 との説明のつかない差 | 無い（上） |
| origin/cloudflare と作業ブランチの AI 検索のファイルの差 | 無い（`assets/nav.js`・`assets/top_ask.js`・`workers/`・`generate_ask_data*.py`・その検査・`docs/notes/ask-worker.md`） |
| 機械的に分けられない入り組み | 無い |
| pro/ の noindex | 1,099ページすべてにある（欠け0） |
| `navbar.js`・`index.html`・`llms.txt`・`_redirects`・`wrangler.jsonc`・`.github/workflows/`・`sitemap*.xml` | cloudflare と同じ |
| テスト | `python3 -m unittest discover -s scripts/tests` 全件 OK・`node --test 'workers/ask/test/*.test.mjs'` 226件 OK |
| `check` | 止まる理由なし |
| 個別ページの AI 検索の欄 | プレビュー（026390e2e の Workers Builds: mj success）と本番の `/pro/sho.shiratori.23/` で、欄を開いて「テスト」を送り、`/api/ask` への POST を途中で止めて比べた（Playwright、UA に mj-internal。POST は本番の Worker に届けていない。欄を開いたときの `/api/ask/status` の GET は両方で送られた）。どちらも例文「例：現鳳凰位は？」、欄の属性は `askUrl`・`contest` だけ、本文 `{"question":"テスト","contest":"all","context":null}`（player なし）で同じ。プレビューの `/pro/` は同じ本文、`/houou/players/` は「例：23期生の鳳凰位は？」と `context:"houou"` |

### 3. 差分レビュー（新しい文脈のサブエージェント、1回）

- must-fix・should-fix・nit なし。確かめられたこと: 当て直した15ファイルの範囲の中の履歴は PRP-23・25・26・31 と取り込みのマージだけ／`askPlayer`・`romaji_of`・`PRO_PLAYER_*`・`dataset.player`・2引数の `askPlaceholder` は差分に無い／57db2bb21 との差 29ファイルはすべて説明がつく／生成物は 57db2bb21 と同じ／テスト全件 OK／触ってはいけないファイルの差 0・noindex の欠け0

### 4. マージ（02:40 JST）

- push の直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめて `git push origin work/1201-prp-pg:cloudflare`。push の出力の範囲: **a414e7191..a0406bad4**
- a0406bad4: Workers Builds: mj success。**mj-ask のビルドは動いていない**（`workers/` の変更が無い）。`regenerate-page.yml`（run 46475834209）・サイトマップの同期（run 46475834202）success
- push で動いた再生成は `scripts/lib/results.py`（PRP-25）の変更で全ページが対象になり、コミット 224509131 は `log/index.html`・`log/search.json`・`sitemap-pages.xml` の3ファイル（224509131 の mj も success）。log/ の店の数が 1,734店（2,475件）→ 1,591店（2,293件）に減った。log/ の生成（`generate_log_pages.py`・`lib/check.py`・`assets/log.js`）はこのマージで変わっていないので、前回の log/ の作り直し（cfbbe8da1、11/30 04:02 JST）の後の元のデータ（3層のブック）の変化と見る。ほかのページは変わっていない
- 本番のページ（UA に mj-internal、4件）: どれも 200 で、cloudflare の最新の版と同じ中身

| ページ | 結果 |
|---|---|
| `/pro/` | 200・noindex あり |
| `/pro/sho.shiratori.23/` | 200・noindex あり・`data-fallback` 6件（PRP-31） |
| `/pro/ai.momose.41/`（節の無い選手） | 200・noindex あり |
| `/houou/players/`（4大会の個人成績） | 200・`houou_sns` の JSON あり（PRP-25） |

- cloudflare の pro/ の全ページ（1,099）に noindex がある（欠け0）
- 本番への要求: ページ4件（マージの後）と、マージの前の欄の確かめの `/pro/sho.shiratori.23/` 1件（読み込みに伴う assets と `/api/ask/status` の GET を含む）。`/api/ask` への POST（質問）は0件

## 報告

- 状態: 完了（マージ済み） / 続き: CHAT-1201-PRP-34
- ブランチ: work/1201-prp-pg
- ログ: https://github.com/retroeater/mj/blob/work/1201-prp-pg/docs/logs/CHAT-1201-PRP-33.md
- 比較URL: https://github.com/retroeater/mj/compare/a414e7191...a0406bad4
- 確認用URL: なし（マージ済み。本番で確かめた）
- マージ: 済（a414e7191..a0406bad4。画面の変更〈PRP-23・25・26・31〉だけ。AI 検索〈PRP-29〉は入れていない。pro/ は noindex のまま）
- issue: #641・#644（結果をコメント）
- 判断が必要なこと:
  - log/ の店の数が、マージの後の再生成で 1,734店（2,475件）→ 1,591店（2,293件）に減った。log/ の生成はこのマージで変わっておらず、11/30 04:02 JST の作り直しの後の元のデータの変化と見る（今朝の毎朝の作り直しでも同じ数になるはず）。減り方が大きいので、元のブックの変化が意図どおりか確かめるとよい（この指示の範囲の外）
  - PRP-29（AI 検索）は work/1130-prp-pre にある。cloudflare には PRP-32 の戻しと今回の当て直しが入ったので、work/1130-prp-pre に cloudflare を取り込むと PRP-29 のファイルが戻しの側（PRP-29 の前）になる。PRP-29 を直す指示では、cloudflare から作ったブランチに PRP-29 の差分を当て直す形が分かりやすい
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 90b8ac0e）: https://github.com/retroeater/mj-logs/tree/main/guide/90b8ac0e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/90b8ac0e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md
