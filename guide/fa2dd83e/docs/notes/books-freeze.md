# 書籍ページの開発凍結（2026-09-22、#97・#429）

書籍ページ（`books/`）の構築を2026-09-22に中断し、開発を凍結した（平野さんの決定）。
連盟プロの書籍は選手個人ページ（#219に統合、2026-09-22）で紹介する方針に切り替わったため。
この文書は凍結時点のまとめで、`docs/notes/books-covers.md`・`docs/notes/books-calendar.md`・
`docs/notes/static-generation.md`の詳細な記述より、こちらを先に読む。

## 決定（2026-09-22、平野さん）

- 「書籍」タブの掲載対象を、連盟プロ（「プロ」タブ）が含まれる書籍だけに絞った（シート側で実施済み。190行→95行）。
  「著者」列を「著者・監修」に改名し、楽天で著者が複数名だった29冊を反映した
- **独立した「書籍」ページは構築しない。** 他団体を含むプロの書籍はこれまでどおり booklog（`/resource_books.html`）とする。（2026-11-27 の決定で置き換わった: 書籍のリニューアルに着手し、booklog は今後使わない。#692）
  連盟プロの書籍は、選手個人ページにセクションを設けて紹介する予定。#219「選手個別ページを作り、横断情報を集約する」の
  要件10として統合した（元は#436で起票。#219に統合し、#436はnot plannedでクローズ。2026-09-22）
- 書籍ページの構築はいったん中断し、ここまでの作業と調査結果を本書に束ねて開発を凍結する
- 本番の `books/` はそのまま残す（noindex のまま、URL を直接打てば見える状態）
- 「mj_書籍」カレンダーの予定は全削除した。カレンダー自体と `BOOKS_CALENDAR_ID` は残す
- #97・#429 は両方とも保留で残す
- `books/` に残る楽天のデータ（書影・リンク）はそのまま残す。**最後に取得した日の3か月後を期限とする**（下の「楽天の期限」）

## 凍結時点の状態（2026-09-22）

### 本番・生成物

- `books/index.html`・`books/<ISBN13>.html` 190枚は本番に残る。全ページ `<meta name="robots" content="noindex">`。
  `navbar.js`・`llms.txt`・`sitemap.xml` からは辿れない（`sitemap-books.xml` は作成済みだが参照されない）
- **2026-12-03 に `books/` の HTML（191枚）から楽天のデータを外した**（2026-12-03 の決定、#692）。書影の `<img>`（644か所。書影の無い本と同じ書名の枠 `.mj-book-cover-blank` に置き換えた）・
  楽天ブックスへのリンク（123本）・「Supported by Rakuten Developers」（191か所）。生成（`scripts/generate_books_pages.py`）は直さず、HTML を直接書き換えた。
  `data/rakuten_books.json` は pro/ の書籍の面（#641 の公開のブランチ・#646）が使うので残す。books/ は `FROZEN_FROM_ALL` で `all` から外れており、名前を指定した再生成でだけ戻る
- `/resource_books.html` は引き続き booklog（`https://booklog.jp/users/retroeater`）へ301（2026-11-27 にメニューから外し、docs/notes/redirects.md の「棚卸しの対象」へ移した。#692）
- `data/rakuten_books.json`（書影・楽天ブックスのURL、ISBN13キー）はそのまま残す。**消さない**（選手個人ページでの流用に備える）
- 生成・同期・取得のスクリプト（`scripts/generate_books_pages.py`・`scripts/sync_books_calendar.py`・
  `scripts/fetch_rakuten_books.py`）は**消さずに残す**

### 自動実行（止めたもの）

| 対象 | 止め方 | 確認 |
|---|---|---|
| `sync-books-calendar.yml`（週次カレンダー同期） | `gh workflow disable`（コードは変えていない）。2026-10-14 にファイルごと削除した（#564） | 次回予定（2026-09-28 05:27 JST）は動かない。`gh workflow list --all` で `disabled_manually` |
| `regenerate-page.yml`の「楽天の書影を取得」ステップ | `if: false` に変更（元の条件をコメントで残す） | 手動実行（`work/0922-bp`、target_page=all）で `skipped` を確認 |
| `scripts/regenerate.py` の `"all"` | `FROZEN_FROM_ALL = {"books_pages"}` を追加。ページ名を直接指定すれば動く | 同じ手動実行で「対象:」の一覧に `books_pages` が含まれないことを確認 |

**2026-09-22 時点で「書籍」タブは列・行の変更ずみ**（「著者」→「著者・監修」、190行→95行）。
通常経路（`fetch_records`、見出し名を突き合わせる）はこの変更後の列名では**見出し不一致で止まる**
（`generate_books_pages.py`・`sync_books_calendar.py` とも）。凍結の判断が無くても、
このままでは `regenerate-page.yml` の次回の `all`（次は生きていれば毎週月曜05:37 JST）と
`sync-books-calendar.yml` の次回（2026-09-28）は**エラーで止まっていたはず**（削除ではなく失敗）。

**見出しの現状（2026-09-29）: 「著者」。** 2026-09-28 に、books_pages を名指しで再生成して見出し不一致で止まった件を
「9/27 以降の変更」と誤って説明したのを受けて、見出しを「著者・監修」から「著者」に戻した（経緯は `https://github.com/retroeater/mj/blob/1c5d349bded69288f2fba904f39ea3d229fd4f76/docs/logs/CHAT-0929-AF-29.md`）。
2026-09-29 に平野さんが「著者」のままとした。行数は95行のままで、`MIN_BOOKS`（150）は変えていない（名指しの再生成は行数で止まる）。
**2026-12-03 に平野さんが見出しを「著者等」から「登録名」に変えた**（その登録名の選手の pro/ の個別ページにだけ本を出す。books/ は再開のときに合わせる）。

### カレンダー（削除したもの）

- 削除前: 190件（すべて同期の印 `ryoei=book`・`isbn13=<ISBN13>` を持つ、2026-09-22 に初めて書き込まれた予定。
  `https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-22.md`）
- 印の無い予定（手で足した予定などが混ざっていないか）: **0件**（削除前に確認。あれば消さない方針だった）
- 削除後: 0件（`--delete-all --apply` で実行。`https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0922-BP-02.md`「経過」に実行ログのリンク）
- カレンダー本体（「mj_書籍」）と GitHub Variables の `BOOKS_CALENDAR_ID` は削除していない

## ここまでの決定の経緯

- #97（本体）: シート設計→書影の出所の検討→楽天採用→列変更→凍結、まで全経緯がコメントに残る
- #429（公開の切替）: 「公開の条件」に凍結までの残課題が並んでいた（`https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0922-BP-01.md`で実態を洗い出し）
- 主な作業ログ（`docs/logs/`、週次で消えるため詳細が要るときは早めに読む）:
  - [`CHAT-0921-BK-01.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-01.md) — 書影の出所の比較（NDL・Amazon Creators API・楽天・openBD）、設計の叩き台
  - [`CHAT-0921-BK-03.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-03.md)〜[`BK-07.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-07.md) — books/ の初期構築、noindexで未公開のまま本番設置、カレンダー同期の追加
  - [`CHAT-0921-BK-08.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-08.md)・[`BK-09.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-09.md) — 楽天ウェブサービスの登録手順・規約・被覆率の実測
  - [`CHAT-0921-BK-12.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-12.md)・[`BK-13.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-13.md)・[`BK-15.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-15.md)・`BK-16.md` — 書影・見た目の反映
  - [`CHAT-0921-BK-19.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-19.md) — シートの列を ISBN13 中心に作り直し（book_id→ISBN13、著者の「・」分解、他）
  - [`CHAT-0921-BK-21.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-21.md)〜[`BK-23.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-23.md) — カレンダー初回同期・収束確認・振り返り
  - [`CHAT-0922-BP-01.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0922-BP-01.md) — #429「公開の条件」の実態確認（列名変更の影響・著者11名の照合状況・楽天の複数著者29冊・OGPの規約材料）
  - [`CHAT-0922-BP-02.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0922-BP-02.md) — 本書を作った凍結作業そのもの

## 調査結果の要点

### 書影の出所の比較（[`CHAT-0921-BK-01.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0921-BK-01.md)）

| 候補 | 結果 |
|---|---|
| 国立国会図書館サーチの書影API | 2026-03-31 でサービス終了 |
| Amazon Creators API | 過去30日に適格販売10件以上が常時必要。書影の自前配信も不可（URL保存24時間まで） |
| 楽天ブックス書籍検索API | **採用。** 登録は無料、書影URLをそのまま参照でき、保存期間3か月 |
| openBD | 書影が無い巻が多く候補から外れた |

### 楽天の規約（`docs/notes/books-covers.md`「規約上の制約」に詳細）

- クレジット表記必須（配布HTMLの改変不可）、書影を出すページには楽天ブックスの商品ページへのリンク必須
- 画像は加工しない（`largeImageUrl`、長辺200pxのまま）。自サイトへのコピーもしない
- 保存は「その他の情報」として3か月まで（価格・在庫は出していないためこちらに該当）
- OGP（`og:image`）での利用は規約に直接の記述が無く、未解決の論点が残っていた（[`CHAT-0922-BP-01.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0922-BP-01.md)手順2(g)）。
  凍結により当面は判断不要

### 著者の照合

- 「プロ」「連盟プロ以外」「別名」のどこにも見つからない著者が**11名**、凍結まで解消しなかった
  （ASAPIN・独歩・RUKO・こいで・因幡はねる・新倉和花・木村尚嵩・木村由佳・渋谷ハル・神尾亮・竹内隆之）
- 楽天ブックス書籍検索APIの`author`フィールドで、シートの単著者表記と食い違う（楽天側が複数著者を返す）本が**29冊**見つかった
  （[`CHAT-0922-BP-01.md`](https://github.com/retroeater/mj/blob/ea8b86a18fbe581b9000d7a6135a4717966d7b53/docs/logs/CHAT-0922-BP-01.md)手順2(f)）。今回の「著者・監修」列への改名・複数名反映で解消したかは未確認
  （凍結によりこのセッションでは確かめていない）

## 楽天の期限

**楽天の規約は「その他の情報」（価格・在庫以外）を3か月まで保存できる。** `books/` に焼き込まれている
書影URL・楽天ブックスへのリンクと、`data/rakuten_books.json` が対象。

- **`books/` の HTML の分は 2026-12-03 に外した**（上の「本番・生成物」。期限の前に外す 2026-12-03 の決定）。`data/rakuten_books.json` は pro/ のために残す

- 最後に楽天から取得した日: **2026-09-22**（JST）
  - 根拠: `data/rakuten_books.json` の最終コミット `87f060bd`（2026-09-22T01:47:04+09:00、
    `requested: 190 → found: 123` と中身が変わっており、実際に API から取り直した内容と確認）。
    直前の GitHub Actions 経由の取得（`regenerate-page.yml`、run 35618044147、2026-09-21T15:23:48Z 完了）より後
- **期限: 2026-12-22**（3か月後）
- 期限までに再取得しない場合、`data/rakuten_books.json` は
  この期限を過ぎて保存し続けることになる。凍結を続けるなら、期限前に削除するか、再取得（自動実行の再開）が要る
- handover.md「5. 次にやること」の期限付きタスク表と #97 のコメントに同じ期限を書いた
- **2026-12-03 から `data/rakuten_books.json` は週次の `all` で取り直す**（pro/ の書籍の面のため。2026-12-03 の決定、CHAT-1203-PRP-49）。JSON に取得日 `fetched_on` が入り、pro/ の生成はその日から3か月を期限にする。
  `books/` の HTML からは楽天の書影・リンクを 2026-12-03 に外した（上の「本番・生成物」）。books/ の生成は凍結のままなので、取り直した値は books/ には入らない

## 再開するときに戻す手順

1. 「書籍」タブの現在の列名・行数に `scripts/generate_books_pages.py` の `BOOK_HEADERS`・
   `MIN_BOOKS`/`MAX_BOOKS`（現行150〜300。凍結時点で95行のため、絞り込み後の行数に合わせて見直しが要る）を合わせる。
   **列名はシートの「登録名」に合わせる**（2026-12-03。上の「見出しの現状」）
2. `scripts/sync_books_calendar.py` も同じ列名を読むため、合わせて直す（`--delete-all` は凍結解除後は使わない想定。
   残すか消すかは再開時に判断）
3. `.github/workflows/regenerate-page.yml`「楽天の書影を取得」ステップは、2026-12-03 から `if: false` を外し、週次の `all`（`fetch-youtube.yml` から）と `regenerate-page.yml` を直接手動で実行した `all` で動いている（pro/ の書籍の面のため）。戻す作業は無い
4. `scripts/regenerate.py` の `FROZEN_FROM_ALL` から `books_pages` を外す（または定数ごと削除する）
5. `sync-books-calendar.yml` を git の履歴から戻して再開する（再開する場合のみ。削除したコミットは `git log --diff-filter=D --oneline -- .github/workflows/sync-books-calendar.yml`、戻すのは `git checkout <そのコミット>^ -- .github/workflows/sync-books-calendar.yml`。
   独立ページを作らない決定のため、カレンダー同期自体を続けるかは要判断）
6. 2026-12-22 を過ぎている場合は、生成・同期の前に `scripts/fetch_rakuten_books.py` を実行して
   書影URLを取り直す（3か月ルールを満たすため）
7. 選手個人ページ（#219、現行サイトの pro/。使うかは #646 で 2026-12-15 までに決める）の書籍セクションで `data/rakuten_books.json` を流用する場合は、
   上記1〜4は不要（`books/` の生成自体を再開しないため）。
   ただし書影URLの3か月ルールは同様に効くため、期限（2026-12-22）を過ぎたら再取得すること

## 関連

- #97（書籍ページを自前の一覧・個別ページに作り変える。本体、保留）
- #429（書籍ページの公開。保留）
- #219（選手個別ページを作り、横断情報を集約する。2026-10-31 に新サイト送り〈#296 の子〉を取り消し、現行サイトの pro/ で作った。書籍セクションは要件10、使うかは #646。
  元は#436で起票し、2026-09-22に統合。#436はnot plannedでクローズ済み）

Chat-Ref: CHAT-0922-BP-02
Chat-Ref: CHAT-0922-BP-04
