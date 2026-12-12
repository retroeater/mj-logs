# 書籍カレンダーの同期（#97・#692）

「書籍」シートの発売日を「mj_書籍」Google カレンダーへ毎朝同期する。誕生日（#379、`birthday-calendar.md`）・
道場部ゲスト（#390、`dojo-guest-calendar.md`）と同じ形。メニューの「カレンダー」を作り替える新しいページに、
今の埋め込みの6つと並べて載せるため（2026-12-08 の決定）。

**経緯:** 2026-09-22 に書籍ページ（books/。2026-12-09 に廃止）の開発凍結とともに止め、予定190件を全削除し（`docs/notes/books-freeze.md`）、
ワークフローは 2026-10-14 に削除した（#564）。2026-12-08 に今の「書籍」シートに合わせて直し、run-daily のジョブとして戻した
（#692、CHAT-1208-BKS-06）。凍結前は週1（月曜）で、説明欄は books/ の個別ページだった。

## 仕組み

- 判定と書き込みは `scripts/sync_books_calendar.py`、実行は `.github/workflows/sync-books-calendar.yml`。
  毎朝 `run-daily.yml` のジョブ `books` から書き込みまで行う（手動実行の既定は dry-run。`docs/notes/github-actions.md`「run-daily.yml」）。
  同期が書く予定の一覧が前回の同期と同じ朝は、比べた後にカレンダーを読まずに終える（ハッシュだけを Actions のキャッシュに置く。手動の dry-run も前回の dry-run と同じ予定なら飛ぶ。カレンダーを手で直した・消したとき・同期のスクリプトを直したときは手動実行で `force` を付ける。2026-12 から、CHAT-1212-WKP-61。`docs/notes/github-actions.md`「ワークフローの一覧」）
- **「表示」が N の行は載せない**（`lib/other_book.py` の `book_shown()`。pro/ の書籍の面・楽天の取得と同じ）
- **載せるのは発売日が日まで入っている本だけ**（`YYYY-MM-DD`）。`YYYY-MM-XX`・`YYYY-XX-XX`・空は黙って載せない。
  それ以外の形・日付として存在しない値（`2026-02-30` など）・書名の空は警告に出して載せない
- 予定は**発売日の終日予定**（繰り返しなし）。タイトルは**書名**だけ（カレンダー名が「mj_書籍」なので、「書籍」や著者名は付けない）。
  表示は「空き時間」（`transparency: transparent`）
- **説明欄は楽天ブックスの商品ページ**と、楽天ウェブサービスのクレジット（`Supported by Rakuten Developers` と URL の文字。
  HTML にすると、カレンダーが書き換えたときに毎朝の比較が更新に落ちるため文字にした）。行き先と保存の期限は pro/ の書籍の面と同じ:
  `data/rakuten_books.json`（週次の `fetch_rakuten_books.py`）の URL を、pro/ と同じ `generate_pro_pages.rakuten_links()` で選んで使い（`shop_url()`。
  書影が NO IMAGE の「リンクだけ」の本にも付ける、2026-12-09 の決定・CHAT-1209-PRP-154。使えない書影・URL の本には付けない）、
  取得日 `fetched_on` から `generate_pro_pages.RAKUTEN_KEEP_DAYS` 日を過ぎたら使わない（`generate_pro_pages.load_covers()`。
  そのときは説明欄を空にする更新になる）。楽天に無い本は説明欄を空にする
- **同期のキー**は私的拡張プロパティ `ryoei=book` と `isbn13=<ISBN13>`（ハイフンを外した数字だけ、`lib/other_book.isbn_digits()`）。
  読むときも `privateExtendedProperty=ryoei=book` で絞るため、**手で足した予定には触らない**
- ISBN13 をキーに 追加・更新・削除 する（冪等）。書名・発売日・説明欄が変われば更新、シートから消えれば削除
- **1回の削除が30件を超えると書き込まずに止まる**（シートの読み取りの異常で大量に消さないため）。
  手動実行で `allow_many_deletes` を選ぶと続行する
- 「書籍」シートは同期に要る4列（ISBN13・タイトル・発売日・表示）だけを照合して読む（`SYNC_HEADERS`。「登録名」など
  ほかの列の見出しが変わっても止まらない）。止まる条件: 2回読んで結果が変わる、載せる行（「表示」が N 以外）が0行、文字化け
  （`lib/other_book.BAD_CHARS_RE`）、ISBN13 の空・重複（`fetch_rakuten_books.check_isbns()`。13桁の数字でない行は警告して飛ばす）。
  行数の範囲は見ない（楽天の取得と同じ。大きく減ったときは削除の上限で止まる）
- 認証はサービスアカウント（ADC、Secret `GCP_SA_KEY`。誕生日・道場部ゲストと共通）。シートは `SHEETS_READER_SA_KEY` で読む

### 使う値

| 種類 | 名前 | 中身 |
|---|---|---|
| GitHub Variables | `BOOKS_CALENDAR_ID` | 「mj_書籍」カレンダーのID（`...@group.calendar.google.com`）。未設定なら何も書かずに成功で終わる |
| GitHub Secrets | `GCP_SA_KEY` | サービスアカウントの鍵（誕生日・道場部ゲストと共通） |
| GitHub Secrets | `SHEETS_READER_SA_KEY` | シートの読み取り（`docs/notes/sheets-reader.md`） |

## 設定（済み）

- 「mj_書籍」カレンダーは 2026-09 に作り、サービスアカウントに「予定の変更権限」で共有し、ID を `BOOKS_CALENDAR_ID` に登録した
  （作り方は誕生日と同じ。`birthday-calendar.md`「設定手順」）
- 一般公開は平野さんが画面で行う（2026-12-08 の決定。新しいカレンダーのページに埋め込むため）

## 手動で確かめるとき

1. https://github.com/retroeater/mj/actions/workflows/sync-books-calendar.yml の「Run workflow」で、**`apply` は外したまま**（dry-run）実行する
2. 実行サマリの「書籍カレンダーの同期」で、件数（追加・更新・削除・警告）と「追加」の一覧（発売日・書名・楽天のリンクの有無）を見る
3. 書き込むのは毎朝の run-daily に任せる（手で書くときだけ `apply` を付ける）。**「削除」が出ているときは、何を消すのかを見てから書く**
