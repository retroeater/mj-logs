# CHAT-1218-ANL-06

- 着手日時: 2026-12-18（JST）
- 対象issue: #550
- ブランチ: work/1215-anl（CHAT-1215-ANL-01〜03・CHAT-1217-ANL-05 の続き）
- 着手時HEAD: 666ff786f9

## 指示

【Claude作成】Claude Code 向け指示：自ドメインの計測（#550）を本番へ入れる（D1 の ID・文書の直し・取り込みと全ページの再生成・マージ）
Chat-Ref: CHAT-1218-ANL-06
マージ: 承認済み（チャットで。下の「決定」の条件を1つでも満たさなければマージせずに止まる）
貼る時機: いつでも（CHAT-1217-ANL-05 の判断待ちの後。平野さんの手作業 H1・H2・H4・H6 と、作業ブランチでの月次の運行の手動実行は済んでいる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-anl の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1215-anl を続けて使う（CHAT-1215-ANL-01〜03・CHAT-1217-ANL-05 の未マージの成果物をマージするため。識別子は 1218-anl ではなく 1215-anl）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1215-ANL-01〜03・CHAT-1217-ANL-05 で作った自ドメインの計測（Worker `mj-hit`・`assets/hit.js`・/about/ の文面・月次の集計）を、D1 の ID と文書の直しを足したうえで cloudflare へマージする。Worker を作る手作業（H5）と、月次の集計を有効にする（`ENABLED`）のはこの指示の後。
決定（2026-12-18、平野さん）

* 次の条件をすべて満たせば、プレビューを見る前でもマージしてよい（1つでも満たさなければマージせずに止まる）
   * テストがすべて通り、作業ブランチでの check-assets の手動実行が success
   * 取り込みと全ページの再生成の後の差分が、計測の決定（`assets/hit.js` を読む1行・/about/ の文面・sitemap の更新日）と、取り込んだ後のシートの変化で説明でき、飛ばされたページの種類が無い
   * /about/ の「アクセスの計測」の項と「お気に入り」の項が、決定した文面（work/1215-anl の docs/decisions/cloudflare.md「2026-12-15（CHAT-1215-ANL-02）」「2026-12-17（CHAT-1217-ANL-05）」）と一字一句同じ
   * 作業ブランチでの月次の運行の手動実行が success
* 今日より前の決定（数えるもの・保存の形・文面・月次の集計・専用のトークン）は、work/1215-anl の docs/decisions/cloudflare.md の「2026-12-15（CHAT-1215-ANL-01）」「2026-12-15（CHAT-1215-ANL-02）」「2026-12-17（CHAT-1217-ANL-05）」の節のまま。この指示では変えない

前提（チャット側。平野さんの決定ではない）

* 平野さんの手作業の結果（2026-12-18、チャット側がスクリーンショットで見た。H5 はまだ）
   * H1: D1 `mj-hit` を作った
   * H2: Tables に `daily_counts`・`day_totals` の2つだけが出ている
   * H4: カスタムルール `Block non-GET/HEAD methods` の式を次に変え、Deploy を押した（押したことは平野さんの申告）: `(not http.request.method in {"GET" "HEAD"}) and (not starts_with(http.request.uri.path, "/cdn-cgi/")) and not (http.request.uri.path eq "/api/ask") and not (http.request.uri.path eq "/api/ask/weekly") and not (http.request.uri.path eq "/hit")`
   * H6: Account API Token「mj Actions 計測の集計（読み取り専用）」を作った（権限は D1 Read の1行だけ、範囲は Entire Account、期限なし、IP の制限なし。一覧で Active）。作るときの画面で、範囲の選択肢はアカウントの単位で、D1 のデータベースごとには絞れなかった。GitHub の Secret `HIT_D1_TOKEN` と、リポジトリの変数 `CF_ACCOUNT_ID`・`HIT_D1_ID` が一覧に出ている
* 月次の運行の手動実行: 2026-12-18 に平野さんが work/1215-anl で `scheduled` を付けずに起動した（run 50315461760。チャット側が REST で見た結論は success、ジョブは `redirects / fetch`・`redirects / comment`・`hits / fetch`・`hits / comment`・`closed / convert`・`closed-issue` が success、`gsc`・`inspect` は skipped）。`hits / fetch` が D1 の API を呼んだか・行の数が出たかは、チャット側は読めていない（要確認）
* チャット側が REST で見た状態（2026-12-18 23時台）: #550 は Open。work/1215-anl は cloudflare より behind 385・ahead 32。`workers/hit/wrangler.jsonc` の `database_id` は空。cloudflare の `start/index.html` は noindex で `assets/hit.js` を読まない（#771 は Open）
* チャット側の判断: D1 の ID は、チャット・指示文を通さず、Code がリポジトリの変数 `HIT_D1_ID` を REST（`gh api repos/retroeater/mj/actions/variables/HIT_D1_ID`）で読んで `workers/hit/wrangler.jsonc` に書く。値は作業ログ・文書・issue・コミットの件名と本文・ターミナルの報告に書かない（`workers/ask/wrangler.jsonc` と同じく、ファイルの中にだけある形）
* チャット側の判断: /start/ の1行は、2026-12-16 の決定（#771 の公開か計測のマージの後になった側で足す）のとおり、この指示では足さない（#771 の公開の側で足す）
* チャット側の判断: 自己レビューの見送り分（列を足す前の前月の CSV では、その列の割合が 0.0% と出る。CHAT-1217-ANL-05 の報告の「判断が必要なこと」9）は今は直さず、該当の箇所に `簡略化:` の1行を残す
* チャット側の判断: #555 には、月次のコメントが #304 に届く仕組みが入ったこと（有効にするのは別の指示）をひとこと書く。#555 の本文・状態・ラベルは変えない
* 本番の受け口の3つの要求（Origin なしの POST・一覧に無い名前・GET）と本番の送信の確かめは、Worker ができた後（H5 の後）なので、この指示では行わない

手順

1. 確かめと取り込み
   * #550 が Open で、ほかのセッションの着手中コメントが無いことを確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイル（`workers/hit/`・`assets/hit.js`・`scripts/generate_about_page.py`・`run-monthly.yml`・`fetch-hit-counts.yml`・docs/notes/cloudflare.md・docs/notes/hit-worker.md）の同じ行・関数・節があるかを見る
   * run 50315461760 の結論とジョブの一覧を読み、`hits / fetch` の実行サマリ（対象の月・行の数・notice）をログに書く（ID の値は書かない）。D1 の API が 401・403 だったときは、マージは止めずに「判断が必要なこと」に書く（`ENABLED` は偽のままなので本番の動きは変わらない）
   * `origin/cloudflare` を merge で取り込む。CHAT-1217-ANL-05 の報告の「判断が必要なこと」10（docs/new-page-checklist.md の保存の一覧の行）は、両方の項目を残して解く
2. 直し（マージより前のコミットに入れる）
   * `workers/hit/wrangler.jsonc` の `database_id` に、変数 `HIT_D1_ID` の値を入れる。読めなければ止まる（平野さんが Code の画面に貼る）
   * docs/notes/cloudflare.md: カスタムルール「Block non-GET/HEAD methods」の式を前提の H4 の式に、API トークンの棚卸しの表に H6 のトークンの行を、「Worker が止まったときに動かない本」の run-monthly の本の列挙に `fetch-hit-counts` を足す（追記先の今の内容を読んでから直す）
   * docs/notes/hit-worker.md: H1・H2・H4・H6 が 2026-12-18 に済んだことと、H6 の「絞れないとみられる（推定）」を前提の画面の結果に直す。H5 は「マージの後」のまま
   * `簡略化:` の1行、docs/decisions への今日の決定の記録、#555 へのコメント
   * `regenerate-page.yml` を work/1215-anl で `target_page=all` で1回動かし（待機は同じセッションで合計45分まで延長してよい）、テスト（`python3 scripts/run_tests_parallel.py`・`node --test`・`workers/*/test`）を通す。作業ブランチを push し、`check-assets.yml` を手動実行して success を待つ
3. マージと本番の確かめ
   * 「決定」の条件を1つずつ確かめ、結果をログに書く。再生成の差分は種類に分け（`assets/hit.js` を読む1行・/about/ の文面・sitemap の更新日・シートの変化によるもの・ほか）、「ほか」に当たる行は全部書く。`assets/hit.js` を読まない生成のページが、CHAT-1217-ANL-05 の経過「4. 全ページの再生成」に挙げた除外（404.html・/start/ など）のほかに無いことを確かめる
   * すべて満たせば cloudflare へマージする（手順は docs/notes/branch-operations.md「マージするとき」）
   * マージの後、Workers Builds の check-run と、本番のトップ・/about/（URL に `?v=<未使用の値>` を付ける）が `assets/hit.js` を読むこと・/about/ に決定の文があることを確かめる。15分で本番が古いままなら、判断待ちにせず「未確認の項目」に回して完了にする
   * #550 にコメントする（本文・状態・ラベルは変えない。クローズしない）。CHAT-1217-ANL-05 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1218-ANL-06` を足す
   * 報告の「判断が必要なこと」に、平野さんの次の手作業 H5（Worker `mj-hit` を作る）を、操作ごとの直接のリンクと「正しく済んだときに見える形」を添えて書く。H5 の後に Code が行う確かめ（受け口の3つの要求・本番の送信・`fetch-hit-counts.yml` の dry-run の手動実行）も、次の指示の材料として並べる

止まる条件

* 前提が実物と食い違う（#550 が Closed、作業ブランチがリモートに無い、run 50315461760 が success でない、など）
* ほかのセッションの着手中コメントが #550 にある
* 未マージの work/ ブランチが〈手順1に挙げたファイル〉の〈同じ行・関数・節〉を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 変数 `HIT_D1_ID` を読めない、または値が UUID の形でない
* 追記先の文書（docs/notes/cloudflare.md・docs/notes/hit-worker.md）の今の内容が前提と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張して報告に書く）
* 全ページの再生成でページの種類が1つでも飛ばされた・失敗した（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。データの問題〈名簿など〉で飛ばされたときは、原因を報告に書いてマージせずに止まる）
* 再生成の差分に、計測の決定とシートの変化で説明できない行がある
* テストが落ちる・check-assets が失敗する（今回の変更による失敗は直してよい。直しが生成物・画面・データを変えるなら止まる。今回の変更によらない失敗は原因を報告に書いてマージせずに止まる）
* 差分に入れてよい範囲（CHAT-1217-ANL-05 の指示の範囲に、docs/notes/cloudflare.md を加えたもの。`workers/ask/`・`fetch-redirect-counts.yml`・`scripts/fetch_redirect_counts.py`・`start/` は変えない）の外を変える必要が出た
* マージ後の Workers Builds の check-run が、今回の変更による理由で失敗した（無関係な失敗なら、原因を報告に書いたうえで残りの手順を進めてよい）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-ANL-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

（作業中）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b74fb7af）: https://github.com/retroeater/mj-logs/tree/main/guide/b74fb7af

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b74fb7af/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b74fb7af.md
