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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0fc3f95f）: https://github.com/retroeater/mj-logs/tree/main/guide/0fc3f95f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0fc3f95f.md
