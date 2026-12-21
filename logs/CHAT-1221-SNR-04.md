# CHAT-1221-SNR-04

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr
- 着手時HEAD: c60c300d13

## 指示

【Claude作成】Claude Code 向け指示：X の数値の取得（update-sns-book の mode metrics）を月次の運行（run-monthly）につなぐ
Chat-Ref: CHAT-1221-SNR-04
マージ: 承認済み（チャットで）
貼る時機: CHAT-1221-SNR-03 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）の「月間の増加」を出すために、連盟プロの X の数値を毎月1回、月次の運行（`run-monthly.yml`）で自動で取るようにする。この指示では X API を呼ばない（書く実行は、次の予約の起動が最初になる）。
決定（2026-12-21、平野さん）

* X の数値の取得を月次の自動起動につなぐ（CHAT-1221-SNR-03 の初回の結果〈858人、取得済み 845・凍結 3・アカウントなし 6・非公開 4〉を見たうえで）
* この指示のマージ: 次の3つをすべて満たすことを条件に承認する。(1) テストがすべて通る (2) 作業ブランチでの `run-monthly.yml` の手動実行（書かない道筋）が成功し、X API を1回も呼ばない (3) ページの生成物に差分が出ない
* 凍結・アカウントなし・非公開の 13人は、平野さんが個別に確認する（この指示では扱わない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: つなぎ方は CHAT-1221-SNR-03 のログの「次の指示で月次へつなぐ案」に従う（`run-monthly.yml` に job を足して `update-sns-book.yml` を `workflow_call` で呼ぶ。`update-sns-book.yml` の job の条件を直す。`workflow_call` には `limit` を足さない）
* チャット側の判断: 起動の日は今の月次の運行のまま（`workers/scheduler/schedule.json` の run-monthly の行。SNR-03 のログでは毎月1日 02:00 JST）。最初の「月間の増加」は 2026-12-21 → 次の月次の実行日の間の増加になる。平野さんに伝えた
* チャット側の判断: 止まった理由を実行サマリに出す段（`if: always()`）は足さない（失敗は Worker の朝の確かめが知らせ、理由は job のログで読める。要るなら次の指示）
* チャット側の判断: 呼ばれ方ごとの振る舞いは次のとおりにする
   * `run-monthly.yml` の予約の起動（`scheduled` が真）: mode `metrics` を書き込みありで動かす。job `update`・`note`・`updates`・`regenerate` は動かない
   * `run-monthly.yml` の手動実行（`scheduled` なし）: mode `metrics` を dry-run で動かす（X API を呼ばない）
   * `run-daily.yml` からの呼び出し（mode `update`・`check`）と Worker からの毎日の予約の起動: 今までと同じ。job `metrics` は動かない
   * `update-sns-book.yml` の手動実行の mode `metrics`（`limit` を含む）: 今までと同じ
* 2026-12-21 にチャット側が cloudflare（c60c300d）の実物で確かめたこと:
   * `update-sns-book.yml` の job の条件: `update` は `inputs.scheduled || (inputs.mode != 'note' && inputs.mode != 'updates' && inputs.mode != 'metrics')`、`note` と `updates` は `inputs.scheduled || inputs.mode != 'metrics'`、`metrics` は `!inputs.scheduled && inputs.mode == 'metrics'`。このままだと、`scheduled` が真で mode `metrics` の呼び出しで `update`・`note`・`updates` が動き、`metrics` が動かない
   * `update-sns-book.yml` の `workflow_call` の入力は mode・dry_run・scheduled、secrets は `SHEETS_READER_SA_KEY`・`LIVE_SHEETS_SA_KEY`・`X_BEARER_TOKEN`。`concurrency` の group は `update-sns-book`（`cancel-in-progress: false`）
   * `run-monthly.yml` は gsc・inspect・redirects・hits・closed の job を持ち、書く job には `dry_run: ${{ !inputs.scheduled }}` と `scheduled` を渡している。`update-sns-book.yml` は呼んでいない
* 平野さんが 2026-12-21 09時台に Console の画面で見た値（申告値。ここからは検証できない）: 合計残高 $13.84（クレジット $13.84、無料クレジット $0.00）。初回の取得の前は $12.70（クレジット $10.00、無料 $2.70）だったので、取得の後に $10 が足された計算になる（自動チャージが働いた見込み。チャット側の推測）

手順

1. 記録と前提の確かめ
   * docs/logs/CHAT-1221-SNR-03.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SNR-04` を足す（成果物と別のコミット）
   * `docs/decisions/sns.md` に上の「決定」を足す。#792 に着手中のコメントを書く
   * 上の「実物で確かめたこと」を今の `origin/cloudflare` で確かめる（食い違えば止まる）。`.claude/rules/workflows.md` を読む。`update-sns-book.yml` を呼ぶ箇所（`run-daily.yml`・Worker の予約・手動実行）をすべて洗い出し、各呼び出しが渡す mode と `scheduled` をログに表で書く
2. 実装
   * `update-sns-book.yml` の job の条件を、前提の「呼ばれ方ごとの振る舞い」のとおりに直す。`workflow_call` の mode の説明に metrics を足す
   * `run-monthly.yml` に job を足し、`update-sns-book.yml` を mode `metrics` で呼ぶ（`dry_run: ${{ !inputs.scheduled }}`・`scheduled`・要る secrets）。ほかの job の成否に引きずられない並びにする（`closed` と同じ考え方）。冒頭のコメントの job の説明も直す
   * 月次の運行の所要時間・失敗の知らせ（Worker の朝の確かめ）に効く設定（タイムアウト、`needs`、運行表）があれば合わせる。docs/notes/sns-book.md・docs/notes/github-actions.md の該当の記述を直す
   * job の条件の組み合わせに検査が置ける形があれば足す。置けなければ、手順3の手動実行で各 job の動き（success・skipped）を表にして確かめる
3. 確かめとマージ
   * `python3 -m unittest discover -s scripts/tests` と、`workers/` を変えたなら `workers/<名前>/test/` がすべて通る
   * 作業ブランチで `run-monthly.yml` を手動実行（`scheduled` なし）し、足した job が dry-run で成功して X API を呼ばないこと、`update`・`note`・`updates`・`regenerate` が動かないことを確かめる
   * 作業ブランチで `update-sns-book.yml` を mode `check` と、mode `metrics`・`dry_run` 真で1回ずつ手動実行し、今までどおりの job だけが動くことを確かめる（セッションから起動できなければ、止まって平野さんに実行を頼む画面を報告に書く）
   * `scheduled` が真の道筋は実行しない（X API を呼び費用が発生するため）。条件の式を読んで、`scheduled` が真・mode `metrics` と、`scheduled` が真・mode `update` の2通りで各 job がどう評価されるかをログに書く
   * 全ページの再生成で生成物に差分が出ないことを確かめる（CHAT-1221-SNR-03 と同じやり方でよい）
   * 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限を超えるものは止まる
   * 条件をすべて満たしたらマージする。報告に、次の予約の起動の日時（JST）と、その実行で確かめること（状態ごとの件数、【5】X数値の「前回」の列に 2026-12-21 の値が入ること）を書く

止まる条件

* 手順1の前提が食い違う
* テストが1つでも通らない、作業ブランチの手動実行が失敗する、手動実行で X API を1回でも呼ぶ、毎日の道筋（mode `update`・`check`）の job の動きが今までと変わる、生成物に差分が出る（どれもマージせずに止まる）
* `scheduled` が真の実行・`dry_run` 偽の実行が確かめに要ると分かった（行わずに「判断が必要なこと」に書く）
* この指示の範囲（`update-sns-book.yml`・`run-monthly.yml`・それらの検査・運行表や所要時間の設定・docs）の外を変える必要が出た。`workers/scheduler/schedule.json` の起動の日時は変えない
* 未マージの work/ ブランチが `update-sns-book.yml`・`run-monthly.yml` の同じ行・job・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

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
