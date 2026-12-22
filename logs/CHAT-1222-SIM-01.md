# CHAT-1222-SIM-01

- 着手日時: 2026-12-23（JST）
- 対象issue: なし
- ブランチ: work/1222-sim
- 着手時HEAD: 43ce22ebfd

## 指示

【Claude作成】Claude Code 向け指示：セキュリティの直し3件（セキュリティ検査を月1回動かす・本番の workers.dev の URL を止める・要求の本文を読む量に上限を付ける）

Chat-Ref: CHAT-1222-SIM-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-sim を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-sim の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-sim を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
手動だけのセキュリティ検査を毎月自動で動かし、WAF と回数制限を通らない入口を1つ減らし、Worker が大きな本文を丸ごと読む動きをなくす。

### 決定（2026-12-22、平野さん）
- `security-check.yml` を月1回動かす（採用）
- 次の3件を1本の指示にまとめてよい: `security-check.yml` の月1回の起動、本番と同じ内容を返す workers.dev の URL を止めること、`/api/ask` と `/hit` で本文を読む前に大きさを制限すること

### 前提（チャット側。平野さんの決定ではない）
- 実物は 2026-12-22 23時台の origin/cloudflare（7d3a762）でチャット側が読んだ。
- (A) `security-check.yml` は `workflow_dispatch` だけで、冒頭のコメントに「月1回の起動は #564 の段④の後に Worker の起動の表へ足す」とある。`.github/workflows/run-monthly.yml` からは呼ばれていない。
  - チャット側の案: `workflow_call` を足し、run-monthly の独立した job（ほかの job を待たない・待たせない）から呼ぶ。`schedule.json` には行を足さない。リポジトリを読むだけで Secret を使わないので、run-monthly の手動実行でも動かしてよい。
  - チャット側の案: 予約の起動のときだけ、件数の要約（zizmor の重大度ごとの件数、pip-audit の件数、履歴の走査の新しい当たりの件数、run の URL）を #304 にコメントする。Job summary だけだと誰も見ないため。書く段は、依存を入れない別の job に分け、権限は `issues: write` と要る読み取りだけにする（docs/decisions/security.md の 2026-12-04〜12-07 の PCR の形）。鍵の値・当たった行の中身は書かない。
  - 「zizmor と pip-audit は見つかっても失敗にしない」「履歴の走査は既知の一覧に無い当たりで失敗にする」は変えない。履歴の走査が失敗したときも #304 のコメントが出るようにする。
  - 過去4回の所要は1分強（2026-12-07・12-08 の run の開始と更新の時刻）。月の Actions の使用量の増えは数分の見込み。
- (B) 最上位の `wrangler.jsonc`（Worker `mj`）に `workers_dev`・`preview_urls` の指定が無い。Cloudflare の文書では、ルートの記載が無いときの `workers_dev` の既定は true。`workers/` の下の Worker は4つとも、どちらも false と書いてある。
  - 変え方の案: `"workers_dev": false` と `"preview_urls": true` を並べて書く。プレビューは運用で使うので止めない。`preview_urls` を省くと `workers_dev` に合わせて止まることがあるため、必ず明記する。
  - ダッシュボードの今の設定と、カスタムドメイン ryoei.pro がこの変更の影響を受けないこと（要確認）。公式の文書で確かめ、出典の URL をログに書く。
  - 本番の workers.dev の URL を使っている所は、チャット側の検索では見つからなかった（docs/notes/cloud-sessions.md の許可ドメインの説明に「本番の Worker の確認用」とある）。洗い直して、古くなる説明は直す。`_headers` の workers.dev の noindex の規則は、プレビューに要るので残す。
- (C) `workers/ask/src/ask.mjs` の `ask()` は `await request.json()`、`workers/hit/src/hit.mjs` の `hit()` は `await request.text()` で、本文を全部読んでから長さを調べている。
  - 目的は「上限を超える本文を最後まで読み込まないこと」。`Content-Length` は無いことも、実際と違うこともあるので、それだけに頼らない形にする（読みながら数えて打ち切るなど。形は実物に合わせて選んでよい）。
  - 上限の値はバイトで決め、画面が送る最大の本文（質問 `QUESTION_MAX` 字の日本語・JSON の `\u` の形・ほかの項目）が必ず通る値にする。決めた値と理由をログに書く。`/hit` の `BODY_MAX`（256字）を超える本文が 413 になる動きは変えない。
  - `/api/ask` の超過の応答の形は、`assets/top_ask.js` が今の扱い（答えられない旨の表示）で受けられるものを選ぶ。
  - 本文の上限の確かめは、D1 の回数を数える前・Claude API を呼ぶ前に行う。
- 未マージの work/1221-top が `workers/hit/src/hit.mjs` を変えている（チャット側が REST の compare で見た。変えている箇所は手順1で確かめる）。

## 手順
1. 前提の (A)〜(C) を実物で確かめ、食い違えば止まる。同じ目的の open issue と未マージの work/ ブランチの重なりも確かめる。
2. (A) を直す。`scripts/tests/test_run_monthly.py` などの今のテストに合わせ、job の呼び出し・権限・手動実行では #304 に書かないことを確かめる検査を足す。説明の文書（docs/notes/github-actions.md のワークフローの表と run-monthly の項、docs/notes/security.md の道具の節、`security-check.yml` の冒頭のコメント）も同じコミットで直す。作業ブランチで `security-check.yml` を手動実行し、success と Job summary の件数をログに書く。
3. (B) と (C) を直す。(C) は、上限の内・ちょうど・超過・`Content-Length` が無いときを、両方の Worker のテストに足し、足したテストが直す前のコードで落ちることを確かめる。docs/notes/cloudflare.md・ask-worker.md・hit-worker.md の該当の記述を直す。
4. テスト（`scripts/tests/`・`scripts/tests/js/`・`workers/*/test/`）と check-assets の手動実行を通し、サブエージェントに差分をレビューさせる（docs/notes/self-review.md）。マージはせず、判断待ちで止まる。

`## 報告` の「判断が必要なこと」に次を書く。
- 平野さんに頼む run-monthly の手動実行（https://github.com/retroeater/mj/actions/workflows/run-monthly.yml の「Run workflow」、ブランチは work/1222-sim、`scheduled` は付けない）と、正しいときに見える形
- マージの可否
- マージの後に確かめる項目: ryoei.pro のトップと下層のページが 200、本番の workers.dev の URL が開けない、作業ブランチのプレビューの URL が開ける、`/hit` と `/api/ask` の `Origin` なしの POST が 403。(B) が原因で崩れたときの戻し方（足した2行を戻す）。`/api/ask` に実際の質問は送らない（docs/notes/security.md「本番に送ってよい要求」）
- `run-monthly` の予約の起動の初回の日時（マージの日による）

## 止まる条件
- 前提が食い違う、同じ論点の issue がある、他セッションの着手中コメントがある
- 未マージの work/ ブランチが、この指示で変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- (B) で、カスタムドメイン ryoei.pro の配信かプレビューが止まるおそれが公式の文書から読み取れる（(B) だけ外して (A)・(C) を進める）
- 新しい依存・新しい Secret・ダッシュボードの変更が要る
- テスト・check-assets・手動実行が、今回の変更のために落ち、範囲の内で直せない（今回と無関係な失敗は、分けて報告に書く）
- 差分が、上に挙げたワークフロー・`wrangler.jsonc`・`workers/ask`・`workers/hit`・それらのテスト・説明の docs・docs/decisions・ログの外に出る

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- 上の「決定」を docs/decisions/security.md に足す
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SIM-01.md?v=<SHA> だけ）で書く。プレビューの URL はログに書かない

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。`SIM` の使用は全ブランチのコミット・ログとも0件。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- origin/cloudflare は指示文の 7d3a762 から 43ce22ebfd へ進んでいた。(A)〜(C) の前提は実物と一致
- 同じ目的の open issue は無し（`security-check`・`workers.dev`・`Content-Length`・`zizmor`・「本文 上限 hit」で検索。当たった #304・#564・#601・#654 などは別の論点）
- 未マージの work/ ブランチの重なり: 同じ行・関数・節を変えるものは無し。同じファイルの別の箇所は次のとおり
  - work/1221-top: `workers/hit/src/hit.mjs` の名前の一覧（`NAMES`・`START_NAMES`）と `docs/notes/hit-worker.md` の名前の表。今回は `hit()` と「受け口」の手順2
  - work/1103-ryo5・work/1222-slm・work/1223-aut: `docs/notes/github-actions.md` の別の行（`fetch-x-posts` の行、使用量、ランナーの選び方、morning.md の説明）

### (A) セキュリティ検査の月1回の起動

- `security-check.yml` に `workflow_call`（入力 `scheduled`）と、依存を入れない job `comment`（contents: read・issues: write）を足した。`run-monthly.yml` の job `security` から呼ぶ（`needs` なし・Secret なし）。`schedule.json` は変えていない
- pip-audit は件数を数えるため JSON で受けるようにした。照会の失敗（結果なし）は、これまで Job summary に何も出なかったが、「調べられなかった」と出る。見つかっても失敗にしない動きは同じ
- 手動実行: https://github.com/retroeater/mj/actions/runs/51102275450 は **failure**（success ではない）。落ちた段は「履歴の鍵の走査」だけで、今回の変更と無関係
  - 件数: zizmor は Low 103件・Medium 2件、pip-audit は1件（pillow 13.0.0、CVE-2026-137940、直った版の記載なし）、履歴は当たり5件（既知4・新規1）
  - 件数の出どころ: zizmor の件数と履歴はジョブのログ。Job summary の画面は API で読めないため、pip-audit の中身は同じコマンドを手元で動かして読んだ（ログの「Found 1 known vulnerability in 1 package」と一致）
  - 新規の1件: 種類 `PRIVATE KEY`、コミット 5b7dad4f53（2026-12-15、cloudflare にマージ済み）、`workers/hit/test/weekly.test.mjs`。中身を見て、テストが `crypto.subtle.generateKey` で実行時に作る鍵の PEM の枠で、鍵そのものは書かれていないことを確かめた（既知の 54a0a0989 `workers/ask/test/weekly.test.mjs` と同じ形）
  - 既知の一覧 `data/security/known-history-hits.txt` は、指示の差分の範囲の外なので変えていない
- 落ちた run でも、ジョブのログに「Set output 'zizmor'・'pip_audit'・'history'」が出ており、件数は job の出力になっている。job `comment` は skipped（手動実行では #304 に書かない）
- zizmor の件数は変更前 Low 101・Medium 2 → 変更後 Low 103・Medium 2。増えた2件はどちらも `self-repository`（リポジトリの中のワークフロー・部品を `./` で呼ぶ形。既存の101件と同じ種類）
- コメントの段を手元で3通り（件数あり・全部空・全部0）動かし、文を確かめた。空のときは「不明(調べられなかった)」と出る

### (B) 本番の workers.dev の URL

- `wrangler.jsonc` に `"workers_dev": false`・`"preview_urls": true` を足した
- 公式の文書（2026-12-22 に原文を取得）
  - https://developers.cloudflare.com/workers/wrangler/configuration/ : `workers_dev` は `route`・`routes` が無ければ既定 true。`preview_urls` は省くと今の設定を変えず、設定が無ければ `workers_dev` による。「Source of truth」に、ルートをダッシュボードだけで管理するなら `route`・`routes` を消して `workers_dev = false` を足す、とある（ryoei.pro の今の形）
  - https://developers.cloudflare.com/workers/configuration/routing/workers-dev/ : `workers.dev` を止めても Version URLs・Preview URLs は止まらない。ダッシュボードだけで止めると次のデプロイで戻る
  - 「カスタムドメインは影響を受けない」と直接書いた文は見つからなかった。上の「Source of truth」の案内と、wrangler 4.177.0 のコード（`workers_dev`・`preview_urls` は `/subdomain` の API だけに送られ、`routes` が無ければルートを変えない）から、配信が止まるおそれは読み取れないと判断した
- ダッシュボードの今の設定はここからは検証できない。本番の workers.dev の URL はマージ前の今 200 を返す（有効）
- 本番の workers.dev の URL を使っている所は無し（リポジトリ全体を検索）。`docs/notes/cloud-sessions.md`・`docs/notes/cloudflare.md` の説明を直した
- `_headers` のコメント（19〜24行）は「workers.dev の URL は本番と同一内容を返す」のままで、マージの後は古くなる。規則は残す。差分の範囲に `_headers` が無いので直していない

### (C) 本文を読む量の上限

- 両方の Worker に、本文を読みながらバイトを数え、上限を超えたら残りを読まずに打ち切る `readText()` を足した。`Content-Length` は見ない。Worker ごとに Root directory が別なので、同じ関数を2か所に置いた
- `/api/ask`: 上限 4,096 バイト。質問 200字がすべて `\uXXXX` の組（1字12バイト）で 2,400 バイト、残りは大会・ページの系統・選手名（最長 11字）で、必ず入る。超えたら 413 `{"status":"invalid","reason":"too_large"}`。`assets/top_ask.js` は知らない理由として「いまは答えられません。」を出す。D1・Claude API の前
- `/hit`: 読むのは 768 バイトまで（256字 × UTF-8 の最大3バイト）。256字の判定はそのまま
- 応答が変わる所: 4,096 バイトを超える質問を直接 POST すると、400 `too_long` が 413 `too_large` になる。画面の欄は `maxLength` 200 なので送れない
- 足したテスト2本（内・ちょうど・超過・`Content-Length` なし・実際と違う値）は、直す前のコード（定数の export だけ足した写し）で2本とも落ちた: ask は「503 !== 413」、hit は「読んだ量 1048576」。hit の 256字・257字の判定は直す前も同じ結果で、落ちるのは読んだ量の確かめ
- 実行環境（workerd）でも `wrangler dev`（scratchpad、wrangler 4.177.0）で確かめた。5MB の本文（`Content-Length` あり・chunked）は両方 413。hit は一覧に無い値 400・`Origin` なし 403、ask は空の質問 400・壊れた JSON 400・`Origin` なし 403

### 検証

- `python3 scripts/run_tests_parallel.py`: 3833件 OK。`node --test scripts/tests/js/*.test.js`: 375件 pass。`node --test workers/*/test/*.test.mjs`: 488件 pass
- check-assets の手動実行: https://github.com/retroeater/mj/actions/runs/51103198670 が fa94ea1619 で success。「Workers Builds: mj」も success で、プレビューは 200
- マージ前の本番: `/`・`/houou/`・`/pro/` は 200、`/hit`・`/api/ask` の `Origin` なしの POST は 403（UA に `mj-internal`）

### 自己レビュー（サブエージェント、1回）

要修正の指摘は0件。

| 指摘 | 扱い |
|---|---|
| `workers/ask/src/ask.mjs`: 4,096 バイトを超える質問の応答が 400 から 413 に変わる | 意図どおり（画面からは送れない。上に記載） |
| `workers/hit/src/hit.mjs` のコメント「超えれば必ず BODY_MAX も超えている」は、BOM 付きの本文では成り立たない（400 が 413 になる） | 見送り（どちらも拒否で、`assets/hit.js` は BOM を送らない） |
| `_headers` のコメントがマージの後に古くなる | 差分の範囲の外。「判断が必要なこと」に書いた |
| zizmor・`ci_requirements.py` の段が落ちると履歴の走査が動かない | 見送り（直す前からの形。コメントに「不明」と結果 failure が出る） |
| 文書の「2027-01-01 から」はマージがその日より遅れると違う | 「判断が必要なこと」の初回の日時に書いた |

## 報告

- 状態: 判断待ち / 続き: CHAT-1223-SIM-03
- ブランチ: work/1222-sim
- ログ: https://github.com/retroeater/mj/blob/work/1222-sim/docs/logs/CHAT-1222-SIM-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-sim
- 確認用URL: プレビューあり（URL は最終報告）。トップが 200。見た目の変更は無い
- マージ: 未（平野さんの判断待ち）
- issue: なし
- 判断が必要なこと:
  - **履歴の走査の既知の一覧に1行足してよいか**（推奨: 足す）。12/15 のコミットのテスト `workers/hit/test/weekly.test.mjs`（今のツリーには無く、履歴にだけ残る）の、鍵ではない文字列に当たる。足さないと、セキュリティ検査と run-monthly は毎月失敗になる。足す先の `data/security/known-history-hits.txt` は今回の差分の範囲の外なので、変えていない
  - **run-monthly の手動実行（平野さんの操作）**: https://github.com/retroeater/mj/actions/workflows/run-monthly.yml の「Run workflow」で、ブランチは work/1222-sim、`scheduled` は付けない。正しいときの形は次のとおり
    - `security / check` が動き、`security / comment` は skipped。#304 に新しいコメントは付かない
    - 上の1行を足す前は、`security / check` が「履歴の鍵の走査」の段で失敗し、run 全体も失敗になる（ほかの段は成功）。足した後は成功になる
    - `gsc`・`inspect` は skipped、`redirects`・`hits`・`closed`・`xmetrics` は今までどおり dry-run で動く
  - **マージの可否**。1行を足す場合は、足して手動実行の success を見てからのマージを勧める
  - **マージの後に確かめる項目**
    - ryoei.pro のトップと下層のページが 200
    - 本番の workers.dev の URL が開けない（今は 200）
    - 作業ブランチのプレビューの URL が開ける
    - `/hit` と `/api/ask` の `Origin` なしの POST が 403。`/api/ask` に実際の質問は送らない
    - (B) が原因で崩れたら、`wrangler.jsonc` に足した2行（`workers_dev`・`preview_urls`）を消して戻す
  - **予約の起動の初回**: 2027-01-01 02:00 JST（それより前にマージした場合。遅れたら次の月の1日 02:00 JST で、文書の「2027-01-01 から」も直す）。#304 に「セキュリティ検査(月次)」のコメントが付けば正しい
  - **`_headers` のコメントを直すか**: 「workers.dev の URL は本番と同一内容を返す」がマージの後に古くなる。動きには影響しない
- 未確認の項目:
  - #304 へのコメントの実際の書き込み。予約の起動でだけ動くため、初回（2027-01-01 02:00 JST）の後に #304 を見れば済む。文と、件数が job の出力になることは確かめた
  - ryoei.pro がカスタムドメインとして付いていることなど、ダッシュボードの今の設定。マージの後の上の確かめで分かる
  - pip-audit の1件（pillow 13.0.0、CVE-2026-137940）が mj の使い方に影響するか。直った版の記載が無く、今回は調べていない
- エラー: `security-check.yml` の手動実行が failure（今回の変更と無関係。履歴の走査の新しい当たり1件。上の「判断が必要なこと」の1つ目）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4c924aef）: https://github.com/retroeater/mj-logs/tree/main/guide/4c924aef

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
