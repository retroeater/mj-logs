# CHAT-1218-GWS-01

- 着手日時: 2026-12-18
- 対象issue: なし（新規起票）
- ブランチ: work/1218-gws
- 着手時HEAD: bf85b0a23a

## 指示

【Claude作成】Claude Code 向け指示：Google Workspace の AI ツール追加条項・割り当ての階層（2027-02-01・04-01）への影響を調べ、issue を起票する
Chat-Ref: CHAT-1218-GWS-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-gws を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-gws の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-gws を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Google が Workspace の API に「AI ツールの追加条項」と「割り当ての階層（Standard・Scaled）」を入れる。ryoei.pro（mj）のどの処理が当たるかを実物で洗い出し、期日つきの issue を1件起票する。コード・ワークフロー・ガイド文書は変えない（変わるのはこのログと新しい issue だけ）。

### 決定（2026-12-18、平野さん）
- 次の3つを、issue の起票とカレンダー登録にまとめて進める: (1) Google Cloud の Workspace のダッシュボードで Calendar・Drive の使用量を見る（平野さんの手作業） (2) Claude API を挟むジョブが追加条項の MCP の義務に当たるかを、条文の原文で確かめる (3) 期日（2027-02-01・2027-04-01、確かめは 2027-01 中）をカレンダー「ryoei.pro」に入れる（カレンダーの登録はチャット側が行う。Code は行わない）

### 前提（チャット側。平野さんの決定ではない）
- 出典の3ページ（2026-12-16・18 にチャット側が取得の道具の要約で読んだ。原文は読めていない。下の事実はすべて要約で、「（要確認）」）:
  - https://workspace.google.com/terms/ai-tools/ （Workspace AI Tools Addendum、最終更新 2026-11-24）
  - https://developers.google.com/workspace/guides/configure-mcp-servers?hl=ja
  - https://developers.google.com/workspace/guides/quota-usage-tiers?hl=ja
- 要約で読んだ内容（要確認）:
  - AI エージェント・AI ハーネス・AI モデル・AI モデルを使うサービスが Workspace のデータに触るときは、Google の MCP（Google Workspace CLI を含む）を使う義務がある。自動処理（スクリプト・サービスアカウント・cron）向けの除外の記述は見当たらない
  - 追加条項の発効は 2027-02-01、割り当てと課金の適用は 2027-04-01
  - REST の階層の対象は Gmail API・Calendar API・Drive API だけで、Sheets API の REST は挙がっていない。MCP サーバーは Sheets を含めて対象（Standard は1日・1プロジェクト・1プロダクトあたり 5,000 リクエスト）
  - Standard は無料で請求先アカウントが要らない。Scaled はプロジェクト単位の従量課金。内部使用の例外は Workspace 組織の特権管理者が有効にする
  - 2027-02-01 以降、MCP を使わず REST を直接呼ぶ外部の AI エージェントは、階層によらず Standard の割り当てに制限される。組織内部の用途は REST・MCP・CLI のどれでもよい
  - Standard の REST の具体的な上限値は quota-usage-tiers のページに無く、別のページ（quota-overview・quota-pricing）にある
- チャット側の見立て（確かめてほしい仮説）: Google の API を呼ぶ処理は docs/notes/google-cloud.md「コードが呼ぶ API」の表のとおり。そのうち Claude API も呼ぶジョブ（docs/notes/github-actions.md「権限と Secret の渡し方」の表で、Google の鍵の Secret と `ANTHROPIC_API_KEY` 系の Secret を両方受け取るジョブ。チャット側がガイドで見たのは `dojo`・`xconvert`・`research-candidates`、ほかに質問欄の Worker）は、Google を呼ぶのがスクリプトで、モデルが Google の API を道具として操作していない（要確認）
- チャット側の判断: Scaled への登録と、Code・チャットへの Workspace の MCP の接続は、今は勧めない（平野さんには伝えただけ。未決）。この指示では決めず、issue の「判断が要ること」に並べる
- チャット側が REST で検索した範囲（2026-12-18、語は Workspace・MCP Google）では、同じ論点の open issue は見つからなかった。近いのは #96（closed、Google Workspace API でカレンダーの参照・更新を自動化する）と #651（open、selflessness.jp を Google Workspace から外す）で、どちらも別の論点と見た（要確認）
- サービスアカウントのメールアドレス・Google Cloud のプロジェクトの ID と番号・スプレッドシートの ID・鍵の名前以外の値は、ログにも issue にも書かない（docs/notes/google-cloud.md の冒頭、#601）

## 手順
1. 同じ論点の issue を検索する（open とクローズ済み、本文とコメントの決定まで。語の例: Workspace、MCP、追加条項、ai-tools、割り当て、quota、Scaled）。同じ論点の open issue があれば止まって報告する。クローズ済みに同じ論点の決定があれば、番号と決定の要点を `## 経過` に引用して進める。
2. 洗い出す（読むだけ。実行・変更はしない）。結果は `## 報告` に表を全件で書く。
   - (a) Google Workspace の API（Sheets・Drive・Calendar・Gmail。Places・Maps・YouTube Data・Search Console は対象外として1行だけ書く）を呼ぶ箇所: スクリプト・部品・Worker のファイル名、呼ぶ API、読むか書くか、呼ぶ主体（GitHub Actions のどのワークフロー・ジョブか、Worker か）、認証の種類（サービスアカウントか OAuth か。名前・アドレスは書かない）。docs/notes/google-cloud.md「コードが呼ぶ API」の表と食い違えば、食い違いを書く（文書は直さない）
   - (b) (a) のうち、同じジョブ・同じ Worker の中で Claude API（ほかの AI モデルの API を含む）も呼ぶもの。それぞれについて、モデルが Google の API を道具（tool use・MCP）として呼ぶのか、スクリプトがモデルの出力を受けて決まった呼び出しをするだけなのかを、開いた関数名と行番号を添えて書く
   - (c) Claude Code のセッション・hook・skill・`.claude/` の設定・`.mcp.json` に、Google Workspace の API・MCP・CLI を呼ぶものがあるか
   - (d) Calendar API・Drive API の1日の呼び出しの回数の見積もり（毎朝の運行と週次・月次で、どのジョブが何回ぐらい呼ぶか。コードとワークフローから数え、実測でないことを明記する）
   - (e) 出典の3ページと、割り当ての値のページ（quota-usage-tiers からリンクされている quota-overview・quota-pricing）を WebFetch で読み、上の「要約で読んだ内容」と照らす。とくに、MCP の義務が当たる条件の文言（AI モデルを使うサービスが、決まった呼び出しだけをするスクリプトを含むと読めるか）、発効日、自動処理の除外の有無、Standard の Calendar API・Drive API の上限値、個人の Google アカウントが持つプロジェクトの扱い。読めたページと読めなかったページを分けて書き、読めなかった項目は「未確認」のままにする（推測で埋めない）。条文の解釈は事実と分けて「チャット側・Code の読み」と明記する
3. issue を1件起票する。題の案:「Google Workspace の AI ツール追加条項と割り当ての階層への対応（2027-02-01 発効・2027-04-01 適用）」。本文に入れるもの: 出典の3つの URL、期日（2027-01 中に再確認、2027-02-01、2027-04-01）、手順2 の (a)〜(e) の要点（表は「CHAT-1218-GWS-01 のログの `## 報告` から引用」と指定して写す）、平野さんの手作業（https://console.cloud.google.com/workspace-api のダッシュボードで Calendar・Drive の使用量と、絞り込みの予測を見る。プロジェクトの持ち主が Workspace の組織か個人のアカウントかも見る）、判断が要ること（(b) のジョブを MCP・CLI に替えるか、Scaled に登録するか、内部使用の例外を使えるか）。ラベルは既存の issue の付け方に合うものが明らかなら付け、迷うなら付けずに報告に書く（新しいラベルは作らない）。起票した番号と URL を報告に書く。

## 止まる条件
- 同じ論点の open issue がある（起票せず報告する）
- 洗い出しのためにコード・ワークフロー・ガイド文書を変える必要が出た（変えずに報告する。この指示で変えてよいのはログと新しい issue だけ）
- 鍵・Secret の値、サービスアカウントのアドレス、プロジェクトの ID、シートの ID をログか issue に書かないと説明できない箇所がある（伏せて書き、伏せたことを報告する。止まらない）
- 出典のページが1つも読めない（手順2 の (a)〜(d) までを報告に書き、issue は起票して (e) を「未確認」とする。止まらない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-GWS-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-18）

- 0. 指示欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致
- 識別子 GWS: `git log --all -E --grep 'CHAT-[0-9]{4}-GWS-'` と `docs/logs/CHAT-*-GWS-*.md` の追加の履歴はどちらも0件（`git fetch --unshallow` の後）。同じ Chat-Ref のコミットも無し
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてある
- 0章ゲート: 実装を含まない指示なので対象外。指示文が対象にする既存の issue は無い（state の確認は対象外）。「マージ: 承認済み（条件つき）」ではない
- 作業ブランチ: `work/1218-gws` はローカルにもリモートにも無かったので `git checkout -b work/1218-gws origin/cloudflare`（着手時 HEAD bf85b0a23a）

### 手順1: 同じ論点の issue

- REST の `search/issues`（`is:issue` が要る）で、Workspace・MCP・追加条項・ai-tools・割り当て・quota・Scaled・Calendar API・Drive API・addendum を検索。同じ論点（AI ツールの追加条項・割り当ての階層）の issue は open にもクローズ済みにも無かった
- 近い候補の本文とコメントを語（mcp・追加条項・addendum・ai-tools・quota・scaled・tier・階層）で見た: #601・#430・#96・#651・#304。#304 のコメントの「GitHub MCP の更新」は別の話で、同じ論点の決定は無い
- 未マージの `work/` ブランチ（11本）のコミットの件名に同じ目的のものは無い

### 手順2: 洗い出し（読むだけ）

- 呼ぶ箇所は `googleapis`・`service_account`・`google.auth` などを scripts・workers・.github/workflows で grep し、部品（`lib/gcal.py`・`lib/sheets.py`・`lib/sheets_write.py`・`lib/ryoei_book.py`）の呼び手と、ワークフローの `credentials_json`・`secrets.*` で主体と鍵を突き合わせた
- Claude API を呼ぶのは `lib/dojo_guest.py`（sync_dojo_calendar から）・`convert_x_posts.py`・`research_candidates.py`・`workers/ask/src/ask.mjs` の4か所。ほかの AI の API（OpenAI・Gemini など）を呼ぶ箇所は無い。`tools` を渡すのは research_candidates だけ
- research-candidates は run-daily の `sokuho`（kind D）では Claude を呼ばない（docs/notes/github-actions.md の表と run_sokuho のコード）。Claude を呼ぶ kind は手動の実行だけ
- (d) は、run-daily の 04:00 JST の1回と、issue の開け閉め・再生成の回数から数えた。issue を閉じた件数は REST の検索で 2026-11-18〜12-17 に137件
- (c) はリポジトリの `.claude/`・`.mcp.json`（無い）を grep。セッションの道具の一覧に claude.ai のコネクタの Google Calendar（遅延読み込み）が出ていることは見たが、呼んでいない
- docs/notes/google-cloud.md「コードが呼ぶ API」の表との食い違いは下の `## 報告` に書いた（文書は直していない）

### 手順2 (e): 出典の取得

- このセッションに WebFetch の道具は無く、ネットワークの許可に `*.google.com` があるので、curl で HTML を取って scratchpad で文字にして読んだ（指示文の「WebFetch で読み」と手段が違う。読んだのは原文そのもの）
- 読めたページ: ai-tools（英語の原文）、configure-mcp-servers（日本語と英語）、quota-usage-tiers（日本語と英語）、quota-overview・quota-pricing・quota-dashboard（英語）、Calendar API の quotas・Drive API の quotas（英語）。どれも HTTP 200
- 読めなかったページ: なし。Workspace API の課金規約（api-billing）と Sheets API の上限のページは指示の対象外なので読んでいない
- 日本語版は機械翻訳で、ぶつ切りの行があったので、条件の文言は英語版で確かめた

### 手順3: 起票

- #786 を起票（ラベル「分野: 自動化」。期日のある外部の変更への対応の #538・#539 と同じ付け方。「状況:」のラベルは付けていない）
- 本文の表は下の `## 報告` の表を短くしたもの

### cloudflare へ入れる（ログと決定のみ）

- 送る分は `docs/logs/CHAT-1218-GWS-01.md`・`docs/decisions/automation.md` だけ（`git diff --no-renames --name-only origin/cloudflare...HEAD`）。再 fetch 後に `git merge-base --is-ancestor origin/cloudflare HEAD` が真
- `git push origin work/1218-gws:cloudflare` の範囲: `bf85b0a23a..ea7c91ca36`
- この節を足した最終ログを、同じ手順の追いの push で cloudflare へ入れる

### 指示文の読み方で選んだこと

- 「サービスアカウントのメールアドレス・…・鍵の名前以外の値は、ログにも issue にも書かない」は、止まる条件（アドレス・ID は伏せる）と合わせて「アドレス・ID は書かない、鍵（Secret）の名前は書いてよい」と読んだ。Secret の名前は docs/notes/github-actions.md「権限と Secret の渡し方」に既に出ている。アドレス・プロジェクトの ID・シートの ID・カレンダーの ID は書いていない（伏せる必要のあった箇所は無い）

## 報告

- 状態: 完了
- ブランチ: work/1218-gws
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-GWS-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gws
- 確認用URL: なし
- マージ: ログと決定のみ（ドキュメントのみ。指示文の「マージ:」の行のとおり cloudflare へ入れる）
- issue: #786（起票）
- 判断が必要なこと: なし（#786 に移した）
- 未確認の項目: 平野さんが 2027-01 中に #786 の「平野さんの手作業」を行う（Workspace のダッシュボードの Calendar・Drive の使用量と絞り込みの予測、各プロジェクトの持ち主が Workspace の組織か個人か、チャット側のカレンダーのコネクタが Google の MCP か）。個人のアカウントのプロジェクトが「内部」「外部」のどちらに当たるかは原文に記述が見当たらず未確認
- エラー: なし

### (a) Google Workspace の API を呼ぶ箇所

認証はすべてサービスアカウント（GitHub Actions は `google-github-actions/auth` の `credentials_json` による ADC か、鍵の JSON を環境変数から読む。Worker は鍵で JWT を署名してトークンを取る）。利用者の同意を取る OAuth の経路は無い。Gmail API を呼ぶ箇所は無い。

| ファイル | API | 読み・書き | 呼ぶ主体 | 鍵 |
|---|---|---|---|---|
| `scripts/lib/gcal.py`（部品） | Calendar v3（events の list・insert・update・delete） | 呼び手による | 下の gcal の行 | ADC（呼び手の鍵） |
| `scripts/fetch_yotei.py` | Calendar（list 2回） | 読む | run-daily `live` → update-live-channel `yotei` → sync-yotei | `GCP_SA_KEY` |
| `scripts/sync_live_calendar.py` | Calendar | 読む・書く | 同上（sync-yotei の最後） | `GCP_SA_KEY` |
| `scripts/sync_dojo_calendar.py` | Calendar | 読む・書く | run-daily `dojo` → sync-dojo-calendar | `GCP_SA_KEY` |
| `scripts/sync_birthday_calendar.py`（gcal を使わず自前の `_request`） | Calendar | 読む・書く | run-daily `birthday` → sync-birthday-calendar | `GCP_SA_KEY` |
| `scripts/sync_books_calendar.py` | Calendar | 読む・書く | run-daily `books` → sync-books-calendar | `GCP_SA_KEY` |
| `scripts/mark_issue_events.py` | Calendar（list・update） | 読む・書く | mark-issue-events（issue の closed・reopened、手動） | `GCP_SA_KEY` |
| `scripts/generate_pro_pages.py`（`calendar_session` 533〜、`load_dojo_items` 540〜） | Calendar（道場部ゲストの公開カレンダーの list） | 読む | regenerate-page の `pro_pages`（run-daily の live〈update-live-channel〉・sns〈all〉・saikyo、run-weekly の youtube〈all〉、cloudflare への push、手動） | `SHEETS_READER_SA_KEY`（calendar.readonly） |
| `scripts/fetch_x_posts.py`（`can_edit` 385〜） | Drive v3（files.get の capabilities.canEdit） | 読む（メタデータ） | run-daily `xfetch` → fetch-x-posts | `LIVE_SHEETS_SA_KEY`（ADC、drive.metadata.readonly） |
| `scripts/lib/ryoei_book.py`（`generate_ryoei_pages.py` から） | Drive v3（`book_id` の files.list 1回。`--check` のときだけ `folder_listing` の一覧と PDF の files.get alt=media） | 読む | regenerate-page の `ryoei_pages`（run-daily の live・sns、run-weekly の youtube、push、手動） | `SHEETS_READER_SA_KEY`（drive.readonly） |
| `scripts/lib/sheets.py` | Sheets v4 | 読む | 生成・確かめのスクリプト（generate_*.py・check_*.py・regenerate.py・research_candidates.py・sync_books_calendar.py・sync_live_calendar.py・update_*.py ほか lib/ の部品）。`SHEETS_READER_SA_KEY` を受ける全ジョブ | `SHEETS_READER_SA_KEY` |
| `scripts/check_sheets_reader.py`（lib/sheets.py を通さず直接） | Sheets v4 | 読む | check-sheets-reader（手動） | `SHEETS_READER_SA_KEY`（ADC） |
| `scripts/lib/sheets_write.py` と呼び手13本（feed_updates・research_candidates・update_sns_book・write_live_channel_candidate・import_houou_ampai・update_abema_book・write_yotei_sheet・lib/other_book・write_live_layer1・fetch_x_posts・append_live_layer3_candidates・convert_x_posts・feed_note_articles） | Sheets v4 | 読む・書く | run-daily の live・sns・saikyo・xfetch・xconvert・sokuho、sync-yotei、import-houou-ampai、run-monthly の closed、各ワークフローの手動 | `LIVE_SHEETS_SA_KEY`（ADC） |
| `workers/ask/src/weekly.mjs`（`syncSheet` 135〜） | Sheets v4 | 読む・書く（追記・行の削除） | Worker mj-ask の cron（月曜 03:00 JST）、ask-weekly（手動で入口を呼ぶだけ） | Worker の Secret `GOOGLE_SA_KEY` |

対象外（1行）: Search Console（`fetch_gsc.py`・`inspect_gsc_urls.py`）・YouTube Data（`fetch_youtube_channels.py`・`fetch_youtube_meta.py`・`fetch_live_channel_raw.py`・research_candidates の kind G）・Places と Maps Experience agent tools（`convert_x_posts.py`）。

docs/notes/google-cloud.md「コードが呼ぶ API」の表との食い違い（文書は直していない）:

- Calendar の行は `scripts/lib/gcal.py`・`scripts/sync_birthday_calendar.py` だけで、gcal の呼び手（fetch_yotei・sync_live_calendar・sync_dojo_calendar・sync_books_calendar・mark_issue_events・generate_pro_pages）が載っていない。とくに generate_pro_pages がシートの読み取りの鍵で Calendar を読むことが表から読めない
- Sheets の行に `scripts/check_sheets_reader.py`（lib/sheets.py を通さず直接呼ぶ）が無い
- Search Console の行に `scripts/inspect_gsc_urls.py` が無い（この指示では対象外の API）
- Drive の行は一致

### (b) 同じジョブ・Worker で Claude API も呼ぶもの

ほかの AI の API を呼ぶ箇所は無い。どれもモデルに Google の API を道具（tool use・MCP）として渡していない。

| ジョブ | Google の API | Claude の呼び方（関数・行） | Google を呼ぶもの（関数・行） |
|---|---|---|---|
| run-daily `dojo`（sync-dojo-calendar.yml） | Calendar 読む・書く、Sheets 読む（`_fetch_book`） | `scripts/lib/dojo_guest.py` の `read_image`（161〜185。`messages.create` は 166）。画像入力1回、`tools` なし、構造化出力（json_schema）。呼ぶのは `scripts/sync_dojo_calendar.py` の `_sync_image`（104〜、130） | スクリプト: `_sync_image` の `gcal.authorized_session`（150）、`_read_calendar`（387〜396、list 2回）、`_apply_plan`（288〜297、update・delete・insert）。モデルの出力（JSON）を `parse_entries` で予定に直し、決まった呼び出しをする。足す・直す予定の中身はモデルの読み取りで決まる |
| run-daily `xconvert`（convert-x-posts.yml の all） | Sheets 読む・書く | `scripts/convert_x_posts.py` の `claude_create`（155〜166）、`convert`（198〜、create は 200）、`judge_photo`（294〜、create は 305）。`tools` なし、構造化出力 | スクリプト: `run_all`（772〜、create の用意は 795）→ `write_rows`（650〜）・`write_cells`（907〜）。書く値はモデルの出力で決まる。run-monthly の `closed` は同じスクリプトだが Claude を呼ばない（Places だけ） |
| research-candidates.yml の kind A・B・C・G など（手動だけ） | Sheets 読む・書く | `scripts/research_candidates.py` の `research`（1408〜、create は 1415）で tool use。道具は `web_tools`（136〜146）の web_search・web_fetch（Anthropic のサーバーツール。blocked_domains は ryoei.pro だけ）と、結果を返す submit の道具（`TOOLS` 155〜） | スクリプト: main の `sheets_write.authorized_session`・`get_values`（1677〜）と、書き込みの `append_rows`。書く値はモデルの出力で決まる。run-daily の `sokuho`（kind D、`run_sokuho` 1070〜）は Claude を呼ばない |
| Worker mj-ask | Sheets 読む・書く | `workers/ask/src/ask.mjs` の `callClaude`（385〜405）。`tools` なし。質問の入口の経路 | 週次の cron の `weekly`（163〜）→ `syncSheet`（135〜161）。Claude とは別の起動の経路で、1回の呼び出しで両方は動かない |

### (c) Claude Code のセッション・hook・skill・設定

| 対象 | Google Workspace の API・MCP・CLI |
|---|---|
| `.claude/settings.json`（permissions・hooks・language だけ） | 無い（mcpServers も無い） |
| `.claude/hooks/`（mj-git-guard.py・mj-stop-tests.py） | 無い |
| `.claude/skills/`（cloudflare・domain-modeling・grill-me・grill-with-docs・grilling・verifier-mj・writing-for-agents）・`.claude/agents/`・`.claude/rules/` | 無い（cloudflare の参考資料に Google Cloud の語が出るだけ） |
| `.mcp.json` | ファイルが無い |
| リポジトリの外: claude.ai のアカウントのコネクタ | このクラウドセッションの道具の一覧に Google Calendar のコネクタ（説明は「MCP server provided by Google Calendar API」）が出ている。この指示では呼んでいない。チャット側はコネクタでカレンダー「ryoei.pro」に予定を作る（docs/notes/chat-routines.md「期日とカレンダー」。ryoei.pro だけを共有した別アカウント）。Google の MCP（calendarmcp.googleapis.com）か、どのプロジェクトの割り当てに数えるかは未確認 |

### (d) Calendar API・Drive API の1日の呼び出しの見積もり

コードとワークフローから数えたもの（実測ではない）。run-daily は毎日 04:00 JST に1回（workers/scheduler/schedule.json）。

| API | 呼ぶもの | 頻度 | 1回の呼び出し |
|---|---|---|---|
| Calendar | fetch_yotei | 毎朝（live の取り込みが動いた日） | list 2（全期間 約1,100件。1ページ 2,500件なので各1要求） |
| Calendar | sync_live_calendar | 毎朝（同上） | list 1＋差分の書き込み（削除は1回30件まで） |
| Calendar | sync_dojo_calendar | 毎朝 | 画像1〜2枚 × list 2 ＝ 2〜4。書き込みは画像が変わった日だけ |
| Calendar | sync_birthday_calendar | 毎朝 | list 2（2回読んで比べる）＋差分（ふだん0） |
| Calendar | sync_books_calendar | 毎朝 | 前回と同じなら0。違えば list 1＋差分 |
| Calendar | generate_pro_pages | pro_pages の再生成ごと（毎朝の live、sns に変化がある日、月曜の saikyo・youtube、push・手動） | list 1 |
| Calendar | mark_issue_events | issue を閉じる・開き直すたび（2026-11-18〜12-17 に閉じたのは137件、1日4〜5件） | list 1＋【済】の update（1回20件まで） |
| Drive | fetch_x_posts | 毎朝（xfetch） | files.get 1 |
| Drive | ryoei_book | ryoei_pages の再生成ごと（毎朝の live、sns に変化がある日、月曜の youtube、push・手動） | files.list 1 |

- 合計の見込み: Calendar はふだんの日で読み 15〜20回前後、書き 0〜数十回（予定表の大きな変更の日は増える）。Drive は 1日 2〜数回
- 週次（run-weekly）・月次（run-monthly）の本に Calendar・Drive を直接呼ぶものは無い。run-weekly の youtube の全ページ再生成で、上の pro_pages・ryoei_pages の分が1回ずつ増える
- 鍵ごとにプロジェクトが分かれているかはセッションから見えない（割り当てはプロジェクトごと）

### (e) 出典と「要約で読んだ内容」の照らし合わせ

読めたページ（2026-12-18 に curl で原文を取得）: ai-tools（Last modified: November 24, 2026）、configure-mcp-servers（最終更新 2026-12-17 UTC）、quota-usage-tiers（2026-12-09 UTC）、quota-overview・quota-pricing・quota-dashboard（2026-12-09 UTC）、Calendar API quotas・Drive API quotas（2026-12-12 UTC）。読めなかったページ: なし。

| 要約で読んだ内容 | 原文 | 照らした結果 |
|---|---|---|
| AI エージェント等が Workspace のデータに触るときは Google の MCP（CLI を含む）を使う義務。自動処理向けの除外は見当たらない | Addendum の Additional Terms 1「The GWS Access Tool must use a Google MCP where the GWS Access Tool is or is driven by an AI Agent, an AI Harness or an AI model or service employing an AI model」。GWS Access Tool は「any AI Agent, AI Harness, software, application, AI model, service employing an AI model, or other tool that can be used to obtain or access user data via a GWS Access Point」。Google MCP の定義に「such as Google Workspace CLI」 | 一致。Addendum の本文に自動処理（スクリプト・サービスアカウント・cron）の除外は無い。内部の用途の除外も Addendum の本文には無い（下の行） |
| 追加条項の発効は 2027-02-01、割り当てと課金は 2027-04-01 | Addendum の本文に発効日は無い（Last modified だけ）。quota-usage-tiers の表に「February 1, 2027: The Workspace AI Tools Addendum takes effect」、規約の一覧に「（2027 年 2 月 1 日発効）」。2027-04-01 に「Google Workspace begins enforcing standard usage limits across all Cloud projects. Scaled Tier billing takes effect」 | 一致（2027-02-01 の出どころは Addendum ではなく説明ページ） |
| REST の階層の対象は Gmail・Calendar・Drive だけ。MCP は Sheets を含む。Standard は1日・1プロジェクト・1プロダクト 5,000 | 「For REST APIs, tiering currently applies only to the Gmail API, Calendar API, and Drive API」。MCP は gmailmcp・calendarmcp・drivemcp・docsmcp・sheetsmcp・slidesmcp・chatmcp・tasksmcp の8つ、Standard は 5,000 requests per day, per project, per product | 一致 |
| Standard は無料・請求先不要。Scaled はプロジェクト単位の従量課金。内部使用の例外は特権管理者が有効にする | 一致する記述あり（Scaled は「whole Cloud project, not on a per-API or per-MCP basis」、例外は「Google Workspace super administrator privileges for the organization that owns the project」） | 一致。追加: Scaled にすると MCP の無料枠が消え、Gmail・Calendar・Drive の MCP は最初の要求から課金 |
| 2027-02-01 以降、MCP を使わず REST を直接呼ぶ外部の AI エージェントは Standard に制限。組織内部の用途は REST・MCP・CLI のどれでもよい | 「Starting February 1, 2027, external AI agents or similar access tools that call Google Workspace REST APIs directly instead of MCP are limited to Standard Tier quotas, regardless of the tier selected」「Internal agentic use cases aren't required to use MCP」 | 一致。「内部」の記述は quota-usage-tiers・quota-dashboard・Calendar の quotas のページにあり、Addendum の本文には無い |
| Standard の REST の上限値は別ページ | Calendar API: 1分・1プロジェクト 10,000、1分・1ユーザー・1プロジェクト 600。1日の上限の記載は無い。Drive API: 1分・1プロジェクト 1,000,000 クォータ単位、1分・1ユーザー 325,000 単位、1日・1プロジェクトの下り 1 TiB（「doesn't enforce this quota yet」）。Scaled の REST の1日の無料枠（請求先アカウントあたり）は Calendar（Plus）1,000,000、Drive は Light 20,000,000・Medium 7,000,000・Plus 4,000,000・Premium 1,000,000 | 一致（値は Calendar・Drive の quotas のページと quota-pricing） |
| 個人の Google アカウントが持つプロジェクトの扱い（指示の (e) の追加の項目） | Standard は「all new and existing Cloud projects」に既定で当たる。内部使用の例外は、Workspace 組織の Cloud 組織の下のプロジェクトだけ（「No organization」のプロジェクトは移してから）、外部向けの OAuth 同意画面・クライアントが無いこと（サービスアカウントだけのプロジェクトは可）、同じ Workspace 組織の利用者だけが使うこと。configure-mcp-servers に「individual developer using a personal Google Account」向けの MCP の設定の手順がある | 個人のアカウントのプロジェクトは例外を使えない。「内部」「外部」のどちらに当たるかの記述は見当たらない（未確認） |

Code の読み（事実ではない）:

- 条文1の条件「is or is driven by … an AI model or service employing an AI model」は、dojo・xconvert のように、Google を呼ぶのはスクリプトでも書く中身がモデルの出力で決まる処理に当たる余地がある。条文だけでは外れるとは言い切れない
- 一方、Google の説明ページは区分を「external AI agents」と「internal agentic use cases」で書き、内部は MCP が要らないとする。mj のジョブは平野さんのプロジェクトのサービスアカウントが平野さんのデータに触るもので、内部に当たる見込みが高いが、「内部」が内部使用の例外の有効化と結びつくのか（個人のプロジェクトはどうなるのか）は原文から読み切れない
- 当たった場合の割り当ての影響: REST を直接呼ぶ分が Standard に制限されるだけ。Calendar・Drive の Standard の REST の上限は1分あたりで、(d) の見込みを大きく上回るので、影響は小さい見込み。条文1に反したときの措置は Addendum に書かれていない（条文3は (a)〜(g) の禁止事項に対する措置）
- research-candidates の web_fetch は公開の Web ページを読むだけで、GWS Access Point（Workspace の API・コネクタ・CLI）に触らない
- 直接に当たりやすいのは (c) のチャット側のカレンダーのコネクタ（第三者の AI ハーネスが Calendar に触る。Addendum の Third-Party Access Tool）。Google の MCP を使っていれば条文1は満たす

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ea7c91ca）: https://github.com/retroeater/mj-logs/tree/main/guide/ea7c91ca

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ea7c91ca/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ea7c91ca/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ea7c91ca/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ea7c91ca/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ea7c91ca/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ea7c91ca/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bf85b0a2.md
