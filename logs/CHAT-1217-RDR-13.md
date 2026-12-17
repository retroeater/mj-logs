# CHAT-1217-RDR-13

- 着手日時: 2026-12-18
- 対象issue: #304・#568
- ブランチ: work/1217-rdr
- 着手時HEAD: f6ef715e

## 指示

【Claude作成】Claude Code 向け指示：ics・RSS の取得回数を月次に数えて #304 に出し、404 の区分に「.html なし」を足す Chat-Ref: CHAT-1217-RDR-13 マージ: 判断待ちで止まる 貼る時機: CHAT-1217-RDR-12 のマージの後（cloudflare に `scripts/fetch_redirect_counts.py` の 404 の集計が入っていること。入っていなければ何もせず止まる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-rdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1217-rdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。RDR-12 でマージ済みの同名のブランチが残っていれば、その手順のとおりに扱う）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1217-RDR-11 の試し（ics・RSS の取得を同じデータで数えられる）を受けて、`/pro/*/plans.ics` と `/feed.xml` の取得回数を月次の集計に足し、#304 にコメントする。あわせて、#568 の 404 の区分に「今あるページ（`.html` なし）」を足す。
決定（2026-12-17、平野さん）

* ics・RSS の取得回数を毎月数える。出し先は #304。UA の種類ごと（Google カレンダー・Apple のカレンダー・集約サービス・ブラウザ など）の全体の件数で出す
* #568 の 404 の区分に「今あるページ（`.html` なし）」（例 `/resource_dictionary` で `/resource_dictionary.html` がある）を足し、「直せる見込みのある行」に出す。直す（301 を足す）かは件数を見てから別に決める
* この指示のマージは判断待ちで止まる（dry-run の #304 のコメントの見本を見てから決める）
* 以前からの決定（docs/decisions/cloudflare.md の CHAT-1217-RDR-11 の節）: 404 は今ある転送の月次の集計に足す（別のスクリプト・ワークフローは作らない）

前提（チャット側。平野さんの決定ではない）

* RDR-11 の試し（RDR-11 のログ `## 経過`「ics・RSS の取得の試し」と `## 報告`）: 32日の `/pro/*/plans.ics` は 6,110件（ボット以外 6,080件）。`OshiFeed/0.1 (server)` 2,620件、Google カレンダー 1,210件（うち 301 が660件）、Apple のカレンダー（`dataaccessd`）970件、ブラウザ約1,300件。`/feed.xml` は0件（本番は 200）
* チャット側の案（実物に合わせて変えてよい）:
   * 同じスクリプトに3つ目の問い合わせを足す（404 と同じく、失敗しても転送と 404 の分は書き、失敗はコメントに1行出す）
   * 選手ごとには分けない（`/pro/*/plans.ics` は全選手の合計）。UA の種類の分け方は RDR-11 の顔ぶれから決め、分類できなかった UA は「その他」。状態コード（200・304・301 など）の分かれも出す
   * 件数は「登録の人数」ではなく「取りに来ている先が残っているか」を表す（サーバーがまとめて取りに来るものがある）ことを、コメントに1行で書く
   * CSV は 404 と同じく `docs/redirect-counts/` に月ごとに書く（名前は Code が決める）
   * ボットを除く条件は変えない（RDR-11 の報告の見立てのとおり、全体の件数で見る）
* RDR-11 の未確認の項目: Google カレンダーの ics の 301 が http→https か。`clientRequestScheme` で分ければ確かめられる見込み（要確認。この指示で確かめてログに書く）
* #304 は月次の運用チェックの常設 issue で、ANL（#550）の月次のコメントも出る予定（`fetch-hit-counts.yml`、未マージの見込み。要確認）。この指示では `fetch-hit-counts.yml` を変えない

手順

1. ics・RSS の月次の集計。
   * `scripts/fetch_redirect_counts.py` に、前月（JST）の `/pro/*/plans.ics` と `/feed.xml` の件数を UA の種類と状態コードごとに数える問い合わせを足し、CSV に書き、#304 へのコメントの文面を作る。ワークフロー `fetch-redirect-counts.yml` に #304 へコメントする段を足す（今の #568 への段の形に合わせる）
   * テストを足す（UA の分け方・失敗で転送と 404 の分が止まらないこと）。足したテストは、確かめる対象を外すと落ちることを確かめる
   * docs/notes/redirects.md「流入の測り方」と docs/notes/github-actions.md「ワークフローの一覧」の `fetch-redirect-counts.yml` の行に足す（追記先の今の内容を読む）
2. 404 の区分に「今あるページ（`.html` なし）」を足す。 `<パス>.html` がリポジトリにある 404 のパスをこの区分にし、「直せる見込みのある行」に出す。テストを足す
3. dry-run で見本を作る。
   * 作業ブランチで `fetch-redirect-counts.yml` を `dry_run: true`・`month: 2026-11` で手動実行する
   * ログの `## 経過` に、#304 へのコメントの見本（全文）、#568 のコメントの 404 の節（全文）、`.html` なしの区分の行数と件数、Google カレンダーの 301 の `clientRequestScheme` の分かれを書く
   * 転送の 301 の件数と、404 の全体・ボット以外の件数が、足す前の cloudflare のコードの dry-run と同じことを確かめる（`.html` なしの区分へ移った分だけ区分ごとの合計が動くのはよい）

あわせて:

* #304 と #568 に着手中のコメントを書く（本文・状態・ラベルは変えない）

止まる条件

* 貼る時機の前提（cloudflare に RDR-11・12 の 404 の集計が入っている）が満たされない
* 他のセッションが #304 か #568 に着手中のコメントを書いている
* 未マージの work/ ブランチが `scripts/fetch_redirect_counts.py`・`.github/workflows/fetch-redirect-counts.yml`・docs/notes/redirects.md の同じ関数・同じ行・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
* #304 へのコメントに、ワークフローに新しい権限（`issues: write` を持つ job の追加など、今の #568 への段に無いもの）が要る（足さずに止まり、要る権限を報告する）
* dry-run の手動実行が失敗し、1回の直しで通らない
* 転送の 301 の件数、404 の全体・ボット以外の件数が、足す前と変わる（外の API の数なので、食い違ったら同じ実行をもう1回行い、それでも食い違えば止まる）
* 差分が次の外に出る: `scripts/fetch_redirect_counts.py`、`scripts/tests/` の下、`.github/workflows/fetch-redirect-counts.yml`、docs/notes/redirects.md、docs/notes/github-actions.md、docs/logs/、docs/decisions/
* UA の表に人の名前・メールアドレス・トークンらしい文字列が入る（伏せて読めなくなるなら、表を書かずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。ログと決定の記録だけを cloudflare に入れるかは docs/notes/branch-operations.md に従う）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-RDR-13.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-18 01:52 JST）

- `git fetch --prune`。起動時の CLAUDE.md と origin/cloudflare の CLAUDE.md に差なし
- Chat-Ref: `CHAT-1217-RDR-13` を含むコミットは無い（`git log --all --grep`）。`RDR` は既存の識別子（RDR-11・12・14 に続く）
- 貼る時機の前提: origin/cloudflare の `scripts/fetch_redirect_counts.py` に `def not_found_section` がある（RDR-11・12 の 404 の集計が入っている）→ 満たす
- 作業ブランチ: work/1217-rdr は cloudflare にマージ済み（RDR-14）。`git merge --ff-only origin/cloudflare` で f6ef715e に合わせた（Already up to date）
- issue: #304・#568 とも open。#304 の最後のコメントは 2026-12-09、着手中のコメントなし。#568 の最後のコメントはこのセッションの RDR-14 のもの
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で対象のファイルに触れるもの:
  - work/1103-ryo5: docs/notes/github-actions.md の fetch-x-posts の行（別の行）
  - work/1215-anl: docs/notes/github-actions.md の fetch-hit-counts・run-monthly の行（別の行）
  - work/1215-anl-404: `.github/workflows/fetch-redirect-counts.yml` の「取得」の段の `python3 scripts/fetch_redirect_counts.py ...` の行。この指示では、その行を変えず `args=(...)` の行に足した（別の行）
  - 同じ関数・同じ行・同じ節を変えるものは無い → 止まらない
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 手順0: ログの「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致することを確かめた
- ログを先に push（94cd543260）。#304・#568 に着手中のコメント（#304 issuecomment-7813583149、#568 issuecomment-7813583624）

### 足す前の dry-run（基準）

- run 50106908306（work/1217-rdr の 94cd543260。コードは cloudflare の f6ef715e と同じ、ログだけ違う）、`dry_run: true`・`month: 2026-11`、success
- 集計の範囲: UTC 2026-11-15T17:06:27Z 〜 2026-11-30T15:00:00Z（保持期間 32日のため、月の始まりから詰めた。2026-11 は月の後半だけになっている）
- 404: パスの種類 1693、全体 27040 / ボット以外 20050

### 実装（03296892d9）

- `scripts/fetch_redirect_counts.py`
  - ics・RSS: `FEED_TARGETS`（`clientRequestPath_like: "/pro/%/plans.ics"`、`clientRequestPath: "/feed.xml"`）ごとに、`userAgent`・`edgeResponseStatus`・`clientRequestScheme` でまとめた件数を窓ごとに取る（`fetch_feeds`）。UA は `ua_kind` で種類にしてから足す（生の UA は CSV にもコメントにも出さない）。ボットの除外はしない（全体の件数）
  - UA の種類（`UA_KINDS`、上から順に含む文字列で当てる）: Google カレンダー `Google-Calendar`／Apple のカレンダー `dataaccessd`・`CalendarAgent`／集約サービス `OshiFeed`・`Feedly`・`Inoreader`・`Feedbin`・`NewsBlur`／ブラウザ `Mozilla/` で始まる／その他。`簡略化:` の印あり
  - CSV `docs/redirect-counts/<YYYY-MM>-feeds.csv`（列 `target`・`ua_kind`・`status`・`scheme`・`count`）
  - #304 の本文（`feed_text`）: 対象ごとに全体の件数と UA の種類 × 状態コードの表、http で来た件数（うち 301）、人数ではない旨の1行、抜き取りの間隔、上限に届いたときの注記。0件の対象は「取得なし（0件）」
  - 失敗の隔離（`feed_section`）: 例外は1行の本文にし、feeds の CSV は書かない。`main()` で 404 の節の後に呼び、`--feed-comment-out` に書く
  - 404 の区分 `CAT_PAGE_NO_HTML`「今あるページ（`.html` なし）」: 末尾が `/` でも `.html` でもないパスで `<パス>.html` がリポジトリにあり、`.assetsignore` の最上位のフォルダの下でないもの。`SHOWN_CATEGORIES`（直せる見込みのある行）に入れた。コメントの「区分:」の行にも足した
- `scripts/tests/test_fetch_redirect_counts.py`: `FeedUaKindTest`（種類の当て方と順序）、`FeedCountTest`（窓の合算・表・http の行・0件の対象・CSV に生の UA が無い・上限の注記・ics・RSS の失敗で転送と 404 の CSV とコメントが書かれる）、既存の区分のテストと 404 の節のテストに `.html` なしの行を足した
- `.github/workflows/fetch-redirect-counts.yml`: `FEED_ISSUE: '304'`、fetch の出力 `feed-comment`（gzip+base64、#568 と同じ渡し方）、`args=(...)` に `--feed-comment-out`、job comment に「#304 にコメント」の段（#568 の段と同じ形の upsert-issue。権限は job comment の既存の `contents: read`・`issues: write` のまま。新しい job・権限は足していない）
- `python3 -B -m unittest discover -s scripts/tests`: 3442 件 OK（skipped 1）

### 足したテストが対象を外すと落ちることの確認

`scripts/fetch_redirect_counts.py` を1か所ずつ書き換えてテストを回し、元に戻した（`cmp` で一致を確認）。1回目は `.pyc` の取り違えとみられる結果の混ざりがあったため、`python3 -B`・`PYTHONDONTWRITEBYTECODE=1` でやり直した。やり直しの結果:

| 外したもの | 落ちたテスト |
|---|---|
| `.html` なしの分岐 | NotFoundClassifyTest.test_categories、NotFoundCommentTest.test_shows_fixable_rows_and_totals |
| `.html` なしの公開の判定 | test_categories（`/docs/secret`） |
| 表示する区分を `[:4]` に戻す | test_shows_fixable_rows_and_totals |
| ブラウザを先に見る | FeedUaKindTest.test_kinds |
| 人数ではない旨の1行 | FeedCountTest.test_counts_table_and_csv |
| 失敗の隔離（except を別の例外に） | FeedCountTest.test_failure_keeps_redirect_and_not_found |
| 上限の検出 | FeedCountTest.test_limit_is_reported |
| 窓の合算 | test_counts_table_and_csv |
| http の行 | test_counts_table_and_csv |
| CSV に生の UA を混ぜる | test_counts_table_and_csv、test_limit_is_reported |

### dry-run（足した後、month 2026-11）

- run 50107730779（03296892d9）、`dry_run: true`・`month: 2026-11`、fetch・comment とも success。comment の job は `[dry-run] #568 にコメントする`・`[dry-run] #304 にコメントする` を出した（書いていない）
- 集計の範囲: UTC 2026-11-15T17:10:35Z 〜 2026-11-30T15:00:00Z（基準の run と始まりが4分ずれる）
- 基準との比較:
  - 転送の「状態コードごとの件数」「同（ボットらしい UA を除く）」の行: md5 が一致（8dcd7e8d…）。301 の件数は同じ
  - 404: パスの種類 1693、全体 27040 / ボット以外 20050。基準と同じ
  - 区分ごとの合計: `.html` なしの区分が 0 行・0件のため、ほかの区分は基準と同じ（区分の移動なし）
- ics・RSS の件数: `{}`（0件）。`/pro/*/plans.ics` の公開は 2026-12-02（e24a3ec83a「feat: publish a subscribable plans.ics per pro/ player」）、`/feed.xml` は 2026-12-15 のため、11月の範囲に取得は無い。#304 の見本は両方「取得なし」になる

#### #304 へのコメントの見本（全文、month 2026-11、run 50107730779）

````markdown
## ics・RSS の取得回数（2026-11）

集計の範囲: UTC 2026-11-15T17:10:35Z 〜 2026-11-30T15:00:00Z（保持期間のため月の始まり 2026-10-31T15:00:00Z から詰めた）

件数は登録の人数ではなく、取りに来ている先が残っているかを表す（サーバーがまとめて取りに来るものがあり、1件が何人分かは分からない）。

### `/pro/*/plans.ics`（全選手の合計）

取得なし（0件）

### `/feed.xml`

取得なし（0件）

- UA の種類: Google カレンダーは `Google-Calendar`、Apple のカレンダーは `dataaccessd`・`CalendarAgent`、集約サービスは `OshiFeed`・`Feedly`・`Inoreader`・`Feedbin`・`NewsBlur` を含むもの、ブラウザは `Mozilla/` で始まるもの（この順に見る）。どれでもないものはその他
- ボットらしい UA も含めた全体の件数
- 全行は `docs/redirect-counts/2026-11-feeds.csv`
- 件数は抜き取りから推した推定値


---
_[実行ログ](https://github.com/retroeater/mj/actions/runs/50107730779)_
````

#### #568 のコメントの 404 の節（全文、month 2026-11、run 50107730779）

````markdown
### 404 のパス

404 の件数: 全体 27040 / ボットらしい UA を除く 20050（パスの種類 1693）

直せる見込みのある区分の行（ボットらしい UA を除く件数の多い順、上位 30 行）:

| パス | 区分 | 404 の件数 | ボットらしい UA を除く |
|---|---|---|---|
| `/houou/players` | 今あるページ（末尾の `/` なし） | 1410 | 770 |
| `/ouka/players` | 今あるページ（末尾の `/` なし） | 260 | 80 |
| `/jpml_logs.html` | `_redirects` の転送元 | 80 | 60 |
| `/jwrc/players` | 今あるページ（末尾の `/` なし） | 40 | 40 |
| `/houou_ampai_43h1.html` | 過去にあったページ | 40 | 30 |
| `/live/houou` | 今あるページ（末尾の `/` なし） | 20 | 20 |
| `/video_en.html` | 過去にあったページ | 30 | 10 |
| `/houou/ranking/term-plus-rate` | 今あるページ（末尾の `/` なし） | 20 | 10 |
| `/about` | `_redirects` の転送元 | 10 | 10 |
| `/houou/ranking/total` | 今あるページ（末尾の `/` なし） | 10 | 10 |
| `/ouka_league_by_class.html` | 過去にあったページ | 10 | 10 |
| `/rh_paifu.html` | 過去にあったページ | 10 | 10 |
| `/wrotl_players.html` | 過去にあったページ | 10 | 10 |
| `/jwrc/ranking/round-plus-rate` | 今あるページ（末尾の `/` なし） | 20 | 0 |
| `/live/nihon-series` | 今あるページ（末尾の `/` なし） | 20 | 0 |
| `/saikyo/ranking/pass-rate` | 今あるページ（末尾の `/` なし） | 20 | 0 |
| `/tokusho_results.html` | 過去にあったページ | 20 | 0 |
| `/houou/ranking/round-plus-rate` | 今あるページ（末尾の `/` なし） | 10 | 0 |
| `/houou/ranking/total-per-term` | 今あるページ（末尾の `/` なし） | 10 | 0 |
| `/houou_league_by_class.html` | 過去にあったページ | 10 | 0 |
| `/jpml_pro.html` | 過去にあったページ | 10 | 0 |
| `/judan_38.html` | 過去にあったページ | 10 | 0 |
| `/jwrc/ranking/round-high` | 今あるページ（末尾の `/` なし） | 10 | 0 |
| `/live/champions-league/` | `_redirects` の転送元 | 10 | 0 |
| `/live/kouryu` | 今あるページ（末尾の `/` なし） | 10 | 0 |
| `/live/shinjinou` | 今あるページ（末尾の `/` なし） | 10 | 0 |
| `/live/tatsujin` | 今あるページ（末尾の `/` なし） | 10 | 0 |
| `/live/teiou/2/b16.html` | 今あるページ | 10 | 0 |
| `/live/teiou/5/f.html` | 今あるページ | 10 | 0 |
| `/live/wakajishi` | 今あるページ（末尾の `/` なし） | 10 | 0 |

区分ごとの合計:

| 区分 | パスの種類 | 404 の件数 | ボットらしい UA を除く |
|---|---|---|---|
| `_redirects` の転送元 | 3 | 100 | 70 |
| 今あるページ | 2 | 20 | 0 |
| 今あるページ（末尾の `/` なし） | 21 | 1940 | 930 |
| 今あるページ（`.html` なし） | 0 | 0 | 0 |
| 過去にあったページ | 10 | 160 | 70 |
| Worker の経路 | 7 | 180 | 180 |
| 端末が自分で取りに来るもの | 28 | 830 | 780 |
| どれでもない | 1622 | 23810 | 18020 |

- 直せる見込みのある区分の残り 6 行は CSV で見る
- 区分: Worker の経路は `/api/*`・`/jpml_pros.html*`（`workers/*/wrangler.jsonc`）、端末が自分で取りに来るものは `/apple-touch-icon*`・`/.well-known/*`・`/favicon*`、今あるページ（`.html` なし）は `<パス>.html` があるもの、過去にあったページは git の履歴で消えた HTML。区分は集計の月当時でなく、実行時のリポジトリで付ける（月の途中で直したものも転送元・今あるページに入る）
- 全パスは `docs/redirect-counts/2026-11-404.csv`
- 件数は抜き取りから推した推定値（この月の 404 の抜き取りの間隔の平均: 約 12.0 件に1件）
````

#### `.html` なしの区分

- 2026-11（集計の範囲は上のとおり月の後半だけ）: 0 行・0件（ボット以外 0件）

### dry-run（足した後、month 2026-12。表の中身と scheme の分かれを見るため、指示の 2026-11 に加えて行った）

- run 50108427010（03296892d9）、`dry_run: true`・`month: 2026-12`、fetch・comment とも success。範囲は UTC 2026-11-30T15:00:00Z 〜 2026-12-31T15:00:00Z（実際は実行時点の 2026-12-18 までのデータ）
- この run で 404 の問い合わせ（ボットを除かない側）が `HTTP 409: error code: 1001` で失敗し、#568 の本文の 404 の節は「取れなかった」の1行になった。転送の CSV・コメントと ics・RSS は書かれた（失敗の隔離が実物で働いた）。同じ問い合わせは 2026-11 の run 2回では通っており、一時的な失敗とみる（もう一度は試していない）

#### #304 へのコメントの見本（全文、month 2026-12、run 50108427010）

````markdown
## ics・RSS の取得回数（2026-12）

集計の範囲: UTC 2026-11-30T15:00:00Z 〜 2026-12-31T15:00:00Z

件数は登録の人数ではなく、取りに来ている先が残っているかを表す（サーバーがまとめて取りに来るものがあり、1件が何人分かは分からない）。

### `/pro/*/plans.ics`（全選手の合計）

全体 6447 件

| UA の種類 | 件数 | 200 | 301 | 304 |
|---|---|---|---|---|
| Google カレンダー | 1297 | 646 | 651 | 0 |
| Apple のカレンダー | 1286 | 1286 | 0 | 0 |
| 集約サービス | 2674 | 2674 | 0 | 0 |
| ブラウザ | 1187 | 1185 | 0 | 2 |
| その他 | 3 | 3 | 0 | 0 |

http で来たもの 651 件（うち 301 が 651 件）

### `/feed.xml`

全体 12 件

| UA の種類 | 件数 | 200 | 404 |
|---|---|---|---|
| ブラウザ | 7 | 5 | 2 |
| その他 | 5 | 3 | 2 |

- UA の種類: Google カレンダーは `Google-Calendar`、Apple のカレンダーは `dataaccessd`・`CalendarAgent`、集約サービスは `OshiFeed`・`Feedly`・`Inoreader`・`Feedbin`・`NewsBlur` を含むもの、ブラウザは `Mozilla/` で始まるもの（この順に見る）。どれでもないものはその他
- ボットらしい UA も含めた全体の件数
- 全行は `docs/redirect-counts/2026-12-feeds.csv`
- 件数は抜き取りから推した推定値（この月の抜き取りの間隔の平均: 約 1.0 件に1件）
````

#### Google カレンダーの 301 の `clientRequestScheme` の分かれ（2026-12、run 50108427010）

- `/pro/*/plans.ics` の Google カレンダー: 301 は 651件すべて `http`、200 は 646件すべて `https`
- RDR-11 の未確認の項目（Google カレンダーの ics の 301 は http→https か）は、http→https の転送と読める（Google カレンダーが http の URL で登録されたものを取りに来ている）
- 出力の行: `ics・RSS の件数: {"/feed.xml その他 200 https": 3, "/feed.xml その他 404 https": 2, "/feed.xml ブラウザ 200 https": 5, "/feed.xml ブラウザ 404 https": 2, "/pro/*/plans.ics Apple のカレンダー 200 https": 1286, "/pro/*/plans.ics Google カレンダー 200 https": 646, "/pro/*/plans.ics Google カレンダー 301 http": 651, "/pro/*/plans.ics その他 200 https": 3, "/pro/*/plans.ics ブラウザ 200 https": 1185, "/pro/*/plans.ics ブラウザ 304 https": 2, "/pro/*/plans.ics 集約サービス 200 https": 2674}`
- UA の表に出るのは種類の名前だけで、人の名前・メールアドレス・トークンらしい文字列は入らない（生の UA は出さない作り）

### docs（125a00403e）

- docs/notes/redirects.md「流入の測り方」: 「ics・RSS の取得回数（CHAT-1217-RDR-13）」の節を足し、「404 のパスごとの件数」の区分の一覧と #568 のコメントの説明に `.html` なしを足した
- docs/notes/github-actions.md「ワークフローの一覧」の `fetch-redirect-counts.yml` の行に、feeds の CSV と #304 へのコメントを足した（中身は redirects.md を参照）

### 自己レビュー（1回目、新しい文脈のサブエージェント。対象 `git diff origin/cloudflare...HEAD -- scripts .github docs/notes`）

要修正なし、提案4件。

| 指摘 | 扱い |
|---|---|
| 提案: `Mozilla/` で始まるクローラー（Googlebot・GPTBot の UA）と RDR-11 の試しに出た `Mozilla/5.0 (iPhone…) Safari/604.1 mj-internal` が「ブラウザ」に入り、「その他」にも出ないので気づけない | 直した（a6b2757b64）。種類「ボットらしい UA」（`BOT_UA_PATTERNS` の `%` を外した文字列を含む）を UA_KINDS の後・ブラウザの前に置く。件数から除きはしない（ボットを除く条件は変えない） |
| 提案: ワークフローの「#304 にコメント」が「#568 にコメント」の段の失敗で飛ばされる | 直した（a6b2757b64）。`if: ${{ !cancelled() }}`（`regenerate-saikyo.yml` と同じ書き方。権限は変えない） |
| 提案: feeds の問い合わせに `orderBy` が無く、上限の扱いが docs に無い | 直した（a6b2757b64）。`orderBy: [count_DESC]` と redirects.md の「上限」の1行。CSV には上限の印を書かない（コメントにだけ出す、と docs に書いた） |
| 提案: 問い合わせの条件（`clientRequestPath_like` など）と UA の先頭一致を確かめるテストが無い | 直した（a6b2757b64）。query を集めて条件・ボットを除かないことを確かめ、`Foo Mozilla/5.0` が「その他」になる例を足した |

a6b2757b64 の変異の確認（`python3 -B`）: ボットの種類を外す → test_kinds、先頭一致を「含む」に → test_kinds、ics の条件を変える → test_counts_table_and_csv、問い合わせにボットの除外を足す → test_counts_table_and_csv。どれも落ちた。全件 `unittest discover`: OK（skipped 1）

### 自己レビュー（2回目、対象 a6b2757b64 のみ）

要修正なし、提案1件。

| 指摘 | 扱い |
|---|---|
| 提案: テストが a6b2757b64 の一部しか押さえていない（`orderBy` を消しても、ボットの判定を UA_KINDS より前に移しても、`UA_KIND_ORDER` から `UA_BOT` を外しても通る。最後のものは本番でボットらしい UA が1件来ると `write_feed_csv` が ValueError になり、#304 が毎月「取れなかった」になる） | 直した（552a2713ac、テストだけ）。FeedCountTest の応答に `mj-internal` の UA を入れて表・CSV に「ボットらしい UA」の行が出ること、`orderBy: [count_DESC]`、`Feedly/1.0 (compatible; Bot)` が集約サービスになることを確かめる。変異の確認: `orderBy` を消す → test_counts_table_and_csv、ボットを先に見る → test_kinds、UA_KIND_ORDER からボットを外す → test_counts_table_and_csv（ERROR）。どれも落ちた |
| 補足: 末尾の「ボットらしい UA も含めた全体の件数」の行が、表の「ボットらしい UA」の行と少し重なって見える（直さなくてよい） | 意図どおり（件数は全体で見る旨の行として残す。文言はマージの判断のときに見てもらう） |

2回目のレビューの後の直し（552a2713ac）はテストだけで、レビューを受けていない（`## 報告` の「判断が必要なこと」に書いた）

### dry-run のやり直し（a6b2757b64 以降）

- 同時に3つ起動したところ、ワークフローの `concurrency`（`cancel-in-progress: false`）で待ちが1つに限られ、work/1217-rdr の 2026-12 の run 50109715055 は cancelled になった（後から積んだ cloudflare の run に置き換わった）。起動し直した
- 2026-11 の比較（保持期間の境目が実行時刻で動くため、cloudflare の基準を同じ時間帯にもう1回とった）:

| run | ブランチ・コミット | 範囲の始まり（UTC） | 転送の件数の行の md5 | 404 全体 / ボット以外 / パスの種類 |
|---|---|---|---|---|
| 50106908306 | work/1217-rdr 94cd543260（cloudflare のコードと同じ） | 2026-11-15T17:06:27Z | 8dcd7e8d… | 27040 / 20050 / 1693 |
| 50107730779 | work/1217-rdr 03296892d9 | 17:10:35Z | 8dcd7e8d… | 27040 / 20050 / 1693 |
| 50109700368 | work/1217-rdr 69c6d1b057（a6b2757b64 を含む） | 17:19:01Z | 8dcd7e8d… | 27030 / 20040 / 1693 |
| 50109728950 | cloudflare 2c212c7a67（スクリプト・ワークフローは f6ef715e と同じ。`git diff --stat` で確認） | 17:21:03Z | 8dcd7e8d… | 27030 / 20040 / 1693 |
| 50110678624 | work/1217-rdr 552a2713ac（HEAD） | 17:25:59Z | 8dcd7e8d… | 27030 / 20040 / 1693 |

- 転送の 301 の件数はすべての run で同じ。404 は、範囲の始まりが 17:10 から 17:19 に進んだところで全体・ボット以外とも 10件減った（抜き取りの1件ぶん。月の始まりが保持期間で詰められているため）。同じ時間帯の cloudflare の基準（50109728950）と HEAD（50110678624）は同じ値で、コードの変更による差は無い
- HEAD の 2026-11 の run 50110678624: fetch・comment とも success。ics・RSS は `{}`（0件）

#### #304 へのコメントの見本（全文、month 2026-12、run 50110665287、HEAD 552a2713ac。最新の見本）

````markdown
## ics・RSS の取得回数（2026-12）

集計の範囲: UTC 2026-11-30T15:00:00Z 〜 2026-12-31T15:00:00Z

件数は登録の人数ではなく、取りに来ている先が残っているかを表す（サーバーがまとめて取りに来るものがあり、1件が何人分かは分からない）。

### `/pro/*/plans.ics`（全選手の合計）

全体 6452 件

| UA の種類 | 件数 | 200 | 301 | 304 |
|---|---|---|---|---|
| Google カレンダー | 1298 | 646 | 652 | 0 |
| Apple のカレンダー | 1286 | 1286 | 0 | 0 |
| 集約サービス | 2678 | 2678 | 0 | 0 |
| ボットらしい UA | 11 | 11 | 0 | 0 |
| ブラウザ | 1178 | 1176 | 0 | 2 |
| その他 | 1 | 1 | 0 | 0 |

http で来たもの 652 件（うち 301 が 652 件）

### `/feed.xml`

全体 12 件

| UA の種類 | 件数 | 200 | 404 |
|---|---|---|---|
| ボットらしい UA | 7 | 5 | 2 |
| ブラウザ | 5 | 3 | 2 |

- UA の種類: Google カレンダーは `Google-Calendar`、Apple のカレンダーは `dataaccessd`・`CalendarAgent`、集約サービスは `OshiFeed`・`Feedly`・`Inoreader`・`Feedbin`・`NewsBlur` を含むもの、ボットらしい UAは転送・404 でボットとして除く文字列を含むもの、ブラウザは `Mozilla/` で始まるもの（この順に見る）。どれでもないものはその他
- ボットらしい UA も含めた全体の件数
- 全行は `docs/redirect-counts/2026-12-feeds.csv`
- 件数は抜き取りから推した推定値（この月の抜き取りの間隔の平均: 約 1.0 件に1件）
````

- この run では 404 の問い合わせも通った（2026-12: 404 全体 32738 / ボット以外 21341、パスの種類 6197）
- `.html` なしの区分: 2026-12（12-01〜実行時点）で 3 パス・7件（ボット以外 0件）。ボット以外が0件のため上位30行には出ていない（パスは CSV で見る）
- Google カレンダーの 301: 652件すべて `http`（200 の 646件は `https`）。前の run（50108427010）と同じ分かれ
- 「ボットらしい UA」は ics 11件・RSS 7件（前の run 50108427010 では「ブラウザ」「その他」に入っていた。run の時刻が違うため、ほかの行も数件ずつ動いており、移った件数は厳密には比べられない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1218-RDR-15
- ブランチ: work/1217-rdr
- ログ: https://github.com/retroeater/mj/blob/work/1217-rdr/docs/logs/CHAT-1217-RDR-13.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-rdr
- 確認用URL: なし（ページ・配信設定は変えていない。月次の集計のスクリプトとワークフローだけ。確認は dry-run の手動実行で行った）
- マージ: 未（平野さんの判断待ち。未マージのコードが残るので、ログと決定も cloudflare へ入れていない）
- issue: #304・#568
- 判断が必要なこと:
  - **マージの可否**: #304 へのコメントの見本は `## 経過` にある。
    - month 2026-11（指示どおり。ics の公開は 2026-12-02、RSS は 2026-12-15 なので、両方「取得なし」）
    - month 2026-12（中身を見るために足した。最新は run 50110665287）
    - 2026-12 の `/pro/*/plans.ics` は全体 6,452件。内訳は次のとおり。
      - Google カレンダー 1,298（うち 301 が 652）
      - Apple のカレンダー 1,286
      - 集約サービス 2,678
      - ボットらしい UA 11
      - ブラウザ 1,178
      - その他 1
    - `/feed.xml` は12件。
    - 転送の 301 の件数と、404 の全体・ボット以外の件数は、同じ時間帯の cloudflare の dry-run と同じだった。
    - マージ後の初回の予約実行は 2027-01-01 02:00 JST（run-monthly.yml）。2026-12 分が #304 に初めて出る。
  - **UA の種類を1つ足した**: 自己レビュー1回目の提案を受けて「ボットらしい UA」を足した。
    - 対象は、転送・404 でボットとして除く文字列を含む UA。`Mozilla/` で始まるクローラーや `mj-internal` の巡回がブラウザに入らないようにするため。
    - 件数から除きはしない。決定の例（Google カレンダー・Apple・集約サービス・ブラウザ「など」）の範囲と考えた。要らなければ外す。
  - **レビューを受けていない直し**: 2回目の自己レビューの後に、テストだけの直しを入れた（552a2713ac）。ボットらしい UA の行・判定の順序・`orderBy` を確かめるテストを足した。
  - **「今あるページ（`.html` なし）」は件数が少ない**: 2026-11 の後半は0件だった。2026-12 は実行時点まで3パス・7件で、ボット以外は0件。301 を足すかの判断の材料としては、今のところ小さい。
- 未確認の項目:
  - #304 へのコメントの本番の初回は 2027-01-01 02:00 JST の run-monthly の run。#304 に「ics・RSS の取得回数（2026-12）」が出るかを見る（マージした場合）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 87c8bded）: https://github.com/retroeater/mj-logs/tree/main/guide/87c8bded

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/87c8bded/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/87c8bded/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/87c8bded/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/87c8bded/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/87c8bded/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/87c8bded/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/702e871a.md
