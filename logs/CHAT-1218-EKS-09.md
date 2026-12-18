# CHAT-1218-EKS-09

- 着手日時: 2026-12-18
- 対象issue: #780
- ブランチ: work/1218-eks
- 着手時HEAD: a5ecf70f24

## 指示

【Claude作成】Claude Code 向け指示：読み込みのときのレイアウトのずれ（#780。houou/forecast/・houou/race/・トップ）を直し、プレビューで止まる
Chat-Ref: CHAT-1218-EKS-09
マージ: 判断待ちで止まる
貼る時機: CHAT-1218-EKS-08 のマージの後（済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
読み込みのときのレイアウトのずれ（#780）を直す。houou/forecast/・houou/race/・トップ（index.html）で、後から描く面が下の中身を押し下げる。直した後の見え方（読み込みが済んだ後の配置）は変えない。

### 決定（2026-12-18、平野さん）
- 起票した5件（#779〜#783）はすべて直す。指示3本を1本ずつ順に出す。この指示は2本目（#780）
- この指示は、マージを事前に承認しない。Code が実装してプレビューで止まり、チャット側がプレビューを見てからマージの可否を伺う（1本目は、チャット側が書いた合否の条件が実物に合わず、実装の前に4回止まったため）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 1本目の反省から、この指示には「あるべき数値」の合否の条件を書かない。直す前の値を Code が測り、直した後の値と並べて報告する。目安は、CLS（`hadRecentInput` が偽のもの）が3ページとも 390px・1280px で直す前より小さく、0.1 以下（web.dev の「良好」の境）。届かないページがあっても止まらず、届かない理由と残るずれの元を報告に書く
- チャット側の判断: 直し方は docs/notes/design.md「3. 文字・寸法」の「後から描く面」（高さを先に取るか、本文の上に重ねて出す）に従う。どちらにするかは面ごとに Code が今の作りに合う方を選び、選んだ理由を報告に書く。高さを先に取る形では、中身の行数がデータで変わる面（リーグの人数・節の数など）の高さの決め方（生成のときに焼く・最小の高さだけ取る 等）と、その面が取りうる最小と最大のデータでのずれも測る
- #780 の本文の値（EKS-01 の計測。手元のサーバと Chromium）: houou/forecast/ 390px 0.4474（動いた要素 `div.mj-lead`）・1280px 0.0948（`table#fcTable.mj-fc-table`）、houou/race/ 390px 0.1252・1280px 0.0248（`p.mj-lead`）、index.html 390px 0.1765・1280px 0.0368（`nav.mj-houou-menu`）。トップの元は未特定（`top/updates.json` を止めても残る）
- 計測の条件は EKS-01 と同じ（手元のサーバと Playwright の Chromium、390px・1280px、キャッシュなし、回線を絞る。測り方は docs/logs/CHAT-1217-EKS-01.md の `## 経過`）。同じ条件で直す前を測り直し、#780 の値と大きく違えば、違いを書いたうえで測り直した値を比べる相手にする
- チャット側が実物（cloudflare の a5ecf70、2026-12-18 11時台）で見たこと: #780 は open、コメントは 0 件。ほかは見ていない（手順1で Code が確かめる）
- 実機（iPhone の Safari）は Code では確かめられない。平野さんに見てもらうページを報告に書く

## 手順
1. **確かめて、直す前を測る。** #780 の本文とコメント（他のセッションの着手中のコメントが無いか）、`git branch -r --no-merged origin/cloudflare` の各ブランチと変えるファイルの重なりを確かめ、#780 に着手中のコメントを書く。3ページの読み込みの layout-shift を、動いた要素・量・時刻ごとに全件測る（390px・1280px、3回ずつ）。トップは、ずれの元を要素の差分（読み込みの途中と後で、どの要素の高さ・位置がいつ変わるか）で特定する。直した後の見え方を比べる相手として、読み込みが済んだ後の主な部品の矩形も取る。
2. **直す。** 3ページそれぞれ、後から描く面が下を押し下げない形にする。読み込みが済んだ後の配置は直す前と同じにする（変える必要が出たら、変えずに止まる）。JS が動かない・JSON が読めないときに、取った高さだけが空いて残らないこと（今のその場合の見え方を先に確かめ、同じか、より崩れない形にする）。検査を足す（CLAUDE.md「コード規約」の検査の決まり。直す前のコードで落ちることを確かめる）。トップの元が、この3ページのほかの共通の部品（共通ナビなど）にあると分かったら、直す範囲と影響するページを書いて、直す前に止まる。
3. **測って、プレビューで止まる。** 生成物が変わるなら対象のページを再生成し（セッションに Sheets の鍵は無い。docs/notes/github-actions.md「ワークフローを手動実行するとき」）、手順1と同じ条件で直した後を測る。CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。作業ブランチを push し、Workers Builds のプレビューができたことを確かめ（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、マージせずに「判断待ち」で止まる。結果を #780 にコメントで書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 同じ Chat-Ref のコミットがある、#780 が closed、他のセッションの着手中のコメントがある
- 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。計測値の違いは「前提」に書いたとおり止まらない）
- 未マージの work/ ブランチが、この指示で変える規則・関数の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。3ページのうち一部だけが重なるときは、重なるページを外して進め、外したものと理由を報告に書く）
- 読み込みが済んだ後の配置を変えないと直せない、3ページのほかのページの見た目や振る舞いが変わる、新しい依存が要る
- テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）が通らないまま、またはレビューの要修正が残ったまま（その場合はプレビューで止まるときの報告に、通らないもの・残ったものを全部書く）
- 生成物の差分に、3ページのほかの種類の差分が出た（種類と件数を全部書いて止まる。シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。3ページ×2幅の、直す前と後の CLS・動いた要素・量を並べた表、面ごとに選んだ直し方と理由、トップの元、JS・JSON が無いときの見え方、読み込みが済んだ後の矩形の差、平野さんに実機（iPhone の Safari）で見てもらうページ（本番の URL。マージの後に見る）を書く
- マージは冒頭の「マージ:」の行のとおり（マージしない。作業ブランチの push まで）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-EKS-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 同じ Chat-Ref のコミット・ログ: 0件。#780: open、着手中のコメント無し → 着手中を書いた（issuecomment-7828285558）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: 無し
- 未マージの `work/` との重なり（generate_houou_pages.py・generate_top_page.py・scripts/lib/houou_race.py・assets/houou_forecast.js・league_race.js・top.js・navbar.js・style.css ほか）: work/1204-prp-nenpyo と work/1215-prp が style.css を変えている（houou の規則 5506行目付近・`.mj-pro-ics-prompt` 4755行目付近）だけ。直す箇所と照らし合わせる

### 直す前の計測（a5ecf70f24、ローカルの http.server）
条件: 390px（844、isMobile・hasTouch）と 1280px（900）。CDP でキャッシュ無効・latency 150ms・下り 1.6Mbps・上り 750Kbps・CPU 4倍遅く。cloudflareinsights だけ止める。load の5秒後まで layout-shift を足す。hadRecentInput 真はすべて 0。

| ページ | 幅 | CLS（3回） | 主なずれ |
|---|---|---|---|
| forecast | 390 | 0.4544・0.4544・0.4544 | 約2600ms 0.4474: table#fcTable が 29→584px に伸び、下の説明文（div.mj-fc-about）が押し出される。約1772ms 0.0069: p#fcStatus「読み込み中…」（20px＋余白）が出て表の見出し・説明が 27〜28px 下がる |
| forecast | 1280 | 0.0961・0.0961・0.0948 | 同じ型 |
| race | 390 | 0.1252・0.1252・0.1252 | 約2528ms 0.1213: #raceNodes 14→50px、#racePlaySlot 0→44px、#raceTable 0→544px（その後 transition で 612px）。p.mj-lead が y 190→770。以後 transition の小さいずれ（0.0011 など） |
| race | 1280 | 0.0248・0.0248・0.0248 | 同じ型 |
| トップ | 390 | 0.1716・0.1752・0.1716 | 約3000ms 0.17（下記） |
| トップ | 1280 | 0.0358・0.0366・0.0358 | 同じ型 |

- トップの元は共通ナビではなく assets/top.js 自身。約3083ms に、h2#top_favorites（お気に入り0人の案内の見出し、+52px）と、各面の「もっと見る」ボタン（約44〜45px）を表示する。道場部 194→241、誕生日 83→127、本 263→310、番組 312→359、記事 306→353（各 nav の高さ）。`index.html` の「もっと見る」5つは `hidden` で焼かれ、JS が件数・日付から外す
- 読み込み後の表: forecast「第43期後期 B1」18行・行 34px・表 640.5px、race「第43期前期 B1」16行＋帯2本・行 34px・表 612px（両幅同じ）

### JS・JSON が無いときの今の見え方（直す前、390px）
- JS 無し: forecast は見出しの行だけの表（29px）と説明文、race は節の列（中身なし 14px）と説明文、トップは「もっと見る」とお気に入りの見出しが無い
- JSON が読めない: forecast は「読み込めませんでした…」と見出しの行だけの表、race は表の枠に「データを読み込めませんでした」とやり直しのボタン（135px）、トップは読み込めた場合と同じ（JSON を読むのはお知らせ・お気に入り1人以上のときの面だけ）
- JS のファイルだけ読めない: JS 無しと同じ形（forecast・race・トップとも）

### 直し方（面ごと）
- race（`#raceTable`・`#raceNodes`）: 高さを先に取る。生成（`race_reserve()`）が鳳凰戦の枠に `data-reserve` と既定の表の行数（選手＋帯。`bandList()` と同じ数え方）を `--mj-rows` に焼き、style.css が `@media (scripting: enabled)` のときだけ表の min-height（行数×`--mj-race-row`）と節の列の min-height（2.25rem＋14px）を取る。取り置きの間は表の高さの transition を止め、league_race.js が最初に描いた後（と読めなかったとき）に外す。理由: 表の行数は生成の時点で決まり、上に重ねる場所が無い
- forecast（`#fcTable`・`#fcStatus`）: 表は高さを先に取る（生成 `forecast_rows()` が既定の表の行数を焼き、表の padding-bottom で取る）。「読み込み中…」は取り置いた面の上に重ねる（absolute）。理由: 表は race と同じ。状態の1行は読み込みの間だけ出るので、流れに入れずに重ねる
- トップ（「もっと見る」5つ・お気に入りの見出し）: 生成の日の状態で焼く（高さを先に取るのと同じ効き目で、空きでなく本物の部品が出る）。「もっと見る」は top.js と同じ規則（件数・`laterDayKeys()`・`birthdayKeys()`）を生成でも使い、top.js が日本時間の今日で出し直す。お気に入りの見出しは0人の端末の見え方で見せて焼き、localStorage が使えない・予定が読めないときは top.js が隠す。理由: 出すかどうかは生成の時点でほぼ決まる（日付が変わる日・★の有無だけ JS が直す）
- 鳳凰戦以外の順位変動（ouka/・jwrc/・wrcr/）は変えない（`race_reserve()` は鳳凰戦だけ。league_race.js の外す処理は `data-reserve` が無ければ何もしない）
- JS が動かないとき: `@media (scripting: enabled)` の外では取らない。トップの焼いたボタン・見出しは `@media (scripting: none)` で隠す。JS のファイルが読めずに `data-reserve` が残れば、CSS アニメーションで10秒後に取り置きを外し、トップはボタン・見出しを畳む

### 生成物を写した形での確かめ（ローカル、コミット前）
生成はスプレッドシートを読むのでローカルでは回せない。3ページの HTML に生成と同じ属性を手で写して（forecast・race は `--mj-rows:18`。forecast は `forecast_rows()` を 43-2.json で回した値）測り、測った後で元に戻した（生成物は regenerate-page.yml で作る）。
- CLS（1回）: forecast 390 0.4544→0.0019・1280 0.0961→0.0004、race 390 0.1252→0・1280 0.0248→0、トップ 390 0.1716→0.003・1280 0.0358→0.0003
- 読み込み後の main の矩形（深さ3まで）と scrollHeight: 3ページ×2幅とも直す前と一致（差 0件）
- JS 無し・JSON が読めない: 3ページとも直す前と同じ矩形。JS のファイルだけ読めない: 10秒までは取り置き（forecast 641px・race 612px＋節 50px）、トップは焼いたボタンと見出しが出る。11秒後は3ページとも直す前と同じ矩形
- 読み込み中の見た目: forecast は見出しの行の下の面に「読み込み中…」（y 304、表の上端 260）、race は空の面

### 検査
- 足した検査: scripts/tests/js/race_reserve.test.js（新規）、forecast_pick.test.js・top_days_info.test.js に各2〜3本、test_top_page.py の LoadShiftTest、test_houou_forecast.py の test_reserve_rows、test_houou_pages.py の RaceReserveTest。直した3本（焼く状態が変わった: 道場部・記事の「もっと見る」、お気に入りの見出し）
- 直す前のコード（a5ecf70f24 の作業ツリーに検査だけ写した）で: JS 7本 not ok、Python 失敗10・エラー3（足した・直した検査がすべて落ちる）
- 直した後: `python3 -m unittest discover -s scripts/tests` 3488件 OK（skip 1）、`node --test scripts/tests/js/*.test.js` 283件 pass
- fake_dom.js に `style.removeProperty` を足した（league_race.js が使う）

### 再生成
- regenerate-page.yml（target_page=`houou_pages top_page`）を dry_run・compare_ref=`origin/cloudflare` で実行（run 50214810414、success）: 変わったファイル3件（houou/forecast/index.html +1 -1、houou/race/index.html +1 -1、index.html +7 -7）。新旧のコードの比べも同じ3件だけ。3ページのほかの差分は無い
- 本実行（run 50215258614、success）→ c3a2c9796a「chore: regenerate houou/ index.html top/ via GitHub Actions」: 上の3ページと sitemap-pages.xml（houou/race/・houou/forecast/ の lastmod が 2026-12-18 に。update_sitemap_lastmod の導出）。焼かれた値: forecast・race とも `data-reserve style="--mj-rows:18"`、トップは枠の `data-reserve`・お気に入りの見出し（hidden を外す）・「もっと見る」5つ（hidden を外す。12-18 の top.js の出し分けと同じ）

### 直した後の計測（c3a2c9796a、同じ条件、3回ずつ。hadRecentInput 真はすべて 0〜0.0016）
| ページ | 幅 | 直す前（3回） | 直した後（3回） | 残るずれ |
|---|---|---|---|---|
| forecast | 390 | 0.4544・0.4544・0.4544 | 0.0019・0.0019・0.0019 | 約2600ms、表の見出しの行の各列が横に動く（列の幅が中身で決まる。y は動かない） |
| forecast | 1280 | 0.0961・0.0961・0.0948 | 0.0004・0.0004・0.0004 | 同じ |
| race | 390 | 0.1252・0.1252・0.1252 | 0・0・0 | なし |
| race | 1280 | 0.0248・0.0248・0.0248 | 0・0・0 | なし（再生ボタンの矢印の svg が横に 40px 動く記録が値 0 で出る回がある） |
| トップ | 390 | 0.1716・0.1752・0.1716 | 0.003・0.003・0.003 | 約3000ms 0.0014: 字の行（日の小見出し・本・番組・記事の行）が 1px ずつ伸びる。top.js を止めても出る（出し分けとは別）。約3150ms 0.0016: お知らせの JSON を読んだ後に「新着」の札が本の題の頭に入り、題の字が横に動く |
| トップ | 1280 | 0.0358・0.0366・0.0358 | 0.0003・0.0003・0.0006 | 同じ型 |

- 読み込み後の main の矩形（深さ3まで）と scrollHeight: 3ページ×2幅とも直す前と一致（差 0件。forecast 1030・race 913・トップ 2208）
- JS 無し・JSON が読めない・JS のファイルだけ読めない（11秒後）: 3ページとも直す前と同じ矩形（差 0行）

### 行数がデータで変わる面の最小・最大
- 決め方: 生成が既定の表（forecast: いちばん新しい期の最初の表、race: `pick_default()`）の行数を焼く。forecast は選手＋昇級・降級の帯＋途中棄権の見出し、race は選手＋帯（昇級・入替戦の上下・降級）。1行の高さは `--mj-race-row`（34px）
- forecast を URL（?term・?league）で最小・最大の表に開いたとき（取り置きは既定の18行のまま）:
  | 表 | 行 | 幅 | 直す前 | 直した後 |
  |---|---|---|---|---|
  | 42-0 A1（13人） | 少ない | 390 / 1280 | 0 / 0.0968 | 0 / 0.0007 |
  | 43-1 C3（53人） | 多い | 390 / 1280 | 0.6461 / 0.2089 | 0.0019 / 0.0004 |
  | 43-2 E3 1組（52人） | 多い | 390 / 1280 | 0.6458 / 0.2088 | 0.0019 / 0.0004 |
  取り置きの18行（641px）で表の下の説明文がすでに画面の外にあるため、表が伸び縮みしても画面の中のずれにならない（高さ 900px までの画面で）
- race は URL で表を選べない。既定の表を最小（40-0 A1、15行）・最大（43-1 C3、55行）に替えた写し（data-default と --mj-rows を生成と同じ数え方で書き換え、測った後で戻した）: 両幅とも CLS 0、描いた表の高さ 510px・1870px が取り置き（行数×34px）と一致

### プレビュー
- c3a2c9796a の check-run「Workers Builds: mj」completed・success（2026-12-18T03:13:28Z。プレビューのビルド。URL はログに書かない）。bded46e692 には check-run なし（後の c3a2c9796a のビルドに含まれる）
- プレビューの `/`・`/houou/race/`・`/houou/forecast/`・`/style.min.css`・`/assets/top.css` が 200。race の枠に `data-reserve style="--mj-rows:18"` が配信されている
- headless Chromium で 1280px と 390px（deviceScaleFactor 2）を撮った（verifier-mj）: 3ページとも読み込み後に `[data-reserve]` 0件、scrollHeight はトップ 2208・race 913・forecast 1030（ローカルの直す前と同じ）。見た目: トップはお気に入りの見出し（ⓘ）・道場部ゲストと誕生日の「もっと見る」、race は節の列と16行＋帯2本、forecast は 第43期後期 B1 の表（18行）。崩れは無い

### 自己レビュー（新しい文脈のサブエージェント、2回）
1回目（`git diff origin/cloudflare...HEAD`、docs/logs を除く）: 要修正 0件、確認したい4件、提案3件。レビュー側でも unittest 3488 OK・node 283 pass、直す前の assets で足した JS の検査7件だけが落ちること、実データで JS の関数を使って数えた行数が18（forecast・race）で焼いた値と一致することを確かめた。

| 指摘 | 扱い |
|---|---|
| 確認1: トップで JSON の後に描く面が残る（★1人以上の予定の面・お知らせの面）。localStorage が使えない・★1人以上で plans.json が読めない端末では焼いた見出しが一度出てから隠れる（新しい上向きのずれ） | 意図どおり（範囲の外として `## 報告` と #780 に書いた。計測は★0人の端末） |
| 確認2: 1行を `--mj-race-row`（34px）とみなす前提に `簡略化:` が無い（style.css・race_reserve()・forecast_rows()） | 直した（9c0967cef6。style.css の取り置きの規則の注記に `簡略化:` を足した） |
| 確認3: `scripting` に対応しないブラウザ（Safari 16 以前・Chrome 119 以前）では取り置かず、トップは JS 無しで押しても開かないボタンが出る | 意図どおり（`## 報告` と #780 に書いた） |
| 確認4: JS・JSON が10秒を超えると取り置きを外してから描く。forecast を ?term などで開くと既定の表の行数で取り置く | 意図どおり（最小・最大の表で測った値を `## 経過` に書いた。`## 報告` と #780 にも） |
| 提案1: forecast の行数を Python と JS で同じ入力で数えて比べる検査が無い | 見送り（#780 にコメントで移した） |
| 提案2: 節の列の取り置き `calc(2.25rem + 14px)` を元の規則の値と結ぶ。「読み込み中…」の余白のコメントが見出しの高さと合わない | 前半は見送り（#780）。後半は直した（9c0967cef6、コメント） |
| 提案3: top.css「畳む」と style.css「外す」の語をそろえる | 見送り（#780） |

2回目（9c0967cef6 だけ）: 要修正1件（注記の「その分だけ伸びる」は race に合わない。race は measureRow() で全部の行がいちばん高い行にそろうので行の数の分伸びる）、提案1件（「約29px」は既定の字の大きさのとき）。

| 指摘 | 扱い |
|---|---|
| 要修正: race の伸び方の文言 | 直した（b398af720b、コメントだけ。2回目のレビューの後の直しなのでレビューを受けていない → `## 報告` の「判断が必要なこと」） |
| 提案: 「既定の字の大きさで約29px」 | 直した（b398af720b、コメントだけ） |

- 2つの直しは style.css のコメントだけ。style.min.css は変わらない（`build_style_min.py` の後 `git status` で style.css だけ、test_style_min OK）
- #780 に結果のコメント（issuecomment-7829201588）。直さない提案3件もそこへ移した

## 報告

- 状態: 判断待ち（マージの可否。指示文の「マージ: 判断待ちで止まる」のとおり） / 続き: CHAT-1218-EKS-10
- ブランチ: work/1218-eks
- ログ: https://github.com/retroeater/mj/blob/work/1218-eks/docs/logs/CHAT-1218-EKS-09.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-eks
- 確認用URL: ターミナルの最終報告には書かない（プレビューは `## 経過`「プレビュー」で Code が見た）。実機で見てもらうページは下の「未確認の項目」
- マージ: していない（判断待ち）。未マージのコードが残るので、ログと決定も cloudflare に入れていない（docs/notes/branch-operations.md「マージするとき」）
- issue: #780 に着手中のコメントと結果のコメント（本文・状態・ラベルは変えていない。閉じていない）
- 判断が必要なこと:
  - マージしてよいか（直した後の CLS は3ページ×2幅とも直す前より小さく 0.1 以下。下の表）
  - 2回目のレビューの後に style.css のコメントだけを直した（b398af720b。動き・生成物・style.min.css は変わらない）。この直しはレビューを受けていない
  - 3ページ×2幅の CLS（hadRecentInput 偽、3回ずつ）と動いた要素:

    | ページ | 幅 | 直す前 | 直した後 | 直す前に動いた要素と量 → 直した後に残るもの |
    |---|---|---|---|---|
    | forecast | 390 | 0.4544 ×3 | 0.0019 ×3 | 表 29→584px で説明文が押し出される（0.4474）・「読み込み中…」で表が 27〜28px 下がる（0.0069）→ 見出しの行の列が横に動く（y は動かない） |
    | forecast | 1280 | 0.0961・0.0961・0.0948 | 0.0004 ×3 | 同じ型 |
    | race | 390 | 0.1252 ×3 | 0 ×3 | 節の列 14→50px・表 0→544→612px で説明文が y 190→770（0.1213）→ なし |
    | race | 1280 | 0.0248 ×3 | 0 ×3 | 同じ型 → なし |
    | トップ | 390 | 0.1716・0.1752・0.1716 | 0.003 ×3 | お気に入りの見出し（+52px）と「もっと見る」5つ（各 44〜47px）が約3000ms に出る → 字の行が 1px ずつ伸びる 0.0014（top.js を止めても出る）・「新着」の札が題の頭に入る 0.0016 |
    | トップ | 1280 | 0.0358・0.0366・0.0358 | 0.0003・0.0003・0.0006 | 同じ型 |

  - 面ごとの直し方と理由: race の表・節の列と forecast の表は高さを先に取る（行数は生成の時点で決まり、上に重ねる場所が無い。生成が既定の表の行数を `--mj-rows` に焼き、`@media (scripting: enabled)` のときだけ取る）。forecast の「読み込み中…」は取り置いた面の上に重ねる（読み込みの間だけの1行なので流れに入れない）。トップの「もっと見る」5つとお気に入りの見出しは生成の日の状態で焼く（出すかどうかは生成の時点でほぼ決まり、空きでなく本物の部品が出る。top.js が今日・★で出し直す）
  - 行数がデータで変わる面: forecast を URL で最小（42-0 A1）・最大（43-1 C3、43-2 E3 1組）の表に開いても 0.0019 以下（直す前は最大 0.6461）。race は既定の表を最小（15行）・最大（55行）に替えた写しで CLS 0、描いた表の高さが取り置きと一致
  - トップの元: 共通ナビではなく assets/top.js（お気に入りの見出しと「もっと見る」を約3000ms に表示していた）
  - JS・JSON が無いときの見え方: JS 無し・JSON が読めないは3ページとも直す前と同じ（矩形の差 0）。JS のファイルだけ読めないときは10秒まで取り置き（forecast・race）か焼いたボタンと見出し（トップ）が出て、10秒で直す前と同じ形に戻る
  - 読み込み後の矩形の差: 3ページ×2幅とも 0（main の深さ3までの全部品と scrollHeight。forecast 1030・race 913・トップ 2208px）
  - 範囲の外として残るもの: ★1人以上の端末の予定の面とお知らせの面（JSON の後に出て押し下げる、前と同じ）、localStorage が使えない・★1人以上で予定が読めない端末で焼いた見出しが一度出て隠れる（新しく出るずれ）、`scripting` に対応しないブラウザ（Safari 16 以前・Chrome 119 以前）は取り置かない、読み込みが10秒を超えると前と同じずれ、既定の表の名前が折り返すと race は行の数の分伸びる（`簡略化:`）
  - 鳳凰戦以外の順位変動（ouka/・jwrc/・wrcr/）は変えていない（生成物の差分なし）
- 未確認の項目:
  - 実機（iPhone の Safari）で見てもらうページ（マージの後に本番で）:
    - https://ryoei.pro/ : 開いたときにお気に入りの予定の見出しと各面の「もっと見る」が後から出て下が動かないこと
    - https://ryoei.pro/houou/race/ : 開いたときに表が出るまでの間に下の説明文が動かないこと
    - https://ryoei.pro/houou/forecast/ : 開いたときに表が出るまでの間に下の説明文が動かないこと。「読み込み中…」が表の見出しの下に重なって出ること（回線が遅いときだけ見える）
  - 本番での反映（マージしていない）
- エラー: なし（途中の誤り: テストで期のキーを誤って書き（"43-1x"）直した。`## 経過` には書いていない小さなもの）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e408cd56）: https://github.com/retroeater/mj-logs/tree/main/guide/e408cd56

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e408cd56/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e408cd56/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e408cd56/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e408cd56/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e408cd56/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e408cd56/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bf85b0a2.md
