# CHAT-1217-RDR-11

- 着手日時: 2026-12-17
- 対象issue: #568
- ブランチ: work/1217-rdr
- 着手時HEAD: a4b2878d

## 指示

【Claude作成】Claude Code 向け指示：404 のパス別の件数を月次の転送の集計に足し、旧ページ1つの 301 とアイコンを足し、ics・RSS の取得を1回だけ試して数える
Chat-Ref: CHAT-1217-RDR-11
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-rdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1217-rdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-ANL-04 の調べ（404 をパスごとに数えられる）を受けて、404 のパス別の件数を月次の転送の集計（`fetch-redirect-counts.yml`、#568）に足す。あわせて、そこで見つかった旧ページ1つに 301 を足し、iOS が探しに来るアイコンを置き、ics・RSS の取得回数を同じデータで数えられるかを1回だけ試す。

### 決定（2026-12-17、平野さん）
- 404 のパス別の件数は、今ある転送の月次の集計に足す（`scripts/fetch_redirect_counts.py`・`.github/workflows/fetch-redirect-counts.yml`。別のスクリプト・ワークフローは作らない）
- 404 の CSV には、毎月すべてのパスを書く（上位で切らない）
- #568 の月次のコメントには、直せる見込みのある区分の行だけを出し、残りは区分ごとの合計1行にまとめる
- ics（`/pro/*/plans.ics`）と RSS（`/feed.xml`）の取得回数は、まず1回だけ試してから、作るか・どこ（#568 か #304）に出すかを決める（この指示では試すだけ）
- `/jpml_logs.html` に `/log/` への 301 を足す
- `/apple-touch-icon-precomposed.png` は、今のアイコンと同じ画像をサイトの直下に置く（転送にはしない）
- CHAT-1215-ANL-04 の試しのコードが残る作業ブランチ `work/1215-anl-404` は、この指示で参考にし、この指示のマージの後に消してよい
- この指示のマージは判断待ちで止まる（dry-run のコメントの見本を見てから決める）
- 以前からの決定（docs/decisions/cloudflare.md「2026-12-15（CHAT-1215-ANL-04）」）: 404 は Cloudflare の側のデータで数え、新しく計測を足さない。クエリ文字列は扱わない（パスだけ）

### 前提（チャット側。平野さんの決定ではない）
- 背景: ANL（#550）のチャットから、ANL-04 の結果と ics・RSS の案が RDR に渡された（ANL では `fetch_redirect_counts.py`・`fetch-redirect-counts.yml` を変えていない）。ANL-04 の報告は https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-ANL-04.md の「## 報告」と「### 結果」
- チャット側の判断（失敗が広がらないように）: 404 の取得が失敗しても、転送の CSV とコメントはこれまでどおり書く。404 の失敗はコメントに1行で出す
- #568 のコメントの区分（チャット側の案。実物に合わせて変えてよい）:
  - 出す区分: (a) `_redirects` の転送元、(b) 今あるページ（末尾の `/` が無いもの〈`<パス>/index.html` がある〉を含む）、(c) 過去にあったページ（git の履歴に一度でもあったパス）。行が多い月は件数〈ボット以外〉の多い順に上位 30 行で切る
  - 合計1行にまとめる区分: Worker の経路（`ryoei.pro/api/*` の `mj-ask`、`ryoei.pro/jpml_pros.html*` の `pros-redirect`。経路は各 `workers/*/wrangler.jsonc` で確かめる）、端末が自分で取りに来るもの（`/apple-touch-icon*`・`/.well-known/*`・`/favicon*` など）、どれでもない
  - (c) の作り方（毎回 git の履歴を読む・一覧のファイルを持つ など）は Code が選ぶ。ワークフローの checkout の深さを変えるなら、所要時間の増え方をログに書く
- ANL-04 の実測（2026-12-16、run 49670882317）: `settings` は `notOlderThan`・`maxDuration` とも 2,764,800 秒（32日）。docs/notes/redirects.md「実測」は 2026-10-15 の 31日・30日のまま（要確認。直すのはこの指示）
- ANL-04 で、抜き取りの間隔の平均（`avg { sampleInterval }`）を出すこと、Worker の経路の行を分けることが、作るときの課題として挙がっている
- アイコン: リポジトリの直下に `apple-touch-icon.png`（180×180、RGB の不透明版。docs/notes/site-findings.md「favicon・apple-touch-icon の扱い」）があり、`_headers` に `/apple-touch-icon.png` の `max-age=86400` の行がある（チャット側が cloudflare の a4b2878 で確かめた）。`/apple-touch-icon-precomposed.png` は無い。`-240x240` の付いた名前は置かない（チャット側の案）
- `/jpml_logs.html` は 5d51cd2eb1「removed unused pages」で消した旧ページ（ANL-04 の報告）。`_redirects` には今 `/log  /log/  301` と `/log/  /log/index.html  200` の行がある（a4b2878 で確かめた）
- ics・RSS の数の読み方（チャット側の見込み。未確認）: Google カレンダーや Feedly などは自分のサーバーがまとめて取りに来るので、回数は登録の人数でなく「登録が残っているか」を表す。Apple のカレンダーは端末ごとに来る。今のボットを除く条件（`BOT_UA_PATTERNS`）がこうした取得を落とすかは確かめていない。`/feed.xml` が本番で公開済みかも要確認

## 手順
1. **404 のパス別の件数を月次の集計に足す。**
   - 着手前に、`work/1215-anl-404` の `scripts/probe_404_paths.py` と、同じブランチの `fetch-redirect-counts.yml` の差し替え（c50af3c3c7）を読む（cloudflare には入れない。参考にするだけ）
   - `fetch_redirect_counts.py` に、前月（JST）の 404 を `clientRequestPath` ごとに数える問い合わせを足し（全体とボット以外。期間の詰め・分け方・ボットの除外は今の転送の集計と同じ）、`docs/redirect-counts/<YYYY-MM>-404.csv`（列 `path`・`count`・`count_non_bot`、全パス）に書く。種類が `maxPageSize` に届いたら、CSV とコメントにその旨を出す
   - #568 のコメントに、上の「前提」の区分で 404 の節を足す（抜き取りの間隔の平均も出す）。四半期は月ごとの CSV 3つを足して見る形のまま
   - テストを足す（区分の付け方・404 の失敗で転送の分が止まらないこと・CSV の列）。足したテストは、確かめる対象を外すと落ちることを確かめる
   - docs/notes/redirects.md の「流入の測り方」に 404 の節を足し、「実測」に 2026-12-16 の値（32日・32日、run 49670882317）を足す（古い値は日付つきで残す）
   - 作業ブランチで `fetch-redirect-counts.yml` を `workflow_dispatch` の `dry_run: true`・`month: 2026-11` で手動実行する（2026-11 は保持期間で一部が欠ける。範囲はコメントに出るとおり）。ログの `## 経過` に、dry-run が出した #568 のコメントの文面（404 の節を含む全文）、404 の CSV の行数、区分ごとの件数の合計を書く。CSV の全行はログに書かない
2. **旧ページの 301 とアイコン。**
   - `_redirects` に `/jpml_logs.html  /log/  301` を足し、docs/notes/redirects.md の「棚卸しの対象」の表に同じ行を足す（「入れた日」は仮に今日の日付で書き、マージの指示でマージの日に直す。issue は #568）。`scripts/tests/test_redirects_inventory.py` が通ることを確かめる
   - `apple-touch-icon.png` と同じ中身の `apple-touch-icon-precomposed.png` を直下に置き、`_headers` に `/apple-touch-icon.png` と同じ Cache-Control の行を足す。docs/notes/site-findings.md の「favicon・apple-touch-icon の扱い」に1行足す（置いた理由: ANL-04 で32日に850件の 404）
3. **ics・RSS の取得を1回だけ試す（コードは残さない）。**
   - 手順1と同じデータセットで、直近32日の `/pro/*/plans.ics`（全選手をまとめた合計。選手ごとには分けない）と `/feed.xml` の件数を、状態コードと User-Agent ごとに、全体とボット以外の両方で数える。試し方は ANL-04 と同じく作業ブランチで一時的に段を差し替えてよいが、試しの後に戻し、試しのスクリプト・差し替えをこの指示の差分に残さない
   - ログの `## 経過` に、UA ごとの件数の表（上位20行程度、UA の文字列そのままでよいが、メールアドレスやトークンらしい文字列が入っていれば伏せる）と、Google カレンダー・Apple のカレンダー・フィードリーダーらしい UA がボット以外に残るか落ちるかを書く。`/feed.xml` が本番で 200 を返しているかも書く
   - 報告の「判断が必要なこと」に、作るか・出し先（#568 か #304）・ボットを除く条件を変えるか、の判断材料を書く

あわせて:
- #568 に着手中のコメントを書く（本文・状態・ラベルは変えない）
- CHAT-1215-ANL-04 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1217-RDR-11` を足す（mj の docs/logs/CHAT-1215-ANL-04.md。cloudflare に入っている版を直す）
- `work/1215-anl-404` は消さない（マージの後に平野さんが消す）

## 止まる条件
- 前提に書いた事実（`apple-touch-icon.png` の有無・`_redirects` の `/log` の行・`settings` の値）が実物と食い違う
- 同じ論点（404 のパス別の集計、`/jpml_logs.html`、apple-touch-icon）の open issue があり、他のセッションが着手中のコメントを書いている
- 未マージの work/ ブランチが `scripts/fetch_redirect_counts.py`・`.github/workflows/fetch-redirect-counts.yml`・`_redirects`・`_headers`・docs/notes/redirects.md の同じ関数・同じ行・同じ節を変えている（`work/1215-anl-404` は除く。同じファイルの別の箇所の変更では止まらず、ログに書く。`git branch -r --no-merged origin/cloudflare` で確かめる）
- dry-run の手動実行が失敗し、1回の直しで通らない（コメントの見本が出ないまま報告しない）
- 404 の問い合わせを足したことで、転送の件数（2026-11 の 301 の行）が足す前と変わる（同じ月を足す前のコードでも dry-run して比べる。外の API の数なので、食い違ったら同じ実行をもう1回行い、それでも食い違えば止まる）
- 差分が次の外に出る: `scripts/fetch_redirect_counts.py`、`scripts/tests/` の下、`.github/workflows/fetch-redirect-counts.yml`、`_redirects`、`_headers`、`apple-touch-icon-precomposed.png`、docs/notes/redirects.md、docs/notes/site-findings.md、docs/logs/、docs/decisions/
- ics・RSS の試しで、UA ごとの表に人の名前・メールアドレス・トークンらしい文字列が多く、伏せると表が読めなくなる（表を書かずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。ログと決定の記録だけを cloudflare に入れるかは docs/notes/branch-operations.md に従う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-RDR-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-17）

- 0: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- Chat-Ref の重複: `git log --all --grep="CHAT-1217-RDR-11"` は0件。RDR は既存の系列（RDR-01〜10）で、この指示は最初の指示ではない
- CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件（起動時の版で読んだ）
- 作業ブランチ: `origin/work/1217-rdr`・ローカルとも無し → `git checkout -b work/1217-rdr origin/cloudflare`（a4b2878d）
- #568: open。最後のコメントは CHAT-1214-SNU-13 の完了報告で、他セッションの着手中は無い
- 同じ論点の open issue: 「404」「jpml_logs」「apple-touch-icon」「precomposed」で検索。404 のパス別の集計・`/jpml_logs.html` を主題にした issue は無い。#202（apple-touch-icon を全ページへ展開するか）は最後の更新が 2026-10-08 で着手中のコメントは無い。#550（ANL）は CHAT-1217-ANL-05 が判断待ちで止まっている（work/1215-anl。`fetch_hit_counts.py`・`fetch-hit-counts.yml`・`run-monthly.yml` を変えるが、この指示の対象のファイルは変えていない）
- 未マージの work/ ブランチ（13本）で、対象のファイル（`scripts/fetch_redirect_counts.py`・`fetch-redirect-counts.yml`・`_redirects`・`_headers`・docs/notes/redirects.md・site-findings.md・テスト）を変えているのは `work/1215-anl-404` だけ（除外の対象）
- 前提の事実: `apple-touch-icon.png`（180×180・RGB）と `_headers` の `/apple-touch-icon.png` の `max-age=86400` の行、`/apple-touch-icon-precomposed.png` が無いこと、`_redirects` の `/log  /log/  301`・`/log/  /log/index.html  200` は実物と一致。`settings` の値は下の基準の run で 32日・32日と一致
- 参考: `work/1215-anl-404` の `scripts/probe_404_paths.py` と c50af3c3c7（「取得」の段を試しのスクリプトに差し替え）を読んだ。問い合わせの形（`edgeResponseStatus: 404`・`orderBy: [count_DESC]`・`limit` は `maxPageSize`）とボットの除外の作りを引き継いだ

### 足す前のコードの dry-run（基準）

run 49976577875（work/1217-rdr、HEAD 6411802982 = cloudflare と同じコード、`dry_run: true`・`month: 2026-11`）。success。

- `settings`: `{"enabled": true, "notOlderThan": 2764800, "maxDuration": 2764800, "maxPageSize": 10000}`
- 集計の範囲: UTC 2026-11-15T04:44:32Z 〜 2026-11-30T15:00:00Z（保持期間のため 2026-10-31T15:00:00Z から詰めた）、1回
- fetch の job の checkout の段: 8秒（04:33:24〜04:33:32）

### 実装

- `scripts/fetch_redirect_counts.py`: ボットの除外の条件を `bot_filter_clause()` に切り出し（転送の問い合わせの文字列は変わらない）、404 の問い合わせ `not_found_query()`・`fetch_not_found()`、区分 `classify()`、CSV `write_not_found_csv()`、コメントの節 `not_found_text()`、失敗の1行 `not_found_failure_text()`、まとめ `not_found_section()`（例外を受けて1行の節を返す）を足した。`main()` は転送のコメントの後ろに 404 の節を足すだけで、転送の取得・CSV は前のまま先に行う
- 区分の (c) 過去にあったページは、毎回 `git log --no-renames --diff-filter=D --name-only -- '*.html'` で読む（一覧のファイルは持たない。手元で約1秒、776件）。浅いクローン（`git rev-parse --is-shallow-repository`）なら判定せず、コメントにその旨を出す
- 今あるページは `git ls-files -- '*.html'` に当たる HTML。`.assetsignore` の最上位の名前（docs・scripts・workers など）の下は今あるページ・過去にあったページにしない（上限と次の一手を `unpublished_roots()` の docstring に `簡略化:` で書いた）
- ワークフロー: fetch の job の checkout に `fetch-depth: 0` を足した。`filter: blob:none`（check-assets.yml の形）は使わない: commit-push の `pull --rebase` が資格情報の無いまま（`persist-credentials: false`）中身を取りに行く恐れがあるため
- テスト（`scripts/tests/test_fetch_redirect_counts.py` に11本）: 区分の付け方・履歴が無いとき・実物の Worker のルートと `_redirects`・窓の足し方と上限の検出・CSV の列と上限の印・コメントの行の絞りと順・上位30行の切り・404 の失敗で転送の CSV とコメントが書かれること（`main()` を偽の API で回す）
- 外すと落ちるかの確かめ（10通り、すべて FAILED になり、戻して OK）: try/except を外す・公開しないフォルダの除外を外す・過去のページを外す・末尾 `/` なしの区別を外す・200 を転送元に入れる・CSV の列名を変える・上限の印を外す・出す区分の絞りを外す・Worker の区分を外す・`main()` で 404 の節を足さない
- `python3 -m unittest discover -s scripts/tests`: 3435本 OK（skipped 1）
- `_redirects` に `/jpml_logs.html  /log/  301`（`/resource_logs.html` の次）、docs/notes/redirects.md「棚卸しの対象」に同じ行（入れた日 2026-12-17〈仮〉、issue #568）。`test_redirects_inventory.py` は通り、一覧の行を消すと落ちることを確かめた
- `apple-touch-icon-precomposed.png`（`apple-touch-icon.png` の写し、`cmp` で同一）と `_headers` の同じ Cache-Control の行、site-findings.md に1行
- docs/notes/redirects.md: 「流入の測り方」に「404 のパスごとの件数」の節、「実測」に 2026-12-16 の値の節（2026-10-15 の節は残し、今の値への参照を足した）
- コミット: 404 の集計（ワークフロー・スクリプト・テスト・redirects.md）と、301・アイコン（`_redirects`・`_headers`・アイコン・site-findings.md）の2つ。`/jpml_logs.html` の一覧の行は redirects.md と一緒に1つ目のコミットに入った


### 足した後のコードの dry-run（手順1）

run 49977284642（work/1217-rdr、HEAD a7460f1fe4、`dry_run: true`・`month: 2026-11`）。fetch・comment の job とも success（dry-run なので #568 には書いていない）。

- `settings`: 32日・32日・`maxPageSize` 10,000（基準と同じ。前提と一致）
- 集計の範囲: UTC 2026-11-15T04:49:57Z 〜 2026-11-30T15:00:00Z（基準の run から5分あと）。2026-11 は保持期間で 11-15 より前が欠ける
- **転送の件数（301 の行）は足す前と同じ。** ログの「状態コードごとの件数」「同（ボットらしい UA を除く）」の JSON を `diff` した。違いは、一覧に足した `/jpml_logs.html` の行（404 が 80・ボット以外 60）が対象のパスに加わったことだけで、既存のパスの 301 の件数は全部一致（止まる条件に当たらない）
- 所要時間: fetch の job の checkout の段が 8秒 → 27秒（`fetch-depth: 0` で +19秒）。「取得」の段は 2秒 → 4秒
- 404 の CSV（`2026-11-404.csv`。dry-run なのでコミットはしていない）: 1,695 パス（ヘッダを入れて 1,696 行）。上限 10,000 種類には届いていない
- 区分ごとの合計は下のコメントの「区分ごとの合計」の表のとおり（`_redirects` の転送元 3 パス・100件〈ボット以外 70〉、今あるページ 2・20〈0〉、末尾の `/` なし 21・1,940〈930〉、過去にあったページ 10・160〈70〉、Worker の経路 7・180〈180〉、端末が自分で取りに来るもの 28・840〈790〉、どれでもない 1,624・23,920〈18,090〉）
- 読み方: `/jpml_logs.html` が「`_redirects` の転送元」に入るのは、作業ブランチの `_redirects` にもう行があるため（本番ではまだ 404）。`/about` も同じく 2026-11 の時点では未公開だった。「今あるページ」の2行（`/live/teiou/2/b16.html`・`/live/teiou/5/f.html`）は、11月には無く今はあるページと見られる

dry-run が出した #568 のコメントの文面（全文）:

````markdown
## 転送の件数 2026-11（JST）

集計の範囲: UTC 2026-11-15T04:49:57Z 〜 2026-11-30T15:00:00Z（保持期間のため月の始まり 2026-10-31T15:00:00Z から詰めた）（`httpRequestsAdaptiveGroups`、状態コード 301）

| 転送元 | 301 の件数 | ボットらしい UA を除く | 直近3か月の合計 | 同（ボットらしい UA を除く） | 判定できる日 |
|---|---|---|---|---|---|
| `/resource_books.html` | 0 | 0 | 0 | 0 | 2026-12-06 |
| `/resource_calendar.html` | 10 | 10 | 10 | 10 | 2026-12-06 |
| `/saikyo_results.html` | 210 | 10 | 472 | 41 | 2026-12-20 |
| `/jpml_titles.html` | 570 | 20 | 1332 | 350 | 2026-12-29 |
| `/video_wayhome.html` | 40 | 0 | 70 | 10 | 2027-01-11 |
| `/video_mtsuku.html` | 10 | 0 | 40 | 10 | 2027-01-13 |
| `/video_live.html` | 3590 | 980 | 3590 | 980 | 2027-02-02 |
| `/jpml_test.html` | 10 | 10 | 30 | 30 | 2027-01-17 |
| `/tanilog.html` | 30 | 30 | 79 | 76 | 2026-12-06 |
| `/resource_logs.html` | 10 | 0 | 10 | 0 | 2027-02-02 |
| `/jpml_logs.html` | 0 | 0 | 0 | 0 | 2027-03-17 |
| `/houou/ranking/` | 0 | 0 | 13 | 13 | 2027-01-12 |
| `/ouka/ranking/` | 0 | 0 | 0 | 0 | 2027-01-16 |
| `/jwrc/ranking/` | 0 | 0 | 10 | 10 | 2027-01-16 |
| `/wrcr/ranking/` | 0 | 0 | 0 | 0 | 2027-01-17 |
| `/saikyo/ranking/` | 0 | 0 | 0 | 0 | 2027-01-21 |
| `/saikyo/ranking/qualifier-win/` | 0 | 0 | 20 | 20 | 2027-01-25 |
| `/saikyo/ranking/qualifier-final/` | 0 | 0 | 0 | 0 | 2027-01-25 |
| `/saikyo/ranking/qualifier-pass/` | 0 | 0 | 0 | 0 | 2027-01-25 |
| `/houou_ranking.html` | 100 | 10 | 151 | 51 | 2027-01-14 |
| `/houou_leagues.html` | 750 | 10 | 1197 | 270 | 2027-01-14 |
| `/houou_race.html` | 10 | 0 | 42 | 32 | 2027-01-14 |
| `/houou_results.html` | 990 | 130 | 1502 | 486 | 2027-01-14 |
| `/ouka_ranking.html` | 10 | 0 | 24 | 0 | 2027-01-17 |
| `/ouka_leagues.html` | 1270 | 0 | 2255 | 190 | 2027-01-17 |
| `/ouka_results.html` | 2440 | 50 | 3588 | 170 | 2027-01-17 |
| `/wrc_ranking.html` | 10 | 0 | 10 | 0 | 2027-01-17 |
| `/wrc_results.html` | 10 | 0 | 22 | 0 | 2027-01-17 |
| `/saikyo/2011.html` | 10 | 0 | 20 | 0 | 2027-01-14 |
| `/saikyo/2012.html` | 20 | 0 | 30 | 0 | 2027-01-14 |
| `/saikyo/2013.html` | 20 | 0 | 20 | 0 | 2027-01-14 |
| `/saikyo/2014.html` | 20 | 0 | 21 | 0 | 2027-01-14 |
| `/saikyo/2015.html` | 0 | 0 | 0 | 0 | 2027-01-14 |
| `/saikyo/2016.html` | 20 | 0 | 30 | 0 | 2027-01-14 |
| `/saikyo/2017.html` | 10 | 0 | 30 | 0 | 2027-01-14 |
| `/saikyo/2018.html` | 10 | 0 | 10 | 0 | 2027-01-14 |
| `/saikyo/2019.html` | 0 | 0 | 20 | 0 | 2027-01-14 |
| `/saikyo/2020.html` | 30 | 0 | 51 | 0 | 2027-01-14 |
| `/saikyo/2021.html` | 0 | 0 | 11 | 0 | 2027-01-14 |
| `/saikyo/2022.html` | 20 | 0 | 32 | 0 | 2027-01-14 |
| `/saikyo/2023.html` | 10 | 0 | 10 | 0 | 2027-01-14 |
| `/saikyo/2024.html` | 10 | 0 | 41 | 20 | 2027-01-14 |
| `/saikyo/2025.html` | 10 | 0 | 31 | 10 | 2027-01-14 |
| `/saikyo/2026.html` | 30 | 0 | 111 | 30 | 2027-01-14 |
| `/jpml_pros.html` | 0 | 0 | 0 | 0 | 2027-03-05 |
| `/top/` | 0 | 0 | 0 | 0 | 2027-03-09 |
| `/top` | 0 | 0 | 0 | 0 | 2027-03-09 |

- 判定できる日: 「入れた日」（`docs/notes/redirects.md`）の90日後。この日より前の棚卸しでは判定せず、次へ回す
- 削除の基準と棚卸しの手順: `docs/notes/redirects.md`「棚卸しの手順」
- 状態コードごとの全件は `docs/redirect-counts/2026-11.csv`
- 件数は Cloudflare の抜き取り（adaptive sampling）から推した推定値。数十件以下は誤差が大きい（この月の抜き取りの間隔の平均: 約 10.0 件に1件）

### 404 のパス

404 の件数: 全体 27160 / ボットらしい UA を除く 20130（パスの種類 1695）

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
| 過去にあったページ | 10 | 160 | 70 |
| Worker の経路 | 7 | 180 | 180 |
| 端末が自分で取りに来るもの | 28 | 840 | 790 |
| どれでもない | 1624 | 23920 | 18090 |

- 直せる見込みのある区分の残り 6 行は CSV で見る
- 区分: Worker の経路は `/api/*`・`/jpml_pros.html*`（`workers/*/wrangler.jsonc`）、端末が自分で取りに来るものは `/apple-touch-icon*`・`/.well-known/*`・`/favicon*`、過去にあったページは git の履歴で消えた HTML
- 全パスは `docs/redirect-counts/2026-11-404.csv`
- 件数は抜き取りから推した推定値（この月の 404 の抜き取りの間隔の平均: 約 12.0 件に1件）
````


### ics・RSS の取得の試し（手順3）

- 試し方: `scripts/probe_feed_ics.py`（`fetch_redirect_counts.py` の settings の読み・期間の詰め・`bot_filter_clause()` をそのまま使い、`clientRequestPath_like: "/pro/%/plans.ics"` と `clientRequestPath: "/feed.xml"` を `edgeResponseStatus`・`userAgent` でまとめる）を足し、「取得」の段をそれに差し替えたコミット 7ef53f6562 を push して、run 49977669822（`dry_run: true`）で回した。その後 48e503017f で戻した（`git diff origin/cloudflare...HEAD` に試しのスクリプト・段の差し替えは無い）
  - 戻すとき `git revert` に `-q` を付けて失敗し、続けた `git commit --amend` が試しのコミットの件名を書き換えた（ローカルだけ。push は non-fast-forward で拒否された）。中身が同じことを `git diff HEAD origin/work/1217-rdr`（差分なし）で確かめ、`git reset --soft origin/work/1217-rdr` でリモートの試しのコミットに戻してから `git revert --no-commit` で戻し直した
- 期間: UTC 2026-11-15T04:52:55Z 〜 2026-12-17T04:42:55Z（32日、1回）。上限 10,000 種類には届いていない
- **`/pro/*/plans.ics`（1,098 選手の合計。選手ごとには分けていない）**: 全体 6,110件（200: 5,450・301: 660、UA 27種類）／ボット以外 6,080件（200: 5,420・301: 660、UA 25種類）。ボットらしい UA の除外で落ちたのは `mj-internal` を含む2種類（30件）だけ
- **`/feed.xml`**: 全体・ボット以外とも0件。本番は 200（`curl -A "mj-internal …" https://ryoei.pro/feed.xml` → `200 application/atom+xml; charset=utf-8`、2026-12-17）。`feed.xml` が cloudflare に入ったのは 2026-12-15（414f978675、マージ d0fd2dc4bd）で、32日のうち公開は約2日。抜き取りの間隔が約10〜12件に1件なので、数件の取得は0と出うる（直前の自分の `curl` 1件も出ていない）
- 伏せた文字列: なし（`@` を含む UA は0件。人の名前・トークンらしい文字列も無かった）

ics の UA ごとの件数（全体の上位。「除外」はボットらしい UA の除外で落ちるか）:

| 件数 | 状態 | User-Agent | 除外 |
|---|---|---|---|
| 2620 | 200 | `OshiFeed/0.1 (server)` | 残る |
| 660 | 301 | `Google-Calendar-Importer` | 残る |
| 550 | 200 | `Google-Calendar-Importer` | 残る |
| 500 | 200 | `iOS/27.2.1 (24B156) dataaccessd/1.0` | 残る |
| 370 | 200 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/132.0.0.0 Mobile Safari/537.36` | 残る |
| 280 | 200 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/132.0.0.0 Safari/537.36` | 残る |
| 270 | 200 | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/133.0.0.0 Mobile Safari/537.36` | 残る |
| 230 | 200 | `iOS/26.6.1 (23G83) dataaccessd/1.0` | 残る |
| 170 | 200 | `iOS/26.4.2 (23E261) dataaccessd/1.0` | 残る |
| 60 | 200 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) … Chrome/133.0.0.0 Safari/537.36` | 残る |
| 60 | 200 | `iOS/27.0.1 (24A446) dataaccessd/1.0` | 残る |
| 50 | 200 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) … Chrome/132.0.0.0 Safari/537.36 Edg/132.0.0.0` | 残る |
| 40 | 200 | `Mozilla/5.0 (Linux; Android 10; K) … Chrome/126.0.0.0 Mobile Safari/537.36` | 残る |
| 40 | 200 | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) … Chrome/133.0.0.0 Safari/537.36 Edg/133.0.0.0` | 残る |
| 30 | 200 | `Mozilla/5.0 (Linux; Android 10; K) … Chrome/132.0.0.0 Safari/537.36` | 残る |
| 30 | 200 | `Mozilla/5.0 (Linux; Android 10; K) … Chrome/133.0.0.0 Safari/537.36` | 残る |
| 20 | 200 | `Mozilla/5.0 (Linux; Android 10; K) … Chrome/123.0.0.0 Mobile Safari/537.36` | 残る |
| 20 | 200 | `Mozilla/5.0 (iPhone; CPU iPhone OS 13_2_3 like Mac OS X) … Version/13.0.3 Mobile/15E148 Safari/604.1` | 残る |
| 20 | 200 | `Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X) … Version/26.6 Mobile/15E148 Safari/604.1 mj-internal` | 落ちる |
| 10 | 200 | `iOS/26.6.2 (23G90) dataaccessd/1.0` ほか10件ずつの9種類（ブラウザ）・`mj-internal-check`（落ちる） | — |

読み取れること:

- **Google カレンダー**（`Google-Calendar-Importer`）: ボット以外に残る。200 が550件・301 が660件。301 は `.ics` の転送の規則が無いので、`http://`（`webcal://` から作られた URL）で登録され、Always Use HTTPS が https へ送っている見込み（未確認。`clientRequestScheme` で分ければ確かめられる）。Google のサーバーがまとめて取りに来るので、件数は登録の数でなく取りに来る頻度
- **Apple のカレンダー**（`iOS/<版> (<ビルド>) dataaccessd/1.0`）: ボット以外に残る。OS の版・ビルドの違いで5種類・計970件。端末ごとに来るので、版の種類は端末の数の下限の目安にしかならない（同じ版の端末は1行にまとまる）
- **フィードリーダー・集約サービスらしいもの**: `OshiFeed/0.1 (server)` が最多（2,620件、ics の4割強）。ボット以外に残る。名前からは推し活の予定を集めるサービスのサーバーと見られる（未確認）。`/feed.xml` を読むフィードリーダーは、この期間には0件（公開から約2日）
- **ブラウザの UA**（Chrome・Edge・Safari など計約1,300件）: ics のリンクを押してダウンロード・カレンダーに取り込んだ回と見られる。人の操作か、ブラウザを名乗る取得かはこのデータでは分けられない
- 今の `BOT_UA_PATTERNS` でボット以外から落ちるのは自分たちの `mj-internal` だけで、カレンダー・集約サービスの取得はすべて「ボット以外」に残る


### 自己レビュー（新しい文脈のサブエージェント、1回目。対象は origin/cloudflare...03f2eade76、docs/logs を除く）

証跡（レビュー側）: origin/cloudflare の版と新しい版で `counts_query(True)`・`counts_query(False)` が一致、`CSV_HEADER` も同じ。`classify_context()` を手元で実行（約1.1秒、今あるページ 3,830・過去にあったページ 776、Worker のルートは2つ、`_redirects` は 301 が 1,212 行・200 が 51 行）。テスト 32本・全体 3,435本 OK。scratchpad のコピーで変異を試し、逃がし・`nb_truncated`・浅いクローンの判定の3つは外しても通った。

| 指摘 | 扱い |
|---|---|
| 要修正: コメントの表に入るパスの逃がし（`\|`・バッククォート）に検査が無い（`fetch_redirect_counts.py` の `not_found_text`） | 直した（80d57ecbea。`/x/*` の規則の下に `\|`・バッククォートを含むパスを置くテスト。逃がしを外すと落ちることを確かめた） |
| 提案: ボット以外の問い合わせだけが上限に届いた場合の検査が無い | 直した（80d57ecbea。`nb_truncated` を外すと落ちる） |
| 提案: `git log` の既定の履歴の簡略化で、マージの片側の削除が漏れる（808→812 件） | 直した（80d57ecbea。`--full-history`。手元で過去にあったページ 776→780、`/nav_compare.html` が「過去にあったページ」に入る）。実物の履歴に依存するのでテストは足していない |
| 提案: `.html` を省いたパス（`/resource_dictionary` など。旧 GitHub Pages では `foo.html` が返った）が「どれでもない」に入る | 見送り（決定の区分に無いので「判断が必要なこと」に書いた） |
| 注意: 区分けで例外が出ると CSV が残り、文書（CSV は書かない）と食い違う | 直した（80d57ecbea。区分けの後に CSV を書く。区分けを失敗させるテストを足し、書く位置を戻すと落ちることを確かめた） |
| 注意: 区分は月当時でなく実行時のリポジトリで付く（`/live/champions-league/` の 301 は 2026-11-27 に入った） | 直した（80d57ecbea。コメントの「区分:」の行と redirects.md に1行） |
| 注意: 上限で切れた月は、全体から漏れたパスが「件数0・ボット以外 n」になりうる | 意図どおり（上限の注記がコメントと CSV に出る） |
| 注意: docs/notes/github-actions.md「ワークフローの一覧」の fetch-redirect-counts.yml の行に 404 の記述が無い | 見送り（差分の範囲の外。「判断が必要なこと」に書いた） |
| 提案（軽微）: `fetch_not_found` の足し方が `add_counts` と重なる | 意図どおり（キーの形〈パスだけ／パスと状態コード〉と上限の検出が違い、まとめると既存の関数の形を変えることになる） |

直しの後: `python3 -m unittest discover -s scripts/tests` 3,438本 OK（skipped 1）。


### 自己レビュー（2回目。対象は 03f2eade76..80d57ecbea）

証跡（レビュー側）: テスト 28本・全体 3,438本 OK。scripts/ を scratchpad に写した変異で、逃がしを外す・`nb_truncated` を外す・CSV を書く順を戻すの3つは、それぞれ足したテストが落ちた。`--full-history` の効果は実物の履歴で 808→812 件（増えた4件はマージを挟む作業ブランチの比較ページ）。

| 指摘 | 扱い |
|---|---|
| 提案: `test_bot_only_query_hitting_limit_is_reported` が本物の `classify_context()`（実物の `_redirects`・Worker・全履歴）を通り、標準出力も漏れる。scripts/ だけ写すと無関係な理由で落ちる | 直した（aa3ee38c84。`nf_context` に差し替え、出力を包む。`nb_truncated` を外すと落ちることを確かめた）。2回目のレビューの後の直しなので、レビューを受けていない（テストだけ） |
| 注意: `--full-history` を外して落ちるテストは無い | 意図どおり（履歴の作り込みが要る。効果は実物の履歴で確かめた） |

### 最終のコードの dry-run

run 49979450977（work/1217-rdr、HEAD aa3ee38c84、`dry_run: true`・`month: 2026-11`）。fetch・comment の job とも success。

- 転送の件数: 「状態コードごとの件数」「同（ボットらしい UA を除く）」の JSON は run 49977284642 と `diff` で同じ（`/jpml_logs.html` の行を含む）
- 404: 全体 27,160 / ボット以外 20,130、1,695 パス、区分ごとの合計も run 49977284642 と同じ。コメントの「区分:」の行に、区分は実行時のリポジトリで付けることが出た
- checkout の段: 31秒（足す前は 8秒）。「取得」の段: 4秒

### 手順の外れ

- #568 の着手中のコメント（https://github.com/retroeater/mj/issues/568#issuecomment-7795322713 ）は、コードを触った後（dry-run の直前）に書いた。CLAUDE.md「issueの着手ルール」の「コードを触る前に」に遅れた（ほかのセッションの着手中のコメントが無いことは着手前に確かめていた）

## 報告

- 状態: 判断待ち / 続き: CHAT-1217-RDR-12
- ブランチ: work/1217-rdr
- ログ: https://github.com/retroeater/mj/blob/work/1217-rdr/docs/logs/CHAT-1217-RDR-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-rdr
- 確認用URL: なし（本番の見た目は変えていない。`/jpml_logs.html` の 301 とアイコンの 200 はマージの後に本番で確かめる。プレビューは使っていない）
- マージ: 未（平野さんの判断待ち。未マージのコードが残るので、ログと決定も cloudflare へ入れていない）
- issue: #568
- 判断が必要なこと:
  - **マージの可否**: dry-run のコメントの見本（404 の節を含む全文）は `## 経過`「足した後のコードの dry-run（手順1）」。404 は 2026-11-15〜11-30 で 1,695 パス・27,160件（ボット以外 20,130件）、コメントに出る区分は 36 パス（上位30行を表示）。転送の 301 の件数は足す前と同じ。checkout は 8秒→27〜31秒（全履歴）。マージの指示では、docs/notes/redirects.md「棚卸しの対象」の `/jpml_logs.html` の「入れた日」（仮 2026-12-17）をマージの日に直す。マージの後の初回の予約実行は 2027-01-01 02:00 JST（run-monthly.yml。2026-12 分の 404 の CSV と節がはじめて #568 に出る）
  - **ics・RSS の数を作るか**（判断材料。詳細は `## 経過`「ics・RSS の取得の試し」）:
    - 取れる: 同じトークン・データセットで、32日の `/pro/*/plans.ics` が 6,110件（ボット以外 6,080件）。内訳は集約サービスらしい `OshiFeed/0.1 (server)` 2,620件、Google カレンダー 1,210件（うち 301 が660件）、Apple のカレンダー（`dataaccessd`）970件、ブラウザ約1,300件
    - `/feed.xml` は0件（本番は 200。公開から約2日で、抜き取りの間隔〈約10件に1件〉より少ない取得は0と出る）。今作っても当面は0が続く見込み
    - 件数は「登録の数」ではない: Google・集約サービスはサーバーがまとめて取りに来る（取りに来る頻度）、Apple は端末ごと（OS の版の種類は端末の数の下限の目安にしかならない）。登録の数に近づけるなら、件数でなく UA の種類・状態コードの分かれを見る形になる
    - 出し先: #568（転送の棚卸し）は 301・404 の集計で、ics・RSS は「登録が残っているか」を見るものなので、月次の運用チェック #304 の方が目的に合う（Code の見立て）。作るなら同じスクリプトに3つ目の問い合わせを足す形か、別にするかも決める
    - ボットを除く条件: 今の `BOT_UA_PATTERNS` で落ちるのは `mj-internal` だけで、カレンダー・集約サービスはすべて「ボット以外」に残る。ics・RSS では「ボット以外」に意味が薄いので、条件は変えず、全体の件数と UA の種別（Google・Apple・集約・ブラウザ）で見るのがよい（Code の見立て）
    - Google カレンダーの 301（660件）は http で登録された URL が https へ送られている見込み（未確認）
  - **区分を足すか**: `.html` を省いたパス（`/resource_dictionary` など。旧 GitHub Pages では `foo.html` が返った）は「どれでもない」に入る（決定の区分に無いので足していない。自己レビュー1回目の提案）
  - **文書の範囲の外**: docs/notes/github-actions.md「ワークフローの一覧」の fetch-redirect-counts.yml の行に 404 の CSV と節の記述が無い（差分の範囲〈止まる条件〉の外なので直していない。マージの指示で直すか決める）
  - **レビューを受けていない直し**: 2回目の自己レビューの後に、テストだけの直し（aa3ee38c84。上限のテストを実物のリポジトリから切り離した）を入れた
  - 404 の上位の「今あるページ（末尾の `/` なし）」（`/houou/players` 1,410件など、2026-11 の後半で計 1,940件）は、ANL-04 の報告のとおり #694 と同じ種類。扱い（301 を足すか）は別に決める
- 未確認の項目:
  - Google カレンダーの ics の 301 が http→https か（`clientRequestScheme` で分ければ確かめられる。ics の数を作る指示で一緒に見る）
  - 本番の `/jpml_logs.html` → `/log/` の 301 と `/apple-touch-icon-precomposed.png` の 200（マージの後、Workers Builds の反映の後に `curl -I` で見る。マージの指示で確かめる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cd3c23a2）: https://github.com/retroeater/mj-logs/tree/main/guide/cd3c23a2

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cd3c23a2/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/cd3c23a2.md
