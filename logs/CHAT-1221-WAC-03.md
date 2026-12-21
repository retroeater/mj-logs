# CHAT-1221-WAC-03

- 着手日時: 2026-12-21
- 対象issue: #304
- ブランチ: work/1221-wac
- 着手時HEAD: 9d3df94b97

## 指示

【Claude作成】Claude Code 向け指示：Web Analytics の週次の確かめで、0件なら待って問い合わせ直し、2回とも0件のときだけ #304 に書く（案1）

Chat-Ref: CHAT-1221-WAC-03

マージ: 承認済み（チャットで）。2026-12-21 に平野さんが、ほかの問いと分けて、下の「止まる条件」の機械的な条件（テスト・範囲・手動実行）を満たせばプレビューを待たずにマージしてよいと認めた（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の #372 の例外）。条件を1つでも満たさなければマージせずに止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-wac を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-12-20 の run-weekly の `webanalytics` が、Cloudflare 側の一時的な空の答えで「訪問0件」の誤報を #304 に書いた（CHAT-1221-WAC-01 の `## 報告`）。0件のときは少し待って問い合わせ直し、2回とも0件のときだけ知らせるようにする。あわせて、答えの行数をログに出し、次に起きたときの中身を分かるようにする。

### 決定（2026-12-21、平野さん）
- 直し方は CHAT-1221-WAC-01 の `## 報告`「判断が必要なこと」の案1: 0件のとき数分（例: 5分）待ってもう一度問い合わせ、2回とも0件のときだけ #304 にコメントする。答えの行数をログに出す
- マージを承認（ほかの問いと分けて聞いた単独の問いへの答え）: テストがすべて通る・変更が `scripts/check_web_analytics.py`・そのテスト・run-weekly の `timeout-minutes` に収まる・作業ブランチの run-weekly の手動実行で `webanalytics` が success になり数が出る、をすべて満たせばプレビューを待たずにマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- WAC-02 は「マージ:」の行を「承認済み（チャットで。条件つき）」と書いたため、`scripts/tests/` だけの例外と読まれて着手前に止まった。承認は #372 の例外（機械的な条件でのマージを平野さんが単独の問いで認めた）によるもので、行の書き方をこの指示で直した
- チャット側の判断: ボットの除外（`bot: 0`）は足さない（WAC-01 の報告で、除いても検知の結果が変わらないため。推奨どおり）
- チャット側の案（実物に合わせて変えてよい）: 待ち時間は 5分、問い合わせ直しは1回。2回目の時間窓は1回目と同じ窓にするか、問い合わせ直す時刻で取り直すかは実装に合わせて選び、理由をログに書く。2回目が 0 でなければ #304 には書かず、「1回目は0件・2回目は N 件」をジョブのログと実行サマリに出す
- 待ちは予約の起動（`--scheduled`）のときも手動実行のときも同じ動きにするか、手動実行では待たないかは Code の判断でよい（手動実行の確かめのために、待つ道筋をテストで確かめられること）
- 0件のときの #304 のコメントの文は今のまま（docs/notes/cloudflare.md の CSP・Web Analytics の節を見る案内）でよい。2回問い合わせたことを1行足してよい
- ジョブの作りは docs/notes/github-actions.md の `run-weekly` の `webanalytics` の項（WAC-01 の時点）。直したら、この項に「0件なら待って問い合わせ直す（CHAT-1221-WAC-03）」を足す（docs の変更は範囲に含めてよい。`docs/decisions/` も含む）

## 手順
1. 続きの記録: CHAT-1221-WAC-01 のログ（`docs/logs/CHAT-1221-WAC-01.md`）の `## 報告` の状態の末尾に ` / 続き: CHAT-1221-WAC-02` を、CHAT-1221-WAC-02 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1221-WAC-03` を足す（WAC-02 は「マージ:」の行の書き方で着手前に止まった。その指示の中身はこの指示と同じ）。#304 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`scripts/check_web_analytics.py`・そのテスト・`.github/workflows/run-weekly.yml` の `webanalytics` のジョブを読み、WAC-01 の報告の記述と食い違えば止まる
2. `scripts/check_web_analytics.py` を直す: 0件なら待って1回だけ問い合わせ直し、2回とも0件のときだけ「コメントする」と判定する。1回目・2回目それぞれの答えの行数と訪問数をログに出す（トークンの値・アカウントの ID は出さない）。テストを足す（1回目0件・2回目あり → コメントしない、2回とも0件 → コメントする、1回目あり → 問い合わせ直さない、API の失敗 → 今のとおり例外）。足したテストは、直しを外すと落ちることを確かめる。必要なら run-weekly の `webanalytics` の `timeout-minutes` を待ち時間に合わせて延ばす
3. 作業ブランチで run-weekly を手動実行し（`scheduled` は付けない）、`webanalytics` が success で数を出すことを確かめる。run の ID と各ジョブの結果を表でログに書く。そのうえで docs/notes/github-actions.md の項を直し、マージする。マージの後、#304 に結果のコメントを書く（このログの `## 報告`「結果」の項から引用。本文・状態・ラベルは変えない）

## 止まる条件
- 手順1の読んだ実物が WAC-01 の報告と食い違う、同じ論点の open issue・他セッションの着手中コメントがある
- テストが1つでも落ちる、足したテストが直しを外しても落ちない
- 範囲の外を変える必要が出た（`scripts/check_web_analytics.py`・そのテスト・run-weekly の `webanalytics` の `timeout-minutes`・`docs/` の外。`scripts/fetch_redirect_counts.py` など共有の関数を変える必要が出たときも）: マージせずに止まる
- 作業ブランチの手動実行で `webanalytics` が success にならない、または数を出さない。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない。`webanalytics` 以外のジョブの失敗は、ジョブ名とメッセージをログに書くだけで止まらない（2026-12-20 の予約の回で `youtube / regenerate / regenerate` が failure だった。この指示の対象外）
- 未マージの work/ ブランチが `scripts/check_web_analytics.py`・`.github/workflows/run-weekly.yml` の `webanalytics` のジョブを変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（失敗通知が届いたら、最終報告に「失敗通知が届くが対応不要」と書く）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-WAC-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d9c18246）: https://github.com/retroeater/mj-logs/tree/main/guide/d9c18246

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d9c18246/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md
