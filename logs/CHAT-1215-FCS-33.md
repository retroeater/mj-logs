# CHAT-1215-FCS-33

- 着手日時: 2026-12-15（JST）
- 対象issue: #376・#758
- ブランチ: work/1215-fcs-close

## 指示

【Claude作成】Claude Code 向け指示：#376（昇降級予測の開発）・#758（公開）を閉じ、残りの作業を新しい issue に移す（docs だけ）
Chat-Ref: CHAT-1215-FCS-33
マージ: ドキュメントのみ（docs/decisions・docs/handover.md の issue の表・ログ。規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-close を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
昇降級予測（houou/forecast/）は 2026-12-15 に公開し、告知・直しも済んだ。開発の issue #376 と公開の issue #758 を閉じる。両方に残る作業は、新しい運用の issue に移してから閉じる。

### 決定（2026-12-15、平野さん）
- #376・#758 を閉じる作業に着手する

### 前提（チャット側。平野さんの決定ではない）
- 残る作業の見込み（確かめて、ほかにもあれば足す）:
  1. `import-houou-ampai.yml` を cloudflare で初めて手動実行して確かめる（第43期後期 第5節の取り込み、2027-01-14 の予定。カレンダー「ryoei.pro」に予定あり）。以後の節・期の取り込みの運用
  2. Search Console で houou/forecast/ のインデックス登録を確かめる（2026-12-22 の予定。カレンダーに予定あり）
  3. 女流桜花の昇降級予測の公開（バックテスト済み。来期に公開。A の決定戦の最終節の扱いが要る）
  4. 「canonical は既定で出さない（#113）」の古い記述の整理（`static-generation.md`・`title-pages.md`・`video-wayhome.md` など。CHAT-1215-FCS-22 の前提で別の指示にすると書いた）
  5. FCS-25〜27 の評価の文書（`docs/notes/houou-forecast-eval.md`）は済み。外に出すのは聞かれたときだけ（決定済み、残りではない）
- 移し先: 1・2・3 を「昇降級予測の運用（取り込み・女流桜花・確かめ）」のような運用の issue にまとめて起票する案。4 はサイト全体の文書整理なので、同じ論点の issue（canonical・#113 など）が開いていればそこへのコメント、無ければ別に起票する案。起票の前に、同じ論点の issue をクローズ済みとコメントまで含めて確かめる（docs/notes/chat-routines.md の起票の確かめ）
- #376・#758 の番号を指す docs（handover.md の表・docs/notes・docs/decisions の「残り」など）を検索し、受け皿として指されていれば新しい issue に付け替える（付け替えた場所を報告に書く）。過去の決定の記録は書き換えない
- ラベルは #376・#758 と同じ分野・対象のものを使う（新しいラベルは作らない）

## 手順
1. #376・#758 の本文とコメント、CHAT-1211-FCS-12〜CHAT-1215-FCS-32 のログの「判断が必要なこと」「未確認の項目」を読み、残る作業を一覧にしてログに書く。同じ論点の issue を確かめる
2. 運用の issue を起票し（本文に残る作業・経緯・#376・#758 へのリンク・カレンダーの予定の日付）、4 の受け皿を決める。#376・#758 に、残りを移した先と閉じる理由をコメントして閉じる
3. docs の #376・#758 を指す箇所を付け替え、docs/decisions/houou.md にこの指示の決定の節を足す。テストと公開対象の検査（check）を回し、ブランチの差が docs だけであることを確かめて cloudflare にマージする

## 止まる条件
- #376・#758 のどちらかが既に閉じている、または他のセッションの着手中のコメントがある
- 残る作業に、移し先が決められないもの（平野さんの判断が要るもの）がある（起票・クローズの前に止まり、一覧を書く）
- 同じ論点の開いた issue があり、新しく起票するかそこへ寄せるかの判断が要る
- ブランチの差が docs/ のほかに及ぶ
- テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（起票した issue の番号・URL、閉じた issue、付け替えた docs の場所を書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-33.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0dc2026c）: https://github.com/retroeater/mj-logs/tree/main/guide/0dc2026c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0dc2026c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dc2bd9f7.md
