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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e613c4bb）: https://github.com/retroeater/mj-logs/tree/main/guide/e613c4bb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e613c4bb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e613c4bb.md
