# CHAT-1223-GDI-09

- 着手日時: 2026-12-23
- 対象issue: #492
- ブランチ: work/1223-gdi-words
- 着手時HEAD: e6c5b078

## 指示

【Claude作成】Claude Code 向け指示：github-actions.md と scheduler-worker.md の古い語を用語集の語に直す（#492 の案20）
Chat-Ref: CHAT-1223-GDI-09
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-gdi-words を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-gdi-words の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-gdi-words を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ガイド文書の棚卸しの改善案（#492）の案20。ワークフローと Worker の2つの説明に、用語集（docs/notes/glossary.md）の「使わない語」が多く残っていて、同じものが文書によって違う名前で出てくる。2文書だけ、用語集の語にそろえる。
決定（2026-12-22、平野さん）

* 用語集の「使わない語」を docs/notes/github-actions.md と docs/notes/scheduler-worker.md だけ一括で直す（「一括では置き換えない」を、この2文書に限って置き換える。docs/decisions/operations.md「2026-12-22（CHAT-1223-GDI-01、#492）」の案20）

前提（チャット側。平野さんの決定ではない）

* 実物は 2026-12-23 15:40 ごろの origin/cloudflare で数えた。語での検索なので、直さない所も含む。github-actions.md は「予約の起動」27・「ブック」17・「予約実行」9・「起動の表」9・「保険」8・「タブ」8・「書かない道筋」4 と、ワークフローを「本」と呼ぶ所が多数。scheduler-worker.md は「予約実行」9・「保険」9・「予約の起動」6・「起動の表」5
* 用語集の文面は変えない（ほかの文書は今までどおり、触るときに直す）
* 1つの語が、意味によって別の語になる（「予約実行」は、Worker からなら定期実行、GitHub の schedule からならフォールバック実行か cron 実行）。機械的な置き換えではなく、1か所ずつ文を読んで選ぶ
* 案ごとに分けた作業で、CHAT-1223-GDI-08（案16・17・18、完了）の続きではない。同じ論点の往復は起きていない

手順

1. 2文書を通して読み、用語集の「使わない語」を「使う語」に直す。次は直さない。
   * 実物の名前や出力の写し（ワークフロー・ジョブ・入力・ファイルの名前、morning.md など生成される文書の見出し、issue の題、コミットの件名、引用）
   * 用語集で「そのまま」とした語、データを外から持ってくる意味の「取り込み」、サイトのページの中の「タブ」
   * 意味が決められない所（ログに書いて残す） 仕様・手順・数字は変えない。語を替えて読みにくくなる所だけ、助詞などをそろえてよい。
2. 見出しの語も直してよい。直すときは、その見出しを指す参照（docs/、`.claude/`、scripts/・workers/・ワークフローのコメント。docs/logs を除く）を探す。docs/ と `.claude/rules/` の参照は一緒に直す。scripts/・workers/・ワークフローから指されている見出しは、名前を変えずに残し、報告に書く。docs/decisions/ と handover-archive-2026.md は記録なので、本文の語は直さず、見出しを指す文字だけを直す。
3. 直した後の2文書で「使わない語」をもう一度検索し、残った所を全部、理由と一緒にログに書く。直す前と後の差分を読み直し、意味が変わった文が無いことを確かめる（別の文脈のサブエージェントに差分と用語集を渡して1回読ませる）。その後、docs/decisions/operations.md の CHAT-1223-GDI-01 の節の案20に「→ 済」（この指示）の注記を付ける。マージの後、#492 に結果をコメントする（閉じない）。

止まる条件

* 前提が食い違う、#492 に作業中の着手中コメントがある（CHAT-1223-GDI-01〜08 のものを除く）
* 仕様・手順・規則の中身を変える必要が出た（説明と実物の食い違いを見つけたら、直さずに報告に書く）
* origin/cloudflare との差分が次の範囲を出る: docs/notes/github-actions.md、docs/notes/scheduler-worker.md、手順2で直す参照の行（docs/ と `.claude/rules/`）、docs/decisions/operations.md、docs/logs/。範囲の外の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
* 未マージの work/ ブランチが2文書の同じ行・節を変えている（重なる節だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。cloudflare 側で中身が変わった行は、cloudflare 側の中身を採ってから語だけを直す。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GDI-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
