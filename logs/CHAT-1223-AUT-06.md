# CHAT-1223-AUT-06

- 着手日時: 2026-12-23
- 対象issue: #337
- ブランチ: work/1223-aut-sheets
- 着手時HEAD: 0c27379a3a

## 指示

【Claude作成】Claude Code 向け指示：シートから、作り直すページを機械的に引けるようにする（#337）
Chat-Ref: CHAT-1223-AUT-06
マージ: 条件つき承認
貼る時機: いつでも（CHAT-1223-AUT-05 は 2026-12-23 10:54 JST に cloudflare へ入り、完了している）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut-sheets を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut-sheets の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-aut-sheets を使う（マージ済みの work/1223-aut・work/1223-aut-wait・work/1223-aut-notice・work/1223-aut-result は使わず、origin/cloudflare から新しく分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
シートを1枚直したとき、どのページを作り直せばよいかが人の記憶に頼っていて、漏れると本番でページどうしが食い違う（#337）。（スプレッドシート, シート）から作り直すページを引けるようにする。後の指示で、シートの変更を検知して関係するページだけを作り直す仕組み（改善案の13番）がこの表を使う。
決定（2026-12-23、平野さん）

* 自動化の改善案20個の12番「シートと生成ページの対応表を作る（#337）」を採る（CHAT-1223-AUT-03 で docs/decisions/automation.md に記録済み。重ねて書かない）

前提（チャット側。平野さんの決定ではない）
事実（2026-12-23 に cloudflare の 0c27379 で確かめた）:

* 生成スクリプトのシートの読み取りは `scripts/lib/sheets.py`（`fetch_sheet`・`fetch_records`・`fetch_columns`・`fetch_table`・`fetch_csv`）を通る。`regenerate.py` は各ページを別のプロセスで動かし、読み取りを一時ディレクトリのキャッシュで共有する（`sheets_cache()`、#662）
* ページどうしの関係は `regenerate.py` の `SHARED_GENERATORS`（借りる生成スクリプト）と `RUN_LAST` のコメント（ほかのページの生成物を読むページ）にある。後者は機械で引ける形になっていない
* 同じ名前のシートが別のスプレッドシートにありうるので、鍵は（スプレッドシート, シート）の組（#337 の本文）
* docs/notes/static-generation.md「平野さんがシートを用意した・直した・移した・消したと言ったときのチャット側の指示」は、#337 の一覧ができたら `git grep` を一覧を引く形に置き換えると書いている

チャット側の案（同じ目的なら実物に合わせて変えてよい。選んだ理由をログに書く）:

* 各スクリプトに手で宣言させず、実際の読み取りを記録して作る（手の宣言は漏れるため）。キャッシュに当たった読み取りも数える
* 引き方: `python3 scripts/regenerate.py --sheet <シート名>`（同じ名前が複数のスプレッドシートにあれば分けて出す）でページの一覧を出し、`--list` は今の形のまま変えない（ワークフローが読むなら特に）
* 答えには、シートを直接読むページに加えて、それらの生成物を読むために続けて作り直すべきページも、分けて出す（例: title/ を作り直したら pro/）。輪になる組（live/ と title/、#690）は無限にたどらない
* 表は scripts/ の下のファイルに置き（公開しない）、週次の `all` のときに変わっていれば更新する。毎回コミットが増えない形にする。古くなったまま気づけないことが無いよう、表に無いページ・消えたページが分かる検査を足す
* 生成ページ以外の読み手（カレンダーの同期、確かめ、朝の報告など）は、表の対象外でよい。対象外であることを出力か文書に書き、`git grep` の手順はその分だけ残す
* ログには、スプレッドシートの ID を書かず、`scripts/` の定数名で呼ぶ

手順

1. #337 の state と着手中コメント、同じ論点の issue、未マージの work/ ブランチとの重なり（`scripts/regenerate.py`・`scripts/lib/sheets.py`・regenerate-page.yml）を確かめ、着手中のコメントを残す
2. 対応表を作る仕組みと引く口を作り、テストを足す（キャッシュに当たった読み取り、同じ名前のシートが2つの本にある、続けて作り直すページ、輪、表に無いページ、生成が失敗したページ）。生成物が変わらないことを、作業ブランチでの regenerate-page.yml の手動実行（`all`）で確かめ、できた表（シートごとのページ数と名前。スプレッドシートは定数名）をログに書く
3. 表が合っていることを、#337 の例（「帰り道」シート → `video_wayhome` と `wayhome_episodes`）と、ほかに3枚のシートで、コードを読んだ結果と突き合わせる。docs/notes/static-generation.md の上の節と docs/notes/github-actions.md を合わせ、全テスト・自己レビュー（docs/notes/self-review.md）・check-assets の手動実行の後、条件を満たせばマージして #337 を閉じる
4. docs/logs/CHAT-1223-AUT-05.md に、CHAT-1223-AUT-01 の経過と報告の写しが途中に混ざっている（1つ目の「## 経過」から1つ目の「## 報告」の終わりまで）。AUT-05 の分だけを残して消す（「## 指示」欄は変えない）。混ざった理由が分かれば書き、ほかの AUT のログに同じものが無いかも見る

止まる条件

* 上の「事実」と実物が食い違う、#337 に他セッションの着手中コメントがある、または同じものを作る未マージのブランチがある
* 作業ブランチの `all` で、この変更による生成物の差分が出る（シートの更新・日付による差分は除く。見分けた理由をログに書く）
* `all` の所要が、直近の `all` より1分以上延びる
* 未マージの work/ ブランチが、変える関数の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 新しい Secret・権限・依存・毎朝動くジョブが要る、シートへの書き込みが要る
* 手動実行は、スプレッドシートを読み書きする実行（ほかのセッションの分・ページの再生成を含む）が無いことを見てから起動する。15分待っても空かなければ、起動せずに報告する
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/994aeef7.md
