# CHAT-1219-SNR-02

- 着手日時: 2026-12-19
- 対象issue: #792
- ブランチ: work/1219-snr
- 着手時HEAD: 6fe9b078f5

## 指示

【Claude作成】Claude Code 向け指示：SNR-01 の判断4件を記録し、X の月1回の数値の取得（dry-run まで。X API は呼ばない）を update-sns-book に足す

Chat-Ref: CHAT-1219-SNR-02

マージ: 承認済み（チャットで）

貼る時機: CHAT-1219-SNR-01 の完了または判断待ちの後

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1219-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページ（#792）のうち、X の数値を月1回取る仕組みを、費用の発生しない dry-run まで作って本番に入れる。あわせて、CHAT-1219-SNR-01 の「判断が必要なこと」4件への平野さんの答えを記録する。X API を実際に呼ぶ実行と月次の自動起動は、X の用途の説明の承認の後に別の指示で行う。

### 決定（2026-12-19、平野さん）
- YouTube: API Compliance Audit を申請する。結果が出るまで、YouTube は「新着」だけを出す（順位・派生の値は出さない）
- X: アプリの用途の説明に「連盟プロの数値を月1回取り、上位を公開のランキングに出す」を足し、承認を受けてから取得を始める
- X の履歴: 前回の値だけを持ち、「月間の増加」の計算に使う。表示は最新の時点だけにする。消えた・非公開になったアカウントの値は消す。承認の結果、前回の値も持てないと分かったら、履歴を持たず増加の順位を作らない形に切り替える
- 帰り道の「閲覧数は掲載しない」の配慮は帰り道だけのものとして扱い、SNS は今日の決定（上位だけに順位と数値を出す。総数は上位50位、派生は上位20位）のまま進める
- この指示のマージ: 次の3つをすべて満たすことを条件に承認する。(1) テストがすべて通る (2) 作業ブランチでの dry-run の手動実行が成功し、X API を1回も呼ばない (3) ページの生成物に差分が出ない

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 数値の置き場は、SNR-01 の設計案 (a) の推奨（SNS ブックに記録のシートを1つ足す）に従う。シートの名前は SNS ブックの今のタブの名付けに合わせて Code が決め、報告に書く。シートそのものはこの指示では作らない（dry-run は書かない。実際に書く最初の実行で作る形にしてよい）
- チャット側の判断: 取得の入口は設計案 (b) の推奨（新しいワークフローを足さず、`update-sns-book.yml` に mode を足す）に従う。mode の名前は `metrics`（実物に合わせて変えてよい）
- チャット側の判断: 費用の上限の定数は1回の実行で $12（見込みの $8.58 に、対象の増加の余裕を見た値）。対象の数 × 単価がこれを超えるときは、1件も呼ばずに止める。入力では上げられない形にする（`scripts/fetch_x_posts.py` の `SEARCH_MAX_COST` と同じ考え方）
- チャット側の判断: 呼ばれ方ごとの振る舞いは次のとおりにする
  - 手動実行（`workflow_dispatch`）で mode が `metrics`: この指示で足す処理だけが動く。`dry_run` は既定で真
  - `run-daily.yml` からの `workflow_call`・Worker からの予約の起動（`scheduled` が真）: 今までと同じ。`metrics` の処理は動かない
  - `metrics` のとき、既存の job `update`・`note`・`updates`・`regenerate` は動かない
- チャット側の判断: この指示では `dry_run` を偽にした実行をしない。理由は費用（1回 約 $8.58）と、X の用途の説明の承認がまだ無いこと。「そのアカウントで1件だけ呼んで通る」確かめ（docs/notes/chat-routines.md「外部サービスの設定を頼むとき」）は、承認の後の次の指示の最初に置く
- 2026-12-19 にチャット側が cloudflare（57c0de6c）の実物で確かめたこと:
  - `update-sns-book.yml` を呼ぶのは `run-daily.yml`（82行目の `uses:`）と手動実行。Worker の予約の起動は `workers/scheduler/test/catchup.test.mjs` に `update-sns-book.yml` の行がある（今も Worker が直接起動しているか、`run-daily.yml` 経由だけかは要確認）
  - `workflow_dispatch` の mode は choice で check・init・update・note・updates。`workflow_call` の mode は文字列（choice を持てないため）
  - job `update` の条件は `inputs.scheduled || (inputs.mode != 'note' && inputs.mode != 'updates')`（77行目）。このままだと新しい mode でも job `update` が動く
  - 1人ずつの user lookup は `scripts/collect_saikyo_images.py` の `fetch_user()`（121行目付近）
  - 書き込みの許可の一覧は `scripts/lib/sheets_write.py` の `WRITABLE`（33行目）。SNS ブックは【1】【2】【3】（`sns_book.TAB_SOURCE`・`TAB_IDS`・`TAB_IMAGES`）
  - `run-monthly.yml` がある（この指示ではつながない）
  - SNR-01 の決定は `docs/decisions/sns.md` の「2026-12-19（CHAT-1219-SNR-01）」の節にある
- SNR-01 のログ（docs/logs/CHAT-1219-SNR-01.md）に書いてあること（この指示の実装の前提。公式の文書の場所はそのログの経過にある）:
  - `GET /2/users/by?usernames=` は1回100人まで、`user.fields=public_metrics,created_at`。課金は User: Read が1人 $0.010
  - 投稿数の項目名は OpenAPI では `post_count`、応答の例では `tweet_count`。両方を受ける形にする
  - 対象は pro/ の生成物で数えて 858人（「表示」が Y の在籍者で X の ID がある人）

## 手順
1. 記録（成果物と別のコミット）
   - docs/logs/CHAT-1219-SNR-01.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1219-SNR-02` を足す
   - `docs/decisions/sns.md` に上の「決定」を足す（書き方は docs/decisions/README.md）
   - #792 に、判断4件の答えと、この指示で作るものをコメントする（末尾に `Chat-Ref:` の行）。着手中のコメントも書く
2. 実装
   - 上の「実物で確かめたこと」を今の `origin/cloudflare` で確かめる（食い違えば止まる）。`.claude/rules/workflows.md` を読み、`git log -- .github/workflows/update-sns-book.yml` と `git branch -r --no-merged origin/cloudflare` で、同じファイルの同じ箇所を変えている未マージのブランチが無いかを確かめる
   - `update-sns-book.yml` に mode `metrics` を足し、前提の「呼ばれ方ごとの振る舞い」のとおりにする
   - 数値を取る処理を足す（置き場は既存の形に合わせて Code が決める）。対象は「プロ」の在籍者で X の ID が入っている行だけ（「連盟プロ以外」は対象にしない）。1回100人までまとめて取り、フォロワー数・フォロー数・投稿数・開設日と取得日を、記録のシートに「最新」と「前回」の2組だけ持つ（3組目は持たない）。応答に無い人（消えた・凍結・非公開など）は値を消し、理由を状態として残す
   - 費用の上限の定数を置き、超えるなら1件も呼ばずに止める。認証の失敗・クレジット切れ・レート制限の後は呼ばない。時間切れ・5xx の再試行は既存の形（`lib/net_retry` など）に合わせる。途中で止まったときに取れた分をどう扱うか（書かない・続きから取る）を決め、`簡略化:` があれば残す
   - dry-run では X API を呼ばず、呼ぶ予定の人数・リクエストの数・費用の見積もりを出力する（名前は出さない）
   - 分岐・解析・費用の計算に検査を足す（`scripts/tests/`）。足した検査は、確かめる対象を外すと落ちることを確かめる
   - docs/notes/sns-book.md に仕組みの節を足し、docs/notes/github-actions.md の該当の記述があれば直す
3. 確かめとマージ
   - `python3 -m unittest discover -s scripts/tests` がすべて通る
   - 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 真で手動実行し、成功すること、X API を呼んでいないこと、出力の人数・リクエストの数・費用の見積もりを確かめる。mode `check` も1回実行し、今までどおり動くことを確かめる（セッションから起動できなければ、止まって平野さんに実行を頼む画面を報告に書く）
   - `python3 scripts/regenerate.py all` で生成物に差分が出ないことを確かめる（差分は書き戻さない）
   - 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限を超えるものは止まる
   - 条件をすべて満たしたらマージする。マージ後の自動処理で変わる範囲（`regenerate-page.yml` など）を報告に書く
   - 報告に、YouTube Data API を呼んでいる箇所の一覧（スクリプト・エンドポイント・`part`・呼ぶワークフローと頻度）を表で書く（監査の申請に使う。コードは変えない）

## 止まる条件
- 手順2の前提が食い違う
- テストが1つでも通らない、dry-run の手動実行が失敗する、dry-run で X API を1回でも呼ぶ、生成物に差分が出る（どれもマージせずに止まる）
- dry-run の出力の対象の人数が 700〜1,000 の外（数え方の食い違いの疑い。マージせずに止まる）
- この指示の範囲（`update-sns-book.yml`・数値を取る処理とその検査・`scripts/lib/sns_book.py`・`scripts/lib/sheets_write.py` の許可の一覧・docs）の外を変える必要が出た
- `dry_run` を偽にした実行・月次の起動へのつなぎ込みが要ると分かった（行わずに「判断が必要なこと」に書く）
- 未マージの work/ ブランチが `update-sns-book.yml`・`scripts/update_sns_book.py`・`scripts/lib/sheets_write.py` の同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SNR-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。SNR は SNR-01 の続き（最初の指示ではない）。0章ゲート: 指示文に「決定（平野さん）」の節あり。#792 は open。洗い出させる対象・差分の範囲・条件つきの承認: 食い違いなし。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- ログ（ヘッダと `## 指示`）を最初に単独で push（58396e8426）。#792 に着手中のコメント
- 手順1の記録: SNR-01 のログの状態を「判断待ち / 続き: CHAT-1219-SNR-02」に、docs/decisions/sns.md に SNR-01 の判断4件と月1回の取得の前提を足した（ef98f2ffd7）。#792 に平野さんの4件の回答と作るものをコメント

### 前提の確かめ（origin/cloudflare 6fe9b078f5）

- `update-sns-book.yml` の job `update` の if（`inputs.scheduled || (inputs.mode != 'note' && inputs.mode != 'updates')`）、run-daily の `sns` が `update-sns-book.yml` を `workflow_call` で mode・dry_run を渡して呼ぶこと、`workers/scheduler/schedule.json` が run-daily.yml だけを起動すること（catchup.test.mjs の update-sns-book の行は見本）、`collect_saikyo_images.fetch_user`、`sheets_write.WRITABLE`、run-monthly.yml の有無: 指示文の前提と一致
- `.claude/rules/workflows.md` を読んだ。`git log -- .github/workflows/update-sns-book.yml`: 既存のファイルへの mode の追加で、初回だけ手順が違う点は無い（`workflow_dispatch` あり、`--ref` の手動実行ができる）
- 未マージの work/ ブランチ: `work/1115-rsc-autowrite` が `scripts/lib/sheets_write.py` の `WRITABLE` の付近・`check_writable`・`append_rows` を変えている（同じ箇所）。docs/decisions/automation.md に「RSC-31 の作業ブランチ work/1115-rsc-autowrite はマージしない（ブランチは消さない）」とあり、docs/decisions/top.md に平野さんの「未マージの work/1115-rsc-autowrite と同じ箇所だが、足して進める」の先例があるため、止まる条件の「未マージ」に当たらない（マージされないブランチ）と判断して進めた。`work/1103-ryo5` は docs/notes/github-actions.md の fetch-x-posts の行だけで、別の箇所
- SNS ブックの新しいタブの名前: `【5】X数値`（既存の【1】〜【4】の並び）

### 実装（c9ab7198a0）

- `scripts/fetch_x_metrics.py`（新規）: 対象は `sns.fetch_pros((名前, X の ID), required=(X の ID,))`（「プロ」の「表示」が Y で【2】に X の ID がある人）。同じ ID は最初の人だけ。`GET /2/users/by` を100人ずつ、`user.fields=created_at,protected,public_metrics`。対象 × $0.010 が `MAX_COST`（$12）を超えたら呼ばずに止める（入力では上げられない）。5xx・接続の失敗は `net_retry.RETRIES`・`WAIT_SECONDS` で送り直し、それ以外（認証・クレジット切れ・レート制限を含む）は以降を呼ばない
- 途中で止まったときの扱い: 取れた分も書かない（`簡略化:` のコメント。同じ UTC の日の取り直しは X の重複の除外で重ねてかからない〈soft guarantee〉。人数が上限に近づいたら続きから取る形を考える）。全員そろった回だけ書くので、【5】の「最新」と「前回」が別の日の値で混ざらない
- 【5】の形: 名前・X・状態・取得日・フォロワー数・フォロー数・投稿数・開設日・前回の5列。前回は同じ名前で同じ ID の前の「最新」（前の取得日が今日なら前の「前回」のまま。同じ日に2回書いても前回が今日の値で消えない）。非公開・凍結・アカウントなし・応答に無い・ID の形が不正の人は値を空にして状態に理由を書く。対象から外れた人の行は消える
- dry-run（既定）: X API を呼ばず、シートは読むだけ。対象の人数・呼ぶ ID / 不正な ID の数・リクエストの数・費用の見積もり・【5】の有無・前回の値のある人数を出す（名前・ID は出さない）
- `update-sns-book.yml`: mode の選択肢に `metrics`。job `metrics`（`!inputs.scheduled && inputs.mode == 'metrics'`、contents: read）を足し、job `update`・`note`・`updates` は mode=metrics で動かない if にした（`regenerate` は `needs: update` で動かない。`note_notice`・`updates_json` も `needs` で飛ぶ）。`X_BEARER_TOKEN` は dry_run でないときだけ渡す。予約の起動（`inputs.scheduled`）では job `metrics` は動かず、ほかの job の条件は変わらない
- `scripts/lib/sns_book.py` に `TAB_X_METRICS`、`scripts/lib/sheets_write.py` の `WRITABLE` に【5】を足した
- 検査: `scripts/tests/test_fetch_x_metrics.py`（29件。対象・費用・上限・分類・再試行・止めた後に呼ばない・100人ずつ・応答の読み取り・日本時間・前回の回し方・dry-run で呼ばず名前を出さない・止まったら書かない）と `test_sns_book.py` の書いてよいタブに【5】を足した
- 外すと落ちるかの確かめ: 上限・重複の除外・同じ日の前回・ID 変更・再試行・非公開・tweet_count・日本時間・不正な ID・dry-run・バッチの切り上げ・凍結の13か所を1つずつ外して、すべて落ちた。「止める状態なら送り直さない」の条件を外しても通ったのは、`is_retryable` が 5xx と接続の失敗だけを送り直すため重なっていたからで、重なった条件を消した。`WRITABLE` から【5】を外すと `test_sns_book`・`test_fetch_x_metrics` が落ちる
- `python3 -m unittest discover -s scripts/tests`: 3593件 OK（skipped=1）
- docs/notes/sns-book.md に「X の数値」の節・タブの表の【5】・手動実行の `metrics` を、docs/notes/github-actions.md の `update-sns-book.yml` の行に mode metrics を足した

### 手動実行（作業ブランチ）

- `gh api -X POST .../update-sns-book.yml/dispatches`（ref work/1219-snr、c9ab7198a0）で2本起動
- mode metrics・dry_run true（run 50483858319）: success。job は `metrics` だけ success、`update`・`note`・`updates`・`note_notice`・`updates_json`・`regenerate` は skipped。job の env の `X_BEARER_TOKEN` は空。出力: 対象 858人 / 呼ぶ ID 858件・形が不正 0件 / リクエスト 9回 / 費用の見積もり $8.58（上限 $12.00）/ 【5】X数値は無い・前回の値のある人 0人 / 「dry-run: X API の呼び出し 0回。シートにも書かない」。858人は止まる条件の 700〜1,000 の内。ログに api.x.com への要求の行は無い（dry-run の道筋はトークンも `call` も使わない）
- mode check・dry_run true（run 50483864843）: success。job `update`・`note`・`updates` が success、`metrics` は skipped（mode=metrics を足しても check の動きは変わらない）
- 全ページの再生成: セッションにシートの鍵が無く `python3 scripts/regenerate.py all` を手元で回せないため、`regenerate-page.yml` を作業ブランチで target_page all・dry_run true（コミットしない）で実行した（run 50484028846、c9ab7198a0）。段「対象ページを再生成」success、「飛ばしたページを報告」skipped、出力「## dry_run: 再生成で変わったファイル（0 件）」。run が failure なのは、私が compare_ref に `cloudflare` と渡し、比べの段の `git worktree add` が「fatal: invalid reference: cloudflare」で止まったため（入力の誤り。生成と差の数は済んでいた）。直しの後の HEAD で compare_ref `origin/cloudflare` にして実行し直す
- check-assets.yml（run 50484030475、c9ab7198a0）: success

### 自己レビュー 1回目（新しい文脈のサブエージェント、差分 `git diff origin/cloudflare...HEAD`）

| 指摘 | 扱い |
|---|---|
| 要修正: 上限超えのテスト（`test_over_cap_stops_before_sheets`）が、内側の patch に隠れて何も確かめず、トークンの無い環境では「トークンが無い」で通る。`check_cost` を外しても通った | 直した（c30c29e76c。トークンを入れ、文言に「上限」・`authorized_session`・`read_tab`・`fetch_all` が呼ばれないことを確かめる。`check_cost` を外すと落ちることを確かめた） |
| 確認: 別の日に取り直すと前の「最新」が「前回」になり、月初めの基準が消える | 決定（2組だけ）どおり。docs/notes/sns-book.md に注意を書いた（c30c29e76c） |
| 確認: 1件だけ呼んで通るかの確かめの入口が無い（`--apply` は全員を呼ぶ） | この指示の範囲外。`## 報告` の「判断が必要なこと」に書く |
| 確認: job `metrics` の `timeout-minutes: 10` が最悪の所要（約110秒 × 9回 ≒ 16分）より短い | 直した（20分、c30c29e76c） |
| 確認: `HANDLE_RE` が `{1,20}` で、既存の `sns_book.ID_FORMS`・`fetch_x_posts.HANDLE_RE`（`{1,15}`）とずれる。16字以上が混ざると1回分が 400 で全体が止まりうる | 直した（`sns_book.ID_FORMS[SNS_X]` を `fullmatch` で使う。16字の ID を不正に数える検査を足した、c30c29e76c） |
| 提案: `classify` が `fetch_x_posts.classify` と同じ | 直した（import して使う、c30c29e76c） |
| 提案: 失敗したときに実行サマリへ出ない | 見送り（止まった理由は job のログに出る。job `update` と形をそろえるのは書く実行を足すときに #792 で扱う） |
| 提案: `previous_rows` が見出し違いで前回を黙って捨てる | 直した（`簡略化:` の印、c30c29e76c） |
| 提案: job の if の組み合わせのテスト | 見送り（作業ブランチの手動実行で metrics / check の両方の job の動き〈skipped・success〉を確かめた。#792 に残す） |

### 直しの後の確かめ（c30c29e76c）

- `python3 -m unittest discover -s scripts/tests`: 3593件 OK（skipped=1）。直した上限超えのテストは `check_cost` を外すと落ち、16字の ID の検査は `HANDLE_RE` を `match` か `{1,20}` に戻すと落ちる（scratchpad で差し替えて確かめ、元に戻したことを `cmp` で確かめた）
- update-sns-book.yml mode metrics・dry_run true（run 50484615533）: success。job は `metrics` だけ success、ほかは skipped。`X_BEARER_TOKEN` は空。対象 858人・呼ぶ ID 858件・不正 0件・リクエスト 9回・$8.58・「X API の呼び出し 0回」。mode check は c9ab7198a0 の run 50483864843 で確かめた（その後の直しは job `metrics` の時間の上限とスクリプト・テスト・docs だけで、check の道筋に関わらない）
- check-assets.yml（run 50484616934）: success
- regenerate-page.yml target_page all・dry_run true・compare_ref origin/cloudflare（run 50484618488）: success。「## dry_run: 再生成で変わったファイル（0 件）」「compare_ref（origin/cloudflare）のコードでの生成の終了コード 0」「両方の生成で変わったファイル 0 件のうち、中身の違うもの 0 件」

### 自己レビュー 2回目（新しい文脈のサブエージェント、1回目の後の差分 `git diff c9ab7198a0 c30c29e76c` だけ）

要修正なし（import の循環・読み込み時の副作用なし、`fullmatch` への置き換え漏れなし、差し替えで直したテストが落ちることを確かめた、20分の上限は最悪の約16.6分に収まる）。

| 指摘 | 扱い |
|---|---|
| 確認: `urlopen` の timeout は通信1回ごとの待ちで要求全体の上限ではない。16分の見積もりはその前提 | 意図どおり（20分の上限で打ち切られても何も書かない。実害は小さい） |
| 提案: 上限超えのテストで `read_tab` に戻り値を付けると、失敗がエラーでなく失敗として出る | 見送り（落ちることは変わらない。2回目の後にコードを直すとレビューを受けない直しになる。#792 に残す） |

### マージの条件

指示文の3条件: (1) テスト全件 OK (2) 作業ブランチの dry-run の手動実行が success で X API の呼び出し 0回（トークンは空、出力の「0回」） (3) 生成物の差 0件。止まる条件（対象 700〜1,000 の外・範囲外の変更・未マージの同じ箇所〈上の判断〉・衝突）には当たらない。push 直前に再 fetch し `git merge-base --is-ancestor origin/cloudflare HEAD` が真

### YouTube Data API の呼び出し箇所（コードは変えない）

| スクリプト | エンドポイント | part | ワークフロー | 頻度 |
|---|---|---|---|---|
| `scripts/fetch_youtube_channels.py` | channels.list（id で最大50件ずつ） | snippet | `fetch-youtube.yml`（run-weekly の `youtube`） | 週1（月曜 03:00 JST の run-weekly。手動の run-weekly では飛ぶ） |
| `scripts/fetch_youtube_meta.py` | videos.list | snippet,contentDetails | `fetch-youtube.yml`（同上） | 週1（同上） |
| `scripts/fetch_live_channel_raw.py --mode new` | playlistItems.list（UU・UUMO の再生リストを最後まで）→ videos.list（新しい動画と待ちの動画） | contentDetails → snippet,contentDetails,liveStreamingDetails,status | `update-live-channel.yml`（run-daily の `live`） | 毎日（04:00 JST の run-daily。`SCHEDULE_ENABLED` が true でない日は動かない） |
| `scripts/fetch_live_channel_raw.py --mode verify` | videos.list（層1の全動画） | snippet,contentDetails,liveStreamingDetails,status | `update-live-channel.yml` | 週1（予約の起動は水曜〈JST〉だけ、手動は入力 verify） |
| `scripts/fetch_live_channel_raw.py --mode backfill` | videos.list | 同上 | `update-live-channel.yml` の手動の入力 backfill | 手動だけ（1回きり、#450） |
| `scripts/research_candidates.py`（`youtube_get`、種別 G） | channels.list（id か forHandle） | snippet | `research-candidates.yml` の手動の kind G（run-daily の `sokuho` は kind D でキーを渡さない） | 手動だけ |

`workers/` に YouTube Data API の呼び出しは無い（`grep` で `googleapis.com/youtube`・`youtube/v3` を探した。テストを除く）。

### マージ

- push 直前に再 fetch し `git merge-base --is-ancestor origin/cloudflare HEAD` が真。`git push origin work/1219-snr:cloudflare`: 6fe9b078f5..99aabf35fd（mj-git-guard の検査〈check-assets の success〉を通った）
- マージの後に自動で動く範囲: なし。job `metrics` は手動の mode metrics だけで動き、毎朝の run-daily の `sns` は今までどおり mode update（予約）/ check（手動）で、job `update`・`note`・`updates`・`regenerate` の条件も今までと同じ。X API を呼ぶのは、cloudflare で手動の mode metrics を dry_run なしで起動したときだけ
- 99aabf35fd の check-runs: Workers Builds（mj・mj-hit）は in_progress だった（ページは変えていない。本番の見え方は確かめていない）
- #792 に判断待ちのコメント（7866763303）

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SNR-03
- ブランチ: work/1219-snr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1219-SNR-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1219-snr
- 確認用URL: なし（ページは変えていない。生成物の差 0件）
- マージ: 済（99aabf35fd。6fe9b078f5..99aabf35fd）
- issue: #792
- 判断が必要なこと:
  - dry_run=false の初回の実行（対象 858人、見積もり $8.58、上限 $12）をいつ行うか。この指示では行っていない
  - 月1回の起動を run-monthly.yml に組み込むか（今は手動の mode metrics だけ）
  - 1件だけ呼んで確かめる入口が無い（`--apply` は全員を呼ぶ）。初回の前に件数を絞る入口を足すか、初回をそのまま確かめにするか（自己レビュー1回目の指摘）
  - 未マージの `work/1115-rsc-autowrite` が `scripts/lib/sheets_write.py` の `WRITABLE` の付近と同じ箇所を変えているが、docs/decisions/automation.md の「マージしない」と docs/decisions/top.md の先例から止まらずに進めた。この読み方でよいか
- 未確認の項目: 99aabf35fd の Workers Builds の結果と本番の見え方（ページは変えていないので見え方は変わらない見込み）。X API の実際の応答の形（`post_count`・`tweet_count`、errors の `value`）は初回の dry_run なしの実行で確かめる
- エラー: なし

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
