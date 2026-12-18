# CHAT-1215-SRV-63

- 着手日時: 2026-12-16
- 対象issue: 未定（同じ論点の issue を検索して決める）
- ブランチ: work/1215-srv（マージ済みだったので origin/cloudflare まで fast-forward で進めて使った）
- 着手時HEAD: ac9e1c073a

## 指示

【Claude作成】Claude Code 向け指示：誕生日のケーキの印と、今日の放送対局の輪を、丸い写真に付ける作り方を調べて案をまとめる（調べるだけ）
Chat-Ref: CHAT-1215-SRV-63
マージ: ドキュメントのみ（ログ・決定）なので cloudflare へ入れてよい
作業ブランチ: クラウドセッションで実行する。work/1215-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
貼る時機: CHAT-1215-SRV-61 の最終報告の後（同じ作業ブランチを使うため）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1215-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

サイト内の選手の丸い写真に、2つの印を付ける。今日（日本時間）が誕生日の選手には写真の右上に小さなケーキ、今日の放送対局に出る選手には写真の外周に輪。作る前に、写真がどこにどう出ているか・どの選手かを見分けられるか・データをどう渡すかを実物で調べ、作り方の案と、平野さんに伺う範囲の選択肢（手間つき）を出す。この指示ではページのコードは変えない。

（CHAT-1215-SRV-62 は貼らずに取りやめ、この指示で置き換えた。番号は欠番）

### 決定（2026-12-15、平野さん。「Duolingo の知見からの改善案」のチャットと SRV のチャット）

- ケーキ（案15）: 今日（日本時間）が誕生日の選手の丸い写真に、サイト内のどのページでも印を付ける。形は写真の右上に小さなケーキの線画を重ねる（案F）。背景は透過（案b）: 丸い地は付けず、線画に面の色の細い縁取りを付けて、写真の右上に少しはみ出して重ねる。名前の横（案E）・個別ページに1行（案G）・そのまま重ねる（案a）・丸の外の角（案c）は採らない。サイトのトップの誕生日の面には付けない（全員が誕生日なので意味が無い）
- ケーキの線の色: 明暗で変える（案B）。明るい配色は濃い金 `#8a5a00`、暗い配色は金 `#f2c230`（どちらも docs/notes/design.md の色。白の上の `#f2c230` は差が小さく細い線がかすむため）。縁取りは面の色（明 `#ffffff`／暗 `#1c1c1e`）。線の太さの標準 2・絵文字でなく線画
- 輪（案R1）: 丸い写真の輪を「押すと中身がある」の合図にする。意味は1つだけ「今日の放送対局に出る選手」。基準は「今日」（案A。「いま放送中」・開始時刻の札は採らない）。輪に札・アイコンは付けない（輪のみ）
- 輪の対象: 放送対局と最強戦の卓（案B。どちらも対局の中継を見られるもの）。道場部ゲストは含めない
- ケーキと輪は同じ写真に同時に付くことがある（位置が別なので重ならない見込み）
- 担当: ケーキ・輪・404 の工夫（別の指示）はどれも SRV が受け持つ（案A）。ほかの系列の受け持ちのファイル（元データの `pro/plans.json` は PRP、トップの写真の行は TOP、検索の部品 `assets/suggest.js` は SUG、ナビは TOP）を変えるときは、差分を伝言で見てもらってから入れる

### 前提（チャット側。平野さんの決定ではない）

- 平野さんに見せた形: ケーキは 16px ほどの線画（40px の写真のとき）。輪は写真の外に面の色のすき間 2px、その外に 2px の輪。輪の色は未決定（サイトで輪にしか使わない色がよい、と平野さんに伝えてある）
- 調べること（実物で。推測で埋めない）
  1. 丸い写真が出る箇所の一覧（全件）: ページ（系統）・大きさ（32・40・72px ほか）・HTML に生成されるか JS が作るか（`assets/photo.js` ほか）・その写真がどの選手かを見分ける手がかり（slug・`data-*`・pro/ の個別ページへのリンク など）・写真が行全体のリンクの中にあるか、写真だけで並ぶか。手がかりが無い箇所は、足すのに何を変えるか
  2. ケーキのデータ: `top/birthdays.json` の大きさと中身。全ページで読むと重いなら、毎朝の再生成で小さなファイル（例: 前後の日を含む数日分の slug）を作る案。日付は日本時間で、再生成の時刻から0時までの間も正しく出る形。キャッシュの設定（`_headers`）との兼ね合い
  3. 輪のデータ: `pro/plans.json` の今日の行に、放送対局・最強戦の卓・道場部ゲストがどう入っているか（見分けられるか）。「今日」の判定は docs/notes/pro-pages.md・top-page.md の基準（`isPastPlan()` と同じ）にそろえる。ケーキと同じ小さなファイルにまとめられるか
  4. 印を付ける共通の処理: どのスクリプトに置くか（全ページで読む共通の JS があるか）、JS が後から作る写真（検索の候補・AI 検索のカード など）にも付けられるか
  5. 輪を押したときの動き: 一覧の行は「行全体が1つのリンク」（docs/notes/design.md の選手の部品）なので、行の中の写真だけ別の動きにはできない。写真だけで並ぶ箇所では中身（選手名・「今日 19:00 · 番組名」・「視聴する」「カレンダーに入れる」・「選手のページを見る」）を開き、行の中では輪は合図だけにして行き先を個別ページの「今後の予定」にする、という分け方が実物で成り立つか。箇所ごとに表に書く
  6. 読み上げ: 写真の代替テキスト（または名前）に「今日が誕生日」「今日 放送対局に出演」を足す形
  7. 詰まった並び（顔写真の横並び・32px の候補 など）で、ケーキのはみ出しと輪の外周が隣と重ならないか。重なる箇所は案を出す
  8. トップの誕生日の面の写真にケーキを付けない方法
  9. 輪の色の候補: design.md の色のうち、サイトでほかに輪・枠として使っていない色を2〜3挙げ、明暗それぞれで面・ページの地との比を測る
- 輪を付ける範囲は平野さんに伺う。選択肢の例: 全ページ／サイトのトップと連盟プロ（pro/）の一覧と個別ページだけ／トップだけ。それぞれの手間（変えるファイル・ページの数・ほかの系列の受け持ちに触れるか）を書く。ケーキはどのページでもの決定なので、範囲の選択肢は輪だけ
- 同じ論点の issue（誕生日・ケーキ・輪・放送対局の合図・Duolingo の案15）を検索する。あればそこに、無ければ起票して（ケーキと輪で1つでよい）、この調べの結果をコメントする
- 図の確かめ: 案の見た目を、代表の2〜3ページ（40px の行・72px の名前の面・詰まった並び）で、明暗×390 の画面にしてログに付けられるなら付ける（本番のコードは変えず、確かめ用の一時の変更で撮る。コミットしない）

## 手順

1. 作業ブランチを用意する。同じ論点の issue を検索する。
2. 前提の1〜9を調べ、表（丸い写真の一覧は全件）と案をログに書く。決定を docs/decisions の分野のファイル（誕生日・pro/ の決定のあるファイル。無ければ site-review.md）に `## 2026-12-15（CHAT-1215-SRV-63）` の節で書く。
3. `## 報告` の「判断が必要なこと」に、輪を付ける範囲（手間つき）・輪の色・行の中の写真の輪の動き・データの渡し方・共通の処理の置き場所・手がかりの無い箇所の扱いを、それぞれ選択肢と推奨つきで書いて止まる。issue にコメントする。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- 調べで、ログ・決定のファイル・issue のほかを変える必要が出た（変えずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（丸い写真の一覧の全件、案、起票かコメントした issue の番号を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-SRV-63.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミットは無かった（`git log --all --grep=CHAT-1215-SRV-63` は 0 件）
- `## 指示` の末尾の行は、指示文の最後の行と一致している
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無い
- work/1215-srv はリモートにあり、マージ済み（origin/cloudflare の祖先）。ローカルも祖先だったので `git merge --ff-only origin/cloudflare` で進めた
- 同じ論点の issue: REST の `search/issues` で「誕生日」「ケーキ」「放送対局」「Duolingo」「輪 写真」「案15」「birthday」を、クローズ済みも含めて探した。ケーキ・輪・顔写真の印を扱う issue は無かった（当たったのは #770〈/start/〉・#641〈pro/ の公開〉・#379〈誕生日のカレンダー、閉〉など、別の主題）。このため起票する
- 未マージの work/ ブランチ: ログと決定のほかを持つ 11 本の件名とログを見た。ケーキ・輪を扱うものは無かった（work/1215-prp の PRP-184 はカレンダーの帯の知らせ）

### 調べ1: 丸い写真が出る箇所（全件、32 箇所）

- 調べ方: 全 CSS の `border-radius: 50%`、生成済み HTML の写真・頭文字のクラス、写真のクラスを作るコード（scripts/・assets/・workers/）を読んだ
  - 一覧は、新しい文脈のサブエージェント（general-purpose、読むだけ）に洗い出させ、主な主張を生成物で確かめた（pro/ の行の `data-slug`・`data-birthday`、トップの誕生日の顔の href、ランキングの行に slug が無いこと、saikyo/vs/ のペアの間 4px）
- 外したもの: 四角い写真（`.mj-saikyo-photo`・`.mj-title-holder-photo`・log/ の店の写真）、写真ではない丸（順位の丸・色の点・44px のボタン）、r/ の `.ryoei-photo`（サイト主の写真で選手の部品ではない）
- 頭の1字の丸: 写真が読めないと、JS が `<img>` を同じクラスの `<span class="… is-initial">` に差し替える（league.js・saikyo.js・title.js・pro.js・top.js・top_ask.js・calendar.js）。印は差し替えの後にも付く形にする
- `<img>` には `::before`・`::after` が付かないので、ケーキは写真を包む要素か、隣の別の要素に置く

凡例: 手がかりの「slug」は pro/<slug>/ の slug が DOM にあること。「名前」は名前だけ（名前 → slug の引き当てが要る）。✂ は祖先に overflow: hidden / clip がある

| # | ページ・箇所 | px | 作る側 | 手がかり | リンク | 空き・重なり |
|---|---|---|---|---|---|---|
| 1 | wayhome/・mtsuku/ の一覧・各話（選手名の右の写真） | 1em（28〜48） | HTML（scripts/lib/wayhome.py `build_player_links_html`） | slug（href `/pro/<slug>/`）。個別ページの無い人は X の URL だけ | 写真だけがリンク | 名前まで 8px。hover・focus で既に 2px の白い輪（style.css の `.mj-video-player-link`）があり、放送の輪と形が重なる |
| 2 | saikyo/<年度>/ の勝ち上がり者の行 | 40 | HTML（generate_saikyo_pages.py `build_avatar_html`・`build_row_html`） | 名前（href `../players/?name=`） | 行全体 | 上下 8px。✂ だが届かない |
| 3 | saikyo/<年度>/<対局>.html の卓の選手の行 | 40 | HTML（同 `build_table_section`） | 名前 | 行全体 | #2 と同じ |
| 4 | saikyo/years/ の歴代最強位の行 | 40 | HTML（同 `build_champion_rows`） | 名前の文字だけ（href は年度のページ） | 行全体 | #2 と同じ |
| 5 | saikyo/vs/ のペアの行（写真2枚の横並び） | 40×2 | HTML（同 `build_pair_avatars`・`build_vs_row`） | 名前（href `./?name=A,B`） | 行全体 | **2枚の間 4px**。左の写真のケーキが右の写真に掛かり、輪どうしが触れる（下の画面） |
| 6 | saikyo/vs/ の検索候補 | 40 | JS（assets/saikyo.js `buildAvatar`・`drawHit`） | 名前（`data-suggest-key`）。データには slug あり | 行（option） | 上下 8px。✂ |
| 7 | saikyo/vs/ の選んだ選手のカード | 40 | JS（saikyo.js `fillCard`） | 名前 | なし | padding 12px 8px |
| 8 | saikyo/vs/ の対局の記録の行 | 40 | JS（saikyo.js `resultRow`） | 名前 | なし | 上下 8px。✂ |
| 9 | saikyo/players/ の名前の面 | 72 | JS（saikyo.js `renderPlayer`） | slug（個別ページのある人は写真が `/pro/<slug>/` へのリンク） | 写真だけがリンク | padding 10px 16px |
| 10 | saikyo/players/ の対戦成績の行 | 40 | JS（saikyo.js、`.mj-houou-avatar`） | 名前（href `../vs/?name=`）。データには slug あり | 行全体 | 上 8px。✂ |
| 11 | saikyo/players/ の候補・最近見た選手 | 32 | JS（saikyo.js `drawRow`） | 名前（`data-suggest-key`） | 行（option） | 上 6px で、親 `.mj-houou-suggest` が overflow: hidden。最上段ではケーキの 6px が切れ目に届く |
| 12 | houou・jwrc・ouka・wrcr/players/ の名前の面 | 72 | JS（assets/league.js `playerPhoto`・`photoLink`） | slug（あれば写真が `/pro/<slug>/` へのリンク） | 写真だけがリンク | #9 と同じ |
| 13 | 同上の players/・pro/ のトップ・houou/forecast/ の候補・最近見た選手 | 32 | JS（league.js `draw`） | 名前（`data-suggest-key`。データの slug は pro/ の索引のときだけ） | 行（option） | #11 と同じ |
| 14 | houou・jwrc・ouka・wrcr・saikyo の ranking/<部門>/ の行 | 40 | HTML（generate_houou_pages.py `avatar_html`・`ranking_row_html`） | 名前（`tr[data-href]` は players/ へ） | 行全体（`tr[data-href]`）＋名前のリンク | 上 8px。✂ だが届かない |
| 15 | houou・jwrc・ouka・wrcr/race/ の順位変動の名前チップ | 28 | JS（assets/league_race.js `build`、写真は背景画像） | slug（あれば href `/pro/<slug>/`） | チップだけがリンク | **上下 3px**。表は clip で、最上・最下の行で切れ、ほかの行も隣の行の地に隠れうる。hover で既に 2px の輪 |
| 16 | houou/forecast/ の昇降級予測の名前チップ | 28 | JS（assets/houou_forecast.js `nameCell`） | slug（あれば `a.mj-fc-who` の href） | チップと名前で1つのリンク（`::after` で行全体） | **上下 約3px**。表は clip。#15 と同じ |
| 17 | title/<大会>/ の歴代優勝者の行 | 40 | HTML（generate_title_pages.py `row_avatar_html`・`row_html`） | 名前（href は期のページ） | 行全体 | #2 と同じ |
| 18 | title/<大会>/<期>.html の決勝メンバーの行 | 40 | HTML（同 `member_link`・`member_holder`） | slug（個別ページのある人は href `/pro/<slug>/`、950 件）。無い人は X（187 件）かリンクなし | 行全体 | #2 と同じ |
| 19 | title/ の検索結果の行（開閉ボタン） | 40 | JS（assets/title.js `buildAvatar`・`buildPlayer`） | 名前（title/search.json に slug が無い） | 行全体がボタン | padding 8px 16px。✂ |
| 20 | title/ の最近見た選手 | 32 | JS（title.js `recentPhoto`・`drawRecent`） | 名前（`data-suggest-key`） | 行（option） | #11 と同じ |
| 21 | pro/ のトップの在籍者の表の行 | 40 | HTML（generate_pro_pages.py `top_row`・`photo_html`） | slug（`tr[data-slug]`。`data-birthday="MM-DD"` もある） | 行全体（`::after`） | 上 6px で、ケーキが行の上の線に届く。表は ✂（外枠からは遠い） |
| 22 | pro/ の最近見た選手のチップ | 28 | JS（assets/pro.js `showRecent`） | slug（href `<slug>/`） | チップ（写真＋名前）がリンク | 上下 8px、チップの間 6px。✂（横スクロール） |
| 23 | pro/<slug>/ の名前の面 | 72 | HTML（generate_pro_pages.py `face_html`） | ページの slug（同じページの `data-fav-slug`）。写真に属性は無い | なし | padding 12px 16px |
| 24 | pro/compare/ の2人のカード | 40 | JS（pro.js `drawSide`） | slug（href `../<slug>/`） | 写真＋名前がリンク | #7 と同じ |
| 25 | pro/compare/ の候補 | 32 | JS（pro.js `drawOption`） | slug（`data-suggest-key`） | 行（option） | #11 と同じ |
| 26 | サイトのトップの「誕生日」の顔の並び | 40 | HTML（generate_top_page.py `birthday_face`・`birthday_panel`） | slug（href `/pro/<slug>/`）。親に `data-day` | 1人ずつ（写真＋名前） | 隣の写真まで 16px |
| 27 | サイトのトップの「道場部ゲスト」の行 | 40 | HTML（generate_top_page.py `person_row`・`dojo_panel`） | slug（href） | 行全体 | padding 10px 16px |
| 28 | サイトのトップの「今日は何の日？」の紹介の行 | 40 | HTML（同 `introduce_row`） | slug（href） | 行全体 | #27 と同じ |
| 29 | サイトのトップの「お気に入りの予定」の行 | 40 | JS（assets/top.js `favoritePhoto`・`favoriteRow`） | DOM に無い（href は予定の行き先。誕生日の行だけ `/pro/<slug>/`）。データの row.slug にはある | 行全体（href の無い予定は div） | #27 と同じ |
| 30 | calendar/ の選手の行（候補・お気に入り） | 32 | JS（assets/calendar.js `photoEl`・`row`） | DOM に無い（aria-label に名前）。データの player.slug にはある | 行全体がボタン | padding 10px 16px |
| 31 | 共通ナビの AI 検索（全ページ）の答えの選手のカード | 40 | JS（assets/top_ask.js `playerCard`） | slug（在籍者は href `/pro/<slug>/`）か名前（href `…/players/?name=`） | カード全体 | padding 10px 16px |
| 32 | 共通ナビの AI 検索の入力中の候補 | 32 | JS（top_ask.js `suggestRow`） | slug（`data-suggest-key`） | 行（option） | #11 と同じ |

- 内訳: HTML に生成 13（#1〜5・14・17・18・21・23・26〜28）、JS が作る 19
- slug が DOM にある: #1（個別ページのある人）・9・12・15・16・18（同）・21〜28（#23 はページの slug）・31（在籍者）・32、#25 も slug。計 15 箇所ほど
- 手がかりが無い・名前だけ: #2〜8・10・11・13・14・17・19・20、DOM に無くデータにだけある #29・30
  - 足すときの材料: 生成の側は `scripts/lib/pro_search.load_slugs()`（{名前: slug}、pro/search.json 由来）。generate_title_pages.py・generate_saikyo_pages.py は既に読み、generate_houou_pages.py も `add_pro_slugs` で使う。これを写真を作る関数に渡して `data-slug` を出す
  - JS の側は、データの slug を写真の要素に写すだけ（saikyo.js・league.js・top.js・calendar.js）。title.js は title/search.json に slug を足す生成の直しも要る
  - 同姓同名は名前 → slug が1人にまとまる（pro_search の注記）。名前で引くと別人に印が付くことがある

### 調べ2: ケーキのデータ

- top/birthdays.json: 113,279 バイト（gzip 38,866）。1,071 行 `[slug, 名前, "MM-DD", X の画像]`。pro/ の個別ページのある在籍者だけ（generate_top_page.py `birthday_index`）。1日の最多 8 人
- 全ページで読むには重い（今の共通ナビ navbar.js は 158 行）。毎朝の再生成で小さなファイルを作る案:
  - 中身: 昨日〜3日後の4日分の誕生日を `MM-DD → [slug]` で、放送対局は今日・明日の `YYYY-MM-DD → [slug]`。12-16 の実データで 568 バイト（gzip 341）
  - 前後の日を持つのは、読む側が端末の時計から日本時間の今日を出す（assets/top.js `jstToday()` と同じ）ため。生成（毎朝 04:00 JST の run-daily）から次の生成までの間・0時をまたいだ後・生成が1日失敗した日も、今日のキーを引ける
- キャッシュ: `_headers` に .json の規則は無く、既定の `public, max-age=0, must-revalidate`＋ETag（本番の top/birthdays.json・pro/plans.json で今日確かめた。docs/notes/cloudflare.md の表と同じ）。毎回の再検証で、変わらなければ 304。新しい規則は要らない

### 調べ3: 輪のデータ

- pro/plans.json: 25,838 バイト（gzip 3,234）、125 行 `{slug, name, date, kind, role, title, href}`。日付の近い順
- 種別（generate_pro_pages.py の `KIND_LIVE, KIND_SAIKYO, KIND_DOJO = "放送", "最強戦", "道場部"`）で見分けられる
  - 放送: 公開カレンダーの枠の対局者・実況・解説（`live_plans()`。対局者は role が空、実況・解説は role に入る）。今の 125 行のうち 放送の対局者 82・実況 15・解説 18
  - 最強戦: saikyo/players/ のデータの、順位も結果も無い今日以降の卓（`saikyo_plans()`）。今は 0 行（今後の卓が無い）
  - 道場部: 10 行。`kind` で外せる
  - **実況・解説も「放送」に入る**。輪を対局者だけにするか（role が空の行だけ）は決定に書かれていないので、判断に回す
- 「今日」: 予定の日付は日本時間の `YYYY-MM-DD`（時刻つきは `…THH:MM`）。assets/pro.js の `isPastPlan(date, today)` は `date < today`、今日は `jstDay()`（日本時間）。輪は「日付の先頭 10 字 == 日本時間の今日」でそろえられる
- ケーキと同じ小さなファイルにまとめられる（上の 568 バイトの見積もりは両方を入れた形）。作る場所は pro/plans.json と top/birthdays.json の両方を読める生成（pro/ と top/ の生成の後）

### 調べ4: 印を付ける共通の処理

- 全ページで読む JS は navbar.js だけ（公開の HTML 3,817 ファイルのすべてが読む）。navbar.js は assets/nav.js を `createElement('script')` で後から読み込む
- 置き場所の案:
  - A: 新しい assets/marks.js を作り、navbar.js が nav.js と同じ形で読み込む（navbar.js に数行。navbar.js・nav.js は TOP の受け持ちなので、差分を伝言で見てもらう）
  - B: nav.js の中に書く（TOP のファイルに処理ごと入る）
  - C: 各ページの生成に `<script>` を足す（生成スクリプトが多く、受け持ちが散らばる）
- JS が後から作る写真（検索の候補・AI 検索のカード・頭文字への差し替え）: 共通の処理が `MutationObserver` で写真のクラスの要素が足されるのを見て、印を付け直す形なら、各ページの JS（SUG・TOP・PRP の受け持ち）を変えずに付けられる。代わりに各 JS から共通の関数を呼ぶ形は、受け持ちの外のファイルを多く変える

### 調べ5: 輪を押したときの動き

- 「写真だけで並ぶ・写真だけが押せる」箇所は少ない: #1・9・12（写真が個別ページへのリンク）、#15・16（チップのリンク）、#23（リンクなし、自分のページの面）、#26（写真＋名前のリンク）
- 行の中（#2〜4・10・14・17・18・21・27・28・29・31 など）は行全体が1つのリンクかボタンで、写真だけ別の動きにはできない
- 「行の中では行き先を個別ページの今後の予定にする」は、多くの行で成り立たない。行の行き先が個別ページでない（ランキング → players/、title/ の歴代 → 期のページ、saikyo/ → 最強戦の個人成績、お気に入りの予定 → 予定の先）ため、行き先を変えるとその行の意味が変わる
- 成り立つ分け方の案:
  - 行の中・候補の中: 輪は合図だけ。行き先は今のまま
  - #23（個別ページの面）: 写真を押すと同じページの「今後の予定」へ移る（リンクを足すだけ。中身の窓は要らない）
  - #1・9・12（写真が個別ページへのリンク）: 行き先を個別ページの「今後の予定」（`/pro/<slug>/#…`）にする。中身の窓（選手名・時刻・番組名・視聴する・カレンダー）を開く形は、新しい部品（窓）が要り、窓の外の箇所と動きがそろわない
  - 中身の窓は、作るなら #23・#26 から（判断に回す）

### 調べ6: 読み上げ

- どの箇所も写真の `alt` は空で、名前は隣の文字にある（generate_pro_pages.py `photo_html`・top.js・pro.js・top_ask.js の `img.alt = ''`）。#1 だけ alt に「〇〇さんの連盟プロのページ」
- alt に足すと、空の alt を読まない今の作りと食い違う。代わりに、写真を含むリンク（または行）の末尾に見えない文字（`visually-hidden`）で「、今日が誕生日」「、今日 放送対局に出演」を足す形がよい（名前の後に読まれる）。リンクの無い箇所（#7・8・23）は写真の隣に置く

### 調べ7: 詰まった並び

- 重なる・切れる箇所: #5（ペアの間 4px）、#15・16（上下 3px、表が clip）、#11・13・20・25・32 の 32px の候補（上 6px、親が overflow: hidden で、最上段のケーキがちょうど切れ目）、#21（ケーキが行の上の線に届く）
- 案:
  - #5: 印の付いたペアだけ間を 12px にする、またはペアの写真には輪だけにし、ケーキは付けない
  - #15・16（28px のチップ）: ケーキを付けない（輪だけ、または輪も付けない）。チップは行の高さが詰まっていて、はみ出しの場所が無い
  - 32px の候補: ケーキを写真の中に寄せる（はみ出し 6px → 3px）か、候補ではケーキを付けない
  - #1: 既にある hover の白い輪と放送の輪が同じ形になる。放送の輪の外側に hover の輪を出すか、hover の輪を変える

### 調べ8: トップの誕生日の面にケーキを付けない

- 誕生日の面は `nav[data-top-birthdays]`（generate_top_page.py `birthday_panel`）。共通の処理が `[data-top-birthdays]` の中の写真を除けばよい（生成の変更は要らない）
- お気に入りの予定（#29）の誕生日の行も、行そのものが誕生日の知らせなので同じく除く案がある（判断に回す）

### 調べ9: 輪の色の候補

design.md の色のうち、style.css で枠・輪（border・outline・box-shadow）に使っていないもの。比は面（明 `#ffffff`・暗 `#1c1c1e`）・ページの地（明 `#f2f2f7`・暗 `#000000`）に対して測った（WCAG 2 の式）。図形の下限は 3:1

| 案 | 色 | 明: 面／地 | 暗: 面／地 | 今の使い方 |
|---|---|---|---|---|
| 赤 | `#c62828`（明暗とも） | 5.62／5.04 | 3.03／3.74 | pro/compare/ の勝敗の横棒の右の色（`--mj-vs-right`）だけ |
| 朱 | `#c2410c`（明暗とも） | 5.18／4.64 | 3.29／4.06 | houou/ の昇級のピル・帯（`--mj-n-up`）。houou/ の中で「昇級」と取り違える恐れ |
| 朱・淡い橙 | 明 `#c2410c`／暗 `#fdba74` | 5.18／4.64 | 10.09／12.45 | 暗の `#fdba74` は通算のグラフのベストのラベル（`--mj-n-best`） |

- ケーキの金（`#8a5a00`・`#f2c230`）、紺（フォーカスの枠 `#14459b`・`#8ab4f8`）、降級の青（`#1c6fc4`）は、ケーキ・フォーカスの枠・降級と紛れるので外した
- 赤は暗い配色で 3.03:1 と下限に近い（下の画面の暗い配色で見え方を確かめられる）

### 図の確かめ（一時の変更、コミットしない）

- リポジトリを手元で配信し、Playwright で 390px・明暗の画面に、一時の CSS と JS で印を足して撮った（ケーキは 40% の大きさの線画、右上へ 6px はみ出し、縁取りは面の色の drop-shadow。輪は `box-shadow: 0 0 0 2px <面>, 0 0 0 4px #c62828`）
- 画面はログの添付（docs/logs/CHAT-1215-SRV-63/）
  - pro-top-*.png: pro/ のトップの 40px の行（1行目は両方、2行目はケーキ、3行目は輪）
  - pro-face-*.png: pro/<slug>/ の 72px の名前の面（両方）
  - saikyo-vs-*.png: saikyo/vs/ のペアの行（詰まった並び）
- 見えたこと
  - 40px・72px では、ケーキと輪が同じ写真に付いても重ならない
  - saikyo/vs/ のペアでは、左の写真のケーキが右の写真の輪に掛かり、2枚の輪が触れる（調べ7 の #5）
  - 暗い配色の赤の輪は、明るい配色より沈んで見える

## 報告

- 状態: 判断待ち / 続き: CHAT-1218-SRV-65
- ブランチ: work/1215-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-SRV-63.md
- 比較URL: https://github.com/retroeater/mj/compare/ac9e1c073a...work/1215-srv
- 確認用URL: なし（ページのコードは変えていない。案の見た目はログの添付の画面）
- マージ: ログ・決定・添付の画面だけを cloudflare へ入れた（ドキュメントのみ）
- issue: #775（起票。調べの結果と判断が要ることをコメント、issuecomment-7764277844）
- 判断が必要なこと（推奨は先頭。#775 のコメントと同じ）:
  1. 輪を付ける範囲。ケーキが全ページの決定なので、slug の手がかりを全箇所に足す手間はケーキの側で掛かり、輪を広げる手間はほぼ増えない
     - A（推奨）: ケーキと同じ全ページ。ただし 28px のチップ（順位変動・昇降級予測）は外す。足す手間は輪の CSS だけ
     - B: サイトのトップと pro/（一覧・個別・compare）と共通ナビの AI 検索だけ。slug が既に DOM にある箇所なので、輪の分は共通の処理の範囲の指定だけ
     - C: サイトのトップだけ
  2. 輪の色（比は 明: 面／地、暗: 面／地。図形の下限は 3:1）
     - A（推奨）: 赤 `#c62828`（明暗とも）。明 5.62／5.04、暗 3.03／3.74。今は pro/compare/ の勝敗の横棒だけで使い、枠・輪には使っていない。暗い配色では下限に近く、沈んで見える
     - B: 朱 `#c2410c`（明暗とも）。明 5.18／4.64、暗 3.29／4.06。houou/ の昇級の色なので、houou/ で取り違える恐れがある
     - C: 明は朱 `#c2410c`、暗は淡い橙 `#fdba74`。暗 10.09／12.45 でよく見える。`#fdba74` は houou/ の通算のグラフのベストのラベルの色
  3. 輪の対象に実況・解説を入れるか
     - A（推奨）: 対局者だけ（plans.json の role が空の行と最強戦の卓）
     - B: 実況・解説も入れる
  4. 輪のある写真を押したときの動き
     - A（推奨）: 行・カード・候補の中では合図だけ（行き先は今のまま）。写真だけが個別ページへのリンクの箇所（帰り道・Mつくの選手、saikyo/players/・houou 系の players/ の名前の面）は、行き先を個別ページの「今後の予定」（`/pro/<slug>/#pro_plans`）にする。個別ページの名前の面の写真は、同じページの「今後の予定」へ移るリンクにする
     - B: A の箇所で、中身の窓（選手名・時刻・番組名・視聴する・カレンダー）を開く。新しい部品になり、窓の無い箇所と動きがそろわない
     - C: どこでも合図だけ
     - 行全体のリンクの行き先を「今後の予定」に変える形は、多くの行で成り立たない（ランキングは players/、title/ は期のページ、お気に入りの予定は予定の先へ行くため）
  5. データの渡し方
     - A（推奨）: 毎朝の pro/ の生成（今日の日付で毎朝作り直される）が、誕生日の前後4日分と放送対局の今日・明日の slug を小さな JSON に書く。読む側が端末の時計から日本時間の今日を出して引く（生成の後〜0時をまたいだ後も正しい）。キャッシュは .json の既定（毎回の再検証）のままでよい。pro/ の生成は PRP の受け持ちなので、差分を伝言で見てもらう
     - B: 新しい生成スクリプトにする（受け持ちは SRV。regenerate.py への登録が要る）
     - C: 全ページで top/birthdays.json と pro/plans.json をそのまま読む（約 42KB gzip。推奨しない）
  6. 共通の処理の置き場所
     - A（推奨）: 新しい assets/marks.js を、navbar.js が nav.js と同じ形で読み込む。`MutationObserver` で、JS が後から作る写真（候補・AI 検索のカード・頭文字への差し替え）にも付け直す。navbar.js は TOP の受け持ちなので数行の差分を伝言で見てもらう
     - B: assets/nav.js の中に書く（TOP のファイルに処理ごと入る）
     - C: 各ページの生成に `<script>` を足す（変えるファイルが多く、受け持ちが散らばる）
  7. slug の手がかりが無い箇所（saikyo/・ranking/・title/ の行、候補の名前の key など）の扱い
     - A（推奨）: 生成（`scripts/lib/pro_search.load_slugs()` を写真を作る関数に渡す）と JS（データの slug を写真の要素に写す）で `data-slug` を足す。title/search.json には slug を足す
     - B: 読む側で名前から slug を引く（名前の索引を全ページで読むことになり重い。同姓同名は別人に付く）
     - C: 手がかりの無い箇所には付けない（ケーキを全ページにする決定と食い違うので、決め直しになる）
  8. 詰まった並びの扱い
     - A（推奨）: saikyo/vs/ のペアは輪だけにし、ケーキは付けない。28px のチップはどちらも付けない。32px の候補はケーキを写真の内側へ寄せる（はみ出し 3px）。帰り道・Mつくの選手の写真に既にある hover・focus の 2px の白い輪は、放送の輪の外側に出す
     - B: 印の付いたペアだけ間を 12px に広げ、ケーキも付ける
  9. サイトのトップの「お気に入りの予定」の誕生日の行（行そのものが誕生日の知らせ）にケーキを付けるか
     - A（推奨）: 付けない（誕生日の面と同じ扱い）
     - B: 付ける
- 未確認の項目: 32 箇所のうち画面で確かめたのは3箇所（pro/ のトップの行・pro/<slug>/ の名前の面・saikyo/vs/ のペア）。ほかの箇所の重なりはコードの値（gap・padding・overflow）から読んだもので、画面では見ていない
- エラー: なし

丸い写真の一覧（32 箇所）は `## 経過` の「調べ1」の表にある。案は「調べ2」〜「調べ9」と上の判断の各項。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6abf9083）: https://github.com/retroeater/mj-logs/tree/main/guide/6abf9083

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e299f975.md
