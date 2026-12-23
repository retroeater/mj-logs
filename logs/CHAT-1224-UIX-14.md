# CHAT-1224-UIX-14

- 着手日時: 2026-12-24
- 対象issue: #818
- ブランチ: work/1223-uix-entry
- 着手時HEAD: bdcd4035aa

## 指示

【Claude作成】Claude Code 向け指示：トップの入口のタイルの「放送対局」の数の読み先を直し、本番へ入れる（CHAT-1223-UIX-13 の続き）
Chat-Ref: CHAT-1224-UIX-14
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-uix-entry を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-uix-entry の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1223-uix-entry を続けて使う（CHAT-1223-UIX-12・CHAT-1223-UIX-13 の入口のタイルを直して本番へ入れるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1223-UIX-13 が判断待ちで止まった2つの問い（放送対局の数の読み先、マージの可否）に答え、トップの入口のタイル（#818）を本番へ入れる。
決定（2026-12-24、平野さん）

* 放送対局の数の読み先を `live/search.json` から `live/rows.json` へ直し、検査がすべて通ったら、そのまま cloudflare へマージしてよい（CHAT-1223-UIX-12・CHAT-1223-UIX-13 の分も一緒に入れる）

前提（チャット側。平野さんの決定ではない）

* 見た目は CHAT-1223-UIX-13 の形のまま変えない。チャット側がプレビュー（PC・暗い配色）で、見本の3番どおりと確かめた
* 平野さんには、本番で変わることを「トップにタイル3つが加わり、下の面が約80px下がる。数は 1,097名・21大会・975対局」と伝えた。360px の幅で文字を 130% 以上に拡大すると単位などが次の行へ折り返すことも伝えた
* 数は毎日の更新で増減してよい。見るのは、行き先のページに出ている数と同じであること

手順

1. CHAT-1223-UIX-13 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1224-UIX-14` を足し、CHAT-1223-UIX-12・CHAT-1223-UIX-13 の「判断が必要なこと」を「なし（回答: 読み先を直してマージする。CHAT-1224-UIX-14）」に直す。#818 に着手中のコメントを書く
2. 放送対局の数を `live/rows.json` の対局の数から数えるように直し、検査と docs/notes の記述をそろえる。3つのタイルの数が、それぞれ行き先のページ（/pro/・/title/・/live/）に出ている数と同じことを確かめる。索引が読めないときに数を出さず名前だけにする動きは変えない。直しは自己レビューにかけ、生成物・画面・データを変えない要修正は直して上限（docs/notes/self-review.md「収束」）内で再レビューする
3. テストと check-assets を通して cloudflare へマージし、マージの後の自動の再生成と本番のトップを確かめる（タイルが3つ出て、数が行き先と同じ。押した数の受け口〈workers/hit〉のビルドも成功）。済んだら #818 に結果を書いて閉じる。本番が15分で古いままなら、「未確認の項目」に回して完了にしてよい

止まる条件

* 変えるものが、数の読み先とその検査・文書・ログのほかに広がる（CHAT-1223-UIX-12・CHAT-1223-UIX-13 で作った分と、再生成によるデータの更新は除く）
* `live/rows.json` の対局の数が、/live/ に出ている数と合わない
* 自己レビューの要修正が、生成物・画面・データを変えるものだった、または上限の回数で収まらない
* テストか check-assets が、今回の変更による理由で落ちる（無関係な失敗なら、原因を報告に書く。check-assets の success が得られなければマージしない）
* 未マージの work/ ブランチが、入口のタイルか `load_entry_counts()` の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-UIX-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2fbb84a1）: https://github.com/retroeater/mj-logs/tree/main/guide/2fbb84a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2fbb84a1/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2fbb84a1.md
