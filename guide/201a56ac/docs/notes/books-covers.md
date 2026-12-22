# 楽天ブックスの書影とリンク（楽天ブックス書籍検索API、#97）

pro/ の個別ページの書籍の面（#646、docs/notes/pro-pages.md「個別ページ」）とサイトのトップ（`/`）の書籍の面の表紙・楽天ブックスへのリンクは、楽天ウェブサービスの
**楽天ブックス書籍検索API**（`BooksBook/Search/20170404`）から取る。CD の面は下の「CD」。
「mj_書籍」カレンダーの予定の説明欄のリンクも同じデータを使う（`docs/notes/books-calendar.md`）。
もとは books/（書籍の一覧と個別ページ、2026-12-09 に廃止。`docs/notes/books-freeze.md`）のために作った。
調べた経過は `https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-08.md`（登録の手順と規約）と
`https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-09.md`（実測）。**作業ログは週次で消えるため、後で要るものはここに置く。**

## 仕組み

- 取得は `scripts/fetch_rakuten_books.py` → `data/rakuten_books.json`
- 生成は `scripts/generate_pro_pages.py`・`scripts/generate_top_page.py` がその JSON を読むだけ（場所は `lib/other_book.BOOK_COVERS_PATH`）。**APIは生成側から叩かない**
  （API障害でHTML生成を落とさない。`fetch_youtube_meta.py` と同じ中間JSON方式）
- `regenerate-page.yml` の「楽天の書影を取得」ステップが**週次の `all` と手動の `all` のときだけ**実行する（作業ブランチでは `dry_run` でもコミットする回でも動かさず、コミット済みの json で生成する。CHAT-1211-WKP-47・CHAT-1220-WKP-72。取得を変えたら、マージ後に cloudflare の手動の `all` で確かめる）。
  `continue-on-error: true` なので、失敗しても既存の JSON のまま生成を続け、最後のステップでジョブを失敗扱いにする
- `data/rakuten_books.json` は取得日 `fetched_on` を持つが、内容が変わったときと30日ごと（`STAMP_REFRESH_DAYS`）にだけ書き直す。
  週次の再生成が毎回コミット（＝本番反映）を起こすのを防ぐ（2026-12-03）

## 呼び出しの条件

| 項目 | 値 |
|---|---|
| エンドポイント | `https://openapi.rakuten.co.jp/services/api/BooksBook/Search/20170404` |
| 必須 | `applicationId`（クエリ）と `accessKey`（ヘッダ） |
| **`Origin` ヘッダ** | **`https://ryoei.pro`。付けないと 403** |
| 上限 | 1つのアプリにつき**1秒1回以下**。緩和の申請は受け付けられていない |
| キーの置き場所 | Actions の Secrets と Codespaces のシークレット（`RAKUTEN_APPLICATION_ID` / `RAKUTEN_ACCESS_KEY`） |

- **`Origin` が要るのは、アプリ登録の「許可されたWebサイト」をサーバー側が `Origin` で照合しているため**
  （CHAT-0921-BK-09 で実測）。エラー名は `REQUEST_CONTEXT_BODY_HTTP_REFERRER_MISSING` だが、
  **`Referer` は判定に使われていない**。許可外の `Origin` は `HTTP_REFERRER_NOT_ALLOWED` で弾かれる
- **公式文書に `Origin`・`Referer` の記述は無い**（ヘルプ・APIドキュメント・利用ガイドのいずれにも）。
  登録の種別（`application type`）を変えれば `Origin` なしで通る可能性があるが、
  「API/バックエンドサービス」は**許可IPアドレスの登録が必須**で、Actions・Codespace の IP が定まらないため使わない
  （平野さんの決定、2026-09-21）
- 1.3秒間隔で引き、108冊で**約3分**（2026-12-05、429 は0回）。429 が出たら間隔を倍にして同じ本を引き直す（10秒で頭打ち、1冊につき4回まで）。取れたら次の本は1.3秒に戻す（戻さなかった間は108冊に約14分かかった）。段の上限は10分（`regenerate-page.yml`「楽天の書影を取得」。超えたら段だけ失敗し、前の json のまま生成を続ける）

## 規約上の制約（守っていること）

出典は楽天の公式ヘルプと利用規約。詳細は `https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-08.md`「手順2」。

- **クレジット表記は必須。配布されたHTMLを改変してはならない。**
  テキスト形式（`Supported by Rakuten Developers`、`lib/other_book.RAKUTEN_CREDIT_HTML`）を pro/ の個別ページとサイトのトップ（`/`）の、ページの一番下の説明文（`.mj-lead`）の末尾に置く（楽天の案内はバッジの置き場所をサイトのどこでもよいとしている。docs/decisions/top.md、2026-12-08・12-09 の決定）。
  バナーを使うと外部ドメインが1つ増えるため使わない。
  `rel` や「（新しいタブで開く）」の予告は**改変にならないよう `<a>` の外に隣接して**書く
- **書影を出すページには楽天ブックスの商品ページへのリンクを置く**
  （「当社内の当該商品のページにリンクを設ける目的」に限って使える）
- **画像は加工しない。** `largeImageUrl`（長辺200px）をそのまま使う。
  `?_ex=` を書き換えれば原寸（例: 837×1200）まで取れるが、**取得した情報の改変に当たるおそれがあるため行わない**
- **画像を自サイトへコピーしない**（R2 等、#25）。URLを参照するだけにする
- **保存は3か月まで**（価格・在庫は24時間。ここでは価格も在庫も出さない）。
  週次の再生成で画像URLを取り直すことで満たす（下の「楽天の期限」）

## 被覆率

- 初回実測（2026-09-21、CHAT-0921-BK-09）: 「書籍」タブ191冊のうち ISBN13 があるのは175冊、そのうち122冊（69.7%）で書影が取れた。
  Kindle のみの16冊は ISBN13 が無く `isbn` で引けなかった（後回し）
- **全冊 ISBN13 必須化後の実測（2026-09-22、CHAT-0921-BK-19。凍結時点の最終値）**: 190冊全冊に ISBN13 が入り、
  **123冊（64.7%）で書影が取れた**（`data/rakuten_books.json` の `requested: 190, found: 123`）。
  Kindleのみだった16冊も紙のISBN13が入り、特別扱いは無くなった
- 取れない67冊は `hits=0`（楽天ブックスのカタログに無い。品切れ・絶版で削除。2015年より前の本が大半）
- 2026-12-08（CHAT-1208-BKS-06 の dry-run）: 「表示」が N でなく発売日が日まである108冊のうち、楽天のリンクを使えるのは70冊
- **照会は品切れ・販売終了の品も含める**（`outOfStockFlag=1`、`fetch_rakuten_books.OUT_OF_STOCK_FLAG`。書籍・CD とも。2026-12-09 の決定、CHAT-1209-PRP-135）。
  既定（引数なし）は在庫のある品だけを返し、絶版の本・発売前の盤は `count=0` だった（上の「取れない67冊は hits=0」の多くもこれだった見込み）。
  付けた後の照会（2026-12-09）: 書籍 108冊のうち 108冊が楽天にある（前 71冊）。品切れの品でも商品ページ（「ご注文できない商品」）は残る
- 楽天の「NO IMAGE 画像はありません」の代わりの画像（`.../cabinet/noimage_01.gif`、`NOIMAGE_RE`）の品は、表紙を出さず楽天の商品ページへのリンクだけ出す（2026-12-09 の決定、CHAT-1209-PRP-151。1冊だけの特例にしない）。
  JSON には `image` を空にして `url` だけ持つ（CD は `title`・`date` も）。生成の行は表紙の枠を空にし、書名・発売日を楽天へのリンクにする（「リンクだけ」の行。見た目は仮置き）。楽天のデータを使うので、リンクだけの行しかないページにもクレジットを置く
- 題と名前を文字で書いただけの楽天の画像（拡張子 `.gif`、例 9784847087141・発売前の盤 4939530151608）は表紙として出す（2026-12-09 の決定。拡張子では見分けない）

## 楽天の期限

**楽天の規約は「その他の情報」（価格・在庫以外）を3か月まで保存できる。** `data/rakuten_books.json`・`data/rakuten_cds.json` が対象。

- 2026-12-03 から週次の `all` で取り直す（pro/ の書籍の面のため。2026-12-03 の決定、CHAT-1203-PRP-49）
- pro/・サイトのトップ（`/`）の生成は取得日 `fetched_on` から `RAKUTEN_KEEP_DAYS`（89）日後を期限とし、期限の日からは表紙・商品ページへのリンク・クレジットを出さない（`generate_pro_pages.py` の `load_covers()`）。
  取得日の無い前の JSON は `RAKUTEN_UNTIL`（2026-12-22。最後の手作業の取得 2026-09-22 の3か月後）
- 取り直しが止まったまま期限を過ぎると、JSON を保存し続けることになる。止まったら期限の前に取り直すか消す

## CD（楽天ブックスCD検索API、CHAT-1209-PRP-129）

pro/ の個別ページの CD の面（docs/notes/pro-pages.md「個別ページ」9.）のジャケットと楽天ブックスへのリンク。作業ブランチ work/1208-prp-note で作り、本番には未反映。

- 取得は同じ `scripts/fetch_rakuten_books.py` が、書籍の後に続けて行う（同じ「楽天の書影を取得」の段。週次と cloudflare の手動の `all` だけ〈作業ブランチでは動かさない〉）。`「CD」シート`（R_辞書・書籍・CD・記事・所属）の JAN と「表示」だけを読み、「表示」が N の行は照会しない。JAN は数字だけにして13桁でない行（空を含む）は飛ばして警告し、同じ JAN は1回だけ引く。シートが無い・見出しが欠けるときは警告して CD を飛ばす（書籍の取得は止めない）。隠れた行があれば止める
- エンドポイント `https://openapi.rakuten.co.jp/services/api/BooksCD/Search/20170404`、JAN は引数 `jan`。呼び出しの条件（`applicationId`・`accessKey`・`Origin`・1秒1回・429 の待ち・`outOfStockFlag=1`）は書籍と同じ。公式の文書（webservice.rakuten.co.jp）はクラウドセッションから届かなかったので、形は Actions からの照会で確かめた（CHAT-1209-PRP-129 のログ）
- 「CD」シートの実物の見出しは JAN・原題・タイトル・登録名・発売日・品番・URL・表示・備考（2026-12-09）。照会に使うのは JAN と表示だけ
- 書き出しは `data/rakuten_cds.json`（キーは JAN。CD だけ、ジャケット `image`・商品ページ `url` に加えて楽天の `title`・`salesDate` を `title`・`date` に持つ〈シートのタイトル・発売日が空のとき生成が埋める、2026-12-09 の決定。`CD_KEEP`。楽天の題は販売の文言付きで整えないので、題はシートの「タイトル」に入れる〉。楽天に無い盤は持たない〈NO IMAGE の盤は `image` を空にして持つ〉。形と取得日 `fetched_on`〈中身が同じなら30日ごとにだけ書き直す〉は `data/rakuten_books.json` と同じで、商品は `cds` の下）。「CD」シートができて初めて取るまでファイルは無い。`regenerate-page.yml` のコミットの段は、ファイルがあるときだけ足す
- 規約上の制約（上の節）は CD にもそのまま当てる: ジャケットは商品ページへのリンクにする・加工しない・コピーしない・保存は3か月まで（週次で取り直し、生成は取得日の89日後から使わない）・クレジット表記

## 外部ドメイン（CSP・#9）

- 書影の画像: **`thumbnail.image.rakuten.co.jp`**（122冊すべて。ほかのホストは出ていない）
- 商品ページのリンク先: `books.rakuten.co.jp`（画像ではないので `img-src` には要らない）
- APIの `openapi.rakuten.co.jp` は生成時にしか呼ばないので `connect-src` には要らない
- `_headers` の CSP の `img-src` は `https:` を許すので、足すものは無い
