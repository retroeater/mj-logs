# CHAT-1223-PFM-11

- 着手日時: 2026-12-23
- 対象issue: #262・#798・#304
- ブランチ: work/1223-pfm-vitals
- 着手時HEAD: bd45dff601

## 指示

【Claude作成】Claude Code 向け指示：表示速度の実測値（Core Web Vitals）を API で毎月記録する（#262、#798 の案18）

Chat-Ref: CHAT-1223-PFM-11

マージ: 条件つき承認

貼る時機: いつでも（最初の自動の記録を 2027-01-01 の run-monthly に乗せるため、2026-12-31 までに済むとよい）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm-vitals を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm-vitals の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-pfm-vitals を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Cloudflare Web Analytics の Core Web Vitals を毎月人の手で画面から写しているのをやめ、API で取って自動で記録する。速度の直しの前後を実測で比べられるようにする。

### 決定（2026-12-23、平野さん）
- #798 の案18（実測値の記録、#262）は PFM の系列で作る。毎月の値を API で取り、#304 に自動で書く。CFU の案5（docs/decisions/cloudflare.md の CHAT-1223-CFU-01 の節。同じ中身）は PFM が引き受ける

### 前提（チャット側。平野さんの決定ではない）
- 「API での自動取得の調査は3か月分たまってから」（docs/decisions/operations.md の #262 の行、2026-10-10）の3回分は、#304 の「2026-10 実施」「2026-11 実施」「2026-12 実施」のコメントにある
- 突き合わせる値（#304 の「2026-12 実施」。2026-12-01 の午前に画面で読んだ30日の値）: LCP p50 268ms・p75 484ms・p90 797ms、良好 100%。INP 良好 100%。CLS 良好 97%・改善が必要 3%。画面で選んだ期間の正確な始まりと終わり・絞り込みは記録に無い
- Cloudflare の公式の文書では、`rumWebVitalsEventsAdaptiveGroups` というデータがあり、P25〜P999 の値はマイクロ秒で、負の値は「取れない」の意味。良好・改善が必要・不良の件数が取れるかは未確認（要確認）
- 既にある似た仕組み: `scripts/fetch_ai_referrals.py`（Web Analytics の別のデータを同じ Secret `CF_ANALYTICS_TOKEN` で読み、CSV とコメントにする。月次の `fetch-redirect-counts.yml` の段）と `scripts/check_web_analytics.py`
- チャット側の判断: 新しいワークフロー・Secret・権限は足さず、今の月次の仕組みに段を足す。CSV は `docs/ai-referrals/` と同じ考えで1か月1ファイル。ページは、選手の個別ページや対局のページを1枚ずつでなく種類ごとにまとめた行と、計測の多い上位のページの行の両方を出す

## 手順
1. 確かめる: `CF_ANALYTICS_TOKEN` で上のデータを読めるか、使える項目（LCP・INP・CLS の分位、良好などの割合、ページ・端末の区分、件数、抜き取りの割合、さかのぼれる期間）を実物で確かめる。2026-11-01〜12-01 の付近で 12月の画面の値と突き合わせ、使った期間・絞り込みと差を表でログに書く。読むだけの問い合わせは、作業ブランチでのワークフローの手動実行（書き込みなし）で行ってよい。
2. 作る:
   - 毎月、前月の暦月について、全体・端末別（スマホ・PC）・ページの種類別・上位のページ別の値を取り、CSV に残し、#304 に1つのコメントで書く。コメントには前の月の値を並べ、件数が少なく値が当てにならない行はそう分かるようにする
   - 取れなかったときに 0 や空の値を記録しない。この段が失敗しても、同じワークフローのほかの段（転送・AI からの流入）のコミットとコメントを止めない
   - さかのぼれる月（2026-10・11。欠けのある期間は注を付ける）は CSV だけを作って入れる
   - 文書: docs/notes/github-actions.md の該当の節に、数えるもの・期間・失敗したときのやり直し方を書く。ガイド文の規則は変えない
3. 確かめる・入れる:
   - テストを足し（応答の読み取り・負の値と欠け・単位の換算・ページの種類分け・失敗したときの動き）、全件を流す。作業ブランチでワークフローを dry_run で手動実行し、コメントの本文と CSV をログに引用する。自己レビューを受ける
   - 条件を満たせばマージする。#262 に結果をコメントする（閉じない。2027-01-01 の最初の自動の記録を見てから閉じる）。#798 の表の案18 を直して結果をコメントする
   - #304 に、項目 (2) の手での記録が 2027-01 の回から要らなくなる見込みと、本文の直しを MCK の系列に頼む旨をコメントする（#304 の本文は変えない）

## 止まる条件
- トークンの権限が足りない・データや分位が取れない: 何も作らずに、足りないものと平野さんの操作の手順を報告して止まる（権限は変えない）
- LCP の p75 が、期間と絞り込みを変えて試しても 12月の画面の値と 15% を超えて違い、理由を説明できない: 作らずに報告して止まる
- 新しいワークフロー・Secret・権限・外部のパッケージが要る
- 未マージの work/ ブランチが `fetch-redirect-counts.yml`・`run-monthly.yml` の同じ段、または `scripts/fetch_ai_referrals.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- ワークフローの手動実行が、一時的な接続の失敗で落ちたときは、失敗したジョブだけを1回再実行して success なら止まらない
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告に、2026-10・11 の値と 12月の途中までの値の要点（全体の LCP・INP・CLS）を入れる
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/78274806.md
