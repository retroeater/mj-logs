# CHAT-1207-MAP-01

- 着手日時: 2026-12-07
- 対象issue: なし（起票予定）
- ブランチ: work/1207-map
- 着手時HEAD: e613c4bb12

## 指示

【Claude作成】Claude Code 向け指示：log/ で Google マップの URL・店名から place_id を引く仕組み（Maps Experience agent tools の Resolution API）の調べと起票
Chat-Ref: CHAT-1207-MAP-01
マージ: ドキュメントのみ（ログ・docs/decisions）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1207-map を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-map の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1207-map を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Google Maps Platform が 2026-12-03 に一般提供にした Maps Experience agent tools（旧 Maps Grounding Lite）を log/ で使う。最初の1本として、実装の前に要る事実（規約・費用・今のコード・件数・平野さんの手作業）を調べ、issue を1本起票し、平野さんの決定を docs/decisions に残す。この指示ではコード・ワークフロー・シートは変えない。

### 決定（2026-12-07、平野さん）
- チャット側が挙げた活用案10件のうち、次の8件を検討の対象にする。残りの2件（駅の一覧に無い駅の候補出し、対局会場・道場部ゲストの「会場の近くの店」）は採らない
  - 案1: 【2】に残る旧共有リンク（maps.app.goo.gl・goo.gl）を place_id に直す
  - 案2: チャット側が地図の URL の16進から place_id を手で組み立てる手順（docs/notes/log-page.md の 2026-11-13 の決定）をやめ、Google の変換に置き換える
  - 案3: 毎朝の「確かめる投稿」に、店名・駅から引いた place_id の候補を付ける
  - 案5: log/ の店のカードを Places UI Kit で出す
  - 案6: ジャンル（#665、保留中）の代わりに、案5 の部品に出る Google のジャンルを使う
  - 案7: 「現在地から探す」を徒歩の所要時間の順にする
  - 案8: log/ の AI コンシェルジュ（MCP 経由）
  - 案10: Code のクラウドセッションに Maps の MCP を足す
- 進め方: 案1＋案2 を1本の issue で起票して着手する。案3 は同じ issue の中で効果を測るだけにし、増えなければ見送る。案5＋案6 は案1・案2 が済んだ後に採否を判断する。案10・案7 は見送る。案8 は後回しにする

### 前提（チャット側。平野さんの決定ではない）
チャット側が 2026-12-07 に公式の文書を読んで得たもの。どれも（要確認）で、手順2で今の公式の文書と突き合わせる。
- 案1・案2 に使うのは Resolution API（REST: `POST https://mapstools.googleapis.com/v1:resolveMapsUrls` と `v1:resolveNames`。MCP では resolve_maps_urls・resolve_names）。LLM を通さず、スクリプトから REST を直接呼ぶ形を考えている。出典: https://developers.google.com/maps/ai/maps-experience-agent-tools
- Resolution API の課金は Places API Text Search Essentials (IDs Only) の SKU で費用がかからない。出典: https://developers.google.com/maps/ai/usage-and-billing 。今の変換（`scripts/convert_x_posts.py` の Text Search、項目 `places.id`）と同じ SKU（docs/notes/google-cloud.md「無料の枠と単価（Places）」）なので、案3 は今の仕組みと結果がほとんど変わらない見込み
- Resolution API の上限は 1プロジェクト・1分あたりのクエリ数で決まり、1リクエストに複数の項目を入れても1クエリと数える。1リクエストの項目の上限は Place IDs のページ（https://developers.google.com/maps/documentation/places/web-service/place-id ）に 20 とある
- place_id はキャッシュの制限の対象外で、期限なく保存できる（https://developers.google.com/maps/documentation/places/web-service/policies ）。「Google から保存するのは place_id だけ」（docs/notes/log-page.md・log-stations.md、2026-10-29 の決定）は変えない
- サービス別の規約（https://cloud.google.com/maps-platform/terms/maps-service-terms ）は、チャット側は 2026-10-27 時点の写ししか読めず、節の名前が旧称「Maps Grounding Lite API」（B.10）だった。現行の節（Maps Experience Agent Tools）と Google ID Caching（A.3）の条文は読めていない
- MCP 経由で使うときの条件（つなぐ LLM が Google マップの内容をキャッシュ・保存・学習に使わないこと、出典の表示）は、REST を直接呼んで place_id だけを保存する使い方に当たらないと見ている
- API を使うには、Google Cloud のプロジェクトで Maps Experience agent tools API（`mapstools.googleapis.com`）を有効にし、API キーの制限にその API を足す必要がある見込み。これは平野さんの手作業になる
- 案5（次の候補）の費用: Places UI Kit の課金を無料にするトークン（agentic data visualization token）は、検索した本人へのその応答の中でしか使えず、保存した place_id から出すカードには使えない（https://developers.google.com/maps/ai/agentic-data-visualization-token ）。通常の Places UI Kit の SKU の課金になる
- 今の log/ の作り（docs/notes/log-page.md。チャット側は mj-logs の guide の写しで読んだ）: 店の鍵は place_id（103行目あたり）、旧「ログ」の共有リンクは【2】に残る分だけ（101・104行目あたり）、place_id を地図の URL から組み立てる手順（105行目あたり）、毎朝の確かめの空欄の理由（73・74行目あたり）。行番号は写しのもので、実物で確かめる

## 手順
1. 同じ論点の issue を検索する（Open とクローズ済みの両方。本文とコメントの決定まで）。検索語は「place_id」「goo.gl」「共有リンク」「Maps」「Places」「Resolution」「#665」。同じ論点の open issue があれば止まって報告する。関係する issue（クローズ済みを含む）は番号・題・状態・関係する決定の表にしてログの `## 経過` に書く。あわせて次の3点を確かめてログに書く: (a) `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/convert_x_posts.py`・`scripts/generate_log_pages.py`・`scripts/lib/url.py`・log/ の3層のシートを書くワークフローがあるか (b) それらの関数・定数の呼び出し元 (c) log/ が凍結中・`regenerate.py` の `FROZEN_FROM_ALL` でないか。直近3セッションのログで、ページ・内容の変更があったかも数えて書く（#492）
2. 次を調べ、結果を表にしてログの `## 経過` に書く（数には名前・ID の一覧も添える。店名と place_id は公開のページにある値なので書いてよい）
   - 規約と費用: 上の「前提」の各行を今の公式の文書と突き合わせ、行ごとに「合う・食い違う・読めない」と、読んだページの URL・最終更新日を書く。サービス別の規約は Maps Experience agent tools に当たる節と Google ID Caching の節の条番号と要点（キャッシュ・保存・出典の表示・LLM の条件）を書く。Resolution API の上限の値と、1リクエストの項目の上限も書く
   - 平野さんの手作業: API の有効化と API キーの制限に要る操作を、公式の文書で画面の名前（ボタン・欄）まで確かめて手順にする（名前から推測しない。確かめられない欄は「未確認」と書く）。権限・共有・組織ポリシーの制約があれば洗い出す。今の Places の呼び出しが使う Secret の名前と、同じキーを使い回せるか・別のキーが要るかも書く（値・プロジェクトの ID は書かない。#601 の台帳の扱いのとおり）
   - 今のコード: place_id を取っている箇所（関数名と行番号）、旧共有リンクを扱う箇所、毎朝の確かめに place_id の空欄がどう出るか
   - 件数: 本番の `log/search.json`（UA は `mj-internal`）から、店の URL が旧共有リンク（`maps.app.goo.gl`・`goo.gl`）の店の数と一覧、店の鍵が「p<投稿ID>」（place_id なし）の店の数と一覧。【2】【3】の全行（載っていない行を含む）の同じ数は、シートを読む既存の手段（ワークフローの dry-run など）で数えられれば数え、数えられなければ「未確認（実装の指示で数える）」と書く
3. issue を1本起票し、決定を記録する
   - 起票: 題は「log/: Google マップの URL・店名から place_id を引く（Maps Experience agent tools の Resolution API）」。本文に、目的・範囲（案1・案2 を実装、案3 は効果を測るだけ。測り方は「今 place_id が空の行に resolveNames を当て、Text Search で取れなかった分が何件取れるか」）・上の「決定」の8件の採否の一覧・手順2の結果の要約（ログのどの節の表かを指す）・平野さんの手作業の手順（各手順に、その操作をする画面への直接のリンクを付ける）・実装の指示の最初に置く確かめ（その API を1件だけ呼んで通ることを手動実行で確かめる）を書く。ラベルは log/ の既存の issue と同じものがあれば付け、無ければ付けずに報告に書く
   - 決定の記録: `docs/decisions/README.md` の書き方に従い、log/ の決定がある分野のファイル（チャット側の見立ては `docs/decisions/operations.md`。追記先の今の内容を読み、log/ の決定が別のファイルにあればそちら）に、見出し `## 2026-12-07（CHAT-1207-MAP-01）` で上の「決定」を書く。「前提」は決定として書かない。追記先と矛盾していて、どちらが正か判断が要るときは止まる。同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい（処理を報告に書く）

## 止まる条件
- 同じ論点の open issue がある、他セッションの着手中コメントがある
- 手順2で、place_id を保存してよいという前提、または Resolution API を REST で直接呼んでよいという前提が、今の規約・公式の文書と食い違う（起票せず、食い違いを「判断が必要なこと」に書く）
- 費用がかからないという前提が食い違う（起票せず、今の SKU・無料の枠・単価を「判断が必要なこと」に書く）
- 差分が docs/decisions/ と docs/logs/ のほかに出る（コード・ワークフロー・ほかの docs の食い違いを見つけても直さず、報告か起票する issue の本文に書く）
- 上のほかの前提の食い違い（上限の値・項目の上限・画面の名前・行番号など）では止まらず、実物の値で進めて報告に書く
- 一時的な接続の失敗（公式の文書・本番の取得）は、1回やり直して通れば止まらない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-MAP-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-07）

- 0.: 「指示」欄の末尾の行は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致した
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行とも有る
- Chat-Ref の重複: `git log --all --grep=CHAT-1207-MAP-01`・`git log --all -E --grep 'CHAT-[0-9]{4}-MAP-'`・`docs/logs/CHAT-*-MAP-*.md` の追加の履歴、どれも0件
- 起動時の CLAUDE.md: `git log HEAD..origin/cloudflare -- CLAUDE.md` は0件（古くない）
- 作業ブランチ: `work/1207-map` はローカル・リモートとも無かったので `git checkout -b work/1207-map origin/cloudflare`（着手時の HEAD e613c4bb12）
- 指示文の issue の state: 着手・コメント・クローズの対象の issue は無い（#665 は参照だけ。open・「状況: 保留」）

### 手順1: 同じ論点の issue

検索（`gh api search/issues`、`repo:retroeater/mj is:issue <語> in:title,body,comments`、open とクローズ済み）: place_id 11件・goo.gl 1件・共有リンク 61件（ほとんどがページの共有ボタン）・Maps 7件・Places 12件・Resolution 0件・665 2件。
**同じ論点（Google マップの URL・店名から place_id を引く仕組み、Resolution API）の open issue は無い**。他セッションの着手中コメントも無い。関係するもの:

| issue | 題 | 状態 | 関係する決定・記述 |
|---|---|---|---|
| #639 | log/ を作る（「ログ」の作り直し） | closed | Places は Text Search の place_id だけ（`places.id`）。Nearby Search と「Places の店名」はやめた（2026-10-29） |
| #663 | log/ の末尾に Google マップの利用条件を載せる | closed | log/ の末尾に規約 3.2.2(a)(i) の2文とリンク（2026-11-04） |
| #664 | 店の表示を月次で見直す（判定は保存しない） | closed | 月1回 Place Details（`businessStatus` だけ）。GetPlace の1日の割り当て 3,000 に届いて止まった例（2026-11-04） |
| #665 | Claude でジャンルを付ける | open（状況: 保留） | Google のジャンル（primaryTypeDisplayName）は使わず Claude が固定の一覧で付ける（2026-10-29）。保留（2026-11-04）。案6 はこの代わりの候補 |
| #675 | 【3】の作り直しで個別に確かめる投稿 | closed | 旧「店URL」（共有リンク）で地図のリンクを出していた投稿で place_id の無いものを【3】の place_id で補った。椿屋珈琲の place_id を共有リンクの転送先の店名＋座標で Text Search（IDs Only）して確かめた |
| #678 | チェーン店で別の店舗が付いている見込みの投稿 | closed | 店名だけの Text Search ではチェーンの別の店舗が付くことがある（【3】で place_id を直した） |
| #679 | 毎日確かめる投稿（常設） | open | 毎朝の変換で空欄（「Google マップの URL」を含む）・写真・判定不明で載せなかった投稿の一覧。案3 の効果を測る対象 |
| #636 | 【2】の要確認の行を【3】で直す | open | 理由「店が見つからない」5行（2026-11-02）。同じ論点ではない |
| #601 | 認証情報の一覧を作り、棚卸しする | open | API キーの名前・制限・共有先は台帳に回す（docs/notes には書かない） |
| #378 | 「ログ」で位置情報から近い店を探せるようにする | closed | 現在地は店の駅の点で探す（案7 の前提） |

(a) 未マージのブランチ（`git branch -r --no-merged origin/cloudflare`、2026-12-07 の fetch の後）と cloudflare の差（三点）に、`scripts/convert_x_posts.py`・`scripts/generate_log_pages.py`・`scripts/lib/url.py`・log/ の3層のシートを書くワークフロー（`convert-x-posts.yml`・`fetch-x-posts.yml`・`run-daily.yml`・`run-monthly.yml`）・`docs/notes/log-page.md`・`docs/decisions/operations.md` があるか:

| ブランチ | 差にある該当のファイル | 中身 |
|---|---|---|
| work/1103-ryo5 | `.github/workflows/fetch-x-posts.yml` | 手動実行の入力 `mode=ryoei-survey`〈r/ の写真の調べ〉を足す。既定（logs）と run-daily からの呼び出しは変えない。place_id の取り方には触れない |
| work/1115-rsc-autowrite | `.github/workflows/run-daily.yml` | saikyo のジョブの `needs` に sokuho を足す。xconvert・logpage には触れない |
| work/1205-top | なし（log/ の生成物は全ページの再生成の commit に含まれるが、スクリプトは変えていない） | トップの作り直し |
| work/1130-prp-pre・work/1204-prp-nenpyo・work/1207-prp | なし | — |

(b) 呼び出し元（`git grep`、docs/logs・docs/decisions を除く）:

- `Places`（`convert_x_posts.py:393`）: `run_all` の中（698行）でだけ作り、`Places.find()` は `build_row()`（492行）だけが呼ぶ
- `places_call()`（327行）: `Places._call()` とテスト（`test_convert_x_posts.py:355`）
- `PLACE_FIELDS`（66行）・`PLACES_KEY_ENV`（63行、Secret `GOOGLE_PLACES_API_KEY`）: `convert_x_posts.py` の中だけ。Secret は `convert-x-posts.yml`（72・133行）・`run-daily.yml`（194行）・`run-monthly.yml`（88行）が渡す
- `blank_fields()`・`BLANK_FIELDS`（318・249行）: `build_row()`（509行）とテスト
- `lib/url.py` の `maps_url()`（19行）: `convert_x_posts.py:501`（`build_row()`）・`generate_log_pages.py:213`（`shop_link()`）。`MAPS_PLACE_ID_PREFIX`: `generate_log_pages.py:212`
- `shop_key()`（`generate_log_pages.py:307`）: 同じファイルの 265・294・314・315行、`convert_x_posts.py:949`、テスト。364行に同じ式の写し
- `fetch_x_posts.py` の `MAP_HOSTS`・`is_map()`（70・296行）: 【1】の集計（地図のリンクのある投稿の数）だけ

(c) log/ は凍結中でない: `regenerate.py` の `FROZEN_FROM_ALL = {"books_pages"}`（137行）。凍結は books/ だけ（docs/handover.md）。

直近3セッション（cloudflare に入った最新の Chat-Ref 3件）のページ・内容の変更（#492、docs/decisions/operations.md の CHAT-0914-HE-14 (a)）: **3件中0件**。

| Chat-Ref | 変えたもの | ページ・内容の変更 |
|---|---|---|
| CHAT-1207-AIC-86 | docs/notes（branch-operations・chat-routines・page-announcement）とログ | なし（運用の文書） |
| CHAT-1207-FLT-14 | `scripts/regenerate.py`・テスト | なし（再生成の仕組み） |
| CHAT-1207-FLT-13 | `scripts/regenerate.py`・`generate_pro_pages.py`（2行削除、`SHARED_GENERATORS` の元の付け替え）・static-generation.md・テスト | なし（再生成の仕組み。生成物の差は無し） |

### 手順2: 規約と費用（前提の突き合わせ）

公式の文書は 2026-12-07 に読んだ（WebFetch のサブエージェントと、`curl` で取った HTML を文字にしたもの。最終更新日はページ末尾の「Last updated」）。

| 読んだページ | 最終更新 |
|---|---|
| https://developers.google.com/maps/ai/maps-experience-agent-tools | 2026-11-24 UTC |
| https://developers.google.com/maps/ai/maps-experience-agent-tools/resolution-api | 2026-11-24 UTC |
| https://developers.google.com/maps/ai/maps-experience-agent-tools/reference/rest/v1/TopLevel/resolveMapsUrls ・ …/resolveNames | 読めず（サブエージェントの取得に日付が無い） |
| https://developers.google.com/maps/ai/usage-and-billing | 2026-11-11 UTC |
| https://developers.google.com/maps/documentation/places/web-service/place-id | 2026-11-19 UTC |
| https://developers.google.com/maps/documentation/places/web-service/policies | 2026-11-19 UTC |
| https://developers.google.com/maps/ai/agentic-data-visualization-token | 2026-12-01 UTC |
| https://developers.google.com/maps/billing-and-pricing/pricing | 2026-11-19 UTC |
| https://cloud.google.com/maps-platform/terms/maps-service-terms | Last modified November 24, 2026（WebFetch では本文が取れず、`curl` の HTML から読んだ） |
| https://docs.cloud.google.com/docs/authentication/api-keys（cloud.google.com から転送） | 2026-12-04 UTC |
| https://developers.google.com/maps/api-security-best-practices | 2026-11-30 UTC |

| 前提（チャット側） | 突き合わせ | 根拠（ページ・要点） |
|---|---|---|
| Resolution API の REST は `POST https://mapstools.googleapis.com/v1:resolveMapsUrls`・`v1:resolveNames`、MCP では `resolve_maps_urls`・`resolve_names`。LLM を通さずスクリプトから REST を直接呼ぶ | **合う** | resolution-api: 2つの endpoint をそのまま記載。maps-experience-agent-tools: 「Each tool … is also available as a REST method. Call the REST methods directly when you want to wire the tools into your own agent or application」。認証は API キー（`X-Goog-Api-Key` ヘッダか `?key=`）・OAuth（スコープ `https://www.googleapis.com/auth/maps-platform.mapstools`）。実験の段の `v1alpha` も動くが `v1` へ移せとある |
| 課金は Places API Text Search Essentials (IDs Only) の SKU で費用がかからない | **合う** | usage-and-billing・resolution-api: 「Requests to the Resolution API (… resolveNames and resolveMapsUrls in REST) are billed at no charge under the Places API Text Search Essentials (IDs Only) SKU」。料金表: その SKU の月の無料の枠は「Unlimited」、単価は全段「-」。料金表に Resolution・Maps Experience agent tools の行は無い（近いのは Maps Grounding Essentials・Pro の行で、これは search_places など） |
| 上限は1プロジェクト・1分あたりのクエリ数、1リクエストに複数の項目を入れても1クエリ、1リクエストの項目の上限 20（Place IDs のページ） | **合う**（値を補う） | resolution-api「Usage limits」: ResolveNames・ResolveMapsUrls とも **600 queries per minute for each project**、「Batch size: Up to 20 queries or URLs in each request」「Each request counts as one query, regardless of how many items it contains」。place-id のページ: 「resolve up to 20 place names, addresses, or Google Maps URLs to place IDs in each request」 |
| place_id はキャッシュの制限の対象外で、期限なく保存できる | **合う** | policies: 「The place ID … is exempt from the caching restrictions」「You can therefore store place ID values indefinitely」。place-id: 「exempt from the caching restrictions stated in Section 3.2.3(b) of the Google Maps Platform Terms of Service」、12か月を超えた place_id は取り直しを勧める（Place Details の IDs Only） |
| サービス別の規約の現行の節（Maps Experience Agent Tools）と Google ID Caching（A.3）の条文は読めていない | **読めた**（下の表） | 節の名前は B.10「Maps Experience Agent Tools」（旧 B.10「Maps Grounding Lite API」と同じ番号）、A.3「Google ID Caching」 |
| MCP 経由の条件（LLM がキャッシュ・保存・学習に使わない、出典の表示）は、REST を直接呼んで place_id だけを保存する使い方に当たらない | **合う**（条文の読みとして。Google が明示はしていない） | B.10 の条件は「Grounded Output」（Google Maps Content と LLM の出力を合わせたもの）にかかる。maps-experience-agent-tools の「Requirements for Compatible LLMs」も LLM と使うときの条件。REST を直接呼ぶときに LLM の条件がかかるかは文書に書かれていない。place_id は A.3 で保存してよい |
| API を使うには `mapstools.googleapis.com` を有効にし、API キーの制限にその API を足す。平野さんの手作業 | **合う** | maps-experience-agent-tools: 「You can use an existing API key … or create a new one. Either way, enable the Maps Experience agent tools API service on both the Google Cloud project and the key.」。今の鍵は Places API (New) だけに制限している（docs/decisions/operations.md 2026-10-17 CHAT-1017-MCK-15）ので、制限に足すか別の鍵が要る |
| 案5: agentic data visualization token は同じ人への、その応答の中でしか使えず、保存した place_id から出すカードには使えない。通常の Places UI Kit の SKU の課金 | **合う** | agentic-data-visualization-token: 「only to display supported Places UI Kit elements to the same end user and within the immediate agentic response that generated the token」、保存した一覧などでは使えない（「saved lists, bookmarks, or cached directories」）。トークンは search_places・search_along_route の応答にだけ付き、発行から10分で切れる。通らなければ「Places UI Kit Query」「Places UI Kit Pro」の通常の単価。料金表（0〜100,000 の段）: Places UI Kit Query 無料 10,000回・$1.00/1,000、Places UI Kit Pro 無料 5,000回・$5.00/1,000 |
| 今の log/ の作り（log-page.md の行番号: 店の鍵 103・共有リンク 101・104・16進の手順 105・毎朝の空欄 73・74） | **合う** | 実物（cloudflare e613c4bb12）: 店の鍵 103行、共有リンク 101・104行、16進の手順 105行、空欄の理由 73行・その知らせ（常設 issue）74行 |

サービス別の規約（Last modified November 24, 2026。非 EEA の請求先に適用）の該当の節:

| 条 | 要点 |
|---|---|
| A.3 Google ID Caching | Google ID の値を、その文書に従って返し・キャッシュを許すサービスからキャッシュしてよい。例に「place_id from Places API, Directions API, Geolocation API and Routes API」。Resolution API の名は無いが、place-id・policies の文書が place_id を制限の対象外とする |
| B.10.1 Definitions | Grounded Output＝Google Maps Content と LLM の出力を合わせた出力。Google Maps Content＝Grounded Output の中の Google マップ由来の内容（出典のリンク先を含む） |
| B.10.2 Permitted Use | Grounded Output の中の Google Maps Content にも本契約の制限（学習の禁止を含む）がかかる。例外として、生成 AI の禁止用途のポリシーに従い、Google マップの出典のリンクを付ければ LLM の根拠付けに使って表示してよい（10.2.1）。Grounded Output は評価のため30日まで、利用者のチャットの履歴に2年までキャッシュしてよい（10.2.2） |
| B.10.3 Additional Restrictions | Grounded Output から Google Maps Content を抜き出さない、学習に使わない、手を加えたり挟み込んだりしない |
| B.10.4 | LLM の誤り・自動の呼び出しによる過大な請求に Google は責任を持たない |

- 出典の表示: maps-experience-agent-tools の出典の規則は search_places・search_along_route の結果について書かれていて、Resolution の結果は出典の対象に挙がっていない。log/ は今までどおり末尾の利用条件（#663）で足りると読む（place_id と Google マップへのリンクだけを出す）
- resolveMapsUrls が受ける URL: `https://www.google.com/maps/place/...`・`https://maps.app.goo.gl/...`（参照のページには `https://maps.google.com/...` の例もある）。`https://maps.google.com/?q=restaurant` のような検索の URL と、1つの店を指さない URL は受けない。**`goo.gl/maps/...` の形は文書に無い**（実装の確かめで1件当てる）
- resolveNames が受ける名前: 「a specific place name or address」。店の種類だけ・場所の無いチェーン名は解決しないことがある（#678 のチェーンの問題は残る。名前に駅を足して投げる）。応答は `results[].entity.place`（`places/<place_id>`）と `confidence`（例 HIGH）、`failedRequests`
- 一般提供の日（2026-12-03）は、読んだページに書かれていない（最終更新は 2026-11-24 まで）。前提に影響しないので止めない

止まる条件の判定: place_id を保存してよい（A.3・policies・place-id）、REST で直接呼んでよい（maps-experience-agent-tools）、費用がかからない（usage-and-billing・料金表）の3つとも合うので、起票に進む。

### 手順2: 平野さんの手作業（公式の文書で確かめた画面の名前）

1. API を有効にする: maps-experience-agent-tools の「Enable Maps Experience agent tools on your Google Cloud project」の手順は (1) Google Cloud Console で使うプロジェクトを選ぶ、(2) 請求を有効にする（済み）、(3) 「Google Cloud Console API Library」で Maps Experience agent tools を有効にする（リンク https://console.developers.google.com/apis/library/mapstools.googleapis.com ）。ボタンの名前はこのページに無い。Get Started のページ（https://developers.google.com/maps/get-started 「Step 2: Enable APIs or SDKs」）は、Maps の API の一覧で「ボタンが **ENABLE** なら押す。**MANAGE** なら有効になっている」と書く
2. API キーの制限に足す（今の鍵を使い回す場合）: Cloud の文書（api-keys「Add API restrictions」）は「**Credentials** ページを開く → 鍵の名前を押す → **API restrictions** の欄で **Restrict key** → 使う API をすべて選ぶ → **Save**」。Maps の文書（api-security-best-practices「Set API restrictions for an API key」）は「Google Maps Platform Credentials ページ → 鍵を選ぶ → **Edit API key** の画面の **API restrictions** で **Restrict key** → **Select APIs** を開いて選ぶ → **Save**」。どちらも、制限に選ぶには先に API をプロジェクトで有効にしておく必要がある（「the API must be enabled for your project」）。一覧に出る API の表示名（「Maps Experience agent tools API」か）は**未確認**
3. 反映までの時間: 制限の変更の反映の時間は文書に無い（**未確認**。鍵の削除・復元は「a few minutes」）
4. 権限: 鍵を管理するには API Keys Admin（`roles/serviceusage.apiKeysAdmin`）と Service Usage Viewer（api-keys の「Required roles」）。API を有効にする権限は読んだページに無い（**未確認**。平野さんはプロジェクトの持ち主として今まで有効化・鍵の制限をしてきた〈2026-10-17〉ので、同じ権限で足りる見込み）。組織ポリシーの制約は文書に無い（**未確認**）
5. アプリの制限: サーバーから呼ぶ鍵は IP アドレスの制限を勧める（api-security-best-practices）。GitHub Actions のランナーは IP が決まらないので、今の鍵と同じく API の制限だけになる見込み（今の鍵のアプリの制限の有無はセッションから見えない。**未確認**）
6. Secret: 今の Places の呼び出しは GitHub の Secret `GOOGLE_PLACES_API_KEY`（`convert-x-posts.yml`・`run-daily.yml`・`run-monthly.yml` が渡す）。文書は「既存の鍵を使ってよい。プロジェクトと鍵の両方で Maps Experience agent tools API を有効に」とするので、**同じ鍵の API の制限に足せば使い回せる**（Secret を増やさない）。別の鍵にするなら Secret を1つ足し、#601 の台帳に載せる。どちらにするかは平野さんの判断（鍵の名前・プロジェクトの ID は書かない）
7. 割り当て: Resolution の 600回/分（プロジェクトごと）が、今 1日 1,000 に下げている Places の SearchTextRequest の割り当てに数えられるかは文書に無い（**未確認**。同じ SKU で課金されるが、割り当ては「each tool」と別に書かれている）。実装の最初の確かめで、1件呼んだ後に Google Cloud の割り当ての画面のどの行が増えたかを見る

### 手順2: 今のコード（cloudflare e613c4bb12）

- place_id を取る所: `scripts/convert_x_posts.py` の `Places.find()`（420〜427行。`searchText` に `textQuery`＝店名＋Claude が本文から読んだ地名〈`area`〉、`languageCode` ja・`regionCode` JP・`pageSize` 1、`X-Goog-FieldMask: places.id`）を `build_row()`（473行〜、呼ぶのは 492行）が判定「飲食店」で店名のある行にだけ呼ぶ。HTTP は `places_call()`（327行）、上限は `PLACES_MAX_CALLS = 2000`（65行）、鍵が無ければ「Places 未実行」。Places API の host は `PLACES_API`（64行）
- 旧共有リンクを扱う所: 【1】の取り込みの `fetch_x_posts.py` の `MAP_HOSTS`・`is_map()`（70・296行、投稿に付いた地図のリンクの集計だけ）。生成の `generate_log_pages.py` の `shop_link()`（207行）は、place_id があり「店URL」が空か前の形（`place/?q=place_id:`）なら `maps_url()` で組み立て直し、**`maps.app.goo.gl`・`goo.gl` の共有リンク・【3】の手書きの URL・place_id の無い行はそのまま出す**（テスト `test_log_pages.py:476・477`）。共有リンクから place_id を引くコードは無い
- 毎朝の確かめでの place_id の空欄: `build_row()` は place_id が取れたときだけ「店URL」を `maps_url()` で作るので、place_id が空だと `blank_fields()`（318行）の「Google マップの URL」が空になり、要確認の理由に「空欄: …、Google マップの URL」が付き「表示」N（#679 の 2125029253729390699・2128348633271849305 がこの形）。店名はあるが Text Search が0件なら理由「店が見つからない」も付く（496行）。店名が無ければ Places を呼ばず「店名が本文に無い」
- 案2 の手作業: 地図の URL の `!1s0x<16進A>:0x<16進B>` からの組み立ては docs/notes/log-page.md 105行（コードは持たない、2026-11-13 の決定）

### 手順2: 件数

本番の `https://ryoei.pro/log/search.json`（UA `mj-internal (CHAT-1207-MAP-01)`、2026-12-07 取得、HTTP 200・893,562 バイト）: 店 1,592・投稿 2,294。

- 店の URL が旧共有リンク（`maps.app.goo.gl`・`goo.gl`）の店: **0店**（1,592店すべて `www.google.com` の URL。ファイル全体にも `goo.gl` の文字は無い）
- 店の鍵が「p<投稿ID>」（place_id なし）の店: **0店**（1,592店すべて鍵が place_id）
- 読み: 載っている店はすべて place_id を持つ。店の URL は「その値を持つ最も新しい投稿のもの」なので、place_id のある店の古い投稿に共有リンクが残っていても表には出ない。案1 の対象は、【2】【3】の載っていない行（place_id が空で「表示」N・要確認の行など）と、place_id のある行の「店URL」に残る共有リンク
- 【2】【3】の全行の同じ数: **未確認（実装の指示で数える）**。シートを読む既存の手段（`convert-x-posts.yml` の all・stations・closed の dry-run）は、どれも旧共有リンクや place_id の空の行を数えて出さない（all は【2】に無い投稿だけを変換し、closed は place_id のある店だけを対象にする）。このセッションにはシートを読む鍵も無い

### 手順3

- 起票: #723「log/: Google マップの URL・店名から place_id を引く（Maps Experience agent tools の Resolution API）」。本文は目的（直近3セッションの数を含む）・範囲（案1・案2 を実装、案3 は効果を測るだけ）・8件の採否の表・調べの要約（このログの節を指す）・平野さんの手作業（画面への直接のリンク付き）・実装の最初の確かめ
- ラベル: log/ の既存の issue（#665・#679・#636・#664）と同じ「対象: resource_logs」と、#665 と同じ「分野: データ」を付けた。状況のラベルは付けていない（着手前）
- 割り当ての画面の URL（`apis/api/mapstools.googleapis.com/quotas`）は文書に無く、Places の割り当ての画面と同じ形で組み立てた（issue にその旨を書いた）
- 決定の記録: log/ の決定は docs/decisions/operations.md にある（docs/notes/log-page.md の冒頭のとおり。2026-10-28〜11-13 の LGN・LGV の節）ので、その末尾に `## 2026-12-07（CHAT-1207-MAP-01）` を足した
  - 矛盾の確かめ: 2026-10-29 の「Places から保存するのは place_id だけ」とは合う（案1〜3 は place_id だけを保存）。2026-11-13（CHAT-1113-LGV-36）の16進から place_id を組み立てる決定は、案2 が置き換えるので、その行末に「→ 置き換え: 2026-12-07（CHAT-1207-MAP-01。実装は #723、未）」を付けた（README の書き方）。2026-10-29 の「ジャンルは Google のものを使わず Claude が付ける」（#665）は、案6 が採否を後で判断する候補なので、今は置き換えず印も付けていない
- 差分は docs/logs/ と docs/decisions/ だけ。コード・ワークフロー・ほかの docs は変えていない
- コード・生成物を変えていないので、サブエージェントのレビューは行っていない（CLAUDE.md「判断・作業の原則」の対象外）
- テスト: 差が docs/logs・docs/decisions だけで check-assets が走らないため、`python3 -m unittest discover -s scripts/tests` を手元で流した（2,743件 OK）
- マージ: `git push origin work/1207-map:cloudflare`（push 直前に再 fetch し、`merge-base --is-ancestor origin/cloudflare HEAD` が真、差は docs/decisions/operations.md と docs/logs/CHAT-1207-MAP-01.md だけ）。範囲 `e613c4bb12..fee0400d21`

## 報告

- 状態: 完了
- ブランチ: work/1207-map
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1207-MAP-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1207-map
- 確認用URL: なし
- マージ: 済（fee0400d21。docs/logs と docs/decisions のみ）
- issue: #723（起票）
- 判断が必要なこと: なし（#723 に移した）
- 未確認の項目: 【2】【3】の全行で「店URL」が旧共有リンクの行・place_id が空の行の数（シートを読む既存の手段が数を出さない。#723 の実装の指示で数える）／`goo.gl/maps/...` の形を resolveMapsUrls が解決するか、Resolution の呼び出しが Places の SearchTextRequest の割り当てに数えられるか、API の制限の一覧での表示名と反映までの時間、API の有効化に要る権限・組織ポリシー（どれも公式の文書に無い。#723 の実装の最初の確かめで、平野さんの手作業の後に1件呼んで見る）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 00e55663）: https://github.com/retroeater/mj-logs/tree/main/guide/00e55663

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e613c4bb.md
