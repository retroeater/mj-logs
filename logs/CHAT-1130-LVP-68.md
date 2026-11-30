# CHAT-1130-LVP-68

- 着手日時: 2026-11-30
- 対象issue: #354
- ブランチ: work/1130-lvp-354
- 着手時HEAD: e8709d3ce

## 指示

【Claude作成】Claude Code 向け指示：#354（他団体の選手の所属団体の表示）を無期保留にした決定を記録する
Chat-Ref: CHAT-1130-LVP-68
マージ: ドキュメントのみ（docs/decisions とログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1130-LVP-67 と並行でよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-lvp-354 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1130-lvp-354 を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-lvp-354 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
/live の告知の後に回していた #354（他団体の選手の所属団体の表示）を、平野さんが無期保留にした。決定と理由を issue と docs/decisions/live.md に記録する。

### 決定（2026-11-30、平野さん）
- #354 は**無期保留**にする
- 理由: 各団体の所属の有無を明確に判定する手段が無い。他団体の名簿に所属者が全員載っていること、退会したら遅滞なく名簿から消されていることを確かめられない

### 前提（チャット側。平野さんの決定ではない）
- #354 は閉じずに open のまま「保留」の扱いにする（無期保留は再開の余地を残す、と読んだ）。保留の印（ラベル・本文の状況の行）の付け方は、リポジトリの今の決まり（docs/notes/ の issue の扱い、ほかの保留の issue の形）に合わせる。決まりが「無期保留は閉じる」なら、閉じずに止まる条件に当たる
- 2026-11-23 の控え: 着手するとしても告知の後。WRPM 所属の確認先は https://worldriichi.pro/pro-players （このとき候補に挙がっていた名簿の1つ）
- CHAT-1130-LVP-67（work/1130-lvp-url）が並行で動いている。LVP-67 は docs/decisions/live.md を変えない見込みだが、取り込みで衝突したら「両方を残す」で解く

## 手順
1. #354 の本文・コメントと、docs/decisions/live.md の #354 の記述（2026-11-23・2026-11-28 の「告知の後に回す」など）を読む。docs/decisions/live.md に上の決定と理由を足す（前の「告知の後に回す」を置き換える形で、追記先の今の内容に合わせる）
2. #354 に決定と理由をコメントし、本文の状況の行・ラベルを保留の形にする（前提のとおり）
3. テストと check-assets.yml を通し、cloudflare へマージする

## 止まる条件
- リポジトリの決まりが「無期保留の issue は閉じる」で、上の前提（open のまま）と食い違う（閉じずに止まる）
- docs/decisions/live.md の追記先が上の決定と矛盾していて、どちらが正か判断が要る
- 未マージの work/ ブランチが docs/decisions/live.md の同じ節を変えていて、取り込みで衝突し、解き方に判断が要る（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる）
- テスト・check-assets.yml が落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-LVP-68.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。work/1130-lvp-354 はリモートに無く、origin/cloudflare から作った。並行の CHAT-1130-LVP-67 は着手の時点で cloudflare にマージ済み。未マージの work/ で docs/decisions/live.md を変えるブランチなし。冒頭の雛形の行の欠けなし

### 手順1: #354 と決定の記録

- #354: open、ラベル「状況: 保留」「分野: UI/UX」「対象: video_live」。本文の「現状（2026-11-16 更新）」は「保留のまま」。コメントは 2026-09-19（前提）、2026-11-16（保留のまま）、2026-11-23（当面は保留・着手するとしても告知の後・WRPM の確かめ先）、2026-11-28（/live の告知の後に回す）
- docs/decisions/live.md の #354 の記述: 2026-11-16（LVP-26「保留のまま」）、2026-11-23（LVP-35）、2026-11-28（LVP-52）。今回の決定と矛盾するものは無い（どれも保留・後に回すで、無期保留はその延長）
- 書き方: docs/decisions/README.md の決まりは「前の決定を消さずに行末に『→ 置き換え: 日付（Chat-Ref）』を付け、新しい決定の側に何を置き換えたかを書く」。指示の「置き換える形」をこの決まりで行った: 2026-11-23 の行に「→ 置き換え」、2026-11-28 の行（#690 と #354 の2つを書いた行）に「→ #354 の分は置き換え」を付け、LVP-68 の節を足した

### 手順2: #354

- 保留の扱いの決まり: docs/handover.md「タスク管理」のラベルは「状況:」（対応中・保留・待ち）。無期保留を閉じる決まりは見当たらない（止まる条件に当たらない）。#354 はもともと「状況: 保留」なので、ラベルはそのまま。閉じない
- 本文の「現状」の行を「現状（2026-11-30 更新）: 無期保留（閉じずに「状況: 保留」のまま）」と理由に直した（2026-11-16 の数は、時点を書いて残した）
- 決定と理由をコメントした

## 報告

- 状態: 完了
- ブランチ: work/1130-lvp-354
- ログ: https://github.com/retroeater/mj/blob/work/1130-lvp-354/docs/logs/CHAT-1130-LVP-68.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-lvp-354
- 確認用URL: なし（文書と issue だけ）
- マージ: 済み（docs/decisions とログだけ。結果は最終報告の SHA）
- issue: #354（無期保留。open のまま「状況: 保留」、本文の現状の行とコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 47f7c6f5）: https://github.com/retroeater/mj-logs/tree/main/guide/47f7c6f5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d5676a12.md
