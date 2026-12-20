# CHAT-1220-ANL-07

- 着手日時: 2026-12-20（JST）
- 対象issue: #550
- ブランチ: work/1220-anl
- 着手時HEAD: fda591de56

## 指示

【Claude作成】Claude Code 向け指示：自ドメインの計測（#550）の本番の確かめと、Worker `mj-hit` ができた後の文書の直し
Chat-Ref: CHAT-1220-ANL-07
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1218-ANL-06 の判断待ちの後。Worker `mj-hit` は作ってある）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-anl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1220-anl を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Worker `mj-hit`（H5）ができて本番で数え始めたので、受け口の確かめと月次の集計の試しを行い、文書を今の状態に直す。コード・生成物・ワークフローは変えない。月次の集計を有効にする（`ENABLED` を `'true'`）のはこの指示では行わない。
決定（2026-12-20、平野さん）

* なし（この指示は、確かめと文書の直しだけ。今日より前の決定は docs/decisions/cloudflare.md の「2026-12-15（CHAT-1215-ANL-01）」「2026-12-15（CHAT-1215-ANL-02）」「2026-12-17（CHAT-1217-ANL-05）」と CHAT-1218-ANL-06 の節のまま）

前提（チャット側。平野さんの決定ではない）

* 平野さんの手作業 H5 の結果（チャット側がスクリーンショットと REST で見た）
   * 2026-12-19 に Worker `mj-hit` を作った。作るときの画面: Project name `mj-hit`、Build command 空、Deploy command `npx wrangler deploy`、Path `/workers/hit`、API token は既存の `mj build token`、Enable Preview builds は OFF、Protect with Cloudflare Access は OFF。「`mj build token` に artifacts_read・artifacts_write が無い」の注意書きが出たが、トークンは触らずに Deploy した
   * 2026-12-20 に cloudflare の先頭のコミットの check-run に `Workers Builds: mj-hit` の success が出ていた（REST）
   * 2026-12-20 の Settings の画面: Production branch `cloudflare`、Build watch paths の Include は `workers/hit/**` の1つだけ、Exclude は `node_modules/**, .git/`。画面には「Unsaved changes」が出ていて、Save を押したかは未確認（平野さんに伺っている）
* 本番の送信（2026-12-20、平野さんが D1 `mj-hit` の Console で `SELECT * FROM daily_counts ORDER BY day DESC LIMIT 20;` を実行した結果。チャット側が見た）: 2026-12-20 の行が20行出た。`section` は `top`・`title`・`wayhome`、`name` は `visit`・`top-open`・`top-onthisday`・`top-episodes`・`top-dojo-more`・`top-articles`、`width` は `375-389`・`390-429`・`430-480`・`768-1199`・`1200-`、`visit` は `first`・`d7`、`star` と `home` は `no`（`top-*` の行は `visit`・`star`・`home` が空）
* QIZ の系列が計測の名前（`quiz-<hit|miss>-prev-<yes|no>`・`top-quiz`）と /about/ の文、月次のコメントの要約の行を足している（CHAT-1219-QIZ-09・CHAT-1220-QIZ-10。QIZ のチャットからの伝言）。この指示では `scripts/fetch_hit_counts.py`・`workers/hit/`・`assets/hit.js`・/about/ を変えないので重ならない見込み
* チャット側の判断: CHAT-1218-ANL-06 の報告の「判断が必要なこと」3（docs/notes/cloudflare.md「Workers の Spend limits」の「ryoei.pro で上限に達したとき」の表に `mj-pros-redirect` が無い）は、`mj-hit` と合わせてこの指示で直す。行の中身は各 Worker の `wrangler.jsonc` から書く（事実の追記で、決定は変えない）
* チャット側の判断: この指示が完了すれば、CHAT-1218-ANL-06 の判断待ち（H5 と、その後の確かめ）は片付く

手順

1. 本番の確かめ（書き込みをしない・記録を増やさない範囲）
   * #550 が Open で、ほかのセッションの着手中コメントが無いことを確かめる
   * 受け口の3つの要求（docs/notes/hit-worker.md「プレビューと本番での確かめ」）: `Origin` なしの POST `/hit` が本文なしの 403（WAF の「Attention Required!」のページでない）、`Origin: https://ryoei.pro` で一覧に無い名前が 400、GET `/hit` が 405。結果（ステータスと本文の有無）を表でログに書く。セッションから本番に届かないときは、止まらずに「未確認の項目」に書く
   * `cloudflare` で `fetch-hit-counts.yml`（「自ドメインの計測の集計」）を dry_run のまま手動実行し、実行サマリの対象の月・行の数・コメントの本文をログに書く（ID の値は書かない）。対象は前月なので行の数は 0 の見込み。401・403・失敗のときは、原因を報告に書いて残りを進める（一時的な接続の失敗は、失敗したジョブだけを1回再実行する）
2. 文書の直し（追記先の今の内容を読んでから直す）
   * docs/notes/hit-worker.md: H5 が 2026-12-19 に済んだこと・作るときの画面と注意書き・Build watch paths の状態（Save は未確認）・本番で数え始めたこと（前提の 2026-12-20 の結果）・手順1の結果を書く。「マージの後」「まだ」などの古い記述を今の状態に直す。H6 の6（dry-run の手動実行）は手順1の結果で埋める
   * docs/notes/cloudflare.md: 「ryoei.pro で上限に達したとき」の表と直後の「Worker はこの3つだけ」の文を、`mj-pros-redirect` と `mj-hit` を足した今の数に直す。Build watch paths の表など、Worker を足したときに直す箇所がほかにあれば `mj-hit` で検索して合わせる
   * `mj-hit`・`workers/hit` を指す docs 全体（docs/logs・docs/decisions の過去の節を除く）を検索し、H5 の前の状態のままの記述があれば直す（直した箇所を報告に並べる）
3. 記録と片付け
   * #550 に結果をコメントする（本文・状態・ラベルは変えない。クローズしない）
   * CHAT-1218-ANL-06 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1220-ANL-07` を足す
   * 報告の「判断が必要なこと」に、`ENABLED` を `'true'` にする時期の案（行のある月ができた後。最初の対象の月と、その予約の起動の日）と、月次のコメントに各施策の公開日を並べる（2026-12-17 の決定）ための変更の案（どのファイルのどこを変えるか。QIZ-10 の変更と重なるか）を書く。この指示では実装しない

止まる条件

* 前提が実物と食い違う（#550 が Closed、`workers/hit/` が cloudflare に無い、`Workers Builds: mj-hit` の check-run が失敗している、など）
* ほかのセッションの着手中コメントが #550 にある
* 未マージの work/ ブランチが〈docs/notes/hit-worker.md・docs/notes/cloudflare.md〉の〈同じ行・節〉を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* 追記先の文書の今の内容が前提と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張して報告に書く）
* 受け口の3つの要求のどれかが見込みと違う（そのときは文書を直さずに止まり、返ってきたステータスと本文の先頭を報告に書く。コードは直さない）
* 範囲（docs/notes・docs/handover.md・docs/decisions・docs/logs）の外を変える必要が出た（コード・ワークフロー・生成物・CLAUDE.md・docs/instruction-template.md は変えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-ANL-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-20）

- 0: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば…この行が指示文の最後の行です。」）と一致
- Chat-Ref の6点: 同じ Chat-Ref のコミットなし／`ANL` は既存の系列の続き（重複でない）／実装を含まない指示（0章ゲートの対象外）／#550 は Open／洗い出させる対象と範囲の食い違いなし／「マージ:」はドキュメントのみの許可（条件つきの承認ではない）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている
- 作業ブランチ: `work/1220-anl` を `origin/cloudflare`（fda591de56）から作った

### 手順1: 本番の確かめ

- #550: Open。最後のコメントはこのセッションの CHAT-1218-ANL-06 の2件（2026-12-18）。ほかのセッションの着手中コメントなし
- 前提: `workers/hit/` は cloudflare にある。cloudflare のコミット 0b9b905316・43485ec394・6ee486479f の check-run `Workers Builds: mj-hit` は success
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）に docs/notes/hit-worker.md・docs/notes/cloudflare.md を変えるものはない
- 受け口の3つの要求（UA に `mj-internal` を含めた。記録を書かない要求だけ）:

  | 要求 | ステータス | 本文 | ヘッダ（主なもの） |
  |---|---|---|---|
  | `Origin` なしの POST `/hit` | 403 | なし（0 バイト。WAF の「Attention Required!」のページではない） | `cache-control: no-store`・`x-content-type-options: nosniff` |
  | `Origin: https://ryoei.pro` で一覧に無い名前（`anl07-not-a-name`）の POST | 400 | なし（0 バイト） | `cache-control: no-store`・`x-content-type-options: nosniff` |
  | GET `/hit` | 405 | なし（0 バイト） | `allow: POST`・`cache-control: no-store`・`x-content-type-options: nosniff` |

  3つとも見込みどおり
- `fetch-hit-counts.yml`（自ドメインの計測の集計）を `cloudflare` で dry_run のまま手動実行: run 50583643043（head fda591de56、workflow_dispatch）。ジョブ `fetch`・`comment` とも success
  - 実行サマリ: `ENABLED: false`・resolve-mode の apply: false。変数が無いときの notice は出ていない（API を呼んだ）。401・403 なし
  - 対象の月: 2026-11（day が 2026-11-01 以上 2026-12-01 未満）。行の数: 0（Worker は 2026-12-19 に作ったので前月の行は無い。見込みどおり）
  - コメントの本文: 数字はすべて 0 か「—」。QIZ の系列が足した行（`cal-prompt` 系・今日の一問・`top-quiz`）と `cal-prompt` の注記も出ている
  - ジョブ `comment` は dry-run（`UPSERT_DRY_RUN: true`、「[dry-run] #304 にコメントする:」）で、#304 には書いていない

### 手順2: 文書の直し（a4442e64f9）

- docs/notes/hit-worker.md:
  - 冒頭の状態の行（「マージの後に Worker を作る H5・H6 の6…が残る」→ H5・H6 の6まで済み、残りは `ENABLED` だけ）
  - 「月次の集計」の「マージの後に `cloudflare` で手動実行する」→ 2026-12-20 に通った
  - 「プレビューと本番での確かめ」に3つの要求の結果と数え始め（前提の 2026-12-20 の Console の結果。チャット側が見たもので、セッションからは検証できない）を足した
  - 「平野さんの手作業」の済んだ日（H5 2026-12-19・H6 の6 2026-12-20）、H4 の「今は静的なサイトの Worker が答えるだけ」を過去の形に
  - H5 の見出しに済んだ日を足し、実際の結果（作るときの画面・artifacts の注意書き・Settings の画面・Build watch paths の Save 未確認と check-runs からの見込み）を足した
  - H6 の見出しと6に結果（run 50583643043）を書き、末尾の「6 はマージの後に行う」を消した
- Build watch paths の Save は check-runs で確かめた: 0b9b905316（03:02 UTC の push、`workers/hit/` の変更なし）には `Workers Builds: mj-hit` が success で出たが、33c60b3725（04:25 UTC の push、同じく変更なし。`Workers Builds: mj` は出た）には出ていない。保存された見込みとして書き、画面での確認は未確認のまま
- docs/notes/cloudflare.md:
  - WAF の `/hit` の例外の行の「Worker（H5）の前なので、通った後の応答はまだ実測していない」→ 2026-12-20 に Worker の応答を確かめた
  - Workers Builds の節の Worker の一覧に `mj-hit` の項を足した（`mj-pros-redirect` の項と同じ形）
  - トークンの棚卸しの `mj build token` の行と注記に `mj-hit` を足した（トークンの本数は確かめていないと書いた）
  - 「ryoei.pro で上限に達したとき」の表に `mj-pros-redirect`・`mj-hit` の行（各 `wrangler.jsonc` のルート、cron なし）を足し、「Worker はこの3つだけ」を5つに直した
- docs 全体の検索（`mj-hit`・`workers/hit`・`#550`・`hit-worker`。docs/logs・docs/decisions を除く）: 上の2ファイルのほか（handover.md の文書の表と #550 の行、github-actions.md の `fetch-hit-counts.yml`・run-monthly の行、new-page-checklist.md、static-generation.md、ask-worker.md）に H5 の前の状態の記述は無かった
- 範囲の外（コード・ワークフロー・生成物）を変える必要は出なかった

### 手順3: 記録と片付け

- check-assets を work/1220-anl で手動実行: run 50584285266（a4442e64f9）success
- #550 にコメント（本文・状態・ラベルは変えていない）
- CHAT-1218-ANL-06 のログの状態に「/ 続き: CHAT-1220-ANL-07」を足した
- 決定の記録: この指示の決定は「なし」、作業中の平野さんの回答も無いので、docs/decisions には足していない
- 案の材料:
  - `workers/scheduler/schedule.json` の run-monthly は毎月1日 02:00（JST）。2027-01-01 の起動の対象の月は 2026-12
  - `fetch-hit-counts.yml` の `ENABLED` は `'false'`。手動実行の入力に `month` がある
  - `scripts/fetch_hit_counts.py` の `comment_text()` は QIZ-10（7fcd861c26、cloudflare に入っている）が今日の一問の行を足した関数。未マージの work/ ブランチに `scripts/fetch_hit_counts.py`・その検査を変えるものは無い
  - 「各施策の公開日を並べる（2026-12-17 の決定）」は docs/decisions の中で見つからなかった（近いのは docs/decisions/pros.md の 2026-12-17「施策の公開は計測が本番に入った後」）
- マージ: 再 fetch で cloudflare が 02a4dfe9df に進んでいた（CHAT-1220-SNU-21 の文書とログ。hit-worker.md・cloudflare.md は変えていない）ので merge で取り込み（4a4bf1e929、衝突なし）、check-assets run 50584600618 success の後、`git merge-base --is-ancestor` を確かめて `git push origin work/1220-anl:cloudflare`（`02a4dfe9df..4a4bf1e929`）

## 報告

- 状態: 完了
- ブランチ: work/1220-anl（指示どおり）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1220-ANL-07.md
- 比較URL: https://github.com/retroeater/mj/compare/02a4dfe9df...4a4bf1e929
- 確認用URL: なし（文書だけ）
- マージ: 済（`02a4dfe9df..4a4bf1e929`。push の前に `origin/cloudflare`〈SNU-21 の文書〉を merge で取り込み、check-assets run 50584600618〈4a4bf1e929〉success を確かめた）
- issue: #550（結果のコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  1. `ENABLED` を `'true'` にする時期の案:
     - 行のある最初の月は 2026-12（Worker は 2026-12-19 に作り、2026-12-20 の行がある）。その月を対象にする予約の起動は 2027-01-01 02:00（JST）の run-monthly（ジョブ `hits`）
     - 案A（勧める）: 12月の末（例 2026-12-27 ごろ）に `cloudflare` で `month=2026-12`・dry_run のまま手動実行し、行のある月が読めて数字が出ることを確かめてから、2026-12-31 までの指示で `'true'` にする。最初の CSV とコメントは 2027-01-01 の 2026-12 分（19日・20日からの一部の月）
     - 案B: 2027-01-01 の予約の起動は dry-run のまま見て、その後に `'true'` にする。最初のコメントは 2027-02-01 の 2027-01 分（まるひと月）。2026-12 分は、必要なら手動実行（`month=2026-12`、dry_run を外す）で書く
     - どちらでも、2026-12 は一部の月なので、2027-01 のコメントの前月との差は割合だけを見る（件数の差は大きく出る）
  2. 月次のコメントに各施策の公開日を並べる変更の案（実装していない）:
     - 変える所: `scripts/fetch_hit_counts.py` に施策の一覧の定数（公開日・施策・関係する名前の組。例 `★の直後の帯`・`cal-prompt`、`今日の一問`・`quiz-*`・`top-quiz`）を足し、`comment_text()` の末尾（注記の前）に「公開した施策（前月・今月に公開したもの）」の節を足す。検査は `scripts/tests/test_fetch_hit_counts.py` に1本（対象の月で絞る分岐）
     - 一覧の更新は、施策を公開する指示で1行足す（docs/new-page-checklist.md の「効果を何で見るか」の行にその旨を足す。ガイド文の変更なので、その指示に「知見 → 選んだ層 → 理由」の表が要る）
     - 別の形: 公開日を手書きの CSV（例 `docs/hit-counts/releases.csv`）に置き、スクリプトが読む。定数の方が変更が1ファイルで済む
     - QIZ-10 との重なり: QIZ-10 の変更（7fcd861c26）は同じ `comment_text()` を変えたが cloudflare に入っていて、未マージの work/ ブランチで `scripts/fetch_hit_counts.py` を変えるものは無い。今後、計測の名前を足す系列（QIZ・PRP など）が同じ関数の行を足すので、節は関数の末尾に置いて衝突を小さくする
     - 「2026-12-17 の決定」は docs/decisions の中で見つからなかった。決定の記録に足すか、チャット側で確かめてほしい
  3. Build watch paths の Save を押したか（画面では未確認）。check-runs では保存された見込み（2026-12-20 04:25 UTC 以降、`workers/hit/` を変えないコミットに `Workers Builds: mj-hit` が出ていない）。Settings の画面で Include が `workers/hit/**` だけで「Unsaved changes」が出ていないことを見てほしい
- 未確認の項目:
  1. Build watch paths の Save（上の判断の3）
  2. D1 Read のトークンで行のある月を読めるか（今日の dry-run は 2026-11 で行が 0。判断の1の案Aの手動実行で確かめる）
  3. 本番の送信が 2026-12-21 以降も続いて記録されているか（Console の結果は 2026-12-20 の1回だけで、チャット側が見たもの）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbddff26）: https://github.com/retroeater/mj-logs/tree/main/guide/bbddff26

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbddff26/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fda591de.md
