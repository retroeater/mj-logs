# GitHub Actions（ワークフロー）

GitHub Actions のワークフローの一覧・動き・手動実行と変更の手順・チャット側の扱い（#492）。
**正は `.github/workflows/`。本数はここに書かない。** 下の「ワークフローの一覧」の表と実物の一致は `scripts/tests/test_workflows_table.py` が確かめる
（ワークフローを足す・消すときは、同じコミットで表の行も足す・消す）。

ここに置かないもの（各文書を見る）:

- 予約の起動を行う Worker `mj-scheduler`（入力 `scheduled`）: `docs/notes/scheduler-worker.md`
- 本番反映（Workers Builds）とビルドの失敗: `docs/notes/cloudflare.md`「本番反映（デプロイ）の仕組み」「ビルドが Cloning で失敗したとき」
- 自動化の決定: `docs/decisions/automation.md`
- 各ワークフロー固有の手順: 表の各行が挙げる文書（`docs/notes/live-channel-write.md`・`docs/notes/sns-book.md`・`docs/notes/sitemap-lastmod.md` など）
- クラウドセッションでの起動（GitHub MCP の `actions_run_trigger`）: `docs/notes/cloud-sessions.md`「gh の代わりに GitHub MCP」

## ワークフローの一覧

実行の契機と内容。

| ワークフロー | 内容 |
|---|---|
| `regenerate-page.yml` | 生成スクリプト・対応する`.js`・`scripts/lib/**`の変更のpushと、手動実行・ほかのワークフローからの呼び出し（毎週月曜の `all` は `run-weekly.yml` の `fetch-youtube.yml` から、毎朝の `log_pages` は `run-daily.yml` の `logpage` から）。ページを再生成してコミットする。シートは Sheets API（Secret `SHEETS_READER_SA_KEY`、#557）で読み、手動実行の入力 `dry_run`・`compare_ref`・`check` で書かずに確かめる（`workflow_call` も `dry_run` を持つ。2026-11-13、CHAT-1113-LGV-37）。job `regenerate` は 20 分で打ち切る（`timeout-minutes`、2026-11-05、#298）（詳細は下の「regenerate-page.yml」） |
| `fetch-youtube.yml` | 毎週月曜03:00 JST に `run-weekly.yml` から（入力 `scheduled`、2026-10-26 から。2026-11-02 までは 02:00。cleanup-logs の後）と手動実行（書かない道筋は無い）。2026-10-16 に `regenerate-page.yml` の週次の `all` から移した（#564 の段③-4）。保険の予約実行（毎週月曜05:37 JST）は 2026-11-01 に外した。YouTube のチャンネル情報（`scripts/fetch_youtube_channels.py`→`data/youtube_channels.json`、#3）と帰り道の動画の情報（`scripts/fetch_youtube_meta.py`→`data/youtube_meta.json`、#194）を取得してコミットし、`regenerate-page.yml` を `all`（入力 `wayhome` を真）で呼ぶ。取得が失敗しても既存のデータで生成し、最後のジョブで失敗にする。帰り道の一覧の OGP 画像と帰り道の知らせ（シートにあって YouTube の情報が無い回・見られなくなった回）は `regenerate-page.yml` が行う（#340。新しい回の知らせは 2026-12-01 から毎朝の `check-wayhome.yml`） |
| `regenerate-saikyo.yml` | 毎朝 `run-daily.yml` から `update-sns-book` の後に（`workflow_call`、2026-10-16 から。`check-image-links` と並行。2026-11-05 までは `check-image-links` の後、2026-10-15 までは検知の完了の `workflow_run`）と手動。`regenerate-page.yml` を `workflow_call` で呼び、saikyo_pages と pro_pages を再生成する（pro/ の今後の予定は saikyo/ の生成物から最強戦の卓を読むので、最強戦を作り直した後に続けて作り直す。`regenerate.py` の `RUN_LAST` で pro_pages が後。2026-11-30 の決定 S8、CHAT-1130-PRP-27）。続けて質問欄の予定のデータ（`ask_data_schedule`、`workers/ask/data-schedule.json`。pro/plans.json を読むので pro_pages の後）も作り直す（pro/ と AI 検索が同時に新しくなる。2026-11-30、CHAT-1130-PRP-30）。差分が無ければコミットしない（#537）。pro_pages・ask_data_schedule が失敗したとき（放送対局のシートが読めないなど最強戦と関係ない原因でも）は、saikyo/ をコミットしたうえで「最強戦の再生成」が失敗になる（`regenerate.py` の飛ばす扱い）。再生成の前にジョブ `abema` が ABEMA ブックの【2】を作り直す（`scripts/update_abema_book.py`、失敗しても再生成は動く。手動実行の入力 abema・regenerate、#425・`docs/notes/abema-book.md`）。ジョブ `abema` は ABEMA の新しい回が出たかも確かめ、予約の起動〈run-daily が渡す `scheduled`〉では JST の土曜だけ動いて #572 に知らせる（手動実行は知らせずに実行サマリへ、#572・`docs/notes/abema-book.md`「新しい回の検知」）。書くのは依存を入れないジョブ `abema_notice`（#668） |
| `update-live-channel.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-10-16 から。それまでは Worker `mj-scheduler` から 04:00 JST）と手動。保険の予約実行（毎日06:43 JST）とそのゲートは 2026-11-01 に外した（`docs/notes/scheduler-worker.md`「保険の予約実行のゲート（update-live-channel）」）。/live の3層（#438）を毎日更新し、`regenerate-page.yml` を `workflow_call` で呼んで /live・title/・pro/（個別ページの今後の予定）・r/（シート「R_良栄」の直し、#657）・質問欄の予定のデータ（`workers/ask/data-schedule.json`、#654）を作り直し、最後に `sync-yotei.yml` を呼んで予定表と放送対局の公開カレンダーを更新する（#404。手順・入力は `docs/notes/live-channel-write.md`「7. 毎日の取り込み」「チャット側の指示」） |
| `sync-yotei.yml` | `update-live-channel.yml` から層1の取り込みの後に（`workflow_call`、毎朝の run-daily から。2026-10-16 に update-live-channel の job yotei を切り出した、#564 の段③-3）と手動（入力 `apply`・`calendar_apply`・`calendar_max_delete`、既定は書かない）。連盟の予定表を予定表のスプレッドシートの【1】【2】【3】へ取り込み、放送対局の公開カレンダーへ同期する（#448、`docs/notes/yotei-sheet.md`。カレンダーに書くのは予約の起動と `calendar_apply` のときだけ） |
| `check-image-links.yml` | 毎朝 `run-daily.yml` から `update-sns-book` の後に（入力 `scheduled`、2026-10-16 から。2026-11-05〜11-10 は毎週月曜の `run-weekly.yml` からで、更新の前の値を検知して #352 を誤って開いたので戻した。それより前は Worker から 04:30 JST） 連盟プロ pro/ の在籍者の X の画像（ジョブ `check`。「プロ」シートと SNS ブックの値を `_80x80` で見る。2026-11-01 の pro/ の公開の準備で `jpml_pros.html` から移し〈#641〉、2026-12-03 にページではなく元の値を見るようにした〈#139〉。HTTP の 404・410 の URL は `data/broken_images.json` に書き、依存を入れないジョブ `gone_list` が実行ブランチへ push し（`check` は書き込みの権限と checkout の認証を持たない、#668 と同じ考え）、pro/ の生成が画像なしにする〈#257。一覧が変わったときと7日ごとだけ書く。前回の2倍かつ +20件を超えて増えたら書かずに警告。仕組みは `scripts/lib/broken_images.py`〉）・最強戦の選手写真（ジョブ `saikyo`）・SNS ブックの実効の値の全行の画像（ジョブ `sns_book`、`check` の後に動く。X は `_400x400` だけ。`scripts/check_sns_book_images.py`）のリンク切れを確かめ、常設issueに書き出す（`check` と `sns_book` は「画像リンク切れの検知結果」の本文の自分の節だけを書き換え、全節で切れが無いと閉じる。閉じた後に切れが出たら、新しく作らずに常設の #352〈ラベル `種類: 常設`〉を開き直す〈2026-10-14 から〉。`saikyo` は別の issue）。手動実行の入力 `dry_run`（既定は書く）で issue と `data/broken_images.json` を書かずに試せる。`check` だけを動かす保険の予約実行（毎週月曜03:00 JST）は 2026-11-01 に外した |
| `check-saikyo-unregistered.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-11-03 から。2026-10-26〜11-02 は毎週月曜02:00 JST の `run-weekly.yml` から。保険の予約実行〈毎週月曜06:50 JST〉は 2026-11-01 に外した）。最強戦の出場者で「プロ」「連盟プロ以外」から引けない人を常設issueに書く（#431、`docs/notes/saikyo-page-design.md`「8. 出場者の登録漏れの検知」） |
| `check-assets.yml` | `work/**` への push（`docs/`だけの push は除く。サイズを見る`docs/handover.md`・`docs/notes/chat-side-operations.md`・`docs/instruction-template.md`と、Python のテストが見る`docs/notes/`は含む。`cloudflare` では走らせない。マージは検査済みの SHA の fast-forward のため、#298）と手動実行。`.assetsignore`の漏れ（#133）と ガイド4文書〈CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md〉のサイズを検知し、chat-side-operations.md の純増（push は前の先頭、手動実行は cloudflare との merge-base と比べ、FLOOR〈警告域より 2KB 下、値は yml〉を超えて増えていれば警告。job は成功のまま、#492）と配信の上限との比（`check_asset_limits.py`、#387）を出す。最後に共通の部品のテスト（`node --test`、#564）と Python のテスト（`python3 -m unittest discover -s scripts/tests`。update-live-channel の「テスト」と同じで Secret を使わない、2026-11-27）を回す |
| `regenerate-sitemap.yml` | HTMLを含むpush。sitemapのlastmodをgitの最終コミット日にそろえてコミットする（#265、`docs/notes/sitemap-lastmod.md`） |
| `cleanup-logs.yml` | 毎週月曜03:00 JST に `run-weekly.yml` から（入力 `scheduled`、2026-10-26 から。2026-11-02 までは 02:00。毎日にすると #357 に同じ一覧の通知が毎日付くので週次に残す。保険の予約実行〈毎週月曜06:23 JST〉は 2026-11-01 に外した）。7日を過ぎた作業ログを片付け（削除は `commit-push` の部品でコミット）、条件外のものを #357 に通知する（無ければ失敗） |
| `check-meibo.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-11-03 から。2026-10-26〜11-02 は毎週月曜02:00 JST の `run-weekly.yml` から。保険の予約実行〈毎週月曜05:07 JST〉は 2026-11-01 に外した）。連盟員名簿と「プロ」シートの在籍者の不一致を常設 issue「名簿と「プロ」シートの不一致」に書く（ジョブ `meibo`）。あわせて最新の期の Ampai の URL が Ampai のブックに無ければ常設 issue「Ampai の URL が無い期」に書く（ジョブ `ampai`、`scripts/check_ampai.py`、#548）。どちらも閉じた常設 issue を開き直す（下の「共通の部品」の `upsert-issue`） |
| `sync-birthday-calendar.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-11-03 から。2026-10-26〜11-02 は毎週月曜02:00 JST の `run-weekly.yml` から。保険の予約実行〈毎週月曜05:17 JST〉は 2026-11-01 に外した）。名簿の誕生日をGoogleカレンダーへ同期する（#379、`docs/notes/birthday-calendar.md`） |
| `fetch-gsc.yml` | 毎月1日02:00 JST に `run-monthly.yml` から（入力 `scheduled`、2026-11-01 から。2026-11-01 は 03:00）と手動。保険の予約実行（毎月1日06:00 JST）は 2026-12-01 に外した。Search Console の検索パフォーマンスを `docs/gsc/` に取り出し、robots.txt の差分を #304 に知らせる（#269）。同じ run-monthly から、export の後に task=inspect-monthly でも呼ばれ、月次の URL 検査（1,900件）を行う（ジョブ `inspect`、#458。2027-01-01 から） |
| `fetch-redirect-counts.yml` | 毎月1日02:00 JST に `run-monthly.yml` から（入力 `scheduled`、2026-11-01 から。2026-11-01 は 03:00）で `fetch-gsc.yml` の後。保険の予約実行（毎月1日06:30 JST）は 2026-12-01 に外した。ほかに手動（入力 `dry_run` 既定真・`month`）。`docs/notes/redirects.md`「棚卸しの対象」の転送元ごとの件数を Cloudflare の GraphQL Analytics API から前月分だけ取り、`docs/redirect-counts/<YYYY-MM>.csv` にコミットして #568 にコメントする（`scripts/fetch_redirect_counts.py`、Secret `CF_ANALYTICS_TOKEN`・変数 `CF_ZONE_ID`）。ファイル冒頭の `ENABLED` が `'true'` でないあいだは予約実行も dry-run |
| `convert-x-posts.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-11-03 から。2026-11-02 は毎週月曜02:00 JST の `run-weekly.yml` から。`mode=all`・既定のモデル・取得の後）と手動（GitHub の schedule は持たない）。3層のブックの【1】元データ（X の投稿）から【2】自動変換後を作る（#367、`scripts/convert_x_posts.py`、Secret `ANTHROPIC_API_KEY`・`GOOGLE_PLACES_API_KEY`〈無ければ Places を飛ばす〉・`LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`）。入力 `mode`（all: 【1】のうち【2】に無い投稿を【2】へ／stations: 【2】の既存の行の「駅」「駅の候補」「要確認」「要確認の理由」だけを、今の「駅」と理由に書かれた駅から計算し直して書き換える〈どの API も呼ばない。駅の一覧を取り直したときに使う〉／closed: log/ の店の place_id ごとに Place Details〈項目 `businessStatus` だけ〉を呼び、`CLOSED_PERMANENTLY` の place_id だけで「閉業」シートを書き直す。Place Details の後に、log/ で自動で外した確かめる投稿の一覧〈本文の語（催事・再掲）で外した投稿〈投稿 ID・日付・投稿者・店名・語〉と店名が空の投稿〈投稿 ID・日付・投稿者・駅〉の2つの節。閉業の店の投稿を除く。dry-run・Place Details の失敗でも出す〉を出し、常設 issue「ログ: 確かめる投稿」の本文を workflow_call の出力 `issue_body`・`issue_close` で返す〈書くのは `run-monthly.yml` の `closed-issue`。このワークフローは issues の権限を持たない。CHAT-1107-LGV-08・10、docs/notes/log-page.md「載せない投稿・店」〉〈#664、毎月1日に `run-monthly.yml` から。上限 2,500回・1分 500回まで。失敗・外す店が 10% を超えるときは書かない。docs/notes/log-page.md〉）。Places は Text Search の place_id だけを取り（項目 `places.id`、2026-10-29 から）、駅・駅の候補・都道府県は本文の駅を国土数値情報の駅の一覧で確かめて決める（Google の駅名・座標は使わない。docs/notes/log-stations.md）。【2】の「Places の店名」の列は 2026-10-29 に消し、既存の行の駅は Claude Haiku で読み直した本文の駅で書き直した（一度きりの mode の reread・relist、CHAT-1029-LGN-07・08。使い終えて外した）・`models`（既定 `claude-sonnet-5-5`）・`limit`・`dry_run`（既定真: どの API も呼ばず、シートにも書かず、鍵・タブ・見出しと予定の回数・費用だけを出す）。名前は SNS ブックの X の ID から引き、【1】のアカウントのうち無い人がいれば止まる。上限はスクリプトの定数（Claude $3・Places 2,000回〈1件1回〉）で、届くか Places が失敗したら止まる。all は50行ごとに【2】へ書き、足す行の「表示」は判定が飲食店で要確認でなければ Y、ほかは N（2026-10-27 から。既存の行は変えない）。【1】【3】には書かない。旧「ログ」を読む compare・log-layer3・relookup は 2026-10-21 に外した。本文はジョブのログに出さない |
| `fetch-x-posts.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-11-03 から。2026-11-02 は毎週月曜02:00 JST の `run-weekly.yml` から。既定の2人〈it_uesama・retroeater〉を【1】の人ごとの最も新しい投稿日から今まで）と手動（GitHub の schedule は持たない）。本人の写真付きの投稿を X API の全期間検索 `from:<handle> has:images -is:retweet -is:reply` で `next_token` が無くなるまで読み、書き込み先のブック（3層）の【1】元データに API の値のまま足す（同じ投稿 ID は足さない。X API を呼ぶ前に見出しを書いて権限を確かめる）（#367、`scripts/fetch_x_posts.py`、Secret `X_BEARER_TOKEN`・`LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`）。入力 `handles`（`handle@YYYY-MM-DD` で人ごとの期間の初め）・`start_time`・`end_time`（now 可）・`since_latest`（期間の初めを【1】の人ごとの最も新しい投稿日にする）・`dry_run`（既定真: X API を呼ばず、シートにも書かず、鍵・ブック・【1】の見出しと予定の件数・費用だけを出す）。件数・費用の上限はスクリプトの定数（1,200件・$6。費用は expansions で返る写真なども数える〈1件 $0.005、2026-11-22 からの請求〉。次のページは残りの件数と、残りの費用を1投稿の最悪の費用〈投稿＋写真4件 $0.025。4件は見込みで、2026-11-23（UTC）に1投稿で6件が返ったように超えることがある〉で割った件数の小さい方に縮める。has:images なので1投稿に写真1件ずつでも1回 約580件で $6 に届き、1,200件までは読めない）。名前は SNS ブックの X の ID から引き、無い人がいれば止まる。旧「ログ」を読む ids・timeline・both・log は 2026-10-21 に外した。【2】【3】には書かない。本文はジョブのログに出さない |
| `check-wayhome.yml` | 毎朝 `run-daily.yml` のジョブ `wayhome` から `live` の後に（入力 `scheduled`、2026-12-02 の朝から）と手動（入力 `dry_run` 既定真: issue に書かず、書くはずの本文を実行サマリに出す。新しいワークフローなので作業ブランチでは run-daily から呼んで確かめる。GitHub の schedule は持たず、Worker の起動の表にも載せない）。/live の層1の帰り道の回で帰り道シートに無いもの（新しい回）を常設 issue「帰り道の新しい回」（#545）に知らせる（`scripts/check_wayhome.py --scope daily`、Secret `SHEETS_READER_SA_KEY`）。YouTube の情報の取得・再生成・コミットはしない。前回の状態（コメントの末尾の注記）は週次の `regenerate-page.yml` と共有し、自分の種類だけを比べて前回と変わったときだけ書く（`docs/notes/video-wayhome.md`「新しい回を追加する手順」） |
| `fetch-cyber-forecast.yml` | 毎朝 `run-daily.yml` のジョブ `xcyber` から（入力 `scheduled`、マージ後の朝から）と手動（入力 `dry_run` 既定真: X API を呼ばず、式・期間・上限だけを出す。GitHub の schedule は持たず、Worker の起動の表にも載せない）。国家サイバー統括室（@cyber_forecast）の直近48時間の投稿を X API の全期間検索 `from:cyber_forecast`（返信・リポストを含む。expansions なし、数値 ID を引かない）で読み、ジョブのログに1投稿1行（印 `CYBER_FORECAST_POST`）と結果の行（`CYBER_FORECAST_RESULT`）で出す（#689、`scripts/fetch_cyber_forecast.py`、Secret `X_BEARER_TOKEN`）。状態は持たず毎回48時間を取り直す。上限はスクリプトの定数（100件・$1）。ファイル・シート・issue には書かず、mj-logs の同期がこのログを読んで morning.md の7節に書く（下の「run-daily.yml」）。本文は公開の注意情報なのでログに出す |
| `ask-weekly.yml` | 手動だけ（schedule・workflow_call を持たず、Worker の起動の表にも載せない。予約実行は Worker `mj-ask` の cron〈月曜 3:00 JST〉）。名前「AIボットの週次書き出し」。`POST https://ryoei.pro/api/ask/weekly` を Secret `ASK_WEEKLY_TOKEN` の Bearer で1回呼び、質問欄の週次の書き出し（ブックへの追記と90日の削除）を再実行して、応答の要約を実行サマリーに出す。HTTP 200 以外か `sheet` が null なら failure（#654、`docs/notes/ask-worker.md`「週次の cron」） |
| `security-check.yml` | 手動だけ（schedule を持たず、Worker の起動の表にもまだ載せない。月1回の起動は #564 の段④の後に足す）。zizmor（ワークフローの設定）・pip-audit（CI の Python の依存。組は `scripts/ci_requirements.py` がワークフローの `packages:`・`pip install` の行から集める）・履歴の鍵の走査（`scripts/scan_secret_history.py`、既知の当たりは `data/security/known-history-hits.txt`）を Job summary に書く。読むだけで Secret を使わない。履歴に新しい当たりがあるときだけ失敗にする（値は出さない）（#598、`docs/notes/security.md`） |
| `check-sheets-reader.yml` | 手動だけ（schedule・push・workflow_call を持たず、Worker の起動の表にも載せない）。コードが ID を持つ全ブック（`scripts/check_sheets_reader.py` の `BOOKS`）を、ログインなし（gviz・htmlview）と読み取り用サービスアカウント `sheets-reader`（Secret `SHEETS_READER_SA_KEY`、スコープ `spreadsheets.readonly`、Sheets API の `spreadsheets.get`・`values.get`）の両方で読み、ブックごとに成否・タブの数・各タブの行数と列数と、期待どおりか（専用フォルダのブックは `FOLDER_PUBLIC`〈2026-10-21 から偽〉に従いログインなしで読めない・名簿はログインなしで読める・検証用のブックは読めない）を実行サマリーに出す（#557、`docs/notes/sheets-reader.md`）。出すのは題・タブ名・行数・列数と要求の成否だけ（値・見出し・メールアドレス・プロジェクト ID は出さない。認証の action は `export_environment_variables: false`）。結果にかかわらず成功で終わる（認証の情報を読めないときだけ失敗） |
| `research-candidates.yml` | 手動と、毎朝 `run-daily.yml` のジョブ `sokuho` から（`workflow_call`、kind D だけ、2026-11-05 の朝から。schedule・push は持たず、Worker の起動の表にも載せない）。Claude API の Web 検索・Web 取得で出典付きの候補を作り、R_候補 の「候補」タブに追記する（CHAT-1031-RSC-02、`scripts/research_candidates.py`、Secret `ANTHROPIC_API_KEY_ONEOFF`〈専用のワークスペースのキー、2026-11-23〜〉・`LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`）。入力 `kind`（A: 「連盟プロ以外」の名前かな〈#628〉／B: 「最強戦」の順位が空の卓の順位〈#630〉／C: 「タイトル」の日付が年だけの期の決勝の最終日〈#408〉／D: キンマweb の最強戦のテキスト速報の順位・結果〈#666。API を使わずプログラムで読み、新しい速報が無ければシートを読まない〉）・`lookback_hours`（D だけ。公開からこの時間以内の速報を読む、既定 30）・`source`（api／official〈B だけ。API を使わず旧公式の結果一覧〈2013〜2021年度の9ページ〉から当てる〉）・`years`（B だけ）・`targets`・`limit`・`model`（Haiku 5.5・Sonnet 5.5・Opus 5.5）・`max_cost`（$5 以下）・`max_uses`（Web 検索・取得の回数、10 以下）・`min_year`（C だけ）・`skip_found`（どれかのモデルが候補を出した対象を飛ばす）・`recheck`・`dry_run`（既定真: API を呼ばず、シートにも書かず、対象と見込みの費用だけを出す）。仕組みは docs/notes/research-candidates.md |
| `sync-dojo-calendar.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-10-16 から。それまでは Worker から 04:15 JST。保険の予約実行〈毎日07:12 JST〉は 2026-11-01 に外した）。道場部ゲストの告知画像を読み、カレンダーへの追加分と新規ゲスト・当月誕生日を #426 に知らせる（同期が失敗したとき・最新の月に道場部ゲストの見出しが無いときもその旨を知らせる、#472・#390）。新しい月の書き込みは手動実行のときだけで、保存した読み取り結果を使う。書き込み済みの月の画像が差し替わったときは、当日以降を自動で直して知らせる（変更3件以上・照合できない名前があれば通知だけ）（#390、`docs/notes/dojo-guest-calendar.md`） |
| `cleanup-branches.yml` | 毎朝 `run-daily.yml` から（入力 `scheduled`、2026-10-16 から。それまでは Worker から 04:20 JST。保険の予約実行〈毎日07:53 JST〉は 2026-11-01 に外した）と手動。マージ済みで先頭が24時間より前の `work/*` を削除する（#440、`scripts/delete_merged_branches.py`） |
| `check-build-failure.yml` | Workers Builds の check-run の完了（`check_run`、既定ブランチのファイルだけが働く）と手動（入力 check_run_id・dry_run）。名前が「Workers Builds:」で始まる failure で、コミットが cloudflare に入っていて、Cloudflare のビルドの API でブランチが cloudflare（本番のトリガー）ならジョブを失敗させて失敗通知メールで知らせる。確かめられないときも知らせる（`scripts/check_build_failure.py`、Secret `CF_BUILDS_TOKEN`、#561・#634、`docs/notes/cloudflare.md`「ビルドが Cloning で失敗したとき」）。それ以外の起動はジョブが skipped で残る（1日約100回）。2026-10-13 に有効化（`NOTIFY_ENABLED: 'true'`。cloudflare での手動実行 run 38415024219・38415113000・38415117501 で判定とジョブの失敗を確かめた）。bot（GITHUB_TOKEN）の push のコミットの check-run では `check_run` が起動しないので（GitHub の決まり、#711）、ジョブ `patrol` が `run-daily.yml` の `builds` から（`workflow_call`、入力 dry_run）と手動（check_run_id を空に、入力 since・until・dry_run）で、期間（既定は直近24時間）に完了した bot のコミットの「Workers Builds:」の failure を見回る（`scripts/check_bot_builds.py`。下の「run-daily.yml」） |
| `update-sns-book.yml` | 毎朝 `run-daily.yml` から `update-live-channel` の後に（入力 `scheduled`、2026-10-16 から。それまでは Worker から 04:10 JST）と手動（mode: check / init / update、dry_run 既定）。SNS ブックの【1】【2】【3】を書き、【3】のページが使う値が変わった日は `regenerate-page.yml`（all）を呼ぶ（`scripts/update_sns_book.py`、#514、`docs/notes/sns-book.md`） |
| `run-daily.yml` | 毎日04:00 JST に Worker `mj-scheduler` から（入力 `scheduled`、2026-10-16 の朝から）と手動（`scheduled` は Worker 用で、手では付けない）。毎朝の本を1本にまとめ、`update-live-channel` → `update-sns-book` → `regenerate-saikyo`・`check-image-links`（この2つは並行）を `needs` で順に（`update-sns-book` から後は前が失敗しても `!cancelled()` で動く）、`sync-dojo-calendar`・`cleanup-branches` を並行に、2026-11-03 からは `check-meibo`・`sync-birthday-calendar`・`check-saikyo-unregistered`・`fetch-x-posts` → `convert-x-posts`（run-weekly から移した）も並行に、2026-11-05 からは `research-candidates`（ジョブ `sokuho`、kind D、#666）も並行に、2026-11-14 からは `convert-x-posts` の後に `regenerate-page` の `log_pages`（ジョブ `logpage`、CHAT-1113-LGV-37）を、`fetch-x-posts` の後に `fetch-cyber-forecast`（ジョブ `xcyber`、#689）を、2026-12-02 からは `update-live-channel` の後に `check-wayhome`（ジョブ `wayhome`）を `workflow_call` で呼ぶ（#564 の段③）。最後にジョブ `logs` が mj-logs の同期を起動する（#563）。手動実行は書かない道筋だけ（各本に件数だけ・dry-run の入力を渡す。`regenerate-saikyo` だけは再生成し、差分があればコミットする。`logpage` は `dry_run` を渡してコミットしない）。どれか1本が失敗すると run-daily 全体が failure になり、Worker の朝の確かめ（#506）は run-daily の1行で知らせる（どの本かは mj-logs の status.md・morning.md のジョブ名で見る）。詳細と戻し方は下の「run-daily.yml」 |
| `run-weekly.yml` | 毎週月曜03:00 JST に Worker `mj-scheduler` から（入力 `scheduled`、2026-10-26 から。2026-11-02 までは 02:00）と手動（`scheduled` は手では付けない）。週次の本を1本にまとめ、`cleanup-logs` の後に `fetch-youtube` を `workflow_call` で呼ぶ（#564 の段④。ほかの5本は 2026-11-03 から `run-daily.yml`）。並行に job `webanalytics`（Web Analytics の訪問数、#653）。手動実行は書かない道筋だけ（`fetch-youtube` は飛ばす）。詳細と戻し方は下の「run-weekly.yml・run-monthly.yml」 |
| `run-monthly.yml` | 毎月1日02:00 JST に Worker `mj-scheduler` から（入力 `scheduled`、2026-11-01 から。2026-11-01 は 03:00）と手動（`scheduled` は手では付けない）。月次の本を1本にまとめ、`fetch-gsc` → `fetch-redirect-counts` を `needs` で順に `workflow_call` で呼ぶ（後は前が失敗しても `!cancelled()` で動く、#564 の段④）。`fetch-gsc` の後に、`fetch-redirect-counts` と並行して URL 検査（`fetch-gsc` の task=inspect-monthly、ジョブ `inspect`、#458、2027-01-01 から）も呼ぶ（約3.3時間かかり、run-monthly の終わりは 05:30 JST ごろ）。2026-12-01 からは `convert-x-posts` の `mode=closed`（ジョブ `closed`、#664）も並行に呼び、その出力で `closed-issue` が常設 issue「ログ: 確かめる投稿」を書く（CHAT-1107-LGV-10）。手動実行は `fetch-gsc`（export と URL 検査の `inspect`）を飛ばし、`fetch-redirect-counts`・`closed` を dry-run で動かす。詳細と戻し方は下の「run-weekly.yml・run-monthly.yml」 |

- `scripts/sync_all_logs.py`（#298）: `origin/cloudflare` と未マージの `origin/work/**` のすべてについて、ログ・ガイド文書を mj-logs の作業ツリーへ写す・消す（commit・push はしない）。同じログが複数の ref にあるときは、その ref でそのファイルを最後に変えたコミットの日時がいちばん新しい ref の版だけを写す（名前順で後の ref の古い版が上書きしないように。cloudflare 側に新しい版があれば、mj-logs に写っている作業ブランチの古い版も置き換える。2026-12-03、#704）。mj-logs 側の `sync-from-mj.yml` から呼ぶ。写す直前に鍵の形（`scan_secret_history.py` の正規表現）を当て、当たったログ・ガイド文書は写さない（ログは mj-logs の前の版が残る。ガイド文書は新しい `guide/<SHA>/` から欠け、古いフォルダにだけ残る。`CLAUDE.md` などログの末尾からリンクする文書なら、そのリンクは切れる）。パスと種類だけを `::error::` と mj-logs の `actions/secret-scan.tsv`（実行ごとに作り直す）に出し、`morning_report.py` が `actions/morning.md` の8節に載せる。終了コードは変えない（非 0 だと `sync-from-mj.yml` の step がほかのファイルも push しないため。2026-11-30）
- mj-logs の `.github/workflows/sync-from-mj.yml`（#298）: Worker `mj-scheduler` から mj に push があった直後（`pushed_at` が6分以内の毎分の回、`docs/notes/scheduler-worker.md`「動き」）と、手動実行・毎日03:41 JST の予約実行（保険）で起動し、mj を blobless でクローンして `scripts/sync_all_logs.py` と `scripts/actions_status.py --repo retroeater/mj` を動かし、mj-logs 自身へ push する（mj を読むのは mj-logs の Secret `MJ_READ_TOKEN`）。mj の Actions の分を使わない。2026-10-07 から写しはこれだけ（mj の `sync-logs.yml` は 2026-10-21 に削除した）。push が拒否されたら origin/main に戻して写す・書き出すをやり直す（3回まで）
- `scripts/actions_status.py` の GitHub API の呼び出し（`get()`）は、5xx・タイムアウト（接続の失敗を含む）を5秒・10秒あけて最大3回取り直す。4xx はすぐ失敗にする（CHAT-1016-ACF-24）

## regenerate-page.yml

GitHub Actions (`.github/workflows/regenerate-page.yml`) が、`scripts/generate_*.py` / 対応する `.js` / `scripts/lib/**` の変更をcloudflareブランチへのpushで検知し、自動で再生成・コミットする（`chore: regenerate <ページ名>.html via GitHub Actions`）。検知はpushに含まれる全コミットの範囲（`github.event.before`〜`github.sha`）の差分で行う（#167）。手動実行（workflow_dispatch）も可能。毎週月曜の`all`は`run-weekly.yml`（03:00 JST）の`fetch-youtube.yml`が YouTube の情報を取得した後に呼び、差分がなければコミットしない（#103）。`regenerate-page.yml`を直接`all`で手動実行したときは YouTube の情報を取得しない（取得するときは`fetch-youtube.yml`を手動実行する）。帰り道の一覧の OGP 画像と帰り道の知らせは、直接の`all`と`fetch-youtube.yml`からの呼び出し（入力`wayhome`）のときだけ動く。帰り道の一覧の OGP 画像の Pillow は `scripts/requirements-ogp.txt` の版とハッシュで入れる（`--require-hashes`、2026-10-31）。`table.js`・`leagues.js`はルート直下の`*.js`に該当するためpushでワークフロー自体は起動するが、どのページ名にも一致せず対象0件で終わる（HTMLに焼き込まれないため実害なし）。`regenerate.py`は出力がディレクトリになるページ向けに`OUTPUT_OVERRIDES`（例: `wayhome_episodes` → `"wayhome/"`）を持ち、コミット・lastmod更新対象のパスとして返せる（#162）。ワークフローの`git add`は`-A --`で削除も拾い、`sitemap*.xml`をまとめて対象に含める。**1ページの生成が失敗したら、`regenerate.py`がそのページの途中の出力を戻して飛ばし、残りのページを生成する**（失敗の種類では分けない。生成の前の作業ツリーを一時の index で tree オブジェクトに取り、失敗したら増えたファイルを消して変わったファイルを戻す。前のページが変えた共有のファイルは前のページの出力に戻る）。コミット対象と`check_asset_limits`は成功したページだけで出し、飛ばしたページがあれば終了コード 3（`SKIPPED_EXIT`）を返して、飛ばしたページと理由（生成スクリプトの出力の最後の行）を stderr とジョブのサマリに出す。ワークフローは成功したページをコミット・push してから、最後のステップ「飛ばしたページを報告」で失敗にする（失敗通知メールを保つ。常設issueは作らない）。そのステップの注釈（`::error::`）の1行目は「生成に失敗したページを飛ばしました: <ページ名>, …」で、ページ名は`regenerate.py`がステップの出力`skipped_pages`に出したもの（サマリは REST で読めないため。mj-logs の morning.md が失敗の行に添える、#563）。手動実行・週次・`workflow_call`（`update-live-channel.yml`・`regenerate-saikyo.yml`）・セッションの`regenerate.py all`も同じ扱い（#533。手動実行の `dry_run` だけは警告の注釈で返して失敗にしない、#635）。**2026-09-22 開発凍結（`docs/notes/books-freeze.md`）以降、`regenerate.py`の`FROZEN_FROM_ALL`が`"all"`から`books_pages`を外し（ページ名を指定すれば個別には動く）。「楽天の書影を取得」ステップは 2026-09-22〜12-03 は `if: false` で止めていたが、pro/ の書籍の面のために週次の `all` で取り直すよう戻した（2026-12-03 の決定、CHAT-1203-PRP-49。読む列は ISBN13・タイトルだけ、`data/rakuten_books.json` に取得日 `fetched_on`〈中身が同じなら30日ごとにだけ書き直す〉）**

**同じ実行ブランチへの再生成は1本ずつ動く**（job `regenerate` の concurrency、組は `regenerate-page-<ref>`、`cancel-in-progress: false`・`queue: max`、#263）。`workflow_call` で呼ばれたときも効く（`github.ref` は呼ぶ側のもの。呼ぶ側の組〈`update-live-channel`・`update-sns-book`・`regenerate-saikyo`〉とは名前が違うので詰まらない）。`queue: max` が無いと待ちは1本で、3本目が来ると待っていた本が取り消される。job `regenerate` は `timeout-minutes: 20` で打ち切る（2026-11-05、#298。単独の `all` は 2026-11-04 のキャッシュの後 5〜6 分で、大きく超えるのは Sheets API の 429 の待ちで膨らんだ run）。切れると生成物はコミットされず、同じ job の後ろの帰り道の知らせも出ない（push 検知は次の push で、週次の `all` は翌週に作り直す）。入力 `target_page`・`github.event.before`・再生成したページの一覧は env で受け、`run:` に直接展開しない（#132。複数ページは `set -f` の下の単語分割と配列で渡す）

**シートは Sheets API で読む**（2026-10-21、#557。鍵は Secret `SHEETS_READER_SA_KEY`、`workflow_call` で呼ぶ側はすべて渡す。下の「権限と Secret の渡し方」）。Claude Code の環境には鍵が無いので、生成の確かめは手動実行の入力で行う:

- `dry_run`: 生成して、変わったファイルの名前と行数（`git diff --numstat`）だけを実行サマリに出す。サイトマップ・コミット・帰り道の OGP 画像と知らせは動かさない（値は出さない）。帰り道の手順（Pillow を入れる行を含む）は `if:` で飛ぶので、ランナーで Pillow を確かめる手段にはならない。確かめるときは cloudflare で `target_page: all`・`dry_run: false` を手動実行する（2026-11-04 の Pillow 13.0.0 で実施。作業ブランチでの実行は再生成のコミットがそのブランチに入るため使わない）
- `compare_ref`（`dry_run` のときだけ）: そのブランチ・コミットのコードでも、同じジョブの中で続けて同じ対象を生成し（`git worktree`）、両方の生成で変わったファイルのうち中身の違うものの名前と行数を出す（新旧の比べ。2026-10-21 の Sheets API への切り替えで、`compare_ref: origin/cloudflare` 相当で全ページの差分0を確かめた）
- `check`: `regenerate.py --check` で、各ページが生成で止まるかだけを確かめる（書かない、#551）

**確かめの結果は注釈で返し、ジョブは成功にする**（確かめ用の実行で失敗通知メールを出さない、#635。`scripts/regen_annotations.py`）。注釈の1行目は「compare: 差分あり N 件」「compare: 差分なし」（`compare_ref` の生成が失敗したら「、compare_ref の生成の終了コード N」が付く）・「check: 止まるページ N 件: <ページ名>, …」「check: 止まるページなし」で、2行目以降にファイル・止まる理由が続く。`dry_run` で飛ばしたページは「dry_run: 生成に失敗したページ: …」の警告になる。
読み方は `gh api repos/retroeater/mj/check-runs/<job_id>/annotations`（`job_id` は実行のジョブの ID）か、GitHub MCP の `get_job_logs` のログの `##[warning]`・`##[notice]` の行。`compare_ref` の参照が無い（例: 素の `cloudflare`。ランナーにあるのは `origin/cloudflare`）・ページ名の誤りなど、確かめ以前の失敗は今までどおりジョブを失敗にする

## run-daily.yml

毎朝の本を1本にまとめたワークフロー（#564 の段③。設計は [CHAT-1015-WFL-14 のログ](https://github.com/retroeater/mj/blob/56d8d22fb109bfc9c482e4ec00b366ed9af81e06/docs/logs/CHAT-1015-WFL-14.md)）。2026-10-15 に Worker の起動の表（`workers/scheduler/schedule.json`）を5行から run-daily の1行に切り替えた（初回は 2026-10-16 04:00 JST）。

- 並び: `live`（update-live-channel）→ `sns`（update-sns-book）→ `saikyo`（regenerate-saikyo）と `images`（check-image-links）を `needs` で並べ、`sns` から後は前が失敗しても `!cancelled()` で動く。`images` は SNS ブックの更新とその再生成の後のページ・値を見るため `sns` の後に置く（2026-11-05〜11-10 は run-weekly にあり、更新の前の値を検知して #352 を誤って開いた）。`saikyo` と `images` は書き込みを共有しない（`images` は読んで issue を書くだけ）ので並行（2026-11-05 までは `images` → `saikyo` の直列）。`dojo`（sync-dojo-calendar）・`branches`（cleanup-branches）と、2026-11-03 から run-weekly から移した `meibo`・`birthday`・`unregistered`・`xfetch` → `xconvert`（下の「run-weekly.yml・run-monthly.yml」）と、2026-11-05 から `sokuho`（research-candidates の kind D、#666。新しいテキスト速報が無い朝はシートを読まずに終わる、#662）は並行。`xfetch` の後に `xcyber`（fetch-cyber-forecast、#689。同じ `X_BEARER_TOKEN` で全期間検索〈1秒に1回まで〉を呼ぶので重ねない。`xfetch` が失敗しても `!cancelled()` で動く）。`live` の後に `wayhome`（check-wayhome。層1の更新を見るため。`live` が失敗しても `!cancelled()` で前の層1を見る。シートを読むのは帰り道タブ1回〈新しい回があればプロの名前と見出しも〉）。`xconvert` の後に `logpage`（regenerate-page の `log_pages`。`xconvert` が失敗しても `!cancelled()` で動き、【3】の直しを出す。読むのは3層のブックの4つのタブで、Sheets API の呼び出しは数回）。入れ子は最大3段（run-daily → update-live-channel・update-sns-book・regenerate-saikyo → regenerate-page）
- 権限は `permissions: {}` と job ごと（呼ばれる側は呼ぶ側の job を超えられない）、Secret は job ごとに呼ぶ本（入れ子の下を含む）が使うものだけを明示して渡す（下の「権限と Secret の渡し方」）。`concurrency` の組は `run-daily`（呼ばれる側の組とは名前が違い、詰まらないことを 2026-10-15 の手動実行で確かめた）
- 手動実行（`scheduled` なし）は書かない道筋だけ。各本に件数だけ・dry-run の入力を渡す（`regenerate-saikyo` だけは再生成し、差分があれば実行ブランチにコミットする）。書く手動実行は各本の画面で行う
- `logs` の前のジョブ `builds`（`check-build-failure.yml` のジョブ `patrol`、#711）は、ほかの本すべての後に（失敗しても `!cancelled()` で）、直近24時間に完了した、bot が cloudflare に入れたコミットの「Workers Builds:」の failure を見回る。bot のコミットは、リポジトリの活動の API（`GET /repos/{repo}/activity`、ref `refs/heads/cloudflare`、activity_type `push`）の push の先頭（`after`）のうち、committer が github-actions[bot] のもの（push した者が bot ならコミットは引かずに含める。first-parent の履歴では、人が作業ブランチで cloudflare を取り込んで push すると bot の push が2番目の親に回って取りこぼす、CHAT-1204-WKP-26）。push は期間の始めの2時間前から拾い、check-run は `filter=all`（やり直す前の失敗も見る。後で同じ Worker が成功していても知らせ、表の列に出す）。Worker ごとの一番新しい check-run が未完か、待ち始めの時点で push から30分未満で check-run がまだ1件も無ければ（push から最初の check-run まで 1626 秒かかった例がある）最長10分待ち、残れば「未完」として実行サマリに出すだけ。REST が引けなかったコミットは「確かめられず」でジョブを失敗させる（dry_run でも）。予約の起動では dry_run 偽で、失敗があればジョブ（と run-daily）が failure になり失敗通知メールが出る。`logs` の前に置くのは、結果を同じ朝の actions/morning.md の1節に載せるため（`logs` は `needs: builds` で、`builds` がほかの本すべてを `needs` に持つ）。所要は1回約25秒（2026-12-04 の作業ブランチの手動実行）
- 最後のジョブ `logs` は、ほかの本の後に（失敗しても `!cancelled()` で）mj-logs の `sync-from-mj.yml` を `workflow_dispatch`（ref `main`）で起動し、actions/morning.md を毎朝の運行の後に書き直す（#563。Worker の起動は mj に push があった直後の回だけのため）。トークンは Secret `MJ_LOGS_DISPATCH_TOKEN`（mj-logs の Actions の Read and write だけの fine-grained）を env で受ける。手動実行（作業ブランチを含む）でも起動する（同期は何度動いても同じ結果になる）。起動が失敗するとこのジョブと run-daily 全体が failure になる（ほかの本のジョブの結論は変わらない）
- 呼ばれた本の実行は run-daily の実行の中のジョブ（`live / update` など）になり、各本のファイルには実行が付かない。各本の run-name は各本の手動実行のために残す。保険の `schedule` は 2026-11-01 に外した（段④、CHAT-1101-WKP-05）
- mj-logs の morning.md は、失敗の行に失敗したジョブ名を書き（見る範囲の26時間に1節へ出る実行は、`actions_status.py` が引く各ワークフローの直近5回に入らなくても `morning_report.write()` がジョブを引く。#563）、所要時間の絶対値（600 秒）の判定は、ほかの実行の中央値が 600 秒未満の本だけに効かせる（run-daily は中央値との比で見る。`scripts/morning_report.py`）
- morning.md の「4. 初回成功」は cloudflare の実行だけで、それ以前の cloudflare の実行に success が無いものを出す（作業ブランチで成功してからマージした本も、cloudflare での最初の成功が出る、#563）
- morning.md の「3. 所要時間の異常」は cloudflare の実行だけを見る。中央値の基準（比・絶対値とも）は、判定する実行と同じ種類（cloudflare で、予約の実行〈題の先頭が `[scheduled]` か `event` が `schedule`〉かどうかがそろったもの）の直近20回だけから取る（手動の試しや作業ブランチの実行で予約の実行の基準が下がらないように、#563）。比の判定は「直近20回の中央値の3倍以上」と「中央値＋5分（`SLOW_MARGIN`）以上」の両方を満たすときだけ出す（中央値1分前後の本の3〜5分を出さない、#563）。run-monthly の予約の実行だけは中央値と比べず、固定の上限 270分（`FIXED_SLOW_SECONDS`）以上で出す（月1回で、URL 検査を組み込んだ約3.5時間の所要が中央値に届くまで約1年かかるため。ふだん約205分より3割ほど長い回で出て、URL 検査の手順の打ち切り 330分まで走った回は必ず出る。#564）。1・3・4節は開始か終了が直近26時間（`WINDOW`）の実行を見る（`in_window`。日をまたいで終わった run-monthly〈1日 02:00 開始・05:30 ごろ終了〉の最終結果を2日の朝の書き出しに載せるため、#564）。run-monthly の予約の実行は、開始から 270分未満の実行中を1節にも載せない（1日の朝の書き出しでは実行中のため。270分を超えた実行中は今までどおり1節に「in_progress」で載る）。2節の「遅れて実行」は開始の遅れなので、開始が26時間の内のものだけ。終了でも窓に入るので、1つの実行が載る期間は「26時間＋所要」になり、run-monthly の結果を1日の 05:30 より後に書き出した morning.md で読むと、2日の朝の書き出しにも重ねて載る。手動の run-monthly は gsc・inspect を飛ばして短いので、今までどおり中央値の判定
- 失敗の行のジョブのうち、失敗したステップが regenerate-page の「飛ばしたページを報告」のものは、そのジョブのログ（`GET /repos/{repo}/actions/jobs/{job_id}/logs`、Actions の Read）から `##[error]生成に失敗したページを飛ばしました:` で始まる行（注釈の1行目。`echo` の行は拾わない）を引いて「：」の後に添える（ほかのジョブでは API を呼ばない。引けなければ添えない、#563）。check-run の annotations は Checks の権限が要り、mj-logs の `sync-from-mj.yml` の `MJ_READ_TOKEN`（fine-grained、Checks を選べない）では引けないため使わない
- morning.md の「2. 予約実行の未実行」は、その日の run-daily の定期実行（題が `[scheduled]`）で呼ぶジョブ（`live` など。呼ぶ関係は run-daily.yml の `uses:` から読む）が success のワークフローの cron の予定を数えない（今 cron が残るのは月次の2本だけ）。ワークフローが作られる前（API の `created_at`）の予定も見ない（CHAT-1017-WFL-27）
- morning.md の「6. Actions の使用量（mj）」は、前日（JST）が 240分以上か、前日の月の累計が含まれる 3,000分の 50%・75% を超えたときに、前日の分と月の累計（割合）を書く（どちらにも当たらなければ「なし」。月の初日の朝は前月の累計。月の前日までの日がそろわないうち・前日が締まらないうちは「集計中」）。閾値・含まれる分は `scripts/actions_usage.py` の定数。数え方は下の「Actions の使用量（実測、#298）」のチャット側の見積もりと同じ（その日〈JST〉に作られた全ブランチ・全イベントの実行のジョブを `filter=all` で引き、skipped と所要0以下を除いてジョブごとに1分へ切り上げる）。日ごとの分は mj-logs の `actions/usage.json` に貯め、締めた日は数え直さず、今日は数えない。締めていない日は古い順（2026-11-01 から）に埋め、1回の起動の呼び出しは 250回まで（途中の日は実行ごとの分を `pending` に貯めて続きから引く。動いている実行がある日は締めない。API の残りが 1,000回未満なら数えない）。請求の月の区切りは UTC なので、JST の月で数える累計は月の初日の 0〜9時の分（2026-11-01 は 131分）を早めに数える（知らせが早めに出る側のずれなので、そのままにする）。使用量の失敗は 6節に「出せなかった」と書き、1〜5節・status.md・運行表は止めない（#298）
- morning.md の「7. 国家サイバー統括室の投稿」は、今日・昨日（JST）の cloudflare の定期実行のうち新しい順に、ジョブ `xcyber / fetch` が終わった最初の実行のログ（Actions の Read）から印の行を読み、直近36時間の投稿を古い順に「投稿日時（JST）・種類（返信・リポスト・引用）・URL・本文の全文（引用の形）・リンクの展開先」で書く（#689、`scripts/morning_report.py` の `cyber_section`）。投稿が無ければ「なし」、取れなかったとき（結果の行の status が ok でない〈認証・クレジット・レート制限・上限・dry-run〉・ジョブの失敗・ログを読めない・結果の件数と読めた投稿の行の数が合わない・取得が26時間より前・定期実行が無い）は「取得できず（理由）」と書き、「なし」と分ける（朝のチャットが検索に切り替える合図）。7節の組み立てで例外が出ても1〜6節は書き、7節は「取得できず（7節を組み立てられなかった: 例外の型）」にする。`morning_report.py` は `fetch_cyber_forecast.py` の印・期間の定数だけを読み、`fetch_x_posts.py` とその先の import の連鎖は X API を呼ぶときだけ読む（`xp()`。連鎖が壊れても同期が morning.md を書けるように）。影響の判定は書かない

**戻し方**（切り替えをやめて本ごとの起動に戻す）: 次の4つを戻して cloudflare に入れる（Workers Builds の `mj-scheduler` がデプロイする）。update-live-channel の保険の予約実行とゲート（2026-11-01 に外した）も戻すなら、外したコミットを `git log -- .github/workflows/update-live-channel.yml` で探して戻す。

1. `workers/scheduler/schedule.json` を5行（update-live-channel 04:00・update-sns-book 04:10・sync-dojo-calendar 04:15・cleanup-branches 04:20・check-image-links 04:30）に戻す
2. 2026-11-03 から run-daily にある5本（meibo・birthday・unregistered・xfetch・xconvert）は、本ごとの起動に戻すと起動されなくなるので、移したコミット（CHAT-1102-WKP-10）を revert して run-weekly に戻す
3. `regenerate-saikyo.yml` の `on.workflow_run`（`workflows: ['画像リンク切れの検知']`・`types: [completed]`・`branches: [cloudflare]`）と、ジョブ abema・regenerate の `if:` の「取り消された回は動かない」条件を戻す（切り替えの前の版は `git log -- .github/workflows/regenerate-saikyo.yml` で探す）
4. `workers/scheduler/test/scheduler.test.mjs` の起動の表のテスト（`schedule.json` の中身を期待値に持つもの）を5行の表に戻す

## run-weekly.yml・run-monthly.yml

週次・月次の本を1本ずつにまとめたワークフロー（#564 の段④の前半、CHAT-1021-WKP-02）。run-daily と同じ形で、Worker の起動の表に1行ずつある（`run-monthly.yml` 1日 02:00・`run-weekly.yml` 月曜 03:00。2026-11-02 までは月曜 02:00・1日 03:00。run-daily の 04:00 より前で、06:00 の朝の確かめの対象。質問欄〈mj-ask〉の週次の書き出しも月曜 03:00 にそろえた〈`workers/ask/wrangler.jsonc` の `0 18 * * 1`、2026-11-02 まで月曜 09:00〉、CHAT-1102-WKP-09）。

- `run-weekly`: `logs`（cleanup-logs）の後に `youtube`。cleanup-logs は毎日にすると #357 に同じ一覧の通知が毎日付くので週次に残した（CHAT-1102-WKP-09）。手動実行は cleanup-logs に dry-run を渡す
- `run-weekly` の `webanalytics`（#653、2026-12-01 から）: 呼ぶ本は無く、job の中で `scripts/check_web_analytics.py` を動かす。Secret `CF_ANALYTICS_TOKEN`（2026-12-01 に Account Analytics Read を足した）で、アカウントの下の `rumPageloadEventsAdaptiveGroups` から ryoei.pro（`requestHost`。workers.dev のプレビューを数えない）の直近7日の訪問数を取る。アカウントの ID はトークンの `GET /accounts`（1件）から引く。予約の起動で0件のときだけ #304 にコメントする（2026-10-19〜11-01 の計測の停止に、月次の回より前に気づくため）。手動実行は数を実行サマリに出すだけ（`upsert-issue` も dry-run）。API の失敗は 0件と混ぜず job を失敗にする（朝の確かめ #506 で気づく）。`logs`・`youtube` とは `needs` で結ばず独立に動く
- 2026-11-03 から run-daily に移した5本: `meibo`（check-meibo）・`birthday`（sync-birthday-calendar）・`unregistered`（check-saikyo-unregistered、run-daily には regenerate-saikyo の `saikyo` があるので名前を変えた）・`xfetch`・`xconvert`。どれも変わらない日には書かない（check-meibo・check-saikyo-unregistered は問題が続くあいだ issue の本文を毎日書き換えるが、コメント・通知ではない。CHAT-1102-WKP-09 の表）。run-daily の `logs`（mj-logs の同期）はこれらの後に動く
- `run-daily` の `xfetch`（fetch-x-posts）→ `xconvert`（convert-x-posts の all）: 「ログ」の取り込み（#367、2026-11-02 は run-weekly、2026-11-03 から run-daily）。ほかの本と並行に動き、`xconvert` は `xfetch` が失敗しても `!cancelled()` で動く（【1】にある分を変換する）。対象は `fetch_x_posts.py` の既定の2人（it_uesama・retroeater。石立岳大は対象外）、期間は【1】の人ごとの最も新しい投稿日から今まで（`--since-latest`。同じ投稿 ID は足さない。2026-11-18 から、【1】の人ごとの投稿 ID の最大を since_id にして、最後に取り込んだ投稿より後だけを読む〈同じ日の投稿を毎朝読み直さない。X は since_id と start_time を併せられず、start_time が無いと直近 30日だけなので、最後の投稿が 29日より前なら今までどおり期間で読む〉、CHAT-1118-LGV-46）。新しい行の表示は、判定が飲食店で要確認でなければ Y（2026-11-12 から、飲食店の行は1枚目の写真を Claude Haiku で判定し、料理・飲み物が主でない・判定できない・5項目のどれかが空なら要確認〈表示 N〉。`xconvert-issue` が常設 issue「ログ: 毎日確かめる投稿」を書く〈`upsert-issue`、1件以上で本文を書き換え・0件で閉じる。手動実行は書かない〉。docs/notes/log-page.md「新しい投稿の写真と空欄」、CHAT-1111-LGV-30）。手動実行（`scheduled` なし）は両方とも dry-run（X・Claude・Places を呼ばず、シートに書かない。書くかどうかは各本の `resolve-mode` が実行サマリに出す）。費用の見込みは週に X 20〜30件（約 $0.15。毎日にしたときは最も新しい投稿日の投稿を毎朝読み直していたが〈月に約 $0.65 の見込み、CHAT-1102-WKP-09〉、2026-11-18 から since_id で読み直しは無い〈最後の投稿が 29日より前のときだけ、その日を読み直す〉）・Claude 約 $0.08・Places 20〜30回（Text Search の place_id だけ、2026-10-29 から）
- `run-monthly`: `gsc`（fetch-gsc）→ `redirects`（fetch-redirect-counts）と、並行に `closed`（convert-x-posts の closed、#664。Secret は `LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`・`GOOGLE_PLACES_API_KEY` だけを渡す）→ `closed-issue`（`closed` の出力 `issue_body`・`issue_close` が空でなければ、`upsert-issue` の型S で常設 issue「ログ: 確かめる投稿」を書く。節は本文の語で外した投稿・店名が空の投稿と、1件以上のときだけ駅が駅の一覧に無い投稿〈CHAT-1113-LGV-37〉。1件以上なら開いて本文を書き換え、0件なら開いていればコメントして閉じる。CHAT-1107-LGV-10。`issues: write` を持つのはこの job だけで、`convert-x-posts.yml` に持たせない〈入れ子では呼ぶ側の job も同じ権限が要り、`run-daily` の `xconvert` に足すことになるため〉）。`gsc` の後に `inspect`（`fetch-gsc` を `task: inspect-monthly`・`commit: true` で呼ぶ URL 検査、#458。2027-01-01 から）: `gsc` の成否に関係なく `!cancelled()` で動き、ほかのジョブは `inspect` を待たない。`gsc` の後に置くのは、`fetch-gsc` の concurrency（組 `fetch-gsc`）で export と待ち合わせないため。1,900件で約3.3時間（2026-12-01 の手動の回は 198分）で、ジョブの上限は既定の 360分。1日の上限（429）で止まっても取れた行はコミットし、自動では取り直さない。push は最後の1回で、`fetch-gsc` の3回の `pull --rebase`（書くのは `docs/gsc/inspect/` だけ）。URL 検査の上限（直近24時間で 2,000件）を分け合うので、月末日の 02:00 JST ごろから、run-monthly の終わり（1日 05:30 ごろ）の24時間後（2日 05:30 ごろ）より余裕を見て2日 06:00 JST までは手動で URL 検査を起動しない。ジョブ `inspect` の手順「URL 検査」は 330分で打ち切る（ジョブの上限 360分で取り消されるとコミットの手順が動かず、取れた行を失うため）。終わりが 06:00 JST を過ぎると、Worker の朝の確かめ（#506）が run-monthly を success 以外（実行中）として知らせる（1日 05:25 ごろの見込みで余裕は約35分）。その日の inspect の成否は実行の画面か mj-logs の morning.md で見る。手動実行では `gsc`・`inspect` を飛ばす（commit を外しても robots.txt に差分があれば #304 にコメントするため。URL 検査には書かない道筋が無いため）。`redirects`・`closed`・`closed-issue` は dry-run
- `run-weekly` の `youtube`（fetch-youtube → regenerate-page）: `logs` の後に `!cancelled()` で動く（最後に regenerate-page を all で呼び重いため。毎日取り込んだ「ログ」は、ここで週1回ページに出る）。fetch-youtube に書かない道筋が無いので、手動実行（`scheduled` なし）では飛ばす。確かめは 2026-10-26 の予約の起動（CHAT-1021-WKP-03）
- 週次の本の GitHub の `schedule`（保険）は 2026-11-01 に、月次の2本（fetch-gsc・fetch-redirect-counts）の `schedule` は 2026-12-01 の run-monthly の成功を見て、その日に外した（#564）。mj のワークフローに GitHub の `schedule` は無い
- 同じ run の中で後から（または並行に）同じブランチへ push する本は、push が拒否されたら取り込んで押し直す（2026-11-01 の run-monthly で、fetch-gsc の push の後に fetch-redirect-counts の push が `fetch first` で拒否された）。`commit-push` の `retry: rebase` は fetch-redirect-counts・cleanup-logs・fetch-youtube、`git push` を自前で書く本は同じ形の3回の `pull --rebase`（fetch-gsc・update-live-channel の層1・regenerate-page）
- `concurrency` の組は `run-weekly`・`run-monthly`（呼ばれる側の組と名前が違う）

**戻し方**: `workers/scheduler/schedule.json` から2行を消し、`workers/scheduler/test/scheduler.test.mjs` の起動の表のテストを1行の表に戻して cloudflare に入れる（Workers Builds の `mj-scheduler` がデプロイする）。各本の `workflow_call` と `scheduled` は残してよい。run-weekly の5本は 2026-11-03 から run-daily にあるので、run-weekly を消すなら cleanup-logs・fetch-youtube の起動先を決める。週次の本の保険の `schedule` は外したので、本ごとの起動に戻すなら `schedule` も戻す（外したコミットを `git log -S 'schedule:' -- .github/workflows/` で探す）

## 共通の部品（`.github/actions/`）

繰り返しの書き方を寄せた composite action（#564 の段①）。ローカルの部品は checkout の後でないと読めないため、checkout は各本に残し、部品はその後で呼ぶ。
今は `check-saikyo-unregistered.yml`・`sync-birthday-calendar.yml`・`check-meibo.yml`・`check-image-links.yml`・`cleanup-logs.yml` が使う（残りの本への展開は #564）。

- `setup-python`: `.github/.python-version`（リポジトリ直下に置くと Workers Builds が毎回 Python を入れるため、#298。`scripts/tests/test_root_runtime_files.py`）の版で `actions/setup-python` を呼ぶ。入力 `packages`（pip で入れるもの）・`test`（`'true'` で `scripts/tests` の unittest）、出力 `python-version`。Python の版を上げるときは `.python-version` の1行を変える（#539）
- `scripts/tests` の全件（`python3 -m unittest discover -s scripts/tests`）を回すのは、check-assets.yml・update-live-channel.yml・fetch-gsc.yml・sync-dojo-calendar.yml（`pip install` の後に直接）と、`setup-python` に `test: 'true'` を渡す check-meibo.yml・fetch-redirect-counts.yml・sync-birthday-calendar.yml。regenerate-page.yml は `test_title_redirects.py` だけ。テストが要る依存は requests だけ（無いと `test_net_retry` の4件が落ちる。CI は google-auth も入れる）
- `resolve-mode`: 予約の起動（入力 `scheduled` が真）は書く、手動実行は入力 `manual-apply` に従う（`apply` はそのまま、`dry_run` は `!inputs.dry_run` を渡す）。出力 `scheduled`・`apply`・`dry-run`。ログと実行サマリに「event / scheduled / apply」の1行を出す。
  予約の起動の有効・無効は Worker の起動の表の `enabled` に任せ、`SCHEDULE_ENABLED` は使わない（部品に移した本から外す）。本ごとの判定（曜日・予約の起動で外す入力）は出力 `scheduled` を使って各本に残す
- `upsert-issue`（中身は `upsert.js`）: 常設 issue を題（PR を除く・全ページ）か番号で探して書く。
  `mode` が `state`（型S）は、同じ題の issue を状態を問わず探し、ラベル `label`（既定「種類: 常設」）の付いたもの（番号の小さい方）、無ければ開いているものに書く（CHAT-1014-ACF-21 の作り）。
  問題あり（`close` が `'false'`）は、開いていれば本文を書き換え、閉じていれば開き直して書き換え、無ければ `label` を付けて作る。問題なし（`close` が `'true'`）は、開いていればコメントして閉じ（`body-file` があれば本文も書き換える）、閉じていれば何もしない。
  `read`（今の本文と `marker` を含む最後のコメントをファイルに書き出し、状態を出す）は `state` と同じ選び方。`notice`（開いている issue にコメントを足す。無ければ本文で作る。`create: 'false'` なら作らずに失敗、ただし足すコメントが無ければ何もしない）・`comment`（番号へコメント）は開いている issue だけを探す。
  入力 `body-file`・`comment-file`・`create`・`labels`・`label`・`dry-run`（書かずに、見つけた issue の番号・状態とすることと内容をログと実行サマリに出す。探すのは行う）・`run-url-footer`、出力 `number`・`action`（created / updated / reopened / commented / closed / read / none）・`body-path`・`comment-path`・`state`。
  本文の組み立ては各スクリプトに置く（例: `check_saikyo_unregistered.py`・`collect_saikyo_images.py --issue-dir`、`check_meibo.py`・`check_ampai.py --issue-dir --run-url`、`cleanup_logs.py --issue-dir`）。
  #352 のように節に分かれた本文は、`read` で今の本文を取り、スクリプトで自分の節を差し替え（`check_image_links.py --issue-section … --close-comment`）、`state` で書く。
  テストは `node --test .github/actions/upsert-issue/test/*.test.js`（`github` は偽物）。`check-assets.yml` が作業ブランチへの push ごとに回す
- `commit-push`: 入力 `paths`（`git add -A --` に渡す）・`message`・`body`・`message-file`（渡したら件名と本文の全体）・`retry`（`none` / `rebase`〈`pull --rebase` で3回まで〉）・`autostash`・`token`（push・pull に使う。呼ぶ側は `${{ github.token }}` を渡し、checkout は `persist-credentials: false`。部品の中で git を絶対パスの関数にして push・pull にだけヘッダで渡す、#668）、出力 `committed`・`sha`。bot の名前でコミットし、**実行ブランチ（`github.ref_name`）にだけ push する**（push 先を選ぶ入力は持たない）。差分が無ければ何もしない

寄せられない点（各本に残す）: checkout の入力（`ref`・`fetch-depth`）、update-live-channel の水曜の verify・予約の起動で外す `ALLOW_*`、update-sns-book の `mode` の上書き、sync-dojo-calendar の `--auto-update`、regenerate-page の Pillow と `test_title_redirects.py`、sitemap-lastmod の push の再試行（rebase せず作り直す。`commit-push` の `retry` に無い）、regenerate-page の `img/ogp/wayhome` を足すかの判定（`paths` を呼ぶ側で組む）。

## 権限と Secret の渡し方

2026-10-18 から（#598 の中-4・中-5・低-1・低-2）。zizmor（`security-check.yml`）がこの形から外れたものを拾う。

- **`permissions`**: どのワークフローもトップレベルは `permissions: {}`、job ごとに必要な最小を書く（読むだけは `contents: read`、push は `contents: write`、issue を書くなら `issues: write`、実行の一覧を引くなら `actions: read`）。
  リポジトリの既定（Settings → Actions → Workflow permissions）は読み取りだけにする前提なので、**新しいワークフロー・job にも必ず書く**（書かないと push・issue の書き込みが 403 で落ちる）
- **入れ子**: `workflow_call` で呼ばれる側の job は、呼ぶ側の job の権限を超えられない（超えると起動の時点で失敗する）。呼ぶ側の job には、呼ばれる側のどの job よりも広い権限を与える。
  `regenerate-page.yml` の job は `contents: write`・`issues: write`（帰り道の知らせ〈週次の2種類〉）なので、呼ぶ側の job はすべて両方を持つ（ほかの本からの呼び出しでは知らせは動かない）
- **Secret**: `secrets: inherit` は使わない。呼ばれる側は `on.workflow_call.secrets` に受け取るものを宣言し、呼ぶ側は `NAME: ${{ secrets.NAME }}` で1つずつ渡す。入れ子の下で使う Secret は途中の段でも渡し直す
- **Claude API のキーの Secret**: `ANTHROPIC_API_KEY`（Default のワークスペースのキー `mj-dojo-guest`、月の支出上限 $5・$3 でメール通知、2026-12-01 から）は道場部ゲスト（`sync-dojo-calendar`）と X 投稿の変換（`convert-x-posts`）だけが使う。候補の調べもの（`research-candidates`）と、**今後の一度きりの Claude API のワークフローは `ANTHROPIC_API_KEY_ONEOFF`**（専用のワークスペース `ryoei-pro-oneoff` のキー `mj-oneoff`、月の支出上限 $30）を使う。外した一度きりのワークフロー（連盟ニュースの読み取り `oneoff-news-read.yml`・文字の点検 `oneoff-text-audit.yml`）を git の履歴から戻すときも、Secret を `ANTHROPIC_API_KEY_ONEOFF` に替える。大きい一度きりの作業の前には、平野さんがワークスペースの上限をそのつど上げる（2026-11-23 の決定、CHAT-1123-RSC-36。Default の上限は CHAT-1201-RSC-37）
- **`run:`**: `${{ }}` を直接書かない。`github.*` は既定の環境変数（`$GITHUB_EVENT_NAME`・`$GITHUB_REF_NAME`・`$GITHUB_SHA`・`$GITHUB_SERVER_URL`・`$GITHUB_REPOSITORY`・`$GITHUB_RUN_ID`）、それ以外（`inputs.*`・`steps.*`・`github.event.*`）はステップの `env:` で受ける（#132）
- **`actions/checkout`**: push しない job は `persist-credentials: false`。push する job（checkout の認証で `git push` する）は付けない。ただし依存（pip など）を入れる job と `commit-push` を使う job の形は `scripts/tests/test_push_credentials.py` が確かめる（#668。例外なし）。手本は、push・pull の段だけでヘッダを渡す `regenerate-page.yml`・`commit-push`（入力 `token`）、依存を入れない別の job で push する `check-image-links.yml` の `gone_list`（#257）、トークンを使う知らせ・読み取りを依存を入れない別の job に出力で受け渡す `fetch-gsc.yml` の `robots`・`update-live-channel.yml` の `unused_prev`・`regenerate-saikyo.yml` の `abema_notice`。既定でトークンを受け取る `upsert-issue`・`actions/github-script` の段はテストがまだ見ない（docstring の簡略化）。数える読み方と、それで当たる段・job は `upsert-issue` を直す指示で扱う（`docs/decisions/security.md` の CHAT-1205-PCR-06）
- **第三者の action**: 40桁の SHA で固定し、`# v4.4.0` の形で版をコメントに残す。版を上げるのは下の「Dependabot」の PR（手で上げるときも同じ形。SHA は `git ls-remote --tags https://github.com/<owner>/<repo>` の、そのタグの行〈注釈付きタグは `^{}` の行〉）

今の渡し方（job → 権限 / Secret）:

| 呼ぶ側の job | 呼ぶ本（その下） | 権限 | 渡す Secret |
|---|---|---|---|
| `run-daily` の `live` | `update-live-channel`（→ `regenerate-page`・`sync-yotei`） | contents: write・issues: write | `YOUTUBE_API_KEY`・`LIVE_SHEETS_SA_KEY`・`GCP_SA_KEY`・`SHEETS_READER_SA_KEY`（`GCP_SA_KEY` は `sync-yotei` の分） |
| `run-daily` の `sns` | `update-sns-book`（→ `regenerate-page`） | contents: write・issues: write | `LIVE_SHEETS_SA_KEY`・`X_BEARER_TOKEN`・`SHEETS_READER_SA_KEY` |
| `run-daily` の `saikyo` | `regenerate-saikyo`（→ `regenerate-page`） | contents: write・issues: write | `LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY` |
| `run-daily` の `images` | `check-image-links` | contents: write・issues: write（write はジョブ `gone_list` の `data/broken_images.json` の push） | `SHEETS_READER_SA_KEY`（`X_BEARER_TOKEN` は手動実行の確かめ用だけ） |
| `run-daily` の `dojo` | `sync-dojo-calendar` | contents: read・issues: write | `ANTHROPIC_API_KEY`・`GCP_SA_KEY`・`SHEETS_READER_SA_KEY` |
| `run-daily` の `branches` | `cleanup-branches` | contents: write | なし |
| `run-daily` の `logs` | なし（mj-logs の `sync-from-mj.yml` を API で起動） | なし | `MJ_LOGS_DISPATCH_TOKEN` |
| `run-daily` の `meibo` | `check-meibo` | contents: read・issues: write | `SHEETS_READER_SA_KEY` |
| `run-daily` の `birthday` | `sync-birthday-calendar` | contents: read | `GCP_SA_KEY`・`SHEETS_READER_SA_KEY` |
| `run-weekly` の `logs` | `cleanup-logs` | contents: write・issues: write | なし |
| `run-weekly` の `webanalytics` | なし（`scripts/check_web_analytics.py` を job の中で動かす） | contents: read・issues: write | `CF_ANALYTICS_TOKEN` |
| `run-daily` の `unregistered` | `check-saikyo-unregistered` | contents: read・issues: write | `SHEETS_READER_SA_KEY` |
| `run-daily` の `xfetch` | `fetch-x-posts` | contents: read | `LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`・`X_BEARER_TOKEN` |
| `run-daily` の `xconvert` | `convert-x-posts` | contents: read | `LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`・`ANTHROPIC_API_KEY`・`GOOGLE_PLACES_API_KEY` |
| `run-daily` の `xconvert-issue` | なし（`upsert-issue` で常設 issue「ログ: 毎日確かめる投稿」を書く） | contents: read・issues: write | なし |
| `run-daily` の `logpage` | `regenerate-page`（`log_pages`） | contents: write・issues: write | `SHEETS_READER_SA_KEY` |
| `run-daily` の `xcyber` | `fetch-cyber-forecast` | contents: read | `X_BEARER_TOKEN` |
| `run-daily` の `wayhome` | `check-wayhome` | contents: read・issues: write | `SHEETS_READER_SA_KEY` |
| `run-daily` の `sokuho` | `research-candidates`（kind D） | contents: read | `LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`（D は Claude API を使わないので `ANTHROPIC_API_KEY_ONEOFF` は渡さない） |
| `run-weekly` の `youtube` | `fetch-youtube`（→ `regenerate-page`） | contents: write・issues: write | `YOUTUBE_API_KEY`・`SHEETS_READER_SA_KEY` |
| `run-monthly` の `gsc` | `fetch-gsc` | contents: write・issues: write | `GSC_SERVICE_ACCOUNT_JSON` |
| `run-monthly` の `redirects` | `fetch-redirect-counts` | contents: write・issues: write | `CF_ANALYTICS_TOKEN` |
| `run-monthly` の `closed` | `convert-x-posts`（mode closed） | contents: read | `LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY`・`GOOGLE_PLACES_API_KEY` |
| `run-monthly` の `closed-issue` | なし（`upsert-issue` で常設 issue を書く） | contents: read・issues: write | なし |
| `check-build-failure` の `notify` | なし（`check_run`・手動で直接起動） | checks: read・contents: read | `CF_BUILDS_TOKEN`（判定のステップの `env:`） |
| `run-daily` の `builds` | `check-build-failure`（ジョブ `patrol`） | checks: read・contents: read（contents はリポジトリの活動の API とコミット） | なし |
| `update-live-channel` の `regenerate`・`update-sns-book` の `regenerate`・`regenerate-saikyo` の `regenerate`・`fetch-youtube` の `regenerate` | `regenerate-page` | contents: write・issues: write | `SHEETS_READER_SA_KEY`（楽天の2つ `RAKUTEN_APPLICATION_ID`・`RAKUTEN_ACCESS_KEY` は `run-weekly` → `fetch-youtube` → `regenerate-page` と渡す。2026-12-03 から） |
| `update-live-channel` の `yotei` | `sync-yotei` | contents: read・issues: write | `GCP_SA_KEY`・`LIVE_SHEETS_SA_KEY`・`SHEETS_READER_SA_KEY` |

シートを読むワークフロー（2026-10-21、#557）は、読むスクリプトを動かすステップの `env:` で `SHEETS_READER_SA_KEY` を受ける（`lib/sheets.py` が環境変数から読む。認証の action の ADC は書き込みの鍵〈`LIVE_SHEETS_SA_KEY`〉やカレンダーの鍵に使うので、読み取りの鍵は ADC にしない）。

**呼ばれるワークフローに新しい Secret を足すとき**:

1. 使うワークフローの `on.workflow_call.secrets` に宣言する（手動実行・push で直接動くときはリポジトリの Secret がそのまま見える）
2. 上の表で、そのワークフローを呼ぶ job を全部たどり、各段の `secrets:` に `NAME: ${{ secrets.NAME }}` を足す。`regenerate-page.yml` なら `update-live-channel`・`update-sns-book`・`regenerate-saikyo`・`fetch-youtube` の `regenerate` と、その上の `run-daily` の `live`・`sns`・`saikyo`
3. 新しい権限が要るなら、呼ぶ側の各段の job にも足す
4. この表を直し、作業ブランチで `run-daily.yml` を `scheduled` なしで手動実行して（ドライラン）確かめる

## Dependabot

`.github/dependabot.yml` が、ワークフローと `.github/actions/*/action.yml` の action の版の更新を月1回、`cloudflare` 向けの PR で出す（`package-ecosystem: github-actions`、公開から7日は待つ `cooldown`）。
**受けるのはマイナー版・パッチ版だけ**（`ignore` の `update-types: version-update:semver-major`、2026-10-18 の平野さんの決定）。メジャー版の上げは、認証情報の台帳の四半期の棚卸し（#601）でまとめて見る（初回の実行が出したメジャー版の PR #602〜#608 は閉じた）。
PR は SHA と版のコメントを書き換える。Dependabot security updates（Settings）は Off のまま（2026-10-18）。

- **pip の依存（`scripts/requirements-ogp.txt` の Pillow）は `.github/dependabot.yml` の対象外**で版上げの PR は来ないが、Dependabot alerts（依存グラフ）の通知は届く。届いたら版とハッシュを手で上げる（2026-11-04 の Pillow 13.0.0 の形: PyPI の JSON から `.github/.python-version` の版〈ランナー〉と手元のテスト用の版の wheel の sha256 を取り、`--require-hashes` で入るかを確かめ、`scripts/tests/test_ci_requirements.py` の版の行も直す）。pip を `dependabot.yml` に足すことは 2026-11-04 には採らなかった（頻度が低いため）
- **Dependabot alerts の API（`GET /repos/{repo}/dependabot/alerts`）は Claude Code のセッションの権限で HTTP 403**（2026-11-03 の実測）。alerts が閉じたかは平野さんが https://github.com/retroeater/mj/security/dependabot で確かめる（2026-11-04 に Open 0・Closed 41。平野さんの申告値で、セッションからは検証できない）
- PR のブランチは `dependabot/github_actions/…`。`work/*` ではないので、`cleanup-branches.yml`（マージ済みの `work/*` だけを消す）は触らない。Dependabot は閉じた PR のブランチを消す（手で閉じた #602〜#607 のブランチも数分のうちに消えた、2026-10-18）。マージした PR のブランチが残るかはリポジトリの「Automatically delete head branches」の設定しだい（未確認）。残ったら平野さんが消す（セッションからは削除が拒否される）
- PR のマージは `cloudflare` へのマージ（＝本番反映）なので、CLAUDE.md「ブランチ運用」の承認の規則に従う。セッションは PR のブランチへ push しない
- Dependabot が起こすワークフローの実行は Actions の Secret ではなく Dependabot の Secret を使う（今は無い）。`check-assets.yml` は `work/**` の push だけで動くので、PR では走らない
- **マイナー版・パッチ版の PR のマージの仕方（案。決めていない）**: Dependabot の PR はチャット経由で Code に確かめさせてからマージする。確かめる点は、差分が `uses:` の SHA と版のコメントだけか、新しい SHA が上流のそのタグを指すか（`git ls-remote`）、リリースノートに破壊的な変更が無いか、`security-check.yml` の zizmor の件数が増えないか、PR のブランチで `run-daily.yml` を `scheduled` なしで手動実行して全ジョブが success か

## ワークフローを手動実行するとき

実行の契機と内容の一覧は上の「ワークフローの一覧」。手動実行の前に次を確かめる。

- `regenerate-page.yml` の checkout と push 先は実行ブランチ（#326）。古い作業ブランチから手動実行すると、そのブランチの状態で生成物がコミットされる
- `check-image-links.yml` の checkout の ref は `${{ github.ref }}`（#306）で、手動実行では選んだブランチがチェックアウトされる。
  古い作業ブランチから実行すると常設issue（#352）の本文がそのブランチのデータで上書きされ、ジョブ `gone_list` が `data/broken_images.json` をそのブランチへ push する（入力 `dry_run` を付ければどちらも書かずに、することと本文・一覧を実行サマリに出す）。予約の起動（Worker）は既定ブランチ（cloudflare）で走るため変わらない。
  ジョブ`saikyo`は最強戦の選手写真を別のissueに書き出す（`collect_saikyo_images.py --json`、#139）。画像は1,985枚（handover.md に書いていた時点の数）。
  入力`scheduled`（Worker からの起動用、手では付けない）ではジョブ`check`・`saikyo`・`sns_book`の3つとも動く（#514）。
  入力`saikyo_resolve_test`（X IDを1つ）を入れると、ジョブ`saikyo`は X API で解決を1回だけ試して診断を出し、検知も issue の書き換えもしない（ジョブ`check`も動かない。#514）
- `cleanup-logs.yml`（`scripts/cleanup_logs.py`、条件は `docs/notes/branch-operations.md`「作業ログの寿命」）: 手動実行は dry_run が既定（削除・コミット・通知をせず、することと本文を実行サマリに出す）。予約の起動（run-weekly）は削除・通知する
- `cleanup-branches.yml`（`scripts/delete_merged_branches.py`）: 手動実行は dry_run が既定。毎日の実行と、入力 `scheduled` を真にした起動は `SCHEDULE_ENABLED`（現在 `'true'`）が `'false'` なら dry-run（`'true'` なら実際に削除する）。`scheduled` は Worker からの予約の起動用で、手では付けない（`docs/notes/scheduler-worker.md`）
- `run-daily.yml`・`update-live-channel.yml`・`sync-dojo-calendar.yml`・`cleanup-branches.yml`・`check-image-links.yml`・`update-sns-book.yml`・`check-saikyo-unregistered.yml`・`sync-birthday-calendar.yml`・`check-meibo.yml`・`cleanup-logs.yml` の入力 `scheduled` は Worker `mj-scheduler` からの予約の起動用で、手では付けない（付けると予約実行と同じ動きになり、題に `[scheduled]` が付いて Worker の朝の確かめに数えられる。`docs/notes/scheduler-worker.md`）
- `check-meibo.yml`（`scripts/check_meibo.py`・`scripts/check_ampai.py`）: 手動実行は dry_run が既定（issue を書かず、することと本文を実行サマリに出す）。予約の起動（run-daily、入力 `scheduled`）は issue を書く。名簿と Ampai はジョブを分けてあり、片方が落ちても片方は書く。不一致があっても生成は止めない
- `sync-birthday-calendar.yml`（`scripts/sync_birthday_calendar.py`）: 予約の起動（run-daily、毎朝。2026-11-02 までは run-weekly、毎週月曜02:00 JST）は書き込みまで行う。手動実行の既定は差分を出すだけで、apply を選んだときだけ書き込む。予約実行と同じ動きは apply をオン・allow_many_deletes をオフ（`docs/notes/birthday-calendar.md`）。allow_many_deletes は手動実行だけで効く（入力 `scheduled` のときは無視）
- `check-saikyo-unregistered.yml`（`scripts/check_saikyo_unregistered.py`）: 手動実行は dry_run が既定（issue を書かず、することと本文を実行サマリに出す）。予約の起動（run-daily、入力 `scheduled`）は issue を書く
- `fetch-gsc.yml`（`scripts/fetch_gsc.py`、#269）: checkout と push 先は実行ブランチ。手動実行の既定はコミットしない（取得するだけ）。予約の起動（run-monthly、入力 `scheduled`）はコミットする。
  `--plan` を付けるとAPIを呼ばずに期間と出力先だけ出せる
  入力 task を inspect・inspect-monthly にすると、検索パフォーマンスの代わりに URL 検査（`scripts/inspect_gsc_urls.py`、#458。inspect-monthly は月次の選び方 `--monthly`、入力 `inspect_*`、`inspect_plan` で API を呼ばずに内訳だけ）を行う。`workflow_call` は入力 task（既定 export。run-monthly の `gsc` は渡さないので export、`inspect` は inspect-monthly で `inspect_*` は渡さず既定の 1,900件）のとおりで、export・inspect・inspect-monthly 以外の値は「URL 検査」で止まる
- `check-assets.yml` は Cloudflare へのアクセスを要しない検査専用
- **待機は上限15分。** ワークフロー・check-run・ビルド・デプロイなど外部の状態を、sleep を挟んで繰り返し確かめる「待機」は、始めてから15分で打ち切る（until ループなど上限の無い待機は使わない）。打ち切ったらその時点の状態をログに書き、確かめられなかったことを「未確認の項目」に回して先へ進む。テスト・生成・取得など、自分のコマンドが処理を進めている「実行」はこの上限の対象ではない（進み具合が出力に出るようにする）

## ワークフローを変更したとき

- **着手時に、同種の既存ファイルの履歴（`git log -- .github/workflows/<file>`）と関連する過去のログ・issueを見て、
  GitHubの仕様で初回だけ手順が違う点が無いか確かめる**（CHAT-0918-HT-06）
- **`.github/workflows/`配下を変更したら、マージ前に作業ブランチでワークフローを手動実行し結果を確認すること。**
  `gh workflow run <ファイル名> --ref <作業ブランチ>`で起動し、`gh run list --workflow=<ファイル名>`で
  runを特定して`gh run view <run-id> --log`を見る。省くと一度も実行されていないワークフローがマージされる。
  セッションのトークンで起動が403になる場合は、平野さんにGitHub画面の「Run workflow」を依頼する。
  **`workflow_dispatch`を持たないワークフローはマージ前に検証できないため、その旨を報告し判断を仰ぐこと**
- 新規追加のワークフローは既定ブランチに無いため`gh workflow run --ref <作業ブランチ>`が404になり、マージ前に実行できない。
  その場合は副作用の無い状態（dry-run 既定、schedule も dry-run で走る等）でマージし、`cloudflare`で手動実行して確認してから有効化する（CHAT-0918-HT-06/08）
- ワークフローを足す・消す・名前を変えるときは、上の「ワークフローの一覧」の表の行も同じコミットで直す（`scripts/tests/test_workflows_table.py`）

## Actions の使用量（実測、#298）

規則ではなく実測。

### 2026-10

数字は平野さんが取った Billing の usage report の CSV（10/1〜10/20。申告値で、セッションからは検証できない）。

- mj（private）: 3,203 分。10/19 に含まれる 3,000 分を超え、請求は 10/19 $0.978・10/20 $0.222（計 $1.20）
- mj-logs（public）: 約 6,800 分。CSV の discount_amount が gross と同じ（割引 100%）で請求 $0。含まれる 3,000 分にも数えられていない（mj が 3,000 分を超えた日に請求が始まった）
- mj の分は、API でジョブごとに1分へ切り上げて足した見積もり（3,198 分）と CSV の差が 5 分。mj の分は API の集計で足り、CSV が要るのは public のリポジトリの割引を確かめるときだけ
- Billing の画面のグラフ（Metered usage）は割引前の金額で、mj-logs の分を含む（10/20 までで約 $59）。画面の Group by にリポジトリは無く（None・SKUs だけ）、リポジトリ別の内訳は CSV（「Get usage report」）の repository の列で見る

### 2026-11（11月全体、2026-12-02 に確定値で書き直した。「11/1〜18」と添えた値は 2026-11-19 の集計）

- mj の分（**チャット側の見積もり**。mj-logs の `actions/usage.json`〈`actions_usage.py` の数え方。ジョブごとに1分へ切り上げ、日付は JST〉を 2026-12-02 に読んだ）: 合計 5,901分（実行 3,142件）。含まれる 3,000分を 2,901分超え、1分 $0.006 で約 $17.4（下の請求とほぼ一致）。累計が 3,000分を超えたのは 11/7
  - 訂正（2026-11-19）: 11/1 は初め 273分・合計 4,649分と書いたが、JST の1日（実行 174件）で数え直すと 386分だった（`actions_usage.py` の数え方とチャット側の数え直しが一致。273分の出どころは確かめられない。日ごとの和も合計と合っていなかった）。合計と、累計が 3,000分を超えた日（11/8 → 11/7）を直した。11/1〜18 の初めの集計（API で実行 2,683件・ジョブ 3,071件、実際に動いた時間 3,655分）の件数と動いた時間は数え直していない（`actions_usage.py` の数え方では 11/1〜18 の実行は 2,559件）
  - 日ごと: 11/1 386・11/2 332・11/3 204・11/4 1,769・11/5 237・11/6 66・11/7 95・11/8 25・11/9 117・11/10 104・11/11 60・11/12 242・11/13 543・11/14 87・11/15 119・11/16 181・11/17 98・11/18 53・11/19 133・11/20 164・11/21 42・11/22 37・11/23 124・11/24 57・11/25 107・11/26 60・11/27 102・11/28 73・11/29 122・11/30 162。240分を超えた日は5日（11/1・11/2・11/4・11/12・11/13）
  - 12/1 は 455分（mj-logs の `actions/morning.md` の6節）
  - ワークフロー別の上位（11/1〜18）: regenerate-page.yml 1,891・check-assets.yml 867・run-daily.yml 799・fetch-gsc.yml 262・research-candidates.yml 168・oneoff-news-read.yml 122・convert-x-posts.yml 108
  - 11/4: 作業ブランチでの regenerate-page.yml の手動実行 102ジョブ・1,012分（最長 61分）、check-assets.yml（作業ブランチの push）215ジョブ・307分、cloudflare の push の regenerate-page.yml 21ジョブ・167分。Sheets API の 429 で再生成が長引いた日（#662）と見る（チャット側の見立て）
  - fetch-gsc.yml は 11/12〜13 だけ（11/12 に1ジョブ 174.5分、11/13 に 34.3分・43.6分など。計 262分）
  - 大きい日（11/12・13）を除いた 11/6〜18 は1日 約91分。cloudflare の run-daily.yml は 11/14〜19 で1日 35〜44分（10/18 の集計では1日 約21分）
- Billing の Billed amount（**平野さんの PDF〈Nov 1 - Nov 30〉。申告値で、セッションからは検証できない**）: 11/7 から出て、日ごとの和は $17.38（画面に月の合計の行は無く、和はチャット側が足した）。最大は 11/13 の $3.10、11/12 の $1.80。11/18 までの和は $10.12。Billing は UTC の日で数えるので、上の JST の日ごとの分とは日がずれる。リポジトリ別の CSV は取っていない
- 予算（**平野さんのスクリーンショット、2026-12-02。申告値**）: Actions・アカウント単位・$30・「Stop usage when budget limit is reached」がオン（予算に届くと月末まで mj の Actions が止まる）・知らせ（75%・90%・100%）がオン
- mj だけの集計で 3,000分を超えた日（11/7 JST）と請求の始まり（11/7 UTC）がほぼ合うので、mj-logs は今月も含まれる分に数えられていないと見る（**推論**）
- 見込み（チャット側、2026-11-19 時点）: 大きい日が無ければ 11月の請求は約 $17。ふだんの日だけで月 約2,700分になり、大きい日が月に数日ある実態では、毎月 $5〜15 の超過が続くと見るほうが現実的
- 知らせ（公式「Budgets and alerts」、2026-11-19 にチャット側が確認）: 含まれる分の知らせは 90%・100%、予算の知らせは 75%・90%・100%。割合を変えられるとは書かれていない。予算はリポジトリ単位にもできる。11月の 90% のメールは 11/5 に届いた（申告値）。1日で大きく使う日には間に合わない
- run-daily.yml の所要の内訳（**チャット側の見積もり**。cloudflare の `[scheduled]` の実行 35回を API で集計、ジョブごとに1分へ切り上げ。日付は JST）。ジョブをまとめる案は採らない（2026-12-02 の決定、docs/decisions/automation.md の CHAT-1202-BIL-14 の節）。表の値は 11/19 までの集計

| 項目 | 値 |
|---|---|
| 1日の分数の推移 | 10/16〜20 は 21〜30分（平均 約24分）、10/22〜31 は 24〜37分、11/3 から 32〜52分、11/12〜19 は 35〜44分（平均 約39分） |
| 増えた分（約+15分）の内訳 | 新しく入ったジョブで 約+11分（11/3 に run-weekly から移した meibo の2ジョブ・birthday・unregistered・xfetch・xconvert で 約7分。logs〈10/24〜〉・sokuho〈11/5〜〉・xconvert-issue〈11/13〜〉・logpage〈11/14〜〉）。再生成のジョブ（live・sns・saikyo の regenerate）が各 約1分から約2分になって 約+3分。そのほか 約+1分 |
| 切り上げの分 | 11/12〜19 の1日あたり、実際の所要 29.0分に対し課金の見積もり 38.6分。22ジョブのうち13ジョブは実際には1分未満（logs は約6秒、xconvert-issue は約18秒） |


## チャット側

`docs/notes/chat-side-operations.md` から移した（#492）。

- **実行結果の確かめ方:** mj-logs の `actions/status.md`（各ワークフローの直近5回。冒頭の書き出した時刻を見る、#498）。予約実行は Worker から時刻どおりに起動する（作られる時刻は予定から30秒ほど。#504）。動いたかは契機・開始時刻で見て、ジョブのログは Code に確かめさせる。ジョブのサマリ（`GITHUB_STEP_SUMMARY`）は API に無いため Chrome で実行のページを開いて読む（annotations は Code が check-run の API で読める）
- **運行表:** mj-logs の `actions/index.html`（全ワークフローのつながり〈Worker・cron・push → ワークフロー → ジョブ → 呼ぶワークフロー〉と直近5回の結果。`.github/workflows/` と `schedule.json` から機械的に起こし、status.md と同じ同期で書く。`scripts/actions_dashboard.py`、#564 の段⑤）
- **ワークフローを変える指示:** そのワークフローを呼ぶ側（`uses:` で呼ぶワークフロー・schedule・`workflow_dispatch`）を `git grep` で洗って「前提」に列挙し、呼ばれ方ごとの振る舞いを「決定」に入れる（呼び出し元の見落としは、呼ばれた側で初めて出る）
- **失敗通知メールは1件ずつ扱う。** 本番稼働済みの Actions のエラーは、基本的に Actions のフォローアップのチャットで解決する（2026-10-12 平野さんの決定）。
  原因を調べる前に、その題材（ワークフロー・実行したブランチ）を直し中のチャットがあるかを確かめ、あればそこへ引き継ぐ。並行するチャットで同じ系列の Chat-Ref を出さない
  朝の確かめで見るのは mj の Actions・**mj-logs の Actions**（「mj の作業ログを写す」。Worker の朝の確かめは mj の行しか見ないので #506 に出ない）・Worker の起動（毎朝の運行が1回だけか）・#506・届いた失敗のメール。work/ ブランチの失敗はその系列のチャットへ伝言し、cloudflare の失敗は ACF のチャットが扱う
