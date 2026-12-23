# CHAT-1223-SRV-94

- 着手日時: 2026-12-23
- 対象issue: #411・#528・#529
- ブランチ: work/1223-srv
- 着手時HEAD: 7b85ae0089

## 指示

【Claude作成】Claude Code 向け指示：写真の取りこぼし（#411）の確かめと、デザインの不ぞろいの表（#528・#529）の作り直し（読むだけ）
Chat-Ref: CHAT-1223-SRV-94
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#411 の直しが済んでいるかを実測で決着させ、#528・#529 の未決の行を今のサイトの値で作り直して、平野さんが残りを決められる表にする。サイトのファイル・生成スクリプト・ワークフローは変えない。
決定（2026-12-23、平野さん）

* 年末年始に進める全ページの直しの案（朝のチャットの20個）のうち、案16（写真の取りこぼし、#411）と案17（デザインの不ぞろいの未決の行、#528・#529）を進める。担当は SRV のチャット。答えは番号だけで、値や形は決まっていない

前提（チャット側。平野さんの決定ではない）

* #411 の表の JS には、壊れた画像を拾う処理が入っている見込み（コードを見ただけで、動きは測っていない。要確認）
* #528 の表は 2026-10-06 の計測で、その後のページの作り直しや Bootstrap の片付けで古い行がある。#270・#417 は閉じている（決まった内容は docs/decisions と docs/notes/design.md で確かめる）
* #528 の G1-10（写真の上の名前）は UIX の系列が直した（CHAT-1223-UIX-02）。マージ済みかを確かめ、済みなら表から外す
* 測るのは手元の配信（ローカルの Chromium と WebKitGTK）でよい。GitHub Actions の再生成は起動しない

手順

1. #411・#528・#529 に着手のコメントを書く（本文・状態・ラベルは変えない）。#411 の本文の測り方で、写真に 404 を返し、JS の応答を遅らせて、壊れた画像の印のまま残る写真の数を数える。対象は、写真かサムネイルを出す公開のページの種類すべて（live/・title/・saikyo/・houou/・ouka/・jwrc/・wrcr/・pro/・帰り道・Mつく・女流勉強会・プロテスト・トップ・log/・quiz/・calendar/・start/ など。種類ごとに1〜2ページ）で、390px と 1280px。残ったページは、どの JS・どの画像かまで書く。#529 の G3-04（ヒーローとサムネイルの代わりの絵が無い）も同じ測り方で確かめる
2. #528 の4つの表と、#529 の要件の全行について、今の値を同じページの種類で測り直し、1行ずつ「解消済み（いつ・どの決定で）」「決まっている（決定の節）」「未決」に分けた表を作る。未決の行には、ページの種類ごとの今の値・そのままでも困らないか・そろえるならどの値か（既決の値と design.md の表を優先）・変わるページの種類を書く
3. 未決の行を「値をそろえるだけで済む」「見本を並べて平野さんに見てもらう」「そのままでよい」に分け、それぞれおすすめを書く。#411・#528・#529 に結果をコメントする

止まる条件

* 3件のどれかに、他セッションの着手中コメントがある（その issue だけ外して進め、外したものを報告に書く）
* `docs/logs/`・`docs/decisions/` のほかのファイルを変える必要が出た（直すものが見つかっても、直さずに報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、#411 を閉じてよいか（残りがあれば直す範囲）と、手順3の分け方を書く。表は全行をログに書き、「略」にしない
* 撮った画像はコミットしない（選手の名前が写るため）
* 決定を docs/decisions/site-review.md に記録する
* マージは冒頭の「マージ:」の行のとおり（入るのはログと決定だけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SRV-94.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし・`SRV` は続きの識別子・3件とも open・ほかセッションの着手中コメントなし・指示欄の末尾は指示文の最後の行と一致
- CHAT-1223-UIX-02（G1-10）は cloudflare にマージ済み。#528 の表から外した
- 測った版は origin/cloudflare の 7b85ae0089。型は公開の HTML 全件を置き場所で分け、型ごとに1〜2ページ（下の表の 69 ページ）を選んだ

### 1. #411 の実測

測り方: 外の画像にすぐ 404 を返し、自前の JS を 1.5 秒遅らせ、最後まで送ってから `complete` かつ `naturalWidth === 0` の画像を数えた。「比べ」は、JS の「実行前に失敗した画像を拾う処理」だけを応答の中で止めた形。

- `navbar.js` は遅らせない。`<body>` の先頭の同期の読み込みで、遅らせると写真の要求も後ろへずれ、比べの形でも残りが 0 になる（最初の測り方がこれで、やり直した）
- WebKit（WebKitGTK 2.52.6、幅 390）は、外の画像を閉じたプロキシへ向けて失敗させた。最初に読む枚数が Chromium と違うので、数は一致しない。残る部品の種類は同じ
- pro/ の一覧は、1回目に 390px で 78 枚が残って見えた。要求が続いている途中を数えたためで、要求が2秒止まるのを待つと 390px・1280px とも 0
- 「―」は WebKit で測っていないページ（外の画像が無いページと、無期保留の r/）
- 個人成績・順位変動・予想・比較・calendar/ は、写真を JS が後から作るので、比べの形でも残りが 0 になる（取りこぼしが起きない作り）

| 種類 | ページ | 390 今 | 390 比べ | 1280 今 | 1280 比べ | WebKit 今 | WebKit 比べ | 残ったもの |
|---|---|---:|---:|---:|---:|---:|---:|---|
| トップ | `/` | 208 | 214 | 208 | 214 | 6 | 11 | 書籍の表紙・note の記事の絵 |
| live/ 入口 | `/live/` | 33 | 112 | 33 | 33 | 23 | 23 | 段のカードの絵 |
| live/ 大会 | `/live/jwrc/` | 17 | 17 | 17 | 17 | 17 | 17 | 行の小さい絵 |
| live/ まとめ | `/live/gpmax/13.html` | 23 | 23 | 23 | 23 | 13 | 13 | 行の小さい絵 |
| live/ まとめ | `/live/pro-queen/15.html` | 6 | 6 | 6 | 6 | 6 | 6 | 行の小さい絵 |
| live/ 卓 | `/live/joryu-nihon-series/2024/q.html` | 6 | 31 | 22 | 47 | 1 | 18 | 上部の大きい絵・動画カードの絵 |
| live/ 卓 | `/live/ourai/10/b16-d.html` | 20 | 26 | 20 | 26 | 3 | 9 | 上部の大きい絵・動画カードの絵 |
| title/ 入口 | `/title/` | 0 | 20 | 0 | 20 | 0 | 19 | なし |
| title/ 大会 | `/title/houou/` | 0 | 28 | 0 | 28 | 0 | 27 | なし |
| title/ 大会 | `/title/ourai/` | 0 | 12 | 0 | 12 | 0 | 12 | なし |
| title/ 期 | `/title/judan/39.html` | 15 | 19 | 15 | 19 | 15 | 19 | 決勝の動画の絵 |
| title/ 期 | `/title/ourai/12.html` | 5 | 9 | 5 | 9 | 5 | 9 | 決勝の動画の絵 |
| saikyo/ 入口 | `/saikyo/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| saikyo/ 年度 | `/saikyo/2026/` | 0 | 28 | 0 | 28 | 0 | 22 | なし |
| saikyo/ 年度 | `/saikyo/2019/` | 0 | 17 | 0 | 17 | 0 | 11 | なし |
| saikyo/ 卓 | `/saikyo/2017/20171210-s1-a.html` | 0 | 31 | 0 | 31 | 0 | 11 | なし |
| saikyo/ 卓 | `/saikyo/2015/20150711-s1-a.html` | 0 | 23 | 0 | 23 | 0 | 9 | なし |
| saikyo/ 年度別 | `/saikyo/years/` | 0 | 15 | 0 | 15 | 0 | 15 | なし |
| saikyo/ 対戦 | `/saikyo/vs/` | 0 | 7 | 0 | 7 | 0 | 10 | なし |
| saikyo/ ランキング | `/saikyo/ranking/pass-rate/` | 0 | 49 | 0 | 49 | 0 | 23 | なし |
| saikyo/ 個人成績 | `/saikyo/players/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| houou/ 入口 | `/houou/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| houou/ リーグ表 | `/houou/leagues/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| houou/ 個人成績 | `/houou/players/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| houou/ 順位変動 | `/houou/race/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| houou/ 予想 | `/houou/forecast/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| houou/ ランキング | `/houou/ranking/total/` | 0 | 58 | 0 | 58 | 0 | 22 | なし |
| ouka/ 入口 | `/ouka/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| ouka/ リーグ表 | `/ouka/leagues/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| ouka/ 個人成績 | `/ouka/players/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| ouka/ 順位変動 | `/ouka/race/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| ouka/ ランキング | `/ouka/ranking/total/` | 0 | 48 | 0 | 48 | 0 | 22 | なし |
| jwrc/ 入口 | `/jwrc/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| jwrc/ 個人成績 | `/jwrc/players/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| jwrc/ 順位変動 | `/jwrc/race/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| jwrc/ ランキング | `/jwrc/ranking/total/` | 0 | 46 | 0 | 46 | 0 | 23 | なし |
| wrcr/ 入口 | `/wrcr/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| wrcr/ 個人成績 | `/wrcr/players/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| wrcr/ 順位変動 | `/wrcr/race/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| wrcr/ ランキング | `/wrcr/ranking/total/` | 0 | 47 | 0 | 47 | 0 | 22 | なし |
| pro/ 一覧 | `/pro/` | 0 | 127 | 0 | 261 | 0 | 0 | なし |
| pro/ 個人 | `/pro/hisato.sasaki.22/` | 14 | 21 | 14 | 21 | 5 | 11 | 書籍の表紙 |
| pro/ 個人 | `/pro/jenn.22/` | 0 | 1 | 0 | 1 | 0 | 1 | なし |
| pro/ SNS | `/pro/sns/` | 0 | 50 | 0 | 50 | 0 | 24 | なし |
| pro/ SNS | `/pro/sns/joined/` | 0 | 42 | 0 | 42 | 0 | 16 | なし |
| pro/ 年 | `/pro/ai.fujita.37/2026/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| pro/ 比較 | `/pro/compare/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| 帰り道 一覧 | `/wayhome/` | 1 | 12 | 1 | 42 | 1 | 5 | 上部の大きい絵 |
| 帰り道 各話 | `/wayhome/8w7SW0XgX64.html` | 1 | 9 | 1 | 9 | 1 | 8 | 上部の大きい絵 |
| 帰り道 各話 | `/wayhome/76OsWTSSnso.html` | 1 | 4 | 1 | 4 | 1 | 4 | 上部の大きい絵 |
| Mつく 一覧 | `/mtsuku/` | 1 | 12 | 1 | 42 | 1 | 5 | 上部の大きい絵 |
| Mつく 各話 | `/mtsuku/2FOsXsIqTAA.html` | 1 | 9 | 1 | 9 | 1 | 9 | 上部の大きい絵 |
| 女流勉強会 一覧 | `/study/` | 1 | 12 | 1 | 41 | 1 | 4 | 上部の大きい絵 |
| 女流勉強会 各話 | `/study/Ec9ysd6onvM.html` | 1 | 7 | 1 | 7 | 1 | 7 | 上部の大きい絵 |
| プロテスト 一覧 | `/exam/` | 1 | 11 | 1 | 14 | 1 | 4 | 上部の大きい絵 |
| プロテスト 各話 | `/exam/lGPjKHDAlzw.html` | 1 | 7 | 1 | 7 | 1 | 7 | 上部の大きい絵 |
| log/ | `/log/` | 0 | 30 | 0 | 30 | 0 | 15 | なし |
| quiz/ 今日 | `/quiz/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| quiz/ 過去 | `/quiz/2026-12-16/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| calendar/ | `/calendar/` | 0 | 0 | 0 | 0 | 0 | 0 | なし |
| start/ | `/start/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| r/ | `/r/` | 6 | 6 | 6 | 6 | ― | ― | メディア欄の絵 |
| jpml/ | `/jpml/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| about/ | `/about/` | 0 | 0 | 0 | 0 | ― | ― | なし |
| 404 | `/404.html` | 0 | 0 | 0 | 0 | ― | ― | なし |
| 辞書 | `/resource_dictionary.html` | 0 | 0 | 0 | 0 | ― | ― | なし |
| 対局の効率 | `/resource_efficiency.html` | 0 | 0 | 0 | 0 | ― | ― | なし |
| 成績 | `/rh_results.html` | 0 | 0 | 0 | 0 | ― | ― | なし |
| 成績詳細 | `/rh_results_detail.html` | 0 | 0 | 0 | 0 | ― | ― | なし |

残ったものの内訳（枚数は公開の HTML 全件を数えた）:

| 残るもの | JS・画像 | 広さ | 理由 | #411 の範囲か |
|---|---|---|---|---|
| live/ の行・段・動画カードの絵 | `assets/live.js`・YouTube の絵 | live/ の全 1,175 ページ、23,722 枚 | `data-fallback` はあるが、**live.js だけは実行前の失敗を拾う対象が `data-initial`（選手の写真）だけ**。サムネイルは拾わない | **範囲（直しの残り）** |
| live/ の卓の上部の大きい絵 | 同上 | 975 ページ | 同上。大きい絵だけ失敗したときも、小さい絵に替わらない（番組の各話は替わる） | **範囲（直しの残り）** |
| 番組・live/ の卓の上部の大きい絵（大小とも失敗） | `video_wayhome.js`・`wayhome_episodes.js`・`assets/live.js` | 1,140 ページ | 替えた先の小さい絵も失敗すると、その先が無い | 範囲外（G3-04） |
| title/ の期のページの決勝の動画の絵 | `assets/title.js`・YouTube の絵 | 153 ページ、694 枚 | `data-fallback` が無い | 範囲外（G3-04） |
| 書籍の表紙 | `assets/top.js`・`assets/pro.js`・楽天の絵 | トップ 151 枚、pro/ 37 ページ 169 枚 | `data-fallback` が無い。壊れた印と代わりの文が狭い枠に出る | 範囲外（G3-04 と同じ形） |
| note の記事の絵 | 同上・note の絵 | トップ 57 枚、pro/ 29 ページ 39 枚 | `data-fallback` が無い | 範囲外（同上） |
| r/ のメディア欄 | `assets/ryoei/`・YouTube ほか | 1 ページ 6 枚 | `data-fallback` が無い。r/ は無期保留 | 範囲外 |

- **チャット側の見込み「#411 の表の JS には拾う処理が入っている」は、`assets/live.js` だけ違った。** 選手の写真は拾うが、サムネイルは拾わない。ほかの5つ（`assets/title.js`・`video_wayhome.js`・`wayhome_episodes.js`・`assets/saikyo.js` と、廃止した `jpml_pros.js`・画像の処理を消した `table.js`）は済みか、対象が無くなっている
- 直しの範囲の見立て: live.js の拾う対象に `img[data-fallback]` を足すだけ。応答の中だけで直した形で測ると、live/ の入口 33 → 0、大会 17 → 0、まとめ 23 → 0、卓 20 → 1（大小とも失敗した上部の絵）。ページの再生成は要らない
- 起きる場面: YouTube は、絵が無いときも 404 と一緒に 120px の灰色の絵を返し、ブラウザはそれを表示して `error` を出さない（実物の応答で確かめた）。動画の絵で壊れた印が出るのは、通信が切れた・遮られたときに限られる。X の写真は消えると本当に失敗するが、そちらは全ページで済んでいる

### 2-1. #528 の表の作り直し

「種類の数」は上の 69 ページを種類にまとめた 60 種類のうちの数。値は 390px の明るい配色（違うときだけ書く）。

| 行 | 分け | 今の値（ページの種類） | いつ・どの決定か／未決なら困るか・そろえる値・変わる種類 |
|---|---|---|---|
| ナビの position | 解消済み | `relative` 48 種類、`sticky` 12 種類（番組・卓と成績の2ページ）。`fixed` なし。高さ 48px | 2026-12-13（#417、design.md「共通ナビの帯の position」） |
| ナビのフォーカス | 解消済み | 2px の実線。紺 `#14459b`（暗 `#8ab4f8`）、番組は `#7fb3d5`（帯の上で 8.31:1） | 古い黒いナビと一緒に消えた（2026-12-11、CHAT-1211-TOP-64） |
| 色のトークン化 | 未決 | 変数の定義に 114 か所・61 色、変数を通さない直書きが 120 か所・59 色 | 困らない（見た目は同じ）。そろえるなら `--mj-n-*`・`--mj-v-*`。変わる種類なし |
| ほぼ黒の文字色 | 解消済み | 本文は `#1d1d1f` だけ（番組 `#f5f5f5`）。番組の白いボタンの `#1a1a1a` は決まった値 | 2026-12-22（CHAT-1222-SRV-91）。ボタンは design.md「ボタン（動画系）」 |
| 灰色のパレット | 未決 | 新しい形の灰色が基本。古い値は写真カードの下地 `#e9ecef`（卓・各話・title/ 入口）、卓の帯 `rgba(60,64,67,.8)`、title/ 期の札 `#212529` | 困らない（下地は写真が出ると見えない）。そろえるなら `--mj-n-avatar` の `#d1d1d6`。変わるのは title/ 入口・卓・各話 |
| リンク色 | 決まっている | 紺 `#14459b`（暗 `#8ab4f8`）、番組 `#7fb3d5` | design.md「リンク色」「濃色トークン」 |
| リンクの下線（G1-11） | 未決（パンくずだけ） | 文の中のリンクは全種類で下線あり。行・ボタンは下線なし。**パンくずは houou/・ouka/・jwrc/・wrcr/・pro/・saikyo/ の個人成績とランキングの 20 種類が下線あり、title/・live/・saikyo/ の年度・年度別・対戦・卓の 9 種類が下線なし** | 困らないが、同じ部品で見た目が違う。そろえるなら下線あり（多いほう、文字だけのリンクの基本）。変わるのは後の 9 種類 |
| ページ背景 | 決まっている | 新しい形 `#f2f2f7`（暗 `#000000`）、番組・卓 `#121212`、404・成績の2ページ・対局の効率 `#ffffff`、r/ `#15130f` | design.md「新サイトの色」「濃色固定の例外」「共通ナビの 404 の配色」。live/ の入口は明暗に従う形に変わった |
| 本文の列（G1-06） | 決まっている | 1280px で幅 400px の中央寄せが基本。番組・卓は 1100px の中央、404・対局の効率は左 32px | 2026-11-05（#669、design.md「本文の列」。`test_new_site_column.py` が守る） |
| `.mj-lead` の余白・最大幅 | 決まっている（置き場所だけ未実装） | 40 種類が左右 20px・最大 400px・`main` の中。番組の一覧4つと卓2つは `main` の外。成績の2ページ・対局の効率は表・グラフの幅 | 値は design.md「説明文」。`main` の中へ入れるのは 2026-12-09 の D22 で決定済み |
| 本文のフォントサイズ | 解消済み | 全種類で 16px。表は 13px | 新しい形の「文字の4段」（design.md） |
| h1（G1-07） | 未決（404 と番組の一覧） | 28px/700 が 38 種類。卓・各話は 28px（1280px で 48px）。**404 は 27.85px/500（1280px で 40px/500）**。**番組の一覧4つは h1 が 13.6px で、大きい字は h2**。対局の効率 16px/500 | 困らない。404 は 28px/700 にそろえる（変わるのは 404 だけ）。番組の一覧はそのまま（大きい字は最新話の名前）。対局の効率は #152 で決定済み |
| h2（G1-07） | 未決 | 16px/700 が基本（トップ・pro/・quiz/・calendar/・about/・saikyo/ 年度）。**log/ と live/ 入口の段の見出しは 17px**。start/ の手順の題 20px。面の上の小見出し 13px 灰色（title/ 期・live/ まとめ・saikyo/ 年度別・対戦）。番組・卓 17.6px と 16px | 困らない。17px は 16px にそろえる（文字の4段に無い値。変わるのは log/・live/ 入口）。ほかはそのまま |
| h3（G1-07） | 解消済み | 見える h3 は saikyo/ 個人成績の1つだけ（13px） | 旧い系統の h3 は、ページの作り直しで無くなった |
| パンくず | 決まっている（下線のほか） | 13px・リンクの高さ 44px・区切り「/」 | design.md「パンくずの区切り」「パンくず（新しい形）」。下線は上の行 |
| 見出し代わりの要素 | 解消済み | h1 が見えないのは8種類だけ: 順位変動の4つ・予想・saikyo/ 年度（28px の選ぶ題名が代わり）、成績の2ページ | design.md「選ぶボタンを兼ねる題名」。成績の2ページは r/ と一緒に保留 |
| 表ページの余白の既定 | 解消済み | 系統ごとの変数は無くなった。`scroll-padding-top` は auto 48 種類、48px 8 種類、109px 4 種類（番組の一覧） | #417 と、表のページの廃止（2026-10-19〜12-05） |
| 入力欄（G1-04・G1-05） | 決まっている（枠の濃さだけ未決） | 新しい形は溝の地 `#e9e9ee`・角丸 10px・高さ 44px・枠なし。番組の一覧は地 `#1e1e1e`・枠 `#3a3a3a`・角丸 6px。UA 既定の欄は 0 | 形は design.md（番組は 2026-12-23）。**境界の比は番組 1.47:1、溝とページの地は明 1.08:1・暗 1.23:1 で、「操作できる部品の境界 3:1」に届かない**。虫眼鏡と欄の中の文で見分けられるので困りにくい |
| ボタンの高さ・角丸 | 未決（紺の塗りだけ） | 高さは 44px 以上（順位変動の節のボタンだけ 36px）。番組 6px、選ぶ部品 8px は決まった値。**紺の塗りのボタンは、start/ が角丸 12px・48px・16px の字、pro/ の年のページが角丸 22px・44px・15px の字** | 困らない。どちらの形にするかは見本が要る。変わるのは start/ か pro/ の年のページ |
| カード | 決まっている | 新しい面 12px・影なし。写真カード 12px・影あり。動画カード 8px・枠あり | design.md「新サイトの面」「最強戦の見た目」、動画カードは今の値。卓のページで写真カードと動画カードが並ぶのは今のまま |
| 角丸の種類 | 未決（小さい絵だけ） | 12px・50%・8px・10px・6px・4px・999px・22px・9px。**小さい絵は、live/ の行と pro/ の番組が 6px、書籍の表紙・note の記事・各話の前後の絵が 4px** | 困らない。そろえるなら 6px。変わるのはトップ・pro/ の個別・各話 |
| 影 | 未決（置き場所だけ） | 写真カードの影は1種類の値。同じ値の変数が3か所（`--mj-saikyo-elev-*` 2 か所、`--mj-title-elev-*`） | 困らない（見た目は同じ）。1か所にまとめるだけ。変わる種類なし |
| 固定バー（絞り込み） | 決まっている | 番組の一覧4つだけ。`sticky`・61px・半透明 | design.md「固定バー」。title/・saikyo/ からは無くなった |
| フォーカスリング | 未決（指定の無い部品だけ） | 新しい形は 2px の紺、番組は 2px の `#7fb3d5` か白、写真カードは白 3px。**ブラウザの既定のままの部品**: 文の中のリンク（トップ・404・成績詳細・卓・各話）、title/ と live/ の入口の絞り込みボタン、log/・pro/ の用語の開閉、saikyo/ 年度の対局名、title/ 期の動画、卓の「もっと見る」、番組の一覧の検索欄、r/ の3つ | 見えるので困らない。そろえるなら新しい形は 2px の紺、番組は 2px の `#7fb3d5`（既決の値）。変わるのは左の種類（r/ を除く） |
| 手書きページのリンク | 解消済み | 対象のページ（`jpml_links`・`rh_links`）は廃止。辞書は作り直した | 2026-10-09・2026-10-19 に削除 |
| G1-10 写真の上の名前 | 外した | ― | 2026-12-23（CHAT-1223-UIX-02）でマージ済み |
| G3-11 ページ送りの hover など | 解消済み | ページ送りは 0 か所 | 表のページの廃止と一緒に無くなった |
| コメントの提案（SRV-18 の3件） | 解消済み | ― | CHAT-1213-SRV-48〜54 でマージ済み |
| #270 から移した分 | 未決 | 「色のトークン化」「角丸の種類」の行と同じ | 同左 |
| 新しく見つけた: `color-scheme` | 未決 | 新しい形のうち title/・live/ の入口と大会とまとめ・saikyo/ の年度と年度別と対戦の 9 種類は、`body` にだけ `light dark` があり、`html` は `normal`。ほかの 36 種類は `html` にある | 暗い配色の PC で、ページのスクロールバーだけ明るいまま。そろえるなら `html` に `light dark`。変わるのは 9 種類 |

### 2-2. #529 の要件の作り直し

| 行 | 分け | 今の値 | いつ・どの決定か／未決なら困るか・そろえる値・変わる種類 |
|---|---|---|---|
| G2-08 表のリンクの大きさ | 未決（pro/ 比較だけ） | 高さ 24px 未満は、成績詳細 300 個（15px）、pro/ 比較の表の値 17 個（15px）、文の中のリンク（トップ・log/・about/・各話など各 1〜5 個）。パンくずは 44px | 困りにくい（比較の行は高さ 36.5px で、隣と重ならない）。比較の値だけ、見た目を変えずに押せる範囲を行の高さまで広げられる。文の中は基準の対象外、成績詳細は CHAT-1223-ALY-01 の決定（案17）で広げる |
| G3-04 代わりの絵が無い | 未決 | 上の「残ったものの内訳」の範囲外の4つと r/ | 壊れた印が出る。そろえるなら透明の絵で枠の地を見せる（動画の絵は 2026-12-19〈CHAT-1219-SRV-70〉で決めた形）。変わるのは番組・卓・title/ 期・トップ・pro/ の個別 |
| G3-06 並べ替えの表示 | 未決 | pro/ の一覧の5列。押す前・hover・押した後で、字の色・太さ・地・印がどれも同じ。`aria-sort` だけが変わる | **どの列で並べたかが見えない。** 形は決まっていないので見本が要る。変わるのは pro/ の一覧だけ |
| G3-08 読み込み中の見え方 | 解消済み | JS を 2.5 秒遅らせても、前後でページの高さが同じ（pro/ 58,552px、live/・log/・title/・saikyo/ 対戦・成績詳細も同じ） | ページ送りのある表の廃止（2026-11-03〜12-05） |
| G4-04 ページ送りの後の位置 | 解消済み | ページ送りは 0 か所 | 同上 |
| G2-11 文字を大きくしたときの表（コメント） | 解消済み | `jpml_pros` は廃止。pro/ の一覧・ランキング・SNS・比較は、文字を2倍にしても横にはみ出さない。about/ のクレジットの表は測った時点で 212px はみ出したが、取り込み後に測り直すと 0 | 2026-12-05 に pro/ へ移った。about/ は 2026-12-23（CHAT-1223-ALY-01）で直った |
| G5 `jpml_pros`・`video_live`・`jpml_links` の冒頭 | 解消済み | ページを廃止。代わりの pro/・live/・jpml/ は 28px の題名が最初に出る | 2026-10-19〜12-05 |
| G5 `title/`・`saikyo/`・`live/` の冒頭 | 解消済み | 28px の題名、検索欄か入口の行の順。左寄せと右の空きは無い | #669（2026-11-05）ほか各ページの作り直し |
| G5 `resource_efficiency` の冒頭 | 決まっている | 16px の題名のすぐ下にグラフ | #152 |
| G5 共通: 何のページかの一文を冒頭に | 未決 | 題名は全種類にある。説明の一文はどのページも末尾（`.mj-lead`） | 困らない（題名で分かる）。変えるなら全種類 |
| N1 順位変動の組み立て | 決まっている（別の issue） | 旧ページの生成は消えた。旧い既定値（`houou_race.html`・`houou_race.js`）は `scripts/lib/houou_race.py` に残る | #614。見た目は変わらない |
| N2 期が1つの選手の通算のグラフ | 未決 | wrcr/ の1期だけの選手で「ベスト」と「ワースト」が同じ値で、上下 6px 差に重なる | **字が重なって読めない。** 期が1つなら「最高」だけにするのが自然。変わるのは4大会の個人成績 |
| N3 今の節の `aria-current` | 解消済み | `aria-current="step"` が付く | `assets/league_race.js` |
| N4 「選手を探す」部品の共通化 | 未決（コードだけ） | `assets/saikyo.js` は別に持つ | 見た目は変わらない。#614 の仲間 |
| N5 ランキングの行・順位付けの共通化 | 未決（コードだけ） | `generate_houou_pages.py` と `generate_saikyo_pages.py` に同じ名前の関数が別にある | 同上 |
| N6 入力欄のフォーカス枠 | 解消済み | どちらも 2px の紺・外へ 1px で、見た目は同じ（付ける要素だけ違う） | ― |
| N7 図の部品の大きさ | 未決 | 選手の丸 28px、節のボタンの高さ 36px | 困らない（基準の 24px は満たす）。44px にすると図の行が増える。変わるのは順位変動の4つ |
| N8 写真が無いときの丸 | 解消済み | 写真が読めてから付ける。失敗させた jwrc/ で 93 個すべてに頭の1字が見えた | `assets/league_race.js` |
| N9 年度別・対戦の配置 | 解消済み | 幅 400px の中央寄せ | #669。パンくずの下線だけ残る（#528 の行） |
| N10 開催中の年度の空の行 | 未決 | 2026 は最強位が決まり、今は出ていない。生成の形は同じなので、次の年度を足すと、また年号だけの行になる | 1年のうち長く出る。灰色の「開催中」を足せば済む。変わるのは saikyo/ 年度別 |
| D1 個人成績の題 | 未決 | 選手を選ぶと、4大会は「成績詳細」、最強戦は「個人成績」。見出しとパンくずはどちらも「個人成績」 | 困らない。そろえるなら「個人成績」。変わるのは4大会の個人成績（ブラウザのタブの字だけ） |
| D2 最強戦の題に連盟の名前が無い | 未決 | 今も無い | 連盟の大会ではないので、このままで正しい |
| D3 率の書式 | 決まっている | 最強戦 `.704`、jwrc/ `0.833` | #633 |
| D4 「勝率」と「通過率」 | 未決 | 今も別 | 数え方が違うので、名前も別でよい |
| D5 「回」と「期」 | 決まっている | 今も別 | docs/decisions/saikyo.md（2026-10-27） |
| D6 「（在籍者のみ）」と時点の書き方 | 決まっている | 今も別 | docs/decisions/saikyo.md（全出場者が対象） |
| D7 ランキングの名前の高さ | 未決 | 名前 24px。行の全体（56px）を押せる | 困らない |
| D8 上限の定数が別 | 未決（コードだけ） | 同じ値（50・55）を2か所に持つ | 見た目は変わらない |

### 3. 未決の行の分け方

| 分け | 行 | おすすめ |
|---|---|---|
| 値をそろえるだけで済む | ① live.js の拾い残し（#411）、② 代わりの絵が無い画像を透明の絵に（G3-04。r/ を除く）、③ パンくずの下線、④ `color-scheme`、⑤ フォーカスの枠、⑥ 404 の h1 を 28px/700、⑦ log/・live/ 入口の h2 を 16px、⑧ 小さい絵の角丸を 6px、⑨ 影の変数を1か所に、⑩ 比較の表の押せる範囲、⑪ 個人成績の題（D1） | ①②を先に直す（壊れた印が実際に見える）。③〜⑪は1本にまとめる。②は再生成が要る。①は JS だけで済む |
| 見本を並べて平野さんに見てもらう | ⑫ pro/ の並べ替えの印（G3-06）、⑬ 期が1つのグラフ（N2）、⑭ 開催中の年度の行（N10）、⑮ 紺の塗りのボタンの形 | ⑫を先に（今はどの列で並べたか分からない）。⑬は「最高」だけ、⑭は灰色の「開催中」、⑮は start/ の角丸 12px・48px をおすすめの案にする |
| そのままでよい | 色のトークン化、灰色のパレット、入力欄の枠の濃さ、番組の一覧の h1、start/ と番組の h2、G5 の冒頭の一文、N4・N5・D8（コードだけ。#614 で触るときに）、N7、D2、D4、D7 | 直さない。入力欄は、虫眼鏡と欄の中の文で見分けられることを design.md の「3:1」の段に例外として書く |

- 「決まっている」のうち、実装が残るのは D22 の `.mj-lead` の置き場所（番組の一覧4つと卓2つ）だけ。同じ日の CHAT-1223-ALY-01 で、同じ内容の案5は採用の番号に挙がっていない（却下ではない）
- 止めた・飛ばした issue は無い。G3-04 の「上部の大きい絵」は、①を直しても大小とも失敗したときに残るので②に入れた
- 取り込みの衝突: `docs/decisions/site-review.md` の末尾に、ALY-01 とこの指示の節が両側から足されて衝突した。両方を残し、ALY-01 → SRV-94 の順に並べた。衝突の印は0
- 測った後に cloudflare へ入った ALY-01 の変更は、about/ の表と成績詳細の行に反映した。`assets/live.js` は変わっていない。ほかの行は測り直していない

### 測定のスクリプト（#411 の直しの確かめに使う分）

`pages.js`:

```javascript
// 型ごとの1〜2ページ。do はページの中で押す・入れる操作
const N = encodeURIComponent('佐々木寿人')
module.exports = [
['トップ', '/', 'top'], ['live/ 入口', '/live/'], ['live/ 大会', '/live/jwrc/'], ['live/ まとめ', '/live/gpmax/13.html'], ['live/ まとめ', '/live/pro-queen/15.html'],
['live/ 卓', '/live/joryu-nihon-series/2024/q.html'], ['live/ 卓', '/live/ourai/10/b16-d.html'],
['title/ 入口', '/title/'], ['title/ 大会', '/title/houou/'], ['title/ 大会', '/title/ourai/'], ['title/ 期', '/title/judan/39.html'], ['title/ 期', '/title/ourai/12.html'],
['saikyo/ 入口', '/saikyo/'], ['saikyo/ 年度', '/saikyo/2026/'], ['saikyo/ 年度', '/saikyo/2019/'], ['saikyo/ 卓', '/saikyo/2017/20171210-s1-a.html'], ['saikyo/ 卓', '/saikyo/2015/20150711-s1-a.html'],
['saikyo/ 年度別', '/saikyo/years/'], ['saikyo/ 対戦', '/saikyo/vs/'], ['saikyo/ ランキング', '/saikyo/ranking/pass-rate/'], ['saikyo/ 個人成績', '/saikyo/players/?name=' + N],
['houou/ 入口', '/houou/'], ['houou/ リーグ表', '/houou/leagues/'], ['houou/ 個人成績', '/houou/players/?name=' + N], ['houou/ 順位変動', '/houou/race/'], ['houou/ 予想', '/houou/forecast/'], ['houou/ ランキング', '/houou/ranking/total/'],
['ouka/ 入口', '/ouka/'], ['ouka/ リーグ表', '/ouka/leagues/'], ['ouka/ 個人成績', '/ouka/players/'], ['ouka/ 順位変動', '/ouka/race/'], ['ouka/ ランキング', '/ouka/ranking/total/'],
['jwrc/ 入口', '/jwrc/'], ['jwrc/ 個人成績', '/jwrc/players/?name=' + N], ['jwrc/ 順位変動', '/jwrc/race/'], ['jwrc/ ランキング', '/jwrc/ranking/total/'],
['wrcr/ 入口', '/wrcr/'], ['wrcr/ 個人成績', '/wrcr/players/'], ['wrcr/ 順位変動', '/wrcr/race/'], ['wrcr/ ランキング', '/wrcr/ranking/total/'],
['pro/ 一覧', '/pro/'], ['pro/ 個人', '/pro/hisato.sasaki.22/'], ['pro/ 個人', '/pro/jenn.22/'], ['pro/ SNS', '/pro/sns/'], ['pro/ SNS', '/pro/sns/joined/'], ['pro/ 年', '/pro/ai.fujita.37/2026/'], ['pro/ 比較', '/pro/compare/?a=hisato.sasaki.22&b=ai.fujita.37'],
['帰り道 一覧', '/wayhome/'], ['帰り道 各話', '/wayhome/8w7SW0XgX64.html'], ['帰り道 各話', '/wayhome/76OsWTSSnso.html'],
['Mつく 一覧', '/mtsuku/'], ['Mつく 各話', '/mtsuku/2FOsXsIqTAA.html'], ['女流勉強会 一覧', '/study/'], ['女流勉強会 各話', '/study/Ec9ysd6onvM.html'], ['プロテスト 一覧', '/exam/'], ['プロテスト 各話', '/exam/lGPjKHDAlzw.html'],
['log/', '/log/'], ['quiz/ 今日', '/quiz/'], ['quiz/ 過去', '/quiz/2026-12-16/', 'quiz'], ['calendar/', '/calendar/', 'cal'], ['start/', '/start/'], ['r/', '/r/'], ['jpml/', '/jpml/'], ['about/', '/about/'],
['404', '/404.html'], ['辞書', '/resource_dictionary.html'], ['対局の効率', '/resource_efficiency.html'], ['成績', '/rh_results.html'], ['成績詳細', '/rh_results_detail.html'],
]
```

`broken.js`（`for g in 0 1 2 3; do node broken.js $g & done; wait`、約1分）:

```javascript
// 外の画像にすぐ 404 を返し、自前の JS の応答を遅らせ、壊れた画像の印のまま残る写真を数える。
// 使い方: node broken.js <0-3 の組> 。条件 now=今のコード、ctl=実行前に失敗した画像を拾う処理だけを止めた比べ
const { chromium } = require('playwright'), fs = require('fs'), path = require('path')
const PAGES = require('./pages.js'), ROOT = '/home/user/mj', G = Number(process.argv[2]), DELAY = 1500
const T = { html: 'text/html; charset=utf-8', js: 'text/javascript', css: 'text/css', json: 'application/json', svg: 'image/svg+xml', png: 'image/png', gif: 'image/gif', ico: 'image/x-icon' }
const probe = () => {
	const vis = (e) => { const r = e.getBoundingClientRect(); const c = getComputedStyle(e); return r.width > 0 && r.height > 0 && c.visibility !== 'hidden' && c.opacity !== '0' }
	const sel = (e) => { const a = []; for (let x = e; x && x !== document.body && a.length < 3; x = x.parentElement) { a.unshift(x.tagName.toLowerCase() + (x.className && x.className.baseVal === undefined ? '.' + String(x.className).trim().split(/\s+/)[0] : '')) } return a.join('>') }
	const im = [...document.images], bad = im.filter((i) => i.complete && i.naturalWidth === 0 && i.getAttribute('src'))
	const bg = [...document.querySelectorAll('body *')].filter((e) => /url\("?https?:\/\/(?!127)/.test(getComputedStyle(e).backgroundImage))
	const cnt = {}
	bad.forEach((i) => { const k = (vis(i) ? '' : '(見えない)') + sel(i) + ' ' + new URL(i.src, location).host + ' alt=' + (i.alt ? 'あり' : '空'); cnt[k] = (cnt[k] || 0) + 1 })
	return { img: im.length, bad: bad.length, badVis: bad.filter(vis).length, cnt, initial: document.querySelectorAll('.is-initial').length, bg: bg.length, bgSel: bg.slice(0, 1).map((e) => sel(e) + ' 字=' + getComputedStyle(e).color + ' "' + e.textContent.trim().slice(0, 0) + '"'), pend: im.filter((i) => !i.complete).length }
}
;(async () => {
	const b = await chromium.launch(), out = [], jobs = []
	for (const [i, [k, u, op]] of PAGES.entries()) {
		if (i % 4 !== G) { continue }
		for (const w of [390, 1280]) { for (const c of ['now', 'ctl']) { jobs.push(async () => {
			const p = await b.newPage({ viewport: { width: w, height: 844 }, userAgent: 'mj-internal' })
			const errs = []; let n404 = 0; p.on('pageerror', (e) => errs.push(String(e)))
			await p.route('**/*', async (r) => {
				const x = new URL(r.request().url())
				if (x.host !== 'mj.test') { if (r.request().resourceType() === 'image') { n404++; return r.fulfill({ status: 404, body: '' }) } return r.abort() }
				let f = path.join(ROOT, decodeURIComponent(x.pathname)); if (f.endsWith('/')) { f += 'index.html' }
				if (!fs.existsSync(f)) { return r.fulfill({ status: 404, body: '' }) }
				let body = fs.readFileSync(f); const e = f.split('.').pop()
				if (e === 'js') {
					if (c === 'ctl') { body = String(body).replace(/naturalWidth === 0/g, 'naturalWidth === -1').replace(/naturalWidth !== 0/g, 'naturalWidth !== -1') }
					if (!f.endsWith('/navbar.js')) { await new Promise((s) => setTimeout(s, DELAY)) } // navbar.js は body の先頭の同期の読み込みで、遅らせると写真の要求ごと後ろへずれる
				}
				return r.fulfill({ body, contentType: T[e] || 'application/octet-stream' })
			})
			try {
				await p.goto('http://mj.test' + u, { waitUntil: 'load', timeout: 40000 }); await p.waitForTimeout(500)
				if (op === 'quiz') { for (const s of await p.$$('main button')) { await s.click({ timeout: 500 }).catch(() => {}) } }
				if (op === 'cal') { await p.fill('#cal_players_q', '佐々木').catch(() => {}); await p.waitForTimeout(1800) }
				if (op === 'top') { const q = await p.$('main input[type=search], main input[type=text]'); if (q) { await q.fill('佐々木').catch(() => {}) } await p.waitForTimeout(1000) }
				await p.evaluate(async () => { document.querySelectorAll('details').forEach((d) => { d.open = true }); const h = document.documentElement.scrollHeight, st = Math.max(700, h / 60); for (let y = 0; y < h; y += st) { scrollTo(0, y); await new Promise((s) => setTimeout(s, 15)) } document.querySelectorAll('img[loading=lazy]').forEach((i) => { i.loading = 'eager' }) })
				await p.waitForTimeout(700)
				out.push({ k, u, w, c, n404, errs, ...(await p.evaluate(probe)) })
			} catch (e) { out.push({ k, u, w, c, err: String(e).slice(0, 200) }) }
			await p.close()
		}) } }
	}
	await Promise.all([0, 1, 2, 3].map(async () => { while (jobs.length) { await jobs.shift()() } }))
	fs.writeFileSync(`broken_${G}.json`, JSON.stringify(out)); await b.close()
})()
```

## 報告

- 状態: 判断待ち（測定と表は済み。サイトのファイルは変えていない） / 続き: CHAT-1223-SRV-95 / 続き: CHAT-1223-SRV-96 / 続き: CHAT-1223-SRV-97
- ブランチ: work/1223-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SRV-94.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-srv
- 確認用URL: なし
- マージ: ログと決定のみ
- issue: #411・#528・#529（着手と結果のコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - #411 はまだ閉じない。前提と違い、`assets/live.js` だけは直しが残っていて、JS より先に失敗した動画の絵が live/ の全 1,175 ページで壊れた印のまま残る。直す範囲は live.js の拾う対象を足すだけで、再生成は要らない。直した後に閉じるのがおすすめ
  - #528・#529 の未決の行の分け方（経過の「3. 未決の行の分け方」）でよいか。おすすめは、まず①②（live.js・代わりの絵が無い画像）を1本で直し、③〜⑪の値をそろえる直しを次の1本、⑫〜⑮は見本を並べる1本にする
  - 「そのままでよい」に分けた行を、直さないと決めてよいか。決まれば、上の3本が済んだところで #528 と #529 を閉じられる
- 未確認の項目:
  - 実機の iPhone・Android での壊れた印の見え方（手元の Chromium と WebKitGTK だけ）
  - 各種類1〜2ページの値なので、同じ種類の中の例外は拾えていないことがある（代わりの絵の有無だけは全ページを数えた）
- エラー: 決定の文書の取り込みで衝突1件（決まった形で解いた）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/78274806.md
