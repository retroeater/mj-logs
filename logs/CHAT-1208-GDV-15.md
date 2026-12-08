# CHAT-1208-GDV-15

- 着手日時: 2026-12-08
- 対象issue: #492
- ブランチ: work/1208-gdv-comment
- 着手時HEAD: 8835cac052（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：check-assets.yml の純増の検知のコメントを、置き換えた後の文書の冒頭の文に合わせて直す（コメント1行だけ）
Chat-Ref: CHAT-1208-GDV-15
マージ: 承認済み（チャットで。条件つき。2026-12-08、平野さん。条件は「止まる条件」の「マージの条件」の4つで、1つでも満たさなければマージせずに止まる）
貼る時機: CHAT-1208-GDV-13 の完了または判断待ちの後（0章で、#492 に CHAT-1208-GDV-13 の控えのコメントがあることを確かめ、無ければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-gdv-comment の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-gdv-comment を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
`.github/workflows/check-assets.yml` の「chat-side-operations.md の純増を確認」のコメントが、置き換える前の文（「純増したら同じ量を docs/notes/ へ移す」）を引いている。docs/notes/chat-side-operations.md の冒頭の文は CHAT-1208-GDV-12 で検査の形に置き換えたので、コメントを今の文に合わせる。検査の条件・しきい値・ほかの行は変えない。

### 決定（2026-12-08、平野さん）
- check-assets.yml のコメントの直しを、次にこのワークフローを変える指示を待たずに今すぐ片付ける（CHAT-1208-GDV-13 の「次に check-assets.yml を変える指示で一緒に直す」を置き換える）
- この指示のマージは、「マージの条件」の4つを満たすことを条件に承認した（単独で聞いた）

### 前提（チャット側。平野さんの決定ではない）
- 実物（origin/cloudflare、チャット側が読んだ。着手時に確かめ直す）:
  - check-assets.yml のコメント: 「# chat-side-operations.md の純増を検知する(#492)。整理しても規則の追記で2日で戻るため、」の次の行が「# 文書の冒頭の「純増したら同じ量を docs/notes/ へ移す」を機械で確かめる。」
  - docs/notes/chat-side-operations.md の冒頭の今の文: 「**`check-assets.yml` の純増の検知が警告したら（比較元より大きく、かつ検知のしきい値を超えたとき。値の正は `check-assets.yml`）、足した分と同じ量を docs/notes/ の各文書へ移す**（#492）。」
- 直す文面の案（1行。文面は前後のコメントの書き方に合わせてよい。趣旨は「文書の冒頭の文が指す警告を、この手順が出す」）: 「# 文書の冒頭の「純増の検知が警告したら、足した分と同じ量を docs/notes/ へ移す」の警告を出す。」
- 同じ手順の中の `echo "::warning::…足した分と同じ量を docs/notes/ へ移すこと(#492)。"` は今の文と食い違わないので変えない（コメントでない行は1行も変えない）
- 未マージの work/1205-top・work/1208-lvp が check-assets.yml の別の箇所（公開対象の検査の行とコメント）を変えている（CHAT-1208-GDV-13 のログの経過。着手時に確かめ直す）。純増の検知のコメントと重ならなければ止まらない
- ワークフローの変更なので、CLAUDE.md「ブランチ運用」の `.github/workflows/` の項と `.claude/rules/workflows.md` のとおり進める（着手時に読む。マージ前に作業ブランチで確かめる）。CLAUDE.md「判断・作業の原則」のとおり、最終報告の前に新しい文脈のサブエージェントに差分をレビューさせる
- 変える範囲は `.github/workflows/check-assets.yml` のコメントの行・docs/decisions/・docs/logs/ だけ（ガイド文・docs/notes/ は変えない。docs/notes/github-actions.md の check-assets.yml の行は検知の形で書いてあり、直す必要は無い見込み）

## 手順
1. #492 にほかのセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。`.claude/rules/workflows.md` と docs/notes/github-actions.md「ワークフローを変更したとき」を読む。check-assets.yml のコメントと chat-side-operations.md の冒頭が前提のとおりかを確かめ、食い違えば止まる。`git grep -n '純増したら' -- .github scripts .claude` で、同じ古い引用がほかに無いかを確かめて経過に書く（あれば直さずに報告に書く）。
2. コメントの1行を直す。`git diff` を経過に引用し、変わった行がコメントの行だけであることを確かめる。作業ブランチへ push し、check-assets の run（push による run と、決まりのとおりの手動実行）の結果と、純増の検知の手順の出力の行を経過に書く。サブエージェントのレビューを受け、結果を docs/notes/self-review.md の書き方で経過に書く。
3. マージの条件を確かめてマージする。#492 に「check-assets.yml のコメントを直した（CHAT-1208-GDV-13 の控えは済み）」とコメントする（#492 は閉じない）。

## 止まる条件
- 0章の確認が一致しない、「貼る時機」の前提が満たされていない
- #492 にほかのセッションの着手中のコメントがある
- check-assets.yml のコメントか chat-side-operations.md の冒頭が前提と食い違う
- マージの条件（1つでも満たさなければ、マージせずに判断待ちで止まる）:
  - 差分が `.github/workflows/check-assets.yml` のコメントの行と docs/decisions/・docs/logs/ だけである（コメントでない行が1行も変わっていない）
  - 作業ブランチでの check-assets の run が成功し、純増の検知の手順の出力が変更の前と同じ形である（手動実行ができなければ、マージせずに報告して判断を仰ぐ）
  - サブエージェントのレビューで、直すべき指摘が残っていない
  - 未マージの work/ ブランチ（work/1205-top・work/1208-lvp を含む）が変えている check-assets.yml の行と重なっていない、かつ origin/cloudflare の取り込みで衝突しない
- 範囲の外（スクリプト・hook・ガイド文）の食い違いは直さずに報告か issue に書く
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-GDV-15.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8835cac0）: https://github.com/retroeater/mj-logs/tree/main/guide/8835cac0

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8835cac0/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
