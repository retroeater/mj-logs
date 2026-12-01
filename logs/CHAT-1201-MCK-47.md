# CHAT-1201-MCK-47

- 着手日時: 2026-12-01
- 対象issue: #653・#304
- ブランチ: work/1201-mck-wa
- 着手時HEAD: ea80814da（origin/cloudflare の取り込み後 0329fe880）

## 指示

【Claude作成】Claude Code 向け指示：（CHAT-1201-MCK-45 の続き）トークンに権限を足したので、#653 の週次の訪問数の検知を作り直す Chat-Ref: CHAT-1201-MCK-47 マージ: 承認済み（チャットで）。ただし下の「止まる条件」の①〜④をすべて満たしたときだけ（1つでも外れたらマージせず止まる。条件は MCK-45 と同じで、平野さんが 2026-12-01 に認めたもの） 貼る時機: いつでも（CHAT-1201-MCK-45 を中断したセッションの続きでも、新しいセッションでもよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-mck-wa の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1201-mck-wa を続けて使う（MCK-45 のログがあり、試しの job は消してあるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで docs/decisions/・docs/logs/ の末尾への追記どうし・隣り合う行が衝突したら、両方を残して解き、解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1201-MCK-45 は `CF_ANALYTICS_TOKEN` で Web Analytics（RUM）が読めず止まった。平野さんがトークンに権限を足したので、MCK-45 の手順1の確かめからやり直し、#653 の仕組みを作る。
決定（2026-12-01、平野さん）

* MCK-45 の決定（作る・閾値は直近7日の訪問0件・通知は #304 へのコメント・①〜④を満たせばマージ）はそのまま
* トークンは新しく作らず、`CF_ANALYTICS_TOKEN` の元のトークンに「Account Analytics Read」を足す（MCK-45 の `## 経過`「2. 平野さんの手作業の案」の (a)）

前提（チャット側。平野さんの決定ではない）

* 平野さんのスクリーンショット（2026-12-01 11:15 JST、申告値）: Account API tokens の「mj Actions 転送件数の集計（読み取り専用）」の権限が「Account Analytics Read（アカウント全体）, Analytics Read（ryoei.pro）」になった。Last used は「32m ago」で、MCK-45 の確かめの run（46555399607 など）と時刻が合う（このトークンが `CF_ANALYTICS_TOKEN` だとみる根拠。要確認）。トークンの値は変わっていない見込み（Secret は入れ直していない）
* MCK-45 で分かったこと（MCK-45 のログの `## 経過`「1. トークンで RUM が読めるかの確かめ」）: アカウントの ID はトークンの `GET /accounts`（1件）で引ける。ゾーンの下（`viewer.zones`）に `rumPageloadEventsAdaptiveGroups` は無く、`viewer.accounts(filter: {accountTag})` の下にある。`vars.CF_ZONE_ID` は run-weekly の job で空
* 作る形・コメントの文案・API の失敗の扱いは、MCK-45 の指示文の「前提」のとおり（MCK-45 のログの `## 指示`）
* docs/notes/redirects.md「トークン」の「ゾーン ryoei.pro だけ」と docs/notes/cloudflare.md の API トークンの表は、今回の権限の追加で古くなる。この指示では直さない（④の範囲の外。チャット側が別の指示で直す）。気づいた古い記述はログの「判断が必要なこと」ではなく `## 経過` に書くだけでよい

手順

1. MCK-45 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1201-MCK-47` を足す。#653 に着手中のコメントを残す。MCK-45 の手順1と同じ形（一時の job とスクリプトで作業ブランチを手動実行し、ID の値は出さない）で、`rumPageloadEventsAdaptiveGroups` の直近7日の訪問数が読めるかを確かめる。確かめた後、一時の job とスクリプトは消す。まだ読めなければ止まる（エラーの文面をログに書く）
2. MCK-45 の手順2のとおり、スクリプト・テストを書き、`run-weekly.yml` に job を足し、docs/notes/github-actions.md を直し、#304 の本文 (2) に1行足す
3. MCK-45 の手順3のとおり確かめ、レビューさせ、①〜④をすべて満たしたらマージし、#653 に結果をコメントする（#653 は閉じない。12/7 の予約の起動の結果を見てから閉じる）

止まる条件

* マージの条件（すべて満たしたときだけマージする）:
   * ① `python3 -m unittest discover -s scripts/tests` が通る（今回の変更と無関係な失敗は、原因をログに書いたうえで止まらない）
   * ② 作業ブランチの run-weekly の手動実行で、足した job が success になり、直近7日の訪問数（0より大きい）を出し、#304 にコメントしていない（`logs` の dry-run が今回の変更と無関係に落ちたときは、原因をログに書いたうえで止まらない。外の API の一時的な失敗は、足した job だけを1回再実行して success なら止まらない）
   * ③ 0件のときに #304 へコメントする道筋と、API の失敗で job が失敗する道筋を、テストの模擬で確かめた（本番の issue には書いていない）
   * ④ 変えたファイルが、新しいスクリプト・そのテスト・`.github/workflows/run-weekly.yml`・docs/notes/github-actions.md・docs/decisions/・docs/logs/ だけ（#304 の本文の1行は issue の変更でファイルではない）
* 権限を足した後も RUM が読めない（手順1のとおり止まる）
* #653・#304 が Open でない、または他セッションの着手中コメントがあり、その作業が同じ論点を扱っている
* 未マージの work/ ブランチが run-weekly.yml の同じ job・同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MCK-47.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 267606c8）: https://github.com/retroeater/mj-logs/tree/main/guide/267606c8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/77c0504c.md
