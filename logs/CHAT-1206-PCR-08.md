# CHAT-1206-PCR-08

- 着手日時: 2026-12-06
- 対象issue: #619
- ブランチ: work/1206-pcr
- 着手時HEAD: b3d4d1e6a

## 指示

【Claude作成】Claude Code 向け指示：mj-ask の週次の入口の 401・200 の応答にも nosniff を足し、本番で確かめる
Chat-Ref: CHAT-1206-PCR-08
マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる
貼る時機: いつでも（CHAT-1206-PCR-07 は cloudflare にマージ済み〈81d385b46〉）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-PCR-07 の報告の「nosniff の無いほかの応答」のうち、`workers/ask` の週次の入口（`weekly.mjs`）の 401（Bearer が合わない）と 200（週次の要約）にも `x-content-type-options: nosniff` を足す。

### 決定（2026-12-06、平野さん）
- 週次の入口の 401・200 に nosniff を足すのを、今すぐ短い指示で行う（案B）。`workers/pros-redirect` の 301・Worker の例外による 500 系・WAF の 403 は範囲の外のまま
- マージは条件付きで承認する（PCR-07 と同じ条件で、対象を週次の入口の 401・200 に置き換える）。次をすべて満たせば Code がそのまま cloudflare へマージする
  1. テスト（CLAUDE.md の Python・Node すべて）が全部通る。401・200 の応答に nosniff が付くことを確かめるテストを足す
  2. 足したテストが、直す前のコード（origin/cloudflare）では落ちる
  3. 差分が `workers/ask`（ソースとテスト）と説明の docs（`docs/notes/ask-worker.md`・`docs/decisions/security.md`・このログ）だけ
  4. それ以外の応答（PCR-07 で直した 404・405 を含む）のヘッダと本文が変わらないことを、テストで示す
  5. マージの後、Workers Builds の check-run（`mj-ask`）が success で、本番で週次の入口の 401 に nosniff が付く（200 は合言葉が要るのでテストで代える）。付かなければ報告して止まる
  6. サブエージェントのレビューの指摘が残っていない

### 前提（チャット側。平野さんの決定ではない）
- 対象の応答と今のヘッダは CHAT-1206-PCR-07 のログの表のとおり（401: `content-type: text/plain;charset=UTF-8`、200: `cache-control: no-store`・`content-type: application/json`）。PCR-07 で入れた nosniff の付け方（共通の作り方があればそれ）にそろえる
- 本番の 401 の確かめは、週次の入口に合わない Bearer を付けた POST で行う（要確認。Secret が無ければ 404 になる。回数の制限〈`/api/ask` の POST〉には当たらない見込み）。合言葉の値はログに書かない
- `workers/ask` は AIC の系列の持ち物。未マージの AIC の作業ブランチとの重なりを確かめる

## 手順
1. 確かめ: 401・200 を返す所と今のヘッダが PCR-07 のログのとおりか確かめる（食い違えば止まる）。未マージの work/ ブランチとの重なりを確かめる
2. 直す: nosniff を足し、テストを足す。`docs/notes/ask-worker.md`・`docs/decisions/security.md` を直す
3. 確かめてマージ: テスト、サブエージェントのレビューを行い、条件1〜4・6を満たせばマージする。マージ後に条件5を確かめる。#619 に、直したこと・マージの SHA・本番の確かめの結果をコメントする（本文・状態・ラベルは変えない。1・3が残るので閉じない）

## 止まる条件
- 手順1の前提が実物と食い違う
- 他のセッションの着手中コメントが #619 にある
- 未マージの work/ ブランチが `workers/ask` の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる。条件5はマージの後なので、満たさなければ報告して止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。直す前後のヘッダ、本番の確かめ（要求・状態・ヘッダ）、マージの条件1〜6の成否を表で書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PCR-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミットは無い（`git log --all --grep`）。`PCR` は既存の系列。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- #619 は open。他のセッションの着手中コメントは無い（最後は CHAT-1206-PCR-07 の完了のコメント）。着手中のコメントを書いた（issuecomment-7451502349）
- 作業ブランチ: `origin/work/1206-pcr` は cloudflare にマージ済み、ローカルの `work/1206-pcr`（fed3a88fd）も origin/cloudflare の祖先なので、`docs/notes/cloud-sessions.md`「作業ブランチの用意」のとおり `git merge --ff-only origin/cloudflare` で b3d4d1e6a に進めた

### 手順1: 401・200 を返す所（直す前、origin/cloudflare）

`workers/ask/src/weekly.mjs` の `weeklyRequest`。前提（PCR-07 のログの表）と合っていた。

| 応答 | 状態 | ヘッダ（直す前） | ヘッダ（直した後） | 本文 |
|---|---|---|---|---|
| Bearer が合わない | 401 | `content-type: text/plain;charset=UTF-8` | 同じ＋`x-content-type-options: nosniff` | `Unauthorized`（変えない） |
| 週次の要約 | 200 | `cache-control: no-store`・`content-type: application/json` | 同じ＋`x-content-type-options: nosniff` | 要約の JSON（変えない） |

未マージの work/ ブランチ（14本）で `workers/ask/`・`docs/notes/ask-worker.md`・`docs/decisions/security.md` を変えているものは無かった（`git diff origin/cloudflare...<ブランチ> --name-only`）。

### 手順2: 直したこと

- `ask.mjs` の `NOSNIFF` を export にし、`weekly.mjs` の 401（`headers: NOSNIFF`）と 200（`{ 'cache-control': 'no-store', ...NOSNIFF }`）で使う（PCR-07 の `json()`・`notFound()`・`methodNotAllowed()` と同じ定数）。200 の `content-type` は `Response.json` が付けるままで変えていない
- テスト: `weekly.test.mjs` の 401・200 のヘッダの確かめ（PCR-07 で「変えない」として入れたもの）を nosniff 付きに変えた。`route.test.mjs` の route 経由の 401 も同じ
- docs: `docs/notes/ask-worker.md` の週次の入口の文、`docs/decisions/security.md` に CHAT-1206-PCR-08 の節

### テスト

- Python 2662 件 OK。node: ask 263・pros-redirect 7・scheduler 47 件すべて通過
- 条件2: `git archive origin/cloudflare workers/ask` を scratchpad に展開し、今のテストを当てた。今回変えた3件（route の 401、weekly の 401・200）が、ヘッダの配列に nosniff が無いことだけで落ちた。ほかに落ちた3件（鳳凰戦の期数の2件・画面の地域の文）は、展開した写しに `workers/ask` の外のファイル（`houou/results/`・`assets/top_ask.js`）が無いための ENOENT で、今回と関係ない
- 条件4: PCR-07 で入れた確かめ（route の 404・405 と 403、`ask.test.mjs` の 200・400・403・429・503 のヘッダ全体と本文）は変えずに通る。401・200 も本文（`Unauthorized`、要約の JSON の全体）とヘッダの配列全体を比べるので、nosniff のほかが変われば落ちる

### レビュー（新しい文脈のサブエージェント、1回）

要修正なし。証跡: テスト 263 件通過、直す前のコードで今回の3件だけがヘッダの違いで落ちる、`src` の `new Response`・`Response.json` は `ask.mjs` の3関数と `weekly.mjs` の2か所だけで、どれも nosniff が付く。docs の古い記述は残っていない（`docs/notes/cloudflare.md`・`docs/notes/security.md`・`docs/handover.md` を grep）。
軽微な点1件（「すべて nosniff を付ける」は、Worker の例外によるランタイムの 500 系に付かないので言い過ぎ）を直した（34edd7b9f）。

### 本番の直す前の状態（UA `mj-internal (CHAT-1206-PCR-08)`）

POST `/api/ask/weekly` に合わない Bearer（合言葉ではない固定の文字列）を付けて1回送った。回数の制限の条件式は `http.request.uri.path eq "/api/ask"` の POST だけ（`docs/notes/cloudflare.md`「Rate limiting rules: `/api/ask`」、申告値）なので当たらない。WAF の例外は `/api/ask/weekly` を含むので Worker まで届く。

| 要求 | 状態 | ヘッダ |
|---|---|---|
| POST `/api/ask/weekly`（合わない Bearer） | 401 | `content-type: text/plain;charset=UTF-8`、nosniff 無し。本文 `Unauthorized` |

### その他

- CHAT-1206-PCR-07 の #619 へのコメント（issuecomment-7451054458、マージの報告）を英語で書いていた。ほかのコメントと同じ日本語に書き直す（内容は変えない。下の「#619 へのコメント」）

### マージ

- push の直前に再 fetch したところ、origin/cloudflare は 8c3ad52f5 に進んでいた（CHAT-1206-LVP-85 の生成ページなど1179ファイル）。作業ブランチに取り込んだ。衝突は無く、取り込んだ変更は `workers/ask`・`docs/notes/ask-worker.md`・`docs/decisions/security.md` に触れていない
- 取り込み後のテスト: Python OK、node ask 263・pros-redirect 7・scheduler 47 件すべて通過。`git diff origin/cloudflare HEAD --stat` は `workers/ask`（src・test）・`docs/notes/ask-worker.md`・`docs/decisions/security.md`・このログだけ（7ファイル）
- `git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめ、`git push origin work/1206-pcr:cloudflare` を実行した（`8c3ad52f5..65262578b`）

### マージ後の確かめ（条件5）

- check-runs（65262578b）: `Workers Builds: mj-ask` が success（2026-12-06T04:31:48Z 完了、production のビルド、Build ID b9e98535-bc7a-4f72-84f3-c2b8e6c9bb37）。`Workers Builds: mj` も success
- 本番（UA `mj-internal (CHAT-1206-PCR-08)`。回数の制限の対象〈`/api/ask` の POST〉は送っていない）: 下の「## 報告」の表。401 に nosniff が付き、ほかの応答は PCR-07 の確かめと同じだった。200（週次の要約）は合言葉が要るので本番では確かめず、テストで代えた（決定のとおり）
- 確かめたのは本番の応答のヘッダまで（この変更は画面に出ない）

### #619 へのコメント

- 直したこと・マージの SHA・本番の確かめを書いた（issuecomment-7451585604）
- CHAT-1206-PCR-07 のコメント（issuecomment-7451054458）を日本語に書き直した（内容は同じ。末尾に書き直した旨を1行足した）
- issue の本文・状態（open）・ラベル（分野: セキュリティ）は変えていない

## 報告

- 状態: 完了
- ブランチ: work/1206-pcr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1206-PCR-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-pcr
- 確認用URL: なし（Worker の応答のヘッダだけの変更。本番で確かめた。`## 経過`「マージ後の確かめ」）
- マージ: 済（8c3ad52f5..65262578b、マージの SHA 65262578b）
- issue: #619（2 の続きを直した。1・3 が残るので open のまま。コメントを書いた）
- 判断が必要なこと: なし
- 未確認の項目: 本番の週次の要約の 200 の nosniff（合言葉が要るので、決定のとおり本番では確かめずテストで代えた）
- エラー: なし

直す前後のヘッダ（`workers/ask/src/weekly.mjs` の `weeklyRequest`）:

| 応答 | 状態 | 直す前 | 直した後 |
|---|---|---|---|
| Bearer が合わない | 401 | `content-type: text/plain;charset=UTF-8` | 同じ＋`x-content-type-options: nosniff`（本文 `Unauthorized` は変えない） |
| 週次の要約 | 200 | `cache-control: no-store`・`content-type: application/json` | 同じ＋`x-content-type-options: nosniff`（本文は変えない） |

本番の確かめ:

| 時点 | 要求 | 状態 | ヘッダ |
|---|---|---|---|
| マージ前 | POST `/api/ask/weekly`（合わない Bearer） | 401 | `content-type: text/plain;charset=UTF-8`、nosniff 無し |
| マージ後 | POST `/api/ask/weekly`（合わない Bearer） | 401 | `content-type: text/plain;charset=UTF-8`・`x-content-type-options: nosniff`。本文 `Unauthorized` |
| マージ後 | GET `/api/ask/weekly` | 405 | `allow: POST`・nosniff（変わらず） |
| マージ後 | GET `/api/x` | 404 | `content-type: text/plain;charset=UTF-8`・nosniff（変わらず） |
| マージ後 | GET `/api/ask` | 405 | `allow: POST`・nosniff（変わらず） |
| マージ後 | GET `/api/ask/status` | 200 | `content-type: application/json; charset=utf-8`・`cache-control: no-store`・nosniff（変わらず） |

マージの条件:

| 条件 | 成否 | 根拠 |
|---|---|---|
| 1. テストが全部通り、401・200 の nosniff のテストを足す | 満たす | Python 2662 件 OK、node ask 263・pros-redirect 7・scheduler 47 件通過。`weekly.test.mjs`・`route.test.mjs` の 401・200 の確かめを nosniff 付きにした |
| 2. 足したテストが直す前のコードで落ちる | 満たす | origin/cloudflare の写しで今回の3件がヘッダの違いだけで落ちる（ほかの3件の失敗は写しに無いファイルの ENOENT） |
| 3. 差分が `workers/ask` と説明の docs とこのログだけ | 満たす | `git diff origin/cloudflare HEAD --stat` の7ファイル |
| 4. それ以外の応答（404・405 を含む）が変わらないことをテストで示す | 満たす | PCR-07 の確かめ（404・405・403、`ask()` の 200・400・403・429・503 のヘッダ全体と本文）を変えずに通る |
| 5. `mj-ask` の check-run が success で、本番の 401 に nosniff | 満たす | production のビルドが success、上の表のとおり |
| 6. レビューの指摘が残っていない | 満たす | 1回、要修正なし。軽微な点1件も直した |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 65262578）: https://github.com/retroeater/mj-logs/tree/main/guide/65262578

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/65262578/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b64af965.md
