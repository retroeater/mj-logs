# CHAT-1201-MCK-45

- 着手日時: 2026-12-01
- 対象issue: #653・#304
- ブランチ: work/1201-mck-wa
- 着手時HEAD: 77c0504c6

## 指示

【Claude作成】Claude Code 向け指示：#653 週次の運行で Web Analytics の直近7日の訪問数を読み、0件なら #304 にコメントする Chat-Ref: CHAT-1201-MCK-45 マージ: 承認済み（チャットで）。ただし下の「止まる条件」の①〜④をすべて満たしたときだけ（1つでも外れたらマージせず止まる） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-mck-wa の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-mck-wa を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-mck-wa origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#653 を作る。2026-10-19〜11-01 のように Web Analytics の計測が止まったことに、月次の回より前に気づけるようにする。週次の運行（run-weekly）で直近7日の訪問数を読み、0件なら #304 にコメントする。
決定（2026-12-01、平野さん）

* #653 は作る。閾値は「直近7日（1週間）の訪問が0件」
* 通知は #304 へのコメント
* マージは、止まる条件の①〜④をすべて満たしたら Code が行ってよい

前提（チャット側。平野さんの決定ではない）

* #653 は Open。本文の「案」: run-weekly で Secret `CF_ANALYTICS_TOKEN` を使い、GraphQL Analytics API の Web Analytics（RUM）のデータセットから直近7日の visits を取る。データセット名・トークンの権限で読めるかは実装の指示で調べる（#653 の本文。2026-12-01 にチャット側が REST で読んだ）
* `CF_ANALYTICS_TOKEN` は「Analytics Read」。ゾーン ryoei.pro だけのトークンかアカウントのトークンかは記録が分かれている（docs/notes/redirects.md「トークン」はゾーンだけ、docs/notes/cloudflare.md の API トークンの表は Account API Token とみる。要確認）。RUM のデータセット（例: `rumPageloadEventsAdaptiveGroups`。要確認）は `viewer.accounts(filter: {accountTag: …})` の下にあり、アカウントの ID と、アカウントの Analytics を読む権限が要る見込み（要確認）
* 既存の形: `scripts/fetch_redirect_counts.py`（同じトークンで GraphQL を呼ぶ。`GRAPHQL_URL`・`make_post`・`graphql_rows`、ゾーン ID は環境変数 `CF_ZONE_ID`）と、run-monthly の `redirects` の Secret の渡し方（docs/notes/github-actions.md「権限と Secret の渡し方」）。同じ形で書ける部分は共通にせず写してよいか、共通化するかは CLAUDE.md「コード規約」に従う
* 週次の運行 `run-weekly.yml` は `logs`（cleanup-logs）→ `youtube`（fetch-youtube）。手動実行（`scheduled` なし）は書かない道筋だけ。呼ぶ側は Worker の起動の表（`workers/scheduler/schedule.json`）の月曜 03:00 JST の1行と `workflow_dispatch`（`git grep -n 'run-weekly'` で洗って前提をログに書く）
* 置き方の案: 新しいワークフローのファイルは作らず、`run-weekly.yml` に job を1つ足す（新しいファイルは作業ブランチで手動実行できず、止まる条件④の範囲も外れるため）。手動実行（`scheduled` なし）では訪問数を実行サマリに出すだけでコメントしない。予約の起動（`scheduled`）でだけ、0件のとき #304 にコメントする。`logs`・`youtube` とは独立に動く（片方の失敗で止めない）
* コメントの文案: 「Web Analytics の直近7日（<開始>〜<終了> UTC）の訪問が0件。計測が止まっている可能性がある（#653。2026-10-19〜11-01 は CSP の connect-src が送信を止めた）。docs/notes/cloudflare.md の CSP・Web Analytics の節を見て、実際のブラウザで送信を確かめる」。末尾に run の URL
* API の失敗（権限・時間切れ）は job を失敗にする（朝の確かめ〈#506〉で気づける）。0件と失敗を混ぜない

手順

1. #653・#304 の state を確かめ、#653 に着手中のコメントを残す。`git branch -r --no-merged origin/cloudflare` の各ブランチが `.github/workflows/run-weekly.yml` の同じ job・同じ行を変えていないか、取り込みで衝突しないかを確かめる。トークンで RUM のデータセットが読めるか・アカウントの ID をどこから取るか（リポジトリの変数・トークンの API・ゾーン ID から引けるか）を、コードを書く前に作業ブランチの手動実行（下の 2 の形の最小の job か、既存の手段）で確かめる。読めない・アカウントの ID が要るのにリポジトリに無いなら、ここで止まって報告する（平野さんの手作業〈トークンの権限・変数の追加〉が要るため。ID の値はログに書かない）
2. スクリプト（`scripts/` の新しい1本）とテスト（`scripts/tests/`。0件・1件以上・API の失敗・`scheduled` の有無で、コメントするかを検査する。HTTP は模擬）を書き、`run-weekly.yml` に job を足す。docs/notes/github-actions.md「run-weekly.yml・run-monthly.yml」と「権限と Secret の渡し方」の表を直し、#304 の本文 (2) に「計測の停止は週次で検知する（#653）」の1行を足す
3. 確かめ: `python3 -m unittest discover -s scripts/tests` が通る。作業ブランチで `gh workflow run run-weekly.yml --ref work/1201-mck-wa`（`scheduled` なし）を手動実行し、足した job が直近7日の訪問数（0より大きい）を実行サマリに出し、#304 にコメントしないことを確かめる。0件のときの通知はテストの模擬で確かめ、本番の #304 には書かない。CLAUDE.md「判断・作業の原則」のとおり差分を新しい文脈のサブエージェントにレビューさせる。①〜④をすべて満たしたらマージし、#653 に結果をコメントする（#653 は閉じない。12/7 の予約の起動の結果を見てから閉じる）

止まる条件

* マージの条件（すべて満たしたときだけマージする）:
   * ① `python3 -m unittest discover -s scripts/tests` が通る（今回の変更と無関係な失敗は、原因をログに書いたうえで止まらない）
   * ② 作業ブランチの run-weekly の手動実行で、足した job が success になり、直近7日の訪問数（0より大きい）を出し、#304 にコメントしていない（`logs` の dry-run が今回の変更と無関係に落ちたときは、原因をログに書いたうえで止まらない。外の API の一時的な失敗は、足した job だけを1回再実行して success なら止まらない）
   * ③ 0件のときに #304 へコメントする道筋と、API の失敗で job が失敗する道筋を、テストの模擬で確かめた（本番の issue には書いていない）
   * ④ 変えたファイルが、新しいスクリプト・そのテスト・`.github/workflows/run-weekly.yml`・docs/notes/github-actions.md・docs/decisions/・docs/logs/ だけ（#304 の本文の1行は issue の変更でファイルではない）
* #653・#304 が Open でない、または他セッションの着手中コメントがあり、その作業が同じ論点を扱っている
* トークンで RUM が読めない、またはアカウントの ID が要るのにリポジトリに無い（手順1のとおり止まる）
* 未マージの work/ ブランチが run-weekly.yml の同じ job・同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで docs/decisions/・docs/logs/ の末尾への追記どうしが衝突したら両方を残して解き、解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MCK-45.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 77c0504c）: https://github.com/retroeater/mj-logs/tree/main/guide/77c0504c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/77c0504c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/77c0504c.md
