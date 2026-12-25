# CHAT-1225-SEO-50

- 着手日時: 2026-12-25
- 対象issue: なし（指示文に issue の指定なし）
- ブランチ: work/1225-seo
- 着手時HEAD: accb65a286

## 指示

【Claude作成】Claude Code 向け指示：Bing Webmaster Tools の検索の数値を、毎月の運行で API から取って保存する
Chat-Ref: CHAT-1225-SEO-50
マージ: 承認済み（チャットで）
貼る時機: 平野さんが mj の Actions の Secret `BING_WEBMASTER_API_KEY` を登録した後（Secret の一覧はセッションから読めないので、手順1の試しの実行で確かめる。認証のエラーなら何も変えずに止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-seo の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-seo を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Bing の検索の数値（検索語ごと・ページごと・日ごとの表示とクリック）は、Bing の画面では古い分から見られなくなる。毎月1日の月次の運行（run-monthly.yml）で API から取り、mj の docs に保存して、後から比べられるようにする。ページの表示は変えない。
決定（2026-12-25、平野さん）

* 「Bing Webmaster Tools の改善案」の 18（Bing の検索の数値を API で毎月保存する。採用は docs/decisions/seo-bing.md「2026-12-23（CHAT-1223-SEO-46）」）を、今週始める。採らなかった案: 2027-01-05 に予定を作って後で始める／取り下げる
* この変更（Secret を使うワークフローと月次の運行の変更を含む）は、作業ブランチでの試運転と検査が通れば、そのまま cloudflare へマージしてよい。採らなかった案: チャット側が差分を読んでから「マージ可」を貼る

前提（チャット側。平野さんの決定ではない）

* Secret の名前は `BING_WEBMASTER_API_KEY`（チャット側が決めて、平野さんに登録を頼んだ。API キーは利用者ごとに1本で、Bing の画面の「API アクセス」で発行する）
* API の形（チャット側が 2026-12-25 に Microsoft Learn の保存された写しと第三者の記事で読んだ。要確認。手順1で公式の文書と実際の応答で確かめる）: SOAP と POX の方式は 2026-08-31 に廃止され、JSON の方式（`https://ssl.bing.com/webmaster/api.svc/json/<メソッド名>`、キーはクエリの `apikey`）だけが残っている。数値のメソッドは GetQueryStats・GetPageStats・GetRankAndTrafficStats。期間の指定は無く、Bing が持っている分を毎回すべて返し、検索語とページの数値は週ごとのまとまりで返る
* チャット側の判断: 保存する項目は、検索語ごと・ページごと・日ごとの表示とクリック（と、返るなら順位）。ほかのメソッド（クロールの統計など）は、同じ手間で取れて後で使えそうなら足してよい。置き場所・ファイルの形・月ごとに分けるか追記にするかは、既存の月次の取得（docs/gsc/・docs/redirect-counts/・docs/x-credits/ とそのスクリプト・ワークフロー）の形に合わせて Code が決める。同じ期間の行が月をまたいで二重にならない形にする
* チャット側の判断: 常設 issue（#304 など）へのコメントは足さない。#304 の本文と月次のコメントは MCK の系列の担当なので変えない
* キーの値と、キーを含む URL は、ログ・実行の出力・実行サマリ・コミット・保存するファイルのどこにも出さない（ログは公開の mj-logs に写る）
* 新しいワークフローのファイルは、マージ前に作業ブランチから起動できない（.claude/rules/workflows.md）。マージが承認済みなので、作業ブランチで実際に API を呼んで試せる形（既にあるワークフローに足すなど）を選ぶ
* 12月の Actions の使用量は目標を超えている。この指示の手動実行は、単体のワークフローと run-monthly を合わせて必要な最小の回数にする

手順

1. 調べる（何も変えない段）: Bing Webmaster API の公式の文書で、今使える方式・認証・利用規約（自動で取って保存してよいか）・回数の上限を確かめる。月次の取得のワークフローを呼ぶ側（`uses:`・schedule・`workflow_dispatch`）を `git grep` で洗う。そのうえで、作業ブランチの手動実行で API を1件だけ呼び、登録したキーで通ることと、返る項目・期間・行の数（値そのものでなく形と件数）をログに書く
2. 作る: 取得のスクリプトと検査（`scripts/tests/`）、月次の運行から呼ぶ形、書かない試しの入口（dry-run）を作る。あわせて直す文書は、docs/notes/github-actions.md（ワークフローの一覧・「権限と Secret の渡し方」）、docs/notes/credentials.md（「1. 登録してある Secret」「2. 元の鍵」「3. 失効のしかた」。値・アカウントの ID は書かない）、保存先の説明（置き場所に README を置くなら docs/gsc/README.md の形）。docs/notes/ に新しい文書を作るなら docs/handover.md の関連文書の表にも1行足す。再試行（時間切れ・5xx）と、認証・上限のエラーで止まる形を入れる
3. 試してマージする: 単体のワークフローを作業ブランチで手動実行し、実際に API を呼んで保存の形まで確かめる（書かない形と、作業ブランチへ書く形の両方。書いた分をマージに入れるかは Code が決めて報告する）。run-monthly.yml の呼び出しの組み方を変えたときは、平野さんに作業ブランチでの run-monthly の手動実行を頼む（https://github.com/retroeater/mj/actions/workflows/run-monthly.yml の「Run workflow」。ブランチは work/1225-seo、`scheduled` は付けない。セッションからの運行の起動は権限の判定で拒まれる）。頼んだら、ログの状態に「run-monthly の手動実行待ち」と書いて push し、最終報告で頼む。平野さんが「run-monthly を実行した」と伝えたら、その実行のジョブを REST で読み、Bing のジョブが通り、ほかのジョブの結論が直近の手動実行と変わらないことを確かめてからマージする。決定を docs/decisions/seo-bing.md に書く

止まる条件

* 実装へ進む条件: 手順1で、規約が自動の取得と保存を禁じていない・登録したキーで1件通る・検索語ごと、ページごと、日ごとの数値が取れる、の3つがそろう。1つでも欠けたら、分かったことを書いて止まる
* 認証のエラー（キーが無い・違う）: 何も変えずに止まり、平野さんに Secret の登録を確かめてもらう
* キーの値か、キーを含む URL が、実行の出力・ログ・コミットに出た: すぐ止まって報告する（キーの作り直しが要る）
* 作業ブランチで実際に API を呼んで試せる形にできない（マージしてからでないと試せない）: 止まって、形の案を報告する
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 差分が次の範囲の外に出る: 取得のスクリプトと検査（scripts/）、.github/workflows/ の月次の取得に関わるファイル、上の手順2の文書、保存先のフォルダ（docs/ の下）、docs/decisions、docs/logs。公開されるファイル・生成物・ページは変えない
* 未マージの work/ ブランチが、変えるワークフローのファイルの同じジョブ・同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「未確認の項目」に、最初の予約の実行（2027-01-01 02:00 JST の run-monthly）で確かめることを書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-SEO-50.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 365cc33f）: https://github.com/retroeater/mj-logs/tree/main/guide/365cc33f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/365cc33f/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/26f297ed.md
