# CHAT-1208-GDV-03

- 着手日時: 2026-12-08
- 対象issue: #492
- ブランチ: work/1208-gdv-order
- 着手時HEAD: 0e6837fdd4

## 指示

【Claude作成】Claude Code 向け指示：CLAUDE.md「作業ログ」のログ先行 push の括弧を、共通手順の順（作業ブランチの用意 → ログの push）に合わせて直す
Chat-Ref: CHAT-1208-GDV-03
マージ: 承認済み（チャットで）
貼る時機: CHAT-1208-GDV-02 のマージの後（0章で、origin/cloudflare の CLAUDE.md が GDV-01 の整理後の形〈22,672 バイト前後、「4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）の上限と警告域」の行がある〉になっていることを確かめ、なっていなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv-order の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-gdv-order を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-GDV-01 が「文書どうしの食い違い」として残した1点を直す。CLAUDE.md「作業ログ」は「ログの push が済むまで他の作業（読み込み・計測・編集・ブランチ操作）を始めない」と書くが、雛形の共通手順は「識別子確認 → work/<識別子> を用意 → ログ先行push」の順で、実際もこの順で動いている（作業ブランチが無いとログを push できない）。規則（ログを最初に push する）は変えず、括弧の書き方だけを実際の順に合わせる。

### 決定（2026-12-08、平野さん）
- CLAUDE.md「作業ログ」のログ先行 push の項の括弧を、共通手順の順に合わせて直す（案A。今のまま残す案B は採らない）
- マージは条件つきで承認する。条件: 差分が CLAUDE.md のその1項と docs/decisions・docs/logs だけ／check-assets.yml の check-run が success で警告なし／`python3 -m unittest discover -s scripts/tests` が通る。1つでも外れたらマージせずに止まる

### 前提（チャット側。平野さんの決定ではない）
- 直す箇所（GDV-01 の整理後の CLAUDE.md「作業ログ」の2つ目の箇条）: 「…単独でコミットしてpushし、それが済むまで他の作業（読み込み・計測・編集・ブランチ操作）を始めない（issueの着手コメントだけは同時でよい）。」
- 文面の案（チャット側の案。趣旨が同じなら実物に合わせて変えてよい）: 「…それが済むまで他の作業（読み込み・計測・編集。作業ブランチの用意は除く）を始めない（issueの着手コメントだけは同時でよい）。」
- チャット側が work/1208-gdv（c4c8667）の CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md を grep した限りでは、「ブランチ操作…を始めない」と書くのは CLAUDE.md の上の1か所だけ（要確認）。雛形の共通手順の順は今のまま正しい
- 規則を足す指示ではないが、ガイド文の規則の書き方を変えるので表を付ける:

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | CLAUDE.md は「ログの push が済むまでブランチ操作を始めない」と書くが、ログの push には作業ブランチが要り、共通手順も実際の動きも「ブランチの用意 → ログの push」の順。整理のたびに食い違いとして報告される | ガイド文（CLAUDE.md の既存の項の括弧の直し） | 計算的センサー: 着手の順は hook・テストで見分けられない。推論的センサー: 受け手はすでに共通手順の順で正しく動いており、足す検査は無い。原因は文の書き方だけなので、既存の項を置き換える（行は足さない） |

- 範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/decisions/・docs/logs/

## 手順
1. 同じ論点（ログの先行 push の順・作業ブランチの用意との前後）の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#492 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. 範囲の中で同じ規則を書いている箇所を grep で洗い出し（経過に一覧を書く）、CLAUDE.md の上の括弧を直す。ほかにも同じ食い違いの記述があれば同じ趣旨で直す。`wc -c CLAUDE.md` の前後を経過に書く。
3. 決定の条件を確かめ、全部通ったら cloudflare へマージする。#492 に完了のコメントを書く（#492 は閉じない）。

## 止まる条件
- 0章の確認が一致しない、「貼る時機」の前提が満たされていない、同じ論点の issue がある、#492 にほかのセッションの着手中のコメントがある
- 決定の条件が1つでも外れた（マージせずに止まる）
- 直すのに、規則の意味（ログを最初に push する・着手コメントは同時でよい）を変える必要がある
- 範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告に書き、範囲の内の直しはマージしてよい
- 未マージの work/ ブランチが CLAUDE.md「作業ログ」の同じ項を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-gdv-order
- ログ: https://github.com/retroeater/mj/blob/work/1208-gdv-order/docs/logs/CHAT-1208-GDV-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-gdv-order
- 確認用URL: なし
- マージ: 未
- issue: #492
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6ece9437）: https://github.com/retroeater/mj-logs/tree/main/guide/6ece9437

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ece9437/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ece9437/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ece9437/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ece9437/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ece9437/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6ece9437/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md
