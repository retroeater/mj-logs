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

## 経過

### 着手前の確認

- 0. このログの「## 指示」欄の末尾は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 同じ Chat-Ref（CHAT-1221-SNR-05）のコミット: 無し。`SNR` は CHAT-1219-SNR-01 からの続き（最初の指示ではないので重複の確認は対象外）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 指示文の issue #792: open。#792 に他セッションの着手中のコメントは無い（直近は CHAT-1221-SNR-04 の完了のコメント）
- 0章ゲート:
  - #792 の本文・コメントと指示の範囲の食い違い: なし（SNR-04 の完了のコメントで次の指示に回した4件は、この指示の範囲の `run-monthly.yml`・`test_run_monthly.py` の直し。手を入れるかは実装の節に書く）
  - CLAUDE.md 21,827 バイト・docs/handover.md 22,336 バイト（この指示では触らない）
  - 未マージの work/ ブランチで、触る予定のファイル（`scripts/fetch_x_metrics.py`・`scripts/lib/sns_book.py`・`update-sns-book.yml`・`run-monthly.yml`・`scripts/tests/test_fetch_x_metrics.py`・`test_sns_book.py`・`test_run_monthly.py`・`docs/notes/sns-book.md`・`docs/decisions/sns.md`）を変えているもの: なし
  - マージの条件のうち、今のデータで満たせないと着手前に分かるもの: なし（書き換えの道筋は X API を呼ぶ実行でしか通らないので、手動実行では「書かない」ことと人数の出力を確かめ、書き換えは検査で確かめる）
- 作業ブランチ: origin/work/1221-snr は cloudflare にマージ済み、ローカルの work/1221-snr は origin/cloudflare の祖先 → `git merge --ff-only origin/cloudflare`（5322ebf7d5..ae246f70ec）
- 続きの指示の本数: SNR-02 → SNR-03 → SNR-04 は判断待ちの続き。SNR-04 は完了で、この指示はその「判断待ち」の続きではなく、初回の結果（13人）を受けた新しい作業なので数えない
- 指示文の「決定」の欄の「初回の取得で取得できなかった 13人は平野さんが個別に確認し、SNS ブックを直した…」は、平野さんの判断と読めない（行ったことの事実）ので、docs/decisions/sns.md では決定と分けて書いた（`## 報告` の「未確認の項目」にも書く）

### 手順1: 記録

- docs/decisions/sns.md に「2026-12-21（CHAT-1221-SNR-05、…）」の節、docs/decisions/operations.md に「ログに書いてよい」の参照の節を足した
- #792 に着手中のコメントと決定の要点を書いた（https://github.com/retroeater/mj/issues/792#issuecomment-7898834173 ）

### 手順1: 「実物で確かめたこと」を origin/cloudflare（ae246f70ec）で確かめる

| 前提 | 実物 | 一致 |
|---|---|---|
| `scripts/lib/sns_book.py` の冒頭: 【2】の SNS の列は平野さんの入力。機械が書くのは「状態」と、R_候補 で採用した ID・「-」を空欄に書く場合だけ（`fill_adopted`・`fill_none`） | 冒頭の説明の「【2】ID」の行のとおり。`IDS_MACHINE = (シート, 名前, 名前かな, 状態)`。`check_inputs_kept` が入力の変化を止める（空欄から採用した ID・「-」だけ許す） | 一致 |
| `parse_batch()` は `username`・`protected`・`public_metrics`・`created_at` を読み、`id` は読まない。`errors` は `error_state()` で凍結・アカウントなしに分ける | そのとおり（`error_state` は detail・title の `suspended` → 凍結、`not find`・`not found` → アカウントなし、ほかは「取得できない(種類)」） | 一致 |
| `fetch_all()` は1回でも止まれば `StopCalls` を投げ、取れた分を返さない | そのとおり（`main()` は `StopCalls` で何も書かずに終わる） | 一致 |
| SNR-04 で run-monthly から mode `metrics` を呼ぶ形になった（初回の予約の実行は 2027-01-01 02:00 JST） | `run-monthly.yml` の job `xmetrics`（`dry_run: ${{ !inputs.scheduled }}`） | 一致 |
| 【3】画像取得の「X数値ID」（`sns_book.X_NUMERIC_ID`）は X API で取ったことのある行にしか入っていない | `update_sns_book.py` の `x_cell`: 写真を X API で取ったときだけ `id` を入れ、前の画像が届いて残した行は前の値のまま（init で写した行は空。`update_sns_book.py` の「X数値ID が空。init で写した値」のコメント）。取得が「アカウントなし」になると数値 ID を空にする | 一致 |

### 手順1: 数値 ID で引くエンドポイント（X の公式文書。X API は呼んでいない）

docs.x.com の各ページの原文の Markdown（URL の末尾に `.md`）を curl で読んだ。

- エンドポイント: `GET /2/users`（"Get Users by IDs"、operationId `getUsersByIds`。https://docs.x.com/x-api/users/get-users-by-ids ）。チャット側の見込みのとおり
  - `ids`: 必須、`minItems: 1`・`maxItems: 100`、カンマ区切り（`explode: false`・`style: form`）。`UserId` は `^[0-9]{1,19}$` の文字列
  - `user.fields` は `/2/users/by` と同じ `UserFieldsParameter`（`created_at`・`protected`・`public_metrics` を指定できる）
  - 認証: `security` に `BearerToken` がある（今のアプリの Bearer トークンで呼べる。`/2/users/by` と同じ）
  - 応答: `GetUsersByIdsResponse` は `data`（`User` の配列）・`errors`（`Problem` の配列）・`includes`。`Problem` の種類に `ResourceNotFoundProblem`（`type` が `https://api.x.com/2/problems/resource-not-found`、`value`・`resource_id`・`resource_type`・`parameter`・`detail`・`title`）・`UserSuspendedProblem`（`.../user-suspended`）・`UserDeactivatedProblem`（`.../user-deactivated`）がある。`/2/users/by`（https://docs.x.com/x-api/users/get-users-by-usernames ）も同じ `Problem` の一覧（resource-not-found・user-suspended を含む）なので、`error_state()` の分け方はそのまま使え、`value`（`resource_id`）が数値 ID になる
- 課金（https://docs.x.com/x-api/getting-started/pricing ）: "All prices are per resource fetched (reads)"、Read operations は "Charged per resource returned in the response."、**User: Read $0.010 per resource**。エンドポイントの別は無く、`/2/users` も返ったユーザー1人 $0.010。「Deduplication」: "All resources are deduplicated within a 24-hour UTC day window."（"soft guarantee"）。アカウント名で引いて「アカウントなし」だった人は返っていないので、同じ人を数値 ID で引いても重ねてはかからない
- レート制限（https://docs.x.com/x-api/fundamentals/rate-limits 「Users lookup」）: `GET /2/users` はアプリ単位 300/15min・ユーザー単位 900/15min（`/2/users/by` と同じ）
- 料金の区分: 今のアプリは従量課金（Pay Per Use）で、`/2/users/by` と同じ User: Read。使えないと分かる記述は無い

### 手順1: 【2】の X を機械が書き換えることで影響を受ける処理

| 処理 | 書き換えた翌朝の毎日の更新（`update-sns-book.yml` の `update`、`scripts/update_sns_book.py`）での動き |
|---|---|
| 【2】の並べ替えと入力の確かめ（`merge_ids`・`check_inputs_kept`） | その朝に読んだ【2】どうしを比べるので、前の月の書き換えは入力の変化に数えない。月次の書き換えと毎日の更新が重なっても、毎日の更新は書く直前に読み直して違えば書かない（`write_checked`）。月次の側は書く直前に読んだ【2】で、X が旧の ID のままの行だけを1セルずつ書く（`sheets_write.update_cells`。書いた後に読み直して確かめる） |
| R_候補 の写し（`fill_adopted`） | 空欄にしか写さない。書き換えた欄は入力済みなので「入力済み(別の値・「-」)」として写さない |
| 「-」（`fill_none`） | 空欄にしか入れない。書き換えるのは X が旧の ID の（空欄でも「-」でもない）欄だけなので触れない |
| 写真の取得（`update_images` → `x_cell`） | 【3】の X（取ったときの ID）と【2】の X が違うので、前の画像を使わずに X API（users/by/username）で写真を取り直す（1人1回。1日の上限 `API_CALL_LIMIT` 30回の内）。返った `id` を【3】の X数値ID に入れる |
| ページの再生成（`page_values_changed`） | 【3】の X の列が変わるので、その朝に全ページを再生成する（job `regenerate`）。ページの X のリンクと写真が新しい名前になる |
| G の候補探し（`research_candidates.py` の `load_sns_people`） | 【2】の空欄を探す。書き換えた欄は入力済みなので対象にならない |
| ページの生成（`lib/sns.lookup`） | 【2】の X を読むので、書き換えの後の生成から新しい名前のリンクになる（写真は翌朝の取り直しまで【3】の前の画像のまま。【3】の X が【2】と違う間は `is_x_pending` が真で、写真の欠けで生成を止めない側〈2026-10-15 の決定〉） |

書き換えは「プロ」の行で、その名前の行が1行だけ・状態が「一覧に無い」でなく・X が旧の ID のままのときだけ（`sns_book.rename_cells`）。別の人の行・「-」・空欄・連盟プロ以外の行は書き換えない（検査 `RenameCellsTest`）。止まる条件の「想定外の動き」には当たらない。

### 実装（d58167bb6b）

- 数値 ID の置き場: 【5】X数値に列「X数値ID」を足した（見出しは 名前・X・X数値ID・状態・…）。月次の応答の `id` を全員分持つ（追加の費用なし）。前の【5】に数値 ID の無い人は【3】画像取得の X数値ID を使う（`known_ids`）。どちらも、そのときの X の ID が今の【2】と同じときだけ使う（大文字小文字は区別しない）
- 【5】の前回: `previous_rows()` は今の見出しと 2026-12-21 の見出し（`HEADER_20261221`、X数値ID の列が無い）の両方を読む。前回の組は、前の行の X が今の【2】と同じか、数値 ID が同じ行から取る（書き換えた人は旧の ID で前の行に当たる）
- 照らし方（`first_pass`・`second_pass`）:

| アカウント名での取得 | 持っている数値 ID（そのときの X ＝今の【2】） | 動き | 状態 |
|---|---|---|---|
| 成功・同じ数値 ID | あり | 値を書く | 取得済み・非公開 |
| 成功・違う数値 ID | あり | 値を書かず、前の数値 ID を持ち続け、知らせる | 数値 ID が前と違う(書かない) |
| 成功 | なし、または【2】を平野さんが変えた | 新しい数値 ID をそのまま受け入れる | 取得済み・非公開 |
| アカウントなし | あり | 数値 ID で引き直す（下） | — |
| アカウントなし・凍結・応答に無い | なし、または【2】を平野さんが変えた | 引き直さない | 今までどおり |
| 凍結 | あり | 引き直さず、数値 ID を持ち続ける | 凍結 |

| 数値 ID での引き直し | 動き | 状態 |
|---|---|---|
| 成功・別の名前（X の形） | 【2】の X を新しい名前に書き換え、知らせる。非公開でも書き換える（ID は消さない） | 取得済み(アカウント名の変更)・非公開(アカウント名の変更) |
| 成功・同じ名前（大文字小文字を除く）・形の不正な名前 | 書き換えない | 取得済み・非公開 |
| 凍結・アカウントなし・応答に無い | 書き換えず、数値 ID を持ち続ける（翌月も引き直す） | その状態 |

- 費用: アカウント名での取得の後、引き直す人数 × $0.010 を見積もり（全員分）に足して `MAX_COST` で確かめてから呼ぶ。引き直しは `GET /2/users`（`ids`、1回100人まで）。止まれば何も書かない（今までと同じ）
- 書き込みの順: 【2】の書き換え（読み直して確かめる）→【5】。【2】を書き換えなかった人（読んだ後に X が変わった・「プロ」の行でない など）は理由を出し、【5】の X は旧の ID のまま（翌月も引き直す）
- 知らせ: 実行サマリに、書き換えた人（登録名と旧 → 新）・書き換えなかった人と理由・数値 ID が前と違う人を出す。1人以上いれば `--out-dir` の issue.md・comment.md に本文を書き、`GITHUB_OUTPUT` の notify を立てる。新しい job `metrics_notice`（`needs: metrics`、issues: write）が `.github/actions/upsert-issue` の notice で常設 issue「X のアカウント名の変更」にコメントする（無ければ作る）。書き先は、同じワークフローの note の新着記事（job `note_notice`、常設 issue に月ごとのコメント）と同じ形にした（#792 は SNS ページの作業の issue で、仕上がれば閉じるため）。数値 ID が前と違う人も、平野さんが確かめる要るものなので同じコメントに入れた
- dry-run: X API を呼ばず【2】【5】に書かない。数値 ID を持つ人・持たない人の数と、引き直しの最大の人数・費用を出す（名前は出さない）
- `scripts/lib/sns_book.py`: 冒頭の説明の【2】の行に、機械が入力済みの ID を書き換える場合（月1回のアカウント名の変更）を足し、`rename_cells` と理由の定数を足した
- `run-monthly.yml`: xmetrics のコメントを直した（issues: write は metrics_notice が使う、contents: write は regenerate・updates_json が求める。SNR-04 から持ち越した「Re-run all jobs」の注意の言い過ぎを「別の日〈JST〉に流し直すと前回の値が入れ替わる」に直した）。権限・入力は変えていない
- run-daily の `sns` の job は contents: write・issues: write を持つので、呼ばれる側に足した metrics_notice（issues: write）の権限は足りる
- docs: docs/notes/sns-book.md（【2】の機械が書く例外・mode metrics・「X の数値」の【5】の形・状態・アカウント名の変更の節・dry-run）、docs/notes/github-actions.md（update-sns-book の行と run-monthly の xmetrics の節）

### テスト

- `python3 -m unittest discover -s scripts/tests`: 3686件 OK（skipped=1）。`node --test scripts/tests/js/*.test.js`: pass 354・fail 0
- 足した検査: `test_fetch_x_metrics.py`（`RenameTest` 14本・`WriteRenamesTest` 3本・`MainTest` の dry-run の数値 ID の人数と書かないこと・書き換えと知らせ・引き直しの無い回・引き直しの費用の上限・引き直しで止まったら書かない、`BuildRowsTest` の 2026-12-21 の見出しの行が前回に入ること・数値 ID が同じなら前回を引き継ぐこと、`FetchTest` の数値 ID の応答・URL）、`test_sns_book.py`（`RenameCellsTest` 3本）、`test_run_monthly.py`（`metrics_notice` の needs・条件・権限）
- 確かめる対象を外すと落ちること（scratchpad の mutate.py で1つずつ書き換えて3つのテストのファイルを流し、元に戻した）: 次の15とおりがすべて FAILED

| 外したもの | 結果 |
|---|---|
| 数値 ID が前と違うときに書かない（`first_pass` の条件を偽に） | FAILED |
| 引き直しを「そのときの X ＝今の【2】」に限る（数値 ID があれば引き直す形に） | FAILED |
| 凍結は引き直さない（凍結も引き直す形に） | FAILED |
| 同じ名前なら書き換えない | FAILED |
| 2026-12-21 の見出しを読む | FAILED |
| 引き直しの費用を上限で確かめる | FAILED |
| 数値 ID が同じなら前回を引き継ぐ | FAILED |
| dry-run で【2】に書かない（dry-run の分岐で `update_cells` を呼ぶ形に） | FAILED |
| 知らせを書く（`write_notice` の呼び出しを消す） | FAILED |
| `rename_cells` の「X が旧の ID のまま」「プロの行」「一覧に無い」「1行だけ」 | 4つとも FAILED |
| `metrics_notice` の条件を消す | FAILED |
| job `metrics` に issues: write を足す | FAILED |

### 作業ブランチの手動実行（d58167bb6b）

| run | ワークフロー | 入力 | 結果 |
|---|---|---|---|
| 50710080093 | check-assets.yml | — | success |
| 50710082788 | run-monthly.yml | scheduled なし | success。`xmetrics / metrics` success（`X_BEARER_TOKEN` 空・`dry_run: true`。対象 857人・呼ぶ ID 857件・9回・$8.57、【5】あり・前回の値のある人 858人〈2026-12-21 の見出しの行を読めた〉、数値 ID を持つ人 67人・持たない人 790人〈引き直しは最大 67人・$0.67〉、「X API の呼び出し 0回。シート(【2】ID・【5】X数値)にも書かない」）。`xmetrics` の update・note・updates・updates_json・note_notice・regenerate・metrics_notice は skipped。gsc・inspect skipped、closed・closed-issue・redirects・hits success |
| 50710655169 | update-sns-book.yml | mode metrics・dry_run 真 | success。metrics だけ success（出力は上と同じ）、ほかの job と metrics_notice は skipped |
| 50710756944 | update-sns-book.yml | mode check・dry_run 真 | success。update・note・updates success、metrics・metrics_notice・note_notice・regenerate・updates_json skipped。update の出力はタブ・見出し・行数（【5】X数値のタブがある）だけ |
| 50710085222 | regenerate-page.yml | target_page all・dry_run 真・compare_ref origin/cloudflare | success。「再生成で変わったファイル（70 件）」「compare_ref（origin/cloudflare）のコードでの生成の終了コード 0」「両方の生成で変わったファイル 70 件のうち、中身の違うもの 0 件」（この指示のコードと cloudflare のコードで生成物が同じ。70件はどちらのコードでも出る、コミット済みの生成物とシートの今の値の差） |

- X API: どの実行もトークンが空で、metrics の出力は「呼び出し 0回」。check は X API を呼ばない（`run_check`）
- SNS ブック: dry-run の道筋は【2】【5】に書く前に戻る（検査 `test_dry_run_counts_numeric_ids_and_writes_nothing` で `update_cells`・`clear_and_write` を呼ぶと落ちる形にして確かめた）。mode check の「編集者か」はブックの名前を同じ名前で書き直して確かめる既存の動き（値は変えない。docs/notes/sns-book.md の `check` の行）
- 2027-01-01 の最初の実行で数値 ID で引き直せるのは、【3】に X数値ID がある 67人だけ（【5】に数値 ID が入るのはこの回から）。2月からは前の月に取れた全員が対象になる

### 自己レビュー 1回目（新しい文脈のサブエージェント、`git diff origin/cloudflare...HEAD`、d58167bb6b）

要修正（軽微）1件・確認7件・提案3件。条件の境界・大文字小文字・2026-12-21 の見出しからの前回・dry-run・ワークフローの権限（run-daily の `sns` と run-monthly の `xmetrics` は contents: write・issues: write を持つ）は条件どおりとの評。

| 指摘 | 扱い |
|---|---|
| 要修正: 【2】を書き換えた後に【5】の書き込みや読み直しで止まると、「旧 → 新」の一覧がどこにも残らない | 直した（65c29e2083。【2】を書いた直後に一覧を出し、読み直しで止めるときは書いたセルを文に入れる） |
| 確認: 読み直しが値だけで、行の名前を見ていない（読んでから書くまでに並べ替わると別の人の行に書いても通る） | 直した（65c29e2083。名前の列も比べて止める。検査 `test_other_person_on_written_row_stops`） |
| 確認: 「数値 ID が前と違う(書かない)」から抜ける手段が無い（本人が作り直したアカウントでも毎月知らせ続ける） | 直した（65c29e2083。issue の本文と docs に「【5】のその人の X数値ID を今の番号に書き換えると翌月から値を書く」を書いた。仕組みを足すかは #792 に残す） |
| 確認: 書き換えを見送った人の【5】の状態が「取得済み(アカウント名の変更)」のまま | 直した（65c29e2083。「取得済み」「非公開」に戻す） |
| 確認: 新しい名前がほかの人の【2】の X と重なっても書き換える | 直した（65c29e2083。`RENAME_TAKEN` で見送る） |
| 確認: 引き直しの費用で止まったときの文が「X API を呼ばずに止めた」（アカウント名での取得は呼んだ後） | 直した（65c29e2083。「数値 ID では呼ばずに止めた(アカウント名での取得の分は呼んだ…)」） |
| 確認: `scripts/lib/sheets_write.py` の `update_cells` の docstring が「予定表の【3】の予定IDの記入だけに使う」のまま | 見送り（この指示の範囲の外のファイル。#792 に残す） |
| 確認: アカウント名で別のアカウントが返った人は数値 ID で引き直さない（前の持ち主の新しい名前を取りこぼしうる） | 意図どおり（指示文の条件のとおり。改善の候補として #792 に残す） |
| 提案: `HEADER_20261221` を HEADER から作らず文字列で持つ | 直した（65c29e2083） |
| 提案: `RENAME_NO_ROW`・`RENAME_NOT_LISTED` は既存の `SKIP_NO_NAME`・`SKIP_NOT_LISTED` と同じ文言 | 直した（65c29e2083。既存の定数を使う） |
| 提案: `second_pass` と `rename_cells` の ID の形の確かめの重なりに一言 | 見送り（両方とも安全側に倒すだけで、挙動は変わらない） |

直しの検査が対象を外すと落ちること（scratchpad の mutate2.py）: 名前の列の比べ・`RENAME_TAKEN`・見送った人の状態の戻し・一覧を【2】の直後に出すこと・引き直しの費用の文の5とおりがすべて FAILED。テスト 3689件 OK（skipped=1）

### 自己レビュー 2回目（1回目の後の差分 `git diff d58167bb6b 65c29e2083`）

要修正なし（1回目の直しはどれも意図どおり、テスト 3689件 OK との評）。

| 指摘 | 扱い |
|---|---|
| 確認: 【2】を書いた後に【5】の書き込みで止まると job `metrics` が失敗し、`metrics_notice` が動かない（一覧はログにだけ残る）。docs に1句足すとよい | docs だけ直した（3d72c2bb78、docs/notes/sns-book.md の「知らせ」） |
| 確認: 名前が違って止まったとき、書いた先の行の元の値は文に出ない（戻すにはシートの変更履歴が要る） | 意図どおり（止まること自体が正しく、起きるのは読んでから書くまでに並べ替わったときだけ。#792 に残す） |
| 提案: `write_renames` の `wrong = [...]` の行が長い・内側の `def at` の前後の空行 | 見送り（2回目の後のコードの直しはレビューを受けない直しになる。#792 に残す） |
| 提案: 見送った人の状態の戻しの非公開の側の検査 | 見送り（同上） |
| 提案: `HEADER_20261221` の名前・X・状態も文字列にそろえる | 見送り（同上。検査が文字列で固定している） |
| 提案: `check_cost` の引数名 `stopped` | 見送り（同上） |

2回目の後に入れた直しは docs/notes/sns-book.md の1句だけ（3d72c2bb78）。コード・ワークフロー・テストは2回目にレビューを受けた 65c29e2083 と同じ

### 直しの後の手動実行（65c29e2083）

| run | ワークフロー | 入力 | 結果 |
|---|---|---|---|
| 50711309717 | check-assets.yml | — | success |
| 50711312064 | run-monthly.yml | scheduled なし | success。`xmetrics / metrics` success（`X_BEARER_TOKEN` 空、出力は d58167bb6b と同じ: 対象 857人・【5】あり・前回の値のある人 858人・数値 ID を持つ人 67人／持たない人 790人・「X API の呼び出し 0回。シート(【2】ID・【5】X数値)にも書かない」）。`metrics_notice` ほか xmetrics の job は skipped、gsc・inspect skipped、closed・closed-issue・redirects・hits success |
| 50711896830 | update-sns-book.yml | mode metrics・dry_run 真 | success。metrics だけ success（トークン空・呼び出し 0回）、ほかの job と metrics_notice は skipped |
| 50711988948 | update-sns-book.yml | mode check・dry_run 真 | success。update・note・updates success、metrics・metrics_notice・note_notice・regenerate・updates_json skipped |

- regenerate-page.yml の run 50711314596（65c29e2083）は 17分 queued のまま job が始まらず、取り消しも 409（"Cannot cancel a workflow run that has not been queued yet."）だったので、3d72c2bb78 で起動し直した（run 50713379686）: success。「両方の生成で変わったファイル 70 件のうち、中身の違うもの 2 件」（houou/forecast/players.json・houou/search.json、2行ずつ）。origin/cloudflare がこの間に進み（`scripts/lib/pro_search.py` などほかのセッションの変更）、作業ブランチに無い生成のコードで比べていたため。この指示の差分は生成のコードに触れていない（`sns_book.py` は定数と関数を足しただけで、既存の関数は変えていない）。cloudflare を取り込んでから比べ直す

### cloudflare の取り込み

- `git merge --no-edit origin/cloudflare`（単独で実行）: docs/decisions/operations.md で衝突。両方とも末尾への節の追記（CHAT-1221-WAC-02 の節と、この指示の節）で両立するので、両方を残して解いた（44a0807364）。解いた後:

```
## 2026-12-21（CHAT-1221-WAC-02、#653・#304）

- run-weekly の `webanalytics` の 0件の誤報（…）は、WAC-01 の案1で直す: …（未実装）
- マージは条件つきで承認（…）。ただし条件つきの承認を使える例外の外（本体のスクリプトとワークフロー）なので、Code は着手前に止まった
- 作業中の回答: なし

## 2026-12-21（CHAT-1221-SNR-05、#792）

- プロの登録名と SNS のアカウントは公開情報なので、ログに書いてよい（docs/decisions/sns.md の同じ日の節）
- 作業中の回答: なし
```

- docs/notes/sns-book.md は cloudflare 側の変更（毎日の更新の 3 の X画像URL の行、CHAT-1221-SNU-22）と別の箇所で、自動で合わさった
- 取り込み後のテスト: `python3 -m unittest discover -s scripts/tests` OK（skipped=1）、`node --test scripts/tests/js/*.test.js` pass 363・fail 0
- 44a0807364 で check-assets.yml（run 50714304798）: success。regenerate-page.yml（run 50714307103、target_page all・dry_run 真・compare_ref origin/cloudflare）: success。「再生成で変わったファイル（0 件）」「compare_ref（origin/cloudflare）のコードでの生成の終了コード 0」「両方の生成で変わったファイル 0 件のうち、中身の違うもの 0 件」「compare: 差分なし」（決定の条件 (3)）

### マージの条件

決定の3条件: (1) テスト全件 OK (2) 作業ブランチの書かない道筋の手動実行（run-monthly 50711312064、update-sns-book metrics 50711896830・check 50711988948）がどれも success で、X API の呼び出し 0回（トークン空）、SNS ブックの【2】【5】に書かない（dry-run の分岐が書く前に戻る。check は読むだけ） (3) 生成物の差 0件（run 50714307103）。止まる条件（前提の食い違い・【5】の 2026-12-21 の値を引き継げない形・エンドポイントが使えない・scheduled 真／dry_run 偽の実行が要る・毎日の更新の想定外の動き・範囲の外の変更・未マージの同じ箇所・両立しない衝突）には当たらない

### マージ

- push 直前に再 fetch し `git merge-base --is-ancestor origin/cloudflare HEAD` が真（origin/cloudflare e504ce1092）。44a0807364 の後は docs/logs だけ。`git push origin work/1221-snr:cloudflare` を単独で実行: e504ce1092..d9c18246ab
- push 後の処理（d9c18246ab）: Workers Builds: mj success。regenerate-page.yml の push の起動（run 50715077142、`scripts/lib/sns_book.py` の変更で起動）: success、再生成のコミットなし（生成物の差なし）。本番ビルド失敗の検知（patrol・notify）・wayhome_prev は skipped

### 2027-01-01 の最初の実行で確かめること

2027-01-01（金）02:00 JST に Worker の scheduler が run-monthly.yml を scheduled 真で起動する（schedule.json は変えていない）。

- `xmetrics / metrics` が success か（`metrics_notice` は書き換えか数値 ID が前と違う人が1人以上いたときだけ動く）
- 実行サマリの「数値 ID を持つ人」（今は 67人。【3】に X数値ID がある人）と「数値 ID で引き直す人」の数、費用の合計（見積もり $8.57 + 引き直し）
- 書き換えた人の一覧（登録名と旧 → 新）と、【2】の X がその名前になったこと。翌朝（04:00 台）の毎日の更新で写真が取り直され、全ページが再生成されること
- 【5】X数値の見出しに「X数値ID」の列が入り、数値 ID が入った人数（返った人の全員）
- 【5】の「前回」の列（前回の取得日・前回のフォロワー数など）に 2026-12-21 の値が入り、「最新」が 2027-01-01 の値になること
- 状態ごとの件数（2026-12-21 は 取得済み 845・凍結 3・アカウントなし 6・非公開 4。2026-12-21 に平野さんが直した人の分が変わる）

## 報告

- 状態: 完了
- ブランチ: work/1221-snr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr
- 確認用URL: なし（ページは変えていない。生成物の差 0件）
- マージ: 済（d9c18246ab。e504ce1092..d9c18246ab）
- issue: #792（知らせの書き先は、新しく作る常設 issue「X のアカウント名の変更」。最初の書き換えの月に job `metrics_notice` が作る）
- 判断が必要なこと: なし（#792 に移した: `sheets_write.update_cells` の docstring が古い〈範囲の外のファイル〉、アカウント名で別のアカウントが返った人を数値 ID で引き直さないこと、「数値 ID が前と違う」から抜ける仕組み、自己レビュー2回目の書き方の提案4件）
- 未確認の項目: 書き換えの道筋（X API を呼ぶ実行）と知らせの job `metrics_notice` は、作業ブランチでは通していない（検査だけ。2027-01-01 の最初の実行で確かめる。確かめることは `## 経過`「2027-01-01 の最初の実行で確かめること」）。2027-01-01 に数値 ID で引き直せるのは【3】に X数値ID がある 67人だけ（全員が対象になるのは2月から）。実際の引き落とし額は Developer Console でしか見られない。指示文の「決定」の欄の「初回の取得で取得できなかった 13人は平野さんが個別に確認し、SNS ブックを直した…」は平野さんの判断と読めない（行ったことの事実）ので、docs/decisions/sns.md では決定と分けて書いた
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d9c18246）: https://github.com/retroeater/mj-logs/tree/main/guide/d9c18246

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md
