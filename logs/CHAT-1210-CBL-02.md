# CHAT-1210-CBL-02

- 着手日時: 2026-12-10
- 対象issue: #743
- ブランチ: work/1210-cbl
- 着手時HEAD: 7cac5f53ef

## 指示

【Claude作成】Claude Code 向け指示：Claude 公式の X（@claudeai・@claudedevs）の投稿を毎朝 X API で取り、morning.md に節を足す（実装して判断待ちで止まる）
Chat-Ref: CHAT-1210-CBL-02
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1210-cbl を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1210-cbl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1210-cbl を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
朝の報告（スケジュール済みタスク「OHA 朝の報告」）で、Claude の公式の発信（ブログと X）の要約と、ryoei.pro で活用できる部分の提案を毎朝出したい。ブログ（claude.dev/blog）はチャット側の skill と予定実行の指示文だけで対応済み（リポジトリの変更なし）。この指示では、X の2アカウントの投稿を毎朝の `run-daily` で X API から取り、mj-logs の `actions/morning.md` に節として出すところまでを作業ブランチで実装し、費用と節の見本を出して止まる。今日の決定の docs/decisions への記録も行う。
CHAT-1210-CBL-01（ブログの決定の記録だけの指示）は送る前に差し替えたため欠番。系列 CBL の最初の指示はこの CBL-02。

### 決定（2026-12-10、平野さん）
- Claude の公式ブログを毎朝のチェック対象に加え、朝の報告で記事の要約と ryoei.pro で活用できる部分の提案を出す
- ブログの仕組みは「朝の報告の skill と予定実行の指示文だけを直す」にする。`run-daily` でブログの新着の一覧を取る案は今は採らない。1週間試し、取りこぼし・取得できない日があれば移すかを決める
- ブログの対象は claude.dev/blog（https://claude.dev/blog/ ）だけにする。anthropic.com の News・Engineering は足さない
- X の @claudeai（https://x.com/claudeai ）と @claudedevs（https://x.com/claudedevs ）も毎朝のチェック対象に加える
- X の投稿は X API で取る（国家サイバー統括室〈@cyber_forecast〉と同じ形で、毎朝の `run-daily` で取り、mj-logs の `actions/morning.md` に節を足す。朝のタスクが検索で読む案は採らない）
- この実装のマージは判断待ちで止まる（作業ブランチで dry-run と少量の実取得で投稿数・費用を測り、morning.md の節の見本を出す。チャット側が確かめてから、別の指示でマージする）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 取得は @cyber_forecast と同じく返信・リポストを含めて全件を取り、種類（投稿・返信・リポスト）が分かる形で出す。どれを要約に拾うかは朝の報告の skill 側で決める（リポジトリを変えずに直せるようにするため。平野さんには見本が出てから伺う）
- チャット側の判断: 要約・提案・判定の結果は mj・mj-logs に書かない（2026-11-19 の決定〈docs/decisions/automation.md「2026-11-19（CHAT-1119-THI-01）」〉と同じ。morning.md に書くのは投稿の本文・時刻・URL・種類だけ）
- チャット側の案: 既存の `fetch-cyber-forecast.yml` と `scripts/fetch_cyber_forecast.py` を、複数のアカウントを取れる形に広げる（`run-daily.yml` のジョブ `xcyber` がそのまま呼ぶ形にし、`run-daily.yml` の呼び出しの組み方〈`uses:`・`needs:`・`permissions:`・`if:`〉は変えない。ジョブを足さないので Actions の分数の切り上げも増えない）。実物を読んで別の形の方がよければ変えてよいが、`run-daily.yml` の組み方を変える必要が出たら止まる
- 既存の仕組み（docs/notes/github-actions.md「ワークフローの一覧」の `fetch-cyber-forecast.yml` の行と「run-daily.yml」の節を、最新ガイドでチャット側が読んだ）: X API の全期間検索 `from:cyber_forecast` で直近48時間を読み、ジョブのログに印 `CYBER_FORECAST_POST`・`CYBER_FORECAST_RESULT` の行で出す。状態は持たない。上限はスクリプトの定数（100件・$1）。Secret は `X_BEARER_TOKEN`。mj-logs の同期がジョブ `xcyber / fetch` のログを読み、morning.md の「7. 国家サイバー統括室の投稿」に直近36時間の投稿を書く。スクリプトの中身・関数名・印の読み取り側（`scripts/morning_report.py` ほか）はチャット側は開いていない（要確認）
- `fetch-cyber-forecast.yml` を呼ぶ側は、`run-daily.yml` のジョブ `xcyber`（入力 `scheduled`）と手動（入力 `dry_run` 既定真）の2つ（文書の記述。`git grep` で洗って確かめる。要確認）
- 朝の報告の skill は morning.md の節を番号で指している（「7. 国家サイバー統括室の投稿」「9. 開いている常設 issue」）。既存の節の番号・見出しは変えず、新しい節は末尾に足す
- 新しい節の案: 見出しは「10. Claude 公式の X の投稿（@claudeai・@claudedevs）」。7節と同じく直近36時間の投稿を古い順に「投稿日時（JST）・アカウント・種類・本文・URL」で書き、無ければ「なし」、取れなければ「取得できず（理由）」。この節の組み立てで例外が出ても、ほかの節は書く（7節と同じ切り離し。docs/decisions/automation.md「2026-11-20（CHAT-1120-THI-02）」）
- 上限の案: アカウントごとの件数と、1回の実行の合計の金額の上限をスクリプトの定数で持つ（値は既存の定数にならった仮置きでよい。実測の後にチャット側が平野さんに伺う）。X API の料金の単価は、チャット側は確かめていない（要確認。既存のスクリプト・文書の根拠の場所を報告に書く）。時間切れ・5xx の再試行と、上限に当たったときに止まる形は、既存のスクリプトの形にそろえる
- 関係する issue: #689（@cyber_forecast の取得。クローズ済みと聞いている。要確認）。今回の件の issue はまだ無い

## 手順
1. 洗い出しと記録: 同じ論点の issue（クローズ済みも含む。検索語は「X API」「cyber_forecast」「朝の報告」「morning.md」「claudeai」）と、未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で今回変えるファイルに触れているものを確かめる。既存の仕組み（上の前提の「要確認」）を実物で確かめ、食い違えば止まる。同じ論点の open issue が無ければ、この件の issue を1つ起票する（題の案:「Claude 公式の X（@claudeai・@claudedevs）の投稿を毎朝取り、朝の報告に出す」。本文に上の決定・マージ前に残ること〈チャット側の確かめ・マージの指示〉を書く）。上の「決定」6項目を `docs/decisions/automation.md` の末尾に `## 2026-12-10（CHAT-1210-CBL-02、#<起票した番号>）` で足す（README の書き方どおり。「前提」の内容は決定として書かない。実装が未マージであることが分かるように書く）。
2. 実装: 作業ブランチで、2アカウントの取得（スクリプト・ワークフロー）と morning.md の新しい節（mj-logs の同期が読む側）を実装し、テストを足す（作り物のデータで、投稿あり・0件・取得失敗・片方のアカウントだけ失敗・上限に当たる、の場合。足したテストは確かめる対象を外すと落ちることを確かめる）。@cyber_forecast の取得と7節の出力は変えない（既存のテストがそのまま通ること）。そのワークフローを説明する文書（docs/notes/github-actions.md の該当の行・節）も合わせて直す。
3. 計測と見本: 作業ブランチで `fetch-cyber-forecast.yml`（または足したワークフロー）を手動実行する。まず `dry_run` 真（X API を呼ばず、式・期間・上限だけ）、成功したら実取得を1回だけ（書き込みは無く、費用は上限の内）。ログから、アカウントごとの直近48時間の投稿数（投稿・返信・リポストの内訳）と、その1回の費用の見込み（根拠の単価の場所も）を表に書く。新しい節の見本（その実取得の投稿で組み立てた morning.md の節の全文）を `## 経過` に引用する。ここまで済んだら、マージせずに判断待ちで止まる。

## 止まる条件
- 前提の「要確認」が実物と食い違い、チャット側の案のままでは実装できない（食い違いを報告に書く）
- 同じ論点の open issue がある、または他セッションの着手中コメントがある
- `run-daily.yml` の呼び出しの組み方（`uses:`・`needs:`・`permissions:`・`if:`）を変える必要が出た（変えずに止まり、要る変更を報告に書く）
- @cyber_forecast の取得・7節の出力・既存のテストの結果が変わる
- 記録先（docs/decisions/automation.md）に上の「決定」と矛盾する既決があり、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい。処理を報告に書く）
- 手動実行がセッションの権限の判定で拒まれた（別の手段を試さずに止まる。「判断が必要なこと」に、平野さんが画面で実行するためのワークフローのページのリンク〈パスは実物で確かめる〉・選ぶブランチ・入力の値を書く）
- 手動実行が失敗した: 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。それ以外は原因を報告に書いて止まる（作業ブランチの失敗の通知メールが届くことがある。その場合は最終報告に「失敗通知が届くが対応不要」と書く）
- 実取得の1回が上限（件数・金額）に当たった（上限を上げずに止まり、当たった数を報告に書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 差分が、取得のスクリプト・そのワークフロー・morning.md を組み立てるスクリプト・それらのテスト・docs/notes/github-actions.md・docs/logs・docs/decisions/ の外に出る

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（投稿数と費用の表、節の見本の場所、起票した issue の番号、変えたファイルの一覧、「判断が必要なこと」にマージの可否と上限の値）
- マージは冒頭の「マージ:」の行のとおり（cloudflare へは入れない。ログは CLAUDE.md「作業ログ」節のとおり）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1210-CBL-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-10）

- 0. 指示欄の末尾の行は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット・`CBL` の重複（`git log --all -E --grep 'CHAT-[0-9]{4}-CBL-'`・`docs/logs/CHAT-*-CBL-*.md` の履歴）: なし
- CLAUDE.md は起動時から変わっていない（`git log HEAD..origin/cloudflare -- CLAUDE.md` が0件）
- 作業ブランチ: ローカル・リモートとも `work/1210-cbl` が無かったので `git checkout -b work/1210-cbl origin/cloudflare`
- 指示文の issue の state: #689 は closed（指示文の前提どおり。経緯の参照なので止まらない）

### 手順1: 洗い出しと記録

- issue の検索（`search/issues`、is:issue、クローズ済みを含む）: 「X API」「cyber_forecast」「朝の報告」「morning.md」「claudeai」「claudedevs」「Claude 公式」。
  同じ論点は #689（closed、@cyber_forecast）だけ。open の #700（R_候補の行を朝の報告に出す）・#741（note の新着記事）は別の論点。「claudeai」「claudedevs」は0件
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の7本）で、変えるファイルに触れるもの:
  - work/1103-ryo5: docs/notes/github-actions.md の `fetch-x-posts.yml` の行（今回は `fetch-cyber-forecast.yml` の行と「run-daily.yml」の節。別の行）
  - work/1209-rsc: docs/notes/github-actions.md の `research-candidates.yml` の行（別の行）と docs/decisions/automation.md の末尾の自分の節（別の節）
  - work/1115-rsc-autowrite: docs/decisions/automation.md の末尾の自分の節（別の節）
  - スクリプト・ワークフロー・テストに触れるものは無い。同じ行・関数・節ではないので止まらない
- 前提の「要確認」の実物:
  - `fetch-cyber-forecast.yml` を呼ぶのは `run-daily.yml` のジョブ `xcyber`（`dry_run: ${{ !inputs.scheduled }}`・`scheduled`）と手動（`dry_run` 既定真）の2つ（`git grep` で確かめた）。前提どおり
  - `scripts/fetch_cyber_forecast.py`: 全期間検索 `from:cyber_forecast`、直近48時間（`WINDOW`）、印 `CYBER_FORECAST_POST`・`CYBER_FORECAST_RESULT`、上限 `MAX_READS = 100`・`MAX_COST = 1.0`、状態なし、Secret `X_BEARER_TOKEN`。前提どおり
  - 読み取り側は mj の `scripts/morning_report.py`（mj-logs の同期が mj のクローンから呼ぶ）。`cyber_section` がジョブ `xcyber / fetch` のログを読み、`CYBER_SHOW`（36時間）の投稿を7節に書く。9節（常設 issue）まである。前提どおり
  - X API の単価: `scripts/fetch_x_posts.py` の `COST_PER_READ = 0.005`（コメント「他人の投稿の読み取り1件(USD、2026-10-10 に Pricing で確認)」）。`fetch_cyber_forecast.py` はこの定数を使う。expansions を付けないので写真など（`COST_PER_MEDIA`）は掛からない
  - 時間切れ・5xx の再試行: 既存（`fetch_x_posts.call`・`checked`）は再試行せず、`RuntimeError` で結果の行を error にして終わる。そろえて再試行は足さない
- docs/decisions/automation.md に上の決定と矛盾する既決は無い（2026-11-19 THI-01・11-20 THI-02 は @cyber_forecast の同じ形の決定で、矛盾しない）
- 起票: #743「Claude 公式の X（@claudeai・@claudedevs）の投稿を毎朝取り、朝の報告に出す」（ラベル 分野: 自動化・状況: 対応中）。着手中のコメントを付けた
- 決定6項目を docs/decisions/automation.md の末尾に `## 2026-12-10（CHAT-1210-CBL-02、#743）` で足した（実装が未マージであることを5項目めに書いた）

## 報告

- 状態: 対応中
- ブランチ: work/1210-cbl
- ログ: https://github.com/retroeater/mj/blob/work/1210-cbl/docs/logs/CHAT-1210-CBL-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1210-cbl
- 確認用URL: なし
- マージ: 未
- issue: #743（起票）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7cac5f53）: https://github.com/retroeater/mj-logs/tree/main/guide/7cac5f53

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7cac5f53/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7cac5f53.md
