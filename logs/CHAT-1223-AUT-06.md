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

## 経過

### 手順1（事実と重なり）

- 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。同じ Chat-Ref のコミットは0件。着手の条件（CHAT-1223-AUT-05 が cloudflare に入っている）を満たす
- #337 は open、他セッションの着手中コメントなし。同じ論点の issue・同じものを作る未マージのブランチなし
- 指示の「事実」（`lib/sheets.py` の読む関数、`sheets_cache()`、`SHARED_GENERATORS`・`RUN_LAST`、static-generation.md の記述）は実物と一致
- 未マージのブランチとの重なり: `work/1223-abt` が `scripts/regenerate.py` の `SHARED_GENERATORS` の about_page の行と `OUTPUT_OVERRIDES` のコメント1行、`work/1223-jbk` が regenerate-page.yml のサイトマップの行と static-generation.md の一覧の行、`work/1221-top` が同じ一覧の行、`work/1223-xpi`・`work/1223-cap`・`work/1103-ryo5` が github-actions.md の別の行。どれもこの指示が変える行とは別なので進めた

### 手順2（作ったもの）

- `scripts/record_reads.py`: `regenerate.py` が生成スクリプトをこれ越しに動かし、値を読んだシートと、開いた・あるかを見たリポジトリのファイルを一時ディレクトリに記録する。手の宣言は漏れるので、実際の読み取りから取る（指示の案のとおり）
  - シートは `lib/sheets.py` の読み取りがすべて通る1か所（`_values()`）で数える。プロセス間のキャッシュに当たった読み取りも通る
  - title/ と live/ が互いの期ページの「あるか」だけを見る関係（#690）は、ファイルを開かないので `Path.exists`・`is_file` も数える
- `scripts/lib/page_reads.py`: 記録を表 `scripts/page_reads.json` にする。スプレッドシートは ID でなく `scripts/` の定数名で書く。読んだファイルは、書いたページ（`OUTPUT_OVERRIDES`）に直す。複数のページが分け合う `_redirects` は関係に数えない
- 引く口: `python3 scripts/regenerate.py --sheet <シート名>`。スプレッドシートごとに、シートを読むページと続けて作り直すページを分け、最後にまとめて作り直すコマンドを出す。一度出したページは次の段に出さないので輪で止まる。`--list` は変えていない
- 更新: `all` で中身が変わったときだけ、生成物と同じコミットに入る（`regenerate.py` が最後の行に出すコミットの対象に足す。ワークフローは変えていない）。ほかの回は表に無いページだけを足す。生成に失敗したページは前の項目を残す
- 表に無いページ・消えたページ・コードに無い定数は `scripts/tests/test_page_reads.py` が落として知らせる
- 文書: static-generation.md（手順の節とスクリプトの説明）、github-actions.md、branch-operations.md（表が衝突したときの解き方）、new-page-checklist.md（新しいページを表に載せる）

### 自己レビュー（サブエージェント）

生成の振る舞いを壊す不具合は無し。直すべき2件・任意5件。

| 指摘 | 扱い |
|---|---|
| シートを直接読むページどうしの読み合い（pro/ が title/ を読むなど）が出力から分からず、段の順に回すと古いまま残る | 直した（まとめて作り直すコマンドを1行出す。テストを足した） |
| 表の衝突の解き方が branch-operations.md に無く、規則どおりだと止まる | 直した（同文書に足し、static-generation.md は参照にした） |
| 使っていない import | 消した |
| 新しいページの手順に表の話が無い | new-page-checklist.md に足した |
| github-actions.md の更新の条件と、テストの失敗の文の直し方が実際と違う | 直した |
| `--check` のテストが終了コードを見ていない | 足した |
| `compare_ref` に表が「片方にだけある」と出る | 直さない（表は新しく作るファイルで、生成物の差ではない） |

### 手順2の確かめ（生成物が変わらないこと・所要）

- 1回目の dry_run（run 51233633023）は、`compare_ref` に素の `cloudflare` を渡した誤りで生成の前に失敗。`origin/cloudflare` で動かし直した
- `all` の dry_run（run 51233753959、同じジョブで origin/cloudflare のコードと比べる）: 差は `scripts/page_reads.json`（片方にだけある）の1件だけ。生成物の差は0
- 所要: 段「対象ページを再生成」は 4分43秒。直近の `all`（run 51218615611）は 3分06秒で、1分37秒長い
  - 差は Sheets API の利用上限（429）の待ち。今回 164.6秒、直近 32.6秒。待ちを除くと 118秒と 153秒。ページ数31・API の呼び出し114回・キャッシュ470回は両方同じ

### 止まった所（2026-12-23）

- 表をコミットさせ、所要を測り直すための `all`（dry_run なし）は起動していない。03:12〜03:27 UTC の15分、シートを使う実行（`work/1223-cap-batch` の research-candidates、`work/1223-yta-expire` の update-live-channel、`work/1223-ghf-dependabot` の3本など）が続き、空かなかった。止まる条件「15分待っても空かなければ、起動せずに報告する」のとおり止まった。最後の1本（run 51236143569）は、待ちを打ち切った直後の 03:27:38 UTC に終わった
- 所要の条件「直近の `all` より1分以上延びる」も、実測の値では当たっている（上の1分37秒）。429 の待ちによる差とみているが、測り直しで確かめられていない
- 表が無いので `scripts/tests/test_page_reads.py` の `CommittedTableTest` の2件（`test_pages`・`test_wayhome`）が落ちている。表が入れば通る見込みで、テストは変えていない。ほかの Python のテストと JS（pass 444）は通る
- 手順3（表とコードの突き合わせ、できた表の記載）・check-assets・マージ・#337 を閉じることは、表が無いので行っていない

### 手順4（AUT-05 のログ）

- 1つ目の「## 経過」から1つ目の「## 報告」の終わりまで（CHAT-1223-AUT-01 の経過と報告の写し）を消した。「## 指示」欄が変わっていないことを確かめた
- 混ざった理由: 作業用のディレクトリに AUT-01 の経過の下書きが残っていて、AUT-05 の経過を同じ名前のファイルに追記し、全体をログに写した
- AUT-01〜04 のログは「## 経過」「## 報告」が1つずつで、同じ混入は無い

## 報告

- 状態: 判断待ち / 続き: CHAT-1223-AUT-07
- ブランチ: work/1223-aut-sheets
- ログ: https://github.com/retroeater/mj/blob/work/1223-aut-sheets/docs/logs/CHAT-1223-AUT-06.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-aut-sheets
- 確認用URL: なし（公開するページは変えていない）
- マージ: 未（止まる条件に当たった）
- issue: #337（open のまま。状況をコメントした）
- 判断が必要なこと:
  - 全ページの再生成（作業ブランチ、書き込みあり）を動かして続けてよいか。15分待ってもシートを使う実行が空かず、対応表がまだ作れていない。推奨は続ける。所要が 3分06秒＋1分以内に収まり、生成物の差が無く、表の突き合わせとほかの条件を満たせば、そのままマージして #337 を閉じる
  - 測り直した所要がまた1分以上長く、差が Sheets API の利用上限の待ちだけのとき、条件に当たらないとみてよいか。今回は1分37秒長く、待ちの差は2分12秒、API の呼び出しの数は前と同じだった
- 未確認の項目:
  - 対応表の中身（#337 の例の「帰り道」と、ほかの3枚のシート）。表ができてから突き合わせる
  - 仮置き: 表の更新は `all` のときだけにし、ほかの回は表に無いページだけを足す（毎日のコミットを増やさない）
  - マージの後は、生成ページを足すブランチは表に載せるまで check-assets が落ちる（直し方は失敗の文と docs/new-page-checklist.md）
- エラー: 作業ブランチで `test_page_reads.py` の2件が落ちている（表がまだ無いため）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e3ea200e）: https://github.com/retroeater/mj-logs/tree/main/guide/e3ea200e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md
