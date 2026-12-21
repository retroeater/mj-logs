# CHAT-1221-SNR-14

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-fix
- 着手時HEAD: d30565add1

## 指示

【Claude作成】Claude Code 向け指示：X の数値の履歴【6】の消し方と止まり方を直し、2回目のレビューの提案5つを入れる（CHAT-1221-SNR-13 の続き。X API は呼ばず、シートにも書かない）
Chat-Ref: CHAT-1221-SNR-14
マージ: 承認済み（チャットで。条件は「止まる条件」）
貼る時機: いつでも（CHAT-1221-SNR-13 の判断待ちの後。SNR-13 と同じセッションでよい。2027-01-01 02:00 JST の月次より前にマージが済む必要がある）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-fix の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr-fix を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

目的
CHAT-1221-SNR-13 で入れた【6】X数値の履歴の仕組みを、平野さんの判断どおりに直し、1/1 の最初の月次の前に安全策をそろえる。
決定（2026-12-21、平野さん。CHAT-1221-SNR-13 の判断待ちへの回答）

* 一時の取得の失敗（応答に無い・取得できない）の人は、その月に【6】の行を消さず、翌月に回す。翌月も取れなければ消す。消すのは、非公開・凍結・アカウントなし・数値 ID が前と違う（別のアカウント）と分かった人、対象から外れた人、「ランキングに載せない」の印の人
* 「ランキングに載せない」の印の人の写真は、毎日の更新（【3】）で今までどおり取る（印は X の数値の取得・保存・ランキングだけに効く）。写真も止めてほしい人は【2】の X を「-」にする
* 印の列は今のまま文字の列として読む（コードは変えない）。印は「Y」などの文字で付ける（docs の注意と dry-run の人数の確かめのまま）
* 消す人が上限（20人か【6】にいた人の1割の多い方）を超えたときの確かめを、シートに書く前（【2】のアカウント名の書き換えの前）に移し、超えたら何も書かずに止まる。上限の値と、手動で上限を外す入口は足さない（20人を超える印は小分けの sync で通す）
* SNR-13 の2回目の自己レビューの提案5つ（【6】の1行目が空なら止める・【6】を消す直前に読み直す・`delete_rows` の docstring に【6】を足す・月次でも X API を呼ぶ前に上限を確かめる・「足す」の数え方をそろえる）をすべて入れる
* この指示のマージは、次の4つをすべて満たすことを条件に承認する: (1) テストがすべて通る（一時の失敗の人を残す・翌月も取れなければ消す・上限を超えたら何も書かずに止まる・提案の5つ。確かめる対象を外すと落ちることも確かめる） (2) 作業ブランチの dry-run（X API を呼ばず、シートに書かない）が成功し、対象が 800〜900人の内、消す予定の人数が 0 (3) ページの生成物に差分が出ない (4) 2027-01-01 02:00 JST の月次より前にマージが済む

前提（チャット側。平野さんの決定ではない）

* 仕組みと名前は SNR-13 のログの経過「4.」〜「6.」とマージ ef4ee2f63e にある（`scripts/fetch_x_metrics.py` の `HISTORY_HEADER`・`sync()`・月次の書く順【2】→【5】→【6】・上限の確かめ、`scripts/lib/sheets_write.py` の `delete_rows`、`scripts/tests/test_fetch_x_metrics.py` の `HistoryTest`・`MarksAndHistoryMainTest`）。実物と食い違えば止まる
* チャット側の案（実物に合わせて変えてよい）: 「翌月も取れなければ」は、【6】にその人の前の月の取得日の行が無いこと（前の月も一時の失敗で足されなかった）で見分けられる見込み。別の状態の列を足さずに済むなら、それを選ぶ
* 毎日の更新の止まり方・【2】の右端の「ランキングに載せない」の見出しの付き方は SNR-13 のとおりで、この指示では変えない
* この指示ではシートに書く実行も X API を呼ぶ実行もしない（dry-run だけ）。1/1 の月次が直した版で動く

手順

1. SNR-13 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SNR-14` を足す。#792 の state を REST で引く。上の「前提」の名前を実物で確かめる。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に `scripts/fetch_x_metrics.py`・`scripts/lib/sheets_write.py`・`docs/notes/sns-book.md` があるかを見る（CHAT-1221-SNR-12 の work/1221-snr-agg はマージしない集計なので、ログに書くだけでよい）
2. 決定の直しを入れ、テストを足す。`docs/notes/sns-book.md` の「履歴」（消す決まり・印・上限）を直した形に合わせる。自己レビューは docs/notes/self-review.md のとおり
3. 作業ブランチで `update-sns-book.yml` を mode `metrics`・`dry_run` 真で1回、mode `metrics`・sync 真・`dry_run` 真で1回実行し、X API を呼ばない・シートに書かない・対象が 800〜900人の内・消す予定が 0人を確かめる。ページの生成物の差分を確かめる。条件をすべて満たしたらマージし、#792 にログの `## 経過` を指してコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 前提の名前・形が実物と食い違う
* 未マージの work/ ブランチ（work/1221-snr-agg を除く）が `scripts/fetch_x_metrics.py`・`scripts/lib/sheets_write.py` の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 「翌月も取れなければ消す」を、【6】の列や別のシートを足さずに作れない（足さずに止まり、案を報告する）
* マージの条件（決定の (1)〜(4)）を1つでも満たさない（マージせずに止まる）
* dry-run の実行が X API を呼ぶ道筋に入る、またはシートに書く（呼ぶ前・書く前に止まる）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-14.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 1. 確かめ

- 指示欄の末尾の行が指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット・ログ・ブランチは無かった。`SNR` は最初の指示でない。#792 は open（REST）。他セッションの着手中コメントは無い（最後は SNR-13 の判断待ちのコメント）
- 前提の名前は実物（cloudflare d30565add1）にあった: `scripts/fetch_x_metrics.py` の `HISTORY_HEADER`・`sync()`・`update_history()`・`check_removal()`・`write_history()`、月次の書く順（`write_renames` → `check_removal` → `write_tab` → `write_history`）、`scripts/lib/sheets_write.py` の `delete_rows`、テストの `HistoryTest`・`MarksAndHistoryMainTest`
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で、cloudflare との差に `scripts/fetch_x_metrics.py`・`scripts/lib/sheets_write.py`・`docs/notes/sns-book.md` を含むものは無い。work/1221-snr-agg はリモートに無かった（CHAT-1221-SNR-12 のブランチは push されていない）
- SNR-13 のログの状態に `/ 続き: CHAT-1221-SNR-14` を足した（61d39c4026）

### 2. 実装（bb769621f3）

- 一時の取得の失敗: `temporary()`（`応答に無い` と `取得できない(…)`。`取得できない` は定数 `UNAVAILABLE` にした）。`history_pending()` が【5】の行から一時の失敗の人を集める（sync では X が今の【2】と違う人を除く）。`update_history(values, entries, pending, run_date)` は、pending の人の行を、前の回（【6】の run_date より前の最も新しい取得日）の行があれば消さずに残し（数「残す人」）、無ければ消す。前の回が無い（【6】に今回より前の日が無い）ときは残す。【6】の列や別のシートは足していない（止まる条件に当たらない）。run_date は月次は今日、sync は【5】の対象の行の取得日の最大。前の回を【6】に残る取得日から推すことは `簡略化:` に書いた（前の回が全員の失敗だった月は猶予が延びる）
- 上限の確かめ: (a) `check_removal_before_calls()` を【6】を読んだ直後（X API の前、dry-run・sync・limit でも）に置き、【6】にいて対象にいない人（対象から外れた・印の人）の数で見る (b) 月次は X API の後、`write_renames`（【2】）より前に、`renames` で組んだ下書きの【5】の行から【6】の更新を決めて全体で見る。【2】を書き換えなかった人は状態が 取得済み(アカウント名の変更)→取得済み・非公開(アカウント名の変更)→非公開 になるだけで、写すか・写す値は変わらないので、下書きの更新をそのまま書く。超えたら「シートのどれにも書かずに止めた」
- 提案の5つ: 【6】の1行目が空なら止める（`check_history` を `if values and ...` に）・`write_history` が消す直前に読み直して `table_mismatches` が空でなければ止める・`delete_rows` の docstring に【6】・X API の前の上限（上の (a)）・置き換え・足すを人数で数える
- 出力の履歴の行に「一時の失敗で残す n人」を足した
- `docs/notes/sns-book.md`「履歴」: 消す決まり（一時の失敗は翌月まで）・上限を2回見ること・入口が無いこと・小分けの sync・読み直し・印の効く範囲（写真は取る。止めるなら X を「-」）・印は「Y」などの文字
- テスト（`scripts/tests/test_fetch_x_metrics.py`）: `HistoryTest` に一時の失敗を1か月残す・前の回も取れなければ消す・同じ日のやり直し・前の回が無いとき・`temporary`/`history_pending`・人数で数える・1行目が空・X API の前の上限・読み直しで変わっていれば消さず足さない。`MarksAndHistoryMainTest` に対象外が多ければ X API を呼ばない（dry-run と書く実行）・取得の後に多ければ【2】も書かない・月次で一時の失敗を残す・2回続けば消す。`SyncTest` に一時の失敗の残し方と、月次の後の sync でも前の回が変わらないこと。既存の「【5】で止まっても一覧が出る」テストは、`build_rows` が2回呼ばれるようになったので2回目で落とす形に直した
- 確かめる対象を外すと落ちるか（scratchpad の写しで18件）: 一時の失敗を残さない・前の回を見ない・`>=` を `>`・前の回を今回の日を含めて取る・`取得できない` を一時に数えない・`応答に無い` を一時に数えない・月次で pending を渡さない・月次の run_date を空・sync で pending を渡さない・sync の run_date を大きく・pending の X の確かめを外す・上限の確かめを【2】の後へ・X API の前の確かめを外す・1行目が空を通す・読み直しを外す・行数で数える・対象外の数を 0・残す人を数えない。最初は「月次の run_date を空」「sync の run_date を大きく」の2件が落ちず、2回続いた人を消す月次のテストと、月次の後の sync のテストを足して18件すべて落ちた
- `python3 -m unittest discover -s scripts/tests`: 3748件 OK（skipped=1）。`node --test scripts/tests/js/*.test.js`: pass 363・fail 0

### 3. 作業ブランチでの確かめ（2abc38964e）

- 起動の前に、シートを読み書きする実行が無いことを見た（in_progress なし。queued は 12-07 からの「候補の調べもの」1件だけ）
- dry-run run https://github.com/retroeater/mj/actions/runs/50843070082 （mode metrics・dry_run 真）: success。`X_BEARER_TOKEN` は空。「対象: 857人」「ランキングに載せない(対象から外す): 0人」「【6】X数値の履歴: あり / 853行・853人」（X API の前の上限の確かめを通った）「dry-run: X API の呼び出し 0回。シート(【2】ID・【5】X数値・【6】X数値の履歴)にも書かない」
- sync の dry-run run https://github.com/retroeater/mj/actions/runs/50843092911 （sync 真・dry_run 真）: success。`X_BEARER_TOKEN` は空。「sync: X API の呼び出し 0回。【5】X数値から消す行(対象から外れた人): 0行」「履歴に写さない人: 4人(非公開 4)」「【6】X数値の履歴: 足す 0行・同じ取得日の置き換え 853行・消す 0行(0人)・一時の失敗で残す 0人 → 853行」「dry-run: シート(【5】X数値・【6】X数値の履歴)に書かない」
- check-assets run https://github.com/retroeater/mj/actions/runs/50843096628 （2abc38964e）: success
- 月次の dry-run は X API の前に分かる消す人の数を出していなかった（確かめを通ったことだけが分かる）。出力に足す（レビューの直しと一緒に）

### 4. 自己レビュー（1回目）と直し（e95f8d34a1）

- 1回目（新しい文脈のサブエージェント。対象 d30565add1..bb769621f3 の scripts・docs/notes）の指摘と扱い:
  - 直した（必須）: sync の中の上限の確かめを外してもテストが通った（既存のテストは【6】の21人が全員対象外で、X API の前の確かめで先に止まっていた）→ 21人とも対象にいて【5】では非公開の sync のテストを足し、止まる文で区別した。月次の「【5】を書く前に止まる」テストも、対象にいて取得で非公開の21人の形に直した
  - 直した（意図の確かめ）: 同じ月の別の日に月次をやり直すと、1日おいた2回目の失敗で消えた → 前の回を「今回より前の月の最も新しい取得日」にした（決定の「翌月」に合わせた）。月次の dry-run に消す予定の人数が出なかった → X API の前に「【6】にいて対象にいない人(取得の前に分かる消す人): n人(上限 m人)」を出す。`--limit` でも X API の前の確かめが止めていた → `--limit` は書かないので見ない
  - 直した（提案）: sync の一時の失敗で X の違いを見ることのテスト・2つ以上の行を持つ人を最新の行で判定することのテストを足した。出力の「足す」「置き換え」を「人」で数える文にした。docs に、X API の前の確かめが動く場面と、数値 ID で引き直して応答に無かった人も一時の失敗に入ることを書いた
  - 直さない（提案）: 取得日の形を `check_history` で確かめる（機械は RAW で YYYY-MM-DD を書く。手で日付の型にされると数で返り、その人は消えない側にずれる）
- 確かめる対象を外すと落ちるか: 前の18件に、月で比べない（2通り）・sync の上限の確かめを外す・最新でなく最古の行で見る・sync の pending に X を渡さない・`--limit` でも確かめる・人数を出さない を足した24件。すべて落ちた
- `python3 -m unittest discover -s scripts/tests`: OK（skipped=1）

### 5. 直した版での確かめ（997b427f0d）

- 起動の前に、シートを読み書きする実行が無いことを見た（queued は 12-07 からの「候補の調べもの」1件だけ）
- dry-run run https://github.com/retroeater/mj/actions/runs/50845007861 （mode metrics・dry_run 真）: success。`X_BEARER_TOKEN` は空。「対象: 857人」「ランキングに載せない(対象から外す): 0人」「【6】X数値の履歴: あり / 853行・853人」「【6】X数値の履歴にいて対象にいない人(取得の前に分かる消す人): 0人(上限 86人)」「dry-run: X API の呼び出し 0回。シート(【2】ID・【5】X数値・【6】X数値の履歴)にも書かない」
- sync の dry-run run https://github.com/retroeater/mj/actions/runs/50845029007 （sync 真・dry_run 真）: success。`X_BEARER_TOKEN` は空。上と同じ「取得の前に分かる消す人: 0人(上限 86人)」、「sync: X API の呼び出し 0回。【5】X数値から消す行(対象から外れた人): 0行」「履歴に写さない人: 4人(非公開 4)」「【6】X数値の履歴: 足す 0人・同じ取得日の置き換え 853人・消す 0行(0人)・一時の失敗で残す 0人 → 853行」「dry-run: シート(【5】X数値・【6】X数値の履歴)に書かない」 → 条件 (2)（800〜900人の内、消す予定 0人）を満たす
- check-assets run https://github.com/retroeater/mj/actions/runs/50845033306 （997b427f0d）: success

### 6. 自己レビュー（2回目）

- 2回目（新しい文脈のサブエージェント。対象 bb769621f3..e95f8d34a1 の scripts・docs/notes）: 必須なし。1回目の直し5点は、外すと落ちること（別に13件の変異）を確かめた。12/21 → 1/1 → 1/2 のやり直し → 2/1、月次の後の sync、run_date が空のときは意図どおり
- 意図の確かめ（コードは変えず、平野さんの判断へ回す。2回目の後にコードを変えるとレビューを経ない版になるため）:
  1. 前の回は月で決めるが、その人の最も新しい行は日で比べる。同じ月に2回書いた（例: 1/1 と 1/2）後の月次（2/1）で一時の失敗の人は、後の回（1/2）で取れていなければ、前の回（1/1）で取れていても消える。1/1 の月次には効かない（【6】の12月の日は 12/21 だけ）。月で比べる直し（`latest[name][:7] >= previous[:7]`）にするか。docs は今のコードの形に言い方をそろえた（docs のみ、5c6f776427）
  2. 月次で【2】の X が手で別のアカウントに直され、新しい ID の取得が一時の失敗だったとき、前のアカウントの行は1か月残る（新しい数値 ID が分からないので別のアカウントと分からない。翌月も取れなければ消える）
- 提案（直さない）: 取得日の形（YYYY-MM-DD）を `check_history` で確かめる（手で `2027/01/01` や日付の型にされると、一時の失敗が続く間その人の行が消えない）・sync のテストでも同じ月の別の日の行がある場面にする

### 7. ページの生成物の確かめとマージの前の確かめ

- 1回目の比べ run https://github.com/retroeater/mj/actions/runs/50845474764 （997b427f0d、all・dry_run・compare_ref origin/cloudflare）: 「再生成で変わったファイル（34 件）」「中身の違うもの 17 件」（index.html・pro/ の各ページなど3行ずつ）。作業ブランチの元 d30565add1 より後に cloudflare に入った生成の変更（ICO の sizes など、118f84d28b・37519e8d56）が作業ブランチに無かったため
- origin/cloudflare（74027c1572 まで）を取り込んだ（443a2ee8a8、衝突なし）。取り込んだ後も `python3 -m unittest discover -s scripts/tests` OK（skipped=1）、`node --test scripts/tests/js/*.test.js` pass 363・fail 0
- 2回目の比べ run https://github.com/retroeater/mj/actions/runs/50847131834 （443a2ee8a8）: 「再生成で変わったファイル（33 件）」「中身の違うもの 2 件」: `quiz/2027-01-05/index.html (4 行)`・`quiz/ogp/2027-01-05-fac16167.png (片方にだけある)`。run の途中で日本時間の日付が 12-22 になり、「今日の一問」の先14日に 2027-01-05 が入った日のページと画像
- 確かめ（この差分なしの版）run https://github.com/retroeater/mj/actions/runs/50848574442 （ref cloudflare 74027c1572、同じ入力）: 「再生成で変わったファイル（33 件）」「中身の違うもの 2 件」で、同じ2件（`quiz/2027-01-05/index.html (4 行)`・`quiz/ogp/2027-01-05-fac16167.png (片方にだけある)`）。この差分を含まない cloudflare どうしの比べでも出るので、比べ方による差（新しい日のページの画像を compare_ref の側で描かない）で、この差分によるものではない → 条件 (3)（この差分で生成物に差が出ない）を満たすと判断した
- check-assets run https://github.com/retroeater/mj/actions/runs/50847135483 （443a2ee8a8）: success
- 未マージの work/ ブランチで `scripts/fetch_x_metrics.py`・`scripts/lib/sheets_write.py` を変えるものは無い（取り込みの後にもう一度見る）

### 8. マージ

- `git push origin work/1221-snr-fix:cloudflare`（74027c1572..aab46a8344）。push の前に aab46a8344 で check-assets run https://github.com/retroeater/mj/actions/runs/50850699194 success・`merge-base --is-ancestor` 真。2027-01-01 02:00 JST より前 → 条件 (4)
- check-runs: 「Workers Builds: mj」「mj-ask」「mj-hit」「mj-pros-redirect」success・check success。「mj-scheduler」は確かめた時点で実行中（本番の見え方は確かめていない。ページは変えていない）
- この指示ではシートに書く実行も X API を呼ぶ実行もしていない（作業ブランチの dry-run 4回と、生成物の比べ3回だけ）。1/1 の月次（run-monthly）が直した版で動く

## 報告

- 状態: 判断待ち / 続き: CHAT-1222-SNR-15
- ブランチ: work/1221-snr-fix
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-14.md
- 比較URL: https://github.com/retroeater/mj/compare/d30565add1...aab46a8344
- 確認用URL: なし（ページは変えていない。この差分による生成物の差は 0）
- マージ: 済（aab46a8344）
- issue: #792
- 判断が必要なこと:
  - 同じ月に2回書いた（例: 1/1 の月次と 1/2 のやり直し）後の翌月（2/1）に一時の失敗の人は、後の回（1/2）で取れていなければ、前の回（1/1）で取れていても消える（前の回は月で決め、その人の最新の行は日で比べるため）。1/1 の月次には効かない。月で比べる形に直すか（直すなら1行とテスト1本。2回目のレビューの後なのでこの指示では直していない）
  - 月次で【2】の X を手で別のアカウントに直し、新しい ID の取得が一時の失敗だった人の前のアカウントの行は、1か月残る（新しい数値 ID が分からないため。翌月も取れなければ消える）。この扱いでよいか
  - 2回目のレビューの提案（取得日の形〈YYYY-MM-DD〉を確かめて止める・sync のテストに同じ月の別の日の場面を足す）を次の指示で入れるか
- 未確認の項目:
  - ページの生成物の比べで、この差分を含まない cloudflare どうしでも出る2件（`quiz/2027-01-05/index.html`・`quiz/ogp/2027-01-05-fac16167.png`、新しい日のページの画像を compare_ref の側で描かない）があった。条件 (3) は「この差分による差が 0」と読んで満たすと判断した（経過「7.」）
  - 一時の失敗の残し方・上限の止まり方は、実物では 1/1 の月次で初めて動く（作業ブランチでは dry-run だけ）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj aab46a83）: https://github.com/retroeater/mj-logs/tree/main/guide/aab46a83

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/aab46a83/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6d4bd28d.md
