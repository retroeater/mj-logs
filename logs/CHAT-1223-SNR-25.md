# CHAT-1223-SNR-25

- 着手日時: 2026-12-23
- 対象issue: #792・#797
- ブランチ: work/1223-snr
- 着手時HEAD: 43ce22ebfd（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：X の数値を書いた後に /pro/sns/ のページを自動で作り直す（update-sns-book.yml の mode metrics、#792・#797）

Chat-Ref: CHAT-1223-SNR-25

マージ: 承認済み（チャットで）。下の「決定」のマージの条件 (1)〜(5) をすべて満たしたときだけ。1つでも満たさなければマージせずに判断待ちで止まる

貼る時機: いつでも（2027-01-01 02:00 JST の月次より前にマージまで済ませる）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-snr を origin/cloudflare の最新から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
月次の取得と、本人から削除を求められたときの sync の後に、`/pro/sns/` の9ページを自動で作り直し、シートとページの値がずれないようにする。

### 決定（2026-12-23、平野さん）
- 月次で X の数値を取った後と、削除を求められたときの処理の後に、`/pro/sns/` のページだけを自動で作り直す
- マージの条件: (1) テストがすべて通る (2) 作業ブランチでの手動実行（書き込みなし）が成功し、X API を呼ばず、ページの作り直しも動かない (3) 毎朝の処理など、ほかの起動の動きが変わらない (4) ページの生成物に差が出ない (5) 2027-01-01 02:00 JST の月次より前にマージが済む

### 前提（チャット側。平野さんの決定ではない）
- 今の形（チャット側が 2026-12-23 に cloudflare の 43ce22ebfd で読んだもの）: `update-sns-book.yml` の job `regenerate` は `needs: update` で、mode `metrics` では動かない。`run-monthly.yml` の job `xmetrics` は `contents: write`・`issues: write` と `SHEETS_READER_SA_KEY` をすでに渡している（`run-monthly.yml` はコメントの直しだけで済む見込み。要確認）
- 作りの案: `update-sns-book.yml` に、job `metrics` の成功の後だけ動く job を1つ足し、`regenerate-page.yml` を `target_page: pro_sns` で呼ぶ。動かすのは実際に書いた実行（全員の取得と sync）だけ。dry_run・`limit` 付き・ほかの mode では動かさない。既存の job `regenerate` の条件は変えない
- 書く経路（X API の全員の取得、sync の dry_run 偽）は、この指示では流さない。通しで初めて動くのは 1/1 の月次になる
- 未マージのブランチが同じファイルを変えている（2026-12-23 01:00 頃）: work/1222-slm は `update-sns-book.yml` の job `note`・`updates` の `runs-on` と `regenerate-page.yml`、work/1222-sim は `run-monthly.yml` の先頭のコメントと末尾の job。どれも別の箇所なので止まらずに進めてよい

## 手順
1. `.claude/rules/workflows.md` を読み、上の「今の形」を実物で確かめる。#792・#797 に着手のコメントを書く
2. job を足し、動く・動かないの条件（全員の取得・sync・dry_run・limit・ほかの mode・metrics の失敗）を検査にする。docs/notes/sns-book.md（月次の流れ、「本人から削除を求められたら」のページの再生成の手順）と docs/notes/github-actions.md の該当の記述を直す。差分を自己レビューさせる（docs/notes/self-review.md）
3. 作業ブランチの ref で次を手動実行する（スプレッドシートを読み書きする実行が無いことを見てから）: `update-sns-book.yml` の mode `metrics`・dry_run 真、同じく sync 真・dry_run 真、mode `check`、`run-monthly.yml`（scheduled なし）。どれも成功し、足した job が飛ばされ、X API を呼んでいないことを確かめる
4. マージの条件を1つずつ確かめてログに書き、すべて満たせばマージする。マージの後に cloudflare の ref で mode `metrics`・dry_run 真を1回流す。#797 の公開の条件「月次の後の自動の再生成のつなぎ」に済みと書き、docs/decisions/sns.md に決定を記録し、#792 にコメントする（どちらも閉じない）

## 止まる条件
- 「今の形」が実物と食い違い、作りに影響する、#792 か #797 が閉じている、または他のセッションの着手中のコメントがある
- 未マージの work/ ブランチが `update-sns-book.yml` の job `metrics`・`regenerate` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 新しい Secret・権限の追加・`regenerate-page.yml` の変更が要ると分かった
- 書く経路を流さないと条件を確かめられないと分かった（流さずに止まる）
- マージの条件 (1)〜(5) のどれかを満たさない（マージせずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（X の数値・名前・@ID は書かない）
- 報告に、1/1 の月次で確かめること（足した job の成否、ページのコミット、継続期間のページに行が出ること）と、ページの作り直しだけが失敗したときのやり直しの手順を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SNR-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 808cb0c4）: https://github.com/retroeater/mj-logs/tree/main/guide/808cb0c4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/808cb0c4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/808cb0c4.md
