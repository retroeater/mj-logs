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

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。#492 は open で、着手中コメントは CHAT-1223-GDI-01〜08 のものだけ。着手中コメント: https://github.com/retroeater/mj/issues/492#issuecomment-7983339561
- 未マージの work/ ブランチの重なり: `work/1103-ryo5` が docs/notes/github-actions.md の「ワークフローの一覧」の `fetch-x-posts.yml` の行を変えている。この行だけ外した（「ブック」が残る）

### 語の選び方

2文書を通して読み、1か所ずつ選んだ。

| 前 | 後 |
|---|---|
| 予約の起動・予約の実行・予約実行（Worker から） | 定期実行 |
| 保険・保険の予約実行（Worker からの起動に備えた GitHub の `schedule`） | フォールバック実行 |
| GitHub Actions の予約実行（`schedule`）の遅れの説明（scheduler-worker.md の冒頭） | cron 実行 |
| morning.md の「3. 所要時間の異常」の「予約の実行〈`[scheduled]` か `schedule`〉」 | 定期実行か cron 実行（両方を指すため） |
| 起動の表 | スケジュール |
| ワークフローを数える・指す「本」 | ワークフロー・「N つのワークフロー」（待ち・実行を数える所は「1つ」） |
| 書かない道筋 | ドライラン |
| ブック／スプレッドシートの1枚の「タブ」 | スプレッドシート／シート |
| 取り込む（git の merge） | マージする |

- 迷った所: 外した `schedule` のうち、週次の check-meibo・check-saikyo-unregistered・cleanup-logs と月次の fetch-gsc・fetch-redirect-counts は、用語集「cron 実行」の行が例に挙げている。2文書の元の文は「保険」と書き、外す直前は run-weekly（2026-10-26 から）・run-monthly（2026-11-01 から）が主の起動だったので、フォールバック実行にした
- 直した見出し: github-actions.md「定期実行の経緯」、scheduler-worker.md の題・「定期実行の見分け方」「フォールバック実行のゲート（update-live-channel）」「スケジュールの直し方」。指す参照は、2文書の中と docs/notes/live-channel-write.md・docs/notes/handover-archive-2026.md の1行ずつで、見出しの文字だけを直した。scripts/・workers/・ワークフロー・`.claude/` から指す所は無く、名前を変えずに残した見出しも無い
- コミット 467c110fce の本文の「見出し3つ」は誤りで、題を含めて5つ

### 直した後に残る「使わない語」

| 場所 | 残した理由 |
|---|---|
| github-actions.md の `fetch-x-posts.yml` の行の「ブック」 | 未マージのブランチと重なる |
| 同「2. 予約実行の未実行」、scheduler-worker.md の2節「予約実行の未実行」 | 生成される morning.md の見出し |
| github-actions.md「ABEMA ブックの【2】: …」 | ワークフローの入力の説明の写し |
| 同 docs/notes/abema-book.md「タブ」 | 実物の見出し |
| scheduler-worker.md「<日付> の朝の予約実行」 | Worker が #506 に書くコメントの写し |
| 同「当日の予約の起動の成功: 78」 | ログの行の写し |
| 「取り込み」「取り込む」（予定表・Ampai・「ログ」・「7. 毎日の取り込み」・実行の題「「連盟ch」の毎日の取り込み」） | データを外から持ってくる意味、または実物の題 |
| github-actions.md の push が拒否されたら「取り込んで押し直す」 | `pull --rebase` のことで、マージではない |
| scheduler-worker.md の `schedule.json` を「取り込む」「取り込みを差し替え」、有料の枠の「取り込み 50GB」 | import と Workers Logs の量 |
| 「本」（ブランチ・指示・テスト・スレッド・Cron Triggers・トークンの数、書籍） | ワークフローを数えていない |

### 自己レビュー（サブエージェント、1回）

- 差分の全行を読ませた。数字とバッククォートの中身の前後の比べで、違いは mj-logs の写しの行に足した `schedule` だけ。要修正は無し

| 指摘（任意） | 扱い |
|---|---|
| 「候補のシート」は実物の名前「候補」シートに | 直した |
| フォールバック実行と cron 実行の区別が用語集の例と違う | 文書は今のまま。報告に書いた |
| scheduler-worker.md の「表」だけの呼び方 | そのまま（使わない語ではなく、行を持つ表のことで意味は通る） |
| handover.md・cloudflare.md の「予約実行を起動する Worker」など | 見出しの参照ではなく説明の文で、範囲の外。報告に書いた |

### マージ

- check-assets（手動実行、run 51273701002、2335f94ceb）: success。テストの全件: 4257 件 OK
- マージの push の範囲: `e6c5b078a5..0a18140ba0`（cloudflare は着手時から進んでおらず、取り込みは無し）
- #492 に結果をコメントした: https://github.com/retroeater/mj/issues/492#issuecomment-7983506413

## 報告

- 状態: 完了
- ブランチ: work/1223-gdi-words
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GDI-09.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-gdi-words
- 確認用URL: なし
- マージ: 済（0a18140ba0）
- issue: #492（コメントのみ。open のまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - 外した行: github-actions.md「ワークフローの一覧」の `fetch-x-posts.yml` の行は、未マージの work/1103-ryo5 が変えているので直していない（「ブック」が4か所残る）
  - 仮置き: 2026-11-01・12-01 に外した週次・月次の `schedule` は「フォールバック実行」と書いた（元の文が「保険」で、外す直前は Worker からの起動が主だったため）。用語集の「cron 実行」の行は check-meibo・cleanup-logs・fetch-gsc などをその例に挙げている／ほかの案: これらを「cron 実行」と書く／戻し方: 「run-weekly.yml・run-monthly.yml」「定期実行の経緯」と scheduler-worker.md「フォールバック実行のゲート」の語を替える
  - 直していない古い説明: github-actions.md「run-daily.yml」の morning.md の2節の項に「今 cron が残るのは月次の2つのワークフローだけ」とあるが、`schedule` は 2026-12-01 に外して今は無い（ワークフローの実物でも0件）
  - 直していない食い違い: 同じ節の「手動実行はドライランだけ」は、続くかっこのとおり `regenerate-saikyo` だけ差分をコミットする（語を直す前から同じ）
  - 範囲の外に残る古い語: docs/handover.md の関連文書の表の scheduler-worker.md の行（「起動の表の直し方」など）、docs/notes/cloudflare.md、`workers/scheduler/` のコメントの「予約実行を起動する Worker」。見出しの参照ではなく説明の文
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
