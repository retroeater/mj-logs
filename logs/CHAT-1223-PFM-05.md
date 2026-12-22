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

## 報告

- 状態: 対応中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ca35d9ff）: https://github.com/retroeater/mj-logs/tree/main/guide/ca35d9ff

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ca35d9ff.md
