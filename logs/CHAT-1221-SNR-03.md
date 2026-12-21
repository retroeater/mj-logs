# CHAT-1221-SNR-03

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr
- 着手時HEAD: 0fc3f95ff1

## 指示

【Claude作成】Claude Code 向け指示：X の数値の取得に「人数を絞る入口」を足して1人だけ実際に呼んで確かめ、マージ後に本番で初回の全件の取得（約 $8.58）を1回行う
Chat-Ref: CHAT-1221-SNR-03
マージ: 承認済み（チャットで）
貼る時機: CHAT-1219-SNR-02 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）の X のランキングの起点になる数値を、今日の時点で1回取る。先に1人だけ実際に呼んで応答の形を確かめ、全件分の費用を無駄にしないようにする。月次の自動起動へのつなぎ込みは、この指示では行わない。
決定（2026-12-21、平野さん）

* 2026-12-19 の決定「X のアプリの用途の説明に足し、承認を受けてから取得を始める」（docs/decisions/sns.md の CHAT-1219-SNR-02 の節）を、「アプリの説明を用途に合わせて更新してから取得を始める」に置き換える。理由は、従量課金（Pay Per Use）には用途を出して承認を受ける手続きが用意されていないと分かったため
* アプリの説明は平野さんが Developer Console で更新した（2026-12-21 01時台。更新後の画面をチャットで確かめた）
* この指示のマージ: 次の3つをすべて満たすことを条件に承認する。(1) テストがすべて通る (2) 作業ブランチで1人だけの取得が成功する (3) ページの生成物に差分が出ない
* 初回の全件の取得の費用（約 $8.58、上限 $12）を承認する
* 月次の自動起動へのつなぎ込みは、初回の結果を見てから次の指示で行う

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 人数を絞る入口の名前は `limit`（ワークフローの入力と `--limit`。実物に合わせて変えてよい）。`limit` を付けた実行は、対象の先頭から指定の人数だけ X API を呼び、応答の形を出力するだけで、【5】X数値には書かない（記録のシートを1人分だけの状態にしないため）
* チャット側の判断: 1人だけの取得は作業ブランチで1回（費用 $0.01）。全件の取得はマージ後に cloudflare で1回だけ行い、途中で失敗しても再実行しない（二重の費用を避けるため。再実行は平野さんに伺う）
* チャット側の判断: 月次へのつなぎ込みを後にする理由は、初回で想定外の応答があったときに毎月の自動実行へ持ち込まないため
* 2026-12-21 にチャット側が cloudflare（0b68f718）の実物で確かめたこと:
   * 数値を取るのは `scripts/fetch_x_metrics.py`。既定は dry-run で、`--apply` を付けると X API を呼び【5】X数値（`sns_book.TAB_X_METRICS`）に書く。定数は `BATCH_SIZE = 100`・`COST_PER_USER = 0.010`・`MAX_COST = 12.0`・`USER_FIELDS = "created_at,protected,public_metrics"`
   * `update-sns-book.yml` の job `metrics` は `!inputs.scheduled && inputs.mode == 'metrics'` のときだけ動き、`inputs.dry_run` が偽のときだけ `X_BEARER_TOKEN` を渡して `--apply` を付ける。`timeout-minutes: 20`
   * `run-monthly.yml` は `update-sns-book.yml` を呼んでいない
* CHAT-1219-SNR-02 のログに書いてあること: dry-run の出力は対象 858人・リクエスト 9回・見積もり $8.58。【5】X数値はまだ作られていない（最初の `--apply` で作る形）。1人だけ呼ぶ入口は無い
* 平野さんが 2026-12-21 に Console の画面で見た値（申告値。ここからは検証できない）: 残高 $12.70（クレジット $10.00、無料クレジット $2.70）。アプリの状態は active、API アクセスは Pay Per Use
* チャット側が 2026-12-21 に読んだこと（ページの設計のための控え。要確認）:
   * 今の Developer Policy（docs.x.com/developer-terms/policy）には、用途の変更を出すフォームも連絡先も書かれていない。以前の「API Policy Support form」はヘルプセンターのトップへ転送される（チャット側が Chrome で確かめた）
   * 同じ Policy の要約では、フォロワーを表示するときは X との関係であることをはっきり示す、アクティブ数やポスト数の総計のような集計値で X の利用状況を測らない、保存した内容は X 上の変更に合わせて更新し見られなくなったものは速やかに消す、とある（取得の道具が返した要約。原文は未確認）

手順

1. 記録（成果物と別のコミット）
   * docs/logs/CHAT-1219-SNR-02.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SNR-03` を足す
   * `docs/decisions/sns.md` に上の「決定」を足す（置き換える 2026-12-19 の決定の節に、置き換えたことが分かる参照を入れる。書き方は docs/decisions/README.md）
   * #792 に、決定の置き換えと、前提の「ページの設計のための控え」をコメントする（末尾に `Chat-Ref:` の行）。着手中のコメントも書く
2. 実装と1人だけの取得（作業ブランチ）
   * 上の「実物で確かめたこと」を今の `origin/cloudflare` で確かめる（食い違えば止まる）。`.claude/rules/workflows.md` を読む
   * `limit` の入口を足す。`limit` を付けた実行は【5】X数値に書かず、応答の形（`public_metrics` の項目名、`created_at`・`protected` の有無、`errors` の有無と種類）と、呼んだ人数・費用を出力する。出力に名前と ID は出さない。予約の起動・`run-daily.yml` からの呼び出しでは今までどおり `metrics` の処理が動かないことを保つ
   * 検査を足す（`limit` のときに書かないこと、人数の切り方、費用の計算）。足した検査は、確かめる対象を外すと落ちることを確かめる
   * `python3 -m unittest discover -s scripts/tests` がすべて通ることを確かめる
   * 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 偽・`limit` 1 で1回だけ手動実行する（X API を1人分呼ぶ。費用 $0.01）。成功すること、投稿数の項目名が `post_count` か `tweet_count` のどちらかで `scripts/fetch_x_metrics.py` の読み方に合うこと、【5】X数値が作られていないことを確かめる。あわせて mode `metrics`・`dry_run` 真（`limit` なし）も1回実行し、X API を呼ばないことを確かめる（セッションから起動できなければ、止まって平野さんに実行を頼む画面を報告に書く）
   * 全ページの再生成で生成物に差分が出ないことを確かめる（CHAT-1219-SNR-02 と同じやり方でよい。差分は書き戻さない）
   * 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限を超えるものは止まる
   * docs/notes/sns-book.md の仕組みの節に `limit` を足す
3. マージと初回の全件の取得
   * 決定の3条件をすべて満たしたらマージする。マージ後の自動処理で変わる範囲（`regenerate-page.yml` など）を報告に書く
   * マージが本番に入ったことを確かめてから、cloudflare で `update-sns-book.yml` を mode `metrics`・`dry_run` 偽・`limit` なしで1回だけ手動実行する（約 $8.58）
   * 結果を確かめて報告に書く: 対象の人数、呼んだ回数、費用、状態ごとの件数（取得済み・凍結・アカウントなし・非公開・ID の形が不正・応答に無い）、【5】X数値の行数と見出し（生成と同じ経路で読み返す）。名前は書かない
   * 報告に、次の指示で月次へつなぐための案（`run-monthly.yml` のどこに足すか、起動の日、失敗時の知らせ）を書く（コードは変えない）

止まる条件

* 手順2の前提が食い違う
* テストが1つでも通らない、1人だけの取得が失敗する、応答の形が `scripts/fetch_x_metrics.py` の読み方に合わない、生成物に差分が出る（どれもマージせず、全件の取得もしない）
* 1人だけの取得で認証の失敗・クレジット切れ・レート制限・アプリの停止を示す応答が返った（再実行せずに止まる）
* 全件の取得の dry-run の対象の人数が 800〜900 の外（数え方の食い違いの疑い。全件の取得をせずに止まる）
* 全件の取得が途中で失敗した、または打ち切られた（再実行せず、起きたことと【5】X数値の状態を報告して止まる）
* 全件の取得の後、「取得済み」が対象の9割に満たない（書かれた値は消さずに、状態ごとの件数を「判断が必要なこと」に書く）
* この指示の範囲（`update-sns-book.yml`・`scripts/fetch_x_metrics.py` とその検査・docs）の外を変える必要が出た。`run-monthly.yml` は変えない
* 未マージの work/ ブランチが `update-sns-book.yml`・`scripts/fetch_x_metrics.py` の同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。SNR は SNR-02 の続き。0章ゲート: 「決定（2026-12-21、平野さん）」の節あり。#792 は open（状況: 待ち）。洗い出させる対象・差分の範囲・条件つきの承認: 食い違いなし。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 手順0: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも work/1221-snr が無いため `git checkout -b work/1221-snr origin/cloudflare`（0fc3f95ff1）。ログを単独で push（b2c1638027）
- セッションの時計は 2026-12-20 23:40 UTC（2026-12-21 08:40 JST）で、指示文の日付（JST）と合う

### 手順1: 記録（c25b610198）

- SNR-02 のログの `## 報告` の状態に「/ 続き: CHAT-1221-SNR-03」を足した（ファイルの最後の「- 状態:」の行）
- docs/decisions/sns.md: 2026-12-19 の X の決定の行末に「→ 置き換え: 2026-12-21（CHAT-1221-SNR-03）」、新しい節「2026-12-21（CHAT-1221-SNR-03、X の数値の初回の取得）」に決定5件・作業中の回答・チャット側の前提
- #792 に着手中・決定の置き換え・ページの設計のための控えのコメント（7896901557）

### 手順2: 前提の確かめ（origin/cloudflare 0fc3f95ff1）

- 0b68f718 は origin/cloudflare の祖先で、その後 `scripts/fetch_x_metrics.py`・`update-sns-book.yml`・`run-monthly.yml` に変更なし。定数 `BATCH_SIZE = 100`・`COST_PER_USER = 0.010`・`MAX_COST = 12.0`・`USER_FIELDS = "created_at,protected,public_metrics"`、job `metrics` の if・トークンの渡し方・`timeout-minutes: 20`、`run-monthly.yml` に update-sns-book の呼び出しなし: 前提と一致
- `.claude/rules/workflows.md` を読んだ。既存のワークフローへの入力の追加で、`--ref` の手動実行ができる
- 未マージの work/ ブランチで `update-sns-book.yml`・`scripts/fetch_x_metrics.py`・その検査・docs/notes/sns-book.md を変えているもの: なし（`git branch -r --no-merged origin/cloudflare` の各 work/ を `git diff --name-only origin/cloudflare...<branch>` で見た）

### 実装（1f54bf6d85、96fb2cdb60）

- `scripts/fetch_x_metrics.py`: `--limit`（`limit_arg` で 1〜`BATCH_SIZE`、1回のリクエストに収める）。`limit_targets` が呼べる ID の人（形が不正な人を除く）の先頭 N 人を取り、`plan` で回数・費用を出す。費用の上限の確かめ（`check_cost`）はシートを読む前・呼ぶ前に働く（limit でも同じ）。`--apply --limit` は `fetch_batch` を1回だけ呼び、`describe_shape` が返ったユーザーの数・errors の数と種類（`type` の末尾か `title`）・`public_metrics` の項目名・投稿数の項目（`post_count`・`tweet_count`）と読めた人数・`created_at`・`protected` の有無・状態ごとの件数・費用（返ったユーザー × 単価）を出して、`build_rows`・`write_tab` の前に終わる（【5】には書かない）。名前・ID は出さない
- `update-sns-book.yml`: 手動の入力 `limit`（文字列、既定は空）。job `metrics` の env `LIMIT` で受け、空でなければ `--limit "$LIMIT"`（`run:` に式を直接展開しない）。`workflow_call` には入力を足していない（run-daily からは空で、job `metrics` も動かない）。job の if は変えていない
- 検査: `LimitTest`（8件。先頭の切り方と形が不正な ID を数えない・1回と $0.01・範囲外の値を受けない・応答の形の行と名前/ID を出さない・投稿数が読めない応答・limit の書く実行で `fetch_batch` を1回だけ呼び `fetch_all`・`write_tab`・`clear_and_write`・`add_sheet` を呼ばない・limit の dry-run は呼ばない・limit でも上限が先に働く・止まる応答で書かない）
- 外すと落ちるかの確かめ（scratchpad で1か所ずつ差し替え、元に戻したことを `cmp` で確かめた）: limit の道筋を外して全件の取得と書き込みへ流す・形が不正な ID を除かない・先頭 N 人で切らない・費用を絞る前の人数で出す・limit の範囲の確かめ・形の行の費用・投稿数を読めた人の数・limit のときだけ上限を飛ばす、の8つすべて落ちた
- `python3 -m unittest discover -s scripts/tests`: 3634件 OK（skipped=1）。96fb2cdb60 の後も OK
- docs/notes/sns-book.md の「X の数値」に `limit` の行、docs/notes/github-actions.md の `update-sns-book.yml` の行に入力 limit を足した

### 作業ブランチの手動実行（update-sns-book.yml、mode metrics）

| run | コミット | 入力 | 結果 |
|---|---|---|---|
| 50696708623 | 1f54bf6d85 | dry_run 真・limit なし | success。job は `metrics` だけ、トークンは空。対象 858人・呼ぶ ID 858件・不正 0件・9回・$8.58・【5】は無い・「X API の呼び出し 0回」 |
| 50696714422 | 1f54bf6d85 | dry_run 真・limit 1（指示文に無い追加の1本。呼ばない） | success。トークンは空。呼ぶ ID 1件・1回・$0.01・「X API の呼び出し 0回」 |
| 50697153065 | 96fb2cdb60 | **dry_run 偽・limit 1（X API を1人分呼んだ。この指示で1回だけ）** | success。トークンあり。返ったユーザー 1人・errors 0件。public_metrics の項目: followers_count・following_count・like_count・listed_count・media_count・tweet_count。投稿数の項目: post_count 0人 / tweet_count 1人 / 読めた人 1/1人。created_at 1/1人・protected 1/1人。状態ごと: 取得済み 1。費用: 1人 × $0.010 = $0.01。「limit: 【5】X数値には書かなかった」 |

- 応答の形は `scripts/fetch_x_metrics.py` の読み方に合う: 投稿数は `tweet_count`（`post_count` が無いときに読む側）で読めた。`created_at`・`protected` もある。errors の形はこの1人では出ていない
- 1人だけの取得で認証の失敗・クレジット切れ・レート制限・アプリの停止は返らなかった
- 【5】が作られていないことの読み直し: 1人だけの取得の後に dry_run 真・limit なしを実行（run 50697294462、96fb2cdb60）。success、「【5】X数値: 無い(書く実行で作る) / 前回の値のある人: 0人」、対象 858人・9回・$8.58・「X API の呼び出し 0回」、トークンは空
- 全ページの再生成: `regenerate-page.yml` を target_page all・dry_run 真・compare_ref origin/cloudflare で実行（run 50696718525、1f54bf6d85）。success、「## dry_run: 再生成で変わったファイル（0 件）」「compare_ref（origin/cloudflare）のコードでの生成の終了コード 0」「両方の生成で変わったファイル 0 件のうち、中身の違うもの 0 件」。その後の 96fb2cdb60 はテストのファイルだけ
- check-assets.yml: 1f54bf6d85（run 50696716538）・96fb2cdb60（run 50697128439）とも success

### 自己レビュー 1回目（新しい文脈のサブエージェント、`git diff origin/cloudflare...HEAD`、1f54bf6d85）

要修正なし（limit で書かない・切り方・費用・名前と ID を出さない・止まる応答・入力の env 渡し・workflow_call で空・limit なしの流れが変わらないことを確かめ、差し替えで検査が落ちることも確かめた）。

| 指摘 | 扱い |
|---|---|
| 確認: 先頭の1人が凍結・アカウントなしだと返ったユーザーが0人になり、投稿数の項目を判断できない | 実行の結果は返ったユーザー 1人で、判断できた（取り直しは要らなかった） |
| 確認: 呼べる ID が0人だと空の usernames で呼ぶ | 意図どおり（実データは 858人。起きれば 400 で止まり、書かない） |
| 提案: errors の種類の取り出しを `error_labels` で数える | 見送り（`error_labels` は errors が無いとき応答全体の title を足すので、数え方が変わる） |
| 提案: limit のとき全体の不正な ID の数も出す | 見送り（limit なしの dry-run で全体の数が出る） |
| 提案: limit のときも上限が先に働くことの検査 | 直した（96fb2cdb60。外側の patch が内側に隠れない形にし、limit のときだけ上限を飛ばすと落ちることを確かめた） |
| 提案: 見本に実在の人の名前 | 直した（LimitTest の見本を甲乙丙に、96fb2cdb60） |
| 提案: `if args.limit` の2回の分け方 | 見送り（挙動は正しい。書き方の好み） |

### 自己レビュー 2回目（1回目の後の差分 `git diff 1f54bf6d85 96fb2cdb60`、テストのファイルだけ）

要修正なし（limit のときだけ上限を飛ばす・上限の確かめを read_tab の後や fetch_batch の直前へ移す、のどれでも足したテストが赤になる。名前を替えても名前を出す変更で落ちる）。

| 指摘 | 扱い |
|---|---|
| 提案: 足したテストで `read_tab` に戻り値を付けると、失敗がエラーでなく失敗として出る | 見送り（赤になることは変わらない。2回目の後の直しはレビューを受けないため） |
| 提案: 範囲外で前からある `MainTest` の見本にも実在の人の名前と ID がある（c9ab7198a0 から） | 見送り（この指示の差分の外。#792 に残す） |

### マージの条件

決定の3条件: (1) テスト全件 OK（3634件） (2) 作業ブランチで1人だけの取得が成功（run 50697153065） (3) 生成物の差 0件（run 50696718525）。止まる条件（前提の食い違い・認証/クレジット/レート制限/アプリの停止・範囲外の変更・未マージの同じ箇所・衝突）には当たらない

### マージ

- push の前に `git fetch origin cloudflare` で cloudflare が進んでいた（別の指示の PRP-195・196・ACF-62 と再生成のコミット）。触るファイルの重なりは無く（`git diff --name-only HEAD...origin/cloudflare` に `fetch_x_metrics`・`update-sns-book`・`sns-book.md`・`github-actions.md`・`decisions/sns`・SNR のログは無い）、`git merge --no-edit origin/cloudflare` は衝突なし。取り込んだ後に `python3 -m unittest discover -s scripts/tests` が OK（skipped=1）
- `git merge-base --is-ancestor origin/cloudflare HEAD` が真。`git push origin work/1221-snr:cloudflare`: e1e72e0f5a..dfd494fdd4（mj-git-guard の検査〈96fb2cdb60 の check-assets の success〉を通った）
- 本番に入ったこと: dfd494fdd4 の check-runs「Workers Builds: mj」が completed success（ページは変えていないので、本番の見え方は変わらない見込み。見え方は確かめていない）。その後の cloudflare（dd8ab41118 など別の指示のマージ）も dfd494fdd4 を含む
- マージの後に自動で動いた範囲: Workers Builds のビルドだけ。`regenerate-page.yml` の push の起動の対象のパス（`scripts/generate_*.py` など）に当たらず、dfd494fdd4 の workflow の run は無い（`actions/runs?head_sha=` で見た）。`regenerate-sitemap.yml` は `**.html` で当たらない。毎朝の run-daily の `sns` は今までどおり（job `metrics` は手動の mode metrics だけ）
- 同じ時間に cloudflare で別の手動の「SNS ブックの更新」（run 50697715903、e1e72e0f5a、job `update`・`note`・`updates`・`regenerate`。`metrics` は skipped）が動いていた。concurrency の組 `update-sns-book`（`cancel-in-progress: false`、待ちは1本）なので、終わるのを待ってから1本ずつ起動した

### 初回の全件の取得（cloudflare）

| run | コミット | 入力 | 結果 |
|---|---|---|---|
| 50697994306 | dd8ab41118 | dry_run 真（全件の前の人数の確かめ） | success。トークンは空。対象 858人（800〜900 の内）・呼ぶ ID 858件・不正 0件・9回・$8.58・【5】は無い・「X API の呼び出し 0回」 |
| 50698347695 | 7d0ebe919d | **dry_run 偽・limit なし（全件。この指示で1回だけ）** | success（00:03:54〜00:05:15 UTC）。トークンあり。job は `metrics` だけ。「【5】X数値に 858行を書いた(アカウントなし 6・凍結 3・取得済み 845・非公開 4)」。再試行・止めた行は無い |
| 50698562904 | 7d0ebe919d | dry_run 真（読み返し） | success。トークンは空。「【5】X数値: あり / 前回の値のある人: 858人」「X API の呼び出し 0回」 |

- 対象の人数: 858人。呼んだ回数: 9回（100人ずつ。再試行の出力なし）
- 費用: 見積もり $8.58（呼んだ858人 × $0.010）。課金は返ったユーザー1人ごとなので、返った人数（`data` に入る取得済み 845 + 非公開 4 = 849人）では $8.49 の見込み（凍結・アカウントなしの9人は `errors` に入り、返らない）。実際の引き落としは Developer Console でしか見られず、ここからは確かめていない
- 状態ごとの件数: 取得済み 845・凍結 3・アカウントなし 6・非公開 4・ID の形が不正 0・応答に無い 0（取得済みは対象の 98.5%。9割を超える）
- 【5】X数値の行数と見出し: データ 858行。見出しは13列（名前・X・状態・取得日・フォロワー数・フォロー数・投稿数・開設日・前回の取得日・前回のフォロワー数・前回のフォロー数・前回の投稿数・前回の開設日）。読み返しは書いたスクリプトの読み取り（`read_tab` → `sheets_write.get_values`、UNFORMATTED_VALUE。見出しが `HEADER` と一致したときだけ行を数える `previous_rows`）で 858人を数えた。ページの生成はまだ【5】を読まないので、生成の読み取りの道（sheets-reader）では読み返していない（読むコードが無く、範囲外を変えることになるため）
- 初回なので前回の組は全員空。次の取得（別の日）で今回の値が前回へ回る

### 次の指示で月次へつなぐ案（コードは変えていない）

- 足す場所: `run-monthly.yml` に job（例 `xmetrics`）を足し、`update-sns-book.yml` を `workflow_call` で mode `metrics`・`dry_run: ${{ !inputs.scheduled }}`・`scheduled` を渡して呼ぶ。`secrets` に `LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`・`X_BEARER_TOKEN`。前の本と関係なく動かす（`closed` と同じ並び）
- そのために `update-sns-book.yml` 側も直す: job `metrics` の if は今 `!inputs.scheduled` なので予約の起動で動かない。run-daily は mode `update` / `check` しか渡さないので、`inputs.mode == 'metrics'` だけの条件にし、`workflow_call` の mode の説明に metrics を足す。job `update`・`note`・`updates` の if の `inputs.scheduled ||` は、mode が metrics のときに外す（今のままだと run-monthly からの予約の起動で update も動く）。`workflow_call` には `limit` を足さない
- 起動の日: 毎月1日 02:00 JST（`workers/scheduler/schedule.json` の run-monthly の行のまま。UTC では前日 17:00 なので、X の重複の除外の「同じ UTC の日」は前月の最終日にあたる）。run-daily の `sns`（04:00 JST〜）と concurrency の組が同じなので、重なれば1本ずつ動く
- 失敗時の知らせ: run-monthly の失敗は Worker の朝の確かめ（#506）が run-monthly の1行で知らせる。止まった理由（認証・クレジット切れ・レート制限・上限超え）は job のログに出るので、実行サマリにも出すなら `if: always()` の段を足す（SNR-02 の見送りの提案）。費用は毎月約 $8.5 で、残高の減りは Console で見る
- 最初の月は書く実行の前に、作業ブランチで run-monthly の手動実行（書かない道筋）を確かめる

### 最終ログの追いの push

- 報告のコミットの後に cloudflare が進んでいたので取り込もうとしたとき、取り込みと cloudflare への push を1つのコマンドにつないだため、mj-git-guard が取り込む前のコミット（c5360d19bc）を見て「検査の success が無い」と止めた（何も実行されていない）。取り込み（`git merge --no-edit origin/cloudflare`、衝突なし。cloudflare との差は docs/logs/CHAT-1221-SNR-03.md だけ）と push を別のコマンドに分けて通した（7d0ebe919d..6f1ca68b6b）

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SNR-04
- ブランチ: work/1221-snr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr
- 確認用URL: なし（ページは変えていない。生成物の差 0件）
- マージ: 済（dfd494fdd4。e1e72e0f5a..dfd494fdd4）
- issue: #792
- 判断が必要なこと:
  - 初回の結果（858人、取得済み 845・凍結 3・アカウントなし 6・非公開 4）を見て、月次へのつなぎ込みの指示に進むか（案は `## 経過`「次の指示で月次へつなぐ案」。`update-sns-book.yml` の job の if も直す必要がある）
- 未確認の項目: 実際の引き落とし額（返った849人なら $8.49 の見込み）と残高は Developer Console でしか見られない（平野さんが Console の使用量で見る）。本番の見え方（ページは変えていない）
- エラー: なし


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dfd494fd）: https://github.com/retroeater/mj-logs/tree/main/guide/dfd494fd

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dfd494fd/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c60c300d.md
