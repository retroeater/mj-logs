# 書籍ページ（books/）の凍結と廃止の記録（#97・#429）

書籍の一覧と個別ページ（`books/`、noindex・メニュー未掲載）は 2026-09-22 に開発を凍結し、**2026-12-09 に廃止した**（ページは消して 404。転送は足さない）。
書籍は連盟プロの pro/ の個別ページ（書籍の面、#646）とサイトのトップ（`/`）に出せば十分なため（平野さんの決定、CHAT-1209-BKS-07・08）。

## いま残っているもの

- 楽天の取得（`scripts/fetch_rakuten_books.py` → `data/rakuten_books.json`。仕組み・規約・保存期限は `docs/notes/books-covers.md`）
- 「書籍」シートの名前・値の形・楽天の書籍データの場所・クレジット（`scripts/lib/other_book.py`。books/ の生成から移した）
- 「mj_書籍」カレンダーの同期（`docs/notes/books-calendar.md`）
- `/resource_books.html` の booklog への 301（旧メニューの転送。`docs/notes/redirects.md` の棚卸しの対象、#568）

## 経緯

- 2026-09-22 凍結: 連盟プロの書籍は選手個人ページ（#219）で紹介する方針に切り替わり、構築を中断した。「書籍」シートは連盟プロを含む本に絞った（190行→95行）。
  「mj_書籍」の予定は全削除し、同期・楽天の取得・`all` の再生成から外した（`FROZEN_FROM_ALL`）。本番の books/ は noindex のまま残した
- 2026-12-03: pro/ の書籍の面のために楽天の取得を週次の `all` に戻した（CHAT-1203-PRP-49）。books/ の HTML からは楽天のデータを外した（e5468d3b5、#692）
- 2026-12-08: 「mj_書籍」の同期を run-daily に戻した（CHAT-1208-BKS-06）
- 2026-12-09 廃止: books/（191ファイル）・`sitemap-books.xml`・`assets/books.js`・`scripts/generate_books_pages.py` とそのテスト・`style.css` の書籍の節・
  `_redirects` の `/books` の2行・`regenerate.py` の `books_pages` と `FROZEN_FROM_ALL` を消した（CHAT-1209-BKS-08）

## 消した仕組みを見るとき

廃止の前のコミット（`git log --diff-filter=D -- scripts/generate_books_pages.py` で消したコミットを探し、その親）で読む。
書影の出所の比較（NDL・Amazon・楽天・openBD）、著者の照合、ストアのリンクのアイコン（ブランドのロゴを使わない理由）などの調べは
`https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/notes/books-freeze.md` と、そこから辿る作業ログ（CHAT-0921-BK-01〜23・CHAT-0922-BP-01〜02）にある。

## 関連

- #97（書籍ページを自前の一覧・個別ページに作り変える。#429 に統合済み）
- #429（書籍ページの公開。廃止により not planned で閉じる）
- #692（書籍のリニューアル）
