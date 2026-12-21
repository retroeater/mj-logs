# CHAT-1221-SNR-08

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-xcols
- 着手時HEAD: 85eca8e81d

## 指示

【Claude作成】Claude Code 向け指示：X の数値の取得に3つの値（リストに入っている数・いいねした数・認証済みのフォロワー数）を足し、マージ後に本番で全件を1回取り直す（約 $8.6）
Chat-Ref: CHAT-1221-SNR-08
マージ: 承認済み（チャットで。条件は「止まる条件」）
貼る時機: いつでも（CHAT-1221-SNR-09 とは別のセッションで並行してよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-xcols の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr-xcols を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）のランキングの候補を、実際の数字を見て決める。そのために、X の月次の取得に3つの値を足し、今日のうちに全件を1回取り直して値を出す。
決定（2026-12-21、平野さん）

* ページの URL は `/pro/sns/`。後で足す YouTube・note も同じ `sns/` の下に置く
* 載せるランキング（X）: フォロワー数・フォロー数・ポスト数（総数、上位50位）、フォロワーの月の増加・ポストの月の増加・継続期間（開設が古い順）・1日あたりのポスト数（派生、上位20位）の7種類すべて。加えて、開設が新しい順・フォロワーの月の増加率（%）・節目（1,000・5,000・1万人など）を超えた人の3種類を載せる
* リストに入っている数（`listed_count`）・いいねした数（`like_count`）・認証済みのフォロワー数（`verified_followers_count`）は、載せる方向で、実際の数字を見てから決める
* この3つの値を【5】に足し、今日のうちに全件を1回取り直す（約 $8.6、上限は `MAX_COST`）。1/1 の月次を待たない
* この指示のマージは、次の4つをすべて満たすことを条件に承認する: (1) テストがすべて通る（旧い見出しの【5】から前回の値を読めること・新しい3列を書くことのテストを含む） (2) 作業ブランチで1人だけの取得が成功し、3つの値が応答にあって読める (3) 作業ブランチの dry-run の対象が 800〜900人の内 (4) ページの生成物に差分が出ない
* 取り直しは、マージの後に cloudflare で1回だけ行う。途中で失敗しても再実行しない

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 3つの値は「最新」「前回」の両方に足す（月の増加を後で作れるように）。1人だけの取得で値が応答に無かったものは、列を足さずに報告する
* チャット側が mj の実物（cloudflare 661a473602）で読んだこと: `scripts/fetch_x_metrics.py` の `USER_FIELDS = "created_at,protected,public_metrics"`（44行目）、`VALUES = ("フォロワー数", "フォロー数", "投稿数", "開設日")`（65行目付近）、`HEADER`（68行目）・`HEADER_20261221`（70行目）、`previous_rows()`（264行目。見出しが HEADER・HEADER_20261221 のどちらでもなければ前回を捨てる。コメント「列を足すときは HEADER と一緒に直し、今の見出しも読めるようにする」）、`post_count()`（184行目）、`MAX_COST = 12.0`、`COST_PER_USER = 0.010`。食い違えば止まる
* X の文書（docs.x.com の User Lookup）では、`public_metrics` に `listed_count`・`like_count`・`media_count` が並び、`verified_followers_count` はユーザーの項目（`user.fields`）の1つとして載っている（チャット側は検索の要約で見た。`GET /2/users/by` と `GET /2/users` の両方で受け付けるか、費用が1人単位のまま変わらないかは（要確認）。公式の文書で確かめる）
* 今朝の取得（CHAT-1221-SNR-03）と同じ日に取り直すので、【5】の「前回」は今朝の値になる。1/1 の月の増加の計算への影響は小さい見込み
* 取り直しでは、アカウント名の変更を数値 ID で追う道筋（CHAT-1221-SNR-05）が本番で初めて通る見込み（【3】に X数値ID がある人の分）
* 1/1 06:00 の確かめ（カレンダーの予定）には、チャット側が新しい3列の確かめを足す

手順

1. 確かめ
   * 上の「前提」のコードの事実を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/fetch_x_metrics.py`・そのテスト・`docs/notes/sns-book.md` があるかを見る
   * X の公式文書で、`verified_followers_count` を `user.fields` に足せるか（`users/by`・`users` の両方）、`public_metrics` の `listed_count`・`like_count` の名前、費用が1人単位で変わらないことを確かめ、条文・ページの場所をログに書く
2. 実装と作業ブランチでの確かめ
   * `scripts/fetch_x_metrics.py` に3つの値を「最新」「前回」の両方に足す。今の `HEADER`（3列を足す前）の【5】を前回として読めるようにする（`HEADER_20261221` と同じ扱い）
   * テストを足す（旧い見出しの【5】から前回を読む・新しい3列を書く・値が応答に無いときの扱い）。確かめる対象を外すと落ちることも確かめる
   * `docs/notes/sns-book.md`「X の数値」の列の説明を直す
   * 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 偽・`limit` 1 で1回だけ実行し（$0.01）、3つの値が応答にあることを確かめる。mode `metrics`・`dry_run` 真（`limit` なし）も1回実行し、X API を呼ばず対象が 800〜900人の内であることを確かめる。ページの生成物の差分も確かめる
3. マージと全件の取り直し
   * 条件をすべて満たしたらマージし、本番に入ったことを確かめてから、cloudflare で `update-sns-book.yml` を mode `metrics`・`dry_run` 偽・`limit` なしで1回だけ実行する
   * ログに書く: run の URL、状態ごとの件数（名前の一覧つき。取得済みは件数だけでよい）、数値 ID で引き直した人数とアカウント名を書き換えた人の一覧（旧 → 新）、知らせの job が動いたか。3つの値ごとに、上位20人（名前・X の ID・値）の表、0 の人数、中央値、最大値。フォロワー数の上位50位と、3つの値それぞれの上位20位の重なりの人数
   * #792 に、ログの `## 経過` の取り直しの節を指してコメントする

止まる条件

* 前提のコードの事実が実物と食い違う
* `verified_followers_count` を足すと費用が変わる、または `users/by` か `users` のどちらかが受け付けない（その値だけ外して進め、外したものと理由を報告に書く。3つとも外れるときは実装せずに止まる）
* 未マージの work/ ブランチが `scripts/fetch_x_metrics.py` の `VALUES`・`HEADER`・`previous_rows()`・`build_rows()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（決定の (1)〜(4)）を1つでも満たさない（マージも取り直しもせずに止まる）
* 認証・クレジット・レート制限・アプリの停止のエラーが出た（別の手段を試さずに止まる）
* 取り直しが途中で失敗した、または打ち切られた（再実行せず、起きたことと【5】X数値の状態を報告して止まる）
* 取り直しの後、「取得済み」が対象の9割に満たない（書かれた値は消さずに、状態ごとの件数を「判断が必要なこと」に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-21）

- 同じ Chat-Ref のコミット: なし。`XXX`（SNR）は続きの指示
- 作業ブランチ: work/1221-snr-xcols はローカル・リモートとも無く、`git checkout -b work/1221-snr-xcols origin/cloudflare`（85eca8e81d）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致
- #792 は open。最後のコメントは CHAT-1221-SNR-07 の完了（このセッション）。他セッションの着手中コメントなし。着手中のコメント: https://github.com/retroeater/mj/issues/792#issuecomment-7905845569
- 0章ゲート: 未マージの work/ ブランチで `scripts/fetch_x_metrics.py`・`scripts/tests/test_fetch_x_metrics.py`・`docs/notes/sns-book.md`・`scripts/lib/sns_book.py`・`.github/workflows/update-sns-book.yml` を変えているものは無い（`git branch -r --no-merged origin/cloudflare` の各ブランチで `git diff --name-only origin/cloudflare...<ブランチ>`）。CLAUDE.md・handover.md は変えない。マージの条件に今のデータで満たせないと着手前に分かるものは無かった（(2) は呼んでみるまで分からない）

### 手順1: コードの前提（cloudflare 85eca8e81d）

- `USER_FIELDS = "created_at,protected,public_metrics"`（44行目）、`COST_PER_USER = 0.010`（46行目）、`MAX_COST = 12.0`（47行目）、`VALUES = ("フォロワー数", "フォロー数", "投稿数", "開設日")`（65行目）、`HEADER`（68行目）、`HEADER_20261221`（70行目）、`post_count()`（184行目）、`previous_rows()`（264行目、267行目のコメント「列を足すときは HEADER と一緒に直し、今の見出しも読めるようにする」）、`build_rows()`（341行目）。指示文の前提とすべて一致
- 【5】を読む生成のスクリプトは無い（`grep` で `fetch_x_metrics`・`TAB_X_METRICS` を探し、読むのは `scripts/lib/sheets_write.py` の書き込みの許可の一覧と `test_sns_book.py` だけ）

### 手順1: X の公式文書（2026-12-21 に docs.x.com の原文の Markdown を curl で読んだ）

- https://docs.x.com/x-api/users/get-users-by-usernames.md （`GET /2/users/by`）と https://docs.x.com/x-api/users/get-users-by-ids.md （`GET /2/users`）: どちらも `user.fields` の enum に `verified_followers_count` がある（前者 335行目付近。スキーマは `verified_followers_count: type: integer, description: The number of verified followers of this User.`）。`UserPublicMetrics` は `followers_count`・`following_count`・`post_count`・`listed_count` が必須で、`like_count`（"Number of Posts this User has liked."、`nullable: true`）・`listed_count`（"Number of Lists that include this User."）・`media_count`（nullable）がある
- https://docs.x.com/x-api/getting-started/pricing.md 「Credit consumption details」: "All prices are per resource fetched (reads) or per request (writes/actions)."、「Read operations」: "Charged per resource returned in the response."、表の "User: Read | $0.010 per resource"。項目（`user.fields`）で単価が変わる記述は無い（"field"・"expansion"・"verified" の語はこのページに無い）。費用は1人単位のまま変わらないと読んだ
- 文書の上では、`verified_followers_count` は両方のエンドポイントで受け付ける。読めるかは下の1人だけの取得で確かめた

### 手順2: 実装（e8f60ea4b9 → aee7b689db）

- 最初の版（e8f60ea4b9）で3つの値を足した: `USER_FIELDS` に `verified_followers_count`、`VALUES` の後ろに「リスト数」「いいね数」「認証済みフォロワー数」（`LATEST`・`PREVIOUS` は `VALUES` から作るので「最新」「前回」の両方に入る）、整数でない値（null・真偽値・文字列）を空にする `count()`、今の見出しを `HEADER_20261221_ID`（字で書いた見出し）として `previous_rows()` が読む（前の見出しに無い列は `dict.fromkeys(HEADER, "")` で空）、`--limit` の出力に「読めた人(取得済みのうち)」の行
- 1人だけの取得（下）で `verified_followers_count` が読めなかったので、指示文の前提「値が応答に無かったものは、列を足さずに報告する」と止まる条件「その値だけ外して進め」のとおり、aee7b689db で列と `user.fields` から外した。残りはリスト数・いいね数の2つ。`HEADER` は18列（名前・X・X数値ID・状態 + 取得日と6つの値 × 最新・前回）
- テスト（`scripts/tests/test_fetch_x_metrics.py`、75件）: 足したもの `test_listed_and_like_counts`（2つの値・null・整数でない値・応答に無いとき）、`test_header_has_two_values_in_latest_and_previous`（新しい見出しの全列）、`test_two_values_are_written_and_carried`（新しい2列を書き、次の回に前回へ引き継ぐ）、`test_rows_of_snr05_header_become_previous`（旧い見出し `HEADER_20261221_ID` の【5】から前回を読み、2つの前回は空。同じ日の取り直しは前の「前回」のまま）、`test_describe_shape_two_values`。`test_call_urls` に `verified_followers_count` を要求しないことの確かめ。既存のテストは列の位置を `PREV`（`HEADER.index("前回の取得日")`）と `EXTRA` に直した
- 確かめる対象を外すと落ちるか（scratchpad の写しで e8f60ea4b9 の版に1つずつ入れた）: 修正前のコード（cloudflare）では import の時点で `EXTRA_VALUES` が無く全体が ERROR／`previous_rows()` が `HEADER_20261221_ID` を読まない → `test_rows_of_snr05_header_become_previous` が ERROR／無い列の既定を数値 ID だけに戻す → 前の見出しの2本が ERROR／`count()` を通さない → ParseTest・LimitTest の4本が FAIL／`USER_FIELDS` を戻す → `test_call_urls` が FAIL。2回目のレビューも aee7b689db の版で同じ形の改変（見出し・既定・`count()`・describe の行・`USER_FIELDS`）を入れ、どれも落ちることを確かめた
- docs/notes/sns-book.md「X の数値」: 取る値（リスト数・いいね数）と、認証済みフォロワー数が今のアプリの Bearer Token では `not-authorized-for-field` で取れないこと、`user.fields`、【5】の形（6つの値）、前回として読む見出し、`limit` の出力の項目を直した
- テスト: `python3 -m unittest discover -s scripts/tests` 全件 OK（skipped 1）、`node --test scripts/tests/js/*.test.js` pass 363・fail 0

### 手順2: 作業ブランチでの確かめ（2026-12-21）

| run | コミット | 入力 | 結果 |
|---|---|---|---|
| 50758504631 | e8f60ea4b9 | update-sns-book.yml・mode metrics・dry_run 真 | success。`X_BEARER_TOKEN` は空。「対象(「プロ」の表示 Y で X の ID がある人): 857人」「呼ぶ ID: 857件 / 形が不正で呼ばない ID: 0件」「リクエストの数: 9回 / 費用の見積もり: $8.57」「【5】X数値: あり / 前回の値のある人: 858人」「数値 ID を持つ人: 67人 / 持たない人: 790人」「dry-run: X API の呼び出し 0回」 |
| 50758675634 | e8f60ea4b9 | 同・dry_run 偽・limit 1（**X API を1人分呼んだ。この指示で1回だけ**） | success。「返ったユーザー: 1人 / errors: 1件(not-authorized-for-field 1)」「public_metrics の項目: followers_count・following_count・like_count・listed_count・media_count・tweet_count」「読めた人(取得済みのうち): リスト数 1/1人・いいね数 1/1人・認証済みフォロワー数 0/1人」「状態ごと: 取得済み 1」「費用: 返ったユーザー 1人 × $0.010 = $0.01」「limit: 【5】X数値には書かなかった」 |
| 50759220966 | aee7b689db | 同・dry_run 真 | success。対象 857人・呼ぶ ID 857件・X API の呼び出し 0回（トークンは空） |
| 50759224417 | aee7b689db | regenerate-page.yml・target_page all・dry_run 真・compare_ref origin/cloudflare | success。「再生成で変わったファイル（0 件）」「compare_ref（origin/cloudflare）のコードでの生成の終了コード 0」「両方の生成で変わったファイル 0 件のうち、中身の違うもの 0 件」 |
| 50759227499 | aee7b689db | check-assets.yml | success |

- `verified_followers_count`: 要求は 400 にならず受け付けられたが、値は返らず、errors に `not-authorized-for-field` が1件入った。今のアプリ（Bearer Token、アプリだけの認証）では読めない。`users/by` で読めないので `users` では試していない（limit の入口は `users/by` だけ）。errors の中身（`detail` の文）はスクリプトが出さないので、どの権限が要るかはここからは分からない
- 2つにした版（aee7b689db）では1人だけの取得をやり直していない（指示の「1回だけ」。$0.01）。リスト数・いいね数は e8f60ea4b9 の取得で読めている。`user.fields` から1つ外しただけで、値の読み方は同じ
- 前の【5】の見出しは、前回の値のある人が 858人と読めた（初回の `HEADER_20261221` の【5】。SNR-05 の後に書く実行はまだ無い）

### 手順2: レビュー（新しい文脈のサブエージェント、2回）

- 1回目（e8f60ea4b9 の版）: 要修正なし。8通りの改変がどれもテストで落ちることを確かめた。提案3つ:
  - 指示文の前提「【5】の「前回」は今朝の値になる」はコードの動きと違う → 採った（下の「前提との食い違い」に書いた）
  - `EXTRA_VALUES = VALUES[4:]` が位置に頼る → 見送り（見出しの字のテストで捕まる）
  - フォロワー数・フォロー数は `count()` を通さない → 見送り（変更行を最小にする）
- 2回目（aee7b689db の版）: 要修正なし。3つ目の値の消し残しなし、前の版の `HEADER` が `HEADER_20261221_ID` と字まで一致。提案2つ（`user.fields` の値をそのまま比べる、`describe_shape` の添字の書き方）→ 見送り（2回目の後にコードを直すとレビューを受けない直しになる）

### 前提との食い違い（止まらない）

- 指示文の前提「今朝の取得（CHAT-1221-SNR-03）と同じ日に取り直すので、【5】の「前回」は今朝の値になる」: コードはそう動かない。`build_rows()`（`scripts/fetch_x_metrics.py` の「取得日が今日なら前の「前回」のまま」）は日本時間の今日と同じ取得日の行から前の「前回」を引き継ぐので、今日（2026-12-21 JST）のうちに取り直すと「最新」は取り直しの値、「前回」は空（初回の「前回」が空のため）のままになり、今朝の値は残らない。1/1 の「前回」が 2026-12-21 の値（取り直しの値）になる点は前提と同じ。前提に合わせてコードは変えていない

### マージの条件（2026-12-21）

- (1) テストがすべて通る: 満たす（旧い見出しの【5】から前回を読むテスト・新しい列を書くテストを含む）
- (2) 作業ブランチで1人だけの取得が成功し、3つの値が応答にあって読める: **満たさない**。取得は成功し、リスト数・いいね数は読めたが、認証済みのフォロワー数は `not-authorized-for-field` で読めなかった
- (3) dry-run の対象が 800〜900人の内: 満たす（857人）
- (4) ページの生成物に差分が出ない: 満たす（0件）
- 止まる条件の「`verified_followers_count` が受け付けられない → その値だけ外して進め」と、決定の (2)「3つの値が応答にあって読める」が食い違う。CLAUDE.md「ブランチ運用」（承認済みでも、確認が1つでも通らないときはマージせずに報告する）と「指示文の記述同士が食い違ったときは前提・ルールの側を優先する」に従い、値を外す実装までにして、マージと全件の取り直し（約 $8.6）はしていない

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SNR-10
- ブランチ: work/1221-snr-xcols
- ログ: https://github.com/retroeater/mj/blob/work/1221-snr-xcols/docs/logs/CHAT-1221-SNR-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr-xcols
- 確認用URL: なし（ページは変えていない。生成物の差は 0件）
- マージ: 未（平野さんの判断待ち）
- issue: #792
- 判断が必要なこと:
  - 認証済みのフォロワー数（`verified_followers_count`）は、今のアプリでは応答の errors が `not-authorized-for-field` で読めなかった（1人だけの取得、$0.01）。列から外し、リスト数・いいね数の2つを足した版（aee7b689db）にした。マージの条件 (2)「3つの値が応答にあって読める」を満たさないので、マージと全件の取り直し（約 $8.6、上限 $12）はしていない。2つの値のこの版をマージし、cloudflare で全件を1回取り直してよいか（よければ、(2) を「リスト数・いいね数の2つが読める」に置き換える決定として続きの指示に書いてほしい）
  - 認証済みのフォロワー数を後で取るかは別に決める（取るのに要る権限は、errors の文をスクリプトが出さないので、ここからは分からない）
- 未確認の項目:
  - 2つにした版（aee7b689db）での1人だけの取得はしていない（指示の「1回だけ」）。値の読み方は e8f60ea4b9 の取得で確かめた形のまま
  - 取り直しを今日（JST）のうちに行うと、【5】の「前回」は空のままになる（今朝の値ではない。経過の「前提との食い違い」）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b179dd8e）: https://github.com/retroeater/mj-logs/tree/main/guide/b179dd8e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b179dd8e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/559e40eb.md
