# CHAT-1130-DJA-01

- 着手日時: 2026-11-29
- 対象issue: #390, #426
- ブランチ: work/1130-dja
- 着手時HEAD: a27ab37

## 指示

【Claude作成】Claude Code 向け指示：道場部ゲストの同期で、照合の前に「別名」で名前を今の登録名に直す（12月分の「樫野凪」）
Chat-Ref: CHAT-1130-DJA-01
マージ: 承認済み（チャットで。条件は「止まる条件」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1130-dja の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1130-dja を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1130-dja origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#426 の2026年12月分の通知（2026-11-29 ごろ）で、12/18 の「樫野凪」が「プロ」シートの登録名と一致せず、21件すべてが書き込まれない。「樫野凪」は改名前の名前で、「別名」シートで今の登録名「かしのなぎ」に直せる。同期の照合の前に「別名」を通し、ほかのページ（最強戦・pro/・houou/ など）と同じ名寄せにする（#390）。

### 決定（2026-11-30、平野さん）
- 「樫野凪」は「別名」で「かしのなぎ」に変換できるはず（それで12月分を反映したい）
- マージは承認済み。条件: ① `scripts/tests/` のテストが通る ② 12月分の読み取り結果21件（下の表）のテストで「照合できない名前 0件・追加 21件」になり、12/18 がかしのなぎになる ③ 別名で「プロ」の登録名にならない名前（「連盟プロ以外」の人、どこにも無い名前）は、これまでどおり止まる
- 予定のタイトルは今の登録名にする（12/18 は「かしのなぎ（道場部）」）

### 前提（チャット側。平野さんの決定ではない）
- 今の照合: `scripts/sync_dojo_calendar.py` の `_sync_image()`（147〜148行目あたり）が `roster = _fetch_roster()` の後、`e.name not in roster` で一致しない名前を集める。「別名」は通していない（cloudflare の 499e20c で読んだ。着手時に確かめ、食い違えば止まる）
- 使う部品: `scripts/lib/name_book.load(warn)` が「プロ」（hidden=True）・「連盟プロ以外」・「別名」から `NameBook` を作り、`NameBook.resolve(written)` が `Resolved(current, written, renamed, is_pro)` を返す（`scripts/lib/names.py` の `resolve()`）。新しい読み方を作らずこれを使う。3シートとも同じスプレッドシート（ryoei.pro_選手）で、ワークフローは `SHEETS_READER_SA_KEY` を渡している（要確認）
- 直し方の案（実物に合わせて変えてよい）: 読み取った名前を `resolve()` で現在名にし、`is_pro` が真の現在名だけを照合済みとする。以後（照合・既存の予定との突き合わせ・タイトル・`extendedProperties` の name・X の ID・新規ゲスト・当月誕生日）は現在名で扱う。偽・None は今どおり「照合できない名前」（通知には読み取った名前を出す）。未定の語（`UNDETERMINED_WORDS`）の扱いは変えない
- 新規ゲストの判定は、過去の予定の名前（`_read_calendar()` の past_names）も `resolve()` で現在名に直して比べる（9月・10月に「樫野凪（道場部）」の予定があり、直さないとかしのなぎが新規と出る〈要確認〉）
- 「別名」の `訂正`（誤記）の行も同じく通す（読み違いが別名に登録済みなら寄る）。登録の無い読み違いは今どおり止まる
- `scripts/generate_pro_pages.py` が `sync_dojo_calendar._title_name()` を使う。`_title_name()` の形を変えるなら pro/ の生成への影響を確かめ、変えずに済むなら変えない
- 12月分の読み取り結果（#426 のコメントの「追加する予定」の21件。テストの入力に使う。NEW 表示は水都まりんのみ〈要確認。保存された読み取り結果ではなくコメントからの写し〉）:

| 日 | 名前 | 日 | 名前 | 日 | 名前 |
|---|---|---|---|---|---|
| 12-01 | 光岡舞織 | 12-10 | 瀬戸麻衣 | 12-21 | 木下遥 |
| 12-02 | 山脇千文美 | 12-11 | 魚谷侑未 | 12-22 | ともたけ雅晴 |
| 12-03 | 白銀紗希 | 12-14 | 優月みか | 12-23 | 内村翠 |
| 12-04 | 水都まりん | 12-15 | 滝沢和典 | 12-24 | 紺野真太郎 |
| 12-07 | 渡邉浩史郎 | 12-16 | 朝比奈ゆり | 12-25 | 藤原隆弘 |
| 12-08 | 川原舞子 | 12-17 | 桑田憲汰 | 12-28 | 白鳥翔 |
| 12-09 | 阿久津翔太 | 12-18 | 樫野凪 | 12-29 | 高宮まり |

- 書き込み済みの月の自動更新・保留の印・保存した読み取り結果の扱いは変えない。マージの後、12月分は平野さんが `sync-dojo-calendar.yml` を「カレンダーに書き込む」付きで手動実行して入れる（保存した読み取り結果で照合し直すので、Claude API は呼ばない。2026-11-01 の11月分と同じ形）
- この指示ではワークフローを手動実行しない（シートの読み書きもカレンダーの書き込みもしない）

## 手順
1. #390 に着手中のコメントを書く（本文・状態・ラベルは変えない）。前提の行番号・関数を確かめ、`git branch -r --no-merged origin/cloudflare` の各ブランチが `scripts/sync_dojo_calendar.py`・`scripts/tests/test_dojo_guest.py`・`docs/notes/dojo-guest-calendar.md` の同じ関数・節を変えていないか見る。
2. 同期に「別名」を通す。テストを足す: 12月分21件（`NameBook` を手で作る。「プロ」に表の20人とかしのなぎ、「別名」に 樫野凪 → かしのなぎ）で、照合できない名前 0件・追加 21件・12/18 のタイトルが「かしのなぎ（道場部）」になる。別名の先が「連盟プロ以外」の人・どこにも無い名前は照合できない名前になる。過去の予定の「樫野凪（道場部）」があるとき、かしのなぎは過去の予定から見て新規にならない。修正前のコードで、21件のテストが落ちることを先に確かめる。
3. `docs/notes/dojo-guest-calendar.md` の「完全一致で照合する」と書いた箇所（「突き合わせと書き込み」「分かっていること・注意」「(d)」の手順3の「改名」など）を、別名で今の登録名に直してから照合する形に置き換える。新しい文脈のサブエージェントに差分をレビューさせ（docs/notes/self-review.md）、条件を満たせば cloudflare へマージする。#426 には、マージ済みであることと、12月分は平野さんが「カレンダーに書き込む」付きで手動実行して入れることをコメントする（#390・#426 は閉じない）。

## 止まる条件
- 前提（照合の場所、`name_book.load()`・`NameBook.resolve()` の形）が実物と食い違う
- #390 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが同じ関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- マージの条件（決定の①〜③）を1つでも満たさない
- 同期のワークフロー（`.github/workflows/sync-dojo-calendar.yml`）を変える必要が出た（ワークフローの変更は作業ブランチでの手動実行が要るため、変えずに報告する）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足したテストの名前と、21件のテストの結果〈照合できない名前・追加の件数と12/18 のタイトル〉を表で書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-DJA-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- Chat-Ref の重複（`DJA` のコミット・ログ）: なし。work/1130-dja はローカル・リモートとも無く、origin/cloudflare（a27ab37）から作った
- 0. 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし

- 着手中のコメント: #390 https://github.com/retroeater/mj/issues/390#issuecomment-7257923447 。#390 に他セッションの着手中は無かった（最後は CHAT-1110-MDL-02 の完了）。#390・#426 とも open
- 前提の確認（a27ab37）: 照合は `_sync_image()` の147〜148行目 `roster = _fetch_roster()` / `e.name not in roster`。`name_book.load(warn)` と `NameBook.resolve(written)` → `Resolved(current, written, renamed, is_pro)` は前提どおり。「プロ」「連盟プロ以外」「別名」は同じスプレッドシート（`live.PLAYERS_SPREADSHEET_ID = pro_sheet.SPREADSHEET_ID`）で、`sync-dojo-calendar.yml` の「同期」の手順は `SHEETS_READER_SA_KEY` を渡している（yml は変えていない）
- 未マージの work/ ブランチ: `git branch -r --no-merged origin/cloudflare` の各ブランチで `git diff --stat origin/cloudflare...<b> --` 対象ファイル（sync_dojo_calendar.py・test_dojo_guest.py・dojo-guest-calendar.md・test_hidden_pros.py・name_book.py・names.py）の変更は0件
- 修正前のコードでの検査（テストを先に書いて回した）: AliasTest 4本中3本 FAIL。21件のテストは `AssertionError: Lists differ: ['樫野凪'] != []`。新規ゲストのテストは修正前でも通る（修正前は entry が「樫野凪」のままのため）。修正後に `_current_name` を恒等にすると落ちることを確かめた（過去の名前の正規化の検査として働く）
- 直したこと（e6c7a3892・9913aa1bf）:
  - `_fetch_roster()` を `_fetch_book()`（`name_book.load()`、在籍者の人数の検査は同じ。警告は stderr、summary.md に混ぜない）に置き換え、roster は `book.pros` から作る（X の ID が空なら None、前と同じ）
  - `resolve_entries()`: `resolve()` が `is_pro` の今の登録名を返す名前だけ照合済みとし、ほかは読み取った名前のまま「照合できない名前」にする。以後は今の登録名で扱う
  - `_current_name()`: 過去の予定の名前（新規ゲスト）・まだ書いていない月の既存の予定・書き込み済みの月の手で入れた予定を今の名前に直して比べる。同期が作った予定が改名前の名前なら今の名前に書き換える（タイトルは今の登録名、の決定に沿う。文書に書いた）
  - `_title_name()` は変えていない（generate_pro_pages.py に影響なし）。未定の語・保留・保存した読み取り結果の扱いは変えていない
  - `scripts/check_unused_names.py` の `NAME_RESOLVERS` に2関数を足した（`test_name_resolvers` が名前を解決する関数と表を比べて落ちたため。どちらも「外す:」）
  - `scripts/tests/test_hidden_pros.py` の `_fetch_roster` の検査を `_fetch_book` に合わせた
  - docs/notes/dojo-guest-calendar.md の「突き合わせと書き込み」「(d)」の手順3「分かっていること・注意」を、別名で直してから照合する形に置き換えた
- テスト: `python3 -m unittest discover -s scripts/tests` → `Ran 2366 tests` `OK`。workers は変えていない

| 足したテスト（`scripts/tests/test_dojo_guest.py` の `AliasTest`） | 結果 |
|---|---|
| test_12月分は樫野凪をかしのなぎに直して21件を足す | 照合できない名前 0件・追加 21件、12/18 のタイトル「かしのなぎ（道場部）」（`extendedProperties` の name も かしのなぎ） |
| test_過去の予定の改名前の名前は今の名前とみなし新規にしない | 新規ゲストは水都まりんのみ（NEW 表示 / 過去の予定になし） |
| test_まだ書いていない月に改名前の名前の予定があれば足さない | 12/18 に手で「樫野凪（道場部）」があれば追加 20件 |
| test_書き込み済みの月で改名前の名前の予定は手で入れたものは食い違いにせず同期のものは書き換える | 手入力: 食い違い 0・変更 0。同期の予定: 樫野凪 → かしのなぎ に書き換え |
| test_訂正の別名に登録済みの読み違いは登録名に寄る | 福島祐一 → 福島佑一 で照合済み |
| test_プロの登録名にならない名前は照合できない名前として止まる | 別名の先が「連盟プロ以外」・「連盟プロ以外」そのもの・未登録の3件が照合できない名前、`--apply` は止まり書き込み0件 |

- 自己レビュー（docs/notes/self-review.md、2回）:

| 指摘 | 扱い |
|---|---|
| 1回目: 書き込み済みの月の `plan_changes` で、手で入れた改名前の名前の予定が食い違いになる | 直した（9913aa1bf） |
| 1回目: カレンダーに予定がある場合の名寄せの検査が無い | 直した（9913aa1bf、2本足した） |
| 1回目: `NAME_RESOLVERS` の注記に、道場部の読み違いのためだけの「別名」（訂正）は使われていない登録に出てよいと書く | 直した（9913aa1bf、文書にも） |
| 1回目: `_fetch_book()` が画像の枚数分シートを読む（「別名」の警告も画像ごと） | 見送り（前の `_fetch_roster` と同じ回数。画像は多くて2枚で実害は小さい） |
| 2回目: 食い違いの通知の「カレンダー」の名前が、実際のタイトルでなく今の名前に直した後の名前になる | 見送り（日付は出るので実害は小さい。2回目の後に直すとマージできないため、#390 にコメントで移した） |

- マージ条件: ① テスト OK ② 21件のテストで照合できない名前 0件・追加 21件・12/18 がかしのなぎ ③ 「連盟プロ以外」の人・どこにも無い名前は止まる。すべて満たす
- マージ: `git push origin work/1130-dja:cloudflare` → `a27ab3715..693ab02fd`（直前に再 fetch して `merge-base --is-ancestor origin/cloudflare HEAD` が真）
- issue のコメント: #426 https://github.com/retroeater/mj/issues/426#issuecomment-7258036111 （マージ済み・12月分は平野さんの手動実行）、#390 https://github.com/retroeater/mj/issues/390#issuecomment-7258037132 （完了・見送った提案）

## 報告

- 状態: 完了
- ブランチ: work/1130-dja
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1130-DJA-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-dja
- 確認用URL: なし（ページ・生成物は変えていない。同期のスクリプトのみ）
- マージ: 済（693ab02fd、fast-forward）
- issue: #390, #426
- 判断が必要なこと: なし
- 未確認の項目: 12月分の本番の反映（平野さんが `sync-dojo-calendar.yml` を「カレンダーに書き込む」付きで手動実行する。照合できない名前 0件・追加 21件・12/18 かしのなぎ になるかはその実行で確かめる）。本番の「別名」シートに 樫野凪 → かしのなぎ の行があることはこのセッションから確かめていない（シートは読んでいない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 693ab02f）: https://github.com/retroeater/mj-logs/tree/main/guide/693ab02f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/693ab02f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a27ab371.md
