# CHAT-1205-WKP-37

- 着手日時: 2026-12-05
- 対象issue: #564
- ブランチ: work/1205-wkp
- 着手時HEAD: 924085f99

## 指示

【Claude作成】Claude Code 向け指示：regenerate-page.yml のジョブの上限（timeout-minutes）を20分から30分に上げ、楽天の取得の説明の古い記述を直す
Chat-Ref: CHAT-1205-WKP-37
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たしたときだけ。2026-12-05 に平野さんがこの条件でのマージを単独の問いで認めた）
貼る時機: いつでも（2026-12-07 03:00 JST の週次の運行より前に cloudflare へ入れたい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1205-WKP-36 の報告で、regenerate-page.yml の dry_run・all・compare_ref のジョブが約18分37秒、うち「楽天の書影を取得」が約14分（108冊）で、ジョブの上限 `timeout-minutes: 20` に近かった。楽天の取り直しが週次の all で本番で初めて動くのは 2026-12-07 03:00 JST の運行なので、その前に上限を上げて all が打ち切られないようにする。あわせて WKP-36 が範囲外として残した文書の古い記述を直す。

### 決定（2026-12-05、平野さん）
- regenerate-page.yml のジョブの上限を30分に上げる
- 楽天の取得が遅い原因（段のコメントの「175冊でおよそ4分」と実測の約14分の食い違い）は、取得の持ち主の PRP の系列に調べてもらう（チャット側が伝言で渡す。この指示では調べない）
- 下の「止まる条件」をすべて満たしたら、Code が cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-05 に cloudflare で読んだ regenerate-page.yml 86行 `timeout-minutes: 20`（ジョブは1つと見ているが要確認。ほかのジョブ・呼ぶ側〈fetch-youtube.yml・run-weekly.yml〉に別の上限があれば、それも30分の all が収まるかを見てログに書く。呼ぶ側の上限は変えない。収まらなければ止まる）
- 実測: WKP-36 のログ `## 経過` の手動実行（「楽天の書影を取得」05:59:59Z〜06:14:17Z）
- docs/notes/github-actions.md「regenerate-page.yml」の楽天の取得の説明（WKP-36 の報告では57行目）「読む列は ISBN13・タイトルだけ」が、実物（scripts/fetch_rakuten_books.py の `FETCH_HEADERS` は ISBN13 と「表示」、2026-12-04 の決定）と合わない。実物に合わせて直す。github-actions.md に上限の値の記述があれば合わせる
- 上限の値のそばのコメントに、30分にした理由（楽天の取得の実測と日付）を1行書く

## 手順
1. `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に regenerate-page.yml・docs/notes/github-actions.md があるかを見てログに書く。`git grep -n 'timeout-minutes'` で regenerate-page.yml と呼ぶ側の上限を洗い、表でログに書く。上の「前提」の行を実物と突き合わせ、違えば実物に従ってログに書く。docs/notes/github-actions.md「ワークフローを変更したとき」を読む
2. 上限を30分にし、理由のコメントを書く。文書の古い記述を直す。決定を docs/decisions/automation.md に記録する。Python・node のテストを全部回す
3. 作業ブランチで regenerate-page.yml を dry_run・target_page にページ1つ（シートを読まない、または読む量の少ないページを選び、選んだ理由を書く）で手動実行して success を確かめる。止まる条件を満たしたらマージし、#564 に上げたことを短くコメントする（本文・状態・ラベルは変えない）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 差分に、regenerate-page.yml の上限の値とそのコメント・docs/notes/github-actions.md の該当の行・docs/decisions/automation.md・このログ以外が入った
- 呼ぶ側の上限が30分の all を収められない
- テストが1件でも落ちる
- 手動実行が success でない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 未マージの work/ ブランチが regenerate-page.yml の同じ行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-WKP-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1205-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1205-wkp/docs/logs/CHAT-1205-WKP-37.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-wkp
- 確認用URL: なし
- マージ: 未
- issue: #564
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 437d652f）: https://github.com/retroeater/mj-logs/tree/main/guide/437d652f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/437d652f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md
