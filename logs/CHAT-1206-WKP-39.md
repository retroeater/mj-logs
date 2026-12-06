# CHAT-1206-WKP-39

- 着手日時: 2026-12-06
- 対象issue: #716
- ブランチ: work/1206-wkp
- 着手時HEAD: 144d6d63e

## 指示

【Claude作成】Claude Code 向け指示：#716 の残り（押し忘れの検知の判定を docs/decisions まで広げる・-log ブランチの許可の書き方・_template.md と cleanup-logs の古い記述）を片付けて #716 を閉じる（CHAT-1206-WKP-38 の続き）
Chat-Ref: CHAT-1206-WKP-39
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たしたときだけ。2026-12-06 に平野さんがこの条件でのマージを単独の問いで認めた）
貼る時機: CHAT-1206-WKP-38 の判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1206-WKP-38 のログの `## 報告` が「判断待ち」であることを確かめ、違えば止まる。

## 目的
CHAT-1206-WKP-38 の「判断が必要なこと」に答え、#716 の残りを片付けて閉じる。

### 決定（2026-12-06、平野さん）
- WKP-38 で決定の字面から広げた2点を認める: (a) マージしない指示でも、終わりに足す docs/decisions の追記はログと一緒に cloudflare へ入れる、(b) コードごと取り下げる指示では、ログに加えて取り下げの決定の節も入れる
- (a) に合わせて、#357 の通知の④（押し忘れの検知）の判定を「未マージの分が docs/logs と docs/decisions だけのブランチ」に広げる（規則と検知の範囲をそろえる）
- コードごと取り下げる指示で Code が作る `work/<識別子>-log` の作成と push の許可は、雛形の共通手順には足さず、チャット側がその取り下げの指示文にだけ書く。そのことを docs/notes/chat-side-operations.md に1行書く
- 下の「止まる条件」をすべて満たしたら、Code が cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- WKP-38 の `## 報告` の「判断が必要なこと」の範囲の外の2点も、この指示で直す: docs/logs/_template.md の「マージした指示では、最終ログを cloudflare にも追いの push してから書く」と表の「ログ」「マージ」の項に、マージしない指示のログを入れたときの書き方を足す。cleanup-logs.yml のコメント（「一覧にするログがあるときだけ comment.md ができる」など）と scripts/cleanup_logs.py の `issue_comment` の docstring・`--issue-dir` の help に「確かめられなかったとき」を足し、「refs が取れない」と原因を言い切っている1行を直す（WKP-38 の自己レビューの提案）
- ④の判定は、WKP-38 で足した関数と、docs/notes/cloud-sessions.md「作業ブランチの用意」の判定・CLAUDE.md・branch-operations.md の書き方がそろうように直す（docs/decisions を含める範囲が一か所だけ違うことのないように）
- #716 のコメントの追跡（ブランチ4本）は、チャット側が 2026-12-08 04:30 JST の予約で見る。この指示では見ない

## 手順
1. CHAT-1206-WKP-38 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1206-WKP-39` を足す。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、手順2で変えるファイルがあるかを見てログに書く。`git grep -n -E 'docs/logs だけ|docs/logs のみ'`（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・scripts/cleanup_logs.py・.github/workflows/cleanup-logs.yml）の結果を全件の表（ファイル・行・中身・処理）でログに書く
2. 決定と前提のとおり直す。テストを足し・直し、Python・node のテストを全部回す。決定を docs/decisions/operations.md の WKP-38 の節に足す
3. 確かめ: 作業ブランチで `python3 scripts/cleanup_logs.py` を書き込まない形で動かし、④に docs/logs だけ・docs/logs と docs/decisions だけのブランチが出て、成果物の差があるブランチが出ないことを確かめる（今そうしたブランチが無ければ、テストで確かめたことを書く）。cleanup-logs.yml を変えたので、docs/notes/github-actions.md「ワークフローを変更したとき」に従い、作業ブランチで書き込まない形の手動実行をして success を確かめる。止まる条件を満たしたらマージし、#716 に片付けた内容を短くコメントして閉じる

## 止まる条件
- CHAT-1206-WKP-38 のログが判断待ちでない
- 差分に、CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・scripts/cleanup_logs.py とそのテスト・.github/workflows/cleanup-logs.yml・docs/decisions/operations.md・このログ以外が入った。範囲の外の食い違いは直さずに報告に書く
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めずに置き換え・拡張してよい）
- テストが1件でも落ちる
- 手順3の確かめで、成果物の差があるブランチが④に出る、または手動実行が success でない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 未マージの work/ ブランチが手順2で変えるファイルの同じ節・関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-WKP-39.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1206-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1206-wkp/docs/logs/CHAT-1206-WKP-39.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-wkp
- 確認用URL: なし
- マージ: 未
- issue: #716
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 144d6d63）: https://github.com/retroeater/mj-logs/tree/main/guide/144d6d63

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/144d6d63/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/144d6d63/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/144d6d63/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/144d6d63/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/144d6d63/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/144d6d63/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f9afa044.md
