# CHAT-1220-WKP-76

- 着手日時: 2026-12-20
- 対象issue: #564
- ブランチ: work/1220-wkp
- 着手時HEAD: d3d8d39ca0

## 指示

【Claude作成】Claude Code 向け指示：check-assets で Worker のテストが回る回の目標を「2分の課金に収める」に改めた決定を記録する（WKP-75 の続き、記録だけ）

Chat-Ref: CHAT-1220-WKP-76

マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1220-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1220-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1220-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1220-WKP-75（判断待ち）の続き。平野さんの回答を記録し、WKP-75 の判断待ちを閉じる。コード・ワークフローは変えない。

### 決定（2026-12-20、平野さん。WKP-75 の「判断が必要なこと」への回答）
- check-assets の「1回を60秒以下（課金1分）にそろえる」目標（WKP-74・75、案3）は、Worker のテストが回る回（12/12〜19 の約12%）だけ「2分の課金に収める」に改めて終える。Worker のテストが回らない回は60秒以下のまま
- 残りの案 (1) Worker 本体（src）で normalize・latestTerm・knownNames の結果を覚えておく、は入れない（本体を変えるため）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 目標の言い回しを直すだけで、規則（手順・条件）は変えないので、マージの行は「ドキュメントのみ（規則を変えない）」にした
- 「60秒以下」の目標が書かれているのは、docs/decisions/automation.md の WKP-74・75 の節と、docs/notes/github-actions.md の check-assets の説明（WKP-74・75 で足した所）の見込み（要確認。`git grep -n "60秒" -- docs ':!docs/logs'` で数え直す）

## 手順
1. #564 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1220-WKP-75 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1220-WKP-76` を足して push する。上の grep で当たりを数え、場所をログに書く。
2. docs/decisions/automation.md に上の決定を足す。docs/notes/github-actions.md など、check-assets の目標を「全部60秒以下」と書いている所があれば、上の決定の言い回しに合わせて直す（経緯の記録〈docs/decisions の過去の節〉は変えない）。WKP-75 のログの `## 報告` の「判断が必要なこと」を「なし（回答: 目標を改めて終える。CHAT-1220-WKP-76 で記録した）」に直す。
3. cloudflare へ入れる（差分が docs だけのときのマージ前の検査の扱いは、その時点の docs/notes/branch-operations.md「マージするとき」に従う）。#564 に、案3 を終えたこと（目標を改めたこと）をコメントする。

## 止まる条件
- #564 に他セッションの着手中コメントがある
- 差分に docs/ 以外が入った
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。#564 のコメントの URL を書く
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-WKP-76.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bc23e850）: https://github.com/retroeater/mj-logs/tree/main/guide/bc23e850

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bc23e850/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bbddff26.md
