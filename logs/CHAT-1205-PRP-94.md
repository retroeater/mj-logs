# CHAT-1205-PRP-94

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-prp-sheets
- 着手時HEAD: 0afac1119

## 指示

【Claude作成】Claude Code 向け指示：もう読まれていないスプレッドシートのブック・シート・列・行を洗い出す（読むだけ。消すのは平野さん）
Chat-Ref: CHAT-1205-PRP-94
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1205-PRP-93 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-sheets の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-sheets を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-sheets origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
旧 jpml_pros.html の退役（#645）とコードの片付け（CHAT-1205-PRP-86〜89）の後に、ryoei.pro のコード・ワークフロー・Worker がもう読んでいない（書いてもいない）スプレッドシートのブック・シート・列と、消してよい行を洗い出し、平野さんが手で消すための表を作る。この指示ではスプレッドシートを変えない。

### 決定（2026-12-05、平野さん）
- すべてのレビューが終わった後に、消してよいブック・シート・列・行を教えてほしい（21:41）

### 前提（チャット側。平野さんの決定ではない）
- スプレッドシートの ID・タブ名・列名はコードの定数（`scripts/lib/` の各モジュール・`generate_*.py`・`check_*.py`・`fetch_*.py`・`update_*.py`・`workers/` の取り込み）にある。正の一覧は docs/notes/static-generation.md・docs/notes/sns-book.md・docs/decisions/pros.md 等（要確認）。識別子（スプレッドシートの ID）はログに書かない（ブックの名前で書く）
- CHAT-1205-PRP-84・88 で、旧ページだけが読んでいたシート（`lib/pro_stats.fetch_sources()` が読んでいたリーグ・旧「対局」・最強戦・鳳凰の組など）を読まなくなった。CHAT-1205-PRP-86 の表の #29 にその一覧がある
- 平野さんが手で使うシート（入力用・控え・履歴として残すもの。例: 「書籍」の「表示」N の行は消さずに履歴として残す〈2026-12-04 の決定〉、「役職」の「出典」の列は画面に出さず控えとして残す〈2026-12-03〉）は、コードが読んでいなくても「消す」に数えない。docs/decisions に残すと決めた記録があれば「残す（決定）」と書く
- 実物のブックのシート・列の一覧を読むには、サービスアカウントの読み取りが要る。今ある読み取りだけの手段（例: `scripts/check_sheets_reader.py` と、それを動かすワークフローの check・dry_run の入力）があれば、それを作業ブランチで手動実行して一覧を取ってよい。書き込む実行・新しいワークフローは使わない。手段が無ければ、コードの側から分かる範囲（コードが読む・書くブック・シート・列の一覧）だけで表を作る
- 行の候補は、コードが読み飛ばす行（例: 退会者・「表示」N・非表示の行）で、決定で残すと決まっていないもの。行は件数とシート名・条件で書き、人の名前は書かない

## 手順
1. コード・ワークフロー・Worker・docs の手順（手で使うスクリプト）から、読む・書くブック・シート・列を全部洗い出し、ログの `## 経過` に表にする（ブックの名前・シート・列 → 読む／書く使い手〈ファイルと関数〉）
2. 読み取りだけの手段がある場合は、作業ブランチで実行して実物のシート・列の一覧を取り、手順1の表と突き合わせる。どの使い手も無いブック・シート・列を「消す候補」、決定で残すものを「残す（決定）」、判断がつかないもの（手で使っていそう・ほかのサイトや連盟の作業が使っていそう）を「要判断」にする
3. `## 報告` の「判断が必要なこと」に、消す候補と要判断の件数と、平野さんが手で消すときの順番の注意（先に消すと止まる生成があれば）を書く。表への参照でよい

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 実物の一覧を取るのに、書き込む実行・新しいワークフロー・新しい Secret が要る（使わずに、コードの側の表だけを書いて止まる）
- 同じ論点の open issue に他セッションの着手中コメントがある（`gh issue list --state all --search` で「シート」「列」「片付け」「削除」を探す）
- 1つのセッションで全部を調べ切れない（調べた範囲の表を書き、残りを報告に書いて止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（変わるのは docs/logs と docs/decisions だけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-94.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-sheets は無い → `git checkout -b work/1206-prp-sheets origin/cloudflare`（0afac1119）

- 同じ論点の issue: `search/issues`（open、題に「シート」「列」「片付け」「削除」「スプレッドシート」）で #337（シートと生成ページの対応を引けるようにする）・#573・#630・#274・#637・#357・#492。#337 が近い論点（シート→ページの対応）だが着手中のコメントは無く、目的（消す候補の洗い出し）も違う。他セッションの着手中は無い
- 読み取りだけの手段: `scripts/check_sheets_reader.py`（`check-sheets-reader.yml`、手動実行だけ・`contents: read`・Sheets API の readonly のスコープ・シートに書かない）がある。出すのはタブ名・行数・列数と成否だけで、**見出しの文字とセルの値は出さない**。列の名前と行の条件ごとの件数を実物で取るには、スクリプトを変えるか新しいワークフローが要るため使っていない（止まる条件の「新しいワークフロー」を避け、列はコードの側の表と列数の差で書く）
- 起動前に進行中・待ちの Actions の実行が無いことを確かめ、作業ブランチで手動実行した（run 47576654786、success）

### 手順1: コードが読む・書くブック・シート・列（使い手）

範囲は `scripts/*.py`・`scripts/lib/*.py`・`scripts/apps_script/*.gs`・`workers/`・`.github/workflows/*.yml`（scripts/tests/ は使い手に数えない）。読み取りはすべて `lib/sheets.py`（Sheets API）、書き込みは `lib/sheets_write.py`（`fetch_x_posts.py`・`convert_x_posts.py` は `_request` を直に呼ぶ）。gviz で読むコードは無い。RP は `regenerate-page.yml` → `regenerate.py` → `generate_*.py`。洗い出しは新しい文脈のサブエージェントに任せ、「対局」「リーグ」のタブ・「リーグキー」の読み手は手元の `grep` で確かめ直した。

| ブック | シート | 使う列 | 読む/書く | 使い手 | ワークフロー |
|---|---|---|---|---|---|
| R_タイトル戦_成績 | 鳳凰 | 名前・期・前後・リーグ・組・順位・結果・入替戦・合計・表示・第1〜13節。リーグキーは見出しの確かめだけ（値は使わない） | 読む | `lib/houou_tab.fetch_rows`・`lib/houou_leagues.load`・`lib/houou_race.load_periods`・`generate_houou_pages`（`load_rows`・`load_tab` ほか）・`lib/pro_stats.fetch_sources`・`check_unused_names` | RP・check-meibo・update-live-channel |
| 同 | 桜花・JWRC・WRCR | 名前・期・リーグ（JWRC・WRCR は無し）・順位・結果・入替戦（桜花）・合計・表示・第1〜N節。桜花のリーグキー・表示・リーグは `pro_stats` では見出しの確かめだけ | 読む | `generate_houou_pages`（ouka・jwrc・wrcr と ask_data_*）・`pro_stats`（桜花） | RP・check-meibo |
| 同 | 最強戦 | 対局日・年度・対局・ステージ・卓・順位・結果・名前・表示 | 読む | `generate_saikyo_pages.fetch_rows`（update_abema_book・research_candidates・collect_saikyo_images・check_unused_names・generate_ask_data_saikyo）・`check_saikyo_unregistered.collect_undated` | RP・regenerate-saikyo・check-image-links・check-saikyo-unregistered・research-candidates |
| 同 | 良栄 | 日付・ID・団体・タイトル・対局・対局者・着順・得点・結果・twitter_url・表示 | 読む | `generate_rh_results.fetch`・`generate_rh_results_detail.fetch` | RP |
| 同 | 対局 | — | — | **使い手なし**（aa0b455b0 で `pro_stats` から外したのが最後） | — |
| R_タイトル戦_マスタ | タイトル | 大会名・期・期の表記・タイトル・順位・名前・日付・表示・備考（確かめ） | 読む | `generate_title_pages.fetch_tab`・`generate_houou_pages`（決勝の最高到達）・`check_unused_names`・`research_candidates`・`write_live_channel_candidate` | RP・update-live-channel・research-candidates |
| 同 | タイトル戦 | 大会名・slug・表示順・区分・状態・自動掲載 | 読む | `generate_title_pages`・`generate_live_pages.read_sheet`・`lib/live_layer3.fetch_auto_titles` | RP・update-live-channel・sync-yotei |
| 同 | Ampai | タイトル戦・期・前後・リーグ・組・Ampai URL | 読む | `lib/ampai.fetch`（generate_houou_pages・check_ampai） | RP・check-meibo |
| 同 | リーグ | — | — | **使い手なし**（aa0b455b0 で `pro_stats` から外したのが最後） | — |
| R_選手 | プロ | 登録名・表示・ソートキー（ほかの写真・SNS は R_選手_SNS から） | 読む | `lib/pro_sheet.fetch_pros`（直接と `lib/sns.fetch_pros` 経由。pro・title・houou・wayhome・books・ask_data・birthdays・dictionary・update_sns_book・check_meibo・check_wayhome・check_image_links・fetch_youtube_channels） | RP・update-sns-book・check-meibo・check-wayhome・check-image-links・fetch-youtube・sync-*-calendar |
| 同 | 連盟プロ以外 | 名前・名前かな・所属団体・所属補足 | 読む | `lib/name_book`・`houou_race`・`generate_books_pages`・`generate_ask_data`・`generate_saikyo_pages`・`update_sns_book`・`research_candidates`・`generate_title_pages`・`check_unused_names` | RP ほか |
| 同 | 別名 | 変換前・変換後・区分・備考 | 読む | 同上 | RP ほか |
| 同 | 役職 | 登録名・役職（出典は読まない） | 読む | `generate_pro_pages`（`load_posts`） | RP |
| R_選手_SNS | 【1】元データ | シート・名前・名前かな | 書く | `update_sns_book.run_update` | update-sns-book |
| 同 | 【2】ID・【3】画像取得・【4】手動補正 | 名前・状態・X・note・YouTube・各画像 URL・X状態 | 読む／書く（【4】は見出しだけ） | `lib/sns`・`update_sns_book`・`check_sns_book_images`・`collect_saikyo_images` | RP・update-sns-book・check-image-links |
| R_連盟_YouTube | 【1】〜【4】 | 全列（【4】は動画ID） | 【1】書く・【2】読む／書く・【3】読む／追記・【4】読む | `write_live_layer1`・`write_live_channel_candidate`・`lib/live_layer3`・`append_live_layer3_candidates`・`sync_live_calendar.read_exclusions` | update-live-channel・sync-yotei・RP |
| R_連盟_予定表 | 【1】〜【3】 | 全列 | 書く・読む／書く | `write_yotei_sheet`・`sync_live_calendar` | sync-yotei・RP |
| 同 | 【3】予定ID列の記録 | — | Apps Script `add_layer3_event_id.gs` が作った（手で一度実行） | **コードの使い手なし** | — |
| R_ABEMA_最強戦 | 【1】〜【3】 | 全列 | 【1】読む・【2】読む／書く・【3】読む／見出しだけ書く | `update_abema_book`・`generate_saikyo_pages.load_videos`・`check_unused_names` | regenerate-saikyo・RP |
| R_番組 | 帰り道・Mつく・女流勉強会・プロテスト | 全列 | 読む | `lib/wayhome`・`lib/mtsuku`・`lib/study`・`lib/exam` ほか | RP・fetch-youtube・check-wayhome |
| R_その他 | 辞書 | カテゴリ・よみ・単語・品詞 | 読む | `generate_resource_dictionary` | RP |
| 同 | 書籍 | ISBN13・原題・タイトル・著者・登録名・出版社・発売日・紙ASIN・Kindle ASIN・校正・備考・表示 | 読む | `generate_books_pages`・`generate_pro_pages`・`fetch_rakuten_books`・`sync_books_calendar`（手動だけ） | RP |
| 同 | 所属 | 所属・日本語（英語は読まない） | 読む | `generate_pro_pages`（`load_offices`） | RP |
| R_ログ | 【1】〜【3】・閉業 | 全列（閉業は place_id） | 読む／書く | `fetch_x_posts`・`convert_x_posts`・`lib/log_rows`・`generate_log_pages` | fetch-x-posts・convert-x-posts・RP |
| mj_saikyo_mens | 選手 | A・B・D・E・F・G・H（H="Y" の行） | 読む | `generate_saikyo_mens` | RP |
| 同 | 2026-1・2025 | — | — | **コードの使い手なし** | — |
| 孤立牌の比較（20210430_…） | シート1 | A・B・E（E="Y" の行） | 読む | `generate_resource_efficiency.load` | RP |
| 同 | 詳細 | — | — | **コードの使い手なし** | — |
| 連盟員名簿（連盟のもの） | 公開・【2】値貼付 | 公開は A〜F、【2】は登録名・英字姓・英字名 | 読む | `lib/meibo` | RP・check-meibo・sync-*-calendar |
| 同 | 【1】0.75・【3】変換表・【4】変換後 | — | — | **コードの使い手なし**（連盟のブック） | — |
| ryoei.pro_AIボット | 最初のシート | 全6列 | 読む／書く（古い行は Worker が消す） | `workers/ask/src/weekly.mjs:syncSheet` | Worker の cron・ask-weekly |
| R_候補 | 候補 | 全12列 | 読む／追記 | `research_candidates` | research-candidates |
| 同 | 鳳凰_連盟ニュース | — | — | **コードの使い手なし** | — |
| R_良栄（Drive で名前から探す。BOOKS に無いので実物の一覧は取っていない） | 説明・基本・出来事・駅・路線・ライフライン・素材 | 各タブの列（説明は --check の要約だけ） | 読む | `lib/ryoei_book.read_tabs`（generate_ryoei_pages） | RP |

- 行を読み飛ばす条件（コード）: 「表示」が Y でない行（プロ〈`hidden=True` の呼び手は含める〉・最強戦・良栄・成績の各タブ〈進行中の期は問わない〉・タイトル・書籍〈pro・楽天だけ〉・R_良栄）、名前・ID などの空の行、【3】の「掲載」、R_ログの「判定」と閉業。読み飛ばす行の件数は、値を読む手段が無いので数えていない
- 2026-12-05 の片付けで消えた読み取り: 「リーグ」「対局」は使い手なし。「最強戦」と「鳳凰」の組は残る使い手あり。旧 jpml_pros の退役（0b2305a4b）で「プロ」の「出身地」の列を読むコードが無くなった。`pro_stats.fetch_sources` は「鳳凰」「桜花」の「リーグキー」を今も必須の見出しとして読む（値は使わない）

### 手順2: 実物のタブの一覧（run 47576654786）との突き合わせ

実物のタブはブック15個（R_検証_sheets-reader は 404 で読めない＝検証用のブック。生成は読まない）。コードの表に無いタブは上の表の「使い手なし」の行だけで、逆にコードが読むのに実物に無いタブは無い。列は、`values.get` の列数とコードが使う列の数の差で見た（見出しの名前は取れない）。

| # | 分類 | ブック | シート・列・行 | 大きさ | 根拠 |
|---|---|---|---|---|---|
| 1 | 消す候補 | R_タイトル戦_成績 | タブ「対局」 | 2,339行・10列 | 使い手なし（旧 jpml_pros の対局者・実況・解説の数え。aa0b455b0 で外した）。残す決定なし |
| 2 | 消す候補 | R_タイトル戦_マスタ | タブ「リーグ」 | 21行・3列 | 使い手なし（同上、リーグ名の対応）。残す決定なし |
| 3 | 消す候補 | R_選手 | 「プロ」の「出身地」の列（実物は4列で、コードが使うのは登録名・表示・ソートキーの3つ。残る1列が出身地なら） | 1列 | 旧 jpml_pros だけが読んでいた（0b2305a4b）。見出しは平野さんが確かめる |
| 4 | 要判断 | R_タイトル戦_成績 | 「鳳凰」「桜花」の「リーグキー」の列 | 各1列 | 値はどこも使わないが、`pro_stats.fetch_sources` が見出しを必須にしている（**先に消すと check-meibo の Ampai の点検と生成が止まる**。消すならコードを先に直す指示が要る） |
| 5 | 要判断 | R_その他 | 「所属」の「英語」の列 | 1列 | 読まない（2026-12-05 の所属の決定で「英語」は読まないとした）。残す・消すの決定は無い |
| 6 | 要判断 | R_連盟_予定表 | タブ「【3】予定ID列の記録」 | 355行・6列 | Apps Script が一度きりで作った記録。コードは読まない |
| 7 | 要判断 | mj_saikyo_mens | タブ「2026-1」「2025」と、「選手」の C 列・I 列より右 | 143行・187行、列は4〜5 | コードは「選手」の A・B・D〜H だけ。ほかは「選手」を作る元の手作業のデータの可能性 |
| 8 | 要判断 | 20210430_「孤立牌」と「1メンツ+1」の比較 | タブ「詳細」と、「シート1」の C・D 列 | 295行・6列、2列 | コードは「シート1」の A・B・E だけ。2021 年の検証の資料 |
| 9 | 要判断 | R_タイトル戦_成績・マスタ、R_選手、R_その他 | 見出しの分からない列（実物の列数 − コードが使う列の数）: 桜花 18−17、JWRC 12−11、WRCR 12−11、最強戦 10−9、良栄 20−11、Ampai 7−6、辞書 5−4 | 計15列ほど | 見出しの文字を読む手段が無いので名前で突き合わせていない（数え違いもありうる）。平野さんが見出しを見てコードの列と比べる |
| 10 | 要判断 | R_タイトル戦_成績 | 「最強戦」「良栄」の「表示」が Y でない行 | 件数は未取得 | 生成は読み飛ばす。残す決定は見つけていない（成績の記録として残すかは平野さんの判断） |
| — | 残す（決定） | R_候補 | タブ「鳳凰_連盟ニュース」 | 5,899行 | 「資料として残す」（docs/decisions/automation.md の 2026-11-15 の節） |
| — | 残す（手で使う） | R_選手 | 「役職」の「出典」の列 | 1列 | 平野さんが入れる控えの列。docs/decisions/pros.md の決定は「画面に出さない」で、「残す」の文は無い（指示文の前提「控えとして残す」と書き方が違う） |
| — | 残す（決定） | R_その他 | 「書籍」の「表示」N の行 | 件数は未取得 | 「掲載しない」と決めた履歴をシートに残す（docs/decisions/pros.md） |
| — | 対象外 | 連盟員名簿 | 【1】0.75・【3】変換表・【4】変換後 | — | 連盟のブック（ryoei.pro のものではない。公開・【2】を作る元の可能性） |
| — | 残す | 上の表のほかのタブ・列 | — | — | コードが読む・書く |

- 行の候補は、値を読む手段が無いので件数を出していない（#10 と書籍）
- 消すときの順番の注意: #1・#2・#3 はどのコードも読まないので、どの順でも生成は止まらない（`check_sheets_reader.py` はブック単位でタブ名を持たない）。#4 はコードの直しが先。#7・#8 は消しても生成は止まらない（読む列の位置〈A〜H、A・B・E〉を変えないこと。列を消すと右の列が詰まり、列の文字で読む `generate_saikyo_mens`・`generate_resource_efficiency` の値がずれる）。#9 の列も、名前で読むタブ（成績・マスタ・その他）は消しても止まらないが、見出しの必須の列を消すと止まる
- コードのコメントの古い記述（今回は直さない。docs ではないため）: `sync-yotei.yml` の「gviz で読む」、`lib/sheets_write.py`・`lib/other_book.py`・`lib/video_book.py` の gviz・「リンクを知っている全員」の記述、`generate_houou_pages.py` の定数の無いコメント「『プロ』の読み…」

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと: `## 経過`「手順2」の表。消す候補3件（#1 R_タイトル戦_成績のタブ「対局」、#2 R_タイトル戦_マスタのタブ「リーグ」、#3 R_選手「プロ」の「出身地」の列〈見出しの確かめが要る〉）。要判断7件（#4 「鳳凰」「桜花」の「リーグキー」の列、#5 「所属」の「英語」の列、#6 予定表のタブ「【3】予定ID列の記録」、#7 mj_saikyo_mens の「2026-1」「2025」と「選手」の読まない列、#8 孤立牌の比較の「詳細」と「シート1」の読まない列、#9 見出しの分からない列〈15列ほど〉、#10 「最強戦」「良栄」の「表示」が Y でない行）。順番の注意: #4 は先にコード（`lib/pro_stats.py` の必須の見出し）を直さないと check-meibo と生成が止まる。#7・#8 は列の文字で読むので、読む列より左の列を消すと値がずれる。#1〜#3 はどの順でも止まらない。指示文の前提「役職の出典は控えとして残す〈決定〉」は、docs/decisions の文は「画面に出さない」だけで「残す」の文が無い（残すに分類した）

## 報告
- 状態: 完了
- ブランチ: work/1206-prp-sheets
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-94.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 済（ドキュメントのみ。docs/logs・docs/decisions）
- issue: なし（スプレッドシートは変えていない）
- 判断が必要なこと: なし
- 未確認の項目: 列の見出しの名前と、行の条件ごとの件数（既存の読み取りの手段は見出し・値を出さない。取るにはスクリプトかワークフローの変更が要る）。R_良栄（BOOKS に無い）の実物のタブ
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
