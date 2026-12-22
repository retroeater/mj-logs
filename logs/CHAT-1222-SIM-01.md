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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 43ce22eb）: https://github.com/retroeater/mj-logs/tree/main/guide/43ce22eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/43ce22eb.md
