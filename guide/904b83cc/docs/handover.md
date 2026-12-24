# 引継ぎメモ

新しい会話でこのプロジェクトを再開するときに、最初に読む文書。
**このファイルを読めば、それまでの経緯を知らなくても作業を再開できる**ことを目的にしている。

**この文書は現状・ルール・次にやることだけを書く。** 実装記録は `docs/notes/`、issue単位の経緯は GitHub Issues、過去の履歴は
`docs/notes/handover-archive-2026.md`。書き方・容量は CLAUDE.md「CLAUDE.md / handover.md の更新ルール」。

最終更新: 2026-12-25

- **iPhone での確かめを WebKit → シミュレータ → 実機の順にした**
- **「タスク管理」のラベルに `優先:`（高・中・低）を足した**
- **6章の表に、WRC・WRC-R・JPMLリーグの期の反映の手順 `docs/notes/league-term-update.md` を足した**

---

## 0. 新しい会話の始め方

チャット側（claude.ai）が会話の始めに読むものと順番は `docs/notes/chat-side-operations.md`「読み方」が正（平野さんが毎回定型文を貼る前提にしない、#294）。Claude Code は CLAUDE.md「引き継ぎ」のとおり。
**マージ・ブランチ操作・ルール追記を行う（指示する）前と会話が長くなったときは、CLAUDE.md の該当節（「ブランチ運用」「Chat-Ref」「CLAUDE.md / handover.md の更新ルール」）も読み直す**（#313）。

**大きな作業の区切りごとに新しい会話を始める**とよい（長い会話は1回あたりのコストが上がる）。

---

## 1. このプロジェクトは何か

平野良栄（日本プロ麻雀連盟のプロ雀士・理事）の個人サイト `ryoei.pro` の改善。

中心となるコンテンツは**日本プロ麻雀連盟のプロ雀士1,100名超のデータベース**と、
鳳凰戦・女流桜花などの成績記録。

### 経緯

GitHub Pages から Cloudflare へ移行し、2026-09-09 にドメインを切り替えた。**現在は Cloudflare Workers で配信中**。

---

## 2. いまの構成

### 配信

| 項目 | 内容 |
|---|---|
| リポジトリ | `retroeater/mj`。**private**（#211） |
| 本番 | Cloudflare Workers（静的アセット配信）。`cloudflare` ブランチ |
| ドメイン | `ryoei.pro` / `www.ryoei.pro`。DNS・レジストラともCloudflare |
| 旧環境 | GitHub Pages。**無効化済み**（#84） |
| ビルド | **なし**。静的ファイルをそのまま配信する |
| プラン | **Cloudflare Pro**（ryoei.pro のゾーン、2026年9月9日〜）。$25/月。アカウントは Workers Paid（月 $5、2026-10-21〜。`docs/notes/cloudflare.md`「ビルド時間の見積もり」） |

公開しないファイルは `.assetsignore`（CLAUDE.md「構成」「方針」、#133）。
`_redirects`（先頭行は CLAUDE.md「禁止事項」）・`html_handling`・canonical の基準（#560）・`_headers`（CSP とキャッシュ制御、#92）は `docs/notes/cloudflare.md`「配信設定: html_handling・_redirects・canonical・_headers」。

**本番反映**は CLAUDE.md「構成」（ゲートは設けない〈#170〉。Code の cloudflare への push は mj-git-guard が検査の success の無いものを止める、`docs/notes/skills.md`「git の hook（mj-git-guard）」）。設定値・確認範囲は `docs/notes/cloudflare.md`「本番反映（デプロイ）の仕組み」、セッションからの到達は `docs/notes/cloud-sessions.md`「ネットワーク」（#328）。

### ページ構成

系統はビルド時生成（型A/A'/D とサブディレクトリ。トップの `index.html` も 2026-12-09 から生成物）・静的なページ の2つ。**件数の正は `python3 scripts/regenerate.py --list`。**
ページの一覧（ページ数・生成スクリプト・公開状態）は `docs/notes/static-generation.md`「ページの一覧」。
**`books/`は2026-12-09に廃止した（消して404。書籍は pro/・top/ の面）。`docs/notes/books-freeze.md`。**

### データの流れ

選手データや成績はすべて**Googleスプレッドシート**にある（生成スクリプトが読むブックは7つ。ほかに連盟員名簿のブック1つを houou/・pro/ ほかの生成〈`lib/meibo.py`。英字の姓名・所属、#536〉・`check_meibo.py`・`sync_birthday_calendar.py` が読む）。

- ビルド時生成のページの仕組みは CLAUDE.md「データの流れ」。出力がディレクトリになるページの出力先の正は `scripts/regenerate.py` の `OUTPUT_OVERRIDES`
- `saikyo_pages`は生成する環境で選手写真の結果が揺らぐ。**本番はActionsの生成が正**（`docs/notes/saikyo-page-design.md`「7. 選手写真の更新」）

**スプレッドシートを直しただけでは、ビルド時生成のページには反映されない。** 即時に反映したいときは
`regenerate-page.yml` を`workflow_dispatch`で手動実行する（`target_page`にページ名、または`all`）。
週次の `all`（#103）・最強戦の再生成（#537。予約の起動は月曜だけ）の契機は `docs/notes/github-actions.md`「ワークフローの一覧」。

### 自動化

ワークフローの一覧（実行の契機と内容）は `docs/notes/github-actions.md`「ワークフローの一覧」。正は `.github/workflows/`。
**手動実行の前に同「ワークフローを手動実行するとき」を読む**（古い作業ブランチから実行すると、そのブランチの状態で生成物や常設issueが上書きされる）。

---

## 3. 作業の進め方

### 役割分担

| 担当 | 担当する作業 |
|---|---|
| **チャット**（claude.ai） | 相談、読むだけの調査、指示文、報告の確認、カレンダーと予約、issue のコメントとラベル、読むだけのワークフローと決められた2つの起動（`docs/notes/chat-routines.md`「ワークフローを直接動かすとき」） |
| **Claude Code** | 実装、検証、自己レビュー、条件を満たすマージ、ログと決定の記録、issue の起票・クローズ・本文と題の変更 |
| **平野さん** | 方針・公開・費用・好みの判断、実機でしか分からないことの確認（docs/notes/cloud-sessions.md「iPhone での確かめの順番」）、指示文を貼ること、外部サービスの設定 |

Claude Code の実行環境はクラウドセッション（`docs/notes/cloud-sessions.md`）。
Chat-Ref・並行作業の規則は CLAUDE.md「Chat-Ref」「ブランチ運用」、決まるまでの経緯は archive。

### skill と hook

skill は `.claude/skills/`、git の危険な操作を止める hook は `.claude/hooks/mj-git-guard.py`（判定は deny だけで、ask は出さない）、パスで絞る rule は `.claude/rules/`（当たるファイルを開くと読み込まれる）。入れ方・判定一覧・rule の一覧は `docs/notes/skills.md`。

### タスク管理

**GitHub Issues** で管理する（優先順位と状況は本文・ラベル。Projects のボードは使わない。期日はカレンダー「ryoei.pro」〈5章〉。着手中コメントなどの規則は CLAUDE.md「issueの着手ルール」、#157）。

- ラベルは4系統。コロンの後に半角空白が入る（例: `分野: 整理・保守`。正は`gh api 'repos/retroeater/mj/labels?per_page=100'`）:
  `状況:`（対応中、保留、待ち。未着手はラベルなし）、
  `分野:`（SEO/AIO、パフォーマンス、自動化、セキュリティ、整理・保守、インフラ、UI/UX）、
  `対象:`（ページ名。pro、index、全ページ など）、
  `優先:`（高、中、低。分け方と付ける人は `docs/notes/chat-routines.md`「優先順位のラベル」）
- 完了分も close して残す。エクスポートファイルは廃止（#210）
- **「新サイト送り」（#296 の子にして保留する手続き）はやめた。** #296 は閉じた。全体の直しの親は #734
- ユーザ登録（サーバ側のアカウント）が前提の機能は #394（保留）に blocked by で依存させる
- 月次の確認（Search Console・Cloudflare・Bing Webmaster Tools の画面の確認など。項目は #304 の本文が正）は
  #304 に集約し、実施ごとにコメントを残す

---

## 4. 押さえておくべき方針

### 現行サイトを育てて新サイトにする

別のスタックで新サイトを作り直す方針はやめ、現行サイトを作り直しながら新サイトにする（Astro への移行の #21 は閉じた。`docs/new-site-design.md` は退役）。

- ページは今の Python の生成（`scripts/generate_<ページ名>.py`・`scripts/lib/`）で作り続ける
- 機能を作るかは issue ごとに、サイトへの寄与と手間で決める。既にあるデータだけで作れること、外部ドメインと Google Charts を増やさないことが条件
- **新しいデータの入力が要る機能は、作る前に平野さんに伺う**
- 外部ドメイン・依存を増やさない規則は CLAUDE.md（「判断・作業の原則」「コード規約」）が正
- 構造化データ（#13）: パンくずと同じ並びの `BreadcrumbList`（`lib/page.py` の `PageMeta.breadcrumb`）とトップの `WebSite`、pro/ の個別ページの選手の `Person`。トップに `ItemList` は足さない
- 共有ボタン: pro/ の個別ページには置かず、title/・wayhome/・saikyo/・live/ からも外し、共通の部品（#409）も消した（#82・#530）

**サイトのトップ `index.html` は現行サイトの生成で作り直して公開した（#101）。** 平野良栄の紹介の移り先 `r/` は公開を無期保留にしている（#656）。

### 外部ドメインへの依存を増やさない

方針は CLAUDE.md「判断・作業の原則」。許可の正は `_headers` の CSP（外部の `script-src` は Cloudflare Web Analytics の `static.cloudflareinsights.com` だけで、送信先は自ドメインの `/cdn-cgi/rum`。`img-src` は `https:`。iframe は r/ の動画の埋め込みの `https://www.youtube-nocookie.com` だけ、#657）。
残る外部依存は画像12ドメインと `image.p-c2-x.abema-tv.com`（最強戦の ABEMA のサムネイル・og:image、#502・#549）。詳細は `docs/notes/handover-archive-2026.md`「外部ドメイン依存の詳細」と
`docs/notes/site-findings.md`（画像ドメインの実測）。

---

## 5. 次にやること

**次の会話の順番:** (1) 待ち: #388（平野さんが「映画」のタブを作ってから）・#389（平野さんの校正した書籍の一覧の整備）。
(2) 期日待ちはカレンダーの順。決定は `docs/decisions/features.md`・`operations.md`。

**期日のあるタスクはカレンダー「ryoei.pro」が正（件名【R#番号】…、作るのはチャット側）。handover に日付は書かない。**

GitHub Issues（Open）に全件あるが、着手可能な主なものは以下。

| # | 内容 | 備考 |
|---|---|---|
| #486 | Bing の Recommendations | 残りは #486 の本文 |
| #550 | アクセス解析（自ドメインの計測の続き・Cloudflare Pro の要否） | 計測は本番で動いている（`docs/notes/hit-worker.md`。残りは「残りの予定」）。画面幅の件数は `docs/notes/design.md` の最小の画面幅（360px、2026-10-18）を見直す材料 |
| #186 | アクセシビリティの実機での通し確認 | 静的レビュー（#178〜#185）の残り。チェックリストは `docs/notes/a11y-manual-check.md`。**Lighthouse のスコアを到達点として扱わない**（根拠は #186） |
| #408 | タイトル戦の対局日を確定させる | `YYYY-XX-XX` の大半は決勝ライブが無く【2】【3】から直せない（外の資料が要る）。書式は `docs/notes/title-pages.md`「日付列の書式」 |
| #475 | /live の未登録の名前 | 常設（増減の日だけコメント。`docs/notes/live-channel-write.md`「7. 毎日の取り込み」）。実在の人は「連盟プロ以外」、誤記は「別名」に `訂正` で平野さんが登録し、読み違いは層2の規則で直す |
| — | データがそろえば作れる機能 | 次は #388・#389（上の「待ち」）。#365 の入力の分担は `docs/decisions/operations.md` |

---

## 6. 関連文書

`docs/notes/` 以下は下の一覧が正（足すときは開く場面を1行で。載せ漏れは `scripts/tests/test_handover_notes_table.py` が検出する）。

| ファイル | 開く場面 |
|---|---|
| `CLAUDE.md` | 作業のルール（ブランチ運用・Chat-Ref・作業ログ）。Claude Code がセッション開始時に読む |
| `docs/instruction-template.md` | チャット側が指示文を書くときの雛形 |
| `docs/new-page-checklist.md` | 新しいページを作る・公開する前（未公開で入れ、公開は別 issue、#243） |
| `docs/decisions/` | 平野さんの決定の記録（分野ごと。書き方は `README.md`） |
| `docs/lighthouse-baseline.md` | パフォーマンスの改善前後の比較（ページ別スコアの基準値） |
| `docs/gsc/` | Search Console の数値（#142） |
| `docs/notes/cloudflare.md` | Cloudflare の設定・配信（`_headers`・`_redirects`・`wrangler dev`）・本番反映と確認範囲（チャット側の check-run の確かめ方を含む）・設定の照合（Chrome） |
| `docs/notes/recovery.md` | 本番のページが崩れた・Worker が壊れた・D1 のデータを消したとき（復旧の手順） |
| `docs/notes/search-for-agents.md` | Cloudflare の Search for Agents（2026-11-27 に見送り）の調べた事実。見直すきっかけ（AI Crawl Control の月1回の確認）に当たったとき |
| `docs/notes/google-cloud.md` | Google Cloud（Places を含む）の公開してよい設定: コードが呼ぶ API・割り当て・請求の形・無料の枠と単価・変えたときの手順 |
| `docs/notes/credentials.md` | 認証情報の台帳（#601）: 鍵の一覧・期限・失効のしかた。鍵を足す・消す・替えるとき、漏れたとき、四半期の棚卸し |
| `docs/notes/redirects.md` | 転送（リダイレクト）の一覧と四半期の棚卸しの手順・流入の測り方（#568）。旧 URL の 301 やダッシュボードのルールを足す・消すとき |
| `docs/notes/session-network.md` | シートの行番号の取り方、`ryoei.pro` の User-Agent |
| `docs/notes/cloud-sessions.md` | クラウドセッション（Claude Code の実行環境）の手順（起動時の CLAUDE.md の確かめ・作業ファイルの置き場所・ブランチの用意・GitHub の操作〈gh は REST だけ〉・ネットワーク・プレビュー） |
| `docs/notes/chat-side-operations.md` | チャット側が指示文を書く前（ログの読み方・場面ごとに読む文書の表もここ） |
| `docs/notes/glossary.md` | 用語集（チャット側・Claude Code・docs で使う語。ワークフロー・定期実行・本実行・スプレッドシートなど） |
| `docs/notes/chat-routines.md` | チャット側が「レビュー」「振り返り」「申送り」を行う前。指示の種類ごとの確かめ・期日とカレンダー・外部サービスの設定を頼むとき・ほかのセッションへの共有 |
| `docs/notes/chrome-reading.md` | チャット側が PC で Claude for Chrome を使い mj を直接読む前 |
| `docs/notes/skills.md` | skill の追加・更新、git の hook の判定を変える・確かめる前（`.claude/` を変える指示を書く前も） |
| `docs/notes/branch-operations.md` | マージの条件と止めるもの・「マージ可」の1行・ブランチの削除・マージを戻すとき・作業ログの寿命・Chat-Ref の着手前の確認（入口の規則は CLAUDE.md） |
| `docs/notes/self-review.md` | コード・生成物・ワークフロー・配信設定を変えた指示の最終報告の前（サブエージェントに差分をレビューさせる） |
| `docs/notes/static-generation.md` | ページの一覧・生成スクリプト・ページ側のJS・メンテナンス用スクリプト |
| `docs/notes/github-actions.md` | GitHub Actions のワークフローの一覧・`regenerate-page.yml`・手動実行と変更の前・チャット側の扱い（実行結果の確かめ方・失敗通知） |
| `docs/notes/sitemap-lastmod.md` | sitemap の lastmod（#265） |
| `docs/notes/scheduler-worker.md` | 定期実行を起動する Worker（`mj-scheduler`、#504）。スケジュールの直し方・通知（#506）・トークンの期限と差し替え・ダッシュボードの設定と作り直す手順・未確認の点 |
| `docs/notes/dojo-guest-calendar.md` | 道場部ゲストの告知画像の取り込みと平野さん側の設定（#390） |
| `docs/notes/ogp.md` | OGP 画像・`og:title`・SNS のカード表示 |
| `docs/notes/page-announcement.md` | 新しいページの X での告知の型（投稿文・告知動画・進め方） |
| `docs/notes/video-wayhome.md` | 「帰り道」の一覧・個別ページ、新しい回の追加 |
| `docs/notes/video-mtsuku.md` | 「Mつく」の一覧 `/mtsuku/`・各話（帰り道と同じ形、#570） |
| `docs/notes/video-study.md` | 「女流勉強会」の一覧 `/study/`・各話（帰り道・Mつくと同じ形、#575。2026-12-23 に公開、#576） |
| `docs/notes/video-exam.md` | 「プロテスト」の一覧 `/exam/`・各話（女流勉強会と同じ形、#613） |
| `docs/notes/video-yakuman.md` | 番組「役満」の一覧 `/yakuman/`（未公開、公開は #823）と、元データのシート・毎朝の追記（#799） |
| `docs/notes/site-findings.md` | 現行サイトの実測値（パフォーマンス・画像ドメイン・SEO・配色） |
| `docs/notes/perf-baseline.md` | 全体の直し（#734）の前の基準の計測（2026-12-09。ページの型ごとの重さ・Bootstrap の使われ方・style.css の内訳・一覧の1件あたりの内訳）と、同じ測り方のスクリプト（`scripts/perf_baseline/`）の動かし方。Bootstrap を外す・キャッシュ・重い入口の段の前後で読む |
| `docs/notes/design.md` | 見た目の既決の値（色・文字・寸法・部品・濃色の例外）。ページや部品を作る・直す前。チャット側の決め方（比較ページ・見本・コントラスト比） |
| `docs/notes/a11y-manual-check.md` | アクセシビリティの実機確認（#186） |
| `docs/notes/mj-lead.md` | 表・グラフのあるページの説明文（`.mj-lead`、#312） |
| `docs/notes/saikyo-page-design.md` | 最強戦（`saikyo/`）と選手写真の更新 |
| `docs/notes/abema-book.md` | ABEMA ブック（最強戦の卓ごとの ABEMA の回、#425）。サムネイル・「▶ 再生」の元データを直す・確かめる前 |
| `docs/notes/research-candidates.md` | Claude API の Web 検索で出典付きの候補を作る（R_候補、名前かな #628 など）。種別を足す・試し実行の前 |
| `docs/notes/title-pages.md` | タイトル戦の新構成（`title/`、#222） |
| `docs/notes/houou-race.md` | 順位変動（`houou/race/`・`ouka/race/`・`jwrc/race/` の土台、#507） |
| `docs/notes/houou-top.md` | 鳳凰戦の新ページ `houou/` の仕様（トップ＋検索・ランキング・リーグ推移・順位変動、#518） |
| `docs/notes/houou-forecast-eval.md` | 鳳凰戦の昇降級予測（Q2）の当たり具合と限界（Brier・較正・時点・層、1節の点の分布）。予測の精度を聞かれたとき・モデルを変える前 |
| `docs/notes/log-page.md` | 「ログ」のページ `log/` の仕様（検索の候補とタグ・現在地から探す〈駅の点で〉・カテゴリの行・過去メシの外し方・帰属の表記、#639・#640。旧 `resource_logs.html` は 301） |
| `docs/notes/ouka-top.md` | 女流桜花の新ページ `ouka/` の houou/ との違い（#519・#591） |
| `docs/notes/pro-pages.md` | 連盟プロの新ページ `pro/`（トップ・選手の個別ページ、#219・#641） |
| `docs/notes/pros-redirect-worker.md` | 旧 `jpml_pros.html` を pro/ へ 301 する Worker `mj-pros-redirect`（ルートだけで動く、#641） |
| `docs/notes/ryoei-world.md` | 「良栄」のトップ `r/` の一覧と「記憶の中を歩く空間」（Three.js・音・場面の足し方、#657。公開は #656） |
| `docs/notes/top-page.md` | サイトのトップ `index.html`（#101。2026-12-09 に `top/` から切り替え） |
| `docs/notes/updates-feed.md` | 更新情報（「R_更新情報」への書き足し・手で書く行・`top/updates.json`、#748） |
| `docs/notes/jwrc-top.md` | WRC リーグの新ページ `jwrc/` の houou/・ouka/ との違い（#594・#599） |
| `docs/notes/wrcr-top.md` | WRC-R リーグの新ページ `wrcr/` の jwrc/ との違い（#366・#611） |
| `docs/notes/jpml-top.md` | JPMLリーグの成績ページ `jpml/` の jwrc/ との違い（未公開、#787・#788） |
| `docs/notes/league-term-update.md` | WRC・WRC-R・JPMLリーグの期の成績を反映するとき（公式の成績表から本番の確かめまでの順番・シートの検算・差分の見方、#365） |
| `docs/notes/league-pages-compare.md` | houou/・ouka/・jwrc/・wrcr/ の大会の差（意図した差と、公開でそろえる差）。大会の設定や共通の部品を変える前 |
| `docs/notes/ask-worker.md` | データ・コンシェルジュの Worker（`mj-ask`、#542） |
| `docs/notes/hit-worker.md` | 自ドメインの計測（Worker `mj-hit`・送信の部品 `assets/hit.js`、#550）と平野さんの手作業 |
| `docs/notes/live-page-design.md` | 放送対局ページ（`live/`、#346）。掲載範囲の拡大は「3-5」 |
| `docs/notes/birthday-calendar.md` | 誕生日カレンダーの同期（#379） |
| `docs/notes/yotei-sheet.md` | 連盟の予定表の取り込みと放送対局の公開カレンダーへの同期（#448） |
| `docs/notes/live-channel-write.md` | /live の3層（【1】【2】【3】）の書き込み・毎日の取り込み・平野さんの入力の手順（#438）。チャット側が /live の指示を書く前 |
| `docs/notes/sns-book.md` | SNS ブック（選手の SNS の ID・画像の URL、#514）。ID の直し・写真の検知 |
| `docs/notes/log-stations.md` | 「ログ」の駅の一覧（国土数値情報、#367・#639）。取り直し・駅の決め方・出典の表記 |
| `docs/notes/books-freeze.md` | 書籍ページ（books/）の凍結と廃止の記録（#429） |
| `docs/notes/books-calendar.md` | 「書籍」シートの発売日の「mj_書籍」カレンダーへの同期（run-daily のジョブ books、#692） |
| `docs/notes/books-covers.md` | 楽天ブックスの書影とリンク（pro/・top/ の書籍・CD の面）の仕組み・規約・保存期限 |
| `docs/notes/decisions-2026-09-13-review.md` | #219〜#289 の重複・統合の判断 |
| `docs/notes/handover-archive-2026.md` | 過去の事故・経緯（作業の前提にはしない） |
| `docs/notes/security.md` | セキュリティ点検の観点・道具・手順（結果は #598・#619〈ともに closed〉） |
| `docs/notes/sheets-reader.md` | スプレッドシートを非公開にするための読み取り用サービスアカウントの用意（#557） |
| `docs/notes/sheet-instructions.md` | チャット側がスプレッドシートを読み書きする指示・平野さんにシートの手作業を頼む場面 |
