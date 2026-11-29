# CHAT-1129-LVP-59

- 着手日時: 2026-11-29
- 対象issue: #362
- ブランチ: work/1129-lvp-tbl
- 着手時HEAD: 11554cda8

## 指示

【Claude作成】Claude Code 向け指示：A・B 卓を続けて配信した動画で、卓ごとのページ・行・カード・検索にその卓の対局者だけを出す（案(a) 概要欄で自動に分ける）。プレビューで止まる
Chat-Ref: CHAT-1129-LVP-59
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-lvp-tbl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1129-lvp-tbl を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1129-lvp-tbl origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1129-LVP-58 の調査（docs/logs/CHAT-1129-LVP-58.md、cloudflare にマージ済み）で、A・B 卓などを続けて配信した動画のうち42本・82ページで、卓のページに動画の8人が出ていると分かった。平野さんが案(a)を選んだので、/live の告知（#362）の前に、各卓のページ・行・カード・検索にその卓の対局者だけが出るようにする。案の中身・数え方・該当の動画は LVP-58 のログの「手順2」「手順3」を正とし、ここに写していない。

### 決定（2026-11-29、平野さん）
- 卓ごとの対局者は、LVP-58 の案(a)「概要欄で自動に分ける（生成のとき）」で出す。まとめ単位が同じ段階の複数の卓の動画は、層1の概要欄の卓の行（「Ａ卓：」の型）の名前と【3】の対局者を突き合わせ、そのページの卓の対局者だけを出す。分けられない動画（卓のラベルが無い・ラベルの卓とページの卓が合わない）は今の表示のまま。必要ならそのときだけ【3】で行を分けて上書きする（LV-30 の形）
- トップの検索（`?q=`）の当たり方も卓ごとにする（B 卓のページは A 卓の選手の名前で当たらない）
- docs/notes/live-channel-write.md「新しい候補に掲載（Y/N）を付ける手順」3.の書き方を、同じ文書の「【3】の扱い」に合わせて直す（止まるのはまとめ単位が重なるとき）
- できれば告知の前に入れる（作業量が多すぎるなら告知の後に回す）

### 前提（チャット側。平野さんの決定ではない）
- LVP-58 の見込み: 手間は中（`Page.people()` と読み込みに20〜40行とテスト）。8人が出ている42本はすべて正しく分けられる。概要欄と【3】の名前の食い違い（別名の表記・【3】での訂正）は11本あり、別名の解決と「行に無い【3】の名前を4人に満たない卓へ入れる」で扱う
- H（「〇〇の他の対局（N件）」と `data-players`、`?player=`）も、表示と同じ卓ごとの4人で数える（LVP-58 の表のとおり、選手とページの組が約328減る）
- 放送対局カレンダー（`live_calendar`）・title/ は【3】の行を読むだけで、この直しでは変えない（(b) を選んでいないので、カレンダーの件名の件は起きない）
- 卓だけの動画があってすでに4人が出ているページ（46本）は、表示が変わらないことを確かめる
- 本番の読み取りは数ページまで、UA に `mj-internal`。新しい依存は足さない

## 手順
1. 案(a)を作る（分け方・別名の解決・分けられないときの扱い・検索の語〈`search_text()` の `own_table`〉・H の数え方）。テスト（2卓・4卓、名前の食い違い、ラベル無し、ラベルの卓が合わない）を足してテストを通す。docs/notes/live-page-design.md の該当の節、docs/notes/live-channel-write.md の手順3.、docs/decisions/live.md（LVP-59 の決定）を直す
2. 全ページの dry run で差分を数え（変わるページが LVP-58 の82ページとそのトップ・期のページ・検索の行に収まるか、ほかに変わるページが無いか）、作業ブランチで live/ を生成する。プレビューで、若獅子戦11期 b16-a・b16-b、WRC 14期 b16-a・b16-b（【3】が B 卓から先の動画）、ほか1本の個別・期のページとトップの検索（A 卓の選手の名前で B 卓のページが出ないこと）、H の件数と「すべて見る」の件数が合うことを headless Chrome（375px と 1280px）で確かめ、表にする。平野さんに見てもらう URL をログの「確認用URL」に書く
3. #362 に進み具合をコメントする

## 止まる条件
- 他セッションの着手中コメントが #362 にあり、まだ終わっていない
- 手間が LVP-58 の見込み（中）を大きく超える（`Page.people()`・読み込み・検索の作りを変える量が100行を超えるなど）。案と見込みを書いて止まる（告知の後に回すかを平野さんが決める）
- 8人が出ている42本のうち、案(a)で正しく分けられないものが出た（LVP-58 では全部分けられた）
- dry run で、上の82ページとそのトップ・期のページ・検索の行のほかに変わるページがあり、理由が説明できない
- 未マージの work/ ブランチが今回の変更と同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の build_individual の近くは LVP-56 の前提のとおり止まる理由にしない）
- テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
- 生成物が `git diff --stat` で +10% を超えて大きくなる

## 完了条件
- プレビューの確かめが済んだら、判断待ちで止まる（マージしない）。マージは平野さんがプレビューを見た後に、別の指示で出す
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1129-LVP-59.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。work/1129-lvp-tbl はリモートに無く、origin/cloudflare から作った。#362 に他セッションの着手中なし（最後は LVP-58 の完了）。着手中コメントを書いた。未マージの work/ で live の生成・テスト・docs を変えるのは work/1101-prp-pub だけで、変えている所（写真カード・build_individual の近く・page_outputs の一部）は今回の `Page.people()`・`load_videos()`・`search_text()`・`build_video_card()` と重ならない。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- ガイド文の変更（live-channel-write.md の手順3.）は規則を足すのではなく、同じ文書の「【3】の扱い」との食い違いを直すもの。決定に書かれているので、「知見 → 選んだ層 → 理由」の表が無くても止まらずに進めた

### 手順1: 案(a) を作った（96e33e460、docs は 07257d022）

- 分け方: `split_videos_by_table()` は `load_videos()` の最後で動く。対象は、1行のまとめ単位が2つ以上で、どれも卓があり、ステージが1つの動画。層1は `live_candidate.load_latest_videos()`（後の行が正）で、対象の動画が初めて出たときに1度だけ読む。`split_table_players()` が概要欄の卓の行（`live_extract.TABLE_LABEL_RE`、NFKC で「Ａ卓：」が「A卓:」になる）から卓ごとの名前を取り、`NameBook.resolve` で現在名にして【3】の対局者と突き合わせる。結果は `Video.table_players`（まとめ単位の値 → 対局者）に入る
- 名前の食い違い: どの行にも無い【3】の名前（代走・表記の違い・未登録の別名）は、1卓の人数（4）に満たない卓へ前から入れる
- 分けないとき: ページの卓の行が概要欄に無い、空の卓が出る、名前が余る。この3つのどれかなら全員のまま（マスターズ 32・33期、鸞和戦4期 C・D など）
- 使う所: `Video.players_on(まとめ単位)` と `video_people()` を通す。`Page.people()`（見出しの写真カード・行と段のカード・`data-players`・H の `pages_by_player`）、`search_text()`（`own_table=False` の分と放送時点の名前の分の両方）、`build_video_card()` の名前
- 卓だけの動画が4人以上いるページの扱い（#682 まとめ D）はそのまま（並びも変わらない）
- `scripts/check_unused_names.py` の NAME_RESOLVERS に `generate_live_pages.split_table_players` を足した。名前を解決する関数は表に載せる決まり（test_name_resolvers が落ちた）。理由は「外す: 卓の割り当てだけでページに出さない。概要欄の名前は layer_names が読む」
- テスト（SplitTablePlayersTest、8本）: 2卓、【3】が B 卓から先、4卓、別名と代走、ラベル無し、ラベルの卓が違う、1卓分の名前だけ、ページ・検索・動画カードが卓の4人だけになること。テスト 2338件 OK
- 規模: generate_live_pages.py +60 −4 行（見込みの「中」の内）
- docs: live-page-design.md（「1本が複数の卓に出る場合」と検索の `data-info`）、live-channel-write.md の手順3.、decisions/live.md（LVP-59 の決定）
- 生成の前に、リポジトリのデータ（cloudflare の個別ページの8人と層1）で試した。8人の42本はすべて卓ごとの4人に分かれた（別名の解決なしでも分かれる）

### 手順2: dry run と生成

- dry run（run 46219802924、compare_ref=origin/cloudflare。同じデータを旧コードでも作って比べる）: 差分 770件
  - 個別ページ 753件。内訳は分けた82ページと、名前が減る159人のどれかが対局者に出ている個別ページ（その人の「〇〇の他の対局（N件）」が減る）。82ページと159人から作った集合と、dry run の一覧は過不足なく一致した（足りない・余るページ 0件）
  - ほかは live/index.html（行の `data-info`・`data-players`）と、42本の期のページ16件（jwrc-r 4〜6、jwrc 11・14・16〜18、ranwa 5、wakajishi 5〜11）。_redirects・sitemap・data は変わらない
- 生成（run 46219942354、096cb4d6c）: 770ファイル、+5,921 −17,017 行。live/ の大きさは 26,108,043 → 25,006,910 バイト（−4.2%）
- 確かめ（生成物）: 82ページはすべて4人。LVP-58 の88本のページのうち、もとから5人以下だった97ページ（卓だけの動画があるものなど）の対局者は、並びも含めて変わらない。WRC 17期 b16-b は別名を解決して【3】の「かしのなぎ」が【3】の並びのまま入った
- プレビュー（Workers Builds 成功）で headless Chrome（375px・1280px、UA に mj-internal）:

| 確かめたこと | 375px | 1280px |
|---|---|---|
| 若獅子戦11期 b16-a の対局者 | 高橋尚也・鳴海拓斗・伊藤康介・山田祐輝 | 同じ |
| 若獅子戦11期 b16-b の対局者 | 吉澤彰真・高畑敬太・大原伴哉・梅本翔 | 同じ |
| WRC 14期 b16-a（【3】は B 卓が先） | 塚田悠介・田村良介・中村毅・石立岳大 | 同じ |
| WRC 14期 b16-b | HIRO柴田・太田優介・藤本哲也・大枝史 | 同じ |
| WRC-R 4期 b16-c・d（【3】で D 卓を「ポロリ」に直した動画） | c: 三浦智博・小田尚生・小車祥・西村諒太 / d: 田村良介・HIRO柴田・藤島健二郎・ポロリ | 同じ |
| 期のページの行（若獅子戦11期・WRC 14期のベスト16 A・B 卓） | 卓ごとの4人（「ほか」なし） | 同じ |
| トップの検索「第11期若獅子戦 高橋尚也」 | b16-a だけ（b16-b は出ない） | 同じ |
| トップの検索「第11期若獅子戦 吉澤彰真」 | b8-a・b16-b（b16-a は出ない） | 同じ |
| トップの検索「第14期WRCリーグ HIRO柴田」・「… 塚田悠介」 | HIRO柴田: f・b8-b・b16-b / 塚田悠介: b8-b・b16-a | 同じ |
| H: 6ページの対局者24人の「他の対局（N件）」と「すべて見る」の行の数 | 24人とも一致（例 HIRO柴田 76/76、三浦智博 64/64） | 同じ |
| 横のはみ出し | なし | なし |

  スクショ（scratchpad の pw59/）: wakajishi-11-b16-a-375.png など個別6ページ×2幅、period-wakajishi-11-*.png・period-jwrc-14-*.png、search-375.png・search-1280.png

### 差分のレビュー（新しい文脈のサブエージェント、1回）と直し

- 必ず直す指摘1件: `Page.people()` を使う pro/（`generate_pro_pages.page_roles()`・`page_cards()` の `search_text()`）と AI コンシェルジュのデータ（`generate_ask_data`）の差分を、マージの前に確かめること。dry run（compare_ref=origin/cloudflare）で確かめた:
  - ask_data（run 46220824728）: 差分なし
  - pro_pages（run 46220716033）: 257ページ。pro/ の放送対局の一覧は live/ の検索の語への部分一致で引く（決定 K3）。トップの行の検索の語から名前が減った人（162行・279語）の pro/ のページと、変わった257ページが過不足なく一致した（説明できない変化 0件）。作業ブランチでは作っていない（マージの後に cloudflare で作る。毎朝の update-live-channel.yml でも作り直される）
- 任意の指摘のうち、卓の取り違えを防ぐ3点を直した（256c3a524）: 概要欄と合う名前が1つも無い卓があれば分けない（【3】の並びだけで分けない）、1卓の人数（4）を超える卓が出たら分けない、卓のラベルは vs の行だけで数える。テストを3本足した（2341件 OK）。モジュールの説明に層1を読むことを書き、live-page-design.md の分けない条件を実装に合わせた。直した後に live_pages を作り直し、生成物は変わらなかった（run 46220580332「変更なし」。42本は今までどおり分かれる）
- 任意の指摘で直さなかったもの: 同じ名前が2つの卓の行にあると先に出た卓に入る（結果は妥当。今のデータに無い）、`split_videos_by_table()` の条件のテスト（関数は小さく、生成物の確かめで押さえた）、`update-live-channel.yml` のコメント「/live・title/ の生成は【2】【3】を読む」（ワークフローの変更になるので、この指示では変えない）、層1のパスの定数がスクリプトごとにある（既存の形）
- レビューが見つけた既存のデータの件（今回の変更の前から）: 桜蕾戦12期 b16-c・d（`yjX-3duubqU`）と若獅子戦12期 b16-c・d（`MDx0S4_qRfM`）は、【3】の対局者が C 卓の4人だけで、D 卓のページにも C 卓の4人が出ている（D 卓の行が空になるので分けない）。概要欄には D 卓の4人がある。【3】に D 卓の4人を足せば、この直しで自動に分かれる（「判断が必要なこと」に挙げる）

## 報告

- 状態: 判断待ち / 続き: CHAT-1129-LVP-60
- ブランチ: work/1129-lvp-tbl
- ログ: https://github.com/retroeater/mj/blob/work/1129-lvp-tbl/docs/logs/CHAT-1129-LVP-59.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1129-lvp-tbl
- 確認用URL: プレビューあり（URL は最終報告）。見てもらうページ: live/wakajishi/11/b16-a.html と b16-b.html、live/jwrc/14/b16-a.html と b16-b.html（【3】は B 卓が先）、live/jwrc-r/4/b16-d.html（【3】で直した「ポロリ」）、期のページ live/wakajishi/11.html、トップの検索 `live/?q=第11期若獅子戦 高橋尚也`（b16-a だけ出る）。この版の印: live/wakajishi/11/b16-b.html の対局者が「吉澤彰真・高畑敬太・大原伴哉・梅本翔」の4人
- マージ: 未（指示どおりプレビューで止まる）。マージのときは、作業ブランチの確かめ用の生成物（096cb4d6c）を入れるか、戻して cloudflare で作り直すかを指示に書く。cloudflare では live_pages のほかに pro_pages も作り直す（257ページ、dry run で確かめ済み）
- issue: #362（着手中・進み具合のコメント）
- 判断が必要なこと:
  - プレビューを見て、卓ごとの対局者の直し（案(a)）でマージしてよいか（確かめた結果は `## 経過`「手順2」の表）
  - マージのときに pro/ も作り直すか（毎朝の update-live-channel.yml でも作り直される。変わるのは、検索の語から名前が減った人の放送対局の一覧）
  - 桜蕾戦12期・若獅子戦12期のベスト16 C・D 卓の動画（【3】の対局者が C 卓の4人だけ）に、D 卓の4人を足すか（【3】の P 列。足せば自動で卓ごとに分かれる。今は D 卓のページに C 卓の4人が出ている。今回の変更の前から）
- 未確認の項目: 本番（マージしていない）。実機での見え方
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 11554cda）: https://github.com/retroeater/mj-logs/tree/main/guide/11554cda

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/11554cda/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6591c16c.md
