# CHAT-1206-PCR-07

- 着手日時: 2026-12-06
- 対象issue: #619
- ブランチ: work/1206-pcr
- 着手時HEAD: b64af9651

## 指示

【Claude作成】Claude Code 向け指示：#619 の2（mj-ask の 404・405 の応答に nosniff を足す）を直し、本番で確かめる Chat-Ref: CHAT-1206-PCR-07 マージ: 承認済み（チャットで）。ただし下の「決定」のマージの条件をすべて満たしたときだけ。1つでも満たさなければマージせず判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-pcr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1206-pcr を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-pcr origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#619 の2（Worker `mj-ask` の 404・405 の応答に `x-content-type-options: nosniff` が無い）を直す。#619 の1（CI の依存のハッシュ付きの requirements 化）は、この指示では触らない。
決定（2026-12-06、平野さん）

* #619 に着手する（朝のチャットで決定、範囲と順番はこのチャットで決定）。先に2をこの指示で直し、1は PCR の系列の `upsert-issue`・知らせの段の指示のマージの後に別の指示で直す（案A）
* マージは条件付きで承認する。次をすべて満たせば Code がそのまま cloudflare へマージする
   1. テスト（CLAUDE.md の Python・Node すべて）が全部通る。`workers/ask` に、404・405 の応答に nosniff が付くことを確かめるテストを足す
   2. 足したテストが、直す前のコード（origin/cloudflare）では落ちる
   3. 差分が `workers/ask`（ソースとテスト）と説明の docs（`docs/notes/ask-worker.md`・`docs/decisions/security.md`・このログ）だけ
   4. 404・405 以外の応答（200・400・401・429 など）のヘッダと本文が変わらないことを、テストで示す
   5. マージの後、Workers Builds の check-run（`mj-ask`）が success で、本番で 404・405 の応答に `x-content-type-options: nosniff` が付く（付かなければ報告して止まる）
   6. サブエージェントのレビューの指摘が残っていない

前提（チャット側。平野さんの決定ではない）

* 404・405 を返す所は `workers/ask/src/index.mjs` の入口（ほかの `/api/*` は 404、週次の入口 `/api/ask/weekly` の 404・405 も含む見込み〈要確認〉）。`docs/notes/ask-worker.md` の入口の表と「週次の cron」の節、`docs/decisions/security.md` の #598・#619 の行を読む。応答を作る所が複数あれば、共通の作り方にそろえてよい（振る舞いは条件4のとおり変えない）
* 404・405 のほかにも nosniff の無い応答が見つかったら、直さずにログに一覧で書く（範囲を広げるかは後で平野さんに諮る）
* `workers/ask` は AIC の系列の持ち物。未マージの AIC の作業ブランチとの重なりを確かめる
* 本番の確かめは、回数の制限（Rate limiting rule は `/api/ask` の POST）に当たらない要求で行う（例: GET `/api/x` → 404、GET `/api/ask` → 405〈要確認〉）。要求には `docs/notes/github-actions.md` などにある内部の UA の決まり（`mj-internal`）があれば従う。Workers Builds の成否は `docs/notes/cloudflare.md`「ビルド成否と本番の確認範囲（check-runs）」のとおり
* #619 の3（`assets/houou_ask.js` の `image.src = thumb`）は、この指示では触らない

手順

1. 確かめ: 404・405 を返す所と、今のヘッダを表にする。未マージの work/ ブランチ（特に AIC の系列）と `workers/ask` の重なりを確かめる
2. 直す: nosniff を足し、テストを足す。`docs/notes/ask-worker.md` と `docs/decisions/security.md`（#619 の2を直した旨）を直す
3. 確かめてマージ: テスト、サブエージェントのレビューを行い、条件1〜4・6を満たせばマージする。マージ後に条件5を確かめる。#619 に、直したこと・マージの SHA・本番の確かめの結果をコメントする（本文・状態・ラベルは変えない。1が残るので閉じない）

止まる条件

* 手順1の前提が実物と食い違う
* 他のセッションの着手中コメントが #619 にある
* 未マージの work/ ブランチが `workers/ask` の同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
* 「決定」のマージの条件のどれかを満たさない（マージせず、満たさなかった条件と理由を書いて止まる。条件5はマージの後なので、満たさなければ報告して止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。404・405 を返す所と直す前後のヘッダ、nosniff の無いほかの応答の一覧（あれば）、本番の確かめ（要求・状態・ヘッダ）、マージの条件1〜6の成否を表で書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PCR-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミットは無い。`PCR` は既存の系列（CHAT-1204-PCR-05・CHAT-1205-PCR-06 の続き）。#619 は open で、他のセッションの着手中コメントは無かった。着手中のコメントを #619 に書いた
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない
- 作業ブランチ: `work/1206-pcr` はリモートに無かったので origin/cloudflare（b64af9651）から作った
- 名前の食い違い（作業には影響しない）: CHAT-1205-PCR-06 の `docs/decisions/security.md` と #668 のコメントは、`upsert-issue`・知らせの段の指示を「PCR-07」と呼んでいるが、実際の PCR-07 はこの #619 の2の指示になった。決定の記録は書き換えていない（`upsert-issue` の指示は PCR-08 以降の番号になる）

### 手順1: 404・405 を返す所（直す前、origin/cloudflare）

| 所 | 条件 | 状態 | ヘッダ（直す前） | ヘッダ（直した後） |
|---|---|---|---|---|
| `index.mjs` の入口 | `/api/ask` に POST 以外 | 405 | `allow: POST` | `allow: POST`・`x-content-type-options: nosniff` |
| `index.mjs` の入口 | `/api/ask/status` に GET 以外 | 405 | `allow: GET` | `allow: GET`・`x-content-type-options: nosniff` |
| `index.mjs` の入口 | ほかの `/api/*` | 404 | `content-type: text/plain;charset=UTF-8` | 同じ＋`x-content-type-options: nosniff` |
| `weekly.mjs` の `weeklyRequest` | Secret `ASK_WEEKLY_TOKEN` が無い | 404 | `content-type: text/plain;charset=UTF-8` | 同じ＋`x-content-type-options: nosniff` |
| `weekly.mjs` の `weeklyRequest` | POST 以外 | 405 | `allow: POST` | `allow: POST`・`x-content-type-options: nosniff` |

本文は変えていない（404 は `Not Found`、405 は空）。前提の「`index.mjs` の入口と週次の入口〈要確認〉」は実物と合っていた。

nosniff の無いほかの応答（直していない。範囲を広げるかは後で平野さんに諮る）:

| 所 | 状態 | ヘッダ | 本文 |
|---|---|---|---|
| `weekly.mjs` の `weeklyRequest`（Bearer が合わない） | 401 | `content-type: text/plain;charset=UTF-8` | `Unauthorized` |
| `weekly.mjs` の `weeklyRequest`（週次の要約） | 200 | `cache-control: no-store`・`content-type: application/json` | 要約の JSON |

`ask.mjs` の `json()`（200・400・403・429・503）は #598 低-4 から nosniff を付けている。

### 未マージの work/ ブランチとの重なり

`git branch -r --no-merged origin/cloudflare` の各ブランチの `git diff origin/cloudflare...<ブランチ> --stat` を見た。`workers/ask/`・`docs/notes/ask-worker.md`・`docs/decisions/security.md` を変えているブランチは無かった（AIC の系列を含む）。

### 手順2: 直したこと

- `ask.mjs` に `notFound()`・`methodNotAllowed(allow)` を足し、`NOSNIFF` の定数を `json()` と共有した（応答の作り方を1か所にそろえた）
- 入口の振り分けを `index.mjs` から新しい `route.mjs` に移した。理由: `index.mjs` はデータの JSON を `import data from '../data.json'` で読み、node 22 では import attributes が無いと読めないため、テストから入口を呼べない。振り分けは移しただけで、分岐・順番は変えていない。`index.mjs` は `route(request, env, deps)` を呼ぶだけ、`scheduled` は変えていない
- `weekly.mjs` の 404・405 も同じ関数で作る（401・200 は変えていない）
- テスト:
  - `test/route.test.mjs`（新規、4件）: 404（GET `/api/x`・POST `/api/`・POST `/api/ask/`・GET `/api/ask/status/x`）・405（GET と PUT `/api/ask`、POST `/api/ask/status`）・週次の入口の 404・405 のヘッダを `[...res.headers]` で丸ごと、本文も比べる。GET `/api/ask/status` が `route` 経由でも `status()` と同じ応答になること
  - `test/ask.test.mjs`（1件足した）: 200（open）・403・400・429・503 のヘッダを丸ごと、本文を比べる（条件4）
  - `test/weekly.test.mjs`（2件の確かめを足した）: 401・200 のヘッダを丸ごと比べる（nosniff が付かないまま、条件4）
- docs: `docs/notes/ask-worker.md` のファイルの表（`index.mjs`・`route.mjs`）と週次の入口の文、`docs/decisions/security.md` に CHAT-1206-PCR-07 の節

### テスト

- 作業ブランチ: `python3 -m unittest discover -s scripts/tests` OK。node: `workers/ask/test/*.test.mjs` 262 件、`workers/pros-redirect/test` 7 件、`workers/scheduler/test` 47 件、すべて通過
- 条件2（足したテストが直す前のコードで落ちる）: origin/cloudflare の worktree に今回のテストを置いて走らせた
  - `route.test.mjs`: `route.mjs` が無いので読み込みで落ちる（ERR_MODULE_NOT_FOUND）。読み込みで落ちるだけでは確かめにならないので、直す前の振り分け（nosniff の無い 404・405）をそのまま写した `route.mjs` を置いて走らせ、nosniff を見る3件が落ち、`status` の1件だけ通ることを確かめた
  - `ask.test.mjs`（36 件）・`weekly.test.mjs`（14 件）の変えない応答の確かめは、直す前のコードでも通る（変えていないことの確かめなので、通るのが正しい）

### 本番の直す前の状態（UA `mj-internal (CHAT-1206-PCR-07)`、回数の制限の対象〈`/api/ask` の POST〉は送っていない）

| 要求 | 状態 | ヘッダ（関係する所） |
|---|---|---|
| GET `/api/x` | 404 | `content-type: text/plain;charset=UTF-8`、nosniff 無し |
| GET `/api/ask` | 405 | `allow: POST`、nosniff 無し |
| GET `/api/ask/weekly` | 405 | `allow: POST`、nosniff 無し（本番には Secret があるので 404 ではなく 405） |
| POST `/api/ask/status` | 403 | `server: cloudflare`、`content-type: text/html`。Worker の 405 ではなく、WAF のカスタムルール「Block non-GET/HEAD methods」の遮断のページ（例外は `/api/ask` と `/api/ask/weekly` だけ。`docs/notes/ask-worker.md`「本番の POST の 403（解決、2026-10-11）」）。本番では Worker まで届かないので、確かめの対象から外した |

### レビュー（新しい文脈のサブエージェント、2回）

- 1回目（`git diff origin/cloudflare HEAD`、ログを除く）: 要修正なし。証跡: テスト 262 件通過、直す前のコードに今回のテストを当てて route の nosniff の3件だけが落ちる（51 pass・3 fail）、`index.mjs` の JSON の import に属性だけ足した写しで `fetch` の結線を確かめた、import の循環なし、ヘッダの並び（小文字の昇順）は仕様どおり。wrangler のバンドルは npx の取得が権限で止まり未実行（相対パスの `.mjs` の import を足しただけ）。提案2件:
  1. route 経由の POST `/api/ask` と POST `/api/ask/weekly` のテストが無い → 足した（違う Origin で 403、違う Bearer で 401。33497db54）
  2. `ask-worker.md` の route.mjs の行に週次の 404・405 は `weekly.mjs` と添える → 直した（f69b67260）
- 1回目が挙げた範囲の外の nosniff の無い応答（記録のみ）: `workers/pros-redirect/src/redirect.mjs` の 301（本文なし、別の Worker）、Worker の例外によるランタイムの 500 系、WAF の 403（コードから制御できない）
- 2回目（直近2コミット）: 要修正なし。証跡: テスト 263 件通過、route.mjs に変異（POST `/api/ask` を 405 に、週次を 404 に）を入れると足したテストが落ちる
- 修正後のテスト: Python 2662 件 OK、node ask 263・pros-redirect 7・scheduler 47 件すべて通過

### マージ

- push の直前に再 fetch したところ、origin/cloudflare は e2ed82204 に進んでいた（CHAT-1206-PRP-105 の houou の変更）。作業ブランチに取り込んだ。衝突は無く、取り込んだのは `workers/ask` と関係のないファイルだった
- 取り込み後のテスト: Python OK、node ask 263・pros-redirect 7・scheduler 47 件すべて通過。`git diff origin/cloudflare HEAD --stat` は `workers/ask`（src・test）・`docs/notes/ask-worker.md`・`docs/decisions/security.md`・このログだけ
- `git merge-base --is-ancestor origin/cloudflare HEAD` が真であることを確かめ、`git push origin work/1206-pcr:cloudflare` を実行した（`e2ed82204..81d385b46`）

### マージ後の確かめ（条件5）

- check-runs（81d385b46）: `Workers Builds: mj-ask` が success（2026-12-06T03:51:56Z 完了、production のビルド、Build ID 5c1721f2-3e4e-4b45-8e52-7aa7c5e014a3）。`Workers Builds: mj` も success
- 本番（UA `mj-internal (CHAT-1206-PCR-07)`。回数の制限の対象〈`/api/ask` の POST〉は送っていない）:

| 要求 | 状態 | ヘッダ |
|---|---|---|
| GET `/api/x` | 404 | `content-type: text/plain;charset=UTF-8`・`x-content-type-options: nosniff` |
| GET `/api/ask/status/x` | 404 | 同じ |
| GET `/api/ask` | 405 | `allow: POST`・`x-content-type-options: nosniff` |
| PUT `/api/ask` | 405 | 同じ（WAF の例外は `/api/ask` の経路で、メソッドを問わないので Worker まで届く） |
| GET `/api/ask/weekly` | 405 | 同じ |
| GET `/api/ask/status`（変えない応答） | 200 | `content-type: application/json; charset=utf-8`・`cache-control: no-store`・`x-content-type-options: nosniff` |

確かめたのは本番の応答のヘッダまで（ブラウザでの見え方は対象外。この変更は画面に出ない）。

### #619 へのコメント

直したこと・マージの SHA・本番の確かめ・nosniff の無いほかの応答の一覧を書いた（issuecomment-7451054458）。本文・状態（open）・ラベル（分野: セキュリティ）は変えていない。

## 報告

- 状態: 完了
- ブランチ: work/1206-pcr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1206-PCR-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-pcr
- 確認用URL: なし（Worker の応答のヘッダだけの変更。本番で確かめた。`## 経過`「マージ後の確かめ」）
- マージ: 済（e2ed82204..81d385b46、マージの SHA 81d385b46）
- issue: #619（2を直した。1・3が残るので open のまま。コメントを書いた）
- 判断が必要なこと: なし（nosniff の無いほかの応答の一覧と範囲を広げるかの判断は #619 に移した）
- 未確認の項目: wrangler でのローカルのバンドル（npx の取得が権限で止まった）。本番の Workers Builds の成功と本番の応答で代えた
- エラー: なし

404・405 を返す所と直す前後のヘッダ:

| 所 | 状態 | 直す前 | 直した後 |
|---|---|---|---|
| 入口 `/api/ask` に POST 以外（`route.mjs`、元は `index.mjs`） | 405 | `allow: POST` | `allow: POST`・nosniff |
| 入口 `/api/ask/status` に GET 以外（同） | 405 | `allow: GET` | `allow: GET`・nosniff |
| 入口のほかの `/api/*`（同） | 404 | `content-type: text/plain;charset=UTF-8` | 同じ＋nosniff |
| 週次の入口 Secret が無い（`weekly.mjs`） | 404 | `content-type: text/plain;charset=UTF-8` | 同じ＋nosniff |
| 週次の入口 POST 以外（`weekly.mjs`） | 405 | `allow: POST` | `allow: POST`・nosniff |

nosniff の無いほかの応答（直していない）:

| 所 | 状態 | ヘッダ |
|---|---|---|
| `weekly.mjs` Bearer が合わない | 401 | `content-type: text/plain;charset=UTF-8` |
| `weekly.mjs` 週次の要約 | 200 | `cache-control: no-store`・`content-type: application/json` |
| 範囲の外: `workers/pros-redirect` の 301・Worker の例外による 500 系・WAF の 403 | — | — |

本番の確かめ（マージの後）:

| 要求 | 状態 | ヘッダ |
|---|---|---|
| GET `/api/x` | 404 | `content-type: text/plain;charset=UTF-8`・nosniff |
| GET `/api/ask/status/x` | 404 | 同じ |
| GET `/api/ask` | 405 | `allow: POST`・nosniff |
| PUT `/api/ask` | 405 | 同じ |
| GET `/api/ask/weekly` | 405 | 同じ |
| GET `/api/ask/status` | 200 | `content-type: application/json; charset=utf-8`・`cache-control: no-store`・nosniff（変わらず） |

マージの条件:

| 条件 | 成否 | 根拠 |
|---|---|---|
| 1. テストが全部通り、404・405 の nosniff のテストを足す | 満たす | Python 2662 件 OK、node ask 263・pros-redirect 7・scheduler 47 件通過。`route.test.mjs` を足した |
| 2. 足したテストが直す前のコードで落ちる | 満たす | origin/cloudflare の写しで nosniff を見る3件が落ちる（51 pass・3 fail） |
| 3. 差分が `workers/ask` と説明の docs とこのログだけ | 満たす | `git diff origin/cloudflare HEAD --stat` の10ファイル |
| 4. 404・405 以外の応答が変わらないことをテストで示す | 満たす | 200・400・403・429・503（`ask.test.mjs`）、401・200（`weekly.test.mjs`）のヘッダを丸ごと、本文を比べる |
| 5. `mj-ask` の check-run が success で、本番の 404・405 に nosniff | 満たす | production のビルドが success、本番の表のとおり |
| 6. レビューの指摘が残っていない | 満たす | 2回。1回目の提案2件を直し、2回目は要修正なし |

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 81d385b4）: https://github.com/retroeater/mj-logs/tree/main/guide/81d385b4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/81d385b4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/81d385b4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/81d385b4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/81d385b4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/81d385b4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/81d385b4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b64af965.md
