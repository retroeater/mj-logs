# CHAT-1208-BKS-05

- 着手日時: 2026-12-08
- 対象issue: #692
- ブランチ: work/1208-bks
- 着手時HEAD: e0183010

## 指示

【Claude作成】Claude Code 向け指示：「mj_書籍」カレンダーの同期を戻す前の調べ（今のシートで同期が動くか・公開設定・置き場所・使用量）。変更はログだけ Chat-Ref: CHAT-1208-BKS-05 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（調査だけの指示） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-bks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-bks を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1208-bks origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「mj_書籍」カレンダーの予定を「書籍」シート（`scripts/lib/other_book.py` の `SPREADSHEET_ID` のブック）から自動で作る仕組み（2026-09-22 に凍結、ワークフローは 2026-10-14 に削除）を戻す。その前に、今の実物で何が動き何を直す必要があるかを調べ、平野さんに聞く判断の材料をそろえる。この指示ではコード・ワークフロー・カレンダー・シートを変えない。
決定（2026-12-08、平野さん）

* 「mj_書籍」の予定を「書籍」シートから自動で作るようにする（LVP のチャットで平野さんが要望。メニューの「カレンダー」を作り替える新しいページに、今の埋め込みの6つと mj_書籍の7つを載せるため）
* 予定の形・実行の頻度・置き場所・再開の時機はまだ決まっていない（この調べの後に平野さんに聞く）

前提（チャット側。平野さんの決定ではない）

* 同期の仕組みと戻し方は docs/notes/books-calendar.md・docs/notes/books-freeze.md「再開するときに戻す手順」の2・5。誕生日（sync-birthday-calendar）・道場部ゲスト（sync-dojo-calendar）は今は run-daily から呼ばれている（docs/notes/github-actions.md）
* LVP の伝言（2026-12-08）で分かっていること: `scripts/sync_books_calendar.py` は残っていて `lib/other_book` と `generate_books_pages` を読む。カレンダー ID は変数 `BOOKS_CALENDAR_ID`。今のシートは ISBN13 にハイフンが入り約110行、著者の列の見出しは「著者等」、「表示」の列がある（`other_book.BOOK_HIDDEN`）（いずれも要確認）
* カレンダー ID・シートの ID・サービスアカウントのメールアドレスはログに書かない（公開の mj-logs に写るため。変数名・定数名で呼ぶ）
* 鍵の要る読み取りは docs/notes/cloud-sessions.md「鍵」の方法で行う。この指示のために新しいワークフロー・Secret・変数を作らない。読めない項目は「未確認」として、読むのに何が要るかを書く

手順

1. #692 に他セッションの着手中コメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。`scripts/sync_books_calendar.py` が `generate_books_pages`・`lib/other_book` から何を読むか（見出しの照合・行数の範囲・ISBN13 の形の検査・発売日の形・「表示」の扱い・説明欄の URL の組み立て）を、関数名と行番号つきでログに表で書く。今の「書籍」シートで動かしたとき（dry-run）に止まる箇所・直す必要がある箇所を、実物を読めればその結果で、読めなければコードと docs から見込みで（見込みと明記して）書く。読めたら、行数・「表示」が N の行数・発売日が日まで入っている行数（N 以外のうち）・ISBN13 の重複と空の件数を表に書く。
2. 次を確かめてログに書く: (a) 「mj_書籍」が一般公開になっているか（カレンダーの公開用の iCal の URL を ID を伏せて取得して、200 か 404 かなど。確かめられなければ、平野さんが画面で見る場所の手順を書く）、(b) `BOOKS_CALENDAR_ID` と、サービスアカウントの「予定の変更権限」の共有が今も有効か（読めれば。予定の件数も）、(c) 予定の説明欄のリンク先 `https://ryoei.pro/books/<ISBN13>.html` が、今のシートの ISBN13（ハイフン入り）から組み立てると今の books/ のファイル名と合うか（合わない件数）。
3. 置き場所の選択肢（A: run-daily のジョブ、B: run-weekly のジョブ、C: 単体の定期実行、ほかにあれば）ごとに、Actions の使用量の見積もり（sync-birthday-calendar の最近の run の所要時間から、月の分数）と、docs/decisions/automation.md・operations.md の運行の決まりとの合い方を、表で書く。最後に、平野さんに聞く必要がある判断を「判断が必要なこと」に1つずつ、選択肢と事実を添えて並べる（推奨は書かなくてよい）。

止まる条件

* #692 に他セッションの着手中コメントがある
* 調べのために、コード・ワークフロー・カレンダーの予定・シートを変える必要が出た（変えずに、何が要るかを書いて止まる）
* 前提が実物と大きく食い違い、調べの対象が変わる（例: `sync_books_calendar.py` が無い）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-BKS-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし（`git log --all --grep`）。`BKS` は CHAT-1203-BKS-03・04 で使用済みの同じ系列（最初の指示ではないので識別子の重複には当たらない）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。0章: 「指示」欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- #692: open。他セッションの着手中コメントなし（最後は 2026-12-04 の申送り）。着手中のコメントを書いた（issuecomment-7501647620）
- 作業ブランチ: `origin/work/1208-bks` は無かったので `git checkout -b work/1208-bks origin/cloudflare`（e0183010）
- 前提との食い違い（調べの対象は変わらないので止まらない）: 指示文の「著者の列の見出しは『著者等』」は古い。今の見出しは「登録名」（2026-12-03 に平野さんが変更、docs/notes/books-freeze.md「見出しの現状」・`generate_pro_pages.BOOK_NAME`。下の 2026-12-06 の run でも「登録名」）

### 読み取りの手段

- コンテナには `SHEETS_READER_SA_KEY` が無くシートを読めない（docs/notes/cloud-sessions.md「鍵」）。新しいワークフローを起動・作成せず、**既存の run のログ**から数えた
  - check-sheets-reader（入力 headers 真）run 47597953960（2026-12-06 02:23 UTC、work/1206-prp-table2）: 「書籍」タブの見出しと「表示」の値ごとの行数
  - run-weekly run 47682527571（2026-12-06 18:00 UTC、cloudflare）: 楽天の書影の取得（`fetch_rakuten_books.py`）と pro/ の生成の出力
  - run-daily run 47897268749（2026-12-07 19:00 UTC、cloudflare）: pro/ の生成の出力（「書籍」シートの行数）
  - `data/rakuten_books.json`（cloudflare、fetched_on 2026-12-06。requested 108・found 70・missing 38）
- `sync_books_calendar.py` の dry-run そのものは動かしていない（動かすワークフローは 2026-10-14 に削除済みで、戻すとワークフローを変えることになるため）。下の「dry-run の見込み」はコードと上の実測からの**見込み**

### 手順1: sync_books_calendar.py が読むもの

| 項目 | 読む先（関数・行） | 中身 |
|---|---|---|
| シートの場所 | `fetch_books()` L211-214 → `other_book.SPREADSHEET_ID`（other_book.py L5）・`books.SHEET_NAME`（generate_books_pages.py L44、「書籍」） | `lib/sheets.fetch_records()`（sheets.py L152）で読む |
| 見出しの照合 | `fetch_books()` L212 → `books.BOOK_HEADERS`（generate_books_pages.py L47-50）→ `sheets.header_indexes()`（sheets.py L174） | 必須10列「ISBN13・原題・タイトル・著者・出版社・発売日・紙ASIN・Kindle ASIN・校正・備考」。欠け・重複で ValueError |
| 行数の範囲 | `fetch_books()` L213 → `books.check_rows()` L173-174・`MIN_BOOKS, MAX_BOOKS`（L90、150〜300） | 範囲外で ValueError |
| ISBN13 の検査 | `books.check_rows()` L176-181 | 空・重複（**シートの文字列のまま**比べる）で止まる。13桁かの形の検査は無い。`books.isbn_digits()`（L165、ハイフンを外す）は**使っていない** |
| タイトル | `books.check_rows()` L183-185 | 空で止まる |
| 発売日の形 | `books.check_rows()` L187-189（`books.RELEASE_DATE_RE` L81）＋ `select_books()` L51-71（自前の `RELEASE_DATE_RE` L44 と `datetime.date` で実在の日か） | check_rows は全行が `YYYY-MM-DD` でないと止まる。select_books は形違い・実在しない日を警告にして載せない（check_rows が先に止めるので実際は通らない） |
| 文字化け | `books.check_rows()` L191-194（`BAD_CHARS_RE` L92） | 読んだ10列のどこかに置換文字・制御文字があれば止まる |
| 2回読み | `read_twice()` L202-208 | 2回の結果が違えば止まる |
| 「表示」の扱い | **扱っていない**（`other_book.BOOK_SHOW`・`book_shown()` L9-15 を読まない。`BOOK_HEADERS` に「表示」も無い） | 「表示」が N の行も検査の対象になり、予定にも載る |
| 説明欄の URL | `event_body()` L74-83・`BOOK_URL`（L37 `https://ryoei.pro/books/{isbn13}.html`） | シートの ISBN13 の文字列をそのまま入れる。私的拡張プロパティ `isbn13` も同じ文字列（L82） |
| カレンダー ID | `main()` L122・L131-134（`BOOKS_CALENDAR_ID`） | 未設定なら `--compare` は何もせず正常終了 |
| 削除の上限 | `MAX_DELETES`（L47、30） | 超えたら止まる |

### 手順1: 今の「書籍」シート（実測、2026-12-06〜07 の run）

| 項目 | 値 | 出どころ |
|---|---|---|
| 見出し | A:ISBN13 / B:原題 / C:タイトル / D:登録名 / E:出版社 / F:発売日 / G:紙ASIN / H:Kindle ASIN / I:校正 / J:表示 / K:備考 | check-sheets-reader 47597953960 |
| 行数（見出しを除く） | 110 | 同（グリッド111行）・run-daily 47897268749「110行（『表示』が N の行 2）」 |
| 「表示」が N の行 | 2（Y 108、空 0） | 同 |
| N 以外のうち発売日が日まで入っている（YYYY-MM-DD かつ実在の日）行 | 108 / 108 | pro/ の生成（`book_table()`）は ISBN13・タイトル・発売日 YYYY-MM-DD のどれかが無い行を警告するが、run-weekly・run-daily とも警告0件 |
| N 以外の ISBN13 の空 | 0 | `fetch_rakuten_books.check_isbns()` は空で止まるが止まらず「108件を照会します」 |
| N 以外の ISBN13 の重複（数字だけにして） | 0 | 同（重複で止まる）。数字だけで重複が無いので、文字列のままでも重複は無い |
| N 以外の ISBN13 が13桁の数字（ハイフンを外して） | 108 / 108 | 同（13桁でない行は警告して飛ばすが警告0件、requested 108） |
| N の2行の発売日・ISBN13・文字化け | 未確認 | どの run も N の行を検査の前に外している |
| ISBN13 にハイフンが入る行の数 | 未確認（入っている行があることは CHAT-1203-PRP-49 で楽天の API が HTTP 400 を返して判明。全行かは不明） | 値を出す run が無い |

### 手順1: 今のシートで dry-run（既定、API を呼ばない）を動かしたとき（見込み）

1. **最初に止まる: 見出しの照合**（`fetch_books()` L212）。`BOOK_HEADERS` の「著者」がシートに無い（今は「登録名」）→ `ValueError`（欠けている: ['著者']）。ほかの9列はある
2. 1を直しても **行数で止まる**（`check_rows()` L173）。110行が `MIN_BOOKS` 150 未満
3. 2を直しても、**N の2行の中身次第で止まりうる**（発売日の形・ISBN13 の空・文字化け。N の行も検査に入るため）
4. 止まらなくなった後に直す必要がある箇所（止まらないが結果が違う）:
   - 「表示」が N の2冊も予定に載る（`book_shown()` を使っていない）
   - ISBN13 にハイフンがある行は、説明欄の URL が `books/978-4-….html` の形になり、books/ のファイル名（数字だけ）と合わない。予定のキー（`isbn13`）もハイフン入りになる
5. 予定の件数（見込み）: N を外すなら108件、外さないなら110件（N の2行が検査を通る場合）。カレンダーは凍結時に全削除したので、初回はすべて追加の見込み

### 手順2

(a) 「mj_書籍」の一般公開: **未確認**。

- カレンダー ID は GitHub Variables の `BOOKS_CALENDAR_ID` にだけあり、セッションからは読めない（`GET /repos/…/actions/variables/BOOKS_CALENDAR_ID` はプロキシが HTTP 403「Access to this GitHub Actions path is not permitted」）。リポジトリ（作業ツリーと凍結時のコミット ea8b86a1）にも mj_書籍 の ID は無い（あるのは今の埋め込みのカレンダーの ID だけ）
- このセッションの Google カレンダーの接続（`list_calendars`）の一覧にも「mj_書籍」は無い（接続しているアカウントが所有・登録していない）
- 平野さんが画面で見る手順: Google カレンダー（PC）→ 左の「マイカレンダー」の「mj_書籍」の「︙」→「設定と共有」→「予定のアクセス権限」の「一般公開して誰でも利用できるようにする」にチェックがあるか。同じ画面の「カレンダーの統合」に「iCal 形式の公開 URL」がある（チェックが無いと、その URL は誰でも読めない）。docs/notes/books-calendar.md「設定手順」(a) は「この時点では一般公開の設定も不要」としていたので、作ったときは非公開の見込み
- セッションで確かめるには、カレンダー ID を次の指示で渡す（ログには書かない）か、上の画面の結果を貼ってもらう

(b) `BOOKS_CALENDAR_ID` とサービスアカウントの「予定の変更権限」: **未確認**。

- 変数は上のとおり読めない。今ある本（run-daily の `birthday`・`dojo` など）はどれも `BOOKS_CALENDAR_ID` を渡していない（`.github/` に参照0件）。読むには `sync-books-calendar.yml` を戻して `--compare`（書き込まない）で動かすか、平野さんが画面で見る（GitHub の Settings → Secrets and variables → Actions → Variables に `BOOKS_CALENDAR_ID` があるか。Google カレンダーの「設定と共有」→「特定のユーザーまたはグループと共有する」にサービスアカウント〈`birthday-calendar.md` の 5 と同じもの〉が「予定の変更権限」で残っているか）
- 予定の件数: 未確認（凍結時に190件を全削除し0件。その後は書き込む仕組みが無い）

(c) 説明欄のリンク先と books/ のファイル名:

- books/ の個別ページ: 190枚、ファイル名はすべて13桁の数字（`books/<数字>.html`）
- シートの ISBN13 をそのまま使う今のコード: ハイフンの入った行は**すべて合わない**（ファイル名にハイフンが無いため）。何行に入っているかは未確認（上の表）
- 数字だけに直した場合（`isbn_digits()`）: 「表示」が N 以外の108冊のうち、books/ にページがあるのは **97冊**、**合わない（ページが無い）のは11冊**（`data/rakuten_books.json` の books＋missing の108件と books/ のファイル名を突き合わせた）。逆に books/ にあってシートの N 以外の108冊に無い本は93冊（2026-09-22 の絞り込み〈190行→95行〉の前の本など）
- books/ は凍結中（noindex、楽天のデータを外した、`FROZEN_FROM_ALL` で再生成されない）なので、11冊は今のままでは 404

### 手順3: 置き場所と使用量

数え方: sync-birthday-calendar のジョブ（シート読み取り＋カレンダーの読み書き。書籍の同期と同じ形）の所要時間、cloudflare の run-daily 6回（12/02〜12/07）で 47・51・64・69・91・102秒、単体の手動実行で 39〜93秒。ジョブごとに1分へ切り上げると1回 1〜2分なので **1回2分** で数える。mj は private で、月の含まれる 3,000分は 11月に超えている（docs/notes/github-actions.md「Actions の使用量」）ので、増える分はそのまま 1分 $0.006 の請求になる見込み。

| 案 | 実行の回数 | 月の分数（見込み） | 月の額（見込み） | 運行の決まりとの合い方 |
|---|---|---|---|---|
| A: run-daily のジョブ | 毎日 約30回 | 約60分 | 約 $0.36 | 合う。カレンダーの同期（birthday・dojo）は run-daily にある（birthday は 2026-11-03 に週次から移した、automation.md CHAT-1102-WKP-09・10）。予算 $30（11月の請求 $17.38、申告値）の中 |
| B: run-weekly のジョブ | 毎週 約4.3回 | 約9分 | 約 $0.05 | 合う。週次の束ねは run-weekly（automation.md「週次・月次は 1 本ずつ起動の表の行にせず run-weekly・run-monthly に束ねる」）。今の run-weekly は logs・youtube・webanalytics。凍結前の同期も週1（月曜）だった |
| C: 単体の定期実行（Worker の起動の表に1行、または GitHub の `schedule`） | 週1なら 約4.3回 | 約9分（週1） | 約 $0.05 | 合わない。起動の表は run-daily・run-weekly・run-monthly の3行に束ねる決定、GitHub の `schedule` は 2026-11-01・12-01 に外した（automation.md、docs/notes/github-actions.md） |
| D: run-monthly のジョブ | 毎月1回 | 約2分 | 約 $0.01 | 束ねの形には合う。発売日の追加・変更が最大1か月遅れる |
| E: 予約しない（手動実行だけ。シートを変えたときに平野さんか Code が起動） | 0回＋手動 | 手動の回数×2分 | ほぼ0 | 合う（check-sheets-reader と同じ「手動実行だけ」の形） |

共通: どの案でも `sync-books-calendar.yml` を git の履歴から戻す（または run-* の job の中で直接動かす）ことになり、CLAUDE.md「コード規約」の「新しいワークフローは足さずに止まって報告する（判断は平野さん）」に当たる。初回は108〜110件の追加で、書き込みの間隔 0.2秒（`gcal.WRITE_INTERVAL_SECONDS`）なので書き込みだけで約22秒増える見込み（初回のみ）。

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-BKS-06
- ブランチ: work/1208-bks
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-BKS-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-bks
- 確認用URL: なし
- マージ: ログと決定のみ（docs のみ。最終ログを cloudflare へ入れた）
- issue: #692
- 判断が必要なこと:
  1. 置き場所と頻度: A run-daily（毎日、月 約60分・約 $0.36）／B run-weekly（月曜、月 約9分）／C 単体の定期実行（起動の表を3行に束ねる決定に合わない）／D run-monthly（月 約2分、反映が最大1か月遅れる）／E 予約せず手動実行だけ。いずれも `sync-books-calendar.yml` を戻すか run-* に job を足すことになり、CLAUDE.md の「新しいワークフローは平野さんの判断」に当たる（数字は `## 経過`「手順3」）
  2. 説明欄のリンク先: books/<ISBN13>.html のまま（books/ は凍結中・noindex、数字だけに直しても108冊中11冊はページが無く 404）／pro/ の選手のページ／楽天ブックス（保存は取得から3か月の規定）／リンクを置かない
  3. 「表示」が N の行（今2冊）を予定に載せるか（今のコードは「表示」を読まず、載せる）
  4. ISBN13 を数字だけにそろえて URL と予定のキーに使うか（今のコードはシートの文字列のまま。シートにはハイフンの入る行がある）
  5. 行数の検査: 今のシートは110行で、`MIN_BOOKS`〜`MAX_BOOKS`（150〜300、books/ と共通）に当たって止まる。books/ と別の範囲にするか、`fetch_rakuten_books.py` と同じく行数の範囲を見ないか
  6. 見出しの照合: 今のコードは books/ の生成と同じ10列（「著者」を含む）を必須にしていて、今のシート（「登録名」）で止まる。同期に要る列（ISBN13・タイトル・発売日・表示）だけを読む形にするか、books/ の再開と合わせて「登録名」に直すか
  7. 予定の形: 凍結前は「発売日の終日予定、タイトルは書名だけ、説明欄は URL、予定の表示は『空き時間』」。このまま戻すか
  8. 一般公開: 新しいカレンダーのページに載せる（埋め込む）なら「mj_書籍」を一般公開にする必要がある。今の設定は未確認（平野さんが「設定と共有」で見る。手順は `## 経過`「手順2 (a)」）
  9. 再開の時機と、`--delete-all`（凍結用の経路）を残すか消すか
  10. 指示文の前提「著者の列の見出しは『著者等』」は古く、今は「登録名」（2026-12-03 の変更）。CHAT-1203-BKS-03 の決定「見出しは『著者等』のままにし、books/ は再開のときに『著者等』に合わせる」は、その後の「登録名」への変更と食い違う。docs/decisions/cloudflare.md の該当行に置き換えの印を付けるか
- 未確認の項目:
  - (a) 「mj_書籍」が一般公開か: カレンダー ID は変数にだけあり、セッションから読めない（変数の API はプロキシが 403、接続中の Google カレンダーの一覧に無い）。平野さんが「設定と共有」の「予定のアクセス権限」を見るか、ID を次の指示で渡せば iCal の公開 URL を取得して確かめられる
  - (b) `BOOKS_CALENDAR_ID` の登録とサービスアカウントの「予定の変更権限」、予定の件数: 渡す本が無く読めない。平野さんが GitHub の Variables とカレンダーの共有の欄を見るか、同期を戻した後の `--compare` の dry-run で分かる
  - 「表示」が N の2行の発売日・ISBN13 の形、ハイフンの入る行の数: どの run も値を出さない。同期を戻した後の dry-run か、平野さんがシートで見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2b176836）: https://github.com/retroeater/mj-logs/tree/main/guide/2b176836

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2b176836/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2b176836/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2b176836/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2b176836/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2b176836/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2b176836/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3b157cd1.md
