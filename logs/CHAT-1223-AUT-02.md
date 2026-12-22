# CHAT-1223-AUT-02

- 着手日時: 2026-12-23
- 対象issue: #700
- ブランチ: work/1223-aut-wait
- 着手時HEAD: 52785d3434

## 指示

【Claude作成】Claude Code 向け指示：平野さんの入力待ちの件数を、朝の報告に1つの節で出す（#700）

Chat-Ref: CHAT-1223-AUT-02

マージ: 判断待ちで止まる

貼る時機: CHAT-1223-AUT-01 のマージの後（2026-12-23 01:17 JST ごろに cloudflare へ入ったのを、チャット側が REST で確かめた。0章の後に origin/cloudflare の `scripts/morning_report.py` に `settle_runs()` があることを確かめ、無ければ止まる）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut-wait を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut-wait の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aut-wait を使う（マージ済みの work/1223-aut は使わず、origin/cloudflare から新しく分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
平野さんの入力を待っている行が5か所に分かれ、聞かれるまで気づけない。毎朝の運行の後の件数を、朝の報告（mj-logs の actions/morning.md）の1つの節で見られるようにする。

### 決定（2026-12-23、平野さん）
- 自動化の改善案20個の3番「平野さんの入力待ちを朝の報告1か所に集める（#700 を拡張）」を採用する。対象は、候補タブの採否・「記事」シートの表示・/live の掲載の保留・ログの毎日確かめる投稿・予定表の掲載の5つ
- バックログの片付けを待たずに今作る。別のチャット（Actions ワークフローの改善案、13番）で 2026-12-22 に答えた「いまのバックログを一度片付けてから」の保留を置き換える
- 予定表の「掲載」は、空欄を全部数える

### 前提（チャット側。平野さんの決定ではない）
事実（2026-12-23 に cloudflare の f7e53e0 と REST で確かめた）:
- 候補タブ: `scripts/lib/candidates_book.py`（ブック R_候補、シート「候補」）の列「状態」が空の行が採否待ち。種別は列「種別」
- 「記事」シート: `scripts/lib/other_book.py` の `ARTICLE_SHEET_NAME`。「表示」が空の行が確かめ待ち。「表示」が Y でも「タイトル」が空の行はページに出ない（`scripts/feed_note_articles.py` の知らせの文）
- /live の掲載の保留: 常設 issue #691。本文の末尾に「〜の取り込みの時点で N件」と出る（`scripts/append_live_layer3_candidates.py`）。0件なら閉じる
- ログの毎日確かめる投稿: 常設 issue #679。本文の1行目に「（〜の確かめ、N件）」と出る（`scripts/convert_x_posts.py`）。0件なら閉じる
- 予定表: `scripts/lib/yotei.py` のブックの【3】手動補正の「掲載」。空欄と N はどちらも「載せない」扱いで、過去の予定も空欄のまま残る。2026-09-30 に865件、12-17 に104件、12-18 に40件が空欄で足された（#481 のコメント）ので、最初は約1,000件の見込み（実数は未確認）
- どのブックも、読み取り用のサービスアカウント（Secret `SHEETS_READER_SA_KEY`）で読む対象に入っている（`scripts/check_sheets_reader.py` の `BOOKS`）
- morning.md は mj-logs の同期（sync-from-mj.yml）が作り、シートの鍵を持たない。シートの外の値は、run-daily のジョブのログの決まった形の行を `scripts/morning_report.py` が読む前例がある（ジョブ `xcyber`、7節・10〜12節）。run-daily の最後のジョブ `logs` が同期を起動する

チャット側の案（同じ目的なら実物に合わせて変えてよい。選んだ理由をログに書く）:
- run-daily.yml に、シートへ書くジョブがすべて終わった後で `logs` の前に動くジョブを1つ足し、読むだけの新しいスクリプトが件数をログに決まった形の1行で出す。前の本が失敗しても動き、このジョブの失敗で `logs` を止めない。新しいワークフローのファイルは作らない。`timeout-minutes` を付け、権限は contents: read、渡す Secret は `SHEETS_READER_SA_KEY` だけ
- /live の保留とログの確かめは、9節と同じ issue の読み取りで本文の件数を読むか、シートから同じ規則で数えるか、二重の規則を持たずに済む方を選ぶ
- 使用量の見込み: 1分のジョブが毎朝1つで月 約30分。既存のジョブの段に足して同じ順番を守れるなら、その方がよい
- 節の形の見本（件数はすべて例）。番号は今の最後の節の次にする:
  ```
  ## 13. 平野さんの入力待ち（毎朝の運行の後の件数）

  - 候補タブの採否（「状態」が空）: 9件（A 4・D 5）
  - 「記事」シートの確かめ（「表示」が空）: 16件
  - /live の掲載の保留: 4件 https://github.com/retroeater/mj/issues/691
  - ログの毎日確かめる投稿: 10件 https://github.com/retroeater/mj/issues/679
  - 予定表の「掲載」が空: 1,009件（うち今日以降 120件）
  ```
  0件の行も出す（読めたことが分かるように）。読めなかった項目だけ「取得できず（理由の種類）」と書き、ほかの項目と1〜12節は止めない
- 予定表の「うち今日以降」は、件数が大きいので見分けのために添えるチャット側の案（平野さんには伝えてある）
- 「表示」が Y で「タイトル」が空の記事が1件以上あれば、「記事」の行に「ほかに、タイトルが空で出ていない行 N件」と添える
- 朝の報告を読む側の skill の直しはチャット側が別に行う。この指示では触らない

## 手順
1. #700 の state と着手中コメント、同じ論点の issue、未マージの work/ ブランチとの重なり（特に run-daily.yml と `scripts/morning_report.py`）を確かめ、着手中のコメントを残す。コメントに、上の決定（保留を今作るに置き換えたこと）を書く
2. 件数を数える処理・run-daily.yml のジョブ・morning.md の節を作り、テストを足す（空・空白だけ・N・Y の数え分け、見出しが欠けたとき、0件、1項目だけ読めないとき、issue が閉じているとき、行が無いとき、予定表の過去と今日以降の境）。説明の文書（docs/notes/github-actions.md の run-daily.yml・morning.md の項、モジュールの説明）を同じ形に合わせる
3. 確かめ: 全テスト・自己レビュー（docs/notes/self-review.md）・check-assets の手動実行。run-daily の組み方を変えるので、作業ブランチでの run-daily の手動実行が要る。平野さんの画面の操作として「判断が必要なこと」に、起動のリンク（https://github.com/retroeater/mj/actions/workflows/run-daily.yml ）・ブランチ名・「`scheduled` は付けない」・正しく動いたときに見える形を書く（セッションから起動できるなら起動して結果を書き、頼まない）。結果を #700 にコメントする（閉じない）

## 止まる条件
- 上の「事実」と実物が食い違う（件数の見込みとの違いでは止まらず、実数を書く）
- #700 に他セッションの着手中コメントがある、または同じ節を作る未マージのブランチがある
- 未マージの work/ ブランチが、変えるジョブ・関数の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）。CHAT-1222-SLM-01（work/1222-slm）は runs-on と6節の見出しを変えている見込み（要確認）で、別の箇所なら止まらない
- シートか issue に書き込む処理が要る（この指示は読むだけ。#700 へのコメントを除く）
- ログ・morning.md に、件数・種別の記号・issue の URL 以外のシートの中身（人名・題・投稿など）か、ブックの ID を出す必要が出た
- 新しい Secret・トークン・権限・依存が要る
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから手動実行を起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。15分待っても空かなければ、起動せずに報告する

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4c924aef）: https://github.com/retroeater/mj-logs/tree/main/guide/4c924aef

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
