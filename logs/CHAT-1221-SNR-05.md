# CHAT-1221-SNR-05

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr
- 着手時HEAD: ae246f70ec

## 指示

【Claude作成】Claude Code 向け指示：X のアカウント名だけが変わった連盟プロを、数値 ID で引き直して追えるようにする（月次の取得に足す。X API は呼ばない）
Chat-Ref: CHAT-1221-SNR-05
マージ: 承認済み（チャットで）
貼る時機: CHAT-1221-SNR-04 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
連盟プロが X のアカウント名（ユーザー名）だけを変えたときに、月次の取得が「アカウントなし」で止まらず、新しい名前で数値を取り続け、SNS ブックの ID も新しい名前に直るようにする。初回の取得では 13人が取得できず、うち 8人は ID の修正が要った（平野さんが 2026-12-21 に手で直した）。この手作業を毎月出さないための仕組み。
決定（2026-12-21、平野さん）

* アカウント名だけが変わった場合に追えるようにする。数値 ID（アカウント名を変えても変わらない番号）で引き直し、今のアカウント名が分かったら、SNS ブックの ID を自動で新しい名前に書き換え、変更の一覧（旧 → 新）を知らせる
* プロの登録名と SNS のアカウントは公開情報なので、ログに書いてよい
* 非公開（鍵）のアカウントは、SNS ブックの ID を消さずに残す（フォローリクエストを普通に承認していることがあるため）
* 初回の取得で取得できなかった 13人は平野さんが個別に確認し、SNS ブックを直した（X の修正 8人、X の削除 1人、非公開のまま 4人。うち1人は YouTube も追加）
* この指示のマージ: 次の3つをすべて満たすことを条件に承認する。(1) テストがすべて通る (2) 作業ブランチでの手動実行（書かない道筋）が成功し、X API を呼ばず、SNS ブックを何も書き換えない (3) ページの生成物に差分が出ない

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 数値 ID の置き場は Code が既存の形に合わせて決める。チャット側の案は、月次の取得の応答に含まれる `id` を全員分持つこと（追加の費用なし）。【3】画像取得の「X数値ID」（`sns_book.X_NUMERIC_ID`）は X API で取ったことのある行にしか入っていないので、足りない分を月次で補う
* チャット側の判断: 【5】X数値の見出しを変える場合は、2026-12-21 に取った「最新」の値を失わないこと。今の `previous_rows()` は見出しが `HEADER` と違うと前回を空として扱う（`scripts/fetch_x_metrics.py` の `簡略化:` のコメント）。列を足すなら、古い見出しの行も読める形にして、次の実行で 2026-12-21 の値が「前回」に入ることを検査で確かめる
* チャット側の判断: 書き換えるのは次の条件をすべて満たすときだけにする
   * アカウント名での取得が「アカウントなし」だった
   * その人の数値 ID を前に取って持っている
   * 数値 ID での取得が成功し、返ったアカウント名が今の ID と違う
* チャット側の判断: 次のときは書き換えず、状態で知らせる
   * アカウント名での取得は成功したが、返った数値 ID が持っている数値 ID と違い、【2】の ID は前回から変わっていない（同じ名前を別のアカウントが取った疑い。その月の数値は書かない）
   * 数値 ID での取得が凍結・アカウントなしだった（今までどおりの状態）
   * 【2】の ID を平野さんが変えた後で数値 ID が変わった場合は、新しい数値 ID をそのまま受け入れる（平野さんの入力が正）
* チャット側の判断: 知らせ方は、月次の実行サマリに「旧 → 新」の一覧を出すことに加え、1件以上あった月は issue に書く（`run-monthly.yml` の `closed` が使っている `.github/actions/upsert-issue` と同じ形。書き先の issue は、常設の issue を1つ作るか #792 にするかを Code が既存の通知先の形に合わせて決め、報告に書く）
* チャット側の判断: 数値 ID での引き直しも費用の上限（`MAX_COST`）の確かめに含める。引き直しは「アカウントなし」の人数分だけで、1回100人までまとめて呼ぶ
* 2026-12-21 にチャット側が cloudflare（619e9013）の実物で確かめたこと:
   * `scripts/lib/sns_book.py` の冒頭の説明では、【2】ID の SNS の列は平野さんが入力する列で、機械が書くのは「状態」と、採用した候補・「-」を空欄に書く場合だけ（`fill_adopted`・`fill_none`）。入力済みの ID を機械が書き換える道筋は今は無い
   * `scripts/fetch_x_metrics.py` の `parse_batch()` は応答の `username`・`protected`・`public_metrics`・`created_at` を読み、`id` は読んでいない。`errors` は `error_state()` で凍結・アカウントなしに分ける
   * `fetch_all()` は1回でも止まれば `StopCalls` を投げ、取れた分を返さない
   * CHAT-1221-SNR-04 で、月次の運行（`run-monthly.yml`）から mode `metrics` を呼ぶ形になった（ログの報告: 初回の予約の実行は 2027-01-01 02:00 JST）
* 数値 ID で引くエンドポイントは `GET /2/users`（`ids` で複数指定）の見込み（チャット側の記憶。公式の文書で確かめる。要確認）

手順

1. 記録と前提の確かめ
   * `docs/decisions/sns.md` に上の「決定」を足す。「ログに書いてよい」の決定は、ログの個人情報の扱いに関わるので、docs/decisions の該当の分野（operations など）にも参照を置く。#792 に着手中のコメントと、決定の要点を書く（末尾に `Chat-Ref:` の行）
   * 上の「実物で確かめたこと」を今の `origin/cloudflare` で確かめる（食い違えば止まる）。数値 ID で引くエンドポイント・1回の上限・課金・レート制限・`errors` の形を、公式の文書で確かめて出典とともにログに書く
   * 【2】の ID を機械が書き換える道筋を足すことで影響を受ける処理（毎日の `update-sns-book.yml` の update・写真の取得、`fill_adopted`・`fill_none`、R_候補）を洗い出し、書き換えた翌日の毎日の更新で何が起きるか（写真の取り直しなど）をログに書く
2. 実装
   * 月次の取得で数値 ID を全員分持つ。前提の条件のとおりに引き直し、書き換え、状態を出す
   * dry-run では X API を呼ばず、SNS ブックを書き換えない。引き直しの対象になりうる人数（数値 ID を持つ人・持たない人の数）を出力する
   * 実行サマリに「旧 → 新」の一覧（登録名とアカウント名）を出し、1件以上あれば issue に書く
   * 検査を足す（書き換える条件・書き換えない条件のそれぞれ、費用の計算、【5】X数値の見出しを変えた場合の前回の値の引き継ぎ、dry-run で書かないこと）。足した検査は、確かめる対象を外すと落ちることを確かめる
   * docs/notes/sns-book.md に仕組みと状態の文言を足す。`scripts/lib/sns_book.py` の冒頭の説明（【2】に機械が書く場合）も直す
3. 確かめとマージ
   * `python3 -m unittest discover -s scripts/tests` がすべて通る
   * 作業ブランチで `run-monthly.yml` の手動実行（`scheduled` なし）と、`update-sns-book.yml` の mode `metrics`・`dry_run` 真、mode `check` を1回ずつ実行し、成功すること、X API を呼ばないこと、SNS ブックが書き換わらないことを確かめる（セッションから起動できなければ、止まって平野さんに実行を頼む画面を報告に書く）
   * 全ページの再生成で生成物に差分が出ないことを確かめる（CHAT-1221-SNR-04 と同じやり方でよい）
   * 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限を超えるものは止まる
   * 条件をすべて満たしたらマージする。報告に、2027-01-01 の最初の実行で確かめること（数値 ID が入った人数、引き直した人数、書き換えた人の一覧、【5】X数値の「前回」に 2026-12-21 の値が入ること）を書く

止まる条件

* 手順1の前提が食い違う
* テストが1つでも通らない、作業ブランチの手動実行が失敗する、手動実行で X API を呼ぶ、手動実行で SNS ブックが書き換わる、生成物に差分が出る（どれもマージせずに止まる）
* 【5】X数値の 2026-12-21 の値を次の実行で「前回」として引き継げない形になる（マージせずに止まる）
* 数値 ID で引くエンドポイントが文書で確かめられない、または今のアプリの権限・料金の区分で使えないと分かった
* `dry_run` 偽・`scheduled` が真の実行が確かめに要ると分かった（行わずに「判断が必要なこと」に書く）
* 【2】の ID の書き換えが、毎日の更新で想定外の動き（別の人の行の書き換え、「-」や空欄の上書き、連盟プロ以外の行の書き換え）につながると分かった
* この指示の範囲（`scripts/fetch_x_metrics.py`・`scripts/lib/sns_book.py`・`update-sns-book.yml`・`run-monthly.yml`・それらの検査・docs）の外を変える必要が出た
* 未マージの work/ ブランチが上のファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97b7eca0）: https://github.com/retroeater/mj-logs/tree/main/guide/97b7eca0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/619e9013.md
