# CHAT-1208-BKS-06

- 着手日時: 2026-12-08
- 対象issue: #692
- ブランチ: work/1208-bks
- 着手時HEAD: （下の経過に書く）

## 指示

【Claude作成】Claude Code 向け指示：「mj_書籍」カレンダーの同期を戻す（今の「書籍」シートに合わせて直し、run-daily から毎朝動かす）
Chat-Ref: CHAT-1208-BKS-06
マージ: 承認済み（チャットで）。ただし下の「止まる条件」を1つでも満たさなければマージせず止まる
貼る時機: CHAT-1208-BKS-05 の完了または判断待ちの後（BKS-05 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-bks を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1208-bks origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
取り込みの衝突: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-BKS-05 の「判断が必要なこと」に答え、「書籍」シートの発売日から「mj_書籍」カレンダーの予定を作る同期（2026-09-22 に凍結、ワークフローは 2026-10-14 に削除）を戻す。メニューの「カレンダー」を作り替える新しいページ（LVP の系列）に mj_書籍を載せるため。

### 決定（2026-12-08、平野さん）
- 同期は毎日動かす: run-daily のジョブにする（BKS-05 の判断1。削除済みの同期を戻すこと〈CLAUDE.md の「新しいワークフローは平野さんの判断」〉を含めて承認）
- 予定の説明欄のリンク先は、楽天ブックスの商品ページ（pro/ の選手のページの書籍の面からリンクしている先と同じ）にする（判断2）
- 「書籍」シートの「表示」が N の行は予定から外す（判断3）
- 予定の形は凍結前のまま: 発売日の終日の予定（繰り返しなし）、タイトルは書名だけ、説明欄はリンク、表示は「空き時間」、載せるのは発売日が日まで入った本だけ（判断7）
- 「mj_書籍」は今すぐ一般公開にする（判断8。平野さんが画面で行う。この指示では行わない）
- 下の「止まる条件」に当たらなければ、プレビューの確認なしでマージしてよい。マージ後は翌朝の run-daily が初めて予定を書き込む

### 前提（チャット側。平野さんの決定ではない）
- 判断4・5・6・9・10 はチャット側の案（実物に合わせて変えてよい。変えたら理由をログに書く）:
  - 4: ISBN13 は数字だけ（`books.isbn_digits()` など、pro/・楽天の取得と同じ扱い）にそろえ、予定のキー（`isbn13`）にも使う
  - 5: 行数の範囲は books/ の `MIN_BOOKS`〜`MAX_BOOKS` から切り離す。楽天の取得（`fetch_rakuten_books.py`）・pro/ の生成と同じ読み方・止まる条件にそろえる（行数の大きな変化で止める仕組みが既にあればそれに合わせる）
  - 6: 見出しは同期に要る列（ISBN13・タイトル・発売日・表示）だけを照合する。「登録名」など books/ 専用の列には依らない（books/ の生成は凍結のまま触らない）
  - 9: `--delete-all`（凍結のための一括削除の経路）は、戻した後に使う場面が無いので消す
  - 10: docs/decisions/cloudflare.md の CHAT-1203-BKS-03 の行「見出しは『著者等』のままにし…」に、2026-12-03 に「登録名」へ変わった旨の置き換えの印を付ける（事実の更新。新しい判断ではない）
- 楽天のリンクは `data/rakuten_books.json` から取り、pro/ と同じ扱いにする: 取得日（`fetched_on`）から pro/ と同じ日数を過ぎたら楽天のリンクを使わない（説明欄からリンクを外す更新になる）、楽天に無い本（missing）はリンクなし。楽天の規約（docs/notes/books-covers.md「規約上の制約」）でクレジットの表記が要るなら、pro/ と同じ文言を説明欄に入れる（要確認）
- 予定は私的拡張プロパティ `ryoei=book` で絞り、手で足した予定には触らない・1回の削除が30件を超えたら止まる、は凍結前のまま
- run-daily に足すジョブは、誕生日・道場部ゲストの同期と同じ形（`workflow_call`、手動実行は dry-run だけ）にする。シートの読み取りが増えるので、docs/notes/github-actions.md「run-daily.yml」と #662 の決まり（並行で読む本の数）に合うかを確かめる
- カレンダー ID は変数 `BOOKS_CALENDAR_ID`。ID・サービスアカウントのメールアドレス・シートの ID はログに書かない。変数とサービスアカウントの「予定の変更権限」が今も有効かは、dry-run（`--compare`、書き込まない）で分かる見込み（BKS-05 では未確認）
- 文書: docs/notes/books-calendar.md を「凍結の記録」から「今の仕組み」に書き直し（凍結の経緯は短く残す）、docs/notes/books-freeze.md「再開するときに戻す手順」の 2・5 に、同期は 2026-12-08 に戻した旨を書く。docs/notes/github-actions.md の run-daily の並びと本の一覧に足す

## 手順
1. #692 に他セッションの着手中コメントが無いことを確かめ、着手中のコメントを書く。CHAT-1208-BKS-05 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1208-BKS-06` を足す。docs/notes/github-actions.md「ワークフローを変更したとき」を読む。
2. 同期のスクリプトと run-daily（と、要るなら git の履歴から戻した `sync-books-calendar.yml`）を、上の「決定」と「前提」のとおりに直し、テストを足して `scripts/tests/` を全部実行する。
3. スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。github-actions.md の手順で、作業ブランチの同期を手動実行の dry-run（書き込まない）で動かし、件数（追加・更新・削除・警告）と、追加する予定の全件の表（書名・発売日・リンクの有無）をログに書く。「止まる条件」に当たらなければ cloudflare へマージし、#692 に結果（件数・マージの SHA・翌朝の run-daily から書き込むこと）をコメントする。

## 止まる条件
- dry-run が実行できない、またはカレンダーを読めない（変数が無い・サービスアカウントの権限が無いなど。何が要るかを書いて止まる）
- dry-run の件数が、追加 = 「表示」が N 以外で発売日が日まで入った本の数（BKS-05 の見込み 108）と一致しない、または更新・削除・警告が1件でもある
- `scripts/tests/` のテストが1件でも失敗する
- 作業ブランチの差分（origin/cloudflare との比較）が、同期のスクリプト・その部品（`scripts/lib/` の読み取り）・テスト・run-daily と同期のワークフロー・上の「前提」の文書・docs/decisions の1ファイル・docs/logs/CHAT-1208-BKS-05.md・docs/logs/CHAT-1208-BKS-06.md と、取り込みで入るものの範囲を超える（books/ の生成・books/ の HTML・`data/rakuten_books.json`・pro/ の生成を変える必要が出たら止まる）
- run-daily に足すことで、#662 の決まり（シートを並行で読む本の数など）に反する
- 未マージの work/ ブランチが同期のスクリプト・run-daily の同じジョブの並び・docs/notes/books-calendar.md の同じ節を変えている、または取り込みで両立しない衝突になる（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 前提が実物と食い違い、決定のとおりに作れない
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-BKS-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1208-bks
- ログ: https://github.com/retroeater/mj/blob/work/1208-bks/docs/logs/CHAT-1208-BKS-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-bks
- 確認用URL: なし
- マージ: 未
- issue: #692
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f28dec89）: https://github.com/retroeater/mj-logs/tree/main/guide/f28dec89

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f28dec89/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f28dec89/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f28dec89/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f28dec89/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f28dec89/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f28dec89/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md
