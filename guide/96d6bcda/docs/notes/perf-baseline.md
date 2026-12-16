# 全体の直しの前の基準（ページの重さ・Bootstrap の使われ方・一覧の1件あたりの内訳）

- 測った時点: cloudflare `0009b4b5eb`（2026-12-09T05:49:09Z のコミット）。計測は 2026-12-09（JST の午後）
- issue: #737（全体の直し #734 の段1）。指示: CHAT-1209-SRV-10
- 目的: 全体の直し（#734）で Bootstrap を外す・CSS/JS を軽くする・重い入口を削る前の値を残し、直した後に同じ測り方で比べる。後の段の手間を見積もる材料を出す
- 前の計測: `docs/lighthouse-baseline.md`（2026-09-11、Lighthouse のスコア。対象のページの多くは退役した）。この文書はそれを置き換えない（触っていない）
- 実データに依存する値（ページ数・行数・件数）は上の SHA の時点のもの

## 測り方

- 道具: Python 3 の標準ライブラリ（`html.parser`・`re`）と、セッションに既にある Node 22（`zlib` の gzip・brotli）と Playwright（Chromium）。リポジトリに依存は足していない。Lighthouse は入っていないので使っていない
- 圧縮の値: Node の zlib で gzip（level 9）・brotli（quality 11）。本番の Cloudflare の圧縮（その場の圧縮）とは段が違うので、本番の転送量は 5 の表で別に見る
- 公開されるページ: `scripts/check_asset_limits.py` の `published_files()`（追跡中のファイルから `.assetsignore` の項目を除く）の `.html`。3,791 枚
- 型: パスの先頭（`pro`・`live` など。ルートのファイルはファイル名）
- 代表のページ: docs/notes/static-generation.md「ページの一覧」の型ごとに 1〜4 枚。pro/ の個別は最大（`hisato.sasaki.22`）と中央（`satoshi.oda.21`）、wayhome/ の各話は中央の大きさのもの
- スクリプトは末尾の「スクリプトの全文」。リポジトリの根で、`P=<スクリプトを置いたディレクトリ>` として次の順に動かす（6 の本番の計測は 15 回の読み込み、5 は 94 本の要求を1秒ずつ空けて送る。どちらも UA に `mj-internal`）

```bash
python3 $P/m1_pages.py $P/sizes.js > $P/m1.json
python3 $P/m2_bootstrap.py > $P/m2.json
python3 $P/m2b_source_classes.py $P > $P/m2b.json
python3 $P/m3_stylecss.py $P/sizes.js > $P/m3.json
python3 $P/m4_items.py $P/sizes.js > $P/m4.json
python3 $P/m5_prod.py $P/m1.json > $P/m5.json
python3 -m http.server 8790 --bind 127.0.0.1 &
(cd $P && node m6_lab.js coverage index.html pro/index.html pro/hisato.sasaki.22/index.html pro/compare/index.html title/index.html title/houou/42.html live/index.html live/houou/42.html live/joryu-nihon-series/2024/q.html houou/index.html houou/players/index.html houou/ranking/total/index.html saikyo/index.html saikyo/2025/index.html saikyo/players/index.html log/index.html calendar/index.html wayhome/index.html wayhome/76OsWTSSnso.html mtsuku/index.html rh_results.html rh_results_detail.html resource_dictionary.html resource_efficiency.html 404.html > m6cov.json)
python3 $P/m6b_bs_rules.py $P/m6cov.json > $P/m6b.json
(cd $P && node m6_lab.js prod > m6.json)
python3 $P/tables.py $P > $P/tables.md
```

## 限界

- 1・3・4 はリポジトリのファイルの静的な読み取り。JS が描く DOM（ナビの帯・シート・候補など）は 1 の要素数に入らない
- 2-3 の「class の文脈」は正規表現での拾い出しで、文字列を組み立てて付けるクラス（`'ink' + n` など）は拾えない
- 2-5 と 6 の CSS カバレッジは「読み込んで 1.5〜5 秒待った時点」で当たった規則だけ。シートを開く・候補を出す・暗い配色・狭い幅以外の画面幅で当たる規則は入らない
- 3 の未使用の判定: 規則のセレクタのクラス名・ID が、全公開ページの HTML の `class`・`id` に1つも出ず、公開される JS（vendor を除く）の文字列にも語として出なければ「静的に未使用」。JS の文字列にだけ出るものは「未判定」（JS が付けるかもしれない）。`:not()`・`:is()`・`:where()`・`:has()` の中は見ない。文字列の連結で作る名前（`ink0`〜`ink13`・`z-up` など）は「静的に未使用」に入ってしまう（`assets/league.js` が `'mj-houou-lg-peak ink' + h.t` で付けるので、実際は使われている）。古いナビのセレクタ（`.navbar .nav-link` など）は navbar.js の文字列に出るので「未判定」に入るが、全ページで新しいナビに置き換わるので読み込みの後は当たらない
  - 古いナビのセレクタは 2026-12-11 に解消（CHAT-1211-TOP-63・64）: style.css から消した
- 4 の削る案の見込みは「その文字列を一覧の部分から消したら」の差で、代わりに JS や CSS に足す分（と JS の手間）は数えていない
- 5 は CDN の一時点の値。`cf-cache-status` はどれも HIT
- 6 は Lighthouse ではない。Lighthouse のモバイルに寄せた条件（412x823・DPR 1.75・RTT 150ms・下り 1.6Mbps・上り 750Kbps・CPU 4倍遅く・キャッシュなし）をブラウザに掛けて（Lighthouse の既定の「見積もりの絞り」とは違う）、PerformanceObserver で FCP・LCP・CLS・長いタスクを取った。TBT は FCP の後の長いタスクの (長さ − 50ms) の和を、load の 5 秒後まで足したもの（TTI までではない）。転送量は CDP の `encodedDataLength` の和。CSS の未使用はカバレッジの範囲の外の文字数、JS の未使用は「呼ばれなかった関数の範囲」の文字数の粗い見積もり（入れ子の重なりは見ていない）。Cloudflare Web Analytics のビーコンは止めた（実測値に計測の訪問を混ぜないため）。外の画像（pbs.twimg.com・img.youtube.com）の速さに左右される
- 7 の実測値は平野さんの画面の値をチャット側が読んで書き写したもの（#304）。ここからは検証できない

## 7. 実測値（フィールド、#304 の 2026-12 の回から引用）

出典: https://github.com/retroeater/mj/issues/304#issuecomment-7297455540 （2026-12-01、Cloudflare Web Analytics の画面、30日。チャット側が平野さんの Chrome で読んだ値。ここからは検証できない）

| 指標 | 2026-12 の回 | 2026-11 の回 | 2026-10 の回 |
|---|---|---|---|
| LCP | 良好 100%・p50 268ms・p75 484ms・p90 797ms | 良好 99%・p50 256ms・p75 500ms・p90 860ms | 良好 98%・p50 320ms・p75 624ms・p90 1,284ms |
| INP | 良好 100% | 95% / 3% / 1% | 92% / 6% / 2% |
| CLS | 良好 97%・改善が必要 3% | 97% / 2% / 1% | 97% / 1% / 2% |

（11月の回はビーコンが止まっていた期間を含み、ほぼ 10-21 より前の値。12月の回は 11-01 以降の値で、期間の性質が違う）

## 要点

| 項目 | 値 |
|---|---|
| 全公開ページ | 3,791 枚。すべてが bootstrap.min.css（232,065 バイト）と bootstrap.bundle.min.js（80,447 バイト）を読む |
| 表示を止めるもの | どのページも `<head>` の CSS 2本（bootstrap.min.css と style.css。calendar/・辞書・トップはもう1本）。JS は全部 `defer`（navbar.js は `<body>` の中で同期） |
| Bootstrap の CSS で読み込み時に当たる規則 | どの代表のページでも 6,932〜7,494 バイト（全体の約3%）。Reboot・`:root` の変数・`.visually-hidden(-focusable)`・`.navbar` |
| Bootstrap の JS | 実行時に使う所は無いと静的に言える。`data-bs-*` は navbar.js が document.write で書く古いナビの中だけで、全 3,791 ページがその直後に新しいナビ（`mjNavBand()`）に置き換わる。JS の API（`bootstrap.Modal` など）の呼び出しは 0 件 |
| HTML の class に出る Bootstrap のクラス | `visually-hidden`（22,000 件余り）と `visually-hidden-focusable`（全ページに1つ）だけ |
| style.css | 216,611 / 58,352 / 46,701（そのまま / gzip / brotli）。コメントと空白を落とすと 107,066 / 18,881 / 16,060。静的に未使用は 31 規則・2,207 バイト（うち `ink0`〜`ink13` などは実際は使われている） |
| 一覧の1件あたり | /pro/ 701.5 バイト（1,098 行。うち data-* 316.5）、/live/ 1,319.5 バイト（970 枚。うち data-* 663.7、`data-info` だけで平均 347.6） |
| 本番の配信 | HTML と自前の CSS・JS は `Cache-Control: public, max-age=0, must-revalidate`・弱い ETag。vendor は `max-age=2592000`。brotli はその場の圧縮で、/live/ は br 138,528 が gzip 128,816 より大きい。style.css の br 58,415 はリポジトリで quality 11 にした 46,701 より 25% 大きい（中身はリポジトリと同じ。SHA-256 で確かめた） |
| ラボ（本番、モバイル条件、中央値） | LCP: / 2,196ms・/pro/ 2,080ms・個別 1,984ms・/live/ 2,912ms・/title/ 2,124ms。TBT は /live/ 434ms が最大 |

「Bootstrap の JS」の行の古いナビ（document.write の中の `data-bs-*`）は 2026-12-11 に解消（CHAT-1211-TOP-63・64）。

## 結果

### 1-1. 代表のページ（HTML と、読み込む CSS・JS の合計）

バイト数は「そのまま / gzip / brotli」。表示を止める CSS・JS は `<head>` の中の `rel=stylesheet`（media が all・screen）と、`defer`・`async`・`type=module` の無い `<script src>`。
CSS・JS の合計は、そのページが読むファイル（下の 1-2 の表）の和。Cloudflare Web Analytics のビーコン（外部の `type=module`）は数えていない。

| ページ | HTML | 表示を止める CSS・JS | 読む CSS・JS の合計 | DOM の要素数 | 画像（img） | 読む CSS・JS |
|---|---|---|---|---|---|---|
| `index.html` | 160,973 / 15,619 / 11,712 | 452,001 / 90,610 / 70,811 | 569,920 / 127,568 / 103,219 | 1,775 | 167 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/top.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/top.js・navbar.js |
| `pro/index.html` | 802,500 / 88,600 / 65,763 | 448,676 / 88,953 / 69,448 | 708,153 / 171,214 / 140,417 | 12,044 | 846 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/league.js・assets/pro.js・navbar.js |
| `pro/hisato.sasaki.22/index.html` | 37,979 / 6,144 / 4,854 | 448,676 / 88,953 / 69,448 | 708,153 / 171,214 / 140,417 | 420 | 21 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/league.js・assets/pro.js・navbar.js |
| `pro/satoshi.oda.21/index.html` | 10,040 / 3,029 / 2,390 | 448,676 / 88,953 / 69,448 | 708,153 / 171,214 / 140,417 | 119 | 1 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/league.js・assets/pro.js・navbar.js |
| `pro/compare/index.html` | 5,138 / 2,015 / 1,512 | 448,676 / 88,953 / 69,448 | 708,153 / 171,214 / 140,417 | 65 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/league.js・assets/pro.js・navbar.js |
| `title/index.html` | 27,436 / 4,789 / 3,628 | 448,676 / 88,953 / 69,448 | 585,705 / 131,492 / 106,780 | 272 | 21 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/title.js・navbar.js |
| `title/houou/index.html` | 19,989 / 2,589 / 1,904 | 448,676 / 88,953 / 69,448 | 585,705 / 131,492 / 106,780 | 293 | 28 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/title.js・navbar.js |
| `title/houou/42.html` | 8,071 / 2,182 / 1,681 | 448,676 / 88,953 / 69,448 | 585,705 / 131,492 / 106,780 | 122 | 8 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/title.js・navbar.js |
| `live/index.html` | 1,314,980 / 128,871 / 84,996 | 448,676 / 88,953 / 69,448 | 577,471 / 130,003 / 105,378 | 11,733 | 1,006 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/live.js・navbar.js |
| `live/houou/index.html` | 5,305 / 1,569 / 1,171 | 448,676 / 88,953 / 69,448 | 575,111 / 128,681 / 104,284 | 87 | 4 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/live.js・navbar.js |
| `live/houou/42.html` | 4,126 / 1,628 / 1,212 | 448,676 / 88,953 / 69,448 | 575,111 / 128,681 / 104,284 | 61 | 1 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/live.js・navbar.js |
| `live/joryu-nihon-series/2024/q.html` | 83,897 / 7,425 / 5,689 | 448,676 / 88,953 / 69,448 | 575,111 / 128,681 / 104,284 | 1,041 | 119 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/live.js・navbar.js |
| `houou/index.html` | 4,106 / 1,419 / 1,035 | 448,676 / 88,953 / 69,448 | 647,619 / 152,128 / 123,854 | 52 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/league.js・navbar.js |
| `houou/players/index.html` | 23,022 / 9,196 / 7,358 | 448,676 / 88,953 / 69,448 | 647,619 / 152,128 / 123,854 | 50 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/league.js・navbar.js |
| `houou/ranking/total/index.html` | 61,525 / 8,580 / 6,537 | 448,676 / 88,953 / 69,448 | 647,619 / 152,128 / 123,854 | 759 | 91 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/league.js・navbar.js |
| `saikyo/index.html` | 4,219 / 1,361 / 993 | 448,676 / 88,953 / 69,448 | 591,860 / 133,676 / 108,565 | 56 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/saikyo.js・navbar.js |
| `saikyo/2025/index.html` | 30,643 / 4,262 / 3,202 | 448,676 / 88,953 / 69,448 | 591,860 / 133,676 / 108,565 | 381 | 24 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/saikyo.js・navbar.js |
| `saikyo/players/index.html` | 339,207 / 64,610 / 49,019 | 448,676 / 88,953 / 69,448 | 591,860 / 133,676 / 108,565 | 46 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/saikyo.js・navbar.js |
| `log/index.html` | 16,981 / 4,013 / 3,163 | 448,676 / 88,953 / 69,448 | 565,720 / 125,997 / 101,884 | 246 | 30 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/log.js・navbar.js |
| `calendar/index.html` | 39,176 / 4,420 / 3,383 | 450,456 / 89,998 / 70,281 | 564,107 / 126,476 / 102,155 | 405 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/calendar.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・assets/search_match.js・assets/calendar.js・navbar.js |
| `wayhome/index.html` | 46,146 / 6,653 / 4,865 | 448,676 / 88,953 / 69,448 | 549,121 / 120,506 / 97,053 | 523 | 48 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・video_wayhome.js・navbar.js |
| `wayhome/76OsWTSSnso.html` | 6,042 / 2,183 / 1,680 | 448,676 / 88,953 / 69,448 | 545,207 / 118,891 / 95,724 | 69 | 4 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・wayhome_episodes.js・navbar.js |
| `mtsuku/index.html` | 64,229 / 10,519 / 7,668 | 448,676 / 88,953 / 69,448 | 549,121 / 120,506 / 97,053 | 667 | 63 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・video_wayhome.js・navbar.js |
| `rh_results.html` | 3,654 / 1,379 / 1,015 | 448,676 / 88,953 / 69,448 | 546,570 / 119,341 / 96,086 | 125 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・table.js・navbar.js |
| `rh_results_detail.html` | 140,416 / 16,580 / 12,839 | 448,676 / 88,953 / 69,448 | 546,570 / 119,341 / 96,086 | 3,832 | 300 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・table.js・navbar.js |
| `resource_dictionary.html` | 6,008 / 2,020 / 1,499 | 451,478 / 90,308 / 70,528 | 553,455 / 122,428 / 98,637 | 84 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・resource_dictionary.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・navbar.js・resource_dictionary.js |
| `resource_efficiency.html` | 18,832 / 3,591 / 2,552 | 448,676 / 88,953 / 69,448 | 543,355 / 117,789 / 94,846 | 345 | 0 | assets/vendor/bootstrap/css/bootstrap.min.css・style.css・assets/vendor/bootstrap/js/bootstrap.bundle.min.js・navbar.js |

### 1-2. CSS・JS のファイル

| ファイル | そのまま / gzip / brotli |
|---|---|
| `assets/calendar.css` | 1,780 / 1,045 / 833 |
| `assets/calendar.js` | 16,612 / 6,320 / 5,382 |
| `assets/league.js` | 101,904 / 33,017 / 27,914 |
| `assets/live.js` | 31,756 / 10,892 / 9,438 |
| `assets/log.js` | 22,365 / 8,208 / 7,038 |
| `assets/pro.js` | 60,534 / 19,086 / 16,563 |
| `assets/saikyo.js` | 48,505 / 15,887 / 13,719 |
| `assets/search_match.js` | 2,360 / 1,322 / 1,094 |
| `assets/title.js` | 42,350 / 13,703 / 11,934 |
| `assets/top.css` | 3,325 / 1,657 / 1,363 |
| `assets/top.js` | 23,240 / 8,122 / 7,010 |
| `assets/vendor/bootstrap/css/bootstrap.min.css` | 232,065 / 30,601 / 22,747 |
| `assets/vendor/bootstrap/js/bootstrap.bundle.min.js` | 80,447 / 23,775 / 21,191 |
| `navbar.js` | 14,232 / 5,061 / 4,207 |
| `resource_dictionary.css` | 2,802 / 1,355 / 1,080 |
| `resource_dictionary.js` | 7,298 / 3,284 / 2,711 |
| `style.css` | 216,611 / 58,352 / 46,701 |
| `table.js` | 3,215 / 1,552 / 1,240 |
| `video_wayhome.js` | 5,766 / 2,717 / 2,207 |
| `wayhome_episodes.js` | 1,852 / 1,102 / 878 |

### 1-3. HTML が重い順の上位 20 ページ（全公開ページ 3,791 枚から）

| 順 | ページ | そのまま / gzip / brotli | DOM の要素数 | 画像（img） |
|---|---|---|---|---|
| 1 | `live/index.html` | 1,314,980 / 128,871 / 84,996 | 11,733 | 1,006 |
| 2 | `pro/index.html` | 802,500 / 88,600 / 65,763 | 12,044 | 846 |
| 3 | `saikyo/players/index.html` | 339,207 / 64,610 / 49,019 | 46 | 0 |
| 4 | `saikyo/vs/index.html` | 265,104 / 59,305 / 45,277 | 323 | 38 |
| 5 | `index.html` | 160,973 / 15,619 / 11,712 | 1,775 | 167 |
| 6 | `rh_results_detail.html` | 140,416 / 16,580 / 12,839 | 3,832 | 300 |
| 7 | `live/joryu-nihon-series/2024/q.html` | 83,897 / 7,425 / 5,689 | 1,041 | 119 |
| 8 | `live/joryu-nihon-series/2023/q.html` | 83,153 / 7,328 / 5,626 | 1,028 | 117 |
| 9 | `live/nihon-series/2018/q.html` | 81,847 / 7,394 / 5,782 | 1,017 | 118 |
| 10 | `live/nihon-series/2019/q.html` | 81,475 / 7,277 / 5,677 | 1,016 | 118 |
| 11 | `live/joryu-nihon-series/2022/q.html` | 80,861 / 7,372 / 5,714 | 999 | 115 |
| 12 | `live/nihon-series/2016/q.html` | 72,827 / 6,919 / 5,435 | 904 | 107 |
| 13 | `live/wrc/4/q.html` | 70,623 / 7,794 / 5,902 | 871 | 113 |
| 14 | `live/nihon-series/2017/q.html` | 69,438 / 6,463 / 5,083 | 865 | 101 |
| 15 | `live/joryu-nihon-series/2020/q.html` | 66,065 / 6,337 / 4,954 | 815 | 92 |
| 16 | `live/joryu-nihon-series/2019/q.html` | 65,895 / 6,280 / 4,974 | 813 | 92 |
| 17 | `live/joryu-nihon-series/2018/q.html` | 64,915 / 6,353 / 5,045 | 800 | 90 |
| 18 | `mtsuku/index.html` | 64,229 / 10,519 / 7,668 | 667 | 63 |
| 19 | `live/joryu-nihon-series/2021/q.html` | 63,702 / 6,098 / 4,786 | 790 | 88 |
| 20 | `houou/ranking/term-plus-rate/index.html` | 63,651 / 8,657 / 6,552 | 793 | 90 |

### 2-1. Bootstrap の CSS・JS を読むページの数（型ごと）

| 型（パスの先頭） | ページ数 | bootstrap.min.css を読む | bootstrap.bundle.min.js を読む |
|---|---|---|---|
| `live` | 1,169 | 1,169 | 1,169 |
| `pro` | 1,100 | 1,100 | 1,100 |
| `saikyo` | 912 | 912 | 912 |
| `title` | 388 | 388 | 388 |
| `mtsuku` | 62 | 62 | 62 |
| `wayhome` | 47 | 47 | 47 |
| `study` | 41 | 41 | 41 |
| `exam` | 14 | 14 | 14 |
| `houou` | 13 | 13 | 13 |
| `jwrc` | 12 | 12 | 12 |
| `ouka` | 12 | 12 | 12 |
| `wrcr` | 12 | 12 | 12 |
| `404.html` | 1 | 1 | 1 |
| `calendar` | 1 | 1 | 1 |
| `index.html` | 1 | 1 | 1 |
| `log` | 1 | 1 | 1 |
| `r` | 1 | 1 | 1 |
| `resource_dictionary.html` | 1 | 1 | 1 |
| `resource_efficiency.html` | 1 | 1 | 1 |
| `rh_results.html` | 1 | 1 | 1 |
| `rh_results_detail.html` | 1 | 1 | 1 |
| 計 | 3,791 | 3,791 | 3,791 |

### 2-2. 生成物の HTML の class に出る Bootstrap のクラス（型ごとの出現数）

Bootstrap の CSS が定義するクラスは 2,025 個。自前の CSS が定義するクラスは style.css 559・assets/top.css 15・assets/calendar.css 8・resource_dictionary.css 12。
両方が定義するクラス（自前の CSS が上書きしているもの）: `btn`・`container-fluid`・`dropdown-item`・`dropdown-menu`・`nav-link`・`navbar`・`navbar-brand`・`navbar-collapse`・`navbar-dark`・`navbar-toggler`・`show`・`visually-hidden-focusable`

| 型 | visually-hidden | visually-hidden-focusable | ほかの Bootstrap のクラス |
|---|---|---|---|
| `live` | 9,421 | 1,169 | なし |
| `saikyo` | 7,549 | 912 | なし |
| `pro` | 3,545 | 1,100 | なし |
| `title` | 1,454 | 388 | なし |
| `mtsuku` | 344 | 62 | なし |
| `rh_results_detail.html` | 303 | 1 | なし |
| `wayhome` | 196 | 47 | なし |
| `index.html` | 219 | 1 | なし |
| `study` | 122 | 41 | なし |
| `exam` | 41 | 14 | なし |
| `houou` | 22 | 13 | なし |
| `jwrc` | 22 | 12 | なし |
| `wrcr` | 22 | 12 | なし |
| `ouka` | 20 | 12 | なし |
| `r` | 14 | 1 | なし |
| `calendar` | 9 | 1 | なし |
| `log` | 3 | 1 | なし |
| `rh_results.html` | 3 | 1 | なし |
| `resource_dictionary.html` | 2 | 1 | なし |
| `404.html` | 0 | 1 | なし |
| `resource_efficiency.html` | 0 | 1 | なし |

### 2-3. ソース（JS・生成スクリプト・手書きの HTML）の class の文脈に出る Bootstrap のクラス

`class="…"`・`className =`・`classList.*()`・`closest()`・`querySelector*()` の引数に出るものだけ（`scripts/tests/` を除く）。
`h1`・`h2`・`nav` は要素のセレクタ（`querySelector('h2')` など）として当たったもので、Bootstrap のクラスとしては使っていない。

| クラス | 回数 | ファイル |
|---|---|---|
| `visually-hidden` | 559 | assets/pro.js・assets/title.js・index.html・resource_dictionary.html・resource_dictionary.js・rh_results.html・rh_results_detail.html・scripts/generate_houou_pages.py・scripts/generate_live_pages.py・scripts/generate_pro_pages.py・scripts/generate_resource_dictionary.py・scripts/generate_ryoei_pages.py・scripts/generate_saikyo_pages.py・scripts/generate_title_pages.py・scripts/generate_top_page.py・scripts/lib/page.py・scripts/lib/wayhome.py |
| `nav-item` | 12 | navbar.js |
| `nav-link` | 12 | navbar.js |
| `dropdown-item` | 11 | navbar.js |
| `visually-hidden-focusable` | 7 | 404.html・index.html・resource_dictionary.html・resource_efficiency.html・rh_results.html・rh_results_detail.html・scripts/lib/page.py |
| `nav` | 5 | assets/nav.js・navbar.js・table.js |
| `navbar` | 5 | navbar.js・table.js |
| `dropdown-menu` | 4 | navbar.js |
| `navbar-nav` | 3 | navbar.js |
| `dropdown` | 3 | navbar.js |
| `dropdown-toggle` | 3 | navbar.js |
| `lead` | 3 | scripts/actions_dashboard.py |
| `navbar-dark` | 2 | navbar.js |
| `bg-dark` | 2 | navbar.js |
| `navbar-brand` | 2 | navbar.js |
| `card` | 2 | scripts/actions_dashboard.py |
| `h2` | 1 | assets/ryoei/world.js |
| `h1` | 1 | assets/ryoei/world.js |
| `btn` | 1 | navbar.js |
| `navbar-expand-lg` | 1 | navbar.js |
| `container-fluid` | 1 | navbar.js |
| `navbar-toggler` | 1 | navbar.js |
| `navbar-toggler-icon` | 1 | navbar.js |
| `collapse` | 1 | navbar.js |
| `navbar-collapse` | 1 | navbar.js |
| `me-auto` | 1 | navbar.js |
| `mb-2` | 1 | navbar.js |
| `mb-lg-0` | 1 | navbar.js |
| `badge` | 1 | scripts/actions_dashboard.py |
| `row` | 1 | scripts/promo_video/dictionary/compose.py |

### 2-4. `data-bs-*` の属性・Bootstrap の JS の API・`--bs-*`

| 種類 | ファイル:行 | 中身 |
|---|---|---|
| data-bs-* | `navbar.js:14` | `data-bs-toggle` |
| data-bs-* | `navbar.js:25` | `data-bs-toggle` |
| data-bs-* | `navbar.js:25` | `data-bs-target` |
| data-bs-* | `navbar.js:37` | `data-bs-toggle` |
| data-bs-* | `navbar.js:45` | `data-bs-toggle` |
| data-bs-* | `navbar.js:53` | `data-bs-toggle` |
| 読み込み（API の呼び出しではない） | `404.html:10` | `bootstrap.min` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `404.html:13` | `bootstrap.bundle` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `index.html:22` | `bootstrap.min` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `index.html:25` | `bootstrap.bundle` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `resource_dictionary.html:21` | `bootstrap.min` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `resource_dictionary.html:24` | `bootstrap.bundle` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `resource_efficiency.html:21` | `bootstrap.min` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `resource_efficiency.html:24` | `bootstrap.bundle` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `rh_results.html:21` | `bootstrap.min` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `rh_results.html:24` | `bootstrap.bundle` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `rh_results_detail.html:21` | `bootstrap.min` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `rh_results_detail.html:24` | `bootstrap.bundle` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `scripts/lib/page.py:109` | `bootstrap.min` の読み込みの行 |
| 読み込み（API の呼び出しではない） | `scripts/lib/page.py:112` | `bootstrap.bundle` の読み込みの行 |
| --bs-* | `assets/ryoei/world.css:33` | `--bs-navbar-toggler-icon-bg` |
| --bs-* | `style.css:22` | `--bs-link-color-rgb` |
| --bs-* | `style.css:22` | `--bs-link-hover-color-rgb` |
| --bs-* | `style.css:27` | `--bs-navbar-` |
| --bs-* | `style.css:28` | `--bs-dropdown-` |
| --bs-* | `style.css:32` | `--bs-link-color` |
| --bs-* | `style.css:33` | `--bs-link-color-rgb` |
| --bs-* | `style.css:34` | `--bs-link-hover-color` |
| --bs-* | `style.css:35` | `--bs-link-hover-color-rgb` |
| --bs-* | `style.css:393` | `--bs-body-bg` |
| --bs-* | `style.css:394` | `--bs-body-color` |
| --bs-* | `style.css:395` | `--bs-link-color` |
| --bs-* | `style.css:396` | `--bs-link-color-rgb` |
| --bs-* | `style.css:397` | `--bs-link-hover-color` |
| --bs-* | `style.css:398` | `--bs-link-hover-color-rgb` |
| --bs-* | `style.css:997` | `--bs-dropdown-bg` |
| --bs-* | `style.css:998` | `--bs-dropdown-color` |
| --bs-* | `style.css:999` | `--bs-dropdown-border-color` |
| --bs-* | `style.css:1000` | `--bs-dropdown-link-color` |
| --bs-* | `style.css:1001` | `--bs-dropdown-link-hover-color` |
| --bs-* | `style.css:1002` | `--bs-dropdown-link-hover-bg` |
| --bs-* | `style.css:1003` | `--bs-dropdown-link-active-color` |
| --bs-* | `style.css:1004` | `--bs-dropdown-link-active-bg` |
| --bs-* | `style.css:5555` | `--bs-link-color` |
| --bs-* | `style.css:5556` | `--bs-link-color-rgb` |
| --bs-* | `style.css:5557` | `--bs-link-hover-color` |
| --bs-* | `style.css:5558` | `--bs-link-hover-color-rgb` |
| --bs-* | `style.css:5578` | `--bs-navbar-color` |
| --bs-* | `style.css:5579` | `--bs-navbar-hover-color` |
| --bs-* | `style.css:5580` | `--bs-navbar-active-color` |
| --bs-* | `style.css:5581` | `--bs-navbar-brand-color` |
| --bs-* | `style.css:5582` | `--bs-navbar-brand-hover-color` |
| --bs-* | `style.css:5583` | `--bs-navbar-toggler-border-color` |
| --bs-* | `style.css:5584` | `--bs-navbar-toggler-icon-bg` |
| --bs-* | `style.css:5591` | `--bs-navbar-toggler-icon-bg` |
| --bs-* | `style.css:5613` | `--bs-dropdown-bg` |
| --bs-* | `style.css:5614` | `--bs-dropdown-color` |
| --bs-* | `style.css:5615` | `--bs-dropdown-border-color` |
| --bs-* | `style.css:5616` | `--bs-dropdown-link-color` |
| --bs-* | `style.css:5617` | `--bs-dropdown-link-hover-color` |
| --bs-* | `style.css:5618` | `--bs-dropdown-link-hover-bg` |
| --bs-* | `style.css:5619` | `--bs-dropdown-link-active-color` |
| --bs-* | `style.css:5620` | `--bs-dropdown-link-active-bg` |
| --bs-* | `style.css:5621` | `--bs-dropdown-border-radius` |
| --bs-* | `style.css:7122` | `--bs-link-color` |

生成物の HTML には `data-bs-*` は無い（0件）。

### 2-5. Bootstrap の CSS のうち、読み込み時に当たる規則（手元のサーバで Playwright の CSS カバレッジ）

bootstrap.min.css は 232,065 バイト。
| ページ | 当たった範囲（バイト） | 規則の数 |
|---|---|---|
| `index.html` | 7,109 | 26 |
| `pro/index.html` | 7,494 | 31 |
| `pro/hisato.sasaki.22/index.html` | 7,068 | 25 |
| `pro/compare/index.html` | 7,222 | 27 |
| `title/index.html` | 7,171 | 26 |
| `title/houou/42.html` | 7,036 | 24 |
| `live/index.html` | 7,210 | 27 |
| `live/houou/42.html` | 7,036 | 24 |
| `live/joryu-nihon-series/2024/q.html` | 7,036 | 24 |
| `houou/index.html` | 6,932 | 21 |
| `houou/players/index.html` | 7,171 | 26 |
| `houou/ranking/total/index.html` | 7,279 | 27 |
| `saikyo/index.html` | 6,932 | 21 |
| `saikyo/2025/index.html` | 7,068 | 25 |
| `saikyo/players/index.html` | 7,171 | 26 |
| `log/index.html` | 7,251 | 28 |
| `calendar/index.html` | 7,145 | 25 |
| `wayhome/index.html` | 7,210 | 27 |
| `wayhome/76OsWTSSnso.html` | 6,932 | 21 |
| `mtsuku/index.html` | 7,210 | 27 |
| `rh_results.html` | 7,214 | 25 |
| `rh_results_detail.html` | 7,214 | 25 |
| `resource_dictionary.html` | 6,932 | 21 |
| `resource_efficiency.html` | 6,932 | 21 |
| `404.html` | 6,932 | 21 |

当たった規則（何ページで当たったか。全 25 ページ）:

| ページ数 | セレクタ |
|---|---|
| 25 | `(prefers-reduced-motion:no-preference)` |
| 25 | `*,::after,::before` |
| 25 | `.h1,.h2,.h3,.h4,.h5,.h6,h1,h2,h3,h4,h5,h6` |
| 25 | `.h1,h1` |
| 25 | `.navbar` |
| 25 | `.visually-hidden,.visually-hidden-focusable:not(:focus):not(:focus-within)` |
| 25 | `.visually-hidden-focusable:not(:focus):not(:focus-within):not(caption),.visually-hidden:not(caption)` |
| 25 | `:root` |
| 25 | `:root,[data-bs-theme=light]` |
| 25 | `[type=button],[type=reset],[type=submit],button` |
| 25 | `[type=button]:not(:disabled),[type=reset]:not(:disabled),[type=submit]:not(:disabled),button:not(:disabled)` |
| 25 | `a` |
| 25 | `body` |
| 25 | `button` |
| 25 | `button,input,optgroup,select,textarea` |
| 25 | `button,select` |
| 25 | `img,svg` |
| 25 | `p` |
| 16 | `dl,ol,ul` |
| 16 | `ol,ul` |
| 13 | `[hidden]` |
| 11 | `.h2,h2` |
| 10 | `[type=search]` |
| 10 | `[type=search]::-webkit-search-cancel-button` |
| 5 | `table` |
| 4 | `caption` |
| 4 | `tbody,td,tfoot,th,thead,tr` |
| 4 | `th` |
| 3 | `summary` |

### 2-6. 型ごとに、Bootstrap を外すと自前で書く必要があるもの（2-5 のカバレッジと 2-2〜2-4 から）

全型に共通（どの代表のページでも当たる 17 規則）: Reboot の土台（`*,::before,::after` の `box-sizing`、`body` のフォント・行間・地と字の色・`-webkit-text-size-adjust`、見出し〈`h1`〜`h6`〉と `p` の余白と大きさ、`a` の色と下線〈style.css は Bootstrap の `--bs-link-color(-rgb)` を上書きする形で色を決めているので、`a {}` に直接書き直す〉、`button`・`input` の初期化、`img,svg` の `vertical-align`）、`:root` の変数（3,705 バイトの `:root,[data-bs-theme=light]` ほか。Reboot の規則がそれを読む）、`(prefers-reduced-motion:no-preference)` の `scroll-behavior`、`.visually-hidden`・`.visually-hidden-focusable`（全ページ）、`.navbar`（新しいナビの帯の `nav` に残る class。`display:flex` などの配置）。Bootstrap の JS は全型で外してよい見込み（2-4）。style.css の `--bs-*` の上書き（45 行、2-4 の表）は、外すと読む側が無くなるので消すか自前の変数に替える。

| 型 | 共通のほかに要るもの（代表のページで当たった Bootstrap の規則） |
|---|---|
| トップ（`index.html`） | `h2`、`[hidden]`、`ul`・`ol`・`dl` の余白、`summary` の `display: list-item` |
| pro/（一覧） | 表（`table` の `border-collapse`・`caption`・`th` の `text-align: inherit`・`tbody,td,…` の `border`）、検索欄（`[type=search]` の見た目の初期化と取り消しボタン）、`[hidden]`、`ul`・`ol`、`summary` |
| pro/（個別・比較） | 個別は `h2`・`[hidden]`・`ul`・`ol`。比較は `table`・`[type=search]`・`[hidden]`・`ul`・`ol` |
| title/ | 入口は `[type=search]`・`[hidden]`・`ul`・`ol`。期のページは `h2`・`ul`・`ol` |
| live/ | 入口は `h2`・`[type=search]`・`[hidden]`・`ul`・`ol`。期・個別は `h2`・`ul`・`ol` |
| houou/・ouka/・jwrc/・wrcr/ | トップは共通だけ。個人成績は `[type=search]`・`[hidden]`・`ul`・`ol`。ランキングは表（`table`・`caption`・`th`・`tbody,td,…`）と `ul`・`ol` |
| saikyo/ | トップは共通だけ。年度は `h2`・`[hidden]`・`ul`・`ol`。個人成績は `[type=search]`・`[hidden]`・`ul`・`ol` |
| log/ | `h2`・`[type=search]`・`[hidden]`・`ul`・`ol`・`summary` |
| calendar/ | `h2`・`[type=search]`・`[hidden]` |
| 動画系（wayhome/・mtsuku/・study/・exam/） | 一覧は `h2`・`[type=search]`・`[hidden]`・`ul`・`ol`。各話は共通だけ |
| rh_results.html・rh_results_detail.html | 表（`table`・`caption`・`th`・`tbody,td,…`）。帯だけ新しい形のページで、style.css の旧い系統の規則（`--bs-link-*` を使う所）も見直す |
| resource_dictionary.html・resource_efficiency.html・404.html | 共通だけ |

### 3. style.css

| | そのまま | gzip | brotli |
|---|---|---|---|
| 全体 | 216,611 | 58,352 | 46,701 |
| コメントと空白を落とした場合 | 107,066 | 18,881 | 16,060 |

節（先頭が `/* ====` の行で分けた系統）ごと:

| 行 | 節 | そのまま | コメントと空白を落とした場合 | 静的に未使用の規則のバイト |
|---|---|---|---|---|
| 1 | 全ページ共通のフォント | 546 | 141 | 0 |
| 13 | リンクの見た目(#26) | 6,604 | 1,330 | 238 |
| 180 | 絞り込みの入力欄(番組の一覧ほか) | 176 | 60 | 0 |
| 188 | .mj-table 系(型A: 表とフィルターのみのページ)共通スタイル | 8,786 | 2,125 | 191 |
| 383 | 帯だけ新しい形のページの暗い配色(牌効率・成績・成績詳細、2026-12-07、#719) | 2,041 | 1,200 | 0 |
| 438 | .mj-table-auto(画像列を持たない多列テキストテーブル) | 346 | 26 | 0 |
| 446 | #rh_results_table 固有(平野良栄の公式戦成績) | 660 | 60 | 0 |
| 457 | #rh_results_detail_table 固有(平野良栄の公式戦成績詳細) | 3,245 | 464 | 0 |
| 513 | .mj-lead(ページ末尾の説明文。#158) | 1,305 | 369 | 0 |
| 549 | video_wayhome.html 専用スタイル(#102第2段: 新サイトのパイロット) | 12,885 | 4,617 | 0 |
| 931 | video_wayhome.html(一覧)専用スタイル(#188/#189/#190) | 9,698 | 2,785 | 104 |
| 1167 | エピソード個別ページ専用スタイル(wayhome/<動画ID>.html、#162) | 4,709 | 1,679 | 0 |
| 1304 | 最強戦(saikyo/、#319・#549) | 31,155 | 16,328 | 476 |
| 2321 | タイトル戦(title/、#222) | 13,150 | 5,775 | 0 |
| 2712 | 放送対局(live/ 以下、#346) | 7,051 | 2,645 | 85 |
| 2941 | 順位変動の土台(旧 houou_race.html、#507。houou/・ouka/・jwrc/ の race/ が使う。旧ページは #582 で消した) | 8,805 | 5,839 | 245 |
| 3309 | 鳳凰戦の新ページ houou/(#518、未公開) | 34,123 | 21,502 | 868 |
| 4695 | 連盟プロの新ページ pro/(#219、公開は #641。docs/notes/pro-pages.md) | 21,449 | 10,957 | 0 |
| 5495 | 新サイトのデザインの基本の形(#107、docs/decisions/design-renewal.md)を houou/ に当てはめる(2026-10-13) | 33,974 | 20,386 | 0 |
| 6805 | 新しいナビ(#101、2026-11-04 の決定・案 A。navbar.js の mjNavBand()・assets/nav.js) | 9,689 | 5,360 | 0 |
| 7167 | 「ログ」のページ log/(#639、公開は #640。docs/notes/log-page.md) | 6,214 | 3,418 | 0 |

規則の判定（規則の本文〈セレクタと `{}`〉のバイト。コメント・空白・@ の行は含まない）:

| 判定 | 規則の数 | バイト |
|---|---|---|
| 使われている（HTML に出る） | 610 | 79,740 |
| 未判定（JS の文字列にだけ出る） | 416 | 47,398 |
| 静的に未使用 | 31 | 2,207 |

静的に未使用と判定した規則のセレクタ（全件）:

- `img.links`
- `img.thumbnails`
- `img.avatar`
- `img.twitter`
  - 上の4本は 2026-12-15 に消した（CHAT-1215-SRV-61）
- `.mj-table td.mj-left`（2026-12-13 に消した。CHAT-1213-SRV-52）
- `body.mj-table-page nav.navbar .navbar-collapse.show`
- `body:has(.mj-video-page) nav.navbar .navbar-collapse.show`
  - 上の2本は 2026-12-11 に解消（CHAT-1211-TOP-63・64）: 古いナビ向けの規則と一緒に消した
- `.mj-saikyo-n-hit-toggle`（消した）
- `.mj-saikyo-n-hit-toggle .mj-saikyo-n-name`（消した）
- `.mj-saikyo-n-hit-toggle[aria-expanded="true"] .mj-saikyo-n-toggle`（消した）
  - 上の3本は 2026-12-13 に消した（CHAT-1213-SRV-52）。ほかの規則と一覧になっていた `:active`・`:focus-visible` は 2026-12-14 に外した（CHAT-1214-SRV-57）
- `.mj-saikyo-n-vs-seg.is-draw`
- `.mj-members-overlay`（女流勉強会のメンバー限定の回のカードに `scripts/lib/study.py` が付ける。今のデータには無いので残す。CHAT-1215-SRV-61）
- `.mj-race-row.z-up,
.mj-race-rk.z-up`
- `.mj-race-row.z-down,
.mj-race-rk.z-down`
- `.mj-houou-lg-peak.ink0`
- `.mj-houou-lg-peak.ink1`
- `.mj-houou-lg-peak.ink2`
- `.mj-houou-lg-peak.ink3`
- `.mj-houou-lg-peak.ink4`
- `.mj-houou-lg-peak.ink5`
- `.mj-houou-lg-peak.ink6`
- `.mj-houou-lg-peak.ink7`
- `.mj-houou-lg-peak.ink8`
- `.mj-houou-lg-peak.ink9`
- `.mj-houou-lg-peak.ink10`
- `.mj-houou-lg-peak.ink11`
- `.mj-houou-lg-peak.ink12`
- `.mj-houou-lg-peak.ink13`
- `.mj-houou-lg-up,
.mj-houou-lg-down`
- `.mj-houou-lg-up`
- `.mj-houou-lg-down`

### 4. `pro/index.html` の1件あたり

1件 = 表の1行（tbody の tr）。件数 1,098、ページ 802,500 バイトのうち一覧が 770,211 バイト、1件の平均 701.5 バイト。
ページ全体（そのまま / gzip / brotli）: 802,500 / 88,600 / 65,763

| 内訳 | 1件の平均（バイト） | 一覧の合計（バイト） |
|---|---|---|
| data-* 属性 | 316.5 | 347,539 |
| クラス名（class 属性） | 115.8 | 127,154 |
| URL（href・src） | 88.5 | 97,122 |
| タグ（閉じタグ） | 54.3 | 59,599 |
| タグ（開きタグの名前と <>） | 48.2 | 52,962 |
| 画像の属性（alt・width・height・loading） | 34.7 | 38,070 |
| 本文の文字 | 25.1 | 27,605 |
| その他の属性（scope・aria-*・hidden など） | 16.4 | 17,964 |
| 空白と改行 | 2.0 | 2,196 |

属性ごと（要素@属性名）の一覧の合計（上位 25）:

| 属性 | バイト |
|---|---|
| `span@class` | 74,576 |
| `td@data-sort` | 71,592 |
| `img@src` | 69,433 |
| `th@data-sort` | 36,555 |
| `tr@data-slug` | 32,081 |
| `a@href` | 27,689 |
| `a@class` | 26,352 |
| `img@class` | 26,226 |
| `tr@data-birthday` | 24,021 |
| `tr@data-hometown` | 23,118 |
| `tr@data-place` | 22,182 |
| `tr@data-rank` | 20,862 |
| `tr@data-gender` | 19,764 |
| `tr@data-joined` | 18,651 |
| `tr@data-league` | 17,667 |
| `tr@data-kana` | 17,568 |
| `img@data-initial` | 16,072 |
| `tr@data-ouka` | 14,508 |
| `th@scope` | 13,176 |
| `tr@data-sns` | 12,898 |
| `img@loading` | 12,690 |
| `img@height` | 10,152 |
| `img@width` | 9,306 |
| `img@alt` | 5,922 |
| `span@aria-hidden` | 4,788 |

まったく同じ属性の文字列の繰り返し（50回以上、上位 20）:

| 属性 | 回数 | 合計バイト |
|---|---|---|
| `class="mj-pro-row-link"` | 1,098 | 26,352 |
| `class="mj-pro-row-name"` | 1,098 | 26,352 |
| `class="mj-houou-suggest-photo"` | 846 | 26,226 |
| `data-sort="99"` | 1,463 | 21,945 |
| `class="is-ouka"` | 1,098 | 17,568 |
| `data-gender="男"` | 873 | 15,714 |
| `scope="row"` | 1,098 | 13,176 |
| `loading="lazy"` | 846 | 12,690 |
| `data-ouka=""` | 960 | 12,480 |
| `data-place="東京"` | 585 | 11,700 |
| `data-sort="東京"` | 585 | 11,115 |
| `class="mj-houou-suggest-photo is-initial"` | 252 | 10,584 |
| `height="40"` | 846 | 10,152 |
| `width="40"` | 846 | 9,306 |
| `data-sns="x"` | 612 | 7,956 |
| `data-league=""` | 503 | 7,545 |
| `data-hometown=""` | 405 | 6,885 |
| `data-rank="初段"` | 357 | 6,783 |
| `alt=""` | 846 | 5,922 |
| `aria-hidden="true"` | 252 | 4,788 |

削る案ごとの見込み（ページ全体で減るバイト。案は出すだけで決めていない。JS 側の手間は数えていない）:

| 案 | そのまま | gzip | brotli |
|---|---|---|---|
| 行の data-* のうち表の列と重なるもの（place・joined・rank）を省く | 61,695 | 6,006 | 3,481 |
| img の class・width・height・loading を CSS と JS に寄せる | 58,374 | 1,270 | 399 |
| a・span の class（mj-pro-row-link・mj-pro-row-name）を親のセレクタで当てる | 52,704 | 1,133 | 541 |
| 空の data-* 属性（data-league="" など）を省く | 27,369 | 688 | 228 |
| td の data-sort が中身と同じもの（例 <td data-sort="北陸">北陸）を省く | 21,084 | 603 | 228 |
| 写真の URL の共通の前後（https://pbs.twimg.com/profile_images/ と _80x80.jpg）を JS で補う形にする | 36,256 | 327 | 342 |
| 行頭の字下げと改行を省く | 3,291 | 85 | 57 |

1件の例:

```html
<tr data-kana="さ" data-place="静岡" data-joined="28" data-league="" data-ouka="" data-birthday="12-10" data-rank="四段" data-gender="男" data-hometown="静岡" data-sns="x" data-slug="hayato.sumi.28"><th scope="row" data-sort="すみはやと"><a class="mj-pro-row-link" href="hayato.sumi.28/"><img class="mj-houou-suggest-photo" src="https://pbs.twimg.com/profile_images/1913795040884957184/hfcs754j_80x80.jpg" alt="" width="40" height="40" loading="lazy" data-initial="鷲"><span class="mj-pro-row-name">鷲見隼人</span></a></th><td data-sort="静岡">静岡</td><td data-sort="028">28期</td><td data-sort="99"></td><td data-sort="99"><span class="is-ouka"></span></td></tr>
```

### 4. `live/index.html` の1件あたり

1件 = 一覧の1枚（li）。件数 970、ページ 1,314,980 バイトのうち一覧が 1,279,960 バイト、1件の平均 1319.5 バイト。
ページ全体（そのまま / gzip / brotli）: 1,314,980 / 128,871 / 84,996

| 内訳 | 1件の平均（バイト） | 一覧の合計（バイト） |
|---|---|---|
| data-* 属性 | 663.7 | 643,783 |
| クラス名（class 属性） | 240.6 | 233,378 |
| 本文の文字 | 126.9 | 123,071 |
| URL（href・src） | 86.5 | 83,890 |
| タグ（閉じタグ） | 65.1 | 63,134 |
| タグ（開きタグの名前と <>） | 63.5 | 61,572 |
| 画像の属性（alt・width・height・loading） | 47.0 | 45,590 |
| その他の属性（scope・aria-*・hidden など） | 26.0 | 25,220 |
| 空白と改行 | 0.3 | 322 |

属性ごと（要素@属性名）の一覧の合計（上位 25）:

| 属性 | バイト |
|---|---|
| `li@data-info` | 337,174 |
| `span@class` | 176,148 |
| `img@data-fallback` | 88,270 |
| `li@data-players` | 87,375 |
| `a@class` | 57,230 |
| `img@src` | 57,230 |
| `li@data-staff` | 47,782 |
| `a@href` | 26,660 |
| `li@data-access` | 21,708 |
| `li@data-taikai` | 21,385 |
| `li@data-stream` | 20,580 |
| `span@aria-hidden` | 18,430 |
| `li@data-year` | 16,640 |
| `img@loading` | 14,550 |
| `img@height` | 12,610 |
| `img@width` | 11,640 |
| `li@hidden` | 6,790 |
| `img@alt` | 6,790 |
| `li@data-stage` | 2,869 |

まったく同じ属性の文字列の繰り返し（50回以上、上位 20）:

| 属性 | 回数 | 合計バイト |
|---|---|---|
| `data-fallback="data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw=="` | 970 | 88,270 |
| `class="mj-saikyo-n-row mj-saikyo-n-row-link mj-live-n-row"` | 970 | 57,230 |
| `class="mj-live-n-sub"` | 1,940 | 42,680 |
| `class="mj-date-part"` | 1,630 | 34,230 |
| `class="mj-saikyo-n-chev"` | 970 | 24,250 |
| `class="mj-live-n-thumb"` | 970 | 23,280 |
| `class="mj-live-n-label"` | 970 | 23,280 |
| `class="mj-live-n-body"` | 970 | 22,310 |
| `aria-hidden="true"` | 970 | 18,430 |
| `loading="lazy"` | 970 | 14,550 |
| `height="180"` | 970 | 12,610 |
| `width="320"` | 970 | 11,640 |
| `data-access="free members"` | 289 | 7,803 |
| `data-stream="live video"` | 300 | 7,500 |
| `data-access="members"` | 322 | 7,084 |
| `data-stream="video"` | 350 | 7,000 |
| `data-access="free"` | 359 | 6,821 |
| `hidden` | 970 | 6,790 |
| `alt=""` | 970 | 6,790 |
| `class="mj-members"` | 322 | 6,118 |

削る案ごとの見込み（ページ全体で減るバイト。案は出すだけで決めていない。JS 側の手間は数えていない）:

| 案 | そのまま | gzip | brotli |
|---|---|---|---|
| data-info（検索用の語の束）を省き、JS が他の属性と本文から組み立てる | 337,174 | 54,630 | 33,932 |
| data-players・data-staff（本文の行と重なる）を省く | 135,157 | 14,675 | 10,226 |
| img の data-fallback（全件同じ data: URI）を省き、JS で補う | 88,270 | 1,343 | 316 |
| 矢印の span（mj-saikyo-n-chev）を CSS の ::after にする | 55,290 | 748 | 302 |
| img の alt・loading・width・height を CSS と JS に寄せる | 45,590 | 588 | -6 |
| a の class を3つから1つに（mj-saikyo-n-row mj-saikyo-n-row-link mj-live-n-row → mj-live-n-row） | 35,890 | 454 | 145 |
| サムネイルの URL の共通の前後（https://img.youtube.com/vi/ と /mqdefault.jpg）を JS で補う形にする | 36,860 | 335 | 147 |

1件の例:

```html
<li data-info="若獅子戦 第6期 ベスト16 第6期若獅子戦 ベスト16 D卓 2023-10-27 2023年10月27日 メンバー限定 ベスト16 C、D卓 塚越達也 加藤拓海 阿久津翔太 堀田翔平 松田彩花 松本峻" data-players="塚越達也、加藤拓海、阿久津翔太、堀田翔平" data-staff="松田彩花、松本峻" data-taikai="wakajishi" data-year="2023" data-access="members" data-stream="live" hidden><a class="mj-saikyo-n-row mj-saikyo-n-row-link mj-live-n-row" href="wakajishi/6/b16-d.html"><span class="mj-live-n-thumb"><img alt="" loading="lazy" width="320" height="180" src="https://img.youtube.com/vi/cUc-VW1SXpw/mqdefault.jpg" data-fallback="data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw=="></span><span class="mj-live-n-body"><span class="mj-live-n-label">第6期若獅子戦 ベスト16 D卓</span><span class="mj-live-n-sub"><span class="mj-date-part">2023年10月27日</span> <span class="mj-members">メンバー限定</span></span><span class="mj-live-n-sub">塚越達也、加藤拓海、阿久津翔太、堀田翔平</span></span><span class="mj-saikyo-n-chev" aria-hidden="true"></span></a></li>
```

### 5. 本番の配信（https://ryoei.pro/）

| パス | 状態 | 転送量 br（content-encoding） | 転送量 gzip（content-encoding） | リポジトリの brotli q11 / gzip -9 | Cache-Control | ETag | Content-Type | cf-cache-status |
|---|---|---|---|---|---|---|---|---|
| `index.html` | 200 | 15,206（br） | 15,490（gzip） | 11,712 / 15,619 | `public, max-age=0, must-revalidate` | `W/"bd5b8eaea9a665f8650adbc2ba9ff740"` | `text/html` | HIT |
| `pro/index.html` | 200 | 92,898（br） | 88,888（gzip） | 65,763 / 88,600 | `public, max-age=0, must-revalidate` | `W/"2ea0299d7d895f8e0cda7bbae9505cd1"` | `text/html` | HIT |
| `pro/hisato.sasaki.22/index.html` | 200 | 6,018（br） | 6,036（gzip） | 4,854 / 6,144 | `public, max-age=0, must-revalidate` | `W/"976c6c65757957aa5c4ec836fd8c022d"` | `text/html` | HIT |
| `pro/satoshi.oda.21/index.html` | 200 | 2,977（br） | 2,970（gzip） | 2,390 / 3,029 | `public, max-age=0, must-revalidate` | `W/"99b642aca83fbd3796495fcc8782da08"` | `text/html` | HIT |
| `pro/compare/index.html` | 200 | 1,914（br） | 1,987（gzip） | 1,512 / 2,015 | `public, max-age=0, must-revalidate` | `W/"2bdafee63be230adf67cf36e630a8f27"` | `text/html` | HIT |
| `title/index.html` | 200 | 4,469（br） | 4,746（gzip） | 3,628 / 4,789 | `public, max-age=0, must-revalidate` | `W/"f294a58797e1d005ef8aaa4871a87c39"` | `text/html` | HIT |
| `title/houou/index.html` | 200 | 2,391（br） | 2,573（gzip） | 1,904 / 2,589 | `public, max-age=0, must-revalidate` | `W/"24dce3ebbd66e96adb4383ecc42ccd76"` | `text/html` | HIT |
| `title/houou/42.html` | 200 | 2,086（br） | 2,173（gzip） | 1,681 / 2,182 | `public, max-age=0, must-revalidate` | `W/"2b076aeb814cc232db3bf801d04371cf"` | `text/html` | HIT |
| `live/index.html` | 200 | 138,528（br） | 128,816（gzip） | 84,996 / 128,871 | `public, max-age=0, must-revalidate` | `W/"0128e0b14ab05a97510d2e7f37e18c14"` | `text/html` | HIT |
| `live/houou/index.html` | 200 | 1,452（br） | 1,563（gzip） | 1,171 / 1,569 | `public, max-age=0, must-revalidate` | `W/"afb92cc35f1ada36b40aca660b7b0d37"` | `text/html` | HIT |
| `live/houou/42.html` | 200 | 1,525（br） | 1,620（gzip） | 1,212 / 1,628 | `public, max-age=0, must-revalidate` | `W/"b0ae3aba2a08852c5c6c56dfbf35f393"` | `text/html` | HIT |
| `live/joryu-nihon-series/2024/q.html` | 200 | 6,937（br） | 7,416（gzip） | 5,689 / 7,425 | `public, max-age=0, must-revalidate` | `W/"303aa237b7e9e5cb2d9c0da088713a6e"` | `text/html` | HIT |
| `houou/index.html` | 200 | 1,313（br） | 1,411（gzip） | 1,035 / 1,419 | `public, max-age=0, must-revalidate` | `W/"eab79bace2b4d3d84d54d0bfee1057f1"` | `text/html` | HIT |
| `houou/players/index.html` | 200 | 9,038（br） | 8,908（gzip） | 7,358 / 9,196 | `public, max-age=0, must-revalidate` | `W/"a1da97145f79dbaf7c88b7f1b7ec62a4"` | `text/html` | HIT |
| `houou/ranking/total/index.html` | 200 | 8,244（br） | 8,500（gzip） | 6,537 / 8,580 | `public, max-age=0, must-revalidate` | `W/"529e5572aa3f8e860714974cdc033501"` | `text/html` | HIT |
| `saikyo/index.html` | 200 | 1,247（br） | 1,358（gzip） | 993 / 1,361 | `public, max-age=0, must-revalidate` | `W/"1883360c6a5cc0972b72939712db4204"` | `text/html` | HIT |
| `saikyo/2025/index.html` | 200 | 4,004（br） | 4,229（gzip） | 3,202 / 4,262 | `public, max-age=0, must-revalidate` | `W/"d778acb208c14359739c78446e5c6f29"` | `text/html` | HIT |
| `saikyo/players/index.html` | 200 | 66,541（br） | 64,659（gzip） | 49,019 / 64,610 | `public, max-age=0, must-revalidate` | `W/"8ecdb15eac78fbdfe457b2e781bc7d97"` | `text/html` | HIT |
| `log/index.html` | 200 | 3,916（br） | 3,959（gzip） | 3,163 / 4,013 | `public, max-age=0, must-revalidate` | `W/"561613d7b577c507179eb793c76b5238"` | `text/html` | HIT |
| `calendar/index.html` | 200 | 4,105（br） | 4,381（gzip） | 3,383 / 4,420 | `public, max-age=0, must-revalidate` | `W/"2678bc4262d2cb53cbc473dcfb538805"` | `text/html` | HIT |
| `wayhome/index.html` | 200 | 6,385（br） | 6,598（gzip） | 4,865 / 6,653 | `public, max-age=0, must-revalidate` | `W/"deeef27c98e6217c48eb5dd81e2d0c5d"` | `text/html` | HIT |
| `wayhome/76OsWTSSnso.html` | 200 | 2,077（br） | 2,172（gzip） | 1,680 / 2,183 | `public, max-age=0, must-revalidate` | `W/"45feaa5da1f33fd8e9f8167e046b2b09"` | `text/html` | HIT |
| `mtsuku/index.html` | 200 | 9,958（br） | 10,444（gzip） | 7,668 / 10,519 | `public, max-age=0, must-revalidate` | `W/"1e51ba41c379aef1b24948762c4aa227"` | `text/html` | HIT |
| `rh_results.html` | 200 | 1,282（br） | 1,372（gzip） | 1,015 / 1,379 | `public, max-age=0, must-revalidate` | `W/"7b701fd4f12f93ff7d70964ed3abd810"` | `text/html` | HIT |
| `rh_results_detail.html` | 200 | 16,389（br） | 16,426（gzip） | 12,839 / 16,580 | `public, max-age=0, must-revalidate` | `W/"df99a0910f5667012e2d05dd984f61d4"` | `text/html` | HIT |
| `resource_dictionary.html` | 200 | 1,899（br） | 1,987（gzip） | 1,499 / 2,020 | `public, max-age=0, must-revalidate` | `W/"483d6fa52d91cc145ca2c222355dee3a"` | `text/html` | HIT |
| `resource_efficiency.html` | 200 | 3,474（br） | 3,574（gzip） | 2,552 / 3,591 | `public, max-age=0, must-revalidate` | `W/"975a951c0e0730afed7e77214df561e0"` | `text/html` | HIT |
| `assets/calendar.css` | 200 | 1,083（br） | 1,019（gzip） | 833 / 1,045 | `public, max-age=0, must-revalidate` | `W/"c2685e302391ee692237ba0d06bc9c32"` | `text/css` | HIT |
| `assets/calendar.js` | 200 | 6,744（br） | 6,194（gzip） | 5,382 / 6,320 | `public, max-age=0, must-revalidate` | `W/"2a9113064aa9c67505612c73f8401fbb"` | `text/javascript` | HIT |
| `assets/league.js` | 200 | 34,355（br） | 32,706（gzip） | 27,914 / 33,017 | `public, max-age=0, must-revalidate` | `W/"3dec4a1fbebe16a4c92df6a5cddaa476"` | `text/javascript` | HIT |
| `assets/live.js` | 200 | 11,798（br） | 10,747（gzip） | 9,438 / 10,892 | `public, max-age=0, must-revalidate` | `W/"e6af79a8bd1e2c18f2fb767e20000767"` | `text/javascript` | HIT |
| `assets/log.js` | 200 | 8,768（br） | 8,077（gzip） | 7,038 / 8,208 | `public, max-age=0, must-revalidate` | `W/"6591f30f35998559f3be70b32461c91e"` | `text/javascript` | HIT |
| `assets/pro.js` | 200 | 20,307（br） | 18,831（gzip） | 16,563 / 19,086 | `public, max-age=0, must-revalidate` | `W/"44abb4d4f6599b288f956527d30608de"` | `text/javascript` | HIT |
| `assets/saikyo.js` | 200 | 16,829（br） | 15,663（gzip） | 13,719 / 15,887 | `public, max-age=0, must-revalidate` | `W/"72529bbb611b2c464b0fec29d8311657"` | `text/javascript` | HIT |
| `assets/search_match.js` | 200 | 1,368（br） | 1,300（gzip） | 1,094 / 1,322 | `public, max-age=0, must-revalidate` | `W/"c7117ee4acb5b8d1e982766cc993e6c2"` | `text/javascript` | HIT |
| `assets/title.js` | 200 | 14,739（br） | 13,539（gzip） | 11,934 / 13,703 | `public, max-age=0, must-revalidate` | `W/"357bc2aa7bb64b1795aaa765f358636e"` | `text/javascript` | HIT |
| `assets/top.css` | 200 | 1,717（br） | 1,617（gzip） | 1,363 / 1,657 | `public, max-age=0, must-revalidate` | `W/"9b4018a36ac5dd68f73d471405300b2e"` | `text/css` | HIT |
| `assets/top.js` | 200 | 8,729（br） | 7,982（gzip） | 7,010 / 8,122 | `public, max-age=0, must-revalidate` | `W/"0bc11baaf6fe012cefa0978ba881af7e"` | `text/javascript` | HIT |
| `assets/vendor/bootstrap/css/bootstrap.min.css` | 200 | 33,107（br） | 30,823（gzip） | 22,747 / 30,601 | `public, max-age=2592000` | `W/"700d445a5d66319954bee39071c3c68f"` | `text/css` | HIT |
| `assets/vendor/bootstrap/js/bootstrap.bundle.min.js` | 200 | 24,509（br） | 23,706（gzip） | 21,191 / 23,775 | `public, max-age=2592000` | `W/"9f2c06f3d914732d08b99e2deafeb530"` | `text/javascript` | HIT |
| `navbar.js` | 200 | 5,202（br） | 4,949（gzip） | 4,207 / 5,061 | `public, max-age=0, must-revalidate` | `W/"37e34ac69b7ac0d646047803040710e7"` | `text/javascript` | HIT |
| `resource_dictionary.css` | 200 | 1,348（br） | 1,321（gzip） | 1,080 / 1,355 | `public, max-age=0, must-revalidate` | `W/"c4bfeb6ca0f0a57529a90849be2f3bbf"` | `text/css` | HIT |
| `resource_dictionary.js` | 200 | 3,364（br） | 3,199（gzip） | 2,711 / 3,284 | `public, max-age=0, must-revalidate` | `W/"cc6a6d51cd3fbc670018203ca78eb7cf"` | `text/javascript` | HIT |
| `style.css` | 200 | 58,415（br） | 57,845（gzip） | 46,701 / 58,352 | `public, max-age=0, must-revalidate` | `W/"5f3fa89f158b84507128b8e7d45082ea"` | `text/css` | HIT |
| `table.js` | 200 | 1,521（br） | 1,527（gzip） | 1,240 / 1,552 | `public, max-age=0, must-revalidate` | `W/"917bdd3810795242c860f70c1b2ec985"` | `text/javascript` | HIT |
| `video_wayhome.js` | 200 | 2,739（br） | 2,662（gzip） | 2,207 / 2,717 | `public, max-age=0, must-revalidate` | `W/"65928c074aa90be72cd099184ab5b567"` | `text/javascript` | HIT |
| `wayhome_episodes.js` | 200 | 1,067（br） | 1,077（gzip） | 878 / 1,102 | `public, max-age=0, must-revalidate` | `W/"8a04b5a82f7d664ee3c7c3558ca45b12"` | `text/javascript` | HIT |

### 6. ラボの計測（本番、3回の中央値）

| ページ | FCP（ms） | LCP（ms） | CLS | TBT（ms） | 転送量（バイト） | 要求数 | CSS の未使用（文字 / 全体） | JS の未使用の見積もり（文字 / 全体） |
|---|---|---|---|---|---|---|---|---|
| `/` | 1372 | 2196 | 0.0000 | 85 | 274,383 | 23 | 385,072 / 403,515 | 89,652 / 124,810 |
| `/pro/` | 1712 | 2080 | 0.0147 | 155 | 468,957 | 40 | 378,854 / 401,206 | 182,710 / 241,393 |
| `/pro/hisato.sasaki.22/` | 1536 | 1984 | 0.0000 | 0 | 356,777 | 20 | 381,278 / 401,206 | 188,490 / 241,393 |
| `/live/` | 1684 | 2912 | 0.0000 | 434 | 521,326 | 23 | 383,909 / 401,206 | 92,394 / 133,082 |
| `/title/` | 1332 | 2124 | 0.0000 | 0 | 556,718 | 24 | 383,213 / 401,206 | 99,147 / 140,094 |

3回の値（FCP / LCP / CLS / TBT）:

| ページ | 1回目 | 2回目 | 3回目 |
|---|---|---|---|
| `/` | 1372 / 2196 / 0.1898 / 51 | 1432 / 2156 / 0 / 85 | 1348 / 2228 / 0 / 123 |
| `/pro/` | 1700 / 2188 / 0.0147 / 159 | 1712 / 2080 / 0.0163 / 96 | 1764 / 1852 / 0.0097 / 155 |
| `/pro/hisato.sasaki.22/` | 1584 / 2016 / 0 / 0 | 1536 / 1984 / 0 / 0 | 1460 / 1804 / 0 / 0 |
| `/live/` | 1572 / 2912 / 0 / 336 | 1684 / 2904 / 0 / 434 | 1780 / 2920 / 0 / 533 |
| `/title/` | 1160 / 1904 / 0 / 0 | 1332 / 2124 / 0 / 0 | 1368 / 2392 / 0 / 0 |

## 後の段への材料（見立てであって決定ではない）

この節は計測から読める見立てで、平野さんの決定ではない。段の番号は #734 の本文の段。

### 段3（Bootstrap を外す）

- Bootstrap の CSS は全ページで約 232KB（gzip 約 30KB）を表示の前に読み、読み込み時に当たるのは約 7KB。当たる規則は 2-5 の 28 規則で、ほぼ Reboot の土台と `.visually-hidden` 系と `.navbar` に限られる。自前で書く量は「全型に共通の小さな土台（数十行）＋表・検索欄・`summary` の数規則」の見込み
- 型ごとの差は小さい（2-6）。手間が出るのは見た目の確かめ（全型の代表のページを外す前後で見比べる）と、style.css の `--bs-*` の上書き（45 行）と旧い系統のページ（rh_results 2枚・動画系の濃色ページ）の色の当て方の書き直し
- Bootstrap の JS（80KB、gzip 約 24KB。`defer`）は、新しいナビへの置き換えで使われていないので、先に外せる見込み。navbar.js の document.write の中の古いナビ（`data-bs-*`・`collapse`・`dropdown`）と、style.css の古いナビ向けの規則（3 の「未判定」の `.navbar …`・`#searchBoxes`）も一緒に片付けられる
  - 2026-12-11 に解消（CHAT-1211-TOP-63・64）: navbar.js の古いナビ（document.write）と style.css の古いナビ向けの規則・`#searchBoxes` を消した
- Bootstrap を外すと、style.css がその上に重ねている上書き（Bootstrap と同じ名前のクラス 12 個、2-2）が要らなくなる分もある

### 段4（CSS/JS に版を付けて長いキャッシュ）

- 今は HTML と自前の CSS・JS がすべて `max-age=0, must-revalidate`（毎回、再検証の往復が1回ずつ要る）。vendor だけ 30 日
- style.css はコメントと空白を落とすだけで gzip 58KB → 19KB（3 の表）。本番の brotli はその場の圧縮で段が低く（style.css で br 58KB、quality 11 なら 47KB、落とした後なら 16KB）、落とす効果は本番の方が大きく出る見込み

### 段6（重い入口）: 削れる見込みの大きい順（gzip で減るバイト。4 の表から）

| 順 | 案 | ページ | gzip で減る | そのままで減る |
|---|---|---|---|---|
| 1 | `data-info`（検索用の語の束）を省き、JS が他の属性と本文から組み立てる（#256 の主題） | /live/ | 54,630 | 337,174 |
| 2 | `data-players`・`data-staff`（本文の行と重なる）を省く | /live/ | 14,675 | 135,157 |
| 3 | 行の `data-*` のうち表の列と重なるもの（place・joined・rank）を省く | /pro/ | 6,006 | 61,695 |
| 4 | img の `data-fallback`（全件同じ data: URI）を省き、JS で補う | /live/ | 1,343 | 88,270 |
| 5 | img の class・width・height・loading を CSS と JS に寄せる | /pro/ | 1,270 | 58,374 |
| 6 | a・span の class を親のセレクタで当てる | /pro/ | 1,133 | 52,704 |
| 7 | 矢印の span を CSS の `::after` にする | /live/ | 748 | 55,290 |
| 8 | 空の `data-*` 属性を省く | /pro/ | 688 | 27,369 |

- 同じ文字列の繰り返し（class・幅と高さ・`loading`）は「そのまま」では大きく減るが、gzip の後はどれも 1KB 前後。gzip の後で効くのは、件ごとに中身が違って重なりのある `data-*`（1〜3）
- 一覧のほかに重いもの: `saikyo/players/index.html`（339KB のうち 98.9% が `<script type="application/json">` の埋め込み）、`saikyo/vs/index.html`（265KB のうち 88.4%）、`index.html`（161KB、要素 1,775・画像 167）。埋め込みの JSON を別のファイルにして長いキャッシュにする案は、段4・段6のどちらでも扱える
- ラボの TBT が大きいのは /live/（434ms）。要素 11,733・画像 1,006 の一覧を JS が読み込みの後に扱う分と見られる（内訳は測っていない）

## スクリプトの全文

同じ測り方で比べるときは、これらを1つのディレクトリに置き、「測り方」のコマンドで動かす（リポジトリの `scripts/` には入れていない）。

### sizes.js

```javascript
// 標準入力の1行1パス（またはJSONの文字列の配列）について、そのまま・gzip（level 9）・brotli（quality 11）のバイト数を JSON で出す。
// 使い方: printf '%s\n' a.html b.css | node sizes.js
// 文字列そのものを測るときは --stdin-json: [{"key":..,"text":..}] を読み、key ごとに3通りを返す
const fs = require('fs');
const zlib = require('zlib');

function measure(buf) {
  return {
    raw: buf.length,
    gzip: zlib.gzipSync(buf, { level: 9 }).length,
    br: zlib.brotliCompressSync(buf, {
      params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 11, [zlib.constants.BROTLI_PARAM_SIZE_HINT]: buf.length },
    }).length,
  };
}

const input = fs.readFileSync(0, 'utf8');
const out = {};
if (process.argv.includes('--stdin-json')) {
  for (const { key, text } of JSON.parse(input)) {
    out[key] = measure(Buffer.from(text, 'utf8'));
  }
} else {
  for (const p of input.split('\n').map((s) => s.trim()).filter(Boolean)) {
    out[p] = measure(fs.readFileSync(p));
  }
}
process.stdout.write(JSON.stringify(out));
```

### m1_pages.py

```python
"""1. ページの型ごとの重さ（リポジトリの生成物）。リポジトリの根で実行する。

python3 m1_pages.py <sizes.js のパス> > m1.json
"""
import collections
import json
import pathlib
import posixpath
import subprocess
import sys
from html.parser import HTMLParser

sys.path.insert(0, "scripts")
import check_asset_limits  # 公開されるファイルの一覧（.assetsignore を除く）

SIZES_JS = sys.argv[1]
REPRESENTATIVES = [
    "index.html",
    "pro/index.html", "pro/hisato.sasaki.22/index.html", "pro/satoshi.oda.21/index.html", "pro/compare/index.html",
    "title/index.html", "title/houou/index.html", "title/houou/42.html",
    "live/index.html", "live/houou/index.html", "live/houou/42.html", "live/joryu-nihon-series/2024/q.html",
    "houou/index.html", "houou/players/index.html", "houou/ranking/total/index.html",
    "saikyo/index.html", "saikyo/2025/index.html", "saikyo/players/index.html",
    "log/index.html", "calendar/index.html",
    "wayhome/index.html", "wayhome/76OsWTSSnso.html", "mtsuku/index.html",
    "rh_results.html", "rh_results_detail.html", "resource_dictionary.html", "resource_efficiency.html",
]
VOID = {"area", "base", "br", "col", "embed", "hr", "img", "input", "link", "meta", "source", "track", "wbr"}


class PageParser(HTMLParser):
    def __init__(self):
        super().__init__(convert_charrefs=True)
        self.in_head = False
        self.elements = 0
        self.images = 0
        self.css = []          # (href, blocking)
        self.js = []           # (src, blocking)
        self.inline_style = 0
        self.inline_script = 0
        self._inline = None
        self.bootstrap_css = False
        self.bootstrap_js = False

    def handle_starttag(self, tag, attrs):
        a = dict(attrs)
        self.elements += 1
        if tag == "head":
            self.in_head = True
        if tag == "body":
            self.in_head = False
        if tag == "img":
            self.images += 1
        if tag == "link" and "stylesheet" in (a.get("rel") or "").split():
            href = a.get("href") or ""
            media = a.get("media") or "all"
            self.css.append((href, self.in_head and media in ("all", "screen")))
            if "vendor/bootstrap" in href:
                self.bootstrap_css = True
        if tag == "script":
            src = a.get("src")
            if src:
                blocking = self.in_head and "defer" not in a and "async" not in a and a.get("type") != "module"
                self.js.append((src, blocking))
                if "vendor/bootstrap" in src:
                    self.bootstrap_js = True
            elif (a.get("type") or "text/javascript") in ("text/javascript", "module", "application/javascript"):
                self._inline = "script"
        if tag == "style":
            self._inline = "style"

    def handle_endtag(self, tag):
        if tag == "head":
            self.in_head = False
        if tag in ("script", "style"):
            self._inline = None

    def handle_data(self, data):
        if self._inline == "script":
            self.inline_script += len(data.encode())
        elif self._inline == "style":
            self.inline_style += len(data.encode())


def resolve(page, url):
    url = url.split("?")[0].split("#")[0]
    if url.startswith(("http:", "https:", "//", "data:")):
        return None
    if url.startswith("/"):
        return url.lstrip("/")
    return posixpath.normpath(posixpath.join(posixpath.dirname(page), url))


def page_type(path):
    return path.split("/")[0] if "/" in path else path


def sizes(paths):
    out = subprocess.run(["node", SIZES_JS], input="\n".join(paths), capture_output=True, text=True, check=True).stdout
    return json.loads(out)


def main():
    root = pathlib.Path(".")
    pages = sorted(f for f in check_asset_limits.published_files(root) if f.endswith(".html"))
    parsed = {}
    for p in pages:
        pp = PageParser()
        pp.feed(pathlib.Path(p).read_text(encoding="utf-8", errors="replace"))
        parsed[p] = pp
    # 型ごとの Bootstrap を読むページの数
    by_type = collections.defaultdict(lambda: {"pages": 0, "bootstrap_css": 0, "bootstrap_js": 0})
    for p, pp in parsed.items():
        t = by_type[page_type(p)]
        t["pages"] += 1
        t["bootstrap_css"] += pp.bootstrap_css
        t["bootstrap_js"] += pp.bootstrap_js
    # 代表のページ
    reps = []
    assets = set()
    for p in REPRESENTATIVES:
        pp = parsed[p]
        css = [(resolve(p, h), b) for h, b in pp.css]
        js = [(resolve(p, s), b) for s, b in pp.js]
        assets.update(x for x, _ in css + js if x)
        reps.append({"page": p, "css": css, "js": js, "elements": pp.elements, "images": pp.images,
                     "inline_style": pp.inline_style, "inline_script": pp.inline_script})
    sz = sizes(REPRESENTATIVES + sorted(a for a in assets if pathlib.Path(a).is_file()))
    for r in reps:
        r["html"] = sz[r["page"]]
        blocking = [x for x, b in r["css"] + r["js"] if b and x in sz]
        r["blocking"] = {k: sum(sz[x][k] for x in blocking) for k in ("raw", "gzip", "br")}
        r["blocking_files"] = blocking
        allf = [x for x, _ in r["css"] + r["js"] if x in sz]
        r["assets_total"] = {k: sum(sz[x][k] for x in allf) for k in ("raw", "gzip", "br")}
        missing = [x for x, _ in r["css"] + r["js"] if x not in sz]
        r["missing"] = missing
    top = sorted(pages, key=lambda f: -pathlib.Path(f).stat().st_size)[:20]
    topsz = sizes(top)
    json.dump({"pages_total": len(pages), "by_type": by_type, "representatives": reps,
               "assets": {a: sz[a] for a in sorted(assets) if a in sz},
               "top20": [{"page": p, **topsz[p], "elements": parsed[p].elements, "images": parsed[p].images} for p in top]},
              sys.stdout, ensure_ascii=False, indent=1)


if __name__ == "__main__":
    main()
```

### m2_bootstrap.py

```python
"""2. Bootstrap の使われ方。リポジトリの根で実行する。

python3 m2_bootstrap.py > m2.json
"""
import collections
import json
import pathlib
import re
import subprocess
import sys

sys.path.insert(0, "scripts")
import check_asset_limits

BS_CSS = "assets/vendor/bootstrap/css/bootstrap.min.css"
CLASS_SEL = re.compile(r"\.(-?[A-Za-z_][\w-]*)")
CLASS_ATTR = re.compile(r"""\bclass\s*=\s*(?:"([^"]*)"|'([^']*)')""")
DATA_BS = re.compile(r"data-bs-[\w-]+")
BS_API = re.compile(r"\bbootstrap\s*\.\s*(\w+)")
BS_VAR = re.compile(r"--bs-[\w-]+")


def css_classes(text):
    text = re.sub(r"/\*.*?\*/", "", text, flags=re.S)
    text = re.sub(r"url\([^)]*\)", "", text)
    names = set()
    # 宣言の中（{ } の内側）は見ない: セレクタの部分だけを拾う
    for sel in re.findall(r"([^{}]+)\{", text):
        if sel.strip().startswith("@"):
            continue
        names.update(CLASS_SEL.findall(sel))
    return names


def page_type(path):
    return path.split("/")[0] if "/" in path else path


def source_files():
    out = subprocess.run(["git", "ls-files"], capture_output=True, text=True, check=True).stdout.split()
    keep = []
    for f in out:
        if f.startswith(("docs/", "assets/vendor/", "workers/", ".github/", "data/")):
            continue
        if f.endswith((".js", ".py", ".css")) or (f.endswith(".html") and f.count("/") == 0):
            keep.append(f)
    return keep


def main():
    bs = css_classes(pathlib.Path(BS_CSS).read_text(encoding="utf-8"))
    own_css = {}
    for f in ["style.css", "assets/top.css", "assets/calendar.css", "resource_dictionary.css"]:
        own_css[f] = css_classes(pathlib.Path(f).read_text(encoding="utf-8"))
    own = set().union(*own_css.values())
    pages = sorted(f for f in check_asset_limits.published_files(pathlib.Path(".")) if f.endswith(".html"))
    per_type = collections.defaultdict(collections.Counter)      # 型 -> Bootstrap のクラス -> 出現数
    pages_using = collections.defaultdict(collections.Counter)   # 型 -> クラス -> ページ数
    data_bs_html = collections.defaultdict(collections.Counter)  # 型 -> data-bs-* -> 出現数
    for p in pages:
        text = pathlib.Path(p).read_text(encoding="utf-8", errors="replace")
        seen = set()
        for m in CLASS_ATTR.finditer(text):
            for c in (m.group(1) or m.group(2) or "").split():
                if c in bs:
                    per_type[page_type(p)][c] += 1
                    seen.add(c)
        for c in seen:
            pages_using[page_type(p)][c] += 1
        for d in DATA_BS.findall(text):
            data_bs_html[page_type(p)][d] += 1
    # ソース（JS・生成スクリプト・CSS・手書きの HTML）: Bootstrap のクラス名が語として出る回数、data-bs-*、API、--bs-*
    src_class = collections.defaultdict(collections.Counter)
    src_lines = {"data-bs": [], "api": [], "bs-var": []}
    word_re = re.compile(r"(?<![\w-])(" + "|".join(sorted(map(re.escape, bs), key=len, reverse=True)) + r")(?![\w-])")
    for f in source_files():
        if f in ("style.css",) or f.endswith(".css"):
            text = pathlib.Path(f).read_text(encoding="utf-8", errors="replace")
            for i, line in enumerate(text.splitlines(), 1):
                for v in BS_VAR.findall(line):
                    src_lines["bs-var"].append([f, i, v])
            continue
        text = pathlib.Path(f).read_text(encoding="utf-8", errors="replace")
        for i, line in enumerate(text.splitlines(), 1):
            if f.endswith((".js", ".py")) or f.endswith(".html"):
                # 文字列の中に出るクラス名だけを数える（引用符の中）
                for s in re.findall(r"""(["'`])((?:(?!\1).)*)\1""", line):
                    for w in word_re.findall(s[1]):
                        src_class[f][w] += 1
            for d in DATA_BS.findall(line):
                src_lines["data-bs"].append([f, i, d])
            for a in BS_API.findall(line):
                src_lines["api"].append([f, i, "bootstrap." + a])
            for v in BS_VAR.findall(line):
                src_lines["bs-var"].append([f, i, v])
    json.dump({
        "bootstrap_classes_defined": len(bs),
        "own_classes_defined": {k: len(v) for k, v in own_css.items()},
        "overlap_bs_and_own": sorted(bs & own),
        "html_by_type": {t: dict(c.most_common()) for t, c in sorted(per_type.items())},
        "pages_using_by_type": {t: dict(c.most_common()) for t, c in sorted(pages_using.items())},
        "data_bs_html": {t: dict(c) for t, c in sorted(data_bs_html.items())},
        "source_classes": {f: dict(c.most_common()) for f, c in sorted(src_class.items())},
        "source_lines": src_lines,
    }, sys.stdout, ensure_ascii=False, indent=1)


if __name__ == "__main__":
    main()
```

### m2b_source_classes.py

```python
"""2. の補い: JS・生成スクリプト・手書きの HTML で、class の文脈（class="…"・className・classList.*()）に出る Bootstrap のクラスを数える。
python3 m2b_source_classes.py > m2b.json
"""
import collections, json, pathlib, re, subprocess, sys
sys.path.insert(0, sys.argv[1] if len(sys.argv) > 1 else ".")
from m2_bootstrap import css_classes, BS_CSS
bs = css_classes(pathlib.Path(BS_CSS).read_text(encoding="utf-8"))
CTX = [
    re.compile(r"""class\s*=\s*\\?["']([^"'\\]*)"""),                       # class="…"（文字列の中の HTML も）
    re.compile(r"""className\s*[+]?=\s*["'`]([^"'`]*)"""),                  # el.className = '…'
    re.compile(r"""classList\.(?:add|remove|toggle|contains|replace)\(([^)]*)\)"""),  # classList.add('a', 'b')
    re.compile(r"""closest\(\s*["'`]([^"'`]*)"""),                            # closest('.a')
    re.compile(r"""querySelector(?:All)?\(\s*["'`]([^"'`]*)"""),               # querySelector('.a .b')
]
files = [f for f in subprocess.run(["git", "ls-files"], capture_output=True, text=True, check=True).stdout.split()
         if (f.endswith((".js", ".py")) or (f.endswith(".html") and "/" not in f))
         and not f.startswith(("docs/", "assets/vendor/", "workers/", "scripts/tests/", ".github/"))]
hits = collections.defaultdict(list)
for f in files:
    for i, line in enumerate(pathlib.Path(f).read_text(encoding="utf-8", errors="replace").splitlines(), 1):
        for rx in CTX:
            for m in rx.finditer(line):
                for tok in re.findall(r"[A-Za-z_][\w-]*", m.group(1)):
                    if tok in bs:
                        hits[tok].append(f"{f}:{i}")
json.dump({k: v for k, v in sorted(hits.items(), key=lambda kv: -len(kv[1]))}, sys.stdout, ensure_ascii=False, indent=1)
```

### m3_stylecss.py

```python
"""3. style.css の内訳。リポジトリの根で実行する。

python3 m3_stylecss.py <sizes.js のパス> > m3.json
"""
import collections
import json
import pathlib
import re
import subprocess
import sys

sys.path.insert(0, "scripts")
import check_asset_limits

SIZES_JS = sys.argv[1]
CSS = "style.css"
CLASS_ATTR = re.compile(r"""\bclass\s*=\s*(?:"([^"]*)"|'([^']*)')""")
ID_ATTR = re.compile(r"""\bid\s*=\s*(?:"([^"]*)"|'([^']*)')""")
TOKEN = re.compile(r"[A-Za-z_][\w-]*")
SEL_CLASS = re.compile(r"\.(-?[A-Za-z_][\w-]*)")
SEL_ID = re.compile(r"#(-?[A-Za-z_][\w-]*)")


def sizes(texts):
    payload = json.dumps([{"key": k, "text": v} for k, v in texts.items()])
    out = subprocess.run(["node", SIZES_JS, "--stdin-json"], input=payload, capture_output=True, text=True, check=True).stdout
    return json.loads(out)


def minify(text):
    text = re.sub(r"/\*.*?\*/", "", text, flags=re.S)
    text = re.sub(r"\s+", " ", text)
    text = re.sub(r"\s*([{};:,>])\s*", r"\1", text)
    return text.replace(";}", "}").strip()


def rules(text):
    """(セレクタ, 規則の文字列, 始まりの位置) を返す。@media などの入れ子は中の規則を拾う。@font-face・@keyframes の中は対象外。"""
    out = []
    i, n = 0, len(text)
    stack = []  # 開いている @ の種類
    start = 0
    while i < n:
        if text.startswith("/*", i):
            j = text.find("*/", i + 2)
            i = j + 2
            start = i
            continue
        ch = text[i]
        if ch == "{":
            head = text[start:i].strip()
            if head.startswith("@"):
                stack.append(head.split()[0])
                i += 1
                start = i
                continue
            depth, j = 1, i + 1
            while depth and j < n:
                depth += {"{": 1, "}": -1}.get(text[j], 0)
                j += 1
            if not any(s in ("@keyframes", "@font-face") for s in stack):
                out.append((head, text[start:j], start))
            i = j
            start = i
            continue
        if ch == "}":
            if stack:
                stack.pop()
            i += 1
            start = i
            continue
        if ch == ";" and text[start:i].strip().startswith("@"):
            i += 1
            start = i
            continue
        i += 1
    return out


def sections(text):
    """先頭が「/* ====」の行で節に分ける。(題, 始まり, 終わり)"""
    heads = [(m.start(), m.group(1).strip()) for m in re.finditer(r"^/\* ==== (.*?)(?:====|\*/|$)", text, flags=re.M)]
    out = []
    for k, (pos, title) in enumerate(heads):
        end = heads[k + 1][0] if k + 1 < len(heads) else len(text)
        out.append((title, pos, end))
    if heads and heads[0][0] > 0:
        out.insert(0, ("（先頭）", 0, heads[0][0]))
    return out


def main():
    text = pathlib.Path(CSS).read_text(encoding="utf-8")
    pages = [f for f in check_asset_limits.published_files(pathlib.Path(".")) if f.endswith(".html")]
    html_classes, html_ids = set(), set()
    for p in pages:
        t = pathlib.Path(p).read_text(encoding="utf-8", errors="replace")
        for m in CLASS_ATTR.finditer(t):
            html_classes.update((m.group(1) or m.group(2) or "").split())
        for m in ID_ATTR.finditer(t):
            html_ids.add(m.group(1) or m.group(2) or "")
    # JS（公開される .js、vendor を除く）の文字列に出る語: JS が付けるかもしれない名前
    js_tokens = set()
    for f in check_asset_limits.published_files(pathlib.Path(".")):
        if f.endswith(".js") and "vendor/" not in f:
            js = pathlib.Path(f).read_text(encoding="utf-8", errors="replace")
            for s in re.findall(r"""(["'`])((?:\\.|(?!\1).)*)\1""", js, flags=re.S):
                js_tokens.update(TOKEN.findall(s[1]))
    status_count = collections.Counter()
    status_bytes = collections.Counter()
    unused_examples, dynamic_examples = [], []
    rule_status = []
    for sel, body, pos in rules(text):
        statuses = []
        for one in sel.split(","):
            s = re.sub(r":(?:not|is|where|has)\([^)]*\)", "", one)
            names = [("c", c) for c in SEL_CLASS.findall(s)] + [("i", x) for x in SEL_ID.findall(s)]
            missing = [x for k, x in names if (x not in html_classes if k == "c" else x not in html_ids)]
            if not missing:
                statuses.append("used")
            elif all(x in js_tokens for x in missing):
                statuses.append("dynamic")
            else:
                statuses.append("unused")
        st = "used" if "used" in statuses else ("dynamic" if "dynamic" in statuses else "unused")
        status_count[st] += 1
        status_bytes[st] += len(body.encode())
        rule_status.append((pos, st, len(body.encode())))
        if st == "unused" and len(unused_examples) < 400:
            unused_examples.append(sel.strip()[:120])
        if st == "dynamic" and len(dynamic_examples) < 400:
            dynamic_examples.append(sel.strip()[:120])
    secs = []
    for title, a, b in sections(text):
        part = text[a:b]
        u = sum(n for pos, st, n in rule_status if a <= pos < b and st == "unused")
        secs.append({"title": title[:80], "line": text.count("\n", 0, a) + 1, "raw": len(part.encode()),
                     "min": len(minify(part).encode()), "unused_bytes": u})
    sz = sizes({"full": text, "min": minify(text)})
    json.dump({"sizes": sz, "rules": dict(status_count), "rule_bytes": dict(status_bytes),
               "sections": secs, "unused_examples": unused_examples, "dynamic_examples": dynamic_examples},
              sys.stdout, ensure_ascii=False, indent=1)


if __name__ == "__main__":
    main()
```

### m4_items.py

```python
"""4. 重い入口の1件あたりの内訳と、繰り返しを削ったときの見込み。リポジトリの根で実行する。

python3 m4_items.py <sizes.js のパス> > m4.json
"""
import collections
import json
import pathlib
import re
import subprocess
import sys

SIZES_JS = sys.argv[1]
# ページ, 1件の始まりの正規表現（行頭の字下げから）, 1件の終わりのタグ
LISTS = {
    "pro/index.html": (r"[ \t]*<tr data-kana=", "</tr>"),
    "live/index.html": (r"<li data-info=", "</li>"),
}
TAG = re.compile(r"<(/?)([A-Za-z][\w-]*)((?:\s+[^\s=>/]+(?:\s*=\s*(?:\"[^\"]*\"|'[^']*'|[^\s>]+))?)*)\s*(/?)>")
ATTR = re.compile(r"""(\s+)([^\s=>/]+)(?:\s*=\s*("[^"]*"|'[^']*'|[^\s>]+))?""")
IMG_ATTRS = {"alt", "width", "height", "loading", "decoding"}
URL_ATTRS = {"href", "src", "srcset"}


def b(s):
    return len(s.encode())


def items(text, start_re, end_tag):
    out = []
    for m in re.finditer(start_re, text):
        end = text.find(end_tag, m.start())
        out.append(text[m.start():end + len(end_tag)])
    return out


def breakdown(item):
    c = collections.Counter()
    pos = 0
    for m in TAG.finditer(item):
        text = item[pos:m.start()]
        ws = b(text) - b(text.strip())
        c["空白と改行"] += ws
        c["本文の文字"] += b(text.strip())
        pos = m.end()
        closing, name, attrs, selfclose = m.groups()
        if closing:
            c["タグ（閉じタグ）"] += b(m.group(0))
            continue
        c["タグ（開きタグの名前と <>）"] += b(m.group(0)) - b(attrs)
        for a in ATTR.finditer(attrs):
            key = a.group(2)
            if key == "class":
                c["クラス名（class 属性）"] += b(a.group(0))
            elif key.startswith("data-"):
                c["data-* 属性"] += b(a.group(0))
            elif key in URL_ATTRS:
                c["URL（href・src）"] += b(a.group(0))
            elif name == "img" and key in IMG_ATTRS:
                c["画像の属性（alt・width・height・loading）"] += b(a.group(0))
            else:
                c["その他の属性（scope・aria-*・hidden など）"] += b(a.group(0))
    rest = item[pos:]
    c["空白と改行"] += b(rest) - b(rest.strip())
    c["本文の文字"] += b(rest.strip())
    return c


def attr_stats(its):
    """属性ごと（名前）の合計バイト数と、まったく同じ属性の文字列の繰り返し。"""
    by_name = collections.Counter()
    exact = collections.Counter()
    for it in its:
        for m in TAG.finditer(it):
            if m.group(1):
                continue
            for a in ATTR.finditer(m.group(3)):
                s = a.group(0)
                by_name[f"{m.group(2)}@{a.group(2)}"] += b(s)
                exact[s] += 1
    rep = sorted(((s, n, b(s) * n) for s, n in exact.items() if n >= 50), key=lambda x: -x[2])
    return by_name, rep


def sizes(texts):
    payload = json.dumps([{"key": k, "text": v} for k, v in texts.items()])
    out = subprocess.run(["node", SIZES_JS, "--stdin-json"], input=payload, capture_output=True, text=True, check=True).stdout
    return json.loads(out)


def variants(page, text, region):
    """削る案ごとに、一覧の部分だけを書き換えたページを作る。"""
    a, z = region
    head, body, tail = text[:a], text[a:z], text[z:]
    v = {}

    def sub(name, pattern, repl=""):
        v[name] = head + re.sub(pattern, repl, body) + tail

    if page == "pro/index.html":
        sub("td の data-sort が中身と同じもの（例 <td data-sort=\"北陸\">北陸）を省く", r'(<td) data-sort="([^"]*)">\2<', r"\1>\2<")
        sub("空の data-* 属性（data-league=\"\" など）を省く", r' data-[\w-]+=""')
        sub("写真の URL の共通の前後（https://pbs.twimg.com/profile_images/ と _80x80.jpg）を JS で補う形にする",
            r'src="https://pbs\.twimg\.com/profile_images/([^"]*)_80x80\.jpg"', r'data-p="\1"')
        sub("img の class・width・height・loading を CSS と JS に寄せる",
            r' class="mj-houou-suggest-photo"| width="40" height="40"| loading="lazy"')
        sub("a・span の class（mj-pro-row-link・mj-pro-row-name）を親のセレクタで当てる",
            r' class="mj-pro-row-(?:link|name)"')
        sub("行の data-* のうち表の列と重なるもの（place・joined・rank）を省く", r' data-(?:place|joined|rank)="[^"]*"')
        sub("行頭の字下げと改行を省く", r"\n[ \t]+(<tr)", r"\1")
    if page == "live/index.html":
        sub("data-info（検索用の語の束）を省き、JS が他の属性と本文から組み立てる", r' data-info="[^"]*"')
        sub("img の data-fallback（全件同じ data: URI）を省き、JS で補う", r' data-fallback="data:[^"]*"')
        sub("サムネイルの URL の共通の前後（https://img.youtube.com/vi/ と /mqdefault.jpg）を JS で補う形にする",
            r'src="https://img\.youtube\.com/vi/([^"/]*)/mqdefault\.jpg"', r'data-v="\1"')
        sub("a の class を3つから1つに（mj-saikyo-n-row mj-saikyo-n-row-link mj-live-n-row → mj-live-n-row）",
            r'class="mj-saikyo-n-row mj-saikyo-n-row-link mj-live-n-row"', 'class="mj-live-n-row"')
        sub("矢印の span（mj-saikyo-n-chev）を CSS の ::after にする", r'<span class="mj-saikyo-n-chev" aria-hidden="true"></span>')
        sub("img の alt・loading・width・height を CSS と JS に寄せる", r' alt="" loading="lazy" width="320" height="180"')
        sub("data-players・data-staff（本文の行と重なる）を省く", r' data-(?:players|staff)="[^"]*"')
    return v


def main():
    result = {}
    for page, (start_re, end_tag) in LISTS.items():
        text = pathlib.Path(page).read_text(encoding="utf-8")
        its = items(text, start_re, end_tag)
        first = text.find(its[0])
        last = text.find(its[-1], first) + len(its[-1])
        total = collections.Counter()
        for it in its:
            total.update(breakdown(it))
        by_name, rep = attr_stats(its)
        vs = variants(page, text, (first, last))
        sz = sizes({"original": text, **vs})
        base = sz["original"]
        result[page] = {
            "items": len(its),
            "page_bytes": b(text),
            "list_bytes": sum(b(i) for i in its),
            "avg_item_bytes": round(sum(b(i) for i in its) / len(its), 1),
            "breakdown_avg": {k: round(v / len(its), 1) for k, v in total.most_common()},
            "breakdown_total": dict(total.most_common()),
            "attr_by_name": dict(by_name.most_common(25)),
            "repeated_exact": [{"attr": s.strip()[:100], "count": n, "bytes": t} for s, n, t in rep[:20]],
            "original": base,
            "savings": {k: {m: base[m] - sz[k][m] for m in ("raw", "gzip", "br")} for k in vs},
            "sample_item": its[len(its) // 2],
        }
    json.dump(result, sys.stdout, ensure_ascii=False, indent=1)


if __name__ == "__main__":
    main()
```

### m5_prod.py

```python
"""5. 本番の配信: 代表のページと CSS・JS の転送量とヘッダ。リポジトリの根で、m1.json を読んで実行する。

python3 m5_prod.py m1.json > m5.json
要求は1本ずつ、間を 1 秒空ける。UA に mj-internal を含める。
"""
import json
import subprocess
import sys
import time

BASE = "https://ryoei.pro/"
UA = "mj-internal perf-baseline (CHAT-1209-SRV-10)"
HEADERS = ["content-type", "content-encoding", "cache-control", "etag", "cf-cache-status", "age", "last-modified"]


def url_of(path):
    if path == "index.html":
        return BASE
    if path.endswith("/index.html"):
        return BASE + path[: -len("index.html")]
    return BASE + path


def fetch(url, enc):
    out = subprocess.run(
        ["curl", "-s", "-o", "/dev/null", "-D", "-", "-A", UA, "-H", f"Accept-Encoding: {enc}",
         "-w", "\n__STATUS__ %{http_code} %{size_download}", url],
        capture_output=True, text=True, timeout=60).stdout
    head, _, tail = out.rpartition("__STATUS__ ")
    status, size = tail.split()
    h = {}
    for line in head.splitlines():
        if ":" in line:
            k, v = line.split(":", 1)
            h[k.strip().lower()] = v.strip()
    return {"status": int(status), "bytes": int(size), **{k: h.get(k, "") for k in HEADERS}}


def main():
    m1 = json.load(open(sys.argv[1]))
    targets = [r["page"] for r in m1["representatives"]] + sorted(m1["assets"])
    rows = []
    for path in targets:
        url = url_of(path)
        row = {"path": path, "url": url}
        for enc in ("br", "gzip"):
            row[enc] = fetch(url, enc)
            time.sleep(1)
        rows.append(row)
        print(path, row["br"]["status"], row["br"]["bytes"], row["gzip"]["bytes"], file=sys.stderr)
    json.dump(rows, sys.stdout, ensure_ascii=False, indent=1)


if __name__ == "__main__":
    main()
```

### m6_lab.js

```javascript
// 6. ラボの計測（Playwright。Lighthouse は使わない）と、Bootstrap の CSS のうち読み込み時に当たる規則の洗い出し。
//
// 本番を測る:   node m6_lab.js prod > m6.json
// 手元で当たる規則を見る（リポジトリの根で python3 -m http.server 8790 を立てておく）:
//               node m6_lab.js coverage <代表のページのパスを空白区切り> > m6cov.json
//
// 条件（Lighthouse のモバイルに寄せた、ブラウザに掛ける絞り。Lighthouse の既定の「見積もりの絞り」〈Lantern〉とは違う）:
// 画面 412x823・DPR 1.75・タッチ、回線 RTT 150ms・下り 1.6Mbps・上り 750Kbps、CPU 4倍遅く、キャッシュなし（回ごとに新しいコンテキスト）。
// Cloudflare Web Analytics のビーコン（static.cloudflareinsights.com）は止める（実測値に計測の訪問を混ぜないため）。
const { chromium } = require('playwright');

const UA = 'Mozilla/5.0 (Linux; Android 11; moto g power (2022)) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Mobile Safari/537.36 mj-internal perf-baseline';
const PROD_PAGES = ['/', '/pro/', '/pro/hisato.sasaki.22/', '/live/', '/title/'];
const RUNS = 3;
const SETTLE_MS = 5000; // load の後に待つ時間（長いタスク・遅れて来るずれを拾う）

async function newPage(browser) {
  const context = await browser.newContext({
    viewport: { width: 412, height: 823 }, deviceScaleFactor: 1.75, isMobile: true, hasTouch: true, userAgent: UA,
  });
  await context.route(/cloudflareinsights\.com/, (r) => r.abort());
  const page = await context.newPage();
  const cdp = await context.newCDPSession(page);
  await cdp.send('Network.enable');
  await cdp.send('Network.setCacheDisabled', { cacheDisabled: true });
  return { context, page, cdp };
}

async function measure(browser, url) {
  const { context, page, cdp } = await newPage(browser);
  await cdp.send('Network.emulateNetworkConditions', {
    offline: false, latency: 150, downloadThroughput: (1.6 * 1024 * 1024) / 8, uploadThroughput: (750 * 1024) / 8,
  });
  await cdp.send('Emulation.setCPUThrottlingRate', { rate: 4 });
  let transfer = 0;
  let requests = 0;
  cdp.on('Network.loadingFinished', (e) => { transfer += e.encodedDataLength; requests += 1; });
  await page.addInitScript(() => {
    window.__m = { lcp: 0, cls: 0, longtasks: [], fcp: 0 };
    new PerformanceObserver((l) => { for (const e of l.getEntries()) { window.__m.lcp = e.startTime; } }).observe({ type: 'largest-contentful-paint', buffered: true });
    new PerformanceObserver((l) => { for (const e of l.getEntries()) { if (!e.hadRecentInput) { window.__m.cls += e.value; } } }).observe({ type: 'layout-shift', buffered: true });
    new PerformanceObserver((l) => { for (const e of l.getEntries()) { window.__m.longtasks.push([e.startTime, e.duration]); } }).observe({ type: 'longtask', buffered: true });
    new PerformanceObserver((l) => { for (const e of l.getEntries()) { if (e.name === 'first-contentful-paint') { window.__m.fcp = e.startTime; } } }).observe({ type: 'paint', buffered: true });
  });
  await page.coverage.startCSSCoverage();
  await page.coverage.startJSCoverage({ resetOnNavigation: false });
  await page.goto(url, { waitUntil: 'load', timeout: 180000 });
  await page.waitForTimeout(SETTLE_MS);
  const m = await page.evaluate(() => window.__m);
  const css = await page.coverage.stopCSSCoverage();
  const js = await page.coverage.stopJSCoverage();
  const tbt = m.longtasks.filter(([s]) => s >= m.fcp).reduce((a, [, d]) => a + Math.max(0, d - 50), 0);
  const unusedCss = css.reduce((a, c) => a + c.text.length - c.ranges.reduce((s, r) => s + r.end - r.start, 0), 0);
  const totalCss = css.reduce((a, c) => a + c.text.length, 0);
  const jsBytes = js.map((j) => {
    const total = j.source ? j.source.length : 0;
    // 関数ごとの範囲のうち、一番外側（全体）を除いて count が 0 の範囲を未使用とみなす（入れ子の二重計上は見ない粗い見積もり）
    let unused = 0;
    for (const f of j.functions) { for (const r of f.ranges) { if (r.count === 0) { unused += r.endOffset - r.startOffset; } } }
    return { url: j.url, total, unused: Math.min(unused, total) };
  }).filter((x) => x.total > 0);
  await context.close();
  return {
    fcp: Math.round(m.fcp), lcp: Math.round(m.lcp), cls: Number(m.cls.toFixed(4)), tbt: Math.round(tbt),
    transfer, requests, css_total: totalCss, css_unused: unusedCss,
    js_total: jsBytes.reduce((a, x) => a + x.total, 0), js_unused: jsBytes.reduce((a, x) => a + x.unused, 0),
  };
}

async function coverage(browser, paths) {
  // 手元のサーバで読み込みだけ（絞りなし）。Bootstrap の CSS のうち当たった範囲を返す
  const out = {};
  for (const p of paths) {
    const { context, page } = await newPage(browser);
    await page.coverage.startCSSCoverage();
    await page.goto('http://127.0.0.1:8790/' + p, { waitUntil: 'load' });
    await page.waitForTimeout(1500);
    const css = await page.coverage.stopCSSCoverage();
    out[p] = css.filter((c) => c.url.includes('bootstrap')).map((c) => c.ranges.map((r) => [r.start, r.end]))[0] || [];
    await context.close();
  }
  return out;
}

(async () => {
  const browser = await chromium.launch();
  const mode = process.argv[2];
  let result;
  if (mode === 'prod') {
    result = {};
    for (const p of PROD_PAGES) {
      result[p] = [];
      for (let i = 0; i < RUNS; i++) {
        result[p].push(await measure(browser, 'https://ryoei.pro' + p));
        process.stderr.write(p + ' ' + i + '\n');
      }
    }
  } else {
    result = await coverage(browser, process.argv.slice(3));
  }
  await browser.close();
  process.stdout.write(JSON.stringify(result, null, 1));
})();
```

### m6b_bs_rules.py

```python
"""6. の補い: m6cov.json（Bootstrap の CSS で当たった範囲）から、ページごとに当たった規則のセレクタを引く。
python3 m6b_bs_rules.py m6cov.json > m6b.json（リポジトリの根で）
"""
import collections, json, pathlib, re, sys
css = pathlib.Path("assets/vendor/bootstrap/css/bootstrap.min.css").read_text(encoding="utf-8")
cov = json.load(open(sys.argv[1]))
per_page, union = {}, collections.Counter()
for page, ranges in cov.items():
    sels, used = [], 0
    for a, z in ranges:
        used += z - a
        chunk = css[a:z]
        for m in re.finditer(r"([^{}]+)\{", chunk):
            s = m.group(1).strip()
            if s and not s.startswith("@"):
                sels.append(s)
    per_page[page] = {"used_bytes": used, "selectors": sels}
    union.update(set(sels))
json.dump({"bootstrap_bytes": len(css.encode()), "per_page": {p: {"used_bytes": v["used_bytes"], "rules": len(v["selectors"])} for p, v in per_page.items()},
           "union": sorted(union.items(), key=lambda kv: (-kv[1], kv[0]))}, sys.stdout, ensure_ascii=False, indent=1)
```

### tables.py

```python
"""m1〜m6 の JSON から文書の表（Markdown）を作る。python3 tables.py <perf のディレクトリ> > tables.md"""
import json
import statistics
import sys

D = sys.argv[1]
m1 = json.load(open(f"{D}/m1.json"))
m2 = json.load(open(f"{D}/m2.json"))
m2b = json.load(open(f"{D}/m2b.json"))
m3 = json.load(open(f"{D}/m3.json"))
m4 = json.load(open(f"{D}/m4.json"))
m5 = json.load(open(f"{D}/m5.json"))
m6 = json.load(open(f"{D}/m6.json"))
m6b = json.load(open(f"{D}/m6b.json"))


def n(x):
    return f"{x:,}"


def s3(v):
    return f"{n(v['raw'])} / {n(v['gzip'])} / {n(v['br'])}"


out = []
w = out.append

w("### 1-1. 代表のページ（HTML と、読み込む CSS・JS の合計）\n")
w("バイト数は「そのまま / gzip / brotli」。表示を止める CSS・JS は `<head>` の中の `rel=stylesheet`（media が all・screen）と、`defer`・`async`・`type=module` の無い `<script src>`。")
w("CSS・JS の合計は、そのページが読むファイル（下の 1-2 の表）の和。Cloudflare Web Analytics のビーコン（外部の `type=module`）は数えていない。\n")
w("| ページ | HTML | 表示を止める CSS・JS | 読む CSS・JS の合計 | DOM の要素数 | 画像（img） | 読む CSS・JS |")
w("|---|---|---|---|---|---|---|")
for r in m1["representatives"]:
    files = "・".join(x for x, _ in r["css"] + r["js"] if x)
    w(f"| `{r['page']}` | {s3(r['html'])} | {s3(r['blocking'])} | {s3(r['assets_total'])} | {n(r['elements'])} | {n(r['images'])} | {files} |")
w("")
w("### 1-2. CSS・JS のファイル\n")
w("| ファイル | そのまま / gzip / brotli |")
w("|---|---|")
for a, v in m1["assets"].items():
    w(f"| `{a}` | {s3(v)} |")
w("")
w("### 1-3. HTML が重い順の上位 20 ページ（全公開ページ " + n(m1["pages_total"]) + " 枚から）\n")
w("| 順 | ページ | そのまま / gzip / brotli | DOM の要素数 | 画像（img） |")
w("|---|---|---|---|---|")
for i, t in enumerate(m1["top20"], 1):
    w(f"| {i} | `{t['page']}` | {n(t['raw'])} / {n(t['gzip'])} / {n(t['br'])} | {n(t['elements'])} | {n(t['images'])} |")
w("")
w("### 2-1. Bootstrap の CSS・JS を読むページの数（型ごと）\n")
w("| 型（パスの先頭） | ページ数 | bootstrap.min.css を読む | bootstrap.bundle.min.js を読む |")
w("|---|---|---|---|")
for t, v in sorted(m1["by_type"].items(), key=lambda kv: -kv[1]["pages"]):
    w(f"| `{t}` | {n(v['pages'])} | {n(v['bootstrap_css'])} | {n(v['bootstrap_js'])} |")
tot = sum(v["pages"] for v in m1["by_type"].values())
w(f"| 計 | {n(tot)} | {n(sum(v['bootstrap_css'] for v in m1['by_type'].values()))} | {n(sum(v['bootstrap_js'] for v in m1['by_type'].values()))} |")
w("")
w("### 2-2. 生成物の HTML の class に出る Bootstrap のクラス（型ごとの出現数）\n")
w(f"Bootstrap の CSS が定義するクラスは {n(m2['bootstrap_classes_defined'])} 個。自前の CSS が定義するクラスは style.css {m2['own_classes_defined']['style.css']}・assets/top.css {m2['own_classes_defined']['assets/top.css']}・assets/calendar.css {m2['own_classes_defined']['assets/calendar.css']}・resource_dictionary.css {m2['own_classes_defined']['resource_dictionary.css']}。")
w("両方が定義するクラス（自前の CSS が上書きしているもの）: " + "・".join(f"`{c}`" for c in m2["overlap_bs_and_own"]) + "\n")
w("| 型 | visually-hidden | visually-hidden-focusable | ほかの Bootstrap のクラス |")
w("|---|---|---|---|")
for t, c in sorted(m2["html_by_type"].items(), key=lambda kv: -sum(kv[1].values())):
    other = {k: v for k, v in c.items() if k not in ("visually-hidden", "visually-hidden-focusable")}
    w(f"| `{t}` | {n(c.get('visually-hidden', 0))} | {n(c.get('visually-hidden-focusable', 0))} | {other or 'なし'} |")
w("")
w("### 2-3. ソース（JS・生成スクリプト・手書きの HTML）の class の文脈に出る Bootstrap のクラス\n")
w("`class=\"…\"`・`className =`・`classList.*()`・`closest()`・`querySelector*()` の引数に出るものだけ（`scripts/tests/` を除く）。")
w("`h1`・`h2`・`nav` は要素のセレクタ（`querySelector('h2')` など）として当たったもので、Bootstrap のクラスとしては使っていない。\n")
w("| クラス | 回数 | ファイル |")
w("|---|---|---|")
for k, v in m2b.items():
    files = sorted(set(x.rsplit(":", 1)[0] for x in v))
    w(f"| `{k}` | {len(v)} | {'・'.join(files)} |")
w("")
w("### 2-4. `data-bs-*` の属性・Bootstrap の JS の API・`--bs-*`\n")
w("| 種類 | ファイル:行 | 中身 |")
w("|---|---|---|")
for f, i, v in m2["source_lines"]["data-bs"]:
    w(f"| data-bs-* | `{f}:{i}` | `{v}` |")
for f, i, v in m2["source_lines"]["api"]:
    w(f"| 読み込み（API の呼び出しではない） | `{f}:{i}` | `{v}` の読み込みの行 |")
for f, i, v in m2["source_lines"]["bs-var"]:
    w(f"| --bs-* | `{f}:{i}` | `{v}` |")
w("")
w("生成物の HTML には `data-bs-*` は無い（0件）。")
w("")
w("### 2-5. Bootstrap の CSS のうち、読み込み時に当たる規則（手元のサーバで Playwright の CSS カバレッジ）\n")
w(f"bootstrap.min.css は {n(m6b['bootstrap_bytes'])} バイト。")
w("| ページ | 当たった範囲（バイト） | 規則の数 |")
w("|---|---|---|")
for p, v in m6b["per_page"].items():
    w(f"| `{p}` | {n(v['used_bytes'])} | {v['rules']} |")
w("")
w("当たった規則（何ページで当たったか。全 25 ページ）:\n")
w("| ページ数 | セレクタ |")
w("|---|---|")
for s, c in m6b["union"]:
    w(f"| {c} | `{s[:160]}` |")
w("")
w("### 3. style.css\n")
w("| | そのまま | gzip | brotli |")
w("|---|---|---|---|")
w(f"| 全体 | {n(m3['sizes']['full']['raw'])} | {n(m3['sizes']['full']['gzip'])} | {n(m3['sizes']['full']['br'])} |")
w(f"| コメントと空白を落とした場合 | {n(m3['sizes']['min']['raw'])} | {n(m3['sizes']['min']['gzip'])} | {n(m3['sizes']['min']['br'])} |")
w("")
w("節（先頭が `/* ====` の行で分けた系統）ごと:\n")
w("| 行 | 節 | そのまま | コメントと空白を落とした場合 | 静的に未使用の規則のバイト |")
w("|---|---|---|---|---|")
for s in m3["sections"]:
    w(f"| {s['line']} | {s['title']} | {n(s['raw'])} | {n(s['min'])} | {n(s['unused_bytes'])} |")
w("")
r = m3["rules"]
rb = m3["rule_bytes"]
w("規則の判定（規則の本文〈セレクタと `{}`〉のバイト。コメント・空白・@ の行は含まない）:\n")
w("| 判定 | 規則の数 | バイト |")
w("|---|---|---|")
for k, lab in (("used", "使われている（HTML に出る）"), ("dynamic", "未判定（JS の文字列にだけ出る）"), ("unused", "静的に未使用")):
    w(f"| {lab} | {n(r.get(k, 0))} | {n(rb.get(k, 0))} |")
w("")
w("静的に未使用と判定した規則のセレクタ（全件）:\n")
for s in m3["unused_examples"]:
    w(f"- `{s}`")
w("")
for page, v in m4.items():
    w(f"### 4. `{page}` の1件あたり\n")
    w(f"1件 = {'表の1行（tbody の tr）' if 'pro' in page else '一覧の1枚（li）'}。件数 {n(v['items'])}、ページ {n(v['page_bytes'])} バイトのうち一覧が {n(v['list_bytes'])} バイト、1件の平均 {v['avg_item_bytes']} バイト。")
    w(f"ページ全体（そのまま / gzip / brotli）: {s3(v['original'])}\n")
    w("| 内訳 | 1件の平均（バイト） | 一覧の合計（バイト） |")
    w("|---|---|---|")
    for k, a in v["breakdown_avg"].items():
        w(f"| {k} | {a} | {n(v['breakdown_total'][k])} |")
    w("")
    w("属性ごと（要素@属性名）の一覧の合計（上位 25）:\n")
    w("| 属性 | バイト |")
    w("|---|---|")
    for k, a in v["attr_by_name"].items():
        w(f"| `{k}` | {n(a)} |")
    w("")
    w("まったく同じ属性の文字列の繰り返し（50回以上、上位 20）:\n")
    w("| 属性 | 回数 | 合計バイト |")
    w("|---|---|---|")
    for x in v["repeated_exact"]:
        w(f"| `{x['attr']}` | {n(x['count'])} | {n(x['bytes'])} |")
    w("")
    w("削る案ごとの見込み（ページ全体で減るバイト。案は出すだけで決めていない。JS 側の手間は数えていない）:\n")
    w("| 案 | そのまま | gzip | brotli |")
    w("|---|---|---|---|")
    for k, a in sorted(v["savings"].items(), key=lambda kv: -kv[1]["gzip"]):
        w(f"| {k} | {n(a['raw'])} | {n(a['gzip'])} | {n(a['br'])} |")
    w("")
    w("1件の例:\n")
    w("```html")
    w(v["sample_item"].strip())
    w("```")
    w("")
w("### 5. 本番の配信（https://ryoei.pro/）\n")
w("| パス | 状態 | 転送量 br（content-encoding） | 転送量 gzip（content-encoding） | リポジトリの brotli q11 / gzip -9 | Cache-Control | ETag | Content-Type | cf-cache-status |")
w("|---|---|---|---|---|---|---|---|---|")
local = {r["page"]: r["html"] for r in m1["representatives"]}
local.update(m1["assets"])
for row in m5:
    b, g = row["br"], row["gzip"]
    lv = local.get(row["path"])
    lstr = f"{n(lv['br'])} / {n(lv['gzip'])}" if lv else "-"
    w(f"| `{row['path']}` | {b['status']} | {n(b['bytes'])}（{b['content-encoding'] or 'なし'}） | {n(g['bytes'])}（{g['content-encoding'] or 'なし'}） | {lstr} | `{b['cache-control']}` | `{b['etag']}` | `{b['content-type']}` | {b['cf-cache-status']} |")
w("")
w("### 6. ラボの計測（本番、3回の中央値）\n")
w("| ページ | FCP（ms） | LCP（ms） | CLS | TBT（ms） | 転送量（バイト） | 要求数 | CSS の未使用（文字 / 全体） | JS の未使用の見積もり（文字 / 全体） |")
w("|---|---|---|---|---|---|---|---|---|")
for p, runs in m6.items():
    med = lambda k: statistics.median(r[k] for r in runs)
    w(f"| `{p}` | {med('fcp'):.0f} | {med('lcp'):.0f} | {med('cls'):.4f} | {med('tbt'):.0f} | {n(int(med('transfer')))} | {med('requests'):.0f} | {n(int(med('css_unused')))} / {n(int(med('css_total')))} | {n(int(med('js_unused')))} / {n(int(med('js_total')))} |")
w("")
w("3回の値（FCP / LCP / CLS / TBT）:\n")
w("| ページ | 1回目 | 2回目 | 3回目 |")
w("|---|---|---|---|")
for p, runs in m6.items():
    w(f"| `{p}` | " + " | ".join(f"{r['fcp']} / {r['lcp']} / {r['cls']} / {r['tbt']}" for r in runs) + " |")
print("\n".join(out))
```
