# CHAT-1221-SNU-24

- 着手日時: 2026-12-21
- 対象issue: #754
- ブランチ: work/1221-snu-rec
- 着手時HEAD: 438c42f88f

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1221-SNU-22 の続き。#754 の案2 の結果の記録（run の番号を直す）・sns-book.md の注意1行・#754 へのコメント・マージ

Chat-Ref: CHAT-1221-SNU-24

マージ: 承認済み（チャットで）

貼る時機: CHAT-1221-SNU-22 の判断待ちの後（同じセッションに貼ってよい。CHAT-1221-SNU-23 のセッションには貼らない）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snu-rec の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snu-rec を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1221-SNU-22 で止めた残り（結果の記録・docs/notes/sns-book.md の行の置き換え・#754 へのコメント）を、SNU-22 が実物で確かめた事実に合わせて行い、cloudflare へマージする。変わるのは docs/notes・docs/decisions・docs/logs だけ（コード・生成物・シート・ワークフローは変えない。ワークフローは動かさない）。

### 決定（2026-12-21、平野さん）
- SNU-22 の判断待ちに答えて、続ける
- docs/notes/sns-book.md の「【3】の X画像URL のセルを消すと取り直す」の行に、注意を足す（A）。文面の案: 「セルを消してから取り直すまでの間にほかの再生成が走ると、その間は写真の無い形が本番に出る。消したらすぐに update-sns-book を手動で起動する（mode: update・dry_run なし）」
- この指示は、テストとガイド文書の大きさの検査が通れば、そのまま cloudflare へマージしてよい（チャットで「よい」）
- （既に記録済み）案2 の残り 24 人も取り直す・足りない 26 人はこのままにする: docs/decisions/saikyo.md「2026-12-21（CHAT-1221-SNU-22、#754）」の節

### 前提（チャット側。平野さんの決定ではない）
- 事実は CHAT-1221-SNU-22 のログの「手順1」「前提との食い違い1・2」の節のとおり（run-daily #90 で2人、update-sns-book #90〈08:57、mode: update・dry_run なし〉で 24 人。26 人とも前と同じ URL。#91〜#93 は mode: metrics。CHAT-1221-PRP-196 の push の再生成 e1e72e0f5a が、セルの空いている間に 24 人の写真を頭の1字にし、7d0ebe919d が戻した。差し引きは差なし。本番では約4分半、写真が頭の1字だった見込み）。実物と照らし、食い違えば止まる
- SNU-22 の指示文の「前提」にチャット側が書いた「#91〜#93 の3回」「全ページの再生成は起きない見込み」は誤りだった（チャット側が status.md の一部だけを読んで書いた）。記録には実物の値だけを書く
- 知見 → 選んだ層 → 理由（#492）:

| 知見 | 選んだ層 | 理由 | 足す文（案） |
|---|---|---|---|
| 【3】のセルを消した後、取り直す前に別の系列の push で全ページの再生成が走り、24 人の写真が約4分半、本番で頭の1字になった（CHAT-1221-SNU-22） | ガイド文（docs/notes/sns-book.md の、セルを消すと取り直す行） | 平野さんの手作業の順の注意で、テスト・hook では防げない（再生成はほかの系列の push で起きる）。置き場は、その手作業を書いた行のそば | 上の「決定」の注意の文 |

- 記録の案（文面は実物の節の書き方にそろえてよい）:
  - docs/decisions/saikyo.md: SNU-22 が入れた「2026-12-21（CHAT-1221-SNU-22、#754）」の節に、結果（上の事実。run は #90）を足す。「結果の記録は未了」の文は消す。2026-12-20 の「2人で試してから残りを行う」は済んだと分かるようにする。実寸の測り直しは、URL が全員前と同じなので行わない（チャット側の判断）と書く
  - docs/notes/sns-book.md: SNU-21 で足した行の「2人で試し中。実行での確かめは CHAT-1220-SNU-21 の時点で未了」を、「2026-12-21 に毎朝の運行と手動の更新で確かめた（#754、CHAT-1221-SNU-22）。今のアイコンを替えていない人は前と同じ URL に戻る」の形に置き換え、上の注意を足す
- #754 へのコメントの案: 案2 の結果（26 人とも同じ URL で、写真の大きさは変わらない）、セルの空いた約4分半に写真が頭の1字になったこと（差し引きは元どおり）、平野さんの決定（このままにする）、SNU の系列からは #754 の残りの作業は無いこと（閉じるかは SRV の系列と平野さんが決める）。26 人の名前は CHAT-1219-SNU-18 のログの C の表の順で書いてよい

## 手順
1. CHAT-1221-SNU-22 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1221-SNU-24` を足す。#754 に他セッションの着手中のコメントが無いかを確かめる。docs/decisions/saikyo.md の SNU-22 の節と docs/notes/sns-book.md の行の今の内容を読む
2. 上の案で記録を足し・置き換える（増えた bytes を文書ごとに測る）。#754 にコメントする（本文・状態・ラベルは変えない）
3. テスト（Python・JS）とガイド文書の大きさの検査を通し、cloudflare へマージする。足した・置き換えた文とコメントの本文をログに引用する

## 止まる条件
- 貼る時機・着手前の確認で食い違いがある、#754 に他セッションの着手中コメントがある
- SNU-22 のログの事実と、docs/decisions/saikyo.md の SNU-22 の節・docs/notes/sns-book.md の今の内容が食い違い、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい）
- 未マージの work/ ブランチが docs/decisions/saikyo.md・docs/notes/sns-book.md の同じ節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる
- テストが通らない、ガイド文書の大きさの検査が警告・失敗になる、変わるファイルが docs/notes・docs/decisions・docs/logs のほかに出た
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNU-24.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97b7eca0）: https://github.com/retroeater/mj-logs/tree/main/guide/97b7eca0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/97b7eca0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/619e9013.md
