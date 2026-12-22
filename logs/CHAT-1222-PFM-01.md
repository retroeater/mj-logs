# CHAT-1222-PFM-01

- 着手日時: 2026-12-22
- 対象issue: #256（新規の issue は手順3で起票）
- ブランチ: work/1222-pfm
- 着手時HEAD: 183fb8427f

## 指示

【Claude作成】Claude Code 向け指示：/log/ の写真を小さい版にし、/live/ のトップの検索用の文字を HTML から別ファイルへ移す

Chat-Ref: CHAT-1222-PFM-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-pfm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-pfm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-pfm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
重いページの転送量を減らし、表示を軽くする。対象は /log/ の写真と /live/ のトップの HTML の2つ。あわせて、採用された改善案の受け皿の issue を1件作る。

### 決定（2026-12-22、平野さん）
- パフォーマンス・体感速度の改善案20個のうち、案1〜14・17〜20 を採用、案15・16 は検討（採否は未定）。案の中身は手順3の表
- 最初の指示として、案1（/log/ の写真を小さい版にする）と案3（/live/ の検索用の文字 data-info を HTML から外す、#256）を進める

### 前提（チャット側。平野さんの決定ではない）
- 案2（/pro/ のトップの検索で描く行を絞る）は、この指示では扱わない。docs/decisions/pros.md の CHAT-1213-PRP-181 の節（行の数の上限は採らない）と食い違うのに、チャット側が案を出すときに示していなかった。置き換えるかを平野さんに伺っている。`assets/pro.js` は変えない
- 実物で見た場所は、origin/cloudflare 183fb842ea 前後のもの
- 案1:
  - 入口の写真は `scripts/generate_log_pages.py` 469行のあたり（`mj-log-card-photo`、160×90、今 30枚）、検索の結果の写真は `assets/log.js` の `photo(post)`（120×68、`post[POST.image]`）。どちらも `https://pbs.twimg.com/media/<名前>.jpg` をそのまま読む
  - /log/ の読み込み全体は 5,016,934 バイト（CHAT-1222-SRV-93 のログの 2-1 の表。大半が写真と見られる）
  - `scripts/convert_x_posts.py` の `photo_url()` が、同じ写真を `?name=small`（長い辺 680px）で取っている。160px の枠は3倍の画面で 480px なので足りる見込み
  - チャット側の判断: 小さくするのは読む URL だけで、シート・`log/search.json` の値は変えない。`photo_url()` と同じ規則（pbs.twimg.com の /media/ で、クエリの無い URL にだけ付ける）にする。Python の側で共通にできるならまとめてよい
- 案3:
  - `data-info` は `scripts/generate_live_pages.py` の `build_page_row()`（中身は `search_text()`）が出し、`assets/live.js` は `cards` を作る所の `card.dataset.info` だけで読む。`data-info` を使うほかのページ（帰り道など）は対象外
  - チャット側の計測（gzip -9）: `live/index.html` は 975行で 190,726 バイト、`data-info` を除くと 73,999 バイト。外した文字だけの JSON は 101,261 バイト
  - 絞り込み・`?player=`・`?staff=` は、行の `data-players` などを使い、`data-info` は使わない
  - チャット側の案（実物に合わせて変えてよい）: `live/search.json` に、行の href を鍵にして検索用の文字を持つ（並び順で合わせない。HTML と JSON の版がずれても別の行に当たらないため）。検索欄に触れたときに読み、`?q=`（と旧 `?name=`）付きで開いたとき・戻る（bfcache）で語があるときはすぐ読む
  - 読み終える前に打った語は、読み終えたら今の欄の語で描き直す。読み終えるまでは「該当する対局はありません」を出さない。読めなかったときは黙って0件にせず、次に触れたときに読み直せるようにする。文言が要るなら既存の「読めない」ときの文に合わせ、新しい文を作ったら報告に書く
  - docs/notes/live-page-design.md「2-8」の「埋め込みでトップが大きくなるのは了承済み（判断 LV-19）」は、検索用の文字については今回の決定で置き換わる。行そのものの埋め込みは今のまま
- どちらも、見え方と検索の結果は変えない

## 手順
1. **案1**: 生成と `assets/log.js` の両方で、小さい版を読む形にする。
   - 30枚について、直す前と後の写真のバイト数の合計と、実寸（幅×高さ）の最小を測る。セッションから pbs.twimg.com に届かなければ、測れなかったと「未確認の項目」に書いて進める（止まらない）
   - 小さい版が読めないときに、今と同じ代わりの表示（枠の灰色）になることを確かめる。クエリのある URL・ほかのホスト・空の値を変えないことを、検査に1本ずつ足す
2. **案3**: `data-info` を `live/index.html` から外し、別ファイルを生成して、検索欄で読む形にする。
   - 同じ生成物で、直す前と後の検索の結果（出る行の href の一覧）が一致することを確かめる。語は、漢字の名前・ひらがな・カタカナ・ローマ字・タイトル戦の名前・`2024-05`・`2024年5月`・空白区切りの2語・当たらない語を1つずつ以上
   - 次の場面を検査か実際のブラウザで確かめる: 読む前にすぐ打つ、遅い読み込み、読み込みの失敗と読み直し、`?q=` で開く、`?player=`・`?staff=` で開く、絞り込みとの重ね掛け、個別ページから戻る、欄を消す
   - 直す前と後の HTML の大きさ（そのまま・gzip・brotli）と、CPU を6倍遅くした 390px の画面での1字ごとの描き直しの時間を測る（200ms 以下。docs/notes/self-review.md の P4 の行）
   - 新しいファイルが `scripts/regenerate.py` の出力先・check-assets・定期の再生成のコミットの対象に入ることを確かめる
   - 関係する設計メモ（docs/notes/live-page-design.md「2-8」、docs/notes/log-page.md の写真の記述）を直す
3. **issue**: 同じ論点の issue をクローズ済みも含めて検索し、無ければ「パフォーマンス・体感速度の改善（2026-12-22 の採用分）」を起票する（ラベル「分野: パフォーマンス」「対象: 全ページ」）。本文に次の表と、`docs/notes/perf-baseline.md` への参照を書く。#256 には着手中のコメントと結果のコメントを書く（#256 は閉じない。ほかのページの `data-info` が残るため）

| 案 | 中身 | 採否 | 関係する issue・受け持ちの案（チャット側の案） |
|---|---|---|---|
| 1 | /log/ の写真を小さい版にする | 採用 | この指示 |
| 2 | /pro/ のトップの検索で、描く行を最初の60行に絞る | 採用（既決 CHAT-1213-PRP-181 の置き換えを確認中） | #752 の経過を参照 |
| 3 | /live/ の data-info を HTML から外す | 採用 | この指示、#256 |
| 4 | ページの重さに上限を設け、check-assets で警告する | 採用 | |
| 5 | CSS・JS に版の印を付け、長くキャッシュする | 採用 | #734 の段4（SRV） |
| 6 | JS を圧縮する | 採用（方式は CHAT-1222-SRV-93 の判断待ち） | #734 の段4（SRV） |
| 7 | 最初に見える写真だけ遅延読み込みを外す | 採用 | #261 |
| 8 | 写真の配信元へ先に接続する（preconnect） | 採用 | |
| 9 | 検索データを手の空いた時間に先読みする | 採用 | |
| 10 | 共通ナビの続けて待つ読み込みを減らす | 採用 | #280 |
| 11 | 押した瞬間の反応を全ページでそろえる | 採用 | #734 の段7。UI の改善案（系列 UIX）でも採用済みなので、そちらで行う |
| 12 | リンクに触れた時点で次のページを先読みする | 採用 | #105 |
| 13 | /log/ の検索データを分割する | 採用 | |
| 14 | /live/ の一覧を最初の60件だけ HTML に置く | 採用（案3の効果を見てから形を決める） | |
| 15 | /pro/ も同じ形にする | 検討 | SEO の確認が要る |
| 16 | ページ移動をなめらかにつなぐ（View Transitions） | 検討 | プレビューでの判断が要る |
| 17 | /saikyo/players/ の埋め込みデータを別ファイルにする | 採用 | |
| 18 | 実測値をページ別に記録する | 採用 | #262 |
| 19 | CSS をページの種類ごとに分ける | 採用（優先度は低い） | |
| 20 | 成績詳細の表のずれを直す | 採用（優先度は低い） | #593 |

4. 差分のレビュー（docs/notes/self-review.md）を受け、生成物を作業ブランチに入れ、check-assets を手動実行する。最終報告に確認用の URL を書く（ログ・issue には書かない）。
   - 直した所の画像（/log/ の入口と検索の結果、/live/ のトップと検索の結果。幅 390 と 1280）を `docs/logs/CHAT-1222-PFM-01/` に置く。人の名前と属性が並ぶ画像は置かない
   - 平野さんに iPhone で見てもらう操作と「正しいときに見える形」を、「判断が必要なこと」に書く

## 止まる条件
- 前提の場所・作りが実物と食い違い、目的どおりに直せない（行番号のずれや、案の形が実物に合わないだけなら止まらず、同じ目的の別の形を選んで報告に書く）
- 同じ論点の issue がある、または #256 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、`assets/live.js` の検索の部分・`assets/log.js` の `photo()`・`scripts/generate_live_pages.py` の `build_page_row()`・`scripts/generate_log_pages.py` の写真の行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる案だけ外して進め、外したものと理由を報告に書く。案1・案3の両方が重なるときだけ止まる）
- 直す前と後で検索の結果が1件でも食い違い、原因を直せない
- 1字ごとの描き直しが 200ms を超え、直す前より遅くなる
- 新しい依存・新しいワークフロー・CSP の変更が要る

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- 決定を docs/decisions の分野のファイルに足す（案の全体は site-review.md、案3 は live.md。CHAT-1213-PRP-181 の決定は書き換えない）
- マージは冒頭の「マージ:」の行のとおり（ログと決定だけは、CLAUDE.md「作業ログ」節のとおり cloudflare へ入れてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-PFM-01.md?v=<SHA> だけ。確認用の URL の書き方は同じ節に従う）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref・`PFM` のコミットは無し。雛形の4行はそろっている
- #256 は open で、他セッションの着手中コメントは無し。着手中コメントを書いた
- 未マージの work/ ブランチは 11本。対象の5ファイル（assets/live.js・assets/log.js・scripts/generate_live_pages.py・generate_log_pages.py・convert_x_posts.py）と生成物を変えているものは無し
- 同じ論点の issue: 「パフォーマンス」「体感速度」「転送量」「表示速度」「改善案」とラベル「分野: パフォーマンス」でクローズ済みも含めて検索。採用分をまとめる受け皿は無し（#734 は全体の直し、#737 は測定で閉じている）。#798 を起票した
- 指示文の「183fb842ea」は実物では 183fb8427f（短い SHA の写し違いと見て進めた）

### 案1（/log/ の写真）

- `lib/url.py` に `twimg_small_url()` を足し、カード（`generate_log_pages.py`）と写真の判定（`convert_x_posts.py` の `photo_url()`）で共通に使う。検索の結果は `assets/log.js` の `smallPhoto()`（同じ規則）
- `photo_url()` は前は pbs.twimg.com なら /media/ の外でも付けていた。log/search.json の写真 2,314件はすべて /media/ なので、今のデータでは変わらない
- 測定（入口の30枚、重複を除くと22種類。22種類の合計）: 4,926,958 → 1,874,600 バイト（62% 減）
- 小さい版の実寸: 最小の幅 383（383×680 の縦長）、最小の高さ 450。160px の枠は3倍の画面で 480px なので、縦長の写真だけは約1.25倍に引き伸ばされる。結果の 120px の枠（3倍で 360px）には足りる
- 実際のブラウザ（Chromium、390・1280）: pbs への要求 103件はすべて `?name=small`。pbs を止めると、入口（160×90）も結果（120×68）も透明の画像と灰色の枠になる
- 検査: クエリのある URL・ほかのホスト・空の値を変えないことを、Python（test_safe_url.py）と JS（log.test.js）に1本ずつ

### 案3（/live/ の検索の語）

- `live/search.json`（`{行の href: 語の並び}`、975件）を生成し、`#live_list` の `data-search-url` から `assets/live.js` の `loadTexts()` が読む。読む時機は、検索欄に触れたとき（focus・click・input）と、語があるとき（`?q=`・旧 `?name=`・bfcache）。`?player=`・`?staff=`・絞り込みだけなら読まない
- 文は log/ の検索と同じ2文（「読み込んでいます…」「検索のデータを読み込めませんでした。時間をおいて開き直してください。」）。新しい文は無し
- 生成は Actions（regenerate-page.yml、作業ブランチ、`log_pages live_pages`、run 51098662643、success）。前（183fb8427f）との比べ: `live/index.html` の違いは `data-info` と `data-search-url` だけ、975行の語は `data-info` と `search.json` で全件一致。`log/index.html` の違いは `?name=small` の30か所だけ、`log/search.json` は同じ
- 大きさ（バイト）:

| | そのまま | gzip -9 | brotli（品質4） | brotli（品質11） |
|---|---|---|---|---|
| live/index.html 前 | 1,672,168 | 191,451 | 152,403 | 111,142 |
| live/index.html 後 | 983,635 | 74,308 | 70,376 | 51,462 |
| live/search.json（検索するときだけ） | 701,707 | 106,448 | 86,414 | 62,923 |

- 検索の結果の一致（前と後の版を並べて配信し、Chromium の 390px で出る行の href の一覧を比べた）: 14語すべて一致（佐々木寿人 171・なつめいちか 10・ナツメ 15・natsume 15・ichika natsume 10・十段戦 90・2024-05 23・2024年5月 23・佐々木寿人 十段戦 14・2024-05 グランプリ 7・ouka 10・メンバー限定 615・決勝 151・zzqqxx 0）
- 場面（同じブラウザ）: `?q=`・`?name=`・`?player=`・`?staff=`・`?taikai=`・絞り込みと語の重ね掛けは前と一致。1.5秒遅らせた読み込み（すぐ打つ・打ち直す）、503 の失敗と触れ直し、欄を消す、個別ページから戻る、も期待どおり。ページの例外は無し。同じ場面を live_status.test.js に8本足した
- 描き直しの時間（CPU 6倍遅く・390px、長いタスク〈50ms 以上〉の最長。前・後とも3回ずつを2度、後の最終のコードは 9e7a12cc58）: 続けて打つとき 前 118ms・後 118ms。語の読み込みが済む前に打つと、読み込んで描くタスクが1回 124〜185ms。どれも 200ms 以下
  - 最初の形では `search.json` を読んだ直後の処理が 178〜219ms かかったので、同じ語をそろえるのを1回にした（93a058907b）。行全体をそろえたときと同じ文になることを 975件で確かめた
  - ページを開いたときの処理（DOMContentLoaded）は 286〜311ms → 75〜89ms
- 出力先: `regenerate.py` の `live_pages` は `live/` 全体なので `live/search.json` も入り、実際に再生成のコミットに入った。check-assets の対象は公開するファイル全体。`--check` でも組み立てる
- 変えたテスト: test_live_pages.py の行の正規表現（`data-info` → `data-players`。行の属性が変わったため）、test_live_check.py の見本のページ（文字列 → 空の並び。`--check` が検索用のデータも組み立てるため）、live_status.test.js の見本（語を行の属性でなく search.json から渡す）

### 画像

`docs/logs/CHAT-1222-PFM-01/`: log-top・log-search（「ラーメン」）・live-top・live-search（「十段戦」）の 390 と 1280（後の版）

### 差分のレビュー（サブエージェント、2回）

| 指摘 | 扱い |
|---|---|
| 1回目: 語を読んでいる途中で離れ、戻った（bfcache）後にその読み込みが失敗すると、自動で読み直さない（assets/live.js の pageshow） | 直した（9e7a12cc58）。検査を1本足し、直す前のコードでは落ちることを確かめた |
| 1回目: 古い HTML（`data-search-url` なし）と新しい live.js が重なると、語の検索が読めない文になる | 意図どおり（反映の直前に開いた人だけの一時的なもの。HTML は毎回確かめ直される） |
| 1回目の提案: 参照先の古いコメント2か所、X の写真の規則が Python は http も受ける、ホスト名の直書き | 直した（9e7a12cc58） |
| 1回目の提案: perf-baseline.md の計測スクリプトが `<li data-info=` で行を拾う | 見送り（測定の記録なので変えない。測り直すときに `<li data-players=` に替える、#798 に書いた） |
| 2回目: 上の読み直しの途中で前の読み込みが遅れて失敗すると、読めない文が一時的に出て、次に触れたときに1回余分に読む。最後の表示は正しい（要修正ではない） | 見送り（2回目の後に直すとレビューを受けていない差分になるため）。「判断が必要なこと」 |
| 2回目の提案: http の写真を変えない検査、検査名・コメントの補い | 見送り（同上。動きに影響しない） |

### 検査とプレビュー

- 9e7a12cc58: `scripts/run_tests_parallel.py` 3,835件 OK、`node --test scripts/tests/js/*.test.js` 388件 pass・0 fail（生成物を作り直した後）
- check-assets の手動実行: run 51100857611、success（9e7a12cc58）
- check-run「Workers Builds: mj」success（9e7a12cc58）。プレビューの `/live/`・`/live/search.json`・`/assets/live.js` は作業ブランチのファイルとバイト単位で一致、`/log/` の `name=small` は30か所

## 報告

- 状態: 判断待ち / 続き: CHAT-1223-PFM-02
- ブランチ: work/1222-pfm
- ログ: https://github.com/retroeater/mj/blob/work/1222-pfm/docs/logs/CHAT-1222-PFM-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-pfm
- 確認用URL: プレビューあり（URL は最終報告）。確認したページは `/live/`・`/log/`。この版の印: `/live/` の HTML に `data-info` が無く、`/log/` のカードの写真の URL の末尾が `?name=small`
- マージ: 未（平野さんの判断待ち）
- issue: #798（起票）、#256（着手中と結果のコメント。閉じていない）
- 判断が必要なこと:
  - マージしてよいか。効果は、/log/ の入口の写真が 4.93MB → 1.87MB（62% 減）、/live/ のトップの HTML が gzip で 191KB → 74KB（61% 減）。検索するときだけ別に 106KB を読む。検索の結果は直す前と一致
  - iPhone での確かめ（プレビュー）。正しいときに見える形は次のとおり
    1. /log/ を開く → 料理の写真が今までどおり出る（ぼやけて見えないか。縦長の写真は約1.25倍に引き伸ばされる）
    2. /log/ で「ラーメン」と打つ → 店ごとの結果に小さい写真が出る
    3. /live/ を開いてすぐ「十段戦」と打つ → 一瞬「読み込んでいます…」が出ることがあり、そのあと十段戦の行が出る。「該当する対局はありません」は出ない
    4. 3 の行を1つ押し、戻る → 欄に「十段戦」が残り、同じ行が出ている
    5. 欄の × を押す → 「ライブ」「動画」「決勝」の段に戻る
  - レビューで残った軽い指摘（検索の語を読んでいる途中でページを離れて戻り、前の読み込みが遅れて失敗したときだけ、読めない文が一時的に出る。行は正しく出る）を、このまま受け入れるか、続きの指示で直すか。おすすめは、このまま受け入れる
- 未確認の項目:
  - iPhone の Safari での見え方と戻る動き（確かめは Chromium だけ。上の操作で平野さんが見る）
  - 本番での転送量と表示の速さ（未マージ。マージの後にチャット側が /log/ と /live/ を測り直す）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 808cb0c4）: https://github.com/retroeater/mj-logs/tree/main/guide/808cb0c4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/808cb0c4.md
