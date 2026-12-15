# CHAT-1215-ITJ-08

- 着手日時: 2026-12-16
- 対象issue: #415
- ブランチ: work/1215-itj-close
- 着手時HEAD: f238d32506

## 指示

【Claude作成】Claude Code 向け指示：毎朝の SNS ブックの更新の後に表記ゆれを走査し直し、#415 を閉じる（decisions の理由の書き方も直す）
Chat-Ref: CHAT-1215-ITJ-08
マージ: ドキュメントのみ（docs/decisions と docs/logs だけ。承認の行は要らない）
貼る時機: 12/16 の毎朝の運行（run-daily。SNS ブックの更新〈`update_sns_book.py`〉を含む）が成功した後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1215-itj-close を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-itj-close の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-itj-close を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-ITJ-07 の走査で、SNS ブックの「【2】ID」B1733 と「【3】画像取得」B1733 にだけ「桜井良輔」が残り、#415 を閉じられなかった。この2つは毎朝の `update_sns_book.py` が「【1】元データ」から書く。平野さんが【1】を直したのは 12/15 08:30 頃で、その日の朝の更新（04:06）より後だった。12/16 の朝の更新の後に走査し直し、見込みどおりなら #415 を閉じる。あわせて ITJ-07 で書いた decisions の「やらない」の理由を、提案ごとに正しく書き直す。

### 決定（2026-12-15、平野さん）
- SNS ブックの残り2セルは手で直さず、毎朝の更新で【1】から写るのを待つ（チャット側が選んだ道。平野さんの手作業が要らないため）
- ITJ-07 で `docs/decisions/site-review.md` に書いた「やらない」の理由は、提案ごとに分けて書き直す（ITJ-07 の報告の「判断が必要なこと」の2つ目。指示文の決定の書き方が粗かったため）

### 前提（チャット側。平野さんの決定ではない）
- ITJ-07 の走査（run 49435998995）では、字体違いの表記の組は、「別名」の3行（日髙志穂・松嶋桃花・髙橋信夫。残すと決めたもの）と、SNS ブックの【2】【3】の B1733 の「桜井良輔」だけだった
- 直す decisions の節: `docs/decisions/site-review.md` の「## 2026-12-15（CHAT-1215-ITJ-07）」の「次の提案は「やらない」」の項。今は理由を1つにまとめ、「ITJ-04 のテストで気づける」をすべてに付けている。書き直しの案（チャット側。実物に合わせて直してよい）:
  - ITJ-03 の提案2・4: 今のデータでは起きないか答えが同じ。データが変われば ITJ-04 のテスト（5大会の名前と名簿に字体だけ違う表記の組が無いこと）で気づける
  - ITJ-03 の提案3: 今の表にサロゲートペアの字は無い。表に字を足すときに確かめる
  - ITJ-03 の提案6: テストの後始末だけで、今のテストの並びでは影響が無い
  - ITJ-04 の1回目の提案3: 名簿は生成されたデータで、値の形が崩れることは無い
- decisions は追記型にせず、ITJ-07 の項を書き換える（日付と Chat-Ref の見出しはそのまま。書き換えたことを1行添えてよい）

## 手順
1. 12/16 の run-daily のうち `update_sns_book.py` の部分が成功したことを確かめる（失敗していたら止まる）。#415 に着手中のコメントを残す。`check-sheets-reader.yml` を cloudflare で入力 `variants` を付けて手動実行し、結果をログの `## 経過` に表で全部書く。
2. decisions の「やらない」の理由を、上の案のとおり提案ごとに書き直す（ドキュメントのみ）。
3. 走査で、字体違いの表記の組が「別名」の3行だけなら、#415 に締めのコメントを書く（入れた Chat-Ref の一覧 ITJ-01〜08、残した別名の3行、「やらない」にした提案と理由へのリンク）。`状況:` のラベルを外してから閉じる（CLAUDE.md「issueの着手ルール」）。ログと決定をマージする。

## 止まる条件
- 12/16 の run-daily の SNS ブックの更新が成功していない
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- セッションからの手動実行が 403 で拒まれた: 平野さんに https://github.com/retroeater/mj/actions/workflows/check-sheets-reader.yml の「Run workflow」（ブランチは cloudflare、`variants` にチェック）を頼む文を報告に書いて止まる
- 一時的な接続の失敗は、失敗したジョブだけを1回再実行して成功なら止まらない
- 走査で「別名」の3行のほかに字体違いの組が残った（「桜井良輔」が残る場合を含む）: #415 は閉じず、残った組と、【2】【3】が【1】から写らなかった理由（`update_sns_book.py` が名前の列を書き換えるかどうか）を調べて書き、止まる（コードは変えない）
- 差分の範囲が `docs/decisions/`・`docs/logs/` の外に出た
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions の分野のファイルへ）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-ITJ-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 310e7726）: https://github.com/retroeater/mj-logs/tree/main/guide/310e7726

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/310e7726/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f238d325.md
