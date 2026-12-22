# CHAT-1223-PFM-05

- 着手日時: 2026-12-23
- 対象issue: #798
- ブランチ: work/1223-pfm
- 着手時HEAD: ca35d9ff37

## 指示

【Claude作成】Claude Code 向け指示：/log/ の検索データと /saikyo/players/ のデータを軽くする（案13・案17）

Chat-Ref: CHAT-1223-PFM-05

マージ: 条件つき承認

貼る時機: いつでも（CHAT-1223-PFM-04 はマージ済み）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-pfm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
検索・表示の前に読むデータを減らし、/log/ の検索の最初の結果と、/saikyo/players/ の最初の表示を速くする。画面の見た目と結果は変えない。

### 決定（2026-12-22、平野さん。#798 の表、docs/decisions/site-review.md の CHAT-1222-PFM-01 の節）
- 案13（/log/ の検索データを分割する）と案17（/saikyo/players/ の埋め込みデータを別ファイルにする）は採用

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-23 の cloudflare（6613c25b17）で数えた値。gzip -9 のバイト数:
  - `log/search.json`: 237,969（1,601店・2,314投稿）
  - 作れる URL を省いて1ファイルのまま: 約185,000（店の URL は、1,601店のうち 1,591店で店名と place_id から作れる。残り 10店は形が違うので値を持つ。投稿の URL は投稿者ごとに1つのアカウントと投稿 ID、写真は pbs.twimg.com の画像の名前から、2,314件すべてで作れる）
  - さらに、検索に要る値と、行を描くときだけ要る値（投稿 ID・写真の名前）に分ける: 検索 約122,000・残り 約52,000
  - `saikyo/players/index.html`: 65,028。このうち `saikyo_players_data` が 62,777 で、残りの HTML は約1,600
- チャット側の判断: 分け方は上の「検索に要る値」と「行を描くときだけ要る値」の2つ。年で分ける形は、店・駅の候補の店数を数えるのに全件が要るので採らない
- `saikyo_players_data` は `scripts/generate_pro_pages.py`（今後の予定）と `scripts/pro_year_card.py` が HTML から正規表現で読んでいる。`scripts/tests/` と `scripts/tests/js/` にも、この id を使う検査がある
- docs/decisions/saikyo.md の CHAT-1022-HTH-03「ページの大きさ（約255KB、データを埋め込む）はこのままでよい」は /saikyo/vs/ の決定。/saikyo/vs/ には手を付けない
- 決まっていること: 1字ごとの描き直しは CPU 6倍・390px で 200ms 以下（docs/notes/self-review.md）。検索データの読み込みの形は `assets/live.js` の `loadTexts()`・`assets/search_match.js` の `prefetch()` に前例がある
- 公開済みのページの見た目は変えない見込みなので、「止めるもの」には当たらない見立て

## 手順
1. 直す前を測る（CPU 6倍・390px、回線は PFM-03 の測定と同じ条件、各5回の中央値。値をすべて表でログに書く）:
   - /log/: 欄に触れてすぐ1字打ってから店の行が出るまで、行の写真とリンクが揃うまで、`?station=` 付きで開いて行が出るまで
   - /saikyo/players/: 最初の表示（FCP・LCP）、欄が使えるまで、`?name=<選手>` で開いて成績が出るまで
2. 作る:
   - /log/（案13）: 前提の2つに分ける。行を描くときは、写真とリンクの場所を先に取り、遅れて届いても行がずれないようにする。2つ目の読み込みに失敗しても、店名・駅・日付・メニューの行は出し、壊れたリンクを出さない。`workers/ask/data-log.json` の中身は変えない
   - /saikyo/players/（案17）: `saikyo_players_data` を別の JSON にし、HTML から `<link rel="preload" as="fetch">` で早く読み始める。読み終わるまでの欄と、読み込みに失敗したときの文は、ほかのページの形にそろえる。`generate_pro_pages.py`・`pro_year_card.py` は新しい JSON を読む形に直し、HTML から読む古い形は残さない
   - 開いたままの古い画面や、前の版の JS がブラウザに残っているときに、新しい形のデータを読んで例外が出ないかを確かめ、出るならファイル名を変えるなどで避ける
   - 公開するファイルが増えるので、`.assetsignore`・`_headers`・`scripts/check_asset_limits.py`（/saikyo/players/ の個別の目安 75,000 は要らなくなる）・`scripts/regenerate.py` の対象を確かめる
   - docs/notes の該当の節（log-page.md「構成」「データの持ち方」、最強戦のページの仕様）と #798 の表を直す。ガイド文の規則は変えない
3. 確かめる・入れる:
   - /log/: 直す前と後で、語・タグ・現在地・`?shop=` を合わせて20通り以上の検索の結果（店の並び・投稿・リンク・写真の URL）が全件一致すること。店・投稿・写真の URL が、全 1,601店・2,314投稿（件数は着手時の値に読み替える）で前と一致すること
   - /saikyo/players/: 全選手の成績の面の中身（年度別・部門別・対戦成績）が前と一致すること。`?name=`・旧名・「戻る」・最近見た選手が動くこと。pro/ の今後の予定と、選手の年のカードの生成物に差分が無いこと
   - 直した後を手順1と同じ条件で測り、並べてログに書く
   - テストを足し（データの形・URL の組み立て・片方の読み込みの失敗）、全件を流す。自己レビューを受ける
   - 条件を満たせばマージし、本番で2ページの検索と表示、転送量を確かめる。15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする（チャット側が後で確かめる）。#798 に結果をコメントする（閉じない）

## 止まる条件
- 片方だけが次に当たるときは、その案を外してもう片方を進め、外した案と理由・測定値を報告に書く（外した案のコードは作業ブランチに残さない）
  - 直した後のどれかの値（手順1の項目）が、直す前より中央値で 100ms を超えて遅い
  - /log/ で最初の行が出るまで、/saikyo/players/ で最初の表示（FCP か LCP）が、どちらも速くならない
  - 結果・URL・成績の面・pro/ の生成物に、元のシートの更新では説明できない差がある
- 画面の見た目が変わる（読み込み中の一時的な表示を除く）: マージせずに判断待ちで止まる
- 未マージの work/ ブランチが `assets/log.js`・`assets/saikyo.js`・`scripts/generate_log_pages.py`・`scripts/generate_saikyo_pages.py`・`scripts/generate_pro_pages.py`・`scripts/pro_year_card.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- マージの後の自動再生成は、生成スクリプトを変えるので動く。その時点までのシートの更新がほかのページに一緒に出るのは見込みどおり。生成が失敗したら、直しを足さずに状況をログに書いて止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- 決定を docs/decisions の分野のファイルに足す（マージより前のコミットに入れる）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示文の末尾の行は一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けは無し
- 同じ Chat-Ref のコミットは無し。#798 は open で、他セッションの着手中コメントは無し
- 未マージの work/ ブランチで対象のファイルを変えているのは `work/1204-prp-nenpyo` の `scripts/generate_pro_pages.py` だけ。変えているのは年表・節目の関数で、今回変える `read_saikyo_data()`・`saikyo_plans()` とは重ならないので進めた
- 作業ブランチは、マージ済みの work/1223-pfm を `git merge --ff-only origin/cloudflare` で ca35d9ff37 に進めて使った

### 作ったもの

- /log/（案13）: `log/search.json` を `log/shops.json`（検索に要る値）と `log/posts.json`（投稿 ID と写真の名前）に分けた
  - 店の URL は、店名と place_id から作れる 1,591店で省き、形の違う 10店は値を持つ。投稿の URL と写真の URL は 2,314件すべてを作れた
  - 並びの比べで X の投稿 ID を使っていたので、同じ日の中の新しさの番号を shops.json に持たせた（`day_orders()`）
  - shops.json が届いたら行を出し、続けて posts.json を読む。届くまで写真は同じ大きさの灰色の枠（リンクなし）。2つに同じ印を持たせ、違う版どうしは組み合わせない
  - `log/search.json` は消した。トップなどの AI 検索の log/ の候補（`assets/top_ask.js`）も shops.json を読む形に直した（前提に無かった読み手）
- /saikyo/players/（案17）: `saikyo_players_data` を `saikyo/players/data.json` に分け、`<link rel="preload" as="fetch" crossorigin>` で読み始める。`?name=` の成績の場所は、届くまで「読み込み中…」（houou/players/ と同じ文）。読めなければ「成績のデータを読み込めませんでした。時間をおいて開き直してください。」を出し、次に欄に触れた・打ったときに読み直す
- `generate_pro_pages.py`・`pro_year_card.py` は data.json を読む形に直し、HTML から読む正規表現は消した
- `scripts/check_asset_limits.py` の saikyo/players/ の個別の目安を外した。`.assetsignore`・`_headers`・`regenerate.py` は変更なし（どちらのファイルも今の対象のフォルダの中。`_headers` の `/log/*` は位置の許可だけ）

### 大きさ（gzip -9、バイト）

| 対象 | 前 | 後 |
|---|---|---|
| /log/ の最初の行に要るデータ | 237,969 | 125,452 |
| /log/ のデータの合計 | 237,969 | 175,867 |
| saikyo/players/index.html | 65,028 | 2,064 |
| saikyo/players/data.json | なし | 62,732 |

### 測定（CPU 6倍・390px・200KB/s・RTT 150ms、手元のサーバ、各5回。ミリ秒）

| 項目 | 前 | 中央値 | 後 | 中央値 | 差 |
|---|---|---|---|---|---|
| /log/ 触れてすぐ1字 → 店の行 | 1795/1719/1686/1920/1731 | 1731 | 1219/1346/1116/1165/1137 | 1165 | -566 |
| /log/ 同 → 写真とリンクが揃う | 1795/1719/1686/1920/1731 | 1731 | 1631/1745/1530/1615/1552 | 1615 | -116 |
| /log/?station= → 店の行 | 2591/2538/2539/2628/2551 | 2551 | 2002/2136/2132/1937/1974 | 2002 | -549 |
| /log/?station= → 写真とリンクが揃う | 2591/2538/2539/2628/2551 | 2551 | 2422/2550/2547/2360/2389 | 2422 | -129 |
| /saikyo/players/ FCP | 928/848/936/880/856 | 880 | 860/856/888/880/856 | 860 | -20 |
| /saikyo/players/ LCP | 1136/1056/1072/1152/1076 | 1076 | 924/920/968/960/928 | 928 | -148 |
| /saikyo/players/ 欄の下の行が出る（欄が使える） | 1128/1042/1062/1139/1066 | 1066 | 1065/1103/1111/1078/1041 | 1078 | +12 |
| /saikyo/players/?name= FCP | 860/840/864/860/860 | 860 | 852/856/868/836/892 | 856 | -4 |
| /saikyo/players/?name= LCP | 1248/1232/1292/1212/1304 | 1248 | 936/944/964/912/992 | 944 | -304 |
| /saikyo/players/?name= → 成績 | 1219/1196/1256/1182/1269 | 1219 | 1141/1118/1239/1143/1153 | 1143 | -76 |

- 止まる条件（100ms を超えて遅い・最初の行や最初の表示が速くならない）に当たる値は無し。/saikyo/players/ で速くなるのは最初の表示で、欄が使えるまでは前とほぼ同じ
- 1字ごとの描き直し（CPU 6倍・390px、フレームの間隔の最大の中央値、5語）: /log/ 前 40〜50・後 45〜49、/saikyo/players/ 前 35〜45・後 36〜48。どれも 200ms 以下。初めに長い処理（longtask）で測ったときはすべて 0 で、測り方が合わないと見てフレームの間隔で測り直した

### 結果が前と同じことの確かめ

手元にはシートの鍵が無いので、ca35d9ff37 の生成物を新しい生成関数に通して作ったデータで比べた。

- /log/ のデータ: 1,601店・2,314投稿の店・投稿・写真の URL とほかの列が全件一致。検索の条件 4,083通り（語・駅・投稿者・店名・年・都道府県・現在地・`?shop=` の全店）で、のべ 26,198店の並び・距離・投稿・URL が一致、違い 0
- /log/ の画面: 27通り（語・タグ・現在地・`?shop=`・2つの組み合わせ。「もっと見る」と「ほか N件」も開く）で結果の HTML が一致
- /saikyo/players/: 462名の `?name=` の成績の面（年度別・部門別・対戦成績）・題名・URL・欄の値が一致。初めは外部の画像を遮断していて代わりの表示の時機で7件ずつ違いが出たので、画像を返す形で測り直した。その回で違った1名は写真の輪（marks.js）の付く時機で、待ちを延ばして10回とも一致
- 画面の画素の比べ（390px・全体）: /log/・`?station=`・0件・/saikyo/players/・`?name=`・`?view=vs` の6通りで同じ
- `workers/ask/data-log.json` は変更なし
- 動き: 旧名・いない名前・選ぶ・最近見た選手・「戻る」・消す・タブと `?view=` が動く。data.json の要求は1回（先読みと重ならない）

### 失敗・新旧の組み合わせ（ブラウザ、すべて例外 0件）

| 場合 | 結果 |
|---|---|
| posts.json が読めない | 行は出てリンクなし。次に打つと読み直してリンクが揃う |
| posts.json が 900ms 遅い | 行の位置と高さは前後で同じ |
| data.json が読めない | 読めなかった文 |
| 前の JS＋新しい HTML | /log/ は読めなかった文、/saikyo/players/ は欄が動かない（印を `players-json` に変え、前の JS が止まるのを避けた） |
| 新しい JS＋前の HTML | どちらも動く |
| 開いたままの前の画面（search.json が無い） | 読めなかった文 |

- 本番の JS は `max-age=0, must-revalidate` なので、新旧が混ざるのは反映の前後だけの見込み

### 自己レビュー

1回目（a759c5bdfd）: 要修正 0件

| 指摘 | 扱い |
|---|---|
| 軽微: docs/notes/ask-worker.md に古いファイル名 | 直した（a83c285d3b。log-page.md の1か所も同じ） |
| 軽微: 使わない定数 `STATUS_URL` | 直した（a83c285d3b） |
| 軽微: 版が違うときは開き直すまでリンクが出ない | 受け入れ、`簡略化:` のコメントで上限と次の一手を残した（a83c285d3b） |
| 提案: preload と JS の読む名前の検査 | 足した（a83c285d3b） |
| 提案: `posts_data()` を1回の生成で2回計算する | 見送り（実害なし。直さない） |

テストの期待値の変更: test_log_pages・log.test.js・ime_enter.test.js・suggest_pages.test.js・test_pro_year_card・test_top_page は、データの形とファイル名の変更に合わせたもの。投稿 ID の比べ方の検査は JS から Python（`test_day_orders`）へ移した

2回目（a759c5bdfd...a83c285d3b の差分だけ）: 指摘なし（要修正 0・軽微 0）。書き方の提案1件（`assets/log.js` の `loadLinks()` の2行のコメントが矛盾に見える）は直さず、#798 のコメントに移す

### 生成のワークフロー（手動実行、作業ブランチ、書き込みなし）

- `regenerate-page.yml` の run 51132643130（`log_pages saikyo_pages pro_pages`、dry_run、compare_ref ca35d9ff37）: success。シートから実際に生成した結果とコミットしたファイルの差は 0件、前のコードでの生成との差も 0件（「compare: 差分なし」）。pro/ の今後の予定に差は無い
- 選手の年のカード（`pro_year_card.py`）が読むデータは、前に HTML へ埋め込んでいた値と同じ（JSON として一致）なので、数も変わらない

### 取り込みとテスト

- `origin/cloudflare` を取り込んだ（衝突なし）。取り込みの後のテスト: Python 3,953件・JS 426件がすべて pass
- check-assets: c10c4b7188 で success（run 51134764336）
- 検査中に cloudflare が進み、2回目の取り込みで `docs/notes/log-page.md`「構成」の隣り合う2行が衝突した。両立する衝突なので両方の変更を残した。解いた後の該当箇所:

```
- `log/index.html`（ページ。カテゴリの行は焼き込む）・`log/shops.json`（検索用のデータ）・`log/posts.json`（行の写真とリンクのデータ。どちらも下の「データの持ち方」）
- JS は `assets/log.js`（画面に触れない関数は `core` にまとめ、`scripts/tests/js/log.test.js` を `node --test` で回す。CI は `check-assets.yml` の「共通の部品のテストと Python の依存のインストール」）、CSS は…（以下は変更なし）
```

- 2回目の取り込みの後のテスト: Python 3,959件・JS 426件がすべて pass
- 3回目の check-assets: 3c539bfaf3 で success（run 51135362367）。その後に取り込んだのは docs/logs だけ

### マージと本番の確かめ

- 条件つき承認の条件（テスト全件・check-assets・自己レビューに要修正なし・範囲内）を満たし、止めるものに当たらない（読み終わった後の画面は画素まで同じ）ので、`git push origin work/1223-pfm:cloudflare` で入れた（9d0fbbb030..3484cce2da）
- Workers Builds は success。自動の再生成（run 51135681467）は success
- 本番（UA に mj-internal、要求は curl で中継したブラウザ）: /log/ の語・`?station=`・`?name=&year=`・`?shop=` で行とリンクの数が一致（リンクの無い行 0）、/saikyo/players/ の初めの画面・`?name=`・旧名＋`?view=vs` で成績が出る。例外 0件。3つの JSON は手元のファイルと同じ中身、各1回だけ読む
- 反映の直後に `log/shops.json` が1回だけ 404 を返した。20秒後から3つのファイルを12回ずつ取り直し、36回とも 200（反映が行き渡る途中の一時的なものと見る）
- 転送量（本番、圧縮後のバイト。前の本番の値は測っていない）: log/ 3,966・shops.json 約125,400・posts.json 約48,400、saikyo/players/ 2,071・data.json 約62,500
- #798 の表の案13・案17 をマージ済みに直し、結果をコメントした（閉じない）

## 報告

- 状態: 完了
- ブランチ: work/1223-pfm
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-PFM-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-pfm
- 確認用URL: 本番に出ている（/log/ と /saikyo/players/）。見た目は変えていない
- マージ: 済（3484cce2da）
- issue: #798（open のまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - iPhone の Safari の実機での表示（Chromium だけで確かめた）。平野さんが /log/ で1語打って写真とリンクが出ること、/saikyo/players/ で選手を選んで成績が出ることを見れば済む
  - 仮置き: `log/search.json` は残さず消した／ほかの案: しばらく古い形も書き出す／戻し方: 生成に1ファイル足す。反映の前から開いたままの画面で検索すると「読み込めませんでした。時間をおいて開き直してください。」が出る（開き直せば直る）
  - 仮置き: /saikyo/players/ のデータを待つ間の文は houou/players/ と同じ「読み込み中…」、読めないときは /log/ と同じ形の文／ほかの案: 別の文言／戻し方: `assets/saikyo.js` の文を直す
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a72c328b）: https://github.com/retroeater/mj-logs/tree/main/guide/a72c328b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a72c328b/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/347278a9.md
