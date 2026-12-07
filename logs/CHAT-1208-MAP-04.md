# CHAT-1208-MAP-04

- 着手日時: 2026-12-08
- 対象issue: #723
- ブランチ: work/1208-map
- 着手時HEAD: 93612f5808

## 指示

【Claude作成】Claude Code 向け指示：#723 共有リンク（maps.app.goo.gl）の形を1件当てて確かめ、mode resolve をマージして #723 を閉じる
Chat-Ref: CHAT-1208-MAP-04
マージ: 承認済み（チャットで。下の「止まる条件」の「マージの条件」をすべて満たすときだけ。平野さんはこの条件でのマージを 2026-12-08 に認めた）
貼る時機: CHAT-1208-MAP-03 の完了または判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-map を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-map の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1208-map を続けて使う（CHAT-1208-MAP-03 が止めたマージの続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1208-MAP-03 のログの `## 報告` を読み、状態が判断待ちでなければ何もせず止まる。

## 目的
CHAT-1208-MAP-03 は、共有リンク（maps.app.goo.gl）の形を確かめる URL が【1】に無く、マージの条件を満たせずに止まった。平野さんが共有リンクを1つ渡したので、それを当てて確かめ、CHAT-1208-MAP-03 の手順3（マージ・#723 のクローズ・案5＋案6 の起票）を行う。

### 決定（2026-12-08、平野さん）
- 共有リンクの形の確かめには、平野さんが Google マップの「共有」で取った次の URL を使う（店は喜山飯店〈芦花公園〉。CHAT-1208-MAP-02・03 で place_id を確かめた店）: `https://maps.app.goo.gl/qtvrZQZq7Kk9sqHN7?g_st=ic`
- マージの条件と、それを満たしたら Code がマージしてよいことは、CHAT-1208-MAP-03 の「決定」「マージの条件」のまま（変えない）

### 前提（チャット側。平野さんの決定ではない）
- 比べる相手の place_id は、CHAT-1208-MAP-03 のログの `## 経過`「手順2」の表の喜山飯店の place_id（本番の `log/search.json` の値と同じはず。実物で確かめる）
- 平野さんの URL には末尾に `?g_st=ic`（共有したアプリが付ける印）が付いている。付いた形と、外した形（`https://maps.app.goo.gl/qtvrZQZq7Kk9sqHN7`）の両方を当て、それぞれの結果を書く。マージの条件は「外した形が解決する」こととし、付いた形だけが解決しないときは、docs/notes/log-page.md の手順に「`?` より後ろを外して渡す」を書いてマージしてよい（チャット側の案。コードで外す直しは、この指示では行わない）
- 作業ブランチの今の中身（コードの整理・文書の直し・docs/decisions の記録）は CHAT-1208-MAP-03 のログの `## 経過` に従う。この指示で新しく変えてよいのは、確かめの結果を書く docs/notes/log-page.md・docs/notes/google-cloud.md の該当の行と、docs/decisions/operations.md・docs/logs/ だけ。CHAT-1208-MAP-03 の報告にある「自己レビューの2回目の提案2件」は直さない（マージの承認の範囲を変えないため。#723 のクローズのコメントに残す）
- docs/decisions/operations.md の CHAT-1208-MAP-03 の節に、止まった経緯が書かれていれば、この指示の結果（確かめた・マージした）を README の書き方で足す。見出し `## 2026-12-08（CHAT-1208-MAP-04）` に上の「決定」を書く
- マージ後の自動の再生成（`regenerate-page.yml` の push の検知）が動いて生成物が変わったときは、シート側の変化の反映として扱い、変わったファイルの名前と数を報告に書く（止まらない）

## 手順
1. CHAT-1208-MAP-03 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1208-MAP-04` を足す。#723 に着手中のコメントを書く。origin/cloudflare を取り込んだ後、作業ブランチを ref にした mode resolve の手動実行で、上の URL の2つの形を当てる。形ごとに、返った place_id・比べる相手と同じか・HTTP の状態（または失敗の code）・呼んだ時刻（UTC）を表にしてログの `## 経過` に書く
2. 確かめの結果を docs/notes/log-page.md（mode resolve の手順の項の「まだ当てていない」の記述）と docs/notes/google-cloud.md の該当の行に反映し、docs/decisions/operations.md に記録する
3. 「マージの条件」をすべて満たしたらマージし、CHAT-1208-MAP-03 の手順3を行う: #723 にコメント（結果の要約。数は CHAT-1208-MAP-02 のログの `## 報告`、確かめは CHAT-1208-MAP-03 とこの指示のログの表から引用する。見送った自己レビューの提案2件も書く）を書いて閉じる。案5＋案6 の採否の判断を別の issue に起票する（題・本文・ラベルは CHAT-1208-MAP-03 の指示の手順3のとおり）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- マージの条件（1つでも満たさなければ、マージせずに止まる）
  - `python3 -m unittest discover -s scripts/tests` がすべて通る
  - cloudflare との差分で、`convert-x-posts.yml` の `workflow_call` の入力・既定の mode、`run-daily.yml`・`run-monthly.yml`、mode all・stations・closed の処理に変更が無い
  - 共有リンクの外した形（`https://maps.app.goo.gl/qtvrZQZq7Kk9sqHN7`）が解決し、返った place_id が比べる相手と同じ（`www.google.com/maps/place/...` の形は CHAT-1208-MAP-03 で確かめ済み。取り込みの後にコードが変わっていなければ当て直さなくてよい）
  - 生成物（ページ・`log/search.json` など）の差分が無い
  - スプレッドシートに書き込む処理が mode resolve に無い
- 共有リンクが解決しない・違う place_id が返る（マージせずに止まり、形ごとの応答の理由を書く。別の URL は探さない）
- #723 が open でない、他セッションの着手中コメントがある
- 手動実行の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 差分に入れてよいのは `scripts/convert_x_posts.py`・`scripts/tests/`・`.github/workflows/convert-x-posts.yml`・docs/notes/log-page.md・docs/notes/github-actions.md・docs/notes/google-cloud.md・docs/decisions/・docs/logs/（コード・テスト・ワークフローは CHAT-1208-MAP-03 までの差分のままにし、この指示では変えない。変える必要が出たら止まる）
- 未マージの work/ ブランチが上のファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。docs/decisions・docs/logs の末尾の追記どうしなど、両方の変更が両立する衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
- マージ後の check-run の失敗は、今回の変更による失敗なら止まる。無関係な失敗（今回の差分のファイルに触れないジョブの失敗）なら、原因を報告に書いたうえで残りの手順（#723 のクローズ・起票）を進めてよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MAP-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7ee18d97）: https://github.com/retroeater/mj-logs/tree/main/guide/7ee18d97

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7ee18d97/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dbc0886d.md
