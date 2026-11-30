# CHAT-1130-LVP-67

- 着手日時: 2026-11-30
- 対象issue: #362
- ブランチ: work/1130-lvp-url
- 着手時HEAD: 765db9682

## 指示

【Claude作成】Claude Code 向け指示：/live の告知の投稿の URL を記録に書き足し、#362 の ACF-56 のコメントにある作業ログ3件の状態を確かめる
Chat-Ref: CHAT-1130-LVP-67
マージ: ドキュメントのみ（docs とログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1130-LVP-66 と並行でよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-url の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1130-lvp-url を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-lvp-url origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1130-LVP-65 で「（未記入）」にした告知の投稿の URL を書き足す。あわせて、LVP-65 の「判断が必要なこと」にあった、#362 の ACF-56 のコメントの作業ログ3件（CHAT-1116-LVP-21・22・27）の状態を確かめる。

### 決定（2026-11-30、平野さん）
- 告知の投稿の URL は https://x.com/retroeater/status/2127326788301009143 （2026-11-30 18:00 の予約投稿）

### 前提（チャット側。平野さんの決定ではない）
- 書き足す場所は LVP-65 の報告のとおり: docs/notes/page-announcement.md の投稿文の実例と実例の表、docs/notes/live-page-design.md「5. 告知動画」、#362 の閉じるコメント（コメントは編集せず、URL を書いた新しいコメントを足す。#362 は閉じたまま）
- 作業ログ3件は、ログの「## 報告」の状態と、論点が済んだか（LVP-22 の `ydBC-iDWLeM`、LVP-27 の未登録の名前21名・`F4P_rk_yy2I` など）を、今の生成物・コード・docs で確かめる。済んでいると根拠つきで言えるものだけ、作業ログの規則（CLAUDE.md「作業ログ」節）に沿って状態を直す。済んでいないもの・分からないものは直さず、表にして「判断が必要なこと」に挙げる（新しい issue は立てない）
- CHAT-1130-LVP-66（work/1130-lvp-thumb）が並行で動いている。LVP-66 は docs/notes/live-page-design.md と docs/decisions/live.md も直すので、取り込みの衝突に注意する

## 手順
1. 投稿の URL を前提の3か所に書き足す（「（未記入）」を置き換える）。#362 に URL を書いたコメントを足す
2. #362 の ACF-56 のコメントを読み、作業ログ3件の状態と論点が済んだかを確かめて表（ログ・今の状態・論点・済んだかの根拠・直したか）にし、ログの `## 経過` に書く。済んだと言えるものだけ状態を直す
3. テストと check-assets.yml を通し、cloudflare へマージする

## 止まる条件
- 未マージの work/ ブランチ（work/1130-lvp-thumb を含む）が page-announcement.md・live-page-design.md の同じ行を変えていて、取り込みで衝突し、解き方に判断が要る（「両方を残す」で解けるなら解いて進めてよい）
- 作業ログの状態を直すことが、ログの規則で許されているか分からない
- テスト・check-assets.yml が落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-67.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 765db968）: https://github.com/retroeater/mj-logs/tree/main/guide/765db968

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/765db968/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/765db968/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/765db968/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/765db968/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/765db968/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/765db968/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d5676a12.md
