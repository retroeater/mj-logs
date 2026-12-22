# CHAT-1222-RDR-17

- 着手日時: 2026-12-22
- 対象issue: #568
- ブランチ: work/1222-rdr
- 着手時HEAD: fd0c618fe0

## 指示

【Claude作成】Claude Code 向け指示：月次の転送の集計で、404 と 301 の件数から HEAD の要求を除く

Chat-Ref: CHAT-1222-RDR-17

マージ: 承認済み（チャットで。下の「決定」の条件をすべて満たしたときだけ）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-rdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-rdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
404 のページの「もしかして」（`404.js`、CHAT-1222-SRV-84・85 でマージ済み）は、候補が実在するかをブラウザから同じオリジンへ HEAD で確かめる。この HEAD が、月次の転送の集計（`scripts/fetch_redirect_counts.py`）に、ボット以外の 404 や転送元への 301 として入らないようにする。2026-12 分（2027-01-01 02:00 JST の run-monthly）から HEAD を除いた数にする。

### 決定（2026-12-22、平野さん）
- 404 のページの側は変えず、数える側で HEAD を除く（`clientRequestHTTPMethodName` が `HEAD` のものを外す）（docs/decisions/site-review.md「2026-12-22（CHAT-1222-SRV-85、404 のページのマージ）」）
- HEAD を除くのは、404 のパスの件数（`not_found_query`）と、転送の件数（`counts_query`、棚卸しの「ボット以外の転送」の元）の両方とする（チャットで案A を選んだ。`404.js` が `<パス>.html` を HEAD で確かめて `_redirects` の転送元に当たると、ブラウザの UA の 301 として数えられ、棚卸しの削除の判定を誤らせるため）
- マージは、次の条件をすべて満たしたときだけ行う: (1) `python3 -m unittest discover -s scripts/tests` がすべて通り、足したテストは HEAD の条件を外すと落ちることを確かめた (2) 作業ブランチで fetch-redirect-counts.yml を dry_run: true で手動実行して success し、Cloudflare が `clientRequestHTTPMethodName` の条件を受け付けた（GraphQL のエラーが無い） (3) `git diff --stat origin/cloudflare HEAD` が、`scripts/fetch_redirect_counts.py`・`scripts/tests/` の下・docs/notes/redirects.md・docs/logs/・docs/decisions/ から出ない (4) 新しい文脈のサブエージェントの自己レビューで、集計の出力（CSV の形・コメントの文面）を変える要修正が出ない

### 前提（チャット側。平野さんの決定ではない）
- 404 を数えているのは RDR の月次の集計だけ。ANL の計測（mj-hit・`scripts/fetch_hit_counts.py`）は 404 を数えず、ANL は fetch-redirect-counts を変えない取り決め（ANL のチャットの伝言、2026-12-22）
- 404 の問い合わせは `not_found_query`（`scripts/fetch_redirect_counts.py` の 338 行目付近）、転送の件数は `counts_query`（202 行目付近）。どちらも `filter` に `datetime`・パスまたは状態コード・`bot_filter_clause` を並べており、HTTP の方法の条件は無い（2026-12-22 に cloudflare の d0c8ed8 で読んだ。行番号は Code が確かめる）
- 条件は、ボットの絞り込みの有無にかかわらず（全体の件数とボット以外の件数の両方に）入れる見込み。`404.js` の HEAD はブラウザの UA なので、どちらの件数にも入るため。実物に合わせて変えてよい
- `clientRequestHTTPMethodName` が `httpRequestsAdaptiveGroups` の filter で使えるかは要確認。スクリプトは既に `availableFields` を読み、`has_field` で `userAgent` の有無を見ている（772 行目付近）。同じ形で確かめるかは Code が決める
- ics・RSS の取得回数（`feed_query`）は今回の範囲の外（`404.js` は plans.ics・feed.xml を HEAD で確かめない見込み）。変えない
- docs/notes/redirects.md「404 のページ（CHAT-1222-SRV-84）」の「HEAD の空振りは 404 として数えられる」の行は「数える側の RDR・ANL へはチャット側から伝える」となっている。HEAD を除いた後の形（404 と 301 の両方で除いている）に置き換え、「404 のパスごとの件数」の節にも HEAD を除くことを1行足す

## 手順
1. `scripts/fetch_redirect_counts.py` の `not_found_query` と `counts_query` に、HEAD を除く条件を足す。足す前に、上の「前提」の問い合わせの形を実物で確かめ、食い違えば止まる。問い合わせの文字列を検査するテスト（`scripts/tests/test_fetch_redirect_counts.py`）に、両方の問い合わせに HEAD を除く条件が入っていることを確かめる検査を足し、条件を外すと落ちることを確かめる
2. 作業ブランチで fetch-redirect-counts.yml を dry_run: true で手動実行し（docs/notes/github-actions.md「ワークフローを手動実行するとき」）、success と GraphQL のエラーが無いことを確かめる。実行サマリの 2026-12（実行の日まで）の 404 の上位と、転送の件数の表を、`## 経過` に全件引用する。docs/notes/redirects.md を上の「前提」のとおり直す
3. 自己レビュー（docs/notes/self-review.md。往復は2回まで）の後、「決定」の条件をすべて満たせば、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおり `git push origin work/1222-rdr:cloudflare` でマージする。#568 に、2026-12 分から 404 と 301 の件数で HEAD を除くこととその理由（`404.js` の HEAD）を、この指示のログの `## 報告` から引いてコメントする

## 止まる条件
- 「決定」のマージの条件のどれか1つでも満たさない（マージしない）
- Cloudflare が `clientRequestHTTPMethodName` の条件を受け付けない、または `availableFields` に無い（別の項目名を試して直さず、試した内容とエラーをログに書いて止まる）
- 外のサイト・API に触れる手動実行で、一時的な接続の失敗が出た: 失敗したジョブだけを1回再実行し、success なら止まらない
- 自己レビューで、集計の出力・ワークフローの動きを変える要修正が出た、または2回で収束しない
- 未マージの work/ ブランチが `scripts/fetch_redirect_counts.py`・`scripts/tests/test_fetch_redirect_counts.py`・docs/notes/redirects.md の同じ関数・同じ行・同じ節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（決定の条件を満たしたときだけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-RDR-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1222-rdr
- ログ: https://github.com/retroeater/mj/blob/work/1222-rdr/docs/logs/CHAT-1222-RDR-17.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-rdr
- 確認用URL:
- マージ:
- issue: #568
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fd0c618f）: https://github.com/retroeater/mj-logs/tree/main/guide/fd0c618f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fd0c618f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fd0c618f.md
