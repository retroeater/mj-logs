# CHAT-1215-TOP-96

- 着手日時: 2026-12-15
- 対象issue: #275（#748 の続き）
- ブランチ: work/1215-top
- 着手時HEAD: 0dc2026c8f

## 指示

【Claude作成】Claude Code 向け指示：#275 RSS（Atom）を「R_更新情報」の表示 Y の行から /feed.xml に出す
Chat-Ref: CHAT-1215-TOP-96
マージ: 判断待ちで止まる
貼る時機: CHAT-1215-TOP-95 のマージの後（TOP-95 の成果物〈Y に替えた自動の行の日時の書き直し・種類の検査〉が cloudflare に入っていること。入っていなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#748 の続きとして、「R_更新情報」で平野さんが表示を Y にした行だけを流す RSS（Atom）を作る。自動で足した N の行は流さず、「届くものは必ず読む価値がある」状態を保つ。

### 決定（2026-12-15、平野さん）
- #275 の RSS を採用する（「Duolingo の知見からの改善案」のチャットの案11）。元データは「R_更新情報」の「表示」が Y の行だけ。項目を見分ける値は ID の列（docs/notes/updates-feed.md）
- 置き場所は `/feed.xml`（サイトの直下）
- `<link rel="alternate" type="application/atom+xml">` はトップ（`/`）にだけ入れる
- 載せるのは新しい順に20件
- この指示のマージは判断待ちで止まる（プレビューで中身を見てから決める）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 形式は Atom（#275 の本文どおり）。項目の日時は「日時」の列（TOP-95 の後は、自動の行では Y にした朝の時刻）。項目の題は「題」、リンクは「URL」。URL の無い行の扱い（トップの URL にする・載せない）は実物に合わせて決め、報告に書く
- チャット側の判断: 生成は top/updates.json と同じ朝の運行（update-sns-book.yml の updates のジョブ、scripts/feed_updates.py）で、同じ読み取りの結果から作る（シートを二度読まない）。新しいワークフロー・新しい依存は足さない
- `_headers` に `/feed.xml` の `Content-Type: application/atom+xml; charset=utf-8` を足す（`/llms.txt`・`/robots.txt` と同じ理由、#161・#175）（要確認）
- #275 の本文は 2026-09-13 の前提（帰り道・放送対局・#224 の changes.json を対象に各 generate スクリプトで作る・全ページに link rel）のままで、今日の決定と食い違う。英語の RSS（#226）・UTM（#282）の関連の行は残す
- #239（最終更新日）は別の主題なので、この指示では触らない
- 2026-12-15 午後の時点で、REST で未マージの work/ ブランチと _headers・_redirects・robots.txt・llms.txt・index.html・scripts/generate_top_page.py・scripts/feed_updates.py・update-sns-book.yml の重なりを見た。重なりは無かった
- `/feed.xml` は公開のファイル。中身は Y の行（公開しているページ・記事・本の題と URL、手で書いた知らせ）だけ

## 手順
1. #275 に着手中のコメントを書く。docs/notes/updates-feed.md・docs/decisions/top.md の #748 の節を読み、上の決定と食い違えば止まる。#275 の本文を今の決定（元データ・置き場・link rel・件数・形式）に書き直す（関連の #226・#282 の行は残す）
2. scripts/feed_updates.py で `/feed.xml` を書く（JSON と同じ Y の行・種類の検査を通った行から、新しい順に20件）。feed の id は項目ごとに ID から作り、行の題や URL が変わっても同じ項目と見られるようにする。トップの `<head>` に link rel を足し、`_headers` に Content-Type を足す。docs/notes/static-generation.md「ページの一覧」・llms.txt・サイトマップに載せるかは、docs/new-page-checklist.md と各文書の決まりに合わせ、載せないなら理由を報告に書く。検査を足し（20件で切る・N の行を出さない・ID から id を作る・XML の特殊文字のエスケープ）、確かめる対象を外すと落ちることを確かめる
3. 作業ブランチで本物のシートに書かない形（dry run）で updates のジョブを動かし（`.claude/rules/workflows.md` と docs/notes/github-actions.md「ワークフローを手動実行するとき」のとおり）、出た `/feed.xml` の項目を表（ID・日時・種類・題）で全件ログに書く。プレビューで `/feed.xml` の Content-Type とトップの link rel を確かめる。docs/notes/updates-feed.md を直す。差分のレビューは CLAUDE.md「判断・作業の原則」のとおり

## 止まる条件
- CHAT-1215-TOP-95 の成果物が cloudflare に無い
- 決定と docs/decisions・docs/notes の記述が食い違い、どちらが正か判断が要る
- #275 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所なら止まらずログに書く）
- フィードの生成に新しい依存・新しいワークフロー・シートの二度目の読み取りが要る
- dry run の `/feed.xml` に、表示が Y でない行が1件でも出る
- 本物のシートに書く操作が要る（この指示では書かない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-96.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: 0件。CHAT-1215-TOP-95 の成果物は cloudflare にある（CHAT-1215-TOP-97 でマージ済み。dfb86b8500 は origin/cloudflare の祖先）
- work/1215-top はマージ済みで、手元は origin/cloudflare と同じ 0dc2026c8f → そのまま続けて使った
- #275 は open、コメント0件（他セッションの着手中なし）。同じ目的の未マージの work/ ブランチは無い（コミットの件名に RSS・Atom・feed.xml を含むもの無し）。RSS の issue の検索（REST の search/issues）は `is:issue` を付けずに呼んで 422 になり、やり直していない（#275 は指示文が名指しした既存の issue で、新しく起票していないため）
- 指示欄の末尾は指示文の末尾と一致。雛形の行の欠けなし
- 決定と docs の食い違い: なし（docs/notes/updates-feed.md は「RSS（#275）は、まだ作っていない」「RSS の項目を見分ける値に使うなら ID を書く」で、今日の決定と合う）
- 未マージの work/ との重なり: origin/work/1103-ryo5 が docs/notes/github-actions.md の `fetch-x-posts.yml` の行を変えている（こちらは `update-sns-book.yml` の行。別の行）。ほかは無し

### 手順1

- #275 に着手中のコメント。本文を今日の決定（元データ・置き場・link rel・件数・形式・生成の場所）に書き直した（関連の #226・#282 の行は残した。前の本文を置き換えた旨を末尾に書いた）

### 手順2（作ったもの）

| 項目 | 中身 |
| --- | --- |
| フィード | `scripts/feed_updates.py` の `feed_rows()`・`feed_xml()`。JSON と同じ読み取りの結果（`visible_rows()` に分けた。JSON の中身は前と同じ）から、ID のある行を新しい順に20件（`FEED_MAX`）。シートを二度読まない。新しい依存・新しいワークフローなし（XML は標準ライブラリの `xml.sax.saxutils`） |
| 項目 | `title`=題、`id`=`tag:ryoei.pro,2026:updates/<ID>`、`updated`=日時、`category`=種類、`link`=URL。本文は持たない |
| push | `update-sns-book.yml` の job `updates` の出力 `feed` → job `updates_json` が `top/updates.json` と一緒に `feed.xml` を push（どのブランチの書く実行でも） |
| トップ | `scripts/generate_top_page.py` が `<head>` に `<link rel="alternate" type="application/atom+xml" title="ryoei.pro の更新情報" href="/feed.xml">`。index.html は作業ブランチの regenerate-page.yml（top_page、run 49550322322）で再生成（差分はこの1行だけ。b9defcc6be） |
| 配信 | `_headers` に `/feed.xml` の `Content-Type: application/atom+xml; charset=utf-8`。`check-assets.yml` の最上位の許可リストに `feed.xml` |
| 最初の feed.xml | 今の top/updates.json から手元で作ってコミットした（マージから最初の朝の運行までの間に link rel の先が 404 にならないように）。dry run の出力と sha256 が一致（6154ddf2…） |

選んだこと（理由）:

- **URL の無い行**: 載せる。行き先はトップ（`https://ryoei.pro/`）にした（Atom は本文の無い項目に link を求める。楽天の商品ページの無い本も知らせとして届く）。ルート相対の URL はサイトの絶対 URL に、https でない・`//` で始まる値はトップにする
- **ID の無い手書きの行**: 載せない。JSON では ID を行番号から作っているが、上に行が足されるたびに変わり、フィードでは別の項目に見える（指示の「題や URL が変わっても同じ項目」に合わない）。実行のログに行番号を出す（警告にはしない。ID は空でよい決まりなので毎朝の警告にしない）
- フィードの `updated` は一番新しい項目の日時（運行の時刻にすると毎朝コミットと本番反映が走る）。項目が0件のときは決まった日時
- 標準出力には項目の ID・日時・種類だけ（題・URL は出さない。前からの決まり）
- **サイトマップ・llms.txt・navbar・static-generation.md「ページの一覧」には載せていない**: ページ（HTML）ではなく、サイトマップは HTML のページの一覧、llms.txt は手書きのページ索引で、載せる決定が無い。入口はトップの link rel だけ（決定のとおり）。new-page-checklist.md の段1（noindex で未公開）は HTML のページの手順で、フィードには当てていない（link rel をトップに置く決定＝公開）

### 確かめたこと

- `python3 -m unittest discover -s scripts/tests`: Ran 3358 OK（skipped=1）。JS は変えていない
- 対象を外すと検査が落ちるか（一時的に書き換えて都度戻した）: 20件で切らない・ID の無い行も載せる・N の行も出す・id を題から作る・要素をエスケープしない・制御文字を落とさない・行き先をそのまま・属性をエスケープしない・題を標準出力に出す・トップの link rel なし・XML に書けない文字の範囲を戻す・ID を符号化しない、の12通りすべてで落ちた
- check-assets.yml（作業ブランチ、df6d4556a4）: run 49550643576 success（許可リストの変更を含む）

### dry run（update-sns-book.yml、mode: updates・dry_run: true、作業ブランチ 414f978675。本物のシートには書いていない）

run 49550318051 success。シート 333行（自動 333）・足す行 0件・書き直す行 0件・JSON 7件・フィード 7件・種類の警告なし・ID が無くて載せない行なし。

`/feed.xml` の項目（全7件。ID・日時・種類は run のログ、題は同じ ID の top/updates.json〈公開〉から。どれも「表示」が Y の行で、Y でない行は0件）:

| ID | 日時 | 種類 | 題 |
| --- | --- | --- | --- |
| b-9784847087141 | 2026-12-13 22:59:56 | 書籍 | 東城りお 1st写真集 『 Ｒｅ：ａｌｌ 』 |
| b-9784801995758 | 2026-12-04 00:00:00 | 書籍 | 森羅万象 高宮まり1stフォトエッセイ |
| a-fea287cfac57 | 2026-12-04 00:00:00 | 記事 | 【新刊紹介】森羅万象 高宮まり1stフォトエッセイ |
| e-bHrWitW4nCo | 2026-12-03 15:51:10 | 番組 | 【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！ |
| a-6d621f1a3975 | 2026-12-01 00:00:00 | 記事 | 【関東地区】2027年度（第43期後期）プロテスト受験生募集要項 |
| e-bD_I1lc9uZE | 2026-11-22 21:32:38 | 番組 | 第7期WRC-Rリーグ 小川尚哉 |
| a-83ef336d110c | 2026-11-20 00:00:00 | 記事 | 【プロの所作】第1回：迷ったら、ちょうど払う |

- 20件に満たないのは、今 Y の行が7件だけのため
- job `updates_json`（feed.xml の push）は dry run では動かない（未確認の項目）

### プレビュー（Workers Builds、df6d4556a4 の版。UA に mj-internal）

- `/feed.xml`: 200、`content-type: application/atom+xml; charset=utf-8`、中身は dry run の出力と同じ（sha256 一致）、XML として読めて項目7件。ブラウザ（Playwright）で開いても同じ型
- トップ `/`: `<head>` に link rel が1つ。`/pro/`・`/live/`・`/saikyo/` には無い
- プレビュー（workers.dev）では `x-robots-tag: noindex` が付く（前からあるホスト指定の規則。本番には付かない）
- 本番の `/feed.xml` はまだ無い（マージしていない）

### 差分のレビュー（新しい文脈のサブエージェント）

- 1回目（df6d4556a4 まで）: 要修正1件 — 題に U+FFFE・U+FFFF が入るとフィード全体が XML として読めなくなる。→ db757c5f1b で XML 1.0 に書ける文字だけを残す形にした。提案から直したもの: 手で書いた ID の URI に書けない字を `%` の形に（自動の ID は変わらない）・属性の引用符と `//` で始まる URL の検査。コミット済みの feed.xml は直しの前後で同じ
- 1回目の提案で直していないもの（判断が必要なこと）: job `updates_json` のコミットの件名が `chore: update top/updates.json via GitHub Actions` のまま feed.xml と記録も入る／https の URL に空白・日本語があってもそのまま出す（手書きの行だけ）／フィードの `updated` は古い項目の題の直しでは変わらない
- 2回目（db757c5f1b）: 要修正1件 — 「ID」に孤立サロゲート（壊れた文字）があると、ID を URI の形にする所で例外になり運行が落ちる。**直していない**（往復は2回まで。2回目の後に直すと未レビューになる）。同じ入力では、その前の top/updates.json の書き出しが同じ理由で先に落ちる（手元で確かめた: `json.dumps(ensure_ascii=False)` の結果を UTF-8 で書くと UnicodeEncodeError）ので、今回足した経路には届かない。直すなら `quote(xml_clean(r.id), …)` の1か所（判断が必要なこと）。提案: サロゲートを落とす検査が無い／手で書いた ID の `%` は `%25` になる（一意で安定。害なし）
- レビューが確かめた事項: 全コードポイントで XML 1.0 に書ける文字の範囲と一致。自動の ID は符号化で変わらない。コミット済みの feed.xml は今のコードの出力と一致。Atom の必須要素・日時の形・link。JSON の中身は前と同じ。`_headers` の規則の形と順序。link rel は index.html だけ。文書はコードと合う

## 報告

- 状態: 判断待ち / 続き: CHAT-1215-TOP-98
- ブランチ: work/1215-top
- ログ: https://github.com/retroeater/mj/blob/work/1215-top/docs/logs/CHAT-1215-TOP-96.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-top
- 確認用URL: プレビューあり（URL は最終報告）。/feed.xml とトップ。この版で見えるはずの印: /feed.xml が開き、項目が7件（先頭の id が `tag:ryoei.pro,2026:updates/b-9784847087141`）。トップのソースの `<head>` に `application/atom+xml` の link が1つ
- マージ: 未（平野さんの判断待ち）
- issue: #275（本文を書き直した。open のまま）
- 判断が必要なこと:
  - マージの可否。プレビューの /feed.xml は 200・`application/atom+xml; charset=utf-8`・項目7件（経過の表。すべて「表示」が Y の行）、トップの link rel は1つ（回答: noindex を足したうえでマージする。CHAT-1215-TOP-98）
  - URL の無い行は載せて、行き先をトップ（`https://ryoei.pro/`）にした。これでよいか（載せない形もある）（回答: 今のまま。載せて行き先をトップにする）
  - ID の無い手書きの行はフィードに載せない（トップの「お知らせ」には出る）。フィードに流したい知らせには ID を書く運用になる。これでよいか（回答: 載せない。フィードに流したい知らせには ID を書く）
  - サイトマップ・llms.txt・navbar・static-generation.md「ページの一覧」には載せていない（ページではない。入口はトップの link rel だけ）。これでよいか（回答: 載せない）
  - 本番の /feed.xml を検索結果に出さない指定（`X-Robots-Tag: noindex`。予定の .ics には付けている）は付けていない。付けるか（回答: 付ける。CHAT-1215-TOP-98 で直す）
  - レビュー2回目の要修正（ID の孤立サロゲートで落ちる。JSON の書き出しが先に落ちるので今回の経路には届かない）を直すか。直すなら1か所で、直した後は未レビューになる（回答: 直さない）
  - レビュー1回目の提案3件を直すか: job `updates_json` のコミットの件名（`chore: update top/updates.json …` のまま feed.xml も入る）／https の URL の空白・日本語をそのまま出す／フィードの updated は古い項目の題の直しでは変わらない（回答: 3件とも直さない）
  - フィードの題は「ryoei.pro の更新情報」、項目は題・リンク・日時・種類だけ（本文なし）にした。これでよいか（回答: 今のまま）
- 未確認の項目:
  - job `updates_json` が feed.xml を push する流れは実走していない（dry run では動かない。この指示では本物のシートに書かない）。マージ後の最初の朝の運行で、feed.xml が変わった日にコミットされるかを、Code かチャット側が実行ログとコミットで確かめる
  - 本番の /feed.xml の Content-Type（プレビューでは確かめた。マージ後に本番で `curl -I` すれば済む）
  - 実際のフィードリーダーでの購読は試していない（XML として読めること・必須要素は確かめた）。平野さんがプレビューか本番の URL をリーダーに入れれば済む
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3fb30085）: https://github.com/retroeater/mj-logs/tree/main/guide/3fb30085

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3fb30085/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3fb30085.md
