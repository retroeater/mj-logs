# CHAT-1218-WRT-08

- 着手日時: 2026-12-18
- 対象issue: #787（作る。閉じる）・#788（公開。本文の確かめ）
- ブランチ: work/1218-wrt-8
- 着手時HEAD: 81fe50f8d6

## 指示

【Claude作成】Claude Code 向け指示：本番の jpml/（未公開）を確かめ、#787 を閉じる
Chat-Ref: CHAT-1218-WRT-08
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-wrt-8 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1218-WRT-07 で止まった残りの手順（本番の jpml/ の確かめ）を行い、作る issue #787 を閉じる。CHAT-1218-WRT-07 の続き。

### 決定（2026-12-18、平野さん）
- 自動の再生成のコミット 7ce7d987cf の `pro/rio.tojo.29/index.html`（東城りおの YouTube の URL が新しいチャンネル `UCIZ1O39QaSc7HhXMV2iZDJA` に替わった）と `sitemap-pro.xml` の lastmod は、正しい変更としてそのまま残す（平野さんが2つのチャンネルを見て確かめた）
- #787 は、本番の jpml/ の確かめが済んだら閉じる。残りの作業は #788 の本文に移してある

### 前提（チャット側。平野さんの決定ではない）
- #788 の本文に「公開のときにすること」（暫定の作りを外す・AI 検索を足す・pro/ の欄を足す〈分けてよい〉）がある（CHAT-1218-WRT-06 で足した。要確認）

## 手順
1. CHAT-1218-WRT-07 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1218-WRT-08` を足す。上の決定を docs/decisions の分野のファイルに「2026-12-18（CHAT-1218-WRT-08）」として記録する。
2. 本番（`?v=<未使用の値>` 付き、UA に `mj-internal`）で、jpml/ のトップが noindex で空の状態（「成績は第1期の終了後に載せます。」）を出すこと、navbar・サイトマップ・`llms.txt` に jpml/ が出ていないことを確かめてログに書く。
3. #788 の本文に「公開のときにすること」があることを確かめ（無い・欠けていれば足す）、#787 に結果をコメントして閉じる（クローズの時点で残る作業は #788 にある旨を書く）。

## 止まる条件
- 本番の jpml/ が noindex でない、または navbar・サイトマップ・`llms.txt` に出ている（閉じずに止まる）
- 本番の jpml/ が開けない・空の状態のトップでない（閉じずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WRT-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6abf9083）: https://github.com/retroeater/mj-logs/tree/main/guide/6abf9083

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6abf9083/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e299f975.md
