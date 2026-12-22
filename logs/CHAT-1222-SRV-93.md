# CHAT-1222-SRV-93

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-js
- 着手時HEAD: 1baacdda31

## 指示

【Claude作成】Claude Code 向け指示：段4の最初の測定（読むだけ）: 自前の JS を圧縮したときの減りと、HTML のコメントの種類と量

Chat-Ref: CHAT-1222-SRV-93

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-srv-js を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#734 の段4（版の印と長いキャッシュ）に入る前に、自前の JS を圧縮する値打ちがあるかを平野さんが決められる数字を出す。あわせて、段4の測定に含めると決めてある HTML のコメントの種類と量も数える。サイトのファイル・生成スクリプト・ワークフローは変えない。

### 決定（2026-12-22、平野さん）
- 58問目は A: 2本目（アイコンの差し替え）を待つ間に、段4の JS の圧縮の測定を先に進める。測るだけで、入れるかどうかは結果を見て決める
- 54問目は A: 連盟プロの絞り込みの SNS（X・note・YouTube）は、アイコンをやめて3つとも文字にする。docs/decisions/pros.md の 2026-12-07 の「アイコンだけで出す」決定を置き換える。直すのは2本目
- 55問目は A: X と YouTube の公式の素材は、平野さんがダウンロードしてチャットに添付する（添付済み。使うファイルは2本目の指示に書く）
- 56問目は A: X と YouTube のアイコンは公式の色にする。明るい配色は黒、暗い配色は白。成績詳細の X を字の色にする決定（2026-12-19、CHAT-1219-SRV-73）を置き換える。直すのは2本目
- 57問目は A: 2本目は、プレビューを平野さんが見てからマージする

### 前提（チャット側。平野さんの決定ではない）
- 既決（docs/decisions/site-review.md）: (1) minify は、HTML はしない。JS は段4の最初に、圧縮後の減りを測ってから決める（「2026-12-18（CHAT-1218-SRV-65。2026-12-11 の決定の記録）」の節）。(2) HTML のコメントは、段4の測定で種類と量を数え、内部の事情が読めるものだけを洗い出してから直す（「2026-12-19（CHAT-1219-SRV-67）」の節）
- docs/notes/cloudflare.md「検討して見送った技術(2026-09-09〜10)」の minify の却下は、上の 2026-12-11 の決定より前のもの。この指示では直さず、食い違いとしてログに書く（圧縮の採否が決まってから直す）
- 2026-12-22 15:25 ごろの cloudflare では、公開の自前の JS（vendor を除く）は最大が `assets/league.js`（102,754 バイト、gzip -9 で 33,266）、次が `assets/pro.js`（64,984、20,254）。数は実物で取り直す
- `style.min.css` では、コメントと空白を落とすだけで gzip がおよそ3分の1になった（docs/notes/perf-baseline.md）。JS で同じ程度に減るかを確かめるのが今回の中心
- 圧縮の道具（terser・esbuild など）は、測るためだけに、リポジトリの外の作業ディレクトリに入れて使ってよい。リポジトリの依存には足さない。使った名前と版をログに書く

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。公開の自前の JS（`.assetsignore` で外れるもの・vendor・`workers/`・`.github/` を除く）を全件挙げ、1ファイルずつ、そのまま・gzip -9・brotli 11 の大きさを次の3通りで測って全件の表にする。(A) 今のまま (B) コメントと余分な空白だけを落とす（名前は変えない） (C) 名前の短縮まで行う（ページや別のファイルから呼ぶ名前は変えない設定）。本番の圧縮は brotli 11 より弱いので、本番の実際の転送量（UA に `mj-internal`）も (A) について測り、本番で減る量の見込みを出す
2. 利用者にどれだけ効くかを出す。(1) 代表のページ（トップ・pro/・pro/ の個別・live/・title/・houou/players/・saikyo/players/・log/・calendar/・帰り道の一覧と各話）で、最初に読む JS の合計が (A)(B)(C) でいくつになるかと、ページ全体の転送量に占める割合を表にする。(2) 遅い回線の見立てとして、docs/notes/perf-baseline.md と同じラボの条件があればそれで、(A) と (C) の読み込みの時間を同じ回数ずつ測って中央値とばらつきを書く（ばらつきに埋もれるなら、そう書く）。(3) (B)(C) の JS に差し替えたとき、`node --test scripts/tests/js/*.test.js` が通るかと、代表のページでエラーが出ないかを、作業ディレクトリの写しで確かめる。(4) 入れる場合の形を2〜3案、手間（`style.min.css` と同じくコミットするか、ページの参照を変える再生成の件数、衝突、テスト、デバッグのしやすさ、新しい依存の要否）と一緒に並べる
3. HTML のコメントを数える。公開の全 HTML の `<!-- … -->` を、同じ文面（値だけ違うものは1つの型）でまとめ、型・件数・合計のバイト数・gzip 後に減る見込み・書いている所（生成スクリプトか手書きのファイル）を全件の表にする。内部の事情（issue 番号・Chat-Ref・シートや作業の都合）が読めるものに印を付ける。`<!-- Bootstrap Navigation Bar -->` は2本目で消すので、その旨だけ書く。結果を #734 にコメントする

## 止まる条件
- #734 が閉じている、他セッションの着手中コメントがある（SRV の系列の、終わった指示のものは除く）
- `docs/logs/`・`docs/decisions/` のほかのファイルを変える必要が出た（2本目の決定を記録するときの、置き換えられた決定への「→ 置き換え」の追記は docs/decisions の中なので行ってよい）
- 決定の欄の置き換え先（2026-12-07 と 2026-12-19 の決定）が docs/decisions に見つからないか、中身が食い違う: 測定は最後まで進め、その追記だけ止めて報告に書く
- 本番へまとめて要求を送って、403 や 429 が返る（繰り返さず、本番の値は「未確認の項目」に回して進む）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、JS の圧縮を入れるかのおすすめと理由、内部の事情が読めるコメントの扱いの案を書く
- 決定を docs/decisions/site-review.md（54問目は pros.md）に記録する
- 測定に使ったスクリプトは、ログに全文か、perf-baseline.md のものを使ったならその名前を書く。リポジトリの `scripts/` には足さない
- マージは冒頭の「マージ:」の行のとおり（入るのはログと決定だけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-93.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし・#734 は open・ほかセッションの着手中コメントなし・指示欄の末尾は指示文の最後の行と一致。貼り付けの先頭の「document:」の1行は除いて写した
- リポジトリの外の作業ディレクトリに terser 5.51.4・esbuild 0.28.2・acorn を入れて測った。リポジトリの依存・サイトのファイルは変えていない

### 測り方

- 対象は `check_asset_limits.published_files()` の `.js` から vendor を除いた 26 本
- (A) 今のまま、(B) terser で `compress`・`mangle` を止めて出し直す（コメントと空白だけ）、(C) terser の `compress` と `mangle`（一番外側の名前は変えない。`world.js` はモジュールなので外側も短縮）
- 参考の (B0): コメントと、行頭・行末の空白・空行だけを落とす（改行は残す）。`style.min.css` のような、依存なしの自前のスクリプトで作れる形
- C を esbuild で作っても合計は 112,445 バイト（段4）で、terser の 109,470 とほぼ同じ
- 本番の転送量は、1本ずつ1秒空けて `mj-internal` で取った（403・429 なし。どれも brotli）。本番の合計 251,646 は、手元の brotli の段4の合計 250,203 と 0.6% の差。**本番で減る見込みは、B・C を段4で圧縮した値**で出す

### 1. ファイルごとの大きさ（バイト。gz＝gzip -9、br＝brotli 11、段4＝本番の見込み）

| ファイル | A そのまま | A gz | A br | A 本番の実測 | B そのまま | B gz | B br | B 段4 | C そのまま | C gz | C br | C 段4 | B0 段4 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `assets/league.js` | 102,754 | 33,830 | 28,533 | 35,198 | 57,204 | 18,848 | 16,601 | 19,660 | 42,787 | 15,903 | 13,971 | 16,284 | 20,584 |
| `assets/pro.js` | 64,984 | 20,602 | 17,706 | 21,684 | 33,719 | 10,155 | 9,021 | 10,718 | 26,600 | 8,575 | 7,651 | 8,868 | 11,237 |
| `assets/ryoei/world.js` | 56,122 | 19,684 | 16,758 | 20,842 | 38,375 | 13,396 | 11,701 | 14,048 | 32,349 | 12,187 | 10,565 | 12,602 | 14,595 |
| `assets/title.js` | 51,812 | 16,908 | 14,655 | 18,130 | 27,506 | 8,291 | 7,320 | 8,661 | 20,611 | 6,812 | 6,064 | 7,017 | 9,049 |
| `assets/saikyo.js` | 45,155 | 15,277 | 13,188 | 16,163 | 25,743 | 8,199 | 7,184 | 8,559 | 20,463 | 6,851 | 5,957 | 6,966 | 8,891 |
| `assets/live.js` | 40,004 | 13,370 | 11,634 | 14,393 | 19,314 | 6,059 | 5,319 | 6,346 | 14,388 | 4,993 | 4,363 | 5,091 | 6,612 |
| `assets/top.js` | 37,035 | 12,339 | 10,753 | 13,294 | 18,842 | 6,046 | 5,346 | 6,373 | 14,765 | 5,113 | 4,522 | 5,252 | 6,654 |
| `assets/houou_forecast.js` | 33,041 | 11,065 | 9,729 | 11,839 | 18,687 | 6,273 | 5,618 | 6,583 | 14,373 | 5,344 | 4,758 | 5,531 | 7,047 |
| `assets/league_race.js` | 29,114 | 11,379 | 9,793 | 12,087 | 16,794 | 6,636 | 5,831 | 6,854 | 13,017 | 5,584 | 4,916 | 5,674 | 7,265 |
| `assets/log.js` | 28,081 | 10,124 | 8,734 | 10,921 | 16,237 | 5,720 | 4,997 | 5,970 | 12,187 | 4,917 | 4,300 | 5,009 | 6,181 |
| `assets/top_ask.js` | 27,576 | 9,677 | 8,325 | 10,352 | 13,994 | 4,841 | 4,175 | 4,967 | 10,661 | 4,090 | 3,480 | 4,114 | 5,179 |
| `assets/quiz.js` | 22,512 | 8,426 | 7,241 | 8,898 | 12,755 | 4,713 | 4,056 | 4,875 | 10,344 | 4,185 | 3,576 | 4,358 | 5,102 |
| `assets/nav.js` | 18,880 | 6,924 | 5,930 | 7,392 | 11,571 | 4,177 | 3,550 | 4,288 | 9,332 | 3,694 | 3,125 | 3,816 | 4,417 |
| `assets/suggest.js` | 18,480 | 6,557 | 5,677 | 6,958 | 8,662 | 2,881 | 2,552 | 2,961 | 6,366 | 2,431 | 2,173 | 2,441 | 3,094 |
| `assets/calendar.js` | 17,424 | 6,623 | 5,673 | 7,066 | 8,853 | 3,044 | 2,704 | 3,124 | 6,786 | 2,559 | 2,269 | 2,565 | 3,285 |
| `start/start.js` | 13,346 | 5,084 | 4,373 | 5,412 | 8,308 | 3,049 | 2,637 | 3,089 | 6,313 | 2,609 | 2,249 | 2,606 | 3,253 |
| `assets/hit.js` | 12,579 | 5,137 | 4,346 | 5,409 | 5,442 | 2,156 | 1,902 | 2,224 | 3,871 | 1,807 | 1,635 | 1,817 | 2,307 |
| `navbar.js` | 11,878 | 4,055 | 3,454 | 4,210 | 5,373 | 1,687 | 1,404 | 1,672 | 4,773 | 1,621 | 1,358 | 1,576 | 1,716 |
| `assets/marks.js` | 9,731 | 4,143 | 3,484 | 4,453 | 5,300 | 2,258 | 1,935 | 2,318 | 3,811 | 1,812 | 1,581 | 1,799 | 2,402 |
| `404.js` | 9,167 | 3,785 | 3,253 | 3,996 | 5,299 | 2,029 | 1,803 | 2,066 | 3,893 | 1,618 | 1,462 | 1,631 | 2,208 |
| `video_wayhome.js` | 8,875 | 4,020 | 3,357 | 4,163 | 3,586 | 1,434 | 1,170 | 1,429 | 2,563 | 1,214 | 985 | 1,170 | 1,486 |
| `resource_dictionary.js` | 7,298 | 3,284 | 2,711 | 3,364 | 4,553 | 2,050 | 1,732 | 2,028 | 3,326 | 1,639 | 1,383 | 1,583 | 2,169 |
| `assets/search_match.js` | 4,648 | 2,089 | 1,754 | 2,167 | 2,316 | 922 | 757 | 907 | 1,986 | 809 | 645 | 773 | 928 |
| `wayhome_episodes.js` | 3,194 | 1,678 | 1,347 | 1,661 | 1,227 | 558 | 444 | 544 | 918 | 488 | 378 | 443 | 556 |
| `assets/photo.js` | 1,723 | 1,055 | 878 | 1,048 | 558 | 349 | 324 | 344 | 455 | 318 | 282 | 304 | 357 |
| `table.js` | 774 | 594 | 445 | 546 | 283 | 237 | 157 | 189 | 250 | 226 | 154 | 180 | 208 |
| **合計** | 676,187 | 237,709 | 203,731 | 251,646 | 370,501 | 126,008 | 110,240 | 130,797 | 287,188 | 107,399 | 93,802 | 109,470 | 136,782 |

- 本番の見込み: B は 48% 減、C は 56% 減、B0 は 45% 減。`style.min.css`（およそ3分の1になった）ほどは減らないが、半分前後になる。大半はコメント（日本語）の分

### 2-1. 代表のページで最初に読む JS（読み込みから約1秒まで。段4のバイト）

「自前の配信」は ryoei.pro から来た分、「全体」は外の画像も含む本番の転送量（1回）。割合は本番の実測の JS（ヘッダを含む）÷ それぞれ。

| ページ | 本数 | A | B | C | B0 | C で減る | 本番の JS | 自前の配信（JS の割合） | 全体（JS の割合） |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| / | 6 | 35,615 | 17,219 | 14,564 | 17,853 | 21,051 | 43,948 | 98,793（44%） | 183,813（24%） |
| /pro/ | 9 | 88,114 | 45,092 | 37,678 | 47,042 | 50,436 | 100,742 | 289,759（35%） | 861,597（12%） |
| /pro/hisato.sasaki.22/ | 8 | 81,165 | 42,131 | 35,237 | 43,948 | 45,928 | 92,406 | 125,965（73%） | 365,926（25%） |
| /live/ | 7 | 44,750 | 20,716 | 17,313 | 21,476 | 27,437 | 54,581 | 273,450（20%） | 690,783（8%） |
| /title/ | 7 | 48,490 | 23,031 | 19,239 | 23,913 | 29,251 | 58,150 | 90,181（64%） | 518,445（11%） |
| /houou/players/ | 8 | 66,542 | 34,374 | 28,810 | 35,805 | 37,732 | 77,656 | 155,835（50%） | 168,021（46%） |
| /saikyo/players/ | 7 | 46,517 | 22,929 | 19,188 | 23,755 | 27,329 | 56,344 | 150,393（37%） | 165,687（34%） |
| /log/ | 5 | 32,072 | 16,472 | 14,017 | 17,023 | 18,055 | 39,169 | 70,455（56%） | 5,016,934（1%） |
| /calendar/ | 7 | 31,537 | 14,877 | 12,650 | 15,412 | 18,887 | 41,237 | 74,903（55%） | 74,903（55%） |
| /wayhome/ | 6 | 27,589 | 12,838 | 10,951 | 13,256 | 16,638 | 35,948 | 70,839（51%） | 407,996（9%） |
| /wayhome/76OsWTSSnso.html | 5 | 22,972 | 11,046 | 9,451 | 11,398 | 13,521 | 29,904 | 59,450（50%） | 253,434（12%） |

- 「全体」は、このセッションの通信の設定で止まる外の画像（トップの note の3枚）を含まない。log/ の全体は店の写真（外の画像）が大きい
- 今の JS は `max-age=0, must-revalidate` なので、2回目からは変わっていなければ中身は来ない。効くのは初めての訪問と、JS を直した後の1回目

### 2-2. 遅い回線の読み込みの時間（ms、中央値［最小〜最大］、各9回）

条件は perf-baseline.md の `m6_lab.js` と同じ（412x823・DPR 1.75・RTT 150ms・下り 1.6Mbps・上り 750Kbps・CPU 4倍遅く・キャッシュなし）。違いは、本番でなく手元の配信（HTTP/2・brotli の段4）で JS だけを替え、外の画像を止め、A と C を交互に測ったこと。外の画像の分が無いので、perf-baseline.md の本番の値とは直接は比べられない。

| ページ | LCP A | LCP C | 組ごとの差の中央値 | C が速い回 | FCP の差 | load の差 |
|---|---|---|---:|---:|---:|---:|
| / | 808［796〜888］ | 736［696〜852］ | -72 | 8/9 | -68 | -52 |
| /pro/ | 1020［980〜1116］ | 952［896〜1036］ | -80 | 9/9 | -88 | -47 |
| /pro/hisato.sasaki.22/ | 976［956〜1036］ | 896［860〜992］ | -72 | 9/9 | -76 | -103 |
| /live/ | 1012［960〜1068］ | 892［872〜1192］ | -92 | 7/9 | -108 | 111 |
| /title/ | 956［856〜980］ | 836［756〜896］ | -100 | 9/9 | -104 | -104 |
| /houou/players/ | 772［748〜808］ | 712［676〜752］ | -52 | 9/9 | -52 | -72 |
| /saikyo/players/ | 972［920〜1056］ | 880［824〜924］ | -100 | 9/9 | -88 | -117 |
| /log/ | 812［772〜852］ | 740［696〜788］ | -72 | 9/9 | -60 | -58 |
| /calendar/ | 720［676〜764］ | 664［620〜692］ | -68 | 8/9 | -48 | -70 |
| /wayhome/ | 888［800〜936］ | 844［788〜892］ | -28 | 7/9 | -36 | -18 |
| /wayhome/76OsWTSSnso.html | 692［652〜772］ | 664［640〜728］ | -32 | 9/9 | -28 | -41 |

- LCP は C が 28〜100ms 早い。どのページも9回のうち7回以上で C が早く、差の向きははっきりしている。大きさは A の中のばらつき（ページにより 50〜130ms の幅）と同じくらいなので、1回の訪問で体感できる差とは言いにくい
- pro/ と live/ の load と TBT はばらつきに埋もれる（一覧の描画が大半で、JS の大きさでは変わらない）
- 実際の訪問（#304 の 2026-12 の回）の LCP は p75 484ms で、もとから速い。効くのは遅い回線の初めての訪問

### 2-3. 差し替えたときの動き

- `node --test scripts/tests/js/*.test.js` を写しで回した: A は 375 件すべて通過。B・C は 374 件通過・1 件失敗
- 失敗は `start.test.js` の「ページの HTML: start.js が引く部品があり…」。`start/start.js` の字面を正規表現（`'` で囲む形）で読むテストで、圧縮で引用符が変わったため。動きの不具合ではない。テストは圧縮前のファイルを見るままにすれば起きない
- 代表の 11 ページと houou/race/・houou/forecast/・saikyo/vs/・quiz/・start/・404・辞書・成績詳細・pro/compare/・r/ の 21 ページを開き、検索欄に字を入れ、メニューを押した: A・B・C ともエラー 0 件。操作の後の HTML は A と B・C で一致した（pro/・live/ は止めた外の画像の代わりの絵の出る順で最初ずれ、画像を固定の1枚で返すと一致した。r/ は動く絵なのでエラーだけを見た）
- B0 も同じ形で確かめた（画像は固定の1枚）: テストは 375 件すべて通過、21 ページともエラー 0 件で、操作の後の HTML は A と一致（r/ はエラーだけ）

### 2-4. 入れる場合の形

| | 案1 圧縮した版をコミットする（`style.min.css` と同じ形） | 案2 Workers Builds の中で圧縮する | 案3 入れない |
|---|---|---|---|
| 作り方 | `scripts/` のスクリプトで `*.min.js` を書き出してコミットし、ページは `.min.js` を読む | 配備の直前に、同じ名前のまま中身だけを圧縮する | ― |
| ページの参照 | 変わる。navbar.js は全 4,443 ページが読むので全ページの再生成と、手書きの HTML の直し。**段4の版の印でも全ページの参照が変わるので、同時に入れれば1回で済む** | 変わらない | 段4の版の印の分だけ |
| 衝突 | 圧縮した版どうしの衝突が起きうる。1行に詰める C は同じファイルを直した作業ブランチどうしで必ずぶつかる。改行を残す B0 は、別の所の直しなら起きにくい。書き出し直せば解ける。直近30日で JS に触れたコミットは 292 本 | なし | なし |
| テスト | 圧縮した版が最新かを1本で確かめる（`test_style_min.py` と同じ形）。JS のテスト 375 件は圧縮前を見る | 配るものとリポジトリが違うので、本番で動く版をテストが見ない | 変わらない |
| デバッグ | 本番のエラーの行が圧縮後の行になる。B0・B は名前が残るので読める。C は名前が1字になる | 同じ。手元の版と本番が食い違う | 今のまま |
| 新しい依存 | B0 は自前のスクリプト（標準ライブラリ）で足りる。ただし正規表現・テンプレート文字列を見分ける必要があり、CSS より手間がかかる。B・C は terser か esbuild が要る | terser か esbuild と、Cloudflare の画面でのビルドの設定。「ビルド工程なし」の前提が変わる | なし |
| 減り（26 本の合計、段4） | B0 45%・B 48%・C 56% | C 56% | 0% |

### 3. HTML のコメント

公開の HTML 4,443 枚すべてにあり、11 の型・383,501 バイト。全部消すと gzip で合計 225,105 バイト、1ページあたり約 51 バイト減る（型ごとの値は、その型だけを消したときの減り）。「値だけ違う」型は無かった。

| 文面 | 件数 | バイト | gzip で減る | 書いている所 | 内部の事情 |
|---|---:|---:|---:|---|---|
| Bootstrap Navigation Bar | 4,443 | 146,619 | 81,027 | `scripts/lib/page.py` と、手書きの `404.html`・`start/index.html` | なし（2本目で消す） |
| Cloudflare Web Analytics | 4,443 | 146,619 | 79,265 | `scripts/lib/page.py` と、手書きの `404.html`・`start/index.html` | なし |
| Stylesheets | 4,443 | 88,860 | 33,510 | `scripts/lib/page.py` と、手書きの `404.html`・`start/index.html` | なし |
| ブラウザごとのボタンは辞書のページ(resource_dictionary.html)の .mj-dic-btn と同じ形。押すとすぐ下の手順を開閉する。中は端末ごとの段。 手順の中のボタンは形のアイコン(scripts/lib/icons.py と同じ線の描き方。読み上げは aria-label の「共有」「その他」「メニュー」) | 1 | 367 | 188 | 手書き `start/index.html` | **あり**（ファイル名・作りの都合） |
| 404ページは要求されたURLのまま表示されるため、このビーコンによって 「どの存在しないURLにアクセスがあったか」が解析画面に記録される。 旧URLへのリダイレクト要否を実データで判断するために入れている。 | 1 | 306 | 181 | 手書き `404.html` | **あり**（計測の目的） |
| /calendar/ の「放送対局」の行とシート(scripts/generate_calendar_page.py の出力の写し。開閉とコピーは assets/calendar.js。ずれは scripts/tests/js/start.test.js が見る) | 1 | 209 | 88 | 手書き `start/index.html` | **あり**（スクリプト・テストの名前） |
| mj-404: 404 のページの目印。style.css の色の規則と、navbar.js の白地のナビの分岐(どの URL の 404 も)が見る | 1 | 146 | 66 | 手書き `404.html` | **あり**（作りの都合。軽い） |
| もしかして(P1、CHAT-1222-SRV-84): 404.js が開こうとした URL から候補を入れる。候補が無ければ隠したまま | 1 | 145 | 80 | 手書き `404.html` | **あり**（Chat-Ref） |
| theme-color(#271): 帯の地の色。scripts/lib/page.py の THEME_COLORS の "new" と同じ | 1 | 102 | 64 | 手書き `404.html` | **あり**（issue 番号・ファイル名） |
| よく使う入口(P3)。語と行き先は navbar.js の共通ナビと同じ | 1 | 87 | 37 | 手書き `404.html` | **あり**（検討の番号 P3。軽い） |
| 未公開(#770、公開は #771) | 1 | 41 | 22 | 手書き `start/index.html` | **あり**（未公開であることと issue 番号） |

- 生成するページには、内部の事情が読めるコメントは無い。印を付けた 8 つ（計 1,403 バイト）は、手書きの `404.html`（5）と `start/index.html`（3）だけ
- 残る2つの見出し（Stylesheets・Cloudflare Web Analytics）は害が無く、消しても1ページ約 25 バイト
- 参考: 公開の JS のコメントにも issue 番号・Chat-Ref が 250 行余りある（粗い数え）。圧縮した版を配っても、圧縮前のファイルを公開したままなら読める（`style.css` も同じ）

### 見つけた食い違い

- docs/notes/cloudflare.md「検討して見送った技術(2026-09-09〜10)」の「minify / mangling: 却下」は、2026-12-11 の決定（CSS は入れた。JS は測ってから決める）より前のもの。指示のとおり直していない。圧縮の採否が決まってから直す
- 理由の「自前JS・CSSは小さく、Brotliが効けば削減幅はさらに縮む」は、今の実測（圧縮の後でも半分前後になる）と合わない

### 決定の記録

- 54問目: docs/decisions/pros.md の「2026-12-07（CHAT-1207-PRP-121）」の「SNS の値のチップのアイコンは、プレビューの形のままでよい」が置き換え先。「アイコンだけで出す」という字面は無いが、同じ節と PRP-120 の「中身をアイコンにしたい」から同じ決定と読めるので、追記した
- 56問目: docs/decisions/site-review.md の「2026-12-19（CHAT-1219-SRV-73）」に追記した

### 測定のスクリプト（全文）

`build.js`:

```javascript
// 自前の JS を A(今のまま)・B(コメントと空白)・C(名前の短縮まで)と、参考の B0(コメントと行頭の空白だけ)・E(esbuild の C)に作り分け、大きさを測る
// 使い方: node build.js <リポジトリ> > sizes.json   出力は dist/<型>/<パス>
const fs = require('fs'), path = require('path'), zlib = require('zlib'), { execSync } = require('child_process');
const T = path.join(__dirname, 'tool/node_modules/');
const terser = require(T + 'terser'), esbuild = require(T + 'esbuild'), acorn = require(T + 'acorn');
const R = process.argv[2];
const files = JSON.parse(execSync(`python3 -c "import sys,json,pathlib;sys.path.insert(0,'scripts');import check_asset_limits as c;print(json.dumps([f for f in c.published_files(pathlib.Path('.')) if f.endswith(('.js','.mjs')) and '/vendor/' not in f]))"`, { cwd: R }));
const br = (b, q = 11) => zlib.brotliCompressSync(b, { params: { [zlib.constants.BROTLI_PARAM_QUALITY]: q, [zlib.constants.BROTLI_PARAM_SIZE_HINT]: b.length } }).length;
const isModule = (s) => /^\s*(import|export)\s/m.test(s);
function stripOnly(src, mod) { // コメントと、テンプレート文字列の外の行頭・行末の空白・空行だけを落とす
	const cut = [], keep = [];
	const toks = acorn.tokenizer(src, { ecmaVersion: 'latest', sourceType: mod ? 'module' : 'script', onComment: (b, t, s, e) => cut.push([s, e]) });
	acorn.parse(src, { ecmaVersion: 'latest', sourceType: mod ? 'module' : 'script', onComment: (b, t, s, e) => cut.push([s, e]), onToken: (t) => { if (t.type.label === 'template' || t.type.label === 'string') { keep.push([t.start, t.end]); } } });
	let out = '', p = 0; const prot = new Set(); for (const [s, e] of keep) { for (let i = s; i < e; i++) { if (src[i] === '\n') { prot.add(i); } } }
	const mark = src.split(''); for (const [s, e] of cut) { for (let i = s; i < e; i++) { mark[i] = src[i] === '\n' ? '\n' : ''; } }
	let line = '', hard = false; const L = [];
	for (let i = 0; i < mark.length; i++) { if (mark[i] === '\n' && src[i] === '\n') { L.push([line, hard, prot.has(i)]); hard = prot.has(i); line = ''; } else { line += mark[i]; } } L.push([line, hard, false]);
	return L.map(([l, h, t]) => { if (!h) { l = l.replace(/^[ \t]+/, ''); } if (!t) { l = l.replace(/[ \t]+$/, ''); } return [l, h || t]; }).filter(([l, k]) => k || l).map(([l]) => l).join('\n') + '\n';
}
(async () => {
	const out = [];
	for (const f of files) {
		const src = fs.readFileSync(path.join(R, f), 'utf8'), mod = isModule(src);
		const v = { A: src };
		v.B0 = stripOnly(src, mod);
		v.B = (await terser.minify(src, { module: false, parse: mod ? { module: true } : {}, compress: false, mangle: false, format: { comments: false } })).code;
		v.C = (await terser.minify(src, { module: mod, compress: { toplevel: mod }, mangle: { toplevel: mod }, format: { comments: false } })).code;
		v.E = (await esbuild.transform(src, { minify: true, format: mod ? 'esm' : undefined, legalComments: 'none', charset: 'utf8' })).code;
		const row = { f };
		for (const k in v) { const b = Buffer.from(v[k]); const d = path.join(__dirname, 'dist', k, f); fs.mkdirSync(path.dirname(d), { recursive: true }); fs.writeFileSync(d, b); acorn.parse(v[k], { ecmaVersion: 'latest', sourceType: mod ? 'module' : 'script' }); row[k] = { raw: b.length, gz: zlib.gzipSync(b, { level: 9 }).length, br: br(b), q: [1, 2, 3, 4, 5, 6].map((q) => br(b, q)) }; }
		out.push(row);
	}
	process.stdout.write(JSON.stringify(out));
})();
```

`prod.py`:

```python
# 本番の JS の転送量。1本ずつ1秒空ける。python3 prod.py sizes.json > prod.json
import json,subprocess,sys,time
out={}
for r in json.load(open(sys.argv[1])):
    row={}
    for enc in ('br','gzip, deflate, br, zstd'):
        o=subprocess.run(['curl','-s','-o','/dev/null','-D','-','-A','mj-internal srv93','-H','Accept-Encoding: '+enc,'-w','\n__S__ %{http_code} %{size_download}','https://ryoei.pro/'+r['f']],capture_output=True,text=True,timeout=60).stdout
        h,_,t=o.rpartition('__S__ '); s,n=t.split(); ce=[l.split(':')[1].strip() for l in h.splitlines() if l.lower().startswith('content-encoding')]
        row[enc]=[int(s),int(n),*ce]
        if s in('403','429'): json.dump(out,sys.stdout); sys.exit('止める '+s)
        time.sleep(1)
    out[r['f']]=row
json.dump(out,sys.stdout)
```

`prodpage.js`:

```javascript
// 本番の代表のページの転送量(1回、絞りなし)。ビーコンは止める
const { chromium } = require('playwright'), fs = require('fs'); const P = fs.readFileSync(__dirname + '/pages.txt', 'utf8').trim().split(/\s+/);
(async () => { const b = await chromium.launch(); const o = {}; for (const p of P) { const x = await b.newContext({ viewport: { width: 412, height: 823 }, deviceScaleFactor: 1.75, isMobile: true, hasTouch: true, userAgent: 'Mozilla/5.0 (Linux; Android 11) Chrome/120.0 Mobile Safari/537.36 mj-internal' }); await x.route(/cloudflareinsights/, (r) => r.abort()); const g = await x.newPage(); const c = await x.newCDPSession(g); await c.send('Network.enable'); const u = {}; let js = 0, own = 0, all = 0, fail = 0, n = 0; c.on('Network.responseReceived', (e) => { u[e.requestId] = e.response.url; if (/ryoei\.pro/.test(e.response.url) && [403, 429].includes(e.response.status)) { console.log('止める', e.response.status); process.exit(1); } }); c.on('Network.loadingFinished', (e) => { const k = u[e.requestId] || ''; all += e.encodedDataLength; if (k.startsWith('https://ryoei.pro/')) { own += e.encodedDataLength; if (/\.js(\?|$)/.test(k)) { js += e.encodedDataLength; n++; } } }); c.on('Network.loadingFailed', () => fail++); await g.goto('https://ryoei.pro' + p, { waitUntil: 'load', timeout: 60000 }); await g.waitForTimeout(1500); o[p] = { js, n, own, all, fail }; console.log(p, JSON.stringify(o[p])); await x.close(); await new Promise((r) => setTimeout(r, 1000)); } fs.writeFileSync('prodpage.json', JSON.stringify(o)); await b.close(); })();
```

`serve.js`:

```javascript
// 本番に寄せた手元の配信(HTTP/2・brotli の段4)。JS だけを A・B・C に替える。node serve.js <リポジトリ> <型> <ポート>
const http2 = require('http2'), fs = require('fs'), path = require('path'), zlib = require('zlib');
const [R, K, P] = process.argv.slice(2); const cache = new Map();
const MIME = { '.html': 'text/html; charset=utf-8', '.js': 'text/javascript', '.css': 'text/css', '.json': 'application/json', '.svg': 'image/svg+xml', '.png': 'image/png', '.jpg': 'image/jpeg', '.webp': 'image/webp', '.ico': 'image/x-icon', '.gif': 'image/gif', '.ics': 'text/calendar' };
function load(u) {
	if (cache.has(u)) { return cache.get(u); }
	let f = path.join(R, u.endsWith('/') ? u + 'index.html' : u); const o = path.join(__dirname, 'dist', K, u);
	if (u.endsWith('.js') && fs.existsSync(o)) { f = o; }
	let v = null; if (fs.existsSync(f) && fs.statSync(f).isFile()) { const e = path.extname(f), b = fs.readFileSync(f), t = /html|javascript|css|json|svg|calendar/.test(MIME[e] || ''); v = { t: MIME[e] || 'application/octet-stream', b: t ? zlib.brotliCompressSync(b, { params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 4 } }) : b, br: t }; }
	cache.set(u, v); return v;
}
http2.createSecureServer({ key: fs.readFileSync(__dirname + '/k.pem'), cert: fs.readFileSync(__dirname + '/c.pem'), allowHTTP1: true }, (q, s) => { const v = load(decodeURIComponent(new URL(q.url, 'https://x').pathname)); if (!v) { s.writeHead(404); return s.end(); } const h = { 'content-type': v.t, 'content-length': v.b.length }; if (v.br) { h['content-encoding'] = 'br'; } s.writeHead(200, h); s.end(v.b); }).listen(Number(P), '127.0.0.1');
```

`err.js`:

```javascript
// 代表のページを A・B・C で開いて操作し、エラー・読んだ JS・描いた結果を比べる
const { chromium } = require('playwright'), fs = require('fs');
const P = fs.readFileSync(__dirname + '/pages.txt', 'utf8').trim().split(/\s+/); const X = ['/houou/race/', '/houou/forecast/', '/saikyo/vs/', '/quiz/', '/start/', '/404.html', '/resource_dictionary.html', '/rh_results_detail.html', '/pro/compare/', '/r/'];
(async () => { const b = await chromium.launch(); const out = {};
	await Promise.all(['A', 'B', 'C'].map(async (k, i) => { const x = await b.newContext({ ignoreHTTPSErrors: true, viewport: { width: 412, height: 823 }, userAgent: 'mj-internal srv93', timezoneId: 'Asia/Tokyo' });
		await x.route('**/*', (r) => new URL(r.request().url()).hostname === '127.0.0.1' ? r.continue() : r.abort()); await x.clock.setFixedTime(new Date('2026-12-22T16:00:00+09:00'));
		for (const p of [...P, ...X]) { const g = await x.newPage(); const e = [], js = [], all = []; g.on('pageerror', (m) => e.push(String(m).slice(0, 120))); g.on('console', (m) => { if (m.type() === 'error' && !/ERR_FAILED/.test(m.text())) { e.push(m.text().slice(0, 120)); } }); g.on('request', (r) => { const u = new URL(r.url()); if (u.hostname === '127.0.0.1') { (u.pathname.endsWith('.js') ? js : all).push(u.pathname); } });
			await g.goto(`https://127.0.0.1:900${i + 1}${p}`, { waitUntil: 'load' }); await g.waitForTimeout(900); const first = [...js], firstAll = [...all];
			const s = g.locator('main input[type=search], .mj-houou input[type=search]').locator('visible=true').first(); if (await s.count()) { await s.fill('佐々木').catch(() => {}); await s.press('End').catch(() => {}); await g.waitForTimeout(700); }
			const m = g.locator('.mj-nav-band-menu'); if (await m.count()) { await m.first().click({ timeout: 2000 }).catch(() => {}); await g.waitForTimeout(400); }
			const dom = p === '/r/' ? '' : await g.evaluate(() => document.body.innerHTML.replace(/127\.0\.0\.1:900\d/g, 'H'));
			(out[p] = out[p] || {})[k] = { e, first, firstAll, late: js.slice(first.length), dom }; await g.close(); } }));
	await b.close();
	for (const p in out) { const o = out[p]; console.log(p, 'エラー', o.A.e.length, o.B.e.length, o.C.e.length, [...new Set([...o.B.e, ...o.C.e])].slice(0, 2), 'DOM', o.A.dom === o.B.dom, o.A.dom === o.C.dom, o.A.dom.length, '後から', o.A.late.join(' ')); }
	fs.writeFileSync('first.json', JSON.stringify(Object.fromEntries(Object.entries(out).map(([p, o]) => [p, { js: o.A.first, other: o.A.firstAll, late: o.A.late }])))); })();
```

`lab.js`:

```javascript
// 遅い回線の見立て。条件は docs/notes/perf-baseline.md の m6_lab.js と同じ(412x823・DPR 1.75・RTT 150ms・下り 1.6Mbps・上り 750Kbps・CPU 4倍遅く・キャッシュなし)。
// 違い: 本番でなく手元の配信(serve.js)、外の画像は止める、load の後の待ちは 1.5 秒。A と C を交互に。 node lab.js <組> <全組> <回数>
const { chromium } = require('playwright'), fs = require('fs');
const [W, N, RUNS] = process.argv.slice(2).map(Number); const P = fs.readFileSync(__dirname + '/pages.txt', 'utf8').trim().split(/\s+/).filter((_, i) => i % N === W);
(async () => { const b = await chromium.launch(); const out = [];
	for (let n = 0; n < RUNS; n++) { for (const p of P) { for (const k of n % 2 ? ['C', 'A'] : ['A', 'C']) {
		const x = await b.newContext({ ignoreHTTPSErrors: true, viewport: { width: 412, height: 823 }, deviceScaleFactor: 1.75, isMobile: true, hasTouch: true, userAgent: 'Mozilla/5.0 (Linux; Android 11) AppleWebKit/537.36 Chrome/120.0 Mobile Safari/537.36 mj-internal' });
		const g = await x.newPage(); const c = await x.newCDPSession(g); await c.send('Network.enable'); await c.send('Network.setCacheDisabled', { cacheDisabled: true }); await c.send('Network.setBlockedURLs', { urls: ['*pbs.twimg.com*', '*ytimg.com*', '*img.youtube.com*', '*cloudflareinsights.com*', '*st-note.com*', '*rakuten*', '*googleapis.com*', '*ma-jan.or.jp*', '*abema*'] });
		await c.send('Network.emulateNetworkConditions', { offline: false, latency: 150, downloadThroughput: 1.6 * 1024 * 1024 / 8, uploadThroughput: 750 * 1024 / 8 }); await c.send('Emulation.setCPUThrottlingRate', { rate: 4 });
		let tr = 0; const js = {}; const urls = {}; c.on('Network.responseReceived', (e) => { urls[e.requestId] = e.response.url; }); c.on('Network.loadingFinished', (e) => { tr += e.encodedDataLength; if (/\.js(\?|$)/.test(urls[e.requestId] || '')) { js[urls[e.requestId]] = e.encodedDataLength; } });
		await g.addInitScript(() => { window.__m = { lcp: 0, fcp: 0, lt: [] }; new PerformanceObserver((l) => { for (const e of l.getEntries()) { __m.lcp = e.startTime; } }).observe({ type: 'largest-contentful-paint', buffered: true }); new PerformanceObserver((l) => { for (const e of l.getEntries()) { if (e.name === 'first-contentful-paint') { __m.fcp = e.startTime; } } }).observe({ type: 'paint', buffered: true }); new PerformanceObserver((l) => { for (const e of l.getEntries()) { __m.lt.push([e.startTime, e.duration]); } }).observe({ type: 'longtask', buffered: true }); });
		await g.goto(`https://127.0.0.1:900${k === 'A' ? 1 : 3}${p}`, { waitUntil: 'load', timeout: 60000 }); await g.waitForTimeout(1500);
		const m = await g.evaluate(() => { const t = performance.getEntriesByType('navigation')[0]; return { ...__m, dcl: t.domContentLoadedEventEnd, load: t.loadEventEnd }; });
		out.push({ p, k, n, fcp: m.fcp, lcp: m.lcp, dcl: m.dcl, load: m.load, tbt: m.lt.filter(([s]) => s >= m.fcp).reduce((a, [, d]) => a + Math.max(0, d - 50), 0), tr, js: Object.values(js).reduce((a, v) => a + v, 0) }); await x.close(); } } }
	fs.writeFileSync(`lab_${W}.json`, JSON.stringify(out)); await b.close(); })();
```

`comments.py`:

```python
"""公開の全 HTML の <!-- --> を型ごとに数える。リポジトリの根で python3 comments.py > comments.json
値だけ違うもの(数字・URL・id)は1つの型にまとめる。script・style の中と条件付きコメントも HTML の字面のまま数える"""
import collections, json, pathlib, re, sys, zlib
from concurrent.futures import ProcessPoolExecutor
sys.path.insert(0, 'scripts')
import check_asset_limits as c
RE = re.compile(r'<!--.*?-->', re.S)
def norm(t):
    t = re.sub(r'\s+', ' ', t)
    t = re.sub(r'#\d+', '#N', t); t = re.sub(r'CHAT-\d{4}-[A-Z]+-\d+', 'CHAT-…', t)
    return re.sub(r'\d+', 'N', t)
def gz(b): return len(zlib.compress(b, 9))
def one(f):
    s = pathlib.Path(f).read_text(encoding='utf-8'); L = RE.findall(s)
    if not L: return f, [], 0, 0
    full = gz(s.encode()); rows = []
    for k in {norm(t) for t in L}:
        same = [t for t in L if norm(t) == k]
        cut = RE.sub(lambda m: '' if norm(m.group()) == k else m.group(), s)
        rows.append((k, len(same), sum(len(t.encode()) for t in same), full - gz(cut.encode()), same[0]))
    return f, rows, full, full - gz(RE.sub('', s).encode())
if __name__ == '__main__':
    files = [f for f in c.published_files(pathlib.Path('.')) if f.endswith('.html')]
    g = collections.defaultdict(lambda: dict(n=0, pages=0, bytes=0, gz=0, ex='', top=collections.Counter(), files=[]))
    tot = 0; raw = 0; most = []
    with ProcessPoolExecutor() as e:
        for f, rows, full, all_ in e.map(one, files, chunksize=50):
            tot += all_; most.append((all_, f, full))
            for k, n, b, z, ex in rows:
                r = g[k]; r['n'] += n; r['pages'] += 1; r['bytes'] += b; r['gz'] += z; r['ex'] = r['ex'] or ex; raw += b
                r['top'][f.split('/')[0] if '/' in f else f] += 1
                if len(r['files']) < 3: r['files'].append(f)
    most.sort(reverse=True)
    json.dump(dict(html=len(files), with_=sum(1 for m in most if m[0]), gz_total=tot, raw_total=raw, most=most[:12], types=sorted(({'k': k, **{**v, 'top': v['top'].most_common(6)}} for k, v in g.items()), key=lambda r: -r['bytes'])), sys.stdout, ensure_ascii=False)
```

## 報告

- 状態: 判断待ち（測定は済み。サイトのファイルは変えていない）
- ブランチ: work/1222-srv-js
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1222-SRV-93.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-srv-js
- 確認用URL: なし
- マージ: ログと決定のみ
- issue: #734（着手と結果のコメント。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - JS の圧縮を入れるか。おすすめは、段4の版の印と同時に、案1（圧縮した版をコミットする）の B0（コメントと行頭の空白だけを落とす。依存なし）で入れる。理由: 本番の JS の転送量が 45% 減り、名前の短縮まで行う C（56%）の減りの約8割を、新しい依存なしで取れる。本番のエラーも読める。参照の変更は段4の全ページの再生成に相乗りできる。効くのは初めての訪問で、遅い回線の LCP は C でも 28〜100ms 早まる程度なので、急ぐ理由は無い
  - C まで減らす場合は、terser か esbuild を開発用の依存に足す判断が要る
  - 内部の事情が読めるコメント8つ（`404.html` の5つと `start/index.html` の3つ）の扱い。案: HTML から消し、残す値打ちのある説明（404 に計測を入れる理由・theme-color と帯の色の対応・カレンダーの行の写し元）は公開しない docs/notes へ移す。2本目で `<!-- Bootstrap Navigation Bar -->` を消すときに一緒に直せば手間が少ない。残り2つの見出しはそのまま
- 未確認の項目:
  - 圧縮した版を入れたときの実際の訪問での効き目（手元の配信での見立てだけ）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e86c6369）: https://github.com/retroeater/mj-logs/tree/main/guide/e86c6369

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e86c6369/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e86c6369/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e86c6369/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e86c6369/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e86c6369/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e86c6369/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
