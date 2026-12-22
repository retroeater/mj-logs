# CHAT-1223-PFM-03

- 着手日時: 2026-12-23
- 対象issue: #798
- ブランチ: work/1223-pfm
- 着手時HEAD: 4c924aef30

## 指示

【Claude作成】Claude Code 向け指示：ページの重さに目安を設けて超えたら警告し、検索データの先読みを測って効くところに入れる

Chat-Ref: CHAT-1223-PFM-03

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-pfm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
パフォーマンスの改善案（#798）の案4・案9 を進める。案4 は、ページが知らないうちに重くなるのを早めに気づけるようにする。案9 は、検索欄に触れてから結果が出るまでの待ちを減らす。あわせて、2026-12-23 に決まったことを記録する。

### 決定（平野さん。日付のないものは 2026-12-23）
- 案4（ページの重さに上限を設け、check-assets で警告する）・案9（検索データを手の空いた時間に先読みする）は採用（2026-12-22、docs/decisions/site-review.md の CHAT-1222-PFM-01 の節）
- 案2（/pro/ のトップの検索で、描く行を絞る）は「直さない」。docs/decisions/pros.md の CHAT-1213-PRP-181 の決定をそのまま残す
- 案15（/pro/ の一覧も最初の60件だけ HTML に置く）は採らない。今のまま全員を HTML に置く
- 案5（版の印と長いキャッシュ）・案6（JS の圧縮）・案11（押した反応の統一）は SRV の系列が受け持つ。PFM では指示を出さない
- CHAT-1223-PFM-02 で本番に入れた /log/ と /live/ を iPhone で見て問題なし（/log/ の写真がぼやけない、/live/ で「十段戦」と打って行が出る、行を押して戻ると欄と行が残る、の3点への返事）

### 前提（チャット側。平野さんの決定ではない）
- 案2 を直さないので、/pro/ のトップの検索は「1字ごとの描き直しは 200ms 以下」（docs/notes/self-review.md の P4）の例外になる。チャット側の計測は、CPU 6倍・390px・1回で、1字目 712ms・全消し 816ms。平野さんが iPhone の実機で重さを気にならなかったことが 12/13 の決定の理由。例外であることと理由を、P4 の行から辿れる場所（docs/notes/pro-pages.md など）に1行書く。P4 の規則そのものは変えない
- 案15 を採らない理由としてチャット側が示したもの: 選手ページへのリンクが HTML から 1,000件以上減る、絞り込みと並べ替えに全員のデータが要る
- 案4 の形（チャット側の案。実物に合わせて変えてよい）:
  - `scripts/check_asset_limits.py` に、公開される HTML の大きさ（gzip -9）の検査を足す。目安を超えたら `::warning::` を出すだけで、失敗にはしない（終了コードを変えない）。Cloudflare の上限の判定（80% で警告・100% でエラー）とは分ける
  - 目安の値の案: ふつうのページは 30,000 バイト。今の時点で超えている4ページは個別の値にする

| ページ | 今の大きさ（gzip -9、origin/cloudflare 4508355200） | 目安の案 |
|---|---:|---:|
| pro/index.html | 99,079 | 115,000 |
| live/index.html | 74,010 | 85,000 |
| saikyo/vs/index.html | 67,555 | 78,000 |
| saikyo/players/index.html | 65,092 | 75,000 |
| ほかの全ページ（今の最大は index.html の 21,135、次が rh_results_detail.html の 18,299） | — | 30,000 |

  - 値は定数にまとめ、超えたときの文に「軽くするか、増えた理由を確かめて目安を上げる」と書く
  - 4,400 枚余りを毎回圧縮しないよう、元の大きさが目安以下のページは圧縮しない
  - `regenerate.py` も最後に `check_asset_limits.main()` を呼ぶので、毎日の再生成でも警告が出る。その警告が朝の報告などで見える所に届くかは（要確認）。届かなければ、新しい仕組みは足さずに報告に書く
- 案9 の形（チャット側の案）:
  - 候補は `title/`（`assets/title.js` の `load()` が欄の focus で `title/search.json` を読む。gzip 31,694 バイト）。ほかに `calendar/`・`quiz/`・`houou/` などの、欄に触れてから `pro/search.json`（56,334 バイト）などを読むページがあれば挙げる
  - 対象にしないもの: `live/search.json`（106,322 バイト。案3 で HTML を軽くした意味が無くなる）、`log/search.json`（237,969 バイト。案13 で分割してから考える）、開いたときに既に読んでいるページ（`pro/` のトップ）
  - 先に測り、効くページにだけ入れる。検索しない人にもデータを読ませることになるので、効き目が小さいなら入れないほうがよい
  - 入れる形の案: 読み込みが済んだ後の手の空いた時間に1回だけ読む。`requestIdleCallback` は iPhone の Safari に無いことがあるので、無いときの代わりの形を持つ。`navigator.connection.saveData` が真なら読まない。先読みの失敗では画面に何も出さず、欄に触れたときに今までどおり読み直す

## 手順
1. **案4**: 検査を足し、検査のテストを足す（目安ちょうど・1バイト超え・個別の値のあるページ・終了コードが変わらないこと）。実物で流して、今の全ページで警告が 0件であること、わざと目安を下げると警告が出ること、増えた所要の時間をログに書く。説明の文書（docs/notes/static-generation.md の `check_asset_limits.py` の項など）を直す
2. **案9**: 候補のページごとに、CPU を6倍遅く・下り 1.6Mbps・RTT 150ms・390px の条件で、欄に触れてすぐ1字打ってから候補か結果が出るまでの時間を、今の形と先読みした形で各5回以上測る。中央値で 200ms 以上縮むページにだけ先読みを入れ、縮まないページは入れずに値を報告に書く（どのページも縮まなければ、案9 は「入れない」を推奨として報告する）
   - 入れたページでは、最初の表示（LCP）と、読み込みの直後の操作が遅くならないことを確かめる
   - 先読みの途中で欄に触れても二重に読まないこと、先読みが失敗しても検索が使えることを、検査に足す
3. **記録**: 上の決定を docs/decisions（site-review.md。案2・案15 は pros.md にも）に書く。#798 の表を直す（案2「直さない」、案4・9 の状態、案5・6・11「SRV が受け持つ」、案15「採らない」）。#798 と #105・#261 などほかの issue は閉じない
4. 差分のレビュー（docs/notes/self-review.md）を受け、check-assets を作業ブランチで手動実行する。見た目は変えないので、画像は要らない

## 止まる条件
- 前提の場所・作りが実物と食い違い、目的どおりに直せない（行番号のずれや、案の形が実物に合わないだけなら止まらず、同じ目的の別の形を選んで報告に書く）
- #798 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、`scripts/check_asset_limits.py`、または `assets/title.js` の `load()`・focus の行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる案だけ外して進め、外したものと理由を報告に書く。両方が重なるときだけ止まる）。work/1222-uix が `assets/title.js` を変えていることは分かっている（0件の文言とボタン）
- 目安の値が、今の実物で既に超えるページを含む（表の値と実物の差が 5% を超えるときは、値を変えずに報告する）
- 新しい依存・新しいワークフロー・CSP の変更・全ページの再生成が要る

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、案4 の目安の値と、案9 をどのページに入れたか（または入れないか）を、測った値を添えて書く
- マージは冒頭の「マージ:」の行のとおり（ログと決定だけは、CLAUDE.md「作業ログ」節のとおり cloudflare へ入れてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし、#798 は open で他セッションの着手中コメントなし
- 未マージの work/ ブランチで `scripts/check_asset_limits.py` を変えているものは無い。`assets/title.js` は work/1222-uix だけが変えている（0件の文言とボタン。`load()`・focus の行は変えていない）ので両方の案を進めた。work/1223-wkp-photo は `scripts/regenerate.py` を変えているが、こちらは変えない
- HEAD 4c924aef30 の実測（gzip -9）: pro 98,749・live 74,308・saikyo/vs 67,422・saikyo/players 64,980・index.html 21,058・rh_results_detail.html 18,093。表との差は最大 1.1% で、どれも目安の中

### 案4（ページの重さの目安）

- `scripts/check_asset_limits.py` に `PAGE_TARGET`（30,000）・`PAGE_TARGETS`（4ページ）・`heavy_pages()`・`page_warnings()` を足した。値は指示の案のまま
- 実物で流して「HTML の重さの目安（#798）を超えたページ: 0件」、終了コード 0
- わざと下げた（ふつう 20,000・pro 90,000）とき: index.html と pro/index.html の2件で `::warning::` が出て、終了コード 0
- 増えた時間: 0.34秒（公開される HTML 4,443枚のうち圧縮するのは190枚。もとの検査は 0.27秒）
- 朝の報告に届くか: 届かない。`regenerate.py` の警告は再生成の実行のページ（注釈）とジョブのサマリに出るが、`scripts/morning_report.py` がログを読むのは失敗したジョブだけ。新しい仕組みは足していない

### 案9（検索データの先読み）

候補は、33ページを開いて欄に触れ、JSON の要求を見て洗い出した。

| ページ | 触れて読むもの | gzip -9 | 扱い |
|---|---|---:|---|
| title/ | title/search.json | 31,694 | 測った |
| calendar/ | pro/search.json | 56,334 | 測った |
| quiz/ と日ごとのページ | quiz/json/players.json | 28,876 | 測った（quiz/ で代表） |
| houou/forecast/ | houou/forecast/players.json | 59,324 | 測った |
| 共通ナビの AI 検索（全ページ） | pro/search.json と欄の JS | 56,334 ほか | 測ったが入れない |
| live/ | live/search.json・pro/search.json | — | 指示の対象外 |
| log/ | log/search.json | — | 指示の対象外 |
| 各大会の個人成績・pro/・pro/compare/・start/ | 開いたときに読んでいる | — | 対象外 |

測り方: headless の Chromium、390px、CPU 6倍・下り 1.6Mbps・RTT 150ms、外部の画像は止め、手元のサーバが gzip で配る。欄に触れてすぐ「佐」を入れ、候補か結果の1行目が出るまで（ms）。実装の前に、触れて読み終えてから測る形で先読みを模した値（各5回）:

| ページ | 今 | 先読み | 縮む（中央値） |
|---|---|---|---:|
| title/ | 509/469/476/448/472 | 217/202/198/208/230 | 264 |
| calendar/ | 621/601/607/613/580 | 86/100/103/96/98 | 509 |
| quiz/ | 450/428/416/465/426 | 52/70/49/77/79 | 358 |
| houou/forecast/ | 619/658/660/653/673 | 97/133/70/100/105 | 558 |
| 共通ナビの AI 検索 | 1107/1092/1126/1129/1053 | 648/652/639/637/634 | 468 |

- 4ページとも 200ms 以上縮むので入れた。共通ナビの AI 検索も縮むが、入れると 4,400枚余りのすべてで、使わない人にも 56KB と欄の JS を読ませることになるので入れていない
- 形: `assets/search_match.js`（4ページとも読んでいる）に `prefetch(win, load)` を足し、各ページの1回だけ読む処理を渡す。HTML は変わらない。`requestIdleCallback` が無ければ読み込みの1秒後
- 失敗したら読み直すため、`assets/league.js` の `loadIndex()` は失敗を覚え続けないようにした（各大会の個人成績と pro/ の候補も、読めなかった後に触れ直せば読み直すようになる）
- title/ が先読みの後も 209ms なのは、打ってから 120ms 待って反映する今の作りのため

実装したものを、開くところから同じ条件で測った値（各5回、中央値。「直後」は読み込みが済んですぐ、「2.5秒後」は読み込みの2.5秒後に触れる）:

| ページ | LCP 前→後（直後の回） | LCP 前→後（2.5秒後の回） | 直後に触れる 前→後 | 2.5秒後に触れる 前→後 |
|---|---|---|---|---|
| title/ | 1,068→1,268 | 1,292→1,248 | 520→476 | 478→209 |
| calendar/ | 888→908 | 852→808 | 640→609 | 609→100 |
| quiz/ | 856→864 | 872→900 | 413→300 | 445→78 |
| houou/forecast/ | 952→944 | 976→912 | 835→795 | 664→101 |

- LCP は遅くなっていないと見た。先読みは読み込みが済んだ後に始まり、LCP はその前に決まる。title/ の直後の回の 200ms の差は、同じページの 2.5秒後の回では逆向きで、ばらつきの幅
- 打った瞬間の処理は前後とも 23ms 以下
- `requestIdleCallback` を消した形（iPhone の Safari に相当）でも、読み込みの約1秒後に読み始めた（quiz/ は約1.3秒後）。画面が塞がる最長は title/ 17〜19 → 57〜60ms、calendar/ 12〜19 → 44〜47ms、quiz/ 68〜86 → 58〜76ms、houou/forecast/ 196〜231 → 171〜176ms（quiz/ と forecast/ の値はもともとの描画のもの。各2回）
- quiz/ の「直後」の1回目の測定は、面ができる前に打っていて前後とも結果が出なかった（約12秒で打ち切り）。欄が出てから打つ形に直して測り直した値を載せた

### 検査

- 足したもの: `test_check_asset_limits.py`（目安ちょうど・1バイト超え・個別の値・終了コード・圧縮しない条件・個別の値のページが実在すること）、`prefetch.test.js`（待ち方・saveData・title/）、`calendar.test.js`・`quiz.test.js`・`forecast_pick.test.js`（途中で触れても二重に読まない・失敗しても検索が使える）
- `calendar.test.js` の仮の `window` に `document` と `requestIdleCallback` を足した（先読みが読むため。既存の期待値は変えていない）
- 写しから失敗のときの直し3つと `?name=` の判定を抜くと、それぞれの検査が落ちた
- 全件（1730f5cd62）: `scripts/run_tests_parallel.py` 3,871件 OK、`node --test scripts/tests/js/*.test.js` 401件 pass・0 fail
- check-assets の手動実行: run 51114167048 success（80c9d0707e）、run 51114708881 success（1730f5cd62）

### 差分のレビュー（新しい文脈のサブエージェント、2回）

| 指摘 | 扱い |
|---|---|
| houou/forecast/ を `?name=` で開くと players.json を2回要求する（assets/league.js） | 直した（1730f5cd62。`?name=` のときは先読みしない） |
| calendar/ は、先読みの途中で欄に触れた後に失敗すると開き直すまで読み直さない（assets/calendar.js） | 意図どおり（欄に触れて始めた読み込みの失敗と同じ、前からの動き）。文書に書いた |
| 文書の「個人成績は開いたときに読んでいる」は選手を選んでいない画面だけ | 直した（1730f5cd62） |
| サマリに超えたページの名前が出ない | 直した（1730f5cd62） |
| 警告の文が、ふつうのページの直し方を示していない | 直した（1730f5cd62） |
| 検査の `watchPrefetch()` が2つのファイルにある | 見送り（検査の中だけの重なりで、短い） |

2回目は 1730f5cd62 の差分だけを見せて、指摘なし。

### 記録

- docs/decisions/site-review.md・pros.md に決定を足した
- /pro/ のトップの検索が P4 の例外であることを docs/notes/pro-pages.md「トップ」に書き、self-review.md の P4 の行から辿れるようにした（規則は変えていない）
- #798 の本文の表を直し、結果をコメントした

## 報告

- 状態: 判断待ち / 続き: CHAT-1223-PFM-04
- ブランチ: work/1223-pfm
- ログ: https://github.com/retroeater/mj/blob/work/1223-pfm/docs/logs/CHAT-1223-PFM-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-pfm
- 確認用URL: なし（見た目は変わらない）
- マージ: 未（指示どおり判断待ち）
- issue: #798（表を直し、結果をコメント。閉じていない）
- 判断が必要なこと:
  1. 案4 と案9 を cloudflare へマージしてよいか。推奨: マージする。HTML は変わらない
  2. 案4 の目安の値は案のままでよいか。推奨: このまま。ふつうのページ 30,000 バイト（今の最大は index.html の 21,058）、pro/ 115,000（今 98,749）、live/ 85,000（今 74,308）、saikyo/vs/ 78,000（今 67,422）、saikyo/players/ 75,000（今 64,980）。今の警告は0件
  3. 案9 を入れた4ページはこれでよいか。推奨: このまま。欄に触れてすぐ1字打ってから結果が出るまで（中央値）は、title/ 478 → 209ms、calendar/ 609 → 100ms、quiz/ 445 → 78ms、houou/forecast/ 664 → 101ms。代わりに、検索しない人にも1回 29〜59KB を読ませる。触れてから打つまでに間があれば、体感の差はこれより小さい
  4. 共通ナビの AI 検索（全ページ）には先読みを入れていない。推奨: 入れない。468ms 縮むが、全ページで使わない人にも 56KB を読ませることになる
  5. 案4 の警告は朝の報告に届かない（実行のページとジョブのサマリに出るだけ）。推奨: まずこのまま使い、見落としが起きたら朝の報告に足す
- 未確認の項目:
  - iPhone の Safari の実機での先読み（`requestIdleCallback` を消した Chromium で代わりに確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 08fe82ca）: https://github.com/retroeater/mj-logs/tree/main/guide/08fe82ca

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/08fe82ca/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
