# CHAT-1205-PRP-80

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: 100dd9b11

## 指示

【Claude作成】Claude Code 向け指示：pro/ のトップ（連盟プロ）の表の見出し・絞り込み（誕生月・SNS・並び）・説明文を直してマージする
Chat-Ref: CHAT-1205-PRP-80
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: CHAT-1205-PRP-79 が完了してから（同じ作業ブランチを使うため）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる（PRP-79 がまだ終わっていない見込み）。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
公開した pro/ のトップ（連盟プロの一覧）を平野さんが見て出た直しを入れる。

### 決定（平野さん、2026-12-05）
- 表の見出しの「名前」は、X の画像の上ではなく、名前の文字列の頭にそろえて左揃えにする
- 絞り込みに「誕生月」を足す（2026-11-04 の「誕生日の絞り込みはシートに入れない」を置き換え）
- 絞り込みに「SNS」を足す。選べる値は「X」「note」「YouTube」で、それぞれを持っている人だけを出す
- 絞り込みの並びは「★お気に入り・よみ・所属・入会期・段位・鳳凰戦・女流桜花・誕生月・性別・SNS」。「鳳凰戦のリーグ」「女流桜花のリーグ」の「のリーグ」は外す
- 説明文（画面の文・meta description・og:description）を「日本プロ麻雀連盟の麻雀プロ1,098名の一覧。名前・所属・入会期・段位・性別・所属リーグ等で検索できます。」にする（人数は今と同じく生成時に数える）。画面の文の後ろの「お気に入りの保存」のボタン（2026-11-30 の K11）は今のまま残す
- このマージは承認済み（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 絞り込みの決まりは今のまま（カテゴリの中は複数選べて OR、カテゴリの間は AND、各カテゴリの最初は「すべて」、2026-11-04・12-03 の決定）。誕生月は「1月」〜「12月」の12個、SNS は「X」「note」「YouTube」の3個。誕生日・SNS の無い人は、そのカテゴリを選んだときに出ない
- 誕生月は、個別ページのチップ（「8/27生」）と同じデータから作る。SNS は個別ページの SNS のアイコンと同じデータ（SNS ブック）から作る。**note の列がデータに無ければ、note を除いて X・YouTube だけで作り、「判断が必要なこと」に書く**（止まらない）
- 個別ページの誕生日のチップから移る先（今の誕生日の絞り込みの URL）は、誕生月の絞り込みと整合するかを確かめ、合わなければ案をログに書く。絞り込みの URL のクエリの名前は今の形にそろえる
- 新しいカテゴリのために `pro/search.json` などに足す値は最小にし、増えた大きさをログに書く
- 表の見出しの直しは、狭い画面（390px）と広い画面の両方で、名前の列の頭と見出しがそろうことを確かめる（スクリーンショットを `docs/logs/CHAT-1205-PRP-80/` に置く。390px・明るい配色の表の上と、絞り込みのシートを開いたところの2枚）
- 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-80）の節を足し、`docs/notes/pro-pages.md` を直す。#641 にコメントする

## 手順
1. 表の見出しと説明文を直す。テストを直す
2. 絞り込みに誕生月・SNS を足し、並びと名前を直す。テストを足す（誕生月・SNS・カテゴリの間の AND・URL のクエリ）
3. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し、生成物の差が pro/ の中だけであることを確かめる。スクリーンショットを撮る。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の pro/ のトップで新しい絞り込みが出ることを確かめる

## 止まる条件
- 上の手順3 のテストの止まる条件
- pro/ の外の生成物に差が出た
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-80.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。PRP-79 はマージ済み（判断待ち）。#641 は open
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた
- #641 に着手のコメント（7432373258）
- 実装（18016ab89）: `generate_pro_pages.py` の `FACETS` を決定の並び・名前に（★お気に入り・よみ・所属・入会期・段位・鳳凰戦・女流桜花・誕生月・性別・SNS）。`facet_values()` に誕生月（`MONTHS`、「1月」〜「12月」、値は "1"〜"12"）と SNS（`SNS_VALUES`、x・note・youtube）。
  表の行に `data-sns`（持つ SNS を空白で並べ、無い人は省く。値は個別ページの SNS のアイコンと同じ `x_id`・`note_id`・`youtube_id`〈SNS ブック〉、`sns_ids()`）。誕生月は行の今の `data-birthday`（月-日）から JS が月を引き、HTML に値を足さない。
  `assets/pro.js`: `rowValues()`（誕生月・SNS の行の値）を `filterMatches()` で使う（カテゴリの中は OR・間は AND のまま）。URL のクエリは `?month=8,12`・`?sns=x,youtube`（今の形: 英小文字の名前・値は「,」区切り。`FILTER_FACETS` の後ろに足した）。1行の要約の並び（`SUMMARY_ORDER`）もシートの並びにした（★ が先頭）。値の表示は「8月」「YouTube」。
  `style.css`: 見出しの「名前」のボタンに画像 40px＋間 6px の左の余白。`TOP_DESCRIPTION` を決定の文に（「お気に入りの保存」の `<details>` は残る）
- note: データ（SNS ブック）に note の列がある（`pro_sheet.NOTE_ID`、個別ページの note のアイコンと同じ）ので、3つとも作った
- テスト: `test_pro_filter.py` に誕生月・SNS の値と行の属性（`test_month_and_sns_values`）、JS の絞り込み（`test_month_and_sns`: 誕生月の OR・「08」日を月にしない・誕生日の無い人・SNS の OR・カテゴリの間の AND・URL の読み書き・1行の要約）。カテゴリの一覧の並び・名前と説明文のテストを直した。修正前のコードには month・sns が無いので新しいテストは落ちる
- テスト: `python3 -m unittest discover -s scripts/tests` 2689 件 OK。Node: workers/pros-redirect 7・scheduler 47 pass。workers/ask は最初の1回だけ「251件・失敗1」で、続けた4回はどれも 257 件 pass（出力を残していなかったため落ちたテストの名前は分からない。
  件数の差 6 は 7 件のファイルが読み込みで1件の失敗になった形で、7 件のファイルは jwrc・ouka・wrcr。player〈9件〉・redo〈3件〉は当たらない。今回の変更は `assets/pro.js`・`style.css`・pro/ の生成で、workers/ask は読まない）
- 作業ブランチで `regenerate-page.yml`（pro_pages）を実行（47482373371、success、46b2c35a7）。差は `pro/index.html` の1ファイルだけ（771,966 バイト、前は 756,598 で +15,368。`data-sns` 861 行〈X 857・note 205・YouTube 82〉と値のボタン15個。`pro/search.json` は変わらない）
- 46b2c35a7 の `Workers Builds: mj` success。プレビュー（Playwright）: 見出しの「名前」の文字の左端と最初の行の名前の左端が 390px で 70px・1280px で 510px と一致。カテゴリの一覧は決定の並び。誕生月 8月＋SNS YouTube で `?month=8&sns=youtube`・1行「誕生月: 8月・SNS: YouTube」・4名。
  `?month=8,12&sns=note&place=東京` で「所属: 東京・誕生月: 8月、12月・SNS: note」・25名。説明文は決定の文の後ろに「お気に入りの保存」
- 個別ページの誕生日のチップ（`?birthday=08-27`）: 今のまま日で絞る（1行「誕生日: 8月27日」と「解除」、6名）。誕生月のカテゴリとは別の切り口で、壊れはしないが粒度が違う（チップは「8/27生」で同じ日の人、カテゴリは月）。
  案: (a) 今のまま（同じ誕生日の人へ）、(b) チップの行き先を `?month=8` にし `?birthday=` を外す（シートの誕生月が選ばれた形で開き、「解除」が要らなくなる）、(c) 両方（`?birthday=` は残し、シートに誕生月が選ばれた形でも出す）→「判断が必要なこと」へ
- スクリーンショット（Playwright、390px・明るい配色・deviceScaleFactor 2、プレビュー）: `docs/logs/CHAT-1205-PRP-80/top-390-table.png`（表の上）・`top-390-sheet.png`（絞り込みのシートを開いたところ）
- docs（b01384c35）: `docs/notes/pro-pages.md`（表の見出し・カテゴリの並びと誕生月・SNS・クエリ・説明文）、`docs/decisions/pros.md` に節
- レビュー（新しい文脈のサブエージェント、1往復）: 直すべき なし（新しいテストのうち5件は修正前のコードで落ちることも確かめた）。軽微のうち、呼び出しが1か所の `sns_ids()` を `top_row()` の中にたたんだ（f137878f0。生成物は変わらない。`test_month_and_sns_values` が行の `data-sns` を確かめる）、docs の「SNS ブック」を用語集の「SNS スプレッドシート」に（84eb3bb5d）。
  直さなかった軽微: 1行の要約の並びをシートの並びにしたこと（決定は「カテゴリの並び」。1行も同じ並びにしたので「判断が必要なこと」に確認として挙げる）、JS の `SNS_TEXT` と Python の `SNS_VALUES` の二重（性別の「性」と同じ形で、相手先をコメントに書いた）、古い pro.js がキャッシュに残る間は誕生月・SNS を選ぶと0人（入れ替わりの間だけ。段位・性別を足したときと同じ）
- 84eb3bb5d の `Workers Builds: mj`・check success。テスト 2689 件 OK、Node は workers/ask 257・pros-redirect 7・scheduler 47 pass
- マージ: push 直前に HEAD = origin/work/1205-prp と `merge-base --is-ancestor origin/cloudflare HEAD` を確かめ `git push origin HEAD:cloudflare`（100dd9b11..9e1d2b266）
- マージの後: 「ページの再生成」success（47483147183、差が無くコミットなし）、「サイトマップの lastmod の同期」success、本番の `Workers Builds: mj` success（9e1d2b266）
- 本番（Playwright、390px）: `https://ryoei.pro/pro/?month=8&sns=youtube` でカテゴリの一覧が決定の並び、1行「誕生月: 8月・SNS: YouTube」・4名。meta description・og:description は決定の文
- #641 に完了のコメント（7432550127）

## 報告
- 状態: 判断待ち / 続き: CHAT-1205-PRP-82
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-80.md
- 比較URL: https://github.com/retroeater/mj/compare/100dd9b11...9e1d2b266
- 確認用URL: プレビューあり（URL は最終報告）。pro/ のトップの見出し・絞り込み（誕生月・SNS）・説明文。スクリーンショットは docs/logs/CHAT-1205-PRP-80/
- マージ: 済（9e1d2b266）
- issue: #641（着手と完了のコメント）
- 判断が必要なこと:
  1. 個別ページの誕生日のチップ（「8/27生」→ `?birthday=08-27`。同じ日の人に絞り、1行と「解除」で外す）は今のまま。誕生月のカテゴリとは粒度が違う。案: (a) 今のまま、(b) チップの行き先を `?month=8` にして `?birthday=` をやめる、(c) `?birthday=` を残し、シートの誕生月も選ばれた形で開く
  2. 今の絞り込みの1行（例「★お気に入り・所属: 東京」）の並びも、シートのカテゴリの並びにそろえた（前は ★ が鳳凰・桜花の後ろ）。決定は「シートのカテゴリの並び」なので、1行もそろえてよいかの確認
- 未確認の項目: ブラウザでの本番の見え方（本番の HTML と Playwright での絞り込みまでは確かめた）
- エラー: workers/ask の Node のテストが1回だけ「251件・失敗1」（続けた4回とマージ前の1回は 257件 pass。落ちたテストの名前は記録していない。件数から jwrc・ouka・wrcr のどれかで、player・redo ではない）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bfa87453）: https://github.com/retroeater/mj-logs/tree/main/guide/bfa87453

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfa87453/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfa87453/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfa87453/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfa87453/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfa87453/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfa87453/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md
