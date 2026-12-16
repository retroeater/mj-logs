# CHAT-1215-TOP-99

- 着手日時: 2026-12-15
- 対象issue: なし（起票する）
- ブランチ: work/1215-top
- 着手時HEAD: 6d1809dec7

## 指示

【Claude作成】Claude Code 向け指示：「はじめての方へ」/start/（1画面×5ステップ）を起票し、未公開で作って本番に入れる
Chat-Ref: CHAT-1215-TOP-99
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1215-TOP-98 のマージは済んでいる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
初めて来た人が、連盟を知り、推しを見つけ、★を付け、カレンダーに入れ、ホーム画面に置くまでを、1画面ずつ試しながら進められる「はじめての方へ」を作る。この指示では未公開（noindex・どこからも辿れない形）で本番に入れるところまで。

### 決定（2026-12-15、平野さん）
- 「はじめての方へ」を採用する（「Duolingo の知見からの改善案」のチャットの案8）。形は1画面×5ステップ: 連盟とは → 推しを見つける → ★ → カレンダー登録 → ホーム画面に追加
- Web App Manifest は足さない（PWA 化の却下はそのまま。案12 は案A）。ホーム画面に追加する手順を最後のステップに載せる
- 60秒のアニメーション（#747、保留）を待たずに作る。2026-12-08 の「入口と『初めての方へ』のページは、60秒のアニメーションを見てから決め直す（それまで作らない）」（docs/decisions/top.md の CHAT-1209-TOP-52 の節）は、この採用で置き換える
- 入口は2つ: トップの上の帯（★が1件も無い端末だけに出し、×で消せる）と、≡ のメニューの末尾の1行。どちらも公開の issue で足す（この指示では足さない）。`/about/`（#740）の冒頭のボタンは、#740 の公開に合わせて後で足せる
- 5ステップの中身（チャットで図を見て決めた。文言は案で、プレビューで直す前提）:
  1. 連盟とは — 「日本プロ麻雀連盟のプロの成績と予定を、このサイトでまとめて見られます。」部品: 所属プロの人数
  2. 推しを見つける — 「名前の一部を入れると、プロが見つかります。」部品: 名前の検索欄
  3. ★を付ける — 「★を付けると、その人の予定がトップに並びます。」部品: 2で選んだ人の ★（その場で付く）
  4. カレンダーに入れる — 「放送対局の予定を、いつものカレンダーで受け取れます。」部品: /calendar/ への登録ボタン
  5. ホーム画面に置く — 「アプリのように1回で開けます。」部品: 端末に合わせた手順（iPhone・Android）
  - 共通: 上に5本の進み具合の線と「n / 5」、下に「戻る」「次へ」、最後は「トップへ」。どこでも「とばす」で終われる
- この指示のマージは承認済み（未公開のページだけが変わるため。2026-12-09 の決定の例外。条件は下の止まる条件）

### 前提（チャット側。平野さんの決定ではない）
- 「はじめての方へ」の issue は今は無い（#746 は 2026-12-11 に「共通ナビの右上の ⓘ → /about/」に中身が替わった。#747 はアニメーション、#740 は /about/ の公開）。起票前にクローズ済みも含めて同じ主題を検索する
- チャット側の判断: URL は `/start/`（最上位の新しいフォルダ）。docs/new-page-checklist.md「作る段の確かめ」の最上位のフォルダの項（navbar.js の分岐・`assets/nav.js` の `ASK_SECTION_DIRS`・`workers/ask/src/ask.mjs` の `SECTIONS`・docs/notes/ask-worker.md の表・check-assets.yml の許可リスト・.assetsignore）は実物で確かめ、要るものを同じマージで足す。AI 検索の系統に足すか除くかは、既存の未公開のページの扱いに合わせる（要確認）。navbar.js の分岐を足しても、既存のページの見た目は変えない
- チャット側の判断: 手書きの HTML と同名の JS（CLAUDE.md「構成」）。シートは読まない。検索欄・人数・★は、pro/ が既に使っているデータと部品（検索の照合・`mj:favorites`）を使う（要確認）。新しい依存・外部ドメイン・ワークフローは足さない
- ステップ3の★は `mj:favorites` に足すので、トップの「お気に入りの予定」とトップの帯の出し分け（★0件）に、そのまま効く
- ステップ5の手順の文は、端末の判定（iPhone・iPad・Android・その他）で出し分ける。iPhone の文は Safari の共有ボタンから「ホーム画面に追加」、Android は Chrome のメニューから（文言は実物の OS の表記に合わせ、平野さんにプレビューで確かめてもらう）
- 公開の時期は決めていない（公開の issue に「平野さんが決める」と書く）。カレンダーへの期日は、公開の時期が決まったらチャット側が入れる
- 2026-12-15 夜の時点の未マージの work/ との重なりは見ていない。手順2で確かめる

## 手順
1. CLAUDE.md「issueの着手ルール」のとおり、同じ目的の issue（クローズ済みを含む）と未マージの `work/` ブランチを確かめ、見つかったら作る前に止まる。無ければ「はじめての方へ」/start/ を作る issue と、その公開の issue（docs/new-page-checklist.md「段2」を写し、入口の2つ〈トップの帯・≡ の末尾〉・公開の時期は平野さんが決める・作る issue を待つ、を書く）を起票し、作る issue に着手中のコメントを書く。#746 に、2つの issue の番号と「入口の『?』の決め直しは案8 の採用で置き換えた」をコメントする
2. docs/new-page-checklist.md「作る段の確かめ」と「段1」のとおりに /start/ を作る（noindex・navbar・サイトマップ・llms.txt に載せない・既存のページからリンクしない・docs/notes/static-generation.md「ページの一覧」に未公開と公開の issue を書く）。ステップの切り替え・「とばす」・★の追加・端末の判定には検査を足し（`scripts/tests/js/`、fake_dom）、確かめる対象を外すと落ちることを確かめる。キーボードと読み上げ（進み具合と「n / 5」、ステップの題へのフォーカス）を最初から入れる。docs/decisions/top.md に上の決定を足す（2026-12-08 の決定を置き換えた旨を含む）
3. 未マージの work/ ブランチとの重なりを確かめ（止まる条件のとおり）、テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）を回し、プレビューで 360px・PC の幅・1920×1080 の見え方とステップ1〜5を操作して確かめ、各ステップの画面の写しをログに付ける。差分のレビューを CLAUDE.md「判断・作業の原則」のとおり行い、止まる条件に当たらなければ cloudflare へマージし、本番で /start/ が noindex で開くことを確かめる

## 止まる条件
- 同じ目的の issue か未マージの work/ ブランチがある
- 決定と docs/decisions・docs/notes の記述が食い違い、どちらが正か判断が要る（2026-12-08 の決定の置き換えは上の決定のとおりで、止まらない）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所なら止まらずログに書く）
- 新しい依存・外部ドメイン・ワークフロー、またはシートの読み取りが要る
- 既存の公開中のページの見た目・動き・生成物が変わる（navbar.js・AI 検索の一覧・check-assets の許可リストへの、/start/ を足すだけの追記は除く。追記で既存のページの表示が変わらないことをプレビューで確かめる）
- /start/ が noindex でない、または navbar・サイトマップ・llms.txt・既存のページのどこかから辿れる
- テストが1件でも落ちる、または差分のレビューに要修正が残る（往復は CLAUDE.md のとおり2回まで）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。判断が必要なことには、プレビューで平野さんに見てほしい点（文言・端末ごとの手順の文）を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-TOP-99.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 2026-12-15 着手。同じ Chat-Ref のコミット無し。TOP は既存の識別子（TOP-98 まで）で最初の指示ではない
- origin/work/1215-top はマージ済み（cloudflare の祖先）でローカルに無いため `git checkout -b work/1215-top origin/cloudflare` で用意
- 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っている
- 0. 「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致

### 手順1: 同じ目的の確認と起票

- issue の検索（`is:issue`、クローズ済みを含む）: 「はじめての方へ」「初めての方へ」「start」「オンボーディング」「チュートリアル」「案8」「ホーム画面」。
  同じ目的の issue は無し（当たったのは #746〈ⓘ → /about/〉・#747〈アニメーション〉・#202〈apple-touch-icon の展開〉など別の目的）
- 未マージの work/ ブランチ（ログと決定だけのものを除く）: 1103-ryo5・1115-rsc-autowrite・1204-prp-nenpyo・1215-anl・1215-prp・1215-rsc-en。
  件名とファイルに「はじめての方へ」・`start/` は無し（1215-anl は計測の hit.js を全ページに足す作業で、目的が違う。ファイルの重なりは手順3で見る）
- 起票: 作る issue #770（「はじめての方へ」/start/ を作る〈未公開〉）・公開の issue #771（段2 の写し・入口の2つ・時期は平野さんが決める・#770 を待つ）
- #770 に着手中と #771 の番号をコメント。#746 に2つの番号と「入口の『?』の決め直しは案8 の採用で置き換えた」をコメント

### 手順2: /start/ を作る（c7fdbb787e）

- 作り: 手書きの `start/index.html` と同じフォルダの `start/start.js`・`start/start.css`（CLAUDE.md「構成」の手書きのページ。`style.css` は触らず、既存の公開中のページの CSS を変えない）。
  手本は未公開で入れた about/（#739、4fc83dbfbb）の結線。about/ は生成のページだが、/start/ は指示文の判断どおり手書きにした（`lib/page.py` を通らないので、共通の head の変更は 404.html と同じく手で足す。static-generation.md に書いた）
- 既存の部品: 照合は `assets/search_match.js`（pro/・calendar/ と同じ）、索引は `pro/search.json`（人数は `players` の数 = pro/ の「1,098名」と同じ値）、★ は `mj:favorites`（pro.js の parseFavorites・toggleFavorite と同じ規則の写し。pro.js はページ全体の初期化を持つので読み込まず、calendar.js と同じく必要な関数だけ持つ）
- ステップ: JS が動くと1ステップずつ、動かなければ5つを縦に並べる（進み具合・戻る/次へは出さない）。
  ステップ2は候補を5人まで（押すと選ぶ。aria-pressed）、3は選んだ人の ★（pro/ の個別ページの `.mj-pro-fav` と同じ見た目、付け外し）、
  4は `/calendar/` へのボタン、5は端末の判定（iPhone・iPad〈Mac を名乗る iPadOS はタッチの点の数〉・Android・その他）で手順を出し分け、その他の端末は3つとも出す
- ステップ5の手順の1行目を「下の『トップへ』でトップを開きます」にした: /start/ のままホーム画面に追加すると、ホーム画面から /start/ が開くため（判断が必要なことに書いた）
- a11y: 題（h2）に読み上げ用の「n / 5」を入れ、切り替えでその題にフォーカスを移す。進み具合は `role="progressbar"`（aria-valuenow・aria-valuetext「n / 5」）、見える「n / 5」は aria-hidden。状態の文は `role="status"`
- noindex（`<meta name="robots">`）・navbar のメニュー（NAV_ITEMS）・サイトマップ・llms.txt に載せず、既存のページからリンクしない（`git grep -n "/start/"` で新しいファイルと結線の行だけを確かめた）
- 結線（about/ と同じ）: navbar.js の分岐（白地のナビ、印なし）と NAV_RACE_PAGES・`assets/nav.js` の ASK_SECTION_DIRS・`workers/ask/src/ask.mjs` の SECTIONS・`docs/notes/ask-worker.md` の表・`scripts/tests/test_top_page.py` の一覧・check-assets.yml の許可・`_redirects`（`/start` → `/start/` の 301 と index.html の 200）。
  AI 検索の系統は、未公開の about/・r/ が入っているのに合わせて足した。`.assetsignore` は足すもの無し（start/ の3ファイルはすべて配信する）
- docs/notes/static-generation.md「ページの一覧」に「noindex・メニュー未掲載、公開は #771」と書いた（「静的なページ」を 2 に）

### 手順2: 検査（scripts/tests/js/start.test.js、10件）

- 切り替え（開いた時は1だけ・次へ/戻るで切り替え・題へフォーカス・最後は「トップへ」）・とばす（どのステップでも出たまま、行き先は `/`、ステップの中に置かない）・人数と候補・★ の付け外し（前からある ★ を残す）・保存できない端末・索引を読めないとき・端末の判定・端末ごとの手順の出し分け・★ の読み取り
- 外すと落ちることの確かめ（start.js を一時的に書き換えて回し、元に戻した。`cmp` で一致）:

| 外したもの | 落ちたテスト |
|---|---|
| ステップを隠す行 | 1・2 |
| 題へのフォーカス | 2 |
| 「とばす」を最後で隠す | 3 |
| ★ の保存（setItem） | 5 |
| iPadOS の Mac 名乗りの判定 | 8 |

### 手順3: 重なり・テスト・プレビュー

- 未マージの work/ との重なり: 変えたファイル（navbar.js・assets/nav.js・workers/ask/src/ask.mjs・docs/notes/ask-worker.md・check-assets.yml・_redirects・docs/notes/static-generation.md・scripts/tests/test_top_page.py・docs/decisions/top.md・.assetsignore・_headers）を
  `git diff --stat origin/cloudflare...<branch>` で全ブランチと比べ、重なり無し。
  別の点: work/1215-anl（計測の hit.js）は `lib/page.py` と手書き以外の各ページに読み込みを足す形で、手書きの /start/ には入らない（404.html と同じ）。anl のマージの後に /start/ にも要るかは anl 側の判断（判断が必要なことに書いた）
- テスト: `node --test scripts/tests/js/*.test.js` 238件 pass・`python3 -m unittest discover -s scripts/tests` 3358件 OK（skipped 1）・`node --test workers/ask/test/*.test.mjs` 355件 pass
- check-assets.yml の手動実行（c7fdbb787e）: success（run 49563097483）
- Workers Builds: mj（c7fdbb787e）: success。プレビューで Playwright（UA に mj-internal）:
  - 360px（Android の UA）・360px（iPhone の UA、ステップ5）・1280×800・1920×1080 で、robots は noindex、共通ナビの帯あり、`mj-nav-race`（列の幅）付き、横のはみ出し無し
  - 人数「1,098」、「次へ」を Enter で押すと題（start_t2）にフォーカス、「たろう」で「23人が見つかりました（先頭の5人を出しています）」、1人目を押すと選択、ステップ3で ★ を押すと `mj:favorites` に `{"slug":"sotaro.iida.41","name":"飯田爽太郎"}`、ステップ5は Android の UA で android だけ・iPhone の UA で iphone だけ・PC で3つとも、「トップへ」と「とばす」が見える
  - コンソールのエラーは Cloudflare Web Analytics の読み込みの失敗だけ（このセッションのネットワークが static.cloudflareinsights.com を許していない。全ページ共通）
- 既存のページの見た目: 本番とプレビューの写しをバイトで比べた（360px と 1280px、/about/・/calendar/・/pro/・/log/・/houou/・/resource_efficiency.html）。1280px の /pro/ 以外は一致。/pro/ は本番どうしでも一致・不一致が揺れ（3回中2回不一致）、プレビュー対本番も3回中2回一致したので、写真の読み込みの揺れと見る。`<body>` の class と帯の有無は全ページで同じ
- 写し（`docs/logs/CHAT-1215-TOP-99/`。直しの前の c7fdbb787e の版。直しで変わったのはステップ5の手順の1行目の文だけ）: 360px は `360-1`〜`360-5`（`360-3-on` は ★ を付けた後）・`360-iphone-5`、PC の幅は `pc-1`・`pc-2`・`pc-3-on`・`pc-4`・`pc-5`、1920×1080 は `1920-1`・`1920-2`・`1920-3-on`・`1920-4`・`1920-5`

### 差分の自己レビュー（新しい文脈のサブエージェント、2回）

1回目（c7fdbb787e までの差分）: 要修正1件・提案7件。

| 指摘 | 扱い |
|---|---|
| 要修正: 「とばす」の検査が仮の DOM だけを見て、start/index.html を確かめていない | 直した（f119535388。index.html を読み、start.js が引く id・data-step・data-device・とばすの位置と行き先・noindex を確かめる。とばすを消す・ステップの中へ移す・行き先を変える・id を改名する、の4つで落ちることを確かめた） |
| 提案: mj:favorites を書くのは pro/ だけ、という docs の記述が古くなる | top-page.md は直した（8d7749b8f0）。new-page-checklist.md・pro-pages.md は直した後に戻した（338b8a965c。未マージの work/1215-prp が同じ行・節を変えているため。1215-prp のマージの後に足す、#770 にコメント）。assets/top.js のコメントは公開中のファイルなので触らない（#770 にコメント） |
| 提案: bfcache の効かないブラウザで /calendar/ から戻るとステップ1から | `簡略化:` の印を残した（f119535388） |
| 提案: 索引を読めないとき行き止まり | 直した（f119535388。JS の無いときの案内〈連盟プロへのリンク〉に戻す。検査あり、外すと落ちる） |
| 提案: JS が無いときステップ5の「下の『トップへ』」が無い | 直した（f119535388。1行目をトップへのリンクに） |
| 提案: アプリ内ブラウザ・Samsung Internet・manifest の無いサイトの Chrome の文言 | 判断が必要なことに書いた（文言は平野さんのプレビューで決める） |
| 提案: 候補の上限の分岐に検査が無い | 直した（f119535388。外すと落ちる） |
| 参考: parseFavorites・toggleFavorite は pro.js の写し | 意図どおり（calendar.js・top.js と同じ形。pro.js はページ全体の初期化を持つ） |

2回目（c7fdbb787e..HEAD）: 要修正なし（12件 pass、サブエージェントも外すと落ちることを写しで確かめた）。提案3件は、2回目の後に直すとレビューを受けていない直しになるので直さず、#770 にコメントで移した。

| 指摘 | 扱い |
|---|---|
| 索引の形が変わり `indexPlayers()` が投げると `unavailable()` が呼ばれない | 見送り（#770 のコメント） |
| 読めなかったときのステップ3で、「『戻る』で選べます」と「プロのページの ☆」が同時に出る | 見送り（#770 のコメント） |
| HTML の検査は正規表現で読む（hidden の要素の中へ移しても通る） | 見送り（記録のみ、`簡略化:` あり。#770 のコメント） |

- 直しの後のテスト: `node --test scripts/tests/js/*.test.js` 240件 pass・`python3 -m unittest discover -s scripts/tests` 3358件 OK（skipped 1）

### マージと本番の確かめ

- マージ前に 338b8a965c で check-assets.yml を手動実行: success（run 49565733508）。直しの版（8d7749b8f0）の Workers Builds: mj も success で、プレビューの /start/ が直した文（トップへのリンク）と `unavailable()` を返すことを curl で確かめた
- 再 fetch で cloudflare が進んでいた（docs のみ、衝突なし）ので `git merge origin/cloudflare` で取り込み、祖先を確かめ直して push: `310d4996e6..d6d18f65be  work/1215-top -> cloudflare`
- d6d18f65be の check-run: Workers Builds: mj success・Workers Builds: mj-ask success（SECTIONS に start を足したため）
- 本番（curl、UA に mj-internal）: `/start/` 200・`<meta name="robots" content="noindex">` あり・`start.js`・`start.css` 200。`/start` は反映の直後に1回 404、すぐ後に 301 → `/start/`（about/・calendar/ と同じ）。
  本番の navbar.js に `/start/` の分岐あり（最初はクエリ付きでもキャッシュの古い版が返った）。`sitemap.xml`・`sitemap-pages.xml`・`llms.txt` に start は無い
- 本番（Playwright、360px・iPhone の UA）: robots noindex・帯あり・人数 1,098・「平野」で3人・ステップ5は iPhone の手順だけ・ページのエラーなし
- #770 にマージの結果と判断待ちをコメントし、ラベルを「状況: 待ち」に替えた

## 報告

- 状態: 判断待ち / 続き: CHAT-1216-TOP-103
- ブランチ: work/1215-top
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-TOP-99.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-top
- 確認用URL: プレビューあり（URL は最終報告）。確かめたページは /start/（ステップ1〜5）と、既存の /about/・/calendar/・/pro/・/log/・/houou/・/resource_efficiency.html。この版の印: ステップ5の手順の1行目が「トップを開きます（下の「トップへ」でも開けます）。」
- マージ: 済（d6d18f65be）
- issue: #770（作る、起票・判断待ち）・#771（公開、起票）・#746（コメント）
- 判断が必要なこと:
  - 本番の /start/ で、5ステップの文言を見てほしい（案のまま入れた。題: 連盟とは・推しを見つける・★を付ける・カレンダーに入れる・ホーム画面に置く。検索欄の例「例：たろう」、ステップ4のボタン「カレンダーに登録する」〈/calendar/ へ移る〉、★ の後の文「★を付けました。トップの「お気に入りの予定」に並びます」）（回答: 「所属プロ」→「連盟プロ」、例「たろう」→「しらとり」、最後のボタン「トップへ」→「はじめる」。「とばす」は右上の「✕」に。ステップ4は /calendar/ へ移らず同じ登録のボタンを置く。ほかの指摘は CHAT-1216-TOP-103 の決定）
  - ステップ5の端末ごとの手順の文（iPhone・iPad の Safari、Android の Chrome）を実機で見てほしい。iPhone の Safari の共有ボタンの位置（「…」の中にあるときの書き方）と、manifest の無いサイトでの Android の Chrome のダイアログの文言（「追加」か）は、ここから確かめていない（回答: 端末ごとの手順は辞書のページと同じ形のボタンで開く形にする。マージの後に平野さんが本番をスマホでもう一度確かめる）
  - ステップ5の手順の1行目を「トップを開きます」にした（/start/ のままホーム画面に追加すると、ホーム画面から /start/ が開くため）。この形でよいか（回答: このまま）
  - レビューの提案: X・LINE などのアプリ内ブラウザ（ホーム画面に追加できない）と、Samsung Internet など Chrome 以外でも、それぞれ iPhone（Safari）・Android（Chrome）の手順が出る。「アプリの中で開いているときは Safari・Chrome で開き直す」の1文を足すか（回答: 足す）
  - レビュー2回目の提案3件（索引の形が変わったときの取りこぼし・読めないときのステップ3の案内の食い違い・HTML の検査の作り）を公開の前に直すか（#770 のコメント）（回答: 直す）
  - `mj:favorites` を書くのは pro/ だけと読める記述（docs/new-page-checklist.md「localStorage の規約」・docs/notes/pro-pages.md のお気に入りの節）は、未マージの work/1215-prp が同じ行・節を変えているので直していない。assets/top.js の `FAV_KEY` のコメント（公開中のファイル）も同じ。1215-prp のマージの後に直す指示が要る（回答: work/1215-prp のマージの後に直す。CHAT-1216-TOP-103 では直さない）
  - /start/ は手書きで `lib/page.py` を通らないので、未マージの work/1215-anl（計測の hit.js を共通の head に足す）がマージされても /start/ には入らない（404.html と同じ）。要るなら公開の前に足す（回答: 計測の部品は公開の #771 で扱う。CHAT-1216-TOP-103 では足さない）
  - 指示文の冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は揃っていた
- 未確認の項目:
  - 実機（iPhone の Safari・Android の Chrome）でのホーム画面への追加の手順と、読み上げ（VoiceOver・TalkBack）での題へのフォーカスと「n / 5」。Playwright ではフォーカスの移動と属性までを確かめた。平野さんが #771 の公開の前に実機で見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 00414a8a）: https://github.com/retroeater/mj-logs/tree/main/guide/00414a8a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/00414a8a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/00414a8a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/00414a8a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/00414a8a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/00414a8a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/00414a8a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00156293.md
